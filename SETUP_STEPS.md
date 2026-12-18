# SETUP_STEPS.md — ordered build guide (empty folder → finished project)

Build order follows the playlist (videos 01–25). Each step has a check: run this, expect that. Secrets appear only as `{{PLACEHOLDER}}` names.

## Video 01 — JavaScript backend roadmap (concept)
No build steps — roadmap/overview video (stack choice, learning path, what the series covers); no repo code written.
Check: none — no code to run.

## Video 02 — First server + production deploy demo

1. Install Node.js (recent LTS), verify.
   Check: `node -v` -> version printed; `npm -v` -> npm version printed.
2. Empty folder → `npm init` (step-by-step): name `chai-backend`, version `1.0.0`, entry `index.js`.
   Check: `package.json` created.
3. Add `"start": "node index.js"` under `scripts` in `package.json`; create `index.js` with a log line.
   Check: `npm run start` -> log line printed via `node index.js`.
4. Install Express.
   Check: `npm i express` -> `express` listed in `dependencies`.
5. Write routes: `GET /` → "Hello World", `GET /twitter`, `GET /login` (leading `/` mandatory), `app.listen(port, cb)`.
   Check: `npm run start` stays listening; `http://localhost:<port>/` -> Hello World. After edits, restart to see new routes.
6. Production-ready env: `npm i dotenv`; create `.env` with `PORT=3000`; load once at top (`dotenv.config()` in repo ESM style: `import dotenv` + `dotenv.config({path:'./.env'})`); listen on `process.env.PORT` (repo fallback: `|| 8000`).
   Check: server logs the `.env` port; no secret values in code.
7. Git: `.gitignore` containing `node_modules` and `.env`; `git init`, `git add .`, `git commit -m "first commit"`, `git branch -M main`, `git remote add origin <url>`, `git push`.
   Check: GitHub repo shows files; `.env` and `node_modules` absent.
8. Deploy platform (demo used DigitalOcean App Platform): source = GitHub repo + `main`, plan as needed, env var `PORT` set at app/component level, auto-deploy on push.
   Check: build logs end with listening message; live URL `/` responds.
9. Destroy the demo app after testing.
   Check: app gone from platform list (no billing).

## Video 03 — Frontend↔backend connection (CORS + proxy)

1. Backend demo in `backend/`: `npm init` with entry `server.js`; install Express; use ESM (`import`) and add `"type": "module"` to `package.json`.
   Check: `node server.js` starts without "import statement outside module" error.
2. Port pattern: `process.env.PORT || 3000`; routes `GET /` and `GET /api/jokes` sending a jokes array (`{id,title,content}`).
   Check: `http://localhost:3000/api/jokes` returns the JSON array; restart server after route edits.
3. Frontend in `frontend/`: `npm create vite@latest .` (React, JavaScript — dot keeps files in current folder), `npm install`, simplify `App.jsx` to an `<h1>`.
   Check: `npm run dev` serves page on `http://localhost:5173`.
4. Render state: `useState` jokes list via `map` with parentheses implicit return and `key={joke.id}`.
   Check: page shows jokes count (0 before fetch).
5. Install axios; fetch `/api/jokes` in `useEffect` with `.then(r => setJokes(r.data))` + `.catch`.
   Check: browser console shows CORS blocked error (expected pre-fix); confirm the call/payload code is correct.
6. Vite proxy: in `vite.config.js` add `server.proxy['/api'].target = 'http://localhost:3000'`; restart frontend dev server.
   Check: reload frontend → jokes render, no CORS error. (Config changes need restart.)
7. Production pattern (final repo): backend `npm i cors`, `app.use(cors({ origin: process.env.CORS_ORIGIN, credentials: true }))` before routes; set `CORS_ORIGIN` env var to deployed frontend origin. Never hardcode localhost origins or full backend URLs in frontend code; use relative `/api/v1/...` paths.
   Check: whitelisted origin succeeds with credentials; other origins blocked by browser.

## Video 04 — Taking backend to next level (concept)

No build steps — theory video framing production-grade backend (env-first, small dependency set, manual logic over packages). Read alongside video 07 setup steps.
Check: none — no code to run.

## Video 05 — Data modelling practice (method; final models in 10/19/23)

