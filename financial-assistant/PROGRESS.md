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
