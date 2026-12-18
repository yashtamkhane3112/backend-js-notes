---
name: api-response-error
version: 1.0
variant: full
stack: Node.js (ESM) + Express + MongoDB (Mongoose)
category: error-handling
depends_on: []
source_videos: [9]
placeholders: [PROJECT_NAME, BODY_LIMIT, DEFAULT_PORT_FALLBACK]
status: reviewed
last_reviewed: 2026-12-17
---

# Custom API response and error handling: full prompt

How to use: copy everything below the line and paste it into any AI assistant. Replace the placeholder values (table below). Keep the logic identical.

---

You are a senior Node.js backend engineer. Build the standardised response/error layer for {{PROJECT_NAME}} — Express middleware stack, `asyncHandler` wrapper, `ApiError` and `ApiResponse` classes, and the central error-handling middleware — following the fixed rules below. Do not redesign the logic. If a detail is unspecified, choose the safer option and say so.

## Non-negotiable rules
1. Every success reply is sent as `new ApiResponse(statusCode, data, message)`; every failure is thrown as `new ApiError(statusCode, message, errors?)` — never hand-rolled JSON shapes. Reason: one standard shape lets every client branch mechanically.
2. `ApiResponse.success` is computed as `statusCode < 400`. Reason: 1xx/2xx-style codes are success in this project standard; 4xx/5xx go through ApiError instead.
3. `ApiError` extends the built-in `Error`, calls `super(message)`, and always sets `data: null`, `success: false`, `errors: []` (default), `message`, `statusCode`. Reason: inherited Error machinery (stack/message) plus a uniform payload contract.
4. Pass a stack only when you have one; otherwise capture it with `Error.captureStackTrace(this, this.constructor)`. Reason: traces must point at the throw site in your code, not the framework internals.
5. Never rely on the default `"Something went wrong"` message in real throw sites — pass a specific message. Reason: a generic message gives clients and debuggers zero reference value.
6. Wrap every async controller/handler with `asyncHandler` (promise form): `Promise.resolve(handler(req, res, next)).catch(err => next(err))`. Reason: rejections must reach central error handling instead of crashing the process; no per-controller try/catch boilerplate.
7. Register a central error-handling middleware (4-argument `(err, req, res, next)`) LAST in `src/app.js` (after routes), formatting ApiErrors by their statusCode and unknown errors as 500. Reason: `asyncHandler` forwards to `next(err)`; without this handler Express emits non-standard HTML errors with stack leaks.
8. Middleware order in `src/app.js`: CORS (env origin, credentials) → JSON parser (limit) → urlencoded parser (extended, same limit) → static `public` → cookie parser → routes → error middleware. Reason: config/checks must run before handlers, error formatting after them.
9. Body parsers always carry a size limit ({{BODY_LIMIT}}). Reason: unlimited bodies are a crash/DoS vector.
10. A middleware that does its check must call `next()` to continue the chain (or send the response itself). Reason: forgetting `next()` halts every request silently at that layer.
11. Status codes follow the house standard: <400 success (2xx normal), 400–499 client errors (400 validation, 401 unauthenticated, 404 missing), 500+ server failures. Reason: clients and monitors branch on ranges; inventing per-endpoint codes breaks them.

## Placeholders
| Name | Meaning | Example |
|---|---|---|
| {{PROJECT_NAME}} | Project/app name | `chai-backend` |
| {{BODY_LIMIT}} | Max JSON/urlencoded body size accepted by the app | `16kb` |
| {{DEFAULT_PORT_FALLBACK}} | Local port fallback when env PORT is absent | `8000` |

## Data model
No persistence model. Payload contracts:
- Success (`ApiResponse`): `{ statusCode, data, message, success }` where `success = statusCode < 400`, `data` is the endpoint payload (may be `{}`), `message` defaults to `"Success"`.
- Error (`ApiError`): `{ statusCode, data: null, message, success: false, errors: [...] }` where `errors` collects validation/detail items (empty array when none).
- Auth secrets/passwords never appear in `data` on success replies (controllers select safe fields before wrapping).

## Configuration
Environment variable NAMES only:
- `CORS_ORIGIN` — the one frontend origin allowed (with credentials), required in production.
- `PORT` — listen port; local fallback `{{DEFAULT_PORT_FALLBACK}}` in code.
No other secrets are introduced by this layer. Missing `CORS_ORIGIN` in production must fail loudly at startup, not degrade to wildcard.

## Files to create (exact paths, in this order)
1. `src/utils/ApiError.js`: error class (Sample code).
2. `src/utils/ApiResponse.js`: response class (Sample code).
3. `src/utils/asyncHandler.js`: promise-form wrapper (Sample code).
4. `src/app.js` (create/modify): build the Express app with the middleware stack in rule-8 order; export `{ app }`.
5. `src/index.js` (modify wiring only): keep boot as env-load → DB connect → `app.listen(process.env.PORT || {{DEFAULT_PORT_FALLBACK}})`.
6. Error-handling middleware may live in `src/middlewares/error.middleware.js` (preferred) or at the end of `src/app.js` — state the choice; it must be registered last.

