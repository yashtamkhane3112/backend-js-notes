# 17: Access token and refresh token in Backend

- Source: https://www.youtube.com/watch?v=L2_gIrDxCes
- Transcript used: Hindi, original-language track (YouTube transcript panel, Hindi; yt-dlp code `hi-orig`)
- Repo files: `src/controllers/user.controller.js` (refreshAccessToken lines 186–232), `src/middlewares/auth.middleware.js` (verifyJWT, not used on refresh route), `src/routes/user.routes.js` (line 39)
- Group: auth (LAST video of the group → auth FULL/SHORT/NEUTRAL prompts written here)
- Status: reviewed (R1 2026-12-17)

## 0. Revise card (read this first, 10 lines at most)
- Goal of this video in one line: Add a `/refresh-token` endpoint that validates the refresh token (cookie or body), checks it against the DB copy, and mints a new access + refresh token pair.
- Use this when: an access token expired (401) and the client needs a silent re-login via refresh token.
- 5 key points:
 1. Read refresh token from `req.cookies.refreshToken` **or** `req.body.refreshToken` (mobile apps may not send cookies).
 2. Missing token → 401 "unauthorized request"; never return a fake 200.
 3. `jwt.verify(token, process.env.REFRESH_TOKEN_SECRET)` → decoded `{_id}`; `User.findById(decodedToken._id)`; 401 if user missing.
 4. Match incoming token against `user.refreshToken` in DB → 401 "expired or used" if different (replay/revocation protection).
 5. On match: `generateAccessAndRefreshTokens(user._id)` (mints new pair, saves new refreshToken), set both as httpOnly+secure cookies, reply `{accessToken, refreshToken: newRefreshToken}`.
- The one thing people get wrong: trusting a refresh token without comparing it to the stored copy — any copied token would then work forever.

## 1. What the teacher taught (5 to 10 lines)
He opens with Postman debugging practice: the register/login flows from video 16 are tested, small bugs fixed (missing `.js` import, a logical mistake where "email or password" was written as needing both — fixed by wrapping and negating), collection saved as `youtube2` (exact label UNCLEAR — see §12), login returns 200 with both tokens in cookies, logout clears cookies. Then the refresh-token story: access token expires (e.g. 401 on a protected request); the frontend hits `/refresh-token` sending the refresh token; backend verifies it with `jwt.verify(..., REFRESH_TOKEN_SECRET)`, finds the user by decoded `_id`, compares the incoming token to `user.refreshToken` stored in the DB, and if equal mints a new pair via `generateAccessAndRefreshTokens(user._id)`, sets both cookies again, replies 200 with `{accessToken, refreshToken: newRefreshToken}`. Wraps decode/match in try/catch → 401 "Invalid refresh token". Route: `router.route("/refresh-token").post(refreshAccessToken)` — deliberately **no** `verifyJWT`, because this endpoint authenticates via the refresh token itself (lines 204–208). The refresh controller is exported and imported into routes, then everything pushed.

## 2. Concepts in simple words
| Term (Hindi term if used) | Simple meaning | Small example | Why it matters |
|---|---|---|---|
| Refresh endpoint | Exchanges a valid refresh token for a new access token pair | POST /refresh-token with refresh cookie | Silent re-login after access expiry |
| REFRESH_TOKEN_SECRET | Secret used to sign/verify refresh tokens only | `jwt.verify(token, process.env.REFRESH_TOKEN_SECRET)` | Separate secret from access token |
| Decoded token | Payload recovered after JWT verification | `{ _id: "..." }` | Identifies which user the token belongs to |
| Token match | Incoming refresh token === stored `user.refreshToken` | `incomingRefreshToken!== user.refreshToken` → 401 | Stolen/copied tokens alone aren't enough |
| Token rotation | New refresh token replaces old on each refresh | `generateAccessAndRefreshTokens` saves new one | Limits reuse of a leaked refresh token |
| No verifyJWT on refresh route | Endpoint self-authenticates via refresh token | `router.route("/refresh-token").post(refreshAccessToken)` | Middleware would block the very token it needs to check |

## 3. Where and why (what goes where)
- **`src/controllers/user.controller.js` lines 186–232 (`refreshAccessToken`):** full refresh flow — read token, 401 if missing, `jwt.verify` with REFRESH_TOKEN_SECRET, findById, match vs `user.refreshToken`, generate new pair, set cookies, JSON reply, try/catch 401. Why here: same user controller as login/logout.
- **`src/middlewares/auth.middleware.js` (`verifyJWT`):** exists but is **not** applied to `/refresh-token`. Why: verifyJWT checks the *access* token; refresh is its own authentication factor.
- **`src/routes/user.routes.js` line 39:** `router.route("/refresh-token").post(refreshAccessToken)` — no middleware. Why: the controller itself validates the refresh token.
- **`src/models/user.model.js`:** `generateRefreshToken` signs `{_id}` with REFRESH_TOKEN_SECRET; `refreshToken` field holds the current valid token. Why: match comparison needs the stored copy.

