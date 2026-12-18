# 07: How to setup a professional backend project

- Source: https://www.youtube.com/watch?v=9B4CvtzXRpc
- Transcript used: Hindi, original-language track (YouTube transcript panel, Hindi; yt-dlp code `hi-orig`)
- Repo files: `package.json`, `.prettierrc`, `src/constants.js`, `src/index.js`, `src/app.js` (structure references; see §5)
- Group: none
- Status: reviewed (R1 2026-12-17)

## 0. Revise card (read this first, 10 lines at most)
- Goal of this video in one line: Professionally initialise the chai-backend repo — git, ESM, dotenv-prep, nodemon, Prettier, and the standard `src/` structure.
- Use this when: starting any serious backend project that a team (or future you) must clone and run.
- 5 key points:
 1. One project end-to-end in a fresh public repo; follow its models while learning, but any model achieving the functionality is valid.
 2. `"type": "module"` in `package.json` for the whole project (import syntax everywhere, consistent).
 3. Dev-only tools (nodemon, prettier) go in `devDependencies` (`npm i -D …`), never main dependencies.
 4. Git tracks files, not folders: keep empty-but-needed folders with an empty `.gitkeep`; ignore `.env`/`node_modules` via `.gitignore` generator + `.env.sample`.
 5. Team formatting is agreed in repo files (`.prettierrc` + `.prettierignore`), not editor settings — otherwise merges explode.
- The one thing people get wrong: Installing everything as main dependencies and pushing `.env` secrets to GitHub.

## 1. What the teacher taught (5 to 10 lines)
He shifts from basics to the professional journey: 100% production-grade code following big-company standards, built into one fresh public GitHub repo taken end-to-end. He previews the final project through its designer screens (UI designers work from Figma-style instructions; frontend engineers connect UI to APIs; backend developers only care which data points must be collected, stored, processed, and presented — e.g. liked videos and history stored as user data), shows the Eraser data models (User fields including refresh-token previews), and answers the common question: follow this exact model while following the series, but any differently-shaped model achieving the functionality is equally correct — modelling is decided by future scope. He then sets up professionally: `npm init` (entry later moved into `src/`), `git init` + README + first commit, branch renamed `master` → `main`, GitHub repo `chai-backend` created public, origin added, upstream set and pushed. He solves the empty-folder problem with `public/temp/.gitkeep`, generates a Node `.gitignore` (ignoring `node_modules` and all `.env*` files) and creates `.env.sample` for learners instead of pushing `.env`. Inside `src/` he creates `index.js` + `constants.js`, sets `"type": "module"`, installs nodemon as a devDependency with a `dev` script, creates the professional folders (controllers, db, middlewares, models, routes, utils), and installs/configures Prettier (`.prettierrc`, `.prettierignore`) so a whole team formats identically. He closes by promising error-handling/API-response videos next before models.

## 2. Concepts in simple words
| Term (Hindi term if used) | Simple meaning | Small example | Why it matters |
|---|---|---|---|
| Production-grade setup | Project scaffolding a big company/team could adopt as-is | Fresh repo + standards from day one | Code stops being throwaway practice |
| ESM (`type: module`) | Whole project uses `import` syntax | `"type": "module"` in `package.json` | Consistency; the alternative `require` style works too but not mixed |
| devDependency | Package needed only while developing, not in production | nodemon, prettier via `npm i -D <pkg>` | Production installs stay lean/correct |
| `main` branch | Default branch name matching GitHub standard | `git branch -M main` (renames the current branch) | Rename once, then plain `git push` works with upstream set |
| `.gitkeep` | Empty placeholder file so Git tracks a needed folder | `public/temp/.gitkeep` | Git tracks files, never empty folders |
| `.gitignore` generator | Website that emits a ready ignore list per stack | Node template incl. `node_modules`, `.env*` | Secrets/caches never reach GitHub |
| `.env.sample` | Committed file with variable *names* and empty values | `PORT=`, `MONGODB_URI=` | Collaborators know what to create without leaking secrets |
| Entry point | File the runtime starts from (`main` in package.json) | Demo promised root `index.js`, final repo `src/index.js` | Boot order starts here |
| Utilities folder | Home for repeated helpers (mail, upload, tokens) | One mail helper called from many flows | Write once, reuse everywhere |
| Prettier config | Repo-committed formatting rules + ignore list | `.prettierrc` (`tabWidth: 2`, `semi: true`), `.prettierignore` | Whole team formats identically; merges stay clean |

