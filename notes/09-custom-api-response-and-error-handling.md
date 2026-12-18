# 09: Custom api response and error handling

- Source: https://www.youtube.com/watch?v=S5EpsMjel-M
- Transcript used: Hindi, original-language track (YouTube transcript panel, Hindi; yt-dlp code `hi-orig`)
- Repo files: `src/utils/ApiError.js`, `src/utils/ApiResponse.js`, `src/utils/asyncHandler.js`, `src/app.js`, `src/index.js`
- Group: none
- Status: reviewed (R1 2026-12-17)

## 0. Revise card (read this first, 10 lines at most)
- Goal of this video in one line: Standardise every API reply — success via `ApiResponse`, failure via `ApiError`, and async safety via `asyncHandler`.
- Use this when: building the app skeleton (middleware stack) before any controller, so all later endpoints reply identically.
- 5 key points:
 1. `app.use` = middleware/config layer (cors, json/urlencoded limits, static, cookieParser) — registered before routes, order matters.
 2. Middleware = check boxes between request and response; `next` is the flag that passes control onward; signature is `(err, req, res, next)`.
 3. `asyncHandler` wraps every async controller so rejections forward to `next(err)` instead of crashing.
 4. `ApiError extends Error`: statusCode, `data: null`, message, `success: false`, `errors[]`, stack via `captureStackTrace`.
 5. `ApiResponse` class: statusCode, data, message, `success = statusCode < 400` — your project standard, sent through this class only.
- The one thing people get wrong: Ad-hoc `res.status(...).json({whatever})` per controller — unstandardised shapes break every frontend consumer.

## 1. What the teacher taught (5 to 10 lines)
Still in setup zone, he professionalises the codebase skeleton: builds the real Express app in `src/app.js` (import express, `const app = express`, export app), wires `connectDB.then(=> app.listen(process.env.PORT || 8000))` in index, then installs and configures cors (`origin: process.env.CORS_ORIGIN, credentials: true` — never casual `*`), `express.json({limit: "16kb"})` (unlimited JSON is a security/crash risk), `express.urlencoded({extended: true, limit: "16kb"})` (URL-encoded form data, nested objects with extended), `express.static("public")`, and `cookieParser` — distinguishing `app.use` (middleware/config) from `app.get/post` methods. He explains middleware with a diagram: checks (logged-in? admin?) inserted between request and response, executed in written sequence, with four elements `(err, req, res, next)` where `next` is just a flag meaning "my work is done, move on" and must be called by every layer. Then utilities: because every DB-touching controller needs the same async+try/catch wrapper, he builds `asyncHandler` as a higher-order function — teaching both the try/catch form (commented in repo) and the chosen promise form `Promise.resolve(handler(req,res,next)).catch(next)`. Finally he standardises payloads: `ApiError extends Error` (super(message), statusCode, `data = null`, `success = false`, `errors[]`, stack via `Error.captureStackTrace(this, this.constructor)`) after studying Node's Error class, and a plain `ApiResponse` class (`success = statusCode < 400`, with the 1xx/4xx/5xx status-code overview and his own <400 standard). He defers the actual error-handling middleware to the next video and is explicit that utils can't be meaningfully tested until controllers use them.

## 2. Concepts in simple words
| Term (Hindi term if used) | Simple meaning | Small example | Why it matters |
|---|---|---|---|
| Middleware | Code that runs between request arrival and response | CORS check, login check boxes in his diagram | Cross-cutting behaviour in one ordered place |
| `app.use` | Registers middleware/config on the app | `app.use(cors(...))`, `app.use(express.json(...))` | Config layer; `app.get/post` are methods, not this |
| `next` | Flag meaning "this layer is done, move on" | Each check calls next to reach the handler | Forgetting it stops the chain forever |
| Four elements | Error, request, response, next — in middleware signatures | `(err, req, res, next)` | Explains error-middleware shape (next video) |
| Higher-order function | Function that takes/returns functions | `asyncHandler(fn)` returns a new handler | One wrapper reused by every controller |
| asyncHandler | Wrapper: run handler, forward any rejection to `next(err)` | `Promise.resolve(h(req,res,next)).catch(next)` | No per-controller try/catch boilerplate |
| ApiError | Standard error payload class extending `Error` | `new ApiError(400, "All fields are required")` | Every failure looks identical to clients |
| ApiResponse | Standard success payload class | `new ApiResponse(200, data, "Done")` | Every success looks identical; `success` computed |
| Status ranges | 1xx informational, 4xx client errors, 5xx server errors | 400/401 for bad input; 500 server failure | Choosing codes is a project standard (memo) |
| Body limit | Max accepted payload size | `limit: "16kb"` on json/urlencoded | Unlimited bodies are a crash/DoS vector |
| URL-encoded | Form data where spaces become `+`/`%20` | `express.urlencoded({extended: true})` | Express must decode form submissions |
| Static serving | Serve files from a public folder as-is | `express.static("public")` for PDFs/images/favicon | Public assets need no route code |

