# 10: User and video model with hooks and JWT

- Source: https://www.youtube.com/watch?v=eWnZVUXMq8k
- Transcript used: Hindi, original-language track (YouTube transcript panel, Hindi; yt-dlp code `hi-orig`)
- Repo files: `src/models/user.model.js`, `src/models/video.model.js`
- Group: none
- Status: reviewed (R1 2026-12-17)

## 0. Revise card (read this first, 10 lines at most)
- Goal of this video in one line: Build the final User and Video Mongoose models — bcrypt pre-save hashing, password-check method, and JWT access/refresh token methods.
- Use this when: creating the account/video tables every later controller will use.
- 5 key points:
 1. Username/email unique+lowercase (+trim/index selectively); fullName indexed but not unique; avatar required URL, coverImage optional URL.
 2. `pre("save")` hook hashes password with bcrypt (10 rounds) — only when `isModified("password")`, using `function` so `this` is the document.
 3. `isPasswordCorrect(plain)` = `bcrypt.compare(plain, this.password)` → boolean promise for login.
 4. JWT = bearer token (header.payload.signature, secret-signed); access payload carries identity fields, refresh payload carries only `_id`.
 5. Access token is never stored; refresh token is stored on the User document; Video model gets the aggregate-paginate plugin for later pipelines.
- The one thing people get wrong: Hashing the password on every save (avatar edits silently re-hash the hash and break login).

## 1. What the teacher taught (5 to 10 lines)
With modelling practice behind them, he builds the project's two tightly-coupled models from the Eraser design: User and Video (other models — tweets, subscriptions, comments, playlists, likes — later). User fields: username/email (unique, lowercase, trimmed; username also indexed for search, email deliberately not), fullName (trimmed, indexed for name search, not unique), avatar (required Cloudinary URL string), coverImage (optional URL string), watchHistory (array of Video ObjectId refs), password (String with custom required message, hashed before save), refreshToken (String, stored). Video fields: videoFile/thumbnail URL strings (required), title/description (required), duration (Number from the upload service's response metadata, not user input), views (Number default 0), isPublished (Boolean default true flag), owner (ref User) — plus the `mongoose-aggregate-paginate-v2` plugin injected only here to power later aggregation pipelines. He then solves the password problem with a Mongoose pre-save hook (async `function(next)`, `bcrypt.hash(this.password, 10)`, guarded by `isModified("password")`), adds `isPasswordCorrect` via `schema.methods` using `bcrypt.compare`, explains JWT anatomy at jwt.io (header/payload/signature, secret makes tokens unique, bearer-token meaning), creates the four token env vars (access/refresh secret + expiry), and finishes with `generateAccessToken`/`generateRefreshToken` schema methods using `jwt.sign(payload, secret, {expiresIn})`.

## 2. Concepts in simple words
| Term (Hindi term if used) | Simple meaning | Small example | Why it matters |
|---|---|---|---|
| Hook | Code Mongoose runs automatically around an operation | `pre("save")` before saving | Password hashing happens with zero controller code |
| pre-save hook | Runs just before a document saves | Hash password only if modified | Prevents re-hashing on unrelated edits |
| `this` context | Inside `function` hooks/methods, `this` is the document | `this.password`, `this._id` | Arrow functions break this — never use them here |
| isModified | Checks whether a field changed on this document | `if (!this.isModified("password")) return next` | Guard against double-hashing |
| bcrypt hash | One-way scrambling of the password (salt rounds) | `bcrypt.hash(pw, 10)` | DB leaks never expose usable passwords |
| bcrypt compare | Check a plain password against the stored hash | `bcrypt.compare(plain, this.password)` → true/false | Login verification without decrypting |
| Salt rounds | Cost factor of hashing (10 in repo) | 8 or 10 seen; repo uses 10 | Higher = slower for attacker and you; tune deliberately |
| JWT | Signed token: header.payload.signature | Access token carries _id/email/username/fullName | Stateless login proof between client/server |
| Bearer token | Whoever presents the token is accepted | "Key" analogy — guard it | Loss = impersonation until expiry/revocation |
| Payload | Data embedded in the token | Refresh payload: only `_id` | Keep refresh payloads minimal (refreshed often) |
| Secret | Signing key making tokens unforgeable | `ACCESS_TOKEN_SECRET` env var | Without it anyone can mint tokens (algorithm is public) |
| Plugin | Reusable schema behaviour injected per-model | `videoSchema.plugin(aggregatePaginate)` | Aggregation pagination without per-query code |
| Index | DB search optimisation structure for a field | `index: true` on username/fullName only | Free speed for searched fields; indexing everything kills write performance |

