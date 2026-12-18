# 12: HTTP crash course (methods, headers)

- Source: https://www.youtube.com/watch?v=qgZiUvV41TI
- Transcript used: Hindi, original-language track (YouTube transcript panel, Hindi; yt-dlp code `hi-orig`)
- Repo files: none (concept video)
- Group: none
- Status: reviewed (R1 2026-12-17)

## 0. Revise card (read this first, 10 lines at most)
- Goal of this video in one line: The HTTP mental model — client↔server, headers as metadata, methods as operations, status codes as ranges.
- Use this when: designing any endpoint (choosing method + status) or debugging what a client actually sent.
- 5 key points:
 1. HTTP vs HTTPS: same rules; HTTPS data is unreadable in transit (encrypted), HTTP is clear text.
 2. Headers are metadata key:value pairs on requests AND responses — caching, auth, state, encoding all ride on them.
 3. Methods name the operation: GET retrieve, POST create, PUT replace-all, PATCH edit-part, DELETE remove (+ rare HEAD/OPTIONS/TRACE).
 4. Status ranges carry meaning: 1xx info, 2xx success, 3xx redirect, 4xx client fault, 5xx server fault.
 5. Standards are conventions you must choose consistently — technically you *can* send data with 400, professionally you don't.
- The one thing people get wrong: Memorising every code/header — you need range-level understanding plus the common few, looked up as needed.

