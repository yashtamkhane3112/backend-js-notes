# 18: Writing update controllers for user

- Source: https://www.youtube.com/watch?v=9azRerL6CZc
- Transcript used: Hindi, original-language track (YouTube transcript panel, Hindi; yt-dlp code `hi-orig`)
- Repo files: `src/controllers/user.controller.js` (changeCurrentPassword 234–252, getCurrentUser 255–263, updateAccountDetails 265–287, updateUserAvatar 289–320, updateUserCoverImage 322–354), `src/routes/user.routes.js` (lines 40–45), `src/models/user.model.js` (pre-save bcrypt hook)
- Group: user-update (singleton → FULL + NEUTRAL prompts written here)
- Status: reviewed (R1 2026-12-17)

## 0. Revise card (read this first, 10 lines at most)
- Goal of this video in one line: Add user-update controllers — change password, get current user, update account details, update avatar, update cover image — all secured by verifyJWT.
- Use this when: letting a logged-in user modify their own password, profile text, or profile images.
- 5 key points:
 1. Every update route is secured: `verifyJWT` middleware puts the verified user on `req.user`, so controllers read `req.user._id` (never trust a client-supplied id).
 2. Change password: verify old password via `user.isPasswordCorrect(oldPassword)`, set `user.password = newPassword`, `await user.save({validateBeforeSave:false})` so the bcrypt pre-save hook re-hashes.
 3. Update text (account details): `findByIdAndUpdate(_id, {$set:{fullName, email}}, {new:true}).select("-password")` in one call.
 4. Update images (avatar/cover): Multer `upload.single(...)` stages one file → `req.file?.path` → `uploadOnCloudinary` → check `.url` → `findByIdAndUpdate` set `avatar`/`coverImage` URL → `.select("-password")`.
 5. Separate controllers/endpoints for text vs file updates (production advice: keeps network traffic small and concerns split).
- The one thing people get wrong: setting `user.password = newPassword` without `await save` — the pre-save hook (bcrypt hash) only runs on save, and `validateBeforeSave:false` is needed because only password changes.

