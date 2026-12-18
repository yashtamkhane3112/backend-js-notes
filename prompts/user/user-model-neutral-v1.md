---
name: user-model
version: 1.0
variant: neutral
stack: any (target set by {{TARGET_STACK}})
category: user
depends_on: []
source_videos: [10]
placeholders: [TARGET_STACK]
status: reviewed
last_reviewed: 2026-12-17
---

# User and media models with credential hashing and token minting: stack-neutral prompt

Copy everything below the line into any AI. Set {{TARGET_STACK}} (for example "Python + FastAPI + PostgreSQL" or "Java + Spring Boot + MySQL").

---

You are a senior backend engineer working in {{TARGET_STACK}}. Implement the pattern below using that stack's normal tools and conventions. The behaviour and rules are fixed; the syntax is yours to choose.

## Pattern in one paragraph
Accounts and uploaded media are modelled as persisted entities whose credentials and sessions are protected by automatic behaviour attached to the entity itself: passwords are hashed by the data layer immediately before saving — but only when the password actually changed — never stored in plain text, and verified by a compare operation at login. Signed bearer tokens prove identity: a short-lived access token carrying identity fields is presented by the client, while a long-lived refresh token (minimal payload, stored server-side so it can be checked and revoked) renews sessions. Media is referenced by URL from an external file service, statistics start at zero, and a visibility flag controls publication.

## Components and their responsibilities
| Component | Responsibility | Typical home in {{TARGET_STACK}} |
|---|---|---|
| Account entity | Identity fields, media URLs, watch history links, credential material | ORM entity/model in the target stack |
| Media entity | File URL, thumbnail URL, metadata, counters, visibility flag, owner link | ORM entity/model in the target stack |
| Password hasher | Transform plain passwords before persistence; verify candidates at login | Stack's standard password-hashing library |
| Token minter/verifier | Issue signed access/refresh tokens from the account record | Stack's standard signed-token library |
| Lifecycle hook | Run hashing automatically before save, guarded by change detection | ORM lifecycle callbacks/events |

## Data contract
Account: unique canonical username and email, display name, avatar URL (required), optional cover URL, watch-history links to media, hashed password, stored refresh token. Media: file URL and thumbnail URL (required), title/description, duration supplied by the upload service, view counter starting at zero, published flag defaulting to visible, owner link. Passwords and refresh tokens are server-side only and never returned to clients. Identifiers are auto-generated; links reference them.

## Flow (numbered, in order)
1. Registering: the account record is created with a plain password supplied by the caller.
2. Before persistence, the lifecycle hook checks whether the password field changed; if not, it passes the save through untouched; if yes, it replaces the value with its hash (standard cost factor) and continues.
3. Login: the stored hash is compared against the candidate password through the verifier; the result is a plain boolean.
4. On login success, two tokens are minted from the account record: a short-lived access token carrying identity fields, and a long-lived refresh token carrying only the account id.
5. The refresh token is stored on the account record; the access token is never stored.
6. Later requests present the access token as a bearer credential; when it expires, the stored refresh token is presented to mint a fresh pair.

## Rules (each with its reason)
1. Passwords are hashed by the data layer before save, never stored plain. Reason: database leaks must not expose usable credentials.
2. Hash only when the password field actually changed. Reason: unrelated edits (avatar, profile) must not re-hash an existing hash and lock the user out.
3. The hashing/verification behaviour is bound to the record itself so it can read its own fields. Reason: the logic needs the record context, which implicit-this constructs provide and closures do not.
4. Verification is compare-only; never decrypt or reverse the hash. Reason: one-way hashing has no decryption path — comparison is the designed check.
5. Token signing keys and lifetimes live in configuration, never in code. Reason: secrets differ per deployment and must rotate without redeploys of logic.
6. Access payloads may carry identity fields; refresh payloads carry only the account id. Reason: refresh cycles constantly and must stay minimal and cheap to validate.
7. Only the refresh token is persisted server-side. Reason: persistence is what makes rotation and revocation enforceable.
8. Media is referenced by URL from an external file service, never stored as binary in records. Reason: records stay light and files live where they belong.
9. Counters start at zero and visibility defaults deliberately (published unless stated). Reason: initial state must be explicit, not accidental.
10. Index for search only where searching actually happens. Reason: every index taxes writes and storage.

## How this was done in the original stack (for reference only)
Node, Express, Mongoose: `src/models/user.model.js` defined the account schema, a `pre("save")` async hook using a classic `function` (guarded by `this.isModified("password")`, hashing with `bcrypt.hash(this.password, 10)`, ending with `next()`), plus `schema.methods` — `isPasswordCorrect` via `bcrypt.compare`, and `generateAccessToken`/`generateRefreshToken` via `jwt.sign(payload, process.env.<...>_SECRET, { expiresIn: process.env.<...>_EXPIRY })` with the access payload holding `_id/email/username/fullName` and refresh holding only `_id`. `src/models/video.model.js` held the media fields with `owner` referencing `User` and injected the `mongoose-aggregate-paginate-v2` plugin for later aggregation listings. Map each piece to the nearest idea in {{TARGET_STACK}} and say where there is no equal — for example where lifecycle hooks are entity listeners, where token signing uses the stack's security library, or where pagination over aggregations is a repository concern instead of a model plugin.

## Acceptance checks (behaviour, not syntax)
| Request or action | Expected result |
|---|---|
| Create an account record with a plain password | Stored password value is a hash, never the plain text |
| Save the same record after changing only a profile field | Password value is byte-identical to before (no re-hash) |
| Verify with the correct password / a wrong one | True / false respectively, decided by comparison against the stored hash |
| Mint an access token from a record | Three-part signed token; payload shows the identity fields |
| Mint a refresh token | Signed token whose payload contains only the account id (plus standard claims) |
| Inspect persisted account fields | Refresh token present after login flow; access token nowhere in storage |
| Inspect media record defaults | View counter starts at zero; published flag carries the chosen default |

## Forbidden shortcuts
- Storing plain-text passwords, or hashing inside request handlers instead of the data layer.
- Re-hashing on every save regardless of what changed.
- Persisting short-lived access tokens as if they were session records.
- Putting secrets or rich profile data into refresh payloads.
- Short/demo signing secrets in any real environment; committing credential material.
- Storing media bytes inside records instead of URL references.

## Limitations (honest)
- This pattern covers credential storage and token minting only; login flows, cookie handling, refresh rotation, and revocation endpoints are separate layers built on these primitives.
- Richer access payloads trade staleness (profile changes mid-token-life) against fewer lookups — a deliberate per-project choice.
- Hashing cost factors are hardware-dependent defaults to re-measure, not universal constants.
