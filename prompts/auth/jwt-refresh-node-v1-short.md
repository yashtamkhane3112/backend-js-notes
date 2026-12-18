---
name: jwt-refresh
version: 1.0
variant: short
stack: Node.js (ESM) + Express + MongoDB (Mongoose)
category: auth
depends_on: [user/user-model-node-v1.md]
source_videos: [16, 17]
placeholders: [PROJECT_NAME, ACCESS_TOKEN_SECRET, REFRESH_TOKEN_SECRET]
status: reviewed
last_reviewed: 2026-12-17
---

# Login, logout and refresh-token (JWT auth): short prompt

Copy everything below the line into any AI. Replace the placeholder values.

---

Role: senior Node.js backend engineer.
Task: Build JWT auth for {{PROJECT_NAME}} — login, logout, refresh-token endpoints + `verifyJWT` middleware.
Stack: Node (ESM), Express, Mongoose (user model with bcrypt hook + token methods exists).
Placeholders: {{PROJECT_NAME}} = project name; {{ACCESS_TOKEN_SECRET}} / {{REFRESH_TOKEN_SECRET}} = long random strings (env only, distinct secrets).

Files to create (in order):
1. `src/controllers/user.controller.js` — internal `generateAccessAndRefereshTokens(userId)`, `loginUser`, `logoutUser`, `refreshAccessToken`; export all.
2. `src/middlewares/auth.middleware.js` — `verifyJWT`; export.
3. `src/routes/user.routes.js` — wire routes; mount under `/api/v1/users` in app.js; ensure cookie-parser registered.

Rules (8 at most, the ones that break things if ignored):
1. Write a TODO list before coding login: body → identifier present → find user → verify password → generate tokens → send tokens.
2. Login input: email **or** username + password; one `User.findOne({$or:[{username},{email}]})` handles both; 404 if not found.
3. Verify password via model method `user.isPasswordCorrect(password)` (bcrypt compare on the instance); 401 if invalid. Never compare hashes in the controller.
4. Tokens via `generateAccessAndRefereshTokens(user._id)`: `await user.save({validateBeforeSave:false})` after setting `user.refreshToken`; returns `{accessToken, refreshToken}`.
5. Login reply: HTTP 200 + two cookies `accessToken`/`refreshToken` `{httpOnly:true, secure:true}` + JSON body echoing tokens; user stripped via `.select("-password -refreshToken")`.
6. Logout: `findByIdAndUpdate(_id, {$unset:{refreshToken:1}})` + `clearCookie` both names with same options; 200.
7. `verifyJWT`: token from cookie `req.cookies?.accessToken` or `Authorization: Bearer` header; `jwt.verify(token, ACCESS_TOKEN_SECRET)`; `findById(decodedToken._id).select("-password -refreshToken")`; `req.user=user; next()`; try/catch → 401.
8. Refresh endpoint `POST /refresh-token` with **no** verifyJWT: read `req.cookies.refreshToken || req.body.refreshToken`; 401 if missing; `jwt.verify(..., REFRESH_TOKEN_SECRET)`; find user; **match** incoming token to `user.refreshToken` (401 if different); on match regenerate pair (rotates DB refreshToken), set both cookies, reply `{accessToken, refreshToken: newRefreshToken}`.

Acceptance checks:
- Valid login → 200, two httpOnly+secure cookies, safe user JSON; wrong/missing → 400/401/404
- Logout clears both cookies + DB refreshToken
- Protected route no token → 401; with cookie → 200
- Refresh valid → new pair; replay old refresh token → 401 (rotation); garbage → 401 no crash
- `.env` has secret names only; no real secrets committed

Do not:
- Return raw user doc; call token methods on the model instead of the instance; add verifyJWT to /refresh-token; trust refresh token without DB match; hard-code secrets

Full version: `prompts/auth/jwt-refresh-node-v1.md`
