# F9 — Security, Privacy, Compliance & Audit (Platform Foundation)

> Consumes `docs/plan/00-shared-contracts.md` (binding). This plan is an engineering plan, **not legal advice**.
> Items marked **[COUNSEL]** need review by healthcare privacy counsel before they are treated as decided.
> Feature numbering assumed below: F1 Capture & Consent, F2 ASR/Transcription, F3 Note Generation,
> F4 Template Framework, F5 Specialty Packs, F6 Clinician Review & Sign, F7 Coding Assist, F8 EHR Gateway/Export.
> If the orchestrator's numbering differs, map by name.

## 1) Goal & user stories

**Goal:** make the platform safe to hold real PHI: HIPAA Security Rule safeguards implemented as code and
configuration, every PHI access attributable and provable, tenants cryptographically and logically isolated,
LLM/ASR subprocessors contractually and technically constrained, and a credible path to SOC 2 Type II.

User stories:
- **Practice admin**: I connect our IdP (Okta/Entra/Google) via OIDC or SAML, enforce MFA, assign roles, and
  set audio retention (e.g., 7 days after signing) for my practice.
- **Clinician**: I sign in once (SSO + MFA), see only my tenant's encounters, and trust that audio is deleted
  on schedule and that the AI vendor does not retain or train on our data.
- **Scribe/assistant**: I can prep and edit drafts for clinicians I'm assigned to, but cannot sign notes.
- **Platform support engineer**: I have no standing PHI access; I request break-glass with a reason and ticket,
  it is time-boxed (≤ 4 h), and the tenant admin is notified.
- **Privacy/compliance officer (customer)**: I can export an access report for a patient ("who viewed my record")
  within 30 days of request, and download our audit trail.
- **Patient**: my state's recording-consent rules are honored; I can revoke consent and the recording stops/is purged.
- **Our security team**: we detect anomalous access, verify audit integrity, and can run breach-notification
  workflow within regulatory deadlines.
- **ML/eval team**: I get de-identified, consented transcripts/notes for evaluation without ever touching raw PHI.

## 2) Scope / non-goals

In scope: identity (SSO/MFA/RBAC/break-glass), tenancy isolation (RLS, per-tenant KMS keys), encryption,
audit service, retention/deletion engine, consent-law rules engine (data, not UI), de-identification pipeline,
secrets management, LLM-specific safeguards (prompt-injection defenses, PHI-free telemetry), vendor/BAA register,
SOC 2/HITRUST roadmap, incident response & breach notification runbooks, regulatory positioning (FDA/CDS,
42 CFR Part 2, minors).

Non-goals: feature business logic (capture UI, note generation, coding, EHR mapping); building our own IdP;
patient-facing portal (we provide the access-report API, customer delivers it); legal determinations
(counsel owns); HITRUST certification in year 1 (consideration only); state-law exhaustive matrix maintenance
by engineers (compliance owns data, engineering owns the engine).

## 3) Architecture & components

```
           ┌──────── IdP (customer) ── OIDC/SAML ───┐
clients ──▶│ edge: WAF + TLS1.2+/HSTS + rate limits  │
           └─▶ auth-gateway (packages/authz) ─ JWT{tenant_id, sub, roles, mfa, bg} ─▶ services
                                     │
services ── packages/audit-sdk ──▶ audit-ingest (services/audit) ──▶ Postgres audit_log (append-only, hash-chained)
                                                         └──▶ WORM object store (S3 Object Lock, compliance mode) hourly anchored batches
services ── packages/crypto (envelope enc, per-tenant KEK in KMS) 
retention-worker (services/retention) ◀─ note.signed / consent.revoked / tenant policy
deid-pipeline (services/deid) ── isolated account ── eval bucket
llm-guard (packages/llm-guard) wraps every Claude / ASR call: BAA-approved endpoint allowlist, ZDR headers/config, PHI-redacting telemetry
```

