# Household Investment Tracker: Learning Plan

**Goal:** learn to build, secure and run a 3-tier application by building a small but realistic one.
**Status:** PLAN ONLY. No application code exists yet. Nothing is generated until you approve this plan.
**Environment:** Windows, Docker Desktop with WSL2, project folder `C:\Dev\docker-dev`.

---

## 1. What we are building

A household investment tracker. Several people in one household record their accounts, holdings and transactions, and see portfolio value, allocation and performance.

| Tier | Technology | Container |
|---|---|---|
| Data | PostgreSQL 17 (new, dedicated) | `tracker-db` |
| API | Python 3.13, FastAPI, SQLAlchemy 2.0 (async), Alembic, Pydantic v2 | `tracker-api` |
| UI | React, TypeScript, Vite, Tailwind CSS, served by nginx | `tracker-web` |

**Why FastAPI rather than Node:** you read Python comfortably, FastAPI generates OpenAPI docs automatically (excellent for learning and for customer demos), Pydantic gives validation for free, and the async stack performs well. Node/NestJS would be a fine alternative but adds no learning value here.

**Why Vite + React + TypeScript + Tailwind:** the most common modern stack, so skills transfer. We add TanStack Query for data fetching and React Router for navigation. Nginx serves the built static files, so no Node runs in production.

### Roles

| Capability | Admin | Family admin | Family member |
|---|---|---|---|
| Create/disable households and any user | yes | no | no |
| Invite/remove members of own household | yes | yes | no |
| See all accounts in own household | no (see note) | yes | only own and accounts shared with them |
| Create/edit own accounts and transactions | n/a | yes | yes |
| Edit other members' accounts | no | yes | no |
| View audit log | all | own household | no |

*Note:* the Admin is a system operator, not an investor. Keeping Admin away from financial data is a deliberate least-privilege design and a good talking point with customers. We can revisit it.

---

## 2. Architecture

```mermaid
flowchart LR
    B[Browser] -- "HTTPS 443 (TLS)" --> W
    subgraph host["Docker Desktop / WSL2"]
      subgraph edge["edge-net (user-defined bridge)"]
        W["tracker-web<br/>nginx: TLS termination, static UI,<br/>reverse proxy /api, security headers"]
      end
      subgraph app["app-net (internal)"]
        A["tracker-api<br/>FastAPI, non-root, read-only fs"]
      end
      subgraph data["data-net (internal, no internet)"]
        D[("tracker-db<br/>PostgreSQL 17<br/>volume: pgdata")]
      end
      W -- "HTTPS :8000 (verified, optional mTLS)" --> A
      A -- "SQL :5432 (TLS optional)" --> D
    end
    S[/"Secrets and certs: files, not env vars"/] -.-> A
    S -.-> D
    S -.-> W
```

Key design decisions:

1. **Only `tracker-web` publishes a port**, bound to `127.0.0.1:8443`, so it is unreachable from the LAN. The API and DB have no published ports.
2. **Same-origin API.** The browser only talks to nginx. Nginx forwards `/api/*` to the API. This removes most CORS risk and makes cookies simple. We still configure CORS strictly so you understand it.
3. **Network segmentation.** `edge-net` connects nginx and the API. `data-net` is created with `--internal` (no route out) and connects the API and DB. Nginx can never reach the database.
4. **Encrypted hop between nginx and API.** The API serves HTTPS itself (uvicorn with a cert and key), using a server certificate issued by our local CA with the SAN `tracker-api`. Nginx connects to `https://tracker-api:8000`, verifies the certificate chain and hostname, and can optionally present a client certificate (mutual TLS) that the API requires. Traffic is therefore encrypted and authenticated even on the private Docker network. The same CA signs the Postgres certificate later.
5. **Docker DNS.** On user-defined networks containers resolve each other by name (`tracker-db`). The default bridge does not offer this, which is a core lesson.
6. **Existing Postgres container** stays untouched. This project gets its own database, volume and credentials.

An importable draw.io version of this diagram will be produced in Module 0 if you want it for slides.

---

## 3. Security model (the thread through every module)

