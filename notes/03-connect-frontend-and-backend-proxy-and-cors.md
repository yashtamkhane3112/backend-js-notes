# 03: Connect frontend and backend (proxy and CORS)

- Source: https://www.youtube.com/watch?v=fFHyqhmnVfs
- Transcript used: Hindi, original-language track (YouTube transcript panel, Hindi; yt-dlp code `hi-orig`)
- Repo files: `src/app.js` (final CORS pattern, lines 7–10)
- Group: none
- Status: reviewed (R1 2026-12-17)

## 0. Revise card (read this first, 10 lines at most)
- Goal of this video in one line: Connect a React frontend to your Express backend without CORS errors — via Vite proxy locally, backend CORS whitelist in production.
- Use this when: browser shows a CORS error, or you must call `localhost:3000` API from a Vite app on another port.
- 5 key points:
 1. Cross-origin = different scheme, host, OR port — `5173` frontend to `3000` backend is cross-origin.
 2. The browser blocks; the server's CORS policy decides who is allowed in.
 3. Local fix: Vite `server.proxy` for `/api` → backend target; request looks same-origin to the server.
 4. Production fix: backend `cors` package whitelisting your deployed frontend origin (env-driven, never hardcoded localhost).
 5. Standardise routes `/api/v1/...` and request with relative paths (`/api/jokes`), never full localhost URLs in frontend code.
- The one thing people get wrong: Copying a localhost whitelist/proxy target to production, where origins and ports are completely different.

## 1. What the teacher taught (5 to 10 lines)
He builds both sides in sibling folders (`backend/`, `frontend/`). Backend: `npm init`, entry `server.js`, modern ESM syntax (`import express`), and he hits + fixes the classic error "Cannot use import statement outside a module" by adding `"type": "module"` to `package.json`. Port uses the production pattern `process.env.PORT || 3000`. He serves a `/jokes` array (`{id, title, content}` objects) with `res.send(jokes)`. Frontend: explains tool-chains/bundlers, scaffolds React+JavaScript with `npm create vite@latest.`, renders jokes with `jokes.map(...)` + mandatory `key`, then fetches from the backend with axios inside `useEffect` (`axios.get(...).then(r => setJokes(r.data))`). The browser blocks the request with a CORS error. He explains cross-origin with a house/guest analogy (URL *and* port must match; the browser is the guard, the server sets the policy), shows both fixes — server-side `cors` whitelist and frontend-side proxy — and then standardises the route to `/api/jokes` (previewing `/api/v1/`) and configures Vite proxy (`server.proxy['/api'].target = 'http://localhost:3000'`) so requests look same-origin. He debugs a `map` implicit-return mistake live, then demonstrates the bad practice of serving the built frontend (`dist/`) from Express via `express.static`, showing why frontend/backend must stay separated.

## 2. Concepts in simple words
| Term (Hindi term if used) | Simple meaning | Small example | Why it matters |
|---|---|---|---|
| Origin | Scheme + host + port of where a page runs | `http://localhost:5173` vs `http://localhost:3000` = different origins | Any difference counts as cross-origin |
| CORS | Browser-enforced policy: server declares which origins may read its responses | Browser blocks jokes fetch until allowed | Security: stops any website reading/spamming your API (bandwidth bills) |
| Tool-chain / bundler | Tool that bundles your many JS files into browser-ready HTML/CSS/JS | Vite (`npm create vite@latest.`); also CRA, Parcel | Every React app is built by one; proxy config lives in its config |
| ESM vs CommonJS | Two module systems: `import` (ESM) vs `require` (CommonJS) | Error fixed by `"type": "module"` in `package.json` | Wrong setting = immediate startup error |
| Proxy | Frontend dev-server forwards `/api` requests to the backend and presents them as same-origin | Vite `server.proxy` → target `http://localhost:3000` | Dev-only convenience; removes CORS error locally |
| Whitelist | Server explicitly allows listed origins | `origin: process.env.CORS_ORIGIN` in final repo | The production-correct CORS fix |
| `app.use` middleware | Function that intercepts requests in the middle | `app.use(cors(...))`, `app.use(express.static('dist'))` | Where CORS and static serving plug in |
| API standardisation | Fixed route shape `/api/v1/resource` | `/api/jokes` in demo → `/api/v1/...` in final repo | Frontend code stays relative and portable |
| Static serving | Backend directly serves built frontend files | `express.static('dist')` (demoed as bad practice) | Mixing layers: every frontend change needs manual rebuild+copy |

