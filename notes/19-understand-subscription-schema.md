# 19: Understand the subscription Schema

- Source: https://www.youtube.com/watch?v=4_Ge2QEcT8k
- Transcript used: Hindi, original-language track (YouTube transcript panel, Hindi; yt-dlp code `hi-orig`)
- Repo files: `src/models/subscription.model.js` (lines 1–12), `src/controllers/subscription.controller.js` (lines 1–28, all TODO stubs), `src/models/user.model.js` (referenced via `ref: "User"`)
- Group: aggregation (videos 19–21). This video is theory/diagram only — no controller code built.
- Status: drafted (R1 pending)

## 0. Revise card (read this first, 10 lines at most)
- Goal of this video in one line: Understand WHY a separate Subscription model exists (subscriber + channel, both refs to User) and what questions it must answer — before aggregation pipelines are written in video 21.
- Use this when: designing a many-to-many "follow/subscribe" relation where both sides are users, and arrays are not the right tool.
- 5 key points:
 1. One document per subscription: `{ subscriber: ObjectId(User), channel: ObjectId(User), timestamps }`. Not arrays on the user doc.
 2. Arrays of subscriber IDs were rejected: millions of subscribers → push/pull/rearrange is expensive and hits document-size limits.
 3. Question A (channel's subscribers): find Subscription docs where `channel == X`, count them.
 4. Question B (user's subscribed channels): find Subscription docs where `subscriber == X`, list the `channel` values.
 5. Trap: to count a channel's subscribers, match on `channel`, NOT on `subscriber`. The video repeats this because learners mix them up.
- The one thing people get wrong: treating `subscriber` and `channel` as the same thing. Both are User IDs, but they play different roles in each document.

## 1. What the teacher taught (5 to 10 lines)
He opens with an engagement ask (~400 comments that day) and thanks viewers who caught typos, then lists fixes already committed and pushed (typo in subscriber schema — a missing letter; direct `res.json` instead of `ApiResponse` in `getCurrentUser`; missing `await` on DB calls; missing `_id` in `updateAccountDetails`). He then pivots to the day's topic: the subscription model, taught on pen+iPad (diagrams, no code), because the next video's aggregation pipelines won't make sense without it.

- Why a separate model instead of a `subscribers` array on User: a channel can have millions of subscribers; pushing/pulling/rearranging a million-ID array is expensive and error-prone (DSA reasoning).
- The `Subscription` schema (repo `subscription.model.js`): `subscriber` (ObjectId, ref User — the one subscribing) + `channel` (ObjectId, ref User — the one being subscribed to), plus Mongoose `timestamps`. Both fields are User IDs but mean different things.
- One document is created every time someone subscribes to a channel; one user can subscribe to many channels (many docs with same `subscriber`), one channel can have many subscribers (many docs with same `channel`).
- Question A: "How many subscribers does channel X have?" → find docs where `channel == X`, count them. He walks through A/B/C subscribing to "Chai aur Code" → 3 docs → 3 subscribers.
- Question B: "Which channels has user C subscribed to?" → find docs where `subscriber == C`, collect the `channel` values (Chai aur Code, Hitesh Choudhary, freeCodeCamp).
- The recurring trap: learners try to count a channel's subscribers by finding `subscriber == channelId`. Wrong — match on `channel`.
- He explicitly says he won't implement old-image deletion for avatars (utility function requested by commenters) — it stays a TODO assignment, not spoon-fed.
- No new controller code in this video. `subscription.controller.js` in the repo contains three TODO stubs (`toggleSubscription`, `getUserChannelSubscribers`, `getSubscribedChannels`) — deliberately not implemented here (per rules, TODO assignments are not done).


## 2. Concepts in simple words
| Term (Hindi term if used) | Simple meaning | Small example | Why it matters |
|---|---|---|---|
| Subscription model | A separate collection recording each subscribe action | `{subscriber: A, channel: "Chai aur Code"}` | Keeps follow/unfollow scalable |
| subscriber | The user who clicks Subscribe | user A | One side of the relation |
| channel | The user/content page being subscribed to | "Chai aur Code" | The other side of the relation |
| ref: "User" | Mongoose reference pointing to the User collection | both subscriber and channel ref User | Lets populate/join with user data later |
| One document per subscription | Each subscribe action creates its own doc | A subscribes to Chai aur Code → 1 doc | Avoids giant arrays on a single user doc |
| Array approach | Storing all subscriber IDs in one array on the channel | `subscribers: [A, B, C,...]` | Rejected: slow to update, size-limited |
| Aggregate pipeline | Multi-stage data processing (next video) | match → group → count | Answers the two questions efficiently |
| TODO assignment | Repo code left unfinished for learners | old-image delete utility | Not implemented here, per rules |

## 3. Where and why (what goes where)
- **`src/models/subscription.model.js`:** the schema taught in this video (subscriber + channel refs to User, timestamps). Why: the data structure that video 21's aggregation will query.
- **`src/controllers/subscription.controller.js`:** three TODO stubs exist (`toggleSubscription`, `getUserChannelSubscribers`, `getSubscribedChannels`). Not implemented in this video, and deliberately left alone per the "don't implement TODO assignments" rule.
- **`src/models/user.model.js`:** both Subscription fields reference this collection (`ref: "User"`). Why: subscriber and channel are both users.
- No routes or controllers are wired in this video.

## 4. Request flow
N/A — this video teaches the schema and query logic only; no HTTP request/response flow is built. The flows that use this model are built in video 21 (aggregation pipelines for subscriber count and subscribed channels).

## 5. Code walkthrough
**File:** `src/models/subscription.model.js` (repo main, lines 1–12)
```js
import mongoose, {Schema} from "mongoose"

const subscriptionSchema = new Schema({
    subscriber: {
        type: Schema.Types.ObjectId, // one who is subscribing
        ref: "User"
    },
    channel: {
        type: Schema.Types.ObjectId, // one to whom 'subscriber' is subscribing
        ref: "User"
    }
}, {timestamps: true})

export const Subscription = mongoose.model("Subscription", subscriptionSchema)
```
- `subscriber` and `channel` are both `ObjectId` referencing `User`, but they are NOT interchangeable: `subscriber` initiated the action, `channel` received it.
- `{timestamps: true}` adds `createdAt`/`updatedAt` automatically.
- The model is exported as `Subscription` for use by controllers (which remain TODO stubs).

**Repo stub (not implemented):** `src/controllers/subscription.controller.js` (lines 9–22)
```js
const toggleSubscription = asyncHandler(async (req, res) => {
    const {channelId} = req.params
    // TODO: toggle subscription
})
// controller to return subscriber list of a channel
const getUserChannelSubscribers = asyncHandler(async (req, res) => {
    const {channelId} = req.params
})
// controller to return channel list to which user has subscribed
const getSubscribedChannels = asyncHandler(async (req, res) => {
    const { subscriberId } = req.params
})
```
- Marked `TODO` — per project rules these assignments are not implemented here. They will be built with aggregation in video 21.

Demo/bug moments (transcript only): typo fixes committed & pushed (missing letter in schema, `ApiResponse` envelope vs direct JSON, missing `await`, missing `_id`); old-image deletion offered as a learner utility (not built).

## 6. Setup steps (numbered, each with a check)
This video adds no runnable code — the schema already exists in `sources/repo` (read-only). Steps are conceptual:
1. Confirm `src/models/subscription.model.js` exists with `subscriber` and `channel`, both `ref: "User"`, `{timestamps: true}`.
 Check: `Test-Path` True; both fields present.
2. Confirm `src/controllers/subscription.controller.js` contains the three TODO stubs and nothing more.
 Check: `toggleSubscription`, `getUserChannelSubscribers`, `getSubscribedChannels` each present with `// TODO`.
3. Do NOT implement the stubs or the old-image-delete utility — these are TODO assignments.
 Check: repo unchanged (read-only).
4. Be able to answer both questions from the model: channel's subscriber count (match `channel`) and user's subscribed channels (match `subscriber`).
 Check: can write the two find queries in plain English.

## 7. Best practice
- TEACHER: a separate Subscription document per subscribe action scales far better than a growing subscribers array; both sides of the relation reference `User`; match on `channel` to count a channel's subscribers, match on `subscriber` to list a user's subscriptions.
- UPGRADE: add indexes on `subscriber` and `channel` for query performance; consider a unique compound index `{subscriber: 1, channel: 1}` to prevent duplicate subscriptions.
- DIFF: video shows only the model + diagram; the repo's controller stubs are empty TODOs — nothing to copy.

## 8. Gotchas and common mistakes
- Counting a channel's subscribers by querying `subscriber == channelId` — wrong field; must query `channel`.
- Treating `subscriber` and `channel` as interchangeable just because both are User IDs.
- Assuming the controller stubs are implemented — they are `TODO` and intentionally empty.
- Trying to store millions of IDs in one array (rejected approach).

## 9. Production checklist
- [ ] Subscription schema has subscriber + channel, both refs to User
- [ ] timestamps enabled
- [ ] Controller stubs remain TODO (not implemented here)
- [ ] Can state both queries (channel → count subscribers; user → list channels)

## 10. Revision questions (5, with answers)
1. Q: Why not store subscribers as an array on the User/channel document?\n A: Millions of subscribers make push/pull/rearrange expensive and risk document-size limits; one document per subscription scales better.\n2. Q: What are the two fields in the Subscription schema and what do they reference?\n A: `subscriber` and `channel`, both `ObjectId` with `ref: "User"`.\n3. Q: How do you find how many subscribers a channel has?\n A: Find Subscription docs where `channel == <channelId>` and count them.\n4. Q: How do you find which channels a user has subscribed to?\n A: Find Subscription docs where `subscriber == <userId>` and collect the `channel` values.\n5. Q: Are the subscription controller stubs implemented in this video?\n A: No — `toggleSubscription`, `getUserChannelSubscribers`, `getSubscribedChannels` are TODO stubs, deliberately not implemented (aggregation comes in video 21).

## 11. Timestamp index
| Time | Topic | Link |
|---|---|---|
| 00:01 | Intro; engagement ask (~400 comments) | https://www.youtube.com/watch?v=4_Ge2QEcT8k&t=1s |
| 02:22 | Typo fixes recap (schema letter, ApiResponse, await, _id) | https://www.youtube.com/watch?v=4_Ge2QEcT8k&t=142s |
| 04:35 | Why a separate subscription model | https://www.youtube.com/watch?v=4_Ge2QEcT8k&t=275s |
| 07:00 | Array-of-IDs approach rejected (millions of subscribers) | https://www.youtube.com/watch?v=4_Ge2QEcT8k&t=420s |
| 09:01 | Subscription schema: subscriber + channel refs to User | https://www.youtube.com/watch?v=4_Ge2QEcT8k&t=541s |
| 11:07 | One document per subscription; A/B/C example | https://www.youtube.com/watch?v=4_Ge2QEcT8k&t=667s |
| 13:52 | Channel's subscriber count: match channel, count docs | https://www.youtube.com/watch?v=4_Ge2QEcT8k&t=832s |
| 15:55 | User's subscribed channels: match subscriber, list channels | https://www.youtube.com/watch?v=4_Ge2QEcT8k&t=955s |
| 17:50 | Trap: don't query subscriber to count a channel's subscribers | https://www.youtube.com/watch?v=4_Ge2QEcT8k&t=1070s |
| 19:13 | Next video: aggregation pipelines | https://www.youtube.com/watch?v=4_Ge2QEcT8k&t=1153s |
| 20:09 | End | https://www.youtube.com/watch?v=4_Ge2QEcT8k&t=1209s |

## 12. DIFF / UNCLEAR / UNVERIFIED
- DIFF: Video teaches only the model + diagram; repo `subscription.controller.js` has three TODO stubs (`toggleSubscription`, `getUserChannelSubscribers`, `getSubscribedChannels`) — not implemented here, per the "no TODO assignments" rule. Old-image deletion for avatars is offered as a learner utility, not built.
- UNCLEAR: exact typo fixed in the schema (he says a missing letter); not material to the model structure.
- UNVERIFIED (spoken only): the commenter-requested old-image-delete utility function — not implemented; marked as a learner TODO.

## 13. Connects to
- Earlier notes this depends on: 10 (user model, ref target), 18 (update controllers; typo fixes recap references them).
- Later notes that use this: 20 (aggregation intro), 21 (aggregation pipelines that query Subscription).
- Prompt file(s) made from this: none yet — the aggregation prompt is written at video 21 (group's last video).