# F8 — EHR / Practice-Management Integration Gateway

Service: `services/ehr-gateway` · SDK: `packages/connector-sdk` · Bridge: `apps/bridge-agent` (on-prem)
Binding contracts: `docs/plan/00-shared-contracts.md` (Encounter, SignedNote, ExportJob, AuditEvent, events).

## 1) Goal & user stories

Goal: get every signed note into the system of record with no re-typing, in the most structured form
each target accepts, with a fallback that always works. Also pull demographics and schedule from the
same systems so Encounters start already linked to the right patient.

- As a **dermatologist on ModMed EMA**, I sign the note and it shows up in the patient's chart as a
  visit note, with diagnoses and procedures I can bill from. If it cannot be written, I get a
  formatted copy-paste version.
- As a **PT clinic on WebPT/Raintree/Prompt**, I want subjective, objective and plan text, plus
  flowsheet measures (ROM, MMT, pain scale, outcome scores), to land in the right daily-note sections.
- As a **dentist on Open Dental/Dentrix/Eaglesoft**, I want perio and restorative findings written as
  tooth/surface chart entries, CDT procedures as treatment-planned or completed, and the narrative as a
  progress note, all without exposing my on-prem server to the internet.
- As a **hospital clinician on Epic/Oracle Health/athena**, I launch the scribe from the EHR (SMART)
  and the note posts back as a DocumentReference on the same encounter.
- As a **front-desk user**, today's schedule appears in the scribe with patients already resolved,
  so the clinician only taps "start".
- As a **tenant admin**, I connect a target once (OAuth, API key or bridge pairing), test it in the
  sandbox, and see every export's status, retries and failures.
- As **compliance**, every outbound and inbound PHI transfer has an AuditEvent and is idempotent
  (no duplicate notes in the chart).

## 2) Scope / non-goals

In scope: consuming `export.requested`, running ExportJobs, emitting `export.completed`/`export.failed`;
connector SDK and plugin registry; mapping engine driven by specialty-pack export mappings; target
connectors (§6); inbound patient/schedule sync and `patient_ref` resolution; idempotency, retries
with backoff, DLQ, replay; per-tenant credential storage (via F9 KMS); on-prem bridge agent;
sandbox/certification tooling; admin APIs (no UI) for connection setup and job status.

Non-goals: note content generation (F3), template authoring (F4), code selection (F7), any UI (F6 owns
the screens and calls our APIs), billing or claim submission, two-way edits of a note after export
(addenda are re-exports, see §9), and replacing an interface engine at hospital scale.

## 3) Architecture & components

```
note.signed ─▶ (F6/review emits) export.requested ─▶ [Dispatcher] ─▶ ExportJob queue (per target, per tenant)
                                                        │
             [Mapping Engine] ◀─ specialty pack export_mappings + TemplateDefinition.output_mappings
                                                        │
                    [Connector Runtime] ── cloud connectors (FHIR, ModMed, WebPT, Ascend, PDF, HL7 over MLLP/VPN)
                                        └─ [Bridge Relay] ══ outbound-only WSS ══ [On-prem Bridge Agent] ─▶ Open Dental / Dentrix / Eaglesoft
                                                        │
                    export.completed / export.failed ◀──┘  ──▶ DLQ (Redis stream `export.dlq`) + admin replay API
[Inbound Sync] ─ schedules/patients via the same connectors ─▶ PatientLink cache ─▶ Encounter prefill (patient_ref)
```

Components:
1. **Dispatcher**: Redis Streams consumer group on `export.requested`. Loads the SignedNote, checks
   `content_hash`, creates or loads the ExportJob using a deterministic idempotency key
   `sha256(tenant_id|note_id|content_hash|target)`. A duplicate request returns the existing job.
2. **Mapping Engine**: pure function `(SignedNote, TemplateDefinition, PackExportMapping, TargetProfile)
   → CanonicalExportBundle`. The bundle holds a narrative (sectioned text/HTML), coded entries
   (conditions, procedures, observations, tooth-chart entries, flowsheet rows) and attachments (PDF).
   Each connector then renders the bundle in its own wire format. It has no specialty knowledge; all
   specialty logic comes from pack mapping files.
3. **Connector SDK** (`packages/connector-sdk`): `Connector` interface with `capabilities()`,
   `validate(bundle)`, `export(bundle, ctx) -> ExternalRef`, `lookup_existing(idempotency_key)`,
   `fetch_schedule(range)`, `search_patient(demographics)`, `health()`. It also covers error
   classification (`Retryable`, `Permanent`, `AuthExpired`, `RateLimited(retry_after)`,
   `NeedsHuman`), a contract-test kit and a recorded-fixture harness. Each target is an entry-point
   plugin (`scribe.connectors`), versioned on its own.
