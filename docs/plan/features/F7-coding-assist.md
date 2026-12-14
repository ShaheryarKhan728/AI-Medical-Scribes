# F7 — Specialty Coding Assist (ICD-10-CM, CPT, CDT, HCPCS)

Owner: F7 subagent · Status: draft plan · Binding contracts: `docs/plan/00-shared-contracts.md`

## 1. Goal & user stories

Goal: from a `DraftNote`, propose a defensible set of diagnosis and procedure codes (with modifiers, units,
tooth/surface) that the clinician reviews in F6. Every suggestion carries a rationale and transcript evidence.
Coding assist **never submits anything**; a code is only final when the clinician accepts it and signs.

- As a **dermatologist**, after I shave-biopsy one lesion and freeze 6 AKs, I see 11102, 17000 and 17003 x5,
  plus L57.0 and D48.5, and the E/M with modifier 25 only if the note shows a separately identifiable problem.
- As a **dermatologist**, when I excise a lesion and the note has no size, I get "Document excised diameter
  (lesion + narrowest margins) to select 114xx/116xx" rather than a guessed code.
- As a **physical therapist**, I see units for each timed code worked out from my documented minutes under the
  Medicare 8-minute rule (or the per-code rule for commercial payers), GP on every line, and a KX warning when
  the patient is near the annual therapy threshold.
- As a **PT**, the evaluation is suggested as 97161/97162/97163, with the complexity elements shown.
- As a **dentist**, charted restorations become CDT codes by tooth and surface count (e.g. #30 MOD posterior
  composite → D2393), and perio charting gives D4341 or D4342 for each quadrant.
- As a **compliance officer**, I can audit every suggestion, the rule or model that produced it, the code-set
  version it used, and whether the clinician accepted, edited or rejected it.
- As a **product owner**, I can measure accuracy against a gold set from certified coders before each release.

## 2. Scope / non-goals

In scope:
- `coding-assist` service that consumes `note.drafted` and `note.updated` and emits `codes.suggested`.
- A deterministic rule engine that runs declarative rules shipped in specialty packs (F5).
- LLM-based ICD-10-CM selection, limited to candidates from the code-set tables.
- Validation: code exists, is billable and effective on the date of service; laterality and 7th character;
  NCCI PTP and MUE edits; pack combination rules; dx↔procedure linkage.
- Documentation-gap prompts.
- An API to record each suggestion's accept, reject or edit.
- Code-set ingestion and versioning, plus the licensing gate.
- An offline accuracy evaluation harness.

Non-goals:
- Claim creation or submission, eligibility checks, charge capture, fee schedules, revenue optimization.
- UI. F6 renders the suggestions and gaps and captures decisions.
- Auto-accepting codes, even when confidence is high.
- Mohs surgery (17311–17315), anesthesia, inpatient/facility coding, and OT/SLP in v1. The rule engine can
  take these later through packs.
- Tracking a patient's year-to-date therapy spend. We only consume it when F8 or the clinician supplies it.

## 3. Architecture & components

```
note.drafted / note.updated ──▶ [Consumer + debounce (5s, keyed by note_id, idempotent on content hash)]
      │
      ▼
 FactExtractor ── pack coding/field_map ──▶ CodingFacts (lesions[], timed_minutes{}, teeth[], eval_elements…)
      │
      ├──▶ RuleEngine (pack coding/rules/*.yaml) ──▶ procedure codes, units, modifiers, gaps
      ├──▶ DxSelector (candidate retrieval over ICD-10-CM table + LLM tool-use) ──▶ dx codes + evidence
      ▼
 Validator (packages/codesets: existence/effective-date/billable, NCCI PTP, MUE, pack combo rules, linkage)
      ▼
 Ranker/Assembler (dedupe, dx pointers, confidence calibration) ──▶ persist ──▶ codes.suggested + AuditEvent
```

