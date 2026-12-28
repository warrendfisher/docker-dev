# Module 10: Performance, usability, and TLS to the database

**Time:** 4 hours. **Reference:** `docker-compose.dbtls.yml`, `db/tls-entrypoint.sh`, `api/app/db.py`, `web/src/pages/*`, `web/src/App.tsx` (lazy routes).

## Learning goals
* Measure before optimising: `EXPLAIN ANALYZE`, indexes, query counts.
* Understand async I/O, connection pooling and where the time actually goes.
* Make the UI fast and accessible.
* Add verified TLS between the API and PostgreSQL.

## Concepts
* **Indexes.** `ix_tx_account_date (account_id, trade_date)` serves "transactions of this account, newest first" without sorting the table. The prices primary key `(instrument_id, as_of)` serves "latest price per instrument". Indexes speed reads and cost writes and space.
* **N+1 queries**: one query for a list and one more per row. The portfolio endpoint avoids it by fetching all transactions, instruments and prices in a fixed number of queries.
* **Async + pooling.** `asyncpg` lets one process juggle many waiting requests; the pool (`pool_size=10`) caps connections so PostgreSQL isn't overwhelmed. Pool exhaustion shows up as latency spikes, not errors.
* **Where we compute:** for a household-sized dataset, Python aggregation of transactions is fine and easy to test. At scale you push aggregation into SQL or a materialised view; that is a good exercise below.
* **UI performance:** route-level code splitting (`lazy()`), hashed immutable assets cached for a year (`/assets/`), gzip in nginx, TanStack Query caching (30 s) to avoid refetching.
* **Accessibility:** labelled inputs, `role="alert"` errors, table captions and `scope`, visible focus rings, skip link, colour never the only signal (gain/loss has a sign), `lang="en"`, dark mode via `prefers-color-scheme`, responsive layout.
* **TLS to Postgres with `verify-full` semantics:** the API's SSL context verifies the CA *and* that the certificate names `tracker-db`.

## Steps
1. Load volume: write a script (or use `generate_series` in psql) to insert ~100,000 transactions into one account.
2. Measure:
   ```sql
   EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM transactions WHERE account_id = '...' ORDER BY trade_date DESC LIMIT 25;
   ```
   Drop the index (`DROP INDEX ix_tx_account_date;`), re-run, compare plans (Index Scan vs Seq Scan + Sort), recreate it.
3. Time endpoints: `curl.exe -sk -o NUL -w "%{time_total}\n" -b cookies.txt https://localhost:8443/api/households/<id>/portfolio` before/after. Move the heavy part into SQL if you want a stretch.
4. Short-TTL caching: wrap portfolio results in a 15 s in-process cache keyed by `(user, household, account)`; discuss invalidation on writes (simplest: clear on any transaction write).
5. Accessibility pass: keyboard-only through every page; run the browser's Lighthouse accessibility audit; fix findings.
6. Enable DB TLS:
   ```powershell
   docker compose -f docker-compose.yml -f docker-compose.dbtls.yml up -d --force-recreate
   docker compose exec tracker-db sh -c 'PGPASSWORD=$(cat /run/secrets/db_app_password) psql -h localhost -U tracker_app -d tracker -c "select ssl, version from pg_stat_ssl where pid = pg_backend_pid()"'
   ```
   and confirm the API's own connections use TLS: `select ssl, count(*) from pg_stat_ssl join pg_stat_activity using (pid) where datname='tracker' group by ssl;`

## Checkpoint
* Key endpoints respond in well under 200 ms on the loaded dataset; you can show the before/after plan.
* Lighthouse accessibility score is 90 or more; all pages usable by keyboard.
* All API connections report `ssl = t`; with `DB_HOST` pointing at a name that is not in the certificate, the API refuses to connect.

## Going further
Add keyset (cursor) pagination to transactions; add `pg_stat_statements` and find your slowest query; compare `size` vs `page` costs on deep pages.
