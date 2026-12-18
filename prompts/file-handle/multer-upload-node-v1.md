---
name: multer-upload
version: 1.0
variant: full
stack: Node.js (ESM) + Express + MongoDB (Mongoose)
category: file-handle
depends_on: []
source_videos: [11]
placeholders: [PROJECT_NAME, TEMP_DIR, SINGLE_FIELD, MULTI_FIELDS]
status: reviewed
last_reviewed: 2026-12-17
---

# File upload with Multer + Cloudinary: full prompt

How to use: copy everything below the line and paste it into any AI assistant. Replace the placeholder values (table below). Keep the logic identical.

Pairs with the learner's existing cloudinary prompt (external prompt repo, category `file-handle/cloudinary`) for advanced cloud features — this prompt covers the complete intake-to-cloud pipeline taught in the source video, including the repo's upload util verbatim; link the external prompt for transformations/enterprise options instead of duplicating them here.

---

You are a senior Node.js backend engineer. Build the two-step file-upload pipeline for {{PROJECT_NAME}} — Multer disk intake middleware plus a Cloudinary upload utility with guaranteed temp cleanup — following the fixed rules below. Do not redesign the logic. If a detail is unspecified, choose the safer option and say so.

## Non-negotiable rules
1. Two-step flow only: Multer stores the incoming file temporarily on local disk, then a util uploads that local file to the third-party service. Reason: a local copy first enables retry after a failed cloud upload — the production-standard setting.
2. Files are ultimately stored by the third-party service (Cloudinary here); the database stores only the returned URL string. Reason: your server is not a file warehouse, and binary in documents bloats the DB.
3. Upload capability is route middleware (`upload.single(...)` / `upload.fields([...])` injected before the controller), never file code inside controllers. Reason: only some endpoints accept files (register yes, login never), and one shared middleware serves all of them.
4. Temporary storage is disk storage under `{{TEMP_DIR}}` (repo: `./public/temp`), never memory storage for media uploads. Reason: whole-file RAM buffering fills memory on large videos.
5. `uploadOnCloudinary(localFilePath)` contract: no path → return `null` immediately; success → unlink temp, return the full cloud response; failure → unlink temp, return `null`. Reason: optional files legitimately pass nothing, and temp litter must never survive either path.
6. Upload with `resource_type: "auto"` so one util serves images, videos, PDFs and audio. Reason: the service auto-detects raw/image/video from the file.
7. Credentials come from env vars (`CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`) at config time; names in `.env.sample`, values only in `.env`/platform env; restart after env edits. Reason: secrets in code or git are permanent leaks.
8. Temp filename is `file.originalname` in the taught basic config. Reason: simplest correct choice for seconds-long temp lifetime (collision risk accepted — see upgrade).
9. The util is async with try/catch around the cloud call (network operation — the "another continent" rule). Reason: upload failures are expected operational events, handled by cleanup + null, not crashes.
10. Controllers must branch on a `null` util result (e.g. required avatar missing → typed 400 error) and persist only `response.url`. Reason: the util signals failure by null, not by throwing.

## Placeholders
| Name | Meaning | Example |
|---|---|---|
| {{PROJECT_NAME}} | Project/app name | `chai-backend` |
| {{TEMP_DIR}} | Local temp folder Multer writes into (must exist, kept in git with `.gitkeep`) | `./public/temp` |
| {{SINGLE_FIELD}} | Form field name for single-file routes | `avatar` |
| {{MULTI_FIELDS}} | Named fields for multi-file routes with per-field caps, as a fields list | `[{ name: "avatar", maxCount: 1 }, { name: "coverImage", maxCount: 1 }]` |

## Data model
No new collections. URL fields receiving this pipeline's output are Strings on existing models (User.avatar required, User.coverImage optional, Video.videoFile/thumbnail required). The util returns the full service response object (`url`, `format`, `bytes`, `duration` for videos, …) — persist `.url`; keep other metadata only if a feature needs it.

## Configuration
Env var NAMES only:
- `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` — required; missing values must fail loudly at startup/controllably at first upload attempt, never silently upload to a wrong/default account.
`.env.sample` lists the three names with empty values. Local `.env` is git-ignored; production values live in the platform's env settings.

## Files to create (exact paths, in this order)
1. `src/utils/cloudinary.js`: env config + `uploadOnCloudinary` util (Sample code, repo-verbatim shape).
2. `src/middlewares/multer.middleware.js`: diskStorage config + exported `upload` instance (Sample code).
3. `public/temp/.gitkeep`: empty placeholder so the temp folder survives cloning (Multer creates files there at runtime; folder must pre-exist).
4. Route wiring (in the routes file you are given / creating): import `upload`; inject `upload.single("{{SINGLE_FIELD}}")` or `upload.fields({{MULTI_FIELDS}})` before controllers on file-accepting routes only.
Packages: `npm i cloudinary multer` (repo-final pins: cloudinary ^1.41.0, multer ^1.4.5-lts.1 — state versions you install).

