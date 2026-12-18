# 05: Data modelling for backend with mongoose

- Source: https://www.youtube.com/watch?v=VbGl3msgce8
- Transcript used: Hindi, original-language track (YouTube transcript panel, Hindi; yt-dlp code `hi-orig`)
- Repo files: `src/models/user.model.js`, `src/models/video.model.js`, `src/models/subscription.model.js`, `src/models/tweet.model.js`, `src/models/like.model.js`, `src/models/playlist.model.js`, `src/models/comment.model.js` (pattern references; final videotube models — see DIFF)
- Group: data-modelling
- Status: reviewed (R1 2026-12-17)

## 0. Revise card (read this first, 10 lines at most)
- Goal of this video in one line: Decide what data to store (fields + relations on paper) before any code or DB choice, then express it as Mongoose schemas/models.
- Use this when: starting any new project/feature — fields first, database debate later.
- 5 key points:
 1. First question is never "which database?" — it is "what data will we store, in what fields/formats?"
 2. One extra field (photo, date of birth) changes the whole structure and logic — so field lists come first.
 3. Every Mongoose model is the same 3 lines: import mongoose → schema → `mongoose.model(name, schema)`.
 4. Field objects unlock validation: `type`, `required`, `unique`, `lowercase`, `default`, custom messages.
 5. Relations = `Schema.Types.ObjectId` + `ref: "<ModelName>"`; arrays of refs = `[ { type: ObjectId, ref:... } ]`.
- The one thing people get wrong: Jumping into login/controllers (or MySQL-vs-Mongo debates) before the field list exists.

## 1. What the teacher taught (5 to 10 lines)
He opens with a corporate story: freshers hired for a minor project immediately started writing login controllers, while experienced developers first question scope and data — freshers code fast, experience questions first. The first backend question is always *what data will be stored* (username, email, photo, password, date of birth — and in what format), not which database to pick; that debate comes later. Professional modelling has paid tools (Moon Modeler, which generates Mongoose code from diagrams; Eraser.io for diagram-as-code), but with no tool access the professional fallback is pen and paper: draw screens as field lists, because one added field (a photo, a DOB) changes the entire structure and logic. Login is only validation of already-stored data, so modelling starts from the registration form. He then exercises this on a todo app (User → major Todo with subtodos array → SubTodo; fields like title/content, `complete` boolean, colour, `createdBy` ref) purely on paper. In StackBlitz (online practice; CodeSandbox/Codespaces/Replit named as alternatives) he installs only Mongoose and builds three model files with an invariant 3-line boilerplate, teaches the field-object form (`type`, `required: true`, custom required messages, `unique`, `lowercase`), the second schema argument `{ timestamps: true }`, and relations via `Schema.Types.ObjectId` + `ref`, including arrays of refs. He closes by deferring database connection and ecommerce/hospital modelling practice to the next video.

## 2. Concepts in simple words
| Term (Hindi term if used) | Simple meaning | Small example | Why it matters |
|---|---|---|---|
| Data modelling | Deciding what data exists, its fields, formats, and relations | Todo paper exercise: User → Todo → SubTodo fields | Wrong fields = rewiring the whole app later |
| Field | One stored data point with a format | `email: String` | Field list is the project blueprint |
| Schema | The structure definition passed to Mongoose | `new mongoose.Schema({...})` | DB enforces this shape on every save |
| Model | A named, usable schema registered with Mongoose | `mongoose.model("User", userSchema)` | Code interacts with models, not raw collections |
| Collection name | Model name becomes plural + lowercase in MongoDB | `User` → `users`, `Todo` → `todos` | Interview favourite; explains DB contents |
| Required | Field must be present or save fails | `required: true`, or `[true, 'Password is required']` | Validation inside the DB layer, not only controllers |
| Unique / lowercase | No duplicates allowed; stored lowercased | Email: `unique: true, lowercase: true` | Login identifiers must be canonical |
| Default | Value used when field is omitted | `complete: { type: Boolean, default: false }` | Sensible initial state without client input |
| Timestamps | Auto `createdAt`/`updatedAt` fields | Second schema argument `{ timestamps: true }` | Every model gets audit times for free |
| Ref / ObjectId | Pointer to a document of another model | `createdBy: { type: Schema.Types.ObjectId, ref: "User" }` | How relations exist in MongoDB |
| Array of refs | Many pointers to another model in one field | `subTodos: [{ type: ObjectId, ref: "SubTodo" }]` | One-to-many without a join table |

