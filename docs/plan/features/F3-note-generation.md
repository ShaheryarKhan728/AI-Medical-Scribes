# F3 — Clinical Note Generation Engine

Owner: note-gen service team. Binding contracts: `docs/plan/00-shared-contracts.md`.
Service: `services/note-gen`. Consumes `transcript.completed`, produces `note.drafted` / `note.updated`.

## 1. Goal & user stories

**Goal:** Turn a finished encounter transcript plus the encounter's `TemplateDefinition` into a
`DraftNote` whose every field value and narrative sentence is traceable to transcript evidence,
with honest per-field confidence and status, within a set cost and latency budget.

User stories:
- As a **dermatologist**, when I end a visit I get a draft note within ~60 s where lesion site,
  morphology, size and plan are filled in, each with a clickable quote from the conversation.
- As a **physical therapist**, values like ROM degrees, pain scores, and HEP exercises are kept apart
  as *patient-reported* (subjective) versus *clinician-measured* (objective).
- As a **dentist**, tooth numbers and surfaces dictated during the exam fill the charting fields, and
  fields nobody mentioned show as `missing`. They are never guessed.
- As a **clinician reviewer (F6)**, I can ask for one section ("Assessment") to be regenerated with an
  instruction ("more concise"). The other sections and my edits stay as they are.
- As a **specialty pack author (F5)**, I can add specialty prompt fragments (terminology, phrasing
  rules, few-shot examples) without changing core code, and the eval harness tells me whether
  quality went up or down.
- As a **compliance officer (F9)**, I can see which model and prompt version produced each note, and
  confirm that unsupported claims are rejected before a clinician sees them.

## 2. Scope / non-goals

In scope:
- Event consumer for `transcript.completed`. It loads the transcript segments, the `Encounter` and the `TemplateDefinition`.
- A multi-pass LLM pipeline (facts → fields → narrative → verification) on the Claude API.
- A JSON-schema compiler: `TemplateDefinition` → strict output schema for the Claude API.
- Per-field confidence and status, handling of chit-chat, negation and attribution.
- Single-section regeneration API.
- A prompt registry with versioning, loading specialty prompt fragments from packs.
- Chunking for long transcripts.
- An evaluation harness, cost and latency budgets, and a prompt-caching strategy.

Non-goals:
- Template schema design or the template editor (F4).
- Specialty content: templates, vocab, fragments, golden transcripts (F5 authors them; F3 defines their format and runs them).
- Review UI (F6). ICD/CPT/CDT coding (F7). ASR and diarization quality (F2). EHR export (F8).
- Live, mid-encounter note drafting. Post-encounter only in v1. Streaming partial notes is in §8.

## 3. Architecture & components

```
services/note-gen/
  app/
    consumer.py          # Redis Streams consumer group for transcript.completed (idempotent by encounter_id+transcript hash)
    api.py               # FastAPI: POST /notes/{note_id}/sections/{section_id}:regenerate, POST /encounters/{id}/notes:generate (manual retry), GET /notes/{id}/generation-runs
    orchestrator.py      # runs the pass DAG, retries, budget enforcement, persistence, event emission
  pipeline/
    preprocess.py        # segment normalisation, segment-id indexing, chit-chat tagging (Haiku), chunk planner
    pass1_facts.py       # clinical fact extraction with evidence spans + assertion attributes
    pass2_fields.py      # template field filling from facts (schema-constrained)
    pass3_narrative.py   # narrative sections (Section.narrative == true) with inline evidence markers
    pass4_verify.py      # deterministic evidence checks + LLM entailment verification; demotes/rejects
    regenerate.py        # single-section regeneration path (re-runs pass 3/2 for one section + pass 4)
  schema/
    compiler.py          # TemplateDefinition -> JSON Schema (strict, additionalProperties:false) per pass
    validators.py        # Field.type/units/options/validation checks (enum membership, tooth notation, numeric ranges)
  prompts/
    registry.py          # PromptBundle resolution: core version + specialty fragment version -> prompt_version string
    core/v{N}/*.md       # core system prompts per pass (frozen, versioned, content-hashed)
  llm/
    client.py            # Anthropic SDK wrapper: streaming, structured outputs, cache_control placement, fallbacks, retries, usage metering
    budget.py            # token/cost/latency ceilings per encounter and per tenant
  eval/
    harness.py           # golden-set runner (CLI + CI job), uses Message Batches for cost
    metrics.py           # field P/R/F1, hallucination rate, evidence validity, attribution accuracy, narrative faithfulness
    judges/              # LLM-judge rubrics (Opus) for narrative faithfulness/completeness
  tests/
packages/scribe-contracts/   # (shared, not owned) Pydantic models for canonical objects — imported, not redefined
```

