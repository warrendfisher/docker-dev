# Module 8: Hardening the application

**Time:** 3 hours. **Reference:** `web/nginx/*.conf`, `api/app/security/ratelimit.py`, `api/app/audit.py`, `routers/audit.py`, `main.py`.

## Learning goals
* Layer defences: edge rate limiting, application throttling and lockout.
* Understand each security header and what attack it addresses.
* Keep an audit trail that helps an investigator and leaks nothing.

## Concepts
* **Layers.** nginx `limit_req` (shared, cheap, first) → in-app limiter per IP+e-mail → per-account lockout (5 failures, 15 minutes). Each catches what the previous misses; none is sufficient alone.
* **CSP** is the single most valuable header for an SPA: `script-src 'self'` neutralises most XSS. We use no inline scripts/styles so no `'unsafe-inline'` is needed. Swagger UI uses a CDN and inline scripts, which is why API docs are **off by default** (`ENABLE_DOCS`).
* **CORS:** deliberately not enabled (same-origin). If you ever host the UI elsewhere, add `CORSMiddleware` with an explicit origin list and `allow_credentials=True`, never `*` with credentials.
* **HSTS** pins the browser to HTTPS for this host. With a self-signed lab CA keep a modest `max-age` while experimenting (we use one year; clear it in your browser if you ever need plain HTTP on localhost).
* **Audit log.** Who did what, when, from where. Append-only at the database level (the app role has no UPDATE/DELETE on `audit_log`); `detail` never holds passwords/tokens; family admins see only their household.
* **Error handling:** generic messages for auth failures; validation errors list field problems but no internals; docs/openapi disabled; `Server` header suppressed.
* **Logs** are JSON on stdout: collected by `docker compose logs`. nginx logs `$uri` not the query string (query strings leak tokens).

## Steps
1. Read `nginx.conf` line by line and write a one-line "why" comment on each directive in your own copy.
2. Brute-force yourself:
   ```powershell
   1..12 | % { curl.exe -sk -o NUL -w "%{http_code} " -X POST https://localhost:8443/api/auth/login -H "content-type: application/json" -d '{\"email\":\"x@example.com\",\"password\":\"wrong-password-1\"}' }
   ```
   Expect `401` a few times, then `429`.
3. Check headers: `curl.exe -skI https://localhost:8443/` (or browser DevTools > Network > Headers) and tick off each header against the list above.
4. Break CSP on purpose (inline script) and read the console report.
5. Review the audit trail as family admin (Audit page) after a few actions; then try as a member (403).

## Checkpoint
* 429s appear; the locked account stays locked ~15 min even with the right password.
* `docker compose logs tracker-api tracker-web | Select-String -Pattern "password|secret|token"` finds no secret values.
* `docker compose exec tracker-db sh -c 'PGPASSWORD=$(cat /run/secrets/db_app_password) psql -h localhost -U tracker_app -d tracker -c "delete from audit_log"'` → permission denied.

## Going further
Move the in-memory limiter to a shared store (Redis container on `app-net`), or add `fail2ban`-style alerts on repeated `login_failed` audit events.