## 3. Where and why (what goes where)
Video practice layout (StackBlitz sandbox; final repo layout is `src/models/*.model.js`):

- **`models/todos/user.model.js` (demo):** the User character. Why the `.model.js` suffix: pure readability/industry convention — the file is still plain JavaScript, nothing technical changes.
- **`models/todos/todo.model.js` (demo):** major todo (content/title, `complete` default false, `createdBy` → User ref, `subTodos` array of SubTodo refs, timestamps). Why a separate file per character: each document type gets its own schema/model, mirroring how the final repo splits one model per file.
- **`models/todos/sub-todo.model.js` (demo):** subtodo (content/title required, `complete` default false, optional `createdBy` → User). Why naming consistency matters: he insists `model` vs `models` (either) must not be mixed inside one codebase — inconsistency, not the choice, is the bad practice.
- **Schema variable vs model export:** the schema stays file-local (`const userSchema =...`); only the model is exported (`export const User = mongoose.model("User", userSchema)`) because other files import models, and the boilerplate never changes — only the field discussion does.
- **Final repo pattern (for reference):** `src/models/user.model.js` shows the same field-object form grown up (unique/lowercase/trim/index, refs array `watchHistory`, custom password message, timestamps) — see §5 and DIFF in §12.

## 4. Request flow (only if the video has a request path)
N/A — modelling practice only. No database connection is made and no request path exists in this video (explicitly deferred: connection comes in later videos; repo connection is `src/db/index.js`, built in video 08).

## 5. Code walkthrough
Video practice models (no DB connection in this video). SOURCE: transcript only for the todo demo (shown on screen); repo excerpts below are lines from repo main.

**File:** `models/todos/todo.model.js` (video demo — practice file, not in repo)
```js
import mongoose from "mongoose";

const todoSchema = new mongoose.Schema(
  {
    content: {
      type: String,
      required: true,
    },
    complete: {
      type: Boolean,
      default: false,
    },
    createdBy: {
      type: mongoose.Schema.Types.ObjectId,
      ref: "User",
    },
    subTodos: [
      {
        type: mongoose.Schema.Types.ObjectId,
        ref: "SubTodo",
      },
    ],
  },
  { timestamps: true }
);

export const Todo = mongoose.model("Todo", todoSchema);
```
- Line 1 + last line: the invariant 3-line frame (import → schema → model). `mongoose.model(name, schema)` answers its two compulsory questions: model name (`"Todo"` → collection `todos`) and basis schema.
- `content` object form: `type: String` (always first) + `required: true` (save fails without it, enforced by Mongoose even if a controller forgets to check).
- `complete` with `default: false`: new todos start incomplete without the client sending anything.
- `createdBy`: special type `mongoose.Schema.Types.ObjectId` (capital O, capital I in `ObjectId`) **plus** compulsory next-line `ref: "User"` — the ref string must be the model name exactly as registered in `mongoose.model("User",...)`; keeping both names identical is the standard practice.
- `subTodos` array of refs: square-bracket shorthand is the common professional form; the array holds SubTodo ObjectIds, each element's shape governed by the SubTodo model itself.
- `{ timestamps: true }` as second argument (plural `timestamps` — called out as the most common spelling mistake): Mongoose auto-adds `createdAt`/`updatedAt`.
- What breaks if removed: `ref` line → Mongoose doesn't know which model the ObjectId points to (populates/joins fail); `required` → empty documents save silently; array brackets → only one subtodo could ever be linked.

Repo final pattern (lines from repo main):

