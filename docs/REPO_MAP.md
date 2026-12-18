# REPO_MAP.md

Read-only map of `sources/repo` (branch main). Paths relative to the repo root. Line numbers refer to `sources/repo` as of today; they can shift.

## 1. Folder tree of `src/`

- `src/app.js` — Express app setup (CORS, JSON/urlencoded limits, cookie-parser, static, route mounting).
- `src/index.js` — entry point: loads `.env` via dotenv, connects DB, listens on `PORT`.
- `src/constants.js` — `DB_NAME = "videotube"`.
- `src/db/index.js` — `connectDB()`: mongoose connect using `MONGODB_URI` + `/{DB_NAME}`.
- `src/routes/*.routes.js` — one router per resource.
- `src/controllers/*.controller.js` — one controller file per resource (user, video, tweet, comment, like, playlist, subscription, dashboard, healthcheck).
- `src/models/*.model.js` — one Mongoose model per resource (user, video, tweet, comment, like, playlist, subscription).
- `src/middlewares/auth.middleware.js` — `verifyJWT`.
- `src/middlewares/multer.middleware.js` — `upload` (Multer, disk storage into `public/temp`).
- `src/utils/ApiError.js` — custom error with `statusCode`, `data`, `message`, `success=false`, `errors`.
- `src/utils/ApiResponse.js` — response envelope with `statusCode`, `data`, `message`, `success=statusCode<400`.
- `src/utils/asyncHandler.js` — wraps async route handlers; forwards rejections to `next(err)`.
- `src/utils/cloudinary.js` — `uploadOnCloudinary(localFilePath)`: uploads to Cloudinary and deletes the local file.

## 2. Routes table (method, full path, middleware, controller function)

Mounted in `src/app.js` at `/api/v1/<resource>` (lines 33-41).

| Method | Full path | Middleware | Controller function |
|---|---|---|---|
| GET | /api/v1/healthcheck | — | healthcheck (healthcheck.controller.js) |
| POST | /api/v1/users/register | upload.fields([avatar, coverImage]) | registerUser |
| POST | /api/v1/users/login | — | loginUser |
| POST | /api/v1/users/logout | verifyJWT | logoutUser |
| POST | /api/v1/users/refresh-token | — | refreshAccessToken |
| POST | /api/v1/users/change-password | verifyJWT | changeCurrentPassword |
| GET | /api/v1/users/current-user | verifyJWT | getCurrentUser |
| PATCH | /api/v1/users/update-account | verifyJWT | updateAccountDetails |
| PATCH | /api/v1/users/avatar | verifyJWT, upload.single(avatar) | updateUserAvatar |
| PATCH | /api/v1/users/cover-image | verifyJWT, upload.single(coverImage) | updateUserAvatar counterpart updateUserCoverImage |
| GET | /api/v1/users/c/:username | verifyJWT | getUserChannelProfile |
| GET | /api/v1/users/history | verifyJWT | getWatchHistory |
| All tweet routes | /api/v1/tweets... | router.use(verifyJWT) | createTweet, getUserTweets, updateTweet, deleteTweet |
| All subscription routes | /api/v1/subscriptions... | router.use(verifyJWT) | toggleSubscription, getSubscribedChannels, getUserChannelSubscribers |
| All video routes | /api/v1/videos... | router.use(verifyJWT) | getAllVideos, getVideoById, publishAVideo, updateVideo, deleteVideo, togglePublishStatus |
| All comment routes | /api/v1/comments... | router.use(verifyJWT) | addComment, getVideoComments, updateComment, deleteComment |
| All like routes | /api/v1/likes... | router.use(verifyJWT) | toggleVideoLike, toggleCommentLike, toggleTweetLike, getLikedVideos |
| All playlist routes | /api/v1/playlist... | router.use(verifyJWT) | createPlaylist, getPlaylistById, updatePlaylist, deletePlaylist, addVideoToPlaylist, removeVideoFromPlaylist, getUserPlaylists |

