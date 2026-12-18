# 16: Login, logout and auth middleware

- Source: https://www.youtube.com/watch?v=7DVpag3cO0g
- Transcript used: Hindi, original-language track (YouTube transcript panel, Hindi; yt-dlp code `hi-orig`)
- Repo files: `src/controllers/user.controller.js` (loginUser lines 101–159, logoutUser lines 161–184), `src/middlewares/auth.middleware.js` (verifyJWT), `src/routes/user.routes.js` (lines 35–48)
- Group: auth (group prompt written at video 17, last video of the group)
- Status: reviewed (R1 2026-12-17)

## 0. Revise card (read this first, 10 lines at most)
- Goal of this video in one line: Build login/logout controllers and a reusable JWT verification middleware so protected routes know who the caller is.
- Use this when: adding any sign-in flow with access + refresh tokens in cookies.
- 5 key points:
 1. Login input: email **or** username + password — one `$or` query handles both (don't memorise separate branches).
 2. Verify password via the model's own method (`user.isPasswordCorrect(password)`) — never compare plain text in the controller.
 3. Generate both tokens via `generateAccessAndRefreshTokens(userId)`; store refreshToken in the DB; strip password/refreshToken from the user sent back.
 4. Send tokens as `httpOnly` + `secure` cookies **and** in the JSON body (mobile apps can't read cookies).
 5. `verifyJWT` middleware reads the access token (cookie or `Authorization: Bearer` header), verifies, attaches `req.user`, then `next` — logout clears cookies and `$unset`s refreshToken in the DB.
- The one thing people get wrong: returning the raw user document (password hash + refreshToken leak) or forgetting to strip secrets.

## 1. What the teacher taught (5 to 10 lines)
He revisits why two tokens exist: access tokens are short-lived (e.g. 15 min–1 day) so a stolen token is useful only briefly; refresh tokens are long-lived and stored in the database, used to mint a new access token without asking the password again. For login he writes a TODO list first (pause-the-video homework): take body data → check email/username present → find user ($or) → check password → generate access+refresh tokens → send tokens (cookies + JSON). Login controller: destructure `{email, username, password}`; throw 400 if both missing; `User.findOne({$or:[{username},{email}]})`; 404 if not found; `await user.isPasswordCorrect(password)` → 401 if invalid; call `generateAccessAndRefreshTokens(user._id)` (finds user, signs both tokens via model methods, sets `user.refreshToken`, `await user.save({validateBeforeSave:false})`, returns both); optional re-fetch `findById(user._id).select("-password -refreshToken")`; reply 200 with `res.cookie("accessToken", accessToken, options).cookie("refreshToken", refreshToken, options).json(new ApiResponse(200, {user, accessToken, refreshToken}, "User logged In Successfully"))`, cookie options `{httpOnly:true, secure:true}`. Logout: `User.findByIdAndUpdate(req.user._id, {$unset:{refreshToken:1}}, {new:true})`, then `clearCookie("accessToken")`, `clearCookie("refreshToken")`, 200 "User logged Out". Then he builds `verifyJWT` middleware: read `req.cookies?.accessToken` or `req.header("Authorization")?.replace("Bearer ",)`; 401 if missing; `jwt.verify(token, process.env.ACCESS_TOKEN_SECRET)`; `User.findById(decodedToken._id).select("-password -refreshToken")`; 401 if not found; `req.user = user; next`. Wrapped in try/catch → 401 "Invalid access token". Routes: `/login` POST loginUser; `/logout` POST verifyJWT + logoutUser; `/refresh-token` POST refreshAccessToken (no verifyJWT — it verifies itself).

## 2. Concepts in simple words
| Term (Hindi term if used) | Simple meaning | Small example | Why it matters |
|---|---|---|---|
| Access token | Short-lived JWT proving identity per request | Sent with every protected request | Limits damage if stolen |
| Refresh token | Long-lived token stored in DB + cookie | Used only to get a new access token | No password re-entry on expiry |
| JWT | Signed JSON token: header.payload.signature | `jwt.sign({_id}, SECRET, {expiresIn})` | Stateless verification |
| Cookie | Small data the browser stores and resends | `httpOnly, secure` options | Frontend JS can't read httpOnly cookies |
| Middleware | Function between route match and controller | `verifyJWT` sets `req.user` | Reusable auth gate for many routes |
| `req.user` | User document attached by middleware | `req.user._id` in logout | Controllers trust middleware-verified identity |
| `$or` operator | Match any of several conditions | `{ $or: [{username},{email}] }` | Login by email OR username in one query |
| `isPasswordCorrect` | Model method comparing plain vs hashed | `bcrypt.compare(password, this.password)` | Never compare hashes in the controller |
| `validateBeforeSave: false` | Skip Mongoose schema validation on save | Saving only `refreshToken` field | Avoids required-field errors on partial save |
| `clearCookie` | Tells browser to remove a cookie | `clearCookie("accessToken", options)` | Logout must match the set options |

## 3. Where and why (what goes where)
- **`src/controllers/user.controller.js` lines 101–159 (`loginUser`):** full login algorithm — body check, `$or` find, password verify, token generation, cookie + JSON reply. Why here: login is a user action owned by the user controller.
- **`src/controllers/user.controller.js` lines 161–184 (`logoutUser`):** clears DB refreshToken + cookies. Why separate from login: logout is its own action and needs `verifyJWT` to know who logs out.
- **`src/controllers/user.controller.js` lines 10–25 (`generateAccessAndRefreshTokens`):** internal helper (not exported, no asyncHandler — no web request inside). Why: token generation is reused by login and refresh-token flows.
- **`src/middlewares/auth.middleware.js` (`verifyJWT`):** gate that verifies access token and attaches `req.user`. Why extracted: same check needed on logout, change-password, current-user, avatar, cover-image, channel profile, watch history.
- **`src/routes/user.routes.js` lines 35–48:** wires `/login` (public), `/logout`, `/refresh-token`, `/change-password`, `/current-user`, `/avatar`, `/cover-image`, `/c/:username`, `/history` (secured with verifyJWT). Why: route file is the single place auth policy is declared.
- **`src/models/user.model.js`:** `generateAccessToken`/`generateRefreshToken` methods, `isPasswordCorrect`, `refreshToken` field. Why: token logic lives with the user model, not in controllers.

## 4. Request flow (only if the video has a request path)
Public login flow:

| # | Step | File path | Lines (repo main) | What happens | Data in -> data out |
|---|---|---|---|---|---|
| 1 | POST /api/v1/users/login | `src/routes/user.routes.js` | 35 | JSON body reaches `loginUser` | JSON -> req.body |
| 2 | Body check | `src/controllers/user.controller.js` | 109–114 | `!username &&!email` -> ApiError 400 | body -> pass/fail |
| 3 | Find user | `src/controllers/user.controller.js` | 122–128 | `findOne({$or:[{username},{email}]})`; null -> 404 | query -> user/null |
| 4 | Password verify | `src/controllers/user.controller.js` | 130–134 | `user.isPasswordCorrect(password)` -> false -> 401 | password -> boolean |
| 5 | Generate tokens | `src/controllers/user.controller.js` | 10–25 (helper) | sign access+refresh, save refreshToken, return both | userId -> {accessToken, refreshToken} |
| 6 | Strip + refetch | `src/controllers/user.controller.js` | 138 | `findById(user._id).select("-password -refreshToken")` | _id -> safe user |
| 7 | Reply | `src/controllers/user.controller.js` | 145–158 | 200 + two cookies + ApiResponse JSON | tokens -> client |

Secured logout flow (middleware first):

| # | Step | File path | Lines (repo main) | What happens | Data in -> data out |
|---|---|---|---|---|---|
| 1 | verifyJWT | `src/middlewares/auth.middleware.js` | 6–29 | cookie/header token -> verify -> `req.user` | request -> req.user |
| 2 | POST /api/v1/users/logout | `src/routes/user.routes.js` | 38 | `verifyJWT, logoutUser` chain | request -> controller |
| 3 | Clear DB token | `src/controllers/user.controller.js` | 162–172 | `findByIdAndUpdate(_id, {$unset:{refreshToken:1}})` | _id -> doc without refreshToken |
| 4 | Clear cookies + reply | `src/controllers/user.controller.js` | 174–183 | `clearCookie` x2, 200 ApiResponse | cookies removed -> client |

## 5. Code walkthrough
**File:** `src/middlewares/auth.middleware.js` (full file):
```js
import { ApiError } from "../utils/ApiError.js";
import { asyncHandler } from "../utils/asyncHandler.js";
import jwt from "jsonwebtoken"
import { User } from "../models/user.model.js";

export const verifyJWT = asyncHandler(async(req, _, next) => {
    try {
        const token = req.cookies?.accessToken || req.header("Authorization")?.replace("Bearer ", "")
        if (!token) {
            throw new ApiError(401, "Unauthorized request")
        }
        const decodedToken = jwt.verify(token, process.env.ACCESS_TOKEN_SECRET)
        const user = await User.findById(decodedToken?._id).select("-password -refreshToken")
        if (!user) {
            throw new ApiError(401, "Invalid Access Token")
        }
        req.user = user;
        next()
    } catch (error) {
        throw new ApiError(401, error?.message || "Invalid access token")
    }
})
```
- Two token sources: cookie (browser) or `Authorization: Bearer <token>` header (mobile/Postman); `replace("Bearer ",)` strips the scheme (lines 304–312 Postman demo).
- `next` hands the request to the controller only after `req.user` is set (lines 394–395 — "next means my work is done, hand over").
- Wrapped in try/catch so a bad token yields a 401 error envelope, not a crash (lines 380–388).
- Why `select("-password -refreshToken")`: the object attached to `req.user` must not carry credentials downstream (lines 360–362).

**File:** `src/controllers/user.controller.js` (lines 101–184):
- Line 112 `!username &&!email`: his deliberate choice — requires at least one identifier; he notes `!(username || email)` is equivalent (commented alternative, lines 116–120).
- Line 122 `$or` single query for username OR email (video 14 pattern reused).
- Line 130 `user.isPasswordCorrect(password)` — instance method on the found document, not the `User` model (instance vs class distinction stressed at lines 113–119).
- Lines 136–137 delegates token creation to `generateAccessAndRefreshTokens(user._id)`.
- Helper lines 10–25: `findById`, `generateAccessToken`, `generateRefreshToken`, `user.refreshToken = refreshToken`, `await user.save({validateBeforeSave:false})` — `validateBeforeSave:false` because only `refreshToken` is being set (password not present, required fields would otherwise fail, lines 166–172).
- Line 138 optional re-fetch strips secrets — his teaching: "expensive or not, your call" (lines 202–204).
- Lines 140–143 cookie options `{httpOnly:true, secure:true}`; line 145–148 `res.cookie(...)` twice; body echoes tokens too (mobile apps, lines 237–239).
- Logout lines 162–168: `$unset:{refreshToken:1}` removes the field; `{new:true}` returns updated doc (reference not stored — unnecessary, lines 437–438).
- Lines 181–183 `clearCookie` for both names with same options; 200 `ApiResponse(200, {}, "User logged Out")`.

Demo/testing moments (transcript only): Postman collection saved as `youtube2` (exact label UNCLEAR — see §12), login request as JSON, then logout as POST with no body; 200 "User logged Out" + cookies cleared prove both endpoints.

## 6. Setup steps (numbered, each with a check)
Prereqs: register controller done (14), Postman collection/env pattern (15), user model with token methods (10).
1. Add `generateAccessAndRefreshTokens(userId)` helper to `user.controller.js` (not exported, no asyncHandler).
 Check: it finds user by id, signs both tokens via model methods, sets `user.refreshToken`, `await user.save({validateBeforeSave:false})`, returns `{accessToken, refreshToken}`.
2. Write `loginUser`: body check 400; `findOne({$or})` 404 if null; `isPasswordCorrect` 401 if false; generate tokens; optional `findById(...).select("-password -refreshToken")`; `res.cookie` x2 with `{httpOnly:true, secure:true}`; 200 ApiResponse with `{user, accessToken, refreshToken}`.
 Check: Postman JSON login -> 200, two cookies set, body has no password/refreshToken on user.
3. Write `logoutUser`: `findByIdAndUpdate(req.user._id, {$unset:{refreshToken:1}}, {new:true})`; `clearCookie("accessToken")`, `clearCookie("refreshToken")`; 200.
 Check: after logout, cookie headers gone; DB doc has no refreshToken field.
4. Create `src/middlewares/auth.middleware.js` `verifyJWT` (token from cookie or Bearer header, `jwt.verify`, findById + select, `req.user = user; next`, try/catch 401).
 Check: protected route without token -> 401; with valid cookie -> reaches controller with `req.user`.
5. Wire `user.routes.js`: `/login` POST loginUser; `/logout` POST verifyJWT, logoutUser; `/refresh-token` POST refreshAccessToken; other secured routes with verifyJWT.
 Check: `npm run dev` boots; `router.route` references resolve (no "requires a callback" crash).
6. Export `logoutUser` (and refreshAccessToken at 17) from controller; import in routes.
 Check: route handler reference resolves.
7. Test in Postman: login -> copy access token; hit `/logout` with cookie/header -> 200 logged out; re-hit a protected route -> 401.
 Check: token invalidated end-to-end.
8. Commit + push login/logout/auth-middleware.
 Check: GitHub shows controller/middleware/route changes; no secrets committed.

## 7. Best practice
- TEACHER: Write a TODO list before coding login; one `$or` query for email-or-username; password verification through the model's own method; tokens generated by a reusable helper; refresh token persisted in DB; send tokens both as cookies and in JSON body; `httpOnly`+`secure` cookies; middleware sets `req.user` then `next`.
- UPGRADE: Consider `sameSite: "strict"`/`"lax"` and short cookie `maxAge` aligned with token expiry; rotate refresh tokens on use (store token families) to detect refresh-token reuse — not taught here.
- DIFF: Repo login reply HTTP 200 with envelope statusCode 200 (consistent here, unlike register's 201-outside/200-envelope split from video 14).

## 8. Gotchas and common mistakes
- Comparing `req.body.password` directly to the stored hash — always use `bcrypt.compare` via `isPasswordCorrect`.
- Forgetting `await` on `user.save`/`findOne`/`findById` — pending promises are truthy and cause silent wrong branches.
- Calling `generateAccessToken`/`generateRefreshToken` on the `User` model instead of the found user **instance** (instance vs class methods).
- Saving the user doc after setting `refreshToken` without `validateBeforeSave:false` triggers Mongoose required-field validation.
- Returning the raw user (password hash + refreshToken in reply) — strip via `.select`.
- Clearing cookies with different options than used to set them (name must match exactly — he notes an hour lost to this, lines 444–446).
- Putting `verifyJWT` on `/refresh-token` — that endpoint verifies the refresh token itself, so no access-token middleware needed.

## 9. Production checklist
- [ ] Login: valid creds -> 200, two httpOnly+secure cookies, safe user JSON; wrong/missing -> 400/401/404
- [ ] Refresh token stored in DB on login; removed on logout
- [ ] Protected routes require `verifyJWT`; missing/invalid token -> 401 error envelope
- [ ] Logout clears both cookies and DB refreshToken
- [ ] `req.user` never contains password/refreshToken downstream
- [ ] No real JWT secrets committed; env names only in `.env.sample`

## 10. Revision questions (5, with answers)
1. Q: Why two tokens instead of one?
 A: Access token is short-lived (limits theft damage); refresh token is long-lived and stored in DB, used to issue a new access token without re-entering the password (lines 20–35).
2. Q: Where does password verification happen — controller or model?
 A: Model — `user.isPasswordCorrect(password)` uses `bcrypt.compare` on the found user instance; the controller only calls it (lines 108–134).
3. Q: How does login accept either email or username in one query?
 A: `User.findOne({ $or: [{username}, {email}] })` returns the first document matching either condition (lines 122–124).
4. Q: Why `validateBeforeSave: false` when saving the refresh token?
 a: Because only `refreshToken` is being set — password and other required fields aren't present, so full schema validation would fail (lines 166–172).
5. Q: What does `verifyJWT` attach to the request, and why?
 a: `req.user` (the verified, secret-stripped user document) so downstream controllers know who is calling; it calls `next` to hand off (lines 24, 373–375).

## 11. Timestamp index
| Time | Topic | Link |
|---|---|---|
| 00:00 | Intro; two-token practice rationale | https://www.youtube.com/watch?v=7DVpag3cO0g&t=0s |
| 02:30 | Access vs refresh token: short vs long lived | https://www.youtube.com/watch?v=7DVpag3cO0g&t=150s |
| 04:42 | Tokens needed at login time | https://www.youtube.com/watch?v=7DVpag3cO0g&t=282s |
| 05:14 | Login controller TODO list (pause-and-write homework) | https://www.youtube.com/watch?v=7DVpag3cO0g&t=314s |
| 06:56 | Check email/username present (400 if both missing) | https://www.youtube.com/watch?v=7DVpag3cO0g&t=416s |
| 07:23 | Find user: $or username or email | https://www.youtube.com/watch?v=7DVpag3cO0g&t=443s |
| 11:54 | Import User, findOne $or | https://www.youtube.com/watch?v=7DVpag3cO0g&t=714s |
| 12:21 | Email vs username individually vs $or | https://www.youtube.com/watch?v=7DVpag3cO0g&t=741s |
| 12:42 | $or operator advanced query | https://www.youtube.com/watch?v=7DVpag3cO0g&t=762s |
| 13:38 | await on database (another continent) | https://www.youtube.com/watch?v=7DVpag3cO0g&t=818s |
| 14:14 | User not found -> 404 "User does not exist" | https://www.youtube.com/watch?v=7DVpag3cO0g&t=854s |
| 14:56 | Password check next | https://www.youtube.com/watch?v=7DVpag3cO0g&t=896s |
| 15:32 | bcrypt compare via user.isPasswordCorrect | https://www.youtube.com/watch?v=7DVpag3cO0g&t=932s |
| 16:09 | Instance vs class methods distinction | https://www.youtube.com/watch?v=7DVpag3cO0g&t=969s |
| 17:09 | Invalid password -> 401 invalid credentials | https://www.youtube.com/watch?v=7DVpag3cO0g&t=1029s |
| 17:45 | Access + refresh tokens next | https://www.youtube.com/watch?v=7DVpag3cO0g&t=1065s |
| 18:28 | Separate method generateAccessAndRefreshTokens | https://www.youtube.com/watch?v=7DVpag3cO0g&t=1108s |
| 19:04 | userId passed to helper | https://www.youtube.com/watch?v=7DVpag3cO0g&t=1144s |
| 19:46 | try/catch around token generation | https://www.youtube.com/watch?v=7DVpag3cO0g&t=1186s |
| 20:16 | find user by id inside helper | https://www.youtube.com/watch?v=7DVpag3cO0g&t=1216s |
| 21:02 | generateAccessToken + generateRefreshToken | https://www.youtube.com/watch?v=7DVpag3cO0g&t=1262s |
| 21:36 | Save refreshToken to user doc | https://www.youtube.com/watch?v=7DVpag3cO0g&t=1296s |
| 22:13 | user.save | https://www.youtube.com/watch?v=7DVpag3cO0g&t=1333s |
| 22:49 | validateBeforeSave false | https://www.youtube.com/watch?v=7DVpag3cO0g&t=1369s |
| 23:29 | await save | https://www.youtube.com/watch?v=7DVpag3cO0g&t=1409s |
| 24:09 | Return tokens object | https://www.youtube.com/watch?v=7DVpag3cO0g&t=1449s |
| 24:52 | Call method with user._id | https://www.youtube.com/watch?v=7DVpag3cO0g&t=1492s |
| 25:42 | Destructure accessToken, refreshToken | https://www.youtube.com/watch?v=7DVpag3cO0g&t=1542s |
| 26:25 | Optional findById select strip secrets | https://www.youtube.com/watch?v=7DVpag3cO0g&t=1585s |
| 28:23 | Cookie options httpOnly true secure true | https://www.youtube.com/watch?v=7DVpag3cO0g&t=1703s |
| 29:19 | res.cookie accessToken + refreshToken | https://www.youtube.com/watch?v=7DVpag3cO0g&t=1759s |
| 30:34 | JSON response ApiResponse 200 | https://www.youtube.com/watch?v=7DVpag3cO0g&t=1834s |
| 33:59 | LogoutUser intro | https://www.youtube.com/watch?v=7DVpag3cO0g&t=2039s |
| 35:09 | Logout strategy: clear cookies + DB token | https://www.youtube.com/watch?v=7DVpag3cO0g&t=2109s |
| 35:48 | Middleware concept to identify user | https://www.youtube.com/watch?v=7DVpag3cO0g&t=2148s |
| 38:07 | Create auth.middleware.js verifyJWT | https://www.youtube.com/watch?v=7DVpag3cO0g&t=2287s |
| 39:52 | Middleware next hands off | https://www.youtube.com/watch?v=7DVpag3cO0g&t=2392s |
| 40:14 | Token from cookies req.cookies.accessToken | https://www.youtube.com/watch?v=7DVpag3cO0g&t=2414s |
| 41:37 | Authorization header replace Bearer | https://www.youtube.com/watch?v=7DVpag3cO0g&t=2497s |
| 44:39 | No token -> 401 unauthorized | https://www.youtube.com/watch?v=7DVpag3cO0g&t=2679s |
| 45:29 | jwt.verify decode token | https://www.youtube.com/watch?v=7DVpag3cO0g&t=2729s |
| 48:01 | findById decodedToken._id | https://www.youtube.com/watch?v=7DVpag3cO0g&t=2881s |
| 48:49 | select -password -refreshToken | https://www.youtube.com/watch?v=7DVpag3cO0g&t=2929s |
| 49:29 | User not found -> 401 invalid access token | https://www.youtube.com/watch?v=7DVpag3cO0g&t=2969s |
| 49:39 | req.user = user then next | https://www.youtube.com/watch?v=7DVpag3cO0g&t=2979s |
| 51:48 | try/catch wrap middleware | https://www.youtube.com/watch?v=7DVpag3cO0g&t=3108s |
| 52:27 | Back to routes assign login | https://www.youtube.com/watch?v=7DVpag3cO0g&t=3147s |
| 53:09 | /login POST loginUser | https://www.youtube.com/watch?v=7DVpag3cO0g&t=3189s |
| 53:47 | Secured routes + /logout verifyJWT logoutUser | https://www.youtube.com/watch?v=7DVpag3cO0g&t=3227s |
| 55:11 | Middleware ran, req.user access | https://www.youtube.com/watch?v=7DVpag3cO0g&t=3311s |
| 55:48 | findByIdAndUpdate $unset refreshToken | https://www.youtube.com/watch?v=7DVpag3cO0g&t=3348s |
| 57:28 | await, no var store needed | https://www.youtube.com/watch?v=7DVpag3cO0g&t=3448s |
| 58:03 | clearCookie both tokens | https://www.youtube.com/watch?v=7DVpag3cO0g&t=3483s |
| 58:31 | JSON user logged out | https://www.youtube.com/watch?v=7DVpag3cO0g&t=3511s |

## 12. DIFF / UNCLEAR / UNVERIFIED
- DIFF: Repo `loginUser` replies HTTP 200 with envelope `ApiResponse(200,...)` (consistent), unlike register's 201-outside/200-envelope split (video 14 DIFF). The optional re-fetch `findById(...).select(...)` is present in repo but presented as optional in teaching (lines 198–211).
- UNCLEAR: Postman collection name spoken ("youtube2", lines 29–31 — exact label uncertain); dummy login values in demo are not credentials. `generateAccessAndRefreshTokens` not exported (internal helper) — confirmed in repo.
- UNVERIFIED (code only spoken, not in repo): the `!(username || email)` commented alternative; Postman UI clicks. All final controller/middleware/route code verified against repo in §5.
- Timestamp note: links are second-precision reconstructions (end = next segment start); spot-checked cues 19=150s, 96=762s, 373=2979s — later rows may drift a few seconds from wall-clock.

## 13. Connects to
- Earlier notes this depends on: 10 (user model token methods + bcrypt hook), 14 (register + `$or`/`findById`/select patterns), 15 (Postman collection/environment pattern reused for login/logout).
- Later notes that use this: 17 (refresh-token endpoint reuses `generateAccessAndRefreshTokens`), 18 (update controllers secured by verifyJWT), 19–21 (aggregation routes secured).
- Prompt file(s) made from this: none yet — group auth prompt (FULL/SHORT/NEUTRAL) written at video 17, depends_on user-model.