Components:
- **services/coding-assist** (FastAPI with a Redis Streams worker). It holds the consumer, pipeline, REST API
  and persistence. It is stateless per run; reruns on `note.updated` replace earlier pending suggestions, but
  suggestions the clinician has already accepted or rejected are kept and marked stale if their evidence changed.
- **packages/coding-rules**: core engine with no specialty logic. Rules are YAML, each with:
  `when` (a JSONLogic predicate over CodingFacts), `emit` (code template, units expression, modifiers),
  `requires` (facts needed, otherwise a gap), `excludes` (mutually exclusive codes), and `rationale_template`.
  The engine has a few built-in functions that packs call by name: `size_bucket`, `eight_minute_units`,
  `per_code_units`, `count_surfaces`, `site_group`.
- **packages/codesets**: versioned code tables (ICD-10-CM, CPT, CDT, HCPCS II, NCCI PTP and MUE).
  - Lookup is by `(system, code, date_of_service)`.
  - Lexical and embedding search over ICD-10-CM descriptors feeds dx candidates.
  - Licensed descriptors are served only to tenants that hold a license (§9).
- **DxSelector**:
  1. Retrieve the top ~40 ICD-10-CM candidates, using the problems/assessment fields plus the pack's
     `dx_hints` (preferred chapters and common codes).
  2. Ask `claude-opus-5-5` to choose, with a structured-output tool `select_diagnoses`:
     `[{code, segment_ids[], rationale, specificity_notes}]`.
  3. The model may only return codes from the candidate list. Anything else is dropped and logged.
  4. `claude-haiku-5-5` handles cheap triage, such as "is there a new problem?" and inputs to E/M problem
     complexity.
- **E/M scorer** (derm, and generic for future packs). It applies the 2021+ office E/M MDM table (problems,
  data, risk) to note fields and to LLM-labelled MDM elements. It suggests the **lowest** level the evidence
  supports. When total time is documented, it also computes the time-based level and shows both.
- **Gap detector**: unmet `requires`, low-specificity dx (e.g. unspecified laterality), missing E/M elements.
  Prompts are written neutrally ("If performed, document…"), never as "add X to bill more".
- **Feedback API**: F6 calls `POST /coding/suggestions/{id}/decision` with `{accepted|rejected|edited,
  replacement_code?, reason?}`. Each decision is audited and feeds the eval and monitoring datasets.
- **Eval harness** (`services/coding-assist/eval`): replays gold `DraftNote`s through the pipeline offline and
  scores the results. It runs in CI against a fixture code set and nightly against licensed tables.

## 4. Contracts consumed / produced

Consumed:
- Events `note.drafted` and `note.updated`, with their `DraftNote` fields and `FieldValue.evidence`.
- `Encounter`: `specialty`, `visit_type`, `template_id`, `started_at` (the date of service).
- `TemplateDefinition`, to resolve field types (`body_site`, `tooth`, `measurement`, `code`).
- `TranscriptSegment` (read-only, by `segment_id`), so the LLM can quote evidence.
- Specialty pack manifest `coding/` section from F5 (see §10).
- `note.signed`, to close the run and freeze metrics. The final codes come from `SignedNote.final_codes`.

Produced:
- `CodeSuggestion` objects, using exactly the canonical fields:
  - `evidence` uses the `FieldValue.evidence` shape `[{segment_id, start_ms, end_ms, quote}]`. Rule-derived
    codes inherit evidence from the fields that triggered them.
  - `accepted` is `null` until F6 records a decision.
- Event `codes.suggested`, payload `{note_id, encounter_id, run_id, note_content_hash, suggestions: [CodeSuggestion],
  gaps: [DocumentationGap], code_set_versions}`. The `gaps` and `run_id` keys are additions; see §11.
- `AuditEvent` for every run, read of PHI, and decision. Values are `action ∈ {coding.run, coding.suggest,
  coding.decision}` and `resource_type = "code_suggestion"`.

## 5. Data model additions (feature-local, all rows carry `tenant_id`, RLS on)