## 3. Where and why (what goes where)
- **`package.json` (root):** manifest — name `chai-backend`, version, description, `"type": "module"` (line 5), `main` (line 6), `scripts.dev` (line 8), keywords/author/license (from `npm init` answers), `devDependencies` vs `dependencies`. Why at root: npm, Node, and platforms read it first.
- **`src/` (all source):** his organisation choice — all work files inside `src/` for tidiness (root keeps only configs like `package.json`).
- **`src/index.js`:** entry point (DB connect + listen, filled in videos 08+). Why in `src/`: boot code belongs with source, not project root.
- **`src/constants.js`:** shared fixed values; repo has exactly `export const DB_NAME = "videotube"` (line 1). Why a constants file: fixed values in one named place.
- **`src/db/`:** database connection logic (any DB). Why separate: connection is one concern, written once (video 08).
- **`src/models/`:** data schemas (videos 05–06, 10, 23). Why separate: structure definitions only.
- **`src/controllers/`:** major functionality (functions). Why separate from routes: logic vs URL mapping are different concerns.
- **`src/routes/`:** URL → controller mapping in dedicated files. Why separate: routes grow numerous/complex; earlier demos inline `app.get` in index is not professional at scale.
- **`src/middlewares/`:** code run between request arrival and fulfilment (e.g. cookie/eligibility checks before serving data). Why separate: cross-cutting checks plug in before handlers.
- **`src/utils/`:** repeated utilities (file upload, mailing, tokens). Why separate: write once in a helper, import everywhere.
- **`public/temp/` (+`.gitkeep`):** temporary upload folder kept in Git via placeholder. Why placeholder: Git cannot track the empty folder itself.
- **`.env` (ignored) / `.env.sample` (committed):** real values locally only; names-only sample for everyone else. Why split: secrets must be picked up from the environment in production, never from a pushed file.
- **`.prettierrc` + `.prettierignore` (root):** committed team formatting rules and their exceptions (`.env*`, `node_modules`, editor settings, dist). Why in repo: editor extensions alone don't travel with the clone.

## 4. Request flow (only if the video has a request path)
N/A — setup video. No endpoint is created (index/app files are created empty/promised here; first real flow arrives in videos 08–09). Middleware is explained in words only (request → check in between → fulfil).

## 5. Code walkthrough
Final repo definitions for the pieces created/promised in this video (lines from repo main):