## 3. Where and why (what goes where)
- **`backend/server.js` (demo) / `src/app.js` (final repo):** Express app lives here; CORS middleware is registered with `app.use(...)` before routes. Why first: every incoming request must pass the CORS check before any route runs. Final repo pattern (`src/app.js` lines 7–10, repo main): `cors({ origin: process.env.CORS_ORIGIN, credentials: true })` — origin from env (never hardcoded localhost), credentials allowed because auth cookies are used later in the series.
- **`backend/package.json`:** `"type": "module"` here makes Node treat `.js` files as ESM so `import` works. Why here: it's the project manifest — one setting fixes the whole folder.
- **Backend routes (`/jokes` → `/api/jokes` demo; `/api/v1/...` final):** standardised, versioned paths. Why: frontend then calls relative `/api/...` paths that work local and production unchanged.
- **`frontend/vite.config.js`:** `server.proxy` block maps `/api` → backend target. Why in the bundler config: only the Vite dev server can proxy; this file exists only in development (production target is changed to the deployed server URL, line 296).
- **`frontend/src/App.jsx` (demo):** `useState` + `useEffect` + axios fetch + `map` render with `key`. Why here: data consumption is a frontend concern; backend changes never touch this file except the `/api` path.
- **`frontend/dist/` + backend `express.static` (bad-practice demo only):** built frontend copied *into* the backend folder and served by Express. Why not here in real projects: frontend changes stop propagating until manual rebuild + recopy + restart (lines 360–369).

## 4. Request flow (only if the video has a request path)
Text diagram:
`Client -> Route -> Middleware -> Controller -> Model -> DB -> Response`
Demo `GET /api/jokes` through the Vite proxy (no controller/model/db in demo):

| # | Step | File path | Lines (repo main) | What happens | Data in -> data out |
|---|---|---|---|---|---|
| 1 | Frontend requests relative path | `frontend/src/App.jsx` (video demo) | n/a — video demo | `axios.get('/api/jokes')` inside `useEffect` | '' -> GET /api/jokes |
| 2 | Vite dev server proxies `/api` | `frontend/vite.config.js` (video demo) | n/a — video demo | `server.proxy['/api'].target` forwards to `http://localhost:3000`, request appears same-origin | /api/jokes -> http://localhost:3000/api/jokes |
| 3 | Express CORS middleware checks origin | `src/app.js` (repo final pattern) | 7–10 | `cors({origin: CORS_ORIGIN, credentials: true})` allows configured origin | Origin header -> allowed/blocked |
| 4 | Route handler sends jokes array | `backend/server.js` (video demo) | n/a — video demo | `app.get('/api/jokes', (req,res) => res.send(jokes))` | request -> jokes JSON array |
| 5 | Frontend stores and renders | `frontend/src/App.jsx` (video demo) | n/a — video demo | `.then(r => setJokes(r.data))`, then `jokes.map(...)` with `key={joke.id}` | JSON data -> rendered list |

## 5. Code walkthrough
Demo backend (video; SOURCE: transcript only — shown on screen, not in repo; final repo pattern in §3/§4):

