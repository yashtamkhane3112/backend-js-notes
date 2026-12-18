# 11: How to upload file in backend (Multer)

- Source: https://www.youtube.com/watch?v=6KPXn2Ha0cM
- Transcript used: Hindi, original-language track (YouTube transcript panel, Hindi; yt-dlp code `hi-orig`)
- Repo files: `src/middlewares/multer.middleware.js`, `src/utils/cloudinary.js`, `src/routes/user.routes.js` (usage)
- Group: none
- Status: reviewed (R1 2026-12-17)

## 0. Revise card (read this first, 10 lines at most)
- Goal of this video in one line: Two-step upload — Multer saves the file temporarily to `public/temp`, then a Cloudinary util uploads it and deletes the temp copy.
- Use this when: any endpoint accepts files (register avatar, video publish) — inject upload as route middleware, never inside controllers.
- 5 key points:
 1. Files are not handled permanently on your server — third-party service (Cloudinary here) stores them; you store only the returned URL.
 2. Multer disk storage: destination `./public/temp`, filename `file.originalname` (basic; unique names deferred).
 3. `uploadOnCloudinary(localFilePath)`: guard null → `uploader.upload(path, {resource_type: "auto"})` → unlink temp → return response; catch unlinks temp → return null.
 4. Cleanup happens on BOTH paths — temp files never linger after success or failure.
 5. Inject per-route: `upload.single("avatar")` or `upload.fields([{name, maxCount}...])` before the controller; login gets no upload middleware.
- The one thing people get wrong: Writing file-handling inside every controller instead of one reusable middleware + one util.

## 1. What the teacher taught (5 to 10 lines)
He frames file handling as ~90% backend-engineer work (the frontend only browses for a file and gives you a link), notes Express has no built-in upload capability, and that production files live on specialised third-party services rather than your own server. The strategy (the core lesson) is two steps: Multer receives the user's file onto temporary local storage (`public/temp`), then a Cloudinary utility uploads that local file and deletes the temp copy — keeping the temp copy first exists so a failed upload can be retried from the local file. He installs `cloudinary` and `multer` (choosing Multer over express-file-upload as the industry-standard pick), configures Cloudinary `v2` from env vars (`CLOUDINARY_CLOUD_NAME/API_KEY/API_SECRET`, names added to `.env.sample`), and builds `uploadOnCloudinary(localFilePath)`: null-guard returns null, `cloudinary.uploader.upload(localFilePath, { resource_type: "auto" })` awaited in try/catch, `fs.unlinkSync` temp cleanup on success (then return full response) and on failure (return null). He then writes the Multer middleware (`multer.diskStorage` with destination `./public/temp` and filename `file.originalname`, explicitly choosing disk over memory storage because large videos would fill RAM), acknowledging the same-name overwrite risk is acceptable for a tiny temp lifetime while unique naming is the known upgrade. Usage is previewed as route middleware (`upload.single("avatar")` docs example; final repo uses `upload.fields` for register) with the resulting local path passed to the util.

## 2. Concepts in simple words
| Term (Hindi term if used) | Simple meaning | Small example | Why it matters |
|---|---|---|---|
| File handling | Backend work of receiving, storing, forwarding files | package `multer` on the server | Frontend only picks a file; everything after is backend |
| Third-party storage | External service permanently stores the file | Cloudinary (AWS S3 same pattern) | Your server should not be the file warehouse |
| Multer | Express middleware that receives multipart uploads to disk/memory | `upload.single("avatar")` on a route | Without it Express cannot see uploaded files at all |
| Disk storage | Multer writes files to a folder on disk | `./public/temp` destination | Big videos would fill RAM under memory storage |
| Temp file | Short-lived local copy between Multer and the cloud upload | `public/temp/avatar.png` minutes later deleted | Enables retry + decouples intake from cloud upload |
| `originalname` | Filename the user uploaded, from Multer's file object | `file.originalname` used as stored name | Basic naming; collisions possible (known tradeoff) |
| Upload util | Reusable function: local path in, cloud response out | `uploadOnCloudinary(localFilePath)` | Same code serves avatar, cover, thumbnail, video |
| resource_type auto | Let Cloudinary detect image/video/raw from the file | `{ resource_type: "auto" }` | One code path for every file type |
| unlink | Remove a file's filesystem link (`fs.unlinkSync`) | Temp deleted after upload attempt | Cleanup on success *and* failure — no litter |
| Response URL | Public URL returned by the file service | `response.url` stored in MongoDB String field | The DB holds addresses, never bytes |
| Middleware injection | Attach upload capability only on routes that accept files | register: yes; login: never | "Meet me before you go" — checks/capture before the controller |

