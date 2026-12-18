---
name: aggregation
version: 1.0
variant: full
stack: Node.js (ESM) + Express + MongoDB (Mongoose)
category: aggregation
depends_on: [user/user-model-node-v1.md]
source_videos: [19, 20, 21]
placeholders: [PROJECT_NAME]
status: reviewed
last_reviewed: 2026-12-17
---

# MongoDB aggregation pipelines (subscriber count, channel profile, watch history): full prompt

How to use: copy everything below the line and paste it into any AI assistant. Replace the placeholder values (table below). Keep the logic identical.

---

You are a senior Node.js backend engineer. Build MongoDB aggregation pipelines for {{PROJECT_NAME}} that answer these questions: (1) how many subscribers does a channel have, (2) which channels has a user subscribed to, (3) a channel's public profile with counts and a viewer-subscribed flag, (4) a user's watch history with owner details. Follow the algorithm and rules below exactly. Do not redesign the logic. If a detail is unspecified, choose the safer option and say so.

## Non-negotiable rules
1. Aggregation is an ordered array of stages; each stage's output is the next stage's input (`User.aggregate([stage1, stage2, ...])`). Put `$match` first to shrink the dataset. Reason: later stages run on fewer documents.
2. Wrap string ids in `new mongoose.Types.ObjectId(...)` before `$match {_id: ...}` — `req.user._id` is a string and aggregation does NOT auto-cast it, so a raw string never matches. Reason: the pipeline is sent to MongoDB as-is; this is a common interview/crash point.
3. Query the Subscription collection for subscriber logic: to count a channel's subscribers, match on `channel` (not `subscriber`); to list a user's subscriptions, match on `subscriber`. Reason: `subscriber` and `channel` both reference `User` but play opposite roles.
4. Use the collection name Mongoose derives (lowercase, plural): model `Subscription` → collection `subscriptions`, model `Video` → `videos`, model `User` → `users` in `from: "..."`. Reason: `$lookup from` names the collection, not the model.
5. `$lookup` joins without embedding: `localField` on the current doc, `foreignField` on the joined collection, `as` to name the resulting array. Reason: keeps documents small and avoids multi-megabyte arrays.
6. `$project` only the fields the client needs; never `password` or `refreshToken`. Reason: keeps network payload small and secrets out of replies.
7. `aggregate` returns an **array** — take `[0]` when you expect one document. Reason: `aggregate([...])` always yields `[]` or `[doc, ...]`.
8. For a nested join (three collections), put a `pipeline` array inside `$lookup` with its own `$lookup`/`$project`/`$addFields`, and unwrap single-element arrays with `{$first: "$field"}`. Reason: reaches a third collection and shapes each joined doc before returning.
9. All user-facing read routes that need viewer-relative data (e.g. isSubscribed) are secured with `verifyJWT` so `req.user._id` is available. Reason: identity must come from the verified token, not the client.

## Placeholders
| Name | Meaning | Example |
|---|---|---|
| {{PROJECT_NAME}} | Project/app name | `chai-backend` |

## Data model
Relies on existing models (see depends_on prompt for User): `Subscription({subscriber: ObjectId(ref User), channel: ObjectId(ref User), timestamps})` and `Video({owner: ObjectId(ref User), ...})`. `User.watchHistory` is an array of video ObjectIds. Never return `password`/`refreshToken` in any reply.

## Configuration
No new env vars beyond JWT secrets in the depends_on prompt.

## Files to create (exact paths, in this order)
1. `src/controllers/user.controller.js` (extend): add `getUserChannelProfile` and `getWatchHistory`; export them (alongside existing controllers).
2. `src/routes/user.routes.js` (extend): wire `GET /c/:username` (verifyJWT, getUserChannelProfile) and `GET /history` (verifyJWT, getWatchHistory); ensure every user route except `/login`, `/register`, `/refresh-token` uses `verifyJWT`; image routes add `upload.single(...)`.

## Specification
- `GET /c/:username`: match user by lowercased username; two `$lookup`s from `subscriptions` (foreignField `channel` → `subscribers`; foreignField `subscriber` → `subscribedTo`); `$addFields` with `subscribersCount`/`channelsSubscribedToCount` (`$size`) and `isSubscribed` (`$cond` + `$in` of `req.user._id` into `$subscribers.subscriber`); `$project` fullName, username, email, avatar, coverImage, subscribersCount, channelsSubscribedToCount, isSubscribed; return `channel[0]`, 404 if empty.
- `GET /history`: match `req.user._id` wrapped in `new mongoose.Types.ObjectId()`; `$lookup` from `videos` on `watchHistory`/`_id`; nested `$lookup` from `users` on `owner`/`_id` projecting `fullName, username, avatar`; `$addFields {owner: {$first: "$owner"}}`; return `user[0].watchHistory`, 200.
- Errors: 400 missing/invalid username; 404 channel not found; 500 aggregation failure (thrown to the central error formatter).

