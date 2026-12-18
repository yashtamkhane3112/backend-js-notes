---
name: user-update
version: 1.0
variant: full
stack: Node.js (ESM) + Express + MongoDB (Mongoose)
category: user
depends_on: [user/user-model-node-v1.md]
source_videos: [18]
placeholders: [PROJECT_NAME]
status: reviewed
last_reviewed: 2026-12-17
---

# User update controllers (password, profile, avatar, cover): full prompt

How to use: copy everything below the line and paste it into any AI assistant. Replace the placeholder values (table below). Keep the logic identical.

---

You are a senior Node.js backend engineer. Build the user-account update endpoints for {{PROJECT_NAME}} — change password, get current user, update account details, update avatar, update cover image — all secured by the `verifyJWT` middleware (see depends_on prompt for the User model and token methods). Follow the algorithm and rules below exactly. Do not redesign the logic. If a detail is unspecified, choose the safer option and say so.

## Non-negotiable rules
1. Every update route is secured by `verifyJWT`, which puts the verified, secret-stripped user on `req.user`. Controllers read `req.user._id` for identity — never accept a user id from the client body. Reason: the client must not be able to target another user's account.
2. Change password: body `{oldPassword, newPassword}` (confirm-password match is optional and left to the front end); find the user by `req.user._id`; verify with `await user.isPasswordCorrect(oldPassword)` → 400 `"Invalid old password"` if false; set `user.password = newPassword`; `await user.save({ validateBeforeSave: false })` so the Mongoose pre-save bcrypt hook re-hashes; reply 200 `ApiResponse(200, {}, "Password changed successfully")`. Reason: `save()` runs document middleware (the hash hook); `validateBeforeSave:false` lets you save only the password field without tripping other required-field rules.
3. Get current user: `return res.status(200).json(new ApiResponse(200, req.user, "User fetched successfully"))`. Reason: verifyJWT already attached the secret-stripped user — no extra DB call.
4. Update account details (text): body `{fullName, email}`; 400 `"All fields are required"` if either missing; `User.findByIdAndUpdate(req.user._id, { $set: { fullName, email } }, { new: true }).select("-password")`; 200 `"Account details updated successfully"`. Reason: one call finds, updates, returns the new doc, and strips the password.
5. Production split: keep text updates and image updates in separate controllers/endpoints (smaller payloads, separated concerns).
6. Update avatar: route `verifyJWT` then `upload.single("avatar")`; controller reads `req.file?.path`; 400 `"Avatar file is missing"` if absent; `await uploadOnCloudinary(avatarLocalPath)`; 400 if the result has no `.url`; `User.findByIdAndUpdate(req.user._id, { $set: { avatar: avatar.url } }, { new: true }).select("-password")`; 200 `"Avatar image updated successfully"`. Always `return` the reply.
7. Update cover image: same shape with `upload.single("coverImage")`, `coverImageLocalPath`, `coverImage.url`, field `coverImage`, message `"Cover image updated successfully"`.
8. Export all five controllers (`changeCurrentPassword`, `getCurrentUser`, `updateAccountDetails`, `updateUserAvatar`, `updateUserCoverImage`) and wire routes under `/api/v1/users` in app.js: `POST /change-password`, `GET /current-user`, `PATCH /update-account`, `PATCH /avatar`, `PATCH /cover-image` — each with `verifyJWT`; image routes add `upload.single(...)` after it.
9. Multer arity: `upload.single(name)` gives `req.file` (one file); `upload.fields([...])` (from the register prompt) gives `req.files` (array per field). Use the right one for the field count.

## Placeholders
| Name | Meaning | Example |
|---|---|---|
| {{PROJECT_NAME}} | Project/app name | `chai-backend` |

## Data model
Uses the existing User model (see depends_on prompt): `password` hashed by pre-save bcrypt hook on `save()`; `isPasswordCorrect(password)` instance method (bcrypt compare); `avatar`/`coverImage` optional URL strings; `refreshToken` stripped from replies via `.select("-password -refreshToken")` where relevant.

## Configuration
No new env vars beyond those in the depends_on prompt (JWT secrets, Cloudinary vars). Cookie options for auth routes already covered by the auth prompt.

## Files to create (exact paths, in this order)
1. `src/controllers/user.controller.js` (extend): add the five update controllers; export all (plus existing register/login/logout/refresh).
2. `src/routes/user.routes.js` (extend): import the five controllers; wire the five routes with `verifyJWT` (+ `upload.single` on image routes) under the users prefix.
3. `src/app.js` (modify): ensure the user router is mounted under `/api/v1/users` and `cookie-parser` is registered before cookie-reading routes.

## Specification
- Change-password contract: JSON `{oldPassword, newPassword}`; 400 wrong/old missing; 200 empty data on success.
- Get-current-user contract: 200 with the verified user (no password/refreshToken).
- Update-account contract: JSON `{fullName, email}`; 400 if either missing; 200 with updated secret-stripped user.
- Avatar/cover contract: multipart with one file field (`avatar`/`coverImage`); 400 if file missing or upload has no URL; 200 with updated secret-stripped user.
- Order guarantees: identity from middleware → load user → validate → update/save → strip secrets → reply.