## 3. Where and why (what goes where)
- **`src/middlewares/multer.middleware.js`:** Multer disk-storage config + exported `upload` instance. Why a middleware file: any route can inject `upload.single/fields` before its controller; login (no files) simply omits it. Naming `*.middleware.js` is clarity convention (plain name would also work).
- **`src/utils/cloudinary.js`:** service config (env-driven) + `uploadOnCloudinary` util. Why utils (not services, his choice both acceptable): reusable method called from every file-accepting controller; same file carries over to future projects unchanged.
- **`public/temp/` (+`.gitkeep` from video 07):** Multer destination. Why this folder: created in setup exactly for this; temp copies land here, get uploaded, then unlinked — `.gitkeep` exists so the folder survives cloning.
- **Route injection points (final repo usage):** `src/routes/user.routes.js` line 15 imports `upload`; register (lines 21–33) uses `upload.fields([{name:"avatar",maxCount:1},{name:"coverImage",maxCount:1}])` before `registerUser`; avatar/cover updates (lines 44–45) use `upload.single(...)` after `verifyJWT`. Why middleware position: files must be on disk before the controller runs.
- **Env vars:** `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` — names in `.env.sample`, values only in local `.env`/platform env; changing env requires server restart.
- **DB fields receiving URLs:** User.avatar/coverImage, Video.videoFile/thumbnail (video 10 models) — the util's `response.url` is what controllers persist.

## 4. Request flow (only if the video has a request path)
`Client (multipart form) -> Multer middleware -> Controller -> uploadOnCloudinary -> Cloudinary -> DB URL` — register example (repo final route):

| # | Step | File path | Lines (repo main) | What happens | Data in -> data out |
|---|---|---|---|---|---|
| 1 | Client submits multipart form | n/a | n/a | Browser/Postman sends fields + avatar/cover files | multipart -> request |
| 2 | Multer parses + stores temp files | `src/middlewares/multer.middleware.js` | 3–15 | diskStorage writes to `./public/temp/<originalname>` | files -> local paths on disk |
| 3 | Route injects upload middleware | `src/routes/user.routes.js` | 21–33 | `upload.fields([avatar×1, coverImage×1])` runs before controller | req.files -> populated |
| 4 | Controller takes local path | `src/controllers/user.controller.js` (video 14) | (registerUser, later video) | Reads `req.files.avatar[0].path` etc. | req.files -> localFilePath |
| 5 | Util uploads temp to Cloudinary | `src/utils/cloudinary.js` | 11–27 | `uploader.upload(path, {resource_type:"auto"})`, unlink temp, return response | local path -> response{url,...} |
| 6 | Controller persists URL | models (video 10) | — | Stores `response.url` in avatar/coverImage fields | url -> DB document |

## 5. Code walkthrough
**File:** `src/utils/cloudinary.js` (lines 1 to 31)
```js
import {v2 as cloudinary} from "cloudinary"
import fs from "fs"


cloudinary.config({ 
  cloud_name: process.env.CLOUDINARY_CLOUD_NAME, 
  api_key: process.env.CLOUDINARY_API_KEY, 
  api_secret: process.env.CLOUDINARY_API_SECRET 
});

const uploadOnCloudinary = async (localFilePath) => {
    try {
        if (!localFilePath) return null
        //upload the file on cloudinary
        const response = await cloudinary.uploader.upload(localFilePath, {
            resource_type: "auto"
        })
        // file has been uploaded successfull
        //console.log("file is uploaded on cloudinary ", response.url);
        fs.unlinkSync(localFilePath)
        return response;

    } catch (error) {
        fs.unlinkSync(localFilePath) // remove the locally saved temporary file as the upload operation got failed
        return null;
    }
}



export {uploadOnCloudinary}
```
- Line 1: `v2 as cloudinary` alias — docs namespace renamed to a readable local name.
- Lines 5–9: config from env only (cloud name/key/secret are sensitive; names live in `.env.sample`, restart after env edits).
- Line 13: null guard — optional files (cover image) legitimately pass nothing; return null instead of throwing.
- Lines 15–17: `uploader.upload(localFilePath, { resource_type: "auto" })` — auto-detects image/video/raw so one util serves every file type; other options (public_id, folder, chunk size…) exist in docs but are unneeded here.
- Line 20: success cleanup — temp unlinked before returning the full response (callers pick `.url` or metadata like format/duration for videos).
- Lines 23–26: failure cleanup — temp unlinked too (no corrupt/leftover litter), return null so controllers branch on null instead of exceptions.
- Line 31: named export of the single method; file is reusable across projects as-is.
- What breaks if removed: unlink → temp folder fills with every upload forever; guard → optional-file calls crash; catch-unlink (see §8 caveat on missing-file case).

