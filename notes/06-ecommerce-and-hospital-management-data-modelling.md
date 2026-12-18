# 06: Ecommerce and Hospital management data modelling

- Source: https://www.youtube.com/watch?v=lA_mNpddN5U
- Transcript used: Hindi, original-language track (YouTube transcript panel, Hindi; yt-dlp code `hi-orig`)
- Repo files: `src/models/user.model.js`, `src/models/video.model.js`, `src/models/playlist.model.js`, `src/models/like.model.js`, `src/models/subscription.model.js` (pattern references only — ecommerce/hospital models below are video practice, NOT in repo; see DIFF)
- Group: data-modelling
- Status: reviewed (R1 2026-12-17)

## 0. Revise card (read this first, 10 lines at most)
- Goal of this video in one line: Practise modelling two real domains — ecommerce and hospital — including refs, sub-schemas, and enums.
- Use this when: a feature needs more than flat fields (orders with quantities, status lifecycles, many-to-many links).
- 5 key points:
 1. Model independent entities first (Category before Product), then dependent ones.
 2. Files/images never go in the DB as Buffer — store a URL String (own server folder or Cloudinary/S3).
 3. Order items need a mini sub-schema (product ref + quantity) inside the Order file — not a separate model.
 4. Fixed-choice fields use `enum` + `default` (order status: pending/cancelled/delivered).
 5. Ref strings must match registered model names exactly — copy-paste them, never retype.
- The one thing people get wrong: Putting a plain array of product refs on an order and losing each item's quantity.

## 1. What the teacher taught (5 to 10 lines)
Continuing from the todo practice, he models ecommerce (User, Category, Product, Order) then hospital management (Doctor, Patient, Hospital, MedicalRecord), stressing these are samples whose details depend on the app's requirements. Order of thinking: independent entities first (Category before Product, because products belong to categories), then dependent fields. Product design covers the key file decision: never store images in MongoDB as Buffer — store a URL string (public folder on your server, or third-party like AWS S3/Cloudinary), optionally an array of variant URL objects. Order design introduces the mini sub-schema pattern: `orderItemSchema` (productId ref + quantity) used as an array inside Order, instead of a plain product-ref array that would lose quantities — and he shows this is equivalent in spirit to last video's inline ref array. Order status gets Mongoose `enum` with `default: 'PENDING'` so spellings are restricted exactly. Hospital modelling adds: patient fields (diagnosedWith, blood group, gender enum, `admittedIn` ref), doctor fields (salary Number, qualification String, experience default 0, `worksInHospitals` array of Hospital refs), and hospital extras (address lines with line2 optional, pincode as String for international codes, `specializedIn` string array, likes as user-ObjectId array). He repeatedly teaches copy-pasting ref strings instead of retyping model names, and closes saying the subdocument concept is now covered before validations/custom validators in future projects.

## 2. Concepts in simple words
| Term (Hindi term if used) | Simple meaning | Small example | Why it matters |
|---|---|---|---|
| Independent entity | Model that others point to; design it first | Category exists before any Product | Dependent models need the target defined |
| Dependent field | Field whose meaning needs another model | Product.category → Category | Defines the relation direction |
| File URL string | Store the address, not the bytes | Product image = Cloudinary URL String | DB stays light; files live where they belong |
| Buffer | Raw binary stored inside the document | Image bytes in MongoDB (taught against) | Heavy, slow, wrong tool for files |
| Sub-schema / mini model | Small schema defined in the same file, not exported as a model | `orderItemSchema` inside Order file | Structures array elements that are not standalone documents |
| Enum | Field restricted to a fixed list of exact values | Order status: pending/cancelled/delivered | No spelling variants can enter the data |
| Default | Value filled when the field is omitted | Status defaults to PENDING; price/stock default 0 | Sane initial state without client input |
| Array of refs | Many ObjectId pointers to another model | Doctor.worksInHospitals → many Hospitals | Many-to-many/link lists in MongoDB style |
| Array of strings | List of plain values, no model behind them | Hospital.specializedIn: ["heart", "eye"] | Simple lists need no schema of their own |

