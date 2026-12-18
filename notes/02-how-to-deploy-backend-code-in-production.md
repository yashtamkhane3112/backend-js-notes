# 02: How to deploy backend code in production

- Source: https://www.youtube.com/watch?v=pOV4EjUtl70
- Transcript used: Hindi, original-language track (YouTube transcript panel, Hindi; yt-dlp code `hi-orig`)
- Repo files: `src/index.js` (reference only — final entry point pattern), `.env.sample` (env var names only)
- Group: none
- Status: reviewed (R1 2026-12-17)

## 0. Revise card (read this first, 10 lines at most)
- Goal of this video in one line: Build a 15-line Express server, make it production-ready with dotenv, push to GitHub, and deploy it live.
- Use this when: your app runs locally but you don't know how it reaches production (port, secrets, deploy trigger).
- 5 key points:
 1. Only hard prerequisite: Node.js installed (`node -v`); npm comes with it.
 2. Express does two jobs: listen for requests and route paths (`/`, `/login`) to callbacks.
 3. No hot reload in backend — after every code change, restart the server.
 4. Production differences are small: secrets in `.env` via dotenv, and port from `process.env.PORT`.
 5. Deploy = push to GitHub branch → platform auto-builds and runs your start command.
- The one thing people get wrong: Hardcoding port/secrets in code and committing `.env` — both break or leak in production.

## 1. What the teacher taught (5 to 10 lines)
He deliberately deploys before teaching basics, to remove the fear of production early. He checks Node/npm versions, explains that a server must constantly *listen* and that Express handles listening + routing, and previews request methods (GET now; full topic in video 12). He creates an empty Node app with `npm init` (step-by-step, not `-y`), adds a `start` script, installs Express, and reads the official Hello World example line by line: `require('express')`, `const app = express`, `app.get('/', (req, res) => res.send(...))`, `app.listen(port,...)`. He adds `/twitter`, `/login` (with the leading-slash warning) and `/youtube` routes, learns restart-after-change (no hot reload; nodemon comes later, understanding first), then makes the app production-ready: install dotenv, create `.env` with `PORT`, load it once, read `process.env.PORT`. Finally he pushes to GitHub (with `.gitignore` excluding `node_modules` and `.env`), deploys on DigitalOcean App Platform (env vars set in the platform, auto-deploy on push), verifies the live routes, adds a `/github` JSON route, pushes again to prove push-to-deploy works, and destroys the app so no bill comes.

## 2. Concepts in simple words
| Term (Hindi term if used) | Simple meaning | Small example | Why it matters |
|---|---|---|---|
| Listen | Server stays running, waiting for requests | `app.listen(port, cb)` keeps terminal busy | A server that exits immediately serves nothing |
| Route | Path → function mapping | `/login` → login callback | Decides which code runs per URL |
| Port | Virtual number a server listens on (~65000 exist) | 3000, 4000 in demo; platform may force its own | Local choice need not exist/be free on the server |
| Callback | Function Express calls when a request arrives | `(req, res) => res.send('Hello World')` | All request handling is callbacks |
| Request / Response | `req` = what came in, `res` = what you send back | `res.send`, `res.json`, also cookie/status/file sending | The two objects you'll use everywhere |
| Environment variable | Config value kept outside code, in `.env` or platform settings | `PORT=3000` | Secrets and machine-specific values stay out of Git |
| dotenv | Package that loads `.env` into `process.env` | `require('dotenv').config` once at top | One line makes env vars usable anywhere |
| `.gitignore` | Files Git must never push | `node_modules`, `.env` | Secrets stay private; dependencies reinstall anywhere |
| Deploy | Running your code on someone else's machine | GitHub repo → DigitalOcean build → live URL | Production = code on a rented machine, auto-run |
| Start script | `package.json` command the platform runs | `"start": "node index.js"` → `npm run start` | Platforms need one standard way to boot your app |