**Models.** Passes 1–4 run on `claude-opus-5-5` with adaptive thinking. Effort is set explicitly:
`medium` for passes 1–2, `low` for pass 3, `high` for pass 4 entailment. All of these get tuned by evals.
Chit-chat tagging and chunk-boundary detection run on `claude-haiku-5-5`. Every Opus call has
server-side refusal `fallbacks: "default"` and checks `stop_reason`. Structured output comes from
`output_config.format` (JSON schema) or `strict: true` tools. We do not use forced `tool_choice`,
because Opus 5.5 rejects it, and we do not use assistant prefill. Long calls stream and read the
result with `get_final_message()`.

**Pipeline detail**
1. **Preprocess.** Drop non-final segments. Give each segment a stable short alias (`S0042`) that
   maps back to `segment_id`. Haiku tags each segment as `clinical | social | logistics | other`.
   Non-clinical segments stay in context, compressed, but cannot be cited as evidence.
   Speaker labels come from F2. Segments marked `unknown` lower attribution confidence.
2. **Pass 1, fact extraction.** Output is `ClinicalFact[] {fact_id, concept, value, unit?, body_site?,
   assertion: present|absent|possible|historical|family, attribution: patient_reported|clinician_observed|
   clinician_measured|clinician_plan, evidence:[segment alias + verbatim quote]}`.
   The prompt is the core instructions, the specialty fragment, the template field catalog
   (field_id + extraction_hint) and the transcript. Negations ("no itching") become
   `assertion=absent` facts. They are not dropped.
3. **Pass 2, field filling.** Facts plus the template go in, and the schema-constrained output is
   `{field_id: {value, fact_ids[], status, self_confidence}}`. Evidence is not re-quoted here: it
   is inherited from facts, which removes a second place to hallucinate. `inferred` is allowed
   only when the template field permits it (an F4 `Field.validation` flag, see §10), e.g. a
   laterality derived from a body site.
4. **Pass 3, narrative.** Each `narrative: true` section is written from the facts and the filled
   fields only. The model gets no free transcript access beyond the cited facts. Every sentence
   carries `[F12,F15]` fact markers, which are stripped for display and kept as evidence.
5. **Pass 4, verification.**
   - (a) Deterministic checks: each quote is a verbatim, whitespace-normalised substring of the
     cited segment. The segment is clinical. Value type, units and enum pass validation. Numbers
     in the value appear in the quote, or a unit conversion is recorded.
   - (b) LLM entailment: a batched check "does the evidence support value V with attribution A?"
     that returns `supported | partial | unsupported`.
   - Outcomes: unsupported field → `status=missing`, value null, reason logged. Partial →
     confidence capped at 0.5. Unsupported narrative sentence → removed and the section re-written
     once. If it still fails, the section is flagged.
6. **Confidence.** Calibrated score = f(self_confidence, entailment verdict, ASR segment confidence,
   speaker certainty, number of corroborating facts). Calibration uses isotonic regression fitted
   on the eval set, one calibrator per specialty.
7. **Chunking.** Transcripts above ~60k tokens, or above 90 minutes, go through the chunk planner,
   which splits at topic or silence boundaries with 2-segment overlap. Pass 1 runs per chunk in
   parallel and facts are de-duplicated by (concept, body_site, value). Passes 2–4 run once over
   the merged fact list, which stays small. Context is 1M tokens, so chunking is about latency and
   attention quality, not a hard limit.

