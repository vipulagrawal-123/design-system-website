# UX4G Component Docs — Project Context & Decision Log

Last updated: 2026-06-17

Purpose: a continuation brief for picking this work up in another session / tool /
agent. It records **what we're doing, the key decisions and why, and exactly
where the cursor is right now.** Pair it with:

- **`HANDOVER.md`** — the step-by-step recipe, gotchas, and per-component status.
- **`src/cp-tag.jsx`** — the reference implementation to copy.
- The **Tag** page in the running site + its `Documentation Stages` section in
  Figma (`19097:1494815`) — the visual bar.

---

## 1. The mission

Every component gets a documentation page mirroring the **Button** page:
sections for **Anatomy, Properties, Scenarios, Responsive, Best practices,
Accessibility, Related**. The visual sections are **PNGs built in Figma and
exported**, then wired into that component's `src/cp-<slug>.jsx` config (which
the shared `src/cp-template.jsx` renders). Work proceeds **category by
category** (Form elements → Feedback → Data Display → Navigation → …).

No build step: JSX is transpiled in-browser (Babel-standalone). Run with
`npm start` → http://localhost:3000.

---

## 2. The locked recipe (summary — full version in HANDOVER.md §5/§6)

Build order per component: **Anatomy → Properties → Scenarios → Responsive →
Best practices**, then export, then wire JSX.

Hard rules that came out of multiple rejected attempts (see §3):

- **Frame sizes mirror Button:** Properties **960×320**, everything else
  **480×360**. Export at **scale 2** → 1920×640 / 960×720.
- **Frames are chrome-less:** `cornerRadius = 0`, no stroke, flat fill **bound to
  a variable** (`Background/Neutral/Default`; DO→`…Status/Success/Default`,
  DON'T→`…Status/Error/Default`). The website CSS wrapper supplies the card —
  baking one into the PNG = double-frame bug.
- **Real instances, real props:** drive components with `setProperties` and
  **screenshot-verify the property actually changed**.
- **Real Material icons** via INSTANCE_SWAP on the nested
  `_<comp> item/Leading icon` instance (parent `setProperties` does **not**
  cascade to the icon).
- **Realistic gov.in content** (₹, +91, Aadhaar, PMAY-U, DPDP 2023,
  Verified/Pending/Rejected). No "Placeholder"/"Lorem ipsum".
- **Annotations/captions use DS text styles** (`Label/M/Default`, etc.),
  resolved **by name** (IDs differ between REST and plugin APIs).
- **No "DO"/"DON'T" text baked into best-practice images** (Button has none).
- **Anatomy:** clone the design team's official labelled anatomy frame, strip its
  stroke + cornerRadius, rebind bg. If none exists (Card, **Alert**), build one
  fresh using the `_Marker` components.
- **Scale + wrap:** rescale component instances **~1.5×** so they read at
  Button-like density (do **not** scale captions). Any multi-element row needs
  `layoutWrap = 'WRAP'` **and** its inner container resized to
  `frameWidth − padding`, or content overflows off-canvas.
- **Template hook:** image-mode anatomy needs the `anatomy-stage--image` CSS
  modifier (template adds it only when `config.anatomyImg` is set) so the wrapper
  chrome is stripped and the PNG is the only surface.

---

## 3. Key decisions & why (the journey)

- **Calibrate on one component first.** v1/v2 attempts (built across ~15
  Form-elements components) were rejected wholesale. So we built **Tag**
  end-to-end as the single locked exemplar, got sign-off, and only then treated
  it as the template to scale. Don't batch-build before the recipe is proven.
- **Why v1/v2 were rejected** (each became a hard rule above):
  anatomy copied the whole wrapper incl. description text instead of the clean
  labelled diagram; `setProperties` was a silent no-op (wrong keys / didn't reach
  nested icons); placeholder content + default icons left in; annotations in Inter
  with ad-hoc colors; "DO/DON'T" labels baked into frames; backgrounds were hex
  approximations not bound variables; Card/Modal built from primitives instead of
  real instances.
- **Match Button's exact frame dimensions**, even though a small component (Tag,
  24px) looks sparse on a Button-sized canvas — consistency across the site beats
  per-component fitting. The fix for "looks too small" is `rescale(~1.5)` of the
  instance, **not** shrinking the canvas.
- **Bind backgrounds to variables, resolve by name.** The `VariableID:` prefix
  is mandatory or binding fails silently. After the file duplicate, IDs were
  re-verified rather than trusted blindly.
- **Anatomy double-frame fix** was two-part: strip the cloned frame's own
  stroke/cornerRadius AND apply the `anatomy-stage--image` template modifier.
- **Figma file changed to a duplicate.** Active file is now
  `D0zpnBrmX5uwv0tawKuP9a` (was `C3Kecl9nh78LLblDUn28P6`). Duplicates **preserve
  internal node IDs**, so old IDs mostly resolve — but the file is live/edited, so
  verify each ID before relying on it. (One node, the old Tag anatomy
  `19080:384506`, has already drifted.)
- **Handover packaging:** repo was `git init`'d with a baseline commit; a
  full-tree zip (`~/Documents/UX4G-Design-System-Website-handoff.zip`, incl.
  `.git`, excl. `node_modules`/`.DS_Store`) plus a cover note
  (`~/Documents/UX4G-handoff-note.txt`) were produced for transfer. README points
  new owners at HANDOVER.md.

---

## 4. Status

