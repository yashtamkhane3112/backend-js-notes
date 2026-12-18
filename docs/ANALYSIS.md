# ANALYSIS.md — Step 4 proposal (awaiting learner approval before Step 5)

Basis: `sources/transcripts/NN.clean.txt` (all 25 videos, Hindi original-language
captions recovered via the YouTube transcript panel — timedtext endpoint is
HTTP 429 from this machine) + `REPO_MAP.md` (`sources/repo`, branch main).
Variant rules: AGENTS.md §5 Step 4 — FULL for every code topic; SHORT only for
auth, file-handle, data-modelling, error-handling, aggregation, register;
NEUTRAL where the pattern transfers (skip purely Node-specific, e.g. project
setup details / nodemon); concept videos notes only. Prompt paths follow §8:
`prompts/<category>/<subject>-<variant>-v1.md`. Group prompts are written at
the LAST video of the group (Step 5).

| # | Video | Transcript | Repo files involved (REPO_MAP) | Group | Deliverables |
|---|---|---|---|---|---|
| 01 | Javascript Backend Roadmap | Hindi (hi-orig panel) | none — concept/overview | none | Notes only |
| 02 | How to deploy backend code in production | Hindi | `src/index.js` (PORT/listen) reference only; `.env.sample` names | none | **Notes only (decided — see D1)** |
| 03 | Connect frontend and backend (proxy and CORS) | Hindi | `src/app.js` (`cors({origin, credentials})`) | none | Notes + FULL `http-routing/cors-proxy-node-v1.md` + NEUTRAL `http-routing/cors-proxy-neutral-v1.md` |
| 04 | Taking backend to next level | Hindi | none — final-project screen overview (teacher: intro, not in final playlist) | none | Notes only |
| 05 | Data modelling for backend with mongoose | Hindi | `src/models/*.model.js` (ref/timestamp patterns; video's ecommerce examples ≠ repo videotube models — DIFF in notes) | data-modelling | Notes |
| 06 | Ecommerce and Hospital management data modelling | Hindi | `src/models/*.model.js` (patterns only; hospital/ecommerce schemas taught ≠ repo — DIFF) | data-modelling | Notes + FULL `data-modelling/data-modelling-node-v1.md` + SHORT `data-modelling/data-modelling-node-v1-short.md` + NEUTRAL `data-modelling/data-modelling-neutral-v1.md` |
| 07 | How to setup a professional backend project | Hindi | `package.json`, `src/app.js`, `src/index.js`, `src/constants.js`, `src/{routes,controllers,models,middlewares,utils,db}`, `public/temp/`, `.prettierrc` | none | Notes + FULL `project-setup/project-setup-node-v1.md` only (no SHORT, no NEUTRAL — D4) |
| 08 | Connect database in MERN with debugging | Hindi | `src/db/index.js`, `src/constants.js` (DB_NAME), `src/index.js` (dotenv, exit on fail) | none | Notes + FULL `database/db-connection-node-v1.md` + NEUTRAL `database/db-connection-neutral-v1.md` |
| 09 | Custom api response and error handling | Hindi | `src/utils/ApiError.js`, `src/utils/ApiResponse.js`, `src/utils/asyncHandler.js` | none | Notes + FULL `error-handling/api-response-error-node-v1.md` + SHORT `error-handling/api-response-error-node-v1-short.md` + NEUTRAL `error-handling/api-response-error-neutral-v1.md` |
| 10 | User and video model with hooks and JWT | Hindi | `src/models/user.model.js` (bcrypt pre-save, isPasswordCorrect, generateAccess/RefreshToken), `src/models/video.model.js` | none | Notes + FULL `user/user-model-node-v1.md` + NEUTRAL `user/user-model-neutral-v1.md` |
| 11 | How to upload file in backend (Multer) | Hindi | `src/middlewares/multer.middleware.js`, `public/temp/`; `src/utils/cloudinary.js` reference only | none | Notes + FULL `file-handle/multer-upload-node-v1.md` + SHORT `file-handle/multer-upload-node-v1-short.md` + NEUTRAL `file-handle/multer-upload-neutral-v1.md` — Multer additions only; depends_on learner's existing cloudinary prompt (external, link — D6) |
| 12 | HTTP crash course (methods, headers) | Hindi | none — concept (methods/headers/status) | none | Notes only |
| 13 | Router and controller with debugging | Hindi | `src/routes/user.routes.js`, `src/controllers/user.controller.js` | register | Notes |
| 14 | Logic building: Register controller | Hindi | `src/controllers/user.controller.js` (registerUser), `src/routes/user.routes.js` (upload.fields) | register | Notes + FULL `user/register-user-node-v1.md` + SHORT `user/register-user-node-v1-short.md` + NEUTRAL `user/register-user-neutral-v1.md` (category `user` — D7; depends_on user-model + multer-upload) |
| 15 | How to use Postman for backend | Hindi | none — tool workflow (endpoints in `src/routes/user.routes.js` used as examples) | none | Notes only |
| 16 | Access Refresh Token, Middleware and cookies | Hindi | `src/middlewares/auth.middleware.js` (verifyJWT), `src/controllers/user.controller.js` (login/logout) | auth | Notes |
| 17 | Access token and refresh token in Backend | Hindi | `src/models/user.model.js` (token methods), `src/controllers/user.controller.js` (refreshAccessToken, logoutUser, cookie options) | auth | Notes + FULL `auth/jwt-refresh-node-v1.md` + SHORT `auth/jwt-refresh-node-v1-short.md` + NEUTRAL `auth/jwt-refresh-neutral-v1.md` (depends_on user-model) |
| 18 | Writing update controllers for user | Hindi | `src/controllers/user.controller.js` (updateAccountDetails, updateUserAvatar/CoverImage, changeCurrentPassword, getCurrentUser), `src/routes/user.routes.js` — repo TODO "delete old image" is an assignment; prompt follows video only | none | Notes + FULL `user/user-update-node-v1.md` + NEUTRAL `user/user-update-neutral-v1.md` |
| 19 | Understand the subscription Schema | Hindi | `src/models/subscription.model.js` | aggregation | Notes |
| 20 | Learn MongoDB aggregation pipelines | Hindi | `src/controllers/user.controller.js` (getUserChannelProfile, getWatchHistory $lookup pipelines), `src/models/video.model.js` + `src/models/comment.model.js` (aggregate-paginate plugin) | aggregation | Notes |
| 21 | How to write sub pipelines and routes | Hindi | `src/routes/subscription.routes.js`, `src/controllers/subscription.controller.js` (verify finished vs TODO stub in Step 5 — DIFF risk), `src/models/subscription.model.js`. Dashboard controller TODOs are NOT in scope (not taught as finished routes) | aggregation | Notes + FULL `aggregation/aggregation-pipelines-node-v1.md` + SHORT `aggregation/aggregation-pipelines-node-v1-short.md` + NEUTRAL `aggregation/aggregation-pipelines-neutral-v1.md` |
| 22 | Summary of our Backend Series | Hindi | none — recap/concept | none | Notes only |
| 23 | MongoDB models for like, playlist and tweet | Hindi | `src/models/like.model.js`, `src/models/playlist.model.js`, `src/models/tweet.model.js`, `src/models/comment.model.js` (models only; their controllers are repo TODO assignments — not taught here) | none | Notes + FULL `data-modelling/more-models-node-v1.md` only |
| 24 | Build in public and open source | Hindi | none — concept | none | Notes only |
| 25 | Backend series Final Video | Hindi | none — closing/concept | none | Notes only |

Counts: notes ×25 · FULL prompts ×12 (03, 06, 07, 08, 09, 10, 11, 14, 17, 18, 21, 23) ·
SHORT ×6 (06, 09, 11, 14, 17, 21) · NEUTRAL ×10 (03, 06, 08, 09, 10, 11, 14, 17, 18, 21).

## Where I disagree with / decide beyond the §2 "Proposed output" column

- **D1 — Video 02 (was "prompt? decide"): NO prompt, notes only.** Transcript is a
  platform tour (Railway/Render/DigitalOcean pricing, ~lines 224–262) plus the
  PORT/env concept (~lines 186–209). No §8 category exists for deployment, and
  the reusable env/port rules are already captured by the 07 project-setup and
  08 database prompts. Platform click-steps are not reusable prompt logic.
- **D2 — Video 03 (was "prompt? decide"): YES prompt.** Concrete reusable config
  is taught (Vite proxy + `cors` package; repo `src/app.js` uses
  `origin: CORS_ORIGIN, credentials: true`) and the pattern transfers → FULL +
  NEUTRAL under `http-routing`. No SHORT (not a big-topic list entry).
- **D3 — Video 04: agree notes-only.** Transcript is a final-project screen
  overview; teacher states it is an intro not added to the final playlist.
  No discrete code topic (no helmet/rate-limit/etc. taught).
- **D4 — Video 07: agree prompt, variants clarified.** FULL only: NEUTRAL is
  explicitly excluded by the Step 4 rule (project-setup details/nodemon are
  Node-specific); SHORT excluded (not in big-topic list).
- **D5 — Videos 08, 10, 18, 23 (proposed just "prompt:"): variants specified
  per Step 4 rules** — 08 FULL+NEUTRAL, 10 FULL+NEUTRAL, 18 FULL+NEUTRAL,
  23 FULL only (specific schemas; general modelling patterns already in the
  06 NEUTRAL). None are big-list topics, so no SHORTs.
- **D6 — Video 11: agree, scope narrowed.** Do not rewrite the learner's
  existing cloudinary prompt (§2). The new prompt covers only what Multer
  adds (disk storage to `public/temp`, `upload.fields/single`, local-path
  handoff, cleanup) and links/depends on the existing cloudinary prompt.
- **D7 — Video 14 category:** §8 has no `register` category, so the register
  prompt sits under `user/` (`user/register-user-…`). SHORT still applies
  because Step 4 lists register among big topics.
- **D8 — Videos 05/06 flag (not a deliverable change):** the ecommerce/hospital
  schemas taught in the videos are NOT the repo's final (videotube) models.
  Step 5 notes must mark this DIFF; the data-modelling prompt stays
  domain-independent via placeholders.
- All other §2 proposed outputs stand unchanged.