**File:** `package.json` (lines 1 to 20)
```json
{
  "name": "chai-backend",
  "version": "1.0.0",
  "description": "a backend at chai aur code channel - youtube",
  "type": "module",
  "main": "index.js",
  "scripts": {
    "dev": "nodemon -r dotenv/config --experimental-json-modules src/index.js"
  },
  "keywords": [
    "javascript",
    "backend",
    "chai"
  ],
  "author": "Hitesh Choudhary",
  "license": "ISC",
  "devDependencies": {
    "nodemon": "^3.0.1",
    "prettier": "^3.0.3"
  },
```
- Line 5 `"type": "module"`: the ESM switch he adds mid-video (lines 170–173) — every `.js` file then uses `import`.
- Line 6 `"main": "index.js"`: the `npm init` entry-point answer kept from init (the real boot file is `src/index.js` referenced by the dev script — see DIFF).
- Line 8 dev script: nodemon auto-restarts on save (his simple spoken version was `nodemon src/index.js`; final adds `-r dotenv/config --experimental-json-modules`). Why nodemon at all: manual stop/start after every edit doesn't scale (lines 174–178).
- Lines 17–20: nodemon + prettier as `devDependencies` via `npm i -D` — development-only tools, excluded from production installs (lines 179–185, 251–253).
- What breaks if removed: no `"type": "module"` → import-syntax crash (video 03's error); nodemon as main dependency → production installs carry dev tooling; no dev script → every edit needs manual restart.

**File:** `.prettierrc` (lines 1 to 7)
```json
{
    "singleQuote": false,
    "bracketSpacing": true,
    "tabWidth": 2,
    "trailingComma": "es5",
    "semi": true
}
```
- `singleQuote: false`: double quotes everywhere (his choice, line 264). `bracketSpacing: true`: spaces inside braces. `tabWidth: 2`: the team tab decision he emphasises (lines 266–268). `semi: true`: semicolons required. `trailingComma: "es5"`: his chosen trailing-comma syntax (lines 270–272).
- Why a committed file at all: four teammates with four editor defaults produce thousand-conflict merges; the repo file wins on every clone (lines 244–250).
- Companion `.prettierignore` (repo root, taught lines 275–283): excludes `.env*` files (key=value syntax Prettier would mangle), `node_modules` (never hand-edit), editor settings, dist output.

## 6. Setup steps (numbered, each with a check)
1. Verify Node/npm, create empty folder `chai-backend`, open in VS Code.
 Check: `node -v` -> version printed (18/19/20 all fine).
2. `npm init` answering step by step: name `chai-backend`, version `1.0.0`, any description, entry `index.js` (adjusted later), keywords `javascript, backend, chai`, author, ISC license.
 Check: `package.json` created with those fields.
3. Add `README.md` (title + series description + links); `git init`.
 Check: `git status` works in the folder.
4. First commit and branch rename: `git add.`, `git commit -m "start: add initial files for backend"`, `git branch -M main`.
 Check: `git branch` shows `main` (not `master`).
5. Create public GitHub repo `chai-backend`; add remote and push with upstream.
 Check: `git remote add origin <url>`; `git push -u origin main` -> files visible on GitHub after refresh.
6. Create `public/temp/` and put an empty `.gitkeep` inside.
 Check: `git status` now lists `public/temp/.gitkeep` (folder alone would be invisible).
7. Generate Node `.gitignore` (generator site → Node template, paste at root); confirm it covers `node_modules` and `.env*`; create `.env` locally (values) + `.env.sample` (names, empty values).
 Check: `git status` does not list `.env` or `node_modules`; `.env.sample` is listable/committable.
8. Create `src/` with files `index.js` and `constants.js` (e.g. `touch` commands or editor).
 Check: `git status` lists both new files under `src/`.
9. In `package.json`: set `"type": "module"`; install dev tools: `npm i -D nodemon`, `npm i -D prettier`.
 Check: `package.json` shows `"type": "module"`; `nodemon`+`prettier` under `devDependencies` (not `dependencies`).
10. Add dev script: `"dev": "nodemon src/index.js"` (final repo variant adds dotenv preload flags — see §12).
 Check: `npm run dev` starts the (still empty) indexer via nodemon without module errors.
11. Create folders `src/controllers`, `src/db`, `src/middlewares`, `src/models`, `src/routes`, `src/utils` (mkdir).
 Check: folders exist locally (Git will track them once files land inside — expected, not an error).
12. Add `.prettierrc` (singleQuote false, bracketSpacing true, tabWidth 2, trailingComma es5, semi true) and `.prettierignore` (`.env*`, `node_modules`, dist, editor settings).
 Check: files at root; committing + pushing shows them on GitHub; a teammate clone formats identically.

## 7. Best practice
- TEACHER: Fresh public repo per project; branch named `main`; `.gitkeep` for tracked empty folders; generated `.gitignore` + `.env.sample` instead of pushing secrets; one module system project-wide; dev-only tools as devDependencies; folder structure created up-front even though Git only tracks files; formatting agreed in committed config before team merges; replicate the whole setup by cloning rather than trusting editor presets.
- UPGRADE: Pin the exact dev-script form into a committed `start` script as well (production boots with `npm start`, not `npm run dev`):
  ```json
  // UPGRADE sample (concept): dev watcher + production entry kept distinct
  "scripts": {
    "dev": "nodemon src/index.js",
    "start": "node src/index.js"
  }
  ```
 Why: the video's repo ends with only a `dev` script; deploy platforms default to `npm start` and need the plain node entry (video 02's lesson).

