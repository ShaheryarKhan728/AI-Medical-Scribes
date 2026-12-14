# backend/

FastAPI modular monolith + one Celery worker. Each `app/<module>/` is a future service boundary.

## Layout
- `app/core/`: config, db (`session()` sets `app.tenant_id` for RLS), auth, audit, storage, llm, logging
- `app/contracts/`: Pydantic contract models (frozen; CCR to change)
- `app/<module>/`: `router.py` (HTTP/WS) · `service.py` (public API) · `models.py` (SQLAlchemy) · `tasks.py` (Celery)
- Modules: `capture`, `asr`, `templates`, `notegen`, `review`, `export`. Tests: `tests/<module>/`

## Commands
`uv run pytest tests/<module>` · `uv run ruff check . && uv run ruff format --check .` · `uv run mypy app` ·
`uv run alembic revision --autogenerate -m "<msg>"`

## Conventions
- Type hints everywhere; mypy and ruff clean. Sync by default; async only for WebSocket and streaming routes.
- DB only via `core.db.session()`, never raw connections (RLS depends on it).
- New table → migration with `tenant_id` + RLS policy in the same migration. Migrations must be reversible.
- LLM only via `core.llm.LlmClient`. Tests replay cassettes (pytest-recording) and never call live Ollama.
- Routers translate errors to HTTP. Services raise plain exceptions and never import FastAPI.
- Celery tasks take ids only (no PHI in payloads) and are idempotent.
