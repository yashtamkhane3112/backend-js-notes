---
name: db-connection
version: 1.0
variant: full
stack: Node.js (ESM) + Express + MongoDB (Mongoose)
category: database
depends_on: []
source_videos: [8]
placeholders: [PROJECT_NAME, DB_NAME, MONGODB_URI_VAR, BACKEND_PORT]
status: reviewed
last_reviewed: 2026-12-17
---

# Database connection (MongoDB Atlas + Mongoose): full prompt

How to use: copy everything below the line and paste it into any AI assistant. Replace the placeholder values (table below). Keep the logic identical.

---

You are a senior Node.js backend engineer. Build the production-grade database connection layer for {{PROJECT_NAME}} — hosted MongoDB Atlas access from an Express (ESM) app via a dedicated connector module — following the fixed rules below. Do not redesign the logic. If a detail is unspecified, choose the safer option and say so.

## Non-negotiable rules
1. The database is remote ("always in another continent"): every connection attempt is `async`/`await` wrapped in `try/catch`. Reason: network calls are slow and fail in ways that must be handled explicitly.
2. On connection failure: log a clear failure message plus the original error, then `process.exit(1)`. Reason: an app without its database must die loudly, never serve half-broken behaviour.
3. On success: log the connected host taken from the returned connection instance (`connectionInstance.connection.host`). Reason: the host line proves which environment (dev/prod/test) you actually reached.
4. Build the URI as `` `${process.env.{{MONGODB_URI_VAR}}}/${DB_NAME}` `` — env base with no trailing slash, DB name appended from constants. Reason: a trailing slash in the env value or a hardcoded DB name breaks/misroutes the connection.
5. Load dotenv as early as possible in the entry file (`src/index.js`, before any module reads `process.env`). Reason: the DB module reads env vars when called; late loading makes them `undefined`.
6. The server must listen only after the DB connects: `connectDB().then(() => app.listen(...))`. Reason: accepting traffic before the DB is ready races requests into failure.
7. Put the DB name in `src/constants.js` as an exported constant (`DB_NAME`), not in `.env`. Reason: it is app-specific and non-sensitive; one place changes it forever. (Port/secrets stay env vars.)
8. Atlas access needs all three: whitelisted IP, DB user credentials, connection string. In production whitelist only the backend machine's IP — never permanent allow-from-anywhere (`0.0.0.0/0`); temporary allow-all is testing-only and must be removed. Reason: IP filtering is the first gate; an open gate invites credential attacks.
9. The Atlas connection string never contains the real password — replace its placeholder in `.env` only, and remove any trailing slash. Reason: secrets belong in env/platform settings, and the app appends the DB name itself.
10. Every relative ESM import carries the explicit `.js` extension (`./db/index.js`, `../constants.js`). Reason: Node ESM does not guess extensions; missing ones are startup errors.
11. After changing `.env`, restart the process manually. Reason: env files are read at boot; watchers do not reliably reload them.
12. Passwords with URL-special characters can break the URI — prefer generated alphanumeric passwords, and debug by re-reading the exact error before searching anything. Reason: most "mystery" connection failures are URI/credential typos costing minutes each.

## Placeholders
| Name | Meaning | Example |
|---|---|---|
| {{PROJECT_NAME}} | Project/app name | `chai-backend` |
| {{DB_NAME}} | Logical database name stored in `src/constants.js` | `videotube` |
| {{MONGODB_URI_VAR}} | Name of the env var holding the Atlas base URI (no trailing slash, password already substituted locally) | `MONGODB_URI` |
| {{BACKEND_PORT}} | Local fallback port constant | `8000` |

## Data model
None created by this prompt (connection layer only). The connector touches no collections; models are built by the data-modelling layer against this connection.

## Configuration
Environment variable NAMES only (never values):
- `{{MONGODB_URI_VAR}}` — Atlas connection string base (scheme, user, password placeholder replaced locally, host, options) with NO trailing slash. Required; missing = startup failure via the catch path.
- `PORT` — backend listen port; local fallback `{{BACKEND_PORT}}` in code.
`DB_NAME` is code (constants file), not an env var. `.env.sample` lists the names with empty values; `.env` (git-ignored) holds real values locally; production values are set in the platform's env settings.

## Files to create (exact paths, in this order)
1. `src/constants.js`: `export const DB_NAME = "{{DB_NAME}}";`
2. `src/db/index.js`: the connector module (see Sample code) — default-exports `connectDB`.
3. `src/index.js` (modify top/wiring): dotenv import + config first, then `connectDB()` call chained to `app.listen(process.env.PORT || {{BACKEND_PORT}}, ...)`.
4. `.env.sample`: `PORT=` and `{{MONGODB_URI_VAR}}=` lines (empty values).
Atlas console work (outside code, list as steps): create cluster → Database Access user with read/write any database → Network Access IP entry (machine IP in production) → copy connection string → replace password placeholder in local `.env` only.

