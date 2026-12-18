---
name: user-update
version: 1.0
variant: neutral
stack: any (target set by {{TARGET_STACK}})
category: user
depends_on: [user/user-model-neutral-v1.md]
source_videos: [18]
placeholders: [TARGET_STACK]
status: reviewed
last_reviewed: 2026-12-17
---

# User account updates (password, profile, avatar, cover): stack-neutral prompt

Copy everything below the line into any AI. Set {{TARGET_STACK}} (for example "Python + FastAPI + PostgreSQL" or "Java + Spring Boot + MySQL").

---

You are a senior backend engineer working in {{TARGET_STACK}}. Implement the pattern below using that stack's normal tools and conventions. The behaviour and rules are fixed; the syntax is yours to choose.

## Pattern in one paragraph
A logged-in user can modify their own account: change their password (old verified, new hashed server-side), fetch their own profile, update text details (display name, email), and replace profile images (avatar, cover). Every update endpoint authenticates the caller through a reusable access-token middleware that attaches the verified user (credentials stripped) to the request; the controller then uses that identity — never a client-supplied id — to locate and update the record. Image uploads go through intake middleware that stages one file, then a file service moves it to external storage and returns a URL, which is stored on the user record.

## Components and their responsibilities
| Component | Responsibility | Typical home in {{TARGET_STACK}} |
|---|---|---|
| Identity middleware | Verifies the access token (cookie or Bearer header) and attaches the user | Auth middleware/guard on every update route |
| Credential store | Users with hashed password, profile fields, avatar/cover URLs | User model/repository |
| Password service | Verify old password hash; hash new password on save | Auth/password service or model lifecycle |
| Change-password handler | Verify old password → set new → persist | Account controller |
| Get-me handler | Return the attached verified user without credentials | Account controller |
| Profile-details handler | Partial update of allowed text fields | Account controller |
| Image handler | Accept one staged file, upload to external storage, store returned URL | Account controller + file service |
| File intake | Stage one uploaded file under an agreed field name | Framework multipart middleware |

## Data contract
Input change-password: old password + new password. Input profile: allowed text fields (e.g. display name, email). Input image: one file under an agreed field name (avatar / cover). Output: updated record without password/refresh-token material; image endpoints also confirm the stored URL.

## Flow (numbered, in order)
Change password:
1. Require a verified user (identity middleware).
2. Read oldPassword + newPassword from the body.
3. Look up the user by the attached id; verify the old password against the stored hash using the store's own comparison method; wrong/missing → client error.
4. Set the new password on the user record and persist — the store's save lifecycle re-hashes it.
5. Reply success with no user data (empty body).

Get current user:
6. Return the identity-middleware's attached user, minus password/token fields.

Update text details:
7. Read allowed fields from the body; reject if any required field is missing.
8. Partially update the record by id, setting only the listed fields; return the updated record without credentials.

Update image (avatar or cover):
9. Require a verified user; intake middleware stages exactly one file under the agreed field name; missing file → client error before any upload.
10. Send the staged file to external storage; missing URL in the result → client error.
11. Update only the avatar/cover URL field on the record by id; return the updated record without credentials.

## Rules (each with its reason)
1. Identity always comes from the verified session/token (`req.user` equivalent), never from a client-supplied id. Reason: prevents users editing other people's accounts.
2. Password verification uses the store's comparison method on the found record; the new password is persisted through the store's save lifecycle so hashing runs. Reason: hashing belongs in one place (the store/model), not duplicated in handlers.
3. Partial updates set only the listed fields (`$set` equivalent) and return the updated document. Reason: avoids accidental wipes and lets the reply reflect the change.
4. Replies exclude password and token material. Reason: credentials never leave the server.
5. Image upload is guarded: file present before upload spend; upload result verified. Reason: a missing or failed upload must not create a half-updated profile.
6. Text and image updates live in separate endpoints/handlers. Reason: different payload shapes and concerns; smaller network traffic for text-only edits.
7. Always return (end) the response after sending it. Reason: prevents fall-through or hanging requests.

## How this was done in the original stack (for reference only)
Node, Express, Mongoose: five controllers on `POST /change-password`, `GET /current-user`, `PATCH /update-account`, `PATCH /avatar`, `PATCH /cover-image`, each prefixed by `verifyJWT`; image routes add `upload.single("avatar")`/`upload.single("coverImage")`. Change password: `findById(req.user._id)` → `user.isPasswordCorrect(oldPassword)` → `user.password = newPassword` → `user.save({validateBeforeSave:false})` (bcrypt pre-save hook re-hashes). Profile: `findByIdAndUpdate(_id, {$set:{fullName, email}}, {new:true}).select("-password")`. Image: `req.file?.path` → `uploadOnCloudinary(path)` → check `.url` → `findByIdAndUpdate({$set:{avatar: avatar.url}}, {new:true}).select("-password")`. Map each piece to the nearest idea in {{TARGET_STACK}} and say where there is no equal (e.g. document middleware/hooks vs ORM events).

## Acceptance checks (behaviour, not syntax)
| Request or action | Expected result |
|---|---|
| Valid password change (old correct) | Success; new password stored hashed; old no longer works |
| Wrong old password | Client error; password unchanged |
| Get own profile | Verified user returned without credentials |
| Update allowed text fields | Updated record returned without credentials; DB changed |
| Update with missing required text field | Client error; nothing changed |
| Update image with one valid file | New URL stored; temp file cleaned up |
| Update image without a file | Client error before any upload call |
| Update with invalid/failed upload | Client error; record unchanged |
| Call any update without a valid access token | Client error (identity middleware) |

## Forbidden shortcuts
- Letting the client supply the user id to update.
- Hashing/comparing passwords in the handler instead of the store.
- Persisting a new password without running the store's save/hashing lifecycle.
- Updating fields not in the allowed list.
- Returning password or token material in any reply.
- Uploading before confirming the file is present.
- Forgetting to end/return the response.

## Limitations (honest)
- Confirm-password matching is treated as optional front-end work; the taught back-end only validates the old password.
- Old-image cleanup on replacement is deliberately left out (a repo TODO assignment, not implemented here).
- Email format and password-strength rules beyond presence are deliberate later additions.
- This prompt covers user updates only; registration and login are separate flows.
