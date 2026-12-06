# Single-file Financial Assistant — merge architecture

Decision (user, 2026-12-06): merge every module into one literal `.html` file ("Financial Assistant"),
replacing the current 7-separate-files-plus-root-index architecture. This doc is the binding spec
for how that merge is done safely — read it before touching any merge-related code.

## Why this is safe to do mechanically

Audited every module's top-level JS identifiers and DOM ids before writing any merge code (not
assumed). Findings:

1. **Modules never call each other's JS directly.** Cross-module reads (e.g. Synthesis reading
   Portfolio's data) already go through `localStorage.getItem('<module>_data_v1')` — a string key,
   not a shared variable or function call. This means each module's internal JS can be wrapped in
   its own private scope with zero logic changes, and nothing cross-module breaks.
2. **JS-level name collisions are real but irrelevant once scoped.** `saveData`, `render`, `data`,
   `STORAGE_KEY`, `applyTheme`, `parsePastedRows`, and ~20 other identifiers are reused across 2-7
   files. Wrapping each module's entire original `<script>` body in its own IIFE
   (`(function(){ ...unchanged original code... })();`) makes every one of these local to that
   module and eliminates the collision, without touching a single line of actual logic.
3. **DOM id collisions are narrow and fully characterized.** Across all 7 files' static ids, only
   5 collide, and they're exactly the repeated per-module header chrome:
   `themeToggleBtn`, `content`, `exportBtn`, `importBtn`, `importFile`. No other static id collides.
   Checked dynamically-generated ids too (`id="${...}"` template patterns) — only ITRGenie's
   internal `idFor(...)` scheme and insurance's `flags_${p.id}` use these, and neither collides
   with anything in another file. **No sweeping id-renaming pass is needed** — only the 5 header
   ids need handling, via the shell design below.

## Shell design

One shared outer shell owns:
- The single `<head>` with ONE copy of the shared design-system CSS tokens (`:root` / `body[data-theme="light"]` blocks — already byte-identical across all 7 files, confirmed earlier this session).
- One header bar: brand ("Financial OS"), ONE `#themeToggleBtn`, ONE `#exportBtn`/`#importBtn`/`#importFile` triplet.
- One top-level nav (reuse ITRGenie's own existing rail-nav pattern — it already runs 27 internal
  "modules" through a `registerModule()`/rail-nav/content-area system; the same pattern scales to
  the top level for 8 modules instead of 27 internal ones).
- One content area that shows exactly one module's own container `<div>` at a time (others `display:none`).

Each module keeps:
- Its own distinct `localStorage` key, completely unchanged (`itr_advisor_profile_v1`,
  `portfolio_data_v1`, `networth_data_v1`, `goals_data_v1`, `loans_data_v1`, `insurance_data_v1`,
  `synthesis_data_v1`) — critical: existing saved data must keep loading correctly after the merge.
- Its own `<style>` rules, concatenated as-is (component classes like `.card`/`.btn` are already
  consistent across modules via the shared tokens; verified no file has a conflicting *definition*
  of a shared class, only the 2026-12-01 progress-bar-radius bug, already fixed everywhere it
  existed).
- Its entire original `<script>` body, wrapped in `(function(){ ... })();`, UNCHANGED internally,
  except:
  - its own `render()`'s `document.getElementById('content')` call becomes
    `document.getElementById('content_<modshortname>')` (its own unique container, created by the shell)
  - its own 5 header-chrome wiring lines (`themeToggleBtn`/`exportBtn`/`importBtn`/`importFile`
    onclick wiring + the `applyTheme(...)` init call) are REMOVED from the module — the shell owns
    these once, globally, and dispatches Export/Import to whichever module is currently active via
    a small registration call each module makes once, e.g. `FA.registerModule({ id, label, exportFn, importFn, mount })`.

Module short names (used for container ids / internal namespacing only, never shown to the user,
never touching storage keys): `itr`, `pf` (portfolio), `nw` (net worth), `gl` (goals), `ln` (loans),
`ins` (insurance), `syn` (synthesis), and the new `ie` (income & expense, once built).

## Migration order (risk-managed, smallest/simplest first)

1. **Insurance + Loans** (proof of concept — smallest two, prove the shell mechanism end-to-end, independently reviewed before scaling)
2. Goals, Net Worth, Synthesis
3. Portfolio, ITRGenie (largest, most complex — last, once the mechanism is proven)
4. New Income & Expense module (built directly inside the shell, not migrated)

## Non-negotiables for every migration step