## 3. Where and why (what goes where)
- **`package.json` (project root):** created by `npm init`; holds name/version/entry point (`index.js`), `scripts` (e.g. `start`), and `dependencies` (Express appears here after install). Why at root: npm and every platform look here first.
- **`index.js` (root, demo app):** the whole demo server — require Express, create `app`, define routes, `app.listen`. Why root here: it is the manual entry point named during `npm init`. (In the final repo this role is `src/index.js`; see §5 repo snippet.)
- **`.env` (project root, git-ignored):** `PORT=3000` etc. Why a separate file: values must change per machine (local vs platform) without code changes, and must never be committed.
- **`.gitignore` (project root):** lists `node_modules` and `.env`. Why: `node_modules` is recreatable with one install command; `.env` holds secrets.
- **GitHub repository (remote):** receives the push. Why GitHub first: deploy platforms pull code from Git — no GitHub, nothing to deploy.
- **Platform settings (DigitalOcean demo):** plan, branch, and environment variables (`PORT`) set in the dashboard, at app/component level. Why in the platform, not the repo: the platform owns the machine and may override `PORT`; secrets there are never exposed publicly.
- **Final repo reference:** `src/index.js` lines 2–16 loads dotenv (`path: './.env'`) and listens on `process.env.PORT || 8000` after DB connect — the production pattern from this video, grown up. (Repo file, lines from repo main.)

## 4. Request flow (only if the video has a request path)
Text diagram:
`Client -> Route -> Middleware -> Controller -> Model -> DB -> Response`
Video-demo flow for `GET /` (no middleware/controller/model/db in this demo):

| # | Step | File path | Lines (repo main) | What happens | Data in -> data out |
|---|---|---|---|---|---|
| 1 | Client sends GET / to localhost:PORT | n/a | n/a | Browser request arrives at the listening port | HTTP GET / -> request |
| 2 | Express matches route `/` | `index.js` (video demo, not in repo) | n/a — video demo | `app.get('/', cb)` fires its callback | path `/` -> callback |
| 3 | Callback sends response | `index.js` (video demo, not in repo) | n/a — video demo | `res.send('Hello World')` | req, res -> "Hello World" |
| 4 | Server keeps listening | `src/index.js` (repo) | 13 | `app.listen(process.env.PORT \|\| 8000, cb)` never exits while serving | port -> listening socket |

## 5. Code walkthrough
Video demo code (copied from Express docs, read line by line in the video). SOURCE: transcript only, UNVERIFIED against repo (final repo uses ESM `import`, different structure):

**File:** `index.js` (video demo, not in repo)
```js
const express = require('express')
const app = express()
const port = 3000

app.get('/', (req, res) => {
  res.send('Hello World')
})

app.get('/twitter', (req, res) => {
  res.send('hitesh.com') // spoken text UNCLEAR; later /github sends JSON via res.json(data)
})

app.listen(port, () => {
  console.log(`Example app listening on port ${port}`)
})
```
- `require('express')` + `express`: loads the installed dependency and creates the `app` object; every capability (`app.get`, `app.listen`, …) comes from this object. Why a factory call: Express docs pattern — one `app` per server.
- `app.get(path, callback)`: registers a GET route. Leading `/` is mandatory — forgetting it is called out as a very common mistake (line 161–162). Callback params are always `(req, res)` in that order.
- `res.send(...)`: sends the response body; argument need not be a plain string (HTML string in `/login`, object via later `res.json(data)` for `/github`).
- `app.listen(port, cb)`: starts listening; the process stays alive (terminal never frees) — that *is* a running server. Callback only logs startup.
- What breaks if you remove it: no `listen` → process exits instantly, nothing serves; no leading slash → route never matches ("Cannot GET /login" symptom class); hardcoded port → collides/forbidden on the deploy machine.

Repo final pattern (for DIFF awareness — ESM + env port; lines from repo main):