## 3. Where and why (what goes where)
- **`src/models/user.model.js`:** accounts. Hooks/methods live here (not controllers) because every save path must hash and every login must compare, whoever triggers them. Fields per Eraser design (video 04 preview): identity (username/email/fullName), media URLs (avatar required, coverImage optional), watchHistory refs, password, refreshToken.
- **`src/models/video.model.js`:** videos. Media as URL strings (Cloudinary later, video 11) — never binary in DB. `owner` ref User because cards must show channel identity beside thumbnail/title. Plugin line lives in this file only — aggregation pagination is a video-listing need.
- **Env vars (`.env`, names in `.env.sample`):** `ACCESS_TOKEN_SECRET`, `ACCESS_TOKEN_EXPIRY`, `REFRESH_TOKEN_SECRET`, `REFRESH_TOKEN_EXPIRY`. Why env: secrets differ per deployment and must never be committed (values in repo sample are dummy examples — never copy as real secrets).
- **`schema.methods` (user.model.js):** `isPasswordCorrect`, `generateAccessToken`, `generateRefreshToken` injected as custom methods beside built-ins (save/updateOne/...). Why methods: call sites stay `user.isPasswordCorrect(pw)` / `user.generateAccessToken` with `this` = the loaded document.
- **Storage split:** refreshToken persisted on the user document; accessToken never persisted (lives in cookie/Authorization per video 16–17 design). Why: access tokens are short-lived bearer proofs; refresh tokens are the long-lived revocable credential whose server copy enables logout/rotation checks.

## 4. Request flow (only if the video has a request path)
N/A for an HTTP request — this video defines models/hooks/methods only. The internal save/login flows it enables:

| # | Step | File path | Lines (repo main) | What happens | Data in -> data out |
|---|---|---|---|---|---|
| 1 | Document save triggered (registration later) | `src/models/user.model.js` | 55–60 | `pre("save")` hook fires before persistence | user doc -> hook |
| 2 | Password-modified check | `src/models/user.model.js` | 56 | `if (!this.isModified("password")) return next` skips untouched saves | doc -> skip or hash |
| 3 | Hash + assign | `src/models/user.model.js` | 58 | `this.password = await bcrypt.hash(this.password, 10)` | plain pw -> hashed pw |
| 4 | Continue save | `src/models/user.model.js` | 59 | `next` releases the save to MongoDB | doc -> persisted |
| 5 | Login password check (later controller) | `src/models/user.model.js` | 62–64 | `bcrypt.compare(plain, this.password)` | plain + hash -> boolean |
| 6 | Token minting (later login) | `src/models/user.model.js` | 66–91 | `jwt.sign(payload, secret, {expiresIn})` per token type | doc fields -> signed JWT string |

## 5. Code walkthrough
**File:** `src/models/user.model.js` (lines 55 to 93)
```js
userSchema.pre("save", async function (next) {
    if(!this.isModified("password")) return next();

    this.password = await bcrypt.hash(this.password, 10)
    next()
})

userSchema.methods.isPasswordCorrect = async function(password){
    return await bcrypt.compare(password, this.password)
}

userSchema.methods.generateAccessToken = function(){
    return jwt.sign(
        {
            _id: this._id,
            email: this.email,
            username: this.username,
            fullName: this.fullName
        },
        process.env.ACCESS_TOKEN_SECRET,
        {
            expiresIn: process.env.ACCESS_TOKEN_EXPIRY
        }
    )
}
userSchema.methods.generateRefreshToken = function(){
    return jwt.sign(
        {
            _id: this._id,
            
        },
        process.env.REFRESH_TOKEN_SECRET,
        {
            expiresIn: process.env.REFRESH_TOKEN_EXPIRY
        }
    )
}
```
- Line 55: `pre("save", async function(next))` — plain `function` (not arrow) so `this` binds the document; async because hashing burns CPU time; `next` is the middleware flag that releases the save.
- Line 56: the guard he builds after intro-ing the double-hash bug (avatar edit → save → re-hash). Why return `next`: untouched password must pass through to persistence unchanged.
- Line 58: `bcrypt.hash(this.password, 10)` — 10 salt rounds (`8` also common; default exists). Bcrypt internally also stores salt/rounds in the hash string, which is why compare needs no side data.
- Lines 62–64: `isPasswordCorrect` — compare caller-supplied plain password against stored hash; returns the boolean promise directly. Why a method: `this.password` is already the hash.
- Lines 66–79: access token synchronous `jwt.sign` (no await needed — fast, no I/O); payload reads `this._id/email/username/fullName` (only `_id` is strictly necessary; richer payload is his choice, keeping payload-key names consistent with field names).
- Lines 80–91: refresh token identical shape with only `_id` (refreshed often, keep it lean), its own secret + longer expiry.
- What breaks if removed: hook guard → every profile save corrupts the password; arrow functions → `this` is undefined/wrong and hook silently does nothing useful; secret from code instead of env → committed credential.

