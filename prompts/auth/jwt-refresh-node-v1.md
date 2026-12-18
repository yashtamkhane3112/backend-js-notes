---
name: jwt-refresh
version: 1.0
variant: full
stack: Node.js (ESM) + Express + MongoDB (Mongoose)
category: auth
depends_on: [user/user-model-node-v1.md]
source_videos: [16, 17]
placeholders: [PROJECT_NAME, ACCESS_TOKEN_SECRET, REFRESH_TOKEN_SECRET]
status: reviewed
last_reviewed: 2026-12-17
---

# Login, logout and refresh-token (JWT auth): full prompt

How to use: copy everything below the line and paste it into any AI assistant. Replace the placeholder values (table below). Keep the logic identical.

---

You are a senior Node.js backend engineer. Build the JWT authentication flow for {{PROJECT_NAME}} — login, logout, and refresh-token endpoints plus a reusable `verifyJWT` middleware — following the algorithm and rules below exactly. Do not redesign the logic. If a detail is unspecified, choose the safer option and say so.

## Non-negotiable rules
1. Write a TODO/step list before coding the login controller (the teacher's pause-and-write practice): take body data → check identifier present → find user → verify password → generate tokens → send tokens. Reason: steps first prevent missed logic.
2. Accept login input as `email` **or** `username` plus `password` — one query must handle both. Reason: one code path for both login styles; no separate branches to memorise.
3. Reject with `ApiError(400, "username or email is required")` when neither identifier is sent. Reason: at least one identifier is mandatory.
4. Find the user with `User.findOne({ $or: [{ username }, { email }] })`; 404 `"User does not exist"` if null. Reason: single query for username-or-email; never spend password work on a missing account.
5. Verify the password through the model's own method: `await user.isPasswordCorrect(password)` (bcrypt compare on the found **instance**, not the model); 401 `"Invalid user credentials"` if false. Reason: password hashing/comparison belongs with the model; controllers never compare hashes.
6. Generate both tokens via the internal helper `generateAccessAndRefereshTokens(userId)` (repo spelling, keep it): finds user by id, calls `user.generateAccessToken()` and `user.generateRefreshToken()` (model methods), sets `user.refreshToken = refreshToken`, `await user.save({ validateBeforeSave: false })`, returns `{ accessToken, refreshToken }`. Reason: `validateBeforeSave:false` avoids required-field errors when only refreshToken changes; token logic reused by login and refresh flows.
7. Optionally re-fetch `User.findById(user._id).select("-password -refreshToken")` for the reply. Reason: proof + secret-stripping; skipping is allowed if the design chooses.
8. Reply login as HTTP 200 with TWO cookies (`accessToken`, `refreshToken`, options `{ httpOnly: true, secure: true }`) **and** a JSON body echoing the tokens (`{user, accessToken, refreshToken}`). Reason: browsers send cookies automatically; mobile apps read the JSON body.
9. Logout: `User.findByIdAndUpdate(req.user._id, { $unset: { refreshToken: 1 } }, { new: true })`, then `clearCookie("accessToken")` and `clearCookie("refreshToken")` with the same options, 200. Reason: revoke the DB-stored refresh token and clear browser cookies; cookie names must match exactly.
10. `verifyJWT` middleware: read token from `req.cookies?.accessToken` or `req.header("Authorization")?.replace("Bearer ", "")`; 401 `"Unauthorized request"` if missing; `jwt.verify(token, process.env.ACCESS_TOKEN_SECRET)`; `User.findById(decodedToken?._id).select("-password -refreshToken")`; 401 if not found; `req.user = user; next()`. Wrap in try/catch → 401 `"Invalid access token"`. Reason: reusable gate for protected routes; attaches a secret-stripped user to the request.
11. Refresh-token endpoint `POST /refresh-token` with **no** `verifyJWT` (it authenticates via the refresh token itself): read `req.cookies.refreshToken || req.body.refreshToken`; 401 if missing; `jwt.verify(token, process.env.REFRESH_TOKEN_SECRET)` (separate secret); `User.findById(decodedToken?._id)`; 401 if user missing; require `incomingRefreshToken === user.refreshToken` else 401 `"Refresh token is expired or used"`; on match call `generateAccessAndRefereshTokens(user._id)` (rotates the stored refreshToken), set both cookies again, reply `{ accessToken, refreshToken: newRefreshToken }`. Wrap verify/decode/match in try/catch → 401. Reason: a refresh token must be compared to the stored copy — a signed-but-stolen token alone must not work.
12. Route wiring: `POST /login` → loginUser (public); `POST /logout`, `POST /change-password`, `GET /current-user`, `PATCH /update-account`, `PATCH /avatar`, `PATCH /cover-image`, `GET /c/:username`, `GET /history` → `verifyJWT` then controller; `POST /refresh-token` → refreshAccessToken (no verifyJWT). Mount under `/api/v1/users` in app.js.

## Placeholders
| Name | Meaning | Example |
|---|---|---|
| {{PROJECT_NAME}} | Project/app name | `chai-backend` |
| {{ACCESS_TOKEN_SECRET}} | Secret signing access tokens | long random string (env only) |
| {{REFRESH_TOKEN_SECRET}} | Secret signing refresh tokens (distinct from access) | long random string (env only) |

## Data model
Uses the existing User model (see depends_on prompt): `refreshToken` String field, `generateAccessToken()` signs `{_id, email, username, fullName}` with ACCESS_TOKEN_SECRET/EXPIRY, `generateRefreshToken()` signs `{_id}` with REFRESH_TOKEN_SECRET/EXPIRY, `isPasswordCorrect(password)` bcrypt compare. Password hashed by pre-save hook. Never return password/refreshToken in replies.

## Configuration
Env names only (values in local `.env`, never committed): `ACCESS_TOKEN_SECRET`, `ACCESS_TOKEN_EXPIRY`, `REFRESH_TOKEN_SECRET`, `REFRESH_TOKEN_EXPIRY`. Cookie options `{ httpOnly: true, secure: true }`; consider `sameSite` and `maxAge` aligned with token expiry (upgrade).

## Files to create (exact paths, in this order)
1. `src/controllers/user.controller.js` (extend): internal `generateAccessAndRefereshTokens`, `loginUser`, `logoutUser`, `refreshAccessToken`; export all.
2. `src/middlewares/auth.middleware.js` (create): `verifyJWT` as above; export.
3. `src/routes/user.routes.js` (extend): import controllers + verifyJWT; wire routes per rule 12.
4. `src/app.js` (modify): mount user router under `/api/v1/users`; ensure `cookie-parser` middleware is registered before routes that read cookies.

## Specification
- Login request contract: JSON body `{email?, username?, password}`; at least one of email/username required.
- Error contract (thrown ApiError → central error formatter): 400 no identifier; 404 user not found; 401 invalid credentials / invalid or missing tokens; 500 token-generation failure.
- Success contract login: HTTP 200, two httpOnly+secure cookies + body `{user (no password/refreshToken), accessToken, refreshToken}`, message "User logged In Successfully".
- Success contract refresh: HTTP 200, two refreshed cookies + body `{accessToken, refreshToken: newRefreshToken}`, message "Access token refreshed".
- Success contract logout: HTTP 200, cookies cleared, `{}` data, message "User logged Out".
- Order guarantees: identify → find → verify password → generate → store refreshToken → reply. Refresh: read → verify → find → match → rotate → reply.

## Sample code (minimal, commented)
TEACHER (repo final, `src/controllers/user.controller.js`):
```js
const generateAccessAndRefereshTokens = async(userId) =>{
    try {
        const user = await User.findById(userId)
        const accessToken = user.generateAccessToken()
        const refreshToken = user.generateRefreshToken()
        user.refreshToken = refreshToken
        await user.save({ validateBeforeSave: false })
        return {accessToken, refreshToken}
    } catch (error) {
        throw new ApiError(500, "Something went wrong while generating referesh and access token")
    }
}

const loginUser = asyncHandler(async (req, res) =>{
    const {email, username, password} = req.body
    if (!username && !email) {
        throw new ApiError(400, "username or email is required")
    }
    const user = await User.findOne({$or: [{username}, {email}]})
    if (!user) {
        throw new ApiError(404, "User does not exist")
    }
    const isPasswordValid = await user.isPasswordCorrect(password)
    if (!isPasswordValid) {
        throw new ApiError(401, "Invalid user credentials")
    }
    const {accessToken, refreshToken} = await generateAccessAndRefereshTokens(user._id)
    const loggedInUser = await User.findById(user._id).select("-password -refreshToken")
    const options = { httpOnly: true, secure: true }
    return res.status(200)
        .cookie("accessToken", accessToken, options)
        .cookie("refreshToken", refreshToken, options)
        .json(new ApiResponse(200, {user: loggedInUser, accessToken, refreshToken}, "User logged In Successfully"))
})

const logoutUser = asyncHandler(async(req, res) => {
    await User.findByIdAndUpdate(req.user._id, { $unset: { refreshToken: 1 } }, { new: true })
    const options = { httpOnly: true, secure: true }
    return res.status(200).clearCookie("accessToken", options).clearCookie("refreshToken", options)
        .json(new ApiResponse(200, {}, "User logged Out"))
})

const refreshAccessToken = asyncHandler(async (req, res) => {
    const incomingRefreshToken = req.cookies.refreshToken || req.body.refreshToken
    if (!incomingRefreshToken) {
        throw new ApiError(401, "unauthorized request")
    }
    try {
        const decodedToken = jwt.verify(incomingRefreshToken, process.env.REFRESH_TOKEN_SECRET)
        const user = await User.findById(decodedToken?._id)
        if (!user) {
            throw new ApiError(401, "Invalid refresh token")
        }
        if (incomingRefreshToken !== user?.refreshToken) {
            throw new ApiError(401, "Refresh token is expired or used")
        }
        const options = { httpOnly: true, secure: true }
        const {accessToken, newRefreshToken} = await generateAccessAndRefereshTokens(user._id)
        return res.status(200)
            .cookie("accessToken", accessToken, options)
            .cookie("refreshToken", newRefreshToken, options)
            .json(new ApiResponse(200, {accessToken, refreshToken: newRefreshToken}, "Access token refreshed"))
    } catch (error) {
        throw new ApiError(401, error?.message || "Invalid refresh token")
    }
})
```
Why: each block implements one rule in order; the refresh endpoint deliberately skips `verifyJWT` (rule 11) because it self-authenticates via the refresh token.

UPGRADE (not taught): add `sameSite` and a cookie `maxAge` aligned with token expiry; rotate refresh tokens on every use and invalidate a user's token family on reuse detection (theft signal).

## Security
- Never return password (even hashed) or refreshToken in user data — `.select("-password -refreshToken")` is mandatory.
- Refresh token compared byte-for-byte against the DB copy; mismatch → 401 (replay/revocation protection).
- `httpOnly` cookies block frontend JS access; `secure` restricts to HTTPS.
- Separate secrets for access and refresh tokens; env names only, no real values.
- POST /refresh-token has no verifyJWT — do not add it (self-authenticating).

## Tests and acceptance checks
| Check | Command or request | Expected result |
|---|---|---|
| Login valid | POST JSON `{email, username, password}` | 200; two httpOnly+secure cookies; body user has no password/refreshToken; tokens echoed |
| Login no identifier | POST `{password}` only | 400 "username or email is required" |
| Login unknown user | POST not-registered email | 404 "User does not exist" |
| Login wrong password | POST valid email + wrong password | 401 "Invalid user credentials" |
| Protected route no token | GET /current-user without cookie/header | 401 "Unauthorized request" |
| Protected route valid | GET /current-user with access cookie | 200; req.user set; no secrets |
| Logout | POST /logout with cookies | 200; both cookies cleared; DB refreshToken removed |
| Refresh valid | POST /refresh-token with refresh cookie | 200; new cookies + `{accessToken, refreshToken: newRefreshToken}` |
| Refresh replay | POST /refresh-token with the OLD refresh token again | 401 "Refresh token is expired or used" (rotation) |
| Refresh garbage | POST /refresh-token with invalid token | 401 "Invalid refresh token", no crash |
| Stored secret | `.env` | contains ACCESS_TOKEN_SECRET / REFRESH_TOKEN_SECRET names only (values local) |

## Output format
Return, in order: (1) the TODO/step list as implemented; (2) file tree of created/modified files; (3) code file by file (controller, middleware, routes, app mount) with no TODOs; (4) how to test with Postman (JSON login body, cookie inspection, refresh replay); (5) test results for the table above; (6) limitations (incl. rotation upgrade).

## Forbidden shortcuts
- Comparing `req.body.password` to the stored hash in the controller (use `isPasswordCorrect`).
- Returning the raw user document (leaks password hash + refreshToken).
- Calling `generateAccessToken`/`generateRefreshToken` on the `User` model instead of the found user instance.
- Saving the user after setting refreshToken without `validateBeforeSave:false`.
- Adding `verifyJWT` to `/refresh-token`.
- Trusting a refresh token without comparing to `user.refreshToken`.
- Clearing cookies with different names/options than used to set them.
- Hard-coding real JWT secrets; using `ACCESS_TOKEN_SECRET` to verify refresh tokens.

## Limitations (honest)
- Check-then-rotate has a small race window; DB unique constraints plus token-family invalidation (upgrade) close it.
- Access/refresh expiry values come from env; not hard-coded here.
- Email-format/password-strength validation beyond presence is deliberately left to later work.
- This prompt covers auth only; registration (files, avatar) is the register prompt.