4. **Connector Runtime**: workers with per-tenant/per-target concurrency limits and token buckets
   (vendor rate limits). Exponential backoff with jitter (base 30s, x2, cap 1h, max 8 attempts, about
   4h total). A circuit breaker per (tenant, target). `AuthExpired` pauses the job and notifies the
   admin; it does not burn attempts.
5. **Credential Vault adapter**: per-tenant secrets (OAuth refresh tokens, API keys, client JWKs,
   bridge pairing keys) are envelope-encrypted with tenant DEKs from F9 KMS and stored in the
   `connector_credentials` table. Secrets are decrypted only in worker memory and never logged.
   Rotation is supported.
6. **On-prem Bridge Agent**: a signed Windows service (.NET 8 or Go, single binary), because dental PMS
   run on Windows servers. It makes only outbound TLS WebSocket connections to the Bridge Relay
   (no inbound ports) and pairs with a one-time code and an mTLS client cert. It runs a local plugin
   per PMS (Open Dental local API or MySQL, Dentrix API/DB, Eaglesoft DB). It keeps a durable local
   outbox (SQLite, encrypted with DPAPI) so jobs survive restarts and internet outages. It
   auto-updates through a signed channel with staged rollout, sends heartbeats and version info, and
   keeps no PHI at rest beyond the outbox TTL (72h).
7. **Bridge Relay**: cloud side of the bridge. It routes jobs to the agent for that tenant/location,
   tracks presence, and holds jobs while the agent is offline. An offline agent is not a failure until
   the SLA window (24h) passes.
8. **Inbound Sync**: polls schedules (every 5 min during clinic hours) or consumes webhooks/FHIR
   subscriptions where offered. Upserts `PatientLink`/`ScheduleSlot` and exposes
   `GET /schedule?date=` for F1/F6 to create Encounters with `patient_ref` already set.
9. **Fallback renderers**: PDF (from the same bundle; WeasyPrint), structured clipboard text
   (sectioned plain text plus a per-target "paste order" profile), HL7 v2.5.1 MDM^T02 with
   base64 PDF/text in OBX.
10. **Admin API**: connections CRUD, a test-connection call, job list/detail, DLQ replay/discard and
    mapping dry-run (renders the bundle for a sample note with no write).

## 4) Contracts consumed/produced

Consumed: `export.requested` (payload: `{export_id?, note_id, tenant_id, target, requested_by}`, see
§11), `SignedNote`, `TemplateDefinition.output_mappings`, specialty pack export mappings (F5),
`Encounter` (for `patient_ref`, clinician, visit), `CodeSuggestion` via `SignedNote.final_codes`.

Produced: `ExportJob` (binding fields: `export_id, note_id, target, status, attempts, external_ref,
error`; status values used: `queued|in_progress|awaiting_agent|succeeded|failed|dead_lettered|
needs_attention`); events `export.completed` `{export_id, note_id, target, external_ref}` and
`export.failed` `{export_id, note_id, target, error:{class, code, message}, attempts, final: bool}`.
Encounter status moves to `exported` when every required target succeeds; F6 owns that transition
from our events. `AuditEvent` is emitted for every outbound write, inbound read, credential use and
DLQ action, with `resource_type` `export_job|patient_link|connector_credential`.
`external_ref` format is `<target>:<resource_type>/<id>[@version]`, for example
`fhir:DocumentReference/abc123`.

## 5) Data model additions (feature-local only)

All tables carry `tenant_id` and use Postgres RLS. PHI columns are encrypted through F9.
- `connector_connections` `{connection_id, tenant_id, location_id?, target, display_name, base_url,
  env: sandbox|production, auth_type, status, capabilities_json, created_at, last_health_at}`
- `connector_credentials` `{credential_id, connection_id, kind, ciphertext, dek_ref, expires_at, rotated_at}`
- `export_job_ext` `{export_id PK/FK, tenant_id, idempotency_key UNIQUE, connection_id, bundle_uri
  (encrypted S3), next_attempt_at, last_error_class, dlq_at?, agent_id?}`
