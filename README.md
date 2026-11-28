# FastAPI Boilerplate

A FastAPI service template. Requests go from endpoints to services to repositories, and the
services depend only on a repository protocol. Two adapters implement that protocol: one for
PostgreSQL, MySQL and SQLite (async SQLAlchemy 2.0) and one for MongoDB (PyMongo's async
client). A shared contract test suite runs the same assertions against both adapters.

Stack: Python 3.13+, FastAPI, SQLAlchemy 2.0, Alembic, Pydantic v2, structlog, uv.

## Features

- `DB_BACKEND` or `DATABASE_URL` selects PostgreSQL, MySQL, SQLite or MongoDB, and
  `src/app/api/deps.py` injects the matching repository.
- Contract tests in `tests/integration/test_repository_contract.py`.
- `scripts/setup.sh` finds a running database server, or falls back to SQLite.
- RFC 7807-style JSON for every error response, including validation and database errors.
- structlog logging (console or JSON) with request IDs.
- Alembic migrations written to run on all three SQL backends.
- Settings validated at startup, with extra checks when `ENVIRONMENT=production`.
- Ruff, strict mypy, and a pytest suite that needs no database server.

## Requirements

- Python 3.13 or newer. The setup script installs it with uv. CI tests 3.13 and 3.14.
- Linux or macOS. On Windows, WSL2 is recommended.
- For `scripts/setup.sh`: bash, `curl` or `wget`, and `python3`.
- A database server is optional. Without one the project uses SQLite.

## Quick start

```bash
git clone https://github.com/Akshat-Pandey16/fastapi-boilerplate.git
cd fastapi-boilerplate
./scripts/setup.sh
make dev
```

Open <http://localhost:8000/docs> for the interactive docs, or call the API directly:

```bash
curl http://localhost:8000/api/v1/health
curl -X POST http://localhost:8000/api/v1/users \
  -H 'Content-Type: application/json' \
  -d '{"username": "alice", "email": "alice@example.com"}'
curl http://localhost:8000/api/v1/users
```

`scripts/setup.sh` installs uv (it asks first) and the Python version in `.python-version`. It
probes `DB_HOST` (default `localhost`) for PostgreSQL on 5432, MySQL on 3306 and MongoDB on
27017, and picks SQLite if nothing answers. It then creates `.env` from `.env.example` with a
generated `SECRET_KEY`, installs dependencies (with the MySQL or MongoDB extra if needed),
checks the connection and runs the migrations. It is safe to re-run: an existing `.env` is kept,
except that an auto-detected backend that refuses the connection is switched to `sqlite`.

```bash
./scripts/setup.sh --db sqlite   # skip detection (auto, postgres, mysql, sqlite, mongodb)
./scripts/setup.sh --yes         # never prompt
./scripts/setup.sh --help        # also: --python X.Y, --no-install, --no-migrate
```

## Choosing a database

Set `DB_BACKEND` in `.env`. Or set `DATABASE_URL`, which replaces the connection values
(`DB_HOST`, `DB_USER` and so on); the backend is then taken from the URL scheme.

```bash
DB_BACKEND=postgres     # default
DB_BACKEND=sqlite       # no server; file at DB_SQLITE_PATH (default app.db)
DB_BACKEND=mysql        # needs: uv sync --extra mysql
DB_BACKEND=mongodb      # needs: uv sync --extra mongodb

DATABASE_URL=postgresql+asyncpg://user:pass@host:5432/db
DATABASE_URL=postgres://user:pass@host:5432/db   # the async driver is added for you
```

The PostgreSQL (asyncpg) and SQLite (aiosqlite) drivers are always installed. MySQL (aiomysql)
and MongoDB (pymongo) are optional extras.

Differences between backends:

- `DB_POOL_SIZE`, `DB_MAX_OVERFLOW`, `DB_POOL_PRE_PING` and `DB_POOL_RECYCLE` apply to
  PostgreSQL and MySQL only.
- `DB_STATEMENT_TIMEOUT_MS` sets `statement_timeout` on PostgreSQL and the server selection
  timeout on MongoDB. MySQL and SQLite ignore it.
- SQLite connections run with `foreign_keys=ON`, WAL journaling, `synchronous=NORMAL` and a
  5-second busy timeout.
- MongoDB has no migrations. Its unique indexes are defined in `INDEXES` in
  `src/app/repositories/mongo/user.py` and created at startup. Alembic exits with an error when
  the backend is MongoDB. The database name always comes from `DB_NAME`, even with
  `DATABASE_URL`.

