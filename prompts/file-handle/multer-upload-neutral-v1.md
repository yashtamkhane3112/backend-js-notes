---
name: multer-upload
version: 1.0
variant: neutral
stack: any (target set by {{TARGET_STACK}})
category: file-handle
depends_on: []
source_videos: [11]
placeholders: [TARGET_STACK, SINGLE_FIELD]
status: reviewed
last_reviewed: 2026-12-17
---

# File upload pipeline: stack-neutral prompt

Copy everything below the line into any AI. Set {{TARGET_STACK}} (for example "Python + FastAPI + PostgreSQL" or "Java + Spring Boot + MySQL").

---

You are a senior backend engineer working in {{TARGET_STACK}}. Implement the pattern below using that stack's normal tools and conventions. The behaviour and rules are fixed; the syntax is yours to choose.

## Pattern in one paragraph
Uploaded files are never kept permanently on the application server and never stored as binary inside records. Intake happens in a reusable pre-controller step that writes the incoming file to a temporary local folder; a shared upload utility then sends that local file to an external file-storage service, deletes the temporary copy, and returns the service's response. The database persists only the returned public URL. Cleanup happens on every outcome — success or failure — so the temporary folder never accumulates litter, and a failed service upload can be retried from the local copy while it exists. Only routes that accept files opt into this intake step.

## Components and their responsibilities
| Component | Responsibility | Typical home in {{TARGET_STACK}} |
|---|---|---|
| Intake middleware | Parse multipart requests and stage files in the temp folder before handlers run | Framework upload/multipart middleware of the target stack |
| Upload utility | Send one staged local file to the storage service, clean up, report result | Shared service/utility module of the target stack |
| Storage service client | Authenticate (from configuration) and upload local files, auto-detecting type | The provider SDK configured in the target stack |
| Temp folder | Short-lived staging area, present in version control as an empty kept folder | Project `public/temp`-style directory |

## Data contract
Requests are multipart form submissions; named single-file fields (for example {{SINGLE_FIELD}}) and named multi-file fields are distinguished before handlers run. Handlers receive staged local file paths. The utility takes one local path and returns the service response (whose public URL is the persisted value) or a null signal. Credentials live only in environment configuration; records store URL strings only.

## Flow (numbered, in order)
1. Client submits a multipart request with text fields and files to a route that opted into intake.
2. The intake step writes each file into the temp folder under its client-supplied name and exposes the staged paths to the handler.
3. The handler passes each staged path to the upload utility (skipping absent optional files).
4. The utility uploads the local file to the storage service with automatic resource-type detection, inside error handling.
5. On success it deletes the staged file and returns the full service response; the handler persists the returned URL.
6. On failure it deletes the staged file as cleanup and returns the null signal; the handler surfaces its own typed upload-failure error.
7. If no path was staged for an optional file, the utility returns immediately without any service call.

## Rules (each with its reason)
1. Stage locally first, then forward to the storage service — never stream client-to-service as the only copy. Reason: the staged copy makes a failed upload retryable without the client resending.
2. Persist only the returned URL; never file bytes in records and never permanent files on the app server. Reason: records stay light and storage scales independently.
3. Delete the staged file on every outcome — success, service failure, or bad input cleanup. Reason: temp litter accumulates into disk exhaustion and stale-file confusion.
4. Signal failure by an explicit null result rather than throwing across the utility boundary. Reason: callers uniformly branch on missing/failed uploads, especially for optional files.
5. Detect resource type automatically in one shared upload call. Reason: one code path then serves images, video, audio, and documents.
6. Keep intake a reusable pre-handler step injected only on file-accepting routes. Reason: most routes (login) must never pay parsing cost, and handlers must receive ready local paths.
7. Service credentials come from configuration loaded at startup. Reason: secrets differ per environment and must never be committed.
8. Prefer disk staging over in-memory buffering for media-sized files. Reason: whole files in memory fill RAM on large uploads.
9. Client-supplied filenames are a known collision risk in the basic form. Reason: two same-named uploads overwrite each other in temp — acceptable only for seconds-long staging, unique naming is the hardening path.

## How this was done in the original stack (for reference only)
Node, Express, Mongoose: intake was a Multer middleware (`src/middlewares/multer.middleware.js`) using `multer.diskStorage` with destination `./public/temp` and filename `file.originalname`, injected per route as `upload.single("avatar")` or `upload.fields([{name:"avatar",maxCount:1},{name:"coverImage",maxCount:1}])`; forwarding was `uploadOnCloudinary(localFilePath)` in `src/utils/cloudinary.js`, configured from `CLOUDINARY_CLOUD_NAME`/`CLOUDINARY_API_KEY`/`CLOUDINARY_API_SECRET` env vars, calling `cloudinary.uploader.upload(localFilePath, { resource_type: "auto" })`, then `fs.unlinkSync` on both success (returning the full response) and failure (returning null). Controllers then persisted `response.url`. Map each piece to the nearest idea in {{TARGET_STACK}} and say where there is no equal — for example where the framework has built-in multipart handling, where the storage SDK streams directly, or where temp staging uses the platform's ephemeral disk conventions.

## Acceptance checks (behaviour, not syntax)
| Request or action | Expected result |
|---|---|
| Submit a file to a single-file route | Staged copy exists only during the request; afterwards the record holds the service URL and the temp folder is empty |
| Submit multiple named files to a multi-field route | Each staged path reaches the handler; each is cleaned up after its upload attempt |
| Omit an optional file | No service call is made for it; the null signal is handled without an error |
| Break the service credentials and upload again | Upload reports failure via the null signal, temp is cleaned, handler surfaces its typed error |
| Inspect committed files | No real credentials anywhere; only credential names in the sample configuration |

## Forbidden shortcuts
- File-handling code duplicated inside every handler instead of shared intake + utility.
- Storing binary file content in database records or keeping permanent copies on the app server.
- Skipping cleanup on either the success or the failure path.
- Hardcoding storage credentials in code or committing them.
- Buffering large media entirely in memory.
- Ignoring the null failure signal in handlers.

## Limitations (honest)
- The basic staging form has no size/type limits and uses client filenames (collisions possible) — hardening adds caps, unique names, and type filters.
- This pattern forwards files; transformations, signed uploads, and provider-specific features belong to the provider layer, not the intake pipeline.
- The staged copy enables retry, but an actual retry policy (attempts, backoff, idempotency) is application logic above this utility.