**File:** `src/models/video.model.js` (lines 1 to 47)
```js
import mongoose, {Schema} from "mongoose";
import mongooseAggregatePaginate from "mongoose-aggregate-paginate-v2";

const videoSchema = new Schema(
    {
        videoFile: {
            type: String, //cloudinary url
            required: true
        },
        thumbnail: {
            type: String, //cloudinary url
            required: true
        },
        title: {
            type: String, 
            required: true
        },
        description: {
            type: String, 
            required: true
        },
        duration: {
            type: Number, 
            required: true
        },
        views: {
            type: Number, 
            default: 0
        },
        isPublished: {
            type: Boolean,
            default: true
        },
        owner: {
            type: Schema.Types.ObjectId,
            ref: "User"
        }

    }, 
    {
        timestamps: true
    }
)

videoSchema.plugin(mongooseAggregatePaginate)

export const Video = mongoose.model("Video", videoSchema)
```
- Lines 6–13: media fields are URL strings (Cloudinary response URLs, upload flow in video 11) — never stored bytes (video 06 rule applied).
- Lines 22–25: `duration` Number required — sourced from upload-service metadata response, not user-typed (lines 136–139).
- Lines 26–33: `views` starts 0 and increments later; `isPublished` defaults true (visible immediately — his deliberate choice).
- Line 45: plugin injection before model export — adds aggregate pagination helpers used by later listing pipelines (videos 20–21); only Video (and Comment in repo) carry it in final code.
- What breaks if removed: plugin → later `Video.aggregatePaginate` calls fail; URL-as-string → DB bloat if binaries were stored instead.

Field definitions (repo lines 5–53) were covered in video 05 notes §5, including the `lowecase` typo at line 19 (still present in repo main).

## 6. Setup steps (numbered, each with a check)
1. Install packages: `npm i bcrypt jsonwebtoken mongoose-aggregate-paginate-v2` (bcrypt core chosen over bcryptjs — §12).
 Check: all three in `package.json` dependencies (repo final: bcrypt ^5.1.1, jsonwebtoken ^9.0.2, mongoose-aggregate-paginate-v2 ^1.0.6).