**File:** `src/index.js` (lines 2 to 16)
```js
import dotenv from "dotenv"
import connectDB from "./db/index.js";
import {app} from './app.js'
dotenv.config({
    path: './.env'
})

connectDB()
.then(() => {
    app.listen(process.env.PORT || 8000, () => {
        console.log(`⚙️ Server is running at port : ${process.env.PORT}`);
    })
})
```
- Lines 5–7: dotenv loads `.env` once at startup. Why: every later `process.env.*` read depends on this having run first.
- Line 13: port comes from the environment with an 8000 fallback — the production rule from this video (platform may force its own port). Why fallback: local runs still work when `.env` is absent.
- What breaks if you remove it: env vars are `undefined` (secrets/port silently wrong); no fallback → local run crashes on undefined port.

## 6. Setup steps (numbered, each with a check)
1. Install Node.js (any recent LTS; 18/19/20 fine, not ancient 12), then verify.
 Check: `node -v` -> prints a version like `v19.x`; `npm -v` -> prints npm version.
2. In an empty folder, initialise the app step by step (name it e.g. `chai-backend`).
 Check: `npm init` -> creates `package.json` with name `chai-backend`, version `1.0.0`, entry point `index.js`.
3. Create `index.js` with a `console.log` line; add a start script in `package.json`.
 Check: `npm run start` -> runs `node index.js` and prints your log line.
4. Install Express.
 Check: `npm i express` -> `express` appears under `dependencies` in `package.json`.
5. Replace `index.js` with the Hello World server (§5 demo code); run it.
 Check: `npm run start` -> terminal stays busy (server listening); browser `http://localhost:3000/` -> `Hello World`.
6. Add `/twitter` and `/login` routes (always with leading `/`); restart server after editing.
 Check: `http://localhost:3000/twitter` -> twitter text; `/login` -> login HTML heading. (Without restart: `Cannot GET /login`.)
7. Install dotenv and add `.env` with `PORT=3000`; load it at top, read `process.env.PORT`.
 Check: `npm i dotenv`; restart -> logs listening on the `.env` port value.
8. Create `.gitignore` with `node_modules` and `.env`; init git and push to a new GitHub repo.
 Check: `git init` + `git add.` + `git commit -m "first commit"` + `git branch -M main` + `git remote add origin <repo-url>` + `git push` -> files visible on GitHub, `.env` absent.
9. On the deploy platform: pick the GitHub repo + `main` branch, set env var `PORT`, create/deploy.
 Check: build logs end with listening message; app URL `/` -> `Hello World`, `/twitter` and `/youtube` respond.
10. Add a JSON route (`res.json(data)`), commit and push again.
 Check: after auto-redeploy, app URL `/github` -> JSON object response.
11. Destroy/delete the deployed app after the demo.
 Check: platform app list no longer shows it (no ongoing billing).

## 7. Best practice
- TEACHER: Understand each error before installing fixes (restart manually first; nodemon only later when the problem is understood). Name git branch `main`, ignore `.env`/`node_modules` from the first push, set env vars in the platform (not in code), verify locally after every route, and destroy paid demo resources afterwards.
- UPGRADE: Commit a `.env.sample` with variable *names* and empty/placeholder values (never real values) so collaborators know what to create:
  ```env
  PORT=
  MONGODB_URI=
  ```
 Why: a teammate cloning the repo otherwise crashes on undefined `process.env` reads with no hint which variables are required. (The final repo ships exactly this file; names only.)

