# 23: MongoDB models for like, playlist and tweet

- Source: https://www.youtube.com/watch?v=-5yWyE4AiVk
- Transcript used: Hindi, original-language track (YouTube transcript panel, Hindi; yt-dlp code `hi-orig`)
- Repo files: `src/models/comment.model.js`, `src/models/like.model.js`, `src/models/playlist.model.js`, `src/models/tweet.model.js` (all exist in repo main); `src/models/video.model.js` (referenced via ref)
- Group: none (more-models singleton). Notes + FULL prompt (`more-models`) written here; controllers for these models are the next video's assignment and are NOT implemented here.
- Status: drafted (R1 pending)

## 0. Revise card (read this first, 10 lines at most)
- Goal of this video in one line: Create the four remaining data models — Comment, Like, Playlist, Tweet — and show their schema design (fields, refs, timestamps); no controllers are built.
- Use this when: designing schema for engagement features (comments, likes, playlists, tweets) that reference User and Video.
- 5 key points:
 1. Comment: `content` (String, required), `video` (ObjectId ref Video), `owner` (ObjectId ref User), timestamps, plus `mongoose-aggregate-paginate-v2` plugin.
 2. Like: `video`, `comment`, `tweet` (all ObjectId refs, optional — a like can target any one), `likedBy` (ObjectId ref User), timestamps — an independent like model, not embedded in video.
 3. Playlist: `name` (String, required), `description` (String, required), `videos` (array of ObjectId ref Video), `owner` (ObjectId ref User), timestamps.
 4. Tweet: `content` (String, required), `owner` (ObjectId ref User), timestamps — the simplest model (community-post style).
 5. All four files are created in `src/models/` and exported as `Comment`, `Like`, `Playlist`, `Tweet`. Controllers for them are intentionally NOT built here (next video = assignment).
- The one thing people get wrong: assuming likes live inside the video doc — here Like is a standalone collection so one like can point at a video OR comment OR tweet.

## 1. What the teacher taught (5 to 10 lines)
He returns after a break (asks learners to catch up / fix bugs) and says the major backend portion is done; what's left is assignment-style work. First he creates the four remaining model files (`touch comment.model.js` etc.) in `src/models/`, then designs each schema live.

- Comment schema walkthrough: `content` (String, required), `video` (ObjectId → ref "Video"), `owner` (ObjectId → ref "User"), `{timestamps: true}`, and he adds the `mongooseAggregatePaginate` plugin (pagination for comments/videos). Exported as `Comment`.
- Like schema: `video` (ref Video), `comment` (ref Comment), `tweet` (ref Tweet) — all optional ObjectIds; `likedBy` (ref User); timestamps. He stresses it's flexible: you like a video, a comment, or a tweet — one Like doc points at one target.
- Playlist schema: `name` (required), `description` (required), `videos` (array of ObjectId → ref Video), `owner` (ref User), timestamps. Standalone entity; one owner; multiple video refs.
- Tweet schema: `content` (required), `owner` (ref User), timestamps — smallest model.
- He copies/pastes between files and fixes indentation as he goes.
- Commit + push: "add comment playlist tweet models". Then he previews the next video: he'll provide controller code samples (empty functions with guidelines) as an assignment for learners to implement — so like/playlist/tweet/comment controllers are deliberately not written here.
- He briefly re-mentions the Video model fields (thumbnail, title, description, duration, views, published toggle, owner) as things they'll handle.


## 2. Concepts in simple words
| Term (Hindi term if used) | Simple meaning | Small example | Why it matters |
|---|---|---|---|
| Schema | Shape of a document: fields + types | `{content: String, required: true}` | Defines what can be stored |
| ref | Points to another collection's document | `ref: "Video"` | Lets you join/relate collections |
| ObjectId | MongoDB's document id type | `Schema.Types.ObjectId` | The id type used for references |
| timestamps | Auto `createdAt`/`updatedAt` | `{timestamps: true}` | Knows when a doc was made/changed |
| Standalone model | A collection on its own, not embedded | Like collection | One like can target video/comment/tweet |
| Array of refs | Multiple references in one field | `videos: [ObjectId(ref Video)]` | A playlist holds many videos |
| mongoose-aggregate-paginate-v2 | Pagination plugin for aggregate results | `commentSchema.plugin(mongooseAggregatePaginate)` | Paginate comments/videos |
| Assignment | Repo controllers left empty for learners | like/playlist/tweet controllers | Not implemented here, per rules |