## Specification
- `connectDB` contract: async, no arguments; resolves after logging host on success; on failure logs `MONGODB connection FAILED` + error and exits process code 1. No return value is used by callers beyond the `.then()` gate.
- URI assembly: exact template `` `${process.env.{{MONGODB_URI_VAR}}}/${DB_NAME}` ``.
- Boot order in `src/index.js`: imports → `dotenv.config({ path: './.env' })` → `connectDB().then(listen)`. Never listen before connect resolves.
- Dev preload alternative (choose ONE mechanism and state it): explicit `dotenv.config()` call, OR dev-script preload `-r dotenv/config --experimental-json-modules`. Do not silently stack both without noting redundancy.
- ESM imports in `src/db/index.js`: `import mongoose from "mongoose";` and `import { DB_NAME } from "../constants.js";` (extensions mandatory).

## Sample code (minimal, commented)
TEACHER (repo final connector, `src/db/index.js`):
```js
import mongoose from "mongoose";
import { DB_NAME } from "../constants.js";

const connectDB = async () => {
    try {
        const connectionInstance = await mongoose.connect(`${process.env.MONGODB_URI}/${DB_NAME}`)
        console.log(`\n MongoDB connected !! DB HOST: ${connectionInstance.connection.host}`);
    } catch (error) {
        console.log("MONGODB connection FAILED ", error);
        process.exit(1)
    }
}

export default connectDB
```
Why: catch-first discipline (defined failure behaviour), stored connection instance for host logging, exit(1) fail-fast, env+constant URI assembly — the whole production pattern in 15 lines.

TEACHER (entry wiring, `src/index.js`):
```js
import dotenv from "dotenv"
dotenv.config({
    path: './.env'
})
// ... later, after DB module import:
connectDB().then(() => {
    app.listen(process.env.PORT || 8000, () => { /* listening log */ })
})
```
Why: dotenv loads in the first-loaded file before any `process.env` read; listen is gated on successful connection.

UPGRADE (transient-failure resilience, not in video): bounded retries with short backoff inside the same catch structure before exiting. Why: a one-second network blip should not kill a healthy deployment, while persistent failure must still fail fast after the budget.

## Security
- Real passwords exist only in local `.env` / platform env settings — never in code, commits, screenshots, or prompts. Any credential ever shown/committed is burned: rotate it.
- Production IP whitelist = backend machine IPs only; remove any temporary allow-all entry after testing.
- Connection string in `.env.sample` is names-only; the Atlas password placeholder is replaced locally, never committed.
- Log the host, never the full URI (it embeds credentials).

## Tests and acceptance checks
| Check | Command or request | Expected result |
|---|---|---|
| Happy path boot | `npm run dev` with correct `.env` | Logs `MongoDB connected !! DB HOST: <cluster host>` then listening line |
| Wrong password drill | Corrupt password in `.env`, restart process manually | Logs `MONGODB connection FAILED` + error; process exits (code 1); no listening line |
| Missing extension drill | Remove `.js` from `./db/index.js` import, boot | Startup import error naming the specifier (proves ESM rule); restore extension → boots |
| Trailing slash drill | Add `/` at end of URI env value, restart | Connection fails/misroutes — remove slash → connects (proves rule 4) |
| Env sample hygiene | `git status` | `.env` untracked/ignored; `.env.sample` present with names only |

## Output format
Return, in order: (1) summary of Atlas-side steps performed/required (cluster, user+role, IP whitelist, string) with production-vs-testing IP guidance; (2) file tree; (3) code file by file (`src/constants.js`, `src/db/index.js`, `src/index.js` wiring, `.env.sample`) with no placeholders left unresolved and no TODOs; (4) how to run locally and in production env settings; (5) test results for the table above (including the failure drill); (6) limitations.

## Forbidden shortcuts
- One-line `mongoose.connect(hardcodedUri)` with no try/catch, no host log, no exit path.
- Hardcoded credentials, DB name sprinkled through code, or trailing-slash URIs.
- Permanent `0.0.0.0/0` IP whitelist in production.
- Loading dotenv after (or inside) modules that read `process.env`.
- Listening before the DB connection resolves.
- Extension-less relative ESM imports.
- Logging the full connection URI (contains the password).

## Limitations (honest)
- Atlas dashboard steps/pricing are time-sensitive UI facts; verify current console wording and plan names before acting.
- The taught connector exits on first failure; retry/backoff is an upgrade, shoehorned only inside the same structure.
- This layer proves connectivity only; pools, timeouts tuning, and replica behaviour are operational concerns beyond it.
- The experimental dotenv preload flag is Node-version-sensitive; the explicit config call is the portable method — state which you ship.