1. On paper/diagram first: list fields + formats + relations per entity (no DB choice yet). Registration fields decide storage; login only validates.
   Check: field list exists (e.g. User: username/email/password; Todo: content, complete, createdBy→User, subTodos[]→SubTodo).
2. Practice env (video used StackBlitz): create `models/` folder; install Mongoose only.
   Check: `npm i mongoose` -> dependency present (spelling: Mongoose).
3. Per model file write the invariant frame: import mongoose → schema (field objects: `type` first, then `required`/`unique`/`lowercase`/`default`) → export model with singular PascalCase name; add `{ timestamps: true }` as second schema argument.
   Check: files parse; model names consistent (`*.model.js` everywhere or nowhere — never mixed).
4. Relations: referenced-by field = `{ type: Schema.Types.ObjectId, ref: "<ExactModelName>" }`; many-links = array form `[ { type: Schema.Types.ObjectId, ref: "<ExactModelName>" } ]`.
   Check: every ObjectId field has a following `ref` line with the exact registered model name.

## Video 06 — Ecommerce + hospital modelling practice (pattern extension)

1. Ecommerce folder: independent first (User fields incl. unique/lowercase identifiers; Category `name` only), then Product (description/name required, price/stock Number default 0, category ref required, owner ref User, productImage URL String — never Buffer), then Order.
   Check: every ObjectId field followed by exact-name `ref` line (copy-pasted, not retyped).
2. Order sub-schema: file-local `orderItemSchema` (productId ref Product + quantity Number required, no timestamps/export); `orderItems: [orderItemSchema]`; address String required; status enum + default.
   Check: misspelled status value fails validation; new order defaults to PENDING.
3. Hospital folder: Patient (diagnosedWith/address/bloodGroup/gender-enum required, age Number, admittedIn ref Hospital), Doctor (salary Number, qualification String, experienceInYears default 0, worksInHospitals ref-array), Hospital (address lines, pincode String, specializedIn string array).
   Check: doctor array vs patient single ref shapes differ by cardinality; pincode type is String.

## Video 07 — Professional project setup (foundation)

1. `node -v` verify; empty folder `chai-backend`; `npm init` (name chai-backend, version 1.0.0, description, entry index.js for now, keywords javascript/backend/chai, author, ISC).
   Check: `package.json` created with those fields.
2. `README.md` (title + series description + links); `git init`; `git add .`; `git commit -m "start: add initial files for backend"`; `git branch -M main`.
   Check: `git branch --show-current` -> `main`.
3. Create public GitHub repo `chai-backend`; `git remote add origin <url>`; `git push -u origin main`.
   Check: files visible on GitHub after refresh.
4. `public/temp/` folder + empty `.gitkeep` inside (Git tracks files, not folders).
   Check: `git status` lists `public/temp/.gitkeep`.
5. `.gitignore` from Node generator template (must include `node_modules/` and `.env`/`.env.test`/`.env.production`); local `.env` (values) + committed `.env.sample` (names only).
   Check: `git status` hides `.env` and `node_modules`.
6. `src/` folder with `index.js`, `constants.js`; folders `controllers db middlewares models routes utils` (mkdir; `.gitkeep` where still empty).
   Check: local tree shows all folders; Git tracks them once files land.
7. `package.json`: `"type": "module"`; scripts dev (nodemon) — repo final: `"dev": "nodemon -r dotenv/config --experimental-json-modules src/index.js"`; install dev tools `npm i -D nodemon`, `npm i -D prettier`.
   Check: both under `devDependencies`; `npm run dev` boots src/index.js without module errors.
8. `.prettierrc` (singleQuote false, bracketSpacing true, tabWidth 2, trailingComma es5, semi true) + `.prettierignore` (`.env*`, `node_modules`, dist, editor settings); commit/push.
   Check: formatting rules travel with clone; `.env*` files untouched by formatter.

## Video 08 — Database connection (Atlas + Mongoose)

1. Atlas: create project + free (Shared) cluster; Database Access user (read/write any database); Network Access IP entry (production: backend machine IP only; allow-all temporary for testing, remove after).
   Check: cluster active; user + IP entry listed under Security.
2. Copy connection string (password is a placeholder — replace it only in local `.env`, remove trailing slash).
   Check: string has no trailing `/`; real password exists only in ignored `.env`.
