# 21: How to write sub pipelines and routes

- Source: https://www.youtube.com/watch?v=qNnR7cuVliI
- Transcript used: Hindi, original-language track (YouTube transcript panel, Hindi; yt-dlp code `hi-orig`)
- Repo files: `src/controllers/user.controller.js` (`getWatchHistory`, lines 429–481), `src/routes/user.routes.js` (lines 21–48), `src/models/video.model.js` + `src/models/user.model.js` (lookup targets)
- Group: aggregation (videos 19–21). This is the group's LAST video → aggregation FULL/SHORT/NEUTRAL prompts written here.
- Status: drafted (R1 pending)

## 0. Revise card (read this first, 10 lines at most)
- Goal of this video in one line: Build `getWatchHistory` — an aggregation with a nested `$lookup` (videos → owner → users) that returns a user's watched videos with owner details — and wire all remaining user routes.
- Use this when: you need to join three collections in a nested fashion and shape each joined document before returning it.
- 5 key points:
 1. `req.user._id` is a string; in an aggregation `$match` you must wrap it in `new mongoose.Types.ObjectId(req.user._id)` — pipeline code is NOT auto-cast (a common interview point).
 2. First `$lookup` from "videos" on `localField "watchHistory"`, `foreignField "_id"`, as "watchHistory" — gets all watched video docs.
 3. Nested `$lookup` inside the first: from "users" on `localField "owner"`, `foreignField "_id"`, with a sub-`$project` that keeps only `fullName, username, avatar` — then unwrap with `$addFields {owner: {$first: "$owner"}}`.
 4. Return `user[0].watchHistory` (aggregate returns an array; take the first user doc, then its watchHistory array), 200 `ApiResponse(200,..., "Watch history fetched successfully")`.
 5. Wire routes in `user.routes.js`: all user routes secured with `verifyJWT` except `/login`, `/register`, `/refresh-token`; image routes add `upload.single(...)`.
- The one thing people get wrong: passing a raw string id to `$match _id` in aggregation (no match) — must be `new mongoose.Types.ObjectId(...)`.

## 1. What the teacher taught (5 to 10 lines)
He calls this a "plex" (complex) pipeline, more advanced than video 20's, and frames it as interview-level backend work. The design comes from a Figma watch-history screen: click history → list of watched videos with thumbnail, title, views — but only a few fields (owner name/avatar) are needed, not the whole video doc.

