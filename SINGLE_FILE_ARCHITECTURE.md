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
