# Module 1: The database tier (plain `docker run`)

**Time:** 1.5 hours. **Reference:** `db/init/10-roles.sh`, `scripts/gen-secrets.*`.

## Learning goals
* Create an isolated network and a named volume by hand.
* Pass secrets as *files* (`POSTGRES_PASSWORD_FILE`) instead of environment variables, and know why.
* Apply least privilege: a migrator role (DDL) and an app role (DML only).
* Run a container hardened with a read-only filesystem and dropped capabilities.

## Concepts
* **Why not env vars for secrets?** Env vars show up in `docker inspect`, in child processes, in crash dumps and often in logs. A file mounted at `/run/secrets/...` is only readable by processes that can read that path.
* **Two roles.** If the API role could `DROP TABLE`, an SQL-injection bug or stolen credential would be catastrophic. The app role gets only SELECT/INSERT/UPDATE/DELETE. Schema changes happen in a separate one-shot job with a separate credential.
* **Init scripts** in `/docker-entrypoint-initdb.d` run **once**, when the data directory is empty. Change them later and nothing happens until you wipe the volume.
* **Capabilities.** Root in a container still has ~14 Linux capabilities by default. `--cap-drop ALL` removes them; the Postgres entrypoint needs five back (to chown its data dir and step down to the `postgres` user).

## Steps (PowerShell, from your project folder)
```powershell
.\scripts\gen-secrets.ps1                   # study this script: why no trailing newline? why no BOM?
docker network create --internal tracker-data-net
docker volume create tracker-pgdata

docker run -d --name tracker-db --network tracker-data-net `
  -e POSTGRES_USER=postgres `
  -e POSTGRES_PASSWORD_FILE=/run/secrets/db_superuser_password `
  -v "${PWD}\secrets\db_superuser_password:/run/secrets/db_superuser_password:ro" `
  -v "${PWD}\secrets\db_migrator_password:/run/secrets/db_migrator_password:ro" `
  -v "${PWD}\secrets\db_app_password:/run/secrets/db_app_password:ro" `
  -v "${PWD}\db\init:/docker-entrypoint-initdb.d:ro" `
  -v tracker-pgdata:/var/lib/postgresql/data `
  --read-only --tmpfs /tmp --tmpfs /run/postgresql `
  --cap-drop ALL --cap-add CHOWN --cap-add DAC_OVERRIDE --cap-add FOWNER --cap-add SETGID --cap-add SETUID `
  --security-opt no-new-privileges:true `
  postgres:17-bookworm

docker logs -f tracker-db        # wait for "tracker roles and database created" and "ready to accept connections"
```
Write `db/init/10-roles.sh` yourself from the reference, reading each SQL statement. Then explore:
```powershell
docker exec -it tracker-db psql -U postgres -d tracker -c "\du"      # roles and attributes
docker exec -it tracker-db psql -U postgres -d tracker -c "\dn+"     # schema owner and ACLs
```

## Checkpoint (do all of these)
1. `docker port tracker-db` prints nothing (no published ports). From PowerShell, `Test-NetConnection localhost -Port 5432` fails.
2. As the app role you can connect but not create tables:
   ```powershell
   docker exec -it tracker-db sh -c 'PGPASSWORD=$(cat /run/secrets/db_app_password) psql -h localhost -U tracker_app -d tracker -c "create table x(a int)"'
   ```
   Expected: `permission denied for schema public`.
3. `docker inspect tracker-db --format '{{.HostConfig.ReadonlyRootfs}} {{.HostConfig.CapDrop}}'` shows `true [ALL]`.
4. Your existing Postgres container is untouched (`docker ps`).

## Troubleshooting
* `permission denied` reading secrets on init: ensure the files are readable (the scripts use mode 644 for this lab reason).
* Init script did not run: the volume already had data. `docker rm -f tracker-db; docker volume rm tracker-pgdata` and retry.
* CRLF line endings in `10-roles.sh` (`bad interpreter`): save the file with LF endings (VS Code: bottom-right "CRLF" > "LF").

## Going further
Read `db/tls-entrypoint.sh` and `docker-compose.dbtls.yml`; we enable TLS to Postgres in Module 10.