Components:
1. **Identity & access (`services/identity`, `packages/authz`)**
   - OIDC (preferred) and SAML 2.0 per tenant; SCIM 2.0 provisioning for user lifecycle (deprovision ≤ 1 h).
   - Local accounts only for small clinics: WebAuthn/TOTP MFA mandatory; no SMS MFA for admins.
   - Session: 15-min idle timeout on web (configurable 5–30), 12 h absolute; mobile capture app re-auth with
     biometric unlock, refresh tokens bound to device key.
   - RBAC roles: `clinician`, `scribe` (assistant), `practice_admin`, `platform_support`, plus system
     principals (`svc:<name>`). Policy engine: OPA/Cedar policies in `packages/authz/policies`, evaluated in-process.
   - Permission matrix (minimum): clinician — own + assigned encounters CRUD, sign; scribe — edit drafts of assigned
     clinicians, no sign/export; practice_admin — users, settings, audit reports, no clinical content by default;
     platform_support — metadata only; PHI only via break-glass.
   - **Break-glass**: request {reason, ticket_id, tenant_id, scope, ttl≤4h} → second approver (on-call security)
     → short-lived elevated token with `bg=true` claim → every action audited with `details.break_glass_id`
     → tenant admin notified within 1 h → weekly review.
2. **Tenancy isolation**
   - Every PHI table has `tenant_id NOT NULL`; Postgres RLS `USING (tenant_id = current_setting('app.tenant_id')::uuid)`,
     `FORCE ROW LEVEL SECURITY`; app role is not table owner and has no `BYPASSRLS`.
   - Connection middleware sets `app.tenant_id` via `SET LOCAL` per transaction; missing → query fails closed.
   - Object storage prefix `s3://phi/{tenant_id}/...` + bucket policy conditions; presigned URLs ≤ 5 min.
   - Redis streams: payloads carry IDs + `tenant_id`, never raw PHI text unless encrypted with tenant DEK.
3. **Encryption & key management (`packages/crypto`)**
   - Per-tenant KEK in cloud KMS (AWS KMS CMK or equivalent), per-object DEKs (AES-256-GCM), encryption context
     `{tenant_id, resource_type}`. Audio, transcripts, notes, evidence quotes field-level encrypted in app layer
     in addition to volume/RDS encryption.
   - Crypto-shredding: tenant offboarding = schedule KEK deletion (7–30 day KMS window) after export.
   - TLS 1.2+ (prefer 1.3) everywhere incl. service-to-service (mTLS via mesh); HSTS; cert rotation automated.
   - Mobile: audio buffered on device encrypted (iOS Keychain / Android Keystore backed key), deleted after
     upload ack verified by `sha256`.
4. **Audit service (`services/audit`, `packages/audit-sdk`)**
   - SDK emits `AuditEvent` (contract shape) for every PHI read/write/export/auth/admin action; middleware
     decorators make this default-on for FastAPI routes and event consumers.
   - Ingestion: synchronous for writes (fail-closed: if audit unavailable, PHI write is rejected); async-with-local-
     durable-buffer for reads (bounded; alarm if buffer > 60 s).
   - Storage: `audit_log` partitioned monthly, INSERT-only grants, trigger blocks UPDATE/DELETE; per-tenant hash
     chain (`hash = SHA-256(prev_hash || canonical_json(event))`); hourly Merkle root anchored to S3 Object Lock
     (compliance mode, 6-year retention) **[COUNSEL: retention period; HIPAA documentation rule is 6 yrs, states vary]**.
   - Verifier job daily recomputes chains; mismatch → SEV-1.
   - Reports: per-patient access report (who, what, when, purpose), per-user activity, break-glass report;
     exportable CSV/JSON; SIEM export (customer and ours).
   - `details` must never contain PHI content — only IDs, field names, counts.
5. **Retention & deletion (`services/retention`)**
   - Tenant policy: `audio_retention_days_after_sign` (default 7, range 0–90), `audio_retention_days_unsigned`
     (default 30), `transcript_retention`, `draft_retention`; signed note retention follows customer's EHR as
     record of truth (we keep copy only as configured, default 90 days post-export) **[COUNSEL]**.
   - Triggers: `note.signed`, `export.completed`, `consent.revoked` (immediate purge of audio + transcript),
     tenant offboarding, legal hold (blocks deletion).
   - Deletion = object delete + DEK destroy + tombstone row + AuditEvent; backups expire within 35 days
     (documented as residual).
6. **Consent-law rules engine (`packages/consent-rules`)**
   - Versioned data table: jurisdiction → {all_party_consent: bool, notes, citation, reviewed_by, reviewed_at}.
     Initial all-party states (to be verified by counsel) include CA, CT, DE, FL, IL, MD, MA, MI, MT, NV, NH, OR, PA, WA.
     **[COUNSEL owns content]**
   - API `evaluate(encounter_location, telehealth_participant_locations) → required_consent` (most-restrictive wins).
   - Consumed by F1 to gate recording.