2. Create `src/models/user.model.js` with the 3-line frame; add fields username/email/fullName/avatar/coverImage/watchHistory/password/refreshToken + `{timestamps: true}` per §5/repo (watch the repo's line-19 spelling if copying — use `lowercase`).
 Check: file parses; schema exports `User` model.
3. Add env names `ACCESS_TOKEN_SECRET`, `ACCESS_TOKEN_EXPIRY`, `REFRESH_TOKEN_SECRET`, `REFRESH_TOKEN_EXPIRY` to `.env.sample` (empty/dummy values) and real long random values to local `.env` only.
 Check: `git status` hides `.env`; sample contains the four names.
4. Add pre-save hook (§5 lines 55–60) with the isModified guard **first**.
 Check: scratch script — create user doc in memory, `await doc.validate`-style save-path probe (without DB, use a throwaway in-memory run only if available) or unit-probe hook logic: untouched password path calls `next` without hashing (verify by code path + later controller tests in video 14).
5. Add `schema.methods.isPasswordCorrect`, `generateAccessToken`, `generateRefreshToken` (§5).
 Check: scratch probe with a fake doc object: `generateAccessToken` returns a 3-part dotted string; decode payload shows `_id` (+email/username/fullName for access; only `_id` for refresh).
6. Create `src/models/video.model.js` per §5 incl. plugin line before export.
 Check: file parses; `Video.schema` has the plugin marker (aggregatePaginate statics exist after load — probe `typeof Video.aggregatePaginate === 'function'` in a scratch run with DB env present may require connection-free import only; model definition alone registers it).
7. Commit + push both model files.
 Check: GitHub repo shows `src/models/user.model.js` + `video.model.js`.

## 7. Best practice
- TEACHER: Passwords hashed in a guarded pre-save hook (never in controllers, never plain); login checks via a model method (`compare`); token minting as model methods with env secrets/expiries; minimal refresh payload (`_id` only) vs richer access payload; index only fields you actually search (username/fullName yes, email no); media as URLs from a third-party service.
- UPGRADE: Never log or return the password hash/refreshToken by accident — exclude them at query time (the repo's later controllers use `.select("-password -refreshToken")`; at schema level `select: false` on password is the belt-and-braces equivalent):
  ```js
  // UPGRADE sample (concept): keep hashes out of query results by default
  password: { type: String, required: [true, 'Password is required'], select: false }
  ```
 Why: one forgotten `.select` in any future controller then cannot leak credentials — defence in depth beyond the taught model (repo does not set `select:false`; controllers/selects handle it — see DIFF).

## 8. Gotchas and common mistakes
- Arrow functions in hooks/methods: no `this` document context — hook appears to run but manipulates the wrong thing. Always `function`.
- Missing isModified guard: saving any profile change re-hashes the hash; login permanently breaks.
- Forgetting `next` in the hook: save hangs forever.
- Storing the access token in the DB (teached split is opposite: only refresh token persists) — or trusting payload claims without verifying signature/expiry server-side (video 16 middleware).
- Weak/short token secrets (`123`, project name as shown in his sample-file demo): he explicitly/demo-warns to use long generated secrets in real `.env` (lines 295–307); sample values are placeholders only.
- Indexing every field: search speed bought with write/storage cost — index sparingly (username/fullName indexed, email deliberately not).
- Requiring coverImage: profile must work without it (required only on avatar).
- Treating JWT payload as secret/encrypted: payload is merely base64-encoded and readable by anyone; the *signature* (secret) is what prevents forgery — his jwt.io walkthrough simplifies this (see §12).
- bcrypt vs bcryptjs confusion: both API-compatible; mixing packages across a codebase for the same hashes is needless — pick core `bcrypt` here as the repo does.

## 9. Production checklist
- [ ] Passwords hashed pre-save with guard; plain text never persisted; compare via model method
- [ ] Access payload vs refresh payload shapes differ as taught (refresh: `_id` only)
- [ ] Four token env vars in `.env` (long random secrets) + names-only `.env.sample`
- [ ] Refresh token field present on User; access token never stored
- [ ] Plugin registered on Video schema before model export; indexes only where searched
- [ ] Media fields are URL strings (no Buffer/binary in schemas)
- [ ] Password/refreshToken excluded from API responses (select discipline in controllers)

## 10. Revision questions (5, with answers)
1. Q: Why must the pre-save hook use `function` instead of an arrow function?
 A: The hook needs `this` bound to the document being saved (fields like `this.password`). Arrow functions have no own `this`/context, so the manipulation would target the wrong object (lines 221–224).
2. Q: What bug does `if (!this.isModified("password")) return next` prevent?
 A: Re-hashing an already-hashed password on every unrelated save (e.g. avatar change), which would permanently break login. Hash only on first save or explicit password change (lines 237–253).
3. Q: How does login verify a password if only the hash is stored?
 A: `bcrypt.compare(plainFromUser, this.password)` — bcrypt recomputes with the salt embedded in the stored hash and returns true/false; exposed as `user.isPasswordCorrect(password)` (lines 266–279).
4. Q: What is a JWT bearer token, in his words?
 A: A signed token where whoever bears/presents it is accepted — like a key: guard it, because possession is proof until expiry (lines 282–286).
5. Q: Why is only the refresh token stored in the database?
 A: Design split taught here: access tokens are short-lived and not persisted; the long-lived refresh token is stored server-side so it can be checked/rotated/revoked (lines 309–315; lifecycle detailed in videos 16–17).

## 11. Timestamp index
| Time | Topic | Link |
|---|---|---|
| 00:00 | 333 comments/3 hours target; easy-after-modelling framing | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=0s |
| 00:50 | Today's scope: User + Video models, plugin, JWT, bcrypt | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=50s |
| 01:31 | Plugin preview: aggregation pipelines ahead | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=91s |
| 03:06 | Eraser design link; two tightly-coupled models chosen | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=186s |
| 04:01 | _id auto-generated (BSON homework note) | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=241s |
| 05:03 | Avatar/cover/video/thumbnail = third-party URL strings | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=303s |
| 06:36 | User boilerplate (destructured Schema, model export) | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=396s |
| 08:20 | username field (unique/lowercase/trim/index) | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=500s |
| 09:46 | email (no index) + fullName (index, not unique) | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=586s |
| 10:55 | avatar required URL (Cloudinary comment) | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=655s |
| 11:54 | coverImage optional; watchHistory ref-array | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=714s |
| 13:03 | Password challenge posed (never plain text) | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=783s |
| 13:45 | Custom required message form | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=825s |
| 15:12 | Video model boilerplate + timestamps habit | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=912s |
| 16:40 | videoFile/thumbnail URL fields (required) | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=1000s |
| 18:05 | duration from upload-service metadata | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=1085s |
| 19:29 | views default 0; isPublished flag default true | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=1169s |
| 20:48 | owner ref User (type + ref lines) | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=1248s |
| 22:18 | Aggregate-paginate plugin injection | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=1338s |
| 23:38 | bcrypt vs bcryptjs compared (core bcrypt chosen) | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=1418s |
| 25:29 | bcrypt purpose: hash passwords | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=1529s |
| 26:10 | JWT purpose + cryptography basis | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=1570s |
| 27:17 | Imports: jsonwebtoken + bcrypt | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=1637s |
| 28:31 | Hooks intro: pre-save encrypt before DB write | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=1711s |
| 29:57 | function not arrow (this context) + async + next | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=1797s |
| 31:05 | `bcrypt.hash(this.password, 10)` rounds explained | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=1865s |
| 32:39 | Double-hash bug + isModified guard | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=1959s |
| 34:01 | schema.methods: isPasswordCorrect via compare | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=2041s |
| 35:03 | Custom methods pattern (schema.methods object) | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=2103s |
| 36:14 | Bearer token meaning (key analogy) | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=2174s |
| 37:40 | JWT anatomy at jwt.io (header/payload/signature/secret) | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=2260s |
| 39:24 | Token env vars created (secrets + expiries) | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=2364s |
| 40:11 | Expiry syntax (`1d`) + uppercase naming practice | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=2411s |
| 41:20 | Access short expiry vs refresh long expiry | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=2480s |
| 42:43 | generateAccessToken method (payload from this.*) | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=2563s |
| 43:58 | jwt.sign(payload, secret, {expiresIn}) anatomy | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=2638s |
| 46:40 | Refresh method: _id-only payload, copied pattern | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=2800s |
| 48:00 | Two models done; aggregation detail deferred | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=2880s |
| 48:39 | Push both models; comment target plea | https://www.youtube.com/watch?v=eWnZVUXMq8k&t=2919s |

## 12. DIFF / UNCLEAR / UNVERIFIED
- DIFF: (1) Repo `user.model.js` line 19 still has `lowecase: true` (misspelled, silently ignored) vs the taught `lowercase: true` — emails are not schema-lowercased in repo main (flagged in video 05 notes too; repo read-only). (2) Repo has no `select: false` on password; credential exclusion is done at query time in controllers (`.select("-password -refreshToken")`) — taught model in this video does not set it either; §7 upgrade is added guidance, labelled as such. (3) `package.json` `"main": "index.js"` (root) persists from init while boot uses `src/index.js` scripts — harmless leftover noted in video 07.
- UNCLEAR: JWT payload "encryption" framing at lines 197–201 simplifies: payload is base64url-encoded (readable), signature+secret provide integrity/authenticity — notes state the precise property and mark his phrasing simplified. Exact bcrypt rounds rationale beyond 8/10/defaults not detailed (line 235). `duration` metadata shape from Cloudinary response described generally (lines 136–139); exact response keys taught later with upload (video 11).
- UNVERIFIED (code only spoken, not in repo): none for the models/hooks/methods — all verified against repo files in §5 (lines from repo main). jwt.io screen details are visual narration only.

## 13. Connects to
- Earlier notes this depends on: 05 (field-object form, refs, timestamps), 06 (URL-not-Buffer media rule), 08 (env vars + DB_NAME constants), 09 (ApiError/ApiResponse shapes controllers will throw/return).
- Later notes that use this: 11 (Cloudinary uploads fill avatar/videoFile/thumbnail URL fields), 14 (registerUser hashes via this hook, login checks via isPasswordCorrect), 16–17 (verifyJWT + refresh flow use these token methods), 20–21 (aggregatePaginate plugin powers video listings).
- Prompt file(s) made from this: `prompts/user/user-model-node-v1.md` (FULL), `prompts/user/user-model-neutral-v1.md` (NEUTRAL).
