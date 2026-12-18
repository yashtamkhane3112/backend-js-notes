---
name: api-response-error
version: 1.0
variant: neutral
stack: any (target set by {{TARGET_STACK}})
category: error-handling
depends_on: []
source_videos: [9]
placeholders: [TARGET_STACK]
status: reviewed
last_reviewed: 2026-12-17
---

# Custom API response and error handling: stack-neutral prompt

Copy everything below the line into any AI. Set {{TARGET_STACK}} (for example "Python + FastAPI + PostgreSQL" or "Java + Spring Boot + MySQL").

---

You are a senior backend engineer working in {{TARGET_STACK}}. Implement the pattern below using that stack's normal tools and conventions. The behaviour and rules are fixed; the syntax is yours to choose.

## Pattern in one paragraph
Every API reply — success or failure — has exactly one standard shape, produced by shared code rather than per-endpoint improvisation. Successful operations return a status code, the payload, a human message, and a success flag derived from the status range. Failures are expressed as typed errors carrying a status code, a specific message, optional detail items, and an always-false success flag. Request handling runs through an ordered middleware pipeline (origin policy, bounded body parsing, static files, cookie parsing, then routes, then one central error formatter). Asynchronous handlers are wrapped so any rejection is forwarded to that central formatter instead of crashing the process or being formatted ad hoc.

## Components and their responsibilities
| Component | Responsibility | Typical home in {{TARGET_STACK}} |
|---|---|---|
| Success envelope | The one success payload shape (status, data, message, derived success flag) | Shared response type/helper in the API layer |
| Error envelope | The one failure payload shape (status, no data, message, detail list, false flag) | Shared exception/error type in the API layer |
| Async wrapper | Run a handler and forward any failure to central handling | Decorator/filter/helper applied per handler |
| Middleware pipeline | Ordered pre-route checks and parsing (origin, body size, cookies, static) | Framework middleware/filter chain configuration |
| Central error formatter | Convert any propagated error into the standard failure reply, last in the chain | Framework exception-handler registration |

## Data contract
Success: status code, payload data, message, success flag computed as status < 400. Failure: status code, null data, specific message, list of detail items (possibly empty), success flag false. Status ranges carry meaning: below 400 success, 400–499 client faults, 500+ server faults. Secrets and internal details never appear in either envelope.

## Flow (numbered, in order)
1. Request arrives and passes the configured pipeline in order: origin policy, bounded body parsing, static handling, cookie parsing.
2. The matched handler runs — asynchronous handlers always through the shared wrapper.
3. On success the handler replies through the success envelope with an HTTP status equal to the envelope's status.
4. On expected failure the handler raises the typed error with a specific status and message.
5. The wrapper forwards any raised/rejected error to the central formatter (the `next` step of the pipeline).
6. The formatter replies once, in the failure envelope: typed errors keep their status and details; unknown errors become a generic 500 with no internal details exposed.
7. Each pass-through layer either forwards control to the next layer or ends the request with a reply — never silently halts.

## Rules (each with its reason)
1. One success shape and one failure shape, produced only by the shared envelopes. Reason: clients and monitors branch mechanically on the flag and ranges.
2. The success flag is derived from the status range, never hand-set per endpoint. Reason: hand-set flags can contradict the HTTP status.
3. Failures carry no payload data and an always-false flag, with details in a list. Reason: uniform shape prevents clients mistaking error bodies for data.
4. Expected failures are raised with specific messages and codes at the throw site. Reason: generic fallback messages carry no reference value for clients or debuggers.
5. Every asynchronous handler runs through the shared wrapper that forwards failures centrally. Reason: one terminus formats all failures consistently instead of per-endpoint improvisation.
6. Exactly one central formatter, registered last. Reason: formatting must see every error the pipeline can produce, after all routes.
7. Body parsing is always size-bounded. Reason: unbounded bodies are a denial-of-service vector.
8. Origin policy is explicit configuration (exact frontend origin), credentialed only with an exact origin. Reason: wildcards with credentials are rejected by browsers and unsafe.
9. Internal detail (stacks, driver errors) stays in server logs, never in replies. Reason: replies are a public contract and an information-leak surface.

## How this was done in the original stack (for reference only)
Node, Express, Mongoose: `src/utils/ApiResponse.js` is a plain class computing `success = statusCode < 400`; `src/utils/ApiError.js` is a class extending the built-in `Error` (calling `super(message)`, setting `data: null`, `success: false`, `errors: []`, capturing stack via `Error.captureStackTrace(this, this.constructor)`); `src/utils/asyncHandler.js` wraps handlers as `Promise.resolve(handler(req, res, next)).catch(err => next(err))`; `src/app.js` registers cors (env origin + credentials), `express.json`/`urlencoded` with a 16kb limit, `express.static("public")`, and `cookieParser()` in that order before routers. Map each piece to the nearest idea in {{TARGET_STACK}} and say where there is no equal — for example where the framework's exception handling replaces the wrapper/next mechanics, or where envelope types are idiomatic response models instead of classes.

## Acceptance checks (behaviour, not syntax)
| Request or action | Expected result |
|---|---|
| Successful endpoint reply | HTTP status equals envelope status; success flag true; payload and message present |
| Endpoint raises the typed error (e.g. 400 validation) | Standard failure envelope with that status, specific message, empty/null data, false flag |
| Handler throws unexpectedly | Generic 500 failure envelope; no internal details or stack in the reply; process stays up |
| Oversized request body | Rejected by the parsing layer instead of being accepted whole |
| Request from a non-configured origin | Blocked by origin policy; configured origin (with credentials) succeeds |
| Middleware layer that neither forwards nor replies | Identified as a hang/bug in review (chain must always move or answer) |

## Forbidden shortcuts
- Per-endpoint hand-built reply shapes.
- Per-handler error formatting instead of the shared wrapper.
- Wildcard origin combined with credentialed requests; unbounded body parsing.
- Leaking stacks/internal errors in replies.
- Omitting the central formatter (forwarded errors must have a terminus).
- Shipping generic fallback messages from real throw sites.

## Limitations (honest)
- Uniform shapes do not choose the codes: which condition deserves which status remains a documented project decision.
- Detail lists suit validation-style failures; deeply structured error payloads may need a project-specific extension of the same envelope.
- This pattern governs reply formatting and propagation only; authentication/authorization checks are later pipeline layers using the same forwarding mechanics.