## 3. Where and why (what goes where)
Video practice layout (StackBlitz `models/ecommerce/` and `models/hospital/` — final repo has none of these; see DIFF):

- **`user.model.js` (ecommerce):** username/email (String, required, unique, lowercase — copy-pasted field object), password (String, required). Why minimal here: in a real store the user would also carry address/phone, a requirement decision he flags (order-time address vs user-profile address).
- **`category.model.js`:** only `name` (String, required) + timestamps. Why so thin: category is the independent entity other models reference; extras (colour, createdBy) are optional add-ons.
- **`product.model.js`:** name, description (both String required), `productImage` (URL String — never Buffer), `price` (Number, default 0), `stock` (Number, default 0), `category` (ObjectId ref Category, required), `owner` (ObjectId ref User). Why refs here: a product is meaningless without its category and creator.
- **`order.model.js`:** `orderPrice` (Number, required), `customer` (ObjectId ref User), `orderItems` (array of the file-local `orderItemSchema`: `productId` ObjectId ref Product + `quantity` Number required; no timestamps on the sub-schema), `address` (String, required; sub-schema alternative discussed), `status` (String enum + default PENDING). Why the sub-schema is file-local and unexported: only Order uses it; it is structure, not a standalone document/model.
- **Hospital files:** `patient.model.js` (name, `diagnosedWith`, address, age Number, bloodGroup, gender enum, `admittedIn` ref Hospital — all required), `doctor.model.js` (name, salary Number, qualification String, `experienceInYears` Number default 0, `worksInHospitals` ref-array), `hospital.model.js` (name, address lines/city/pincode String, `specializedIn` string array), `medicalRecord.model.js` (boilerplate only in class). Why `worksInHospitals` is an array: doctors work at multiple hospitals — relation cardinality decides the shape.

