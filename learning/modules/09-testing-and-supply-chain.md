# Module 9: Testing and supply-chain security

**Time:** 3 hours. **Reference:** `api/tests/`, `web/src/*.test.ts*`, `.github/workflows/ci.yml`, `.pre-commit-config.yaml`.

## Learning goals
* Apply the test pyramid: many fast unit tests, fewer integration tests, a few end-to-end flows.
* Test against a real PostgreSQL, not a stand-in.
* Scan dependencies, images and Dockerfiles, and keep secrets out of git.

## Concepts
* **Why real PostgreSQL in tests?** SQLite behaves differently (types, constraints, SQL dialect). Tests that pass on a different database give false confidence. A throwaway container is cheap.
* **Fixtures** (`conftest.py`): a clean schema per session, truncation per test, an `Api` helper that behaves like the browser (keeps cookies, adds the CSRF header), and a `world` fixture with two households, so cross-household leaks are testable.
* **Security tests are first-class:** lockout, refresh reuse, CSRF, RBAC matrix, input rejection.
* **Supply chain:** your code is a small fraction of what runs. `pip-audit`/`npm audit` flag known-vulnerable packages; lockfiles (`uv.lock`, `package-lock.json`) make builds reproducible; digest pinning stops a re-pointed tag; **Trivy** scans images; **hadolint** lints Dockerfiles; **gitleaks** stops secrets reaching git.

## Steps
1. API tests:
   ```powershell
   docker run -d --rm --name pgtest -e POSTGRES_USER=tt -e POSTGRES_PASSWORD=tt -e POSTGRES_DB=tracker_test -p 127.0.0.1:5432:5432 postgres:17
   cd api; $env:TEST_DATABASE_URL="postgresql+asyncpg://tt:tt@localhost:5432/tracker_test"
   uv run pytest -q          # then: uv run pytest -k rbac -v
   ```
2. UI tests: `cd web; npm test` (Vitest + Testing Library). Read `api.test.ts`: it asserts tokens never touch `localStorage` and the CSRF header is only sent on unsafe methods.
3. Scans:
   ```powershell
   cd api; uv run pip-audit
   cd ..\web; npm audit --audit-level=high
   docker run --rm -v //var/run/docker.sock:/var/run/docker.sock aquasec/trivy image --severity HIGH,CRITICAL tracker-api:dev
   docker run --rm -i hadolint/hadolint < api\Dockerfile
   ```
4. Pre-commit: `pip install pre-commit; pre-commit install`; try committing a file containing a fake key and watch gitleaks refuse.
5. Pin digests: run `scripts\pin-digests.ps1`, paste the `@sha256:` values into the Dockerfiles/compose, rebuild.
6. Read `.github/workflows/ci.yml`: it is a *sketch*; it runs once you push to GitHub.
7. Optional e2e: `npm i -D @playwright/test` and script "login → see dashboard → sign out" against `https://localhost:8443` (set `ignoreHTTPSErrors` only if mkcert's CA is not trusted by the test browser).

## Checkpoint
* All tests green; you can name three tests that would fail if someone removed `HttpOnly`, the CSRF dependency, or the household scoping.
* Intentionally downgrade a dependency to a known-vulnerable version in a scratch branch; `pip-audit` flags it.
* A commit containing a private key is blocked by the hook.

## Going further
Add `schemathesis` (property-based API fuzzing from the OpenAPI spec) with `ENABLE_DOCS=true` in a test environment.
