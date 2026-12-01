# Synthesis — Progress

## What this is
The cross-module insights view described in `MASTER_ROADMAP.md`'s "Synthesis
Layer" section — one page that reads every other module's own localStorage
data (same-origin, no export/import handshake needed) and joins it into a
single picture: net worth + trend, goal progress, portfolio performance, the
debt picture, insurance adequacy, and (as of 2026-08-11) a Financial
independence projection. It is **strictly read-only** against every other
module: it only ever calls `localStorage.getItem()` on `networth_data_v1`,
`goals_data_v1`, `portfolio_data_v1`, `loans_data_v1`, `insurance_data_v1`
— never `setItem()`. It owns a small amount of data itself, stored in its
own `synthesis_data_v1` key: an annual income figure (insurance adequacy
check) and, since 2026-08-11, the Financial independence card's own
assumption inputs.

Same visual system as every other module (shared CSS variables, IBM Plex
Mono + Source Serif 4, gold/rust/green accents, seal mark, shared
`itrgenie_theme` toggle) — built and reviewed against the visual-design
skill's usability bar (numbers before explanation, mobile type floor,
no-horizontal-scroll layouts) from the start, not as a later fix.

## Built (2026-08-09)

**Scope — deliberately the "annual financial health report card" from the
Life Confidence pillar (item 8), not the full aspirational Synthesis Layer
wishlist**, because that's what's genuinely computable from data that
already exists in this app today:
- **Net worth**: current total (computed live from Net Worth's entered
  categories/liabilities, not just the last saved snapshot) + trend delta
  and a sparkline if 2+ snapshots exist, + the same category breakdown bar
  Net Worth's own dashboard shows.
- **Goal progress**: per-goal progress bar, on-track/behind status, and an
  aggregate "N of M goals on track" — uses `projectGoal()` copied verbatim
  from `goals/index.html` (same PV-growth + FV-of-annuity math), not a
  reimplementation that could silently drift from what Goals itself shows.
- **Portfolio performance**: current value, cost basis, gain/loss (₹ and
  %), and asset-type allocation breakdown — uses the same
  `computeHoldingMetrics`/`toINR` logic as `portfolio/index.html` (own
  accounts/fx per the read `portfolio_data_v1` object, not assumed).
- **Debt/loan picture**: total outstanding, total EMI/month, and a
  projected debt-free date. Loans doesn't store a debt-free date field
  directly (confirmed by reading `loans/index.html` before assuming) — it
  computes months-to-payoff via a standard amortization formula
  (`amortizationSummary()`); that function is reused verbatim here, and the
  overall debt-free date is the *latest* projected payoff across all loans
  that have enough info (rate + EMI) to project. Loans missing rate/EMI are
  flagged as "Can't project" per-loan and noted in the aggregate stat rather
  than silently excluded from the total outstanding figure.
- **Insurance adequacy**: total policy count, total term life cover, and
  cover-vs-income multiple against the usual 10x floor.

## The income-figure question (explicit design decision)
A true adequacy check needs an annual income figure. Per explicit
instruction, this was **not** reverse-engineered from ITRGenie's
`itr_advisor_profile_v1` — that shape is scattered per-tax-module, not a
single clean number, and guessing at extracting one would violate this
project's "real data over guesses" rule.

Instead: Synthesis has its own manual income input, stored in its own
`synthesis_data_v1` key (`{annualIncome}`), fully independent of every
other module's data. As a one-time convenience, if Synthesis has never had
a value entered *and* Insurance Tracker already has a real user-entered
`annualIncome` (Insurance already asks for this itself, for its own
mis-selling/adequacy checks), Synthesis prefills its own field from that
value once — clearly labeled "Pulled from your Insurance Tracker entry —
edit here if it's changed" — then saves it into its own key and never reads
`insurance_data_v1.annualIncome` again. `insurance_data_v1` itself is never
written to. This uses real, already-entered data instead of asking the user
to retype a number they already gave the app once, while still keeping the
figure fully owned and editable within Synthesis, as instructed.

## What's deliberately NOT in this first pass, and why
- **What-if fund-switch / capital gains tax modeling** (roadmap items 6-7
  in the Synthesis wishlist) — needs Portfolio's *sold*-position (realized
  gains) tracking joined with ITRGenie's capital gains logic. Portfolio
  currently only tracks open holdings; there is no sell/capital-gains
  workflow yet (confirmed in `portfolio/index.html` and
  `MASTER_ROADMAP.md`'s "Updated module sequence" item 4). Building this
  properly means building that Portfolio feature first, not guessing at a
  parallel data shape here.
- **"How is my portfolio performing" + "true asset allocation" beyond what's
  shown** — covered by the Portfolio performance section above; nothing
  deeper (e.g. account-level allocation, historical performance over time)
  was in scope for this pass.
- **Overall tax-reduction synthesis across ITRGenie + Portfolio +
  What-If Planner** — same blocker as capital gains above, plus this needs
  the What-If Planner's own logic wired in, which is a separate future item.
- **Income-shock stress test, retirement corpus projection, family
  resilience/estate planning, children's education cost projection,
  NRI/FEMA compliance, household view** — later items in the Life
  Confidence pillar list (`MASTER_ROADMAP.md`), not this pass's scope.
  None of them are blocked by anything built here; they're simply
  separate, larger builds. (Financial independence date — pillar item 2 —
  was originally listed here too; it's now built, see the 2026-08-11 entry
  below.)

## Tested (2026-08-09)
Real headless-Chromium (Playwright) suite, 29 checks, run against the actual
module files (not mocks) via a local static server:
- **Partial-data path**: seeded realistic data into `networth_data_v1`,
  `goals_data_v1`, `portfolio_data_v1` only (left `loans_data_v1` and
  `insurance_data_v1` unset). Verified: correct net worth total/trend/
  breakdown, correct goal on-track/behind counts and per-goal progress bars
  (including a goal with no target date showing "No target set" rather than
  a false status), correct portfolio value/gain/allocation math (hand-
  checked against the seeded holdings and FX rate), and clear "no data yet"
  empty states with working links for the two unset modules — no crash, no
  misleading zero.
- **Full-data path**: added `loans_data_v1` (one fully-specified loan, one
  missing rate/EMI) and `insurance_data_v1` (two policies + an
  `annualIncome`). Verified debt-free date computed correctly (hand-checked
  against the amortization formula), the under-specified loan correctly
  shown as "Can't project" instead of silently omitted, the income field
  correctly prefilled from Insurance's own `annualIncome`, and the adequacy
  verdict computed correctly against the 10x floor.
- **Read-only guarantee**: compared `localStorage` for every source key
  byte-for-byte before and after page load, after editing the income field,
  and confirmed `loans_data_v1`/`insurance_data_v1` are never created when
  absent and never mutated when present (including immediately after being
  read for the income prefill) — this module truly never writes to another
  module's key.
- **Fully-empty state**: no source module data at all — verified all five
  section empty-states render with working "Add in [Module]" links, no JS
  errors.
- **Mobile usability**: 375×812 viewport, verified no text renders below
  13px anywhere in normal reading flow (found and fixed two CSS-specificity
  bugs during testing where a mobile media-query override was being beaten
  by a more specific base-CSS selector — `.stat-label` and `.card-sub` were
  silently staying at their desktop size on phone width until fixed) and no
  horizontal scroll.
- Both themes (light/dark) checked at both viewports; zero console/page
  errors across all passes.

## Path chosen
`/synthesis/` — added as a live card to the root `index.html` module list.

## Updated (2026-08-10) — Emergency fund coverage line on the Goals card
Small, additive touch alongside `goals/index.html`'s new Emergency fund adequacy calculator (see
`goals/PROGRESS.md`'s 2026-08-10 entry, and `MASTER_ROADMAP.md`'s Life Confidence pillar item 1).
For any goal with `category === 'Emergency fund'` that has a nonzero `efMonthlyExpenses` entered,
`renderGoalsCard()`'s per-goal row now shows one extra line — "Emergency fund: 4.2 of 9 months
covered" — computed as `proj.currentValue / efMonthlyExpenses` (reusing the same tagged-
investments total already computed for that goal's normal progress bar, against
`efMonthsWanted||9`), with the same red-under-3 / gold-building / green-adequate tier coloring
`goals/index.html` uses. Every other goal category, and an Emergency-fund goal with no expenses
entered yet, renders exactly as before (line is simply omitted, not a placeholder/zero). This is
the one figure from the Life Confidence pillar's "peace of mind" framing worth surfacing on the
cross-module dashboard specifically, not buried inside Goals — kept deliberately small (one new
helper function, one new line in the existing row template), not a restructure of the card.

