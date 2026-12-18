---
name: multer-upload
version: 1.0
variant: short
stack: Node.js (ESM) + Express + MongoDB (Mongoose)
category: file-handle
depends_on: []
source_videos: [11]
placeholders: [PROJECT_NAME, TEMP_DIR, SINGLE_FIELD]
status: reviewed
last_reviewed: 2026-12-17
---

# File upload with Multer + Cloudinary: short prompt

Copy everything below the line into any AI. Replace the placeholder values.

---

Role: senior Node.js backend engineer.
Task: Add the two-step upload pipeline to {{PROJECT_NAME}} — Multer temp intake middleware + Cloudinary util with guaranteed cleanup.
Stack: Node (ESM), Express, Mongoose, multer, cloudinary.
Placeholders: {{PROJECT_NAME}} = project name, {{TEMP_DIR}} = temp folder (e.g. `./public/temp`), {{SINGLE_FIELD}} = single-file form field (e.g. `avatar`).

Files to create (in order):
1. `src/utils/cloudinary.js` — env config + `uploadOnCloudinary(localFilePath)`
2. `src/middlewares/multer.middleware.js` — diskStorage + exported `upload`
3. `public/temp/.gitkeep` — empty placeholder keeping the temp folder in git
4. Route wiring — `upload.single("{{SINGLE_FIELD}}")` / `upload.fields([...])` before controllers on file routes only

Rules (8 at most, the ones that break things if ignored):
1. Two-step only: Multer → temp on disk → util uploads temp to cloud → unlink temp. Reason: local copy enables retry after cloud failure.
2. DB stores only `response.url` (String). Reason: bytes in DB / permanent files on your server are the wrong warehouse.
3. Util contract: no path → return null; success → unlink + return full response; failure → unlink + return null. Reason: optional files pass nothing; temp litter on either path is a bug.
4. Upload with `{ resource_type: "auto" }`. Reason: one util serves image/video/PDF/audio.
5. Credentials from env only (`CLOUDINARY_CLOUD_NAME/API_KEY/API_SECRET`); names in `.env.sample`, restart after env edits. Reason: committed secrets are permanent leaks.
6. Disk storage to {{TEMP_DIR}} with `file.originalname`. Reason: memory storage fills RAM on large videos (known collision tradeoff accepted for seconds-long temp life).
7. Inject upload middleware per-route before controllers; file-less routes (login) get none. Reason: capture must happen before controller code runs.
8. Controllers branch on null util results and persist only the URL. Reason: silent broken uploads corrupt user profiles/media.

Acceptance checks:
- Multipart POST with file -> temp appears during request, gone after; DB field holds https cloud URL
- Wrong cloud secret + restart + upload -> null result, temp folder empty, controller error surfaces
- `git status` -> `.env` ignored, only CLOUDINARY_* names in sample

Do not:
- Put file code inside controllers, store bytes in DB, or skip cleanup on either path
- Commit `.env` or hardcode cloud credentials

Full version for more detail: `prompts/file-handle/multer-upload-node-v1.md`