**File:** `src/middlewares/multer.middleware.js` (lines 1 to 15)
```js
import multer from "multer";

const storage = multer.diskStorage({
    destination: function (req, file, cb) {
      cb(null, "./public/temp")
    },
    filename: function (req, file, cb) {
      
      cb(null, file.originalname)
    }
  })
  
export const upload = multer({ 
    storage, 
})
```
- Lines 3–11: `diskStorage` (chosen over `memoryStorage` — whole files in RAM would fill memory on large videos, lines 217–218). `cb(null, value)` callback convention: first arg error slot (null = fine), second = destination/filename.
- Line 5: destination `./public/temp` — the folder from video 07 kept alive by `.gitkeep`, now earning its purpose.
- Line 9: `file.originalname` as stored name — simplest choice; collision risk (five files named alike overwrite) knowingly accepted for tiny temp lifetime, unique-name generation flagged as later tweak (lines 245–248).
- Lines 13–15: exported `upload` instance consumed as `upload.single(field)` / `upload.fields([...])` middleware at routes.
- What breaks if removed: no storage config → Multer has nowhere to put files and controller-side `req.file(s)` never happens.

## 6. Setup steps (numbered, each with a check)
1. Create Cloudinary account (free tier), open dashboard → Settings/API Keys to note cloud name, API key, API secret.
 Check: credentials visible in dashboard (values go to `.env` only, never committed or logged here).
2. Install packages: `npm i cloudinary multer`.
 Check: both in `package.json` dependencies (repo final: cloudinary ^1.41.0, multer ^1.4.5-lts.1).
3. `.env`: `CLOUDINARY_CLOUD_NAME=`, `CLOUDINARY_API_KEY=`, `CLOUDINARY_API_SECRET=` (real values locally); mirror names in `.env.sample`.
 Check: restart server after env edits; `git status` hides `.env`.
4. Ensure `public/temp/` exists with `.gitkeep`.
 Check: folder present after fresh clone paths (`public/temp/.gitkeep` tracked).
5. Create `src/utils/cloudinary.js` exactly as repo §5 (config from env, guard, upload auto, unlink both paths, return response/null).
 Check: file imports cleanly; probe with a missing path returns null without throwing (guard path).
6. Create `src/middlewares/multer.middleware.js` exactly as repo §5 (diskStorage → `./public/temp`, `file.originalname`).
 Check: file imports cleanly; no memory storage configured.
7. Wire a route: import `upload`, inject before controller — `upload.single("avatar")` for one file or `upload.fields([{name:"avatar",maxCount:1},{name:"coverImage",maxCount:1}])` for named multi-file (repo `user.routes.js` lines 21–33, 44–45).
 Check: multipart POST with a file → temp file appears in `public/temp/` during the request and is gone after util upload; controller receives `req.file(s)` local path.
8. Call util from controller with the local path; persist `response.url`; treat `null` response as upload failure (branch/throw ApiError in controller layer, video 14).
 Check: DB field contains `https://res.cloudinary.com/...` URL; temp folder empty afterwards.

