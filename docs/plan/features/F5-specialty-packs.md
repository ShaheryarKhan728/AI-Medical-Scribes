# F5 — Specialty Content Packs: Dermatology, Physical Therapy, Dentistry

Owner: F5 (content). Consumes the binding contracts in `docs/plan/00-shared-contracts.md`.
Status: plan v0.1. All clinical content below is a **draft for SME review**. Nothing ships without the sign-off in §9.

---

## 1. Goal & user stories

**Goal:** Ship three versioned, data-only specialty packs (`specialties/dermatology`, `specialties/physical_therapy`,
`specialties/dentistry`). Each pack turns an ambient encounter into a note that a clinician in that specialty accepts with
little editing, that meets payer and regulatory documentation rules, and that maps onto the target EHR/PMS export.
A pack contains no code. All behavior is templates, vocabulary, prompt fragments, mappings and widget declarations
that F2, F3, F4, F6, F7 and F8 interpret.

User stories:
- **Dermatologist:** "During a full-body skin exam I say 'left upper back, 6 mm irregular pigmented macule, variegated
  brown-black, dermoscopy shows atypical network, shave biopsy'. I get a lesion row pinned to the body map with ABCDE
  filled in, a procedure note, and a pathology follow-up task linked to the photo I took."
- **Mohs surgeon:** "Stages, sections, margins and repair type are captured per stage, and the repair size drives the
  correct CPT."
- **Physical therapist:** "During the initial eval I talk the patient through goniometry and MMT. The ROM table, strength
  grades, LEFS score, STG/LTG goals and a Medicare-compliant plan of care are drafted. Timed minutes per CPT add up to the
  units billed under the 8-minute rule."
- **PT (daily note):** "Yesterday's exercises carry forward. I only say what changed ('bumped bridges to 3x15, added
  band'), and the flowsheet updates."
- **Dentist:** "I say '3 MOD amalgam fractured, recommend crown; 19 missing; 30 has distal decay' and the tooth chart and
  CDT-coded treatment plan are drafted on Universal numbering."
- **Hygienist:** "My assistant isn't there. I call out 6-point probing depths and bleeding sites and the perio chart
  fills in without me touching the keyboard."
- **Compliance officer:** "Each specialty note shows the elements that payers require: PT plan-of-care certification,
  medical necessity, and biopsy-to-photo linkage. Missing elements are flagged before signing."

## 2. Scope / non-goals

In scope:
- Visit-type templates, structured fields, validation rules and narrative sections for the 3 specialties (§4–6).
- ASR biasing vocabularies (terms, abbreviations, spoken forms → canonical forms, number grammars).
- LLM prompt fragments and per-field extraction hints for F3.
- Widget **requirements** for F6 (data shape, interactions, read-only vs. editable).
- Code-mapping tables (ICD-10-CM, CPT/HCPCS, CDT) used as **candidates** by F7, and export field mappings for F8.
- Payer/regulatory completeness rules (pre-sign "documentation gaps" checks).
- Golden transcripts, expected outputs, the scoring rubric and the clinical SME review process.

Non-goals:
- The DSL, the engine or the pack loader (F4). Note generation or orchestration (F3). Widget code (F6). The code-suggestion
  ranking engine (F7). Vendor API clients (F8). Image capture/storage (F1/F9). We only declare how photos are linked.
- Clinical decision support (no diagnosis or treatment recommendations beyond what the clinician said).
- Cosmetic pricing/quotes, dental insurance eligibility/claims submission, PT scheduling/authorization tracking.
- Licensed code content distribution. CPT and CDT descriptors are licensed (AMA, ADA), so packs ship code **identifiers plus
  our own short labels**. Full descriptors are loaded from tenant-licensed tables (see §10).

## 3. Pack structure & assumptions about F4 format

Assumed layout. F4 owns the final format and we will conform to it:
```
specialties/<pack>/
  manifest.yaml            # pack_id, version (semver), specialty, min_engine_version, visit_types → template_ids
  templates/<template_id>.yaml   # TemplateDefinition (shared contract) + F4 DSL extensions
  vocab/asr_terms.txt      # phrase list + boost weights (F2)
  vocab/normalization.yaml # spoken form → canonical (e.g. "number three MOD" → tooth 3, surfaces M,O,D)
  vocab/grammars/*.yaml    # number/sequence grammars (perio readings, ROM degrees)
  prompts/system.md        # specialty persona + global rules
  prompts/sections/<section_id>.md  # per-section fragments
  prompts/fewshot/*.json   # de-identified transcript→fields examples
  widgets.yaml             # field_id/section_id → widget_id + config
  codes/*.yaml             # field→code candidate mappings (ICD-10-CM, CPT, HCPCS, CDT)
  exports/<target>.yaml    # field → FHIR path / vendor field
  rules/completeness.yaml  # payer/regulatory checks (severity: block|warn)
  tests/golden/<visit_type>/<case_id>/{transcript.json, expected.json, notes.md}
  CHANGELOG.md, SME_SIGNOFF.yaml
```
Assumptions (flagged to F4):
- A1. `table` fields support **typed columns**, where each column is a Field. This is how the lesion inventory, ROM table,
  MMT table, exercise flowsheet and tooth findings are expressed as repeating groups of typed rows.