Repo pattern references (lines from repo main, for contrast): `src/models/video.model.js` lines 34–37 (`owner` → User ref, same as product owner here); `src/models/playlist.model.js` lines 12–17 (`videos` ref-array, same shape as `worksInHospitals`); `src/models/user.model.js` lines 35–40 (`watchHistory` ref-array); `src/models/like.model.js` lines 4–20 (separate Like document with optional video/comment/tweet refs — compare the video's likes-as-array-of-user-ids idea at lines 347–349).

## 4. Request flow (only if the video has a request path)
N/A — modelling practice only; no database connection, routes, or requests are built in this video.

## 5. Code walkthrough
Video practice schemas (SOURCE: transcript only — shown on screen in StackBlitz; not in repo). Field spellings as taught; enum value casing UNCLEAR (see §12):

**File:** `models/ecommerce/order.model.js` (video demo, excerpt — the mini-schema pattern)
```js
import mongoose from "mongoose";

const orderItemSchema = new mongoose.Schema({
  productId: {
    type: mongoose.Schema.Types.ObjectId,
    ref: "Product",
  },
  quantity: {
    type: Number,
    required: true,
  },
});

const orderSchema = new mongoose.Schema(
  {
    orderPrice: { type: Number, required: true },
    customer: {
      type: mongoose.Schema.Types.ObjectId,
      ref: "User",
    },
    orderItems: [orderItemSchema],
    address: { type: String, required: true },
    status: {
      type: String,
      enum: ["PENDING", "CANCELLED", "DELIVERED"], // casing UNCLEAR in captions
      default: "PENDING",
    },
  },
  { timestamps: true }
);

export const Order = mongoose.model("Order", orderSchema);
```
- `orderItemSchema`: a schema, not a model — never exported, no `mongoose.model(...)` call, no timestamps (the parent Order already carries them; duplicating would flood data). Why it exists: an order item is *structure inside* an order (which product + how many), not a document you query independently.
- `productId` stores only the Product's `_id` (auto-generated by MongoDB for every document) — the full product is fetched by reference later, never copied into the order.
- `orderItems: [orderItemSchema]`: array of embedded subdocuments — the alternative to last video's inline `[{type: ObjectId, ref}]` array (both shown; plain ref array cannot carry `quantity`).
- `status` enum + default: only listed exact strings can ever be saved; new orders start at PENDING. Why not free String: users/code would invent spellings (delivered/deliverd/DELIVERED) and filters would break.
- What breaks if removed: sub-schema → quantities lost or hacked into parallel arrays; enum → status filtering/reporting silently misses typo'd values; `ref` → populate cannot resolve the linked model.

Hospital relation excerpt (video demo): `admittedIn: { type: mongoose.Schema.Types.ObjectId, ref: "Hospital" }` on Patient, and `worksInHospitals: [{ type: mongoose.Schema.Types.ObjectId, ref: "Hospital" }]` on Doctor — same two-line pattern, array form because cardinality is many. He stops mid-typing to correct a typo (`Hospitals` → `Hospital`) and advises copy-pasting ref strings from the model definition instead of retyping (lines 322–325).

## 6. Setup steps (numbered, each with a check)
Continuing the video 05 sandbox (`models/` workspace, Mongoose installed):
1. New folder `models/ecommerce/`; create `user.model.js`, `category.model.js`, `product.model.js`, `order.model.js` (consistent `*.models.js` naming — he renames mixed files to match).
 Check: four files exist in the ecommerce folder.
2. User: boilerplate + username/email `{type: String, required: true, unique: true, lowercase: true}` (copy the field object), password `{type: String, required: true}`.
 Check: email field object contains type/required/unique/lowercase.
3. Category (independent first): `name: {type: String, required: true}` + timestamps; export model `"Category"` (singular PascalCase — refs must match exactly).
 Check: `mongoose.model("Category", categorySchema)` present verbatim.
4. Product: name/description required Strings; `productImage` URL String (never Buffer); price/stock Number default 0; category ref (required), owner ref User.
 Check: no Buffer type anywhere; every ObjectId field followed by its `ref` line.
5. Order: file-local `orderItemSchema` (productId ref Product + quantity Number required, no timestamps); `orderItems: [orderItemSchema]`; orderPrice Number required; customer ref User; address String required; status enum + default PENDING.
 Check: `orderItemSchema` is defined but never exported/modelled; status field has both `enum` and `default`.
6. New folder `models/hospital/`; boilerplate for doctor/patient/hospital/medicalRecord files.
 Check: four files exist; model names copy-pasted from schema variables (no retyped ref strings).
7. Patient fields: name/diagnosedWith/address/bloodGroup required Strings, age Number required, gender String+enum required, admittedIn ref Hospital.
 Check: gender field shows `enum` array; admittedIn shows ObjectId + `ref: "Hospital"`.
8. Doctor fields: name String required, salary Number, qualification String, experienceInYears Number default 0, worksInHospitals ref-array.
 Check: worksInHospitals uses `[ { type: ObjectId, ref: "Hospital" } ]` array form.
9. Hospital extras: address line1 required / line2 optional Strings, city required, pincode String (not Number), specializedIn string array.
 Check: line2 lacks `required`; pincode type is String.

## 7. Best practice
- TEACHER: Think independent entities before dependent ones; decide requirement-based shapes (address on user vs order; hours-per-hospital sub-schema only if actually needed); copy-paste ref strings and duplicate field objects when you know what you're pasting; restrict status-like fields with enum; store file URLs, never file bytes, in the database.
- UPGRADE: Make enum values a shared constants object instead of repeating string literals across schemas (the video repeats pending/cancelled/delivered inline):
  ```js
  // UPGRADE sample (concept): one source of truth for status values
  export const ORDER_STATUS = { PENDING: "PENDING", CANCELLED: "CANCELLED", DELIVERED: "DELIVERED" };
  // schema: status: { type: String, enum: Object.values(ORDER_STATUS), default: ORDER_STATUS.PENDING }
  ```
 Why: a typo in one schema's literal silently creates a status value no query will ever match.

## 8. Gotchas and common mistakes
- Plain `orderItems: [{type: ObjectId, ref: "Product"}]` — loses quantity per item; that is exactly the problem the sub-schema solves.
- Storing images as Buffer in MongoDB — heavy, processing-heavy, wrong tool; store the public URL string (own folder, S3, or Cloudinary).
- Retyping ref model names (`Hospitals` vs `Hospital`) — copy the exact registered string; mismatches break references/populates.
- Free-text status String — spellings drift (`delivered` vs `deliverd`); use enum + default.
- Giving the sub-schema timestamps or exporting it as a model when only the parent uses it — data flood and wrong abstraction.
- Modelling dependent entities first (Product before Category) and then discovering the ref target shape mid-file.
- Pincode as Number — breaks international alphanumeric codes and leading zeros; he recommends String from experience.
- Blindly copying last video's inline ref-array where structured array elements are needed (quantity, hours) — choose inline refs vs sub-schema by whether elements carry extra fields.

## 9. Production checklist
- [ ] Independent entities modelled before dependents (Category → Product → Order)
- [ ] No Buffer/file bytes in schemas — media fields are URL Strings (or URL arrays)
- [ ] Every ref: ObjectId type + exact model-name string (copied, not retyped)
- [ ] Structured array elements (quantity/hours) use a defined sub-schema, file-local when single-use
- [ ] Status-like fields: enum with exact values + sensible default
- [ ] Cardinality checked per relation (one ref vs ref-array: admittedIn vs worksInHospitals)
- [ ] Codes that can be alphanumeric internationally (pincode) stored as String

## 10. Revision questions (5, with answers)
1. Q: In what order does he model ecommerce, and why?
 A: User and Category first (independent), then Product, then Order — products belong to categories, so the category target must be defined before the dependent ref (lines 55–60).
2. Q: How should a product image be stored in MongoDB, and why not as Buffer?
 A: As a URL String (public folder on your server, AWS S3, or Cloudinary response URL). Buffer bytes make the DB heavy and need processing; the DB is not made for storing images/PDFs (lines 103–112).
3. Q: Why can't `orderItems` be a simple array of Product refs?
 A: It would store *which* products but not *how many* of each. The file-local `orderItemSchema` (productId ref + quantity) structures each element (lines 167–199).
4. Q: How is order status restricted, and what is the default?
 A: `enum` with the exact allowed values (pending/cancelled/delivered — casing UNCLEAR in captions) plus `default: PENDING`, so misspellings can never be saved (lines 214–228).
5. Q: Doctor works in many hospitals, patient is admitted in one. How do the fields differ?
 A: Subscriber-style cardinality: Doctor gets `worksInHospitals: [{ObjectId, ref: "Hospital"}]` (array), Patient gets single `admittedIn: {ObjectId, ref: "Hospital"}` (lines 293–298, 316–322).

## 11. Timestamp index
| Time | Topic | Link |
|---|---|---|
| 00:00 | Continue modelling; 200-comment/2-hour target | https://www.youtube.com/watch?v=lA_mNpddN5U&t=0s |
| 01:21 | Two phases: ecommerce, then hospital | https://www.youtube.com/watch?v=lA_mNpddN5U&t=81s |
| 03:45 | Ecommerce folder + naming consistency fix | https://www.youtube.com/watch?v=lA_mNpddN5U&t=225s |
| 06:15 | Ecommerce User (copy-paste field objects) | https://www.youtube.com/watch?v=lA_mNpddN5U&t=375s |
| 08:14 | Think independent (Category) before dependent (Product) | https://www.youtube.com/watch?v=lA_mNpddN5U&t=494s |
| 09:03 | Model-name casing interview point (refs must match) | https://www.youtube.com/watch?v=lA_mNpddN5U&t=543s |
| 10:58 | Product intro: category + owner refs planned | https://www.youtube.com/watch?v=lA_mNpddN5U&t=658s |
| 13:30 | Product image: URL string, never Buffer (Cloudinary/S3) | https://www.youtube.com/watch?v=lA_mNpddN5U&t=810s |
| 14:17 | Image variants array vs single URL decision | https://www.youtube.com/watch?v=lA_mNpddN5U&t=857s |
| 15:14 | Price/stock Number fields with default 0 | https://www.youtube.com/watch?v=lA_mNpddN5U&t=914s |
| 16:18 | Product.category ref (ObjectId + ref, required) | https://www.youtube.com/watch?v=lA_mNpddN5U&t=978s |
| 17:31 | Product.owner ref User | https://www.youtube.com/watch?v=lA_mNpddN5U&t=1051s |
| 19:24 | Optional INR/USD price fields discussion | https://www.youtube.com/watch?v=lA_mNpddN5U&t=1164s |
| 20:51 | Order model begins (orderPrice/customer) | https://www.youtube.com/watch?v=lA_mNpddN5U&t=1251s |
| 23:25 | OrderItems problem: quantity needs structure | https://www.youtube.com/watch?v=lA_mNpddN5U&t=1405s |
| 25:17 | Mini sub-schema `orderItemSchema` (no timestamps) | https://www.youtube.com/watch?v=lA_mNpddN5U&t=1517s |
| 27:44 | Address: String vs sub-schema options | https://www.youtube.com/watch?v=lA_mNpddN5U&t=1664s |
| 29:13 | Order status enum introduced (exact spellings) | https://www.youtube.com/watch?v=lA_mNpddN5U&t=1753s |
| 31:34 | Hospital phase begins (doctor/patient/hospital/record) | https://www.youtube.com/watch?v=lA_mNpddN5U&t=1894s |
| 34:52 | Patient fields (diagnosedWith, age, bloodGroup) | https://www.youtube.com/watch?v=lA_mNpddN5U&t=2092s |
| 38:00 | Gender enum (M/F/Others as spoken) | https://www.youtube.com/watch?v=lA_mNpddN5U&t=2280s |
| 40:08 | Doctor fields (salary, qualification, experience) | https://www.youtube.com/watch?v=lA_mNpddN5U&t=2408s |
| 41:34 | worksInHospitals ref-array; copy-paste ref strings | https://www.youtube.com/watch?v=lA_mNpddN5U&t=2494s |
| 43:31 | Alternative: hospital-hours sub-schema design | https://www.youtube.com/watch?v=lA_mNpddN5U&t=2611s |
| 44:56 | Hospital address lines, city, pincode-as-String advice | https://www.youtube.com/watch?v=lA_mNpddN5U&t=2696s |
| 47:12 | specializedIn string array; likes array preview | https://www.youtube.com/watch?v=lA_mNpddN5U&t=2832s |

## 12. DIFF / UNCLEAR / UNVERIFIED
- DIFF: None of the ecommerce (User/Category/Product/Order) or hospital (Doctor/Patient/Hospital/MedicalRecord) models exist in `sources/repo` — the final project is the videotube domain (`src/models/*.model.js`). Patterns transfer directly: repo `video.model.js` owner ref (lines 34–37), `playlist.model.js` videos ref-array (lines 12–17), `user.model.js` watchHistory ref-array (lines 35–40). The video's likes-as-user-id-array idea (lines 347–349) differs from repo's separate `like.model.js` document with optional video/comment/tweet refs (lines 4–20) — repo pattern is taught in video 23.
- UNCLEAR: Exact enum string casing for order status (spoken lowercase "pending/cancelled/delivered" at lines 222–224 vs notes' uppercase rendering) and gender enum values ("m", "f", "others" spoken at line 290) — prompts/notes must not assert casing as taught fact. "youtube2" example name (line 91) approximate. Video ending caption truncates mid-sentence (line 365).
- UNVERIFIED (code only spoken, not in repo): all ecommerce/hospital schemas in §5 — SOURCE: transcript only. Cloudinary/S3 URL behaviour described from narration; the Cloudinary upload util itself is taught in video 11.

## 13. Connects to
- Earlier notes this depends on: 05 (boilerplate, field objects, timestamps, basic refs — this video completes the group).
- Later notes that use this: 10 (final User/Video models), 11 (Cloudinary URL storing taught here applied), 19–21 (subscription/aggregation build on refs), 23 (like/playlist/tweet models; likes-array alternative superseded by repo Like document).
- Prompt file(s) made from this: `prompts/data-modelling/data-modelling-node-v1.md` (FULL), `prompts/data-modelling/data-modelling-node-v1-short.md` (SHORT), `prompts/data-modelling/data-modelling-neutral-v1.md` (NEUTRAL) — group prompt for videos 05+06.
