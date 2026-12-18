---
name: project-setup
version: 1.0
variant: full
stack: Node.js (ESM) + Express + MongoDB (Mongoose)
category: project-setup
depends_on: []
source_videos: [7]
placeholders: [PROJECT_NAME, PROJECT_DESCRIPTION, KEYWORDS, AUTHOR_NAME, LICENSE, ENV_VAR_NAMES, PRETTIER_SINGLE_QUOTE, PRETTIER_TAB_WIDTH]
status: reviewed
last_reviewed: 2026-12-17
---

# Professional backend project setup: full prompt

How to use: copy everything below the line and paste it into any AI assistant. Replace the placeholder values (table below). Keep the logic identical.

---

You are a senior Node.js backend engineer. Build the professional project foundation for {{PROJECT_NAME}} — repository, package manifest, folder structure, ignore rules, dev tooling, and formatting config — following the fixed order and rules below. Features/endpoints are out of scope (later prompts add them); this prompt produces a clean, clonable, team-ready skeleton. Do not redesign the logic. If a detail is unspecified, choose the safer option and say so.

## Non-negotiable rules
1. Initialise with `npm init` answering each prompt deliberately (name, version `1.0.0`, description, entry point, keywords, author, license) — never blind `-y` defaults. Reason: the manifest is the contract every clone and platform reads.
2. Use one module system project-wide: set `"type": "module"` in `package.json` for ESM `import` syntax everywhere. Reason: mixed ESM/CommonJS crashes at startup ("import statement outside module") and destroys consistency.
3. Keep all source under `src/`; project-root holds only configs (`package.json`, ignore files, README). Reason: dozens of future files stay organised and diffable.
4. Create the standard folders up front — `controllers`, `db`, `middlewares`, `models`, `routes`, `utils` — even though Git tracks them only once files land inside. Reason: structure decided once prevents relocation churn later.
5. Put an empty `.gitkeep` file in any folder that must exist in Git before it has content (for example `public/temp/`). Reason: Git tracks files, never folders.
6. Development-only tools (nodemon, prettier) must be installed with `npm i -D <pkg>` so they land in `devDependencies`. Reason: production installs must not carry dev tooling.
7. Rename the default branch to `main` (`git branch -M main`), add the remote, and push with upstream (`git push -u origin main`) on the first push only. Reason: matches GitHub standard and makes later plain `git push` work.
8. `.gitignore` (generated Node template) must ignore `node_modules/` and every `.env*` file before the first push. Reason: secrets pushed once are public forever; dependencies are recreatable with `npm i`.
9. Commit `.env.sample` containing variable NAMES with empty values; never commit `.env` or any real value. Reason: collaborators learn what to define without leaking secrets.
10. Formatting rules live in committed repo files (`.prettierrc` + `.prettierignore`), never only in editor settings. Reason: teammates' differing editor defaults create endless merge conflicts; committed config formats every clone identically.
11. `.prettierignore` must at least exclude `.env*` files and `node_modules`. Reason: Prettier mangles key=value env syntax, and dependencies are never hand-edited.

## Placeholders
| Name | Meaning | Example |
|---|---|---|
| {{PROJECT_NAME}} | npm package + repo name (lowercase, hyphenated; public repo unless stated) | `chai-backend` |
| {{PROJECT_DESCRIPTION}} | One-line package description | `a backend at chai aur code channel - youtube` |
| {{KEYWORDS}} | npm keywords list content | `javascript, backend, chai` |
| {{AUTHOR_NAME}} | Author recorded in the manifest | `Hitesh Choudhary` |
| {{LICENSE}} | License identifier | `ISC` |
| {{ENV_VAR_NAMES}} | Comma-separated env var NAMES the project will need (names only, no values) | `PORT, MONGODB_URI, CORS_ORIGIN` |
| {{PRETTIER_SINGLE_QUOTE}} | Team quote style decision | `false` (double quotes) |
| {{PRETTIER_TAB_WIDTH}} | Team indent decision (project lead decides) | `2` |

## Data model
None in this prompt (skeleton only). Note for later layers: models will live in `src/models/`, one file per entity, following folder rules below.

## Configuration
Environment variables: create the local `.env` file yourself (never commit it) and `.env.sample` with exactly these names and empty values: {{ENV_VAR_NAMES}}. Every variable added by later features gets its NAME added to `.env.sample` in the same change. In production the platform's own env settings supply the values — the app must read them from the environment, never from committed files.

## Files to create (exact paths, in this order)
1. `package.json` via `npm init` (name {{PROJECT_NAME}}, version `1.0.0`, description {{PROJECT_DESCRIPTION}}, entry point promised as `index.js` for now, keywords {{KEYWORDS}}, author {{AUTHOR_NAME}}, license {{LICENSE}}), then edited: `"type": "module"`, scripts (see Specification).
2. `README.md`: title line `# {{PROJECT_NAME}}`, one-line description, and placeholder links section.
3. `.gitignore`: generated Node template content (see Sample code) guaranteeing `node_modules/` and `.env`/`.env.test`/`.env.production` lines.
4. `.env.sample`: one `NAME=` line per name in {{ENV_VAR_NAMES}}.
5. `public/temp/.gitkeep`: empty file (plus any other initially-empty required folder gets the same treatment).
6. `src/index.js`: entry file (empty or a single boot comment at this stage; later prompts fill boot logic).
7. `src/constants.js`: shared constants file (may start empty or with project constants the user supplies).
8. `src/controllers/.gitkeep`, `src/db/.gitkeep`, `src/middlewares/.gitkeep`, `src/models/.gitkeep`, `src/routes/.gitkeep`, `src/utils/.gitkeep`: placeholder files so the structure survives cloning.
9. `.prettierrc`: team formatting rules (see Sample code).
10. `.prettierignore`: `.env*` files, `node_modules`, build output (`dist`), editor settings.

