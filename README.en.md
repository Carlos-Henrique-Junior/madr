# MADR — My Digital Romance Collection

API for the final project of the [FastAPI do Zero](https://fastapidozero.dunossauro.com/estavel/15/) course:
a digital collection of books and novelists, with accounts, JWT authentication and CRUD.

## Stack

| Layer | Choice |
|---|---|
| Language | Python 3.13+ (`python:3.13-slim` image) |
| Framework | FastAPI |
| ORM | SQLAlchemy 2 async (`mapped_as_dataclass`) |
| Database | PostgreSQL 17 in production; async SQLite in tests |
| Migrations | Alembic |
| Auth | JWT (`pyjwt`, HS256, 60 min, `sub` = email) + `pwdlib`/argon2 |
| Tests | pytest + pytest-asyncio + httpx (ASGI transport) — **98 tests**, 100% on the API and 89% on the web |
| Frontend | Jinja2 + HTMX served by FastAPI itself (no Node, no build) |
| Container | Docker + Docker Compose |
| CI | GitHub Actions (tests on 3.13/3.14 + migrations against Postgres) |

## How to run

### With Docker (recommended)

```bash
cp .env.example .env          # set SECRET_KEY; without it compose refuses to start
docker compose up --build
```

The API comes up at `http://localhost:8000` (host port configurable via `API_PORT`
in `.env`) and applies `alembic upgrade head` on start.
Interactive documentation at `/docs`.

The container runs as an unprivileged user (`appuser`, uid 10001), has a healthcheck
at `/health`, restarts itself (`unless-stopped`) and Postgres only publishes the port
on `127.0.0.1:5432` — the database is not exposed to the network.
End-to-end verification (build, health, real writes and persistence):

```bash
scripts/docker_check.sh
```

### Local

```bash
python3.13 -m venv .venv && source .venv/bin/activate
pip install . pytest pytest-asyncio pytest-cov httpx freezegun ruff
cp .env.example .env
alembic upgrade head
uvicorn madr.app:app --reload
```

### Tests

```bash
pytest          # 98 tests; total branch coverage of 69% (routers 68–75%, web 54%)
ruff check .
```

## Web interface

The same application serves a Jinja2 + HTMX interface, with no Node and no build step:

| Route | Description |
|---|---|
| `GET /login` / `POST /login` | form that stores the JWT in an `httpOnly` cookie (`samesite=lax`) |
| `POST /sair` | deletes the cookie |
| `GET /painel` | collection metrics and latest registrations |
| `GET /livros` | list with title search, year filter and pagination of 20 |
| `GET /livros/tabela` | HTMX fragment used by incremental search and deletions |
| `GET /livros/novo`, `POST /livros` | book registration |
| `GET /livros/{id}/editar`, `POST /livros/{id}` | book editing |
| `GET /romancistas` + `/romancists/tabela` | list, search and deletion |
| `GET /romancistas/novo`, `POST /romancistas` | novelist registration |
| `GET /romancistas/{id}/editar`, `POST /romancistas/{id}` | novelist editing |

The JSON API remains at `/` and in the routers (`/conta`, `/livro`, `/romancista`, `/token`),
and the dashboard lives at `/painel` so it does not compete with the API's root route.
Interface tests use the same in-memory SQLite database and the same `client` as the
API tests.

## Endpoints

| Method | Route | Auth | Description |
|---|---|---|---|
| POST | `/conta` | no | Creates account (201) |
| PUT | `/conta/{id}` | yes | Updates one's own account |
| DELETE | `/conta/{id}` | yes | Deletes one's own account |
| POST | `/token` | no | Login (form: `username`=email, `password`) |
| POST | `/refresh-token` | yes | Renews the access token |
| POST | `/livro` | yes | Creates book (201) |
| GET | `/livro?titulo=&ano=&limit=&offset=` | no | Lists/filters books |
| GET | `/livro/{id}` | no | Book detail |
| PATCH | `/livro/{id}` | yes | Changes book |
| DELETE | `/livro/{id}` | yes | Deletes book |
| POST | `/romancista` | yes | Creates novelist (201) |
| GET | `/romancista?nome=&limit=&offset=` | no | Lists/filters novelists |
| GET | `/romancista/{id}` | no | Novelist detail |
| PATCH/PUT | `/romancista/{id}` | yes | Changes novelist |
| DELETE | `/romancista/{id}` | yes | Deletes novelist (and their books) |

## Decisions

1. **Single error format.** The spec asks for `{"message": "..."}`; FastAPI responds
   `{"detail": "..."}` by default. A global handler converts every `HTTPException`
   to `{"message": ...}`. Validation errors follow Pydantic's 422.
2. **Divergence in the login.** The "Erros de autenticação" section asks for
   `400 {"message": "Email ou senha incorretos"}`; a Gherkin scenario uses
   `detail: "Incorrect email or password"`. The spec's text, in Portuguese, prevailed.
3. **POST /livro returns 201.** The text mentions 200; the Gherkin scenario and the REST
   convention call for 201; I kept 201 (it was the course's behavior).
4. **PATCH and PUT on `/romancista/{id}`.** The spec mentions PATCH, the scenario uses
   PUT — both routes exist and share the same implementation.
5. **Sanitization** (`madr/sanitize.py`): decodes HTML entities (`&nbsp;`), replaces
   punctuation with spaces, collapses spaces, trims and lowercases, preserving
   accents. Applied to `titulo` and `nome` before any write and also in search filters.
6. **Pagination** with `limit` (default 20, max 100) and `offset` (≥ 0) on all
   listings; response in the `{"livros": [...]}` / `{"romancistas": [...]}` format.
7. **Novelist with books** is deleted in cascade: the endpoint removes the books first
   (SQLite only honors `ON DELETE CASCADE` with the PRAGMA enabled, so the removal is
   explicit and deterministic on both databases).
8. **Email normalized** to lowercase on account creation/update, so uniqueness and
   login do not depend on the typed capitalization.
