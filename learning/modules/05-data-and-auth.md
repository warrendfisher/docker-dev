# Module 5: Data layer and authentication

**Time:** 5 hours (the biggest module; split it over sessions). **Reference:** `api/app/models.py`, `migrations/`, `security/*`, `routers/auth.py`, `routers/users.py`, `web/src/{api,auth}.ts*`, `web/src/pages/Login.tsx`, `api/tests/test_auth.py`.

## Learning goals
* Model data with SQLAlchemy 2.0 and evolve it with Alembic migrations.
* Hash passwords properly and explain every parameter choice.
* Implement login, logout and refresh using HttpOnly cookies, rotating refresh tokens and CSRF protection, and explain *why* each part exists.

## Concepts
* **Migrations.** Never `create_all` in production. Alembic keeps an ordered, reviewable history. Autogenerate (`alembic revision --autogenerate`) *proposes* a migration; always read it. Ours runs as `tracker_migrator`.
* **argon2id** is a memory-hard password hash: attackers with GPUs gain little. Each hash embeds its salt and parameters, so parameters can be raised later and old hashes upgraded on next login (`check_needs_rehash`).
* **Timing and enumeration.** Unknown e-mail and wrong password must look identical in both response and *time* (we hash a dummy password when the user is unknown). Lockout after 5 failures plus rate limits slow guessing.
* **Where does the session live?** In `localStorage` any XSS can read a token. In an **HttpOnly** cookie JavaScript cannot read it at all. `Secure` = only over HTTPS. `SameSite=Strict` = never sent on cross-site requests.
* **Access + refresh.** Access token: JWT, 15 minutes, stateless. Refresh token: random opaque string, 7 days, only its SHA-256 is stored, **single use** (rotated at each refresh). If an *old* refresh token is replayed, someone copied it, so we revoke the whole family.
* **JWT pitfalls we avoid:** we pin `algorithms=["HS256"]` (never trust the header's `alg`), require `exp/iat/sub/iss`, check a `typ` claim, keep secrets out of the payload.
* **CSRF.** Browsers attach cookies automatically, so another site could trigger a state-changing request. Our double-submit scheme: a readable `csrf_token` cookie must be echoed in `X-CSRF-Token`. A foreign site can send the cookie but cannot read it to copy it into the header.

## Steps
1. Read `models.py`. Note UUID keys, `NUMERIC(18,6)` for money, check constraints, and the `audit_log` table.
2. Generate and inspect the first migration yourself:
   ```powershell
   cd api
   uv sync
   # with the stack running (Module 4) you can run migrations inside the migrate service:
   docker compose run --rm tracker-migrate alembic upgrade head
   ```
   Open `migrations/versions/0001_initial_schema.py` and find the hand-added block that **revokes UPDATE/DELETE on `audit_log`** from the app role.
3. Implement, in this order, running the matching tests after each: `security/passwords.py`, `security/tokens.py`, `security/csrf.py`, `routers/auth.py`.
4. Front end: `api.ts` (CSRF header + one transparent refresh on 401), `auth.tsx` (context), `Login.tsx`.
5. Seed an admin: `docker compose --profile tools run --rm tracker-seed python -m app.seed` (admin password is in `secrets\admin_password`).

## Checkpoint
* Run the API tests (see README): `test_auth.py` passes. Read each test name; they *are* the specification.
* In the browser dev tools (Application > Cookies): `access_token` and `refresh_token` are HttpOnly + Secure + SameSite=Strict; `csrf_token` is not HttpOnly. In the Console, `document.cookie` does not show the access token.
* In the DB (`psql` as app role) `select email, password_hash from users;` shows `$argon2id$...` hashes, never passwords.
* Experiment: copy the `refresh_token` value, refresh in the UI, then replay the old value with curl. Expect 401 and the whole session family revoked (`refresh_reuse_detected` appears in the audit log).

## Going further
Add a `must_change_password` flag and a change-password endpoint. Add a breached-password check (k-anonymity API) as a stretch.