## 3. Where and why (what goes where)
- **`src/models/comment.model.js`:** comment schema + paginate plugin. Why: comments belong to a video and an owner.
- **`src/models/like.model.js`:** like schema. Why: independent like collection targeting video/comment/tweet + likedBy user.
- **`src/models/playlist.model.js`:** playlist schema. Why: a user's curated list of videos.
- **`src/models/tweet.model.js}`:** tweet schema. Why: community-post content with an owner.
- All reference `src/models/user.model.js` (owner/likedBy) and `src/models/video.model.js` (video) — models from earlier videos.
- Controllers/routes for these models: NOT built here; they're the assignment in the next video. Per project rules, not implemented.

## 4. Request flow
N/A — no controller or route is built in this video. The schemas only define storage; request flows come when the assignment controllers are written (next video, not implemented here per rules).

## 5. Code walkthrough
**File:** `src/models/comment.model.js` (repo main, lines 1–27)
```js
import mongoose, {Schema} from "mongoose";
import mongooseAggregatePaginate from "mongoose-aggregate-paginate-v2";

const commentSchema = new Schema(
    {
        content: { type: String, required: true },
        video: { type: Schema.Types.ObjectId, ref: "Video" },
        owner: { type: Schema.Types.ObjectId, ref: "User" }
    },
    { timestamps: true }
);
commentSchema.plugin(mongooseAggregatePaginate);
export const Comment = mongoose.model("Comment", commentSchema)
```
- `mongooseAggregatePaginate` plugin added (pagination dependency already in package.json).
- `video` and `owner` are ObjectId refs to Video and User.

**File:** `src/models/like.model.js` (repo main, lines 1–24)
```js
const likeSchema = new Schema({
    video: { type: Schema.Types.ObjectId, ref: "Video" },
    comment: { type: Schema.Types.ObjectId, ref: "Comment" },
    tweet: { type: Schema.Types.ObjectId, ref: "Tweet" },
    likedBy: { type: Schema.Types.ObjectId, ref: "User" }
}, {timestamps: true})
export const Like = mongoose.model("Like", likeSchema)
```
- `video`/`comment`/`tweet` are all optional — exactly one target is the intended design (one like, one target).
- `likedBy` records which user made the like.

**File:** `src/models/playlist.model.js` (repo main, lines 1–26)
```js
const playlistSchema = new Schema({
    name: { type: String, required: true },
    description: { type: String, required: true },
    videos: [{ type: Schema.Types.ObjectId, ref: "Video" }],
    owner: { type: Schema.Types.ObjectId, ref: "User" }
}, {timestamps: true})
export const Playlist = mongoose.model("Playlist", playlistSchema)
```
- `videos` is an array of ObjectId refs (a playlist contains many videos).

**File:** `src/models/tweet.model.js` (repo main, lines 1–15)
```js
const tweetSchema = new Schema({
    content: { type: String, required: true },
    owner: { type: Schema.Types.ObjectId, ref: "User" }
}, {timestamps: true})
export const Tweet = mongoose.model("Tweet", tweetSchema)
```
- Smallest model: content + owner + timestamps.

Demo moments (transcript only): copy-paste between files, indentation fixes, commit "add comment playlist tweet models" + push; next video previews empty controller samples as the assignment.

## 6. Setup steps (numbered, each with a check)
No new code to add — the four models already exist in `sources/repo` (read-only). Review steps:
1. Confirm all four model files exist and export `Comment`, `Like`, `Playlist`, `Tweet`.
 Check: `Test-Path` True for all four; each exports its model.
2. Confirm each model's required fields and refs match the schema taught (content/name required; video/owner/likedBy refs).
 Check: field names and `ref` values match §5.
3. Confirm `mongoose-aggregate-paginate-v2` is a repo dependency and used on Comment.
 Check: package.json lists it; `commentSchema.plugin(...)` present.
4. Do NOT write like/playlist/tweet/comment controllers — they're the next video's assignment.
 Check: `src/controllers/` has no like/playlist/tweet/comment controller files (they remain TODO).

