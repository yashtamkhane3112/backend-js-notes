---
name: cors-proxy
version: 1.0
variant: neutral
stack: any (target set by {{TARGET_STACK}})
category: http-routing
depends_on: []
source_videos: [3]
placeholders: [TARGET_STACK, API_VERSION, ALLOWED_ORIGIN, DEV_BACKEND_TARGET, TEST_ROUTE]
status: reviewed
last_reviewed: 2026-12-17
---

# Connect frontend and backend (CORS + dev proxy): stack-neutral prompt

Copy everything below the line into any AI. Set {{TARGET_STACK}} (for example "Python + FastAPI + PostgreSQL" or "Java + Spring Boot + MySQL").

---

You are a senior backend engineer working in {{TARGET_STACK}}. Implement the pattern below using that stack's normal tools and conventions. The behaviour and rules are fixed; the syntax is yours to choose.

## Pattern in one paragraph
A browser page served from one origin (scheme + host + port) may not freely read responses from an API on a different origin. The browser enforces this; the API server publishes an origin policy deciding which frontend origins may call it. During local development the frontend dev server can instead proxy API-prefixed requests to the backend, making them appear same-origin. In production there is no dev proxy: the deployed frontend origin must be explicitly allowed by the server policy, values come from configuration (never hardcoded localhost), and the frontend always calls relative, versioned API paths.

## Components and their responsibilities
| Component | Responsibility | Typical home in {{TARGET_STACK}} |
|---|---|---|
| API server | Enforce the origin policy on every request before routing; serve versioned routes | The web framework's middleware/filter layer |
| Frontend dev server | Forward API-prefixed requests to the backend during development only | The frontend build tool's dev-server config |
| Browser | Block reading responses whose origin is not allowed by the policy | (built into every browser) |
| Configuration | Hold the allowed frontend origin and backend address per environment | Environment variables / platform settings |

## Data contract
No persistence entities. Contract: frontend requests use relative paths under {{API_VERSION}} (for example {{TEST_ROUTE}}); responses keep one success envelope and one error envelope; credentialed calls (cookies) are allowed only for the explicitly configured origin {{ALLOWED_ORIGIN}}; no secrets or internal addresses are shipped in client code.

## Flow (numbered, in order)
1. Frontend code issues a request to a relative API path.
2. In development, the dev server intercepts the API prefix and forwards it to {{DEV_BACKEND_TARGET}}; the backend sees a same-origin request and answers normally.
3. In production (or whenever no proxy is involved), the browser sends the request cross-origin with its origin attached.
4. The server checks the attached origin against its configured policy before routing: allowed → handle and respond with the matching allow-origin header; not allowed → respond without permission and the browser blocks reading it.
5. Credentialed requests (cookies) succeed only when the exact origin is allow-listed and credentials are enabled on both sides.

## Rules (each with its reason)
1. Frontend uses relative versioned paths only. Reason: host and port change between local and production; relative paths do not.
2. Allowed frontend origin is configuration, never a hardcoded localhost value in committed code. Reason: the deployed frontend origin differs from the local one.
3. Credentialed access requires an exact-origin allow-list, never a wildcard. Reason: wildcard + credentials is rejected by browsers and would expose cookies to any site.
4. In development use the dev-server proxy for the API prefix; in production rely on the server origin policy. Reason: the proxy exists only in the dev server, the policy exists everywhere.
5. Register/enable the origin policy before all routes. Reason: every request must be decided before any handler runs.
6. After changing dev proxy or route configuration, restart the dev server before judging errors. Reason: that configuration loads only at process start.
7. A wildcard policy is acceptable only for fully public, cookie-less APIs, and that choice must be stated. Reason: it is a deliberate security trade-off, not a default.

## How this was done in the original stack (for reference only)
Node, Express, Mongoose stack: backend used the `cors` package registered with `app.use(cors({ origin: process.env.CORS_ORIGIN, credentials: true }))` at the top of the Express app, with the origin read from an environment variable; the Vite dev server used `server.proxy['/api'].target = 'http://localhost:3000'` in `vite.config.js` so `/api/...` requests were forwarded same-origin during development; API routes were standardised under `/api/v1/...`. Map each piece to the nearest idea and say where there is no equal: in {{TARGET_STACK}} the policy lives in its middleware/filter configuration, the dev proxy in its frontend tool's dev-server settings, and the allowed origin in its environment configuration.

## Acceptance checks (behaviour, not syntax)
| Request or action | Expected result |
|---|---|
| Frontend (dev) calls {{TEST_ROUTE}} relatively | Response data renders; no origin-blocked error in the browser console |
| A non-allow-listed origin calls the API | Browser blocks reading the response; error names the origin policy |
| The allow-listed origin calls with credentials | Request succeeds and the response carries that exact origin |
| Dev proxy target is changed and page reloaded without restart | Old behaviour persists; after restart the new target applies |
| Production-like config (no proxy) with deployed origin configured | Cross-origin call from the deployed frontend succeeds |

## Forbidden shortcuts
- Hardcoding the backend's local address into frontend code.
- Wildcard origin combined with credentialed requests.
- Committing configuration files that contain real origins/secrets (commit names-only samples instead).
- Claiming the development proxy solves production origin policy.
- Merging frontend build output into the backend codebase as the integration method (keep the layers independently deployable).

## Limitations (honest)
- The dev proxy is specific to each frontend tool-chain; some tools have no equivalent and must rely on the server policy even locally.
- A single allowed origin covers one frontend deployment; multiple deployments need an explicit allow-list.
- This pattern governs browser origin policy only; non-browser clients are not restricted by it and still need real authentication/authorization.
