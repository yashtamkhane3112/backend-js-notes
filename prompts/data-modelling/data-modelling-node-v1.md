---
name: data-modelling
version: 1.0
variant: full
stack: Node.js (ESM) + Express + MongoDB (Mongoose)
category: data-modelling
depends_on: []
source_videos: [5, 6]
placeholders: [PROJECT_NAME, ENTITIES_AND_FIELDS, FILE_SUFFIX]
status: reviewed
last_reviewed: 2026-12-17
---

# Data modelling with Mongoose: full prompt

How to use: copy everything below the line and paste it into any AI assistant. Replace the placeholder values (table below). Keep the logic identical.

---

You are a senior Node.js backend engineer. Build the complete data-modelling layer (Mongoose schemas and models) for {{PROJECT_NAME}} from the supplied entity/field spec, following the fixed workflow and rules below. Do not redesign the logic. If a field detail is unspecified, choose the safer option (required over optional for identifiers, enum over free text for fixed choices) and say so.

## Non-negotiable rules
1. Fields before technology: finalise the field list (names, formats, relations) before writing any schema or discussing database choice. Reason: one added field (a photo, a date of birth) changes the whole structure and logic.
2. Model independent entities before dependent ones (for example Category before Product). Reason: dependent fields reference models that must already be defined.
3. Every model file uses the identical 3-line frame: import mongoose → schema → export model. Reason: only the field discussion changes; the boilerplate never does.
4. Use the field-object form `{ type, ... }` whenever a field needs any option; `type` is the one compulsory property (write it first by habit, though object order does not matter). Reason: the object form is what unlocks Mongoose validation.
5. Login/identifier fields (username, email) are `required: true, unique: true, lowercase: true` (plus `trim: true` where taught by project convention). Reason: identifiers must exist, be unique, and be canonicalised before comparison.
6. Mandatory fields use `required: true`, or `required: [true, '<custom message>']` when a specific error message is wanted. Reason: Mongoose then enforces presence in the DB layer even if a controller forgets to check.
7. Pass `{ timestamps: true }` (plural "timestamps") as the second schema argument on every top-level model. Reason: Mongoose auto-adds `createdAt`/`updatedAt`, which almost every entity needs.
8. References use the special type `Schema.Types.ObjectId` (capital O, capital I) immediately followed by `ref: "<ExactModelName>"`. Reason: without the ref line Mongoose cannot know which model the id points to.
9. The `ref` string must exactly match the name registered in `mongoose.model("<Name>", ...)` — copy it verbatim, never retype it. Reason: retyped variants (pluralised/lowercased) silently break references.
10. Choose the array shape by content: plain reference array `[ { type: ObjectId, ref } ]` when elements are only links; a file-local sub-schema when each element carries extra data (for example productId + quantity). Reason: links alone cannot store per-element data like quantity or hours.
11. Sub-schemas used by exactly one parent stay in the parent's file, unexported, and without their own timestamps. Reason: they are structure inside the parent document, not standalone documents; duplicating timestamps floods data.
12. Fixed-choice fields use `enum: [...]` plus a sensible `default`. Reason: free-text statuses invite spelling variants that break every filter and report.
13. Media (images, videos, PDFs) are never stored as Buffer: store a public URL String (own server folder or a third-party service such as Cloudinary/S3), or an array of URL strings/variant objects when variants are needed. Reason: binary data makes the database heavy and is not what it is built for.
14. Naming is consistent codebase-wide: pick `*.model.js` (suffix) or plain names, pick folder `models` or `model` — never mix. Reason: mixing is the bad practice; either choice alone is fine.
15. Model names are singular PascalCase (`User`, `Todo`, `SubTodo`); MongoDB stores them as plural lowercase collections (`users`, `todos`). Reason: refs and interview expectations rely on this standardisation.
16. Field names may repeat across different models (for example `complete` on Todo and SubTodo). Reason: each schema is its own namespace.

## Placeholders
| Name | Meaning | Example |
|---|---|---|
| {{PROJECT_NAME}} | Project/app name | `chai-backend` / `shop-api` |
| {{ENTITIES_AND_FIELDS}} | The paper-first spec: entities, each field with format, required/optional, and relations (dependent → independent) | `User(username,email,password); Category(name); Product(name,description,price,stock ->Category,owner->User); Order(orderPrice,customer->User,items[productId->Product,qty],status enum)` |
| {{FILE_SUFFIX}} | Choose one file suffix style for the whole project | `.model.js` (recommended) or `` (none) |

## Data model
Derive every schema from {{ENTITIES_AND_FIELDS}} using the rules above. For each entity: fields with types (String, Number, Boolean, Date, ObjectId refs, arrays), required/unique/lowercase/trim/index options where they belong, defaults (0/false/PENDING-style enum defaults), enums for fixed choices, `{ timestamps: true }`. Never-return-to-client fields: passwords and token fields exist server-side only (mark them in a comment in the schema; do not add them to any returned shape). `_id` is auto-generated by MongoDB for every document — reference documents by `_id`, never invent client-supplied ids as substitutes for refs.

## Configuration
No environment variables are introduced by this modelling layer. Database connection (URI etc.) is a separate concern handled elsewhere — model files must not contain connection code, credentials, or URLs.

