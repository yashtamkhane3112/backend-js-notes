---
name: jwt-refresh
version: 1.0
variant: neutral
stack: any (target set by {{TARGET_STACK}})
category: auth
depends_on: [user/user-model-neutral-v1.md]
source_videos: [16, 17]
placeholders: [TARGET_STACK]
status: reviewed
last_reviewed: 2026-12-17
---

# JWT access + refresh token flow: stack-neutral prompt

Copy everything below the line into any AI. Set {{TARGET_STACK}} (for example "Python + FastAPI + PostgreSQL" or "Java + Spring Boot + MySQL").

---

You are a senior backend engineer working in {{TARGET_STACK}}. Implement the pattern below using that stack's normal tools and conventions. The behaviour and rules are fixed; the syntax is yours to choose.

## Pattern in one paragraph
Authentication issues a short-lived access token for each request and a long-lived refresh token stored server-side. Login verifies credentials (email OR username plus password), mints both tokens, persists the refresh token, and returns them as HTTP-only secure cookies plus a JSON body. Logout revokes the stored refresh token and clears the cookies. When the access token expires (401), a refresh endpoint re-verifies the refresh token against its stored copy, mints a new pair, rotates the stored refresh token, and re-sets the cookies. A reusable middleware verifies the access token (cookie or Bearer header) and attaches the verified user to the request for protected routes; the refresh endpoint authenticates itself and deliberately skips that middleware.

## Components and their responsibilities
| Component | Responsibility | Typical home in {{TARGET_STACK}} |
|---|---|---|
| Credential store | Holds users with hashed password and current refresh token | User model/repository |
| Token service | Signs/verifies JWTs with separate access & refresh secrets; generates token pairs | Auth/jwt service |
| Login handler | Validate input, find user ($or on email/username), verify password, issue tokens, set cookies + body | Auth controller/handler |
| Logout handler | Revoke refresh token in store, clear cookies | Auth controller/handler |
| Refresh handler | Re-verify refresh token, match vs stored, rotate pair, re-set cookies | Auth controller/handler (no access-token middleware) |
| Auth middleware | Verify access token (cookie or Bearer), attach user, pass control | Middleware/guard applied to protected routes |
| Cookie policy | httpOnly + secure (+ sameSite/maxAge aligned with expiry) | Framework response cookie API |

## Data contract
Input login: email or username (at least one) + password. Tokens: access JWT (short expiry, identifies user), refresh JWT (long expiry, stored server-side). Output: tokens as cookies and/or JSON body; user data returned without password/refresh-token material. Refresh output: new access + new refresh token (rotation).

## Flow (numbered, in order)
Login:
1. Extract credentials from the request body.
2. Reject if neither email nor username is present (client error).
3. Look up the user matching email OR username in one query; not found → client error (do not reveal which identifier).
4. Verify the submitted password against the stored hash via the store's own comparison method; invalid → client error.
5. Generate an access token and a refresh token; persist the refresh token to the user record.
6. Return both as httpOnly+secure cookies and in the JSON body, with the user minus credentials.

Logout:
7. Require a verified user (via access-token middleware).
8. Remove the stored refresh token; clear both cookies with the same names/options used to set them.

Refresh:
9. Read the refresh token from cookie or body; missing → client error.
10. Verify it with the refresh secret; decode to get the user id.
11. Find the user; not found → client error.
12. Compare the incoming token byte-for-byte to the stored refresh token; mismatch → client error ("expired or used").
13. On match, generate a new pair, store the new refresh token (rotation), re-set both cookies, return the new pair.

## Rules (each with its reason)
1. Login accepts email OR username, not both mandatory — one unified query. Reason: one code path covers both login styles.
2. Password verification lives with the credential store, never in the handler comparing hashes directly. Reason: one hashing rule protects every login path.
3. At least one identifier is required; do not reveal whether email or username was wrong. Reason: avoids user-enumeration leakage.
4. Refresh token is compared to the stored copy before any new tokens are issued. Reason: a signed but stolen token must not work alone.
5. Refresh tokens rotate on every successful refresh; the old value is invalidated. Reason: limits reuse of a leaked refresh token.
6. Tokens travel as httpOnly+secure cookies and/or JSON body; cookie names/options match between set and clear. Reason: browsers handle cookies; mobile clients read the body; mismatched clear options leave orphan cookies.
7. Access and refresh tokens use separate secrets. Reason: compromise of one does not compromise the other.
8. The refresh endpoint skips access-token middleware — it authenticates via the refresh token itself. Reason: middleware requiring an access token would block the flow meant to replace an expired one.

## How this was done in the original stack (for reference only)
Node, Express, Mongoose: `POST /api/v1/users/login` JSON body `{email?, username?, password}`; `findOne({$or:[{username},{email}]})`; `user.isPasswordCorrect(password)`; internal `generateAccessAndRefereshTokens(userId)` calls model methods `generateAccessToken()`/`generateRefreshToken()`, sets `user.refreshToken`, `user.save({validateBeforeSave:false})`; reply 200 with `res.cookie` x2 (`{httpOnly:true, secure:true}`) + JSON `{user, accessToken, refreshToken}`. Logout: `findByIdAndUpdate(_id, {$unset:{refreshToken:1}})` + `clearCookie` both. Middleware `verifyJWT`: token from `req.cookies?.accessToken` or `Authorization: Bearer` header; `jwt.verify(token, ACCESS_TOKEN_SECRET)`; `findById(decodedToken._id).select("-password -refreshToken")`; `req.user=user; next()`; try/catch → 401. Refresh: `POST /refresh-token` no middleware; `req.cookies.refreshToken || req.body.refreshToken`; `jwt.verify(..., REFRESH_TOKEN_SECRET)`; match vs `user.refreshToken`; regenerate pair. Env names: ACCESS_TOKEN_SECRET/EXPIRY, REFRESH_TOKEN_SECRET/EXPIRY (values local only). Map each piece to the nearest idea in {{TARGET_STACK}} and say where there is no equal.

## Acceptance checks (behaviour, not syntax)
| Request or action | Expected result |
|---|---|
| Valid login (email or username + password) | Client error/success per stack; safe user (no credentials); tokens as cookies and/or body |
| Login with neither identifier | Client error; nothing stored |
| Login with unknown identifier or wrong password | Client error; no account existence revealed |
| Protected route without valid access token | Client error (401 equivalent); request does not reach handler |
| Logout with valid session | Cookies cleared; stored refresh token removed; protected calls fail after |
| Refresh with valid stored token | New access + new refresh token; old refresh token rejected if re-used |
| Refresh with missing/invalid/non-matching token | Client error; no crash; no new tokens issued |
| Inspect replies | No password or refresh-token material in returned user data |

## Forbidden shortcuts
- Comparing submitted password to the stored hash in the handler.
- Returning the raw user record (leaks credentials).
- Issuing refresh tokens without comparing to the stored copy.
- Applying access-token middleware to the refresh endpoint.
- Clearing cookies with different names/options than used to set them.
- Using one secret for both access and refresh tokens; hard-coding real secrets.

## Limitations (honest)
- Check-then-rotate has a small race window; uniqueness constraints plus token-family invalidation (store all active refresh tokens per user and invalidate family on reuse) close it.
- Token expiry values come from configuration; not hard-coded here.
- This flow authenticates only; registration (including file/avatar handling) is a separate flow.
- Email format and password strength rules are deliberate later additions.