## Specification
- Multer storage: `multer.diskStorage({ destination(req,file,cb){ cb(null, "{{TEMP_DIR}}") }, filename(req,file,cb){ cb(null, file.originalname) } })`; export `const upload = multer({ storage })`.
- Single-file routes: controller reads the local path from `req.file.path`. Multi-file routes: `req.files["{{SINGLE_FIELD}}"][0].path` per field (fields absent when not sent — guard before indexing).
- Util contract (exact): async `(localFilePath)`; falsy path → `null`; try: `await cloudinary.uploader.upload(localFilePath, { resource_type: "auto" })` → `fs.unlinkSync(localFilePath)` → return response; catch: `fs.unlinkSync(localFilePath)` → return `null`. (Hardening note: if the failure reason is a missing temp file, unlinking inside catch can itself throw — the upgrade sample guards this; the taught form is shown as-is.)
- Config: `cloudinary.config({ cloud_name: process.env.CLOUDINARY_CLOUD_NAME, api_key: process.env.CLOUDINARY_API_KEY, api_secret: process.env.CLOUDINARY_API_SECRET })` with `import { v2 as cloudinary } from "cloudinary"` and `import fs from "fs"` (built-in, no install).
- After upload, controllers persist `response.url` (String) — never the local path, never bytes.

## Sample code (minimal, commented)
TEACHER (repo final util, `src/utils/cloudinary.js`):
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
        const response = await cloudinary.uploader.upload(localFilePath, {
            resource_type: "auto"
        })
        fs.unlinkSync(localFilePath)
        return response;
    } catch (error) {
        fs.unlinkSync(localFilePath) // remove the locally saved temporary file as the upload operation got failed
        return null;
    }
}

export {uploadOnCloudinary}
```
Why: one reusable method for every file type; cleanup on both paths keeps the temp folder stateless; full response returned so callers can take `.url` (and duration metadata for videos).

TEACHER (repo final middleware, `src/middlewares/multer.middleware.js`):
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
Why: disk over memory for large media; `cb(null, value)` is the storage callback contract (error slot first); originalname keeps the basic config honest about its collision tradeoff.

TEACHER (repo route injection, `src/routes/user.routes.js`):
```js
router.route("/register").post(
    upload.fields([
        { name: "avatar", maxCount: 1 },
        { name: "coverImage", maxCount: 1 }
    ]),
    registerUser
)
router.route("/avatar").patch(verifyJWT, upload.single("avatar"), updateUserAvatar)
```
Why: middleware runs before the controller, so `req.file(s)` paths exist when the controller code starts; auth middleware precedes upload on secured routes.

UPGRADE (intake hardening, not in video): size limits + unique temp names + failure-safe unlink:
```js
const storage = multer.diskStorage({
  destination: (req, file, cb) => cb(null, "./public/temp"),
  filename: (req, file, cb) => cb(null, `${Date.now()}-${file.originalname}`),
})
export const upload = multer({ storage, limits: { fileSize: 5 * 1024 * 1024 } })
```
Why: unbounded intakes exhaust disk, and original-name collisions overwrite in-flight temp files — the two tradeoffs the video names but defers.

## Security
- Credentials only via env; never log the config object or full signed URLs beyond the public `response.url` you intentionally persist.
- Treat every uploaded file as untrusted: temp-land it, virus/type checks belong to a later hardening layer — do not store/execute uploads from the temp folder (it is never served as-is in this design except static-public misuse — keep temp unrouted).
- `resource_type: "auto"` accepts any type: if an endpoint must accept only images, enforce mimetype checks in the multer `fileFilter` (upgrade layer) rather than trusting the client.

## Tests and acceptance checks
| Check | Command or request | Expected result |
|---|---|---|
| Single upload happy path | Multipart POST to a `upload.single("{{SINGLE_FIELD}}")` route with one file (Postman/curl `-F`) | File appears in `{{TEMP_DIR}}` during request; controller receives a local path; cloud response URL persisted; temp folder empty afterwards |
| Multi-field route | POST both fields of {{MULTI_FIELDS}} | Both local paths available to controller; both temps cleaned after util calls |
| Missing optional file | POST without the optional field | Util called with undefined path returns null; controller branches (no crash) |
| Forced cloud failure | Wrong `CLOUDINARY_API_SECRET` in env, restart, upload | Util returns null; temp file removed (folder empty); controller surfaces its upload-failure error |
| No-file route untouched | POST login-style route without upload middleware | Works exactly as before (middleware absence is safe) |
| Env hygiene | `git status` + search committed files | `.env` ignored; only the three `CLOUDINARY_*` names in `.env.sample`; no secret values anywhere |

## Output format
Return, in order: (1) pipeline summary (strategy + why two-step); (2) file tree; (3) code file by file (`src/utils/cloudinary.js`, `src/middlewares/multer.middleware.js`, route wiring, `.env.sample` additions) with no TODOs; (4) install commands + env names to set; (5) test results for the table above incl. temp-folder cleanliness; (6) limitations (incl. whether you shipped the UPGRADE hardening or the taught basic config).

## Forbidden shortcuts
- Writing upload handling inside every controller instead of shared middleware + util.
- Storing file bytes in the database or permanently on your own server.
- Skipping temp cleanup on either success or failure paths.
- Hardcoding cloud credentials or committing `.env`.
- Memory storage for large media uploads.
- Serving/executing files directly from the temp intake folder.
- Ignoring a `null` util result in controllers (silent broken uploads).

## Limitations (honest)
- Taught config has no size/type limits and uses `originalname` (collision-prone) — flagged upgrades, not defaults, here.
- This covers intake + cloud forwarding only; image transformations, signed uploads, and enterprise bucket management belong to the linked cloudinary prompt.
- Retry-from-temp is a design benefit: an actual retry policy (attempts/backoff in controllers) is application logic beyond this util.
- The catch-path unconditional unlink can mask the root error if the temp file itself is missing; hardened code guards existence before unlinking.