- Starts from `getWatchHistory`, `asyncHandler`.
- Interview digression: `req.user._id` gives a string; MongoDB's `_id` is an ObjectId. In `findById` Mongoose casts automatically, but in an aggregation pipeline the raw string is sent as-is, so `$match {_id: <string>}` matches nothing. Fix: `new mongoose.Types.ObjectId(req.user._id)` — requires the `new` keyword.
- Pipeline stage 1 `$match {_id: new mongoose.Types.ObjectId(req.user._id)}` — get the logged-in user doc.
- Pipeline stage 2 `$lookup from "videos" localField "watchHistory" foreignField "_id" as "watchHistory"` — joins all videos the user has watched (watchHistory is an array of video ids on the user).
- Nested lookup (stage inside stage 2's `pipeline`): for each video, `$lookup from "users" localField "owner" foreignField "_id" as "owner"`, with a sub-pipeline `$project {fullName:1, username:1, avatar:1}` so only the needed owner fields come back; then `$addFields {owner: {$first: "$owner"}}` to unwrap the owner array to a single object.
- Returns `user[0].watchHistory` — the array of videos, each now carrying a slimmed `owner` object. Response: `new ApiResponse(200, user[0].watchHistory, "Watch history fetched successfully")`. No top-level `$project` here (unlike video 20); no explicit 404-empty guard in repo.
- Routes wiring (the second half of the video): he walks through `user.routes.js` and adds/confirms every route — `/change-password`, `/current-user`, `/update-account` (PATCH), `/avatar` (PATCH + `upload.single("avatar")`), `/cover-image` (PATCH + `upload.single("coverImage")`), `/c/:username` (GET, from video 20), `/history` (GET, new) — each secured with `verifyJWT` except `/login`, `/register`, `/refresh-token`. Mentions Prettier formatting and commits ("add get watch history endpoint", "add new routes for user controller") with no PRs accepted.
- Register route uses `upload.fields([{name:"avatar",maxCount:1},{name:"coverImage",maxCount:1}])` (from video 14), distinct from `upload.single` used for updates.


## 2. Concepts in simple words
| Term (Hindi term if used) | Simple meaning | Small example | Why it matters |
|---|---|---|---|
| Sub pipeline | A pipeline nested inside another stage (here, inside `$lookup`) | lookup.pipeline = [lookup, addFields] | Lets you join + shape a related collection per matched doc |
| Nested $lookup | A lookup whose result is itself looked up | videos → owner → users | Reaches a third collection (owner user) through videos |
| new mongoose.Types.ObjectId | Converts a string id to a real ObjectId | `new mongoose.Types.ObjectId(req.user._id)` | Aggregation doesn't auto-cast strings; required for `$match _id` |
| $first | Takes the first element of an array | `{$first: "$owner"}` | Unwraps a single-element lookup array to an object |
| watchHistory | Array of watched video ids on the user doc | `watchHistory: [videoId1, videoId2]` | Source of the join in $lookup localField |
| verifyJWT | Middleware attaching the logged-in user | Applied to `/history` | Makes `req.user._id` available for the match |

## 3. Where and why (what goes where)
- **`src/controllers/user.controller.js` (lines 429–481):** `getWatchHistory` — nested-lookup aggregation. Why: read-only user data, placed next to `getUserChannelProfile`.
- **`src/routes/user.routes.js` (lines 21–48):** all user routes; `/history GET verifyJWT getWatchHistory` added here (line 48). Why: one file declares the full auth policy for user endpoints.
- **`src/models/video.model.js`:** first `$lookup from "videos"`. Why: watched videos live here.
- **`src/models/user.model.js`:** nested `$lookup from "users"` for the owner; also the root collection of `$match`. Why: owner details come from users.

## 4. Request flow (GET /api/v1/users/history)

| # | Step | File path | Lines (repo main) | What happens | Data in -> data out |
|---|---|---|---|---|---|
| 1 | GET /history | `src/routes/user.routes.js` | 48 | `verifyJWT, getWatchHistory` | request -> controller |
| 2 | Identity | `src/controllers/user.controller.js` | 433 | `req.user._id` → `new mongoose.Types.ObjectId(...)` | string -> ObjectId |
| 3 | Match user | `src/controllers/user.controller.js` | 430–435 | `$match {_id: ObjectId}` on User collection | id -> user doc |
| 4 | Lookup videos | `src/controllers/user.controller.js` | 437–442 | `$lookup from "videos" localField watchHistory foreignField _id as watchHistory` (+ nested pipeline) | user -> user + watchHistory videos |
| 5 | Nested lookup owner | `src/controllers/user.controller.js` | 444–458 | per video: `$lookup from "users" localField owner foreignField _id`, project fullName/username/avatar | video -> video + slim owner |
| 6 | Unwrap owner | `src/controllers/user.controller.js` | 460–466 | `$addFields {owner: {$first: "$owner"}}` | owner array -> owner object |
| 7 | Reply | `src/controllers/user.controller.js` | 472–480 | `user[0].watchHistory`, 200 `ApiResponse(...,"Watch history fetched successfully")` | array -> client |

## 5. Code walkthrough
**File:** `src/controllers/user.controller.js` (`getWatchHistory`, lines 429–481)
```js
const getWatchHistory = asyncHandler(async(req, res) => {
    const user = await User.aggregate([
        {
            $match: {
                _id: new mongoose.Types.ObjectId(req.user._id)
            }
        },
        {
            $lookup: {
                from: "videos",
                localField: "watchHistory",
                foreignField: "_id",
                as: "watchHistory",
                pipeline: [
                    {
                        $lookup: {
                            from: "users",
                            localField: "owner",
                            foreignField: "_id",
                            as: "owner",
                            pipeline: [
                                {
                                    $project: {
                                        fullName: 1,
                                        username: 1,
                                        avatar: 1
                                    }
                                }
                            ]
                        }
                    },
                    {
                        $addFields:{
                            owner:{
                                $first: "$owner"
                            }
                        }
                    }
                ]
            }
        }
    ])
    return res.status(200).json(new ApiResponse(200, user[0].watchHistory, "Watch history fetched successfully"))
})
```
- `new mongoose.Types.ObjectId(req.user._id)` — the `new` keyword is mandatory here (interview point).
- `watchHistory` (array of video ids) is `localField`; videos' `_id` is `foreignField`.
- Nested lookup projects only `fullName, username, avatar` — keeps the owner payload small.
- `$first: "$owner"` collapses the single-element owner array.
- Returns `user[0].watchHistory` — aggregate yields `[user]`, take element 0, then its watchHistory array.

**File:** `src/routes/user.routes.js` (lines 38–48)
```js
router.route("/change-password").post(verifyJWT, changeCurrentPassword)
router.route("/current-user").get(verifyJWT, getCurrentUser)
router.route("/update-account").patch(verifyJWT, updateAccountDetails)
router.route("/avatar").patch(verifyJWT, upload.single("avatar"), updateUserAvatar)
router.route("/cover-image").patch(verifyJWT, upload.single("coverImage"), updateUserCoverImage)
router.route("/c/:username").get(verifyJWT, getUserChannelProfile)
router.route("/history").get(verifyJWT, getWatchHistory)
```
- Plus `/register POST upload.fields([avatar, coverImage]) registerUser` (line 21) and `/login POST loginUser` (line 35), `/logout POST verifyJWT logoutUser` (line 38), `/refresh-token POST refreshAccessToken` (line 39, no verifyJWT).
- `upload.single` for one file (avatar/cover updates); `upload.fields` for register (avatar + coverImage together) — different Multer arity.

Demo/bug moments (transcript only): Prettier formatting discussed (cosmetic only); commit messages via Copilot; no PRs accepted so every learner keeps an identical codebase.

## 6. Setup steps (numbered, each with a check)
Prereqs: User model with `watchHistory` array (10), verifyJWT (16), Video model (05/06), Multer (11).
1. Add `getWatchHistory` controller: `$match {_id: new mongoose.Types.ObjectId(req.user._id)}`.
 Check: `new` keyword present; string id wrapped as ObjectId.
2. Stage 2 `$lookup from "videos" localField "watchHistory" foreignField "_id" as "watchHistory"` with a `pipeline` array.
 Check: watched videos joined into `watchHistory`.
3. Nested lookup inside stage 2: `$lookup from "users" localField "owner" foreignField "_id"` + sub `$project {fullName, username, avatar}`.
 Check: each video carries a slim `owner` (no email/password).
4. `$addFields {owner: {$first: "$owner"}}` to unwrap the owner array.
 Check: `owner` is an object, not a one-element array.
5. Return `user[0].watchHistory`, 200 `ApiResponse(200,..., "Watch history fetched successfully")`.
 Check: reply is an array of videos with owner details; no user-level secrets.
6. Wire `GET /history` with `verifyJWT` in `user.routes.js`; confirm all other user routes (`/change-password`, `/current-user`, `/update-account`, `/avatar`, `/cover-image`, `/c/:username`) use `verifyJWT`; image routes add `upload.single(...)`.
 Check: `npm run dev` boots; route references resolve.
7. Commit "add get watch history endpoint" + "add new routes for user controller"; push. No secrets committed.
 Check: GitHub shows controller + routes changes only.

## 7. Best practice
- TEACHER: wrap string ids in `new mongoose.Types.ObjectId` for aggregation `$match`; nest a `$lookup` pipeline inside another `$lookup` to reach a third collection; project only needed fields in the nested lookup; unwrap single-element arrays with `$first`; `upload.single` for one file, `upload.fields` for multiple.
- UPGRADE: add an explicit 404/empty guard for watch history; paginate the watch-history array for users with many videos; index `videos._id` and `users._id` (already indexed by default).
- DIFF: video 20's `getUserChannelProfile` returns `channel[0]` with a top-level `$project` and a 404 guard; video 21's `getWatchHistory` returns `user[0].watchHistory` directly with no top-level project and no empty guard — both are valid, repo is read-only so both are documented as-is.

## 8. Gotchas and common mistakes
- Passing `req.user._id` (a string) directly to `$match _id` in aggregation → no matches; must use `new mongoose.Types.ObjectId(...)`.
- Forgetting `new` before `mongoose.Types.ObjectId`.
- Returning `user` instead of `user[0].watchHistory` (extra wrapper / wrong shape).
- Projecting sensitive owner fields (email, password) in the nested lookup.
- Using `upload.fields` where `upload.single` is needed (gives `req.files` instead of `req.file`).
- Not securing `/history` with `verifyJWT` (would make `req.user` undefined).

## 9. Production checklist
- [ ] `$match _id` wrapped in `new mongoose.Types.ObjectId(req.user._id)`
- [ ] Nested `$lookup` from videos then users, with sub-project
- [ ] `$first` unwraps owner to an object
- [ ] Reply is `user[0].watchHistory` (array of videos + slim owner)
- [ ] `/history` secured with `verifyJWT`
- [ ] All user routes accounted for in `user.routes.js`

## 10. Revision questions (5, with answers)
1. Q: Why `new mongoose.Types.ObjectId(req.user._id)` instead of just `req.user._id`?\n A: Aggregation pipelines don't auto-cast strings to ObjectId, so a raw string `$match _id` matches nothing; `new ObjectId` is required (the video's interview point).\n2. Q: What does the nested `$lookup` do in `getWatchHistory`?\n A: For each watched video, joins the `users` collection on `owner == _id` and projects only `fullName, username, avatar`.\n3. Q: How is the owner array unwrapped to a single object?\n A: `$addFields {owner: {$first: "$owner"}}` takes the first element of the one-element lookup array.\n4. Q: What is returned to the client?\n A: `user[0].watchHistory` — the array of watched videos, each with a slim `owner` object; 200 `ApiResponse(..., "Watch history fetched successfully")`.\n5. Q: Which user routes are secured with `verifyJWT` in `user.routes.js`?\n A: `/logout`, `/change-password`, `/current-user`, `/update-account`, `/avatar`, `/cover-image`, `/c/:username`, `/history` — all except `/login`, `/register`, `/refresh-token`.

