# CLAUDE.md

Guidance for Claude Code (claude.ai/code) when working in this repository.

## Status — Bootstrap

> ⚠️ This repo currently contains **only Claude Code configuration** (`.claude/`, `.mcp.json`, `.gitignore`). There is **no source code or `pyproject.toml` yet.**
>
> The target stack and conventions below mirror the reference project **`helpdesk-hub-api`** (sibling folder), which this project follows for stack, architecture, and patterns. Commands marked `TODO (bootstrap)` will only run once the project is scaffolded (`pyproject.toml` + `src/`).

**Target stack:** Python ≥ 3.10 · FastAPI · Pydantic v2 · Uvicorn · `mediatr` (CQRS) · `uv` (deps/tooling) · pytest + pytest-asyncio · hatchling (build).

**Application decisions (non-negotiable):**
- **Multi-tenant** — every tenant-scoped entity carries a `tenant_id`; every query/command MUST be filtered by the current tenant. Tenant isolation is a security invariant, not a feature flag.
- **Unit of Work** — all DB writes go through a Unit of Work that owns the session/transaction boundary. Handlers never commit per-repository; one transaction per use case (commit on success, rollback on failure).

## Commands

All commands run through `uv`. They require `pyproject.toml` + `src/` to exist (see Status).

**Setup & dependencies**
```bash
uv sync                              # Install all deps (incl. dev group)   # TODO (bootstrap): needs pyproject.toml
```

**Run (dev server)**
```bash
uv run uvicorn main:app --reload     # http://127.0.0.1:8000 · docs at /docs   # TODO (bootstrap): needs src/main.py
```

**Test**
```bash
uv run pytest                        # Run all tests
uv run pytest -v                     # Verbose
uv run pytest tests/path/test_x.py            # Single file
uv run pytest tests/path/test_x.py::test_name # Single test
```
All tests must pass before any commit.

**Build**
```bash
uv build                             # Wheel/sdist via hatchling
```

**Format / Lint**
```bash
# TODO: NOT configured yet (no ruff/mypy deps or config in the reference either,
#       only .ruff_cache/.mypy_cache appear in .gitignore).
# Intended target once added to pyproject.toml [dependency-groups.dev] + config:
#   uv run ruff format .
#   uv run ruff check . --fix
#   uv run mypy src
```

## Architecture

Clean Architecture with strict layer separation. Business logic lives in `application/` (CQRS handlers via `mediatr`); FastAPI routes only delegate.

| Layer | Folder | Responsibility |
| --- | --- | --- |
| **API** | `src/api/` | HTTP only: routes + Pydantic schemas (`requests/`, `responses/`). No business logic. |
| **Application** | `src/application/<feature>/` | Use cases as `commands/` (writes) and `queries/` (reads); one `mediatr` handler each. |
| **Domain** | `src/domain/` | Entities (dataclasses, no Pydantic), enums, repository contracts (ABCs). Pure business rules. |
| **Infrastructure** | `src/infrastructure/` | Concrete repository implementations, **Unit of Work** (session/transaction owner), and external integrations (in-memory now → Postgres later). |

**Cross-cutting:** a **tenant context** (resolved from the request — header/JWT claim) is injected into handlers and the Unit of Work so repositories filter by `tenant_id` automatically.

**Import convention:** paths are relative to `src/` (set via `pyproject.toml` → `[tool.pytest.ini_options].pythonpath`). Use `from api.routes import ...`, never `from helpit_api.api.routes import ...`.

**Request flow:**
```mermaid
flowchart LR
    Client -->|HTTP + tenant ctx| Route[api/routes]
    Route -->|mediatr.send| Handler[application/commands|queries]
    Handler -->|opens| UoW[Unit of Work]
    UoW --> Repo[domain/repositories]
    Repo -.implemented by.-> Infra[infrastructure/repositories]
    UoW -->|commit / rollback| DB[(DB · tenant-scoped)]
    Handler --> Schema[api/schemas/responses]
    Schema -->|HTTP| Client
```

## Key Patterns

Respect these (examples reference the target `src/` layout, mirrored from `helpdesk-hub-api`):

- **CQRS via `mediatr`** — every feature gets `application/<feature>/{commands,queries}/`. A file holds both the message and its handler, e.g. `create_ticket.py` → `CreateTicketCommand` + `CreateTicketHandler`. Routes call `mediatr.send(command_or_query)` only.
- **Routes delegate, never decide** — `api/routes/*.py` parse/validate input, call the mediator, serialize output. No business logic in controllers.
- **Repository pattern** — contracts are ABCs in `domain/repositories/`; implementations in `infrastructure/repositories/`. Handlers receive the repo via constructor (DI), depending on the abstraction.
- **Schemas vs entities** — `api/schemas/` are Pydantic DTOs (split `requests/` and `responses/`); `domain/entities/` are plain dataclasses. Never leak entities directly over HTTP.
- **Unit of Work** — write handlers do `with uow: ... uow.commit()`. The UoW owns the session and the transaction; repositories enlist in it and never commit on their own. One transaction per use case; rollback on any failure. Lives in `infrastructure/` behind a `domain/` contract.
- **Multi-tenancy** — tenant-scoped entities have `tenant_id`; the tenant comes from the request context (never from the request body). Every repository read/write is filtered by the current `tenant_id` — a query without a tenant filter is a bug.
- **Vertical slices** — add a feature by adding its folder under `application/<feature>/`, not by spreading changes across layers.
- **Guard clauses** — flatten logic with early returns (`if invalid: raise ...`) instead of nested conditionals.

