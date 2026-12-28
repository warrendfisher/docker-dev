# Module 2: The API tier, TLS, and a hardened container

**Time:** 3 hours. **Reference:** `api/app/{config,db,main}.py`, `api/Dockerfile`, `api/healthcheck.py`, `scripts/gen-certs.*`.

## Learning goals
* Understand TLS: certificates, certificate authorities, SANs, why hostname verification matters, and what *mutual* TLS adds.
* Build a FastAPI service that reads its configuration from secret files.
* Write a multi-stage, non-root, read-only Dockerfile with a real healthcheck.

## Concepts
* **TLS in one paragraph.** The server proves its identity with a certificate signed by a CA you trust; client and server then agree session keys. The client must check (1) the signature chain to a trusted CA, (2) that the hostname it dialled appears in the certificate's Subject Alternative Names, (3) validity dates. Skipping (2) is the classic mistake: any valid certificate would then impersonate any server.
* **Local CA (mkcert).** mkcert creates a private CA and installs it in your Windows/browser trust stores so `https://localhost` shows a padlock. Its **CA private key (`rootCA-key.pem`) is powerful**: anyone holding it can mint certificates your machine trusts. It stays in `mkcert -CAROOT` and never goes into the repo or a container. Only the CA *certificate* (`ca.pem`, public) is distributed.
* **Mutual TLS.** The API also demands a client certificate signed by our CA. Result: even if another container lands on the network, only `tracker-web` can talk to the API. That is why `TRUST_PROXY=true` (believing nginx's `X-Forwarded-For`) is acceptable here.
* **Why the app does not trust env vars for secrets:** see Module 1; `config.py` implements the `*_FILE` convention.
* **Multi-stage build.** Stage 1 has `uv` and compiles dependencies; stage 2 copies only the finished virtualenv. Smaller image, fewer tools for an attacker.
* **Non-root + read-only + no capabilities.** The process runs as uid 10001, cannot write to its filesystem (only `/tmp`), and has no Linux capabilities. A remote-code-execution bug now lands in a very small box.

## Steps
1. Certificates (study `scripts/gen-certs.ps1`; every line):
   ```powershell
   .\scripts\gen-certs.ps1
   openssl x509 -in certs\api.pem -noout -text     # find: Subject Alternative Name, Extended Key Usage
   ```
   (If you lack `openssl`, Git for Windows ships one in `C:\Program Files\Git\usr\bin`.)
2. Create the API skeleton step by step from the reference: `config.py` → `db.py` → `models.py` → `main.py` (health endpoint only for now). Run migrations later in Module 5; for this module use `--env DB_*` against the running DB.
3. Build and run (note two networks: the API needs `app-net` for nginx and `data-net` for the DB):
   ```powershell
   docker build -t tracker-api:dev .\api
   docker network create --internal tracker-app-net
   docker run -d --name tracker-api --network tracker-data-net `
     -e DB_USER=tracker_app -e DB_PASSWORD_FILE=/run/secrets/db_app_password `
     -e JWT_SECRET_FILE=/run/secrets/jwt_secret `
     -v "${PWD}\secrets\db_app_password:/run/secrets/db_app_password:ro" `
     -v "${PWD}\secrets\jwt_secret:/run/secrets/jwt_secret:ro" `
     -v "${PWD}\certs\api.pem:/run/secrets/api_tls_cert:ro" `
     -v "${PWD}\certs\api-key.pem:/run/secrets/api_tls_key:ro" `
     -v "${PWD}\certs\ca.pem:/run/secrets/ca_cert:ro" `
     --read-only --tmpfs /tmp --cap-drop ALL --security-opt no-new-privileges:true `
     tracker-api:dev
   docker network connect tracker-app-net tracker-api
   ```
   (The tables do not exist yet, but `/api/health` only runs `select 1`.)
4. Study `healthcheck.py`: it performs the same checks nginx will (CA, hostname, client cert).

## Checkpoint
* `docker ps` shows `tracker-api` as **healthy** after ~15 s.
* `docker inspect tracker-api --format '{{.Config.User}} {{.HostConfig.ReadonlyRootfs}}'` → `10001:10001 true`.
* From a throwaway container on the same network, prove each TLS property:
  ```powershell
  docker run --rm --network tracker-app-net -v "${PWD}\certs:/c:ro" curlimages/curl `
     --cacert /c/ca.pem --cert /c/web-client.pem --key /c/web-client-key.pem https://tracker-api:8000/api/health   # {"status":"ok"}
  docker run --rm --network tracker-app-net -v "${PWD}\certs:/c:ro" curlimages/curl --cacert /c/ca.pem https://tracker-api:8000/api/health            # FAILS: no client cert
  docker run --rm --network tracker-app-net curlimages/curl http://tracker-api:8000/api/health                                                          # FAILS: plain HTTP
  ```
* You can explain what each of the three results proves.

## Going further
Change the API certificate's name (`mkcert ... api-wrong`), restart, and watch the healthcheck fail on hostname verification. That failure is the feature.