- A2. Fields can declare `computed` expressions evaluated by the engine. The LLM never computes scores: ODI %, LEFS total,
  8-minute-rule units, ABCDE flag count and perio CAL = PD + REC are all engine-computed.
- A3. Fields can declare `carry_forward: {from: "last_signed_note", template_ids: [...], field_ids: [...]}`. This is
  required for PT daily/progress notes and dental recall.
- A4. Conditional visibility/requiredness (`required_if`), e.g. procedure fields are required only if a procedure was performed.
- A5. Pack-level `rules/completeness.yaml` is evaluated by F4 and the results are surfaced by F6 as pre-sign warnings/blocks.
- A6. `body_site` values use a pack-supplied ontology (we propose SNOMED CT body-structure codes + laterality + an optional
  x/y coordinate on a canonical body diagram). `tooth` values are `{system: "universal", tooth: "1".."32"|"A".."T",
  surfaces?: ["M","O","D","B","L","I","F"]}`.
- A7. The widget declaration is `widget_id` + JSON config. F6 implements widgets and the pack does not ship UI code.
- A8. Media linkage needs an `attachment` reference. This is not in the shared Field types; see §12.

## 4. Dermatology pack (`specialties/dermatology`)

### 4.1 Visit types → templates
| visit_type | template_id | Notes |
|---|---|---|
| new_patient_skin_exam | derm.np_exam | Full HPI, PMH (skin cancer hx, immunosuppression, sun exposure), FBSE |
| follow_up | derm.follow_up | Acne/psoriasis/eczema f/u, treatment response, med changes |
| lesion_procedure | derm.procedure | Biopsy (shave/punch/excisional), destruction (LN2), excision, I&D, ILK injection |
| mohs | derm.mohs | Per-stage map, repair, pathology by surgeon-as-pathologist |
| cosmetic | derm.cosmetic | Neurotoxin/filler units per site, lot #, consent; usually non-billable |
| total_body_photo_followup | derm.tbp (P2) | Mole mapping comparison; later milestone |

### 4.2 Sections & key structured fields
- **HPI/ROS** (narrative + fields): chief complaint, duration, evolution (`enum`: new/changing/stable), symptoms
  (`multi_enum`: itch, bleed, pain, non-healing), prior treatments.
- **Risk factors**: personal/family hx melanoma/NMSC (`bool`+`text`), Fitzpatrick type I–VI (`enum`), immunosuppression,
  tanning bed use, blistering sunburns.
- **Exam scope**: areas examined (`multi_enum` from body regions). FBSE completeness (`bool`), plus areas deferred/declined.
- **Lesion inventory** (`table`, one row per lesion, the core of the pack):
  - lesion_label (auto A, B, C…), body_site (`body_site` + laterality + map coordinate), morphology
    (`enum`: macule, papule, plaque, nodule, patch, vesicle, bulla, pustule, cyst, ulcer, scar), color (`multi_enum`),
    size (`measurement`, mm, L×W), border, surface (scale, crust, erosion), distribution for rashes.
  - ABCDE (`enum` per letter + engine-computed flag count), ugly-duckling sign (`bool`).
  - dermoscopy findings (`multi_enum`: atypical network, regression, blue-white veil, arborizing vessels, etc.).
  - clinical impression (`code` ICD-10-CM candidate + free text DDx), action (`enum`: observe, photo, biopsy, destroy, excise, refer).
  - photo_refs (`attachment[]`, see §12) linked to lesion_label.
- **Procedure** (`required_if` action ∈ biopsy/destroy/excise): procedure type, technique, anesthesia (agent, %, epi,
  volume mL), prep, hemostasis, closure (simple/intermediate/complex, layers, suture), **excised diameter incl. margins**
  (drives CPT excision codes), repair length cm, specimen container/label, complications, wound care given, consent obtained (`bool`).
- **Mohs** (`table` per stage): stage #, sections/blocks, margin status per section, depth, tissue map ref, final defect
  size, repair type + size, and the surgeon acting as pathologist attestation.
- **Cosmetic**: product, lot #, expiry, units/mL per injection site (`body_site` table), before/after photo refs.
- **Pathology follow-up**: specimen id ↔ lesion_label ↔ photo, expected result date, notification plan.
  Generates the follow-up task data for F8.
- **Assessment & Plan** (narrative per problem), counselling (sun protection, ABCDE self-exam), return interval.

