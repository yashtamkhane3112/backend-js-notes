---
name: register-user
version: 1.0
variant: short
stack: Node.js (ESM) + Express + MongoDB (Mongoose)
category: user
depends_on: [user/user-model-node-v1.md, file-handle/multer-upload-node-v1.md]
source_videos: [13, 14]
placeholders: [PROJECT_NAME, AVATAR_FIELD, COVER_FIELD]
status: reviewed
last_reviewed: 2026-12-17
---

# Register controller: short prompt

Copy everything below the line into any AI. Replace the placeholder values.

---

Role: senior Node.js backend engineer.
Task: Build the register endpoint for {{PROJECT_NAME}} — route with Multer fields + controller implementing the fixed algorithm.
Stack: Node (ESM), Express, Mongoose (User model with bcrypt hook exists), Multer + Cloudinary util exist.
Placeholders: {{PROJECT_NAME}} = project name, {{AVATAR_FIELD}} = required avatar field name (`avatar`), {{COVER_FIELD}} = optional cover field name (`coverImage`).

Files to create (in order):
1. `src/controllers/user.controller.js` — registerUser (algorithm comment block on top)
2. `src/routes/user.routes.js` — `upload.fields([{name:"{{AVATAR_FIELD}}",maxCount:1},{name:"{{COVER_FIELD}}",maxCount:1}])` before controller
3. `src/app.js` — mount `app.use("/api/v1/users", userRouter)`

Rules (8 at most, the ones that break things if ignored):
1. Algorithm order is fixed: details → validate → exists? → files? → upload → verify avatar → create → strip secrets → verify → reply. Reason: each step's output is the next step's input.
2. Client supplies only fullName/email/username/password + files — never watchHistory/refreshToken. Reason: both are server-programmatic fields.
3. Validate: `[fields].some(f => f?.trim() === "")` → ApiError 400. Reason: undefined-safe, before any DB spend.
4. Duplicate probe before uploads: `findOne({$or:[{username},{email}]})` → ApiError 409. Reason: no cloud spend on doomed registrations.
5. Avatar compulsory (400 if local path or cloud result missing); cover optional via guarded path extraction + `coverImage?.url || ""`. Reason: unguarded optional access crashes valid registrations.
6. Await uploads and `User.create` — password passed plain (model hook hashes). Reason: missing await races ahead with promises.
7. Verify by refetch: `findById(user._id).select("-password -refreshToken")`; null → ApiError 500. Reason: proof + secret-stripping in one call.
8. Reply `res.status(201).json(new ApiResponse(201, createdUser, "User registered Successfully"))` — statuses match. Reason: envelope/transport disagreement breaks client branching.

Acceptance checks:
- Valid multipart (avatar yes, cover no) -> 201, data has no password/refreshToken, coverImage=""
- Empty password -> 400; duplicate email -> 409; no avatar -> 400; temp folder empty after all runs

Do not:
- Return the raw created document, accept client watchHistory/refreshToken, or reorder steps (uploads before duplicate probe)

Full version for more detail: `prompts/user/register-user-node-v1.md`