## 1. What the teacher taught (5 to 10 lines)
A standalone crash course (usable from frontend or backend learning) built on his shared notes. He explains HTTP vs HTTPS (same protocol; HTTPS encrypts data in transit so it is unreadable between endpoints — books still say "HTTP" by convention), frames the internet as optimised text/data transfer between client and server (hence DSA, OS, networking, and cryptography all matter underneath), and untangles URL/URI/URN lightly (URL = Uniform Resource Locator, the where/how-to-talk identification; schemes vary by protocol, e.g. MongoDB's `mongodb+srv`). Headers are introduced as metadata — key:value pairs like file name/size/dates — present on both requests (revealing tool vs browser origin) and responses (200 OK, 404 Not Found), used for caching, authentication (bearer tokens, session cookies, refresh tokens), and state management (guest vs logged-in, cart contents). He covers the deprecated `X-` custom-header prefix (pre-~2012 convention), his unofficial categories (request, response, representation/encoding-compression, payload, security/CORS), and the common headers (Accept, User-Agent, Authorization `Bearer <JWT>`, Content-Type, Cookie, Cache-Control, CORS/security). Methods are taught as named operations (GET/POST/PUT/PATCH/DELETE common; HEAD headers-only, OPTIONS capability query, TRACE loopback debug rare) with PUT-replace-all vs PATCH-edit-part contrasted. Status codes close the video as ranges (1xx information, 2xx success, 3xx redirection, 4xx client error, 5xx server error) plus common codes (100, 102, 200, 201, 202, 307/308, 400, 401, 402, 404, 500-family), stressing standardisation over memorisation.

## 2. Concepts in simple words
| Term (Hindi term if used) | Simple meaning | Small example | Why it matters |
|---|---|---|---|
| HTTP vs HTTPS | Same transfer rules; HTTPS encrypts data in transit | Clear-text `abc` vs unreadable between client/server | Never send credentials/tokens over plain HTTP |
| Client–server | Two parties talking over a network | Mobile app/browser ↔ your Express server | Every API design decision hangs on this model |
| URL / URI | The where/how-to-talk identification of a resource | Scheme need not be http (MongoDB SRV example) | Endpoints are URIs first, HTTP URLs second |
| Header | Metadata key:value pair travelling with request/response | `Accept: application/json`, `Authorization: Bearer <token>` | Auth, caching, encoding ride on headers |
| Request headers | Metadata the client sends | User-Agent revealing browser/tool | Server adapts/logs by origin client type |
| Response headers | Metadata the server sends back | Status-bearing headers on every reply | Clients decide caching/handling from them |
| Representation headers | How data is encoded/compressed | Compressed (gzip-style) mobile payloads | Extraction must happen before use; lag control |
| Payload | Fancy word for the data itself | `_id` or email sent as name:value | Separates "the data" from "data about data" |
| Method | Named operation the client wants performed | GET retrieve, POST create | Method choice is API semantics, not decoration |
| Status code | Three-digit outcome range + specific code | 200 OK, 201 Created, 404 Not Found, 500 | Clients/monitoring branch on ranges first |

## 3. Where and why (what goes where)
N/A for files — concept video with no code written. Conceptually (his framing): metadata lives in headers on the wire in both directions; operations live in the method; outcomes live in the status code. In this project's later code these appear as: `Authorization: Bearer …` read by verifyJWT (video 16), `Cookie` headers carrying session tokens (16–17), `Cache-Control`/CORS headers from the app middleware stack (09, 03), methods on every route in `src/routes/*.js` (13+), and status codes inside every `ApiResponse`/`ApiError` (09 standard: <400 success via ApiResponse, 4xx/5xx via ApiError) — pointers only; each is built in its own video.

## 4. Request flow (only if the video has a request path)
N/A — crash-course concepts only; no concrete endpoint is built in this video. The generic spoken model is: client sends request (method + URL + headers + optional payload) → server processes → response (status code + headers + payload) returns.

## 5. Code walkthrough
N/A — concept video, no code is written or shown.

## 6. Setup steps (numbered, each with a check)
N/A — nothing is installed or executed. Suggested exploration he assigns: open Postman/Thunder Client and inspect the method dropdown (line 106–107), then self-research the rarer methods (lines 135–137).

## 7. Best practice
- TEACHER: Learn ranges and the common handful (GET/POST/PUT/PATCH/DELETE; 200/201/400/401/404/500) deeply and look up the rest as needed; standardise codes project-wide instead of per-endpoint invention; treat headers as the metadata channel for auth/caching/state rather than stuffing everything into bodies.
- UPGRADE: Write the project's status-code memo down (which code for which condition) in the repo README instead of relying on memory:
  ```md
  <!-- UPGRADE sample (concept): the code standard the video describes companies keeping -->
  | Condition | Code |
  |---|---|
  | Created | 201 |
  | Bad input / wrong password shape | 400 |
  | Missing/invalid credentials | 401 |
  | Resource absent | 404 |
  | Server-side failure | 500 |
  ```
 Why: he notes big companies issue such a memo and startups must invent one — a committed table stops per-developer drift.

## 8. Gotchas and common mistakes
- Sending secrets/tokens over plain HTTP thinking "it works locally": HTTPS is the transit-encryption difference, not a different app.
- Expecting `X-` prefixes on custom headers today: deprecated convention (~2012 onward); old codebases may show them — harmless, not required.
- Returning data with a 400/404 status because "it technically works": breaks every standard client/monitor assumption.
- Memorizing all codes/headers instead of ranges + common set: exact lists are lookup material (he says so twice).
- Using PUT for partial edits (or PATCH for full replacement): PUT = whole-object replace, PATCH = part edit — mixing them corrupts client expectations.
- Expecting HEAD/OPTIONS/TRACE to work automatically: endpoints must be built to respond that way; nothing is free (lines 122–124).
- Stuffing auth/state into bodies when headers (Authorization bearer, cookies) are the designed channel — and vice versa, expecting headers to execute policy by themselves: CORS/security headers are metadata; your code must enforce them (lines 102–104).
- Confusing 401 semantics in his garbled line (160–161): standard teaching is 401 = unauthenticated (missing/invalid credentials); forbidden-vs-unauthenticated nuance is UNCLEAR in captions — use the range rule (4xx = client side) as the safe takeaway.

## 9. Production checklist
- [ ] I can explain HTTP vs HTTPS in one sentence (transit encryption)
- [ ] I know the common methods and PUT-vs-PATCH difference cold
- [ ] I read decisions by range first (1xx/2xx/3xx/4xx/5xx), specific codes second
- [ ] Auth/state/caching travel in headers (Bearer, Cookie, Cache-Control), data in payloads
- [ ] Project status-code standard written down and used by every endpoint (via ApiResponse/ApiError)
- [ ] No unique-per-endpoint status inventions

## 10. Revision questions (5, with answers)
1. Q: What is the only major difference between HTTP and HTTPS?
 A: In HTTPS the data is not readable in transit (encrypted between client and server); in HTTP it travels as clear text. Rules otherwise mostly same (lines 15–19).
2. Q: What are headers, and name three jobs they do.
 A: Metadata key:value pairs accompanying requests and responses. Jobs taught: caching decisions, authentication (bearer/session/refresh), state management (guest/logged-in/cart) (lines 40–55).
3. Q: PUT vs PATCH?
 A: PUT replaces the whole resource object; PATCH edits only a particular part, leaving the rest as-is (lines 129–133).
4. Q: What do the status ranges 2xx/4xx/5xx mean?
 A: 2xx success (data received and operation completed), 4xx client error (bad/absent/incorrect client information), 5xx server error (client sent correctly, server side failed) (lines 142–153).
5. Q: Why do headers/security policies not enforce anything by themselves?
 A: They are only metadata declarations — nothing happens automatically; your code must define and enforce the behaviour they describe (lines 102–104).

## 11. Timestamp index
| Time | Topic | Link |
|---|---|---|
| 00:01 | Standalone HTTP crash course begins | https://www.youtube.com/watch?v=qgZiUvV41TI&t=1s |
| 00:41 | Usable from frontend or backend learning | https://www.youtube.com/watch?v=qgZiUvV41TI&t=41s |
| 02:03 | HTTP vs HTTPS (clear text vs encrypted transit) | https://www.youtube.com/watch?v=qgZiUvV41TI&t=123s |
| 03:33 | Client–server model introduced | https://www.youtube.com/watch?v=qgZiUvV41TI&t=213s |
| 04:13 | URL/URI/URN vocabulary (schemes beyond http) | https://www.youtube.com/watch?v=qgZiUvV41TI&t=253s |
| 05:35 | Headers as metadata (key:value, file-metadata analogy) | https://www.youtube.com/watch?v=qgZiUvV41TI&t=335s |
| 06:54 | Header jobs: caching, auth, state management | https://www.youtube.com/watch?v=qgZiUvV41TI&t=414s |
| 07:35 | X- prefix history (deprecated ~2012) + categories setup | https://www.youtube.com/watch?v=qgZiUvV41TI&t=455s |
| 08:17 | Request vs response headers | https://www.youtube.com/watch?v=qgZiUvV41TI&t=497s |
| 08:55 | Representation headers (encoding/compression) | https://www.youtube.com/watch?v=qgZiUvV41TI&t=535s |
| 10:15 | Payload headers (fancy name for data) | https://www.youtube.com/watch?v=qgZiUvV41TI&t=615s |
| 10:54 | Accept header (application/json most common) | https://www.youtube.com/watch?v=qgZiUvV41TI&t=654s |
| 11:38 | User-Agent (browser/tool/OS detection) | https://www.youtube.com/watch?v=qgZiUvV41TI&t=698s |
| 12:17 | Authorization: Bearer + JWT format | https://www.youtube.com/watch?v=qgZiUvV41TI&t=737s |
| 12:58 | Content-Type, Cookie, Cache-Control headers | https://www.youtube.com/watch?v=qgZiUvV41TI&t=778s |
| 13:40 | CORS/security headers are policy metadata only | https://www.youtube.com/watch?v=qgZiUvV41TI&t=820s |
| 14:23 | Methods as named operations intro | https://www.youtube.com/watch?v=qgZiUvV41TI&t=863s |
| 15:43 | GET (retrieve) explained | https://www.youtube.com/watch?v=qgZiUvV41TI&t=943s |
| 16:22 | HEAD (headers only) + OPTIONS (capabilities) | https://www.youtube.com/watch?v=qgZiUvV41TI&t=982s |
| 17:03 | TRACE loopback debugging | https://www.youtube.com/watch?v=qgZiUvV41TI&t=1023s |
| 17:43 | DELETE, PUT replace-all vs PATCH edit-part | https://www.youtube.com/watch?v=qgZiUvV41TI&t=1063s |
| 18:23 | POST (most common; creates resources) | https://www.youtube.com/watch?v=qgZiUvV41TI&t=1103s |
| 19:06 | Status codes intro; 1xx/2xx ranges | https://www.youtube.com/watch?v=qgZiUvV41TI&t=1146s |
| 19:46 | 3xx redirection + 4xx client-error ranges | https://www.youtube.com/watch?v=qgZiUvV41TI&t=1186s |
| 20:28 | 5xx server errors (retry guidance) | https://www.youtube.com/watch?v=qgZiUvV41TI&t=1228s |
| 21:04 | Common codes: 100/102/200/201/202/307/308 | https://www.youtube.com/watch?v=qgZiUvV41TI&t=1264s |
| 22:24 | 400/401/402/404/500 family; standardisation close | https://www.youtube.com/watch?v=qgZiUvV41TI&t=1344s |

## 12. DIFF / UNCLEAR / UNVERIFIED
- DIFF: none — concept video, no repo code shown. (Later repo usage pointers in §3 are roadmap references, not claims about this video.)
- UNCLEAR: FAANG URL/URI usage claim (lines 36–37, garbled company example). 401 wording at lines 160–161 (logged-in-but-not-authorized phrasing vs standard unauthenticated meaning — range takeaway used). 202 Accepted explanation (lines 157–158) loosely worded; standard meaning (accepted for processing, not completed) is the safe reading, flagged here. Razorpay/Eraser-style app names in representation example (line 70) garbled. Explorer note at line 125 `102` example is his invented illustration, not a framework promise.
- UNVERIFIED (code only spoken, not in repo): none — no code shown/spoken as code in this video.

## 13. Connects to
- Earlier notes this depends on: 02 (GET route basics), 03 (CORS origins), 09 (status-code standard <400 in ApiResponse).
- Later notes that use this: 13–14 (routes/controllers use methods), 15 (Postman method dropdown in practice), 16–17 (Authorization bearer + cookies in verifyJWT/refresh flow).
- Prompt file(s) made from this: none (notes only, per ANALYSIS — HTTP foundations are embodied in the http-routing and error-handling prompts).