## Sample code (minimal, commented)
TEACHER (repo final, `src/controllers/user.controller.js`):
```js
const getUserChannelProfile = asyncHandler(async(req, res) => {
    const {username} = req.params
    if (!username?.trim()) {
        throw new ApiError(400, "username is missing")
    }
    const channel = await User.aggregate([
        {
            $match: { username: username?.toLowerCase() }
        },
        {
            $lookup: {
                from: "subscriptions",
                localField: "_id",
                foreignField: "channel",
                as: "subscribers"
            }
        },
        {
            $lookup: {
                from: "subscriptions",
                localField: "_id",
                foreignField: "subscriber",
                as: "subscribedTo"
            }
        },
        {
            $addFields: {
                subscribersCount: { $size: "$subscribers" },
                channelsSubscribedToCount: { $size: "$subscribedTo" },
                isSubscribed: {
                    $cond: {
                        if: { $in: [req.user?._id, "$subscribers.subscriber"] },
                        then: true,
                        else: false
                    }
                }
            }
        },
        {
            $project: {
                fullName: 1, username: 1, subscribersCount: 1,
                channelsSubscribedToCount: 1, isSubscribed: 1,
                avatar: 1, coverImage: 1, email: 1
            }
        }
    ])
    if (!channel?.length) {
        throw new ApiError(404, "channel does not exists")
    }
    return res.status(200).json(new ApiResponse(200, channel[0], "User channel fetched successfully"))
})

const getWatchHistory = asyncHandler(async(req, res) => {
    const user = await User.aggregate([
        {
            $match: { _id: new mongoose.Types.ObjectId(req.user._id) }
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
                                { $project: { fullName: 1, username: 1, avatar: 1 } }
                            ]
                        }
                    },
                    { $addFields: { owner: { $first: "$owner" } } }
                ]
            }
        }
    ])
    return res.status(200).json(new ApiResponse(200, user[0].watchHistory, "Watch history fetched successfully"))
})
```
Why: `getUserChannelProfile` answers "who owns this channel and how popular is it"; `getWatchHistory` answers "what did this user watch, and who owns each video". Both keep secrets out of replies.

UPGRADE (not taught): add indexes on `subscriptions.channel` / `subscriptions.subscriber`; paginate long watch-history / subscriber lists; add an explicit empty guard to `getWatchHistory`.

## Security
- Identity from `req.user` (verifyJWT), never from a client-supplied id.
- `$project` excludes `password`/`refreshToken`; nested lookup projects only `fullName, username, avatar` for owners.
- Aggregate errors surface to the central error formatter (no stack traces to client).
- No real secrets; env names only.

## Tests and acceptance checks
| Check | Command or request | Expected result |
|---|---|---|
| Channel profile valid | GET /c/:username with valid cookie | 200; fullName/username/email/avatar/coverImage/counts/isSubscribed; no password |
| Unknown channel | GET /c/:no-such-user | 404 |
| Username missing/blank | GET /c/ (empty) | 400 "username is missing" |
| isSubscribed true | logged-in viewer who subscribed | isSubscribed: true |
| Watch history valid | GET /history with valid cookie | 200; array of videos, each with owner {fullName,username,avatar} |
| Watch history empty | user with no watch history | 200; empty array |
| No token on /history | GET /history without cookie | 401 (verifyJWT) |

## Output format
Return, in order: (1) file tree of created/modified files; (2) code file by file (controller additions, route wiring) with no TODOs; (3) how to test with each endpoint (cookies from login); (4) test results for the table above; (5) limitations (incl. indexes/pagination upgrades).

## Forbidden shortcuts
- Matching `_id` with a raw string instead of `new mongoose.Types.ObjectId(...)`.
- Querying `subscriber` to count a channel's subscribers (must be `channel`).
- Using model name `Subscription` in `from` instead of collection `subscriptions`.
- Returning `password`/`refreshToken` in any reply.
- Returning the raw aggregate array without `[0]` when one doc is expected.
- Projecting owner email/password in the nested lookup.
- Not securing viewer-relative routes with `verifyJWT`.

## Limitations (honest)
- `getWatchHistory` returns the whole watchHistory array; paginate for very large histories (upgrade).
- No explicit empty guard on `getWatchHistory` in the taught version (upgrade).
- This prompt covers read-side aggregation only; write-side (toggle subscription) is a TODO assignment in the repo and is not implemented here.
