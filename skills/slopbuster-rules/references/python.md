# Python Backend Architecture Guardrails

Rules for building maintainable Python backends — applicable to any framework, with a conventional FastAPI-style `app/` layout as the worked example.

---

## Framework Is a Choice, Not a Mandate

Pick the framework that fits the job — FastAPI, Flask, Litestar, Quart, Django, and friends are all valid. These rules are framework-neutral: they govern how responsibilities are separated, how dependencies flow, and how external calls behave, none of which depend on which framework serves the requests.

The structure shown below is the widely-recognized FastAPI-style `app/` layout, used here because most Python web developers already read it fluently. Django has its own well-established conventions (apps, `models.py`, `views.py`, `migrations/`) — follow those when you're on Django; the principles in this document still apply, only the folder names differ.

---

## Core Principles

These apply regardless of framework or service size.

1. **Thin transport, thick domain** — Endpoints validate input, call a service, and return a response. Business logic lives in the service layer, never in route handlers and never in the database/client wrappers.

2. **One-directional dependencies** — Dependencies point one way: transport depends on services, services depend on data access, and nothing below depends back up on the transport edge. Modules use each other's *public* API, not each other's internals. No import cycles.

3. **Typed contracts and explicit errors** — Every public function and service method has typed inputs and outputs. Domain failures are explicit error types, not bare exceptions or opaque strings the caller has to string-match.

4. **Every external call has a timeout and a bounded retry** — Connect timeout, read timeout, and a retry cap (≤ 3, idempotent operations only, exponential backoff with jitter). No unbounded waits anywhere — HTTP, DB, cache, queue, or LLM.

5. **Validation and auth are defaults, not opt-ins** — Authentication, authorization, and input validation happen at the boundary before any handler logic runs. Unknown fields are rejected by default.

6. **No heavy side effects on import** — Importing a module must not open connections, read secrets, spawn threads, or perform network I/O. Initialize lazily or through explicit lifecycle/startup hooks.

7. **Config and secrets come from settings, never hardcoded** — All configuration is parsed and validated once (env / settings object). Secrets are read from the environment or a vault, never literals in code, and never written to logs.

---

## Conventional Layout

The idiomatic Python web layout. A small service collapses several of these into a handful of files (or even a single module) — that is fine and expected; add folders only as the domain actually grows. The `src/<package>/` layout (`src/myapp/...`) is an equally fine convention if you prefer it for packaging; the internal split is identical.

```
app/
  main.py            # app entry / factory (create_app, lifespan/startup hooks)
  config.py          # settings / config (and security, logging setup)
  api/               # transport: routers / endpoints, thin (a.k.a. routers/)
  models/            # ORM / domain models
  schemas/           # request/response DTOs (pydantic / dataclasses)
  services/          # business logic (a.k.a. crud/)
  db/                # engine + session: db/session.py, db/base.py
  tests/
migrations/          # Alembic (or the framework's migration directory)
```

---

## Layer Rules

**`api/` (transport)** — Endpoints parse and validate input via `schemas/`, delegate to `services/`, and return a typed response. Forbidden here: business logic, raw queries, direct calls to external clients.

**Configuration (`config.py` / `settings.py`)** — Settings parsed and validated once; security helpers and logging setup live alongside. Everything reads config from here instead of touching the environment directly. Group these into a `core/` package only once they outgrow a single module — that's a convention some projects (notably FastAPI templates) use, not a requirement; a flat `config.py` is just as conventional.

**`models/`** — ORM or domain models — the persisted shape of the data. No request/response concerns.

**`schemas/`** — Request and response DTOs (e.g. pydantic models). These are the typed contract at the transport boundary. Keep them distinct from `models/`: the wire shape and the storage shape evolve independently.

**`services/`** — Where the actual work happens: orchestration, business rules, transactions. Services depend on `db/`, `models/`, and `schemas/`; they are called by `api/`. A service exposes a public API; callers don't reach into its internals.

**`db/`** — Engine creation and session management (see below). Repositories or data-access helpers, if you use them, live here or alongside the relevant service — not in a bespoke infrastructure layer.

---

## Database Placement

The database engine and session belong in a conventional spot — `app/db/` (`session.py` + `base.py`) or, for a small service, a single `app/db.py`. Do not invent a custom infrastructure tree for it.

- **Engine** — Created once at startup from settings (URL, pool size, timeouts), not per request and not at import time.
- **Session lifecycle** — One session per request (or per unit of work), opened and closed around that scope. Hand it to services via the framework's dependency-injection mechanism (FastAPI `Depends`, a Flask app/request context, etc.) rather than reaching for a global. Commit on success, roll back on error, always close.
- **Migrations** — Schema changes go through migrations in `migrations/` (Alembic) or the framework's migration directory (Django `migrations/`). Generate a named migration per schema change; never hand-edit applied migrations; commit them to version control.

---

## Optional Layers — Add When You Actually Need Them

A typical request/response service needs none of the following. Most apps have no separate infrastructure layer at all. Introduce each piece only when the problem it solves actually exists, and place it in a clearly named top-level folder (e.g. `workers/`, `jobs/`) when it arrives.

**Background jobs / task queue** — Add a worker entrypoint and a queue (Celery, RQ, Dramatiq, arq, …) only when you have work that must not block the request path and takes long enough to matter. A minimum job lifecycle is `PENDING → RUNNING → SUCCEEDED | FAILED | CANCELED` with progress, error summary, and retry-count fields.

**Scheduled / batch jobs** — A small CLI or scheduled entrypoint for on-demand batch operations and periodic tasks, kept out of the request path.

**A dedicated infrastructure layer** — Only worth its own module once you have genuinely shared, non-trivial wiring across several services. Until then, the engine/session in `db/` and the settings in `config.py` are enough.

---

## Security & Observability Defaults

Authentication and authorization are required at every entry point. Input validation rejects unknown fields by default. Secrets never appear in logs. Structured logs carry a request/correlation id on every line. Don't leak stack traces in production responses — return a typed error shape (`code`, `message`, optional `details`) and log the detail server-side.

---

## Architecture Invariants

Make the layer boundaries explicit so dependency directions are enforced by review rather than by eyeballing diffs. Use the conventional folder names and keep the layer set small:

- **api** (`api/`, `routers/`) — the transport edge.
- **services** (`services/`, `crud/`) — business logic.
- **data** (`db/`, `models/`) — persistence.

Forbidden directions, all of which point upward or sideways:

- **services → api** — business logic must not depend on the transport edge.
- **data → api** — data access must not reach back into transport.
- **data → services** — the data layer sits below services, not above.

Keep these aligned to your actual tree — adjust the names if your project uses `routers/` or `crud/` — and update them in the same change whenever the layout moves.

---

*When uncertain where code belongs: transport → `api/`, business logic → `services/`, persisted shape → `models/`, wire shape → `schemas/`, engine/session → `db/`, configuration → `config.py` / `settings.py`.*
