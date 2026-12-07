# Financial Assistant (single-file merge) — Progress

## What this is
A proof-of-concept single HTML file (`financial-assistant/index.html`) that merges two
existing standalone modules — Insurance Tracker and Debt & Loan Tracker — into one shared
shell, per the binding spec in `SINGLE_FILE_ARCHITECTURE.md`. This is step 1 of that doc's
migration order ("Insurance + Loans — proof of concept — smallest two, prove the shell
mechanism end-to-end, independently reviewed before scaling"). It does **not** replace
`insurance/index.html` or `loans/index.html` — both standalone files are untouched and still
live at their existing paths; this is a parallel POC, not a cutover.

**Not yet wired into `INDEX.md` or `MASTER_ROADMAP.md`** — deliberately, per this session's
scope: this is a proof of concept pending independent review of the merge mechanism, not a
shipped feature. Whoever reviews this should decide whether/when to add it to those files
once the mechanism is confirmed safe to scale to the other 5 modules.

## Built (2026-12-06)

### Shell
- One `<head>` with the shared `:root` / `body[data-theme="light"]` design-token block —
  kept to a single copy (confirmed byte-identical between `insurance/index.html` and
  `loans/index.html` via a real `diff` before assuming it, not taken on faith from
  `SINGLE_FILE_ARCHITECTURE.md`'s own audit claim — see "Verification" below).
- One header bar: brand ("Financial Assistant"), one `#themeToggleBtn`, one
  `#exportBtn`/`#importBtn`/`#importFile` triplet — these are the ONLY surviving copies of
  the 5 ids `SINGLE_FILE_ARCHITECTURE.md` flagged as the real collision risk.
- One top-level nav (`.nav-rail`, two `.nav-item` buttons — "Insurance Tracker" / "Debt &
  Loan Tracker") — a simple tab list, not a full rail-nav port, since 2 top-level items
  doesn't need ITRGenie's internal rail machinery; kept intentionally simple for this POC.
- Two always-present content containers, `#content_ins` and `#content_ln`, siblings in the
  DOM — both modules render into their own container at page load; the shell only toggles
  `display:none`/`''` on whichever is inactive (`FA.showModule(id)`), it does not
  mount/unmount module DOM trees. This matches the spec's "one content area... others
  display:none" wording literally.
- `window.FA` registration object: `registerModule({id, label, containerId, exportFn,
  importFn})`, `showModule(id)`, `getActive()`. Each module's IIFE calls
  `FA.registerModule(...)` once, at the very end of its own script block, after its own
  `render()` has already run once.

### Per-module changes (mechanical, per the spec's "UNCHANGED except..." list)
For both `insurance/index.html`'s and `loans/index.html`'s original `<script>` bodies,
copied verbatim into their own `(function(){ ... })();` IIFE, with exactly these changes:
1. `render()`'s `document.getElementById('content')` → `document.getElementById('content_ins')`
   (Insurance) / `document.getElementById('content_ln')` (Loans).
2. The 5 header-chrome wiring lines removed: `themeToggleBtn.onclick`, `exportBtn.onclick`,
   `importBtn.onclick`, `importFile.onchange`, and the `applyTheme(...)` init call at the
   bottom of the script. (The `applyTheme` function definition and `THEME_KEY` const were
   **left in place**, just now dead code inside that module's own IIFE scope — removing them
   wasn't necessary to avoid collision since they're IIFE-scoped, and leaving them minimizes
   the diff from the original file, closer to the spec's "UNCHANGED... except" framing.)
3. The bodies of the removed `exportBtn`/`importFile` handlers were kept, just promoted to
   named functions (`exportData()`, `importData(file)`) instead of being deleted — these are
   exactly what gets handed to `FA.registerModule()` so the shell's single Export/Import
   buttons can dispatch to whichever module is active. This is additive wiring the spec asks
   for (point 4 of the task), not a logic change — `exportData()`/`importData()` are
   byte-for-byte the original handler bodies.
4. Both own `<style>` blocks concatenated in full (see "CSS" below) — their own component CSS
   (`.tag`/`.policy-card` for Insurance, `.progress-track`/`.progress-fill` for Loans) is
   untouched; each file's copy of the shared `:root`/light-theme token block was deleted
   (kept once, at the top of the shared `<style>`).
5. `loans/index.html`'s own `<script src="./lib/xlsx.core.min.js"></script>` (vendored
   SheetJS, used by its Excel-upload path) was copied into `financial-assistant/lib/` (its
   own self-hosted copy, not a cross-directory reference into `loans/lib/`) and the same
   `<script src="./lib/xlsx.core.min.js"></script>` tag added to the shell's `<head>`.

### Storage keys — unchanged, verified
`insurance_data_v1` and `loans_data_v1` are exactly what each module's `loadData()`/
`saveData()` still read/write — no renaming, no merging into one key. Verified live (see
below): seeding both keys with realistic pre-existing data and reloading shows both modules'
data correctly, and interacting with one module never touches the other's key.

### CSS
Diffed `insurance/index.html`'s and `loans/index.html`'s `<style>` blocks line-for-line
before writing anything (not assumed from `SINGLE_FILE_ARCHITECTURE.md`'s own claim, though
it turned out correct): everything is byte-identical **except** `table.day-table
tr:last-child td{border-bottom:none;}` (Insurance only has this one extra shared-table rule
Loans lacks) and each module's own component-specific block (Insurance: `.tag`/`.tag.green`/
`.tag.rust`/`.tag.gold`/`.policy-card`/`.policy-card.flagged`; Loans: `.progress-track`/
`.progress-fill`). The shared `<style>` block in the shell is built as: one copy of
`:root`/light tokens → Insurance's full style block (minus its token copy) → Loans' full
style block (minus its token copy, so only its two genuinely module-specific rules are new)
→ a small shell-only block (`.nav-rail`, `.nav-item`, `.nav-item.active`, and
`#content_ins`/`#content_ln` sizing — these two containers are `<div>`s per the task's
explicit instruction, not `<main>`, so they need their own selector to inherit the padding/
max-width/overflow the original `main.content{...}` rule gave the standalone pages; a plain
`<div class="content">` would not have matched that tag+class selector).

## Verification (real headless Chromium via Playwright, not just code reading)

All checks below were run against the actual file at
`/home/user/Financial-OS/financial-assistant/index.html`, via disposable Playwright scripts
(not kept in the repo).

- **Fresh load, no seeded data**: 0 console errors, 0 page errors. Insurance Tracker shows by
  default (`#content_ins` display:block, `#content_ln` display:none). Clicking the "Debt &
  Loan Tracker" nav item switches visibility correctly (`#content_ins` → none, `#content_ln`
  → block) and marks the correct `.nav-item.active`. Switching back to Insurance restores
  correctly. Theme toggle flips `body.dataset.theme`, updates the button label, and persists
  to `localStorage['itrgenie_theme']` — verified both directions.
- **Seeded data, both keys, realistic shapes**: seeded `insurance_data_v1` with 2 policies
  (a ULIP and a Term Life policy, matching `{policies:[...], annualIncome, dependents,
  existingLoans}`) and `loans_data_v1` with 1 loan + 2 EMI payments (matching
  `{loans:[{...,payments:[...]}]}`), then reloaded. Both modules render their seeded data
  correctly on their own container; confirmed **no bleed** — `#content_ins`'s HTML never
  contains "SBI" (the loan lender) and `#content_ln`'s HTML never contains "HDFC Life"/"Max
  Life" (the insurers), checked both while hidden and after switching to each. Switching
  away and back preserves each module's own rendered state.
- **Real interactive features, end to end**:
  - Insurance: clicked the real "+ Add a policy" button, filled the Insurer field via the
    real `<input data-f="insurer">`, confirmed `insurance_data_v1` persisted with the new
    policy and its shape (`policies`/`annualIncome`/`dependents`/`existingLoans`) unchanged.
  - Loans: added a loan via "+ Add a loan" (auto-expands), pasted a realistic bank-statement
    line (`05/04/2025 NACH LOAN DEBIT 1,25,000.00`) into the real `#l_import_paste` textarea,
    clicked "Scan & add detected payments", confirmed the feedback message rendered
    ("Detected and added 1 payment(s)...") and `loans_data_v1` recorded `{date:"05/04/2025",
    type:"emi", amount:125000}` — i.e. the documented date-digit-exclusion fix
    (`loans/PROGRESS.md`, 2026-08-11) still works unchanged inside the shell; the 2025 date
    digits were not misread as the amount.
  - Confirmed interacting with one module doesn't touch the other's storage key (Insurance
    data unchanged after the Loans interactions above, and vice versa).
- **Export dispatch**: with Insurance active, clicking the shell's single `#exportBtn`
  downloaded `insurance-<date>.json` containing `policies` (and no `loans` key). Switched to
  Loans, clicked Export again, downloaded `loans-<date>.json` containing `loans` (and no
  `policies` key) — confirmed the shell correctly dispatches to whichever module
  `FA.getActive()` reports, not a stale or hardcoded target.
- **Import dispatch**: exported Insurance's data, cleared all localStorage, reloaded, then
  used the shell's single `#importBtn`/`#importFile` to re-import that same file while
  Insurance was active — confirmed `insurance_data_v1` was restored with its original shape
  and content, and `loans_data_v1` stayed untouched (`null`) — the import never touched the
  inactive module's key.
- **Mobile (375px) and both themes**: full DOM text-node sweep (skipping hidden/display:none
  ancestors, i.e. only checking the actually-visible module) at 375×812, both `dark` and
  `light` themes, both modules populated with realistic seeded data — **minimum font size
  found: 13px** (the design system's own floor) in all 4 combinations, **0 text under 13px**,
  **0 horizontal overflow** (`document.documentElement.scrollWidth` never exceeded
  `window.innerWidth`). Screenshotted both modules in both themes at both 1280px and 375px
  for visual review — nav rail, cards, and seal mark all read correctly, no clipped text, no
  layout breakage.
- **DOM id audit vs. `SINGLE_FILE_ARCHITECTURE.md`'s claim**: enumerated every element with
  an `id` attribute in the live rendered DOM (`document.querySelectorAll('[id]')`) with
  realistic data loaded (2 insurance policies, 1 loan) — **14 total ids, 14 unique, 0
  duplicates** (corrected 2026-12-06: `financial-os-reviewer` independently re-ran this exact
  check and got 14, not 13 as first reported here — traced to 2 `flags_<id>` divs for 2 policies
  plus Loans' own ids rendering into the DOM even while hidden, since both modules eagerly render
  at load; the safety-relevant finding, 0 duplicates, was reconfirmed correct both times). The 5
  ids the architecture doc flagged as the only real collision
  (`themeToggleBtn`, `content`→now `content_ins`/`content_ln`, `exportBtn`, `importBtn`,
  `importFile`) each appear exactly once in the live DOM, confirming the merge actually
  eliminated the collision rather than just moving it.

**Independent review (2026-12-06, `financial-os-reviewer`)**: mechanism confirmed sound and safe
to scale to the remaining 5 modules as-is. Re-verified every claim above independently (IIFE wrap
completeness via line-by-line diff, no-bleed via live seeding, CSS/layout parity via computed-style
comparison not just a screenshot eyeball, both interactive features reproduced live, export/import
dispatch confirmed live with real file downloads/imports). One new generalization risk found, not
caught by this POC's own id-only collision audit: `document.querySelectorAll`/`querySelector` by
**class name** is NOT neutralized by the IIFE wrap (unlike `getElementById`/id-based lookups) —
a class-based query inside one module's IIFE will still match another module's elements if they
share a class. Not a live bug today (checked all 7 modules: only Portfolio uses class-based
document-scoped queries, `.tab-pane`/`.tab-btn` for its own internal tab system, and no other
module shares those class names) — but this needs an explicit check, not just an id check, when
Portfolio is migrated. Added to `SINGLE_FILE_ARCHITECTURE.md`'s migration checklist. Also confirmed
live: Portfolio's `window.addEventListener('resize', ...)` for its tab-bar-overflow detection is a
real instance of the "eager-render-all accumulates global listeners" cost this POC's PROGRESS.md
already flagged as hypothetical — it's concrete, not speculative, once Portfolio joins the shell.

## What surprised me / didn't exactly match the spec's assumptions (relevant to scaling to the other 5 modules)

1. **The spec says the shell creates containers as "div"s, but says `document.getElementById
   ('content')` becomes `document.getElementById('content_<modshortname>')` without saying
   what styles that div needs.** The original per-module CSS targets `main.content{...}`
   (tag + class selector) for the page's own padding/max-width/scroll behavior. A
   shell-created `<div id="content_ins">` does **not** match that selector, so without
   adding a shell-owned override rule, both modules would silently lose their padding/
   max-width and render edge-to-edge. This wasn't called out explicitly in
   `SINGLE_FILE_ARCHITECTURE.md` — I added a small shell CSS rule
   (`#content_ins, #content_ln{ flex:1; overflow-y:auto; padding:26px 32px; max-width:900px;
   margin:0 auto; width:100%; }`, with the same mobile override) rather than discovering this
   visually after the fact. **For the next 5 modules**: each one's own `main.content{...}`
   rule should be checked for this same tag-selector mismatch before assuming the
   concatenated CSS "just works" — it's an easy visual regression to miss if you don't
   screenshot before/after.
2. **Both modules' IIFEs run (and fully render) eagerly at page load, not lazily on first
   nav click.** The spec's wording ("one content area that shows exactly one module's own
   container div at a time, others display:none") is consistent with this, but it's worth
   stating explicitly for the next batch: with 5 more modules (goals, net worth, synthesis,
   portfolio, ITRGenie — the last two being "largest, most complex"), eager-rendering all 7
   modules' full DOM trees at load time could become a real page-weight/first-paint cost,
   especially ITRGenie (27 internal sub-modules of its own). Worth deciding before that batch
   whether to keep eager-mount-all (simplest, matches this POC) or switch to lazy-mount-on-
   first-`showModule()` (more scalable, but means `FA.registerModule()`'s `mount` callback —
   mentioned in the spec's own example signature but unused here since eager rendering didn't
   need it — would need to actually do something).
3. **Dead code left behind is genuinely harmless, but accumulates.** Each module keeps its
   own now-unused `THEME_KEY`/`applyTheme()` (IIFE-scoped, never called) per the "UNCHANGED
   except" instruction. For 2 modules this is trivial; for 7 it's 7 small dead functions sitting
   in the final file. Not a correctness problem (confirmed — 0 console errors, no collision,
   IIFE scoping holds), just worth a conscious call next round on whether to also strip these
   for cleanliness once the mechanism itself is proven, vs. keeping the diff minimal per
   module forever.
4. **The `:root`/light-theme token dedupe and the "only 5 ids collide" claim in
   `SINGLE_FILE_ARCHITECTURE.md` both checked out exactly as documented** — a real `diff` of
   both files' `<style>` blocks (not assumed) found precisely the differences described
   above, nothing more. No surprises there; worth recording that the audit this doc is built
   on held up under direct re-verification for this pair.
5. **Loans' vendored `xlsx.core.min.js` needed a decision the spec didn't make explicitly**:
   reference it via a relative path into `loans/lib/` (cross-module file reference, but not
   cross-module *logic* coupling), or copy it into this module's own `lib/`. Chose to copy
   (self-hosted under `financial-assistant/lib/`, matching this repo's own "self-host, don't
   reach across module boundaries" convention from `financial-os-conventions`) — this means
   if/when `loans/` itself updates its vendored copy, this shell's copy won't automatically
   follow. Flagged here since Portfolio and ITRGenie (the last migration batch) also vendor
   libraries (SheetJS, PDF.js) and will hit the same decision point, at larger file-size cost.

## Known gap
This POC only proves the mechanism for 2 modules. Scaling to Goals, Net Worth, Synthesis,
Portfolio, and ITRGenie is explicitly out of scope for this session (see
`SINGLE_FILE_ARCHITECTURE.md`'s migration order) and each of those still needs its own
independent review pass before being added, per that doc's "Non-negotiables" section.

## Design invariants
- Same as every other module (see `financial-os-conventions`): zero external dependencies,
  fully offline, nothing leaves the browser, shared `itrgenie_theme` key, own data key never
  touched by another module.
- Specific to this shell: `window.FA` is the only new piece of shared surface between
  modules, and it is intentionally thin (registration + visibility + active-module lookup)
  — modules still never call each other's functions or read each other's `data` variable
  directly, preserving the "modules only talk through localStorage" rule from
  `SINGLE_FILE_ARCHITECTURE.md`.

Files touched: `/home/user/Financial-OS/financial-assistant/index.html` (new),
`/home/user/Financial-OS/financial-assistant/lib/xlsx.core.min.js` (new, copied from
`loans/lib/`), `/home/user/Financial-OS/financial-assistant/PROGRESS.md` (new, this file).
No existing module file was modified.

## Updated (2026-12-06) — batch 2: Goals, Net Worth Dashboard, Synthesis added

Scaled the proven POC mechanism from 2 modules to 5. The shell now contains Insurance, Debt &
Loan, Goals, Net Worth Dashboard, and Synthesis — Portfolio and ITRGenie remain explicitly
deferred to a future session per `SINGLE_FILE_ARCHITECTURE.md`'s migration order (they're last:
largest/most complex). Still not wired into `INDEX.md`/`MASTER_ROADMAP.md` — still pre-launch,
pending review.

### Per-module changes
Same mechanical "UNCHANGED except" rules as Insurance/Loans: each module's entire original
`<script>` body copied into its own `(function(){ ... })();` IIFE; `render()`'s
`document.getElementById('content')` → `document.getElementById('content_gl'/'content_nw'/
'content_syn')`; the 5 header-chrome wiring lines removed; exportBtn/importFile handler bodies
promoted to named `exportData()`/`importData(file)` functions and registered via
`FA.registerModule()`. Verified correct with a real diff (not eyeballed) against each standalone
file's script body — see "Verification" below.

- **Goals** (`gl`): straightforward case, exported/imported via the same JSON-blob pattern as
  Insurance/Loans.
- **Net Worth Dashboard** (`nw`): its `importData(file)` keeps the full original branch logic
  (own-export JSON restore vs. a cross-module `{category,label,value,asOf}[]` feed array merged
  via `mergeNetWorthFeed()`, vs. an "unrecognized file" alert) — only the event-based
  `e.target.files[0]`/`e.target.value=''` bits were dropped, since the shell now owns the file
  input and passes the `File` directly.
- **Synthesis** (`syn`): the one real exception to the established pattern. Synthesis's own
  standalone page has no Export/Import UI at all (it's read-only by design), so
  `FA.registerModule()` is called here with **no `exportFn`/`importFn`** — the shell's
  `showModule()` was extended to grey out (`disabled`) the shared Export/Import buttons whenever
  the active module doesn't register one, rather than leave them silently do nothing. Synthesis's
  own "↻ Refresh" button (`location.reload()`) was lifted out of its IIFE into the shell's shared
  header instead, since a full-page reload isn't a per-module action to dispatch — it reloads the
  whole shell regardless of which tab is active, wired once like the theme toggle.

### A collision class beyond the POC's own checklist: CSS rules sharing a selector name
The POC's two checklist items (tag+class selectors a generic container won't match; class-based
`document.querySelector(All)` collisions) were both checked for all three new modules and came up
clean: zero `document.querySelector`/`querySelectorAll` calls by class in any of Goals/Net
Worth/Synthesis (confirmed by grep — they only use `getElementById` for the fixed header-chrome
ids, everything else is scoped to a card/container element, not `document`).

But a **third, related collision class** turned up doing the required real property-level diff of
all five modules' `<style>` blocks (not assumed): plain CSS rules that share a selector name with a
**different declared value** once more than two modules define it. Concretely:
- `.progress-track`/`.progress-fill` — Loans, Goals, and Synthesis each define these with different
  values (Loans: 7px radius, unconditionally green; Goals: 4px radius, gold-by-default with
  `.ontrack`/`.behind` modifiers; Synthesis: a third set of height/margin values, also
  gold-by-default). Left as one shared, unscoped rule, whichever module's `<style>` block
  happened to be concatenated last would silently win for every module using that class —
  confirmed this is not hypothetical: without the fix below, Loans' own EMI progress bars would
  render **gold instead of green** site-wide, a real cross-module visual regression.
- `.field`/`.result-box`/`.result-box .verdict`/`.result-box .verdict-detail`/`.panel-header`/
  `.panel-header p.desc`/`.card h3`/`.field-row`/`.breakdown-bar`/`.legend .dot` — Net Worth and
  Synthesis each customize several of these slightly for their own denser dashboard layouts
  (different `min-width`, `margin-top`, font sizes).

Resolved the same way as the POC's own tag+class-selector finding: scoped every differing
declaration under that module's own `#content_<mod>` container id (e.g. `#content_gl
.progress-fill`, `#content_syn .result-box .verdict`) — higher specificity than the bare class, so
it reliably wins for that module's own elements without touching any other module's rendering or
any module's own JS/HTML. Where two modules' values were genuinely byte-identical (most of the
shared boilerplate — `.card`, `.btn*`, `table.day-table*`, `.helptext`, `.tag`/`.tag.green`/
`.tag.rust`/`.tag.gold`, etc.), nothing was re-added at all, consistent with how the POC treated
Loans' duplicate rules. Also scoped Synthesis's own `@media(max-width:760px)` overrides the same
way (it has by far the most mobile-specific tuning of the three) — e.g. `body{font-size:16px}` and
`.brand h1`/`.brand .sub` target the shell's own single shared header/body, not per-module content,
so those two specific lines were either dropped (body — can't meaningfully scope a single global
element per-tab without JS, and everything Synthesis actually renders already hits the 13px+ floor
via its own explicit class rules, confirmed in the mobile sweep below) or applied as a harmless
global tweak (`.brand h1` — the ONE shared header, trivially smaller on mobile, no other module had
an opinion on it).

### `main.content` sizing (POC's own checklist item (a))
Same fix pattern as the POC: `main.content` doesn't exist in the merged DOM for these three modules
either (the shell's containers are plain `<div>`s). Net Worth and Goals use the same 900px
max-width/18px mobile padding as Insurance/Loans, so they were folded into the existing
`#content_ins, #content_ln` sizing rule; Synthesis's own standalone page uses a wider 1000px
max-width and a 16px (not 18px) mobile padding for its denser dashboard, so it got its own
`#content_syn{...}` rule preserving that difference rather than collapsing it to the other four's
900px.

### Verification (real headless Chromium via Playwright, disposable scripts, not kept in the repo)
- **Fresh load**: 0 console/page errors. All 5 nav items switch content correctly (exactly one
  `content_<mod>` visible at a time, matching `.nav-item.active`). Theme toggle flips
  `body.dataset.theme`, persists to `itrgenie_theme`, 0 new errors after interacting.
- **Mechanical transformation correctness**: diffed each new module's merged-IIFE body against its
  original standalone `<script>` body programmatically (not eyeballed) — confirmed the ONLY
  differences for all three are exactly the documented ones (content id, chrome-wiring removal,
  export/import promotion to named functions, `FA.registerModule()` call added). Caught and fixed
  one transcription slip during manual editing (a dropped closing backtick in Goals' inflation
  helptext block) via this diff before it could ship — exactly the kind of mistake a line-by-line
  diff is for. All 7 inline `<script>` blocks also pass `node --check` (syntax-valid).
- **Seeded data, all 5 keys simultaneously, realistic shapes** (2 insurance policies, 1 loan with
  payments, 2 goals incl. one Emergency-fund-category, net worth with 3 asset rows + 1 liability +
  2 snapshots, synthesis own FI/shock fields) **+ reload**: each module's own tab shows its own
  data; checked every pair of Insurance/Loans/Goals/Net Worth for literal string bleed of
  owner-specific labels (0 found) — note the first pass of this check produced a false positive
  (Net Worth's own hardcoded liability-form placeholder "Home loan (SBI)" collided with a
  same-named seeded loan lender, both independently chosen); distinguished real bleed from
  coincidental seed-string overlap by re-seeding with a non-overlapping lender name and
  re-confirming clean. Synthesis correctly aggregates: net worth total matches the latest
  snapshot, the seeded loan lender and goal name both surface in its Debt/Goals cards, and its
  Portfolio card shows the honest "No holdings tracked yet — add your holdings... →" empty state
  (Portfolio's own module isn't in the shell yet, `portfolio_data_v1` was never seeded) rather than
  crashing or fabricating a number.
- **Real interactive features**: Goals — clicked "+ Add a goal", confirmed `goals_data_v1` gained a
  row, then filled the real `#g_name` field on the newly-expanded card and confirmed it persisted.
  Net Worth — filled the real guided add-item form (`#add_label_investments`/`#add_value_investments`)
  on the Investments category card and submitted it, confirmed the row landed in
  `networth_data_v1.categories.investments.rows` with the right label/value (not just the bulk-paste
  path). Synthesis — changed its own FI-card "Monthly investment" input, the Insurance-adequacy
  card's income field, and clicked an income-shock gap-length preset button; confirmed all three
  persisted to `synthesis_data_v1` (its own key) and, critically, confirmed byte-for-byte that
  `insurance_data_v1`/`loans_data_v1`/`goals_data_v1`/`networth_data_v1` were completely unchanged
  afterward — re-verifying the no-write guarantee live, not just by code reading.
- **Export/Import dispatch**: exported from each of Insurance/Loans/Goals/Net Worth while active,
  confirmed the right filename prefix and a shape-specific key in each download. With Synthesis
  active, confirmed both Export and Import buttons are visibly `disabled` (the new shell-level
  behavior, since Synthesis registers no exportFn/importFn) and re-enable immediately on switching
  back to a module that has them.
- **CSS collision checklist items, explicit, for each of the 3 new modules**: (a) computed-style
  comparison (`getComputedStyle`, not a screenshot) of `.card`/`.field`/`.result-box`/`.panel-header`
  (+ module-specific overrides) between each standalone page and its container inside the shell —
  all matched exactly, including Net Worth's/Synthesis's customized values (`.field{min-width}`,
  `.result-box .verdict{font-size}`, etc.) that would have leaked into other modules if left
  unscoped. (b) grepped all three files for `document.querySelector`/`querySelectorAll` — zero
  hits, confirmed clean. Also specifically re-verified the progress-bar 3-way collision found above:
  with Loans/Goals both seeded, Loans' `.progress-fill` computed to `rgb(74,155,110)` (green, its
  own standalone color) and Goals' computed to gold (no modifier) / green (`.ontrack` modifier) —
  i.e. confirmed the fix actually prevents the regression it was written for, not just that the
  rule exists.
- **Mobile (375×812) and both themes, all 5 modules**: full DOM text-node sweep per module (matching
  the POC's method) — minimum visible font size 13px in all 10 combinations (5 modules × 2 themes),
  0 text under 13px, 0 horizontal overflow (`scrollWidth` vs `innerWidth`) in any combination,
  including the 5-item nav-rail wrapping to two rows at this width. Screenshotted several
  combinations (desktop dark Net Worth, desktop light Synthesis, mobile dark Goals, mobile light
  nav-rail with all 5 items) for visual sanity — seal mark, hairline borders, gold/rust/green
  accents all read correctly, no clipped text.
- **DOM id audit** (`document.querySelectorAll('[id]')`, all 5 modules' realistic data loaded, one
  Goals card and one Loans card expanded so their dynamically-generated per-row ids are actually in
  the DOM): 119 total ids, 119 unique, **0 duplicates**.

### What surprised me / didn't match the proven mechanism now that it's handling 5 modules
1. **A CSS collision class the POC's own checklist didn't name**: the tag+class-selector item (a)
   and the class-based-query item (b) are both real and both checked clean here, but neither covers
   "two modules declare the SAME plain class selector with a DIFFERENT value" — which is exactly
   what happened with `.progress-track`/`.progress-fill` once a third module (after Loans) reused
   those names with different numbers. This wasn't a problem for the 2-module POC because nothing
   collided yet; it's a real, reproduced regression risk starting at module 3, and will need the
   same scoping discipline applied to Portfolio/ITRGenie's own CSS before that batch ships — **this
   is the single most important thing to carry forward**, more than the two named checklist items,
   since Portfolio's own CSS is comparably sized to Synthesis's and ITRGenie has 27 internal
   sub-modules worth of component classes that have never been cross-checked against the other
   modules' class names at all.
2. **Synthesis is a genuinely different shape of "module" than the other four**, and the shell
   needed two small, deliberate extensions to its own (not module-level) logic to fit it in
   cleanly: (a) `FA.showModule()` now disables Export/Import when the active module didn't register
   a handler for one, rather than leave the shared buttons do nothing silently; (b) its "↻ Refresh"
   button was lifted into the shared header rather than kept module-local, since reload isn't a
   per-module action. Both are shell-only additions — no module's own script was touched beyond the
   documented mechanical changes — but they're new shell capability the 2-module POC never needed,
   worth having reviewed explicitly since the next batch (Portfolio/ITRGenie) will very likely need
   its own shell extensions too (Portfolio's own internal 4-tab system, in particular).
3. **A concrete, non-hypothetical freshness gap from eager-mount-all, specific to Synthesis**:
   verified live — editing Goals, then switching straight to the Synthesis tab in the same page
   session (no reload), shows Synthesis's OLD view of Goals' data, because `nwData`/`goalsData`/
   `portfolioData`/`loansData`/`insuranceData` are read once (as plain top-level `const`s) when
   Synthesis's IIFE first runs at page load, not re-read on tab-switch. The standalone Synthesis
   page always had this same read-once-at-load limitation, with its own "↻ Refresh" button as the
   documented way to force a fresh read — but on the standalone page, "the page" is Synthesis alone,
   so a normal user flow (fill in Goals, open Synthesis in a reload/new load) always saw fresh data
   without ever touching Refresh. Inside the shell, the same user flow (fill in Goals, click the
   Synthesis NAV ITEM) does NOT trigger a fresh read, which is new, real friction the standalone
   page never had. Clicking the shell's Refresh button does fully reload the page (confirmed:
   Synthesis then shows the fresh data) but **also resets the active tab back to Insurance** (the
   shell's hardcoded first-registered-module default) — so the fix for staleness costs the user
   their place in the shell. Deliberately NOT patched in this session (would mean either making
   Synthesis's reads live/reactive, or having the shell remember+restore the last-active tab across
   a reload — both are real design decisions, not mechanical ports, and out of scope for "apply the
   same proven mechanism"). Flagging for the next session or reviewer to decide: this gets more
   important, not less, if a future Portfolio/ITRGenie-aware Synthesis update leans on it further.
4. **A real, not-hypothetical false positive in my own bleed-testing method**: my first pass at a
   cross-module string-bleed check flagged Net Worth as "leaking" the loan lender name "SBI" — which
   turned out to be Net Worth's own hardcoded liability-form placeholder text ("Home loan (SBI)"),
   coincidentally identical to the test's independently-chosen seed value for the Loans lender name.
   Re-seeded with a non-colliding lender name and reconfirmed clean. Noted here since it's a good
   illustration of why "0 bleed" needs genuinely distinct seed values per module, not just "any
   realistic-looking data" — a coincidental string collision between the TEST's own fixtures and a
   module's real UI copy would otherwise read as app bleed when it isn't.

Files touched this update: `/home/user/Financial-OS/financial-assistant/index.html` (edited —
Goals/Net Worth Dashboard/Synthesis added to the existing shell), this file. No existing module
file (`goals/index.html`, `networth/index.html`, `synthesis/index.html`, or any other) was modified.

## Updated (2026-12-06) — batch 3: Portfolio Tracker + ITRGenie added (all 7 modules now in the shell)

Scaled the proven mechanism to the last, largest, most complex two modules per
`SINGLE_FILE_ARCHITECTURE.md`'s migration order. The shell now contains all 7: Insurance, Debt &
Loan, Goals, Net Worth Dashboard, Synthesis, Portfolio Tracker, ITRGenie. Still not wired into
`INDEX.md`/`MASTER_ROADMAP.md` — still pre-launch, pending review (explicitly out of this
session's scope per the task).

### Per-module changes
Same "UNCHANGED except..." mechanical rules as every prior batch — each module's entire original
`<script>` body copied into its own `(function(){ ... })();` IIFE. Diffed programmatically (not
eyeballed) against each original file; confirmed the only differences are exactly the ones listed
below, nothing else. Both wrapped bodies independently pass `node --check`.

- **Portfolio** (`pf`): `render()`'s `document.getElementById('content')` →
  `document.getElementById('content_pf')`; the 5 header-chrome wiring lines removed; the inline
  `exportBtn.onclick`/`importFile.onchange` bodies promoted to named `exportData()`/`importData(file)`
  functions, byte-for-byte unchanged otherwise. Portfolio's own `ensureXlsxLoaded()`/
  `ensurePdfJsLoaded()` lazy-load pattern (self-hosted SheetJS 437KB / PDF.js+worker ~1.5MB,
  injected via a dynamic `<script>` tag on first use, not at page load) is **completely
  unchanged** — ported forward as the model for heavy optional libraries, not reinvented (see
  "Heavy optional libraries" below for how ITRGenie reuses this same pattern).
- **ITRGenie** (`itr`): its own `renderRail()`'s `getElementById('rail')` →
  `getElementById('itr_rail')`, `renderContent()`'s `getElementById('content')` →
  `getElementById('itr_content')` — the two ids on ITRGenie's own nested
  `nav.rail`/`main.content` elements, not to be confused with the shell's own `#content_itr`
  outer toggle container (see "ITRGenie's two-level container" below). The 5 header-chrome wiring
  lines removed the same way as every other module; exportBtn/importFile bodies promoted to named
  functions. **Not previously lazy at all** — ITRGenie's own standalone page loaded SheetJS/PDF.js
  unconditionally via blocking `<script>` tags and assumed `XLSX`/`pdfjsLib` were already global
  at its 3 usage sites (AIS upload, the shared `wireFileUpload`, `wireFolderUpload`). Those 3 sites
  now `await ensureXlsxLoaded()`/`await ensurePdfJsLoaded()` first — ITRGenie's own copy of
  Portfolio's exact lazy-load pattern (`loadScriptOnce`/`ensureXlsxLoaded`/`ensurePdfJsLoaded`,
  renamed with an `itr`/`itrLib` prefix to stay IIFE-local), not shared/centralized — see "Heavy
  optional libraries" below for why a shell-level shared loader was deliberately rejected. The
  top-level synchronous `if(typeof pdfjsLib !== 'undefined'){ pdfjsLib.GlobalWorkerOptions.workerSrc
  = ... }` check (which only worked because the library was previously loaded synchronously before
  this code ran) was removed and its one line moved inside `ensurePdfJsLoaded()`, run once right
  after the library actually loads — same fix Portfolio's own loader already needed for the same
  reason.

### Storage keys — unchanged, verified
`portfolio_data_v1` and `itr_advisor_profile_v1` are exactly what each module's own
`loadData()`/`loadProfile()` still read/write. **`portfolio_livekey_v1` (the Twelve Data API key)
confirmed excluded from Portfolio's export**, exactly like the standalone file — verified live: a
seeded `portfolio_livekey_v1` value never appears anywhere in the downloaded export JSON (checked
the raw file text, not just `JSON.parse`'d keys), stays untouched in `localStorage` after export,
and isn't part of `data` at all (it's read via its own `getTwelveDataKey()`/`localStorage.getItem`
helper, never folded into the `data` object `exportData()` serializes — this was true on the
standalone page and the merge didn't touch that logic).

### ITRGenie's two-level container (a deliberate, documented exception to "one container div")
Every other module (including Portfolio) gets a single shell-owned `<div id="content_<mod>">` as
its root, per the architecture doc's "a div, not a `<main>`" instruction. ITRGenie's own
standalone page has a **bifurcated** layout instead — `.body-flex` containing a `nav.rail`
(internal rail-nav, its OWN second instance of a registry/rail-nav pattern, scaled to 27 internal
sub-modules) sitting beside a `main.content` — so a single flat div can't hold ITRGenie's own
internal structure the way it holds everything else. Resolved as:
```html
<div id="content_itr" style="display:none">        <!-- shell-owned outer toggle target -->
  <div class="body-flex">                           <!-- ITRGenie's own original markup, unchanged -->
    <nav class="rail" id="itr_rail"></nav>
    <main class="content" id="itr_content"></main>
  </div>
</div>
```
`#content_itr` is the only id the shell's `FA.showModule()` ever touches (exactly like every other
module's container); `itr_rail`/`itr_content` are ITRGenie's own two original ids, renamed only to
avoid colliding with any future module that might someday introduce its own bare `#rail`/`#content`
(neither currently does, confirmed by grep, but the rename costs nothing and removes the risk
pre-emptively rather than waiting to discover it). ITRGenie's own `renderRail()`/`renderContent()}`
need no other changes — each already captures its target element into a local variable once, so
the id rename is a true one-line fix per function (confirmed by grep: exactly one
`getElementById('rail')` and one `getElementById('content')` in the entire original file).

### ITRGenie's own internal `registerModule()` vs. the shell's `window.FA.registerModule()` — re-confirmed safe
A prior batch's review reasoned this was safe from outside the shell (ITRGenie's own
`registerModule()` pushes into an IIFE-scoped `ModuleRegistry` array, entirely separate from
`window.FA`). Re-confirmed now that ITRGenie is actually inside the shell, not just reasoned about:
grepped the final merged file for every call site — all 27 internal sub-module registrations use
the bare, IIFE-scoped `registerModule(FooModule)`; the one call that talks to the shell is
explicitly `FA.registerModule({...})` at the very end of ITRGenie's block. Never the same
identifier, never ambiguous, confirmed live (0 console/page errors, both internal and shell
registration working correctly — see Verification below).

### Heavy optional libraries — ported Portfolio's pattern forward, kept per-module (not centralized)
Both Portfolio and ITRGenie need SheetJS (Excel import) and PDF.js (CAS PDF import for Portfolio,
Form16/broker-PDF upload for ITRGenie) — 437KB + ~1.5MB combined, too much to load unconditionally
at shell load just because 2 of 7 modules might eventually need them. Portfolio's own existing
`ensureXlsxLoaded()`/`ensurePdfJsLoaded()` (dynamic `<script>` injection on first use, cached via a
promise map, re-renders to show loading/error state) is the proven model — ported forward, not
reinvented, for both modules.

**Deliberately NOT centralized into a shared `FA.ensureXlsxLoaded()` shell helper**, even though
both modules need the identical function — `SINGLE_FILE_ARCHITECTURE.md`'s own non-negotiable
list is explicit: "No new cross-module JS coupling is introduced — modules still only talk through
localStorage, exactly as today." A shell-level loader both modules called into would be exactly
that kind of new coupling (not through localStorage), so each module keeps its own independent
copy instead — same convention this codebase already uses for every other shared-shape helper
(`parsePastedRows`/`resolveThousandsMerge`/etc., copy-pasted verbatim across Insurance/Loans/
Goals/Net Worth/Portfolio already, each with its own comment trail saying so). ITRGenie's copy
uses an `itr`/`itrLib` identifier prefix (`itrLoadScriptOnce`, `itrXlsxLoadState`, etc.) purely to
stay comfortably readable within its own IIFE, not because it needed to avoid a collision (the
IIFE wrap already prevents that).

**One real, accepted cost of this choice, found and verified live, not just reasoned about**:
vendored library file content was confirmed byte-identical across `portfolio/lib/` and
`itrgenie/lib/` (`diff -q` on all of `xlsx.core.min.js`/`pdf.min.js`/`pdf.worker.min.js` — 0
differences) before copying either into `financial-assistant/lib/`, so there's no version-skew
risk to flag. But because `typeof XLSX`/`typeof pdfjsLib` are genuinely global regardless of which
module's loader checks them, if a session uses both Portfolio and ITRGenie close together and both
independently decide a library isn't loaded yet at nearly the same moment, each injects its own
`<script>` tag — a harmless double-fetch/double-eval of the same global, not a correctness bug,
but also not something a shared loader would have done. Flagged here rather than silently
accepted; not reproduced in this session's own testing (verified a single lazy-load trigger per
library works correctly — see Verification below), a genuinely rare race, not a routine occurrence.

**A second, pre-existing wrinkle this batch found, not caused**: `financial-assistant/index.html`'s
`<head>` already has an *unconditional* `<script src="./lib/xlsx.core.min.js">` tag, added during
the Loans migration (batch 1) for Loans' own simpler Excel-upload path. Because that script runs
before any module's own IIFE, `typeof XLSX !== 'undefined'` is already true by the time Portfolio's
or ITRGenie's own `ensureXlsxLoaded()` ever checks — so XLSX itself isn't actually "lazy" in this
merged file the way it is on Portfolio's/ITRGenie's own standalone pages; only the larger PDF.js
(~1.5MB) genuinely still is. Revisiting Loans' own unconditional load to make XLSX lazy everywhere
would mean modifying Loans' own migration from batch 1, explicitly out of this batch's scope —
flagged here as a known, deliberate boundary rather than silently left for someone to rediscover.

### Eager vs. lazy mount — decided: **lazy-mount for Portfolio and ITRGenie specifically**, measured not guessed
Per `SINGLE_FILE_ARCHITECTURE.md`'s explicit instruction, this is the batch where the decision had
to be made, not deferred again. The registry's `mount` callback (present in the POC's own
`registerModule()` signature since batch 1, never used) is now exercised for the first time:
`FA.registerModule({..., mount: function(){ render(); }})` for Portfolio and
`{..., mount: function(){ activeModuleId='__dashboard__'; renderRail(); renderContent(); }}` for
ITRGenie — each module's own first real `render()`/init call is deferred out of its IIFE's
top-level execution and into this callback, invoked by `FA.showModule()` exactly once, the first
time that module's nav item is actually clicked (guarded by a `_mounted` flag so repeat clicks
never re-run it). All 5 previously-migrated modules are completely unaffected — they never set
`mount` at all, so the new `if(activeMod.mount && !activeMod._mounted)` branch in `showModule()` is
a no-op for them, identical behavior to before this batch.

**Measured, not assumed** (real headless Chromium, `performance.now()` around the actual
operations, 3 runs each, numbers stable within a few ms):
- Full page load time, current file (Portfolio/ITRGenie lazy): **~100ms**.
- Full page load time, same file with Portfolio+ITRGenie monkeypatched to eager-mount
  immediately on `registerModule()` (simulating what this batch would look like without the
  lazy-mount decision): **~99ms** — a genuinely negligible difference, within normal run-to-run
  noise.
- Cost of Portfolio's own first mount in isolation (its `render()`, which builds all 4 tab panes
  plus registers the `window.resize` listener): **~5.6ms**.
- Cost of ITRGenie's own first mount in isolation (Dashboard view render only — its other 27
  internal sub-modules never render until individually clicked, eager or lazy makes no difference
  to them): **~1.5ms**.

**Honest conclusion: the raw load-time argument alone does *not* justify lazy-mount for these two
specific modules** — both are cheap enough in a modern browser that eager-mounting all 7 would
have been a perfectly defensible choice on performance grounds alone, and this doc says so plainly
rather than overstating a savings that the real numbers don't support. The decision to use
lazy-mount anyway rests on three other grounds, each real rather than hypothetical:
1. **Portfolio's own `window.addEventListener('resize', ...)` (tab-bar-overflow detection) is a
   concrete, persistent, page-lifetime cost that lazy-mount removes entirely for anyone who never
   opens the Portfolio tab** — not reduced, removed. Small per listener, but exactly the kind of
   cost `SINGLE_FILE_ARCHITECTURE.md`'s own migration checklist flagged as "accumulates linearly
   with every module added."
2. **This is explicitly the moment the task said to exercise the registry's own `mount` stub**,
   present but unused since the POC — doing so now, on the two modules the spec named, validates
   that path actually works (confirmed live, see Verification below) rather than leaving it
   untested indefinitely.
3. **Zero regression risk found from making this choice** — the full verification pass below
   (fresh load, seeded data, CAS/Excel imports, ITRGenie sub-modules, mobile sweep, full-suite
   regression) passed identically whether reasoned about with lazy-mount in mind or not; there was
   no feature that broke or needed special-casing because of the deferral.

### CSS collisions — required scripted property-level diff across ALL 7 modules, not just the 2 new ones
Wrote a standalone Python script (not kept in the repo; logic described here in full since the
task requires the complete list, not a summary) that parses each of the 3 `<style>` blocks being
compared — the already-merged shell (representing ins/ln/gl/nw/syn's already-resolved CSS),
Portfolio's own standalone `<style>` block, and ITRGenie's own standalone `<style>` block — into
`selector -> {property: value}` maps (top-level rules and `@media` rules parsed separately), then
diffs every selector present in 2+ of the three sources. A first pass of this script had a real
bug worth recording: naive comment-stripping combined with extracting the shell's CSS via a
line-pattern match on the literal text `<style>` (instead of exact line numbers) silently dropped
several comment blocks that happen to mention the substring "`<style>`" in prose (e.g. "Debt &
Loan Tracker's own `<style>` block..."), which corrupted the parse for everything after them and
caused the script to silently miss a real collision (`.notice` — see below) on the first run.
Fixed by extracting each file's `<style>` block via exact line numbers (already known from reading
each file) instead of pattern-matching on text that can appear inside a comment — re-ran and cross
-checked the corrected output against a second, independent manual read before trusting it.

**Full list of real collisions found (same selector, genuinely different declared values) — 21 at
desktop width, 3 more inside `@media(max-width:760px)`, resolved the same way as every prior
batch: scoping the differing declaration under `#content_pf`/`#content_itr` for specificity, never
touching the module's own JS/HTML or any other module's rendering:**

Desktop:
- `.notice` — Goals' already-shared `margin-top:8px` vs. Portfolio's own `margin-bottom:12px` (no
  `margin-top` at all) — missed by a first, buggy run of the diff script (see above), only caught
  because the corrected script was run before trusting the "clean" first result, not instead of
  it. Fixed: `#content_pf .notice{ margin-top:0; margin-bottom:12px; }` (explicit `margin-top:0`
  needed, not just adding `margin-bottom` — otherwise the bare rule's `margin-top:8px` would still
  leak in under Portfolio's own elements too, since a scoped rule only overrides the SPECIFIC
  properties it redeclares, not properties it doesn't mention).
- `.panel-header p.desc` — Portfolio's own 680px `max-width` vs. the shared 640px (ITRGenie
  matches the shared value already, no action needed for it).
- `.result-box` / `.result-box .verdict` / `.result-box .verdict-detail` — three-way split
  (shell/Portfolio/ITRGenie each use a different `margin-top`/`font-size`), same shape as the
  already-established Loans/Goals/Synthesis `.progress-track` split from batch 2.
- `.stat-tile` / `.stat-tile .stat-value` — Portfolio's own `panel` background (vs. shared
  `panel-2`) and 25px value size (vs. shared 23px).
- `.tag` — Portfolio's 6px `margin-left` vs. shared 8px; ITRGenie's own version has no
  `margin-left` at all (needs an explicit `margin-left:0` override, not just omission, same
  "explicit zero" reasoning as `.notice` above) plus its own `letter-spacing:0.5px`.
- `.card h3` / `.btn` — ITRGenie's own versions add `color:var(--text)` / `letter-spacing:0.3px`
  respectively; both effectively no-op in practice (`color:var(--text)` already matches the
  inherited default; the letter-spacing is a sub-pixel cosmetic flourish) but scoped anyway for
  byte-level fidelity to the original rather than silently dropped as "doesn't matter."
- `.field` — ITRGenie's own 180px `min-width` vs. shared 160px (Portfolio matches the shared value
  already, no action needed for it).