**File:** `backend/server.js` (video demo)
```js
import express from 'express'

const app = express()
const port = process.env.PORT || 3000

app.get('/', (req, res) => {
  res.send('Server is ready')
})

app.get('/api/jokes', (req, res) => {
  res.send(jokes) // array of { id, title, content }
})

app.listen(port, () => console.log(`Server ready on port ${port}`))
```
- `import express` (ESM): works only because `package.json` got `"type": "module"` — without it Node throws "Cannot use import statement outside module" (lines 72–84). Why it matters: every file's module style must match the manifest.
- `process.env.PORT || 3000`: env value wins in production (platform forces its port), hardcoded 3000 is only the local fallback (lines 62–66). What breaks if removed: deployed app listens on wrong/busy port or not at all.
- `res.send(jokes)`: sends the array as the API response; frontend reads it as `response.data` (axios parses it; no manual JSON parsing needed, lines 190–193).

Demo frontend + proxy (video demo; keep the two fixes distinct):

**File:** `frontend/src/App.jsx` (video demo, excerpt)
```jsx
useEffect(() => {
  axios.get('/api/jokes')
    .then((response) => setJokes(response.data))
    .catch((error) => console.log(error))
}, [])

{jokes.map((joke) => (
  <div key={joke.id}>
    <h3>{joke.title}</h3>
    <p>{joke.content}</p>
  </div>
))}
```
- `useEffect(..., [])`: fetch once on load. Why relative `/api/jokes`: thanks to the proxy this works unchanged local → production (target changes, code doesn't).
- `.then(r => setJokes(r.data))`: axios already parses JSON; `r.data` is the jokes array. `.catch` logs errors (demo-level handling).
- Parentheses around the returned JSX: implicit return. With curly braces `{ return (...) }` is required — forgetting `return` was his live bug (lines 313–318): data arrived (count 5) but nothing rendered.
- `key={joke.id}`: mandatory in loops so React can tell elements apart/optimise the tree; warning otherwise (lines 153–156).

**File:** `frontend/vite.config.js` (video demo, excerpt)
```js
export default defineConfig({
  plugins: [react()],
  server: {
    proxy: {
      '/api': {
        target: 'http://localhost:3000',
      },
    },
  },
})
```
- `server.proxy['/api'].target`: any frontend request starting `/api` is forwarded to the backend, and the backend sees it as a same-origin request — this is why no CORS error occurs in dev (lines 284–297). Why dev-only: Vite dev server exists only locally; production replaces target with the deployed server URL (line 296). What breaks if removed: direct cross-origin call `localhost:5173 → localhost:3000` is blocked by the browser again.

## 6. Setup steps (numbered, each with a check)
1. Backend folder: `npm init` → entry `server.js`; add `"type": "module"` + start script (`node server.js` — spoken format UNCLEAR) in `package.json`.
 Check: `npm run start` (or `node server.js`) -> server logs ready; no module error.
2. Install Express; add port `process.env.PORT || 3000`, `/` route, `/api/jokes` route sending the jokes array; listen.
 Check: `http://localhost:3000/api/jokes` -> JSON array of `{id,title,content}`.
3. Frontend folder: scaffold Vite React JavaScript in current folder.
 Check: `npm create vite@latest.` (React, JavaScript) -> `package.json` in `frontend/`; `npm install` succeeds.
4. Trim `App.jsx` to an `<h1>`, add `jokes` state rendered as count + mapped list (parentheses implicit return, `key={joke.id}`).
 Check: `npm run dev` -> page on `http://localhost:5173` shows "Jokes: 0" with no errors.
5. Install axios; fetch in `useEffect` with `.then(r => setJokes(r.data))` + `.catch`.
 Check: request fires — and browser console shows the CORS blocked error (expected at this stage).
6. Add Vite proxy for `/api` → `http://localhost:3000` in `vite.config.js`; restart frontend.
 Check: reload frontend -> jokes count/list render, no CORS error in console.
7. (Production pattern, final repo) Backend CORS: `npm i cors`; `app.use(cors({ origin: process.env.CORS_ORIGIN, credentials: true }))`; set `CORS_ORIGIN` env var to the deployed frontend origin.
 Check: request from deployed frontend origin succeeds; request from any other origin is blocked by browser.

## 7. Best practice
- TEACHER: Standardise API paths (`/api/v1/...`) on the backend, call relative paths from the frontend, prefer proxy in dev and whitelist in production, keep frontend and backend decoupled (never copy `dist/` into the backend), restart dev server after config-file changes, and debug `map` rendering by checking data arrival (count) before blaming effects.
- UPGRADE: Never allow `origin: '*'` together with `credentials: true` — browsers reject credentialed wildcard CORS and it leaks cookies to any site. Use an explicit origin allow-list from env:
  ```js
  // UPGRADE sample (concept): allow-list from env, credentials safe
  const allowed = (process.env.CORS_ORIGIN || '').split(',')
  app.use(cors({ origin: allowed, credentials: true }))
  ```
 Why: the repo's single-origin env pattern (line 8) is the teaching version; multi-origin env lists are the production extension without opening CORS to everyone.

## 8. Gotchas and common mistakes
- Different port = cross-origin: `5173 → 3000` on the same localhost still triggers CORS; origin includes the port.
- Hardcoding `http://localhost:3000/api/jokes` in frontend code: works today, breaks the moment backend domain/port changes; use relative `/api/...` + proxy/env.
- Copying the local whitelist (`localhost:5173`) into production: deployed frontend has a different origin (Vercel/Netlify domain) and backend a platform-forced port — the app breaks only in production.
- `origin: '*'` blindly: fine for fully public APIs (his GitHub API example), wrong for cookie-auth APIs; interviewers/companies treat it as a security decision, not a default.
- Missing `return` in `map` with curly braces: data loads (count changes) but list renders nothing — use parentheses for implicit return.
- Adding state to `useEffect` dependency array to "fix" rendering: he explicitly warns this misdiagnoses the real `map` bug; proper `useEffect` teaching comes in the React series.
- Serving `dist/` from Express as a shortcut: frontend edits silently don't appear until rebuild + recopy `dist` + restart — the bad practice demo (lines 360–369).
- Forgetting to restart Vite after `vite.config.js` changes: proxy config loads at dev-server start only.
- CRA vs Vite proxy confusion: CRA uses `"proxy"` in `package.json`; Vite uses `server.proxy` in `vite.config.js` — putting one tool's config in the other tool does nothing.

## 9. Production checklist
- [ ] Frontend calls relative `/api/v1/...` paths only (no localhost URLs in code)
- [ ] Backend CORS origin comes from env var (`CORS_ORIGIN`), never hardcoded localhost
- [ ] `credentials: true` only with an explicit origin allow-list (never `*`)
- [ ] Proxy target in dev config points at the real backend port; production target documented/switched
- [ ] Frontend and backend deployed/built independently (no copied `dist/` in backend)
- [ ] Dev servers restarted after `vite.config.js` / route changes; verified in browser console (no CORS errors)

## 10. Revision questions (5, with answers)
1. Q: Why does `localhost:5173 → localhost:3000` trigger CORS even though both are "localhost"?
 A: Origin includes scheme + host + port. Different port = different origin = cross-origin request the browser blocks unless the server's CORS policy allows it (lines 207–210).
2. Q: What is the difference between the proxy fix and the CORS whitelist fix?
 A: Proxy (frontend dev server) forwards `/api` to the backend so the request looks same-origin — dev convenience only. Whitelist (backend `cors` package) makes the server explicitly allow your frontend's origin — the production fix (lines 212–227, 261–297).
3. Q: Why does `import express from 'express'` crash until `package.json` changes?
 A: Node treats `.js` as CommonJS by default; `import` is ESM syntax. Adding `"type": "module"` tells Node to assemble all project JS files as modules (lines 72–84).
4. Q: Jokes count went 0 → 5 but nothing rendered. What was the bug?
 A: Not `useEffect` — the `jokes.map` used curly braces without `return`. Switching to parentheses (implicit return) fixed rendering (lines 313–318).
5. Q: Why is serving the frontend `dist/` from Express called a bad practice here?
 A: Frontend changes don't propagate: every edit needs manual rebuild (`npm run build`), deleting/copying fresh `dist` into backend, and server restart. Keep frontend and backend separated (lines 360–369).

## 11. Timestamp index
| Time | Topic | Link |
|---|---|---|
| 00:00 | Don't fear production; special full-stack video | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=0s |
| 01:13 | Big-picture mindset: servers, deploy, tool-chain, CORS topics | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=73s |
| 02:53 | Tool-chain + CORS error preview | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=173s |
| 05:34 | Backend folder: npm init, server.js entry | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=334s |
| 08:06 | Port pattern `process.env.PORT \|\| 3000` | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=486s |
| 09:24 | ESM error → `"type": "module"` fix | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=564s |
| 11:21 | `/jokes` route + array of objects | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=681s |
| 13:03 | Reading JSON responses (formatter/tree view tip) | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=783s |
| 14:54 | Tool-chain/bundler concept (Vite here) | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=894s |
| 16:02 | Vite chosen over CRA/Parcel for the demo | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=962s |
| 17:11 | `npm create vite@latest.` (dot = current folder) | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=1031s |
| 18:55 | Frontend map render + mandatory `key` | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=1135s |
| 21:22 | fetch vs axios (loading/error/interceptors) | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=1282s |
| 23:03 | axios + useEffect fetch, `.then(r.data)` | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=1383s |
| 25:46 | CORS error appears in browser console | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=1546s |
| 27:16 | Cross-origin explained (URL and port both matter) | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=1636s |
| 27:57 | Server-side solution: whitelist the frontend origin | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=1677s |
| 29:02 | `cors` package + `app.use(cors)` | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=1742s |
| 30:06 | Local vs production whitelist warning | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=1806s |
| 32:14 | Standardise route: `/api/jokes` (→ `/api/v1`) | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=1934s |
| 34:31 | Proxy concept introduced | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=2071s |
| 36:30 | Vite `server.proxy` config written | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=2190s |
| 37:34 | Why proxy looks same-origin to the server | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=2254s |
| 39:24 | Jokes render after proxy; map-return debug | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=2364s |
| 42:51 | Bad practice: build → serve `dist` from backend | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=2571s |
| 44:39 | `app.use(express.static('dist'))` demo | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=2679s |
| 47:50 | Why frontend edits don't propagate (rebuild+copy+restart) | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=2870s |
| 49:26 | Recap: proxy vs whitelist; keep layers separated | https://www.youtube.com/watch?v=fFHyqhmnVfs&t=2966s |

## 12. DIFF / UNCLEAR / UNVERIFIED
- DIFF: Video shows both fixes in sequence (backend `cors` package discussed, then Vite proxy implemented as the working dev solution); final repo `src/app.js` (lines 7–10) implements the backend whitelist with env origin + `credentials: true` and has no proxy (proxy is frontend-tooling only, not in backend repo). Demo routes (`/jokes`, `/api/jokes`, `server.js`) are video-only scaffolding; repo mounts versioned routers under `/api/v1/...` (lines 30–38).
- UNCLEAR: Exact start-script format spoken at line 51 (garbled). Vite default port spoken as 5137 once (line 229) and 5173 elsewhere — 5173 is Vite's real default; 5137 treated as caption slip. axios weekly-install numbers and platform claims are time-sensitive, not reused as facts.
- UNVERIFIED (code only spoken, not in repo): demo backend/frontend/proxy code in §5 — SOURCE: transcript only. Vite config option details beyond basic `target` (changeOrigin/rewrite only named, line 280).

## 13. Connects to
- Earlier notes this depends on: 01 (server/API mental model), 02 (Express server, restart rule, `process.env.PORT`).
- Later notes that use this: 07 (ESM `"type": "module"` + professional setup), 15 (Postman sees the same routes without browser CORS), 16–17 (cookie credentials make CORS `credentials: true` load-bearing).
- Prompt file(s) made from this: `prompts/http-routing/cors-proxy-node-v1.md` (FULL), `prompts/http-routing/cors-proxy-neutral-v1.md` (NEUTRAL).
