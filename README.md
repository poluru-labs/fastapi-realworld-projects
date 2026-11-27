# FastAPI Real-World Projects

Hands-on FastAPI backends across three tracks. **72** project folders: **25** beginner, **25** intermediate, and **22** advanced (including `starter`). Each app is self-contained with `app/`, `tests/`, `pyproject.toml` (and often `requirements.txt`), a `Dockerfile`, and a project README.

Most samples expose long-form OpenAPI text in `app/main.py`, plus Swagger, ReDoc, Pytest, and Ruff. Advanced apps add async SQLAlchemy, Alembic, optional Docker Compose (Postgres), and domain patterns such as tenancy, WebSockets, billing, and policy engines.

Maintained by [Poluru Labs](https://polurus.com). Source: [github.com/poluru-labs/fastapi-realworld-projects](https://github.com/poluru-labs/fastapi-realworld-projects).

## Structure

| Track | Folder | Count | Focus |
| --- | --- | ---: | --- |
| Beginner | [`beginner/`](beginner/) | 25 | Versioned `/api/v1`, Pydantic, in-memory or SQLite repos, Pytest |
| Intermediate | [`intermediate/`](intermediate/) | 25 | JWT (and API keys where noted), publishing workflows, richer domain rules |
| Advanced | [`advanced/`](advanced/) | 22 | Multitenancy, realtime, schedulers, event sourcing, identity, RAG, agents, plus `starter` |

There is no root monorepo install. Work inside one project folder. Copy [`advanced/starter`](advanced/starter/) when bootstrapping a new advanced service.

## Beginner (25)

| Folder | Theme |
| --- | --- |
| [`fastapi-hello-api`](beginner/fastapi-hello-api/) | Minimal API starter |
| [`fastapi-todo`](beginner/fastapi-todo/) | Todos with filters and complete/reopen |
| [`fastapi-notes`](beginner/fastapi-notes/) | Notes CRUD |
| [`fastapi-bookmarks`](beginner/fastapi-bookmarks/) | Bookmarks |
| [`fastapi-recipes`](beginner/fastapi-recipes/) | Recipe box — filters, cuisines, featured flag |
| [`fastapi-book-catalog`](beginner/fastapi-book-catalog/) | Library catalog |
| [`fastapi-product-catalog`](beginner/fastapi-product-catalog/) | Product catalog |
| [`fastapi-contact-book`](beginner/fastapi-contact-book/) | Contacts |
| [`fastapi-expense-tracker`](beginner/fastapi-expense-tracker/) | Personal expenses |
| [`fastapi-habit-tracker`](beginner/fastapi-habit-tracker/) | Habits |
| [`fastapi-journal`](beginner/fastapi-journal/) | Journal entries |
| [`fastapi-flashcards`](beginner/fastapi-flashcards/) | Flashcards |
| [`fastapi-quiz`](beginner/fastapi-quiz/) | Quizzes |
| [`fastapi-polls`](beginner/fastapi-polls/) | Polls |
| [`fastapi-events`](beginner/fastapi-events/) | Events |
| [`fastapi-gradebook`](beginner/fastapi-gradebook/) | Students, courses, grades |
| [`fastapi-movie-watchlist`](beginner/fastapi-movie-watchlist/) | Movie watchlist |
| [`fastapi-support-tickets`](beginner/fastapi-support-tickets/) | Support tickets |
| [`fastapi-url-shortener`](beginner/fastapi-url-shortener/) | URL shortener with click tracking |
| [`fastapi-unit-converter`](beginner/fastapi-unit-converter/) | Temperature, distance, weight |
| [`fastapi-text-analyzer`](beginner/fastapi-text-analyzer/) | Text counts and transforms |
| [`fastapi-calculator-mock`](beginner/fastapi-calculator-mock/) | Calculator mock |
| [`fastapi-file-upload`](beginner/fastapi-file-upload/) | Multipart uploads |
| [`fastapi-image-metadata`](beginner/fastapi-image-metadata/) | Image metadata (Pillow) |
| [`fastapi-weather`](beginner/fastapi-weather/) | Locations, current/forecast weather |

Typical layout: `app/main.py`, `core/`, `api/v1/endpoints/`, `schemas/`, `repositories/`, `services/`, `tests/api/v1/`.

## Intermediate (25)

| Folder | Theme |
| --- | --- |
| [`authentication-services`](intermediate/authentication-services/) | Auth-focused service patterns |
| [`fastapi-blog`](intermediate/fastapi-blog/) | JWT, drafts vs published, comments |
| [`fastapi-ecommerce`](intermediate/fastapi-ecommerce/) | Catalog, carts, checkout |
| [`fastapi-inventory`](intermediate/fastapi-inventory/) | On-hand quantities and movements |
| [`fastapi-job-board`](intermediate/fastapi-job-board/) | Postings and applications |
| [`fastapi-helpdesk`](intermediate/fastapi-helpdesk/) | Tickets, replies, categories |
| [`fastapi-team-tasks`](intermediate/fastapi-team-tasks/) | Teams, membership, task board |
| [`fastapi-subscriptions`](intermediate/fastapi-subscriptions/) | Plans and customer subscriptions |
| [`fastapi-appointments`](intermediate/fastapi-appointments/) | Provider roster and bookings |
| [`fastapi-event-registration`](intermediate/fastapi-event-registration/) | Events, registrations, waitlist |
| [`fastapi-restaurant-orders`](intermediate/fastapi-restaurant-orders/) | Menu and order workflow |
| [`fastapi-personal-finance`](intermediate/fastapi-personal-finance/) | Accounts, transactions, posting |
| [`fastapi-learning`](intermediate/fastapi-learning/) | Courses, lessons, enrollments |
| [`fastapi-social-feed`](intermediate/fastapi-social-feed/) | Explore vs feed, visibility |
| [`fastapi-realtime-chat`](intermediate/fastapi-realtime-chat/) | Rooms, history, WebSocket push |
| [`fastapi-notifications`](intermediate/fastapi-notifications/) | Owned notifications |
| [`fastapi-webhook-inbox`](intermediate/fastapi-webhook-inbox/) | Signed ingest endpoints |
| [`fastapi-csv-import`](intermediate/fastapi-csv-import/) | CSV import jobs |
| [`fastapi-media-processing`](intermediate/fastapi-media-processing/) | Assets and processing presets |
| [`fastapi-report-generator`](intermediate/fastapi-report-generator/) | Templates and metrics catalog |
| [`fastapi-api-aggregator`](intermediate/fastapi-api-aggregator/) | Parallel mock aggregates, idempotency |
| [`fastapi-api-keys`](intermediate/fastapi-api-keys/) | Hashed API keys, scopes, JWT or `X-Api-Key` |
| [`fastapi-document-library`](intermediate/fastapi-document-library/) | Folders, documents, publish/revisions |
| [`fastapi-feature-flags`](intermediate/fastapi-feature-flags/) | Rollouts, allowlists, runtime evaluate |
| [`fastapi-uptime-monitor`](intermediate/fastapi-uptime-monitor/) | Mock probes, pause, public status pages |

## Advanced (22)

| Folder | Theme |
| --- | --- |
| [`starter`](advanced/starter/) | Lean advanced scaffold (health, Alembic, async SQLAlchemy) |
| [`fastapi-multitenant-saas`](advanced/fastapi-multitenant-saas/) | JWT + `X-Tenant-Slug`, roles, plan limits |
| [`fastapi-multitenant-rag`](advanced/fastapi-multitenant-rag/) | Tenant-scoped RAG ingest, chunking, query |
| [`fastapi-policy-authorization`](advanced/fastapi-policy-authorization/) | RBAC/ABAC rules, `/policy/evaluate` |
| [`fastapi-identity-gateway`](advanced/fastapi-identity-gateway/) | OAuth-style clients, token, userinfo, introspection |
| [`fastapi-agent-workflows`](advanced/fastapi-agent-workflows/) | Agent/tool step workflows, idempotent runs |
| [`fastapi-code-execution`](advanced/fastapi-code-execution/) | Restricted exec, runner key, idempotent runs |
| [`fastapi-experimentation`](advanced/fastapi-experimentation/) | A/B experiments, assignments, events |
| [`fastapi-workflow-engine`](advanced/fastapi-workflow-engine/) | Definitions, instances, transitions |
| [`fastapi-distributed-chat`](advanced/fastapi-distributed-chat/) | Chat with outbox and leases |
| [`fastapi-distributed-orders`](advanced/fastapi-distributed-orders/) | Idempotent orders across services |
| [`fastapi-distributed-scheduler`](advanced/fastapi-distributed-scheduler/) | Leased jobs and retries |
| [`fastapi-collaborative-editor`](advanced/fastapi-collaborative-editor/) | Collaborative editing |
| [`fastapi-realtime-analytics`](advanced/fastapi-realtime-analytics/) | Streams, metrics, alerts |
| [`fastapi-event-sourced-wallet`](advanced/fastapi-event-sourced-wallet/) | Append-only events, balance projection |
| [`fastapi-webhook-delivery`](advanced/fastapi-webhook-delivery/) | Outbound webhook delivery |
| [`fastapi-usage-billing`](advanced/fastapi-usage-billing/) | Usage meters, subscriptions, invoices |
| [`fastapi-ticket-booking`](advanced/fastapi-ticket-booking/) | Timed holds without overselling |
| [`fastapi-rate-limiter`](advanced/fastapi-rate-limiter/) | Rate limits and client policies |
| [`fastapi-resumable-files`](advanced/fastapi-resumable-files/) | Resumable multipart uploads |
| [`fastapi-location-tracking`](advanced/fastapi-location-tracking/) | Trackers, geofences, trails |
| [`fastapi-iot-telemetry`](advanced/fastapi-iot-telemetry/) | Devices, telemetry, alerts |

## Getting started

Python **3.11+** (see each project’s `pyproject.toml`).

```bash
git clone https://github.com/poluru-labs/fastapi-realworld-projects.git
cd fastapi-realworld-projects/beginner/fastapi-recipes
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
cp .env.example .env        # when present
uvicorn app.main:app --reload
```

| URL / command | Purpose |
| --- | --- |
| http://127.0.0.1:8000/docs | Swagger UI (read `app/main.py` description too) |
| http://127.0.0.1:8000/redoc | ReDoc |
| `pytest -v` | Project tests (often in-memory SQLite in `tests/conftest.py`) |
| `ruff check app tests` | Lint |
| `alembic upgrade head` | Apply migrations (advanced / DB-backed apps) |
| `python -m scripts.seed_data` | Seed demo data when the project provides it |
| `docker compose up --build` | Postgres + API on many advanced samples |

## What you practice

- Routers under `/api/v1`, Pydantic models, and OpenAPI tags plus long API descriptions
- Layered design: endpoints → services → repositories; `AppError` → `{"detail": "..."}`
- HTTP semantics (`401` / `403` / `404` / `409` / `413` / `422`)
- Auth patterns: JWT, refresh rotation, API keys, admin/runner keys, tenant headers, OAuth-shaped tokens
- Data: async SQLAlchemy, Alembic, seeds, idempotency headers, background and realtime patterns on higher tracks

## License

[MIT](LICENSE) © 2026 [Subrahmanyam Poluru](https://polurus.com) / Poluru Labs
