# 20: Learn MongoDB aggregation pipelines

- Source: https://www.youtube.com/watch?v=fDTf1mk-jQg
- Transcript used: Hindi, original-language track (YouTube transcript panel, Hindi; yt-dlp code `hi-orig`)
- Repo files: `src/controllers/user.controller.js` (`getUserChannelProfile`, lines 357–427), `src/routes/user.routes.js` (line 47), `src/models/subscription.model.js` (collection `subscriptions`)
- Group: aggregation (videos 19–21). This video builds `getUserChannelProfile`; `getWatchHistory` begins at line 429 but is finished in video 21.
- Status: drafted (R1 pending)

## 0. Revise card (read this first, 10 lines at most)
- Goal of this video in one line: Write the `getUserChannelProfile` controller — one aggregation pipeline that fetches a channel user plus subscriber count, subscribed-channel count, and whether the logged-in viewer has subscribed.
- Use this when: you need to join the User collection with the Subscription collection twice and compute derived counts/flags per document.
- 5 key points:
 1. Aggregation = stages; each stage's output feeds the next stage's input (`db.collection.aggregate([stage1, stage2,...])`).
 2. `$match` first: find the channel user doc directly by `username` (lowercased, trimmed) — no separate `findById` needed.
 3. Two `$lookup` stages, both `from: "subscriptions"` (Mongoose lowercases/pluralizes model `Subscription` → collection `subscriptions`): one with `foreignField: "channel"` (channel's subscribers), one with `foreignField: "subscriber"` (channels this user subscribed to).
 4. `$addFields`: `subscribersCount`/`channelsSubscribedToCount` via `$size`, and `isSubscribed` via `$cond` + `$in` (is `req.user?._id` present in the subscribers?).
 5. `$project` only the fields the frontend needs (fullName, username, email, avatar, coverImage, counts, isSubscribed) — excludes password/refreshToken/timestamps; return `channel[0]` (aggregate returns an array), 404 if empty.
- The one thing people get wrong: aggregate returns an **array**, so you must take `[0]`; and you must match on `channel` (not `subscriber`) to count a channel's subscribers (carried over from video 19).

## 1. What the teacher taught (5 to 10 lines)
He stresses this video only makes sense if video 19 (subscription model) is understood, and frames aggregation as an "intermediate/higher-level" topic not usually expected at SD1 level. He opens MongoDB Atlas docs to show the aggregation operations reference, then writes the pipeline in code.

- Pipeline is an array of stage objects; each stage transforms the documents passed to it.
- First stage `$match`: `username: username?.toLowerCase` after a `username?.trim` guard → 400 `ApiError(400, "username is missing")` if blank.
- Two `$lookup`s against the `subscriptions` collection:
 - subscribers: `localField "_id"`, `foreignField "channel"`, `as "subscribers"`.
 - subscribedTo: `localField "_id"`, `foreignField "subscriber"`, `as "subscribedTo"`.
- He notes Mongoose converts the model name `Subscription` to the lowercase plural collection `subscriptions` — use that in `from`.
- `$addFields`: `subscribersCount: {$size: "$subscribers"}`, `channelsSubscribedToCount: {$size: "$subscribedTo"}`, and `isSubscribed` via `$cond { if: {$in: [req.user?._id, "$subscribers.subscriber"]}, then: true, else: false }` — tells the frontend whether the viewer already subscribed.
- `$project`: only `fullName, username, subscribersCount, channelsSubscribedToCount, isSubscribed, avatar, coverImage, email` (1 each); password/refreshToken/timestamps are left out.
- `aggregate` returns an array; he returns `channel[0]` with `new ApiResponse(200, channel[0], "User channel fetched successfully")`. If `!channel?.length`, 404 `"channel does not exists"` (repo wording).
- Route: `GET /c/:username` with `verifyJWT`, wired in `user.routes.js` line 47 — so `req.user?._id` is available for `isSubscribed`.
- He recommends `console.log`-ing the aggregate result to inspect the data type while debugging.
- `getWatchHistory` (history tab) is mentioned as "not in this video, too much" — deferred to video 21.


## 2. Concepts in simple words
| Term (Hindi term if used) | Simple meaning | Small example | Why it matters |
|---|---|---|---|
| Aggregation pipeline | Ordered stages that transform documents one after another | match → lookup → addFields → project | Output of one stage = input of the next |
| $match | Filter stage, like a WHERE clause | `{username: "chaitaurcode"}` | Cuts the dataset early |
| $lookup | Join stage from another collection | `from: "subscriptions", foreignField: "channel"` | Brings in related docs without embedding |
| localField / foreignField | The field on each side of the join | local `_id`, foreign `channel` | Must match the actual schema field names |
| $addFields | Adds computed fields to each doc | `subscribersCount: {$size:...}` | Derives counts/flags not stored on disk |
| $size | Length of an array | `{$size: "$subscribers"}` | Counts array elements |
| $cond | Ternary if/then/else in aggregation | `{if:..., then: true, else: false}` | Computes boolean flags like isSubscribed |
| $in | Checks if a value is in an array | `{$in: [req.user._id, "$subscribers.subscriber"]}` | Has the viewer subscribed to this channel? |
| $project | Picks which fields to return | `{fullName: 1, email: 1}` | Keeps network payload small, hides secrets |
| Aggregate returns an array | `User.aggregate([...])` → `[doc]` | `channel[0]` | Must index into the result |

## 3. Where and why (what goes where)
- **`src/controllers/user.controller.js` (lines 357–427):** `getUserChannelProfile` — the whole aggregation pipeline. Why: it's a user-profile read, so it lives in the user controller next to `getCurrentUser`.
- **`src/routes/user.routes.js` (line 47):** `router.route("/c/:username").get(verifyJWT, getUserChannelProfile)`. Why: public-ish profile read but needs `verifyJWT` so `req.user._id` is available for `isSubscribed`.
- **`src/models/subscription.model.js`:** queried via `$lookup from: "subscriptions"`. Why: the two lookup stages join against it.
- **`src/models/user.model.js`:** the collection being aggregated (`User.aggregate`). Why: the channel is a user document.

## 4. Request flow (GET /api/v1/users/c/:username)

| # | Step | File path | Lines (repo main) | What happens | Data in -> data out |
|---|---|---|---|---|---|
| 1 | GET /c/:username | `src/routes/user.routes.js` | 47 | `verifyJWT, getUserChannelProfile` | request -> controller |
| 2 | Guard | `src/controllers/user.controller.js` | 360–362 | `username?.trim` empty → ApiError 400 "username is missing" | params -> pass/400 |
| 3 | Match channel | `src/controllers/user.controller.js` | 364–369 | `$match {username: username?.toLowerCase}` on User collection | username -> 0 or 1 user docs |
| 4 | Lookup subscribers | `src/controllers/user.controller.js` | 371–377 | `$lookup from "subscriptions" localField _id foreignField channel as subscribers` | user -> user + subscribers array |
| 5 | Lookup subscribedTo | `src/controllers/user.controller.js` | 378–385 | `$lookup from "subscriptions" localField _id foreignField subscriber as subscribedTo` | user -> + subscribedTo array |
| 6 | Add counts + flag | `src/controllers/user.controller.js` | 386–402 | `$addFields`: subscribersCount, channelsSubscribedToCount via `$size`; isSubscribed via `$cond`/`$in` | doc -> enriched doc |
| 7 | Project | `src/controllers/user.controller.js` | 403–416 | `$project` fullName, username, email, avatar, coverImage, counts, isSubscribed (1 each) | enriched doc -> safe subset |
| 8 | Reply | `src/controllers/user.controller.js` | 418–426 | empty → 404 "channel does not exists"; else 200 `ApiResponse(200, channel[0],...)` | array -> first element + client |

## 5. Code walkthrough
**File:** `src/controllers/user.controller.js` (`getUserChannelProfile`, lines 357–427)
```js
const getUserChannelProfile = asyncHandler(async(req, res) => {
    const {username} = req.params
    if (!username?.trim()) {
        throw new ApiError(400, "username is missing")
    }
    const channel = await User.aggregate([
        {
            $match: {
                username: username?.toLowerCase()
            }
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
                subscribersCount: {$size: "$subscribers"},
                channelsSubscribedToCount: {$size: "$subscribedTo"},
                isSubscribed: {
                    $cond: {
                        if: {$in: [req.user?._id, "$subscribers.subscriber"]},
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
```
- `username?.toLowerCase` — he stores usernames lowercased; optional chaining guards undefined.
- Both lookups read from `subscriptions` (the collection name Mongoose derives from model `Subscription`).
- `$in: [req.user?._id, "$subscribers.subscriber"]` — checks the viewer's id inside the array of subscriber objects. Requires `verifyJWT` on the route.
- Returns `channel[0]` because aggregate yields an array; 404 guard on `!channel?.length`.

**File:** `src/routes/user.routes.js` (line 47)
```js
router.route("/c/:username").get(verifyJWT, getUserChannelProfile)
```
- Image routes (`/avatar`, `/cover-image`) from video 18 sit nearby; this read route is also protected.

Demo/bug moments (transcript only): typo fixes from the previous video already pushed; `getWatchHistory` stub visible in repo (line 429) but explicitly deferred ("not in this video"); console.log advice for inspecting aggregate output.

## 6. Setup steps (numbered, each with a check)
Prereqs: User model (10), Subscription model (19), verifyJWT (16).
1. Add guard: `if (!username?.trim) throw new ApiError(400, "username is missing")`.
 Check: empty/missing username -> 400.
2. Stage 1 `$match {username: username?.toLowerCase}` on `User.aggregate([...])`.
 Check: valid username returns the channel doc; wrong case still matches (lowercased).
3. Stage 2 `$lookup from "subscriptions" localField "_id" foreignField "channel" as "subscribers"`.
 Check: channel with subscribers gets a non-empty `subscribers` array.
4. Stage 3 `$lookup from "subscriptions" localField "_id" foreignField "subscriber" as "subscribedTo"`.
 Check: user's own subscriptions appear in `subscribedTo`.
5. Stage 4 `$addFields`: `subscribersCount`/`channelsSubscribedToCount` (`$size`), `isSubscribed` (`$cond` + `$in` of `req.user?._id` into `$subscribers.subscriber`).
 Check: counts are numbers; `isSubscribed` true when viewer subscribed, false otherwise.
6. Stage 5 `$project`: fullName, username, email, avatar, coverImage, subscribersCount, channelsSubscribedToCount, isSubscribed (all `1`); no password/refreshToken.
 Check: reply excludes password/refreshToken/timestamps.
7. Return `channel[0]`, 404 `ApiError(404, "channel does not exists")` when empty; else 200 `ApiResponse(200, channel[0], "User channel fetched successfully")`.
 Check: unknown username -> 404; known -> 200 single object.
8. Wire `GET /c/:username` with `verifyJWT` in `user.routes.js`; export controller; commit + push (no secrets).
 Check: route boots; `npm run dev` clean.

## 7. Best practice
- TEACHER: put `$match` first to shrink the dataset; `$lookup` joins without embedding; `$project` only what's needed; aggregate returns an array so take `[0]`; use `verifyJWT` so `req.user` is available for viewer-relative flags like `isSubscribed`.
- UPGRADE: add indexes on `subscriptions.channel` and `subscriptions.subscriber` so the two lookups scale; paginate if a channel has huge subscriber lists.
- DIFF: video describes the count field as "subscribedTo count"; repo names it `channelsSubscribedToCount`; the `isSubscribed` `$in` checks `"$subscribers.subscriber"`; 404 message is `"channel does not exists"` (repo wording, kept as-is since repo is read-only).

## 8. Gotchas and common mistakes
- Forgetting aggregate returns an array → accessing fields on `undefined`; must use `channel[0]`.
- Querying `subscriber` to count a channel's subscribers (must be `channel`) — the video-19 trap, repeated here.
- Using model name `Subscription` in `from` — must use collection name `subscriptions`.
- Projecting password or refreshToken — leaks secrets.
- Not guarding `username` → crash on `.toLowerCase` of undefined.
- Returning the whole array instead of `channel[0]`.

## 9. Production checklist
- [ ] `$match` first, then two `$lookup`s against `subscriptions`
- [ ] `subscribersCount` / `channelsSubscribedToCount` via `$size`
- [ ] `isSubscribed` via `$cond` + `$in` with `req.user?._id`
- [ ] `$project` excludes password/refreshToken/timestamps
- [ ] Return `channel[0]`; 404 on empty
- [ ] Route protected with `verifyJWT`

## 10. Revision questions (5, with answers)
1. Q: Why is `$match` placed first in the pipeline?\n A: It filters early so every later stage works on a smaller dataset (lines 364–369).\n2. Q: What collection name is used in `from` for the `$lookup` stages and why?\n A: `subscriptions` — Mongoose derives the collection name by lowercasing + pluralizing the model `Subscription` (lines 372, 380).\n3. Q: How is `isSubscribed` computed?\n A: `$cond` with `$in: [req.user?._id, "$subscribers.subscriber"]` → true if the logged-in viewer is among the channel's subscribers (lines 394–400).\n4. Q: What is returned to the client and why `[0]`?\n A: `channel[0]` — `User.aggregate` returns an array, and after `$match` on username there's at most one channel doc (lines 418–426).\n5. Q: Which fields are intentionally excluded from the reply?\n A: password, refreshToken, createdAt, updatedAt — `$project` lists only the safe subset (lines 403–416).

## 11. Timestamp index
| Time | Topic | Link |
|---|---|---|
| 00:01 | Intro; aggregation framed as intermediate/production-level | https://www.youtube.com/watch?v=fDTf1mk-jQg&t=1s |
| 05:13 | Aggregation = stages; docs reference | https://www.youtube.com/watch?v=fDTf1mk-jQg&t=313s |
| 13:28 | getUserChannelProfile: username guard + $match | https://www.youtube.com/watch?v=fDTf1mk-jQg&t=808s |
| 19:45 | First $lookup: subscribers from subscriptions (foreignField channel) | https://www.youtube.com/watch?v=fDTf1mk-jQg&t=1185s |
| 21:38 | Second $lookup: subscribedTo (foreignField subscriber) | https://www.youtube.com/watch?v=fDTf1mk-jQg&t=1298s |
| 25:03 | $addFields: counts + isSubscribed ($cond/$in) | https://www.youtube.com/watch?v=fDTf1mk-jQg&t=1503s |
| 28:23 | $project: safe field subset | https://www.youtube.com/watch?v=fDTf1mk-jQg&t=1703s |
| 32:00 | Aggregate returns an array; take channel[0] | https://www.youtube.com/watch?v=fDTf1mk-jQg&t=1920s |
| 34:15 | 404 if empty; 200 ApiResponse channel[0] | https://www.youtube.com/watch?v=fDTf1mk-jQg&t=2055s |
| 36:39 | End; getWatchHistory deferred to next video | https://www.youtube.com/watch?v=fDTf1mk-jQg&t=2199s |

## 12. DIFF / UNCLEAR / UNVERIFIED
- DIFF: video speaks of the count field as "subscribedTo count"; repo names it `channelsSubscribedToCount`; `isSubscribed` checks `"$subscribers.subscriber"`; 404 message `"channel does not exists"` (kept as repo wording). Repo is read-only, so these are documented, not corrected.
- UNCLEAR: whether `getWatchHistory` (line 429) was touched in this video — transcript says deferred; it's present in repo main, so it was completed in video 21.
- UNVERIFIED: exact console.log usage shown; described as a debugging tip only. All pipeline code verified against repo in §5.

## 13. Connects to
- Earlier notes this depends on: 10 (user model), 16 (verifyJWT on the route), 19 (subscription model; match-on-channel trap).
- Later notes that use this: 21 (sub pipelines + getWatchHistory, the group's last video).
- Prompt file(s) made from this: none yet — the aggregation prompt is written at video 21 (group's last video).