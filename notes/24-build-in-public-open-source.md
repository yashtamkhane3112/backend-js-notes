# 24: Build in public and open source

- Source: https://www.youtube.com/watch?v=3ouqT3lfiUE
- Transcript used: Hindi, original-language track (YouTube transcript panel, Hindi; yt-dlp code `hi-orig`)
- Repo files: none new — recap of the flow (models → controllers → routes → app.js) and the open-source assignment framing
- Group: none (concept/closing video). Notes only, no prompt.
- Status: drafted (R1 pending)

## 0. Revise card (read this first, 10 lines at most)
- Goal of this video in one line: Explain the "build in public / open source" assignment — learners fork the repo, complete the TODO controllers (video publish/get/update/delete/toggle, like, playlist, tweet, comment) themselves, and publish their work; no new code is taught.
- Use this when: you've finished the guided videos and want a self-directed capstone using the repo's existing models.
- 5 key points:
 1. The basic flow, repeated for every model: model → controller → routes → import in app.js under `/api/v1`.
 2. The repo already has all models (user, video, subscription, comment, like, playlist, tweet); controllers for comment/like/playlist/tweet are TODO assignments for the learner.
 3. Sample assignment tasks: publish a video (multer fields video+thumbnail → cloudinary, duration from cloudinary response), get video by id, update, delete, toggle publish status, like toggle on video/comment/tweet, playlist CRUD, comment routes.
 4. Router-level middleware: he applies `verifyJWT` at the file level for comment routes (all comment routes protected) instead of per-route.
 5. "Learn in public": publish what you learn; open-source contribution is encouraged but the teacher does NOT accept PRs on this repo (learners keep their own fork).
- The one thing people get wrong: waiting for solutions — the teacher explicitly says solutions aren't provided, so you learn by solving.

## 1. What the teacher taught (5 to 10 lines)
He frames this as the open-source capstone after the guided portion. He recaps the end-to-end flow once: create a model, write its controllers, wire routes, import routes in app.js — "this is all manual work, someone has to sit and do it."

