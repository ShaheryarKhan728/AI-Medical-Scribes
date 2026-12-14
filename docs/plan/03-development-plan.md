# Development Plan: PT MVP (3 phases)

**Ship target:** a clinician opens the web app and records a role-played PT visit with consent. They get an
evidence-linked PT note, review and sign it, and export it as PDF, clipboard text and FHIR. Everything is
open-source and runs on one CPU-only machine with `make up`. Synthetic data only: real patient data needs the
post-MVP PHI gate.

**Why 3 phases is the minimum:** parallel module work needs frozen contracts and fixtures first (Phase 0).
Integration can only start once the modules exist (Phase 2). Everything else runs in parallel inside Phase 1.

## MVP simplifications (vs. feature plans)
- **One backend (modular monolith)**, not 6 services: `backend/app/<module>/`. Module dirs are the future
  service boundaries. Contracts are unchanged.
- **Celery + Valkey** for pipeline jobs instead of a custom event bus. Event names from the contracts become task names.
- **One frontend app** with `capture/` and `review/` areas.
- **Out of MVP:** F7 coding, dermatology, dentistry, mobile, vendor connectors, HL7, OpenBao/KMS, SOC 2.

## Phase 0: Foundation (sequential, orchestrator + planner + researchers)

| Card | Owner | Output | Acceptance |
|---|---|---|---|
| P0-01 scaffold | builder | repo layout, `docker-compose.yml` (Postgres 16, Valkey, Keycloak, Ollama, HAPI FHIR), Makefile, CI (GitHub Actions) | `make up && make check` green on empty app |
| P0-02 contracts | builder | `backend/app/contracts/` Pydantic models = contracts v1.1; JSON Schema export; generated TS types | round-trip tests; `npm run gen:types` produces no diff |
| P0-03 fixtures | builder | 3 synthetic PT visits: script, TTS audio (Piper), expected transcript, expected DraftNote; `pt.daily` + `pt.eval` TemplateDefinition JSON | files validate against contracts |
| P0-04 PT pack v0 | builder | `specialties/physical_therapy/` (pack.yaml, 2 templates, asr vocab, prompts), SME status `pending` | `make pack-check PACK=physical_therapy` |
| P0-R1 ASR spike | researcher | Whisper size + int8 CPU speed + WER on fixtures; pyannote CPU time | report with a recommended config |
| P0-R2 LLM spike | researcher | 3–4 open models via Ollama: JSON validity, field accuracy, CPU time on 1 fixture; plus judge model pick | report with the writer + judge model picked |

**Gate G0:** `make check` green · contracts tagged `contracts-v1.1` · fixtures and PT pack valid · model choices
recorded in `STATE.md` · Phase 1 task cards written and approved.

## Phase 1: Parallel module build (6 builders, each in its own worktree)

Each card owns exactly one module path pair. Modules build against fixtures and contracts, never against each other.

| Card | Allowed paths | Builds | Acceptance command |
|---|---|---|---|
| P1-B1 capture | `frontend/src/capture/`, `backend/app/capture/` | consent gate, WebSocket ingest, Opus chunks, IndexedDB buffer, Storage seam (local disk) | `make test M=capture` + Playwright fake-audio test: no consent → refused; 60 s → 12 chunks stored |
| P1-B2 asr | `backend/app/asr/` | PyAV decode, faster-whisper + Silero VAD, pyannote, rule + LLM role labeler, pack vocab/normalization | `make test M=asr`; WER on fixtures ≤ threshold from P0-R1 |
| P1-B3 templates | `backend/app/templates/` | YAML → TemplateDefinition, JSON Schema gen, range/required checks, render text/HTML/PDF (WeasyPrint) | `make test M=templates`; PT pack compiles; PDF renders |
| P1-B4 notegen | `backend/app/notegen/` | multi-pass via LlmClient (Ollama JSON), quote checker, regenerate section, cassettes | `make test M=notegen`; fixture transcript → DraftNote; 0 values without verified evidence |
| P1-B5 review | `frontend/src/review/`, `frontend/src/widgets/`, `backend/app/review/` | inbox, note ↔ transcript evidence, audio seek, edit, sign (`content_hash`), generic widgets + PT exercise table | `make test M=review` + Playwright review-and-sign on fixture DraftNote |
| P1-B6 export | `backend/app/export/` | Exporter seam: PDF, clipboard text, FHIR DocumentReference | `make test M=export`; document visible in HAPI container |