### 4.3 Vocabulary (ASR biasing)
Morphology and dermoscopy terms (seborrheic keratosis, actinic keratosis, basal cell carcinoma, lentigo maligna,
dermatofibroma, poikiloderma, Wickham striae, comedonal, milia), drugs (tretinoin, clobetasol, tacrolimus, dupilumab,
isotretinoin, methotrexate, 5-FU, imiquimod), procedure terms (curettage, electrodesiccation, Monsel's, Drysol, LN2,
Kenalog 10 mg/mL), body sites (helix, ala, nasolabial fold, vermilion border, popliteal, intergluteal), abbreviations
("SK", "AK", "BCC", "SCC", "SCCIS", "ED&C", "MMS"). Normalization: "four by three millimeters" → 4×3 mm, "two punch" → 2 mm punch.

### 4.4 Prompt fragments / extraction hints
- Create one lesion row per distinct lesion. Merge repeated mentions of the same site and do not invent sites. If laterality is
  unspoken, set `missing` instead of guessing.
- Size must be spoken. Never estimate from description. Distinguish lesion size from excised diameter incl. margins.
- "Looks benign" with no action → action=observe. Do not upgrade to biopsy.
- Rash visits: use `distribution` + `% BSA` instead of a lesion row per spot.
- The clinician's dictated asides ("note: shave biopsy, superficial") override conversation snippets that contradict them.

### 4.5 Widgets (requests to F6)
`body_map` (front/back/head detail, click-to-pin, lesion labels, laterality, links to table rows),
`lesion_table` (row-expand editor, ABCDE chips, photo thumbnails), `photo_link_picker` (attach captured photos to a lesion),
`mohs_stage_map` (P2: simple per-stage table with tissue-map image ref).

### 4.6 Codes & regulatory
- Code mappings (candidates for F7): biopsy by technique (tangential/punch/incisional + add-on per additional lesion),
  destruction premalignant (first + 2–14 + 15+), excision benign/malignant by site group × excised diameter, repair by
  complexity × site × length, Mohs per stage/site + additional blocks, E/M level hints, modifier 25 when E/M + procedure
  on the same day, and ICD-10-CM D-/C-/L- codes with the "uncertain behavior vs. unspecified" caution.
- Completeness rules: every biopsied/excised lesion needs site + laterality + size + technique (block); excision needs
  excised diameter incl. margins (block); malignant excision needs margins documented (warn); the specimen must be linked to
  lesion_label and a photo when the tenant policy requires photo documentation (warn → block, configurable); Mohs needs
  surgeon-as-pathologist documentation (block); cosmetic needs lot # (block); medical necessity statement for destruction of
  benign lesions (warn: e.g., Medicare LCDs on benign lesion removal).
- Photos are PHI. The pack only stores references, and storage/consent is owned by F1/F9.

### 4.7 Golden transcripts (authoring list)
NP FBSE with 3 benign lesions + 1 biopsy; NP with a rash (psoriasis) and no lesions; shave biopsy ×2 different sites;
punch biopsy with sutures; LN2 of 12 AKs; benign excision with intermediate repair; Mohs 2 stages with flap; botox
glabella+forehead with lot #; acne follow-up with isotretinoin labs; noisy case (patient interrupts, family member speaks);
contradiction case (clinician corrects size mid-visit); "procedure declined" case. **Target: 12 cases, ≥2 per visit type.**

## 5. Physical Therapy pack (`specialties/physical_therapy`)

### 5.1 Visit types → templates
| visit_type | template_id | Notes |
|---|---|---|
| initial_evaluation | pt.eval | Eval complexity (low/mod/high), full exam, goals, POC |
| daily_note | pt.daily | Treatment-focused, carry-forward flowsheet, timed minutes |
| progress_note | pt.progress | Required at least every 10th visit (Medicare), goal status update |
| re_evaluation | pt.reeval | Significant change / new episode, revised POC + recert |
| discharge | pt.discharge | Goal attainment, final outcome measure, HEP, discharge reason |