## 7. Best practice
- TEACHER: model first, controller later; copy-paste between similar schemas but fix indentation; refs point to the target collection name; timestamps on every engagement model.
- UPGRADE: add indexes on frequently-queried refs (`video`, `owner`, `likedBy`); consider a unique constraint so a user can't like the same target twice.
- DIFF: Like is a standalone collection here (flexible target), not an array embedded in Video — a deliberate choice he explains; controllers are the assignment (not taught, not implemented).

## 8. Gotchas and common mistakes
- Assuming `likedBy` is optional — it's the core of a like (who liked); make it required if your design demands it.
- Forgetting `ref` on an ObjectId field — then it's just an id, not a relation.
- Treating the `videos` array in Playlist as required/non-empty — it's optional in the taught schema.
- Trying to implement the controllers now — they're the assignment, deliberately left out.

## 9. Production checklist
- [ ] comment.model.js: content required, video+owner refs, timestamps, paginate plugin
- [ ] like.model.js: video/comment/tweet optional refs, likedBy ref, timestamps
- [ ] playlist.model.js: name+description required, videos array of refs, owner ref, timestamps
- [ ] tweet.model.js: content required, owner ref, timestamps
- [ ] All four exported; controllers left as assignment (not implemented here)

## 10. Revision questions (5, with answers)
1. Q: What fields does the Comment schema have and which plugin does it use?\n A: `content` (String, required), `video` (ref Video), `owner` (ref User), timestamps; `mongoose-aggregate-paginate-v2` plugin.\n2. Q: What does a Like document point at?\n A: One of `video`/`comment`/`tweet` (optional ObjectId refs) plus `likedBy` (ref User) — a standalone like collection.\n3. Q: What are Playlist's required fields?\n A: `name` and `description` (both String, required); plus `videos` (array of refs to Video) and `owner` (ref User).\n4. Q: What is the Tweet schema?\n A: `content` (String, required), `owner` (ref User), timestamps — the simplest model.\n5. Q: Are the like/playlist/tweet/comment controllers implemented in this video?\n A: No — next video is the assignment with empty controller samples; not implemented here per the rules.

## 11. Timestamp index
| Time | Topic | Link |
|---|---|---|
| 00:00 | Intro; return after break, assignment direction | https://www.youtube.com/watch?v=-5yWyE4AiVk&t=0s |
| 10:27 | Remaining models recap: user/video/subscription done; playlist/like/comments/tweet left | https://www.youtube.com/watch?v=-5yWyE4AiVk&t=627s |
| 13:56 | Creating model files in src/models/ | https://www.youtube.com/watch?v=-5yWyE4AiVk&t=836s |
| 15:44 | Comment schema: content, video ref, owner ref, timestamps, paginate plugin | https://www.youtube.com/watch?v=-5yWyE4AiVk&t=944s |
| 20:36 | Like schema: video/comment/tweet optional refs, likedBy | https://www.youtube.com/watch?v=-5yWyE4AiVk&t=1236s |
| 22:37 | Playlist schema: name, description, videos array, owner | https://www.youtube.com/watch?v=-5yWyE4AiVk&t=1357s |
| 26:19 | Tweet schema: content, owner | https://www.youtube.com/watch?v=-5yWyE4AiVk&t=1579s |
| 28:22 | Commit + push models; next video = controller assignment | https://www.youtube.com/watch?v=-5yWyE4AiVk&t=1702s |
| 30:07 | End | https://www.youtube.com/watch?v=-5yWyE4AiVk&t=1807s |

## 12. DIFF / UNCLEAR / UNVERIFIED
- DIFF: Like is designed as a standalone collection with optional video/comment/tweet refs (flexible target) rather than an array embedded in Video; he explains this choice. Controllers for these models are NOT built here (assignment in next video) — per the "no TODO assignments" rule, nothing is implemented.
- UNCLEAR: whether exactly one of video/comment/tweet should be set per Like (intended design, not enforced by schema).
- UNVERIFIED: none — all four model files verified against repo in §5.

## 13. Connects to
- Earlier notes this depends on: 05/06 (data-modelling; video model exists), 10 (user model — owner/likedBy refs).
- Later notes that use this: none in this guide (controllers are the learner's assignment per the teacher).
- Prompt file(s) made from this: `prompts/data-modelling/more-models-node-v1.md` (FULL) — schema design prompt; depends_on user-model.