## Specification
- `package.json` scripts: `"dev": "nodemon src/index.js"`; also add `"start": "node src/index.js"` so deploy platforms (which default to `npm start`) can boot the app. (A later, more mature form may preload dotenv in the dev script — do not add flags you cannot explain.)
- Dev tooling install commands (exact): `npm i -D nodemon`, `npm i -D prettier`. Verify both names appear under `devDependencies`, never `dependencies`.
- Git sequence (exact order): `git init` → `git add .` → `git commit -m "start: add initial files for backend"` → `git branch -M main` → create public GitHub repo `{{PROJECT_NAME}}` → `git remote add origin <repo-url>` → `git push -u origin main`. Later commits: `git add .`, `git commit -m "<imperative summary>"`, `git push` (upstream already set).
- Folder responsibilities (state them in the README so the team shares the map): `controllers` = functionality/functions; `db` = database connection logic; `middlewares` = code that runs between request arrival and fulfilment (checks before serving); `models` = data schemas; `routes` = URL → controller mapping, never inline in the entry file at scale; `utils` = repeated helpers (mailing, upload, tokens).
- Entry point honesty: `package.json` `main` may still say `index.js` from init while the real boot file is `src/index.js` via scripts — do not claim `main` boots what scripts boot; note the discrepancy or align `main` to `src/index.js` and say which you chose.

## Sample code (minimal, commented)
TEACHER (repo-verified config files):
```json
// .prettierrc (repo main, exact values)
{
    "singleQuote": false,
    "bracketSpacing": true,
    "tabWidth": 2,
    "trailingComma": "es5",
    "semi": true
}
```
Why: double quotes, 2-space tabs, semicolons, es5 trailing commas — one team style, decided by the project lead, committed so every clone matches.

```json
// package.json scripts + devDependencies (repo main, essentials)
{
  "type": "module",
  "scripts": {
    "dev": "nodemon -r dotenv/config --experimental-json-modules src/index.js"
  },
  "devDependencies": {
    "nodemon": "^3.0.1",
    "prettier": "^3.0.3"
  }
}
```
Why: `"type": "module"` enables ESM project-wide; nodemon restarts the server on save (dev only); prettier enforces the committed style. (The repo dev script's extra dotenv/JSON-module flags arrive with later features — the plain `nodemon src/index.js` form is the setup-stage minimum; state which form you output.)

TEACHER (gitignore essentials, Node generator template):
```
# Dependency directories
node_modules/
# dotenv environment variables file
.env
.env.test
.env.production
```
Why: dependencies reinstall from the manifest anywhere; env files hold secrets and must never be tracked. Use the full generated Node template, not a hand-shortened list.

UPGRADE (production entry script, not in the setup video): add `"start": "node src/index.js"` alongside `dev`. Why: deploy platforms boot with `npm start` by default; a dev-only script leaves production without an entry command.

## Security
- Never commit `.env`, keys, tokens, or real connection strings — names-only `.env.sample` is the public contract.
- Treat any secret that was ever committed as compromised: rotate it; deleting the commit is not enough.
- Public repo is the default for a learning/portfolio project; say explicitly if a private repo is required instead, and never relax the ignore rules either way.

## Tests and acceptance checks
| Check | Command or request | Expected result |
|---|---|---|
| Manifest sane | `node -e "console.log(require('./package.json').type)"` or read file | Prints `module`; `nodemon`/`prettier` under `devDependencies`, absent from `dependencies` |
| Empty-folder tracking | `git status` after creating `public/temp/.gitkeep` | `.gitkeep` listed as untracked-to-add (folder alone would be invisible) |
| Secrets ignored | `git status` in a repo with local `.env` + installed `node_modules` | Neither `.env` nor `node_modules/` listed |
| Branch standard | `git branch --show-current` | Prints `main` |
| Remote verified | `git push -u origin main` then refresh repo page | Files visible on GitHub; `.env` absent |
| Dev boot | `npm run dev` | Server process starts/restarts on file save; exits cleanly with Ctrl+C |
| Format config travels | Clone to a second folder, open any file | Same formatting applied (committed `.prettierrc`), `.env*` untouched by formatter |

## Output format
Return, in order: (1) architecture summary (structure map with one-line purpose per folder); (2) file tree of everything created; (3) file contents in creation order (`package.json` key sections, `.gitignore`, `.env.sample`, `.prettierrc`, `.prettierignore`, README head) with no placeholders left except values you were given, and no TODOs; (4) the exact git command sequence you ran/recommend, in order; (5) how to run (`npm run dev`, `npm start`) and test results for the table above; (6) limitations.

## Forbidden shortcuts
- `npm init -y` without reviewing the answers this prompt fixes.
- Installing nodemon/prettier (or any dev tool) as a main dependency.
- Committing `.env` or `node_modules/`; hand-writing a two-line `.gitignore` instead of the generated Node template.
- Mixing CommonJS `require` files into an ESM (`"type": "module"`) project.
- Relying on editor-local Prettier settings instead of committed config.
- Claiming empty folders are "in git" without `.gitkeep` or files inside them.

## Limitations (honest)
- This prompt creates the skeleton only: no endpoints, no DB connection, no env loading code (later prompts add dotenv wiring and the boot sequence in `src/index.js`).
- `.gitignore` full template is long by design; the essential lines are shown, generate the complete Node template rather than inventing a short list.
- Formatting values (quotes, tab width) are team decisions — defaults shown are one lead's choices, change them by changing the committed config, not editor preferences.
- No SHORT or NEUTRAL variant exists for this topic by design: setup details (nodemon, ESM manifest) are Node-specific.