## 8. Gotchas and common mistakes
- Pushing `.env`: GitHub warns, but the secret is already public once pushed — ignore it *before* the first commit and ship `.env.sample` instead.
- Wondering why a just-created folder "isn't in Git": Git tracks files only; empty folders need `.gitkeep`.
- `npm i nodemon` without `-D`: dev tool lands in production `dependencies`.
- Mixing ESM `import` in some files and CommonJS `require` in others: pick `"type": "module"` (or the opposite) project-wide. Bonus friction he flags: dotenv is awkward to load in pure ESM — solution deferred to video 08.
- Renaming branch with the wrong command form: `git branch -M main` (capital M = move/rename current branch); `-m` alone creates/renames differently — use his shown form.
- Forgetting upstream: first push needs `git push -u origin main`; afterwards plain `git push` works.
- Editor-only Prettier formatting: teammates' VS Code defaults diverge (2 vs 4 spaces, semicolons) → conflict storms on merge; commit `.prettierrc` instead.
- Letting Prettier touch `.env*` files: key=value syntax gets mangled — hence `.prettierignore`.
- Creating all `src/` folders and expecting them on GitHub immediately: they appear remotely only when the first file inside each is committed.

## 9. Production checklist
- [ ] Fresh repo cloned/created; `node -v` verified
- [ ] `package.json`: `"type": "module"`, correct `main`/scripts
- [ ] nodemon/prettier in `devDependencies` only
- [ ] `.gitignore` covers `node_modules` + `.env*`; `.env.sample` committed with names only
- [ ] Branch is `main`; upstream set; first push visible on GitHub
- [ ] `src/` structure exists (controllers, db, middlewares, models, routes, utils) with `.gitkeep` where still empty
- [ ] `.prettierrc` + `.prettierignore` committed; `npm run dev` boots without module errors

## 10. Revision questions (5, with answers)
1. Q: Why does Git ignore a newly created empty folder, and what is the standard fix?
 A: Git tracks files, not folders — an empty folder changes nothing. Put an empty `.gitkeep` file inside it (standard procedure) so the folder is tracked (lines 126–134).
2. Q: `npm i nodemon` vs `npm i -D nodemon` — what changes?
 A: Plain install puts nodemon in main `dependencies` (ships to production); `-D/--save-dev` puts it in `devDependencies` (development only) — the correct place for nodemon and Prettier (lines 179–185).
3. Q: What does `"type": "module"` do, and why set it?
 A: Tells Node every `.js` file is ESM, so `import` syntax works project-wide and consistently; without it you get the "import statement outside module" crash (lines 170–173; video 03).
4. Q: Why commit `.prettierrc` instead of just installing the VS Code Prettier extension?
 A: Extensions use each developer's local defaults (quotes, tab width, semicolons), producing massive merge conflicts. Committed config makes every clone format identically (lines 241–254).
5. Q: Why `.env.sample` instead of committing `.env`?
 A: `.env` holds secrets that must never be public (GitHub even warns). The sample file with names/empty values tells collaborators exactly what to create locally (lines 147–154).