## 4. Request flow (only if the video has a request path)

| # | Step | File path | Lines (repo main) | What happens | Data in -> data out |
|---|---|---|---|---|---|
| 1 | POST /api/v1/users/refresh-token | `src/routes/user.routes.js` | 39 | `refreshAccessToken` (no verifyJWT) | request -> controller |
| 2 | Read refresh token | `src/controllers/user.controller.js` | 187 | `req.cookies.refreshToken \|\| req.body.refreshToken` | request -> incomingRefreshToken |
| 3 | Missing-token guard | `src/controllers/user.controller.js` | 189–191 | empty -> ApiError 401 "unauthorized request" | token -> pass/fail |
| 4 | Verify + decode | `src/controllers/user.controller.js` | 194–197 | `jwt.verify(token, REFRESH_TOKEN_SECRET)` -> decoded `{_id}` | token -> decoded |
| 5 | Find user | `src/controllers/user.controller.js` | 199–203 | `User.findById(decodedToken._id)`; null -> 401 "Invalid refresh token" | _id -> user/null |
| 6 | Match vs stored token | `src/controllers/user.controller.js` | 205–208 | `incomingRefreshToken!== user.refreshToken` -> 401 "expired or used" | two tokens -> match/fail |
| 7 | Mint new pair | `src/controllers/user.controller.js` | 10–25 (helper) | `generateAccessAndRefreshTokens(user._id)` -> new pair, saves new refreshToken | userId -> {accessToken, newRefreshToken} |
| 8 | Set cookies + reply | `src/controllers/user.controller.js` | 210–227 | `res.cookie` x2 (httpOnly, secure); 200 `{accessToken, refreshToken: newRefreshToken}` | tokens -> client |

## 5. Code walkthrough
**File:** `src/controllers/user.controller.js` (lines 186–232):
```js
const refreshAccessToken = asyncHandler(async (req, res) => {
    const incomingRefreshToken = req.cookies.refreshToken || req.body.refreshToken
    if (!incomingRefreshToken) {
        throw new ApiError(401, "unauthorized request")
    }
    try {
        const decodedToken = jwt.verify(
            incomingRefreshToken,
            process.env.REFRESH_TOKEN_SECRET
        )
        const user = await User.findById(decodedToken?._id)
        if (!user) {
            throw new ApiError(401, "Invalid refresh token")
        }
        if (incomingRefreshToken !== user?.refreshToken) {
            throw new ApiError(401, "Refresh token is expired or used")
        }
        const options = { httpOnly: true, secure: true }
        const {accessToken, newRefreshToken} = await generateAccessAndRefeshTokens(user._id)
        return res
        .status(200)
        .cookie("accessToken", accessToken, options)
        .cookie("refreshToken", newRefreshToken, options)
        .json(
            new ApiResponse(
                200,
                {accessToken, refreshToken: newRefreshToken},
                "Access token refreshed"
            )
        )
    } catch (error) {
        throw new ApiError(401, error?.message || "Invalid refresh token")
    }
})
```
- Line 187: cookie first, body as fallback (mobile apps may not use cookies — lines 93–95).
- Lines 189–191: no token → 401 "unauthorized request"; he stresses throwing `ApiError` is still a proper response, not a crash, and a fake 200 is worse (lines 99–105).
- Line 194: `jwt.verify` with `REFRESH_TOKEN_SECRET` — a *different* secret from the access token (lines 116–120 copy from `.env.sample` to avoid typos).
- Line 199: `User.findById(decodedToken?._id)` — optional chaining on decoded (he notes decoded may lack payload, lines 121–125).
- Lines 201–203: user missing → 401 "Invalid refresh token" (fictitious token).
- Lines 205–208: the crucial match — incoming token must equal the DB-stored `user.refreshToken`; mismatch → 401 "Refresh token is expired or used" (replay/revocation protection, lines 144–152).
- Line 215: `generateAccessAndRefeshTokens(user._id)` (note the spoken typo "Refesh" — repo method is `generateAccessAndRefereshTokens`, line 10; use the repo spelling).
- Helper returns new pair and saves the new refreshToken to DB (token rotation).
- Lines 217–221: set both cookies again with `{httpOnly:true, secure:true}`.
- Lines 222–227: JSON body echoes `accessToken` and `refreshToken: newRefreshToken` (mobile fallback).
- try/catch (lines 193, 228–230): any decode/match error → 401 `error?.message || "Invalid refresh token"`.
- `refreshAccessToken` is exported (line 488) and imported in routes (line 6).