**File:** `src/models/user.model.js` (lines 5 to 44)
```js
const userSchema = new Schema(
    {
        username: {
            type: String,
            required: true,
            unique: true,
            lowercase: true,
            trim: true, 
            index: true
        },
        email: {
            type: String,
            required: true,
            unique: true,
            lowecase: true,
            trim: true, 
        },
        fullName: {
            type: String,
            required: true,
            trim: true, 
            index: true
        },
        avatar: {
            type: String, // cloudinary url
            required: true,
        },
        coverImage: {
            type: String, // cloudinary url
        },
        watchHistory: [
            {
                type: Schema.Types.ObjectId,
                ref: "Video"
            }
        ],
        password: {
            type: String,
            required: [true, 'Password is required']
        },
```
- Lines 7–27: field-object form with `unique`, `lowercase`, `trim`, `index` — the exact options taught at lines 256–261 of the transcript, plus `trim`/`index` added in the final project.
- Lines 35–40: array-of-refs in the wild (`watchHistory` → Video) — same pattern as demo `subTodos`.
- Lines 41–44: custom required message form `[true, 'Password is required']` taught at transcript lines 271–275.
- ⚠ Line 19 as-is in repo main: `lowecase: true` (misspelled) — Mongoose silently ignores the unknown option, so emails are not actually lowercased by the schema. Flagged, not fixed (repo read-only).
- What breaks if removed: `unique` → duplicate accounts with same email/username; array-of-refs → history must be embedded copies (duplication, stale data).

## 6. Setup steps (numbered, each with a check)
Practice setup used in the video (online sandbox; final project setup is video 07):
1. Create an online Node/Express workspace (StackBlitz in video; CodeSandbox/Codespaces/Replit equivalents named).
 Check: workspace editor opens with a starter project; no local install needed.
2. Install only Mongoose.
 Check: `npm i mongoose` -> `mongoose` appears in `package.json` dependencies. (Spelling: Mongoose, not "Mangoo".)
3. Create folder `models/todos/` with `user.model.js`, `todo.model.js`, `sub-todo.model.js` (consistent naming).
 Check: three files exist; each is plain JavaScript.
4. In each file write the 3-line frame: import mongoose → `new mongoose.Schema(fields, { timestamps: true })` → `export const <Model> = mongoose.model("<Model>", <schema>)`.
 Check: files parse as JavaScript; model names are singular PascalCase (`User`, `Todo`, `SubTodo` — SubTodo spoken name UNCLEAR, see §12).
5. User fields (object form): username/email/password, each `{ type: String, required: true }`; email also `unique: true, lowercase: true`; password optionally `required: [true, 'Password is required']`.
 Check: schema object contains all three fields with those options.
6. Todo fields: content (String, required), complete (Boolean, default false), createdBy (ObjectId + `ref: "User"`), subTodos (array of ObjectId + `ref: "SubTodo"`).
 Check: `createdBy` and `subTodos[0]` both show type ObjectId with a `ref` line.
7. SubTodo fields: content (String, required), complete (Boolean, default false), createdBy (ObjectId + `ref: "User"`, optional tracking).
 Check: all three model files saved; no database connection attempted (deferred by design).

## 7. Best practice
- TEACHER: Paper first (fields, formats, relations) before DB choice or code; professional object-form fields over the `field: String` shortcut once you need validation; 3-line boilerplate never changes — only field discussion does; keep naming consistent codebase-wide; use modelling tools (Moon Modeler/ER diagrams) professionally when available, pen-and-paper field lists otherwise.
- UPGRADE: Add a schema-level guardrail the video does not show — lowercase/trim identifiers at the schema *and* normalize in the controller, because a misspelled schema option (repo line 19 `lowecase`) is silently ignored:
  ```js
  // UPGRADE sample (concept): belt and braces for login identifiers
  email: { type: String, required: true, unique: true, lowercase: true, trim: true }
  ```
 Why: `unique` compares stored values exactly; mixed-case duplicates slip through if normalization is skipped anywhere.

## 8. Gotchas and common mistakes
- Starting with login/controllers or DB-choice debates before the field list exists — the fresher-vs-experienced story's whole point.
- Reading Mongoose docs cover-to-cover first (types list, schema anatomy) expecting clarity — he guarantees confusion; learn by building models, docs click afterwards.
- Spelling: Mongoose (not Mangoo), `timestamps` (plural), `ObjectId` (capital O and I), "MongoDB" (not Mangoo) — terminology errors are interview risks he flags repeatedly.
- Mixing `model` and `models` naming in one codebase — either is fine, inconsistency is the bad practice.
- Forgetting the `ref` line after `ObjectId` type — the reference target is then unknown to Mongoose.
- Using a display name in `ref` instead of the exact registered model name — refs must match `mongoose.model("Name",...)` exactly.
- Exporting the schema instead of the model — other files need the model; schema stays file-local.
- Believing shortcut form `username: String` is wrong — it is valid; the object form is needed only when you add options like `required`.