- ✅ **Reference, correct:** Button, Tag.
- ⚠️ **Form-elements category** (avatar, badge, breadcrumb, checkbox, chip,
  combobox, date-picker, divider, dropdown, file-upload, form-field-group, input,
  link, otp, radio, search, slider, spinner, switch, textarea, time-picker,
  tooltip): have images from **earlier sessions built to the pre-Tag standard** —
  treat as "needs QA/refresh against Tag", not done.
- 🔄 **In progress:** **Context Alert** (Feedback category) — see §5.
- ⛔ **Not started:** rest of Feedback, all of Data Display, Navigation,
  Capture & verification, Utility.

---

## 5. CURRENT CURSOR — Context Alert (in progress)

**User directive:** document **Context Alert only**. Move **System Alert** to its
own dedicated page under the Feedback category — to be documented later.

**Done so far:**
- Created Figma page **`◉ System Alert`** (`23142:360031`), positioned at index 31
  directly under the `---- Feedback ----` divider, right after `◉ Alerts/Toast`.
- Moved the **System Alert** component set (`8842:4589`) + its 4 doc frames
  (`17535:7999` Overview, `17535:7750` States & Variants, `17535:8016` How to Use,
  `17535:8052` Design Specifications) to that page. The `◉ Alerts/Toast` page is
  now **Context-Alert-only**.

**Context Alert facts gathered (current file `D0zpnBrmX5uwv0tawKuP9a`):**
- Component set: **`8854:5772`**; default variant **`8854:5773`**.
- Variant props: **Device** (`Desktop / Tablet`, `Mobile`), **Trailing UI**
  (`Dismiss`, `Action`, `Action+Dismiss`, `Time Stamp`, `Time Stamp+Dismiss`).
- Boolean/text/slot props (note the `#` keys):
  `Show Body#8781:0`, `Progress bar#8782:0`, `Actions#8782:5`,
  `Action 1#8782:15`, `Action 2#8782:20`, `Title#8791:0`, `Body #8791:6`
  (note trailing space in "Body "), `Slot#8834:24`, `Leading Icon#9748:0`,
  `Slot 2#17745:0` (SLOT).
- **No Status variant.** Status (Info/Warning/Error/Success) is conveyed via the
  **leading icon swap**. Icon set `_Icon item` = `8755:4455`; size-24 variants:
  Info `8755:4450`, Warning `8755:4453`, Error `8755:4451`, Success `8755:4449`.
  (Confirm whether the container also color-codes by status, or only the icon —
  was about to verify visually via the States & Variants render.)
- **Anatomy:** the "How to Use" `Example - Container` (`17432:5502`) is a
  step-by-step tutorial, **not** a clean labelled diagram, and no marker-callout
  anatomy exists → **build one fresh** with the `_Marker` components over a real
  Context Alert instance (Card-style fallback).

**Build primitives (verified present in current file):**
- `_Marker` set `7756:5842` → Left `7744:6357`, Right `7756:5843`,
  Bottom `7756:5847`, Top `7756:5855`. `Supporting marker` `7747:5453`.
- Background vars: Neutral `VariableID:8404:27`, Success `VariableID:8853:876`,
  Error `VariableID:8489:965`.
- Text styles (current-file IDs, resolved by name — **re-resolve if reused
  later**): `Label/M/Default` `S:7bf0e40893d69e3632d5c07eb6c104148e1b550a,`,
  `Body/M/Default` `S:effc1672991c8491a09a4df527c89ebacbffa776,`,
  `Body/S/Default` `S:3d1b5536594f30fa43a051b11935b953dbe64556,`,
  `Title/S/Default` `S:d1f0118e8ab36ef269ff318c04dd573fd560b099,`,
  `Title/M/Default` `S:525ce92a43204c2602aeb7be2881dca945eae494,`,
  `Heading/XS/Default` `S:e9065ad90886b6bc554cca115b058ea6c9f2b85b,`.
- Existing Context Alert doc frames (reference for content): Overview
  `17432:5468`, States & Variants `17432:5035`, How to Use `17432:5485`,
  Design Specifications `17432:5521`.

**Proposed Context Alert documentation plan (not yet built):**
- **Anatomy** (fresh, markers): Container, Leading icon (status), Title, Body,
  Action(s), Trailing UI (dismiss / timestamp).
- **Properties** (~6): Status/Type (Info/Warning/Error/Success via icon),
  Trailing UI (Dismiss / Action / Action+Dismiss / Time Stamp), Body
  (title-only vs title+body via `Show Body`), Actions (with/without),
  Leading icon (on/off), Progress bar (on/off).
- **Scenarios** (gov.in): form validation error summary, success confirmation
  (application submitted), DPDP/consent info notice, session/SLA timeout warning
  with action, inline field-level error, dismissible system notice.
- **Responsive:** Desktop/Tablet vs Mobile (the Device variant); text wraps;
  actions stack on mobile.
- **Best practices** (5 DO/DON'T, no labels baked in): one clear primary action;
  status in text not color alone; concise body; correct severity; don't stack
  many alerts.

**Immediate next step:** view the already-rendered `States & Variants`
(`17432:5035`) + default variant (`8854:5773`) images to confirm how status is
expressed, then create the `Documentation Stages` section on `◉ Alerts/Toast`
and build Anatomy → Properties → … per the recipe. Export to
`assets/images/component-anatomy/alert/` and wire `src/cp-alert.jsx`.

---

## 6. Where things live

- Component configs: `src/cp-<slug>.jsx` (renderer: `src/cp-template.jsx`).
- Exported images: `assets/images/component-anatomy/<slug>/`.
- Doc-page CSS: `css/component-page.css` (image-stage rules:
  `anatomy-stage--image`, `cd-stage-img-wrap`).
- Per-component page shell: `UX4G <Name>.html`.
