# Module 6: Households, roles and authorisation

**Time:** 4 hours. **Reference:** `api/app/deps.py`, `routers/{households,accounts}.py`, `tests/test_rbac.py`, `web/src/pages/{Members,Admin,Accounts}.tsx`.

## Learning goals
* Distinguish authentication ("who are you?") from authorisation ("what may you do?").
* Implement role-based access control **and** object-level authorisation in the API.
* Prove the rules with a permission-matrix test suite.

## The rules (the plan's matrix)
| | Admin | Family admin | Member |
|---|---|---|---|
| Create households and any user | yes | no | no |
| Add/remove/re-role members of *own* household | yes | yes | no |
| See all accounts in own household | no | yes | own + shared |
| Edit accounts/transactions | no | any in household | own only |
| Audit log | all | own household | no |

The system **Admin deliberately cannot read financial data**: they operate the platform, they are not an investor. Seen from the other side: a compromised admin account exposes users, not portfolios.

## Concepts
* **IDOR / BOLA** (insecure direct object reference; "broken object level authorisation") is the most common serious API flaw: the API checks you are logged in but not that *this particular* account is yours. Every query here is scoped through `load_account()` / `visible_accounts()` in one place.
* **404, not 403, for things you may not see**, so IDs cannot be probed.
* **UI checks are cosmetic.** `Protected` in `App.tsx` hides pages; the API enforces every rule independently. Never rely on the UI.
* **Invariants:** a household must always keep one family admin (see `_family_admin_count`); an admin cannot disable themselves; disabling a user revokes their refresh tokens.
* **Defence in depth (optional):** PostgreSQL Row-Level Security can enforce household scoping *inside the database* so a forgotten `WHERE` clause cannot leak data. See "Going further".

## Steps
1. Read `deps.py` top to bottom; trace `GET /api/accounts/{id}` through `load_account`.
2. Implement `routers/households.py` and `routers/accounts.py`.
3. **Write the tests first for one rule** (e.g. "a member cannot read another member's private account"), watch it fail, then implement. Compare with `tests/test_rbac.py`.
4. UI: `Members.tsx` (family admin), `Admin.tsx` (system admin), role-aware navigation in `App.tsx`.

## Checkpoint
* `uv run pytest tests/test_rbac.py -v` is green; every line of the matrix above has at least one test.
* In the UI, sign in as the demo *member* and as the demo *family admin*; confirm you see different accounts and menus. Try to open another member's account URL as the member: "Not found".
* Sign in as `admin@tracker.example.com`: you can create households and users but the portfolio pages are absent, and API calls to a household's accounts return 404.

## Going further
Implement RLS: add policies on `accounts` using a per-transaction setting (`SET LOCAL app.user_id = ...`), then add a test that bypasses the router and still cannot read another household's rows.
