# Module 4: Docker Compose

**Time:** 2 hours. **Reference:** `docker-compose.yml`, `docker-compose.dbtls.yml`.

## Learning goals
* Translate the long `docker run` commands from Modules 1–3 into one declarative file.
* Use Compose features that matter for security and reliability: file-based secrets, networks, healthchecks, `depends_on` conditions, resource limits, profiles.

## Concepts
* **Declarative vs imperative.** `docker run` is a sequence of actions you must remember; `docker-compose.yml` describes the desired end state and `docker compose up` converges to it. Version-control it and reviewers can see security settings in a diff.
* **Compose secrets** mount files from `./secrets` into `/run/secrets/<name>` read-only. Same effect as your `-v` mounts, with names.
* **YAML anchors** (`x-hardening: &hardening`) avoid repeating `read_only`, `cap_drop`, `no-new-privileges` on every service. Check the merged result with `docker compose config`.
* **Start order.** `depends_on: condition: service_healthy` waits for the DB; `service_completed_successfully` waits for the migration job to exit 0 before starting the API.
* **Three networks** (`edge-net`, `app-net` internal, `data-net` internal) enforce who can talk to whom. Verify with `docker network inspect`.
* **Profiles**: `tracker-seed` is only started when you ask for `--profile tools`.

## Steps
1. Remove the hand-started containers and networks from Modules 1–3:
   ```powershell
   docker rm -f tracker-web tracker-api tracker-db
   docker network rm tracker-edge-net tracker-app-net tracker-data-net
   docker volume rm tracker-pgdata        # this deletes the lab database; fine at this stage
   ```
2. Write `docker-compose.yml` from the reference, one service at a time. After each: `docker compose config -q` (validates) and `docker compose up -d <service>`.
3. Bring up everything and apply migrations (Module 5 creates them; the reference already has `0001`):
   ```powershell
   docker compose up -d --build
   docker compose ps
   docker compose logs tracker-migrate
   docker compose --profile tools run --rm tracker-seed python -m app.seed --demo
   ```

## Checkpoint
* `docker compose ps` shows db, api and web **healthy**; `tracker-migrate` exited 0.
* `docker compose down` then `docker compose up -d`: data persists. `docker compose down -v` then up: data is gone (volume deleted).
* `docker compose exec tracker-web wget -qO- http://tracker-db:5432` fails to resolve/connect: the web tier cannot even see the database network.
* `docker inspect` on each container: `ReadonlyRootfs: true`, `CapDrop: [ALL]`, `no-new-privileges`.

## Troubleshooting
* `service "tracker-api" didn't complete successfully`: `docker compose logs tracker-migrate`. Usually a wrong secret file or the DB volume created with an old password (`down -v`).
* After editing `db/init/*` nothing changes: init scripts only run on an empty volume.
* Windows firewall prompts: choose "Cancel"; nothing listens beyond loopback.

## Going further
`docker compose config` prints the fully merged file. Diff it against your mental model.
