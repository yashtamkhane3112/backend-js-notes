---
name: register-user
version: 1.0
variant: neutral
stack: any (target set by {{TARGET_STACK}})
category: user
depends_on: [user/user-model-neutral-v1.md, file-handle/multer-upload-neutral-v1.md]
source_videos: [13, 14]
placeholders: [TARGET_STACK]
status: reviewed
last_reviewed: 2026-12-17
---

# User registration flow: stack-neutral prompt

Copy everything below the line into any AI. Set {{TARGET_STACK}} (for example "Python + FastAPI + PostgreSQL" or "Java + Spring Boot + MySQL").

---

You are a senior backend engineer working in {{TARGET_STACK}}. Implement the pattern below using that stack's normal tools and conventions. The behaviour and rules are fixed; the syntax is yours to choose.

## Pattern in one paragraph
Registration is an ordered algorithm, written down as steps before any code: take the client's details, validate them, confirm the account does not already exist, confirm required files are present, upload files to external storage and verify the required one arrived, create the record, remove credential material from the result, verify the creation actually persisted, and only then reply in the project's standard success shape. Text fields arrive in the body; files arrive staged by intake middleware under agreed field names. Nothing the client sends may set server-owned state (history lists, session tokens), and the reply never contains password or token material.

## Components and their responsibilities
| Component | Responsibility | Typical home in {{TARGET_STACK}} |
|---|---|---|
| Registration handler | Execute the algorithm steps in order and raise typed failures | Controller/handler in the target stack |
| Intake middleware | Stage named file fields before the handler runs | Framework upload middleware configuration |
| Account store | Duplicate probing, record creation (hashing passwords via its own lifecycle) | ORM repository/model layer |
| File forwarding utility | Send staged files to external storage and clean up temp copies | Shared service/utility in the target stack |
| Response envelope | The one standard success/failure reply shape | Shared response type/helper |

## Data contract
Input: display name, email, username, password (text) plus a required avatar file and an optional cover file under agreed field names. Server-owned at creation: history (starts empty), session token field (starts unset), hashed password (produced by the store layer). Output: the created account without password or session-token fields, under a created-status (201) standard reply whose transport status and envelope status agree.

## Flow (numbered, in order)
1. Extract text fields from the submitted body.
2. Reject the request if any required text field is blank or missing (whitespace-only counts as blank).
3. Probe the store for an existing account matching the username OR the email; if found, reject as a conflict.
4. Locate staged files: the required avatar must be present; the optional cover may or may not be (guarded access).
5. Upload staged files to external storage, awaiting each; a missing/failed required upload rejects the request.
6. Create the account record from validated fields plus returned file URLs (optional cover falls back to empty).
7. Re-read the created record by its generated id while excluding credential fields; if it cannot be read back, fail as a server error.
8. Reply with the created (sanitised) record in the standard envelope at created status.

## Rules (each with its reason)
1. Steps execute in the fixed order above; expensive work (uploads, creation) happens only after cheap rejections (validation, duplicates). Reason: each step's output authorises the next step's spend.
2. Clients supply only input fields; server-owned fields (history, session tokens) are never accepted from payloads. Reason: trusting them lets clients forge account state.
3. Validation is backend-enforced even when the frontend also checks. Reason: frontend checks are bypassable and inconsistent.
4. Duplicate probing covers every unique identifier the rules declare (username and email), before file uploads. Reason: a doomed registration must not consume storage or network work.
5. Required files are verified at both boundaries — staged locally and confirmed uploaded. Reason: presence at intake does not guarantee the external copy exists for the record.
6. Optional files are accessed defensively and default to empty rather than failing. Reason: absence of an optional file is a valid registration.
7. Passwords are delegated to the store's hashing behaviour; handlers never persist plain text. Reason: one rule in one place protects every creation path.
8. Creation is verified by reading the record back with credential fields excluded. Reason: the read-back simultaneously proves persistence and sanitises the reply.
9. Reply statuses agree between transport and envelope. Reason: clients branch on both and disagreement corrupts handling.

## How this was done in the original stack (for reference only)
Node, Express, Mongoose: `POST /api/v1/users/register` mounts Multer `upload.fields([{name:"avatar",maxCount:1},{name:"coverImage",maxCount:1}])` before `registerUser` in `src/routes/user.routes.js`; the controller (wrapped by the asyncHandler utility) destructures `req.body`, validates with `[fullName,email,username,password].some(f => f?.trim() === "")` throwing a 400 standard error, probes `User.findOne({ $or: [{username}, {email}] })` (409 throw), reads `req.files?.avatar[0]?.path` plus a guarded cover path, awaits the Cloudinary upload utility twice with a second avatar check, creates via `User.create({..., avatar: avatar.url, coverImage: coverImage?.url || "", username: username.toLowerCase()})`, refetches with `findById(user._id).select("-password -refreshToken")` (500 if null), and replies `res.status(201).json(new ApiResponse(...))`. Map each piece to the nearest idea in {{TARGET_STACK}} and say where there is no equal — for example where uniqueness is enforced by constraints instead of a probe, or where multipart staging is framework-built-in.

## Acceptance checks (behaviour, not syntax)
| Request or action | Expected result |
|---|---|
| Valid registration with required file, without optional file | Created status; record returned without credential fields; optional field empty; temp area clean |
| Blank or missing required text field | Client-error reply naming the requirement; nothing stored or uploaded |
| Second registration with the same email or username | Conflict reply; no second record; no wasted upload |
| Required file omitted | Client-error reply before any external upload call |
| External upload forced to fail | Client-error reply; no record created; staged temp cleaned up |
| Inspect the reply body | No password or session-token material present in any field |

## Forbidden shortcuts
- Coding before writing the ordered step list.
- Returning the raw created record (leaks credential material).
- Uploading files before duplicate/validation rejections.
- Unguarded access to optional file fields.
- Accepting server-owned fields from client payloads.
- Replying with mismatched transport/envelope statuses.

## Limitations (honest)
- Check-then-create has a race window; the store's uniqueness constraints are the backstop and their violations must map to the same conflict reply.
- Non-empty validation is the taught minimum; format/strength rules (email shape, password policy) are deliberate later additions.
- This flow creates the account only; login, token issuance, and session handling are separate flows built on the same patterns.