**File:** `src/routes/user.routes.js` (line 39):
```js
router.route("/refresh-token").post(refreshAccessToken)
```
No `verifyJWT` — intentional, because this route authenticates via the refresh token itself (lines 204–208).

Demo/testing (transcript only): Postman login gives tokens in cookies; hitting `/refresh-token` returns new pair; expired/invalid refresh token → 401. Collection saved as `youtube2` (exact label UNCLEAR).

## 6. Setup steps (numbered, each with a check)
Prereqs: login/logout done (16), `generateAccessAndRefereshTokens` helper exists (note the repo spelling), user model has `generateRefreshToken` + `refreshToken` field (10).
1. Add `refreshAccessToken` to `user.controller.js` (export it).
 Check: reads cookie or body; 401 if missing; `jwt.verify` with REFRESH_TOKEN_SECRET; findById; match vs `user.refreshToken`; 401 on mismatch.
2. Call `generateAccessAndRefereshTokens(user._id)` on match (await; helper saves new refreshToken).
 Check: new accessToken + newRefreshToken returned; DB refreshtoken rotated.
3. Set both cookies `{httpOnly:true, secure:true}`; reply 200 `ApiResponse(200, {accessToken, refreshToken: newRefreshToken}, "Access token refreshed")`.
 Check: Postman gets new cookies + body; old refresh token no longer valid.
4. Wire `router.route("/refresh-token").post(refreshAccessToken)` with **no** verifyJWT.
 Check: route boots; hitting it without access token still works (refresh is self-authenticating).
5. Wrap verify/decode/match in try/catch → 401.
 Check: garbage token -> 401 "Invalid refresh token", not a crash.
6. Test: login -> use refresh cookie to hit /refresh-token -> new pair; then use the *old* refresh token again -> 401 (rotation).
 Check: old refresh token rejected after rotation.
7. Commit + push refresh-token endpoint.
 Check: GitHub shows controller + route change; no secrets committed.