## Code Quality Rules

### (a) Tooling & configs that actually exist

- **`.gitignore`** — Python caches, `.env*`, secrets (`*.pem/key/pfx/p12`) ignored; `.claude/settings.local.json` ignored while `.claude/settings.json` and `.mcp.json` are versioned.
- **`.claude/settings.json`** — `permissions.ask` gates sensitive files (`.env*`, `secrets.*`, `docker-compose*`, `*.tfvars`, keys/certs).
- **pytest** — `asyncio_mode=auto`, `pythonpath=["src"]`, `testpaths=["tests"]` (in target `pyproject.toml`).
- **TODO — not yet configured** (planned, mirroring intent): `ruff` (format + lint), `mypy` (`src`), `.editorconfig`, `.pre-commit-config.yaml`, warnings-as-errors / strict typing. Add these to `pyproject.toml` and document the exact commands in [Commands](#commands) once present.

### (b) Non-negotiable principles (humans and AI)

- **Tenant isolation (security invariant)** — never query or mutate across tenants. Resolve `tenant_id` from the request context (JWT claim/header), pass it through the UoW, and filter every repository operation by it. Cross-tenant leakage is a critical defect, not a bug.
- **Transactional integrity (Unit of Work)** — a use case either fully commits or fully rolls back. No partial writes, no per-repository commits, no business logic running outside the UoW boundary.
- **Clean Architecture & SoC** — keep HTTP, business, domain, and infra concerns in their layers (see table). Cross-cutting concerns (logging, auth, error handling) go in middleware, not scattered in routes.
- **SOLID** — depend on abstractions (ABC repos), one responsibility per function/class, favor composition over inheritance.
- **DRY & guard clauses** — no duplicated logic; early-return on invalid state.
- **Clear naming** — intention-revealing names; commands are verbs (`CreateTicketCommand`), queries describe the read (`ListTicketsQuery`).
- **Explicit error handling** — raise/handle errors deliberately; no silent `except: pass`. Surface failures with meaningful messages.
- **Testability** — inject dependencies; pure domain logic must be unit-testable without I/O. Write the test first (TDD).
- **Production-ready & scalable** — no dead code, no over-engineering ("start in-memory, evolve to Postgres"); add a pattern only when it solves a real problem.
- **Readability/maintainability** — prefer the obvious solution; type-annotate public surfaces.

## Spec-Driven Development

This project follows Spec-Driven Development (SDD): write/refine a feature spec **before** coding, implement against it, then record decisions and link the PR.

> 📄 See [docs/spec-driven-development.md](docs/spec-driven-development.md) for the workflow, roadmap, feature index, branching (`feature/f<n>-<slug>` from `develop`), and commit/PR conventions (`[FNNN] ...`).
>
> **TODO:** `docs/` does not exist in this repo yet — to be created by **prompt 07** (port the SDD guide, `docs/features/_template.md`, and scripts from `helpdesk-hub-api`).

## Economia de contexto

Práticas do time para minimizar consumo de tokens/contexto (custo direto e qualidade das respostas):

- **Delegue leituras amplas a subagents** — varreduras de muitos arquivos/pastas vão para o `Explore` ou um subagent; traga de volta só a conclusão, não os dumps.
- **`context-mode` ligado** — saída grande de tools é descarregada para arquivo e indexada (FTS5); recupere por busca em vez de despejar tudo na janela.
- **`/clear` entre fases** — limpe o contexto ao trocar de feature/tarefa; não arraste histórico irrelevante.
- **Prefira as tools nativas a Bash** — use **Glob** (não `find`), **Grep** (não `grep`/`rg`), **Read** (não `cat`/`head`/`tail`). Elas paginam e integram melhor, evitando despejos enormes.
- **Read direcionado** — leia só o trecho necessário (`offset`/`limit`), não o arquivo inteiro.
- **Evite dumps de tools na janela** — nada de `cat` de arquivos grandes, `pip list` verboso ou logs inteiros; redirecione para arquivo e busque.
- **CLAUDE.md enxuto** — instruções, não prosa; linkar `docs/` em vez de duplicar conteúdo (ele entra em todo contexto).

## Claude Code Automations

Placeholders — filled in by later prompts. Keep this section as the index of what's configured.

- **Skills** (`.claude/skills/`) — _empty._ TODO: prompt 08.
- **Subagents** (`.claude/agents/`) — _empty._ TODO: prompt 05.
- **Hooks & Permissions** (`.claude/settings.json`, `settings.local.json`) — permission `ask`/`allow` rules in place. **Context offload** via the `context-mode` plugin (its own `PreToolUse` hook routes large tool output to file + FTS5 index — verify with `/hooks`). Other quality hooks (format/test on Stop) TODO: prompt 09.
- **MCP Servers** (`.mcp.json`) — `{ "mcpServers": {} }` (empty). TODO: prompt 04.