## 3. Where and why (what goes where)
- **`src/app.js` (created/populated in this video):** the Express app + all `app.use` middleware/config stack, router mounts added later (video 13). Why app separate from index: index = boot (env, DB, listen), app = request-processing configuration — repo final shape matches exactly (`src/app.js` lines 1–15 config, 30–38 mounts).
- **CORS first (`app.use(cors({origin: process.env.CORS_ORIGIN, credentials: true}))`, app.js lines 7–10):** origin policy decided before anything else. Why env origin: deployed frontend URL ≠ localhost (video 03 lesson applied).
- **Body parsers next (lines 12–13):** `express.json` and `express.urlencoded`, both `limit: "16kb"`. Why limits: security best practice (line 106); why urlencoded exists: form/URL data arrives encoded (spaces as `+`/`%20`, lines 121–123), `extended: true` additionally permits nested objects (lines 126–128).
- **`express.static("public")` (line 14):** serves the `public/` folder (temp upload area from video 07). Why: public assets (PDFs, images, favicon) accessible without routes.
- **`cookieParser` (line 15):** enables reading/setting browser cookies server-side (secure cookies only server can read/remove — lines 137–140). Why middleware: parsing must happen before handlers read `req.cookies`.
- **`src/utils/asyncHandler.js`:** the wrapper utility. Why utils: identical wrapper needed by every controller (lines 183–187); services folder would also be acceptable (his words).
- **`src/utils/ApiError.js` / `ApiResponse.js`:** the two standard payload classes. Why utils: imported by every controller/middleware so shapes never drift.
- **Error-handling middleware (next video, NOT in this video):** checks `err instanceof ApiError` format and responds — repo main currently has no such middleware registered in `src/app.js` (see DIFF).

## 4. Request flow (only if the video has a request path)
`Client -> Middleware stack -> (future route/controller) -> Response` — boot/config flow taught here (no endpoint exists yet):

| # | Step | File path | Lines (repo main) | What happens | Data in -> data out |
|---|---|---|---|---|---|
| 1 | Boot: DB connects, then listen | `src/index.js` | 11–16 | `connectDB.then(=> app.listen(process.env.PORT \|\| 8000))` | env -> listening server |
| 2 | Request enters app | `src/app.js` | 5–7 | `express` app created; request hits middleware stack in registration order | HTTP request -> first middleware |
| 3 | CORS check | `src/app.js` | 7–10 | Origin allowed per `CORS_ORIGIN` + credentials flag | Origin header -> allowed/blocked |
| 4 | Body parsing with limit | `src/app.js` | 12–13 | JSON / urlencoded bodies parsed, capped at 16kb | raw body -> `req.body` |
| 5 | Static + cookies | `src/app.js` | 14–15 | Static files served; cookies parsed into `req.cookies` | path/headers -> files / `req.cookies` |
| 6 | (Future) async controller wrapped | `src/utils/asyncHandler.js` | 1–5 | Handler runs; rejection forwarded via `next(err)` | req/res/next -> error flow |
| 7 | (Future) standard reply | `src/utils/ApiResponse.js` / `ApiError.js` | 1–10 / 1–24 | Success envelope or error envelope sent | data/error -> standard JSON |

## 5. Code walkthrough
Final repo utils (lines from repo main) — all three taught/derived in this video:

**File:** `src/utils/asyncHandler.js` (lines 1 to 8)
```js
const asyncHandler = (requestHandler) => {
    return (req, res, next) => {
        Promise.resolve(requestHandler(req, res, next)).catch((err) => next(err))
    }
}


export { asyncHandler }
```
- Line 1: higher-order function — accepts the controller (`requestHandler`) as a parameter.
- Line 3: returns a new `(req, res, next)` handler; `Promise.resolve(...)` invokes the controller and normalises sync/async results; `.catch((err) => next(err))` forwards *any* rejection to Express error handling. Why not try/catch in final: he teaches both, comments the try/catch variant in repo (lines 18–27, responding directly with `err.code || 500` JSON), and chooses the promise form so one central error middleware (next video) formats everything. Team reality: colleagues' merged style may dictate either — he explicitly teaches both for that reason (lines 240–242).
- What breaks if removed: every async controller needs its own try/catch boilerplate, and a forgotten catch crashes the process instead of reaching error middleware.

**File:** `src/utils/ApiError.js` (lines 1 to 24)
```js
class ApiError extends Error {
    constructor(
        statusCode,
        message= "Something went wrong",
        errors = [],
        stack = ""
    ){
        super(message)
        this.statusCode = statusCode
        this.data = null
        this.message = message
        this.success = false;
        this.errors = errors

        if (stack) {
            this.stack = stack
        } else{
            Error.captureStackTrace(this, this.constructor)
        }

    }
}

export {ApiError}
```
- `extends Error` + `super(message)` (line 8): inherits the built-in Error machinery he studied in Node docs (message, stack trace, cause/code properties — lines 254–256); overriding constructor is the point of the subclass.
- `this.data = null` (line 10): error payload carries no data — he sets it null and leaves its deeper meaning as a docs-reading homework (lines 275–277), so notes claim only "null by design here".
- `success = false` always (line 12): error responses still carry the flag; clients branch on it mechanically.
- `errors = []` (line 13): array for multiple validation errors (he catches his own `error`/`errors` slip live at line 282).
- Lines 15–19: use provided stack, else `Error.captureStackTrace(this, this.constructor)` — proper stack pointing at the throw site (50–100-line stack files exist on this alone, lines 285–288; production strips stacks later, deferred).
- Default message `"Something went wrong"` (line 4): he himself criticises it as useless in production and says professionals avoid it — pass real messages at throw sites (lines 267–270).
- What breaks if removed: `success:false`/statusCode contract vanishes; every controller invents error shapes again.

**File:** `src/utils/ApiResponse.js` (lines 1 to 10)
```js
class ApiResponse {
    constructor(statusCode, data, message = "Success"){
        this.statusCode = statusCode
        this.data = data
        this.message = message
        this.success = statusCode < 400
    }
}

export { ApiResponse }
```
- Plain class (no extends — Express provides no response class, lines 296–298): constructor demands statusCode + data, message defaults to `"Success"`.
- `success = statusCode < 400` (line 6): his project standard — 1xx informational and 2xx success count as success; 4xx client / 5xx server errors go through ApiError instead (lines 314–325). Explicitly *his* standard, not a hard rule: companies issue code memos, startups invent their own (lines 321–322).
- What breaks if removed: success/error shapes drift per endpoint; frontend must special-case every route.

App middleware stack (repo main, for §3 claims):

**File:** `src/app.js` (lines 7 to 15)
```js
app.use(cors({
    origin: process.env.CORS_ORIGIN,
    credentials: true
}))

app.use(express.json({limit: "16kb"}))
app.use(express.urlencoded({extended: true, limit: "16kb"}))
app.use(express.static("public"))
app.use(cookieParser())
```
- Order taught and preserved: CORS → parsers → static → cookies, all via `app.use`, all before router mounts (lines 30–38 in repo). Limits identical (16kb) across parsers — he notes it could be a shared constant (lines 128–129).

## 6. Setup steps (numbered, each with a check)
1. Create/populate `src/app.js`: `import express from "express"`, `const app = express`, export `{ app }`.
 Check: `src/index.js` imports it; app boots under nodemon without errors.
2. Wire boot in `src/index.js`: `connectDB.then(=> app.listen(process.env.PORT || 8000, cb))` with a listening log (template-injected port).
 Check: `npm run dev` -> DB connected log, then server-running log; terminal stays busy.
3. Install middleware packages: `npm i cookie-parser cors` (proper `npm i <pkg>` form).
 Check: both names appear in `package.json` dependencies.