**Gate G1:** every card shows `Status: done` with a handoff · orchestrator re-ran each acceptance command on `main`
after merge · reviewer verdict PASS per card · no unapproved contract changes.

## Phase 2: Integrate, secure, ship (orchestrator-led; independent cards may run in parallel)

| Card | Builds | Acceptance |
|---|---|---|
| P2-I1 pipeline | Celery chain capture_ended → asr → notegen → in_review; status transitions; WebSocket live updates | `make e2e` part 1: fixture audio → draft visible in UI |
| P2-I2 security baseline | Keycloak OIDC login, roles (clinician/assistant/admin), Postgres RLS + generated cross-tenant tests, hash-chained audit log, PHI-free log check, consent fail-closed, audio retention job | `make test M=security` (0 cross-tenant rows; 100% audited routes) |
| P2-I3 evals | `evals/`: WER (jiwer), note field precision/recall + unsupported-value count, open-model judge (≠ writer model), thresholds in CI-nightly | `make eval` meets `evals/thresholds.yaml` |
| P2-I4 e2e + runbook | full Playwright flow; `README` quickstart; demo script | `make up && make demo && make e2e` on a clean clone |

**Gate G2 (ship):** all of the above green · reviewer PASS on the full diff since G1 · demo recorded.
MVP thresholds (tune in P0): unsupported values = 0 on the golden set; field F1 ≥ 0.85; a 30-minute visit becomes a note in
≤ 10 min on dev CPU.

**After ship (not MVP):** PHI gate (counsel, HIPAA-capable hosting + GPU, OpenBao keys, pen test) → F7 PT coding →
dermatology → dentistry → mobile → vendor connectors.

---

## Agent orchestration

| Role | Runs as | Context it holds | Writes | Never does |
|---|---|---|---|---|
| **Orchestrator** | main session | `STATE.md`, gate checklists, handoff summaries, test results | `STATE.md`, integration glue, merges | write module internals; read full subagent transcripts |
| **Planner** | `planner` agent | contracts, feature plans, `STATE.md` | task cards in `docs/tasks/` | write implementation code |
| **Module builder** | `module-builder` agent, worktree | one task card + module `CLAUDE.md` + referenced contracts/fixtures | only the card's allowed paths + its Handoff section | edit contracts, other modules or `CLAUDE.md` files |
| **Reviewer** | `reviewer` agent | one card + its diff | review verdict (reply only) | edit code |
| **Researcher** | `researcher` agent | one question | `docs/research/<card>.md` | touch app code; use real PHI or paid services |

### Handoff protocol
1. **Planner → Orchestrator:** writes cards using the template below and returns the card list and dependency order (≤150 words).
2. **Orchestrator → Builder:** prompt = card path only ("Execute docs/tasks/P1-B2-asr.md"). The card is the whole brief.
3. **Builder → Orchestrator:** appends `## Handoff` to the card (files, commands run with results, deviations,
   open issues) and replies ≤150 words. A contract gap means **stop and raise a CCR**, not a workaround.
4. **Orchestrator verification (never trust the report alone):** `git diff --stat main...<branch>` stays inside
   allowed paths → rerun the acceptance command → `reviewer` PASS → merge → rerun on `main` → update `STATE.md`.
5. **Phase gate:** orchestrator ticks the gate checklist in `STATE.md`. Nothing from the next phase starts until every box is ticked.

### Context boundaries
- Subagents start cold from the card. Cards must name every file they need. No "see conversation".
- Orchestrator context = state + verification output. Long logs stay in subagents. Ask them for summaries, not dumps.
- One writer per path at a time. Parallel builders have disjoint `Allowed paths`.

### Task card template (`docs/tasks/<id>.md`)
```markdown
# <id>: <title>
Status: todo | in_progress | done | blocked
Depends on: <card ids or none>
## Goal
<one or two sentences>
## Inputs (read these)
- docs/plan/00-shared-contracts.md#<section>
- <fixture / pack / module CLAUDE.md paths>
## Allowed paths
- <dirs/files this card may create or edit>
## Deliverables
- <bullets: functions/endpoints/files, kept small>
## Acceptance
- `<exact command>` passes
- <observable behaviour>
## Out of scope
- <explicit exclusions>
## Handoff
<builder fills in: files changed, commands + results, deviations/CCRs, open issues>
```