| Area | Approach | Taught in |
|---|---|---|
| Transport | TLS everywhere: browser to nginx (mkcert local CA, HSTS), **nginx to API over HTTPS** (nginx verifies the API certificate against our CA, `proxy_ssl_verify on`; optional mutual TLS so the API only accepts nginx), optional API-to-Postgres TLS (`sslmode=verify-full`) | M3, M10 |
| Passwords | argon2id (`argon2-cffi`), per-user salt, rehash on parameter change, minimum length, breached-password check optional | M5 |
| Sessions | Short-lived (15 min) JWT access token in an `HttpOnly; Secure; SameSite=Strict` cookie, plus a rotating refresh token stored hashed in the DB and revocable. Not in localStorage, so XSS cannot steal it | M5 |
| CSRF | Double-submit token plus SameSite; explained and tested | M5 |
| Authorisation | RBAC enforced in the API (never the UI) via dependencies; every query scoped to household; tests prove a member cannot read another household | M6 |
| Secrets | Files mounted at `/run/secrets/*` (Docker secrets with Compose), never in env vars, images or git. `.gitignore` and a pre-commit secret scan | M3, M4 |
| Container hardening | Non-root user, `read_only: true` root fs with tmpfs for `/tmp`, `cap_drop: ALL`, `no-new-privileges`, resource limits, healthchecks, no shell tools in runtime images, multi-stage builds, base images pinned by digest | M2, M4 |
| DB least privilege | Separate roles: `migrator` (DDL, used only by Alembic), `app` (DML only), no superuser use by the app; optional Row-Level Security | M1, M6 |
| Input/output | Pydantic strict models, parameterised queries via SQLAlchemy, explicit response schemas (no accidental field leaks), `Decimal` for money | M5, M7 |
| Abuse controls | Rate limiting (login especially), lockout/backoff, request size limits | M8 |
| Browser hardening | CSP, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, frame-ancestors none | M8 |
| Supply chain | Lockfiles, `pip-audit`, `npm audit`, Trivy image scan, hadolint, Dependabot sketch | M9 |
| Audit | Append-only audit log of logins, role changes and data writes; structured JSON logs without secrets | M8 |

Be clear-eyed about scope: this is a hardened laptop learning environment. Part of the learning is noting what a real production deployment adds (managed secrets store, WAF, backups, monitoring, key rotation).

---

## 4. Data model (first version)

```mermaid
erDiagram
    HOUSEHOLD ||--o{ MEMBERSHIP : has
    USER ||--o{ MEMBERSHIP : joins
    USER ||--o{ ACCOUNT : owns
    HOUSEHOLD ||--o{ ACCOUNT : contains
    ACCOUNT ||--o{ TRANSACTION : records
    INSTRUMENT ||--o{ TRANSACTION : "is traded in"
    INSTRUMENT ||--o{ PRICE : "has"
    USER ||--o{ REFRESH_TOKEN : holds
    USER ||--o{ AUDIT_LOG : "acts in"
    USER { uuid id PK
      text email UK
      text password_hash
      bool is_admin
      bool is_active }
    HOUSEHOLD { uuid id PK
      text name }
    MEMBERSHIP { uuid user_id FK
      uuid household_id FK
      text role "family_admin or member" }
    ACCOUNT { uuid id PK
      uuid household_id FK
      uuid owner_id FK
      text name
      text type "brokerage, pension, savings"
      char currency
      bool shared }
    INSTRUMENT { uuid id PK
      text symbol UK
      text name
      text asset_class }
    TRANSACTION { uuid id PK
      uuid account_id FK
      uuid instrument_id FK
      text kind "buy, sell, dividend, deposit, withdrawal"
      numeric quantity
      numeric unit_price
      numeric fees
      date trade_date }
    PRICE { uuid instrument_id FK
      date as_of
      numeric close }
    REFRESH_TOKEN { uuid id PK
      uuid user_id FK
      text token_hash
      timestamptz expires_at
      timestamptz revoked_at }
    AUDIT_LOG { bigint id PK
      uuid actor_id
      text action
      jsonb detail
      timestamptz at }
```

Notes: money and quantities are `NUMERIC`, never floating point. Holdings and portfolio value are **derived** from transactions and prices (a lesson in event-style data modelling). Prices are loaded from a CSV/seed script to start; a live price feed is an optional stretch because it adds an outbound network dependency.

Indexes planned: `(account_id, trade_date DESC)` on transactions, `(instrument_id, as_of DESC)` on prices, unique `(user_id, household_id)` on memberships, partial index on active refresh tokens.

---

## 5. Proposed folder layout