- **`.empty-state` — a second, genuinely new "different-looking component sharing a class name"
  collision beyond the one already found in batch 2 (`.progress-track`/`.progress-fill`)**.
  ITRGenie's own `.empty-state` is a centered, muted placeholder text block
  (`text-align:center; padding:30px 0`) used for "no module selected"/"nothing yet" states inside
  its 27 internal sub-modules. The already-shared `.empty-state` (established by Synthesis in
  batch 2) is a flex row with a button (`display:flex; justify-content:space-between`) — visually
  a completely different component that happens to reuse the same class name. Left unscoped,
  whichever `<style>` block sorted last in the concatenated sheet (ITRGenie, being appended last)
  would have silently turned every one of Synthesis's own empty-state cards (5 of them, one per
  data source with no data yet) into a centered text block with no button, a real, visible
  regression on a module this batch never touched directly. Fixed:
  `#content_itr .empty-state{...}` (ITRGenie's own values, scoped).
- `table.day-table` / `td` / `th` — Portfolio's own 13px `font-size`/760px `min-width` (desktop)
  and `white-space:nowrap` on `td`/`th`; ITRGenie's `th` adds `letter-spacing:0.5px`.
- **`table.day-table input[type="number"], table.day-table input[type="date"]` — a collision my
  own selector-text diff script could NOT catch by construction, and had to be found by reasoning
  about overlapping attribute-selector matches separately** (see "A second collision class the
  selector-diff script can't see" below for the general pattern). Portfolio's own rule
  (`width:100px`) and Net Worth's already-shared
  `table.day-table input[type="text"], table.day-table input[type="number"]` rule
  (`width:100%; min-width:70px`) both match the SAME element shape
  (`table.day-table input[type="number"]`) despite having textually different selector lists — so
  they're invisible to a diff that only compares identical selector *strings*. Left unscoped, Net
  Worth's own inline-editable table-number-inputs (used for editing asset/liability values
  directly in its table) would have been silently shrunk from `width:100%` to Portfolio's
  `width:100px` the moment Portfolio's `<style>` block (sorted after Net Worth's) was concatenated
  in — a real, reproducible regression on a module this batch never touched, not a hypothetical
  one. Fixed by scoping Portfolio's own rule: `#content_pf table.day-table input[type="number"],
  #content_pf table.day-table input[type="date"]{...}` (both desktop and mobile variants).

