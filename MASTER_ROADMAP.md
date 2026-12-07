# Personal Financial OS — Master Roadmap

## Purpose
Single reference file any session (this chat or Claude Code) reads first to know:
what exists, what's missing, and how modules must talk to each other.

## The complete-solution frame
A full personal financial system covers 8 pillars. Mapping yours against them:

| Pillar | Your module | Status |
|---|---|---|
| Tax compliance & optimization | ITRGenie | Built, 27 modules, AIS auto-import |
| Investments | Portfolio Tracker | Live (`/portfolio/`), guided form + paste/CSV entry + live prices (Yahoo + Stooq no-setup, optional Twelve Data key, 2026-08-09) — holdings/allocation/performance across all 4 accounts; mobile UX pass done same day (2026-08-09) after real phone-use feedback; Yahoo confirmed broken in a real browser, Stooq unverified, Drive-data reconciliation still open |
| Goals | Goals module | Live, manual entry + file upload
| Business compliance | GST/e-way bill tool | Built elsewhere |
| Net worth | Net Worth Dashboard | Live, manual entry — Portfolio Tracker now exports a feed for it (JSON + paste-ready lines), not yet auto-imported |
| Cash flow / budgeting | Income & Expense | Live (inside `financial-assistant/index.html` only — no standalone page), built 2026-12-06: recurring income/expense budget + bank-statement paste auto-detect (adapted from Debt & Loan's own classifier) + honest rule-based signals |
| Debt & loans | Debt & Loan Tracker | Live, see `/loans/` |
| Insurance | Insurance Tracker | Live, see `/insurance/` |
| Estate planning / document vault | — | Gap (Jagoinvestor Master Document spreadsheet exists in Drive — candidate to digitize) |
| Retirement / pension | — | Gap (seafarer PF/pension has specific rules) |
| Operations (non-financial but yours) | Maritime noon-report platform | Built, separate track |

## Recommended module additions, ranked by leverage
1. **Net Worth Dashboard** — aggregates figures already computed by other modules.
2. **Goal Tracker** (extends Portfolio Tracker) — target corpus/date per goal.
3. **Debt & Loan Tracker** — generalizes ITRGenie's home loan interest tracking.
4. **Insurance Tracker** — policy inventory, coverage-vs-need gap check.
5. **Retirement/Pension Planner** — seafarer PF/pension rules need real research.
6. **Estate Planning / Document Vault** — digitize the existing Jagoinvestor sheet.
7. **Cash Flow / Budget tracker** — lowest priority given irregular income sources.

## Cross-module data contracts
- **Capital gains**: Portfolio Tracker → ITRGenie.
  Shape: `{symbol, buydate, selldate, buyprice, sellprice, qty, assetType}[]`
- **Net worth inputs**: each module exports `{category, label, value, asOf}[]`
  → Net Worth Dashboard aggregates.
- **Loan/interest data**: ITRGenie House Property module ↔ Debt Tracker,
  shared identifier = property address or loan ID.

## Status log
- 2026-08-03: Roadmap created. ITR Advisor (23 modules) built.
- 2026-08-03: Renamed "ITR Advisor" → "ITRGenie".
- 2026-08-03: Full audit against official ITR-2 schedule list — 3 bugs fixed
  (ITR-U date, belated/revised split, ITR-3/4 due date), 6 gaps flagged.
- 2026-08-03: Migrated from Google Drive to GitHub (Sundaram31/Financial-OS)
  + GitHub Pages for a live site — eliminates manual upload/delete cycle.
- 2026-08-11: App-wide font-size/contrast/consistency pass across every module
  (itrgenie, networth, goals, loans, insurance, portfolio, synthesis) plus the
  root landing page, in response to direct, repeated user feedback that had
  been deferred in earlier sessions. Establishes 13px as the enforced
  app-wide minimum `font-size` for all reading-flow text (labels, table
  cells, helptext, buttons, badges) — not just mobile, both viewports —
  going forward; new modules/screens should not introduce anything smaller.
  Confirmed all shared `--bg/--panel/--panel-2/--line/--text/--muted/--gold/
  --gold-dim/--green/--rust` hex values are already consistent across every
  module (one drift found and fixed: the root landing page's own `--muted`
  and missing tokens). `--muted` contrast checked and already passes WCAG AA
  in both themes everywhere. Two things found but deliberately not fixed
  (flagged, not guessed at): `--rust` used as inline warning/error *text*
  falls short of AA when read as normal-size text (a design decision about a
  multi-purpose accent color, not this pass's call to make), and the root
  landing page has no light theme at all (a feature gap, not a sizing fix).
  See `INDEX.md`'s "App-wide pass" entry and each module's own `PROGRESS.md`
  for the full before→after list.
- 2026-08-11 (same day): `financial-os-reviewer` independently re-verified the
  pass above and confirmed it safe, but measured the `--rust`-as-text AA
  failure more precisely than the original pass had -- 3.93:1 flat against
  `--bg` (dark theme), but 3.43:1 in the real composited case (`.notice.warn`'s
  actual rendered background), worse than the flat number suggested. Fixed
  same-day rather than deferred further, since it's a well-defined, computable
  color-contrast problem, not an ambiguous design call: dark-theme `--rust`
  changed from `#B5533C` to `#CE6C53` across all 8 files (hue essentially
  unchanged, 0.032→0.034 on the HSL wheel; just brighter/more saturated) --
  now 5.43:1 flat and 4.74:1 in the real composited warning-box case, both
  clearing AA, verified live in a headless-Chromium render (not just computed
  offline) using the actual rendered `getComputedStyle` colors. Light theme's
  `--rust` (`#9B3F2A`) was already comfortably AA-compliant (5.8-6.7:1) and
  left untouched. The other two flagged items (root landing page's missing
  light theme, `portfolio/index.html`'s off-palette `.match-tag.isin` blue)
  remain open -- genuine feature/design decisions, not contrast bugs.
  **Both closed 2026-12-01** -- see that date's entry further below.
- 2026-08-11 (same day): App-wide pass making paste/upload entry tolerant of
  real-world formatting variation, in direct response to blunt user feedback
  that even where paste/upload is already accepted, most parsers still
  demand data pre-shaped into an exact column order/count first -- "these
  were the softwares of 1980... programme will handle everything" was the
  stated bar. `itrgenie/`'s AIS Auto-Import already met that bar (matches
  columns by keyword against a real header row, not fixed position) --
  generalized the same "tolerate variation, never silently misread a
  number" principle to `itrgenie/`'s other ~14 paste boxes (Salary, HRA,
  Clubbing, Capital Gains Equity/MF, VDA, Other Sources, F&O, Foreign
  Assets, Rent, Exempt Income, AMT, Schedule AL), `goals/` and `networth/`'s
  Label/Value paste boxes, `loans/`' statement parser, and `portfolio/`'s
  bulk-paste box + a new "paste one line to fill in" quick-fill on its
  guided "Add a holding" form. Two kinds of tolerance, applied only where
  honestly safe: (1) currency-symbol/thousands-comma stripping everywhere
  (a shared `toNum()`/`parseNumericCell()` pattern per module, plus a
  `protectThousandsCommas()` fix so a comma-grouped value like "₹4,50,000"
  doesn't get sliced into fake extra columns when comma is the row
  separator); (2) column-ORDER tolerance only in `goals/`/`networth/`'s
  2-column Label/Value boxes, where which cell "looks like a number"
  reliably identifies the Value column -- ITRGenie's other, longer paste
  boxes deliberately keep strict column order since they have no header row
  to key off the way AIS's real exported file does, so reordering there
  would be guessing, not detecting. Two real correctness bugs found and
  fixed during this same audit (not the pass's original goal): ITRGenie's
  Capital Gains -- Equity paste path could let an unparseable qty/sell-price
  cell through as `NaN` instead of being honestly skipped; `loans/`'
  amount-extraction regex could pick up a transaction date's own year
  digits as a candidate payment amount, which could silently win as the
  recorded EMI figure (fixed by excluding the matched date substring before
  scanning for amounts). No OCR or new document-type parsing added anywhere
  -- this is strictly about tolerating variation within already-supported
  structured formats (CSV/Excel/pasted text), matching the boundary AIS
  Auto-Import's own author already drew. Verified with 51 targeted
  real-headless-Chromium (Playwright) checks across the 5 touched modules
  plus a full regression smoke pass (all 27 ITRGenie modules + Dashboard/
  Checklist/Help, all 5 touched modules at 375px/1280px) -- 0 console errors
  throughout. No cross-module data contract changed. See `INDEX.md`'s
  matching "App-wide pass" entry and each module's own `PROGRESS.md` for
  full before/after detail.
- 2026-12-01: Closed the two items flagged as still-open in the 2026-08-11 entry above, plus two
  other small, independently-scoped known gaps -- all four documented, routine in-module fixes, not
  roadmap-level changes (see each module's own `PROGRESS.md` for full detail/verification). Root
  landing page (`index.html`) now has the same light-theme variable block and shared
  `itrgenie_theme` toggle every other module already had; `portfolio/index.html`'s
  `.match-tag.isin` recolored from its one-off blue onto `--muted`, AA contrast verified via the
  real relative-luminance formula in both themes. Also: `synthesis/index.html`'s `projectGoal()`
  now runs `target` through `effectiveTarget()` (copied verbatim from `goals/index.html`), so an
  inflation-adjusted goal's projected/target figures agree between the two modules instead of
  reading `target=0` on the Synthesis Goals card; `networth/index.html`'s Liabilities card now
  actually persists the optional `OutstandingAsOf` paste column onto the row (previously parsed
  then discarded) and shows it as a small "as of" note.
- 2026-12-06 to 2026-12-07: **single-file Financial Assistant merge, now wired in** (see
  `SINGLE_FILE_ARCHITECTURE.md` for the binding spec and `financial-assistant/PROGRESS.md` for the
  full build/verification history of every batch). Decided 2026-12-06 (user): merge the 7 separate
  module pages (`itrgenie/`, `portfolio/`, `networth/`, `goals/`, `loans/`, `insurance/`,
  `synthesis/`) into one literal HTML file, `financial-assistant/index.html`, under a shared shell
  (`window.FA` — module registry, nav, single theme/export/import chrome) rather than 7 standalone
  pages plus a root landing page. Built across 4 batches, each independently reviewed before the
  next started: batch 1 proved the mechanism on the smallest two modules (Insurance + Loans); batch
  2 scaled to Goals/Net Worth/Synthesis; batch 3 added the largest two (Portfolio, ITRGenie);
  batch 4 added an 8th, genuinely new module — **Income & Expense** (`income_expense_data_v1`),
  built directly inside the shell (no standalone twin) to close the "ordinary monthly cash flow"
  gap this roadmap's pillar table above had marked as a gap for the "Cash flow / budgeting" pillar.
  Every module kept its own unchanged storage key and data shape; modules still only ever talk to
  each other through localStorage (never a new cross-module JS coupling) — see
  `SINGLE_FILE_ARCHITECTURE.md`'s non-negotiables.
  **2026-12-07 (this entry, the wrap-up batch): Synthesis made the default landing view, renamed
  "Overview" for display purposes, and turned into a real front door, not just another tab.**
  Per the user's own framing of what this app should be ("a financial assistant... all the
  investment and income has to be monitored"), the shell previously landed on Insurance Tracker (a
  hardcoded default) with no single place showing "the whole picture and what needs attention" —
  this batch closes that gap: (1) fixed the shell's hardcoded `FA.showModule('ins')` default to
  Synthesis (internal id unchanged, `syn`), and fixed the previously-documented bug where clicking
  the shared "↻ Refresh" button reset the active tab back to Insurance (now persists the active
  module id to `sessionStorage` on every switch and restores it after a reload, falling back to
  Synthesis only for a genuinely fresh tab/session); (2) fixed Synthesis's own documented staleness
  problem — it read every other module's localStorage once, at page load, which was fine as a
  standalone page (loading the page WAS the refresh) but became real friction as the shell's default
  landing view people return to repeatedly — added an `onShow` callback to `FA.registerModule()`
  (a sibling to the existing `mount` callback), invoked by `FA.showModule()` every time a module
  becomes active, not just once; Synthesis's own module-level reads of every other module's data
  became a `refreshModuleData()` function re-run on every `onShow`, verified live (edit Goals,
  switch to the Overview tab without reloading, the edit shows up); (3) added an Income & Expense
  card to Synthesis, same read-only-via-localStorage pattern as every other card; (4) added a
  consolidated "Needs your attention" digest at the top of Synthesis, combining Portfolio Signals'
  (concentration/tax-timing/price-alerts/allocation-drift) and Income & Expense's own
  already-reviewed rule-based flags into one attributed list — each source module's own compute
  function is copied verbatim (not re-derived) into Synthesis's own IIFE scope, same established
  "modules only talk through localStorage, copy don't call across IIFEs" pattern this file's own
  `amortizationSummary()` already used for Loans; a genuinely clean "nothing needs attention right
  now" state renders when no flag is active anywhere, not an empty gap. Display label "Synthesis"
  →"Overview" for the nav/page-heading text only (plain, recognizable word over internal jargon, per
  this app's own copy convention) — the internal id (`syn`), storage key (`synthesis_data_v1`), and
  file structure are explicitly unchanged; see `financial-assistant/PROGRESS.md`'s 2026-12-07 entry
  for the full naming reasoning and verification detail (Playwright: fresh-load default, Refresh-
  preserves-tab, live staleness fix, combined Portfolio+Income&Expense flag seeding with exact
  wording/number cross-checks against each module's own Signals card, clean-data empty state, full
  8-module regression + DOM id audit + no-bleed check, mobile/both-theme sweep).
  **Still not decided by any session**: whether/when this file becomes the real, shipped
  replacement for the 7-separate-pages-plus-root-index architecture (vs. staying a parallel,
  reviewed build), and what happens to the 7 standalone module files and the root `index.html` at
  that point — flagged again here since this was the last planned merge batch per
  `SINGLE_FILE_ARCHITECTURE.md`'s migration order, but the launch decision itself is a separate,
  deliberate call for the user to make, not inferred from "the build is done."

## How to run a session against this roadmap
1. Say "check the Financial-OS repo" — Claude reads this file directly from
   GitHub, no upload needed.
2. Say which numbered item above to build, or "audit [module]" to find gaps.
3. Updates land as commits automatically — this file's status log gets
   updated as part of that commit.
- 2026-08-03: Added Alternate Minimum Tax module (Sec 115JC/115JD) — 24th module.
- 2026-08-03: Added What-If Tax Planner module — 25th module.
- 2026-08-03: Added Schedule EI + 80GGA module — 26th module. Help/Glossary updated to match all new modules.
- 2026-08-03: UX overhaul — guided step-by-step mode, light/dark theme toggle, larger fonts. Addressed direct feedback that the module-menu UI was confusing on first open.
- 2026-08-03: Built Net Worth Dashboard (/networth/) — 5 asset categories + liabilities, snapshot trend with SVG sparkline. Manual entry only; Portfolio Tracker auto-feed pending — couldn't confirm which past Portfolio Tracker file is current, flagged rather than guessed.
- 2026-08-03: Built Goals module (/goals/) — per-goal target/date, tagged investments, monthly contribution, on-track projection. Added CSV/TXT file-upload as second input mode to ITRGenie's Prior Years module and Net Worth Dashboard's category cards (reuses existing paste-parser, no new dependency). Data source question (Yahoo/NSE/Google) researched: all CORS-blocked from browser, Twelve Data-style dedicated API remains the only viable client-side option.
- 2026-08-03: Added AIS Auto-Import module (CSV parsing, keyword classification, review-before-commit) — 27th module. Reworked Prior Years to use structured dropdowns/date-pickers instead of paste-first, per direct user feedback that typing was difficult on mobile.
- 2026-08-03: Fixed Import to merge at top level instead of always replacing — enables the actual intended workflow (Claude reads uploaded documents in chat, hands back targeted JSON, user merge-imports without losing existing data). Clarified: OCR-in-browser stays out per original plan; Claude-reads-in-chat is the correct stopgap, not browser OCR.
- 2026-08-03: Resolved cross-chat continuity gap — a new chat inside the Project didn't inherit context from sibling chats (only Project Knowledge files auto-attach, not chat history). Setting up INDEX.md, MASTER_ROADMAP.md, and itrgenie/PROGRESS.md as Project Knowledge files to fix this properly.
- 2026-08-03: Root-cause fix — House Property module now asks occupancy status via a plain-language wizard instead of trusting user self-classification, after a real case where a relative-occupied property was wrongly filed as self-occupied. Added Sec 64 clubbing warning for spouse-funded properties.
- 2026-08-03: Second root-cause fix — Foreign Assets module now gates on residency status first. Real case: CA incorrectly stated foreign assets only need reporting upon repatriation; correct rule is Schedule FA applies only to Resident & Ordinarily Resident, and NRI foreign income generally isn't taxable in India at all. A previously-issued foreign-income merge file was retracted after residency confirmation.
- 2026-08-03: Status sync after real-document reconciliation session. CONFIRMED: FY2025-26 rent income (Rs 2,90,999, 13 bank credits), residency NRI (matches CA), Vested foreign income correctly excluded from Indian return (NRI), Schedule FA correctly not required (NRI). CORRECTED/RETRACTED: an earlier claim of "Muthoot Finance Rs 2,94,250 LTCG" from Axis Direct could not be verified against actual files and is retracted -- only FY2024-25 capital gains data confirmed so far (both own account and, separately, spouse's account -- do not conflate). BLOCKED: FY2025-26 capital gains statement is password-protected, password pattern unconfirmed -- not guessing at it. Axis flat municipal tax/annual value still pending user's receipt search. ICICI commercial property clubbing question still needs CA consult.
- 2026-08-03: Built Insurance Tracker (/insurance/) — policy CRUD with automatic mis-selling flags (ULIP/endowment bundling, term-cover-vs-income adequacy, unexplained riders, commission-awareness), per financial-adviser persona.
- 2026-08-03: Bundled SheetJS + PDF.js as self-hosted lib files (itrgenie/lib/, ~1.9MB) -- ITRGenie is now a small folder, not a single HTML file, since inlining libraries this size wasn't reliably possible. Excel and PDF-with-text-layer import now work with real parsing/extraction, not guessing. Photo/scanned-image OCR explicitly deferred pending user decision on size/accuracy tradeoffs.
- 2026-08-03: Added document-hierarchy guide to AIS Reconciliation, from a real case where a single-broker capital gains statement was incomplete because the user trades across 4 separate accounts. Guide ranks alternative documents per category and recommends cross-checking broker sums against AIS's own aggregate total to catch missing accounts.
- 2026-08-03: Added folder-upload alongside file-upload (Prior Years). Clarified architecture: local/folder/mobile upload buildable in-browser now; cloud Drive/email import needs real backend (same category as OCR), stays chat-mediated via Claude for now. Documented that direct chat upload is the reliable path for password-protected files, vs. fragile Drive-pull-then-paste.
- 2026-08-07: Major session — real FY2025-26 reconciliation against actual uploaded documents (AIS, CA computation, capital gains statements, full bank statements across 4 accounts). Key corrections made and retracted where wrong: GAV finding retracted (CA/AIS figure confirmed correct, bank-transaction-label search was the unreliable source); foreign income merge retracted after confirming NRI status (foreign income not taxable in India for NRI, Schedule FA not required). Verified capital gains built from real Axis Direct statements (Muthoot LTCG, Amara Raja/Syngene, Aptus loss, MF gains). Two root-cause fixes shipped to ITRGenie: House Property occupancy intake wizard (catches "relative living rent-free" misclassification), Foreign Assets residency gate (checks NRI/ROR status before asking for foreign income detail). Import upgraded to merge instead of replace, enabling safe "Claude reads document in chat, hands back JSON" workflow. File import upgraded: real Excel (SheetJS) and PDF-text (PDF.js) parsing bundled self-hosted, plus folder-upload. AIS Auto-Import module built (CSV parsing, review-before-commit). Document-hierarchy guide added to AIS Reconciliation (ranked alternative sources, e.g. PIS statement > broker statement for NRI capital gains) after real case of an incomplete single-broker statement (user trades via 4 accounts: Axis Direct, Tradejini, Angel One, Axis Vested-US).
- 2026-08-07: Built + validated a bank-statement transaction classifier using PARTICULARS/description text only (NOT relying on any pre-existing category column, since most real statements don't have one) -- 98.7% accuracy validated against ground truth on a real 394-transaction account. Real failure modes found and documented: fund-house name variants (KotakMutua vs Mutual) needed broadening the match pattern; self-transfers via own name at another bank needed name-matching; family/friend transfers need a one-time user-provided name registry (can't be inferred); false positives occur when a name appears in unrelated transaction memo text (a travel booking that happened to mention a spouse's name).
- 2026-08-07: Scoped the "Financial Events" vision precisely: FD/RD lifecycle, Loan EMI/prepayment, Investment cash-flow, and Insurance premium payments are ALL fully computable from bank statement data alone. Capital gains is NOT -- bank data shows money moved to a broker/AMC but never which security/quantity/price, so FIFO gain computation still needs the broker/CAMS source at least once; bank data's real value there is flagging that a sale event happened (so nothing gets missed), not replacing the source document. Next build: Debt & Loan Tracker (roadmap item, and the most bank-derivable piece of this vision) using the validated classifier. FD/RD tracker and Investment cash-flow ledger queued after.
- 2026-08-09: Built Portfolio Tracker (`/portfolio/`) -- the "next major phase" item and the last unbuilt piece of the original 8-pillar list. Holdings across all 4 broker/demat accounts (Axis Direct, Tradejini, Angel One, Vested-US), performance tracking (cost basis vs current value, per holding and aggregate), asset allocation view (by asset type and by account), manual USD->INR rate for folding Vested-US into INR aggregates, and a Net Worth Investments-feed export (`{category,label,value,asOf}[]` contract, plus a paste-ready-lines button since Net Worth's own Import doesn't yet consume this generic shape). Three things deliberately NOT resolved by guessing, per explicit instruction: (1) live price data -- Yahoo/NSE/Google Finance still CORS-blocked from a zero-backend browser, a paid Twelve Data-style API is still the only viable option and the user hasn't picked/paid for one, so Current Price stays user-entered only; (2) the earlier "dark-terminal, Twelve Data, technical indicators" Portfolio Tracker referenced in past notes remains unlocated (same ambiguity `networth/PROGRESS.md` already flagged) -- built fresh against this repo's real light/dark toggle design instead of imitating an unseen file; (3) the user's 5+ years of historical portfolio data in Google Drive has not been reconciled against this data model -- this session had no Drive access, so the accounts/holdings/fx shape is a first design based on the roadmap's stated scope, not yet validated against real trade history. See `portfolio/PROGRESS.md` for full detail on all three gaps and what's deliberately deferred (capital-gains export, holding-period tax classification, corporate actions).
- 2026-08-09: Closed Portfolio Tracker's live-price gap (item 1 above) per explicit user direction to build two layered tiers rather than pick one. **Tier 1 (no setup)**: `fetchQuoteYahoo(symbol)` calls Yahoo Finance's public chart endpoint (`query1.finance.yahoo.com`, falling back to `query2`) directly from the browser, reading `chart.result[0].meta.regularMarketPrice`. **Tier 2 (optional, bring-your-own-key)**: `fetchQuoteTwelveData(symbol, exchange, apiKey)` reuses the exact safe request/parse pattern from the earlier Portfolio Tracker prototype located in the user's Drive this session; key stored in its own localStorage key (`portfolio_livekey_v1`), never in the exported JSON, never hardcoded. Both are small isolated per-provider functions behind one `fetchLivePrice(h)` orchestrator so a future third provider (explicitly anticipated by the user) is a contained addition. Scoped to Stock/Equity/ETF holdings only -- Mutual Fund and other types stay manual, visibly marked rather than silently skipped, since fund NAVs need AMFI scheme codes this session had no basis to guess at. INR holdings get a `.NS` Yahoo suffix / `exchange=NSE` Twelve Data param; Vested-US holdings use the plain ticker; a failed fetch of any kind (CORS, HTTP error, malformed/negative/missing price) never overwrites the existing manually-entered price, and always shows a clear per-row status rather than failing silently. Refresh-all is staggered ~350ms apart. **What's confirmed vs. not**: Tier 2, the scoping/symbol logic, the fallback order, staggering, the never-overwrite-on-failure guarantee, and the UI were all verified with a real headless-Chromium (Playwright) test suite (34 checks) with `fetch` mocked at the network boundary, plus a visual check in both themes. Tier 1's actual behavior against Yahoo's live endpoint in a real browser is **still unverified by anyone** -- this build environment's own sandbox proxy blocks outbound network to arbitrary hosts (confirmed via a failed `curl` to `query1.finance.yahoo.com` returning a 403 from the sandbox, not from Yahoo), so real-world CORS/rate-limit behavior can only be confirmed once the user tries it on the live deployed site. See `portfolio/PROGRESS.md`'s 2026-08-09 "Live price feed built" entry for full detail.
- 2026-08-09: Built the Synthesis Layer's **first pass** (`/synthesis/`) -- roadmap item 5 above, moved from "not started" to a real first build. Confirmed the key architecture fact first (same-origin GitHub Pages deploy means every module's localStorage key is already directly readable from any page on the site -- no export/import handshake needed for a read-only view), then read each source module's actual current data shape from its own file rather than trusting a paraphrase (Net Worth's `{categories:{...}, liabilities:{...}, snapshots:[...]}`, Goals' `{goals:[...]}` with a `projectGoal()` function copied verbatim to stay in lockstep, Portfolio's `{accounts, holdings, fx}` with its own `computeHoldingMetrics`/`toINR` logic reused, Loans' `{loans:[...]}` -- confirmed it does NOT store a debt-free date field, only enough to derive one via its own `amortizationSummary()` amortization formula, reused verbatim -- and Insurance's `{policies:[...], annualIncome, dependents, existingLoans}`). Scoped deliberately to what's genuinely computable today rather than the full aspirational wishlist in this file's "Synthesis Layer" section: net worth + trend, per-goal progress/on-track status, portfolio value/gain/allocation, debt outstanding + EMI + projected debt-free date, and insurance cover-vs-income adequacy -- this maps directly onto the Life Confidence pillar's item 8 ("annual financial health report card"). Explicitly left out, and why: what-if fund-switch/capital-gains tax modeling (needs Portfolio's sold-position/realized-gains tracking, which doesn't exist -- Portfolio only tracks open holdings), and the overall tax-reduction synthesis across ITRGenie + Portfolio + What-If Planner (same blocker). The insurance-adequacy income figure was deliberately NOT reverse-engineered from ITRGenie's `itr_advisor_profile_v1` (scattered per-tax-module, not a single clean number) -- Synthesis instead has its own manual income input stored in its own `synthesis_data_v1` key, with a one-time convenience prefill from Insurance Tracker's own already-real `annualIncome` field if set (never re-read after that, `insurance_data_v1` itself never written). Verified strictly read-only against every source module with a real headless-Chromium (Playwright) suite (29 checks): byte-for-byte before/after comparison of every source module's localStorage value confirmed no writes ever happen to `networth_data_v1`/`goals_data_v1`/`portfolio_data_v1`/`loans_data_v1`/`insurance_data_v1`, even immediately after the income-prefill read; partial-data (3 of 5 modules seeded), full-data, and fully-empty scenarios all rendered correctly with clear per-section "no data yet, add it in [Module]" guidance rather than a crash or a misleading zero; mobile (375px) and desktop (1280px), both themes, verified no sub-13px text and no horizontal scroll (two CSS-specificity bugs found and fixed during this pass, where a mobile media-query override was silently losing to a more specific base-CSS selector). See `synthesis/PROGRESS.md` for full detail.
- 2026-08-10: Fixed Portfolio Tracker's document import per real user feedback naming it the weakest part of the app. (1) Real Excel (.xlsx/.xls) import via self-hosted SheetJS with fuzzy column detection (header aliasing + ISIN-pattern fallback) and a mapping-preview-before-commit UI -- the old file upload silently mis-read binary broker exports as plain text. (2) New capability: password-protected CAS (NSDL/CDSL demat statement) PDF import via self-hosted PDF.js, real inline password-unlock UI (PDF.js's actual `onPassword` callback, not a stub), ISIN-anchored text parsing kept in one isolated/easy-to-revise function since it's UNVERIFIED against a real CAS (no real file/password was available this session -- password mechanics and Excel fuzzy-matching WERE verified for real, against a genuinely encrypted test PDF and a realistic messy-header test spreadsheet). Because a CAS has no cost-basis data, imported holdings get Buy Price left genuinely blank rather than a `marketValue/qty` figure mislabeled as buy price -- surfaced directly in the import UI, not just docs. Found and fixed a related real correctness bug while building this: the gain/loss math previously treated a missing buy price as a cost basis of 0, which would have shown a CAS-imported holding's full current value as fake "gain" -- now `null`-aware throughout (`computeHoldingMetrics`, `computePortfolio`, the top stat tile, the by-account table), with holdings missing a Buy Price explicitly flagged and excluded from Invested/Gain-Loss totals rather than silently miscounted. See `portfolio/PROGRESS.md`'s 2026-08-10 entry for the full verified/unverified breakdown.
- 2026-08-10: Built Portfolio Tracker's sold/realized capital-gains tracking -- item 4's explicitly stated prerequisite ("Portfolio currently has no sell/capital-gains workflow... that would need to be built as part of this item, not assumed to already exist"). A guided "Record a sale" form (full or partial, against any open holding, qty-validated against what's actually held) creates a sold-lot record and either removes the holding (full sale) or reduces its qty in place (partial sale). ST/LT classification is copied verbatim from `itrgenie/index.html`'s `holdingPeriodDays()`/`computeRowGain()` (not re-derived, not referenced cross-module, per this repo's self-containment convention) -- confirmed by test to preserve the exact real-world Sec 2(42A) boundary correction already baked into ITRGenie: a holding sold on exactly 365 days is Short-Term, not Long-Term (364/365/366-day boundary cases all verified). A sold lot from a CAS-imported holding with no Buy Price on file shows an honest "unknown gain/unclassified" state (`{gain:null, term:null}`, matching ITRGenie's own `computeRowGain()`'s exact null-both-fields behavior) rather than a fabricated cost-basis-of-zero gain, with the Buy Price/Buy Date fixable inline directly in the new Realized Gains table. The Realized Gains view shows raw STCG/LTCG totals only -- explicitly, in the UI copy itself, NOT a tax computation (no Sec 112A exemption, no slab rates, no loss carry-forward -- that authority stays with ITRGenie). The capital-gains feed export (`{symbol, buydate, selldate, buyprice, sellprice, qty, assetType}[]`, the contract already documented below) was built only after actually reading ITRGenie's `CapitalGainsEquityModule`/`CapitalGainsMFModule` paste-parsers, not assumed -- the paste-ready-lines button matches the Equity module's real `Stock, Qty, BuyDate, BuyPrice, SellDate, SellPrice` format field-for-field; Mutual Fund sold lots are explicitly NOT auto-mapped into the MF module's different format (`Scheme, 112A-or-112, RedemptionDate, Cost, Gain, TDS`) since that needs a Sec 112A/112 classification this module has no basis to know. Verified with 40 real headless-Chromium (Playwright) checks: full/partial sale mechanics, the 364/365/366-day ST/LT boundary, the CAS-no-cost-basis honest-unknown path, oversell-quantity validation, the exact feed contract shape/values, mobile (375px) rendering, and a full regression pass confirming nothing about existing holdings/live-price/FX/dedup functionality broke. Deliberately NOT built in this pass, and stated as the real next step for item 4: the what-if fund-switch simulation UI itself (joining this data with ITRGenie's tax-rate/exemption logic) -- see `portfolio/PROGRESS.md`'s 2026-08-10 "Sold/realized capital-gains tracking" entry and this file's updated item 4 above for full detail.
- 2026-08-10: Built Portfolio Tracker's "Simulate a sale" what-if tax calculator -- item 4's last remaining piece, now DONE. Given a hypothetical qty/sell-price/sell-date on any open domestic (INR) Stock/ETF/Equity/Other holding, applies ITRGenie's actual verified rates (re-read directly from `itrgenie/index.html` ~line 4802-4818, not assumed): STCG (Sec 111A) flat 20%; LTCG (Sec 112A) flat 12.5% on the amount above a ₹1,25,000-per-financial-year POOLED exemption -- computed as a real marginal-tax calculation against "how much Sec 112A LTCG has this person already realized this FY" (summed from Portfolio's own tracked sold lots via a new `getFinancialYearRange()`/`isDateInFY()` Indian-FY helper, shown explicitly and fully editable/overridable since it can only see sales tracked in this module). Two deliberate exclusions, each honestly explained in-UI rather than producing a wrong number: Mutual Fund holdings (a real MF redemption gain needs an actual CAS/CAMS statement a hypothetical sale doesn't have, mirroring `CapitalGainsMFModule`'s own design) and foreign-currency (Vested-US/non-INR) holdings -- the latter found while re-reading ITRGenie's tax code beyond the cited line range, since `ForeignAssetsModule`'s use in the main computation puts foreign LTCG in a separate no-exemption Sec 112 bucket and foreign STCG at the person's income slab rate, not this simulator's domestic Sec 111A/112A rates. Purely computational (never creates a sold lot or mutates a holding, confirmed by test: `data.holdings`/`data.soldLots` byte-identical before/after). Verified with 29 tax-logic checks + 14 regression/mobile checks (real headless Chromium, system clock frozen to 2026-08-10 for deterministic FY math) -- including hand-traced exemption-pooling scenarios (a prior ₹1,00,000 Sec-112A LTCG this FY correctly reduces headroom to ₹25,000, not a fresh ₹1,25,000; prior gains already over ₹1,25,000 correctly leave a new sale fully taxed; a sold lot from a different FY, and the exact March-31-vs-April-1 boundary, are correctly excluded/included). See `portfolio/PROGRESS.md`'s 2026-08-10 "What-if fund-switch tax simulator" entry for full detail, including the foreign-asset holding-period threshold flagged as unverified (ITRGenie's own `ForeignAssetsModule` takes STCG/LTCG as direct manual entry, so there was no computed threshold to read/verify -- this simulator sidesteps the question by excluding foreign holdings from computation entirely rather than guessing).

## The Synthesis Layer — what Financial OS is actually for
Every module so far has been built to work standalone. The real value, stated
explicitly by the user 2026-08-07, is what emerges once they're joined:

**Not just tracking — answering, over a 2-3 year horizon:**
- Am I progressing toward each goal, and by how much (Goals + Net Worth + Portfolio)
- What's my net worth, right now and trending over time (Net Worth + all sources)
- Is my insurance actually sufficient for my family, not just "do I have a policy" (Insurance + income + dependents)
- How is my portfolio performing, and what's my real asset allocation (Portfolio + Net Worth)
- What-if: switching Fund A to Fund B — what's the tax cost of that switch specifically (Portfolio + ITRGenie's capital gains logic)
- How much capital gains tax is coming this year, and what's legally reducible within the rules (Portfolio + ITRGenie + What-If Planner)
- Overall: how can total tax be reduced, synthesized across everything, not just what ITRGenie sees in isolation

This is why every module writes to a shared, predictable data shape
(see Cross-module data contracts above) — the payoff isn't any one module,
it's this synthesis layer becoming buildable once enough modules exist with
real, consistent data flowing between them.

## Reprioritization, 2026-08-07
User's own framing: "the IT part... looks smaller in the whole picture."
ITRGenie is mature (27 modules) and correctly scoped to tax filing --
**Portfolio is the next major phase**, not incremental Financial Events
modules. Debt & Loan Tracker (just shipped) is the last "smaller" module
before this shift.

**Resource available for the Portfolio build**: user has 5+ years of
historical IT/financial data already in Google Drive -- to be used both
for building the Portfolio module's logic AND as real test data, same
approach that made ITRGenie's real-document reconciliation valuable rather
than theoretical. Next session should locate and inventory this historical
data before designing the Portfolio module's data model.

## Updated module sequence
1. ~~ITRGenie~~ -- done, mature, 27 modules
2. ~~Goals, Net Worth, Insurance, Debt & Loan~~ -- done, smaller modules
3. **Portfolio -- built 2026-08-09 (`/portfolio/`), gaps still open.**
   Holdings across all 4 broker/demat accounts (Axis Direct, Tradejini,
   Angel One, Vested-US), performance tracking (gain/loss vs cost basis, per
   holding and aggregate), asset allocation view (by asset type and by
   account), and a Net Worth Investments-category feed export
   (`{category,label,value,asOf}[]` + a paste-ready-lines convenience
   button). As of 2026-08-09, also a two-tier live price feed for
   Stock/Equity/ETF holdings -- Yahoo Finance with zero setup (Tier 1,
   real-browser CORS behavior still unverified from this build environment)
   plus an optional bring-your-own-key Twelve Data integration (Tier 2,
   verified with a mocked-fetch headless-browser test suite); Mutual Fund
   stays manual-only. **Still not done, deliberately**: reconciliation
   against the user's 5+ years of historical Drive data (this build had no
   Drive access -- see `portfolio/PROGRESS.md`); Goals' tagged-investments
   still isn't pulling from here. The old "dark-terminal, Twelve Data,
   technical indicators" Portfolio Tracker referenced in past notes remains
   unlocated -- this module was built fresh against this repo's real design
   system instead of guessing at that file.
4. What-if fund-switch tax modeling -- needs Portfolio's holding-level data
   (cost basis, holding period) joined with ITRGenie's capital gains logic.
   **The stated prerequisite is now built (2026-08-10): Portfolio has a
   real sell/capital-gains workflow** -- a guided "Record a sale" form
   against any open holding (full or partial), ST/LT classification ported
   verbatim from ITRGenie's own `holdingPeriodDays()`/`computeRowGain()`
   (same Sec 2(42A) boundary: exactly 365 days held is Short-Term, not
   Long-Term), a "Realized gains" view (STCG/LTCG totals, raw facts only --
   no Section 112A exemption/slab-rate/loss-carry-forward math, that stays
   ITRGenie's domain), and a capital-gains feed export matching the
   `{symbol, buydate, selldate, buyprice, sellprice, qty, assetType}[]`
   contract below (JSON + paste-ready lines checked against ITRGenie's
   actual Capital Gains -- Equity module paste parser, not assumed). See
   `portfolio/PROGRESS.md`'s 2026-08-10 entry for full detail.
   **This item is now DONE (2026-08-10): the "Simulate a sale" what-if tax
   calculator is live in `portfolio/index.html`**, right after Realized
   gains. Given a hypothetical qty/sell-price/sell-date on any open Stock/
   ETF/Equity/Other holding (default sell price = the holding's live/last-
   known Current Price, default date = today, both editable), it applies
   ITRGenie's actual verified rates -- STCG (Sec 111A) flat 20%, LTCG
   (Sec 112A) flat 12.5% on the amount above a ₹1,25,000-per-financial-year
   POOLED exemption (not per-transaction) -- computing the marginal tax by
   summing this FY's already-realized Sec-112A LTCG from Portfolio's own
   tracked sold lots (shown explicitly, fully editable/overridable, since
   it can't see sales made elsewhere). Scoped to domestic (INR) Stock/ETF/
   Equity/Other only: Mutual Fund holdings show an honest exclusion
   (a hypothetical sale has no real CAS/CAMS redemption statement to derive
   a gain from, mirroring `CapitalGainsMFModule`'s own design) rather than a
   computed figure, and -- found while re-verifying ITRGenie's tax code
   directly rather than assuming the task's stated scope was complete --
   foreign-currency (Vested-US/non-INR) holdings are excluded too, since
   ITRGenie's own computation puts foreign LTCG in a *separate* Sec 112
   bucket (12.5%, no pooled exemption) and foreign STCG at the person's
   income slab rate, not the domestic Sec 111A/112A rates this simulator
   models. Purely computational -- never creates a sold lot or mutates a
   holding, verified by test. Explicitly out of scope, stated in-UI:
   surcharge/cess/slab interaction (ITRGenie's job), loss set-off ordering
   (ITRGenie's Loss Set-off module), and evaluating what the sale proceeds
   would be switched into (an optional free-text note only, nothing
   computed about a destination). See `portfolio/PROGRESS.md`'s 2026-08-10
   entry for full detail and hand-traced verification numbers for the
   exemption-pooling logic specifically -- the part most likely to have a
   subtle bug if the pooling math weren't exactly right.
5. **The Synthesis Layer -- first pass built 2026-08-09 (`/synthesis/`).**
   Read-only cross-module view: net worth + trend, per-goal progress,
   portfolio value/gain/allocation, debt outstanding + projected debt-free
   date, insurance cover-vs-income adequacy. Scoped to the "annual
   financial health report card" (Life Confidence pillar item 8 below), the
   part of this wishlist genuinely computable from data that already
   exists -- not the full list below. **Still not done, deliberately**: the
   overall tax-reduction synthesis (joining what-if-sale results, Loss
   Set-off, and the rest of ITRGenie's return-level computation into one
   cross-module view). Item 4's own prerequisite (Portfolio sold-position/
   realized-gains tracking) and the what-if sale tax simulator itself are
   now both built (2026-08-10, see item 4 above and `portfolio/PROGRESS.md`)
   -- this Synthesis page just hasn't been extended to surface that
   simulator's output yet, which is a distinct future piece of work, not a
   blocked prerequisite anymore. **Extended 2026-08-11** with a Financial
   independence card (Life Confidence pillar item 2, see that item above)
   -- the first Life Confidence item built directly into Synthesis rather
   than another module, since it genuinely needs data from multiple
   modules (Net Worth/Portfolio for assets, Goals for both contributions
   and the Emergency-fund expenses figure) joined in one place. See
   `synthesis/PROGRESS.md` for full scope
   and the income-figure design decision.
- 2026-08-10: Built the Life Confidence pillar's item 1, **Emergency fund
  adequacy check**, in `goals/index.html` -- the first item built from this
  pillar, now that Portfolio, Synthesis, and item 4 (what-if tax modeling)
  all exist per this section's own sequencing note. Deliberately scoped as
  a sub-flow inside the existing "Emergency fund" goal category rather than
  an auto-computed figure, after confirming Net Worth's data model has no
  monthly-expenses field and no liquidity classification (its "Investments"
  category bundles genuinely liquid FDs/liquid funds with retirement-locked
  EPF/PPF) -- an auto-derived number would have silently misrepresented
  locked money as available cash, exactly the "fabricated confidence"
  failure mode this app exists to avoid. Two new manual inputs (monthly
  essential expenses, months-of-coverage-wanted -- 6-12 range, defaulting
  to 9 given this app's own seafarer/contract-income context rather than
  the generic 6-month minimum) produce a recommended target
  (expenses × months, "Use as target" button fills the goal's real target
  field only on explicit click) and the actual adequacy number -- months of
  expenses currently covered, computed from the goal's own existing
  tagged-investments total (no new liquidity classification invented) --
  shown prominently with red/amber/green tiering and an explicit warning
  against tagging retirement-locked money (EPF/PPF) here even if it appears
  elsewhere in Net Worth/Portfolio. Small additive touch to Synthesis's
  Goals card surfaces the same months-covered figure for Emergency-fund
  goals specifically. Verified with 30 real headless-Chromium (Playwright)
  checks including a hand-traced example (₹50,000/mo expenses, ₹2,10,000
  tagged → 4.2 of 9 months covered, gold/"Building" tier; recommended
  target ₹4,50,000) and full regression of the module's existing
  inflation/risk-profile calculator and Synthesis's Goals card for other
  goal categories. Found and flagged, not fixed (out of scope for this
  task): Synthesis's own `projectGoal()` copy still uses the pre-2026-08-10
  ordinary-annuity SIP formula, not the annuity-due fix Goals switched to
  earlier the same day -- a real drift between the two modules' projected
  (not current) values, worth a dedicated future fix. See
  `goals/PROGRESS.md` and `synthesis/PROGRESS.md`'s 2026-08-10 entries.
- 2026-08-11: Built the Life Confidence pillar's item 2, **Financial
  independence date**, in `synthesis/index.html` -- a new card + overview
  tile computing the date projected investable assets cross an FI target
  (25x annual expenses / 4% safe-withdrawal-rate default, editable).
  Designed explicitly around two dependency risks: Net Worth's Investments
  category and Portfolio Tracker could hold the same holdings twice (no
  live sync between them, confirmed by reading `networth/index.html`), so
  the card uses an explicit assets-source picker (Portfolio / Net Worth /
  manual) rather than summing; and no general "monthly expenses" figure
  exists anywhere in the app except inside an Emergency-fund goal, so that
  goal's `efMonthlyExpenses` (built 2026-08-10) is offered as a labeled,
  overridable suggestion rather than a silently-reused figure. Reuses the
  annuity-due SIP math `goals/index.html` was fixed to use on 2026-08-10
  (a fresh function solving for the crossing date, not touching
  Synthesis's own separate, still-stale `projectGoal()` copy used by the
  Goals card -- fixing that drift stayed explicitly out of scope). Verified
  with 43 real headless-Chromium (Playwright) checks including a full
  hand-traced example. See `synthesis/PROGRESS.md`'s 2026-08-11 entry and
  this file's updated Life Confidence pillar item 2 above for full detail.
- 2026-12-01: Fixed the drift flagged in the 2026-08-10/08-11 entries above --
  `synthesis/index.html`'s own `projectGoal()` copy (used by its Goals card)
  had never been updated to match `goals/index.html`'s 2026-08-10
  annuity-due SIP fix, so Synthesis's Goals card could disagree with Goals
  itself on a goal's projected value and on-track verdict. Read Goals'
  actual current `projectGoal()` first, then copied its corrected annuity
  factor line verbatim (a minimal, targeted fix -- only the SIP-convention
  line changed, matching the documented scope of the drift). Hand-traced
  verification against both live modules confirmed an exact match
  (₹3,91,591 projected value for the same goal in both), and a constructed
  boundary case confirmed the fix actually flips a real On track/Behind
  disagreement, not just a rounding difference. The Financial independence
  card's `monthsToReachTarget()` (built 2026-08-11, already annuity-due) is
  a fully independent function and confirmed unaffected (byte-identical
  output before/after). A separate, previously-undocumented drift was found
  during this same read-through and deliberately NOT folded into this fix
  (different root cause -- target computation, not SIP math): this file's
  `projectGoal()` still doesn't run inflation-mode goals through Goals'
  `effectiveTarget()` -- flagged in `synthesis/PROGRESS.md`'s Known gaps for
  a future session.
- 2026-12-01, same day: Built the Life Confidence pillar's item 3,
  **Income-shock stress test**, in `synthesis/index.html`. See the updated
  Life Confidence pillar item 3 below for full detail and
  `synthesis/PROGRESS.md`'s 2026-12-01 entry for the hand-traced
  verification and full test matrix.

## Life Confidence — a 9th pillar (added 2026-08-07)
Everything so far tracks and computes. This pillar exists for a different
purpose: answering "will I actually be okay," which is what turns a pile of
correct numbers into peace of mind. Ranked by leverage, same convention as
the original 8-pillar list.

1. **Emergency fund adequacy check — DONE (2026-08-10, `/goals/`).** Built as
   a guided sub-flow inside the existing "Emergency fund" goal category
   (not a new auto-computed figure — Net Worth has no liquidity
   classification, so deriving one automatically would have silently
   counted retirement-locked EPF/PPF as available cash). Two new manual
   inputs (monthly essential expenses, months of coverage wanted — a
   6-12 slider/presets defaulting to 9, not the generic 6-month minimum,
   given this app's own seafarer/contract-income context) produce a
   recommended target (expenses × months, fill-on-click only, never
   silent) and the real adequacy number — months of expenses currently
   covered, from the goal's own tagged-investments total — shown with a
   calm red/amber/green tiering. Explicit in-UI warning against tagging
   retirement-locked money here. Surfaced additively on Synthesis's Goals
   card too. See `goals/PROGRESS.md` and `synthesis/PROGRESS.md`'s
   2026-08-10 entries for full detail and hand-traced verification.
2. **Financial independence date — DONE (2026-08-11, `/synthesis/`).** A new
   "Financial independence" card + overview tile, built around the same two
   dependency risks flagged when this item was scoped: (1) Net Worth's
   Investments category is manual-entry-only with no live Portfolio sync,
   so the same holdings could be double-counted if both are kept up to
   date — the card never sums them, it's an explicit `<select>`
   ("Portfolio Tracker's tracked value" / "Net Worth's Investments category
   total" / "Manual entry"), each option showing its live figure, with the
   chosen source always labeled next to the result; (2) no general
   "monthly expenses" figure exists anywhere in this app except inside an
   Emergency-fund goal (built 2026-08-10) — that goal's `efMonthlyExpenses`
   one-time-prefills this card's own expenses field, explicitly labeled as
   sourced from that specific goal with a note that it's essential-spend
   only (a full FI/retirement budget may run higher), and stays fully
   editable; with no such goal, it's a fresh manual entry with the same
   "self-reported, no other source" framing the Emergency Fund calculator
   itself uses. All other inputs (monthly investment — suggested from
   Goals' summed `monthlyContribution`; expected return — the same
   Conservative/Balanced/Aggressive presets `goals/index.html` defines;
   the 25×-annual-expenses/4%-safe-withdrawal-rate FI multiple) are
   likewise editable defaults, never silently assumed. The projection
   itself (`monthsToReachTarget()`) uses the SAME annuity-due SIP
   convention `goals/index.html`'s `projectGoal()` was fixed to on
   2026-08-10, solved in reverse (given a rate/contribution, find the
   month FV crosses a target) — a fresh function, deliberately not
   reusing/fixing Synthesis's own separate (still-stale, pre-annuity-due)
   `projectGoal()` copy used by the Goals card, since fixing that drift
   was out of scope for this task's own regression requirement. Verified
   with 43 real headless-Chromium (Playwright) checks including a full
   hand-traced example (₹20,00,000 assets, ₹50,000/mo, 8.5% return,
   ₹60,000/mo expenses, 25× multiple → ₹1,80,00,000 target → ≈143.66
   months → **11 Aug 2038** from an 11 Aug 2026 run, matched exactly by
   the app), no-double-counting checks on the source switch, honest
   "not reachable"/"enter expenses"/"already there" states for missing or
   extreme inputs, mobile (375px, one pre-existing sub-13px `.field label`
   gap found and fixed sitewide in this file), both themes, and a full
   regression pass confirming Net Worth/Portfolio/Goals/Debt/Insurance
   cards are unchanged. See `synthesis/PROGRESS.md`'s 2026-08-11 entry for
   full detail, including the still-open `projectGoal()` drift this task
   deliberately did not touch.
3. **Income-shock stress test — DONE (2026-12-01, `/synthesis/`).** New card +
   overview tile: "next contract delayed N months" (1/3/6-month presets, no
   default assumed, plus free entry) modeled against fixed obligations read
   live from three other modules — EMI from active loans (`loans_data_v1`,
   `amortizationSummary().outstanding>0`, reusing the Debt card's own
   function), planned SIP/goal contributions (`goals_data_v1`, the same
   `goalsMonthlyTotal` the FI card already reads), and insurance premiums
   (`insurance_data_v1`'s `premium` field, confirmed by reading
   `insurance/index.html` to be an ANNUAL figure, ÷12 here with that
   assumption disclosed in-UI, not silently treated as monthly or as zero).
   Covered by an explicit buffer-source picker — Emergency Fund goal's
   tagged investments (summed across every such goal, not just the first)
   or manual entry — deliberately NOT offering Net Worth or Portfolio as a
   buffer source even as an opt-in, since both can include retirement-locked
   or already-double-counted money, the same risk already designed around
   for the FI and Concentration cards. Verdict tiering (`efTier()`) is
   copied verbatim from Goals' own Emergency Fund Adequacy calculator
   (<3 months = Low, <scenario length = Building, ≥scenario length =
   Adequate) rather than inventing a second scheme. Every obligation line
   states what's included/excluded rather than silently defaulting to zero
   (no loans tracked vs. loans tracked with no EMI vs. policies tracked with
   no premium entered are three distinct honest messages). Verified with
   real headless-Chromium (Playwright) including a full hand-traced example
   (₹28,000 EMI + ₹12,000 SIP + ₹2,000 premium-equivalent = ₹42,000/mo
   obligations, ₹2,10,000 EF buffer, 3-month gap → "5.0 of 3 months
   covered," Adequate, ₹84,000 left over), a shortfall case, multiple-EF-
   goal summing, read-only guarantee against all 3 source keys, mobile/both
   themes, and full regression of every other card. See
   `synthesis/PROGRESS.md`'s 2026-12-01 entry for full detail.
4. **Retirement/pension corpus projection** — "at current savings rate,
   retiring at age X, will I have enough." Seafarer PF/pension rules are
   specific, not generic EPF -- needs real research before building (same
   flag as in the original 8-pillar Retirement item).
5. **Family resilience / estate planning** — nominee correctness across every
   account (easy to miss during months at sea), will status, and a single
   "what would my family need to know" reference. The existing Jagoinvestor
   Master Document in Drive is a real starting point to digitize, not a
   from-scratch build.
6. **Children's education cost projection** — inflation-adjusted specifically
   (education costs outpace general CPI); a goal that doesn't account for
   this quietly falls short without anyone noticing until too late.
7. **NRI/FEMA compliance tracking** — repatriation limits, PIS account
   rules; easy to unknowingly breach, expensive to fix after the fact.
8. **Annual financial health report card** — a once-a-year small set of
   indicators (net worth trend, goal progress %, insurance adequacy,
   debt-free date) so progress is *felt*, not just theoretically trackable
   in modules that otherwise go unopened.
9. **Household view (optional)** — combined view with spouse's separate
   investments/PAN, with her own consent, for a truer picture than an
   artificially narrower single-person one.

Sequencing note: none of these block Portfolio (the current next phase) --
they're the layer that comes after Portfolio + Synthesis Layer exist, since
several (financial independence date, health report card) need real
cross-module data flowing before they can compute anything meaningful rather
than show a placeholder.

## Desktop/Python app started (2026-08-07)
User has Python installed on Mac, ready to begin the installable-app phase.
Architecture decided: core-logic/UI separation FIRST, before any wrapper --
`desktop/core/` is pure Python with zero UI dependency, so cloud deployment
later means wrapping the same functions in an API, not rewriting them.

**Cross-platform reality check, decided:**
- Windows + Mac: `pywebview` wraps the EXISTING itrgenie HTML/JS almost
  unchanged (renders via native WebKit/WebView2), Python only handles what
  JS can't (file system, OCR, encrypted-file decrypt). Reuses ~90% of what's
  already built. Packaged via PyInstaller into .exe / .app.
- Android/iPhone: staying on the GitHub Pages web version (already works),
  optionally add a PWA manifest for home-screen install feel. True native
  mobile packaging (Buildozer for Android, App Store for iOS) is a distinct,
  much larger future project -- iOS specifically has no sideload path,
  requires Apple Developer Program + review. Not started, not blocking.
- AI-agent access: clarified as two separate things -- Claude continuing to
  build the codebase (already happening via chat+GitHub) vs. an in-app AI
  feature (separate, optional, future, needs network + API key toggle).
- Cloud: deferred, but the core/UI separation done now is specifically what
  makes it non-disruptive later.

**Built this session:**
- `desktop/core/models.py` -- dataclasses mirroring the JS profile object
- `desktop/core/residency.py` -- first ported module (residency calculator,
  RNOR logic, holding-period-days helper with the 365-day boundary fix
  preserved from JS source comments)
- `desktop/tests/test_residency.py` -- 4 tests, verified against REAL data
  from this session (the actual FY2025-26 voyage: 160 days in India, NRI)
- `desktop/README.md` -- documents the porting convention for future sessions

**Next**: continue porting remaining 26 modules in JS order sequence, then
SQLite storage layer, then the pywebview wrapper itself.

## Portfolio Tracker UX overhaul in response to real usage (2026-08-09)
Real phone-use feedback came in the same day Portfolio Tracker was built, and
it was blunt: the "no-setup" live feed (Yahoo, Tier 1) actually failed for
the user, mobile fonts were uncomfortably small, adding a holding via a
single comma-separated paste line was genuinely hard on a phone keyboard,
and the page led with paragraphs instead of the holdings/P&L a portfolio
tracker exists to show. All four fixed in one pass (see
`portfolio/PROGRESS.md`'s matching dated entry for the full breakdown):
Stooq added as a second free/no-key live-price attempt with failure messages
that now link directly to the confirmed-working fix (Twelve Data) instead of
leaving an opaque error; a real mobile font/layout baseline added (tables
become stacked cards under 760px, verified via Playwright at a 375×812
viewport — no horizontal scroll, no sub-13px text); a guided "Add a holding"
form built as the primary entry path (producing the identical holding object
shape the existing paste-parser produces, so nothing downstream changed),
with the original paste/CSV flow kept but collapsed as "bulk add/advanced";
and the page reordered to lead with a bold value/gain-loss summary and the
holdings table, pushing Accounts/FX/Live-settings/Known-gaps down or into
collapsed `<details>`. No data model or cross-module contract changed — this
is flagged here (rather than left to the module's own PROGRESS.md alone)
because it's a concrete example of the "build against real usage, not just
spec" loop this roadmap depends on, and because the live-price tier list
(now three tiers) is referenced from this file's pillar table above.