### 5.2 Sections & key structured fields
- **Subjective**: chief complaint, mechanism of injury (`enum` + text), onset date (`date`), referral source/physician,
  prior level of function (PLOF), current functional limitations, patient goals (patient's words), red-flag screen
  (`multi_enum`; positive red flags → warn), pain: NPRS 0–10 now/best/worst (`number` ×3), location (`body_site`),
  quality (`multi_enum`), aggravating/easing factors.
- **Objective**:
  - **ROM table** (`table`): joint, motion (flex/ext/abd/add/IR/ER/…), side (L/R), AROM°, PROM°, end-feel (`enum`),
    pain with motion (`bool`), WNL flag. Degrees are `measurement` with unit `deg`.
  - **MMT table**: muscle/motion, side, grade (`enum` 0–5 with +/-: 0,1,2-,2,2+,3-,3,3+,4-,4,4+,5), dynamometer value optional (kg/lb).
  - **Special tests** (`table`): test name (`enum` from pack list: Lachman, anterior drawer, McMurray, Neer, Hawkins-Kennedy,
    Empty can, SLR, Slump, Spurling, FABER, Thomas…), side, result (`enum`: positive/negative/equivocal).
  - Palpation, posture, gait (device, deviations), balance, transfers, neuro screen (dermatomes/myotomes/reflexes table).
  - **Outcome measures** (`table` of scored instruments): instrument (`enum`: LEFS, ODI, NDI, QuickDASH, KOOS-JR, HOOS-JR,
    PSFS, FOTO, Berg, TUG s, 6MWT m), raw responses (when read aloud) or total, **engine-computed score**, MCID reference.
    The LLM records only spoken item answers or totals.
- **Assessment**: PT diagnosis/impairments narrative, rehab potential (`enum`), eval complexity (`enum` low/mod/high with
  supporting elements: history/personal factors, body systems examined, clinical presentation stability), problem list.
- **Goals** (`table`): type (`enum` STG/LTG), goal text (measurable: baseline → target, functional), target date (`date`),
  status (`enum`: new/progressing/met/not met/discontinued, required on progress/discharge).
- **Plan of care**: frequency (×/wk), duration (wks), certification period (`date` start/end), interventions planned
  (`multi_enum`), HEP issued (`bool` + ref), physician certification status (`enum`: pending/signed/received date).
- **Treatment / Interventions (flowsheet)** (`table`, carry-forward): exercise name (pack vocabulary), sets, reps,
  load (`measurement` lb/kg/band color), duration/hold, side, cues/tolerance, changed-from-last (`bool`, engine-computed).
- **Billing minutes** (`table`): CPT category (therapeutic exercise, neuromuscular re-ed, manual therapy, gait training,
  therapeutic activities, e-stim attended/unattended, ultrasound, self-care, etc.), minutes (`number`), timed/untimed flag
  from pack mapping; **engine-computed** total timed minutes, total treatment time, and units per the CMS 8-minute rule.
- **Response to treatment / patient education / next visit plan** (narrative).

### 5.3 Vocabulary
Anatomy and motions (supraspinatus, glenohumeral, scapulothoracic, lumbopelvic, dorsiflexion, eversion), test names
(§5.2), exercise library (~300 names: clamshells, bird dog, terminal knee extension, SLR 4-way, Pallof press, wall slides,
Theraband colors), manual therapy (grade I–V mobilizations, Maitland, McKenzie, IASTM, STM), devices (rollator, AFO,
TENS), outcome tools. Number grammars: "flexion one twenty" → 120°, "three by fifteen" → 3 sets × 15 reps, "four plus" → 4+.

### 5.4 Prompt fragments / extraction hints
- Measurements the PT speaks while counting ("let's see… 95… okay 100") use the **final stated value**, and the evidence must
  cite it. Patient-reported numbers (pain) must come from patient speech.
- Do not convert exercise chatter ("good, keep going") into exercises. Exercises require a name plus a dosage or a performed cue.
- Minutes: only take explicit time statements or clinician's dictated summary ("15 ther-ex, 10 manual"). Never infer
  minutes from timestamps. If they are missing, set `missing` and block sign-off via the completeness rule.
- Goals must be measurable and functional. If the clinician's phrasing isn't, draft it but set status `inferred`
  (low confidence) so F6 highlights it.
- Daily notes: start from carry-forward values and mark only changes as `extracted`. Carried values keep the previous
  evidence and get status `inferred` until confirmed.

### 5.5 Widgets
`rom_table` (L/R side-by-side, normal-range shading, prior-visit comparison column), `mmt_grid`, `special_tests_list`,
`outcome_measure_card` (score + MCID delta vs. baseline), `goals_tracker` (STG/LTG with status chips), `exercise_flowsheet`
(rows × visits, diff highlighting, carry-forward), `timed_minutes_calculator` (minutes → units, 8-minute rule explanation),
`pain_scale` (0–10), `body_map` (reused from derm, for pain location).

### 5.6 Codes & regulatory
- CPT candidates: PT eval low/mod/high, re-eval, timed codes (ther-ex, neuromuscular re-ed, manual, gait, ther-act,
  self-care, ultrasound, attended e-stim), untimed codes (unattended e-stim/HCPCS G-code, hot/cold pack). Modifiers: GP
  (always on Medicare PT services), KX (above threshold with medical necessity documented), 59/X{EPSU} (NCCI pairs such as
  manual + ther-act), CQ (PTA-furnished services), ICD-10-CM M-/S-/R- codes plus a 7th-character prompt for injuries.
- Medicare completeness rules: POC includes dx, long-term goals, type/amount/frequency/duration (block); certification
  by physician/NPP within 30 days (warn, tracked as status field); progress report at least every 10 treatment days
  (warn when the visit count since the last progress note ≥ 9, which needs a visit counter from the encounter history;
  see §12); timed minutes and units must be consistent with the 8-minute rule (block); a functional, objective outcome measure on
  eval/discharge (warn); medical necessity / skilled-service justification statement (warn); KX threshold
  documentation (warn, tenant-configurable); signature + credentials (handled by F6/F9 attestation).
- Payer variants (commercial, workers' comp, auto) are configurable rule profiles in `rules/profiles/*.yaml`. The default is Medicare.

### 5.7 Golden transcripts
Knee eval (post-ACL-R, moderate complexity) with goniometry + LEFS; low back eval with ODI + SLR/slump; shoulder eval
(rotator cuff, high complexity, comorbidities); neck eval with NDI; daily note with 3 exercise changes + manual; daily
note with no changes; daily note with PTA (CQ); progress note at visit 10 with goals updated; re-eval after a fall;
discharge with goals met/partial; noisy gym-floor audio case; "patient reports numbers wrong then corrects" case;
minutes dictated at the end. **Target: 14 cases.**

## 6. Dentistry pack (`specialties/dentistry`)

### 6.1 Visit types → templates
| visit_type | template_id | Notes |
|---|---|---|
| comprehensive_exam | dent.comp_exam | New patient: full charting, perio, radiographs, TX plan |
| periodic_recall | dent.periodic | Recall exam with hygiene; changes since last |
| hygiene_perio | dent.hygiene | Prophy / SRP by quadrant / perio maintenance, full perio chart |
| restorative | dent.restorative | Fillings, crowns (prep/seat), endo, extractions |
| limited_emergency | dent.limited | Problem-focused exam, palliative |

### 6.2 Sections & key structured fields
- **Medical/dental history update**: med changes, allergies, premedication required (`bool`, block if true and not
  documented as taken), BP (`measurement` mmHg), chief complaint.
- **Radiographs**: type (`multi_enum`: FMX, 4BW, 2BW, PA, pano, CBCT), teeth/area, findings narrative, image refs (`attachment`).
- **Extra/intraoral exam**: oral cancer screening (`enum` WNL/findings + `text`), TMJ, soft tissue, occlusion.
- **Tooth chart (existing conditions)** (`table` keyed by `tooth`): tooth (Universal 1–32, A–T), surfaces (M,O,D,B/F,L,I),
  condition (`enum`: missing, caries, existing amalgam/composite/crown/bridge abutment/pontic/implant/RCT, fracture, watch,
  sealant, impacted), material, notes.
- **Perio chart** (structured grid; see §12/F4 needs): per tooth × 6 sites (DB, B, MB, DL, L, ML): probing depth mm,
  recession/gingival margin mm, **CAL engine-computed**, BOP (`bool`), suppuration (`bool`); per tooth: mobility (0–3),
  furcation (I–III per furcation site), plaque. Plus perio diagnosis (2017 AAP/EFP stage I–IV, grade A–C, extent).
- **Findings / diagnosis**: per tooth findings with ICD-10-CM dental codes where payers require them (K02.x caries, K05.x).
- **Treatment plan** (`table`): phase/priority, tooth, surfaces, CDT procedure (`code`), status (`enum`: proposed/accepted/
  declined/referred), alternatives discussed and informed refusal (`bool`).
- **Procedure performed** (restorative/hygiene): tooth/surfaces/quadrant, **anesthetic** (`table`: agent — lidocaine 2% 1:100k
  epi, articaine 4% 1:100k, mepivacaine 3% plain; carpules count; injection type — IANB, infiltration, PDL; site),
  isolation (rubber dam, Isolite), materials/shade/lot, prep notes, liner/base, occlusion checked, post-op instructions,
  patient tolerance, next visit.
- **Hygiene**: prophy type, SRP quadrants (`multi_enum`: UR/UL/LL/LR) with teeth count per quadrant (drives 1–3 vs 4+ teeth
  codes), local antimicrobials per site, fluoride varnish, OHI given.

### 6.3 Vocabulary
Tooth-number grammar ("number fourteen", "fourteen MOD", "#3 DO", "upper right first molar" → 3, primary letters "A"–"T"),
surface letters spoken alone ("M O D", "buccal pit"), perio sequence grammar ("three two three, four three five, bleeding
on the mesial"), materials (Filtek, IPS e.max, zirconia, glass ionomer, RMGI, Dycal, Vitrebond), anesthetics (Septocaine,
Carbocaine, Oraqix), procedures (pulpotomy, apicoectomy, crown lengthening, alveoloplasty), perio terms (furcation,
recession, CAL, BOP, Class II mobility).

### 6.4 Prompt fragments / extraction hints
- Always normalize to **Universal numbering**. If the clinician uses Palmer/FDI ("two-six"), convert and keep the spoken form
  in evidence. Flag ambiguous numbers (e.g., "twenty-six" FDI vs. Universal) as low confidence unless a tenant setting fixes the
  numbering system.
- **Perio charting is dictation-mode, not conversation.** Readings are assigned positionally using the declared sequence
  (tenant-configurable: e.g. 1→16 buccal, 16→1 lingual, 17→32 lingual, 32→17 buccal). The F2 grammar emits typed tokens,
  and the LLM must not reorder them. A missing/skipped tooth needs explicit "skip" or a missing-tooth status. Perio grid
  extraction is a **deterministic grammar parser declared by the pack** (see §12/F4 question), with the LLM only as a fallback.
- Distinguish existing conditions vs. planned treatment vs. completed today. Verb tense and "we'll", "today", "next time" are the
  key cues, and each has its own section.
- Never record anesthetic volume unless stated. Carpule count is fine.

### 6.5 Widgets
`tooth_chart` (odontogram, Universal numbering, adult/primary/mixed dentition, surface-level coloring for
existing/planned/completed, click-to-edit), `perio_chart` (6-site grid with PD/REC/CAL rows, BOP/suppuration dots,
mobility/furcation, prior-exam comparison, live-fill during dictation, sequence cursor), `treatment_plan_table` (CDT,
phase, status, acceptance), `anesthetic_log`.

### 6.6 Codes & regulatory
- CDT candidates: D0150/D0120/D0140/D0180 (exams), radiographs (D0210, D0274, D0330…), D1110/D1120 prophy, D4341/D4342
  SRP by teeth count, D4910 perio maintenance, D2140–D2394 restorations by surface count/material/position, crowns,
  D3310–D3330 endo, D7140/D7210 extractions, D4381 local antimicrobial, D1206 varnish. Surface count/position logic is a
  pack mapping table (tooth + surfaces + material → code). F7 consumes it.
- Completeness: SRP needs a perio chart within the payer window (commonly ≤ 12–24 months; tenant-configurable) and pocket
  depths ≥ 4 mm on the claimed teeth (block/warn); premedication documented when required (block); anesthetic agent + amount
  for every procedure with anesthesia (block); informed consent/refusal for declined treatment (warn); radiograph
  justification (warn); state dental board record-keeping (tenant profile).
- Export targets: Open Dental and Dentrix (F8) need tooth/surface/procedure rows in PMS-native form. The pack provides
  `exports/open_dental.yaml` and `exports/dentrix.yaml` mappings from tooth chart and TX plan rows.

### 6.7 Golden transcripts
Comprehensive NP exam with FMX + 6 findings + TX plan; periodic recall no new findings; recall with 2 new caries;
full-mouth perio dictation (clean); perio dictation with skips and corrections ("scratch that, 5 not 4"); SRP 2 quads;
two-surface composite with anesthetic; crown prep with buildup; simple extraction; emergency limited exam with
palliative; pediatric mixed dentition with sealants; FDI-numbering dentist. **Target: 12 cases.**

## 7. Contracts consumed / produced

Consumed (unchanged): `Encounter.specialty`/`visit_type`/`template_id`, `TranscriptSegment`, `TemplateDefinition`/
`Section`/`Field`, `DraftNote`/`FieldValue` (evidence + status semantics), `CodeSuggestion` (system ICD-10-CM/CPT/CDT/HCPCS),
`ExportJob.target` (`webpt`, `modmed_ema`, `open_dental`, `dentrix`, `fhir`, `pdf`).

Produced (pack artifacts, all data):
- `TemplateDefinition` instances: 5 derm (+1 P2), 5 PT, 5 dental. Specialty values are `"dermatology"`, `"physical_therapy"`, `"dentistry"`.
- Vocab lists + normalization + grammars (consumed by F2). Prompt fragments + few-shots (F3). `widgets.yaml` (F6).
  `codes/*.yaml` (F7). `exports/*.yaml` incl. `output_mappings.fhir` (F8: e.g., ROM/MMT/pain → `Observation`, lesion →
  `Condition` + `BodyStructure`, procedures → `Procedure`, perio readings → `Observation` components, TX plan → `CarePlan`/
  `ServiceRequest`). `rules/completeness.yaml` (F4/F6). Golden test sets (F3 eval harness).

## 8. Implementation milestones

**Recommendation: ship Physical Therapy end-to-end first.** Why:
1. Best fit for ambient: PT visits are long, talk-heavy and documented daily. Documentation burden per clinician is the
   highest of the three, so value is clearest.
2. Its structured data uses only table/number/enum/measurement types (mostly already in the contract). No novel widget is
   on the critical path. ROM/MMT/flowsheet are tables, whereas derm needs a body map and dental needs the odontogram + perio grid.
3. It exercises the hardest shared mechanisms early (carry-forward, computed fields, completeness rules, CPT units) in a
   form that generalizes to the other two packs.
4. Dental perio charting is dictation-mode (a separate ASR/grammar path) and PMS exports are vendor-specific. That is the
   highest integration risk, so it goes last. Derm is second because `body_site` is already a contract type and its
   main new need (photo attachment) is narrow.

| M | Scope | Tasks | Acceptance criteria |
|---|---|---|---|
| M0 (wk 1–2) | Foundations | Recruit SMEs (2 PT, 2 derm, 2 dental; ≥1 per specialty is a coder/compliance reviewer); agree the pack layout with F4; author the golden-case rubric; set up licensed code tables per tenant | F4 confirms A1–A8 or gives alternatives; SME contracts signed; rubric v1 approved |
| M1 (wk 3–6) | PT pack: eval + daily | `pt.eval`, `pt.daily` templates; vocab + grammars; prompt fragments; code + completeness rules (Medicare profile); widget specs handed to F6; 8 golden cases | Field-level F1 ≥ 0.90 on structured fields, 0 hallucinated measurements (each value has valid evidence), 8-min-rule units correct 100%; SME rates ≥ 4/5 "would sign with minor edits" on ≥ 80% of cases |
| M2 (wk 7–9) | PT complete + pilot | `pt.progress`, `pt.reeval`, `pt.discharge`; carry-forward; outcome-measure scoring; WebPT + FHIR + PDF export mappings; 14 golden cases; 2-clinic pilot | Pilot: median edit time ≤ 3 min/daily note, ≤ 8 min/eval; completeness rules catch 100% of seeded gaps; export validates against F8 sandbox |
| M3 (wk 9–13) | Derm pack | All derm templates except TBP; body map + lesion table specs; photo linkage (pending CR-1); ModMed EMA + FHIR mappings; 12 golden cases | Lesion count exact on ≥ 95% cases; site+laterality correct ≥ 95%; size never invented; excision CPT candidate correct ≥ 90% (F7 eval); SME ≥ 4/5 on ≥ 80% |
| M4 (wk 12–17) | Dental pack | Tooth chart + perio grammar (with F2); all dental templates; CDT surface-count mapping; Open Dental + Dentrix mappings; 12 golden cases | Tooth+surface exact match ≥ 97%; perio reading position accuracy ≥ 99% on clean dictation, ≥ 97% with corrections; CDT candidate correct ≥ 90%; SME ≥ 4/5 on ≥ 80% |
| M5 (wk 16–19) | Hardening | Payer rule profiles (commercial/WC for PT, state boards for dental); derm TBP; real-world transcript expansion (≥ 30 cases/pack); pack versioning + migration notes | Regression suite green in CI per pack; zero `block`-level rule false negatives on the suite; SME re-sign-off for v1.0.0 of each pack |

## 9. Testing & clinical validation

- **Golden sets** (`tests/golden/...`): synthetic transcripts scripted by SMEs and recorded by role-players. No real PHI in the repo.
  Each case includes `transcript.json` (TranscriptSegment[]), `expected.json` (field values + allowed variants +
  must-be-missing fields), and `notes.md` (clinical intent). We also include ASR-degraded variants (injected WER 10–20%,
  homophones like "ilium/ileum", "fourteen/forty").
- **Automated scoring** (run by F3's eval harness): per-field exact/normalized match, table row alignment (Hungarian matching
  on key columns: lesion site, tooth, joint+motion+side), numeric tolerance 0 for measurements, an evidence validity check
  (quote ⊂ cited segment), a hallucination rate (values with no supporting segment), completeness-rule outcomes and a code
  candidate top-3 hit rate.
- **SME review process:** (1) two SMEs per specialty author/approve cases and expected outputs, and disagreements go to a third
  SME; (2) for every pack release, SMEs blind-review 20 generated notes on a 5-point scale (accuracy, completeness, would-sign,
  safety issues), and any safety issue blocks the release; (3) a coder/compliance SME reviews codes + completeness rules;
  (4) sign-offs are recorded in `SME_SIGNOFF.yaml` (reviewer credentials, date, pack version, scope). Content changes after
  sign-off require re-review of the affected templates.
- **Pilot validation:** shadow mode first (note generated but not used), then assisted mode. We track edit distance per field,
  fields most often edited, and rule overrides. Edits feed new golden cases (de-identified, with consent per F9).
- **Regression:** the pack CI runs schema validation (F4 validator), vocab lint (duplicates, conflicting normalizations),
  golden suite, and a code-table license check (no descriptors committed).

## 10. Risks & open questions

Risks:
1. **Fabricated or misattributed measurements** (ROM degrees, lesion size, probing depths) that look plausible.
   Mitigation: zero-tolerance evidence checks, measurement fields require a spoken numeric token, F6 highlights inferred values,
   golden cases with deliberate corrections.
2. **Dental perio dictation is not ambient conversation.** High-speed number streams defeat LLM extraction and position
   errors propagate across the grid. Mitigation: deterministic pack grammar + F2 streaming tokens, live widget cursor,
   explicit sequence profiles. This may need a "dictation mode" capture setting in F1.
3. **Payer rule drift and liability.** Medicare PT rules (KX thresholds, progress interval), LCDs and dental payer windows
   change yearly. Wrong rules lead to denials or audit exposure. Mitigation: rules are versioned data with effective dates,
   owned by a compliance SME, reviewed quarterly, and the product never auto-attests.
4. **Code licensing:** CPT (AMA) and CDT (ADA) descriptors cannot ship in the open-source repo. Tenants must supply licensed tables.
5. **Photo linkage:** derm photos are PHI with special retention/consent rules, and the contract lacks an attachment type.
6. **Carry-forward risk ("cloned notes")**: payers penalize copy-forward documentation. Carried values must be visibly
   marked and require confirmation, and narrative is never carried forward.

Open questions:
- Q1 (F4): Can the perio grid be a `table` with typed columns, or does it need a dedicated `grid` type with fixed axes (tooth × site)?
- Q2 (F4): Are computed fields and carry-forward engine features, or pack-level hooks? We assume engine features.
- Q3 (F2): Does ASR support per-pack custom grammars/class-based LM (numbers, tooth tokens), or only phrase boosting?
- Q4 (Product): Do we support FDI numbering as output for international tenants, or only Universal (US) in v1?
- Q5 (F7): Who owns the 8-minute-rule unit calculation, the pack-computed field or F7? We propose the pack computes and F7 consumes.
- Q6 (F9): Consent scope for photos and for using clinician edits as training/eval data.

## 11. Dependencies on other features

- **F1 capture:** photo capture with encounter tagging (derm, dental intraoral). Optional "dictation mode" toggle for perio.
  Gym-floor noise handling for PT. Cosmetic visits require consent before capture.
- **F2 ASR:** per-pack phrase boosting + normalization + number grammars, streaming partials for live perio fill,
  speaker diarization (patient-reported pain vs. clinician measurement matters).
- **F3 note generation:** loads prompt fragments/few-shots by template, honors extraction hints, emits `FieldValue.status`
  correctly (`inferred` for carry-forward), runs pack golden suites in its eval harness.
- **F4 template framework:** typed table columns, computed fields, carry-forward, `required_if`, completeness rules,
  widget binding, pack manifest/versioning, plus the attachment and grid types (§12).
- **F6 clinician review UI:** widgets `body_map`, `lesion_table`, `photo_link_picker`, `mohs_stage_map` (P2), `rom_table`,
  `mmt_grid`, `special_tests_list`, `outcome_measure_card`, `goals_tracker`, `exercise_flowsheet`,
  `timed_minutes_calculator`, `pain_scale`, `tooth_chart`, `perio_chart`, `treatment_plan_table`, `anesthetic_log`,
  and a pre-sign completeness panel.
- **F7 coding assist:** consumes `codes/*.yaml` candidate mappings, needs units/modifiers/tooth-surface qualifiers (CR-2),
  and needs tenant-licensed CPT/CDT descriptor tables.
- **F8 EHR gateway:** export mappings for WebPT, ModMed EMA, Open Dental, Dentrix, FHIR, PDF. Pathology follow-up task and
  PT certification-tracking hand-offs. Prior-note retrieval for carry-forward if the source of truth is the external EHR.
- **F9 security/compliance:** photo PHI handling, de-identification for golden/pilot data, payer rule ownership,
  attestation text per specialty (e.g., Mohs surgeon-as-pathologist, PT signature credentials).

## 12. Contract change requests

- **CR-1: Add `"attachment"` to `Field.type`.** Value: `{attachment_id, media_type, storage_uri, captured_at, sha256}`.
  It links a photo/radiograph/tissue map to a field or table row. Needed for derm photo documentation, Mohs maps and dental
  radiographs. Without it, the pack would have to put URIs in `text` fields, which breaks validation and audit.
- **CR-2: Extend `CodeSuggestion` with optional `units`, `modifiers[]`, and `qualifiers`** (`{tooth?, surfaces?, quadrant?,
  body_site?, laterality?}`). PT timed codes are billed in units with GP/KX/59/CQ modifiers, derm needs 25/59 and lesion
  linkage, and CDT codes are tooth/surface/quadrant-specific. The current shape cannot express a billable line.
- **CR-3: Add optional `prior_note_refs: [note_id]` (or `episode_id`) to `Encounter`.** This enables carry-forward (PT
  flowsheet/goals, dental recall chart/perio comparison) and the Medicare 10-visit progress-report counter without packs
  querying storage directly.
- **CR-4 (soft, may be resolved by F4 instead): `Field.type` `"grid"`** for fixed-axis matrices (perio: tooth × 6 sites ×
  metrics). Withdrawn if F4 confirms that typed `table` columns can express it with acceptable validation and widget binding.