```
C:\Dev\docker-dev\investment-tracker\
├── PLAN.md
├── README.md                    # how to run, updated per module
├── docker-compose.yml           # introduced in Module 4
├── docker-compose.override.yml  # dev-only tweaks (hot reload)
├── .gitignore  .dockerignore  .pre-commit-config.yaml
├── secrets/                     # git-ignored: db passwords, JWT key
├── certs/                       # git-ignored: mkcert output
├── db/
│   ├── Dockerfile               # thin wrapper over postgres image (pinned digest)
│   └── init/                    # role creation script (least privilege)
├── api/
│   ├── Dockerfile
│   ├── pyproject.toml  uv.lock
│   ├── alembic.ini  migrations/
│   ├── app/
│   │   ├── main.py  config.py  deps.py
│   │   ├── security/            # hashing, tokens, csrf, rate limit
│   │   ├── models/              # SQLAlchemy
│   │   ├── schemas/             # Pydantic
│   │   ├── routers/             # auth, users, households, accounts, transactions, portfolio
│   │   └── services/            # business logic (portfolio maths)
│   └── tests/
├── web/
│   ├── Dockerfile               # build stage (node) + runtime stage (nginx unprivileged)
│   ├── nginx/                   # nginx.conf, security headers, TLS config
│   ├── package.json  vite.config.ts  tailwind config  tsconfig.json
│   ├── src/ (api client, auth, pages, components, hooks)
│   └── tests/ (Vitest, optional Playwright)
├── scripts/                     # seed data, cert generation, scan helpers
├── docs/                        # draw.io diagram, threat-model notes
└── .github/workflows/ci.yml     # sketch only
```

---

## 6. Learning modules

Each module: **learn** (concepts), **build** (deliverables), **checkpoint** (how you know it works and that you understood it). I will explain every file I generate and why. You run the commands; I give you the exact ones.

### Module 0: Orientation and toolchain check
- **Learn:** images vs containers, layers, volumes, networks, the three-tier picture, how Docker Desktop and WSL2 relate.
- **Build:** run `docker version`, `docker compose version` (Compose v2 ships with Docker Desktop, so it is probably already installed; if not, we install or update Docker Desktop), `git --version`, `node -v`, optional `uv`. Create the folder skeleton and `.gitignore`. Draw.io architecture file.
- **Checkpoint:** all versions print; you can sketch the architecture from memory.

### Module 1: The database tier (new PostgreSQL container, plain `docker run`)
- **Learn:** user-defined networks (`docker network create --internal`), named volumes, env vs file-based credentials (`POSTGRES_PASSWORD_FILE`), roles and least privilege, `psql`.
- **Build:** `data-net`, `pgdata` volume, `tracker-db` container started by hand with a generated secret file, init script creating `migrator` and `app` roles and the `tracker` database, `REVOKE` on `public` schema.
- **Checkpoint:** `psql` as `app` can SELECT/INSERT but cannot `CREATE TABLE`; the container has no published port; the old Postgres container is unaffected.

### Module 2: API skeleton and its container
- **Learn:** FastAPI basics, dependency injection, Pydantic, config via secret files, multi-stage Docker builds, non-root users, healthchecks, read-only filesystem.
- **Build:** `/api/health` endpoint, settings loader, Dockerfile (pinned base digest, non-root, `--read-only`, `--cap-drop ALL`), run it on both networks. Serve the API over HTTPS with uvicorn (`--ssl-keyfile`, `--ssl-certfile`, cert and key mounted as secrets).
- **Checkpoint:** `docker inspect` shows non-root and read-only; the API reaches the DB by name; nothing outside the network can reach the API; `curl --cacert ca.pem https://tracker-api:8000/api/health` works from a container on the network and plain `http://` is refused.

### Module 3: Front-end skeleton, nginx and TLS
- **Learn:** how TLS and certificate authorities work; mkcert; nginx as reverse proxy; static hosting; why the UI container has no Node at runtime.
- **Build:** Vite + React + TS + Tailwind "hello" page calling `/api/health`; nginx config with TLS 1.2/1.3, HSTS and `/api` proxy; local CA via mkcert, issuing a certificate for nginx (`localhost`) and one for the API (`tracker-api`); nginx upstream over HTTPS with `proxy_ssl_verify on`, `proxy_ssl_trusted_certificate` and `proxy_ssl_name`; stretch: mutual TLS (`proxy_ssl_certificate` on nginx, `ssl_cert_reqs=CERT_REQUIRED` on the API); Dockerfile using `nginx-unprivileged`; Docker secrets for private keys.
- **Checkpoint:** `https://localhost:8443` shows a padlock with no browser warning; `http` is redirected or refused; `curl` to the API from the host fails; a deliberately wrong certificate or hostname makes nginx return 502 (proving verification is on); a packet capture on the Docker network shows no plaintext.

### Module 4: Docker Compose
- **Learn:** declarative vs imperative, translating `docker run` into `docker-compose.yml`, networks, secrets, healthchecks and `depends_on: condition: service_healthy`, resource limits, dev override file.
- **Build:** a single compose file for all three tiers, with hardening flags and secrets, and `docker compose up -d --build`.
- **Checkpoint:** one command brings up the whole stack; `docker compose down` and `up` preserves data.

### Module 5: Data layer and authentication
- **Learn:** SQLAlchemy 2.0 async, Alembic migrations, argon2id, JWT anatomy and pitfalls, cookies (`HttpOnly`, `Secure`, `SameSite`), refresh rotation, CSRF.
- **Build:** models and first migration (run with the `migrator` role), register/login/logout/refresh/me endpoints, seed script for an Admin, login page and auth context in the UI.
- **Checkpoint:** login works through nginx over HTTPS; token is not visible to JavaScript; a stolen expired token fails; password hashes in the DB look right; tests for auth pass.