- `export_attempts` `{export_id, attempt_no, started_at, finished_at, http_status, error_class, vendor_request_id}`
- `patient_links` `{patient_ref, tenant_id, connection_id, external_patient_id, mrn?, match_method:
  exact_id|demographic|manual, verified_by?, last_synced_at}`
- `schedule_slots` `{slot_id, tenant_id, connection_id, external_appt_id, patient_ref, clinician_ext_id,
  start_at, visit_type_ext, status}`
- `bridge_agents` `{agent_id, tenant_id, location_id, cert_fingerprint, version, pms, pms_version,
  last_seen_at, status}`
- `clinician_links` `{clinician_id, connection_id, external_provider_id}` (needed to attribute the author)

`patient_ref` stays opaque to other services. Internally it is `pt_<ulid>`, linked to one or more
external IDs through `patient_links`.

## 6) Connector matrix

Facts marked (U) are uncertain and must be checked with the vendor before the milestone starts.

| Target | Protocol | Auth | What we can write | Partnership needed? | Priority |
|---|---|---|---|---|---|
| PDF / clipboard | local render | n/a | Full note, every specialty | No | P0 (M1) |
| Generic FHIR R4 (HAPI/Medplum for dev) | REST FHIR R4 | SMART backend services (JWT client assertion) or SMART EHR launch | DocumentReference (base64 text/PDF, `context.encounter`), Composition + Bundle, Condition, Procedure, Observation | No | P0 (M2) |
| Epic | FHIR R4 + SMART | SMART EHR launch (user) / backend | DocumentReference.Create for clinical notes is offered (note types limited by the org's config); Condition/Observation writes are limited (U) | Yes: Epic Showroom/Connection Hub listing + each customer's approval; Vendor Services sandbox | P1 (M6) |
| Oracle Health (Cerner) | FHIR R4 Millennium | SMART | DocumentReference write is supported (U on scope per client); others read-mostly | Code Console registration; production needs client sign-off | P1 (M6) |
| athenahealth | athenaOne REST API + FHIR R4 | OAuth2 client credentials | Encounter documents and clinical notes through proprietary endpoints (U exact endpoints) | Marketplace partner program, preview sandbox | P2 |
| ModMed EMA (derm) | ModMed FHIR R4 API, proprietary partner API (U) | OAuth2 | The public FHIR API is largely read (ONC g(10)). Writing notes or documents probably needs the partner API (U) | Yes: ModMed partner/Marketplace agreement | P1 (M6). Fallback: PDF upload plus clipboard |
| WebPT | Partner API (U, no open public API known) | API key/OAuth via partnership | Possibly document upload or note push (U) | Yes | P2. Clipboard/PDF until then |
| Raintree | Raintree API (REST, U on write scope) | OAuth2/API key (U) | Documents, maybe flowsheet values (U) | Yes (partner) | P2 |
| Prompt Health | API by partnership (U) | U | U | Yes | P3 |
| Open Dental | Open Dental API (REST; cloud via eConnector, or local API service) | Developer key + per-customer key | ProcNotes, ProcedureLogs (CDT with tooth/surface, TP or completed), Commlogs, Documents upload, Patients/Appointments read | Developer registration with Open Dental; per-customer API fee (U amount) | P0/P1 (M3) |
| Dentrix G-series (on-prem) | Dentrix Developer Program API (local) via bridge | Program-issued keys | Mostly read through the DB/API; writing clinical notes or chart entries is restricted (U) | Yes: Henry Schein One developer program (paid, approval) | P2 (M7) |
| Dentrix Ascend (cloud) | Ascend API (REST) | OAuth2 via partner | Clinical notes, possibly procedures (U) | Yes: HS1 partner program | P2 (M7) |
| Eaglesoft (on-prem) | Patterson Innovation Connection API, local DB via bridge | Partner keys | Clinical notes possible through the partner API (U). Direct DB writes are forbidden | Yes: Patterson partner program | P3 (M7) |
| HL7 v2 MDM^T02 | MLLP over VPN or bridge, or SFTP drop | Network trust/mTLS | Document notification with an embedded document, ORU as an option | No, but site interface work is needed | P1 (M5) |

**Recommended first three connectors (after the PDF/clipboard floor):** (1) **Generic FHIR R4**:
one build serves sandbox testing, smaller FHIR-native EHRs, and is the base for Epic/Oracle/ModMed
FHIR. (2) **Open Dental**: the dental PMS with the most open write API, no restrictive partnership, and
it proves the bridge and structured tooth chart. (3) **HL7 v2 MDM**: a universal route into
hospital and enterprise interface engines while vendor partnerships are pending.

Structured field mapping:
- **Tooth chart → PMS:** a pack `tooth` field `{tooth (Universal/FDI per pack), surfaces[MODBLI],
  condition|cdt_code, status: existing|planned|completed}` becomes Open Dental `procedurelogs`
  (`ProcStatus` TP/C/EO, `ToothNum`, `Surf`) and `procnotes`. The numbering system is converted from
  pack metadata. Perio charting values go out as Documents or text only, never as perio-exam writes,
  until the vendor confirms support.
- **PT flowsheet:** `measurement`/`table` fields (ROM degrees with side/joint/motion, MMT grade, pain NRS,
  outcome scores such as LEFS/ODI) become FHIR Observation with LOINC where the pack supplies it,
  otherwise a pack-local code system. Vendor flowsheet writes are a per-target capability flag.
- **Derm:** `body_site` becomes Condition/Procedure `bodySite` with SNOMED CT plus laterality. Lesion
  measurements become Observation components. Photos are out of scope for v1.

## 7) Implementation milestones

**M1: Core gateway + SDK + universal fallbacks** (3 wks)
Tasks: dispatcher, ExportJob store, idempotency key, retry/backoff, circuit breaker, DLQ plus replay
API, AuditEvent hooks, connector SDK with contract-test kit, mapping engine v0 (narrative-only bundle),
PDF and clipboard connectors.
AC: a `note.signed`/`export.requested` round trip yields a PDF in S3 and `export.completed`; a duplicate
request causes no second job; a forced 503 retries 8 times, then lands in DLQ and replays successfully;
every step is audited.

**M2: FHIR R4 connector + SMART** (3 wks)
Tasks: SMART backend services and EHR launch (PKCE), DocumentReference (text/plain and PDF) plus
optional Composition Bundle; Condition/Procedure/Observation emitted from coded entries;
conditional create (`If-None-Exist` on identifier = idempotency key).
AC: passes against HAPI and Medplum, plus the Epic and Oracle public sandboxes for DocumentReference;
resources validate against US Core profiles; a re-export with the same hash creates nothing.

**M3: On-prem bridge agent + Open Dental** (4 wks)
Tasks: relay, agent (pairing, mTLS, outbox, heartbeat, signed auto-update), Open Dental plugin
(cloud API and local), tooth-chart mapping, procnote and commlog writes.
AC: the agent behind NAT with no inbound ports completes an export; a 2h offline outage drains
afterwards; a dentistry note with 3 teeth produces correct ProcedureLogs in the Open Dental demo DB;
the agent upgrades without losing jobs.

**M4: Inbound demographics + schedule** (2 wks)
Tasks: FHIR Patient/Appointment/Schedule read, Open Dental appointments/patients, PatientLink matching
(exact ID first, then deterministic demographic match plus manual confirm), schedule API for F1/F6.
AC: today's schedule shows within 5 min of a change; no automatic link on an ambiguous match;
every lookup is audited.

**M5: HL7 v2 MDM** (2 wks)
Tasks: MDM^T02 builder (TXA, OBX with ED PDF), MLLP client (cloud over VPN, or through the bridge),
ACK handling (AA/AE/AR mapped to retry classes).
AC: an ACK round trip works with Mirth/NextGen Connect; AE retries, AR goes to DLQ.

**M6: Vendor EHR certifications: Epic, Oracle Health, ModMed** (6–10 wks, partnership-gated)
Tasks: app registrations, security questionnaires, Showroom/Code Console listing, ModMed partner
API connector, per-customer onboarding runbook.
AC: one pilot site per vendor exports to production with vendor approval on file.

**M7: Dentrix (G and Ascend), Eaglesoft, PT vendors (WebPT, Raintree)** (partnership-gated)
Tasks: bridge plugins and cloud connectors per approved API, capability flags, clipboard
"paste order" profiles for each vendor while waiting.
AC: each connector passes the SDK contract kit plus a vendor sandbox run; the fallback profile is
validated by a pilot clinic.

**M8: Hardening** (2 wks)
Tasks: load test (500 exports/min), chaos (vendor 429/5xx, agent flapping), credential rotation,
runbooks, SLO dashboards (p95 export latency under 60s cloud and under 5 min bridge; under 0.5%
dead-lettered).
AC: SLOs met in staging; F9 security review signed off.

## 8) Testing strategy

- **Unit:** mapping engine golden tests per pack (sample SignedNote to expected bundle/FHIR JSON/HL7
  text); tooth numbering conversions; error classification tables per connector.
- **Contract kit:** every connector runs the same suite (idempotent re-export, auth expiry, 429 with
  Retry-After, 5xx, malformed response, partial success).
- **Recorded fixtures** (VCR-style, scrubbed synthetic PHI) for vendor APIs; nightly live runs
  against sandboxes: HAPI/Medplum in docker, Epic/Oracle public sandboxes, Open Dental demo DB in a
  Windows CI runner, Mirth in docker.
- **FHIR validation:** HL7 validator CLI with US Core IG in CI.
- **Bridge:** Windows VM e2e (NAT, offline/online, upgrade mid-job, cert revocation).
- **Synthetic data only** (Synthea patients); no real PHI in any non-production environment.
- **Audit assertions:** each test checks the expected AuditEvents.

## 9) Risks & open questions

Risks:
1. **Partnership gating and write limits:** ModMed, WebPT, Dentrix, Eaglesoft and Epic may refuse or
   limit write access, take months, or charge. Mitigation: the PDF/clipboard/HL7 floor ships first,
   with partnership applications in M1.
2. **Wrong-patient writes:** patient-matching errors are a safety event. Mitigation: never auto-link
   on demographic-only matches; carry the external patient ID from the schedule or SMART context;
   a pre-write identity check (name+DOB) against the target.
3. **On-prem bridge operations:** Windows variety, antivirus, PMS version drift, customer IT.
   Mitigation: signed single binary, version matrix, remote diagnostics with no PHI.
4. Vendor rate limits and per-call or per-customer fees (Open Dental API fee, U) affect unit economics.
5. Duplicate notes when the vendor lacks idempotency. Mitigation: `lookup_existing` by embedded marker.

Open questions:
- Addenda and amended notes: does a changed `content_hash` re-export as a new version
  (DocumentReference `relatesTo: replaces`) or as an addendum? This needs a contract decision (§11).
- Can export run per section for partial targets (codes to one system, narrative to another), or only
  one target per job?
- Who triggers `export.requested`: F6 on sign, auto per tenant policy, or both?
- The exact write scopes of the ModMed partner API, WebPT, Raintree, Prompt, Dentrix and Eaglesoft
  are unverified.
- Is a BAA needed with each vendor or with the clinic only? (F9/legal)

## 10) Dependencies

- **F1 capture:** consumes our schedule API to start Encounters with `patient_ref`; SMART launch context
  is handed to F1/F6.
- **F2 ASR:** none directly.
- **F3 note generation:** none directly (we consume SignedNote only), though narrative section ids must
  be stable.
- **F4 template framework:** `TemplateDefinition.output_mappings` schema; field types (`tooth`,
  `body_site`, `measurement`, `table`) must carry structured value shapes that we can map.
- **F5 specialty packs:** must ship `export_mappings` per target (see the handback list): LOINC note
  type, section to LOINC section codes, field to FHIR path/code, tooth numbering system, CDT/SNOMED
  bindings, PT flowsheet LOINC, clipboard paste-order per vendor.
- **F6 clinician review UI:** emits `export.requested` and shows job status, DLQ and patient-link
  confirmation through our admin API; owns the Encounter `exported` transition.
- **F7 coding assist:** `final_codes` provide ICD-10/CPT/CDT for Condition/Procedure/procedurelogs.
- **F9 security/compliance:** KMS/DEKs for credentials, AuditEvent sink, RLS, bridge code-signing,
  vendor security questionnaires, BAAs.

## 11) Contract change requests

1. **ExportJob:** add `tenant_id`, `encounter_id`, `idempotency_key`, `created_at`, `updated_at`,
   `connection_id`, and define the `status` enum
   (`queued|in_progress|awaiting_agent|succeeded|failed|dead_lettered|needs_attention`).
2. **`export.requested` payload:** define it as `{tenant_id, note_id, content_hash, targets:[target] |
   "tenant_default", requested_by, reason: "sign"|"retry"|"amendment"}`.
3. **SignedNote versioning:** add `supersedes_note_id?` (or `version`) so amended notes re-export as
   replacements or addenda rather than duplicates.
4. **New events:** `schedule.synced` `{tenant_id, connection_id, date, slot_count}` and
   `patient.linked` `{tenant_id, patient_ref, target, match_method}` for F1/F6 consumption.
5. **Encounter:** add optional `external_context {target, external_encounter_id, external_appt_id}`
   so SMART launch and scheduled appointments can attach notes to the right EHR encounter.