7. **De-identification pipeline (`services/deid`)**
   - Input only from encounters whose ConsentRecord scope includes eval/training consent (see CCR) and tenant
     opt-in in BAA/DPA.
   - HIPAA Safe Harbor (18 identifiers) via NER + rules + specialty-aware dictionaries (tooth numbers and body
     sites are NOT identifiers; dates shifted per-patient; ages > 89 bucketed); audio never leaves — text only.
   - Human QA sample (≥ 200 docs per release, target recall ≥ 99% on identifiers); Expert Determination optional later.
   - Output to separate cloud account/bucket; no reverse mapping table stored with outputs.
8. **LLM / AI-specific safeguards (`packages/llm-guard`)**
   - Endpoint allowlist: only BAA-covered, zero-data-retention configured endpoints (Anthropic Claude API under
     BAA + ZDR; ASR vendor under BAA with no retention/training). Enforced in code and egress firewall.
   - Prompt-injection: transcript is untrusted data — delimited in prompts, system prompt states it is data; the
     model has no tools with side effects in note-gen; output schema-validated against TemplateDefinition; evidence
     quote must string-match a segment (shared rule) — unmatched values downgraded to `missing`.
   - Telemetry: logs/traces/metrics use structured allowlisted fields only; transcript/note text, prompts and
     completions never logged in prod; Sentry/APM with scrubbers + `send_default_pii=False`; prompt debugging only
     via break-glass in a PHI-scoped store.
   - Model/prompt versions recorded (`generated_by`) for audit and incident analysis.
9. **Secrets management**: cloud secrets manager + KMS; no secrets in env files or repo (gitleaks in CI, push
   protection); workload identity for services; rotation ≤ 90 days, immediate on staff offboarding; per-env isolation.
10. **Vendor / BAA register**: `compliance/vendors.yaml` (data, not code) — vendor, service, PHI? , BAA signed date,
    ZDR terms, region, SOC 2 report date. CI check: any new outbound host in egress config must exist in register.
11. **Program artifacts (non-code)**: risk analysis (45 CFR 164.308(a)(1)), policies, workforce training, IR plan,
    breach notification runbook, SOC 2 roadmap, regulatory positioning memo.

## 4) Contracts consumed / produced

Consumed: `Encounter`, `ConsentRecord`, `AudioChunk`, `TranscriptSegment`, `DraftNote`, `SignedNote`, `ExportJob`
(IDs, `tenant_id`, status, timestamps only — F9 never parses clinical content except in deid pipeline and
llm-guard scrubbing). Events consumed: `encounter.started`, `audio.chunk_stored`, `note.signed`,
`export.completed`, `export.failed`, plus all events for audit correlation.

Produced:
- **AuditEvent** (shape unchanged) — canonical `action` vocabulary: `auth.login|auth.logout|auth.mfa_fail|
  phi.read|phi.create|phi.update|phi.delete|phi.export|phi.sign|consent.capture|consent.revoke|admin.role_change|
  admin.setting_change|breakglass.request|breakglass.grant|breakglass.use|retention.purge|deid.release|llm.invoke|asr.invoke`.
  `actor` format: `user:<uuid>` | `svc:<name>` | `support:<uuid>`.
- Auth token claims (internal contract for all services): `{sub, tenant_id, roles[], mfa: bool, bg: bool, bg_id?, exp}`.
- Libraries: `packages/authz`, `packages/audit-sdk`, `packages/crypto`, `packages/llm-guard`, `packages/consent-rules`, `packages/db-tenancy`.
- APIs: `GET /audit/access-report?patient_ref=`, `GET /audit/events` (admin), `POST /breakglass`,
  `PUT /tenants/{id}/retention-policy`, `GET /consent-rules/evaluate`.

## 5) Data model additions (feature-local)

- `audit_log(event_id, tenant_id, actor, action, resource_type, resource_id, at, ip, details jsonb, seq bigint,
  prev_hash bytea, hash bytea)` — chain fields are storage-internal, not part of the AuditEvent contract.
