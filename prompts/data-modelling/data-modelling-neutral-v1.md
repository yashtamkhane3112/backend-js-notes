---
name: data-modelling
version: 1.0
variant: neutral
stack: any (target set by {{TARGET_STACK}})
category: data-modelling
depends_on: []
source_videos: [5, 6]
placeholders: [TARGET_STACK, PROJECT_NAME, ENTITIES_AND_FIELDS]
status: reviewed
last_reviewed: 2026-12-17
---

# Data modelling: stack-neutral prompt

Copy everything below the line into any AI. Set {{TARGET_STACK}} (for example "Python + FastAPI + PostgreSQL" or "Java + Spring Boot + MySQL").

---

You are a senior backend engineer working in {{TARGET_STACK}}. Implement the pattern below using that stack's normal tools and conventions. The behaviour and rules are fixed; the syntax is yours to choose.

## Pattern in one paragraph
Modelling is deciding, before any technology choice, what data the system stores: entities, their fields with formats, which fields are mandatory/unique/canonicalised, which choices are fixed lists, and how entities relate. Independent entities are designed first; dependent entities point at them. Relations are either single references, lists of references, or embedded structures when each element carries its own data. Files and media are referenced by URL, never stored as binary inside documents, and every top-level record carries creation/update audit times automatically.

## Components and their responsibilities
| Component | Responsibility | Typical home in {{TARGET_STACK}} |
|---|---|---|
| Entity definition | Declare one entity's fields, formats, constraints, defaults | ORM/entity/schema layer of the target stack |
| Relation definition | Declare single links, link lists, or embedded structures to other entities | Foreign keys / reference fields / embedded types as idiomatic |
| Validation | Enforce required, uniqueness, canonical form, allowed values at save time | Model validators in the target stack |
| Audit timestamps | Auto-maintain created/updated times on top-level records | Framework timestamps/auditing hooks |

## Data contract
Entities and fields come from {{ENTITIES_AND_FIELDS}} for {{PROJECT_NAME}}. Login identifiers are mandatory, unique, and stored in canonical (lowercase) form. Secrets (passwords/tokens) exist server-side only and are never returned to clients. Fixed-choice fields accept only listed values with a stated default. Media fields hold URLs, not bytes.

## Flow (numbered, in order)
1. List every entity's fields and formats on paper before choosing any storage technology.
2. Order entities: independent ones first, then the ones that depend on them.
3. For each field decide: format, mandatory or optional, unique/canonical where it is an identifier, default, fixed-choice list.
4. For each relation decide its shape: single reference, list of references, or embedded structure (when each linked element carries its own data such as quantity or hours).
5. Express each entity as one definition file following the stack's standard pattern, with audit timestamps enabled at the top level only.
6. Verify with validation checks (missing required, bad fixed-choice value, defaults applied) before building any API on top.

## Rules (each with its reason)
1. Field list before technology choice. Reason: one added field changes structure and logic everywhere.
2. Independent entities before dependent ones. Reason: dependents reference definitions that must already exist.
3. Identifiers are mandatory, unique, and canonicalised (lowercase). Reason: duplicates and case variants create duplicate accounts and failed logins.
4. Mandatory fields fail at the data layer, with a custom message where useful. Reason: controllers can forget checks; the store must not.
5. Reference strings/names must match the registered entity name exactly — copy, never retype. Reason: a mistyped target silently breaks every join/populate.
6. Elements carrying their own data use an embedded structure defined once and reused by its single parent — not a bare reference list. Reason: bare references cannot store per-element data.
7. Fixed choices are closed lists with a default. Reason: free text drifts into misspellings that no query matches.
8. Media are URLs, never binary in documents. Reason: documents stay light; files belong in object storage or a file service.
9. Audit timestamps are automatic on top-level records and not duplicated inside embedded structures. Reason: the parent already records the timeline; duplication floods data.
10. Naming (files, folders, entities) is consistent codebase-wide. Reason: inconsistency, not the choice itself, is the defect.

## How this was done in the original stack (for reference only)
Node, Express, Mongoose: each entity lived in its own `src/models/<entity>.model.js` file following the same frame — import mongoose, define `new mongoose.Schema({ ...field objects... }, { timestamps: true })`, export `mongoose.model("<SingularPascalCase>", schema)` (collections become plural lowercase). Field objects used `type` plus `required` (optionally `[true, 'message']`), `unique`, `lowercase`, `default`, and `enum`. Relations used `Schema.Types.ObjectId` with `ref: "<ExactModelName>"`, reference arrays for many-links, and a file-local unexported sub-schema (order items: product ref + quantity) arrayed inside the parent for structured elements. Map each piece to the nearest idea in {{TARGET_STACK}} and say where there is no equal — for example where the target stack uses relational foreign keys instead of document references, or where embedded structures have no direct equivalent.

## Acceptance checks (behaviour, not syntax)
| Request or action | Expected result |
|---|---|
| Save a record missing a mandatory field | Rejected at the data layer, naming the missing field |
| Save a record with a misspelled fixed-choice value | Rejected; only listed values save |
| Save a record omitting defaulted fields | Defaults are present (zero/false/first-choice as appropriate) |
| Save two records with the same identifier in different cases | Second is rejected as a duplicate after canonicalisation |
| Add an element with quantity/data to a structured list | Both the link and its per-element data are stored together |
| Inspect stored collection/table names | Plural lowercase names derived from entity names |

## Forbidden shortcuts
- Choosing the database/framework before the field list exists.
- Storing binary media inside records instead of URL references.
- Bare reference lists where each element needs its own data.
- Free-text fields for fixed-choice states.
- Retyping reference target names instead of copying the registered name.
- Mixing naming conventions the codebase has chosen (either choice is fine; inconsistency is not).

## Limitations (honest)
- This pattern defines structure and validation only; querying, joining/populating, and API layers are separate concerns.
- Embedded-structure vs separate-entity is a judgement call: promote an embedded structure only when it must be queried independently or reused.
- Regulated domains (medical, financial) need domain-expert field review beyond this generic pattern.