4. Register in order: `app.use(cors({ origin: process.env.CORS_ORIGIN, credentials: true }))`; ensure `CORS_ORIGIN` exists in `.env` (name in `.env.sample`).
 Check: request from the configured origin succeeds; other origins blocked by browser.
5. Body limits: `app.use(express.json({ limit: "16kb" }))` and `app.use(express.urlencoded({ extended: true, limit: "16kb" }))`.
 Check: oversized JSON body (>16kb) is rejected by Express body parser (413-class error from parser — behaviour beyond video scope, verify by test request).
6. `app.use(express.static("public"))` and `app.use(cookieParser)`.
 Check: a file placed in `public/` is served at `/<filename>`; request with a cookie parses `req.cookies` (until a route reads it, config-only check via startup).
7. `src/utils/asyncHandler.js`: write promise-form wrapper (§5); keep try/catch form commented for reference learning.
 Check: `node --check src/utils/asyncHandler.js` passes (syntax); wrapper unit-probe: wrap a throwing handler, confirm rejection arrives via catch/next in a scratch script.
8. `src/utils/ApiError.js`: class extending Error per §5 (`super(message)`, fields, stack capture); export it.
 Check: `new ApiError(400, "x")` probe -> `{statusCode:400, data:null, success:false, errors:[]}` and a stack string exists.
9. `src/utils/ApiResponse.js`: plain class per §5 (`success = statusCode < 400`); export it.
 Check: `new ApiResponse(200, {a:1})` probe -> `success:true`, default message `"Success"`; `new ApiResponse(404, null)` -> `success:false`.
10. Push utils + app changes to GitHub.
 Check: `src/utils/` files visible in repo; (error-handling middleware deliberately not yet — next video).