## 7. Best practice
- TEACHER: Two-step temp-then-cloud flow (retryable local copy, production-standard); upload capability as injectable middleware + one reusable util (never per-controller file code); env-only service credentials; cleanup temp on both success and failure; `resource_type: "auto"` for type-agnostic uploads; disk storage for large files.
- UPGRADE: Bound the intake (the taught config has no limits at all):
  ```js
  // UPGRADE sample (concept): size cap + unique temp names on the same storage object
  const storage = multer.diskStorage({
    destination: (req, file, cb) => cb(null, "./public/temp"),
    filename: (req, file, cb) => cb(null, `${Date.now()}-${file.originalname}`),
  })
  export const upload = multer({ storage, limits: { fileSize: 5 * 1024 * 1024 } })
  ```
 Why: unbounded uploads exhaust disk/RAM, and `originalname` collisions overwrite in-flight temp files — the exact tradeoff the teacher flags (lines 245–248) but defers.

## 8. Gotchas and common mistakes
- Expecting Express to parse files natively: without Multer (or express-file-upload) `req.body` never contains files.
- Permanent storage on your own server (or Buffer in MongoDB): production pattern is temp-local → third-party → URL-in-DB.
- Hardcoding Cloudinary credentials in the util: env vars only; restart after env changes.
- Forgetting temp cleanup on one path: success-only cleanup litters failures; failure-only leaks overwrite temp after success. Repo catch also calls `fs.unlinkSync` unconditionally — if the upload failed *because the temp file itself is missing*, that unlink throws inside catch and masks the original error (guard with exists-check/`fs.rmSync(..., {force:true})` in hardened code).
- Same-name overwrites: `originalname` collisions (five "hitesh.png") clobber temp files — acceptable only because lifetime is seconds; unique naming is the known fix.
- Memory storage for videos: whole file buffered in RAM — disk storage is the taught default for large media.
- Injecting upload middleware on file-less routes (login): pointless parsing cost; inject only where files are expected.
- Retyping env var names (`CLOUDINARY_*`) from memory: copy exact names — typos cost debugging rounds (lines 131–134).
- Assuming the util throws on failure: it returns `null` — controllers must branch on null (`if (!avatar) throw...` pattern in video 14).

## 9. Production checklist
- [ ] `cloudinary` + `multer` installed; credentials only in `.env`/platform env (names in `.env.sample`)
- [ ] `public/temp/` exists (`.gitkeep` committed); Multer destination points there
- [ ] Util unlinks temp on success AND failure; returns null only for missing path/failure
- [ ] Only `response.url` (string) persisted in DB fields — no file bytes anywhere
- [ ] Routes inject `upload.single/fields` just before their controllers; file-less routes don't
- [ ] Temp folder verified empty after a full upload cycle (success and forced-failure runs)
- [ ] Follow-up hardening scheduled: file-size limits + unique temp names (see UPGRADE)

## 10. Revision questions (5, with answers)
1. Q: Why the two-step flow (Multer temp → Cloudinary) instead of uploading straight to Cloudinary?
 A: Production practice keeps a local copy first so a failed cloud upload can be retried from disk; direct streaming is possible but the two-step is the industry-standard setting he teaches (lines 77–85).
2. Q: What does `uploadOnCloudinary` return in each case (no path / success / failure)?
 A: Null immediately for no path; the full Cloudinary response (callers use `.url`) after unlinking temp on success; null after unlinking temp on failure (lines 148–184).
3. Q: Disk vs memory storage — why disk here?
 A: Memory storage holds the whole file in RAM; large videos would fill memory and cause problems. Disk storage writes to `public/temp` instead (lines 217–218).
4. Q: What is `file.originalname` and what is its known flaw?
 A: The filename the user uploaded, used as the temp stored name. Flaw: collisions — five files with the same name overwrite each other; tolerated only because temp lifetime is seconds, unique naming is the upgrade (lines 243–248).
5. Q: How does a route receive a file with this setup, e.g. register avatar+cover?
 A: Inject `upload.fields([{name:"avatar",maxCount:1},{name:"coverImage",maxCount:1}])` as middleware before the controller (repo `user.routes.js` lines 21–33); controller reads `req.files.avatar[0].path` and passes it to the util.