- Assignment tasks he lists: get all videos (trickiest), publish a video (title, description, thumbnail, video file; multer `upload.fields([video, thumbnail])` in the routes; duration from cloudinary's video response), get video by id, update video, delete video, toggle publish status (publish ↔ unpublish), like toggle on video/comment/tweet, get videos you've liked (aggregation pipelines — challenging), playlist create/update/get-by-id/add-videos/remove, tweet, comment routes (all protected with router-level `verifyJWT`).
- Healthcheck controller: a GET that returns 200 + `{message: "everything is ok"}` — simple but a controller nonetheless.
- He notes comment routes are protected at the file level (router-level `verifyJWT`) so every comment action requires login.
- All code pushed to the open-source repo; he won't merge learner PRs — learners keep their own fork and host it themselves; if he likes a learner's assignment, he'll ask them to message him.
- "Learn in public" is the prime example: publish what you learn, others can download your repo and understand it.
- Comment target: 200 comments in 12 hours (small target, high impact).
- Encouragement: completing this assignment means you won't need to look back in backend; SD1/SD2 learners can level up to senior developer.


## 2. Concepts in simple words
| Term (Hindi term if used) | Simple meaning | Small example | Why it matters |
|---|---|---|---|
| Build in public | Share what you're learning openly | publish your forked repo | Others learn from your work; you build a portfolio |
| Open source | Code anyone can view, fork, use | GitHub repo public | No gatekeeping; learn from real repos |
| Fork | Your own copy of someone's repo | your GitHub → chai-backend-fork | You own it; teacher won't merge PRs into his |
| Pull request | Ask to merge your changes into a repo | not accepted here | Learners keep independent forks |
| Router-level middleware | `verifyJWT` applied once to a whole router file | all comment routes protected | Every comment action needs login |
| Healthcheck | Simple GET returning 200 OK | `GET /health` → "everything is ok" | Confirms the server is alive |
| TODO assignment | Empty controller stubs for learners | comment/like/playlist/tweet controllers | You write the logic; solutions not provided |
| Model → Controller → Route → app.js | The repeated end-to-end flow | comment model → comment controller → comment routes → mount | One pattern for every feature |

## 3. Where and why (what goes where)
- No source files are introduced or changed in this video. It references the whole `src/` tree and the learner's fork of the repo.
- The video is a pointer to the learner's self-practice: the assignment controllers live in the learner's own fork, not in `sources/repo` (read-only here).
- Nothing is implemented here; no TODO assignments are done by us (rule: don't implement repo TODOs).

## 4. Request flow
N/A — no endpoint is built in this video. It describes assignment endpoints the learner should build (publish video, like toggle, playlist CRUD, etc.).

## 5. Code walkthrough
N/A — this is a concept/assignment-framing video with no code written. The code it references lives in earlier videos' notes and in `sources/repo/src/` (read-only).

Demo moments (transcript only): healthcheck "everything is ok" controller; router-level `verifyJWT` on comment routes; commit + push of all code to open source.

## 6. Setup steps (numbered, each with a check)
No new code to set up here — this is the learner's self-practice phase. Suggested checks:
1. Fork the repo to your own GitHub (teacher won't accept PRs into his repo).
 Check: your fork exists; clone it locally.
2. Confirm `sources/repo/src/models/` has all 10 models (user, video, subscription, comment, like, playlist, tweet + any others).
 Check: all model files present.
3. Pick one assignment controller (suggested: publish video or like toggle) and write it end-to-end (model already exists → controller → route → mount in app.js).
 Check: endpoint responds; tested in Postman; no secrets committed.
4. Publish your progress (learn in public) — a repo, a short write-up, or a demo.
 Check: your work is publicly viewable.

## 7. Best practice
- TEACHER: repeat model→controller→route→app.js for every feature; don't wait for solutions; build in public; one model at a time.
- UPGRADE: after this guide, complete the repo's TODO controllers yourself as the capstone; add tests and a README to your fork.
- DIFF: none — concept only, no code to disagree with the repo about.

## 8. Gotchas and common mistakes
- Waiting for the teacher to provide solutions — he explicitly doesn't.
- Sending PRs to his repo — he won't merge them; keep your fork.

## 9. Production checklist
- [ ] Can state the model→controller→route→app.js flow
- [ ] Know which repo controllers are TODO (comment, like, playlist, tweet, video publish/get/update/delete/toggle)
- [ ] Have one assignment controller chosen for self-practice

## 10. Revision questions (5, with answers)
1. Q: What is the repeated flow for adding a feature?\n A: model → controller → routes → import/mount in app.js under /api/v1.\n2. Q: What does the teacher say about PRs to his repo?\n A: He won't accept them — learners keep their own fork and host it themselves.\n3. Q: Which routes are protected at the router (file) level?\n A: Comment routes — all comment actions require login via router-level verifyJWT.\n4. Q: What's the trickiest assignment task he names?\n A: "Get all videos" (the first assignment).\n5. Q: Is any code written in this video?\n A: No — concept/assignment framing only.

## 11. Timestamp index
| Time | Topic | Link |
|---|---|---|
| 00:00 | Intro; build in public / open source framing | https://www.youtube.com/watch?v=3ouqT3lfiUE&t=0s |
| 01:55 | Flow recap: model → controller → routes → app.js | https://www.youtube.com/watch?v=3ouqT3lfiUE&t=115s |
| 03:34 | Assignment tasks: publish video, get/update/delete/toggle video, like, playlist | https://www.youtube.com/watch?v=3ouqT3lfiUE&t=214s |
| 05:59 | Healthcheck controller (200 "everything is ok") | https://www.youtube.com/watch?v=3ouqT3lfiUE&t=359s |
| 07:29 | Router-level verifyJWT for all comment routes | https://www.youtube.com/watch?v=3ouqT3lfiUE&t=449s |
| 10:24 | Assignment importance; learn in public | https://www.youtube.com/watch?v=3ouqT3lfiUE&t=624s |
| 10:53 | End; 200-comment target in 12 hours | https://www.youtube.com/watch?v=3ouqT3lfiUE&t=653s |

## 12. DIFF / UNCLEAR / UNVERIFIED
- DIFF: none — concept only, no code.
- UNCLEAR: none material.
- UNVERIFIED: none — no code claimed.

## 13. Connects to
- Earlier notes this depends on: 08–23 (everything this recaps).
- Later notes that use this: 25 (final video — closing).
- Prompt file(s) made from this: none.
