# AI Medical Scribe: PT MVP

Web capture → Whisper transcript → open-LLM structured note → clinician review/sign → PDF/clipboard/FHIR export.
Specialty logic lives in `specialties/<pack>/`, never in core code.

## Source of truth
- Contracts: `docs/plan/00-shared-contracts.md` (v1.1) = `backend/app/contracts/`. Change only via a CCR approved in `docs/plan/STATE.md`.
- Phases, gates, task card template: `docs/plan/03-development-plan.md`. Tasks: `docs/tasks/`. Current state: `docs/plan/STATE.md`.

## Stack (open-source only, no paid APIs or services)
Python 3.12 + uv, FastAPI, Pydantic v2, SQLAlchemy 2 + Alembic, Postgres 16, Celery + Valkey, faster-whisper,
pyannote, Ollama, Keycloak, React 18 + TypeScript + Vite. Files go through the Storage seam (local disk in dev).
New dependency: ask first, OSI license only.

## Commands
`make up` · `make down` · `make check` (lint + types + unit tests) · `make test M=<module>` · `make e2e` · `make eval`

## Rules
- Write plain, conventional code. Only these seams may have swappable implementations: `Storage`, `AsrEngine`,
  `LlmClient`, `Exporter`. No other interfaces, factories, plugin systems or metaprogramming.
- Modules talk only through `app/<module>/service.py` and contract models. Never import another module's internals or DB models.
- No PHI in logs, errors, task payloads, fixtures or commits. Fixtures are synthetic.
- Every table has `tenant_id` + an RLS policy. Every PHI read/write calls `audit.record()`.
- Every AI-filled value needs a code-verified transcript quote, else `status=missing`. Never guess values.
- Tests ship with the code. Done means the card's acceptance command passes.

## Git
- Every commit and merge is authored as `ShaheryarKhan728 <emailshaheryar@gmail.com>` (set in repo git config; never override it).
- No `Co-Authored-By`, "Generated with" or any Claude/AI attribution in commit messages, PR titles or PR bodies.

## Orchestration
- Main session = orchestrator: keeps `STATE.md`, delegates via task cards, verifies, merges. No module internals.
- Agents (`.claude/agents/`): `planner`, `module-builder` (worktree), `reviewer`, `researcher`. Prompt them with a card path only.
- Before merge: diff stays in the card's allowed paths → rerun acceptance → `reviewer` PASS → merge → rerun on main → update `STATE.md`.
- Never start next-phase work until every box in that phase's gate in `STATE.md` is ticked.