## 11. Timestamp index
| Time | Topic | Link |
|---|---|---|
| 00:00 | Diwali short-topic upload video begins | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=0s |
| 00:41 | File upload = ~90% backend work | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=41s |
| 01:23 | Express has no built-in upload; config needed | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=83s |
| 02:38 | Production secret: files live on third-party services | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=158s |
| 04:25 | Cloudinary intro (transforms, enterprise users) | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=265s |
| 05:52 | Two package choices: Multer vs express-file-upload | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=352s |
| 07:03 | Multer chosen (industry standard here) | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=423s |
| 08:45 | Cloudinary dashboard; install cloudinary + multer | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=525s |
| 09:18 | `v2` import + config from env values | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=558s |
| 10:14 | Two-step strategy (temp local → cloud → delete) | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=614s |
| 11:04 | Why temp copy enables retry (production practice) | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=664s |
| 12:14 | Util placement decision (utils/cloudinary.js) | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=734s |
| 12:47 | Util contract: local path in, upload + remove temp | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=767s |
| 14:00 | fs built-in + unlink concept (OS linking) | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=840s |
| 15:12 | "Delete file" searches land on unlink docs | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=912s |
| 16:07 | Config pasted; credentials → env vars | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=967s |
| 17:38 | Env names copied into sample; restart reminder | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=1058s |
| 18:42 | `uploadOnCloudinary(localFilePath)` async arrow | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=1122s |
| 19:41 | Null guard for missing local path | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=1181s |
| 20:42 | `uploader.upload` + `resource_type: "auto"` | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=1242s |
| 22:11 | Response handling (log fields; return full response) | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=1331s |
| 24:09 | Success unlink then return | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=1449s |
| 25:51 | Catch: unlink corrupt temp, return null; export | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=1551s |
| 26:38 | Multer middleware file created (naming convention) | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=1598s |
| 28:10 | Multer docs: single-upload shape read | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=1690s |
| 29:23 | Why middleware file (inject only where needed) | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=1763s |
| 30:56 | Disk vs memory storage decision | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=1856s |
| 32:04 | diskStorage destination `./public/temp` | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=1924s |
| 33:13 | filename = `file.originalname` (+ collision caveat) | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=1993s |
| 34:02 | Export `upload = multer({storage})`; local path returns | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=2042s |
| 35:53 | Setup-only moral: production setup takes real time | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=2153s |
| 37:04 | Close: register controller + Postman next | https://www.youtube.com/watch?v=6KPXn2Ha0cM&t=2224s |

## 12. DIFF / UNCLEAR / UNVERIFIED
- DIFF: Video teaches the util + middleware and previews `upload.single("avatar")` docs usage; final repo additionally uses `upload.fields` (register) and `upload.single` behind `verifyJWT` (avatar/cover updates) in `src/routes/user.routes.js` lines 21–45 — usage completes in videos 11 (setup) → 14/18 (controllers). Repo multer config has no `limits`/fileFilter (taught basic config only); §7 upgrade adds them. Repo catch-block `fs.unlinkSync` is unconditional — see §8 missing-file masking caveat. (Learner's pre-existing cloudinary prompt in their prompt repo is linked per ANALYSIS D6; this guide's prompt carries the repo util verbatim because video 11 itself teaches it line-by-line.)
- UNCLEAR: Enterprise/company names scrolled on Cloudinary homepage — not asserted. his old-training package versions on screen (cloudinary/multer latest at record time) vs repo pins (^1.41.0 / ^1.4.5-lts.1) — repo versions used in §6.
- UNVERIFIED (code only spoken, not in repo): none — both files verified against repo in §5 (lines from repo main). Cloudinary dashboard clicks are visual narration only.

## 13. Connects to
- Earlier notes this depends on: 06 (media-as-URL rule), 07 (`public/temp` + `.gitkeep`, utils/middlewares folders), 09 (`app.use` middleware concept), 10 (avatar/videoFile/thumbnail URL fields awaiting this pipeline).
- Later notes that use this: 14 (registerUser consumes `req.files` + this util), 18 (avatar/cover update controllers), 21 (video publish flow reuses the same pair).
- Prompt file(s) made from this: `prompts/file-handle/multer-upload-node-v1.md` (FULL), `prompts/file-handle/multer-upload-node-v1-short.md` (SHORT), `prompts/file-handle/multer-upload-neutral-v1.md` (NEUTRAL). Multer additions only; pairs with the learner's existing cloudinary prompt (external) per ANALYSIS D6.