Per-file route lines (grep output, `router.route(...)` and `router.use(...)`):

- `src/routes/user.routes.js`: register (POST, with upload.fields avatar/coverImage), login, logout (verifyJWT), refresh-token, change-password (verifyJWT), current-user (verifyJWT), update-account (verifyJWT), avatar (verifyJWT + upload.single), cover-image (verifyJWT + upload.single), c/:username (verifyJWT), history (verifyJWT).
- `src/routes/tweet.routes.js`: `router.use(verifyJWT)`, then POST / , GET /user/:userId, PATCH /:tweetId, DELETE /:tweetId.
- `src/routes/subscription.routes.js`: `router.use(verifyJWT)`, GET /c/:channelId, POST /c/:channelId, GET /u/:subscriberId.
- `src/routes/video.routes.js`: `router.use(verifyJWT)`, GET /, POST / (upload.fields videoFile+thumbnail), GET /:videoId, DELETE /:videoId, PATCH /:videoId (upload.single thumbnail), PATCH /toggle/publish/:videoId.
- `src/routes/comment.routes.js`: `router.use(verifyJWT)`, GET /:videoId, POST /:videoId, DELETE /c/:commentId, PATCH /c/:commentId.
- `src/routes/like.routes.js`: `router.use(verifyJWT)`, POST /toggle/v/:videoId, POST /toggle/c/:commentId, POST /toggle/t/:tweetId, GET /videos.
- `src/routes/playlist.routes.js`: `router.use(verifyJWT)`, POST /, PATCH /:playlistId, GET /:playlistId, DELETE /:playlistId, PATCH /add/:videoId/:playlistId, PATCH /remove/:videoId/:playlistId, GET /user/:userId.
- `src/routes/dashboard.routes.js`: `router.use(verifyJWT)`, GET /stats, GET /videos.
- `src/routes/healthcheck.routes.js`: GET / (no auth).

## 3. Models table (fields, refs, hooks, schema methods)

- `src/models/user.model.js` (`User`): username (String, required, unique, lowercase, trim, index), email (String, required, unique, lowercase [sic: lowecase typo in repo], trim), fullName (String, required, trim, index), avatar (String, required), coverImage (String), watchHistory ([ObjectId ref "Video"]), password (String, required), refreshToken (String). Options: timestamps. Hooks: `userSchema.pre("save")` hashes password with bcrypt (10 rounds) unless password unchanged. Methods: `isPasswordCorrect(password)`, `generateAccessToken()`, `generateRefreshToken()`.
- `src/models/video.model.js` (`Video`): videoFile (String, required, cloudinary URL), thumbnail (String, required), title (String, required), description (String, required), duration (Number, required), views (Number, default 0), isPublished (Boolean, default true), owner (ObjectId ref "User"). Plugin: mongoose-aggregate-paginate-v2 (pagination helpers).
- `src/models/tweet.model.js` (`Tweet`): content (String, required), owner (ObjectId ref "User"). timestamps.
- `src/models/comment.model.js` (`Comment`): content (String, required), video (ObjectId ref "Video"), owner (ObjectId ref "User"). Plugin: mongoose-aggregate-paginate-v2.
- `src/models/like.model.js` (`Like`): video (ref Video), comment (ref Comment), tweet (ref Tweet), likedBy (ref User). timestamps.
- `src/models/playlist.model.js` (`Playlist`): name (String, required), description (String, required), videos ([ObjectId ref "Video"]), owner (ref "User"). timestamps.
- `src/models/subscription.model.js` (`Subscription`): subscriber (ref "User"), channel (ref "User"). timestamps.

## 4. Env vars (names only)

`PORT`, `MONGODB_URI`, `CORS_ORIGIN`, `ACCESS_TOKEN_SECRET`, `ACCESS_TOKEN_EXPIRY`, `REFRESH_TOKEN_SECRET`, `REFRESH_TOKEN_EXPIRY`, `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`.