- `audit_anchor(tenant_id, period_start, merkle_root, object_uri, created_at)`.
- `tenant_security_settings(tenant_id, idp_type, idp_metadata_ref, mfa_required, session_idle_min, ip_allowlist[], kek_arn)`.
- `role_assignment(tenant_id, user_id, role, scope jsonb /* e.g. assigned clinician_ids for scribes */)`.
- `breakglass_grant(bg_id, requester, approver, tenant_id, reason, ticket_id, scope, granted_at, expires_at, revoked_at)`.
- `retention_policy(tenant_id, audio_days_after_sign, audio_days_unsigned, transcript_days, draft_days, note_copy_days, legal_hold bool)`.
- `deletion_tombstone(tenant_id, resource_type, resource_id, deleted_at, reason, audit_event_id)`.
- `consent_jurisdiction_rule(jurisdiction, all_party bool, citation, version, reviewed_by, reviewed_at)`.
- `deid_release(release_id, source_count, method, qa_recall, approved_by, created_at)`.
- `sensitivity_flag(tenant_id, encounter_id, flag: part2|minor|behavioral_health|reproductive, set_by, set_at)` (pending CCR-4).

## 6) Control requirements imposed on other features

| Feature | Mandatory controls |
|---|---|
| F1 Capture & Consent | Call `consent-rules.evaluate` before recording; block capture until ConsentRecord with `recording`+`ai_processing` scope exists; support revoke → emit `consent.revoked`; on-device encrypted buffer, delete after sha256-verified upload; no audio in device logs/crash reports; biometric app lock; audit `consent.capture`, `phi.create`. |
| F2 ASR | Only via llm-guard allowlisted BAA/ZDR vendor; no vendor-side retention/training flags verified in config test; transcripts encrypted with tenant DEK; never log segment text; audit `asr.invoke`. |
| F3 Note Generation | Transcript passed as delimited untrusted data; no side-effecting tools; schema validation + evidence string-match; prompts/completions not logged; model/prompt version in `generated_by`; audit `llm.invoke`, `phi.create`. Documentation-only wording — no diagnostic/treatment recommendations beyond what clinician said (CDS positioning). |
| F4 Template Framework | Templates contain no PHI; template edits audited (`admin.setting_change`); `extraction_hint` text reviewed as prompt content (injection surface) — admin-authored only. |
| F5 Specialty Packs | Vocab/dictionaries contain no PHI; packs signed/versioned; provide deid hints (e.g., tooth/body-site are non-identifiers). |
| F6 Review & Sign | Only `clinician` role may sign (MFA-fresh ≤ 12 h); scribe edit scoped to assigned clinicians; `content_hash` computed by F9 crypto lib; sign emits `note.signed` (retention trigger); every view audited `phi.read`; idle timeout honored; no PHI in browser localStorage. |
| F7 Coding Assist | Suggestions only, `accepted` requires human action; no auto-submission to billing; audit `phi.read` on note access; rationale must cite evidence. |
| F8 EHR Gateway | EHR credentials in secrets manager per tenant; OAuth (SMART backend services) preferred; mTLS/TLS 1.2+; export audited `phi.export` with target; payloads not logged; respect sensitivity flags (Part 2 redisclosure notice); PDF exports watermarked and short-lived links. |
| All | `tenant_id` on every row + RLS; authz check via `packages/authz` on every endpoint; audit-sdk middleware; PHI-safe logging lint; secrets never in code; dependency + container scanning pass. |

## 7) Implementation milestones

**Gate: M1–M5 MUST land (and pass acceptance) before any real PHI enters any environment.** M6+ before GA / SOC 2 window.

**M1 — Contracts, BAAs & program baseline** *(pre-PHI gate)*
- Execute BAAs: cloud provider, Anthropic (with ZDR), ASR vendor, error-monitoring/logging vendor (or confirm no PHI reaches it), email/SMS if used. Populate vendor register.
- Initial HIPAA risk analysis; appoint Security & Privacy Officers; core policies (access, encryption, IR, retention, workforce sanctions); workforce HIPAA training.
- Regulatory positioning memo: documentation tool, clinician reviews/signs all output, no CDS functions (21st Century Cures §3060 / FDA CDS guidance) **[COUNSEL]**.
- AC: signed BAAs on file for every vendor in egress allowlist; risk register exists; memo approved by counsel.

**M2 — Identity, RBAC, tenancy** *(pre-PHI gate)*
- OIDC + SAML SSO, local WebAuthn/TOTP MFA, session policies, SCIM.
- `packages/authz` with role matrix + scribe scoping; `packages/db-tenancy` with RLS + `SET LOCAL` middleware.
- AC: automated cross-tenant test suite (every PHI table/endpoint) returns 0 rows/403 for foreign tenant; query without tenant context fails; MFA enforced for all PHI roles; deprovisioned user loses access ≤ 1 h.