- `coding_run(run_id, tenant_id, note_id, note_content_hash, pack_id, pack_version, rules_version,
  model, prompt_version, code_set_versions jsonb, payer_profile_id, status, latency_ms, created_at)`
- `code_suggestion_ext(suggestion_id, tenant_id, run_id, note_id, system, code, modifiers text[], units int,
  linked_dx text[], tooth text, surfaces text[], quadrant text, arch text, source: rule|llm|em_scorer,
  rule_id, stale bool, decision: accepted|rejected|edited|null, replacement_code, decision_reason,
  decided_by, decided_at)`
  - This stores the extension fields that the canonical `CodeSuggestion` lacks, keyed by `suggestion_id`.
- `documentation_gap(gap_id, tenant_id, run_id, note_id, field_id, blocking_code, message, severity, resolved_by_run)`
- `codeset_version(system, version, effective_from, effective_to, source, license_scope, loaded_at, checksum)`
- `codeset_entry(system, version, code, short_desc, long_desc_ref, billable, effective_from, effective_to, attrs jsonb)`
  - Licensed long descriptors live in a separate encrypted table, gated by `tenant_license`.
- `ncci_ptp(col1, col2, modifier_indicator, effective_from, effective_to)` and `mue(code, max_units, mai, …)`
- `tenant_license(tenant_id, system, licensor, agreement_ref, seats, valid_to)`
- `payer_profile(payer_profile_id, tenant_id, name, units_rule: cms_8min|ama_per_code, requires_gp bool,
  kx_threshold_usd, kx_year, requires_icd_on_dental bool)`
- `eval_case`, `eval_run`, `eval_result` (gold labels, scores, per-system metrics)

## 6. Specialty rule sets

All of the rules below ship as **pack data** (`specialties/<pack>/coding/`). Only the generic functions live
in core.

### 6.1 Dermatology
- **E/M**: new patient 99202–99205, established 99212–99215, scored by MDM or by total time. Also checks
  G2211 eligibility (an ongoing longitudinal relationship), which is a payer flag.
- **Modifier 25**: added to the E/M only when the note shows a problem that was evaluated separately from
  the procedure's decision-making (a separate assessment item or plan). A visit for the procedure alone gives
  no E/M.
- **Biopsies**, by method from the `procedure.method` field:
  - tangential (shave): 11102, add-on +11103
  - punch: 11104 / +11105
  - incisional: 11106 / +11107
  - Only one primary code per encounter, picked by hierarchy (incisional > punch > tangential); further
    biopsies take the add-ons.
- **Destruction**:
  - Premalignant (AK): 17000 for the first lesion, plus +17003 x(n−1) for lesions 2–14. At 15 or more,
    17004 alone (it excludes 17000/17003).
  - Benign (warts, etc.): 17110 for up to 14 lesions, 17111 for 15 or more.
  - Malignant: 17260–17286, by site group and diameter.
- **Excision**:
  - Benign 11400–11471; malignant 11600–11646.
  - `site_group`:
    - trunk/arms/legs → x00–x06
    - scalp/neck/hands/feet/genitalia → x20–x26
    - face/ears/eyelids/nose/lips/mucous membrane → x40–x46
  - `size_bucket` uses excised diameter = lesion + 2 × narrowest margin, with buckets ≤0.5, 0.6–1.0,
    1.1–2.0, 2.1–3.0, 3.1–4.0 and >4.0 cm.
  - Gaps: missing size or margin; malignant vs benign still pending pathology. In that case the code is
    flagged "provisional – confirm on path".
  - Intermediate repairs (12031–12057) and complex repairs (13100–13153) are suggested by length and site
    when documented. A simple repair is bundled.
- **Modifier 59 / XS**: when NCCI PTP has modifier indicator 1 and the note shows separate sites or lesions
  (e.g. a biopsy and a destruction at different sites).
- **Dx**: the LLM selects, with hints for L57.0, L82.0/L82.1, D22.x, D48.5, C43–C44.x (laterality and site
  sixth characters), L70.0, L40.x, L30.9, Z85.828 and Z12.83. Each procedure line links to its dx.
