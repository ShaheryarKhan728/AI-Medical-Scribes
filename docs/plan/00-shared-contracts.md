# Shared Contracts (Orchestrator-owned)

Product: **Specialty-Specific AI Medical Scribe** — ambient listening that turns a clinician–patient
conversation into a specialty-specific EHR note (dermatology, physical therapy, dentistry first).

This file is owned by the orchestrator. Every feature plan must consume/produce these contracts
and must NOT redefine them. If a feature needs a change, it lists it under "Contract change requests"
in its own plan; the orchestrator decides.

## Baseline stack (assumption, greenfield repo)
- Backend: Python 3.12, FastAPI, Pydantic v2, Postgres 16, Redis (queues/pubsub), S3-compatible object storage.
- Frontend: TypeScript, React (web) + React Native/Expo (mobile capture app).
- LLM: Claude API (default `claude-opus-5-5` for note generation, `claude-haiku-5-5` for cheap classification).
- Interop: HL7 FHIR R4; vendor APIs where FHIR is absent.
- Monorepo layout: `services/<name>`, `apps/<name>`, `packages/<name>` (shared libs), `specialties/<pack>`.

## Pipeline (event-driven)
```
capture ──AudioChunk──▶ asr ──TranscriptSegment──▶ note-gen ──DraftNote──▶ review ──SignedNote──▶ ehr-gateway
                                   ▲                    ▲                        │
                          specialty pack vocab   TemplateDefinition         coding-assist (suggestions)
                                                  (template framework)
compliance/audit wraps every step (AuditEvent)
```

## Canonical objects (JSON / Pydantic; field names are binding)
- **Encounter** `{encounter_id, tenant_id, clinician_id, patient_ref, specialty: "dermatology"|"physical_therapy"|"dentistry"|string, visit_type, template_id, status: "capturing"|"transcribing"|"drafting"|"in_review"|"signed"|"exported"|"failed", consent_id, started_at, ended_at}`
- **ConsentRecord** `{consent_id, encounter_id, method: "verbal"|"written"|"digital", captured_by, captured_at, scope: ["recording","ai_processing","retention"]}`
- **AudioChunk** `{encounter_id, seq, codec: "opus", sample_rate: 16000, duration_ms, storage_uri, sha256}`
- **TranscriptSegment** `{encounter_id, segment_id, speaker: "clinician"|"patient"|"other"|"unknown", start_ms, end_ms, text, confidence, is_final}`
- **TemplateDefinition** `{template_id, specialty, version (semver), title, sections: [Section], output_mappings: {fhir?, vendor?}}`
  - **Section** `{section_id, title, fields: [Field], narrative: bool}`
  - **Field** `{field_id, type: "text"|"enum"|"multi_enum"|"number"|"measurement"|"date"|"body_site"|"tooth"|"code"|"table"|"bool", required, units?, options?, extraction_hint, validation?}`
- **DraftNote** `{note_id, encounter_id, template_id, template_version, fields: {field_id: FieldValue}, narrative_sections: {section_id: text}, generated_by: {model, prompt_version}, created_at}`
  - **FieldValue** `{value, confidence, evidence: [{segment_id, start_ms, end_ms, quote}], status: "extracted"|"inferred"|"missing"|"clinician_edited"}`
- **CodeSuggestion** `{note_id, system: "ICD-10-CM"|"CPT"|"CDT"|"HCPCS", code, description, rationale, evidence, confidence, accepted: bool|null}`
- **SignedNote** `DraftNote + {signed_by, signed_at, attestation_text, final_codes: [CodeSuggestion], content_hash}`
- **ExportJob** `{export_id, note_id, target: "fhir"|"open_dental"|"dentrix"|"modmed_ema"|"webpt"|"pdf"|..., status, attempts, external_ref, error}`
- **AuditEvent** `{event_id, tenant_id, actor, action, resource_type, resource_id, at, ip, details}`

## Events (Redis Streams / later Kafka)
`encounter.started`, `audio.chunk_stored`, `encounter.capture_ended`, `transcript.segment`, `transcript.completed`,
`note.drafted`, `note.updated`, `codes.suggested`, `note.signed`, `export.requested`, `export.completed`, `export.failed`.

## Cross-cutting rules
- All PHI encrypted at rest (KMS envelope) and in transit (TLS 1.2+). Every read/write emits an AuditEvent.
- Every generated value carries evidence back to transcript segments (no unsupported claims).
- Multi-tenant: every row carries `tenant_id`; row-level security in Postgres.
- Specialty logic lives in **specialty packs**, never hard-coded in core services.

---

## v1.1 — Orchestrator decisions on Contract Change Requests (CCRs)

All nine feature plans raised CCRs. Decisions below are binding and supersede any feature-local workaround.
All additions are **optional fields** unless stated, so v1.0 producers stay valid.

### Encounter
- ACCEPT `external_context` (F8: schedule/appointment ids), `sensitivity_flags[]` (F9: minor, part2, behavioral), `payer_profile_ref` (F7), `episode_id` (F5: PT plan-of-care / derm lesion follow-up / dental treatment-plan episode; replaces `prior_note_refs`).
- **Status ownership** (open question from F2): the service that emits the event owns the transition.
  F1 → `capturing`; F2 sets `transcribing` on first `audio.chunk_stored` it processes; F3 → `drafting`→`in_review`; F6 → `signed`; F8 → `exported`; any service may set `failed` with a reason.

