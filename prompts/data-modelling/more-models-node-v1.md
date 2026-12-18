---
name: more-models
version: 1.0
variant: full
stack: Node.js (ESM) + Express + MongoDB (Mongoose)
category: data-modelling
depends_on: [user/user-model-node-v1.md]
source_videos: [23]
placeholders: [PROJECT_NAME]
status: reviewed
last_reviewed: 2026-12-17
---

# Engagement models (comment, like, playlist, tweet): full prompt

How to use: copy everything below the line and paste it into any AI assistant. Replace the placeholder values (table below). Keep the logic identical.

---

You are a senior Node.js backend engineer. Design the four engagement data models for {{PROJECT_NAME}} — Comment, Like, Playlist, Tweet — including their Mongoose schemas, field types, references, required fields, and timestamps. Follow the algorithm and rules below exactly. Do not redesign the logic. If a detail is unspecified, choose the safer option and say so.

## Non-negotiable rules
1. Model first, controller later: design the schemas completely before writing any controller. Reason: controllers depend on the model shape; changing models later breaks controllers.
2. Every reference field uses `Schema.Types.ObjectId` with a `ref` naming the target collection (e.g. `ref: "User"`). Reason: an ObjectId without `ref` is just an id, not a relation.
3. Add `{timestamps: true}` to every engagement schema. Reason: createdAt/updatedAt are needed for feeds, history, and moderation.
4. `content` (Comment, Tweet) and `name`/`description` (Playlist) are required where the design demands content to exist. Reason: an empty comment/tweet/playlist has no meaning.
5. Like is a **standalone** collection: `video`, `comment`, `tweet` are all optional ObjectId refs, and exactly one target is the intended design; `likedBy` (ref User) records who liked. Reason: one like can target a video, a comment, or a tweet — not embedded in any single doc.
6. Playlist `videos` is an array of ObjectId refs to `Video`. Reason: a playlist holds many videos.
7. Comment uses the `mongoose-aggregate-paginate-v2` plugin for paginated comment/video lists. Reason: comments and videos can be numerous; pagination is required.
8. Export each model (`Comment`, `Like`, `Playlist`, `Tweet`) from its own file in `src/models/`. Reason: one model per file, clear imports.
9. Controllers/routes for these models are a separate concern (assignment) — not part of this prompt. Reason: model design and controller logic are independent steps.
10. No secrets in models; env names only if configuration is ever needed. Reason: models never hold credentials.

## Placeholders
| Name | Meaning | Example |
|---|---|---|
| {{PROJECT_NAME}} | Project/app name | `chai-backend` |

## Data model
Depends on the existing User model (see depends_on prompt) and the existing Video model (from the data-modelling topic):
- **Comment:** `content` (String, required), `video` (ObjectId, ref Video), `owner` (ObjectId, ref User), timestamps + mongoose-aggregate-paginate-v2 plugin.
- **Like:** `video` (ObjectId, ref Video, optional), `comment` (ObjectId, ref Comment, optional), `tweet` (ObjectId, ref Tweet, optional), `likedBy` (ObjectId, ref User), timestamps.
- **Playlist:** `name` (String, required), `description` (String, required), `videos` (array of ObjectId, ref Video), `owner` (ObjectId, ref User), timestamps.
- **Tweet:** `content` (String, required), `owner` (ObjectId, ref User), timestamps.

## Configuration
No env vars required by these models themselves. JWT/auth env vars live in the depends_on prompt.

## Files to create (exact paths, in this order)
1. `src/models/comment.model.js`: comment schema + paginate plugin; export `Comment`.
2. `src/models/like.model.js`: like schema; export `Like`.
3. `src/models/playlist.model.js`: playlist schema; export `Playlist`.
4. `src/models/tweet.model.js`: tweet schema; export `Tweet`.

## Specification
- Comment reply/storage: content required; video + owner populated via refs; paginated via the plugin.
- Like storage: exactly one of video/comment/tweet set (application-level, not schema-enforced in the taught version); likedBy required.
- Playlist storage: name + description required; videos array may be empty initially; owner required.
- Tweet storage: content required; owner required.

## Sample code (minimal, commented)
TEACHER (repo final):
```js
// src/models/comment.model.js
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
export const Comment = mongoose.model("Comment", commentSchema);

// src/models/like.model.js
import mongoose, {Schema} from "mongoose";
const likeSchema = new Schema({
    video: { type: Schema.Types.ObjectId, ref: "Video" },
    comment: { type: Schema.Types.ObjectId, ref: "Comment" },
    tweet: { type: Schema.Types.ObjectId, ref: "Tweet" },
    likedBy: { type: Schema.Types.ObjectId, ref: "User" }
}, {timestamps: true});
export const Like = mongoose.model("Like", likeSchema);

// src/models/playlist.model.js
import mongoose, {Schema} from "mongoose";
const playlistSchema = new Schema({
    name: { type: String, required: true },
    description: { type: String, required: true },
    videos: [{ type: Schema.Types.ObjectId, ref: "Video" }],
    owner: { type: Schema.Types.ObjectId, ref: "User" }
}, {timestamps: true});
export const Playlist = mongoose.model("Playlist", playlistSchema);

// src/models/tweet.model.js
import mongoose, {Schema} from "mongoose";
const tweetSchema = new Schema({
    content: { type: String, required: true },
    owner: { type: Schema.Types.ObjectId, ref: "User" }
}, {timestamps: true});
export const Tweet = mongoose.model("Tweet", tweetSchema);
```
Why: each file is one model; refs name the target collection ("User", "Video", "Comment", "Tweet"); timestamps on all; pagination only on Comment.

UPGRADE (not taught): add indexes on `video`, `owner`, `likedBy`; enforce "exactly one like target" (one of video/comment/tweet) and "one like per user per target" via a unique compound index.

## Security
- Models contain no credentials; never put passwords/tokens in engagement models.
- Ref targets must match existing collection names ("User", "Video", "Comment", "Tweet").
- No real secrets; env names only.

## Tests and acceptance checks
| Check | Command or request | Expected result |
|---|---|---|
| Comment model exists | `import {Comment}` from comment.model.js | exports Comment model; content required |
| Like model flexible target | Like doc with video OR comment OR tweet + likedBy | accepts any single target |
| Playlist required fields | Playlist without name/description | Mongoose validation error |
| Tweet minimal | Tweet with content + owner | valid doc with timestamps |
| Paginate plugin | Comment schema has plugin | `commentSchema.plugin` called |

## Output format
Return, in order: (1) file tree of created/modified files; (2) code file by file (the four model files) with no TODOs; (3) how to verify each model imports and exports correctly; (4) test results for the table above; (5) limitations (incl. indexes/unique constraints upgrades).

## Forbidden shortcuts
- Using `ref` on a non-ObjectId field or omitting `ref` (then it's not a relation).
- Embedding likes inside the Video document instead of a standalone Like collection.
- Making `likedBy` optional when your design requires knowing who liked.
- Writing controllers in this prompt (they're a separate assignment).
- Hard-coding collection names that differ from the models (`Comment`, `Like`, `Playlist`, `Tweet`).

## Limitations (honest)
- The taught Like schema doesn't schema-enforce "exactly one target" or uniqueness per user/target (upgrade via indexes).
- Controllers/routes for comment/like/playlist/tweet are intentionally out of scope (next video's assignment).
- Pagination plugin is applied to Comment only (the taught scope); add to others if needed later.