**Prompt-caching strategy.** Request order is `tools → system → messages`.
- Breakpoint 1: core pass system prompt (frozen per prompt_version).
- Breakpoint 2: specialty fragment plus template field catalog. These are stable per
  (tenant, template_version).
- Breakpoint 3: the transcript block. Passes 1, 2 and 4 share an identical transcript prefix, so
  later passes and section regenerations read it from cache.
- Volatile content goes after the last breakpoint: encounter metadata, regeneration instruction.
- No timestamps or unsorted JSON in prefixes. Field catalog keys are sorted.
- Monitor `cache_read_input_tokens`. CI asserts a cache hit on the second pass of an eval run.

**Budgets (v1 targets, enforced in `budget.py`).** For a 20-minute visit (~4k transcript tokens):
p50 end-to-end ≤ 45 s and p95 ≤ 90 s, measured from `transcript.completed` to `note.drafted`.
Cost ≤ $0.15 per note. Hard ceiling $0.60 per note: abort with a partial draft and a flag.
Section regeneration: p95 ≤ 15 s. Every run's usage (input, cache-read, cache-write and output
tokens), cost and latency per pass go to `generation_runs`, and per-tenant daily spend gets alerts.

## 4. Contracts consumed / produced

Consumed:
- Event `transcript.completed`: reads all `TranscriptSegment`s for the encounter, final only.
- `Encounter`: `specialty`, `visit_type`, `template_id`, `tenant_id`, `status`. F3 sets status
  `drafting` on start and `in_review` after `note.drafted`, or `failed`.