## 8. Gotchas and common mistakes
- Forgetting the leading `/` in a route path — called out as a very common mistake; the route silently never matches.
- Expecting hot reload: backend code changes need a server restart until nodemon is introduced properly (video 07); "Cannot GET /x" after adding a route usually means restart, not a broken route.
- Hardcoding `const port = 4000` for production: that port may be busy or forbidden on the deploy machine; the platform forces its own `PORT` env var.
- Committing `.env`: DB username/password/URL become public with the repo. `.gitignore` must list `.env` before the first push.
- Committing `node_modules`: huge and recreatable via `npm i` from `package.json` — ignore it.
- Forgetting the `start` script: platforms boot apps with `npm start` by default; without it, deploy fails or they must set a custom start command in settings.
- Leaving the paid app running after demo: destroy it or billing continues (teacher destroys his for this reason).
- Trusting free tiers/platform prices from the video: his pricing claims (Railway/Render/Cyclic etc.) were already changing then and are UNCLEAR today — check current pricing before choosing.

## 9. Production checklist
- [ ] `node -v` / `npm -v` verified on the dev machine
- [ ] `start` script exists in `package.json`
- [ ] No secrets in code; `.env` holds values and is in `.gitignore`
- [ ] `.env.sample` (names only) committed for collaborators
- [ ] Port read from `process.env.PORT` with a local fallback
- [ ] Server restarted and every route verified locally before pushing
- [ ] Env vars also set in the deployment platform (app/component level)
- [ ] Demo/paid app destroyed after testing

## 10. Revision questions (5, with answers)
1. Q: What are the only two hard prerequisites before coding?
 A: Node.js installed (check `node -v`; any recent version) — npm comes bundled with it (lines 27–34).
2. Q: What two jobs does Express do in the demo?
 A: Listen on a port for requests, and route each path (`/`, `/twitter`, `/login`) to its callback function (lines 39–49, 145–150).
3. Q: You added `/login` route but browser says "Cannot GET /login". Why, and what's the fix?
 A: Backend has no hot reload — the running process still has old code. Stop and restart the server (`npm run start` again); only then does the new route exist (lines 168–176).
4. Q: What exactly makes the demo app "production ready" in this video?
 A: Two small changes: secrets/config move to `.env` loaded via dotenv (`require('dotenv').config` once, then `process.env.PORT`), instead of hardcoded values (lines 186–210).
5. Q: Why must `.env` and `node_modules` be in `.gitignore`?
 A: `.env` holds sensitive values (ports, later DB URL/password) that must never become public in a repo; `node_modules` is recreatable anywhere with `npm i` from `package.json` (lines 243–252).

