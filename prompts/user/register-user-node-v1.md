---
name: register-user
version: 1.0
variant: full
stack: Node.js (ESM) + Express + MongoDB (Mongoose)
category: user
depends_on: [user/user-model-node-v1.md, file-handle/multer-upload-node-v1.md]
source_videos: [13, 14]
placeholders: [PROJECT_NAME, AVATAR_FIELD, COVER_FIELD]
status: reviewed
last_reviewed: 2026-12-17
---

# Register controller (logic building): full prompt

How to use: copy everything below the line and paste it into any AI assistant. Replace the placeholder values (table below). Keep the logic identical.

---

You are a senior Node.js backend engineer. Build the user-registration endpoint for {{PROJECT_NAME}} — route wiring with Multer fields, the register controller implementing the fixed algorithm, and its standardised reply — following the algorithm and rules below exactly. Do not redesign the logic. If a detail is unspecified, choose the safer option and say so.

## Non-negotiable rules
1. Write the algorithm as a comment block at the top of the controller before any code, in this exact order: get details → validate non-empty → check user exists (username OR email) → check files → upload to cloud → verify avatar → create entry → strip password/refreshToken → verify creation → return response. Reason: steps first make the code a transcription; jumping to code is how logic gets missed.
2. Accept from the client ONLY the model's input fields (fullName, email, username, password + avatar/cover files). Never accept watchHistory or refreshToken from the client. Reason: both are programmatic server-owned fields.
3. Validate before any DB or upload work: `[fullName, email, username, password].some((field) => field?.trim() === "")` → `throw new ApiError(400, "All fields are required")`. Reason: optional chaining makes missing fields fail as empty instead of crashing; cheap checks precede expensive ones. Backend validation is mandatory even if the frontend also validates.
4. Probe duplicates BEFORE uploading files: `User.findOne({ $or: [{ username }, { email }] })`; any hit → `throw new ApiError(409, "User with email or username already exists")`. Reason: never spend upload/network work on a registration that cannot succeed; raw duplicate-key errors must never leak.
5. Extract file paths defensively: avatar via `req.files?.avatar[0]?.path` (compulsory); cover via a declared variable guarded by `req.files && Array.isArray(req.files.coverImage) && req.files.coverImage.length > 0`. Reason: optional files must never crash the flow — corner cases are the job.
6. Missing avatar local path → `ApiError(400, "Avatar file is required")`. Reason: avatar is schema-required; fail before any cloud spend.
7. Await every upload: `const avatar = await uploadOnCloudinary(avatarLocalPath)` and the same for cover (when present). Reason: uploads take real time; proceeding early creates accounts pointing at nothing. A null avatar response → same 400 (second avatar checkpoint at the cloud boundary).
8. Create with ONE object: `{ fullName, avatar: avatar.url, coverImage: coverImage?.url || "", email, password, username: username.toLowerCase() }` via `await User.create(...)` — the `await` is compulsory, and password is passed plain because the model hook hashes it. Reason: the object is the whole entry; the hook owns encryption.
9. Verify creation by refetching: `await User.findById(user._id).select("-password -refreshToken")`; null → `ApiError(500, "Something went wrong while registering the user")`. Reason: foolproof proof (Mongo auto-adds `_id`) that simultaneously strips credentials from the reply — optimisation before correctness is premature.
10. Reply through the standard envelope with MATCHING statuses: `res.status(201).json(new ApiResponse(201, createdUser, "User registered Successfully"))`. Reason: transport status and envelope statusCode must never disagree (201 Created for a created resource).
11. Route wiring: `upload.fields([{ name: "{{AVATAR_FIELD}}", maxCount: 1 }, { name: "{{COVER_FIELD}}", maxCount: 1 }])` as middleware BEFORE the controller on `POST /register`, mounted in app.js under the versioned users prefix (`/api/v1/users`). Reason: files must be staged before controller logic reads them; field names are the frontend↔backend contract.

## Placeholders
| Name | Meaning | Example |
|---|---|---|
| {{PROJECT_NAME}} | Project/app name | `chai-backend` |
| {{AVATAR_FIELD}} | Multipart form field name for the required avatar | `avatar` |
| {{COVER_FIELD}} | Multipart form field name for the optional cover image | `coverImage` |

## Data model
Uses the existing User model (see depends_on prompt): created via `User.create` with fullName, avatar URL, coverImage URL or `""`, email, plain password (hook hashes), username lowercased. `watchHistory` starts empty and `refreshToken` unset by schema defaults/omission — never set them here. Response data is the refetched user document minus password/refreshToken.

## Configuration
No new env vars. Assumes the user-model prompt's token env vars and the multer-upload prompt's `CLOUDINARY_*` vars already exist. Route mount prefix `/api/v1/users` is fixed by rule 11 (change consistently in app.js only).

## Files to create (exact paths, in this order)
1. `src/controllers/user.controller.js` (create or replace the stub): imports (asyncHandler, ApiError, ApiResponse, User, uploadOnCloudinary), algorithm comment block, `registerUser` implementation (Sample code).
2. `src/routes/user.routes.js` (create or extend): `upload` import from `../middlewares/multer.middleware.js`, router with `router.route("/register").post(upload.fields([...]), registerUser)`, default export.
3. `src/app.js` (modify): import userRouter, mount `app.use("/api/v1/users", userRouter)` among the versioned mounts.
4. Ensure `src/utils/ApiResponse.js` EXPORTS the class (missing-export is a known live bug — verify before importing).