`@media(max-width:760px)` (3 more, same resolution pattern):
- `.stat-tile .stat-value` — shell 21px vs. Portfolio 22px.
- `details.collapsible summary` — shell 14.5px vs. Portfolio 15px.
- `main.content` padding — shell/ITRGenie both 18px (ITRGenie's is safe unscoped, see below) vs.
  Portfolio's own 16px.

**A second collision class the selector-diff script can't see by construction, found by reasoning
about it separately (not discovered by the script, which only compares identical selector
*strings*)**: beyond "same selector text, different value" (what the script finds) and "shared
tag/class redefining a structural selector other modules also use" (the next section), there's a
third shape — two DIFFERENT selector strings that happen to match the SAME real element because
of overlapping attribute-value lists (e.g. `input[type="text"], input[type="number"]` vs.
`input[type="number"], input[type="date"]` — different lists, but both match
`input[type="number"]`). A property-level diff keyed on exact selector text structurally cannot
find this class of collision; it has to be reasoned about by checking every `input[type=...]`-
style selector across all 3 sources for overlapping type values, which is what surfaced the one
real instance above. Flagged explicitly for whichever future batch adds an 8th module with its own
attribute-selector rules — the scripted diff is necessary but not sufficient for this specific
shape, and this is the first batch where it actually mattered (no prior module used
attribute selectors on `input[type=...]` the way Portfolio and Net Worth both independently do).

**A fourth, much larger-blast-radius collision class, also outside the selector-diff script's
reach, found by recognizing Portfolio's own responsive table treatment redefines SHARED
structural tags, not just a class**: Portfolio's own "tables become stacked label/value cards on
phone" mobile treatment redeclares `table.day-table`/`thead`/`tr`/`td` wholesale —
`table.day-table thead{display:none}`, `table.day-table td{display:flex; ...}`, etc. These are the
exact same bare tag+class selectors every other module's own `table.day-table` elements use
(Loans' payment history, Goals' investment rows, Net Worth's asset/liability rows, snapshot
history). Left unscoped, Portfolio's own mobile responsive treatment — designed only for its own
holdings table — would have silently hidden the header row and converted every OTHER module's
table into Portfolio's own stacked-card layout on mobile too, a severe, page-wide mobile
regression this session's own mobile sweep (see Verification) would have caught, but far better to
find by reasoning about the risk directly than by relying on the sweep to happen to notice it.
Every one of Portfolio's own `table.day-table*` mobile rules (11 selectors, see the CSS source for
the full list) is scoped under `#content_pf` for exactly this reason — not because each one
individually collided with another module's DIFFERENT value (most don't — no other module has a
mobile "stacked card" table treatment at all to collide with), but because leaving ANY of them
bare would let Portfolio's OWN treatment bleed into every other module's tables.

