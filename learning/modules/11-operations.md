# Module 11: Operations and the customer story

**Time:** 2 hours. **Reference:** `scripts/backup.*`, `scripts/restore.*`.

## Learning goals
* Back up and restore, and *prove* the restore works.
* Rotate a secret and a certificate without losing data.
* Describe what changes between this laptop deployment and a real one, and package the story for customers.

## Concepts
* **A backup you haven't restored is a hope, not a backup.** `pg_dump -Fc` produces a compact logical backup; restore into a fresh database and check row counts.
* **Rotation.** Passwords/keys are rotated on a schedule and after any suspicion of leakage. Certificates expire (mkcert's default is about 2 years) and must be re-issued before then.
* **Production deltas:** managed PostgreSQL (backups, PITR, patching), a secrets manager (Vault, cloud KMS) instead of files, ingress/WAF and a public CA (ACME), central logging and alerting, network policies, image signing and admission control, vulnerability management as a process rather than a command.

## Steps
1. Backup and restore drill:
   ```powershell
   .\scripts\backup.ps1
   docker compose exec -T tracker-db sh -c 'PGPASSWORD=$(cat /run/secrets/db_migrator_password) psql -h localhost -U tracker_migrator -d tracker -c "select count(*) from transactions"'
   docker compose down -v                  # destroy the data on purpose
   docker compose up -d                    # empty database again
   .\scripts\restore.ps1 backups\<file>.dump
   ```
   Re-run the count; sign in; the household is back.
2. Rotate the JWT secret: overwrite `secrets\jwt_secret`, `docker compose up -d --force-recreate tracker-api`. What happens to signed-in users? (They must sign in again; discuss rolling key sets.)
3. Rotate the app DB password: change it with `ALTER ROLE tracker_app PASSWORD '...'` as the superuser, update `secrets\db_app_password`, recreate `tracker-api`. Note the order matters; what breaks if you swap it?
4. Re-issue certificates: `mkcert` again, `docker compose up -d --force-recreate`.
5. Write a one-page summary for a customer conversation: architecture diagram (draw.io), the value story (secure by default, auditable, role-based, quick to run), and the "journey" (what you would add to reach production). Use `docs/architecture.drawio` and the table of security controls in `PLAN.md`.

## Checkpoint
* A restored database in a brand-new volume works end to end.
* You can list five things you would change for production and why.

## Going further
Schedule `backup.ps1` with Windows Task Scheduler; add a monthly "restore into a scratch DB and check" job.