- **HCPCS**: J3301 (triamcinolone, per 10 mg) with 11900/11901 for intralesional injection. Units come from the
  documented dose; missing dose → gap.

### 6.2 Physical therapy
- **Evaluation**:
  - 97161 low, 97162 moderate, 97163 high complexity; 97164 re-evaluation.
  - Complexity is the **minimum** across the four elements:
    - personal factors/comorbidities (0 / 1–2 / ≥3)
    - body structures, functions, activity limits and participation restrictions examined (1–2 / ≥3 / ≥4)
    - clinical presentation (stable / evolving / unstable)
    - decision-making complexity
  - Each element is shown with its evidence.
- **Timed codes**:
  - Codes: 97110, 97112, 97116, 97140, 97530, 97535, 97750, 97032, 97035.
  - Each code's minutes come from the `interventions` table field.
  - `eight_minute_units` (CMS payer profile): total timed minutes → total units
    (8–22 = 1, 23–37 = 2, 38–52 = 3, 53–67 = 4, then +1 per 15 minutes). Units go to codes in order of
    minutes, following the CMS remainder method.
  - `per_code_units` (AMA rule, commercial profile): each code needs ≥8 minutes on its own.
- **Untimed codes**: 97010 (bundled under Medicare, so suggested with a "not separately payable" note), 97012,
  97014/G0283 (G0283 for Medicare), 97150. They do not add to timed minutes.
- **Modifiers**:
  - GP on every PT line when the payer profile `requires_gp`.
  - CQ when the service was furnished in whole or part by a PTA (needs a `provider_role` fact).
  - 59/XU for NCCI pairs, e.g. 97140 with 97530, when they were done in separate time intervals.
- **KX awareness**: if the payer is Medicare and YTD therapy spend is known (from F8 or entered by the
  clinician) and is at or above the yearly `kx_threshold_usd`, suggest KX and raise a gap to document
  medical necessity. If spend is unknown, raise an info prompt only. KX is never added without that fact.
- **Gaps**: timed code with no minutes; total treatment time missing; minutes that don't reconcile (sum of
  codes > total time); eval elements not documented.
- **Dx**: treating diagnosis plus underlying condition, e.g. M54.50, M25.56x, M17.1x, Z47.1, Z96.65x, S83.x
  with the 7th character D for subsequent encounters. This is a specific 7th-character validation rule.

### 6.3 Dentistry
- **Tooth and surface mapping**:
  - Tooth comes from `tooth` fields: Universal 1–32 and A–T.
  - Surfaces are normalized to M/O/D/B(F)/L(I).
  - Quadrant (UR/UL/LL/LR) and arch are derived from the tooth.
  - `count_surfaces` dedupes surfaces; F and B both count as facial.
  - Every CDT line carries tooth, surfaces and quadrant in `code_suggestion_ext`, matching the dental
    template's `tooth` fields. This lets F8 map them to Open Dental/Dentrix procedure rows.
- **Exams**: D0120 periodic, D0140 limited problem-focused, D0150 comprehensive (new patient), D0180
  comprehensive periodontal. Only one evaluation per visit (`excludes`).
- **Imaging**: D0210 FMX, D0220/D0230 PA, D0272/D0274 bitewings by film count, D0330 pano.
- **Preventive**: D1110 adult, D1120 child, D4910 perio maintenance (needs SRP history, otherwise a gap),
  D1206 varnish.
  - Mutually exclusive on the same date: D1110 with D4910, and D1110 with D4341/D4342 in the same quadrant.
    This is a payer-dependent warning, not a block.
- **Perio SRP**:
  - Count teeth in each quadrant with probing depth ≥4 mm and documented attachment loss (from the perio
    chart table). 4 or more teeth → D4341; 1–3 → D4342.
  - One line per quadrant, with the quadrant field set.
  - D4355 full-mouth debridement only when documented as preventing a comprehensive evaluation.