## Project layout

Each layer calls only the one below it. Endpoints parse the request and return a Pydantic
model. Services hold the business rules and raise `AppException` subclasses. Repositories hold
every query and return records from `domain/`, never ORM objects or raw documents, which is why
one `UserService` works on both SQL and MongoDB.

```text
src/app/
├── main.py              App factory: middleware, error handlers, routers
├── __main__.py          python -m app: uvicorn with API_HOST, API_PORT, API_WORKERS
├── api/deps.py          Picks the SQL or MongoDB repository for the configured backend
├── api/v1/endpoints/    health.py, users.py (registered in api/v1/router.py)
├── core/                Settings, logging, middleware, exceptions and handlers, lifespan
├── db/                  SQLAlchemy Base, UTC timestamp type, SQL session, MongoDB client
├── domain/              UserRecord, returned by both adapters
├── models/              SQLAlchemy tables (SQL backends only)
├── schemas/             Request and response models, pagination, error schema
├── repositories/
│   ├── protocols.py     UserRepository protocol
│   ├── sql/             PostgreSQL, MySQL and SQLite adapter
│   └── mongo/           MongoDB adapter and its indexes
└── services/            Business rules
```

## API

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/api/v1/health` | Liveness. Does not touch the database. |
| GET | `/api/v1/health/ready` | Readiness. Pings the database and returns 503 if it is unreachable. |
| GET | `/api/v1/users` | Paginated list: `?page=1&size=20` (size 1 to 100). |
| POST | `/api/v1/users` | Create. 409 if the username or email is taken. |
| GET | `/api/v1/users/{user_id}` | Fetch by UUID. |
| PATCH | `/api/v1/users/{user_id}` | Partial update. |
| DELETE | `/api/v1/users/{user_id}` | Delete. Returns 204. |

Conventions:

- IDs are UUIDs. Timestamps are timezone-aware UTC on every backend.
- List responses contain `items`, `total`, `page`, `size`, `pages`, `has_next` and `has_prev`,
  ordered newest first by `created_at` with `id` as a tiebreaker.
- Request bodies reject unknown fields with a 422.
- Responses carry `X-Request-ID` (the incoming value, or a new UUID) and `X-Response-Time-ms`.
  Responses over 1 KB are gzip-compressed when the client accepts it.
- Errors use one RFC 7807-style body:

```json
{
  "type": "about:blank#conflict",
  "title": "Conflict",
  "status": 409,
  "code": "conflict",
  "detail": "Username already taken.",
  "instance": "http://localhost:8000/api/v1/users",
  "errors": { "field": "username" }
}
```

## Adding a resource

Copy the user files and rename them. For a `posts` resource:

1. Model: `src/app/models/post.py`. Export it from `src/app/models/__init__.py`, or Alembic will
   not see it.
2. Schemas: `src/app/schemas/post.py` with `PostCreate`, `PostUpdate` and `PostPublic`.
3. Repository: a protocol in `repositories/protocols.py`, an adapter in
   `repositories/sql/post.py` that subclasses `BaseSqlRepository[Post]`, and one under
   `repositories/mongo/` if you use MongoDB.
4. Wiring: a dependency in `api/deps.py` that returns the adapter for the configured backend.
5. Service: `src/app/services/post.py`. Raise `NotFoundError` or `ConflictError`; the handlers
   turn them into 404 and 409.
6. Endpoints: `src/app/api/v1/endpoints/posts.py`, registered in `src/app/api/v1/router.py`:
   `router.include_router(posts.router, prefix="/posts", tags=["posts"])`.
7. Migration: `make makemigration MSG="add posts"`, read the generated file, then `make migrate`.
8. Tests: the `client` fixture in `tests/conftest.py` runs the app on a fresh in-memory SQLite
   database.

## Commands

| Command | What it does |
| --- | --- |
| `make dev` | Run with auto-reload on port 8000 (`PORT=...` to change it) |
| `make run` | Run with uvicorn using `API_HOST`, `API_PORT` and `API_WORKERS` from `.env` |
| `make test` / `make test-cov` | Run the tests, without or with a coverage report |
| `make check` | Format, lint with fixes, type-check, then test |
| `make migrate` / `make downgrade` | Apply pending migrations / undo the last one |
| `make makemigration MSG="..."` | Autogenerate a migration from model changes |
| `make db-reset` | Downgrade to base and upgrade again. Deletes all data; asks first. |
| `make doctor` | Print the uv and Python versions and the configured backend |

`make help` lists every target.

## Migrations

Autogenerate renders SQL for the backend it ran against. If you support more than one SQL
backend, check the generated defaults: `sa.func.now()` compiles per dialect, `sa.text("now()")`
does not. `alembic/versions/0001_create_users_table.py` uses the portable form. On SQLite,
`alembic/env.py` turns on batch mode, because SQLite cannot alter most things in place.

## Tests and CI

```bash
make test                 # all tests
uv run pytest -m unit     # unit tests only, no I/O
```

Each test gets its own in-memory SQLite database (`tests/conftest.py`), so no server is needed.
The MongoDB cases of the contract tests skip themselves when nothing answers on
`localhost:27017`.

CI (`.github/workflows/ci.yml`) runs on pushes and pull requests to `main`:

- Ruff (format check and lint) and mypy.
- The test suite on Python 3.13 and 3.14.
- A backend job with PostgreSQL 17 and MongoDB 8 services. It applies the migrations to
  PostgreSQL, runs the contract tests with the MongoDB cases against the real server, then
  starts the app on each backend, checks `/api/v1/health/ready` and creates a user.
- `setup.sh --yes` on clean Ubuntu and macOS runners, followed by a check that the app answers
  on `/api/v1/health`.

To run the same tools before each commit: `uv run pre-commit install`.

## Configuration

Settings are defined in `src/app/core/config.py` and read from the environment or `.env`. They
are validated when the app is imported, so an invalid value stops startup. `.env.example` lists
every variable with its default.

- API docs (`/docs`, `/redoc`, `/api/openapi.json`) are served in every environment except
  `production`.
- With `ENVIRONMENT=production`, startup fails if `SECRET_KEY` is empty or the default from
  `config.py`, if `DEBUG` is true, or if `CORS_ORIGINS` contains `*` while
  `CORS_ALLOW_CREDENTIALS` is true.
- `ENVIRONMENT=test` skips the database check at startup.
- `LOG_JSON=true` switches logs from console output to JSON.
- CORS middleware is added only when `CORS_ORIGINS` is set.

## Deployment

```bash
uv sync --frozen --no-dev
uv run --frozen --no-dev alembic upgrade head
uv run --frozen --no-dev python -m app
```

Keep `--no-dev` on `uv run` as well; without it, uv installs the dev group again.

Before going live:

- Set `ENVIRONMENT=production`, `DEBUG=false` and `LOG_JSON=true`.
- Set `SECRET_KEY` to a random value: `python -c "import secrets; print(secrets.token_urlsafe(48))"`.
- List explicit origins in `CORS_ORIGINS`.
- Set `API_HOST=0.0.0.0` if the proxy reaches the app over the network (the default is
  `127.0.0.1`).
- Size `API_WORKERS` with the database in mind. Each worker has its own pool of up to
  `DB_POOL_SIZE + DB_MAX_OVERFLOW` connections (30 by default), and the total must stay below
  the server's `max_connections`.
- Run the app behind a reverse proxy. In production, `python -m app` trusts `X-Forwarded-*`
  headers from any address.
- Use `/api/v1/health` as the liveness probe and `/api/v1/health/ready` as the readiness probe.

## Troubleshooting

- `password authentication failed` at startup: the credentials in `.env` do not match the
  server. Fix `DB_USER` and `DB_PASSWORD`, or set `DB_BACKEND=sqlite` and run `make migrate`.
- `relation "users" does not exist` (PostgreSQL) or `no such table: users` (SQLite): run
  `make migrate`.
- `ModuleNotFoundError: No module named 'app'`: run through uv (`make dev`, `uv run ...`), not a
  bare `python`.

## Limitations

- There is no authentication or authorization. `SECRET_KEY` is checked in production but no code
  uses it yet, the user endpoints are open, and `POST /api/v1/users` accepts `is_superuser` from
  the client.
- MySQL uses the same SQL adapter but is not tested against a real MySQL server in CI.
- The SQL side of the contract tests runs on in-memory SQLite. In CI, PostgreSQL is covered by
  the migration step and the startup check, not by the contract tests.
- MongoDB writes are single-document (`commit()` is a no-op). A duplicate username or email that
  gets past the service's pre-check under concurrent requests returns 500, because only the SQL
  `IntegrityError` is mapped to 409.

## License

MIT. See [LICENSE](LICENSE).