## Specification
- Request contract: multipart form (fields `fullName`, `email`, `username`, `password`; files `{{AVATAR_FIELD}}` required, `{{COVER_FIELD}}` optional) — raw JSON bodies are accepted for text-only probes in dev but file registration requires multipart through the route middleware.
- Error contract (all via thrown ApiError → central formatter): 400 empty/missing fields; 409 username-or-email exists; 400 avatar file required (local path missing OR cloud upload null); 500 creation unverifiable after create.
- Success contract: HTTP 201, envelope `{statusCode:201, data:<user without password/refreshToken>, message:"User registered Successfully", success:true}`.
- Order guarantees: validation → duplicate probe → file checks → uploads → create → verify/strip → reply. No step may be reordered or skipped.

## Sample code (minimal, commented)
TEACHER (repo final controller core, `src/controllers/user.controller.js`):
```js
const registerUser = asyncHandler( async (req, res) => {
    // get user details from frontend
    // validation - not empty
    // check if user already exists: username, email
    // check for images, check for avatar
    // upload them to cloudinary, avatar
    // create user object - create entry in db
    // remove password and refresh token field from response
    // check for user creation
    // return res

    const {fullName, email, username, password } = req.body

    if (
        [fullName, email, username, password].some((field) => field?.trim() === "")
    ) {
        throw new ApiError(400, "All fields are required")
    }

    const existedUser = await User.findOne({
        $or: [{ username }, { email }]
    })
    if (existedUser) {
        throw new ApiError(409, "User with email or username already exists")
    }

    const avatarLocalPath = req.files?.avatar[0]?.path;
    let coverImageLocalPath;
    if (req.files && Array.isArray(req.files.coverImage) && req.files.coverImage.length > 0) {
        coverImageLocalPath = req.files.coverImage[0].path
    }
    if (!avatarLocalPath) {
        throw new ApiError(400, "Avatar file is required")
    }

    const avatar = await uploadOnCloudinary(avatarLocalPath)
    const coverImage = await uploadOnCloudinary(coverImageLocalPath)
    if (!avatar) {
        throw new ApiError(400, "Avatar file is required")
    }

    const user = await User.create({
        fullName,
        avatar: avatar.url,
        coverImage: coverImage?.url || "",
        email,
        password,
        username: username.toLowerCase()
    })

    const createdUser = await User.findById(user._id).select(
        "-password -refreshToken"
    )
    if (!createdUser) {
        throw new ApiError(500, "Something went wrong while registering the user")
    }

    return res.status(201).json(
        new ApiResponse(200, createdUser, "User registered Successfully")
    )
} )
```
Why: the comment block is the algorithm from rule 1; each subsequent block implements exactly one step in order — single-responsibility steps make the flow debuggable in Postman phase by phase.

UPGRADE (status consistency fix vs the taught repo line): make the envelope status match the transport status:
```js
return res.status(201).json(
    new ApiResponse(201, createdUser, "User registered Successfully")
)
```
Why: the repo ships `status(201)` outside with `ApiResponse(200, ...)` inside; clients branching on envelope status then see 200 for a creation. Pick 201 in both places (this prompt's rule 10).

## Security
- Never return password (even hashed) or refreshToken — the `.select()` exclusion is mandatory, not cosmetic.
- Probe duplicates before uploads to avoid storing orphan cloud files for doomed registrations.
- Client-supplied privileged fields (watchHistory, refreshToken, roles) are never destructured from the body.
- Field-name contract (`{{AVATAR_FIELD}}`/`{{COVER_FIELD}}`) must match the frontend form exactly; document it in the reply summary.

## Tests and acceptance checks
| Check | Command or request | Expected result |
|---|---|---|
| Happy path | Postman multipart POST `/api/v1/users/register` with all text fields + avatar file (cover optional) | HTTP 201; envelope data has username/email/fullName/avatar URL, NO password/refreshToken keys; temp folder empty |
| Empty field | Same request with password blank/omitted | HTTP 400 `{success:false, message:"All fields are required"}` |
| Duplicate | Register twice with same email (different username) | Second: HTTP 409 "User with email or username already exists"; no new cloud upload spent (probe precedes upload) |
| Missing avatar | Multipart text only, no avatar file | HTTP 400 "Avatar file is required" |
| Optional cover absent | Happy path without cover file | 201 with `coverImage: ""` persisted; no crash |
| Cloud failure | Break cloud secret in env, restart, register | HTTP 400 avatar error; temp folder empty; no DB entry created |
| Stored password | Inspect user in Atlas/DB | Password is a bcrypt hash (`$2…`), never the submitted plain text |

## Output format
Return, in order: (1) the algorithm comment block as implemented; (2) file tree of created/modified files; (3) code file by file (controller, route wiring, app mount) with no TODOs; (4) how to test with Postman (multipart field names + JSON probe mode); (5) test results for the table above; (6) limitations (incl. the envelope-status fix note).

## Forbidden shortcuts
- Skipping/duplicating steps out of order (uploads before duplicate probe, create before avatar verification).
- Returning the raw created document (leaks password hash/refreshToken).
- Unguarded `req.files.coverImage[0]` access for optional files.
- Missing `await` on uploads or on `User.create`.
- Accepting client-sent watchHistory/refreshToken/privileged fields.
- Hand-rolled reply JSON instead of the standard envelope.

## Limitations (honest)
- This endpoint creates the account only; login, token issuing, and cookie setting are separate controllers built on the same patterns.
- The duplicate probe is check-then-create (race window closed by the model's unique indexes as backstop — a collapsed race surfaces as a DB duplicate error to be mapped to 409 by the error layer).
- Email-format and password-strength rules beyond non-empty are deliberately left to later validation work.