- **Restorations**:
  - Amalgam D2140/2150/2160/2161 (1/2/3/4+ surfaces).
  - Anterior composite D2330–D2335, by surface count; D2335 is 4+ surfaces or involves the incisal angle.
  - Posterior composite D2391–D2394.
  - Anterior vs posterior comes from the tooth number.
  - Material missing → gap.
- **Other**:
  - Crowns D27xx by material.
  - Endo by tooth type: D3310 anterior, D3320 premolar, D3330 molar.
  - Extractions D7140 / D7210 (surgical when the note documents a flap or bone removal).
- **Dx**: K02.x caries, K05.x/K05.3xx periodontitis (stage/extent), K08.x. These are emitted only when the payer
  profile `requires_icd_on_dental` or a medical crossover is flagged.
- **HCPCS note**: CDT codes are published as HCPCS Level II D-codes, but we emit them as `system: "CDT"`.

## 7. Implementation milestones

**M1 — Code-set foundation (2 wks)**
- Tasks:
  - `packages/codesets` schema.
  - Loaders for ICD-10-CM (CMS/CDC, public), HCPCS II (CMS quarterly) and NCCI PTP/MUE (CMS quarterly).
  - Licensed-table loaders for CPT and CDT, behind `tenant_license`.
  - A synthetic **fixture code set** for dev/CI: real code numbers with self-written placeholder descriptors,
    pending legal review of whether that is allowed.
  - Lookup by date of service; tooling to diff one version against another.
- AC:
  - Lookups return the right code for a DOS on either side of the Oct 1 ICD rollover.
  - Header (non-billable) codes are rejected.
  - Licensed descriptors are never returned for an unlicensed tenant (test).

**M2 — Service skeleton, rule engine, validator (2 wks)**
- Tasks:
  - Stream consumer with debounce and idempotency.
  - FactExtractor driven by `field_map`.
  - JSONLogic rule engine with built-ins.
  - Validator (existence, billable, NCCI, MUE, excludes, linkage).
  - Persist `coding_run`, emit `codes.suggested`, audit.
  - Eval harness scaffold.
- AC:
  - A replayed `note.drafted` emits exactly one run per content hash.
  - Every suggestion has non-empty evidence, or is dropped.
  - p95 latency is under 8 s, excluding the LLM.

**M3 — LLM diagnosis selection (2 wks)**
- Tasks:
  - Candidate retrieval (BM25 + embeddings).
  - `select_diagnoses` tool prompt (versioned).
  - Hard constraint to the candidate list.
  - Specificity checker (laterality, 7th character).
  - Confidence calibration on the dev set.
- AC:
  - 0 out-of-table codes reach output.
  - ICD-10-CM top-3 recall ≥ 0.90 and exact-match precision ≥ 0.80 on the derm/PT dev gold set.

**M4 — Dermatology pack rules (2 wks)**
- Tasks:
  - Biopsy, destruction, excision and repair rules.
  - E/M MDM scorer and the modifier 25 logic.
  - 59/XS handling and J3301 units.
  - Gap messages for size, margins, method and pathology.
- AC on the derm gold set (≥150 cases):
  - Procedure code exact match ≥ 0.95.
  - Units exact ≥ 0.95.
  - E/M level agreement with coders ≥ 0.80, and over-coding rate ≤ 3 %.
  - A gap is raised in 100 % of cases with missing excision size.

**M5 — PT pack rules (1.5 wks)**
- Tasks:
  - Eval complexity.
  - Timed/untimed classification; 8-minute and per-code unit allocation.
  - GP, CQ, 59/XU and KX awareness.
  - Payer profiles.
- AC:
  - Unit calculator passes a table-driven test of every minute total from 0 to 120 under both rules.
  - Units match coder labels on ≥ 0.97 of PT gold cases.
  - KX is never emitted without the YTD-spend fact.