## 11. Timestamp index
| Time | Topic | Link |
|---|---|---|
| 00:00 | Basics end; professional journey begins | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=0s |
| 00:59 | 100% production-grade code standard | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=59s |
| 01:57 | Fresh repo for this project (end-to-end) | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=117s |
| 03:39 | Designer screens: UI vs frontend vs backend roles | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=219s |
| 05:31 | User model preview (refresh tokens, JWT coming) | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=331s |
| 06:45 | "Must I copy this exact model?" — functionality matters | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=405s |
| 08:21 | Advanced from day one (files, third-party services) | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=501s |
| 09:49 | Setup starts: VS Code + fresh folder | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=589s |
| 10:45 | `npm init` walkthrough | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=645s |
| 12:05 | README + git init + first commit | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=725s |
| 13:15 | Branch rename master → main | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=795s |
| 14:34 | GitHub repo created, remote + upstream push | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=874s |
| 16:58 | `public/temp/` + `.gitkeep` empty-folder fix | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=1018s |
| 18:42 | `.gitignore` generator (Node template) | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=1122s |
| 20:43 | `.env` locally + `.env.sample` for learners | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=1243s |
| 22:28 | `src/` folder + index/constants files | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=1348s |
| 23:28 | `"type": "module"` for import syntax | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=1408s |
| 24:17 | Nodemon introduced (restart on save) | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=1457s |
| 26:10 | devDependencies vs dependencies (`npm i -D`) | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=1570s |
| 28:18 | Professional `src/` folders created (controllers/db/…) | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=1698s |
| 29:39 | Middlewares explained (checks between request and fulfilment) | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=1779s |
| 30:43 | Utils folder (mail/upload/token helpers) | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=1843s |
| 33:03 | Prettier for teams (merge-conflict motivation) | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=1983s |
| 34:43 | Prettier installed as devDependency | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=2083s |
| 36:01 | `.prettierrc` options written (quotes/tab/semi/trailing comma) | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=2161s |
| 37:30 | `.prettierignore` (never touch `.env*`) | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=2250s |
| 38:49 | Setup time paid once; ~7–8 dependencies total later | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=2329s |
| 40:00 | Next: error handling/API response before models | https://www.youtube.com/watch?v=9B4CvtzXRpc&t=2400s |

## 12. DIFF / UNCLEAR / UNVERIFIED
- DIFF: Spoken dev script is the simple `nodemon src/index.js` form; repo `package.json` line 8 is `"dev": "nodemon -r dotenv/config --experimental-json-modules src/index.js"` (dotenv preload added in video 08). Spoken `main` promise was root `index.js`; repo keeps `"main": "index.js"` (line 6) while the real boot file is `src/index.js` — harmless leftover from `npm init`, boot actually goes through the dev script. `.gitignore`/`.env.sample` in repo are generator outputs (names only in this guide); specific generator site he uses is not named audibly.
- UNCLEAR: Exact Node version he runs (spoken 19-ish, line 78) — version-independence is the claim used. Eraser shoutout/access details (lines 43–44) are sponsorship anecdotes, not technical claims. "youtube1/youtube2/youtube3" spoken names during init answers are garbled placeholders from screen text.
- UNVERIFIED (code only spoken, not in repo): none — git/prettier commands are executed on screen; the only code artifacts are config snippets verified against repo files in §5.

## 13. Connects to
- Earlier notes this depends on: 01 (roadmap structure preview), 02 (`npm init`, start script, dotenv/port basics), 03 (ESM error → `"type": "module"` first seen there), 05–06 (models folder purpose).
- Later notes that use this: 08 (dotenv loading pattern he deferred here), 09 (utils: ApiError/ApiResponse/asyncHandler land in `src/utils/`), 10–11 (models + multer middleware folders), 13–14 (routes/controllers folders filled).
- Prompt file(s) made from this: `prompts/project-setup/project-setup-node-v1.md` (FULL only — no SHORT/NEUTRAL per ANALYSIS D4).
