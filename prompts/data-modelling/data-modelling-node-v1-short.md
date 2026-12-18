---
name: data-modelling
version: 1.0
variant: short
stack: Node.js (ESM) + Express + MongoDB (Mongoose)
category: data-modelling
depends_on: []
source_videos: [5, 6]
placeholders: [PROJECT_NAME, ENTITIES_AND_FIELDS, FILE_SUFFIX]
status: reviewed
last_reviewed: 2026-12-17
---

# Data modelling with Mongoose: short prompt

Copy everything below the line into any AI. Replace the placeholder values.

---

Role: senior Node.js backend engineer.
Task: Build the complete Mongoose data-modelling layer for {{PROJECT_NAME}} from my entity/field spec — schemas and models only, no connection/routes/controllers.
Stack: Node (ESM), Express app exists already, Mongoose.
Placeholders: {{PROJECT_NAME}} = project name, {{ENTITIES_AND_FIELDS}} = entities with fields/formats/relations (independent entities listed first), {{FILE_SUFFIX}} = `.model.js` or empty (pick one, use everywhere).

Files to create (in order):
1. `src/models/<independent>{{FILE_SUFFIX}}` — one file per independent entity first
2. `src/models/<dependent>{{FILE_SUFFIX}}` — dependent entities with refs to exact model names
3. Sub-schemas live at the top of their single parent file (unexported)

Rules (8 at most, the ones that break things if ignored):
1. Fields list before any DB/framework choice. Reason: one added field rewires everything.
2. Invariant frame per file: import mongoose → `new Schema({...}, { timestamps: true })` → `export const X = mongoose.model("X", schema)`. Reason: boilerplate never changes, only fields do.
3. Identifier fields: `{type: String, required: true, unique: true, lowercase: true}`; mandatory fields `required: true` or `[true, 'message']`. Reason: DB-layer validation stops invalid/duplicate data even if controllers forget.
4. Relations: `{type: Schema.Types.ObjectId, ref: "<ExactModelName>"}` — copy the ref string verbatim, never retype. Reason: mismatched refs silently break population.
5. Many-links: ref-array `[ { type: ObjectId, ref } ]`; links with extra data (quantity/hours): file-local sub-schema array `[subSchema]`, no timestamps on the sub-schema, never exported. Reason: plain ref arrays lose per-item data.
6. Fixed choices: `enum: [...]` + `default`. Reason: free text creates misspelled status values no query matches.
7. Media: URL String (or URL array), never Buffer. Reason: binary in DB = heavy and wrong tool.
8. Singular PascalCase model names (`User`→collection `users`); consistent filename suffix/folder everywhere. Reason: refs and interviews expect the standard.

Acceptance checks:
- Doc missing a required field → `validate()` fails naming that field
- Doc with misspelled enum value → `validate()` fails on that field
- Doc without defaulted fields → defaults applied (0/false/enum default)
- Static search: every ObjectId type has a following exact-name `ref`; zero Buffer types

Do not:
- Add connection code, controllers, or routes to model files
- Store passwords/tokens as returnable data or invent sample credentials
- Mix `*.model.js` and plain filenames in one codebase

Full version for more detail: `prompts/data-modelling/data-modelling-node-v1.md`