## Files to create (exact paths, in this order)
1. `src/models/<entity>{{FILE_SUFFIX}}` for each independent entity first (for example `src/models/category.model.js`): schema + model export only.
2. `src/models/<entity>{{FILE_SUFFIX}}` for dependent entities, referencing the exact model names from step 1.
3. Any parent model embedding a sub-schema defines that sub-schema at the top of its own file (unexported).
Folder may be `src/models/` — keep one consistent choice.
Each file follows exactly:
```js
import mongoose, { Schema } from "mongoose";

const <entity>Schema = new Schema(
  { /* fields */ },
  { timestamps: true }
);

export const <Model> = mongoose.model("<Model>", <entity>Schema);
```

## Specification
- Field-object keys: `type` (compulsory), `required` (true or [true, message]), `unique`, `lowercase`, `trim`, `index`, `default`, `enum`.
- Reference field: `{ type: Schema.Types.ObjectId, ref: "<ExactModelName>" }`.
- Reference array: `[ { type: Schema.Types.ObjectId, ref: "<ExactModelName>" } ]`.
- Structured array: `[subSchema]` where subSchema is a file-local `new Schema({...})` (no timestamps unless genuinely needed).
- Media field: `{ type: String, required: ... }` storing a URL; variant media: `[ { type: String } ]` or an array of a small sub-schema with a URL field.
- Enum field: `{ type: String, enum: [...exact values...], default: <first value> }`.
- Registration-style entities take their data from the signup form fields (identifiers + password); login performs no storage — never invent extra creation fields at login time.
- No controllers, routes, or connection code in this layer (separate concerns).

## Sample code (minimal, commented)
TEACHER (video practice pattern — identifier fields, sub-schema, enum):
```js
import mongoose, { Schema } from "mongoose";

// sub-schema: structure only, used solely by Order, never exported
const orderItemSchema = new Schema({
  productId: { type: Schema.Types.ObjectId, ref: "Product" },
  quantity: { type: Number, required: true },
});

const orderSchema = new Schema(
  {
    orderPrice: { type: Number, required: true },
    customer: { type: Schema.Types.ObjectId, ref: "User" },
    orderItems: [orderItemSchema],
    address: { type: String, required: true },
    status: {
      type: String,
      enum: ["PENDING", "CANCELLED", "DELIVERED"],
      default: "PENDING",
    },
  },
  { timestamps: true }
);

export const Order = mongoose.model("Order", orderSchema);
```
Why: the sub-schema carries per-item data (which product + how many) that a plain ref array would lose; enum+default makes PENDING the only starting state and misspellings unsavable; timestamps live on the parent only.

UPGRADE (production guardrail, not shown in video): keep enum values in one exported constants object and reference it from the schema, so a typo in one literal cannot create an unmatched status value. Why: repeated string literals across files drift silently.

## Security
- Passwords/tokens are stored as data fields only server-side; schemas in this layer must never include sample credentials, connection strings, or real URLs.
- `unique` + `lowercase` on login identifiers prevents duplicate-account/case-variant bypasses.
- Do not add client-supplied fields to schemas that the client must never set (statuses, ownership refs are set by server logic, not trusted from payloads) — note these in comments for the controller layer.

## Tests and acceptance checks
Run with Node against the created model files (validation works without a database connection):
| Check | Command or request | Expected result |
|---|---|---|
| Missing required field rejected | `node -e "const {<Model>} = require(...); new <Model>({}).validate().catch(e=>console.log(Object.keys(e.errors)))"` adapted to ESM import in a scratch script | Validation error lists the required field(s) |
| Enum rejects typo | Scratch script: doc with `status: 'deliverd'` → `validate()` | Validation fails on status |
| Defaults applied | Scratch script: doc without price/stock/status fields → inspect doc | Defaults present (0 / false / enum default) |
| Model/collection naming | Scratch script: `<Model>.collection.name` | Plural lowercase (e.g. `orders`, `users`) |
| Ref integrity (static) | Search model files | Every `ObjectId` type is followed by `ref` with an exact registered model name; no Buffer types |

## Output format
Return, in order: (1) the paper-first field/relation list you derived (independent entities first, with the reason for each relation shape chosen — ref vs ref-array vs sub-schema); (2) file tree; (3) code file by file (`src/models/*.js`) with no TODOs and no connection code; (4) how to run the validation checks; (5) test results; (6) limitations and any fields you marked optional-vs-required by assumption.

## Forbidden shortcuts
- Starting from a database/framework choice instead of the field list.
- Storing media as Buffer/binary in documents.
- Plain ref arrays where per-element data (quantity, hours) must be stored.
- Free-text status fields instead of enum+default.
- Retyping ref model names instead of copying the exact registered string.
- Mixing `*.model.js` and plain filenames, or `models`/`model` folders, in one codebase.
- Adding controllers/routes/connection code into model files.

## Limitations (honest)
- This layer defines structure and validation only; querying, population, controllers, and connection handling are separate prompts/layers.
- Field formats (for example pincode as String for international alphanumeric codes) follow the taught examples; genuinely regulated domains (medical records) need domain-expert review beyond this pattern.
- Sub-schema vs separate-model is a judgement call: promote a sub-schema to its own model only when it must be queried independently or reused.