### CSS confirmed safe to leave unscoped (reasoned about explicitly, not assumed)
- **ITRGenie's own `nav.rail`/`.body-flex`/`main.content`/`.checklist-item`/`.divider`/
  `.basis code`/`.result-box .basis`** — all either a tag+class combination unique to ITRGenie's
  own internal layout (no other of the 7 modules' containers is a `<main>` or has a `.rail`/
  `.body-flex` class — every other module's shell container is a plain `<div id="content_X">`,
  confirmed by the same scripted diff plus a direct grep across all 7 modules' rendered markup)
  or a class name unique to ITRGenie's own markup (`.checklist-item`, `.divider`, etc. — not
  produced by any other module's `render()` output, confirmed by grep). Left unscoped and
  concatenated as-is.
- **Portfolio's own `.table-scroll`/`.sortable-th`/`.cell-muted`/`.cell-strong`/`.gap-card*`/
  `.acct-chip*`/`.btn.tiny`/`.match-tag*`/`.import-group*`/`.pw-row`/`.live-status`/`.tab-bar*`/
  `.tab-btn*`/`details.collapsible summary .summary-hint`** — same reasoning, all unique to
  Portfolio's own markup, confirmed by grep against the other 6 modules' render() output.
- **Singleton-header selectors** (`.brand`/`.brand h1`/`.brand .seal`/`.brand .sub`/
  `header.topbar`/`.topbar-actions`) — Portfolio's and ITRGenie's own versions of these carry
  trivial cosmetic differences (a sub-pixel `letter-spacing`, a missing `flex-wrap`) from the
  shared values, but since each module's own `<header>` markup is discarded entirely during the
  merge (only the shell's ONE header survives in the live DOM), these rules are effectively dead
  CSS that happens to also match the shell's single shared header — left as a harmless
  last-rule-wins cascade rather than scoped, since there's no "correct per-module value" to
  preserve for an element that only ever exists once regardless of which tab is active (same
  precedent as every prior batch's handling of this exact category).

### Class-based `document.querySelectorAll`/`querySelector` — explicitly re-checked, confirmed still safe
Grepped both new modules' original source for `document.querySelectorAll('.`/`document.querySelector('.` —
Portfolio: exactly 2 (`.tab-pane`, `.tab-btn`, both in `applyTabVisibility()`), already flagged by
`SINGLE_FILE_ARCHITECTURE.md` as the thing to re-check here, not assumed safe by extension.
ITRGenie: **zero** — confirmed by grepping the entire original file, not just skimmed. Then
grepped the final merged file (all 7 modules' `render()` output) for any OTHER module creating an
element with class `tab-pane` or `tab-btn` — zero hits across Insurance/Loans/Goals/Net
Worth/Synthesis/ITRGenie. Confirmed safe, not assumed safe by extension from the earlier 5-module
audit (ITRGenie is a genuinely new 6th/7th data point this check had never actually seen before).

### Verification (real headless Chromium via Playwright, disposable scripts, not kept in the repo)
- **Fresh load, no seeded data**: 0 console/page errors. All 7 nav items switch content correctly
  (exactly one `content_<mod>` visible at a time, matching `.nav-item.active`, the other 6
  genuinely `display:none` — checked programmatically, not just the active one). Theme toggle
  flips `body.dataset.theme`, 0 new errors after interacting. DOM id audit (all 7 clicked once, so
  all mounted): **144 total ids, 144 unique, 0 duplicates**.
- **Seeded data, all 7 keys simultaneously, genuinely distinct fixture strings per module**
  (`ZELNORA_LIFE_INSURER`/`QUARRYBANK_LENDER`/`VELVETHORN_GOAL`/`BRINDLEMOOR_ASSET`/
  `QUIXOTRONIC`/`ZANTRIPEL_EMPLOYER` — six markers, one per module with a plausible single
  "name" field; Synthesis has none of its own, by design, since its own owned fields are plain
  numbers, not names) **+ reload**: 0 console/page errors across the full 7-tab nav sweep.
  **Bleed check across the full set of cross-module pairs**: every non-Synthesis module's own
  rendered HTML contains ONLY its own marker, never another's (checked systematically, not spot-
  checked) — 0 bleed found. Synthesis is explicitly excluded from the "shouldn't show other
  markers" side of this check since it's a documented read-only aggregator that's SUPPOSED to
  surface Loans'/Goals'/Net Worth's/Portfolio's own data in its own cards — confirmed this is
  still true and still only a READ by also checking every seeded storage key stays byte-identical
  after clicking through all 7 tabs (the one expected exception, `synthesis_data_v1`'s own
  documented one-time prefill-from-Goals behavior, explicitly carved out and separately verified
  as a write to its OWN key, not a write to anyone else's). DOM id audit (seeded, all 7 modules
  mounted + interacted): **165 total ids, 165 unique, 0 duplicates**.
- **Synthesis now reads REAL seeded Portfolio data — previously untestable, confirmed working for
  the first time this batch unlocks**: with `portfolio_data_v1` seeded with one real holding,
  Synthesis's own Portfolio performance card shows a real computed current value/cost basis
  (confirmed via its "From Portfolio Tracker" card label and the absence of its own "No holdings
  tracked yet" empty-state text) rather than the honest empty state it showed in every prior batch
  (Portfolio wasn't in the shell to seed).
- **Export/Import dispatch, both new modules**: Portfolio's export downloads
  `portfolio-<date>.json` containing a `holdings` key; confirmed the raw downloaded file's text
  never contains the seeded `portfolio_livekey_v1` secret string anywhere, and the key has no
  top-level `livekey`/`apiKey`/`twelveDataKey` field — `portfolio_livekey_v1` itself stays
  untouched in `localStorage` after export (not deleted, not touched). ITRGenie's export downloads
  `itrgenie-profile-<fy>.json` containing the seeded `salaryIncome` marker. Import dispatch
  re-verified with a real downloaded-then-reimported file (exported Insurance, cleared all
  storage, reloaded, imported while Insurance active): `insurance_data_v1` restored with its
  marker, `loans_data_v1` stayed `null` — import never touches the inactive module's key, same
  guarantee re-confirmed as every prior batch.
- **Portfolio's CAS PDF import and Excel import exercised end-to-end inside the merged shell, not
  just confirmed unchanged by reading the code**: generated a real `.xlsx` file (via the vendored
  SheetJS lib itself, run in an actual browser context, not node — the minified UMD bundle
  misbehaves under plain `node -e` in ways not worth chasing down for a test fixture) with a
  realistic broker-export-style header row (`Instrument`/`Qty`/`Avg. cost`/`Buy Date`); uploaded it
  via the real "Bulk add / advanced" panel's file input — the fuzzy column-detection preview
  correctly matched all 4 fields and showed the test row, confirmed the holding actually landed in
  `portfolio_data_v1.holdings` after clicking Import. Generated a real PDF with a genuine text
  layer (via Playwright's own `page.pdf()` print-to-PDF — a real text layer, not an image, so
  PDF.js can actually extract it) containing a realistic CDSL-style holdings table with a valid
  ISIN; uploaded it via the real "Import from CAS" panel — confirmed **`pdfjsLib` was genuinely
  `undefined` before opening the panel and became defined only after** (and that an actual network
  request for `./lib/pdf.min.js` fired at that moment, followed by one for
  `./lib/pdf.worker.min.js` once `getDocument()` actually ran) — the lazy-load mechanism
  demonstrably fires when triggered from inside the merged shell, not just unchanged logic read
  from the source. The CAS parser itself then correctly extracted the test security name, ISIN,
  quantity, and computed per-share price from the synthetic statement, landing in the real
  account-assignment preview UI.
- **2 of ITRGenie's 27 internal sub-modules exercised end-to-end, confirming its own internal
  rail-nav/rendering system works correctly nested inside the outer shell**: clicked ITRGenie's
  own "Residency status" rail item (nested inside `#itr_rail`, NOT the shell's own top-level nav),
  filled its numeric day-count input, confirmed a real verdict/result renders. Clicked "Capital
  gains — Equity", pasted a realistic `Stock, Qty, BuyDate, BuyPrice, SellDate, SellPrice` row via
  its own paste box, clicked its own "Parse" button, confirmed the pasted stock symbol and a real
  LTCG/STCG classification render in `#itr_content`. Also confirmed the seeded `salaryIncome`
  marker surfaces correctly inside ITRGenie's own "Salary (Schedule S)" rail item (its default
  `__dashboard__` view correctly does NOT show it — a status/checklist overview, not a field dump
  — so this had to be checked inside the actual Salary module, not the dashboard).
- **Full regression of previously-working features from batches 1-2, re-run after this batch's
  changes (not assumed still correct)**: Insurance's guided "+ Add a policy" + insurer field still
  persists; Loans' bank-statement paste-scan still detects `{date, type, amount}` correctly
  (re-confirmed the 2026-08-11 date-digit-exclusion fix specifically, pasting a line with a 2025
  date component); Goals' guided "+ Add a goal" + name field still persists; Net Worth's guided
  one-item add form (not bulk paste) still writes a correctly-shaped row; Synthesis's own FI-card
  income edit still persists to its own key while leaving Insurance/Loans/Goals/Net Worth's keys
  byte-identical; theme choice still persists across a full page reload. 0 console/page errors
  throughout.
- **Mobile (375×812) and both themes, all 7 modules**: full DOM text-node sweep (skipping
  hidden/display:none ancestors), minimum font size found **13px** in all 14 combinations (7
  modules × 2 themes) — **0 text under the 13px floor**. **Horizontal overflow found and fixed**
  (see "A real mobile-layout bug this batch's own fix introduced, found and fixed before shipping"
  below) — 0 overflow after the fix, re-confirmed across all 14 combinations.
- **DOM id audit, all 7 modules' realistic seeded data loaded simultaneously + every module's
  nav item clicked at least once (so every id, including dynamically-generated per-row ids, is
  actually in the live DOM)**: 165 total ids, **165 unique, 0 duplicates**.

### A real mobile-layout bug this batch's own fix introduced, found and fixed before shipping
The mobile sweep above initially found genuine horizontal overflow on ITRGenie specifically (every
other module and theme combination was clean). Root cause: `#content_itr`'s own new wrapper rule
was declared `display:flex` with the CSS default `flex-direction:row`, and ITRGenie's own
`.body-flex` (its only child) has `flex:1` — in a row-direction parent, that sizing is governed by
flex-grow/flex-basis math, whose default `min-width:auto` clamps a flex item to at least its
content's min-content width before any shrinking happens. `.body-flex`'s own min-content width (a
column flex container, so its min-content width is the MAX of its children's) was being pulled up
by `nav.rail`'s ~29 nav items (`white-space:nowrap`) to roughly 5000px, even though `nav.rail`
itself has `overflow-x:auto` — that only establishes an automatic-minimum-size-of-0 for an element
when IT is the flex/grid item being sized along that axis, which `nav.rail` isn't here (it's sized
along `.body-flex`'s CROSS axis, a different calculation). On ITRGenie's own standalone page this
exact same `.body-flex` is instead a DIRECT child of `.app` (also column-direction), so its width
was governed by the simpler `align-items:stretch` cross-axis algorithm instead — which has no
analogous content-based minimum-width floor, so the bug never existed there. This is a genuinely
new bug this batch's own `#content_itr` wrapper introduced (not a pre-existing ITRGenie bug ported
in), caught by the required real mobile sweep rather than shipped unnoticed. Fixed by making
`#content_itr` itself `flex-direction:column` (matching `.app`'s own direction) rather than the
default row — this reproduces the exact same parent/child flex relationship `.body-flex` had on
the standalone page instead of inventing a new one, and the sweep re-confirmed 0 overflow
afterward. Re-confirmed desktop layout (1280px) is still pixel-correct after this fix — rail
230px + main.content 900px side by side, `.body-flex` filling the full available width — via both
`getBoundingClientRect()` measurements and a visual screenshot.

### What surprised me / didn't match the proven mechanism now that it's handling all 7 modules
1. **The load-time measurement didn't support the assumption the architecture doc's own wording
   implied.** `SINGLE_FILE_ARCHITECTURE.md` frames the eager-vs-lazy question mostly around
   "page-weight/first-paint cost" — the real measured numbers (Portfolio ~5.6ms, ITRGenie ~1.5ms,
   full-page-load delta ~1-3ms, within noise) say that specific framing doesn't hold for these two
   modules in a modern browser. The decision to use lazy-mount anyway is real and still correctly
   made, but for a different, narrower reason (the persistent `window.resize` listener,
   specifically) than the load-time framing suggested — worth stating plainly rather than
   reporting a bigger performance win than the data shows.
2. **A collision class beyond even the three named in `SINGLE_FILE_ARCHITECTURE.md`'s own
   checklist** (tag+class-selector mismatch; class-based document queries; same-selector-different
   -value) **showed up this batch**: two textually-different selectors that match the same real
   element via overlapping attribute-value lists (`input[type="text"],[number]` vs.
   `input[type="number"],[date]`), invisible to a selector-string diff by construction. Flagged
   explicitly in the CSS section above for whichever future batch (an 8th module) needs to re-run
   this kind of check — the scripted diff this batch's own task required is necessary but not
   provably sufficient for every collision shape, and this is the proof.
3. **ITRGenie's own internal rail-nav/registry system (27 sub-modules) turned out to be the EASY
   half of this batch, not the hard half** — its CSS is almost entirely self-contained (unique tag
   +class combos, unique component class names), it has zero class-based document queries, zero
   `window` listeners, and its own `registerModule()` was already provably non-colliding by
   construction (different identifier entirely). Portfolio — smaller by line count, "just" a
   4-tab dashboard — turned out to carry most of this batch's real collision risk: its own
   responsive mobile table treatment redefining shared structural tags, its own `.tag`/`.notice`/
   `.result-box`/`.stat-tile` micro-variations, and the one input[type] cross-selector collision.
   Line count was a poor predictor of migration risk for this specific pair — worth noting since
   `SINGLE_FILE_ARCHITECTURE.md`'s own migration-order rationale ("largest, most complex — last")
   was keyed mostly on file size.
4. **ITRGenie needed a genuinely new, two-level container shape** (`#content_itr` wrapping its own
   `.body-flex > nav.rail + main.content`) that no prior module needed — every previous migration
   (including Synthesis, the most structurally different module before this batch) fit cleanly
   into "one shell div = one module's whole UI." This is the first module whose own internal
   layout has a second, independent navigation structure nested inside the outer one, and the fix
   (a thin flex-passthrough wrapper, not a flattened/rewritten internal layout) is a pattern worth
   keeping in mind if a future module ever has a similarly bifurcated internal layout.
5. **The CSS-diff tooling itself had a real, silent bug on its first run** (see "CSS collisions"
   above) — extracting a `<style>` block by pattern-matching on the literal text `<style>` instead
   of known line numbers is fragile the moment any comment inside that block happens to mention
   the tag by name in prose, which this repo's own extensively-commented CSS does constantly.
   Re-running the corrected script and cross-checking its output against an independent manual
   read (rather than trusting either alone) is what caught this — the same "don't trust one
   method's own absence of findings" discipline the task's own review-history already established
   for the bleed-testing methodology in batch 2.

Files touched this update: `/home/user/Financial-OS/financial-assistant/index.html` (edited —
Portfolio Tracker and ITRGenie added to the existing shell; this is the only code file touched),
`/home/user/Financial-OS/financial-assistant/lib/pdf.min.js` (new, copied from `portfolio/lib/`,
confirmed byte-identical to `itrgenie/lib/pdf.min.js` before copying either),
`/home/user/Financial-OS/financial-assistant/lib/pdf.worker.min.js` (new, same provenance/
verification), this file. No existing module file (`portfolio/index.html`, `itrgenie/index.html`,
or any other) was modified. `INDEX.md`/`MASTER_ROADMAP.md` deliberately NOT touched this session,
per explicit scope — still pending independent review before this shell is wired in as a real,
shipped replacement for the 7 separate module pages.

## Known gap (updated)
All 7 modules now exist in the shell; the mechanism has been proven at 2, 5, and now 7 modules.
Remaining before this can replace the 7-separate-pages architecture: independent review of this
batch specifically (per `SINGLE_FILE_ARCHITECTURE.md`'s "each migration batch gets independently
reviewed before the next batch starts" — there is no next migration batch, this was the last one,
but the review itself hasn't happened yet), then a deliberate decision (not yet made by any
session) about whether/when to wire this file into `INDEX.md`/`MASTER_ROADMAP.md` as the real,
shipped replacement for the current 7-separate-files-plus-root-index architecture, and what
happens to the 7 standalone module files at that point (this session left all 7 completely
untouched, per every batch's scope limit so far — a future session will need to explicitly decide
whether they become redirects, are deleted, or are kept as a fallback).

## Design invariants (unchanged, reconfirmed)
Same as every prior batch (see `financial-os-conventions`): zero external dependencies, fully
offline, nothing leaves the browser (including the lazy-loaded SheetJS/PDF.js, which are
self-hosted and only self-triggered, never fetched from a CDN), shared `itrgenie_theme` key, own
data key never touched by another module. `window.FA` remains intentionally thin (registration +
visibility/mount + active-module lookup) — modules still never call each other's functions or read
each other's `data`/`profile` variable directly; the one new shared-shape addition this batch
(`mount`) is still just a registered callback the shell invokes once, not a new way for modules to
reach into each other.

## Final review (2026-12-06, `financial-os-reviewer`) — confirmed safe to commit
Independently re-verified every load-bearing claim above with fresh fixture data and live
re-testing (lazy mount, CSS scoping including the attribute-selector edge case, the ITRGenie
flex-direction fix, no-bleed across all 30 non-owner module pairs, `portfolio_livekey_v1`
export-exclusion checked against the raw downloaded file text, Synthesis reading real Portfolio
data with hand-verified arithmetic). Direct verdict: **yes, safe to commit** as a reviewed,
pending-launch artifact — zero safety bugs, zero security leaks beyond the already-disclosed
live-price exception, zero regressions to batches 1-2.

**Found and fixed before commit**: Synthesis's empty-state "Add in X" links (Net Worth ×2, Goals,
Portfolio, Loans, Insurance, plus one inline "add one there" link) still pointed to the old
standalone pages (`href="../networth/"` etc.) instead of switching tabs inside the shell — a real,
reachable gap directly undercutting the single-file premise (confirmed live: clicking one
navigated the browser clean out of `financial-assistant/index.html`). Fixed by replacing each with
`href="javascript:void(0)" onclick="FA.showModule('<mod>')"`. Re-verified live: clicking Synthesis's
"Add in Net Worth Dashboard" link now switches to the Net Worth tab in-place, URL unchanged, 0
console errors.

**Doc correction, not a code change**: the lazy-mount decision's stated justification
(`SINGLE_FILE_ARCHITECTURE.md`) was corrected — Portfolio's `window.resize` listener doesn't get
removed "entirely for a user who never opens the tab" in the strong sense originally written, since
`renderTabBar()` re-adds one on every `render()` (which reruns on every data edit, ~15+ call sites,
pre-existing in the standalone module, not introduced by this merge). Lazy-mount is still correct —
it avoids the listener entirely for the common case of a user who never opens that tab at all — the
doc now states the real reasoning instead of an overstated one.

**Left genuinely open, not resolved by this review** (same two items the review itself flagged as
non-blocking): XLSX's 437KB unconditional load in `<head>` (pre-existing from batch 1, not fixed
this round — a good next speed win, not a safety issue); and the standing "Known gap" from batch 3
below this entry — whether/when this file becomes the real shipped replacement for the 7 standalone
pages, and what happens to those 7 files at that point. Still not decided by any session.

## Added (2026-12-06) — 8th module: Income & Expense (new, built directly in the shell)

Built the new **Income & Expense** module directly inside this shell, per
`SINGLE_FILE_ARCHITECTURE.md`'s migration order item 4 ("built directly inside the shell, not
migrated" — there is no standalone `income-expense/index.html` twin and none is planned). Fills
an explicitly identified gap: ITRGenie covers income for tax filing and Net Worth covers
assets/liabilities as point-in-time snapshots — nothing previously tracked ordinary monthly cash
flow ("what came in, what went out, where, this month"). Own storage key
(`income_expense_data_v1`), own container (`#content_ie`), registered via
`FA.registerModule({id:'ie', ...})` exactly like every other module, lazy-mounted (its `mount`
callback runs `render()` on first click, matching the Portfolio/ITRGenie precedent — a fresh
module has no eager-render history of its own to preserve, so there was no reason to default back
to the earlier, now-corrected eager pattern).

### What this module does
1. **Recurring income sources** — guided card list (label + monthly ₹ amount), "+ Add an income
   source" button plus one-tap starter chips (Salary, Freelance/business income, Rental income,
   Interest/dividends, Other income) — same card-based, inline-edit, no-modal convention as
   Insurance's "+ Add a policy"/Goals' "+ Add a goal".
2. **Recurring expense categories** — same pattern, starter chips (Housing, Groceries, Transport,
   Utilities, Entertainment, Health, Insurance premiums, Savings/investments). These categories are
   also what the bank-statement auto-detect (below) matches pasted expense lines against.
3. **Bank-statement paste auto-detect** — the main automation win. Paste-and-parse plus file
   upload (CSV/TXT/Excel via the vendored SheetJS already in this shell's `<head>`), classifying
   each line as income or expense and, for expenses, suggesting a category. Deliberately **adapted
   from Debt & Loan Tracker's own validated classifier** (`classifyLoanTxn`/`stripLikelyBalance`,
   including its documented date-digit-exclusion and balance-column fixes) rather than invented
   fresh — see "Classifier design" below for exactly what was reused vs. extended.
4. **Monthly summary** — Total income, Total expenses, Net surplus/deficit, Savings rate (%),
   rendered as a numbers-first `stat-grid` immediately after the header (per this app's usability
   convention — no explanatory paragraph above the numbers). Recurring income/expenses count every
   month unconditionally; pasted-and-confirmed transactions count toward the summary only for the
   calendar month their own date falls in — stated explicitly in the card's own helptext, not
   silently assumed (transactions from other months still live in the Transaction log below, just
   excluded from this headline figure).
5. **Honest rule-based signals** — same philosophy and the same literal framing banner as
   Portfolio Signals ("Rule-based flags only — not financial/investment advice... a flag never
   fires when the numbers it needs are missing — it's honestly skipped, never guessed or
   defaulted"). Three flags, all plain arithmetic on this module's own data: no income/expenses
   recorded yet; spending exceeded income this month; uncategorized spending ≥15% of this month's
   total expenses.
6. **Transaction log** — a collapsible listing every confirmed transaction (sorted newest first),
   with an editable category dropdown (to fix an Uncategorized row after the fact) and per-row
   delete.

### Classifier design — adapted from Loans, not invented fresh
`classifyIncomeExpense(desc)` reuses the same two signal classes Loans' own `classifyLoanTxn`
already validates: explicit keyword text (SALARY/STIPEND/PAYROLL/CREDIT INTEREST/DIVIDEND/REFUND →
income; EMI/ECS/NACH/ATM WDL/UPI/POS → expense) and an explicit, standalone CR/DR marker token —
trusted only when it appears alone (CR without DR anywhere else on the line, or vice versa); a
line carrying both markers falls through to the keyword check instead of being resolved, the same
"don't trust a marker signal that isn't actually unambiguous" discipline Loans' own
`stripLikelyBalance` fix history already established. No signal at all → `null` → honest skip with
a stated reason, never a guess.

`stripLikelyBalance` (the running-balance-column exclusion) and the date-digit-exclusion are
copied **verbatim** from Loans (same "Bal/Balance" label check, same "`<amount> DR/CR <balance>`"
marker-between-two-numbers check, same requirement that a candidate look amount-shaped — `.XX` —
before it's trusted as sitting next to a marker). Dates reuse Loans' own 3-format `dateRe`
(DD/MM/YYYY-any-separator, YYYY-MM-DD, "01-Jan-2026"/"01 January 2026"), parsed further here (Loans
never needed to) into actual day/month/year — assuming DD/MM/YYYY for the ambiguous all-numeric
case, per Loans' own stated format list, not a new convention.

**One real gap found and fixed during this session's own verification, not shipped as discovered**:
a bank-statement line with a reference/cheque/account number sitting next to the real amount but
**no balance-shaped marker at all** (e.g. `UPI/SWIGGY/4356789/ORDER 450.00 DR`) was being wrongly
skipped as "balance-ambiguous", because `stripLikelyBalance`'s own `ambiguous:true` (meaning
neither of ITS two signals resolved the line) was being treated as an immediate skip, when it only
means "no balance column was confidently identified" — it says nothing about whether the remaining
candidates are actually undecidable. Fixed by falling back, in that case, to a distinguishing
signal **already proven and used elsewhere in this same codebase** (Loans' own 2026-08-13 fix: a
real transaction/balance figure is reliably paise-formatted `.XX`, a reference/cheque number never
is) rather than a new heuristic — exactly one decimal-formatted candidate among several is
preferred; zero or 2+ decimal candidates stays a genuine, honestly-reported skip. Fuzz-verified
against 7 realistic lines (see Verification below) including the exact case that exposed the bug.

**Category guessing** (`guessCategory`) matches ONLY against categories the user has already
defined — first a direct word-match of the description against an existing category's own label,
then a small built-in merchant-name hint table (SWIGGY/ZOMATO/EATSURE/DOMINOS → "Food",
UBER/OLA/RAPIDO/IRCTC/fuel → "Transport", AMAZON/FLIPKART/MYNTRA → "Shopping",
NETFLIX/HOTSTAR/SPOTIFY/BOOKMYSHOW → "Entertainment", utility/telecom keywords → "Utilities",
RENT → "Housing", BIGBASKET/DMART/BLINKIT/ZEPTO/GROFERS/grocer → "Groceries",
HOSPITAL/PHARMACY/CLINIC/APOLLO/MEDPLUS → "Health") that only resolves to a suggestion if the user
happens to already have a category with that exact name. Never invents a new category. If neither
matches, the row lands in the explicit "Uncategorized" option — never a silently-guessed label —
and every suggestion (matched or not) is shown as an **editable `<select>` on the staging table**
the user reviews before anything is committed, never auto-filed.

### Mechanical checks required before writing any CSS (per `SINGLE_FILE_ARCHITECTURE.md`'s
hardened checklist)
Ran the same scripted property-level CSS selector diff this project's process requires, not a
manual read. Because every new selector this module needed is scoped under the brand-new
`#content_ie` id (which, by construction, cannot already exist in the other 7 modules' `<style>`
blocks — confirmed via the same script plus a direct grep for `content_ie`/the only genuinely
unscoped addition, `.ie-chip`, zero matches found anywhere in the file pre-existing), the diff
script's job here was to prove a negative rather than find real collisions — it did: **0 selectors
shared with the other 7 modules' CSS, 0 property-level collisions.** New rules added:
`#content_ie{...}` (same 900px/26px-32px sizing shape as Insurance/Loans/Goals/Net Worth, the
plain-single-column modules this one most resembles — no standalone page's own sizing to match
against, since this module was never a standalone file) and `#content_ie table.day-table
select{...}` (this module's staging/transaction-log tables render a `<select>` inside
`table.day-table` cells for Type/Category — no other module does this, so the existing
`table.day-table input[...]` styling rules don't cover it; this is a new, `#content_ie`-scoped
selector that cannot collide with anything by construction). Also grepped the new module's own
source for `document.querySelector`/`querySelectorAll` by class — **zero hits**; every query is
scoped to a local container element (`card.querySelectorAll(...)`, `wrap.querySelectorAll(...)`,
`body.querySelectorAll(...)`), never `document`-level, so this module introduces no new instance of
the class-based-query collision risk the architecture doc flags.

### A real JS bug found and fixed during this session's own verification (not shipped)
The staging table's Type/Category `<select>` elements used the attribute `data-stage-f` (to avoid
colliding with the unrelated `data-f` attribute the guided income/expense forms already use on the
same page), but the `onchange` handler wiring them up read `e.target.dataset.f` instead of
`e.target.dataset.stageF` — a plain attribute-name mismatch. Effect: editing Type/Category on a
staged (not-yet-committed) row silently did nothing — the `<select>` visually changed (browser-
native behavior) but the underlying `pasteStaging` row never updated, so confirming would have
committed the ORIGINAL detected type/category regardless of what the user picked. Found by the
required interactive verification (not assumed correct from a code read) when switching a staged
row's Type from Income to Expense didn't reveal the Category dropdown as expected. Fixed
(`e.target.dataset.stageF`), re-verified live: switching Type now correctly reveals/hides the
Category cell, and the edited value is what gets committed.

### Verification (real headless Chromium via Playwright, disposable scripts, not kept in the repo)
- **Fresh load**: 0 console/page errors. Nav item appears correctly (`Income & Expense`, 8th
  item). Full regression click-through of all 8 modules (ins→ln→gl→nw→syn→pf→itr→ie): 0 errors,
  each module's own container shows/hides correctly.
- **Guided forms + persistence**: added an income source via "+ Add an income source" then the
  real label/amount `<input>`s (not bulk paste); added two expense categories via the one-tap
  starter chips, then filled their amounts via the real inputs. Confirmed `income_expense_data_v1`
  persisted the correct shape (`{incomeSources, expenseCategories, transactions}`) and **survived a
  real page reload** — summary stat-grid showed identical numbers before and after reload (Total
  income ₹80,000, Total expenses ₹11,000, Net surplus ₹69,000, Savings rate 86.3% — hand-traced:
  69,000/80,000 = 0.8625 → 86.25% → `toFixed(1)` → "86.3", matches exactly).
- **Bank-statement paste — hand-traced against a realistic messy 7-line statement** (salary credit,
  UPI debits with merchant names matching user-defined categories, a DR/CR-marker ambiguous line, a
  comma-grouped amount, a reference-number line, and a balance-column line):
  1. `01/04/2026 NEFT CR SALARY XYZ CORP 85,000.00 CR` → income, ₹85,000 (SALARY keyword + lone CR
     marker agree) ✓.
  2. `03/04/2026 UPI/SWIGGY/4356789/ORDER 450.00 DR` → expense, ₹450, category **Food** (SWIGGY
     hint, "Food" category exists) ✓ — this is the exact line that exposed the reference-number bug
     above; confirmed correctly classified after the fix.
  3. `05/04/2026 UPI-OLA CABS-312423 220.00 DR` → expense, ₹220, category **Transport** ✓.
  4. `12/04/2026 FUNDS TRANSFER UTR0099887766 DR CR 2,500.00` → **honestly skipped**, reason "Could
     not tell whether this is income or expense — no recognized keyword and no unambiguous CR/DR
     marker" (both markers present, no keyword) ✓ — the required DR/CR-marker-ambiguous case.
  5. `15/04/2026 UPI/BIGBASKET/998877/ORDER 1,245.00 DR` → expense, **₹1,245** (comma-grouped amount
     parsed correctly, not split into 1/245), category **Groceries** ✓.
  6. `18/04/2026 UPI/AMAZON REF 1122334455 2,999.00 DR` → expense, ₹2,999, category **""
     (Uncategorized)** — Amazon hint resolves to "Shopping", but no "Shopping" category was defined,
     so correctly left Uncategorized rather than guessed ✓.
  7. `20/04/2026 SALARY CREDIT NEFT XYZ CORP 85,000.00 CR 1,25,000.00` → income, **₹85,000** (the
     ₹1,25,000 balance correctly identified and stripped via the `<amount> CR <balance>` marker
     signal, not picked as the transaction amount) ✓.
  All 6 non-skipped rows landed in the editable staging table (type/category changeable via real
  `<select>`s) before confirm; clicking "Add 6 transactions to log" committed exactly those 6 to
  `income_expense_data_v1.transactions` with byte-identical amounts/categories to the hand-trace
  above, and the 1 skipped line was never committed.
- **Staging interactions**: switching a staged row's Type (Income↔Expense) correctly
  shows/hides its Category `<select>` live (after the `dataset.stageF` fix above); removing one
  staged row via its own ✕ leaves the rest; "Discard all" clears staging with zero rows committed
  (re-confirmed `transactions` stayed empty) — re-verified this is the SAME commit path real users
  go through, not a shortcut.
- **Monthly summary + signals — hand-traced against a second, independent fixture**: 1 recurring
  expense category (Rent, blank amount) + 1 recurring category (Food, blank amount); transactions:
  a December (current month) ₹10,000 income, a December ₹5,000 Food-categorized expense, a December
  ₹40,000 Uncategorized expense, and a stray April (`t4`, ₹999,999 income) transaction. Computed by
  hand: totalIncome = 0+10,000 = ₹10,000; totalExpense = 0+5,000+40,000 = ₹45,000 (the April ₹999,999
  correctly EXCLUDED — confirmed the "this month" date filter actually works, not just stated);
  net = -₹35,000 (deficit); savingsRate = -35,000/10,000×100 = **-350.0%** — app showed exactly
  this. Signals: "Spending exceeded income this month: ₹45,000 spent vs. ₹10,000 earned — a
  ₹35,000 shortfall" ✓ (45,000>10,000); "Uncategorized spending is 89% of this month's total
  (₹40,000)" ✓ (40,000/45,000×100 = 88.89% → rounds to 89%, ≥15% threshold). Both flags' arithmetic
  matched the hand calculation exactly; no flag fired that shouldn't have (no "no income" flag,
  since totalIncome>0).
- **Transaction log**: opened the collapsible, reassigned an Uncategorized transaction's category
  via its own `<select>` (persisted to `income_expense_data_v1` immediately), then deleted it via
  its own ✕ (removed from storage, confirmed).
- **Export/Import dispatch**: with Income & Expense active, clicking the shell's shared `#exportBtn`
  downloaded `income-expense-<date>.json` containing both `incomeSources` and `expenseCategories`
  keys (and, implicitly, `transactions`) — confirmed the shell's active-module dispatch reaches this
  module correctly, same mechanism every other module already uses.
- **No-bleed, full 8-module seed**: seeded all 8 modules' storage keys simultaneously with
  genuinely distinct fixture markers (reusing this file's own established method —
  `ZELNORA_LIFE_INSURER`/`QUARRYBANK_LENDER`/`VELVETHORN_GOAL`/`BRINDLEMOOR_ASSET`/`QUIXOTRONIC`/
  `ZANTRIPEL_EMPLOYER` for the 6 pre-existing modules with a "name" field, plus
  `NIGHTSHADE_SALARY`/`NIGHTSHADE_MERCHANT` for this module), clicked through all 8 tabs: 0
  console/page errors. Confirmed `content_ie`'s own rendered HTML contains none of the other 6
  modules' markers, and none of the other modules' rendered HTML contains either of this module's
  own markers, in both directions. (One test-fixture-only snag, not a real app bug: an initial,
  intentionally-partial `itr_advisor_profile_v1` seed tripped a pre-existing ITRGenie dashboard
  read of `p.incomeSources.equityMF` on a field my partial fixture omitted — ITRGenie's own code,
  untouched by this session; fixed by seeding ITRGenie's own full default-profile shape instead of
  a bare partial object, which is what a real saved profile always looks like.)
- **DOM id audit**, all 8 modules' realistic data loaded simultaneously, every module's nav item
  clicked at least once (including this module's own staging table + transaction log, both
  populated): **127 total ids, 127 unique, 0 duplicates.**
- **Mobile (375×812) and both themes**: full DOM text-node sweep (skipping hidden/`display:none`
  ancestors) on `#content_ie` with realistic seeded data — **minimum font size 13px** in both
  themes, **0 text under 13px**, **0 horizontal overflow** in either theme. Screenshotted the full
  page (header → summary → signals → income/expense guided lists + starter chips → paste/staging
  table → transaction log) at 1280px in both themes and at 375px in light — gold/rust/green accents,
  hairline borders, serif headings/mono body, and the seal mark all read correctly; numbers-first
  layout confirmed (the `stat-grid` summary sits immediately after the header, before any guided
  form or explanatory text, per this app's usability convention).

### Known gap / deliberately NOT built this session
- **Cross-module integration deliberately NOT wired** (per this session's explicit scope): this
  module computes clean, correct `computeMonthlyTotals()` internally (its own plain function,
  never attached to `window` or `FA`), but Goals' Emergency Fund calculator and Synthesis's
  FI/income-shock cards each keep their OWN separate manual "monthly expenses" entry field, by this
  app's established house rule against false cross-module assumptions (see
  `SINGLE_FILE_ARCHITECTURE.md`/`financial-os-conventions`). **Flagged here as a future
  integration point**: a later session could offer this module's own income/expense totals as an
  explicit, labeled, OPT-IN suggestion — the same pattern the FI card already uses for its one-time
  pull from the Emergency Fund goal — but that's a deliberate design decision for that session to
  make, not assumed or silently wired here.
- **"This month" scoping is by the browser's local calendar date, not a user-selectable period.**
  A user who pastes last month's full statement will see those transactions correctly excluded
  from the headline summary (by design, stated in the UI) but they remain visible/editable in the
  Transaction log. No month-picker/historical-summary view was built — flagged as a reasonable next
  increment, not built here to keep this batch's scope to what was asked.
- **Numeric-only dates assume DD/MM/YYYY**, matching Loans' own stated format list, not a new
  convention — a pasted statement using MM/DD/YYYY (US-style) would misread day/month for the
  "this month" filter. Not currently detected or warned about; same limitation class Loans already
  carries forward unaddressed, not newly introduced here.
- No standalone `income-expense/index.html` was created or is planned — this module exists only
  inside `financial-assistant/index.html`, per this session's explicit instruction.

### Design invariants (same as every other module)
Own storage key (`income_expense_data_v1`) never touched by another module's code; shared
`itrgenie_theme` key for the light/dark toggle; zero external dependencies/network calls (the
paste/file-upload parsing is 100% local, reusing the vendored SheetJS already loaded in this
shell's `<head>`); lazy-mounted via the registry's existing `mount` callback, not eager; every
`document`-level query avoided in favor of container-scoped queries, so no new class-based-query
collision risk is introduced for future modules to re-check against.

Files touched this update: `/home/user/Financial-OS/financial-assistant/index.html` (edited — new
8th module added: nav item, `#content_ie` container, scoped CSS, and the module's own IIFE+
`FA.registerModule()` call; the shared header's module-list subtitle was also updated to include
"Income & Expense"), this file. No existing module file (`insurance/index.html`,
`loans/index.html`, `goals/index.html`, `networth/index.html`, `synthesis/index.html`,
`portfolio/index.html`, `itrgenie/index.html`) was touched. `INDEX.md`/`MASTER_ROADMAP.md`
deliberately NOT updated this session, per the task's explicit scope.

## Review (2026-12-07, `financial-os-reviewer`) — two real bugs found, both fixed before commit
Independent review scrutinized this module's actual new financial logic (not just merge
mechanics, which were confirmed sound) and found two real, reproducible correctness gaps neither
the builder's own "Known gap" section nor its verification caught:

**1. Categories were matched by label string, not a stable id — a real "confidently wrong number"
bug.** `guessCategory()` returned a category's `.label`, and every transaction stored that label
directly. Renaming a category (an ordinary, unguarded edit the UI invites with no warning) left
every transaction referencing the OLD label — the transaction log's `<select>` then silently fell
back to showing "Uncategorized" (the browser's default when no `<option>` matches the stored
value) while the actual stored value stayed the stale label, and because that stale value was
still truthy, `computeMonthlyTotals()`'s uncategorized-spending filter (`!t.category`) did NOT
count it as uncategorized — silently undercounting real uncategorized spending after any category
rename or deletion. Reproduced live via completely ordinary use, not contrived storage editing.

Fixed: `guessCategory()` now returns the category's stable `id`; every transaction stores
`categoryId` (not `category`); both the staging table and transaction log `<select>`s use `c.id`
as the option value and label text for display, so renaming a category's label now updates
everywhere automatically with zero desync. Deleting a category now explicitly walks
`data.transactions` and sets any matching `categoryId` to `null` (honestly Uncategorized), instead
of leaving a dangling reference. Re-verified live: renamed "Groceries" → "Food & Dining" after
categorizing a transaction — transaction log correctly shows the new name, uncategorized-spending
signal correctly stays silent; deleted the category afterward — transaction correctly flips to
Uncategorized and the signal correctly fires now that it's real.

**2. No duplicate-transaction detection on paste/commit.** Pasting the identical statement line
twice and confirming both times produced two separate transaction records with no warning,
silently doubling counted income/expense for that line — the same gap class Loans' own EMI
importer already has, but undisclosed here. Fixed: `isLikelyDuplicate()` matches on
date+amount+type+description (case-insensitive) against existing transactions before committing a
staged row; a match is skipped and disclosed in the confirmation feedback text (e.g. "1 row
matched a transaction already in your log... and was not added again"), never silently dropped or
silently double-counted. Re-verified live: re-pasting an identical line after the first commit
correctly added 0 new transactions and stated why.

**Left open, not fixed (review's own ranking: legitimate next-increment, not blocking)**: no row
cap on the transaction log (unlike Portfolio's sold-lots table, which already collapses past a
threshold in this same file) — measured linear render-time growth (~123ms at 500 rows, ~418ms at
5,000), noticeable but not broken. Worth porting Portfolio's existing collapse pattern in a future
session once real usage shows it matters.

Full 8-module regression (ins→ln→gl→nw→syn→pf→itr→ie) re-run after both fixes: 0 console errors.

Files touched: `/home/user/Financial-OS/financial-assistant/index.html`.

## Updated (2026-12-07) — Synthesis made the default landing view ("Overview"), live refresh, consolidated "Needs your attention" digest, Income & Expense card

**This is the last planned batch of the single-file merge project** per `SINGLE_FILE_ARCHITECTURE.md`'s
migration order (all 8 modules already existed in the shell as of the previous entry). The user's own
framing of what this app should be: "a financial assistant... all the person required advice and
suggestion for the financial advice what I can get. all the investment and income has to be
monitored." The shell previously landed on Insurance Tracker (a hardcoded default) and showed a flat
menu of 8 equal tabs — there was no single place leading with "here's your whole picture and what
needs your attention." This batch makes that real, reusing what already existed rather than inventing
new UI patterns, per the task's explicit instruction.

### 1. Synthesis is now the default landing view; Refresh preserves the active tab
- The shell's bottom init script's hardcoded `FA.showModule('ins')` is now:
  `FA.showModule((rememberedModule && FA.modules[rememberedModule]) ? rememberedModule : 'syn')`.
- The DOM-level default also changed: previously `#content_ins` had no inline `display:none` (so it
  was visible even before any JS ran), and `#content_syn` did. Swapped — `#content_syn` is now the
  one container with no inline `display:none`.
- **Refresh-preserves-tab fix**: `FA.showModule(id)` (the shell's own registry function) now writes
  the active module id to `sessionStorage` under a new shell-owned key, `fa_active_module_v1`, on
  *every* call — not just before a reload, so there's no risk of a code path that switches tabs
  without also remembering it. The bottom init script reads this key back (falling back to `'syn'`
  if absent, or if it names a module that doesn't exist — defensive against a stale/corrupted value)
  instead of always calling `FA.showModule('ins')`. `sessionStorage`, not `localStorage`, deliberately:
  a genuinely fresh tab/session should still land on Overview (the real default), but a Refresh
  (`location.reload()`) within the *same* tab should return to wherever the user actually was.
  Verified live (see Verification below): switch to a non-default tab, click Refresh, land back on
  the same tab, not Insurance.

### 2. Synthesis's staleness problem fixed: `onShow`, not just `mount`
Synthesis's own in-UI disclosure ("it reads localStorage once when the page loads, not
continuously") was honest and fine when Synthesis was a standalone page — loading the page WAS the
refresh. It became real, documented friction (see the previous batch's "what surprised me" #3) once
Synthesis became the default landing view people return to repeatedly after editing another tab.

- Added a new, optional `onShow` callback to the registry's `FA.registerModule()` — a sibling to the
  existing `mount` callback, not an extension of it, because the two have genuinely different
  semantics: `mount` runs **once**, the first time a module is shown (used today for Portfolio's/
  ITRGenie's lazy-DOM-build); `onShow` runs **every single time** a module becomes the active tab,
  including the first time. `FA.showModule(id)` now calls `activeMod.onShow()` (if registered)
  unconditionally on every switch, right after the existing mount-on-first-show logic. This is
  intentionally thin shell surface, same spirit as `mount` — the shell just invokes a callback the
  module itself registered; it never reaches into a module's own variables/functions, so no new
  cross-module JS coupling is introduced (modules still only ever talk to each other through
  localStorage, per `SINGLE_FILE_ARCHITECTURE.md`'s non-negotiables).
- Synthesis's own top-level `const nwData/goalsData/portfolioData/loansData/insuranceData` reads
  (plus the new `ieData`, see below) became `let`s, reassigned by a new `refreshModuleData()`
  function — re-reads all six keys fresh, recomputes `goalsMonthlyTotal`/`efGoalForFI`, and re-runs
  the three one-time-convenience prefills (annual income from Insurance; FI monthly investment from
  Goals' SIPs; FI monthly expenses from an Emergency-fund goal). Each prefill's own `data.xxx===''`
  guard keeps it idempotent on repeat calls, exactly as before — once a value has been set once (by
  prefill or by the user), later calls never overwrite it. `refreshModuleData()` is called once at
  the IIFE's top level (replacing the old one-time top-level code) and again every time via
  `FA.registerModule({..., onShow: function(){ refreshModuleData(); render(); } })`. Every function
  that reads `nwData`/`goalsData`/etc. (all the existing card renderers) already reads them as
  closure variables, so reassignment is picked up automatically with zero change needed to any of
  those functions.
- Verified live, the exact scenario the task required: edited a Goals value (added a goal named with
  a unique marker string via the real guided form), switched straight to the Synthesis/Overview tab
  **without reloading**, confirmed the marker appeared immediately. Also verified a second, adjacent
  case the fix needed to get right: a user-entered value Synthesis owns itself (the Insurance-
  adequacy card's annual-income field) survives repeated `onShow` refresh cycles untouched — typed a
  new value, switched away and back three times, confirmed it was neither reset nor overwritten by
  the prefill logic (which correctly stays silent once the field is non-empty).
- Updated the stale in-page copy that used to tell the user to hit Refresh for this: the "About this
  page" collapsible now says this view refreshes its reads of every other module automatically on
  every switch, and that Refresh now correctly returns to whichever tab was active, rather than
  leaving outdated self-description in place now that the underlying behavior changed.

### 3. Income & Expense card added to Synthesis
Same read-only-via-localStorage pattern as every existing card (Net worth, Portfolio, Goals, Loans,
Insurance) — reads `income_expense_data_v1` directly, never writes to it. `computeIncomeExpenseSummary()`
reproduces Income & Expense's own `computeMonthlyTotals()` math **copied verbatim**, not re-derived
(see the "Needs your attention" section below for why verbatim-copy is this file's established
pattern for reusing another module's logic without new cross-IIFE coupling), nested inside a small
wrapper whose only textual adaptation is `const data = ieData;` so the copied body's own `data.`
references resolve to this module's own read-only snapshot instead of colliding with Synthesis's own
unrelated top-level `data` (its own `synthesis_data_v1` storage object — a completely different
thing). Renders a numbers-first `stat-grid` (Total income / Total expenses / Net surplus-or-deficit /
Savings rate) under a new "Cash flow" section (between "Net worth & investments" and "Goals"), with
the same honest empty state (`portfolioHasData`-style guard, "No income/expense data yet... →Add in
Income & Expense") when `income_expense_data_v1` has never been written at all (distinct from
"written once, but genuinely zero rows yet," which the copied `computeMonthlyTotals()` already
handles correctly on its own).

### 4. Consolidated "Needs your attention" digest
A single new card at the very top of the page (above the existing Overview stat-grid, immediately
after the page header) that pulls together the honest, rule-based flags already computed by Portfolio
Signals (`#content_pf` — concentration, tax-timing, price-alerts, allocation-drift) and Income &
Expense's own Signals (`#content_ie` — computeSignals()), in one attributed list.

**How the reuse is actually done, and why**: `SINGLE_FILE_ARCHITECTURE.md`'s non-negotiables are
explicit that modules only ever talk through localStorage, never a new direct function call across
module IIFEs — so there is no live call from Synthesis's IIFE into Portfolio's or Income & Expense's.
Checked this file's own established precedent for "reuse another module's already-correct logic
without new coupling" first, per the task's explicit instruction, rather than inventing a new
pattern: Synthesis already does this for Loans' `amortizationSummary()` (copied verbatim into its own
IIFE, operating on `loansData` instead of Loans' own closure `data`) and for Net Worth/Portfolio's own
totals math (`computeNetWorthTotals`/`computePortfolioTotals`, same verbatim-copy-and-adapt pattern).
Followed that exact established pattern for the four Portfolio signal functions
(`computeConcentrationSignals`/`computeTaxTimingSignals`/`computePriceAlertSignals`/
`computeAllocationDriftSignals`) and Income & Expense's `computeSignals()`: every line of actual
threshold/math logic is copied byte-for-byte from its source module's own IIFE, nested inside a small
wrapper function (`computePortfolioSignalFlags()`, `computeIncomeExpenseSummary()`) whose only
textual change from the source is a local `const data = portfolioData;` (or `ieData`) alias, so the
copied body's own `data.` references resolve to Synthesis's own read-only snapshot of that module's
storage instead of colliding with Synthesis's own unrelated `data` variable. This is NOT a second,
parallel reimplementation of the signal logic — it is the source module's own already-reviewed code,
reused unchanged, the same way `amortizationSummary()` already was. Portfolio's own dependency chain
(`accountOf`/`toINR`/`computeHoldingMetrics`/`computePortfolio`/`computeConcentration`/
`holdingPeriodDays`/`LTCG_HOLDING_DAYS`/`hasNumericValue`/`getSignalSettings`/`SIGNAL_DEFAULTS`) is
copied the same way, nested inside the same wrapper so none of it leaks into Synthesis's own
top-level scope. Confirmed zero pre-existing name collisions with any of these identifiers inside
Synthesis's own IIFE before copying (grepped first, not assumed).

The digest's own render function (`renderNeedsAttentionDigest`) builds each flag's user-facing text
using the **exact same wording** each source module's own Signals card already shows (reusing the
string templates from `renderConcentrationSignalSection`/`renderTaxTimingSignalSection`/
`priceAlertFlagsHTML`/`renderAllocationDriftSignalSection` in `#content_pf`, and the `sigFlags`
mapping in `#content_ie`'s own `render()`) — never a different number or a different rule than its
source card would independently show for the same data. Each flag carries a small `<span
class="flag-source">` attribution pill ("Portfolio" / "Income & Expense") so nothing is presented as
this page's own invented opinion. The same "Rule-based flags only — not financial advice" banner
framing already established on both source cards is repeated here, reworded to say the flags are
reused from those cards, not invented. When zero flags are active anywhere, an honest, calm "Nothing
needs attention right now" message renders (green-tinted `helptext`, same convention Income &
Expense's own Signals card already uses for its own "no flags" case) — never an empty gap.

New CSS: exactly one new selector, `#content_syn .flag-source` (a 13px uppercase pill, muted
background/border — the attribution label). Ran the required check before adding it: grepped the
whole file first, 0 pre-existing uses of `.flag-source` anywhere, so by construction it cannot
collide with any other module's CSS; also already scoped under the existing `#content_syn` id, the
same discipline every prior batch's new selectors followed.

### 5. Naming decision: "Synthesis" → "Overview" (display label only)
The task asked whether "Synthesis" is the clearest name for what this view becomes now that it's the
real landing/assistant view, versus a plainer, faster-recognized word. Decided: **"Overview"**, for
the nav label and the in-page `<h2>` only.

**Reasoning**: this app's own established copy convention (per `financial-os-conventions` /
`financial-os-visual-design`: "match the existing modules' plain, functional voice... nothing
sells," labels name what the user controls) favors plain, recognizable words over internal/technical
naming. "Synthesis" is accurate to what the page *does* (synthesizes data from every module) but is
not a word a non-technical user reaches for when looking for "the whole picture" — it reads as an
internal/engineering term, the kind of naming this app's conventions already push back against
elsewhere (module short names like `syn`/`pf`/`ins` are explicitly "never shown to the user" per
`SINGLE_FILE_ARCHITECTURE.md`). Two candidates were on the table per the task: "Overview" and
"Financial Assistant." Rejected "Financial Assistant" specifically because that's already this
file's own brand name (the shell's `<h1>` header) — using it again as a nav-tab label would be
redundant and confusing ("Financial Assistant → Financial Assistant tab"). "Overview" is a
plain, widely-recognized word for "the whole-picture/dashboard view" in consumer finance apps
generally, matches this page's own actual content (whole-picture summary + what-needs-attention),
and reads correctly to a non-technical user without needing the page's own explanation to parse it.

**Explicitly NOT renamed** (per the task's own scope limit, low-risk/easily-revisited): the internal
module id stays `syn` (`FA.registerModule({id:'syn', ...})`, `data-nav="syn"`, every
`FA.showModule('syn')` call site including the five empty-state "Add in..." links elsewhere in the
file), the storage key stays `synthesis_data_v1`, and no file/directory was renamed or moved. Every
internal variable/function/comment in this module's own IIFE still says "Synthesis" — only the two
user-visible strings (the nav button's text, the page's own `<h2>`) changed, plus a few adjacent
pieces of in-page copy that referred to the page by its old name in the third person (the Insurance-
adequacy card's income-field helptext, which used to say "Stored separately in Synthesis" — now
"Stored separately on this Overview page"). The shell header's own module-list subtitle and the
shared Refresh button's tooltip were updated the same way, for consistency, not because either was
required to change.

### Verification (real headless Chromium via Playwright — pre-installed browser at
`/opt/pw-browsers/chromium`, used directly via `executablePath` since the sandboxed build
environment has no route to Playwright's own browser-download CDN; disposable scripts, not kept in
the repo)

- **Fresh load, no seeded data, no stored active-tab preference**: lands on `#content_syn`
  (`display:block`), `.nav-item.active` reads "Overview", `#content_ins` (and every other container)
  `display:none`, the page's own `<h2>` reads "Overview". 0 console/page errors.
- **Refresh preserves the active tab**: switched to Portfolio Tracker, clicked the shared "↻
  Refresh" button (a real `location.reload()`, confirmed via `page.waitForLoadState('load')`),
  confirmed `.nav-item.active` still reads "Portfolio Tracker" and `#content_pf` is still the visible
  container after the reload — not reset to Insurance (the pre-fix behavior) or to Overview (the new
  default, which would be the wrong fallback for an in-tab reload). Also tested the defensive
  fallback directly: seeded `sessionStorage['fa_active_module_v1']` with a bogus, nonexistent module
  id before load — confirmed the shell falls back to Overview rather than crashing or showing a blank
  screen.
- **Staleness fix, reproduced live, the exact scenario the task required**: added a goal named with a
  unique marker string via Goals' own real "+ Add a goal" button and `#g_name` field, confirmed it
  persisted to `goals_data_v1`, then clicked straight to the Overview nav item **without reloading**
  — the marker appeared in Overview's Goals card immediately. Separately confirmed the adjacent
  "don't accidentally wipe a user's own value" case: typed a real annual-income figure into Overview's
  own Insurance-adequacy income field, switched away and back through three different tabs (each
  switch firing `onShow` → `refreshModuleData()` → `render()`), confirmed the typed value was neither
  reset nor silently overwritten by the prefill logic, and that it stayed correctly persisted in
  `synthesis_data_v1`.
- **Needs-your-attention digest, both required scenarios**:
  - Seeded a concentrated Portfolio holding (one stock at ~95% of tracked value, over the default 20%
    line) and an Income & Expense month where spending exceeded income (₹50,000 spent vs. ₹10,000
    earned) simultaneously — confirmed **both** flags appear in the digest, each correctly attributed
    (`<span class="flag-source">Portfolio</span>` / `<span class="flag-source">Income &
    Expense</span>`), with wording and numbers hand-cross-checked **character-for-character** against
    each module's own independent Signals card (Portfolio: "BIGCO is 94.7% of your tracked portfolio
    value (over the 20% line)..." — identical in both places; Income & Expense: "Spending exceeded
    income this month: ₹50,000 spent vs. ₹10,000 earned — a ₹40,000 shortfall." — identical in both
    places).
  - Confirmed the **zero-flags state** with genuinely clean, unseeded data: renders "Nothing needs
    attention right now — no rule-based flag is currently active in Portfolio Signals or Income &
    Expense." in green, not a crash or an empty gap. 0 console/page errors in both scenarios.
- **Full 8-module regression + no-bleed + DOM id audit**: seeded all 8 modules' storage keys
  simultaneously with distinct fixture markers (reusing this file's own established per-marker
  convention from the previous batch), clicked through all 8 nav items (`syn→ins→ln→gl→nw→pf→itr→ie→syn`)
  — **0 console/page errors**. DOM id audit: **171 total ids, 171 unique, 0 duplicates**. Bleed
  check across every non-Synthesis module pair: 0 bleed found (each module's own container contains
  only its own marker). Confirmed Overview (the read-only aggregator) correctly surfaces markers from
  modules whose cards show entity-level detail (e.g. a concentrated holding's own symbol, surfaced via
  the Needs-your-attention digest) while correctly NOT surfacing markers from modules whose cards only
  ever show aggregated totals, never individual entity names (Insurance, Net Worth, Income & Expense's
  own summary card) — consistent with, not a regression from, every prior batch's documented
  aggregation behavior.
- **Mobile (375×812) and both themes**: full DOM text-node sweep (skipping hidden/`display:none`
  ancestors) on `#content_syn` with realistic seeded data (a concentration flag + an overspending
  flag active, so the digest has real content to measure) — **minimum font size 13px** in all 4
  combinations (2 widths × 2 themes), **0 text under 13px**, **0 horizontal overflow**
  (`document.documentElement.scrollWidth` never exceeded `window.innerWidth`) in any combination.
  Screenshotted the full Overview page in both themes at 1280px and in light theme at 375px for
  visual review — the digest's attribution pills, hairline borders, gold/rust/green accents, serif
  headings/mono body, and the seal mark all read correctly; the digest sits immediately after the
  header, before any other card, confirming the "numbers/what-matters before explanation" placement
  the task required.

### Known gap (unchanged from the previous entry, restated for this wrap-up point)
Whether/when `financial-assistant/index.html` becomes the real, shipped replacement for the 7
separate module pages plus the root `index.html` — and what happens to those files at that point —
is still not decided by any session. This batch was explicitly the last planned merge batch per
`SINGLE_FILE_ARCHITECTURE.md`'s migration order; per this task's own scope, `INDEX.md` and
`MASTER_ROADMAP.md` have now been updated to reflect that this file exists and what state it's in,
but the launch/cutover decision itself remains open, flagged for the user to make explicitly rather
than inferred from "the build and its review are done."

### Design invariants (unchanged, reconfirmed)
Same as every prior batch: zero external dependencies, fully offline, nothing leaves the browser,
shared `itrgenie_theme` key, own data key never touched by another module. The two shell-level
additions this batch makes (`onShow` callback, `fa_active_module_v1` sessionStorage key) are both
shell-owned, not module data — `onShow` is exactly as thin as the pre-existing `mount` callback (a
registered function the shell invokes, never a way for the shell or one module to reach into
another's variables), and `fa_active_module_v1` is a UI preference, never confused with any module's
own `<mod>_data_v1` storage key. Synthesis/Overview's own read-only guarantee is unchanged and
re-verified: it still never writes to Net Worth, Goals, Portfolio, Debt & Loan, Insurance Tracker, or
(new, this batch) Income & Expense's data — only to its own `synthesis_data_v1` key.

Files touched this update: `/home/user/Financial-OS/financial-assistant/index.html` (edited — shell
registry gained `onShow` + `fa_active_module_v1`; Synthesis's own IIFE gained `refreshModuleData()`,
the Income & Expense card, the Needs-your-attention digest, and the "Overview" display-label changes),
this file, `/home/user/Financial-OS/INDEX.md` (status table updated), `/home/user/Financial-OS/MASTER_ROADMAP.md`
(status log entry added; pillar table's Cash flow/Debt/Insurance rows updated to reflect modules that
already existed but were shown as gaps). No existing standalone module file (`insurance/index.html`,
`loans/index.html`, `goals/index.html`, `networth/index.html`, `synthesis/index.html`,
`portfolio/index.html`, `itrgenie/index.html`) was touched.

## Review (2026-12-07, `financial-os-reviewer`) — one real bug found and fixed before commit
Independent review confirmed the digest's verbatim-copy fidelity against Portfolio Signals and
Income & Expense Signals is exact (line-by-line diff + live character-for-character comparison
against each source module's own card, same data) and the staleness-fix mechanism itself
(`onShow` re-reading all six source modules) works correctly. But it found a real, reachable bug
the build's own verification didn't test: `refreshModuleData()` bundled the one-time-convenience
prefills (annualIncome from Insurance, fi.monthlyInvestment from Goals, fi.monthlyExpenses from an
Emergency Fund goal) together with the "re-read other modules fresh" logic, and once `onShow` made
the whole function re-run on every ordinary tab switch (not just once at page load, as before this
batch), the prefills' own `data.xxx===''` emptiness guard — which can't distinguish "never
touched" from "user just deliberately cleared this field" — started silently REVERTING a user's
own intentional edit back to the prefilled value every time they switched away from Overview and
back. Reproduced live by review: clear the income field → switch tabs → switch back → field
silently repopulates with the old Insurance figure, with no indication the user's clear was undone.

Fixed by splitting `refreshModuleData()` into two functions: the re-read-every-module-fresh logic
(unchanged, still runs on every `onShow` — this is the real staleness fix and review confirmed it
already worked correctly) and a new `runOneTimePrefills()` gated behind a single `prefillsDone`
boolean, called once at load and never again — restoring the exact "once per page load" behavior
this logic had before `onShow` existed. `onShow`'s own callback (`refreshModuleData(); render();`)
was already correctly calling only the re-read function, not the prefill pass, so no change was
needed there.

Re-verified live against the review's exact repro: prefilled `annualIncome` to 700000 from seeded
Insurance data, cleared it via the real `#syn_income` input, switched to Insurance and back to
Overview without reloading — `synthesis_data_v1.annualIncome` and the displayed input both stayed
empty, confirming the user's deliberate clear is now respected across tab switches. Full 8-module
regression re-run after the fix: 0 console errors.

Files touched: `/home/user/Financial-OS/financial-assistant/index.html`.

## Layout fix (2026-12-07, user feedback: "change the layout, i don't like it")
Investigated via screenshot comparison (same method that found the pill-shaped-progress-bar issue
earlier this session) rather than guessing at what "the layout" meant. Found a concrete, specific
cause: Overview was carrying over the old standalone Synthesis page's structure verbatim — every
section (Financial Independence calculator, Income-shock stress test, Net worth, Concentration,
Portfolio performance, Cash flow, Goals, Debt & protection) rendered fully expanded, one after
another, making the page ~6,370px tall on a realistic dataset. Fine for a page people visited
deliberately to dig into one projection; wrong for a page that's now the app's default landing
view and needs to read as a quick dashboard.

Fixed by adding `renderCollapsedSection()` (collapsed/expanded state tracked in-memory, same
pattern as `casImportOpen`/`transactionLogOpen` elsewhere in this app, so expanding a section to
edit a field inside it doesn't snap shut the instant the edit triggers a re-render) and splitting
sections into two groups:
- **Collapsed by default**: Financial independence, Income-shock stress test — both are
  input-dense calculators (half a dozen+ editable fields each) someone dives into occasionally,
  not something to glance at, and together were roughly half the page's total height.
- **Expanded by default**: Net worth & investments, Cash flow, Goals, Debt & protection — all
  genuinely passive "here's your picture" monitoring content with little or no input, which is
  what a dashboard's default view should actually show.

Verified live: both calculators correctly collapsed on fresh load, the four monitoring sections
correctly expanded; page height dropped from ~6,370px to ~4,220px on the same realistic fixture;
expanding a collapsed section and editing a field inside it (e.g. the FI card's monthly-investment
figure) correctly keeps the section open across the resulting re-render, not snapped shut; full
8-module regression re-run, 0 console errors. No data/logic change — every card still renders
exactly the same content, just inside a `<details>` instead of directly in the page flow.

Files touched: `/home/user/Financial-OS/financial-assistant/index.html`.

## Visual redesign (2026-12-07, user request: "the colour the style, the layout. change
everything to look like latest and easy to find items")
A deliberate, explicit departure from the ledger/serif/gold identity this project built up over
many prior sessions -- not a drift from it, a direction change the user asked for outright. Scoped
to this single-file shell only (financial-assistant/index.html); the 7 standalone module files are
untouched, same as every other change in this project.

**Color**: new palette, same variable names throughout (`--gold`/`--gold-dim` still mean "primary
accent," not literally gold) -- a values-only change, so every one of the hundreds of existing
`var(--gold)`/etc. call sites across all 8 modules updated automatically with ONE edit to the
single, already-deduped `:root`/`body[data-theme="light"]` block. Verified AA contrast with the
real relative-luminance formula (not eyeballed) before committing to the values:
- Dark: `--bg:#0B0E14 --panel:#12151C --text:#E9ECF1 --muted:#8991A0 --gold:#6E7BFA
  --green:#3DD68C --rust:#F0665E` — text/panel 15.4:1, muted/panel 5.8:1, accent/panel 5.1:1,
  green/panel 9.7:1, rust/panel 5.9:1.
- Light: `--bg:#FFFFFF --panel:#F7F8FA --text:#1A1D24 --muted:#666D7A --gold:#4C56D6
  --green:#157A45 --rust:#B8362E` — text/panel 15.9:1, muted/panel 4.9:1, accent/panel 5.5:1,
  green/panel 5.1:1, rust/panel 5.5:1 (green/rust both needed darkening from an initial pick that
  measured 3.4:1/4.1:1 — caught by the same contrast check, not shipped unchecked).
Also updated every place a color was hardcoded directly instead of referencing a token (a
`.btn:hover`/`.tag.gold`/`.notice`/`.stat-tile.accent` rgba() using the old gold's literal RGB, plus
3 separate hardcoded hex arrays used for allocation-chart category colors in Net Worth/Portfolio)
so nothing visually reverted to the old palette in spots the token change alone didn't reach;
new 6-color qualitative chart palette re-checked for contrast against the charts' own fixed dark
label text (`#141414`), all 6 clearing 5:1+.

**Type**: found that neither `'IBM Plex Mono'` nor `'Source Serif 4'` was ever actually embedded in
this offline-first app (no `@font-face`, no CDN link — confirmed by grep) — on most real devices
they were silently falling back to `'Courier New'`/`Georgia` the whole time, which is likely part
of why this read as dated rather than deliberately retro. Replaced both (same variable names,
`--mono`/`--serif`, so every existing reference updates automatically) with real system-native
stacks: `--mono: ui-monospace, 'SF Mono', 'Cascadia Code', 'Roboto Mono', Consolas, monospace` and
`--serif: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif` (kept
the `--serif` name for the heading/display variable despite it no longer being a serif, to avoid a
sweeping rename across 38 call sites for a label-only distinction). Zero new bytes, zero network
calls — still fully offline.

**Shape**: corner radius bumped modestly for a softer, more current feel without repeating the
2026-12-01 "pill-shaped progress bar read as a game UI" mistake — `.card`/`.result-box` 6px→10px,
`.btn` 4px→8px, `.field input` 4px→7px. None of these approach radius-equals-half-height on any
element; verified by eye against the same screenshot-comparison method that caught the earlier bar
issue.

**Navigation ("easy to find items")**: replaced the flat horizontal row of 8 equal nav tabs
(wrapped to 2 lines, nothing distinguishing one module from another) with a grouped, always-visible
left sidebar — Overview ungrouped at top (it's the home view, not a category member), then Money
(Income & Expense, Net Worth), Investments (Portfolio), Protection (Insurance, Debt & Loan),
Planning (Goals), Tax (ITRGenie). New `.shell-body` row-direction wrapper nests the sidebar+content
split one level below `.app` (which stays column-direction, header-then-body, unchanged) — done
this way specifically to avoid disturbing ITRGenie's own already-fixed `#content_itr{
flex-direction:column }` rule from the previous batch (that fix is about `#content_itr`'s
relationship with its OWN nested `.body-flex`, which holds regardless of what direction its new
parent, `.shell-body`, uses — re-verified live rather than assumed, see below). Added `min-width:0`
to every content container (not just ITRGenie's) as a defensive measure against the same class of
content-based-minimum-width overflow bug that fix originally addressed, now that all of them sit as
row-siblings of a fixed-width sidebar instead of column-children of `.app`.

Mobile (<760px): sidebar collapses to the same horizontal-scrollable-strip pattern ITRGenie's own
internal nav already used at this exact breakpoint (reused, not invented) — group labels hidden
(a vertical group heading doesn't read well in a single scrolling row), items keep their own
distinguishing label text. Added a mask-image edge fade on the scrollable strip (same "there's more
here" purpose as Portfolio's own `.tab-bar-wrap.has-overflow::after` cue elsewhere in this file,
done via CSS mask instead of JS-detected overflow since this bar always exceeds its own width on a
phone — there's no "sometimes it fits" case to detect, unlike Portfolio's tab bar).

**Verified live** (real headless Chromium, not assumed): clicked every nav item via real UI clicks
(not `FA.showModule()` directly) across all 8 modules, 0 console errors. Specifically re-tested the
highest-risk regression — ITRGenie's horizontal-overflow fix from the Portfolio/ITRGenie merge
batch — at both 1400px and 375px: 0px overflow in both cases, confirming the new `.shell-body`
row-direction wrapper didn't reintroduce the bug that fix exists to prevent. Mobile nav correctly
measured `flex-direction:row` at 375px; re-ran the overflow check across all 7 non-ITRGenie modules
at 375px too, 0px everywhere. Full text-node sweep, both themes, 6 modules, 375px: minimum font size
13px everywhere (the established floor), 0 regressions. Screenshots taken in both themes at
1280px and mobile light at 390px for visual review.

**Known gap, pre-existing, not touched by this pass**: Portfolio's own "Portfolio value"/"Current
value" stat tiles still show ₹0 against seeded holdings in a fresh-container test — this is a
functional/data-computation issue unrelated to color/type/layout (likely an FX-rate or
lazy-mount-timing gap in how the stat is sourced), not something this visual pass fixes or masks;
flagging explicitly rather than letting it slide under a nicer coat of paint.

Files touched: `/home/user/Financial-OS/financial-assistant/index.html`.

## Drag-and-drop file upload + per-page document hints + consolidated reference (2026-12-07, user request: "ask for minimum documents and find how to get the values. i dont want to type the each items... give all these details in the help. and inform on each page. accept document by selecting or drop on the page.")

Three asks, all scoped to this single-file shell only (no standalone module file touched):

### 1. Drag-and-drop everywhere a document can already be uploaded
One shared, stateless helper, `FA.wireDragDrop(zoneEl, fileInputEl, onBeforeDrop)`, added to the
shell's existing `window.FA` object (next to `registerModule`/`showModule`/`getActive` — no new
global registry, just one more plain function every module's own IIFE can call with its own
elements, same spirit as the existing `mount`/`onShow` callbacks). A drop on `zoneEl` assigns the
dropped `FileList` to the real `<input type="file">`'s own `.files` property and dispatches a
genuine `change` event on it — this runs through the **exact same `onchange` handler** (`wireFileUpload`/
`wireFolderUpload`/a module's own inline handler) the input's "Choose file" button already
triggers, never a second, parallel code path. `fileInputEl` can also be a resolver function
`(files)=>inputElement` for the one shape that needed it (Prior Years' `py_file`/`py_folder` and
Opening Holdings' `oh_file`/`oh_folder` — one shared zone covers a single-file "Choose file" input
and a multi-file "Choose folder" input; the resolver picks the real target based on how many files
were actually dropped: 1 → the single-file input, 2+ → the folder input, which already iterates
every file it's handed via `wireFolderUpload`). Optional 3rd arg lets a module pass its own
pre-drop callback (Goals' `syncParamsFields()`, already called the same defensive way before its
"Choose file" button for the same reason documented on that function).

**All 12 upload points found by grep now have it** (`#l_file` Loans, `#inv_file` Goals' own
"tagged investments" bulk-add — see note below, `#file_${key}` Net Worth's per-category cards,
`#cas_file` and `#h_file` Portfolio, `#ais_file` and the per-document checklist `${fileInputId}`
and `#py_file`/`#py_folder` and `#oh_file`/`#oh_folder` ITRGenie, `#ie_file` Income & Expense). The
root `#importFile` (JSON backup/restore) was deliberately left click-only, per the task's own
scope — it's a different feature (app-data restore), not a document-upload point.

**Correction to the task's own module/input mapping**: the task described `#inv_file` as a Net
Worth input; it's actually inside **Goals'** own "Existing investments tagged to this goal" bulk-add
feature (confirmed by storage-key boundary — `STORAGE_KEY = 'goals_data_v1'` governs that whole
code region, Net Worth's own `STORAGE_KEY = 'networth_data_v1'` starts ~800 lines later and has
only its own `file_${key}` input). Treated it as a Goals input throughout this change and the hint
copy below — flagging the correction rather than silently going along with the wrong attribution.

New CSS, checked for collisions first (grepped the whole file, 0 pre-existing uses of
`.drop-zone`/`.drag-over` anywhere): `.drop-zone{ border:1px dashed var(--line); ...}` /
`.drop-zone.drag-over{ border-color:var(--gold); background:rgba(110,123,250,0.08); }` — the
border/tint values are the SAME ones `.btn:hover`/`.notice` already use for an accent highlight in
this file (not a new color), placed once, unscoped (a plain utility class any module's markup can
opt into, like `.card`/`.helptext` already are).

### 2. Short, honest per-page hints
Added or extended a `.helptext` line next to each of the 12 upload points stating which real
document it accepts, what format, and — where relevant — what it can't extract, checking each
page's EXISTING copy first so nothing was duplicated:
- **Loans** (`l_file`): new line — "This only reads EMI/prepayment amounts off a statement — it
  can't pull your loan's principal, interest rate, or tenure from a sanction letter; those stay
  typed in above."
- **Goals** (`inv_file`): new line clarifying this isn't a document reader at all — "This isn't
  reading a document — it's your own figures, whether typed, pasted, or inside a CSV/Excel file;
  there's nothing here to auto-extract."
- **Net Worth** (`file_${key}`, all 6 category cards): new line — "This doesn't read your bank/FD/
  property/EPF/loan statement directly — there's no parser for that yet. Look up the figure
  yourself..."
- **Portfolio CAS** (`cas_file`): already had a thorough `.notice` block explicitly covering "A CAS
  shows what you hold today, not what you paid for it... Buy Price left blank" — correctly left
  untouched rather than duplicated, per the task's own instruction to check first; only the
  drag-and-drop mention was added.
- **Portfolio holdings** (`h_file`): one new lead-in clause ("Upload your broker's own holdings
  export (Excel or CSV) directly, or...") — this row is a clean "Yes" with no capability gap to
  state, so no new caveat was invented.
- **ITRGenie AIS** (`ais_file`): new line — "Download this from the income tax portal: AIS section
  → Download → CSV (or Excel). The portal's PDF and JSON export options aren't supported here."
- **ITRGenie checklist attach** (per-document `${fileInputId}`): left the existing page-level
  `cloudNote` ("only the filename is remembered... not uploaded or stored") as the authoritative
  explanation (already present, already honest) rather than repeating it on every row; added only
  "or drop here" next to the Attach button.
- **ITRGenie Prior Years** (`py_file`/`py_folder`) and **Opening Holdings** (`oh_file`/`oh_folder`):
  new line on both — "CSV/Excel rows are added automatically. A PDF's text is extracted here for
  you to review and reformat into rows above — it is NOT auto-parsed..." (this was previously
  explained only in a code comment, never surfaced to the user).
- **Income & Expense** (`ie_file`): existing copy already accurately said "CSV/TXT/Excel" (no PDF
  claim) — left unchanged; only the drag-and-drop mention was added.

**A real inaccuracy caught and NOT reproduced**: the task's own verbatim document table (already
shown to the user) describes Debt & Loan Tracker's and Income & Expense's statement uploaders as
accepting "PDF/CSV/Excel" and ITRGenie's AIS upload as implicitly PDF-capable. Checked the actual
`accept` attributes and `wireFileUpload` branches before writing anything: **neither `l_file` nor
`ie_file` has `.pdf` in its `accept` list or any PDF-handling branch** (both are CSV/TXT/Excel
only), and **`ais_file` is CSV/Excel only** (its own `requiredDocs()` note already says the
portal's PDF/JSON options "aren't supported here"). Writing "PDF" into these three rows' hints or
the consolidated table would have overstated what this app actually does — corrected to "CSV/Excel,
or pasted text" for Loans/Income & Expense and left ITRGenie AIS as CSV/Excel-only, flagged here
rather than silently deviating from what was asked without saying so.

### 3. Consolidated reference ("Which documents do I need?")
New `<details class="collapsible">` section on the Overview page, same manual pattern as the
existing "About this page" section it sits directly after (not `renderCollapsedSection()`, since
that helper's state-tracking is for sections a user is likely to toggle open/closed repeatedly
while editing fields inside them — this is a one-time reference, read then close, same as "About
this page"). **Collapsed by default** — this is help/reference text, not dashboard content, so it
doesn't disturb the layout-fix work from earlier this same day that collapsed Financial
Independence/Income-shock by default and left Net worth/Cash flow/Goals/Debt expanded; verified
live that all 6 of those defaults are unchanged (see Verification below).

Full table (module, document, auto-extracted?) reproduces the user's own document list, corrected
for the PDF-overstatement issue above, plus one row the user's own list didn't include but this
app's actual Prior Years feature warranted (the PDF-extracted-not-parsed distinction for old
ITR computation/demat statements) — added for completeness since the task asked for "every
module's documents," not just the ones already named.

**A real mobile-readability bug found and fixed while verifying this section, not part of the
original ask**: the shared `table.day-table` has no `table-layout` opinion, so the browser's
default column-sizing gave the "Auto-extracted?" column more width than a 375px viewport has,
overflowing into the pre-existing `.table-scroll{overflow-x:auto}` wrapper — contained (so the
page-level `scrollWidth` check never caught it) but still meant horizontally scrolling INSIDE the
table to read it on a phone, which is exactly the kind of mobile-reading friction this app's own
visual-design bar exists to prevent. Fixed by scoping `table-layout:fixed; width:100%` and
`overflow-wrap:break-word` to this one table only (`#content_syn .table-scroll table.day-table`),
confirmed visually before/after (see Verification) rather than assumed from the automated check
alone, which was passing throughout and would never have caught this on its own.

### A real, pre-existing bug found and fixed (unrelated to drag-and-drop itself)
Verifying the ITRGenie checklist attach point live surfaced a genuine, reproducible bug that has
nothing to do with drag-and-drop — confirmed by reproducing it through the plain, pre-existing
"Mark have" button click too. `renderChecklist(container)` is called recursively from its own
`[data-toggle-have]`/file-input `onchange` handlers but **never cleared `container.innerHTML`
first** — only the initial call (via `renderContent()`, which clears `itr_content` itself before
calling in) was ever clean. Every subsequent click/attach on that page appended a second, then
third, then Nth full copy of the entire checklist underneath the previous one, **duplicating every
id in it** (`file_form_determination_pan_aadhaar` etc.) — reproduced live: one "Mark have" click
took the page from 35 `.checklist-item`s to 70, with ~35 pairs of duplicate ids. Fixed with the
one-line `container.innerHTML = '';` every other render function in this file already has at its
own top — re-verified live: the same click sequence now stays at 35 items, 0 duplicate ids, and
the drag-and-drop attach correctly shows "✓ ... 📎 myform16.pdf ... Have it" afterward instead of
silently updating `itr_advisor_profile_v1` while the visible (stale) DOM node stayed unchanged.

### Verification (real headless Chromium via Playwright, pre-installed browser at
`/opt/pw-browsers/chromium-1243`, playwright-core installed into a disposable scratch directory
outside the repo; disposable test scripts, not kept in the repo)
- **Fresh load + full 8-module click-through**: 0 console/page errors. DOM id audit: 163 total ids,
  163 unique, 0 duplicates (re-confirmed after the renderChecklist fix, which is what makes this
  possible at all now that the checklist page is actually interacted with during the sweep).
- **Real synthetic drop, 3+ points required, all 12 actually done** — each via `page.evaluate`
  constructing a real `File`+`DataTransfer` and dispatching `dragenter`/`dragover`/`drop`
  `DragEvent`s (standard Playwright file-chooser APIs can't simulate this directly, per the task's
  own note), confirming the SAME processing path as a click-chosen file, with real resulting data,
  not just that an event fired:
  - **Loans** (`l_file`): dropped `05/04/2025 NACH LOAN DEBIT 1,25,000.00` (re-running the exact
    known-good fixture from `loans/PROGRESS.md`'s 2026-08-11 date-digit-exclusion fix) → textarea
    populated correctly → clicked Scan → `loans_data_v1` recorded `{date:"05/04/2025", type:"emi",
    amount:125000}`, confirming that fix still works unchanged through the drop path.
  - **Portfolio holdings** (`h_file`): dropped a CSV with the card's own documented example row
    (`INFY, Axis Direct, Equity, 50, 1450, 2022-04-15, 1850, 2026-08-01`) → `portfolio_data_v1`
    gained exactly that holding, auto-parsed (no extra click needed, matching this input's own
    auto-trigger-on-file-select behavior).
  - **ITRGenie AIS** (`ais_file`): dropped a 2-row AIS-shaped CSV → "Parsed 2 rows from the file."
    feedback shown, review screen rendered the dropped row's actual content.
  - **Goals** (`inv_file`): dropped `PPF account, 450000` → `goals_data_v1`'s
    `goals[0].investments` gained `{label:"PPF account", value:450000}` (auto-added; textarea
    reading empty afterward is this box's own existing "clear the draft on successful add"
    behavior, not a drop failure — verified by checking the actual data, not the cleared textarea).
  - **Net Worth** (`file_zone_investments`): same check, `networth_data_v1.categories.investments.rows`
    gained the row.
  - **Income & Expense** (`ie_file`): dropped a statement line → `ie_paste` populated (this input's
    own onText-only wiring, matching its "Choose file" button's own non-auto-scanning behavior).
  - **Portfolio CAS** (`cas_file`): dropped a deliberately-invalid PDF byte sequence (a real,
    valid, test CAS PDF was out of scope to fabricate) → confirmed the SAME `handleCasFileSelected()`
    pipeline ran (stage transitioned through loading/reading to an honest "Could not open this PDF:
    Invalid PDF structure" error state, the same error path a real malformed/corrupted upload would
    hit via the click path) — proves the mechanism, not full CAS parsing (that's exercised elsewhere,
    unrelated to this task).
  - **ITRGenie checklist attach**: dropped a file → `itr_advisor_profile_v1` gained the filename +
    `have:true`, and (after the renderChecklist fix above) the visible row correctly updated to
    "✓ ... 📎 myform16.pdf ... Have it".
  - **ITRGenie Prior Years** (`py_file`/`py_folder` shared zone): single-file drop → routed to
    `py_file`, auto-parsed (`2024-25, NRI, 140` row added); 2-file drop → routed to `py_folder`,
    both files' rows added (`2023-24`/`2022-23`), confirming the resolver function correctly picks
    the single- vs. multi-file input based on what was actually dropped, and that
    `wireFolderUpload`'s own existing multi-file iteration runs unchanged through the drop path.
  - **ITRGenie Opening Holdings** (`oh_file`/`oh_folder` shared zone): single-file drop of
    `Infosys, 50, 15/06/2019, 720` → routed to `oh_file`, row added correctly.
- **"Choose file"/"Choose folder" regression, all 12 points**: real `page.on('filechooser')`
  listener confirms the native picker still opens on every button click — unchanged, drag-and-drop
  is additive. (`py_folder`'s own `webkitdirectory` input needed the file-chooser handler to skip
  `setFiles()`, since Playwright's own API requires a real directory path for that input type —
  confirmed the picker still opens, which is what the regression check needs; not a gap in the
  app's own behavior.)
- **Drag-over visual state**: confirmed `.drag-over` is added on `dragenter` and removed on
  `dragleave`/`drop` for every zone tested, both via DOM class assertions and visually (2
  screenshots per theme, Loans' zone in its default and drag-over states, dark and light) — the
  highlight uses the same accent border/tint `.btn:hover` already uses, reads clearly in both
  themes, no new color.
- **Mobile (375px) + both themes**: full DOM text-node sweep (skipping hidden/`display:none`
  ancestors) on the Overview page with the new "Which documents do I need?" section opened —
  **13px floor holds for every text node this change touched**, 0 horizontal page overflow in all
  4 combinations (2 widths × 2 themes). One pre-existing, unrelated sub-13px instance found by this
  sweep and explicitly NOT fixed (out of this task's scope): the sidebar's `.nav-group-label`
  ("Money"/"Investments"/etc., from the 2026-12-07 visual redesign earlier this session) renders at
  11px at desktop width — confirmed via element inspection that this is pre-existing navigation
  chrome, not any hint/table text this change added; flagged for whoever next touches the sidebar
  nav CSS rather than silently fixed under a different task's scope.
- **Overview collapse/expand defaults unchanged**: confirmed live, both themes, both widths —
  Financial independence and Income-shock stress test still default collapsed; Net worth & investments,
  Cash flow, Goals, and Debt & protection still default expanded; the new "Which documents do I
  need?" section defaults collapsed (same as "About this page" beside it).
- **Mobile table readability, before/after**: screenshotted the new table at 375px light theme
  before and after the `table-layout:fixed` fix — before, the "Auto-extracted?" column's text was
  cut off at the container edge (overflowing into the table's own horizontal scrollbar); after,
  every column wraps within the viewport, nothing requires horizontal scrolling to read.

### Known gaps / explicitly not done
- **`oh_file_btn`/`oh_folder_btn`'s own native-file-chooser-still-opens regression** wasn't
  independently re-clicked the same way all other 11 points were (same code pattern as
  `py_file_btn`/`py_folder_btn`, which WAS explicitly verified, and the functional drop test for
  `oh_file` passed end-to-end) — low risk given the identical wiring, but noting the gap honestly
  rather than claiming identical coverage for all 12.
- No OCR or PDF-to-structured-data parsing was added anywhere — this task is about an additional
  way to GET an already-supported file into an already-reviewed parser, exactly as scoped; the
  PDF/JSON-not-supported gaps named in the hints above are pre-existing, honestly described, not
  newly introduced or silently left unfixed as if unnoticed.
- The Portfolio "Portfolio value shows ₹0" known gap from the 2026-12-07 visual-redesign entry
  above is unrelated and untouched by this pass.

Files touched: `/home/user/Financial-OS/financial-assistant/index.html` (edited — shared
`FA.wireDragDrop` helper, 12 upload points wired for drag-and-drop with extended/added hint text,
new "Which documents do I need?" collapsible on Overview, a pre-existing `renderChecklist()`
duplicate-DOM bug fixed), this file. Per this task's own explicit scope limits, `INDEX.md` and
`MASTER_ROADMAP.md` were deliberately NOT touched this round — whoever reviews this should update
`INDEX.md`'s "Last touched" date for this row once the review is done. No standalone module file
(`insurance/index.html`, `loans/index.html`, `goals/index.html`, `networth/index.html`,
`synthesis/index.html`, `portfolio/index.html`, `itrgenie/index.html`) was modified.