## 11. Timestamp index
| Time | Topic | Link |
|---|---|---|
| 00:09 | Goal: build + deploy in this very video | https://www.youtube.com/watch?v=pOV4EjUtl70&t=9s |
| 01:25 | Series will be slow/deep by design | https://www.youtube.com/watch?v=pOV4EjUtl70&t=85s |
| 03:35 | Node.js prerequisite + version checks | https://www.youtube.com/watch?v=pOV4EjUtl70&t=215s |
| 05:12 | Server must listen; Express = listen + route | https://www.youtube.com/watch?v=pOV4EjUtl70&t=312s |
| 05:53 | Listen explained (someone must always be listening) | https://www.youtube.com/watch?v=pOV4EjUtl70&t=353s |
| 07:06 | Request types preview (GET now, full topic later) | https://www.youtube.com/watch?v=pOV4EjUtl70&t=426s |
| 09:26 | `npm init` step by step (not `-y`) | https://www.youtube.com/watch?v=pOV4EjUtl70&t=566s |
| 11:24 | `package.json` created; questions walked through | https://www.youtube.com/watch?v=pOV4EjUtl70&t=684s |
| 13:32 | `start` script (`node index.js`) | https://www.youtube.com/watch?v=pOV4EjUtl70&t=812s |
| 14:19 | Install Express (`npm i express`) | https://www.youtube.com/watch?v=pOV4EjUtl70&t=859s |
| 15:45 | Hello World code, line by line (require/app/port) | https://www.youtube.com/watch?v=pOV4EjUtl70&t=945s |
| 16:33 | `app.get` route + callback (req/res) | https://www.youtube.com/watch?v=pOV4EjUtl70&t=993s |
| 19:33 | `app.listen` — server stays alive listening | https://www.youtube.com/watch?v=pOV4EjUtl70&t=1173s |
| 21:36 | `/login` route + leading-slash warning | https://www.youtube.com/watch?v=pOV4EjUtl70&t=1296s |
| 25:06 | Production differences intro (secrets + forced port) | https://www.youtube.com/watch?v=pOV4EjUtl70&t=1506s |
| 26:03 | dotenv install + `.env` file created | https://www.youtube.com/watch?v=pOV4EjUtl70&t=1563s |
| 26:27 | `dotenv.config` + `process.env.PORT` proof | https://www.youtube.com/watch?v=pOV4EjUtl70&t=1587s |
| 28:35 | Where to deploy (platforms + paid tiers explained) | https://www.youtube.com/watch?v=pOV4EjUtl70&t=1715s |
| 31:01 | GitHub push steps + `.gitignore` (.env, node_modules) | https://www.youtube.com/watch?v=pOV4EjUtl70&t=1861s |
| 32:52 | `git add.` — everything except ignored files | https://www.youtube.com/watch?v=pOV4EjUtl70&t=1972s |
| 35:31 | DigitalOcean deploy: repo/branch/plan/env vars | https://www.youtube.com/watch?v=pOV4EjUtl70&t=2131s |
| 37:16 | Platform may override PORT; secrets untouched | https://www.youtube.com/watch?v=pOV4EjUtl70&t=2236s |
| 39:59 | Build logs + deployed successfully | https://www.youtube.com/watch?v=pOV4EjUtl70&t=2399s |
| 40:40 | Live routes verified (/, /twitter, /youtube) | https://www.youtube.com/watch?v=pOV4EjUtl70&t=2440s |
| 42:15 | New `/github` JSON route (`res.json`) | https://www.youtube.com/watch?v=pOV4EjUtl70&t=2535s |
| 44:38 | Push → auto-redeploy → live in production | https://www.youtube.com/watch?v=pOV4EjUtl70&t=2678s |
| 47:12 | Recap: dotenv is the major production change | https://www.youtube.com/watch?v=pOV4EjUtl70&t=2832s |
| 49:06 | Closing: confidence goal + destroy app warning | https://www.youtube.com/watch?v=pOV4EjUtl70&t=2946s |

## 12. DIFF / UNCLEAR / UNVERIFIED
- DIFF: Video demo uses CommonJS (`require('express')`, root `index.js`); final repo is ESM (`import`, `src/index.js` + `src/app.js` split, dotenv with explicit `./.env` path, `process.env.PORT || 8000`). Both shown separately in §5; demo pattern (listen/route/env port) is the same idea at different maturity.
- UNCLEAR: Exact port numbers in his localhost proof swings (3000 env vs 4000 hardcoded, lines 203–208, 319–323) — claim used is only "value comes from `process.env`". Platform names/prices (SeNode line 225, Cyclic $3, Railway/Render $5) are time-sensitive (2023-era) — do not reuse as current facts. recurring word (likely vast/complex). Keywords answer during `npm init` (lines 82–84) garbled. Twitter route response text (line 145) approximate.
- UNVERIFIED (code only spoken, not in repo): the demo server code in §5 (Hello World routes) — SOURCE: transcript only. DigitalOcean dashboard steps/prices are platform UI of that time, not verifiable from repo.

## 13. Connects to
- Earlier notes this depends on: 01 (server = software; two components — this video is the practical proof).
- Later notes that use this: 03 (CORS/proxy for the frontend talking to this server), 07 (professional setup re-does `npm init`/scripts properly, adds nodemon), 08 (dotenv + DB connect in `src/index.js`), 12 (request/response deep-dive promised at lines 50–58).
- Prompt file(s) made from this: none (notes only, per ANALYSIS D1 — env/port rules are captured in the 07 project-setup and 08 database prompts).
