---
name: cors-proxy
version: 1.0
variant: full
stack: Node.js (ESM) + Express + MongoDB (Mongoose)
category: http-routing
depends_on: []
source_videos: [3]
placeholders: [PROJECT_NAME, API_VERSION, CORS_ORIGIN, BACKEND_PORT, FRONTEND_PORT, BACKEND_TARGET_URL, TEST_ROUTE]
status: reviewed
last_reviewed: 2026-12-17
---

# Connect frontend and backend (CORS + dev proxy): full prompt

How to use: copy everything below the line and paste it into any AI assistant. Replace the placeholder values (table below). Keep the logic identical.

---

You are a senior Node.js backend engineer. Build the frontend↔backend connection layer — backend CORS policy plus frontend dev-server proxy — that I can drop into any Express + Vite project. It must be domain-independent: names like {{PROJECT_NAME}} are placeholders, but the logic, order and rules below are fixed. Do not redesign the logic. If a detail is unspecified, choose the safer option and say so.

## Non-negotiable rules
1. Frontend code must call relative API paths only (for example `{{API_VERSION}}` = `/api/v1`) — never a hardcoded `http://localhost:{{BACKEND_PORT}}` URL. Reason: host/port change between local and production, relative paths survive unchanged.
2. Register the CORS middleware before all routes in `src/app.js`. Reason: every request must pass the origin check before any handler runs.
3. The allowed frontend origin comes from an environment variable (`{{CORS_ORIGIN}}`), never a hardcoded localhost string in committed code. Reason: local origin (`5173`) and production origin (deployed domain) are different values.
4. Use `credentials: true` only together with an explicit single origin (or env allow-list) — never with `origin: '*'`. Reason: credentialed wildcard CORS is rejected by browsers and would leak cookies to any site.
5. API routes are versioned and standardised under `/api/v1/...` (mount routers there; demo routes like `/jokes` become `/api/v1/jokes`). Reason: frontend contract stays stable while internals evolve.
6. The Vite proxy is development-only configuration. Reason: the Vite dev server does not exist in production — production correctness comes from the backend CORS policy.
7. If the backend uses ESM `import` syntax, `package.json` must contain `"type": "module"`. Reason: without it Node crashes at startup with "Cannot use import statement outside module".
8. After changing `vite.config.js` or routes, restart the affected dev server before judging errors. Reason: proxy config and route tables load only at process start.

## Placeholders
| Name | Meaning | Example |
|---|---|---|
| {{PROJECT_NAME}} | Project/app name | `chai-backend` |
| {{API_VERSION}} | Versioned API prefix | `/api/v1` |
| {{CORS_ORIGIN}} | Exact deployed frontend origin (scheme+host+port) allowed by CORS | `https://app.example.com` |
| {{BACKEND_PORT}} | Local backend port | `3000` |
| {{FRONTEND_PORT}} | Local Vite port | `5173` |
| {{BACKEND_TARGET_URL}} | Dev proxy target (local backend URL in dev; deployed backend URL if proxying in a preview env) | `http://localhost:3000` |
| {{TEST_ROUTE}} | A harmless GET route to prove the connection | `/api/v1/healthcheck` |

## Data model
No database model is created by this prompt. Data contract only: requests use relative paths under `{{API_VERSION}}`; responses keep the project response envelope (success: `{statusCode, data, message, success}`, error: `{statusCode, message, success:false, errors}`); cookies (when auth exists) are `httpOnly` and require credentialed CORS with an explicit origin. No password/token fields are ever exposed by this layer.

## Configuration
Environment variable NAMES only (never values):
- `PORT` (backend listen port; required in production, local fallback allowed in code as `process.env.PORT || {{BACKEND_PORT}}`).
- `CORS_ORIGIN` (the one frontend origin allowed to call the API with credentials; required in production).
If `CORS_ORIGIN` is missing in production, fail loudly at startup (log the missing name, exit non-zero) rather than silently allowing all origins. Locally, `.env` may set `CORS_ORIGIN=http://localhost:{{FRONTEND_PORT}}`.

## Files to create (exact paths, in this order)
1. `src/app.js`: Express app; CORS middleware first (after `express()` creation), then body parsers/cookie parser, then routers mounted under `{{API_VERSION}}/…`.
2. `.env.sample`: variable names only — `PORT=`, `CORS_ORIGIN=` (empty values, never real ones).
3. `frontend/vite.config.js` (modify existing): add `server.proxy` mapping `{{API_VERSION}}` (or `/api`) to `{{BACKEND_TARGET_URL}}`.
4. Frontend API call site (existing file, e.g. `frontend/src/App.jsx`): use relative path `{{TEST_ROUTE}}`; never the absolute localhost URL.

