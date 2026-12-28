# Module 7: Core investment features

**Time:** 5 hours. **Reference:** `api/app/services/portfolio.py`, `routers/{transactions,portfolio,instruments}.py`, `tests/test_portfolio.py`, `web/src/pages/{Dashboard,Accounts,AccountDetail}.tsx`.

## Learning goals
* Design REST resources and paginate list endpoints.
* Handle money correctly (`Decimal`/`NUMERIC`, never floats).
* Derive holdings and portfolio value from an immutable transaction history, and keep the maths in a pure, unit-tested function.
* Validate untrusted input strictly, including CSV uploads.

## Concepts
* **Event-style modelling.** We store *what happened* (buy 10 units at 100.00 on 2025-02-01), not "you own 10 units". Holdings, cost basis and cash are *derived*; they can never drift out of sync with history, and corrections are just new/deleted transactions.
* **Average-cost method.** A buy adds units and cost; a sell removes the same *fraction* of cost. See `compute_positions` and the worked example in `test_average_cost_and_cash`. Reproduce that test by hand with a calculator first.
* **Floats are wrong for money:** `0.1 + 0.2 != 0.3`. The API accepts decimals as JSON numbers/strings, validates `max_digits/decimal_places`, stores `NUMERIC(18,6)`, and the UI receives strings so no precision is lost on the wire.
* **Strict input validation.** Pydantic models use `extra="forbid"` (unknown fields are rejected: no mass-assignment), non-negative amounts, enumerations for `kind`/`type`. CSV import: size cap (1 MB), row cap, UTF-8 only, all-or-nothing, generic error messages that don't echo file content.
* **Pagination.** Every list takes `page`/`size` with a hard maximum, otherwise one call can pull the entire table.
* **Explicit response models** (`response_model=...`) prevent accidentally returning internal columns.

## Steps
1. Write `services/portfolio.py` + its unit tests first (no database needed).
2. Add transactions CRUD and the CSV importer. Try a malicious CSV: huge file, wrong encoding, a formula-like cell (`=cmd|...`), negative numbers. Each should be rejected cleanly.
3. Add `/households/{id}/portfolio`: note how it re-uses `visible_accounts`, so a member's portfolio automatically only covers the accounts they may see.
4. Build the UI pages. Look at how TanStack Query caches lists and how `invalidateQueries` refreshes the dashboard after a new transaction.

## Checkpoint
* Seed the demo household (`app.seed --demo`). Pick one holding on the dashboard and verify by hand from the transaction list: units, average cost, value = units x latest price.
* Import this CSV into an account and watch the dashboard change:
  ```csv
  kind,symbol,quantity,unit_price,fees,trade_date
  deposit,,1,1000,0,2025-01-02
  buy,WORLD-EQ,5,100.00,1.50,2025-01-03
  ```
* `uv run pytest tests/test_portfolio.py -v` passes, including the negative-number and extra-field rejections.

## Going further
Add `GET /portfolio/history` (value over time) using the `prices` table, and a line chart. Replace synthetic prices with a CSV importer for real price data you are licensed to use.