## 1. What the teacher taught (5 to 10 lines)
He opens with a production-level framing: this video plus the next (aggregation/subscriptions) give confidence to write most controllers. A viewer caught a missing `!` in the refresh-token validation from video 17, so he commits "fix refresh token validation" and pushes first (open-source contribution practice — he doesn't accept PRs on this repo so learners keep an identical codebase). Then the update controllers, each built with a mini TODO mindset:

- **changeCurrentPassword:** takes `oldPassword` + `newPassword` from body (notes: confirm/new-password check is front-end's job, optional back-end check); finds user by `req.user._id`; `await user.isPasswordCorrect(oldPassword)` → 400 "Invalid old password" if false; `user.password = newPassword`; `await user.save({validateBeforeSave:false})` → bcrypt pre-save hook re-hashes; 200 `ApiResponse(200, {}, "Password changed successfully")`.
- **getCurrentUser:** trivial — `return res.status(200).json(new ApiResponse(200, req.user, "User fetched successfully"))` because verifyJWT already attached the secret-stripped user.
- **updateAccountDetails:** `fullName` + `email` from body; 400 if either missing; `User.findByIdAndUpdate(req.user._id, {$set:{fullName, email}}, {new:true}).select("-password")`; 200 "Account details updated successfully". Teaches `findByIdAndUpdate` + `$set` + `{new:true}` (returns updated doc) + `.select` to strip password — one DB call instead of find-then-save.
- Production advice (lines 166–171): keep file updates in separate controllers/endpoints from text updates so image payloads don't bloat every profile edit.
- **updateUserAvatar:** `upload.single("avatar")` middleware (already built in video 11) puts `req.file?.path`; 400 "Avatar file is missing" if absent; `await uploadOnCloudinary(avatarLocalPath)`; 400 if no `.url`; `findByIdAndUpdate(_id, {$set:{avatar: avatar.url}}, {new:true}).select("-password")`; 200 "Avatar image updated successfully".
- **updateUserCoverImage:** same shape, `upload.single("coverImage")`, `coverImageLocalPath`, `coverImage.url`, sets `coverImage` field. Notes he nearly forgot to `return` the response (caught and fixed) — always `return` the reply.
- All five are exported from the controller and imported in `user.routes.js`: `/change-password` POST verifyJWT; `/current-user` GET verifyJWT; `/update-account` PATCH verifyJWT; `/avatar` PATCH verifyJWT + upload.single("avatar"); `/cover-image` PATCH verifyJWT + upload.single("coverImage"). Commits "add user account management endpoints" and pushes.


## 2. Concepts in simple words
| Term (Hindi term if used) | Simple meaning | Small example | Why it matters |
|---|---|---|---|
| verifyJWT | Middleware that proves the caller is logged in and attaches `req.user` | Applied before every update route | Controllers never ask "who is this?" again |
| req.user | Verified, secret-stripped user document injected by middleware | `req.user._id` finds the right account | Client can't spoof another user's id |
| findByIdAndUpdate | One Mongo operation: find by id + update + return | `findByIdAndUpdate(_id, {$set}, {new:true})` | One call instead of find + save |
| $set operator | Replaces only the listed fields | `{$set: {fullName, email}}` | Partial updates, no accidental field wipes |
| {new: true} | Return the updated document after the change | Passed as third option | Controller gets the fresh values to reply |
|.select | Keep/drop fields from a query result | `.select("-password")` | Keeps the hash out of replies |
| validateBeforeSave: false | Skip Mongoose schema validation on save | `user.save({validateBeforeSave:false})` | Allows saving only `password` without other required fields |
| pre-save hook | Mongoose lifecycle that runs before a document saves | bcrypt hashes password here | Password re-hashed automatically on change |
| upload.single | Multer middleware for exactly one file field | `upload.single("avatar")` | Puts `req.file.path` for one image |
| Separate endpoints | One route per concern (text vs image) | /update-account vs /avatar | Smaller payloads, clearer errors |

## 3. Where and why (what goes where)
- **`src/controllers/user.controller.js`:** all five update controllers. Why one file: they're all user-account operations sharing the User model and `verifyJWT`.
- **`src/routes/user.routes.js` lines 40–45:** mounts each controller under `/api/v1/users` with `verifyJWT` (and `upload.single` for image routes). Why: route file declares auth policy in one place.
- **`src/models/user.model.js`:** pre-save bcrypt hook re-hashes `password` on `save`; `isPasswordCorrect` method used by change-password. Why: encryption logic stays with the model.
- **`src/middlewares/multer.middleware.js` + `src/utils/cloudinary.js`:** reused from video 11 — `upload.single` stages one temp file, `uploadOnCloudinary` moves it to Cloudinary and deletes the temp copy.

## 4. Request flow (only if the video has a request path)
Secured text update (account details):

| # | Step | File path | Lines (repo main) | What happens | Data in -> data out |
|---|---|---|---|---|---|
| 1 | PATCH /api/v1/users/update-account | `src/routes/user.routes.js` | 42 | `verifyJWT, updateAccountDetails` | request -> controller |
| 2 | Identity | `src/controllers/user.controller.js` | 265–266 | `req.user._id` from middleware; body `{fullName, email}` | request -> id + fields |
| 3 | Required check | `src/controllers/user.controller.js` | 268–270 | missing fullName/email -> ApiError 400 | fields -> pass/fail |
| 4 | Update | `src/controllers/user.controller.js` | 272–282 | `findByIdAndUpdate(_id, {$set:{fullName,email}}, {new:true}).select("-password")` | id -> updated safe doc |
| 5 | Reply | `src/controllers/user.controller.js` | 284–287 | 200 `ApiResponse(200, user, "Account details updated successfully")` | doc -> client |

Secured image update (avatar):

| # | Step | File path | Lines (repo main) | What happens | Data in -> data out |
|---|---|---|---|---|---|
| 1 | PATCH /api/v1/users/avatar | `src/routes/user.routes.js` | 44 | `verifyJWT, upload.single("avatar"), updateUserAvatar` | multipart -> req.file + req.user |
| 2 | Local path | `src/controllers/user.controller.js` | 290 | `req.file?.path` | file -> temp path |
| 3 | Missing guard | `src/controllers/user.controller.js` | 292–294 | no path -> ApiError 400 "Avatar file is missing" | path -> pass/fail |
| 4 | Cloud upload | `src/controllers/user.controller.js` | 298 | `await uploadOnCloudinary(avatarLocalPath)`; no `.url` -> 400 | temp path -> Cloudinary URL |
| 5 | Update DB | `src/controllers/user.controller.js` | 305–313 | `findByIdAndUpdate(_id, {$set:{avatar: avatar.url}}, {new:true}).select("-password")` | id + URL -> updated doc |
| 6 | Reply | `src/controllers/user.controller.js` | 315–319 | 200 `ApiResponse(200, user, "Avatar image updated successfully")` | doc -> client |

Password change flow mirrors the text update but calls `isPasswordCorrect` + `save` instead of `findByIdAndUpdate`.

## 5. Code walkthrough
**File:** `src/controllers/user.controller.js` (changeCurrentPassword, lines 234–252):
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
```
- `req.user?._id` — optional chaining in case middleware didn't run (defensive).
- `isPasswordCorrect` is an **instance** method on the found document (taught in video 10; instance-vs-class distinction).
- `user.password = newPassword` then `save` triggers the pre-save bcrypt hook (re-hash). `validateBeforeSave:false` skips other required-field checks since only password changes.

**File:** `src/controllers/user.controller.js` (updateAccountDetails, lines 265–287):
```js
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
```
- One call does find + update + return-updated + strip password. `{new:true}` returns the post-update document so the reply reflects the change.

**File:** `src/controllers/user.controller.js` (updateUserAvatar, lines 289–320) and **updateUserCoverImage** (322–354): identical shape — `req.file?.path`, 400 if missing, `await uploadOnCloudinary(...)`, 400 if no `.url`, `findByIdAndUpdate(_id, {$set:{avatar: avatar.url}}, {new:true}).select("-password")`, 200 reply. Cover uses key `coverImage` and field `coverImage`. He nearly omitted the `return` on the cover reply (caught live — lines 283–290).

**File:** `src/routes/user.routes.js` (lines 40–45):
```js
router.route("/change-password").post(verifyJWT, changeCurrentPassword)
router.route("/current-user").get(verifyJWT, getCurrentUser)
router.route("/update-account").patch(verifyJWT, updateAccountDetails)
router.route("/avatar").patch(verifyJWT, upload.single("avatar"), updateUserAvatar)
router.route("/cover-image").patch(verifyJWT, upload.single("coverImage"), updateUserCoverImage)
```
- Image routes add `upload.single(...)` after `verifyJWT` (auth first, then file staging). Two middleware run in order; each calls `next`.

Demo/bug moments (transcript only): a small `req.user._id` typo caught and fixed (lines 199–202); missing `return` on cover-image reply caught (lines 283–289); viewer-reported refresh-token `!` fix committed & pushed first (lines 35–41).

## 6. Setup steps (numbered, each with a check)
Prereqs: register/login/logout done (14–16), verifyJWT middleware (16), Multer+Cloudinary pipeline (11), user model bcrypt hook + isPasswordCorrect (10).
1. Add `changeCurrentPassword`: body `{oldPassword, newPassword}`; `User.findById(req.user._id)`; `isPasswordCorrect(oldPassword)` → 400 if false; `user.password = newPassword`; `await user.save({validateBeforeSave:false})`; 200 empty-data ApiResponse.
 Check: wrong old password -> 400; right password -> stored password is a new bcrypt hash; reply has no user data.
2. Add `getCurrentUser`: `return res.status(200).json(new ApiResponse(200, req.user, "User fetched successfully"))`.
 Check: GET with valid access cookie -> 200 user without password/refreshToken.
3. Add `updateAccountDetails`: body `{fullName, email}`; 400 if either missing; `findByIdAndUpdate(req.user._id, {$set:{fullName, email}}, {new:true}).select("-password")`; 200.
 Check: updated doc returned without password; DB reflects new values.
4. Production split: keep text updates separate from image updates (separate controllers/routes).
5. Add `updateUserAvatar`: route with `verifyJWT` then `upload.single("avatar")`; controller `req.file?.path` → 400 if missing → `await uploadOnCloudinary` → 400 if no `.url` → `findByIdAndUpdate({$set:{avatar: avatar.url}}, {new:true}).select("-password")`; 200.
 Check: no file -> 400; valid image -> avatar URL stored; temp cleared by cloudinary util.
6. Add `updateUserCoverImage`: same shape with `upload.single("coverImage")` and `coverImage` field. **Remember `return` before the reply.**
 Check: cover URL stored; reply returned (no hanging request).
7. Export all five from controller; import in `user.routes.js` and wire the five routes with verifyJWT (+ upload.single on image routes).
 Check: `npm run dev` boots; all five route references resolve.
8. Test each in Postman with the saved collection + `{{server}}` env (video 15 pattern); commit "add user account management endpoints" + push.
 Check: GitHub shows controller/route changes; no secrets committed.

## 7. Best practice
- TEACHER: `verifyJWT` supplies identity (`req.user._id`) — never accept a user id from the client for self-updates; `findByIdAndUpdate` + `$set` + `{new:true}` + `.select` does find/update/return/strip in one call; password change goes through `save` so the bcrypt hook runs; use `validateBeforeSave:false` when saving a single field; separate text and image endpoints; always `return` the response.
- UPGRADE: add a confirm-password match check (front-end does it, back-end may too) and avatar "delete old image" cleanup (repo marks this `TODO: delete old image - assignment` — deliberately not implemented here).
- DIFF: Repo `changeCurrentPassword` replies with empty `{}` data (lines 250–251); notes present it as a valid minimal choice.

## 8. Gotchas and common mistakes
- `user.password = newPassword` without `await save` — hash never runs; password stays plain.
- Calling model methods (`isPasswordCorrect`) on the `User` class instead of the found **instance**.
- `findByIdAndUpdate` without `{new:true}` returns the **old** document.
- Forgetting `.select("-password")` leaks the hash in update replies.
- Image routes: wrong Multer arity — `upload.single("avatar")` gives `req.file` (one file), not `req.files` (that's `fields`).
- Not guarding `req.file?.path` → crash when no image sent.
- Omitting `return` before `res.json(...)` → code may fall through / hang.
- Accepting a client-supplied user id — always use `req.user._id` from middleware.

## 9. Production checklist
- [ ] All five update routes secured with verifyJWT
- [ ] Change password: old verified, new hashed via hook, save awaited
- [ ] Account details: partial `$set` update, `{new:true}`, password stripped
- [ ] Avatar/cover: single file via Multer, Cloudinary URL stored, temp cleaned, missing file -> 400
- [ ] Replies return updated, secret-stripped documents
- [ ] No real secrets committed; env names only

## 10. Revision questions (5, with answers)
1. Q: Where does the user id come from in an update controller?
 A: `req.user._id`, injected by `verifyJWT` middleware — never from the client body (lines 103–105, 265–266).
2. Q: Why does changing password use `user.save` instead of `findByIdAndUpdate`?
 A: So the Mongoose pre-save bcrypt hook re-hashes the new password; `findByIdAndUpdate` bypasses document middleware/hooks (lines 119–125).
3. Q: Why `validateBeforeSave:false` when saving the new password?
 a: Because only `password` is being set — other required fields (email, avatar, etc.) aren't present, so full validation would fail (lines 126–128).
4. Q: What does `findByIdAndUpdate(_id, {$set:{fullName,email}}, {new:true}).select("-password")` do in one call?
 A: Finds by id, updates only those fields, returns the updated document, and strips the password from the result (lines 272–282).
5. Q: How does an image update differ from a text update in Multer terms?
 a: Image routes use `upload.single("avatar")` → `req.file?.path` (one file); text routes use `req.body` only; both run after `verifyJWT` (lines 215–232, 289–354).

## 11. Timestamp index
| Time | Topic | Link |
|---|---|---|
| 00:00 | Intro; update controllers + next video aggregation preview | https://www.youtube.com/watch?v=9azRerL6CZc&t=0s |
| 02:29 | Viewer bug fix: refresh token missing `!`; commit + push | https://www.youtube.com/watch?v=9azRerL6CZc&t=149s |
| 04:59 | Subscription model intro (prep for next video) | https://www.youtube.com/watch?v=9azRerL6CZc&t=299s |
| 06:18 | Repo link; open-source contribution practice | https://www.youtube.com/watch?v=9azRerL6CZc&t=378s |
| 12:33 | changeCurrentPassword: old + new password from body | https://www.youtube.com/watch?v=9azRerL6CZc&t=753s |
| 13:59 | Find user by req.user._id | https://www.youtube.com/watch?v=9azRerL6CZc&t=839s |
| 16:05 | isPasswordCorrect(oldPassword) → 400 invalid old password | https://www.youtube.com/watch?v=9azRerL6CZc&t=965s |
| 18:13 | user.password = newPassword; save validateBeforeSave false | https://www.youtube.com/watch?v=9azRerL6CZc&t=1093s |
| 19:59 | getCurrentUser returns req.user via ApiResponse | https://www.youtube.com/watch?v=9azRerL6CZc&t=1199s |
| 22:01 | updateAccountDetails: fullName + email required | https://www.youtube.com/watch?v=9azRerL6CZc&t=1321s |
| 23:47 | findByIdAndUpdate $set {new:true} select -password | https://www.youtube.com/watch?v=9azRerL6CZc&t=1427s |
| 24:48 | Production advice: separate text vs image endpoints | https://www.youtube.com/watch?v=9azRerL6CZc&t=1488s |
| 27:32 | updateUserAvatar: req.file?.path, 400 if missing | https://www.youtube.com/watch?v=9azRerL6CZc&t=1652s |
| 29:29 | uploadOnCloudinary avatar; check.url | https://www.youtube.com/watch?v=9azRerL6CZc&t=1769s |
| 31:22 | findByIdAndUpdate set avatar URL; select -password | https://www.youtube.com/watch?v=9azRerL6CZc&t=1882s |
| 33:02 | updateUserCoverImage same shape | https://www.youtube.com/watch?v=9azRerL6CZc&t=1982s |
| 35:01 | remember `return` on reply (cover bug caught) | https://www.youtube.com/watch?v=9azRerL6CZc&t=2101s |
| 36:36 | Routes wired: five endpoints with verifyJWT (+ upload.single) | https://www.youtube.com/watch?v=9azRerL6CZc&t=2196s |
| 38:27 | Commit + push user account management endpoints | https://www.youtube.com/watch?v=9azRerL6CZc&t=2307s |
| 39:57 | Watch history + subscriptions preview (next video) | https://www.youtube.com/watch?v=9azRerL6CZc&t=2397s |
| 41:07 | Close | https://www.youtube.com/watch?v=9azRerL6CZc&t=2467s |
| 43:10 | (full video ~43 min) | https://www.youtube.com/watch?v=9azRerL6CZc&t=2590s |

## 12. DIFF / UNCLEAR / UNVERIFIED
- DIFF: `changeCurrentPassword` replies HTTP 200 with empty `{}` data (repo line 251) — a deliberate minimal choice, noted. Subscription model shown in video is prep only (not built as a controller here); the repo's `subscription.model.js` exists but its controller contains TODO assignments — not implemented, per rules.
- UNCLEAR: exact comment wording for the viewer-reported `!` fix; commit message garbled.
- UNVERIFIED (code only spoken, not in repo): the optional confirm-password match check he describes (lines 137–143) — marked as optional, not included in repo; Postman UI clicks. All five update controllers verified against repo in §5.

## 13. Connects to
- Earlier notes this depends on: 10 (user model bcrypt hook + isPasswordCorrect), 11 (Multer + Cloudinary reused), 15 (Postman collection/env test pattern), 16 (verifyJWT middleware securing these routes).
- Later notes that use this: 19–21 (subscription/aggregation build on subscriber/channel model previewed here).
- Prompt file(s) made from this: `prompts/user/user-update-node-v1.md` (FULL) and `prompts/user/user-update-neutral-v1.md` (NEUTRAL) — singleton prompt at video 18; depends_on user-model.