**M3 — Encryption, keys, secrets** *(pre-PHI gate)*
- Per-tenant KMS KEK, envelope encryption lib, field-level encryption for audio/transcript/note; mTLS; secrets manager + workload identity; gitleaks.
- AC: storage dump contains no plaintext PHI (scan test); TLS config scores A on scanner, no TLS <1.2; zero secrets in repo/images.

**M4 — Audit service v1** *(pre-PHI gate)*
- audit-sdk middleware, ingest, append-only partitioned table, hash chain, daily verifier, Object Lock anchoring, per-patient access report.
- AC: coverage test (§8) shows 100% of PHI routes/consumers emit events; UPDATE/DELETE on audit_log rejected even for app role; tampered row detected by verifier; write path fails closed when audit down.

**M5 — LLM/ASR guard, PHI-safe telemetry, consent rules** *(pre-PHI gate)*
- llm-guard allowlist + egress firewall; ZDR config assertions; log/trace scrubbing; prompt-injection test corpus; consent-rules engine with counsel-reviewed table.
- AC: egress to non-allowlisted host blocked; synthetic PHI canaries never appear in logs/APM/Sentry over 1-week soak; injection corpus produces 0 schema-violating or unsupported (no evidence) values; all-party jurisdictions require consent in F1 integration test.

**M6 — Retention & deletion engine**
- Policies, triggers, purge worker, tombstones, legal hold, consent-revocation purge, tenant offboarding crypto-shred.
- AC: audio deleted within N days ± 1 h after `note.signed` in e2e test; revoke purges audio+transcript ≤ 15 min; legal hold blocks purge; every deletion audited.
- Note: must land before first paying customer even if PHI pilots start under a manual purge SOP.

**M7 — Break-glass & support tooling**
- Request/approve flow, elevated tokens, notifications, weekly review report. Until M7, support has zero PHI access.
- AC: break-glass expires automatically; all bg actions tagged; tenant admin notified.

**M8 — Detection, IR & breach notification**
- SIEM ingest, alerts (bulk export, off-hours access, failed MFA bursts, RLS errors, chain mismatch); IR runbook; breach-risk-assessment workflow (4-factor), notification timelines: individuals ≤ 60 days, HHS (≥500 → contemporaneous; <500 → annual log), media for >500 in a state, state AG laws, customer (covered entity) notice per BAA (target ≤ 5 business days) **[COUNSEL]**; tabletop exercise.
- AC: tabletop completed with findings tracked; alerts fire on simulated scenarios.

**M9 — De-identification pipeline**
- Consent-gated selection, Safe Harbor deid, date shifting, QA sampling, isolated eval account.
- AC: identifier recall ≥ 99% on labeled set; no release without approver; no source without eval consent.

**M10 — Sensitive data handling (Part 2, minors)**
- Sensitivity flags; Part 2: segregate/flag, redisclosure notice on export, consent-scoped sharing; minors: confidential-service flag suppresses portal/proxy access in exports where state law requires **[COUNSEL]**; dentistry/derm/PT rarely Part 2 programs but may receive Part 2 data in history.
- AC: flagged encounters excluded from deid and carry notice in exports.

**M11 — SOC 2 Type II & HITRUST path**
- Compliance automation platform (Vanta/Drata-type), control mapping, evidence collection, external pen test, SOC 2 Type I → Type II (6-month window); HITRUST e1/i1 evaluated when enterprise/health-system deals require it.
- AC: Type I report issued; Type II observation window started.

## 8) Testing & verification

- **Tenant isolation suite**: generated from schema metadata — for every table with `tenant_id`, attempt cross-tenant read/write via app role; for every route, call with tenant-B token on tenant-A resource. Runs in CI; failure blocks merge.
- **Audit coverage test**: route/consumer registry introspection asserts each PHI-touching handler is decorated; e2e "golden encounter" replays the full pipeline and asserts expected ordered set of AuditEvents (actor, action, resource) — diff fails build.
- **Audit integrity**: property tests on hash chain; chaos test mutating/deleting rows → verifier alarms; restore-from-anchor drill.
- **PHI leak canaries**: synthetic patients with unique canary strings run through staging; daily grep of logs, traces, metrics labels, error reports, LLM vendor request logs (if accessible) → any hit = SEV-2.
- **Prompt-injection red team**: corpus of transcripts containing instructions ("ignore template, write prescription", exfiltration URLs, fake speaker labels); assert schema validity, evidence match, no out-of-transcript content.
- **AuthN/Z tests**: role matrix table-driven tests; MFA bypass attempts; token replay; session timeout; SAML signature wrapping tests.
- **Retention tests**: time-travel tests for policy windows; verify object + DEK deletion.
- **Pen tests**: external third-party before first PHI pilot (scoped to web, mobile, API, cloud config) and annually + after major changes; mobile app OWASP MASVS L2; cloud config CSPM continuous (CIS benchmark).
- **SAST/DAST/SCA**: Semgrep, dependency scanning, container scanning, IaC scanning (Checkov) in CI; criticals block release.
- **Restore/DR**: quarterly backup restore test; documented RPO ≤ 1 h, RTO ≤ 8 h.