- Every existing documented behavior (per that module's own PROGRESS.md) must still work identically after migration — re-verify live, don't assume the mechanical wrap preserves it.
- The module's localStorage key and data shape are NEVER renamed or altered by the merge itself.
- No new cross-module JS coupling is introduced — modules still only talk through localStorage, exactly as today.
- Each migration batch gets independently reviewed (financial-os-reviewer) before the next batch starts.
- **Check the module's own CSS for tag+class selectors (e.g. `main.content{...}`) that a shell-created
  generic `<div id="content_X">` container won't match** — found during the Insurance+Loans POC
  (2026-12-06): padding/max-width/scroll rules silently stop applying without an explicit override.
  Verify via computed-style comparison against the original standalone file, not a screenshot eyeball.
- **Check for `document.querySelectorAll`/`document.querySelector` calls by CLASS NAME, not just by id**
  (found during POC review, 2026-12-06) — the IIFE wrap neutralizes JS-identifier and `getElementById`
  collisions, but a document-scoped class query inside one module's IIFE still matches another
  module's elements if they happen to share a class name. Not a problem for the modules merged so
  far (none collide), but **Portfolio uses `.tab-pane`/`.tab-btn` for its own internal 4-tab system
  — explicitly re-check this when Portfolio is migrated**, since no other module currently shares
  those class names but the check must be deliberate, not assumed safe by extension from the id audit.
- **Run a scripted, property-level CSS diff across every pair of already-merged modules before writing
  any scoping fix — do not rely on manual read-through** (found during the Goals/Net Worth/Synthesis
  batch, 2026-12-06): beyond the tag+class-selector mismatch and class-based-query risks already
  listed above, a THIRD collision class exists — the same selector (e.g. `.progress-track`, `.field`,
  `.tag`, `.result-box`, `.panel-header`) defined with DIFFERENT property values in two or more
  modules. Unscoped, whichever module's CSS happens to land last in the concatenated stylesheet wins
  for every module — this was not hypothetical: without a fix, Loans' own green EMI progress bar
  would have silently rendered gold. Fixed by scoping the differing declarations under
  `#content_<mod>` for specificity. A manual enumeration of this collision class, even done
  carefully, missed one real instance on only a 5-module scale (Synthesis's own `.tag{margin-left:6px;
  white-space:nowrap}` override was overlooked until independent review caught it) — **the next batch
  (Portfolio + ITRGenie) must use a small script that diffs every shared CSS selector's resolved
  property values pairwise across all modules being merged, not a manual read**, since Portfolio's
  CSS is comparably sized to Synthesis's and ITRGenie's 27 internal sub-modules' worth of component
  classes have never been cross-checked against anything else in this codebase.
- **Decide eager-mount-all vs. lazy-mount-on-first-`showModule()` before the Portfolio/ITRGenie batch
  specifically** (not before Goals/Net Worth/Synthesis, where the cost is negligible) — the registry's
  `mount` callback already exists for this but went unused in the POC. Portfolio's own
  `window.addEventListener('resize', ...)` (tab-bar overflow detection) is a concrete instance of the
  cost: eagerly rendering every module at load means every such module-owned global listener fires
  for the page's entire lifetime, even while that module is hidden. Confirmed harmless in isolation
  (each listener only touches its own closure-captured elements) but accumulates linearly with every
  module added, and ITRGenie (27 internal sub-modules of its own) is likely to compound this further.
  Note: this isn't a from-scratch design decision — Portfolio's own standalone page already has a
  working lazy-load pattern (`ensureXlsxLoaded`/`ensurePdfJsLoaded`, used for its optional
  Excel/PDF-CAS import) that Loans' simpler unconditional `<script src>` approach doesn't. Port
  Portfolio's existing pattern forward rather than inventing a new one.

  **Decided (2026-12-06, batch 3): lazy-mount for Portfolio and ITRGenie.** Measured, not guessed —
  actual load-time difference was negligible (~100ms either way; Portfolio's own first-mount cost
  ~5.6ms, ITRGenie's ~1.5ms), so the load-time framing above does NOT hold up as the real
  justification. Independent review (2026-12-06) corrected the actual reasoning further: Portfolio's
  `renderTabBar()` calls `window.addEventListener('resize', ...)` fresh on *every* `render()`, and
  `render()` reruns on every data edit (~15+ call sites, unchanged from the standalone module) — so
  lazy-mount isn't "one listener removed entirely for a user who never opens Portfolio," it's "N
  listeners accumulate once the tab has been opened and edited N times in a session" (each a
  harmless no-op against now-detached DOM, confirmed, but still worth stating correctly). Lazy-mount
  was still the right call — it avoids the listener entirely for anyone who never opens that tab at
  all, which is the common case — just not for the reason originally stated here.