## 9. Production checklist
- [ ] Field list exists on paper/diagram before any DB or framework decision
- [ ] Every login identifier field: required + unique + lowercase (+ trim where applicable)
- [ ] Password (and every mandatory field): required, with custom message where useful
- [ ] Every relation: `ObjectId` type + exact model-name `ref`; arrays use `[ {... } ]` form
- [ ] `{ timestamps: true }` (plural) on schemas that need created/updated audit fields
- [ ] Naming consistent (`*.model.js`, folder name) across the whole codebase
- [ ] No DB connection code mixed into model files (connection is a separate concern, video 08)

## 10. Revision questions (5, with answers)
1. Q: What is the very first question before starting any backend project?
 A: "What data are we going to store?" — which fields, in which formats. Not which database, and not login code (lines 12–17).
2. Q: Why does he start modelling from the registration form, not the login screen?
 A: Login only validates already-stored email/password against the database; it creates no new data. Registration is where fields enter the system, so fields are decided there (lines 65–68, 79–83).
3. Q: Write the invariant 3-line Mongoose model frame.
 A: (1) `import mongoose from "mongoose";` (2) `const xSchema = new mongoose.Schema({...}, { timestamps: true });` (3) `export const X = mongoose.model("X", xSchema);` — same every time (lines 190–217).
4. Q: A model is registered as `"Todo"`. What collection appears in MongoDB, and why does he stress this?
 A: `todos` — MongoDB/Mongoose standardises model names to plural lowercase. Interviewers ask exactly this (lines 218–225, 310–312).
5. Q: How do you model "a todo has many subtodos, created by a user"?
 A: `createdBy: { type: Schema.Types.ObjectId, ref: "User" }` and `subTodos: [{ type: Schema.Types.ObjectId, ref: "SubTodo" }]` — special ObjectId type plus compulsory exact model-name ref (lines 343–374).