### Module 6: Households, roles and authorisation
- **Learn:** authentication vs authorisation, RBAC, object-level authorisation (the most common real-world API flaw, "IDOR"), optional Postgres Row-Level Security as defence in depth.
- **Build:** household and membership endpoints, invitation flow (simple, token based), permission dependencies, admin screens, role-aware navigation in the UI.
- **Checkpoint:** a permission matrix test suite proves each role can and cannot do what section 1 says, including cross-household access attempts returning 404/403.

### Module 7: Core investment features
- **Learn:** designing REST resources, pagination, filtering, `Decimal` money handling, deriving holdings from transactions, SQL aggregation.
- **Build:** accounts, instruments, transactions CRUD; CSV import; portfolio endpoints (holdings, value, allocation by asset class, simple return); UI pages with tables, forms and a couple of charts.
- **Checkpoint:** seeded demo household shows correct holdings and totals that you can verify by hand against the transactions.

### Module 8: Hardening the application
- **Learn:** rate limiting, lockout, CSP and other headers, CORS done properly, request limits, audit logging, structured logs, error handling that does not leak.
- **Build:** slowapi (or nginx `limit_req`) on login, security headers in nginx, strict CSP, audit log writer and viewer, log redaction.
- **Checkpoint:** run a header check (securityheaders-style) locally, brute-force the login and see throttling, confirm no secret appears in logs.

### Module 9: Testing and supply-chain security
- **Learn:** test pyramid, fixtures and a throwaway test database, component tests, dependency and image scanning.
- **Build:** pytest + httpx async tests (auth, RBAC, portfolio maths), Vitest component tests, optional Playwright end-to-end flow, `pip-audit`, `npm audit`, Trivy, hadolint, pre-commit hooks, **CI sketch** (`ci.yml`: lint, test, scan, build).
- **Checkpoint:** one command runs everything green; an intentionally vulnerable dependency gets flagged.

### Module 10: Performance, usability and optional TLS to the database
- **Learn:** TLS session reuse and keepalive on the nginx-to-API hop (so HTTPS adds little latency), `EXPLAIN ANALYZE`, indexes, N+1 queries, connection pooling, async benefits, HTTP caching and gzip/brotli, UI performance (code splitting, query caching), accessibility basics.
- **Build:** load seed data (~100k transactions), measure before and after indexing, add pagination everywhere, short-TTL caching of portfolio summaries, responsive layout, keyboard and screen-reader pass (axe), loading and error states, dark mode optional. Optional: Postgres server TLS with `verify-full`.
- **Checkpoint:** key endpoints respond in well under 200 ms on the seeded dataset; Lighthouse accessibility score of 90 or more.

### Module 11 (wrap-up): Operations and the story for customers
- **Learn:** backups (`pg_dump` and volume snapshots), restore drill, secret rotation, upgrade path, what changes for cloud deployment (managed DB, secrets manager, ingress).
- **Build:** backup/restore script, runbook, a one-page value and architecture summary suitable for a customer conversation.
- **Checkpoint:** you restore a backup into a fresh container and the app works.

---

## 7. CI sketch (Module 9)

```
on: pull_request
jobs:
  api:  uv sync → ruff → mypy → pytest (service container: postgres) → pip-audit
  web:  npm ci → eslint → tsc → vitest → npm audit
  images: hadolint → docker build → trivy image scan (fail on HIGH/CRITICAL)
  e2e (optional): compose up → playwright
```

---

## 8. Ground rules for how we work

- One module at a time; I generate code for a module only after you confirm the previous checkpoint.
- Every command is shown with an explanation of what each flag does. Windows specifics (PowerShell vs WSL shell, line endings, path mounts) are called out. Run Docker work from the WSL filesystem or with care for bind-mount performance; we will decide this in Module 0.
- Secrets never go in chat, git or images. We generate them locally with a script.
- Versions are pinned and re-verified at generation time rather than trusted from this plan.

## 9. Open assumptions to confirm

1. Port `8443` on localhost is free (otherwise we pick another).
2. You are happy installing `mkcert` (a small Windows binary) for the local CA.
3. A certificate lifetime of ~1 year for the internal API/nginx certs is fine (we practise rotation in Module 11).
4. Git is available; a local repo is enough (no GitHub needed).
5. Admin does not see investment data (section 1 note).
6. Prices come from seed/CSV first; live price feed is a stretch goal.
7. Optional extras (Playwright, RLS, DB TLS, mutual TLS) are included but can be skipped.