### ConsentRecord (F1 + F9 merged)
- ACCEPT `jurisdiction`, `participants[]`, `revoked_at`; ADD scope value `deidentified_research`.
- NEW event `consent.revoked`. F3/F2 must fail closed if `ai_processing` is not in scope or consent is revoked.

### AudioChunk / capture
- ACCEPT `tenant_id`, `device_id`, `start_ms` (offset from encounter start).
- DEFINE `encounter.capture_ended` payload: `{encounter_id, device_ids[], total_chunks, total_duration_ms, pause_gaps[], incomplete: bool}`.

### TranscriptSegment (F2)
- ACCEPT `speaker_label` (diarization cluster id) and `speaker_role_detail` (`hygienist`|`assistant`|`caregiver`|`interpreter`|...); `speaker` enum unchanged.
- ACCEPT `revision` (int) and `supersedes` (segment_id). Consumers treat highest revision as authoritative; evidence pointers store `(segment_id, revision)`.
- ACCEPT optional `raw_text` and `words[]` timings.
- DEFINE `transcript.completed` payload: `{encounter_id, segment_count, final_revision_map_hash, asr_provider, duration_ms}`; it fires only after all segments are final.

### Template / Field (F3 + F4 + F5 + F6 merged)
- ACCEPT optional Field keys: `label`, `help`, `default`, `visible_if`, `required_if`, `computed` (expression), `carry_forward` (bool), `allow_inferred` (bool, default false), `ui: {widget, density_hints}` (F6 `Field.ui` == F4 `widget`; one key: `ui.widget`).
- ACCEPT `table` fields carry typed `columns: [Field]` (repeating groups). **REJECT `grid` type** for now: perio chart = table with fixed rows (teeth) × typed columns; revisit if F5 M-dental proves it insufficient.
- ACCEPT new Field.type `attachment` (derm photos; stores a reference, never inline bytes).
- ACCEPT TemplateDefinition `rules[]` (completeness/validation incl. `severity: block|warn`), `status`, `pack`.
- ACCEPT events `template.published`, `template.deprecated`.

### DraftNote / FieldValue (F3 + F6 + F7)
- ACCEPT `DraftNote.revision` (int, monotonic) and `content_hash` = SHA-256 over RFC 8785 (JCS) canonical JSON. Used by F6 optimistic concurrency and F7 staleness checks.
- ACCEPT `FieldValue.attribution` (`patient_reported`|`clinician_observed`|`other`) and `FieldValue.assertion` (`present`|`negated`|`uncertain`|`historical`).
- ACCEPT `DraftNote.narrative_evidence: {section_id: [evidence]}` and `DraftNote.warnings[]`.
- NEW event `note.regenerate_requested {note_id, section_id?, field_ids?}` (F6 → F3).

### Signing & amendments (F6 NoteAddendum + F8 supersedes merged)
- One mechanism: SignedNote gains `version` (int) and `supersedes_note_id`. An addendum/amendment produces a **new SignedNote version** with `amendment_reason`; the original is immutable.
- NEW event `note.amended`. F8 exports amendments as replacements where the target supports it (FHIR `relatesTo: replaces`), else as a new document referencing the original.

### CodeSuggestion (F5 + F6 + F7 merged)
- ACCEPT `suggestion_id`, `modifiers[]`, `units`, `linked_dx[]`, `qualifiers: {tooth, surfaces[], quadrant, body_site}`, `source: rule|llm|hybrid`, `code_set_version`, `status: suggested|accepted|rejected|superseded`, `decision_reason`. `accepted` (bool|null) kept as derived from `status` for v1.0 compat.
- `codes.suggested` carries `run_id`, `note_revision`, `gaps[]`. NEW event `codes.decided`.

### ExportJob (F8)
- ACCEPT `tenant_id`, `encounter_id`, `idempotency_key` (= `note_id:version:target`), `connection_id`, `created_at/updated_at`; status enum `queued|running|succeeded|failed|dead_lettered|cancelled`.
- DEFINE `export.requested` payload `{export_id, note_id, note_version, target, connection_id}`.
- NEW events `schedule.synced`, `patient.linked`.

### AuditEvent (F9)
- ACCEPT `outcome` (`success`|`denied`|`error`), `purpose_of_use`.
- NEW events `retention.purged`, `breakglass.granted`.

### New cross-cutting rule (F9 CCR-5)
- **No PHI text in AuditEvent.details, application logs, traces, metrics labels, or event payloads.** Events carry ids only; consumers fetch content via authorized APIs.

### Specialty pack layout (resolves F2/F4/F6/F7 overlap)
`specialties/<pack>/pack.yaml` (F4 manifest) is the **single entry point**. Feature-owned sub-schemas are referenced from it, never discovered independently:
| Manifest key | Directory | Schema owner |
|---|---|---|
| `templates[]`, `rules`, `fragments` | `templates/` | F4 |
| `vocab[]` + `asr` | `asr/` (hotwords, lexicon, normalization, noise/role cues) | F2 |
| `prompts[]` | `prompts/` | F3 |
| `ui_widgets[]` | `widgets/` (replaces F6's standalone `widgets.manifest.json`) | F6 |
| `code_mappings[]` | `coding/` (field_map, site_groups, rules, dx_hints, gaps, payer_defaults) | F7 |
| `export_mappings[]` | `export/<target>.yaml` (LOINC, SNOMED, FHIR paths, CDT bindings) | F8 |
| `capture` (noise presets, dictation mode) | `capture/` | F1 |
| golden tests | `tests/` | F5 (consumed by F2/F3/F7 harnesses) |