**M6 — Dental pack rules (2 wks)**
- Tasks:
  - Tooth/surface normalization; exam, imaging and preventive rules.
  - Quadrant-level SRP rule; restorations, endo and extractions.
  - Optional dental ICD.
- AC on the dental gold set (≥150 cases):
  - CDT exact match ≥ 0.95, tooth/surface match ≥ 0.98, SRP code per quadrant 100 % correct.
  - Output round-trips into the F8 Open Dental mapping fixture.

**M7 — Gaps, feedback loop, monitoring (1.5 wks)**
- Tasks:
  - Gap persistence and resolution on rerun.
  - Decision API.
  - Stale-marking on `note.updated`.
  - Dashboards:
    - acceptance rate per code family
    - E/M level distribution per clinician vs the CMS specialty benchmark
    - rejection reasons
  - An alert when a clinician's E/M distribution shifts by more than 2σ.
- AC:
  - Decisions are audited.
  - Rerunning after the clinician adds a size resolves the gap and replaces the provisional code.
  - The dashboard can be read by the compliance role only.

**M8 — Licensing GA & update operations (1 wk, then continuing)**
- Tasks:
  - Execute the AMA CPT and ADA CDT distribution licenses.
  - Load production tables.
  - Annual/quarterly update runbook:
    - ICD-10-CM Oct 1 (plus April)
    - CPT Jan 1 (plus Category III twice a year)
    - CDT Jan 1
    - HCPCS and NCCI quarterly
  - Pack rules re-validated against the new version in CI; gold-set regression gate before a version goes
    live.
- AC:
  - A new code-set version can be staged and evaluated, then activated per DOS with no deploy.
  - A release is blocked if any gold metric regresses by more than 1 pt.

## 8. Testing strategy
- **Unit**:
  - Rule built-ins (size buckets at every boundary, 8-minute table, surface counting, quadrant derivation).
  - JSONLogic rules for each pack, as YAML-driven golden tests shipped in `specialties/<pack>/coding/tests/`.
- **Property tests**:
  - Units never exceed MUE.
  - 17004 never appears with 17000/17003.
  - Only one exam CDT per visit.
  - The total of timed units fits the total timed minutes.
- **Contract tests**:
  - `codes.suggested` payload against the shared schema.
  - F6 decision API.
  - F8 dental field mapping.
- **LLM tests**:
  - Recorded-response replay for deterministic CI.
  - Nightly live-model eval.
  - Adversarial transcripts (patient mentions a diagnosis they don't have; negations like "no melanoma";
    family history) must not produce codes.
- **Accuracy harness**:
  - Gold sets labelled by two certified coders (CPC/CDT-certified), with adjudication. Target ≥150 cases per
    specialty, de-identified or synthetic.
  - Metrics per system:
    - precision, recall and F1
    - exact match for modifiers and units
    - E/M over/under-coding rates
    - gap precision (gaps that coders agree are real)
  - Reported per pack version, code-set version and prompt version.
- **Shadow mode**: in pilot tenants, suggestions are computed and stored but hidden in F6 for 2 weeks. They are
  compared with what clinicians or coders bill on their own.

## 9. Risks, compliance & open questions
- **Upcoding / False Claims Act liability (top risk).** Mitigations:
  - Suggestions only, with an explicit accept step for each code.
  - The E/M scorer picks the lowest level the evidence supports.
  - No revenue language anywhere.
  - Gap prompts say "if performed", never "add".
  - Every suggestion has evidence, so nothing is inferred from absence.
  - Per-clinician distribution monitoring.
  - Full audit trail.
  - Customer contract says the clinician is responsible for code selection.
  - Legal review of gap-prompt wording before GA.
- **Licensing.**
  - CPT (AMA) and CDT (ADA) need distribution licenses, with per-user or per-tenant reporting and royalties.
    Descriptors are copyrighted.
  - ICD-10-CM, HCPCS II and NCCI are public domain.
  - Open questions:
    - Does sending CPT/CDT descriptors to an LLM provider count as permitted use? Until legal answers, prompts
      carry codes and our own paraphrased rule rationale, not AMA/ADA descriptors.
    - Can the fixture code set use real code numbers?
    - Which tenants bring their own license?