## Specification
- Backend order in `src/app.js`: create app → `app.use(cors({ origin: process.env.CORS_ORIGIN, credentials: true }))` → JSON/urlencoded parsers → cookie parser → mount routers at `{{API_VERSION}}/<resource>`.
- Dev proxy (Vite): `server.proxy['/api'].target = {{BACKEND_TARGET_URL}}`; frontend requests to `/api/...` are forwarded so the backend sees a same-origin request (this is why no CORS error occurs in dev even though ports differ).
- Production: no proxy involved; browser calls the deployed frontend origin → deployed backend directly; backend CORS decision allows exactly `{{CORS_ORIGIN}}`.
- `credentials: true` requires the frontend to send credentials explicitly (`withCredentials`/credentials mode) and cookies to be `httpOnly`; never combine with `*`.
- If the frontend is not Vite: apply the equivalent documented proxy key for that tool-chain (CRA: `"proxy"` in `package.json`) — state which mechanism you used; do not mix tool configs.

## Sample code (minimal, commented)
TEACHER (repo pattern, `src/app.js`):
```js
app.use(cors({
    origin: process.env.CORS_ORIGIN,
    credentials: true
}))
```
Why: origin is env-driven (local `5173` vs deployed domain without code change); credentials allowed because cookie auth needs it. Port pattern in the same repo (`src/index.js`): `app.listen(process.env.PORT || 8000, ...)` — env wins in production, hardcoded fallback only locally.

TEACHER (video, Vite dev proxy):
```js
// frontend/vite.config.js
export default defineConfig({
  plugins: [react()],
  server: {
    proxy: {
      '/api': { target: 'http://localhost:3000' }, // {{BACKEND_TARGET_URL}}
    },
  },
})
```
Why: frontend fetches `/api/...` relatively; Vite forwards to the backend and the request appears same-origin to the server, so no CORS error in development.

UPGRADE (production extension, not in video): allow-list from env for multiple trusted origins:
```js
const allowed = (process.env.CORS_ORIGIN || '').split(',').map(s => s.trim()).filter(Boolean)
app.use(cors({ origin: allowed, credentials: true }))
```
Why: several deployed frontends (apex + www, staging) without opening CORS to `*`.

## Security
- Never commit `.env` (gitignore it); commit only `.env.sample` with names.
- Never use `origin: '*'` with credentials. A wildcard is acceptable only for fully public, cookie-less APIs — and that choice must be stated explicitly.
- Browser CORS errors are enforced by the browser; do not try to bypass them by disabling browser security — fix the server policy or the proxy instead.
- Keep the proxy target server-side/dev-only; never expose internal backend URLs in client-shipped code beyond the relative `/api` path.

## Tests and acceptance checks
| Check | Command or request | Expected result |
|---|---|---|
| Backend boots with ESM | `npm run start` (backend) | Listens on `PORT`; no "import statement outside module" error |
| Proxy path works | `curl http://localhost:{{FRONTEND_PORT}}{{TEST_ROUTE}}` | JSON response from backend (via Vite proxy), no CORS error in browser console |
| Direct cross-origin is gated | Request from a non-whitelisted origin | Browser blocks it; console shows CORS blocked error |
| Whitelisted origin allowed | Request with `Origin: {{CORS_ORIGIN}}` + credentials | Response includes `Access-Control-Allow-Origin: {{CORS_ORIGIN}` and request succeeds |
| Config restart rule | Change `vite.config.js`, reload without restart | Proxy unchanged (proves restart needed); after restart, new target applies |

## Output format
Return, in order: (1) architecture summary — which mechanism (proxy dev / CORS prod) covers which environment; (2) file tree of files created/modified; (3) code file by file (`src/app.js` change, `.env.sample`, `vite.config.js` change, one frontend call site) with no placeholders left in code paths except the placeholder values given, and no TODOs; (4) how to run locally (backend port, frontend port, env vars to set by name); (5) test results for the table above; (6) limitations.

## Forbidden shortcuts
- Hardcoding `http://localhost:{{BACKEND_PORT}}` in frontend code.
- `origin: '*'` combined with `credentials: true`.
- Committing `.env` or real origin/secret values.
- Serving the built frontend by copying `dist/` into the backend folder as the integration strategy (layers stay separated).
- Claiming the dev proxy fixes production CORS (it does not exist in production).

## Limitations (honest)
- The Vite proxy only affects the Vite dev server; other bundlers need their own documented proxy key.
- Single-origin env pattern covers one frontend origin; the upgrade sample extends to an allow-list.
- This prompt does not implement authentication cookies themselves — only the CORS conditions they require.
