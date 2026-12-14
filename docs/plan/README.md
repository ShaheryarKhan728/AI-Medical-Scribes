# Specialty-Specific AI Medical Scribe — Plan Index & Roadmap

Ambient listening that turns a clinician–patient conversation into a **specialty-specific EHR note**
(physical therapy, dermatology, dentistry), with evidence-linked fields, coding suggestions and EHR export.

Planned by an orchestrator agent + 9 feature-planning subagents. The orchestrator owns
[00-shared-contracts.md](00-shared-contracts.md) (v1.1 settles every cross-feature change request).
For a plain-language guide to every tool choice, see [02-tech-choices-explained.md](02-tech-choices-explained.md).

## Features

| # | Feature | Plan | Milestones | Owns |
|---|---|---|---|---|
| F1 | Ambient Capture & Consent | [F1](features/F1-ambient-capture.md) | 8 | mobile/web recorder, consent gate, ingest service |
| F2 | Medical ASR & Diarization | [F2](features/F2-medical-asr.md) | 7 | ASR provider abstraction, role labeling, vocab biasing, WER harness |
| F3 | Note Generation Engine | [F3](features/F3-note-generation.md) | 7 | multi-pass Claude pipeline, evidence verification, eval harness |
| F4 | Template Framework | [F4](features/F4-template-framework.md) | 8 | YAML DSL, registry, pack loader/manifest, rendering, migrations |
| F5 | Specialty Packs (PT, Derm, Dental) | [F5](features/F5-specialty-packs.md) | 5 | clinical content, vocab, prompts, golden transcripts, SME review |
| F6 | Clinician Review & Sign-off | [F6](features/F6-clinician-review-ui.md) | 8 | review web app, widget registry, `review-api` BFF, sign/amend |
| F7 | Coding Assist | [F7](features/F7-coding-assist.md) | 8 | ICD-10/CPT/CDT suggestions, rules engine, gap prompts |
| F8 | EHR Gateway | [F8](features/F8-ehr-gateway.md) | 8 | connector SDK, FHIR/HL7/vendor connectors, on-prem bridge |
| F9 | Security & Compliance | [F9](features/F9-security-compliance.md) | 11 | BAAs, IAM/RLS, KMS, audit log, retention, consent law engine |

## Key orchestrator decisions

1. **First specialty: Physical Therapy** (F5 recommendation; confirmed by product owner 2026-11-25). Long talk-heavy visits, highest
   documentation burden, and its fields (tables, numbers, enums) need no novel widget. Dermatology second
   (needs `attachment` + body map); Dentistry last (perio dictation needs a deterministic grammar and
   vendor-specific PMS export).
2. **Export order re-sequenced to match PT-first.** F8 proposed FHIR → Open Dental → HL7 v2. Because
   PT EHRs (WebPT, Raintree, Prompt) are partnership-gated, MVP ships **PDF + structured clipboard + generic
   FHIR R4**; start PT-vendor partnership talks immediately; Open Dental moves to the Dental phase.
3. **One pack entry point**: `specialties/<pack>/pack.yaml` (F4). F2/F3/F6/F7/F8/F1 sub-schemas hang off it.
4. **One amendment model**: new immutable SignedNote version with `supersedes_note_id`.
5. **Perio charting uses typed tables**, not a new `grid` type (revisit if it fails).
6. **Suggestions never auto-apply**: codes and inferred values require clinician acceptance; signing is
   blocked on `block`-severity completeness rules and unaccepted `inferred` values on required fields.

## Decision log (product owner)

| Date | Decision | Affects | Plan impact (to apply after the review round) |
|---|---|---|---|
| 2026-11-25 | Physical Therapy is the first specialty | F5, roadmap | Already reflected |
| 2026-11-26 | **Open (self-hosted) AI models instead of the Claude API** | F2, F3, F7, F9 | F3/F7 switch to a self-hosted open LLM served with structured (JSON-constrained) output; F2's Claude Haiku role labeler becomes a small open model; F9's vendor-BAA work shrinks for the LLM, but GPU hosting must meet HIPAA controls |
| 2026-11-26 | **Local disk storage for development** (S3-compatible storage later) | F1, F2, F4, F8, F9 | All services use one storage interface so switching to S3 is a config change |
| 2026-11-26 | **Web capture app first; mobile app later** | F1 | F1 mobile milestones move to a later phase; web limits (tab must stay open, screen must stay on) apply |
| 2026-12-12 | **Open-source models everywhere, no Claude or OpenAI APIs** (incl. role labeling and the AI judge) | F2, F3, F7 | Whisper (open, runs locally) stays; Haiku/Opus roles move to open LLMs served locally; the judge is a different open model |
| 2026-12-12 | **No GPU available; free tools preferred** | F2, F3, F7 | Development runs on CPU with small/quantized models and fake data only; paid cloud speech dropped; production GPU hosting is an open cost question |
| 2026-12-12 | **Improve the AI by instructions, examples and checks before any fine-tuning** | F2, F3 | Fine-tuning stays the last step |