## 11. Timestamp index
| Time | Topic | Link |
|---|---|---|
| 00:00 | Intro; this is a complex/interview-level pipeline | https://www.youtube.com/watch?v=qNnR7cuVliI&t=0s |
| 06:28 | getWatchHistory start; req.user._id is a string (ObjectId interview point) | https://www.youtube.com/watch?v=qNnR7cuVliI&t=388s |
| 13:12 | Nested $lookup: videos -> owner -> users with sub-project | https://www.youtube.com/watch?v=qNnR7cuVliI&t=792s |
| 20:09 | Unwrap owner ($first) + response user[0].watchHistory | https://www.youtube.com/watch?v=qNnR7cuVliI&t=1209s |
| 26:55 | Route wiring: all user routes with verifyJWT (+ upload.single for images) | https://www.youtube.com/watch?v=qNnR7cuVliI&t=1615s |
| 30:10 | End; commit + push | https://www.youtube.com/watch?v=qNnR7cuVliI&t=1810s |

## 12. DIFF / UNCLEAR / UNVERIFIED
- DIFF: video 20's `getUserChannelProfile` has a top-level `$project` and a 404 empty guard; video 21's `getWatchHistory` returns `user[0].watchHistory` directly with neither. Both exist in repo main (read-only) and are documented as-is.
- UNCLEAR: whether `getWatchHistory` handles an empty watchHistory array (no guard shown) — returns an empty array.
- UNVERIFIED (spoken only): Prettier formatting details and commit-message wording; not material to the code. All pipeline + route code verified against repo in §5.

## 13. Connects to
- Earlier notes this depends on: 10 (user model + watchHistory), 16 (verifyJWT), 18 (image routes / upload.single), 20 (getUserChannelProfile pipeline style).
- Later notes that use this: 22 (series summary), 23 (more models — like/playlist/tweet).
- Prompt file(s) made from this: `prompts/aggregation/aggregation-node-v1.md` (FULL), `prompts/aggregation/aggregation-node-v1-short.md` (SHORT), `prompts/aggregation/aggregation-neutral-v1.md` (NEUTRAL) — group's last video; depends_on user-model + subscription + video-model concepts.