3. `.env`: `PORT=8000`, `MONGODB_URI=<atlas string with real password, no trailing slash>`; mirror names in `.env.sample`.
   Check: `git status` hides `.env`.
4. `src/constants.js`: `export const DB_NAME = "videotube"`.
   Check: constant exported; imported with `.js` extension everywhere needed.
5. Install `mongoose express dotenv` (`npm i mongoose express dotenv`).
   Check: all three in `dependencies`.
6. `src/db/index.js`: async `connectDB` — try: `await mongoose.connect(\`${process.env.MONGODB_URI}/${DB_NAME}\`)`, store instance, log host; catch: log FAILED + error, `process.exit(1)`; default export.
   Check: file matches repo shape (15 lines).
7. `src/index.js`: dotenv import + `config({path:'./.env'})` at top; import `./db/index.js`; `connectDB().then(() => app.listen(process.env.PORT || 8000, ...))`.
   Check: `npm run dev` logs connected host, then listening.
8. Failure drill: break password in `.env`, restart.
   Check: `MONGODB connection FAILED` logged, process exits; restore password, restart → connected.

## Video 09 — App middleware stack + standard response/error utils

1. `src/app.js`: create Express app (`import express`, `const app = express()`, export `{ app }`); `src/index.js` boots via `connectDB().then(listen on process.env.PORT || 8000)`.
   Check: `npm run dev` logs DB connected then listening.
2. Install `cookie-parser cors` (`npm i cookie-parser cors`).
   Check: both in `package.json` dependencies.
3. Middleware in order: `app.use(cors({ origin: process.env.CORS_ORIGIN, credentials: true }))`; `express.json({limit:"16kb"})`; `express.urlencoded({extended:true, limit:"16kb"})`; `express.static("public")`; `cookieParser()`. Add `CORS_ORIGIN` name to `.env` (value local) + `.env.sample`.
   Check: configured origin passes, others blocked; oversized body rejected.
4. `src/utils/asyncHandler.js`: promise-form wrapper (`Promise.resolve(requestHandler(req,res,next)).catch(err => next(err))`); export `{ asyncHandler }`.
   Check: scratch probe — wrapped throwing handler forwards err to next/catch.
5. `src/utils/ApiError.js`: `class ApiError extends Error` — constructor(statusCode, message="Something went wrong", errors=[], stack=""), `super(message)`, data=null, success=false, errors, stack via captureStackTrace fallback; export.
   Check: probe `new ApiError(400,"All fields are required")` -> success:false, errors:[], stack present.
6. `src/utils/ApiResponse.js`: plain class constructor(statusCode, data, message="Success"), `success = statusCode < 400`; export.
   Check: 201 -> success:true; 404 -> success:false.
7. Register central error middleware LAST (repo main lacks it — see REVIEW R-019): 4-arg handler formatting ApiError fields, else generic 500.
   Check: route throwing ApiError(400) returns standard error JSON envelope.

## Video 10 — User + Video models (hooks, bcrypt, JWT, plugin)

1. Install `bcrypt jsonwebtoken mongoose-aggregate-paginate-v2` (core bcrypt chosen over bcryptjs).
   Check: all three in `package.json` dependencies.
2. `src/models/user.model.js`: schema fields (username/email unique+lowercase+trim, username+fullName indexed, avatar required URL, coverImage optional URL, watchHistory ref-array to Video, password required-with-message, refreshToken), timestamps; export `User`.
   Check: file parses; note repo line 19 `lowecase` spelling if copying — write `lowercase`.
3. Token env names in `.env.sample` (empty) + real long secrets in local `.env`: `ACCESS_TOKEN_SECRET/EXPIRY`, `REFRESH_TOKEN_SECRET/EXPIRY` (expiries like `1d`/`10d`).
   Check: `git status` hides `.env`.
4. Pre-save hook: `userSchema.pre("save", async function(next){ if(!this.isModified("password")) return next(); this.password = await bcrypt.hash(this.password,10); next(); })`.
   Check: profile-only save leaves password byte-identical; first save stores a `$2…` hash.
5. Methods: `isPasswordCorrect` (bcrypt.compare), `generateAccessToken` (payload _id/email/username/fullName), `generateRefreshToken` (payload _id only), secrets/expiries from env.
   Check: probe tokens decode to expected payloads; compare returns true/false correctly.