## 5. Dependencies (package.json)

dependencies: bcrypt ^5.1.1, cloudinary ^1.41.0, cookie-parser ^1.4.6, cors ^2.8.5, dotenv ^16.3.1, express ^4.18.2, jsonwebtoken ^9.0.2, mongoose ^8.0.0, mongoose-aggregate-paginate-v2 ^1.0.6, multer ^1.4.5-lts.1. devDependencies: nodemon ^3.0.1, prettier ^3.0.3. type: module (ESM).

## 6. Controllers: finished vs TODO

Finished (logic implemented):
- user.controller.js: registerUser, loginUser, logoutUser, refreshAccessToken, changeCurrentPassword, getCurrentUser, updateAccountDetails, updateUserAvatar, updateUserCoverImage, getUserChannelProfile, getWatchHistory.
- healthcheck.controller.js: healthcheck has only a TODO (body empty) — effectively unfinished.

TODO assignments (do not implement; student assignments from commit "Add assignment for students"):
- user.controller.js: delete old image (x2, in updateUserAvatar / updateUserCoverImage).
- tweet.controller.js: create tweet, get user tweets, update tweet, delete tweet.
- comment.controller.js: get all comments for a video, add a comment to a video, update a comment, delete a comment.
- like.controller.js: toggle like on video, toggle like on comment, toggle like on tweet, get all liked videos.
- playlist.controller.js: create playlist, get user playlists, get playlist by id, remove video from playlist, delete playlist, update playlist.
- subscription.controller.js: toggle subscription.
- dashboard.controller.js: get channel stats (total video views, total subscribers, total videos, total likes etc.), get all videos uploaded by the channel.
- video.controller.js: get all videos based on query, sort, pagination; get video, upload to cloudinary, create video; get video by id; update video details (title, description, thumbnail); delete video.
- healthcheck.controller.js: build a healthcheck response (OK status as JSON with a message).

## 7. Guess: which video built which file

Hints from `git log --diff-filter=A`:
- "add user and video model" (89c9dff, 2023-11-06) → src/models/user.model.js, src/models/video.model.js
- "Add subscription model" (11bccd7, 2023-12-19) → src/models/subscription.model.js
- "Add comment, like, playlist, and tweet models" (0150103, 2024-01-06) → src/models/comment.model.js, like.model.js, playlist.model.js, tweet.model.js
- "all setup configured" (acdad8d, 2023-11-19) → src/app.js, src/index.js, src/db, routes, middlewares, utils, package.json
- "Add assignment for students" (3fd289c, 2024-01-06) → TODO stubs in controllers/models
- Note: controllers and routes predate some models; attribution of each controller function to a video is UNVERIFIED (no transcripts yet).

## 8. Notes on interesting details

- `src/routes/user.routes.js` register uses `upload.fields` for avatar (maxCount 1) and coverImage (maxCount 1); login has no auth.
- Routes for tweet, subscription, video, comment, like, playlist, dashboard apply `verifyJWT` to the whole router via `router.use(verifyJWT)`.
- `verifyJWT` accepts the access token from cookie `accessToken` or from `Authorization: Bearer <token>`.
- `verifyJWT` sets `req.user` (user doc without password/refreshToken) via `User.findById(...).select("-password -refreshToken")`.
- `loginUser` sets cookies `accessToken` and `refreshToken` (httpOnly, secure) and also returns tokens in the JSON body.
- `refreshAccessToken` reads the refresh token from cookie or body, verifies with `REFRESH_TOKEN_SECRET`, checks it matches the stored `user.refreshToken`, then rotates tokens.
- `logoutUser` unsets the stored refresh token and clears the cookies.
- `src/models/user.model.js` has a typo `lowecase: true` on the email field (pre-existing; flagged in REVIEW.md plan).
- `src/index.js` has large commented-out old code (legacy).
- Multer disk storage destination is `./public/temp`; `public/temp/.gitkeep` exists.