- `TemplateDefinition`, with `Section` and `Field` (from F4's registry, version pinned at encounter start).
- `ConsentRecord`: requires `ai_processing` in scope before any LLM call. Otherwise fail closed and emit an AuditEvent.
- Specialty pack artifacts (F5): prompt fragments and golden sets, in the format defined in M3/M6. These are pack files, not a canonical object.

Produced:
- `DraftNote` with `FieldValue` entries (status `extracted|inferred|missing`, never `clinician_edited`).
  `generated_by = {model, prompt_version}`, where `prompt_version` = `core@<semver>+<pack>@<semver>+<content-hash8>`.
- Event `note.drafted` (first draft). Event `note.updated` for section regeneration, with the
  changed section ids in the payload.
- `AuditEvent` for every transcript read, LLM call (actor = `service:note-gen`, details = run_id,
  model, token counts, no PHI), and draft write.

## 5. Data model additions (feature-local)

All tables carry `tenant_id` with RLS. PHI columns are KMS-envelope encrypted.
- `generation_runs` `{run_id, tenant_id, encounter_id, note_id, kind: initial|regenerate_section|manual_retry,
  section_id?, prompt_version, model, status, started_at, finished_at, cost_usd, tokens_json, latency_ms_json, error}`
- `clinical_facts` `{fact_id, run_id, tenant_id, concept, value_json, assertion, attribution, evidence_json, chunk_idx}` (encrypted, retained with the note)
- `verification_results` `{run_id, target_kind: field|sentence, target_id, verdict, reason, demoted: bool}`
- `field_attribution` `{note_id, field_id, attribution, assertion}`: held locally until CR-1 is decided.
- `prompt_bundles` `{prompt_version, core_version, pack_id, pack_version, content_hash, created_at, eval_report_uri}`
- `eval_runs` `{eval_run_id, prompt_version, model, dataset_version, metrics_json, passed_gates: bool}`.
  Stored in a non-PHI eval schema, because golden sets are synthetic or de-identified.

## 6. Implementation milestones

**M1: Skeleton and single-pass baseline (week 1–2)**
- Scaffold `services/note-gen`, the consumer group, idempotency key, and `generation_runs`.
- `llm/client.py`: streaming, structured outputs, refusal fallback, retries on 429/5xx, usage metering.
- `schema/compiler.py`: maps each Field.type to a JSON Schema fragment (enum, multi_enum, measurement `{value, unit}`, tooth, body_site, table).
- A single pass that produces a valid `DraftNote` from a hard-coded test template.
- AC: a synthetic derm transcript yields a schema-valid `DraftNote` and `note.drafted` is emitted.
  Replaying the same event does not create a duplicate. The consent check fails closed.

**M2: Multi-pass pipeline with evidence (week 3–4)**
- Passes 1–3, segment aliasing, attribution and negation handling, chit-chat tagging with Haiku.
- Pass 4 deterministic verification only.
- AC: every non-missing FieldValue has ≥1 evidence entry whose quote is a verbatim substring of
  its segment (100%, enforced in code). Negated findings never fill a "present" field. Content
  tagged social is never cited.

**M3: Prompt registry and specialty fragments (week 4–5)**
- Define the fragment format: `specialties/<pack>/prompts/{facts,fields,narrative,verify}.md` and `examples/*.json`,
  plus a manifest with semver. Hash-pin the fragments and compose `prompt_version`.
- Lay out the prompt cache breakpoints and add the cache-hit assertion.
- AC: changing a fragment changes `prompt_version`. No core code changes are needed to add a pack.
  Cache reads are > 0 on passes 2–4.

**M4: Eval harness v1 (week 5–6)**
- Golden format: `{transcript segments, template_id@version, expected fields (value, status, attribution), expected narrative key points}`.
- Metrics: field precision, recall and F1 per specialty. Hallucination rate (non-missing values with
  no supporting evidence, judged by a human-labelled reference plus an Opus judge). Evidence
  validity. Attribution accuracy. Negation error rate. Narrative faithfulness and completeness
  from the judge. Cost and latency.
- Runs through the Message Batches API. A CI gate on prompt or pack changes blocks a merge when
  the hallucination rate goes up or F1 falls by more than 2 pts.
- AC: the harness runs against ≥20 goldens per launch specialty and stores a report linked to `prompt_bundles`.

**M5: LLM verification and confidence calibration (week 6–7)**
- Entailment pass, demotion rules, the narrative re-write loop, and isotonic calibration per specialty.
- AC: hallucination rate ≤ 1% of filled fields on the eval set. Expected calibration error ≤ 0.08.
  Recall drops by no more than 3 pts compared with M4.

**M6: Long transcripts, budgets, regeneration (week 7–8)**
- Chunk planner, parallel pass 1 and fact de-duplication. Budget enforcement and partial-draft fallback.
- `POST .../sections/{id}:regenerate` with an optional instruction. Clinician-edited fields are
  passed in read-only and never overwritten. Emits `note.updated`.
- AC: a 2-hour synthetic PT session completes under the p95 budget × 2. F1 is within 2 pts of the
  unchunked baseline. Regeneration leaves other sections byte-identical, keeps `clinician_edited`
  fields, and meets p95 ≤ 15 s.

**M7: Hardening and launch readiness (week 9)**
- Load test at 50 concurrent encounters per tenant. Rate-limit backoff. Dead-letter queue and manual retry.
- Dashboards: cost per note, latency per pass, cache hit rate, demotion rate, refusal and fallback rate.
- PHI-free logging audit with F9. Confirm the Claude API data handling terms (BAA/ZDR) with F9.
- AC: SLOs are met in the load test. Zero PHI in application logs (scanner). Runbook signed off.

## 7. Testing strategy

- **Unit tests:** the schema compiler (every Field.type), validators, quote-substring checker,
  fact de-duplication, chunk planner boundaries, prompt_version composition, budget math.
- **Contract tests:** Pydantic round-trip against `packages/scribe-contracts`, and the shape of
  `note.drafted` / `note.updated` against fixtures consumed by F6 and F7.
- **Recorded-LLM tests:** cassettes of Claude responses so the pipeline is tested
  deterministically in CI without API cost. Nightly live runs refresh them.
- **Adversarial set:** chit-chat-heavy visits, "no X / denies Y" negations, family history
  ("my mother had melanoma"), clinician hypotheticals ("if it grows we'd biopsy"), speaker
  mislabels, ASR errors in numbers ("fifteen" vs "fifty"), and conflicting statements later
  corrected in the visit.
- **Eval harness (M4):** a regression gate on every prompt, pack or model change. A monthly
  clinician-rated sample of 30 real de-identified notes per specialty, where DUA allows.
- **Load and chaos tests:** API 429/5xx injection, refusal-stop injection, and Redis consumer restarts mid-run (resume from the last completed pass).

## 8. Risks & open questions

Risks:
1. **Hallucinated or misattributed clinical facts.** Highest-severity risk. Mitigated by
   evidence-first passes, deterministic quote checks, entailment verification and CI gates.
   Residual risk is plausible inference from a real quote, e.g. wrong laterality.
2. **Upstream diarization and ASR errors (F2)** corrupt attribution (patient vs clinician) and
   numbers. F3 can only discount confidence, not fix them.
3. **Cost and latency creep** from 4 Opus passes, especially with long PT sessions and frequent
   regenerations. Mitigated by caching, effort tuning, and Haiku for cheap steps. We may need to
   merge passes 1+2 for short visits.
4. Golden-set scarcity and label quality per specialty. This depends on F5 and clinicians.
5. Model or prompt drift: a model upgrade changes behaviour. Pin the model id and re-run the eval before switching.
6. Refusal false positives on clinical content, e.g. dermatology photos of anatomy in the future,
   or medication dosages. The fallback model must be covered by the eval too.

Open questions:
- Is `inferred` allowed by default, or only per field? (See CR-2.)
- Do narrative sections need evidence in the canonical object for F6 click-through? (See CR-3.)
- Should drafts stream progressively, with fields first and narrative later, to cut perceived latency? This needs F6 input.
- Is there a BAA or ZDR in place with Anthropic, and which features does that exclude (e.g. message threads)? This is for F9.
- How are mid-visit corrections handled ("actually it's the left arm")? Current plan: the latest
  clinician statement wins and the evidence cites both segments.

## 9. Dependencies on other features

- **F1 capture:** the Encounter lifecycle and `ConsentRecord` with `ai_processing` scope.
- **F2 ASR:** final `TranscriptSegment`s with speaker labels and confidence, and a reliable
  `transcript.completed` (all segments final before it is emitted).
- **F4 template framework:** a versioned `TemplateDefinition` lookup API, `extraction_hint` quality,
  and per-field validation rules (including CR-2).
- **F5 specialty packs:** prompt fragments, few-shot examples and golden transcripts in the M3/M4 formats, plus vocab normalisation tables.
- **F6 clinician review UI:** consumes `note.drafted` / `note.updated` and calls the regenerate
  API. It shows evidence, status and confidence. It sets `clinician_edited`. F3 never writes that status.
- **F7 coding assist:** consumes `note.drafted` and may also read `clinical_facts` (assertion and
  attribution) through a read API. The format needs agreement.
- **F8 EHR gateway:** no direct dependency. Notes reach it via F6 signing.
- **F9 security/compliance:** KMS, RLS, AuditEvent sink, PHI log scanning, and vendor (Anthropic) data handling terms.

## 10. Contract change requests

- **CR-1: add optional `FieldValue.attribution`** with values
  `"patient_reported"|"clinician_observed"|"clinician_measured"|"clinician_plan"|null`, and optional
  `FieldValue.assertion` with values `"present"|"absent"|"possible"|"historical"|"family"|null`.
  Rationale: the subjective/objective distinction and negation are clinically meaningful for F6
  display and F7 coding (e.g. code nothing that is negated). Until the orchestrator decides, F3
  stores them in the local `field_attribution` table.
- **CR-2: add an optional `Field.allow_inferred: bool` (default false) to the F4 Field schema**, or
  a documented key in `Field.validation`, so templates decide where an `inferred` status is
  permitted. Otherwise F3 treats every field as `allow_inferred=false`.
- **CR-3: add optional `DraftNote.narrative_evidence: {section_id: [{sentence_idx, evidence:[...]}]}`.**
  Rationale: the cross-cutting rule "every generated value carries evidence" currently has no slot
  for narrative text.
- **CR-4: add optional `DraftNote.warnings: [{code, target_id, message}]`.** It carries budget
  abort, demoted values, chunked-processing and low-speaker-certainty flags to F6.