6. `src/models/video.model.js`: videoFile/thumbnail URL strings required, title/description required, duration Number required, views default 0, isPublished default true, owner ref User; `videoSchema.plugin(mongooseAggregatePaginate)` before export.
   Check: `typeof Video.aggregatePaginate === 'function'` on import probe; commit+push both models.

## Video 11 — File upload pipeline (Multer temp → Cloudinary)

1. Install `cloudinary multer`; set env names `CLOUDINARY_CLOUD_NAME/API_KEY/API_SECRET` (values in local `.env` only, names in `.env.sample`); restart server after env edits.
   Check: both packages in `dependencies` (repo: cloudinary ^1.41.0, multer ^1.4.5-lts.1).
2. Ensure `public/temp/` exists with `.gitkeep` (from video 07).
   Check: folder present; tracked via placeholder file.
3. `src/utils/cloudinary.js`: `import {v2 as cloudinary}`, fs import; `cloudinary.config({cloud_name, api_key, api_secret}` from env); `uploadOnCloudinary(localFilePath)` async: guard null → `uploader.upload(path,{resource_type:"auto"})` → unlink temp → return response; catch → unlink temp → return null; export.
   Check: probe with no path returns null; temp cleaned after real upload.
4. `src/middlewares/multer.middleware.js`: `multer.diskStorage` destination `./public/temp`, filename `file.originalname`; export `upload = multer({ storage })`.
   Check: multipart POST stages file in public/temp during request.
5. Wire routes: `upload.fields([{name:"avatar",maxCount:1},{name:"coverImage",maxCount:1}])` on register; `upload.single("avatar")`/`upload.single("coverImage")` on secured update routes (after verifyJWT in repo).
   Check: controller receives local paths via req.file(s); persisted DB value is the Cloudinary `response.url`; temp folder empty after cycle.

## Video 12 — HTTP crash course (concept)

No build steps — HTTP methods, status codes, headers, URL anatomy taught as concepts; no repo code written.
Check: none — no code to run.

## Video 13 — First endpoint wiring (stub) + live debugging

1. `src/controllers/user.controller.js`: import asyncHandler (with `.js`); stub `registerUser = asyncHandler(async (req,res) => res.status(200).json({message:"ok"}))`; `export { registerUser }`.
   Check: file parses.
2. `src/routes/user.routes.js`: `import { Router }`; `const router = Router()`; `router.route("/register").post(registerUser)`; `export default router`.
   Check: handler reference resolves (no crash on boot).
3. `src/app.js`: import userRouter; mount `app.use("/api/v1/users", userRouter)`.
   Check: `npm run dev` boots (DB + listening logs). Crash "router.post requires a callback" -> asyncHandler missing inner `return` (fix in utils, not controller).
4. Postman: POST `http://localhost:8000/api/v1/users/register`, Send.
   Check: 200 `{message:"ok"}`. GET same URL -> "Cannot GET" (expected method mismatch). Change message in code -> nodemon reload -> new text on resend.
5. Commit + push stub wiring.
   Check: GitHub shows controllers/routes; real register logic next video.

## Video 14 — Real register controller (algorithm → code)

1. Replace stub in `src/controllers/user.controller.js` with algorithm comment block (details → validate → exists → files → upload → create → strip → verify → reply).
   Check: comments present at top of registerUser.
2. Destructure `{fullName,email,username,password}` from `req.body`; probe via Postman raw JSON (double-quoted keys), console.log email.
   Check: email prints in terminal (request hangs until response exists — expected mid-build).
3. Route: import `upload`; `upload.fields([{name:"avatar",maxCount:1},{name:"coverImage",maxCount:1}])` before registerUser.
   Check: multipart request stages files; JSON-only probe still reaches controller.
4. Validation: `[fullName,email,username,password].some(f => f?.trim() === "")` -> `throw new ApiError(400,"All fields are required")` (import ApiError).
   Check: blank/missing field -> 400 standard error.
5. Duplicate probe: `await User.findOne({$or:[{username},{email}]})` (import User); hit -> `ApiError(409,...)`.
   Check: second registration same email -> 409, before any upload.
6. Paths: `avatarLocalPath = req.files?.avatar[0]?.path`; guarded cover path (Array.isArray + length); missing avatar -> ApiError(400 avatar required).
   Check: no-avatar multipart -> 400; coverless -> proceeds.
