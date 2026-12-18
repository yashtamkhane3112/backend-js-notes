---
name: aggregation
version: 1.0
variant: short
stack: Node.js (ESM) + Express + MongoDB (Mongoose)
category: aggregation
depends_on: [user/user-model-node-v1.md]
source_videos: [19, 20, 21]
placeholders: [PROJECT_NAME]
status: reviewed
last_reviewed: 2026-12-17
---

# MongoDB aggregation pipelines: short prompt

Copy everything below the line into any AI. Replace the placeholder values.

---

Role: senior Node.js backend engineer.
Task: Build aggregation pipelines for {{PROJECT_NAME}} — channel profile (subscriber count, isSubscribed flag) and user watch history (nested lookup with owner details).
Stack: Node (ESM), Express, Mongoose.
Placeholder: {{PROJECT_NAME}} = project name.

Files to create (in order):
1. `src/controllers/user.controller.js` — add `getUserChannelProfile` and `getWatchHistory`; export them.
2. `src/routes/user.routes.js` — wire `GET /c/:username` and `GET /history`, each with `verifyJWT`; image routes keep `upload.single(...)`.

Rules (the ones that break things if ignored):
1. Put `$match` first; each stage feeds the next.
2. Wrap string ids: `$match {_id: new mongoose.Types.ObjectId(req.user._id)}` — raw strings never match in aggregation.
3. Count a channel's subscribers by matching on `channel` (not `subscriber`) in the `subscriptions` collection.
4. `$lookup from` uses the collection name: model `Subscription` → `subscriptions`, `Video` → `videos`, `User` → `users`.
5. Nested `$lookup` for watch history: videos → owner → users; project only `fullName, username, avatar`; unwrap with `$first`.
6. `$project` only needed fields; never password/refreshToken.
7. `aggregate` returns an array — return `channel[0]` / `user[0].watchHistory`.
8. Secure viewer-relative routes (`/c/:username`, `/history`) with `verifyJWT`.

Acceptance checks:
- GET /c/:username → 200 safe profile with counts + isSubscribed; unknown → 404; blank → 400
- GET /history → 200 array of videos each with slim owner; no token → 401
- No password/refreshToken in any reply; .env secret names only

Do not:
- Match `_id` with a raw string; query `subscriber` for channel count; use model names in `from`; leak secrets; return raw aggregate array

Full version: `prompts/aggregation/aggregation-node-v1.md`