Full discussion of each feature is in progress. Development starts after that review.

## Build order (critical path)

```
Phase 0  Foundations ─ F9 M1–M5 (PHI gate) ║ F4 M1–M4 (DSL, schema, pack loader) ║ monorepo/CI/event bus
Phase 1  PT MVP ────── F1 M1–M4 → F2 M1–M4 → F3 M1–M5 → F6 M1–M5,M7 → F8 M1–M2 (PDF/clipboard, FHIR)
                       F5 PT pack (templates, vocab, prompts, 20+ golden transcripts, SME sign-off)
Phase 2  Pilot ─────── F7 M1–M2,M5 (PT: 8-minute rule, GP/KX) ║ F6 M6,M8 ║ F9 M6 (retention) ║ F2/F3 eval gates
Phase 3  Dermatology ─ F5 derm pack ║ F4 attachment type ║ F6 body_map/lesion_table/photo ║ F7 M4 ║ F8 FHIR/ModMed (if partnered)
Phase 4  Dentistry ─── F5 dental pack ║ F1 dictation mode ║ F2 perio grammar ║ F6 tooth/perio chart ║ F7 M6 ║ F8 Open Dental + on-prem bridge
Phase 5  Scale ─────── F8 vendor partnerships ║ F9 SOC 2 Type II / HITRUST ║ F7 M8 licensing GA
```

**Hard gate:** no real PHI before F9 M1–M5 are done (BAAs incl. zero-data-retention for the LLM and ASR,
SSO/MFA/RBAC/RLS, per-tenant KMS, hash-chained audit log, PHI-free logs/egress allowlist, consent rules engine).
**Before first paying customer:** F9 M6 retention/deletion.

### Parallelism
After Phase 0 contracts are frozen, F1, F2, F3, F4, F6 and F9 can be built by separate teams against
fixtures (recorded audio, canned transcripts, canned DraftNotes). F5 runs as a clinical-content track
alongside engineering from day one.

## MVP success metrics (PT pilot)
- Clinician edit distance on signed notes ≤ 15% of characters; median review time < 2 min.
- Hallucination rate (values without transcript evidence) < 1% on golden set; CI blocks regressions.
- p95 note ready ≤ 90 s after capture end; cost ≤ $0.15/note (F3 budget).
- 100% audit coverage of PHI reads/writes; zero cross-tenant access in isolation tests.

## Top cross-cutting risks
| Risk | Features | Mitigation |
|---|---|---|
| Plausible-but-unspoken measurements (ROM, lesion size, probing depths) | F2, F3, F5 | evidence-required verification pass, `allow_inferred=false` default, block-sign on inferred required fields |
| PHI leakage via LLM/ASR/logs | F2, F3, F9 | BAAs + ZDR, egress allowlist, no-PHI-in-events rule |
| Recording-consent law (all-party states, minors) | F1, F9 | jurisdiction-aware consent engine, counsel review |
| EHR write access gated by vendors | F8 | PDF/clipboard/FHIR first, early partnerships, on-prem bridge for dental |
| Upcoding liability & CPT/CDT licensing | F7 | suggestions only, lowest-supported level, licensing before GA |
| Background recording killed on mobile | F1 | heartbeat watchdog, never-drop local buffer |

## Open questions for the product owner
- Hosting/cloud choice and LLM/ASR vendors under BAA (plans assume Claude API + pluggable ASR).
- Whether CPT/CDT licensed descriptors may be sent to the LLM (F7, needs counsel).
- Vendor validation: F8's ModMed/WebPT/Raintree/Prompt/Dentrix/Eaglesoft/athena details are marked "(U)" — unverified.