## 7. Best practice
- TEACHER: Refresh token from cookie or body; verify with its own secret; find user; **compare** incoming vs DB-stored token; mint + rotate pair; re-set cookies; try/catch → 401; no verifyJWT on this route.
- UPGRADE: Store token families / reuse detection (if a refresh token is presented that doesn't match but belongs to a valid user, invalidate all tokens for that user — possible theft); consider refresh-token expiration in DB too.
- DIFF: Repo method name is `generateAccessAndRefereshTokens` (misspelled "Referesh") — prompts/notes use the repo spelling; video narration says "refresh".

## 8. Gotchas and common mistakes
- Trusting any JWT-signed refresh token without comparing to `user.refreshToken` — a copied token would work indefinitely.
- Using `ACCESS_TOKEN_SECRET` to verify the refresh token — must be `REFRESH_TOKEN_SECRET`.
- Forgetting `await` on `generateAccessAndRefereshTokens` (it saves to DB).
- Applying `verifyJWT` to `/refresh-token` — it would require a valid access token, defeating the purpose.
- Returning a fake 200 on auth failure — always throw `ApiError` 401.
- Not rotating the refresh token (old one stays valid forever after a refresh).

## 9. Production checklist
- [ ] /refresh-token works with cookie-only and body-only clients
- [ ] Missing/invalid refresh token -> 401 (no fake 200)
- [ ] Stored token compared byte-for-byte; mismatch -> 401 "expired or used"
- [ ] New refresh token saved to DB (rotation); old one rejected
- [ ] Both new cookies set httpOnly+secure
- [ ] Route has no verifyJWT middleware
- [ ] REFRESH_TOKEN_SECRET distinct from ACCESS_TOKEN_SECRET; env names only

## 10. Revision questions (5, with answers)
1. Q: Where can the refresh token arrive from?
 A: `req.cookies.refreshToken` or `req.body.refreshToken` (cookie first, body fallback for mobile clients, line 187).
2. Q: Which secret verifies the refresh token?
 A: `process.env.REFRESH_TOKEN_SECRET` — a separate secret from the access token (line 196).
3. Q: Why compare the incoming token to `user.refreshToken` in the DB?
 A: Replay/revocation protection — a stolen or already-used token won't match the current stored copy (lines 205–208).
4. Q: Why no `verifyJWT` middleware on `/refresh-token`?
 A: This endpoint authenticates via the refresh token itself; verifyJWT checks the access token and would block legitimate refreshes (lines 204–208).
5. Q: What happens to the old refresh token after a successful refresh?
 A: It is rotated — `generateAccessAndRefereshTokens` saves a new `refreshToken` to the user doc, so the old one no longer matches (helper, lines 10–25).

## 11. Timestamp index
| Time | Topic | Link |
|---|---|---|
| 00:00 | Intro; testing login/logout in Postman | https://www.youtube.com/watch?v=L2_gIrDxCes&t=0s |
| 00:15 | Debugging practice:.js import + logical mistake fix | https://www.youtube.com/watch?v=L2_gIrDxCes&t=132s |
| 00:30 | Collection youtube2 saved; login 200 + tokens in cookies | https://www.youtube.com/watch?v=L2_gIrDxCes&t=252s |
| 00:45 | Logout route checked; cookies cleared | https://www.youtube.com/watch?v=L2_gIrDxCes&t=376s |
| 01:01 | Step-by-step debugging recap | https://www.youtube.com/watch?v=L2_gIrDxCes&t=492s |
| 01:22 | Access/refresh token discussion refreshed | https://www.youtube.com/watch?v=L2_gIrDxCes&t=613s |
| 01:41 | Refresh-token endpoint story (401 -> hit refresh) | https://www.youtube.com/watch?v=L2_gIrDxCes&t=737s |
| 02:02 | Create refreshAccessToken controller | https://www.youtube.com/watch?v=L2_gIrDxCes&t=864s |
| 02:21 | Read token from cookies or body | https://www.youtube.com/watch?v=L2_gIrDxCes&t=984s |
| 02:50 | Missing token -> 401 unauthorized | https://www.youtube.com/watch?v=L2_gIrDxCes&t=1110s |
| 03:25 | jwt.verify with REFRESH_TOKEN_SECRET | https://www.youtube.com/watch?v=L2_gIrDxCes&t=1245s |
| 03:44 | User.findById(decodedToken._id) | https://www.youtube.com/watch?v=L2_gIrDxCes&t=1343s |
| 04:04 | User missing -> 401 invalid refresh token | https://www.youtube.com/watch?v=L2_gIrDxCes&t=1464s |
| 04:25 | Match incoming vs stored refresh token | https://www.youtube.com/watch?v=L2_gIrDxCes&t=1585s |
| 04:53 | Mismatch -> 401 expired or used | https://www.youtube.com/watch?v=L2_gIrDxCes&t=1703s |
| 05:14 | Generate new pair via helper | https://www.youtube.com/watch?v=L2_gIrDxCes&t=1803s |
| 05:24 | Wait for helper; new pair returned | https://www.youtube.com/watch?v=L2_gIrDxCes&t=1937s |
| 06:05 | Set both cookies httpOnly+secure | https://www.youtube.com/watch?v=L2_gIrDxCes&t=2019s |
| 06:42 | JSON response with newRefreshToken | https://www.youtube.com/watch?v=L2_gIrDxCes&t=2057s |
| 07:02 | try/catch -> 401 invalid refresh token | https://www.youtube.com/watch?v=L2_gIrDxCes&t=2086s |
| 07:28 | Export + route wired, no verifyJWT | https://www.youtube.com/watch?v=L2_gIrDxCes&t=2123s |
| 07:47 | Push commit | https://www.youtube.com/watch?v=L2_gIrDxCes&t=2162s |

## 12. DIFF / UNCLEAR / UNVERIFIED
- DIFF: Repo controller method is named `generateAccessAndRefereshTokens` (misspelled "Referesh"); narration says "refresh". Notes/prompts use repo spelling. Repo match uses strict `!==` (not `?.`) — narration describes optionality but code is strict.
- UNCLEAR: Postman collection name ("youtube2", lines 29–31 — exact label uncertain); demo values are not credentials.
- UNVERIFIED (code only spoken, not in repo): Postman UI clicks; the exact expiry values (access/refresh) are env-configured, not hard-coded. All controller/route code verified against repo in §5.
- Timestamp note: links are second-precision reconstructions (end = next segment start); spot-checked cues 92=753s, 132=1087s, 201=1632s — later rows may drift a few seconds from wall-clock.

## 13. Connects to
- Earlier notes this depends on: 10 (user model token methods + refreshToken field), 16 (login/logout + generateAccessAndRefereshTokens helper + verifyJWT middleware), 15 (Postman collection/environment pattern).
- Later notes that use this: 18 (update controllers secured by verifyJWT — refresh flow keeps clients authenticated), 19–21 (protected aggregation routes).
- Prompt file(s) made from this: `prompts/auth/jwt-refresh-node-v1.md` (FULL), `prompts/auth/jwt-refresh-node-v1-short.md` (SHORT), `prompts/auth/jwt-refresh-neutral-v1.md` (NEUTRAL) — group prompt for videos 16+17; depends_on user-model.
