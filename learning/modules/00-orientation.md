# Module 0: Orientation and toolchain

**Time:** 45 minutes. **Reference code:** none yet. Read `../../reference/investment-tracker/README.md`.

## Learning goals
* Explain image vs container, layers, volumes, networks, and where WSL2 fits.
* Draw the three tiers and say which ports are exposed and why only one is.
* Have every tool installed and your workspace ready.

## Concepts
* **Image**: a read-only stack of layers (a recipe result). **Container**: a running process with a thin writable layer on top, isolated by namespaces and limited by cgroups. Containers are *processes*, not VMs: they share the Linux kernel (in WSL2's lightweight VM on your laptop).
* **Volume**: storage that outlives a container. Without one, `docker rm` destroys your database.
* **Network**: user-defined bridge networks give containers DNS names (`tracker-db`) and isolation. `--internal` networks have no route to the outside.
* **Three tiers**: presentation (UI + nginx), service (API with the business rules and security decisions), data (PostgreSQL). Each tier only talks to its neighbour.

## Steps
1. Check tools (PowerShell):
   ```powershell
   docker version
   docker compose version     # Compose v2 comes with Docker Desktop; if missing, update Docker Desktop
   git --version
   node -v                    # 22+ (winget install OpenJS.NodeJS.LTS)
   uv --version               # winget install astral-sh.uv   (Python package/venv manager)
   mkcert -version            # winget install FiloSottile.mkcert  (used in Module 2)
   ```
2. Confirm Docker Desktop uses WSL2 (Settings > General > "Use the WSL 2 based engine").
3. Your own build goes in `C:\Dev\docker-dev\workspace\`. Create the project there:
   ```powershell
   cd C:\Dev\docker-dev\workspace
   mkdir investment-tracker -Force; cd investment-tracker
   git init
   mkdir api, web, db, db\init, scripts, secrets, certs, docs
   ```
   **WSL tip:** bind mounts from `C:\` into containers work but are slower than files inside the WSL filesystem. For this small project it is fine; keep it on C: for now.
4. Create `.gitignore` and `.gitattributes` by copying them from the reference repo, and read each line: `secrets/*` and `certs/*` are the most important ones in the project.
5. Open `reference\investment-tracker\docs\architecture.drawio` in draw.io. Redraw it from memory next to the original (or tweak it for your own slides).

## Checkpoint
* All versions print. `docker run --rm hello-world` works.
* You can explain, without notes: *why can the browser not reach the database?* (Answer: the DB is only on `data-net`, which is internal and has no published ports; even nginx is not attached to it.)

## Going further
Run `docker network ls` and `docker network inspect bridge`. Notice the default bridge has no name-based DNS; this is why we create our own networks.