## 11. Timestamp index
| Time | Topic | Link |
|---|---|---|
| 00:00 | Welcome back; basics recap; 500-comment target | https://www.youtube.com/watch?v=VbGl3msgce8&t=0s |
| 00:47 | Corporate story: freshers vs experienced (data first) | https://www.youtube.com/watch?v=VbGl3msgce8&t=47s |
| 01:28 | First question: what data will we store? | https://www.youtube.com/watch?v=VbGl3msgce8&t=88s |
| 02:12 | Field clarity before project moves forward | https://www.youtube.com/watch?v=VbGl3msgce8&t=132s |
| 03:47 | Mongoose chosen; DB connection is a later topic | https://www.youtube.com/watch?v=VbGl3msgce8&t=227s |
| 05:17 | DB specialists; modelling before DB debate | https://www.youtube.com/watch?v=VbGl3msgce8&t=317s |
| 06:35 | Moon Modeler (paid, generates Mongoose code) | https://www.youtube.com/watch?v=VbGl3msgce8&t=395s |
| 08:36 | Eraser.io diagram-as-code intro | https://www.youtube.com/watch?v=VbGl3msgce8&t=516s |
| 09:24 | No tool access? Pen and paper field lists | https://www.youtube.com/watch?v=VbGl3msgce8&t=564s |
| 11:48 | Register-form exercise (fields change everything) | https://www.youtube.com/watch?v=VbGl3msgce8&t=708s |
| 12:48 | Login = validation only, no new entries | https://www.youtube.com/watch?v=VbGl3msgce8&t=768s |
| 14:51 | Todo paper exercise (major/sub todos, colour, createdBy) | https://www.youtube.com/watch?v=VbGl3msgce8&t=891s |
| 17:36 | Helpers: Prisma vs Mongoose (object modelling) | https://www.youtube.com/watch?v=VbGl3msgce8&t=1056s |
| 19:07 | Phase 2: StackBlitz practice setup | https://www.youtube.com/watch?v=VbGl3msgce8&t=1147s |
| 20:49 | `npm i mongoose` (spelling warning) | https://www.youtube.com/watch?v=VbGl3msgce8&t=1249s |
| 23:01 | `*.model.js` naming convention + consistency rule | https://www.youtube.com/watch?v=VbGl3msgce8&t=1381s |
| 26:32 | 3-line boilerplate: import → schema → model export | https://www.youtube.com/watch?v=VbGl3msgce8&t=1592s |
| 28:15 | Model naming: DB collection = plural lowercase | https://www.youtube.com/watch?v=VbGl3msgce8&t=1695s |
| 30:14 | Interview point: "Todo" becomes `todos` | https://www.youtube.com/watch?v=VbGl3msgce8&t=1814s |
| 31:47 | Field-object form vs `field: String` shortcut | https://www.youtube.com/watch?v=VbGl3msgce8&t=1907s |
| 33:10 | required/unique/lowercase on email (object form) | https://www.youtube.com/watch?v=VbGl3msgce8&t=1990s |
| 35:52 | Mongoose headline: validation/casting boilerplate | https://www.youtube.com/watch?v=VbGl3msgce8&t=2152s |
| 36:59 | Custom required message `[true, '...']` | https://www.youtube.com/watch?v=VbGl3msgce8&t=2219s |
| 38:35 | Timestamps option introduced | https://www.youtube.com/watch?v=VbGl3msgce8&t=2315s |
| 39:46 | `{ timestamps: true }` second argument (plural!) | https://www.youtube.com/watch?v=VbGl3msgce8&t=2386s |
| 41:25 | Todo model boilerplate repeated | https://www.youtube.com/watch?v=VbGl3msgce8&t=2485s |
| 46:07 | Relations: content/complete fields on Todo | https://www.youtube.com/watch?v=VbGl3msgce8&t=2767s |
| 47:35 | createdBy: ObjectId type + ref "User" | https://www.youtube.com/watch?v=VbGl3msgce8&t=2855s |
| 49:31 | subTodos: array of ObjectId refs | https://www.youtube.com/watch?v=VbGl3msgce8&t=2971s |
| 51:59 | SubTodo fields (content, complete, createdBy) | https://www.youtube.com/watch?v=VbGl3msgce8&t=3119s |
| 55:12 | Close: next video = ecommerce/hospital modelling | https://www.youtube.com/watch?v=VbGl3msgce8&t=3312s |

## 12. DIFF / UNCLEAR / UNVERIFIED
- DIFF: Video practice models are User (username/email/password only), Todo, SubTodo in a sandbox with no DB connection. Final repo (`src/models/user.model.js` lines 5–53) is the videotube User: adds fullName, avatar/coverImage (Cloudinary URLs), watchHistory ref-array, refreshToken, timestamps, plus hooks/methods taught in video 10; there are no Todo/SubTodo models in the repo. Repo line 19 reads `lowecase: true` (misspelled) — the schema option is silently ignored in repo main; the video teaches `lowercase: true` (line 260). Final repo models for the videotube domain are mapped in video 23's notes; the todo practice app is not part of the final project.
- UNCLEAR: Exact SubTodo model-name string spoken (lines 324–326, 367–371 read "Sub Todo"/"SubTodo" inconsistently in captions; notes use `SubTodo` as the consistent PascalCase form — collection would be `subtodos`). Moon Modeler pricing ($99/$151, line 41) and Eraser founder-free-subscription anecdote (lines 48–49) are time-specific claims, not reused as facts. service name in the JS-series anecdote (line 147) unclear.
- UNVERIFIED (code only spoken, not in repo): the todo practice schemas in §5 — SOURCE: transcript only (shown on screen in StackBlitz; no repo counterpart). Tool UI steps (Moon Modeler/Eraser/StackBlitz screens) are visual-only descriptions from narration.

## 13. Connects to
- Earlier notes this depends on: 01 (two components: language + database), 02 (Mongoose named as the DB package; Node env ready).
- Later notes that use this: 06 (ecommerce/hospital modelling practice completes this group), 08 (actual DB connection), 10 (final User/Video models with hooks/JWT), 19 (subscription schema), 23 (like/playlist/tweet/comment models).
- Prompt file(s) made from this: none yet — group prompt written at video 06 (`data-modelling/data-modelling-node-v1.md` + short + neutral).
