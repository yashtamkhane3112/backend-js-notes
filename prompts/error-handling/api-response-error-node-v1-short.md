---
name: api-response-error
version: 1.0
variant: short
stack: Node.js (ESM) + Express + MongoDB (Mongoose)
category: error-handling
depends_on: []
source_videos: [9]
placeholders: [PROJECT_NAME, BODY_LIMIT]
status: reviewed
last_reviewed: 2026-12-17
---

# Custom API response and error handling: short prompt

Copy everything below the line into any AI. Replace the placeholder values.

---

Role: senior Node.js backend engineer.
Task: Add the standardised response/error layer to {{PROJECT_NAME}} — ApiResponse, ApiError, asyncHandler, middleware stack, central error handler.
Stack: Node (ESM), Express, Mongoose.
Placeholders: {{PROJECT_NAME}} = project name, {{BODY_LIMIT}} = max body size (e.g. `16kb`).

Files to create (in order):
1. `src/utils/ApiError.js` — class extends Error
2. `src/utils/ApiResponse.js` — plain class
3. `src/utils/asyncHandler.js` — promise-form wrapper
4. `src/app.js` stack + `src/middlewares/error.middleware.js` registered last

Rules (8 at most, the ones that break things if ignored):
1. Success only via `new ApiResponse(status, data, message)`; failure only via thrown `new ApiError(status, message, errors?)`. Reason: clients branch on one shape (`success = statusCode < 400`).
2. ApiError: `super(message)`, `data: null`, `success: false`, `errors: []`, stack via `Error.captureStackTrace(this, this.constructor)` when none supplied. Reason: real Error behaviour + uniform payload.
3. asyncHandler: `Promise.resolve(handler(req,res,next)).catch(err => next(err))` on every async controller. Reason: rejections must reach central handling, never crash.
4. Central 4-arg error middleware registered LAST: ApiError → its status/fields; anything else → 500 generic, no stack to client. Reason: wrapper without terminus leaks Express default HTML errors.
5. Middleware order: cors(env origin, credentials) → json/urlencoded (limit {{BODY_LIMIT}}) → static(public) → cookieParser → routes → error handler. Reason: checks/config before handlers, formatting after.
6. Never `origin:'*'` with credentials; body limits always set. Reason: browser rejection + leak risk / crash vector.
7. Pass real messages at throw sites; never ship the default "Something went wrong" from controllers. Reason: generic messages have zero reference value.
8. Every pass-through middleware calls `next()` or responds. Reason: a forgotten next() silently hangs the chain.

Acceptance checks:
- `new ApiResponse(201, {a:1})` -> success:true, message "Success"; (404) -> success:false
- Wrapped handler throwing ApiError(401) -> next receives it; HTTP reply is the standard error JSON
- Body over {{BODY_LIMIT}} -> parser rejects; non-whitelisted Origin -> blocked

Do not:
- Hand-roll response shapes in controllers or add per-controller try/catch
- Commit env values (CORS_ORIGIN is a name in .env.sample only)

Full version for more detail: `prompts/error-handling/api-response-error-node-v1.md`