## 7. Best practice
- TEACHER: Standardise shapes centrally (ApiError/ApiResponse classes, asyncHandler wrapper) so no controller hand-rolls status/flag/message; configure security-relevant middleware (CORS origin from env, 16kb body limits) in the app file before routes; learn both async wrapper styles because team codebases you join won't match your preference; study Node's Error class before subclassing it.
- UPGRADE: Register a central error-handling middleware in `app.js` (the next video's topic, marked UPGRADE here because repo main does not contain it — see DIFF):
  ```js
  // UPGRADE sample (concept): one place turns ApiError into the standard error reply
  app.use((err, req, res, next) => {
    const status = err instanceof ApiError ? err.statusCode : 500
    res.status(status).json({
      success: false,
      message: err.message || "Something went wrong",
      errors: err.errors || [],
    })
  })
  ```
 Why: `asyncHandler` forwards to `next(err)` — without a handler, Express's default HTML error page leaks stack traces and breaks the standardized contract.

## 8. Gotchas and common mistakes
- Hand-rolling `res.status.json({...})` shapes per controller — the exact ad-hoc mess (sometimes status, sometimes flag, sometimes message) he standardises away (lines 247–252).
- `origin: "*"` casually: acceptable only for fully public cookie-less APIs; with `credentials: true` it is both rejected and unsafe — always env-specify your frontend origin.
- Unlimited body parsing: no `limit` option = anyone can POST gigabytes and crash the server; the 16kb cap is a security practice, not decoration.
- Forgetting `extended: true` surprises: without it, urlencoded bodies parse flat-only; nested form objects arrive flattened/absent.
- Letting Prettier-style config or body-parser package habits from old tutorials override the built-in parsers: `express.json` supersedes the separate body-parser package in modern Express (lines 112–115).
- Calling the handler without `next` in custom wrappers, or a pass-through middleware that never calls `next` — chain halts silently.
- Throwing `ApiError` with the default `"Something went wrong"` message everywhere: useless in production (his own criticism, line 268).
- Expecting utils to be testable now: with no controllers/routes using them, there is nothing meaningful to test yet — testing arrives with the first real APIs (lines 337–341). Console-logging is not testing.
- Installing packages with stray `*`/wrong syntax instead of plain `npm i <pkg>` (his nitpick at lines 75–76).

## 9. Production checklist
- [ ] `src/app.js`: cors (env origin + credentials) → json(16kb) → urlencoded(extended, 16kb) → static(public) → cookieParser, all before routers
- [ ] `asyncHandler` wraps every async controller; rejections reach `next(err)`
- [ ] Every success reply uses `new ApiResponse(statusCode, data, message)` — no hand-rolled shapes
- [ ] Every thrown failure uses `new ApiError(statusCode, realMessage, errors?)` — never bare `Error`/strings
- [ ] Status codes follow the project standard (<400 success via ApiResponse; 4xx client / 5xx server via ApiError)
- [ ] Central error-handling middleware registered (see DIFF — absent in repo main; added per prompt)
- [ ] `.env` contains `CORS_ORIGIN` (name also in `.env.sample`)

## 10. Revision questions (5, with answers)
1. Q: Why `app.use` for cors/json/static/cookieParser instead of `app.get`?
 A: `app.use` registers middleware/configuration that runs for every request in order; `app.get/post` are route methods for specific paths. Order of `app.use` calls is the execution sequence (lines 68–70, 83–84).
2. Q: What is `next` in middleware, and what happens if never called?
 A: A flag meaning "my work is done, move to the next layer". If a layer never calls it, the chain stops and no response is ever sent (unless it responds itself) (lines 171–176).
3. Q: How does the promise-form `asyncHandler` handle a thrown error, and why choose it over try/catch here?
 A: `Promise.resolve(handler(req,res,next)).catch(err => next(err))` forwards rejection to Express's error flow, so one central handler formats it. He teaches try/catch too (kept commented) because real team codebases use both (lines 227–246).
4. Q: Why does `ApiError` set `data = null` and `success = false` always?
 A: Standardised error shape: errors carry no payload data, and any automated client check reading the success flag mechanically gets false for every ApiError (lines 275–281).
5. Q: Why the 16kb limits on json/urlencoded parsers?
 A: Security/best practice: without a cap, clients can send unbounded bodies and crash/overload the server. The exact number is project-dependent (his 16kb) (lines 106–111).

## 11. Timestamp index
| Time | Topic | Link |
|---|---|---|
| 00:00 | Setup zone: custom error + API response classes goal | https://www.youtube.com/watch?v=S5EpsMjel-M&t=0s |
| 00:40 | Custom class topics foreshadowed (errors/responses/middleware) | https://www.youtube.com/watch?v=S5EpsMjel-M&t=40s |
| 01:42 | app.js still empty → build real Express app | https://www.youtube.com/watch?v=S5EpsMjel-M&t=102s |
| 02:47 | Export app; DB-then-listen wiring | https://www.youtube.com/watch?v=S5EpsMjel-M&t=167s |
| 04:19 | `process.env.PORT \|\| 8000` best practice | https://www.youtube.com/watch?v=S5EpsMjel-M&t=259s |
| 05:52 | Homework: `app.on("error")` listener | https://www.youtube.com/watch?v=S5EpsMjel-M&t=352s |
| 06:30 | Express docs focus: request + response objects | https://www.youtube.com/watch?v=S5EpsMjel-M&t=390s |
| 07:50 | Cookie-parser + cors install rationale | https://www.youtube.com/watch?v=S5EpsMjel-M&t=470s |
| 08:38 | `app.use` = middleware vs `app.get` methods | https://www.youtube.com/watch?v=S5EpsMjel-M&t=518s |
| 09:50 | Install cookie-parser + cors properly | https://www.youtube.com/watch?v=S5EpsMjel-M&t=590s |
| 10:47 | CORS options: origin from env, never casual `*` | https://www.youtube.com/watch?v=S5EpsMjel-M&t=647s |
| 12:05 | credentials: true + options exploration | https://www.youtube.com/watch?v=S5EpsMjel-M&t=725s |
| 13:38 | Body data sources + 16kb limit rationale | https://www.youtube.com/watch?v=S5EpsMjel-M&t=818s |
| 14:59 | Built-in body parsing (body-parser history) | https://www.youtube.com/watch?v=S5EpsMjel-M&t=899s |
| 16:12 | Urlencoded config (encoding, extended, nested objects) | https://www.youtube.com/watch?v=S5EpsMjel-M&t=972s |
| 18:26 | static("public") config | https://www.youtube.com/watch?v=S5EpsMjel-M&t=1106s |
| 20:09 | cookieParser config (secure cookies) | https://www.youtube.com/watch?v=S5EpsMjel-M&t=1209s |
| 21:20 | Middleware diagram: checks between request/response | https://www.youtube.com/watch?v=S5EpsMjel-M&t=1280s |
| 22:50 | Sequence + four elements (err, req, res, next) | https://www.youtube.com/watch?v=S5EpsMjel-M&t=1370s |
| 24:03 | `next` explained as a flag | https://www.youtube.com/watch?v=S5EpsMjel-M&t=1443s |
| 25:30 | Utility motive: stop repeating try/catch per controller | https://www.youtube.com/watch?v=S5EpsMjel-M&t=1530s |
| 26:33 | asyncHandler created (try/catch form first) | https://www.youtube.com/watch?v=S5EpsMjel-M&t=1593s |
| 28:04 | Higher-order function step-by-step | https://www.youtube.com/watch?v=S5EpsMjel-M&t=1684s |
| 29:13 | Catch-side JSON error shape (status/success/message) | https://www.youtube.com/watch?v=S5EpsMjel-M&t=1753s |
| 30:45 | Promise form chosen (`Promise.resolve.catch(next)`) | https://www.youtube.com/watch?v=S5EpsMjel-M&t=1845s |
| 33:35 | Standardisation motive (errors + responses) | https://www.youtube.com/watch?v=S5EpsMjel-M&t=2015s |
| 34:32 | Study Node Error class first | https://www.youtube.com/watch?v=S5EpsMjel-M&t=2072s |
| 35:28 | ApiError class: extends Error, constructor design | https://www.youtube.com/watch?v=S5EpsMjel-M&t=2128s |
| 36:58 | data=null / success=false / errors[] overrides | https://www.youtube.com/watch?v=S5EpsMjel-M&t=2218s |
| 38:44 | Stack capture (`captureStackTrace`) | https://www.youtube.com/watch?v=S5EpsMjel-M&t=2324s |
| 40:22 | ApiResponse class (no extends needed) | https://www.youtube.com/watch?v=S5EpsMjel-M&t=2422s |
| 41:33 | Status-code ranges + <400 success standard | https://www.youtube.com/watch?v=S5EpsMjel-M&t=2493s |
| 42:45 | success = statusCode < 400 written | https://www.youtube.com/watch?v=S5EpsMjel-M&t=2565s |
| 44:20 | Error middleware deferred to next video; push utils | https://www.youtube.com/watch?v=S5EpsMjel-M&t=2660s |
| 45:42 | Testing honesty (utils unused yet); close | https://www.youtube.com/watch?v=S5EpsMjel-M&t=2742s |

## 12. DIFF / UNCLEAR / UNVERIFIED
- DIFF: (1) Repo `src/app.js` contains **no central error-handling middleware** (verified: no `ApiError` import / 4-arg error handler in app.js) although the video ends promising to write one middleware next video and `asyncHandler` forwards to `next(err)` relying on it — in repo main, rejected async handlers fall through to Express's default error handling, breaking the standardised ApiError shape. Flagged for the error-handling prompt (Step 5 adds it as required specification, labelled from the video's stated intent). (2) Video teaches try/catch asyncHandler first; repo keeps it only as comment (lines 18–27) and ships the promise form (lines 1–5) — explained in §5. (3) Video demo app/index wiring is interim; repo `src/index.js` lines 11–16 match the taught connect-then-listen pattern.
- UNCLEAR: `req.params` vs query-param terminology at lines 52–54 (captions garble; standard Express distinction applies but exact spoken term uncertain). Homework item `this.data` semantics (lines 275–277) deferred by teacher — notes claim only null-by-design. Exact `npm i` nitpick wording (lines 75–76) garbled.
- UNVERIFIED (code only spoken, not in repo): none for the three utils (all in repo, §5). The promised error middleware is spoken intent only — no code shown in this video.

## 13. Connects to
- Earlier notes this depends on: 02 (`app.listen`/PORT), 03 (CORS origin/credentials), 07 (`src/utils` folder created), 08 (connect-then-listen boot).
- Later notes that use this: 10 (user model throws/uses these shapes via controllers), 13–14 (controllers wrapped in asyncHandler, replies via ApiResponse/ApiError), 16–17 (auth middleware depends on cookieParser + error flow).
- Prompt file(s) made from this: `prompts/error-handling/api-response-error-node-v1.md` (FULL), `prompts/error-handling/api-response-error-node-v1-short.md` (SHORT), `prompts/error-handling/api-response-error-neutral-v1.md` (NEUTRAL).