Verified via real headless-Chromium (Playwright): seeded `goals_data_v1` with one Emergency-fund
goal (₹50,000/mo expenses, ₹2,10,000 tagged, 9 months wanted) and one unrelated Retirement goal —
confirmed the coverage line reads exactly "Emergency fund: 4.2 of 9 months covered" and appears
exactly once (not duplicated onto the other goal).

**Found, not fixed, flagged for a future session**: this file's own `projectGoal()` (line ~276)
is a verbatim-at-the-time copy of `goals/index.html`'s function, but `goals/index.html` switched
its SIP math to the annuity-due convention on 2026-08-10 (earlier the same day) and this copy
was not updated to match — so Synthesis's per-goal "projected value"/on-track verdict can now
disagree slightly with what Goals itself shows for goals with a monthly contribution. The
months-covered figure added here is unaffected (it only uses `currentValue`, which didn't
change), but the drift is real and worth a dedicated small fix in a future session — out of
scope for this task since it's unrelated to the emergency fund work and the task's own
instruction was not to restructure this card wholesale.

## Built (2026-08-11) — Financial independence card (Life Confidence pillar item 2)
The "one combined projection across debts, investments, and goals: the date work becomes
optional" item from `MASTER_ROADMAP.md`'s Life Confidence pillar. New card + overview tile in
`synthesis/index.html`; own data lives in `synthesis_data_v1.fi` (own key, same as the existing
income figure — never written into another module's key).

**Two dependency risks designed around up front, not discovered late:**
- **Double-counting between Net Worth and Portfolio.** Net Worth's `categories.investments` is
  manual-entry-only (no live sync from Portfolio), so a user could have the same holdings entered
  in both places. The card never sums Portfolio's tracked value + Net Worth's Investments total —
  it's a `<select>` the user picks explicitly ("Portfolio Tracker's tracked value" / "Net Worth's
  Investments category total" / "Manual entry"), each option showing its live figure inline, with
  the chosen source's label always shown next to the "Investable assets now" stat tile. Options
  with no data are `disabled` rather than hidden, so the choice itself stays visible. If a
  previously-picked source loses its data (e.g. holdings deleted), `effectiveAssetsSource()`
  falls back safely (portfolio → net worth → manual) rather than silently computing from stale
  zero data.
- **No general "monthly expenses" figure exists anywhere except inside an Emergency-fund goal.**
  If a goal has `category === 'Emergency fund'` and a real `efMonthlyExpenses` (built 2026-08-10),
  that value one-time-prefills this card's own `fi.monthlyExpenses` field — labeled explicitly
  ("From your '[goal name]' goal's essential-expenses figure... That's essential spend only... a
  realistic full retirement/FI budget may run higher"), with a "use this" link to re-pull the
  live figure later, and the field stays fully editable/overridable afterward. If no such goal
  exists, the field is a fresh manual entry with the same "self-reported, no other source"
  framing the Emergency Fund calculator itself uses — no fabricated figure.

**Inputs, all visible/editable, none silently assumed** (stored in `synthesis_data_v1.fi =
{assetsSource, manualAssets, monthlyInvestment, expectedReturn, monthlyExpenses, multiple}`):
- Investable assets source (above).
- Monthly investment — one-time-prefilled from the sum of Goals' own `monthlyContribution`
  values, labeled "From your tracked goals' planned contributions... not a full income/savings-
  rate figure," with a "use this" re-sync link; fully editable.
- Expected return — the SAME `RISK_PROFILES` preset list `goals/index.html` defines (Conservative
  6.5% / Balanced 8.5% / Aggressive 11.5%), copied verbatim into this file (not referenced cross-
  file, per this app's self-containment convention) so presses fill the field without locking it,
  exactly like Goals' own SIP calculator.
- Monthly expenses target (above).
- FI multiple (withdrawal-rate assumption) — editable, defaults to 25 (the standard "4% safe
  withdrawal rate" rule of thumb), with its known limitations disclosed directly in-UI: sourced
  from research on ~30-year retirement horizons against US market data, sequence-of-returns risk
  not modeled, and it doesn't specifically account for this app's own irregular/contract-based
  income context.

**The projection**: a NEW function, `monthsToReachTarget()`, using the same annuity-due SIP
convention `goals/index.html`'s `projectGoal()` was fixed to use on 2026-08-10 (each month's
contribution compounds as if invested at the start of that month) — solved in reverse (given a
monthly rate/contribution, find the month count until FV first crosses a target, rather than FV
at a fixed date), since "when do I become FI" is the inverse question `projectGoal()` answers.
Deliberately NOT calling into or fixing this same file's own `projectGoal()` (used by the Goals
card above) — that copy is still the pre-2026-08-10 stale ordinary-annuity formula (flagged in
this file's 2026-08-10 entry below), and fixing it was explicitly out of scope for this task per
its own regression requirement that the Goals/Net Worth/Portfolio/Debt/Insurance cards must not
change. `monthsToReachTarget()` is a fresh, independent calculation instead, so the FI projection
can be correct without touching another card's numbers. The stale-`projectGoal()` drift remains a
real, still-open item for a dedicated future session.

**Hand-traced verification example**: current assets ₹20,00,000 (from a seeded Portfolio holding),
monthly investment ₹50,000 (from a seeded goal's `monthlyContribution`), 8.5% expected return,
₹60,000/month expenses (from a seeded Emergency-fund goal's `efMonthlyExpenses`), 25× multiple →
FI target ₹1,80,00,000. By hand: `B = pmt·(1+r)/r ≈ 71,08,824`, `A = current + B ≈ 91,08,824`,
`months = ln((target+B)/A) / ln(1+r) ≈ 143.66` months (≈11.97 years) → `addMonths(today, round(143.66)=144)`
= **11 Aug 2038** from a run dated 11 Aug 2026. The app matched this exactly in a real headless-
Chromium check.

**Tested** with a real headless-Chromium (Playwright) suite (43 checks): the hand-traced example
above matched exactly; switching the assets-source `<select>` between portfolio/net-worth/manual
recomputes the projection correctly and never sums two sources (explicitly checked that
20L+5L=25L never appears); the Emergency-fund-sourced expense suggestion is labeled and
overridable, and its absence produces the honest "self-reported, no other source" copy instead of
a silent default; a zero-return + zero-contribution + zero-asset scenario renders "Not reachable
with current assumptions" rather than a fabricated date, in both the card and the overview tile;
an already-sufficient-assets scenario renders "You're already there"; a fully-empty-app scenario
renders the honest "enter your monthly expenses" prompt, not a bare/undefined date; mobile
(375×812) with no text under 13px anywhere in the card and no horizontal scroll (one real gap
found and fixed here: `.field label`'s existing mobile CSS was 12.5px sitewide in this file,
below the visual-design skill's floor — bumped to 13.5px, which also fixes the pre-existing
Insurance-card income label at that size); light and dark themes; and a full regression pass
confirming Net Worth, Portfolio, Goals, Debt & Loan, and Insurance cards render identically to
before (byte-level localStorage read-only guarantee re-verified: `goals_data_v1`/
`portfolio_data_v1`/`networth_data_v1` untouched after all FI-card interaction, including source
switches and manual overrides).

**Known gap carried forward, not introduced here**: this file's `projectGoal()` (used only by the
Goals card) is still the pre-2026-08-10 ordinary-annuity formula, not the annuity-due fix Goals
itself uses — see the 2026-08-10 entry below. The new FI math above sidesteps this by not reusing
that function at all.

## Updated (2026-08-11, reviewer fix) — negative expected-return bug in `monthsToReachTarget()`
`financial-os-reviewer` audited commit 38d4b6e (the Financial independence card above) and found one
real bug in `monthsToReachTarget()`: it branched on `if(monthlyRate<=0)` and always used a linear,
growth-free approximation (`(target-current)/pmt`) in that branch — correct only for exactly `r===0`,
but silently wrong for a genuinely negative `expectedReturn`. Nothing in the UI stops a user from
typing a negative return (the "Expected return" field is free-text `%`, no `min` attribute). For the
reviewer's exact repro (current ₹10,00,000, ₹20,000/month, target ₹1,80,00,000, -5% expected return),
the app previously reported a confident "850 months → 11 Jun 2097" — a fabricated headline number for
a scenario where, under true negative compounding, the target is never reached at all (contributions
asymptote toward a finite ceiling below the target). Exactly the "confidently wrong headline number"
failure mode this whole feature exists to prevent.

**Why the obvious fix (just widen the r>0 closed form to cover r<0) doesn't work**: the closed-form
inversion (`B = pmt*(1+r)/r`, `A = current+B`, solve via `ln((target+B)/A)/ln(1+r)`) relies on `A<=0`
as its only "not reachable" guard. For negative r, `B` isn't small — it's `pmt*(1+r)/(-r)`, which is
the *actual finite ceiling* the balance asymptotes toward, and for small `|r|` this ceiling is huge, so
`A = current - ceiling` goes deeply negative even when the target is well below that ceiling and *is*
genuinely reachable in a few years. Verified by hand-simulation: widening the closed form to `r<0`
wrongly reported "not reachable" for a -0.1%/year case that direct month-by-month simulation shows
reaches its target in ~54 months. This isn't just floating-point cancellation for tiny `|r|` — the
`A<=0` check is simply the wrong reachability condition once `r` is negative.

**Fix applied** (a hybrid of the reviewer's two suggested approaches, chosen to be both correct and
zero-risk to the already-verified r>0 path): `monthlyRate===0` and `monthlyRate>0` are now separate,
untouched branches (byte-identical logic/output to before — re-verified against the documented
₹20,00,000/₹50,000/8.5%/₹60,000/25× → 11 Aug 2038 example, which still matches exactly). A NEW
`monthlyRate<0` branch was added that:
1. Returns "not reachable" immediately if there's no contribution (`pmt<=0`) — with no growth and no
   contribution, and `currentValue<target` already established above, the balance can only shrink.
2. Computes the true finite ceiling `L = pmt*(1+r)/(-r)` the balance asymptotes toward as months→∞
   (proven algebraically: `(1+r)^n → 0` since `0<1+r<1` for `-1<r<0`) and returns "not reachable"
   immediately, mathematically (not just "not found within a search window"), if `target>=L`.
3. Otherwise (target below the ceiling, so a crossing is mathematically guaranteed to exist),
   bisects over the SAME forward annuity-due FV formula used everywhere else in this app
   (`current*(1+r)^n + pmt*(1+r)*((1+r)^n-1)/r`, evaluated directly via `Math.pow` rather than
   rearranged into the cancellation-prone `A*(1+r)^n - B` form), capped at 1200 months (100 years) as
   an outer safety bound in case a target sits absurdly close to the ceiling.

**Verified — independent ground-truth simulation, not just trusting the new code**: wrote a standalone
month-by-month simulator (`FV(n) = (FV(n-1)+pmt)*(1+r)`, the same annuity-due recursion, evaluated as a
literal loop with no closed-form shortcuts at all) and cross-checked it against the fixed function
across a matrix of cases before touching the app file:
- Reviewer's exact -5%/year case (₹10,00,000 / ₹20,000/mo / ₹1,80,00,000 target): both the simulator
  (out to a 1000-year cap) and the fixed function agree — never reached. No confident date.
- -0.1%/year edge case (constructed with a smaller gap so it's genuinely reachable — ₹1,70,00,000 /
  ₹20,000/mo / ₹1,80,00,000 target): simulator crosses at month 54; fixed function returns 53.94
  (rounds to 54) — matches. Also checked -0.01%/year and -0.0001%/year on the same inputs: both
  correctly reachable (~50-51 months), confirming the fix isn't just accidentally right at one rate.
- Positive-rate regression, byte-for-byte: the documented 8.5%/₹20,00,000/₹50,000/₹1,80,00,000 example
  still returns exactly `143.65591010201672` months (same float, to the last digit, as before the fix)
  — the r>0 branch was never touched.
- `monthlyRate===0` (typed literally "0"): unaffected, still the exact pre-existing linear formula
  (400 months for a hand-picked gap/pmt pair, checked against `(target-current)/pmt` by hand).
- Checked the adjacent edge the reviewer flagged as worth double-checking (a rate that rounds to
  effectively zero from floating point vs literal `0`): `expectedReturn/12/100` for an input of `"0"`
  or `"-0"` produces exactly `0`/`-0` in JS, and `-0===0` is `true` in JS while `-0<0` is `false`, so
  both land in the untouched `monthlyRate===0` branch correctly — no adjacent fragility found. Tiny
  *positive* rates were already reviewer-confirmed solid and are untouched by this fix (still the r>0
  branch).

**Real headless-Chromium (Playwright) suite, seeding `synthesis_data_v1.fi` directly** (own module's
data, not another module's — no cross-module writes involved in testing): confirmed in a real browser,
not just node math —
- -5%/year case → verdict is "Not reachable with current assumptions" (no date at all), matching the
  ground-truth simulation.
- -0.1%/year case (₹1,70,00,000/₹20,000/₹1,80,00,000 target) → verdict is a concrete date ("11 Feb
  2031", 54 months from today 2026-08-11), NOT "not reachable" — confirms the fix is granular, not a
  blanket "all negative rates unreachable" shortcut.
- Full regression, all re-run in-browser and all still exactly correct: the documented ₹20,00,000/
  ₹50,000/8.5%/₹60,000/25× example → "11 Aug 2038" (today is 2026-08-11, so this is the exact same
  ~144-month projection as the original build); zero-return/zero-contribution/zero-asset → "Not
  reachable with current assumptions"; already-sufficient-assets → "You're already there"; the
  assets-source picker (portfolio/net worth/manual) still never sums two sources (checked a seeded
  portfolio holding worth ₹20,00,000 alongside a seeded Net Worth Investments row worth ₹5,00,000 —
  switching the source selector shows one or the other, never ₹25,00,000); the Emergency-fund
  expense-sourcing hint and its "use this" sync link still populate the monthly-expenses field
  correctly. Zero console/page errors across every run.
- Also spot-checked mobile (375×812) and both themes for the FI card and Emergency-fund sync flow
  specifically — no new sub-13px text introduced by this change. **Found, not fixed (pre-existing,
  unrelated to this fix, confirmed via `git stash` that it predates this change)**: a generic `.tag`
  element (used for "No target set" on the Goals card, loan-type tags on the Debt card, and the
  income-adequacy tag on the Insurance card) renders at 12px on mobile, below this app's 13px floor —
  out of scope for this bug fix, worth a small dedicated pass in a future session.

No UI copy changes were needed — the existing "Not reachable with current assumptions" honest message
(already used for the zero-input case) now also correctly covers genuinely-unreachable negative-return
scenarios, and the existing date-rendering path now correctly covers reachable negative-return
scenarios. Only `monthsToReachTarget()` itself changed; nothing else in `synthesis/index.html` was
touched.

## Built (2026-08-11, same day) — Concentration check card (whole-net-worth level)
Extends the "Diversification check" pattern Portfolio Tracker got earlier this session one level
up. Portfolio's own concentration card only sees Portfolio's tracked holdings — it can't see
property, business, foreign assets, or "other" assets, all of which live only in Net Worth. This
new card in `synthesis/index.html` fills that gap, since Synthesis is the one place that already
reads Net Worth's full category breakdown (via `computeNetWorthTotals()`, built 2026-08-09 for the
Net Worth card) — exactly the "insights that need data from multiple places" scope this module was
built for. Reuses that same function rather than re-deriving totals in a second place.

**Double-counting risk designed around up front** (same risk already identified and designed
around for the Financial independence card, 2026-08-11 earlier entry): Net Worth's `investments`
category is manual-entry-only, with no live sync from Portfolio Tracker. This card never adds
Net Worth's investments total to Portfolio's tracked value — it only ever uses Net Worth's OWN
category totals against Net Worth's OWN total-assets figure. It's scoped entirely to "how is net
worth itself split across its own categories," not an attempt to merge Portfolio and Net Worth
into one combined number.

**Two independent, threshold-based, descriptive-only signals** (own `computeNWConcentration()`
and `renderConcentrationCard()`, `synthesis/index.html`):

1. **Category dominance** — flags when one Net Worth category (Investments / Foreign assets /
   Real estate-property / Business / Other) holds **≥70%** of total assets, with at least 2
   categories having nonzero value (a single-category-only data-entry state reads "100%" by
   construction, not as a real signal — same gating principle as Portfolio's own "≥3 holdings
   before evaluating top-2%" gate). Example wording (corrected 2026-08-11, see the fix entry below):
   "72% of your total tracked assets is in Real estate / property — if that category's value fell,
   or became hard to access, there isn't much else behind your total."
   - **Threshold reasoning, worked through explicitly rather than reused from Portfolio's 50%**:
     Portfolio's top-2-holdings check uses 50% ("half your value in two names") — that number does
     NOT carry over unchanged here, because an individual holding and a net-worth *category* carry
     different risk shapes. Portfolio's 50% applies across potentially dozens of freely-choosable
     individual positions — even a modestly diversified portfolio of 5-10 holdings comfortably
     clears well under 50% in its top 2, so crossing that line really does reflect a choice to
     concentrate. Net worth has only ~5 broad categories, and for an ordinary household one of them
     — typically Property — is *expected* to be large: a primary residence commonly represents
     30-60%+ of household net worth for years, especially before investments have compounded for
     decades. That's a normal structural feature of how a balance sheet builds (buy a house, then
     build investments), not itself a warning sign the way "half your portfolio is two stocks" is.
     Applying Portfolio's 50% line at the category level would flag most ordinary net-worth
     profiles as "concentrated" and cry wolf, undermining the one signal this check exists to give.
     The real risk this check is trying to name is narrower: "if THIS category's value fell
     sharply, or became temporarily inaccessible, is there meaningfully anything else backing my
     net worth?" — a genuine concern only once one category is overwhelmingly dominant, roughly
     three-quarters or more of the total, past which there genuinely isn't a second leg to stand
     on. 70% was picked for that reason: high enough that an ordinary "my house is my biggest
     asset" profile at, say, 45-55% doesn't trip it, but still catches real cases (matches this
     feature's own motivating example of 72% in property).
2. **Liquidity mix** — descriptive only, no red/amber/green verdict, framed the same way the
   Emergency Fund Adequacy calculator (`goals/index.html`, built 2026-08-10) frames its own
   liquidity caveat: "true liquid coverage, not 'some savings somewhere.'" Investments + Other are
   shown as "typically liquid/accessible"; Property + Business as "typically illiquid." Foreign
   assets are deliberately shown as a *third, unclassified* figure — that category could be a
   foreign brokerage/ETF holding (liquid) or overseas property (illiquid), and Net Worth's data
   model doesn't ask which, so guessing either way would violate this project's "real data over
   guesses" rule.
   - **Why framed as an upper bound, not a precise figure**: Net Worth's own `investments` category
     label (confirmed by reading `networth/index.html` directly) is "Investments (equity, MF, FD,
     PPF, EPF)" — it bundles genuinely liquid holdings (FDs, liquid funds, direct equity) together
     with retirement-locked money (EPF/PPF) in one number. This is the exact same limitation
     `goals/PROGRESS.md`'s 2026-08-10 Emergency Fund Adequacy entry already documents as the reason
     that feature needed a manual liquidity judgment instead of an auto-derived one — "its
     'Investments' category bundles genuinely liquid FDs/liquid funds together with
     retirement-locked EPF/PPF." So the real accessible share of net worth is likely *lower* than
     the "typically liquid" figure this card shows, never higher — stated explicitly in-card
     ("Treat 'typically liquid' as an upper bound, not a precise figure...") rather than implying
     more precision than the underlying category data supports.

Placed in the "Net worth & investments" section, directly after the existing Net Worth card and
before the Portfolio card — it's a Net-Worth-scoped signal, computed from the same data the Net
Worth card right above it already shows.

**Tested with real headless-Chromium** (`@sparticuz/chromium` + `playwright-core`, same route used
earlier this session — direct browser-download CDN isn't reachable from this build environment),
43 checks, seeding `networth_data_v1` (and, for the mobile/regression pass, all other module keys)
directly and driving the real page:
- **Concentrated scenario** (property 80% of a 3-category net worth): flag fires with the correct
  computed percentage.
- **Task's own worked example** (72% property, 24% liquid, 72% illiquid, 4% foreign, ₹1,00,00,000
  total): every figure hand-checked and matched exactly; the "not classified either way" foreign
  line and the "upper bound, not precise" caveat both render.
- **Genuinely diversified scenario** (5 categories, largest at 37.5%): "No concentration flags
  right now" renders, no `.notice.warn` element present — confirmed no false positive.
- **Single-category-only data state**: honest "reflects what's been entered, not genuine
  concentration yet" message, explicitly NOT the green "no flags" message either (a claim of "no
  concentration" wouldn't be honestly meaningful with only one category ever entered) and NOT a red
  flag (100% via incomplete entry isn't a real signal) — a distinct third message.
- **Fully empty Net Worth data**: honest "No net worth data yet" empty state with a working "Add in
  Net Worth Dashboard →" link, no crash.
- **Net-worth-exists-but-zero-assets state** (only a liability entered, no asset rows): honest "No
  positive asset value entered yet" message rather than a divide-by-zero or fabricated 0%/NaN%.
- **Mobile (375×812), both themes**: 0 text nodes under 13px anywhere in the card, no horizontal
  scroll, the 72% flag still renders correctly at mobile width; full regression pass confirmed the
  Net Worth, Portfolio, Goals, Debt & loan, Insurance, and Financial independence cards all still
  render correctly alongside the new card in both themes.
- **Read-only guarantee**: `networth_data_v1` compared byte-for-byte before/after a full page
  reload with this card rendering real (non-empty) data — untouched, confirming this addition never
  writes to Net Worth's key (this card, like the rest of Synthesis, only ever calls
  `localStorage.getItem()` on other modules' keys).
- Zero console/page errors across every scenario.

No new data storage — this card is pure computation from `networth_data_v1`, already read by the
existing Net Worth card; nothing new was added to `synthesis_data_v1`.

### Fix (2026-08-11, same day) — reviewer-found mislabeled denominator
`financial-os-reviewer` independently re-verified this card and confirmed the arithmetic, 70%
threshold boundary, ≥2-category gate, double-counting avoidance, and read-only guarantee all
correct — but found one real safety gap: the category-dominance copy said "**X% of your net
worth**" while the underlying math is `category value ÷ total ASSETS`, not `÷ (assets -
liabilities)`. The sibling Net Worth card right above shows Net Worth, Total Assets, and Total
Liabilities as three distinct numbers — this new card was the one place in the feature that
conflated assets and net worth. For anyone with real liabilities (a mortgage being the single most
common, and arguably the exact scenario this card exists to catch — a mortgaged house is the
textbook "one category dominates" case), the stated percentage was attached to the wrong
denominator's name. Reviewer's fixtures: ₹1cr assets / ₹60L home loan (real net worth ₹40L) showed
"72% of your net worth is in Real estate" when property (₹72L) is actually 180% of the real ₹40L
net worth; a ₹90L assets / ₹85L loan case (real net worth ₹5L) showed "89% of your net worth,"
understating a far more alarming real exposure; a negative-net-worth household still got told a
positive percentage "of your net worth" — nonsensical once net worth is negative.

Root cause: none of the original 43 test scenarios combined a nonzero liability with nonzero
assets before evaluating the concentration flag — the one liability-only fixture tested
short-circuited before the concentration math ran.

Fixed by rewording the two affected strings (and the no-flag case's phrasing) to name what's
actually measured — "of your total tracked assets," matching how Portfolio's own Diversification
check already phrases the same kind of ratio ("of your INR-convertible holdings"), never "net
worth" or "portfolio." `computeNWConcentration()`'s math is untouched — this was a labeling fix,
not a calculation fix. Also added an explicit caveat to the flagged (warning) case specifically,
since that's where the assets-vs-net-worth gap matters most: "This is a share of assets, not net
worth — if you're carrying meaningful liabilities against this category, e.g. a mortgage, your real
exposure relative to your net worth is higher than this percentage."

Verified directly: re-ran the reviewer's exact fixture shape (property + a home loan) and confirmed
the card now reads "of your total tracked assets" with the liability caveat visible, not "of your
net worth."

## Known gaps
- This page reads `localStorage` once at load time, not reactively — if you
  add data in another module in a different tab, use the "↻ Refresh"
  button (or reload) to see it reflected here. No `storage` event listener
  was added since this is a simple read-once dashboard, not a live sync
  tool; revisit if that friction turns out to matter in practice.
- No export/import on this page — nothing to back up, since it owns no
  data of consequence beyond the income figure and the FI assumptions
  (all trivially re-enterable).
- Debt-free date is only as accurate as Loans' own amortization formula,
  which (per `loans/index.html`'s own comment) doesn't re-amortize after
  prepayments — an approximation, not a schedule.
- ~~The FI projection assumes a roughly steady monthly investment and return
  — disclosed in-UI — and doesn't model an income-shock scenario (delayed
  contracts, lump-sum gaps). That's a separate, later Life Confidence
  pillar item ("Income-shock stress test"), not built here.~~ **Built
  2026-12-01** — see the dated entry below. The FI card itself still doesn't
  model it (by design, scoped separately), but the new Income-shock stress
  test card now answers this question directly.
- ~~A generic `.tag` element (Goals card's "No target set", Debt card's loan-type tags, Insurance
  card's income-adequacy tag) renders at 12px on mobile — below this app's 13px floor.~~ **Fixed
  2026-08-11** in the app-wide font-size/contrast/consistency pass (see dated entry below) — `.tag`
  is now 13px in both the desktop base rule and the mobile override.
- ~~`projectGoal()` in this file (used only by the Goals card) is still the
  pre-2026-08-10 stale ordinary-annuity formula — a real, known drift from
  `goals/index.html`'s own annuity-due fix, carried forward again from the
  2026-08-10 entry above.~~ **Fixed 2026-12-01** — see the dated entry below
  for the before/after and hand-traced verification against Goals itself.
- ~~`projectGoal()` in this file computes `target` as the raw `+goal.targetAmount||0`, unlike
  `goals/index.html`'s own `projectGoal()`, which runs it through `effectiveTarget(goal)` — a
  goal in "calculate from today's cost" mode (`costMode==='inflate'`, using `presentCost` +
  `inflationRate` instead of a directly-entered `targetAmount`) gets `target=0` here, understating
  its real inflation-adjusted target and excluding it from the Goals card's on-track/behind count
  (the `withDate` filter also gates on raw `targetAmount`).~~ **Fixed 2026-12-01** — see the dated
  entry below for the before/after and hand-traced verification against Goals itself.

## Design invariants (same as every module)
- Zero external dependencies, works offline once loaded.
- Shared theme key with the rest of the app: `itrgenie_theme`.
- Own data storage key: `synthesis_data_v1` — the manual income figure
  plus, as of 2026-08-11, the `fi` sub-object (assets-source choice,
  manual-assets override, monthly investment, expected return, monthly
  expenses, FI multiple) — never writes to any other module's key.
- Guided single-field form for the one piece of manual entry (annual
  income), consistent with how Insurance Tracker's own context fields work
  — no paste/CSV needed for a single scalar value.

## Updated 2026-08-11 — App-wide font-size/contrast/consistency pass
Direct, blunt user feedback: font sizing hard to see "in places," color scheme needs
improvement, across the whole app — flagged repeatedly this session (including this file's own
"Known gaps" list, twice) and deferred as out-of-scope until now. This pass closes both of this
file's own dangling `.tag` gap entries (see the struck-through bullet above) and does the same
fix everywhere else in the app.

**17 sub-13px `font-size` declarations raised to 13px** (full grep sweep, not just the
already-flagged `.tag`): `.brand .sub` 11px→13px, `.panel-header .eyebrow` 11px→13px,
`.card .card-sub` 12px→13px, `.field label` 11px→13px, `.notice` 12.5px→13px, `.btn` 12px→13px,
`.btn.small` 11px→13px, `.stat-tile .stat-label` 11px→13px, `.stat-tile .stat-note` 11.5px→13px,
`.helptext` 12.5px→13px, `.breakdown-bar .seg` 10px→13px, `.legend .item` 12px→13px, `.tag`
10px→13px (desktop) and 12px→13px (the mobile override — the specific gap this file's own Known
gaps list had flagged twice), `.item-row-sub` 12px→13px, plus the mobile-only `.panel-header
.eyebrow` 11.5px→13px and `.brand .sub` 12px→13px overrides.

**Cross-module consistency**: `--bg/--panel/--panel-2/--line/--text/--muted/--gold/--gold-dim/
--green/--rust` hex values (both themes) diffed byte-for-byte against every other module —
already identical here, no drift found.

**Contrast**: `--muted` against `--bg`/`--panel`/`--panel-2` computed (not eyeballed) — 6.5–7.4:1
dark, 4.9–5.7:1 light (this file's `--panel-2` case is the tightest margin of any module at
4.91:1, still clears WCAG AA's 4.5:1 by a real margin). No change needed.

**Tested with real headless-Chromium (Playwright)**: full DOM text-node sweep at 375px and
1280px, both themes, on initial load (empty-state, since this page has no data of its own — it
reads every other module's `localStorage`) — 0 nodes under 13px, 0 console errors. No JS logic
touched, CSS values only, so the read-only cross-module rendering this page depends on is
unaffected.


### Fix (2026-10-29) — unguarded localStorage calls could blank the whole page in restrictive contexts
`applyTheme()`'s init call (`applyTheme(localStorage.getItem(THEME_KEY) || 'dark')`) ran at
top-level script load, before the initial render, with no try/catch. In any context where
`localStorage` throws instead of just being empty (sandboxed iframes, some embedded previews,
Safari private browsing in certain configurations) this was an uncaught exception that halted the
whole script before the first render ever ran — the page loaded, but the dashboard/rail never
painted. The existing read-path (`loadData`/`loadProfile`) was already safely wrapped; the
theme-init call and `saveData`/`saveProfile` were not. Reproduced live: with `localStorage` made to
throw on access, the unfixed file rendered 0 content; fixed, it renders fully (confirmed via
Playwright, rail/content populated, 0 page errors). Fix: wrapped every remaining unguarded
`localStorage.getItem`/`setItem` call in try/catch, defaulting to 'dark' theme / silent no-op save
on failure — no behavior change for a normal browser, where this never throws.

Files touched: `/home/user/Financial-OS/synthesis/index.html`.

## Fix (2026-12-01) — `projectGoal()` drift fixed: Goals card now agrees with Goals itself
Closes the known, documented drift carried forward since 2026-08-10 (see the struck-through "Known
gaps" entry above and `MASTER_ROADMAP.md`'s 2026-08-10/08-11 status log entries): this file's own
`projectGoal()` copy (used only by the Goals card) was still the pre-2026-08-10 ordinary-annuity
SIP formula, while `goals/index.html`'s own `projectGoal()` switched to the annuity-due convention
(each month's contribution compounds as if invested at the START of that month) on 2026-08-10. The
practical effect: for any goal with a nonzero `monthlyContribution`, Synthesis's Goals card could
show a different projected value — and, at the margin, a different On track/Behind verdict — than
Goals itself, for the exact same goal.

**Fix**: read `goals/index.html`'s actual current `projectGoal()` first (not guessed at), then
copied its corrected annuity factor line verbatim into this file's copy —
`annuityFactor = monthlyRate>0 ? ((growthFactor-1)/monthlyRate) * (1+monthlyRate) : monthsLeft`,
replacing the old `fvContrib = monthlyRate>0 ? pmt * ((growthFactor-1)/monthlyRate) : pmt*monthsLeft`.
Deliberately a minimal, targeted fix — only the SIP-convention line changed, matching the
documented scope of the drift; `target`/`monthsLeft` computation in this file's copy is untouched
(see the new "Known gaps" entry above flagging a separate, different drift found during this same
read-through — `goals/index.html`'s `projectGoal()` runs `target` through `effectiveTarget()` for
inflation-adjusted goals, this file's copy still doesn't — left unfixed as a distinct issue, not
folded into this fix).

**Hand-traced verification, both modules, same goal inputs** (`monthlyContribution: ₹15,000`,
`assumedReturn: 8%`, `targetDate` 24 months out, `currentValue: 0`): `growthFactor =
(1.0066667)^24 ≈ 1.1728879`. Old (buggy, ordinary-annuity) `fvContrib = 15000 ×
((growthFactor-1)/monthlyRate) ≈ ₹3,88,998`. New (correct, annuity-due) `fvContrib = 15000 ×
((growthFactor-1)/monthlyRate) × (1+monthlyRate) ≈ ₹3,91,591`. Confirmed live in both real
headless-Chromium pages: Goals module's own "Projected value at target date" line reads
**₹3,91,591**; Synthesis's `projectGoal()` called directly in-browser on the identical goal object
returns `projectedValue: 391591.1654...` → rounds to the same **₹3,91,591**. Exact match.

**Confirmed the bug was real, not just a rounding-level difference**: constructed a second case
with `targetAmount: ₹3,90,000` — a value that sits strictly between the old buggy result
(₹3,88,998, which would read as "Behind") and the new correct result (₹3,91,591, "On track") for
the identical goal. Before this fix, Synthesis's Goals card would have shown this goal as
**Behind** while Goals itself (already correct since 2026-08-10) showed **On track** — exactly the
"confidently wrong, disagreeing-with-the-source-module" failure mode this fix exists to close.
After the fix, both modules render the **On track** tag for this goal, confirmed live in real
headless-Chromium (Playwright) against both `goals/index.html` and `synthesis/index.html`, 0
console errors in either.

**Confirmed unaffected, as expected**: the Financial independence card's `monthsToReachTarget()` is
a fully independent function that never calls `projectGoal()` (deliberately, per the 2026-08-11
entry above) — re-ran the documented FI hand-traced example
(`current ₹20,00,000, pmt ₹50,000/mo, 8.5%, target ₹1,80,00,000`) directly in-browser after this fix
and got the byte-identical `143.65591010201672` months as before, confirming zero impact. The
Emergency-fund coverage line on the Goals card (`Emergency fund: 4.2 of 9 months covered`, built
2026-08-10) is also unaffected — it only uses `proj.currentValue` (sum of tagged investments),
which this fix never touched — re-verified live with the same seeded data as before.

Files touched: `/home/user/Financial-OS/synthesis/index.html`.

## Built (2026-12-01, same day) — Income-shock stress test (Life Confidence pillar item 3)
The last of `MASTER_ROADMAP.md`'s three built-so-far Life Confidence items: "for contract-based
income (seafarer specifically): 'next contract delayed N months' modeled against fixed obligations
(EMI, SIPs, premiums). Turns a vague worry into a concrete, answerable question." New card +
overview tile, same page, between the Financial independence card and the "Net worth &
investments" section. Own inputs live in `synthesis_data_v1.shock` (own key's own sub-object, same
convention as `fi` — never written into another module's key).

**Read every source module's actual current data shape before writing any code, per this
project's own house rule** (explicitly re-confirmed rather than assumed, since this task flagged
it as previously broken):
- `loans_data_v1 = {loans:[{id,lender,type,principal,annualRate,emiAmount,payments:[...]}]}` — no
  explicit active/closed flag. "Active" is derived the same way this file's existing Loans card
  already derives it: `amortizationSummary(loan).outstanding>0`, reusing that function verbatim
  rather than a second computation.
- `goals_data_v1 = {goals:[{..., monthlyContribution, category, investments:[{label,value}]}]}` —
  the SIP figure reuses this file's own existing top-level `goalsMonthlyTotal` constant (sum of
  every goal's `monthlyContribution`, already read for the FI card) rather than recomputing it a
  second time.
- `insurance_data_v1 = {policies:[{id,type,insurer,premium,coverAmount,...}], annualIncome,...}` —
  confirmed by reading `insurance/index.html` directly: `premium` is an **annual** figure (its own
  form labels the field "Annual premium (₹)"), not monthly. There is no monthly-premium field
  anywhere in Insurance Tracker's data model — the monthly obligation used here is each policy's
  annual premium summed, then ÷12, stated explicitly in-UI as an averaging assumption (a real
  annual lump payment hits harder in its actual due month than this average suggests).

**Inputs, all visible/editable, none silently assumed** (stored in `synthesis_data_v1.shock =
{gapMonths, bufferSource, manualBuffer}`):
- **Gap length** — no default assumed, per the task's own framing ("turns a vague worry into a
  concrete, answerable question" only works if the question's own premise isn't assumed for the
  user). 1/3/6-month preset buttons (matching the task's suggested set) plus a free-entry number
  field, same preset-button-plus-editable-field pattern as the FI card's return-rate presets.
- **Buffer source** — an explicit `<select>` with exactly two options: "Emergency fund goal's
  tagged investments" (disabled if no such goal exists, live figure shown inline) or "Manual
  entry" — mirroring the Financial independence card's assets-source `<select>` pattern as
  instructed. `effectiveBufferSource()` falls back safely to manual if a previously-picked
  `efgoal` source loses its data, same pattern as `effectiveAssetsSource()`.

**Design decision — Net Worth and Portfolio deliberately NOT offered as buffer sources, even as
an opt-in**: the task left this as optional ("if you want to offer that as an additional, explicit
opt-in source..."). Decided against it: Net Worth's Investments category and Portfolio's tracked
value can both legitimately include retirement-locked money (EPF/PPF) or holdings already counted
elsewhere (the same double-counting risk already identified and designed around for the Financial
independence and Concentration check cards above) — offering either as "available during an
income gap" would risk exactly the "silently counting locked money as available cash" failure mode
`goals/PROGRESS.md`'s 2026-08-10 Emergency Fund Adequacy entry was built specifically to avoid. The
Emergency Fund goal is the one figure in this app actually curated for "money genuinely available
in an emergency" (it carries its own in-UI warning against tagging retirement-locked funds there);
Net Worth and Portfolio are not similarly curated. Manual entry already covers "I want to use a
different figure" without reintroducing that risk.

**Buffer figure — reused, not duplicated**: if one or more "Emergency fund"-category goals exist,
their tagged-investments totals (`(goal.investments||[]).reduce(...)`, the exact same formula
`goals/index.html`'s own Emergency Fund Adequacy calculator and this file's existing Goals-card
`efCoverageLine()` both already use) are summed as the buffer. A single matching goal is labeled by
name; more than one (an edge case, but not assumed away) is labeled "combined... across N
Emergency fund goals" rather than silently picking just the first one, so no tagged EF money goes
missing from the figure.

**Fixed obligations breakdown — every line states what's included or excluded, never a silent
zero**: separate item-rows for EMI (active loans only), planned SIPs (sum of goals'
`monthlyContribution`), and insurance premiums (annual premiums ÷12), each showing either its live
figure and source, or one of three distinct honest-skip messages depending on why it's excluded —
no loans tracked at all, no goals with a contribution set, no insurance data at all, or (a
distinct case) policies tracked but with no premium figures actually entered. A running "Total
fixed obligations / month" row sums only what's actually known.

**Output**: a calm result-box headline — "N.N of M months covered" — colored and labeled via
`efTier()`, copied verbatim from `goals/index.html`'s own Emergency Fund Adequacy tiering (<3
months = Low/rust, <scenario length = Building/gold, ≥scenario length = Adequate/green), reused
rather than inventing a second tiering scheme since it's the exact same "months of X covered by a
buffer" question shape. The detail line also states the chosen gap scenario's total obligation and
whether the buffer covers it with money to spare or falls short by a stated ₹ amount. Two honest
empty-states, shown instead of a fabricated number: no fixed-obligation data entered anywhere yet,
or fixed obligations exist but no gap length has been picked yet. A `notice.warn` discloses what
isn't modeled: SIPs/premiums/EMIs assumed to continue in full during the gap (a real gap might
mean pausing SIPs), zero income assumed (no severance/leave-pay modeled), and the premium-averaging
caveat above.

**Hand-traced verification example**: EMI ₹28,000/mo (one active loan; a second, already-paid-off
loan in the same data correctly excluded since its `amortizationSummary().outstanding` is 0),
planned SIPs ₹12,000/mo (one goal with a contribution; a second, Emergency-fund-category goal
correctly excluded since it has none), insurance premiums ₹15,000+₹9,000 = ₹24,000/year ÷12 =
₹2,000/mo (two policies) → **Total fixed obligations = ₹42,000/mo**. Emergency fund goal tagged
₹2,10,000. Gap scenario: 3 months. By hand: `monthsCovered = 210000/42000 = 5.0`; `efTier(5.0, 3)`
→ Adequate (≥3-month scenario); `gapTotal = 42000×3 = 126000`; `shortfall = 126000-210000 =
-84000` → "covers it in full, with ₹84,000 left over." The app matched this exactly in a real
headless-Chromium run: "5.0 of 3 months covered," Adequate coverage (green), "₹84,000 left over."

**Tested with real headless-Chromium (Playwright)**, driving the actual `synthesis/index.html` file
directly via `file://` (seeding `localStorage` per-page, then reloading — same effect as a static
server for this purpose, confirmed `location.origin` stays `file://` and `localStorage` persists
across a reload of the same page):
- The hand-traced example above, matched exactly, including the EF-buffer dropdown's live figure
  and the per-line breakdown's included/excluded wording.
- A shortfall scenario (EMI ₹15,000 + SIP ₹10,000 + premium blank-but-tracked = ₹25,000/mo, manual
  buffer ₹20,000, 6-month gap, no Emergency fund goal at all): "0.8 of 6 months covered," Low
  coverage (red), shortfall "falls short by ₹1,30,000" — matches `20000/25000=0.8`,
  `25000×6-20000=130000` by hand. The manual-entry buffer field correctly becomes the only option
  (Emergency fund option `disabled`) when no such goal exists, with its own honest "no Emergency
  fund goal found" note.
- A policies-tracked-but-no-premium-entered case rendered "Policies tracked, but no premium
  figures entered... excluded from the total below (not assumed zero)" — distinct from the
  no-insurance-data-at-all case's "No insurance data — excluded..." wording — confirming the two
  honest-skip states are genuinely different, not one generic message.
- Multiple Emergency-fund-category goals (₹1,00,000 + ₹50,000 tagged) summed correctly to
  ₹1,50,000 and rendered the "combined... across 2 Emergency fund goals" label, confirmed live with
  a real gap scenario selected (30.0 months covered against a ₹5,000/mo-only obligation case).
- Fully-empty state (no loans/goals/insurance data at all): honest "No EMI, planned SIP, or
  insurance premium figures found yet..." empty-state, no crash, no fabricated number.
- **Read-only guarantee**: compared `loans_data_v1`/`goals_data_v1`/`insurance_data_v1` byte-for-
  byte before and after interacting with every control on this new card (gap presets, gap number
  field, buffer-source `<select>`, manual-buffer field) — all three untouched; confirmed
  `synthesis_data_v1.shock` is the only key written, holding exactly `{gapMonths, bufferSource,
  manualBuffer}`.
- **Full regression**: seeded realistic data across all 5 source modules at once and confirmed
  every existing card (Financial independence, Net worth, Concentration check, Portfolio
  performance, Goal progress — including its Emergency-fund coverage line, unaffected — Debt &
  loans, Insurance adequacy) still renders correctly in the same order as before, with the new
  Income-shock card inserted directly after Financial independence and its own overview tile
  appended after the FI tile; 0 console errors.
- **Mobile (375×812) and both themes**: a full DOM text-node sweep (not a sample) across a
  populated page found 0 nodes under 13px in either theme/viewport combination; the new card's
  `#shock_gap_months` input computes to 16px on mobile (the shared `.field input` mobile override,
  avoids iOS auto-zoom-on-focus) — confirmed via `getComputedStyle`, not assumed from the CSS
  source alone.

**Found, not fixed, flagged for a future session**: see the new "Known gaps" entry above —
`projectGoal()`'s `target` computation (used only by the Goals card, unrelated to this card) still
doesn't run inflation-mode goals through `effectiveTarget()` the way `goals/index.html`'s own copy
does, discovered while reading that function closely for the fix above.

Files touched: `/home/user/Financial-OS/synthesis/index.html`.

### Fix (2026-12-01, reviewer-found) — an active loan with no EMI entered silently counted as ₹0
`financial-os-reviewer` independently re-derived the Income-shock card above and found a real gap:
the EMI row summed `activeLoanRows.reduce((s,l)=>s+(+l.emiAmount||0),0)` with no distinction for a
loan that has an outstanding balance but no `emiAmount` entered yet — it silently contributed ₹0 to
the total instead of being flagged, unlike the premium row three lines below it, which already
correctly distinguishes "no insurance data" from "policies tracked but no premium entered". This is
the exact wrong-direction failure this app exists to avoid: it understates fixed obligations and
therefore *overstates* months-covered for precisely the person with a real, large, unentered loan.
Live-reproduced: a ₹20L home loan with `emiAmount:''` rendered "EMI — active loans ₹0/mo" / "1
active loan(s), from Debt & Loan Tracker" — a confident, wrong number.

Fixed by splitting `activeLoanRows` into `loansWithEmi`/`loansMissingEmi` and only summing the
former into `emiMonthly`, mirroring the premium row's existing three-state pattern: no loans
tracked / loans tracked but none have an EMI figure / some counted and some excluded, each stated
explicitly rather than any case defaulting to a silent zero. Verified live with 3 scenarios: a loan
with no EMI at all (now shows "—", explicit exclusion message, `emiMonthly:0` is correctly *not*
included in a confident total); a mixed case (one loan with EMI, one without — only the first
counted, the second named as excluded); and a full regression of the original hand-traced example
(₹28,000 EMI + ₹12,000 SIP + ₹2,000 premium-equivalent → "5.0 of 3 months covered," unchanged). 0
console errors across all three. `node --check` clean on the extracted script.

MASTER_ROADMAP.md's Life Confidence item 3 entry already claimed three distinct EMI honest-skip
states before this fix — that claim was inaccurate at the time (the code only had two), flagged by
the reviewer; it's accurate now that this fix actually implements the third state, so no wording
change was needed there, only the code.

Files touched: `/home/user/Financial-OS/synthesis/index.html`.

## Fix (2026-12-01, same day) — `projectGoal()` now runs `target` through `effectiveTarget()`, matching goals/index.html
Closes the known gap flagged earlier the same day (see the struck-through "Known gaps" entry
above), found while fixing the SIP-formula drift in the entry just above it: this file's
`projectGoal()` computed `target` as the raw `+goal.targetAmount||0`, while `goals/index.html`'s
own `projectGoal()` has always run `target` through `effectiveTarget(goal)` — which, for a goal in
"calculate from today's cost" mode (`costMode==='inflate'`, using `presentCost`+`inflationRate`
instead of a directly-entered `targetAmount`), computes the inflation-adjusted target instead of
reading a field that mode never fills in. The practical effect before this fix: an inflation-mode
goal always showed `target=0` on Synthesis's Goals card — no computed target figure, excluded from
the "N of M on track" count, and tagged "No target set" even though Goals itself showed a real,
nonzero inflation-adjusted target for the exact same goal.

**Fix**: read `goals/index.html`'s actual current `effectiveTarget()` and its `monthsUntil()`
helper first (not guessed at), then copied both verbatim into `synthesis/index.html` (this app's
established self-containment convention — copy, don't reference cross-file), and changed
`projectGoal()`'s `target` line from `+goal.targetAmount || 0` to `effectiveTarget(goal)`. Three
other spots in this file were also gating on the same raw `g.targetAmount` field instead of the
now-correct `proj.target` — found by grepping every `targetAmount` reference in the file, not
assumed to be the only one: the `withDate` filter (used for both the Goals card's "N of M on
track" stat and the overview-tile "Goals on track" figure) and the per-goal `statusTag`/
`item-row-figure` display inside `renderGoalsCard()`. All three changed to check `proj.target>0`
instead of raw `g.targetAmount`, mirroring how `goals/index.html`'s own goal-card rendering already
gates its status tag on `goal.targetDate` alone (relying on `proj.onTrack`'s own internal
`target>0` check) rather than a second, redundant `targetAmount` check.

**Hand-traced verification, both modules, same inflation-mode goal** (`costMode:'inflate'`,
`presentCost: ₹10,00,000`, `inflationRate: 6%`, `targetDate` 24 months out, `monthlyContribution:
₹15,000`, `assumedReturn: 8%`, `currentValue: ₹50,000` tagged): by hand, `effectiveTarget =
1000000 × 1.06^2 ≈ ₹11,23,600`; `projectedValue ≈ ₹4,50,236`. Confirmed live in real
headless-Chromium (Playwright) pages: Goals module's own expanded goal card reads "Target
(inflation-adjusted): ₹11,23,600" and "Projected value at target date: ₹4,50,236"; Synthesis's
Goals card, seeded with the identical goal object, now reads "₹50,000 of ₹11,23,600" with an "On
track"/"Behind" tag computed from the same ₹11,23,600 target (previously: "₹50,000" with no "of
₹X" at all, tagged "No target set", and excluded from the "N of M on track" denominator — confirmed
by re-running the identical seed against the pre-fix code via `git stash`, which reproduced exactly
that broken state: "0 of 1" instead of counting this goal).

**Also verified unaffected**: a `costMode:'direct'` control goal (ordinary `targetAmount`, no
inflation) renders identically before and after — `effectiveTarget()` returns `+goal.targetAmount`
unchanged for that mode, so this fix only changes behavior for inflation-mode goals. 0 console
errors in either module across all checks. Real headless-Chromium (`playwright-core` +
`@sparticuz/chromium`, same route used by prior sessions' paste-parsing safety work).

Files touched: `/home/user/Financial-OS/synthesis/index.html`.

### Fix (2026-12-01) — same pill-shaped progress bar issue as goals/index.html
Same root cause and fix as goals/PROGRESS.md's entry of the same date (this file has its own
separate copy of `.progress-track`, used by the Goals card): `border-radius:6px` on a 12px-tall bar
(exactly half its height, a full pill/capsule) brought down to `4px`, matching this app's other
bar-like elements. No data/logic change.

Files touched: `/home/user/Financial-OS/synthesis/index.html`.