## Specification
- Wrapper contract: `asyncHandler(requestHandler)` returns `(req, res, next)`; it invokes the handler inside `Promise.resolve(...).catch(err => next(err))`. Sync throws inside the handler also land in the catch (Promise.resolve normalises). The try/catch variant is an accepted equivalent — ship ONE form project-wide (team consistency beats personal preference) and state it.
- Throwing contract: controllers throw `new ApiError(...)` for expected failures (validation, auth, not-found) and let unexpected errors propagate; they never format error JSON themselves.
- Sending contract: controllers reply `res.status(x).json(new ApiResponse(x, data, message))` — HTTP status always equals the envelope `statusCode` passed to the class.
- Central error middleware contract: if `err instanceof ApiError`, respond with its statusCode and its fields (`message`, `errors`, `success:false`, `data:null`); otherwise respond 500 with a generic message (no stack leakage to clients in production).
- Middleware semantics to preserve in any generated code: sequence = registration order; `next()` passes control onward; responding without `next()` ends the chain for that request.

## Sample code (minimal, commented)
TEACHER (repo final classes and wrapper):
```js
// src/utils/ApiError.js
class ApiError extends Error {
    constructor(statusCode, message = "Something went wrong", errors = [], stack = "") {
        super(message)
        this.statusCode = statusCode
        this.data = null
        this.message = message
        this.success = false
        this.errors = errors
        if (stack) { this.stack = stack }
        else { Error.captureStackTrace(this, this.constructor) }
    }
}
export { ApiError }
```
Why: subclassing keeps real Error behaviour (stack traces) while pinning the standard fields; `data: null` because failures carry no payload.

```js
// src/utils/ApiResponse.js
class ApiResponse {
    constructor(statusCode, data, message = "Success") {
        this.statusCode = statusCode
        this.data = data
        this.message = message
        this.success = statusCode < 400
    }
}
export { ApiResponse }
```
Why: success is derived, never hand-set — a 201 can never accidentally ship `success:false`.

```js
// src/utils/asyncHandler.js (promise form — the shipped form)
const asyncHandler = (requestHandler) => {
    return (req, res, next) => {
        Promise.resolve(requestHandler(req, res, next)).catch((err) => next(err))
    }
}
export { asyncHandler }
```
Why: one wrapper replaces identical try/catch blocks in every controller; rejections are forwarded, not swallowed or crashed.

UPGRADE (required glue the repo main lacks — central formatter middleware):
```js
// src/middlewares/error.middleware.js (register LAST in src/app.js)
import { ApiError } from "../utils/ApiError.js"

export const errorHandler = (err, req, res, next) => {
    if (err instanceof ApiError) {
        return res.status(err.statusCode).json({
            success: false, message: err.message, errors: err.errors, data: null,
        })
    }
    return res.status(500).json({
        success: false, message: "Internal Server Error", errors: [], data: null,
    })
}
```
Why: `asyncHandler`'s `next(err)` needs a terminus; without it the taught standardisation never reaches the client in a uniform shape.

## Security
- Body limits on every parser (rule 9); never accept unbounded payloads.
- CORS: explicit env origin + credentials; never `*` with credentials.
- Error replies to clients never include stack traces, SQL/driver internals, or secrets; log details server-side instead.
- `errors[]` contents are client-safe messages only (no internal paths/queries).

## Tests and acceptance checks
| Check | Command or request | Expected result |
|---|---|---|
| ApiResponse defaults | Scratch script: `new ApiResponse(201, {a:1})` | `success:true`, message `"Success"`, data preserved |
| ApiResponse failure range | Scratch script: `new ApiResponse(404, null)` | `success:false` (proves <400 rule is computed) |
| ApiError shape | Scratch script: `new ApiError(400, "All fields are required")` | `statusCode:400, data:null, success:false, errors:[]`, stack string present |
| Wrapper forwards throw | Wrap handler that throws ApiError(401) in a scratch express run or direct invocation with mock next | `next` receives that ApiError (no unhandled rejection/crash) |
| Central formatter | Request a route that throws ApiError(400, …) against the built app | HTTP 400 JSON `{success:false, message:"All fields are required", errors:[], data:null}` |
| Body limit | POST JSON body larger than {{BODY_LIMIT}} | Parser rejects (413-class) instead of accepting |
| CORS gate | Request with a non-configured Origin vs configured `CORS_ORIGIN` | Non-configured blocked by browser policy; configured passes with credentials |

## Output format
Return, in order: (1) architecture summary (middleware order + where formatting happens); (2) file tree; (3) code file by file (`src/utils/*`, `src/app.js` stack, error middleware, index wiring) with no TODOs; (4) how to run it (env names to set, dev command); (5) test results for the table above; (6) limitations.

## Forbidden shortcuts
- Hand-rolled `res.status().json({...})` error/success shapes in controllers.
- Per-controller try/catch instead of the shared wrapper (choose one wrapper form project-wide).
- `origin: '*'` combined with `credentials: true`.
- Unlimited-limit body parsers.
- Leaking stack traces/internal errors to clients in production replies.
- Forgetting the central error middleware (wrapper without terminus is broken).

## Limitations (honest)
- Shapes are standardised, but which status code each condition deserves remains an endpoint decision (document it in a project memo as teams scale).
- `data: null` on errors is the taught convention; richer error payloads (field-level errors) travel in `errors[]` by design.
- This layer formats failures; it does not decide authentication/authorization — those become later middlewares using the same `next` mechanics.