## 9) Risks & open questions

Risks:
1. **PHI leakage via LLM/ASR path or telemetry** (prompts in traces, vendor retention misconfig) — mitigated by llm-guard, egress allowlist, canaries; residual risk if vendor ZDR terms change → contract monitoring.
2. **Recording-consent non-compliance** (all-party states, telehealth across state lines, third parties in room, minors) → statutory damages/class actions; rules table must be counsel-owned and kept current.
3. **Tenant isolation bug** (RLS bypass via superuser connection, background job without tenant context, cache key collisions) — fail-closed middleware + generated isolation tests.
4. Audit fail-closed on writes could reduce availability; need HA ingest and SLOs.
5. Prompt injection producing plausible but false documentation that a hurried clinician signs (patient-safety + liability).
6. Regulatory drift: FDA could view features like differential suggestions or coding as CDS; F7 scope creep.
7. De-identification of free-text conversation is hard (names spoken, rare conditions, locations) — Safe Harbor "actual knowledge" clause.

Open questions:
- Default audio retention after signing (0 vs 7 days) — product vs. risk trade-off; do customers want audio kept for disputes? **[COUNSEL]**
- Are we a Business Associate only, or ever a covered entity's agent for record retention? Do we keep signed-note copies at all?
- Single-region (US) only at launch? Any Canadian/EU customers (PIPEDA/GDPR) in year 1?
- Does Anthropic/ASR vendor BAA cover all needed endpoints (batch, streaming)? Confirm ZDR applies to the specific features used.
- State-specific laws beyond HIPAA (e.g., CA CMIA, WA My Health My Data, TX HB 300) — scope of obligations **[COUNSEL]**.
- Dental practices not always HIPAA covered entities (cash-only) — do we apply same controls regardless? (Recommend yes.)
- Is patient-visible access report delivered by us or by covered entity?

## 10) Dependencies

- Orchestrator decisions on CCRs below.
- Cloud provider + KMS + Object Lock availability; secrets manager; WAF.
- Signed BAAs (legal/procurement); counsel for consent-law table, retention periods, breach thresholds, Part 2/minors, FDA memo.
- F1 (consent UI uses consent-rules), F6 (sign event drives retention), F8 (export audit + secrets), all services adopting `packages/authz`, `audit-sdk`, `db-tenancy`, `crypto`, `llm-guard` from day one.
- Compliance automation vendor and external pen-test firm (both under BAA/NDA as applicable).

## 11) Contract change requests

- **CCR-1 (ConsentRecord)**: add `jurisdiction` (string, e.g., "US-CA"), `participants` (list of roles present/consenting), `revoked_at` (nullable), and extend `scope` enum with `"deidentified_research"` (eval/training use). Needed for all-party consent proof, revocation, and consent-gated deid.
- **CCR-2 (Events)**: add `consent.revoked`, `retention.purged`, `breakglass.granted` events (retention engine and cross-service purge rely on them).
- **CCR-3 (AuditEvent)**: add optional `outcome: "success"|"denied"|"error"` and `purpose_of_use` (e.g., "treatment"|"operations"|"support_breakglass") fields. Denied access attempts and purpose are required for meaningful access reports and anomaly detection. Hash-chain fields stay storage-internal (no contract change).
- **CCR-4 (Encounter)**: add optional `sensitivity_flags: ["part2"|"minor"|"behavioral_health"|"reproductive"]` so F3/F8/deid can enforce restrictions without each feature re-deriving them.
- **CCR-5 (Cross-cutting rule)**: amend "Every read/write emits an AuditEvent" to specify that PHI-content text must never appear in `AuditEvent.details`, logs, traces, or event payloads outside encrypted fields.
