# Learning pack: 3-tier household investment tracker

Everything you need to **learn** the build, with the finished code to compare against.

## Where things are
| Folder | Purpose |
|---|---|
| `learning\` (here) | The plan (`PLAN.md`) and 12 step-by-step modules (`modules\00` to `11`) |
| `reference\investment-tracker\` | The **complete, working reference repo** (a git repo). Read it, run it, compare with yours. Please don't edit it. |
| `workspace\` | **Your** follow-along build (start empty; Module 0 sets it up) |

## How to use it
1. Skim `PLAN.md` (architecture, security model, data model, roles).
2. Work through `modules\00-...` to `11-...` in order. Each has goals, concepts, steps, a **checkpoint**, and troubleshooting.
3. In each module, write the code yourself in `workspace\` using the reference as the answer key. Typing and reading every line is where the learning happens; when stuck, diff against the reference:
   ```powershell
   git diff --no-index C:\Dev\docker-dev\reference\investment-tracker\api\app\deps.py C:\Dev\docker-dev\workspace\investment-tracker\api\app\deps.py
   ```
4. Want to see the finished product first? Follow the README in `reference\investment-tracker` (about 10 minutes).

## What was verified, and what was not
Verified while building the reference (in a Linux sandbox, without a Docker daemon):
* API: 27 pytest tests pass against a real PostgreSQL 16 (auth, lockout, refresh rotation, CSRF, the full RBAC matrix, portfolio maths, CSV import).
* UI: type-checks, builds, 5 Vitest tests pass.
* Migrations plus the least-privilege roles script: the app role can read/write data but cannot create tables or modify the audit log.
* TLS: browser-facing TLS on nginx, nginx to API over HTTPS with mutual TLS (no client cert, wrong hostname and plain HTTP are all refused), API to PostgreSQL TLS with hostname verification, mkcert-issued certificates.
* A headless-Chromium login flow through nginx: dashboard renders under the strict CSP, session cookies are HttpOnly + Secure + SameSite=Strict and invisible to JavaScript.
* `docker compose config` validates both compose files.

**Not verified here:** building and running the Docker images and `docker compose up` themselves (the sandbox has no Docker daemon), the PowerShell scripts, and Windows/WSL2 specifics. Expect to hit small environment issues on first run; the modules include troubleshooting notes, and fixing them is part of the learning. If something in the reference doesn't work for you, tell me and I'll fix it.