7. Uploads: `avatar = await uploadOnCloudinary(avatarLocalPath)`, cover if present; null avatar -> 400.
   Check: bad cloud secret -> 400, temp folder empty, no DB entry.
8. Create: `user = await User.create({fullName, avatar: avatar.url, coverImage: coverImage?.url || "", email, password, username: username.toLowerCase()})` (await compulsory; hook hashes).
   Check: Atlas doc exists with bcrypt-hashed password, watchHistory empty.
9. Verify+strip: `createdUser = await User.findById(user._id).select("-password -refreshToken")`; null -> ApiError(500).
   Check: fetched doc lacks password/refreshToken keys.
10. Reply: ensure ApiResponse exported; `return res.status(201).json(new ApiResponse(201, createdUser, "User registered Successfully"))` (prompt-standard matching statuses; repo ships envelope 200 — see notes DIFF).
    Check: Postman multipart happy path -> 201 envelope, safe user data; commit "add register controller" + push.

## Video 15 — Test register in Postman (debug + professional setup)

1. Postman POST `http://localhost:8000/api/v1/users/register`, Body form-data (files need it; raw JSON cannot send files).
   Check: form-data selected.
2. Enabled text rows fullName/email/password/username (tick ON) + File rows avatar/coverImage.
   Check: every row enabled; stale/unticked row silently drops value (bug #2 lesson).
3. Send; debug in order: false 409 on empty DB -> add missing `await` to `User.findOne`, restart, resend. `fullName is required` -> delete+recreate stale row, resend.
   Check: success envelope, Atlas doc (hashed password, URLs, timestamps), temp empty.
4. Cover-omitted drill: remove cover row -> expect crash pre-fix; apply classic guard `req.files && Array.isArray(req.files.coverImage) && length>0` before `[0].path`.
   Check: coverless registration succeeds with `coverImage: ""`.
5. Ensure `fs.unlinkSync(localFilePath)` on success path in cloudinary util (sync).
   Check: temp folder empty after success and failure.
6. Postman professionalise: Collection -> User folder -> Save Register request; Environment variable `server=http://localhost:8000/api/v1` bound to collection; URL `{{server}}/users/register`; Save Ctrl+S.
   Check: empty-body send -> "Avatar file is required"; refire valid -> success; refire duplicate -> 409.
7. Cleanup test DB rows + cloud media together; remove debug logs; commit "fix all register controller bugs" + push.
   Check: git status clean of temp files.

## Video 16 — Login, logout and auth middleware

1. Add `generateAccessAndRefereshTokens(userId)` helper to user.controller.js (internal, not exported, no asyncHandler).
   Check: findById, model generateAccessToken/RefreshToken, set user.refreshToken, await user.save({validateBeforeSave:false}), return {accessToken, refreshToken}.
2. Write loginUser: 400 if !username && !email; findOne({$or:[{username},{email}]}) -> 404 if null; user.isPasswordCorrect(password) -> 401 if false; helper(user._id); optional findById(...).select("-password -refreshToken"); res.cookie x2 {httpOnly:true, secure:true}; 200 ApiResponse({user, accessToken, refreshToken}).
   Check: Postman JSON login -> 200, two cookies, body user has no password/refreshToken.
3. Write logoutUser: findByIdAndUpdate(req.user._id, {$unset:{refreshToken:1}}, {new:true}); clearCookie x2; 200 "User logged Out".
   Check: cookies cleared; DB doc has no refreshToken field.
4. Create src/middlewares/auth.middleware.js verifyJWT: token from req.cookies?.accessToken or req.header("Authorization")?.replace("Bearer ",""); 401 if missing; jwt.verify(token, ACCESS_TOKEN_SECRET); findById(decodedToken._id).select("-password -refreshToken"); 401 if not found; req.user=user; next(); try/catch -> 401.
   Check: protected route no token -> 401; valid cookie -> reaches controller with req.user.
5. Wire user.routes.js: /login POST loginUser; /logout POST verifyJWT, logoutUser; /refresh-token POST refreshAccessToken; other secured routes with verifyJWT. Export logoutUser + refreshAccessToken from controller.
   Check: npm run dev boots; route references resolve (no "requires a callback").
6. Postman: login -> copy access token; hit /logout -> 200; re-hit protected route -> 401. Commit + push login/logout/auth-middleware.
   Check: GitHub shows changes; no secrets committed.

## Video 17 — Refresh token endpoint

1. Add refreshAccessToken to user.controller.js (export it): read req.cookies.refreshToken || req.body.refreshToken; 401 if missing; jwt.verify(token, REFRESH_TOKEN_SECRET); User.findById(decodedToken._id); 401 if null; match incomingRefreshToken !== user.refreshToken -> 401 "expired or used".
   Check: garbage/missing token -> 401, not a crash.
2. On match: await generateAccessAndRefereshTokens(user._id) (rotates refreshToken in DB).
   Check: old refresh token rejected after rotation.
3. Set both cookies {httpOnly:true, secure:true}; 200 ApiResponse({accessToken, refreshToken: newRefreshToken}, "Access token refreshed").
   Check: Postman gets new cookies + body.
4. Wire router.route("/refresh-token").post(refreshAccessToken) — NO verifyJWT.
   Check: works without an access token (self-authenticating).
5. Wrap verify/decode/match in try/catch -> 401. Commit + push refresh-token endpoint.
   Check: GitHub shows controller + route change; no secrets committed.

## Video 18 — Update controllers for user (password, profile, avatar, cover)

1. changeCurrentPassword: body {oldPassword, newPassword}; User.findById(req.user._id); user.isPasswordCorrect(oldPassword) -> 400 if false; user.password = newPassword; await user.save({validateBeforeSave:false}); 200 empty-data ApiResponse.
   Check: wrong old password -> 400; right -> stored hash changes; reply no user data.
2. getCurrentUser: return res.status(200).json(new ApiResponse(200, req.user, "User fetched successfully")).
   Check: GET with valid access cookie -> 200 user without password/refreshToken.
3. updateAccountDetails: body {fullName, email}; 400 if either missing; findByIdAndUpdate(req.user._id, {$set:{fullName, email}}, {new:true}).select("-password"); 200.
   Check: updated doc returned without password; DB reflects changes.
4. updateUserAvatar: route verifyJWT + upload.single("avatar"); controller req.file?.path -> 400 if missing; await uploadOnCloudinary -> 400 if no .url; findByIdAndUpdate({$set:{avatar: avatar.url}}, {new:true}).select("-password"); 200; remember return.
   Check: no file -> 400; valid image -> avatar URL stored; temp cleared.
5. updateUserCoverImage: same shape with upload.single("coverImage") + coverImage field.
   Check: cover URL stored; reply returned (no hang).
6. Export all five from controller; import + wire in user.routes.js (/change-password POST, /current-user GET, /update-account PATCH, /avatar PATCH, /cover-image PATCH) each with verifyJWT; image routes add upload.single.
   Check: npm run dev boots; route references resolve.
7. Postman (collection + {{server}} env from v15) test all five; commit "add user account management endpoints" + push.
   Check: GitHub shows changes; no secrets committed.

## Video 19 — Subscription model (scalable follow/unfollow)

1. Create `src/models/subscription.model.js`: `subscriber` (ObjectId, ref "User" — the one subscribing) + `channel` (ObjectId, ref "User" — the one being subscribed to), `{timestamps: true}`, export `Subscription`.
   Check: file parses; both fields ref exact model name "User"; `typeof Subscription` is a model.
2. Design rule: one document per subscribe action — never push subscriber IDs into an array on the User doc (millions of subscribers → size/update limits).
   Check: schema has no `subscribers` array; queries match on `channel` (channel's subscribers) vs `subscriber` (user's subscribed channels).
3. Commit + push "add subscription model".
   Check: GitHub shows src/models/subscription.model.js.

## Video 20 — Aggregation pipeline: channel profile (getUserChannelProfile)

1. In `src/controllers/user.controller.js` add `getUserChannelProfile` (asyncHandler): `$match {username: username?.trim()?.toLowerCase()}` → 400 `ApiError(400,"username is missing")` if blank.
   Check: blank/missing username -> 400.
2. Two `$lookup` stages from collection "subscriptions": subscribers (`localField "_id"`, `foreignField "channel"`, `as "subscribers"`) and subscribedTo (`localField "_id"`, `foreignField "subscriber"`, `as "subscribedTo"`).
   Check: Mongoose converts model `Subscription` → collection `subscriptions`; use that name in `from`.
3. `$addFields`: `subscribersCount: {$size:"$subscribers"}`, `channelsSubscribedToCount: {$size:"$subscribedTo"}`, `isSubscribed` via `$cond {if:{$in:[req.user?._id,"$subscribers.subscriber"]},then:true,else:false}`.
   Check: aggregate runs with a logged-in user; flag flips per viewer.
4. `$project` only frontend fields (fullName, username, subscribersCount, channelsSubscribedToCount, isSubscribed, avatar, coverImage, email); return `channel[0]` (aggregate returns an array); 404 if empty.
   Check: response excludes password/refreshToken/timestamps; missing username -> 404 "channel does not exists".
5. Route: `router.route("/c/:username").get(verifyJWT, getUserChannelProfile)` in `user.routes.js`.
   Check: npm run dev boots; route resolves.
6. Commit + push "add get user channel profile endpoint".
   Check: GitHub shows controller + route change; no secrets committed.

## Video 21 — Sub-pipeline: watch history + route wiring

1. `getWatchHistory` (asyncHandler): `$match {_id: new mongoose.Types.ObjectId(req.user._id)}` — string ids must be wrapped with `new`, or aggregation matches nothing.
   Check: probe with string id matches nothing; ObjectId form matches the user doc.
2. `$lookup from "videos"` localField "watchHistory" foreignField "_id" as "watchHistory", with nested `$lookup` inside (pipeline) from "users": localField "owner", foreignField "_id", sub-`$project {fullName:1,username:1,avatar:1}`, then `$addFields {owner:{$first:"$owner"}}`.
   Check: each history video carries a slim `owner` object, not the full user doc.
3. Return `user[0].watchHistory` with `ApiResponse(200, ..., "Watch history fetched successfully")`.
   Check: response is the videos array; temp/DB untouched.
4. Wire ALL user routes in `user.routes.js`, each secured with `verifyJWT` except `/login`, `/register`, `/refresh-token`; image routes add `upload.single(...)`. Routes: /change-password, /current-user, /update-account, /avatar, /cover-image, /c/:username, /history.
   Check: npm run dev boots; no "requires a callback" crashes.
5. Commit + push "add get watch history endpoint" + "add new routes for user controller".
   Check: GitHub shows full user routes file.

## Video 22 — Series summary (concept)

No build steps — bird's-eye recap of the whole stack; no new repo files.
Check: none — no code to run.

## Video 23 — More models: comment, like, playlist, tweet

1. Create four files in `src/models/`: `comment.model.js`, `like.model.js`, `playlist.model.js`, `tweet.model.js`.
2. Comment: `content` (String required), `video` (ObjectId ref Video), `owner` (ObjectId ref User), timestamps, `mongoose-aggregate-paginate-v2` plugin; export `Comment`.
3. Like: `video`/`comment`/`tweet` (optional ObjectId refs — one target per like), `likedBy` (ObjectId ref User), timestamps; export `Like`.
4. Playlist: `name` (required), `description` (required), `videos` (array of ObjectId ref Video), `owner` (ObjectId ref User), timestamps; export `Playlist`.
5. Tweet: `content` (required), `owner` (ObjectId ref User), timestamps; export `Tweet`.
   Check: all four files parse; refs use exact model names ("User"/"Video"/"Comment"/"Tweet").
6. Commit + push "add comment playlist tweet models".
   Check: GitHub shows four new model files. Controllers/routes for these are the learner's assignment — NOT built here (per rule).

## Video 24 — Build in public / open source (concept)

No build steps — assignment framing: learners fork the repo, write remaining TODO controllers themselves (video publish/get/update/delete/toggle, like, playlist, tweet, comment) and publish their forks; teacher accepts no PRs.
Check: none — no code to run.

## Video 25 — Backend series final video (concept)

No build steps — official wrap-up; real learning happens when you write the TODO controllers yourself.
Check: none — no code to run.

---
## End of build order

All guided videos (01–25) are covered: concepts-only videos (01, 04, 12, 22, 24, 25) have no build steps; every code video has a step list with a runnable check. Secrets appear only as `{{PLACEHOLDER}}` names.