## Sample code (minimal, commented)
TEACHER (repo final, `src/controllers/user.controller.js`):
```js
const changeCurrentPassword = asyncHandler(async(req, res) => {
    const {oldPassword, newPassword} = req.body
    const user = await User.findById(req.user?._id)
    const isPasswordCorrect = await user.isPasswordCorrect(oldPassword)
    if (!isPasswordCorrect) {
        throw new ApiError(400, "Invalid old password")
    }
    user.password = newPassword
    await user.save({validateBeforeSave: false})
    return res.status(200).json(new ApiResponse(200, {}, "Password changed successfully"))
})

const getCurrentUser = asyncHandler(async(req, res) => {
    return res.status(200).json(new ApiResponse(200, req.user, "User fetched successfully"))
})

const updateAccountDetails = asyncHandler(async(req, res) => {
    const {fullName, email} = req.body
    if (!fullName || !email) {
        throw new ApiError(400, "All fields are required")
    }
    const user = await User.findByIdAndUpdate(
        req.user?._id,
        { $set: { fullName, email: email } },
        {new: true}
    ).select("-password")
    return res.status(200).json(new ApiResponse(200, user, "Account details updated successfully"))
})

const updateUserAvatar = asyncHandler(async(req, res) => {
    const avatarLocalPath = req.file?.path
    if (!avatarLocalPath) {
        throw new ApiError(400, "Avatar file is missing")
    }
    const avatar = await uploadOnCloudinary(avatarLocalPath)
    if (!avatar.url) {
        throw new ApiError(400, "Error while uploading on avatar")
    }
    const user = await User.findByIdAndUpdate(
        req.user?._id,
        { $set: { avatar: avatar.url } },
        {new: true}
    ).select("-password")
    return res.status(200).json(new ApiResponse(200, user, "Avatar image updated successfully"))
})

const updateUserCoverImage = asyncHandler(async(req, res) => {
    const coverImageLocalPath = req.file?.path
    if (!coverImageLocalPath) {
        throw new ApiError(400, "Cover image file is missing")
    }
    const coverImage = await uploadOnCloudinary(coverImageLocalPath)
    if (!coverImage.url) {
        throw new ApiError(400, "Error while uploading on avatar")
    }
    const user = await User.findByIdAndUpdate(
        req.user?._id,
        { $set: { coverImage: coverImage.url } },
        {new: true}
    ).select("-password")
    return res.status(200).json(new ApiResponse(200, user, "Cover image updated successfully"))
})
```
Why: each controller does one job; image upload happens before the DB update; `.select("-password")` keeps the hash out of every reply; `return` prevents fall-through.

UPGRADE (not taught): add a confirm-password match check on change-password; implement "delete old image" cleanup (the repo marks `TODO: delete old image - assignment` — deliberately left out here).

## Security
- Identity always from `req.user` (verifyJWT), never from client-supplied ids.
- Passwords never returned; `.select("-password")` on every user reply.
- Password change re-hashes via the model hook — the controller never touches bcrypt directly.
- Image file validated present before cloud spend; upload result checked for `.url`.
- No real JWT/Cloudinary secrets; env names only.

## Tests and acceptance checks
| Check | Command or request | Expected result |
|---|---|---|
| Change password valid | JSON `{oldPassword, newPassword}` with valid cookie | 200 empty data; stored password is a new bcrypt hash |
| Change password wrong old | JSON with wrong oldPassword | 400 "Invalid old password"; password unchanged |
| Get current user | GET with valid access cookie | 200 user without password/refreshToken |
| Update account details | JSON `{fullName, email}` | 200 updated user, no password key; DB reflects values |
| Update account missing field | JSON missing email | 400 "All fields are required" |
| Update avatar | multipart with `avatar` file | 200; avatar URL stored; temp folder empty |
| Update avatar no file | multipart without avatar | 400 "Avatar file is missing"; no cloud call |
| Update cover image | multipart with `coverImage` file | 200; coverImage URL stored |
| Protected without token | Any update route without cookie | 401 (from verifyJWT) |

## Output format
Return, in order: (1) file tree of created/modified files; (2) code file by file (controller additions, route wiring, app mount) with no TODOs; (3) how to test with Postman (JSON body for text endpoints, multipart file field for image endpoints, access cookie from login); (4) test results for the table above; (5) limitations (incl. the two upgrades).

## Forbidden shortcuts
- Accepting a client-supplied user id instead of `req.user._id`.
- `user.password = newPassword` without `await save()` (hash never runs).
- Calling `isPasswordCorrect` on the `User` class instead of the found instance.
- `findByIdAndUpdate` without `{new:true}` (returns the old doc).
- Forgetting `.select("-password")` on update replies.
- `upload.fields` where `upload.single` is needed (gives `req.files` instead of `req.file`).
- Not guarding `req.file?.path` before using it.
- Omitting `return` before the reply.

## Limitations (honest)
- Confirm-password matching is optional and left to the front end (the taught back-end only checks old vs new).
- Old-image deletion on avatar/cover replacement is a repo TODO assignment — deliberately not implemented here.
- This prompt covers user updates only; registration and login are the register and auth prompts.