- **Code-set drift.** Annual changes can break rules (CPT 2019 biopsy restructure, E/M 2021). Mitigations:
  versioned tables, DOS-effective lookup, pack rule CI against staged versions.
- **Payer variability.** Rules differ by payer: 8-minute vs per-code units, GP, D1110/SRP same-day, dental ICD.
  The payer profile is a coarse approximation, and payer identity has to come from F8 or encounter metadata.
  Open: where does payer info enter the pipeline?
- **Bad upstream extraction.** A wrong lesion size from F3 gives a wrong code. Mitigations: show the source field
  and confidence; don't emit size-dependent codes when the field's `status` is `inferred` with confidence
  < 0.8; raise a gap instead.
- **Pathology timing.** Malignant vs benign excision codes depend on path results that arrive after signing.
  Open: should F7 support a post-sign recode suggestion?
- **PHI.** LLM calls send note text and quotes only, under the tenant's BAA with the model provider. Runs are
  audited; no PHI goes in logs.

## 10. Dependencies
- **F1 capture**: only indirect. Encounter date of service and `consent_id` (AI processing scope) must be
  present before a run.
- **F2 ASR**: `TranscriptSegment` ids and quotes for evidence; speaker labels so patient statements alone don't
  produce codes.
- **F3 note generation**: `note.drafted`/`note.updated`, fields with evidence/confidence/status, and a stable
  content hash or version.
- **F4 template framework**: field types `measurement` (with units), `body_site`, `tooth`, `table` (PT
  intervention minutes, perio chart), and `code`.
- **F5 specialty packs**: the manifest must provide a `coding/` section with:
  - `field_map.yaml`: template field_id → coding fact paths, e.g. `lesions[].size_cm`, `lesions[].site`,
    `interventions[].cpt`/`minutes`, `teeth[].surfaces`, `perio.pockets`.
  - `site_groups.yaml`: body_site value → derm site group.
  - `rules/*.yaml`.
  - `dx_hints.yaml`.
  - `gaps.yaml`: message templates.
  - `payer_defaults.yaml`.
  - `tests/` golden cases.
  - Required code systems and a minimum code-set version.
- **F6 review UI**: renders suggestions, gaps and the evidence jump-to-audio; calls the decision API; writes
  accepted codes into `SignedNote.final_codes`.
- **F8 EHR gateway**: maps CDT tooth/surface/quadrant and modifiers/units to vendor fields. Optionally supplies
  payer and YTD therapy spend.
- **F9 security/compliance**: KMS, RLS, audit sink, BAA with the LLM vendor, compliance dashboard roles, license
  entitlement records.

## 11. Contract change requests
1. **Extend `CodeSuggestion`** with optional fields:
   - `suggestion_id`, `modifiers: [string]`, `units: int`, `linked_dx: [code]`
   - `tooth`, `surfaces: [string]`, `quadrant`
   - `source: "rule"|"llm"|"em_scorer"`, `code_set_version`
   - `status: "provisional"|"final"`
   - `decision_reason`

   Without these, CPT units and modifiers (25/59/GP/KX) and CDT tooth/surface can't reach F6/F8 through the
   canonical object. As a fallback, F7 keeps them in `code_suggestion_ext`.
2. **`codes.suggested` payload** should carry `gaps: [DocumentationGap{gap_id, field_id, message, severity,
   blocking_code}]` and `run_id`. Alternatively, add a new event `codes.gaps_detected`.
3. **New event `codes.decided`** (`{suggestion_id, note_id, decision, replacement_code?, actor}`), emitted by F6
   or F7, for audit and analytics.
4. **Encounter `payer_profile_ref` (optional)**, needed for unit rules, GP/KX and dental ICD requirements.
5. **DraftNote `content_hash` or `revision`**, for idempotent reruns.
