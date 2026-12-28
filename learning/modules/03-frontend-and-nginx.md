# Module 3: The front end, nginx, and TLS to the browser

**Time:** 3 hours. **Reference:** `web/` (all), especially `web/nginx/nginx.conf`, `web/Dockerfile`, `web/src/api.ts`.

## Learning goals
* Scaffold a React + TypeScript + Vite + Tailwind app and understand the build output.
* Serve it from unprivileged nginx with TLS, security headers and a reverse proxy to the API.
* See why a **same-origin** setup (UI and `/api` on one host) simplifies security.

## Concepts
* **Build vs runtime.** Node compiles TypeScript/JSX/Tailwind into static files. In production no Node runs; nginx serves `dist/`. Less software running = smaller attack surface.
* **Reverse proxy.** The browser only ever talks to nginx. nginx forwards `/api/*` to the API over verified HTTPS with a client certificate. The API is never exposed to the host.
* **Same-origin means no CORS.** CORS exists to *relax* the browser's same-origin policy. Because the page and the API share an origin we don't need to relax it, so we simply don't enable CORS: a stronger default than a "careful" allow-list.
* **Security headers** (see `security-headers.conf`): HSTS (stay on HTTPS), `nosniff`, framing denied, no referrer, and a strict **CSP**: scripts and styles only from our own origin. An injected `<script>` or inline handler will not run. CSP is the main brake on XSS.
* **nginx specifics:** `listen 8443` (non-root cannot bind <1024), temp paths in `/tmp` (tmpfs), `limit_req` on login, `proxy_ssl_verify on` (never leave this off), and `add_header` inheritance (a gotcha: defining `add_header` inside a `location` discards the ones from the `server` block, so the config includes a snippet in each location).

## Steps
1. Scaffold (or study the reference `package.json`):
   ```powershell
   cd web
   npm create vite@latest . -- --template react-ts
   npm install react-router-dom @tanstack/react-query
   npm install -D tailwindcss @tailwindcss/vite vitest jsdom @testing-library/react @testing-library/jest-dom @testing-library/user-event
   ```
2. Add Tailwind: `@import "tailwindcss";` in `src/index.css` and the `tailwindcss()` plugin in `vite.config.ts`.
3. Write a "hello" page that calls `/api/health`; read `src/api.ts` to see how every request will carry cookies and the CSRF header.
4. Write `nginx/nginx.conf`, `nginx/security-headers.conf`, and `web/Dockerfile` from the reference.
5. Build and run (the web container joins the edge network *and* the app network):
   ```powershell
   docker build -t tracker-web:dev .\web
   docker network create tracker-edge-net
   docker run -d --name tracker-web --network tracker-edge-net -p 127.0.0.1:8443:8443 `
     -v "${PWD}\certs\web.pem:/run/secrets/web_tls_cert:ro" -v "${PWD}\certs\web-key.pem:/run/secrets/web_tls_key:ro" `
     -v "${PWD}\certs\web-client.pem:/run/secrets/web_client_cert:ro" -v "${PWD}\certs\web-client-key.pem:/run/secrets/web_client_key:ro" `
     -v "${PWD}\certs\ca.pem:/run/secrets/ca_cert:ro" `
     --read-only --tmpfs /tmp --cap-drop ALL --security-opt no-new-privileges:true tracker-web:dev
   docker network connect tracker-app-net tracker-web
   ```
   `-p 127.0.0.1:8443:8443` binds to loopback only; without the `127.0.0.1` prefix, anyone on your Wi-Fi could connect.

## Checkpoint
* <https://localhost:8443> shows the padlock with no warning.
* `curl.exe -I https://localhost:8443` shows `Strict-Transport-Security` and `Content-Security-Policy`.
* `http://localhost:8443` is refused/400: there is no plain-HTTP listener.
* `curl.exe https://localhost:8000` fails: the API has no published port.
* **Verification-is-on test:** stop `tracker-api`, start a second API container named `tracker-api` with a certificate for a *different* name; nginx must return **502**. Then restore the correct one.
* Run the UI tests: `cd web; npm test`.

## Going further
Try breaking the CSP deliberately (add an inline `<script>alert(1)</script>` to `index.html`, rebuild) and read the console error. Then remove it.
