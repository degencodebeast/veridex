# Market-making research findings

*Veridex Arena · TxLINE World Cup 2026 · market-making strategy research*

> **Summary:** We tested market-making strategies against real Polymarket order-book data. We also
> used independent reviews to find errors in the analysis. The tested strategies did not show a
> repeatable profitable edge. This document gives the results and their limits.

> **Evidence status: `GATE_B_OPEN` (2026-07-11).** Reviewers reproduced these findings during the
> research session. A separate researcher has not yet repeated the backtests required by Research
> Verification Gate B. No finding is `EVIDENCE_GATED` or `PROMOTED`. This document does not claim a
> profitable edge. Treat each result as reviewed but pending an independent backtest.

---

## 1. Why this exists

Veridex Arena scores trading agents from cryptographically sealed evidence. Market making is a useful
test because it makes many small, time-sensitive decisions. This document records what we tested, how
we checked it, what the data showed, and what remains unknown.

## 2. Tests and evidence limits

We used two independent tests. We set each test's evidence limit before we read the results.

- **Test A: historical backtest.** The free public **pmxt** archive (tick-level Polymarket
  L2 order book: `book` snapshots + `price_change` deltas + `last_trade_price` prints + on-chain
  fill hashes) × **TxLINE** de-margined fair value (StablePrice) + confirmed goal/card events. Answers
  the **economics** question: make/take behaviour against the liquidity that actually existed.
- **Test B: single-clock live lead-lag monitor.** This test records the arrival of TxLINE fair value
  and venue-book data on **one local clock**. Only this test can measure timing below two seconds. It answers
  the **directional-lead** question.

**Limits set before the tests:**
- **Cross-recorder ≠ single-clock.** pmxt's clock ≠ TxLINE's clock, so A reports **δ-swept economics**
  (act δ∈{0,2,5,10,30}s *after* the signal) and never claims "FV leads by X seconds." Positive-δ
  survival is a stability check, not timing proof. Only Test B can support a timing claim.
- **Counterfactual maker fills.** A maker fill is credited **only** when a real trade prints *through*
  the quoted price. The test does not assume queue priority, caps the size, and labels the fill
  `COUNTERFACTUAL`.
- **N = matches / goal-events, match-clustered.** Home/draw/away are mechanically linked responses to
  one event, never three independent samples.
- **Evidence levels for fills:** `NO_POST_SIGNAL_STALE_QUOTE` → `QUOTED_STALE_NO_PRINT` →
  `STALE_PRINT_OBSERVED` → `OWN_FILL`. A stale quote is not a fill; a stale third-party print is
  stronger evidence but still not proof our order would win the race.

## 3. Directional and taker result: null

Three tests gave the same negative result. This result applies to the tested TxLINE-following taker
strategies. It does not apply to all markets.

- **Spain–Belgium, single-clock (Test B).** Forward-predictive NEXT-change hit rate
  **0.498–0.499** (z≈0, 95% CI contains 0.5), with a correctly **anti-predictive placebo** (z≈−7.6
  to −8.1) showing that the test works. The apparent "FV arrives ~2.5s before the venue, 100% of the
  time" is a **backward-recurrence artifact** (proven by recurrence symmetry), not information. The
  residual structure actually runs *venue→FV*.
- **France–Morocco, cross-recorder screen (Test A).** Same null at seconds scale.
- **France–Morocco, tick-level goal-shock (Test A).** At *both* real France goals the venue
  book fully repriced **~6.5 seconds *before*** the TxLINE goal signal, and **zero** of ~6,600
  post-signal trades printed at the stale pre-goal price → `NO_POST_SIGNAL_STALE_QUOTE`. The
  confirmed-goal signal tier lags by 73–111s. Missing the ~1s reprice window by two orders of
  magnitude. Broadcast-latency sweepers reprice the book before TxLINE even reports the goal.

**Result:** there is **no stale-quote taker edge for a TxLINE follower** in these tests. The opening
goal moved the France-win price from 0.54 to 0.80, but TxLINE did not report it soon enough to trade
the old venue price.

## 4. Maker result: negative for every variant that the archive can test

The taker tests do not answer the **maker** question. The maker test asks whether passive spread
capture survive *measured* adverse selection and fees? A bounded counterfactual-maker pilot on
France–Morocco tested it. Setup: quote symmetric around the venue mid (the *optimistic* reference. An
FV-centered quote would be staler and worse), continuously re-centered; credit a fill only when a real
trade prints against the quote; markout the venue mid over δ∈{1..30}s; net = half-spread − adverse
selection. Three reviewers tried to find errors in the method. They reproduced the result during the
session. Gate B remains open because a separate researcher has not repeated the backtest. The review
found two implementation defects. Fixing them made the negative result stronger.

**Result. Negative at every tested depth:**
- The **conservative** measure uses strict print-through, with guaranteed fills and no queue
  priority. It is **more negative** than the inclusive result: home-token h=0.005, δ=5s =
  **−0.041** (vs −0.035 once
  at-price, *queue-dependent* prints are included). Adverse selection ≈ **8× the half-spread**.
- **No tested *off-touch* half-spread breaks even**. The grid starts at h=0.005, which is **~4× the
  real touch** (median venue spread ≈0.0025 → touch half-spread ≈0.00125). Standard touch-joining is
  *not* tested here.
- Near-goal fills are catastrophic (−0.09 to −0.21): the maker passively sells into the goal-rocket
  (238 short vs 55 long fills on the home token). Quiet-period fills (>90s from a goal) are
  **approximately break-even to mildly negative** (−0.008, CI spans 0). That split uses *future*
  goal knowledge, so it is a diagnostic, not an implementable policy.
- Fee stress only deepens it (breakeven fee is negative). Economics are equal-weight per qualifying
  print; size-weighting them leaves every cell negative. 95% block-bootstrap CIs are **within-match
  only** (in-sample stability; between-match variance untested at N=1).

**Cause of the result.** The reviewers separated two facts and one connection between them:
1. **Taker (a TxLINE-timing fact):** the venue reprices ~6.5s *before* the TxLINE goal signal → no
   stale-quote take edge.
2. **Maker:** A naive symmetric off-touch maker loses to **adverse selection**. Aggressive venue
   flow trades through the resting quote. This result does not depend on TxLINE because the tested
   maker does not read TxLINE data.
3. **Bridge:** TxLINE is *also* too slow to *rescue* the maker defensively (its goal signal arrives
   ~6.5s after the sweep already filled you). This links the two but does **not** make TxLINE the
   *cause* of the maker's generic loss.

**What's ruled out vs. open (N=1, not "structurally dead"):** every maker variant *testable from this
archive* is negative. Off-touch (all h≥0.005), pull-on-venue-momentum (−0.076 to −0.131; the venue's
own early move *is* the adverse selection, not an escape), and quiet-only. **Touch-joining with real
queue priority is UNRESOLVED**. The archive has no own-order queue position, cancellation-ahead, or
latency, and a touch-quote's apparent break-even is a *queue-capture illusion* (needs ~92% queue win on
the home token; the draw/away positivity is match-trend luck, zero TxLINE content). The supported claim
is narrow: *the tested off-touch naive maker is negative on this fixture, and no archive-implementable
rescue works.* Touch/queue/inventory/pre-match/linked-hedge policies are scoped **future work**, not
overclaimed as dead. A preregistered ≥6-match extension (clustered by match) is the credible next step.

## 5. Other strategies and one unproven candidate

Beyond maker and taker strategies, the project includes fair-value-only directional strategies
(`CumulativeDriftStrategy`, `MomentumStrategy`, `SharpMomentumStrategy`) and a `value_vs_venue`
strategy. Reviewers from three model families checked each strategy:

- **`value_vs_venue`. FALSIFIED.** It compares TxLINE fair value against the venue price. It
  *is* the venue-timing bet. Our finding that the venue leads TxLINE makes its mids-dislocation stale
  because the code requires it; its sealed "edge" was the `p·price−1` favorite-longshot artifact, not a measured win.
- **`drift` / `momentum` / `sharp`. A *different question*, and NOT invalidated by our venue-timing
  nulls** (they key only on the TxLINE StablePrice FV, never the venue). Drift's sealed run-001 result:
  `+61 bps` CLV overall, but the *broad* edge was correctly **REJECTED** (only the OU-totals family
  positive at `+162 bps`; 1X2 `−75`, AH `−25`). The surviving OU signal is:
  - **Circular-ish / same-source:** scored as CLV against TxLINE's *own* pre-kickoff close
    (`recompute.py:153`). It measures "present TxLINE persists into future TxLINE," not independent profitable edge.
  - **NOT a naive momentum artifact**. A cheap autocorrelation probe found the feed *mean-reverts*
    tick-to-tick (OU lag-1 = −0.10, z=−8.8), refuting the "smoothing induces momentum" explanation.
  - **But selection-driven and unproven:** the OU edge is carried entirely by drift's trend-selection
    gate on a *mean-reverting* base, over **n≈18 fixture clusters** with **post-hoc family selection**.
    This can be a selection artifact or a real trend signal. More out-of-sample data is needed to
    tell which one it is. The first out-of-sample (OOS) test used a frozen OU-only policy. It planned
    for about four fixtures, but only two finished. The test did **not** reproduce the result. It was
    negative on the circular metric, from +162 to −254 bps with fixture grouping. It was **null on
    independent settled outcomes** at about zero. Two fixtures cannot confirm either result.
  - **And not monetizable even if real:** drift is a pre-match/minutes signal, and the pre-match venue
    is *frozen* (§7) → no execution interface.

**Label shown to judges:** *candidate evidence level-1 CLV signal, not proven executable profitable edge*. The
predeclared out-of-sample promotion protocol (OU-only frozen policy, genuinely-new fixtures,
independent tradeable close + settled-outcome calibration, fixture-clustered) was **run and did not
promote it** (N=2 finished; a genuinely-new N≥4 extension remains future work). This
keeps the candidate at its current evidence level.

## 6. Why internal consistency was not enough

We found a bug in the confirmed-goal extractor:

- Our confirmed-goal extractor reported **France 2–1 Morocco.** The official result was **2–0.** A provisional
  Morocco goal was retracted 1.7s later (via a `Goals`-key deletion the extractor swallowed), and the
  market never believed it (Morocco-win priced at 11% while supposedly leading).
- It passed our unit tests, a full code review, and an internal consistency check. The check was
  **circular** because it compared the extractor with a figure derived by the same faulty method.
- It was caught only when an independent model family checked different evidence: the official
  `game_finalised` record and the market prices.

The fix replaced circular self-validation with an **external settlement gate**: "confirmed" now means
*the feed agrees with an external final score*, and any fixture without an external final score is labelled
`unvalidated`, never silently confirmed. An internally consistent result can still be wrong. This
check needs an external final score.

## 7. Review method

Two different model families independently recalculated the main results from raw data. Each reviewer
tried to disprove the result. This process found three errors: a wrong cause, a path where a `NaN`
value could corrupt a result, and a retracted goal that the extractor counted. Agreement between the
two reviews gives more support than repeated checks by one model family.

## 8. Limits

- Cross-recorder clocks: A screens and *falsifies* timing candidates; it cannot *prove* sub-second
  capture. Single-clock proof requires Test B or a live guarded order.
- N is small (1 fixture / 2 goals for the tick pilot; 2 matches for the directional null). The nulls
  are convergent and decisive for the tested family, not a claim about all markets or all strategies.
- Maker fills are counterfactual executability, not proof of queue priority or real fills.
- Goal-derived results beyond France–Morocco are **exploratory/unvalidated** pending the pipeline
  hardening tracked in the internal research backlog.
- **The "venue leads TxLINE ~6.5s" finding is IN-PLAY-ONLY**. Measured at in-play goal events in
  liquid WC-soccer matches. It is *not* a universal claim. The mechanism (Polymarket's fast informed
  in-play sweeper flow front-runs TxLINE's confirmation pipeline) is specific to live, liquid,
  event-driven moments. Other in-play taker angles (cards, non-goal FV jumps) share this mechanism and
  are expected null.
- **Pre-match TESTED → NULL / underpowered (the venue is FROZEN, not lagging).** The mechanism predicts
  the opposite where the venue is thin, so we tested it across the played WC corpus, [KO−60m, KO−2m]:
  does TxLINE FV lead the pre-match venue mid? The pre-match Polymarket book barely quotes. A *median
  of ~2 venue mid changes per pre-match hour*, ~16× fewer than FV changes. So there are almost no venue
  moves to lead. Both families raw-verified the freeze against the un-downsampled `price_change` stream
  (Netherlands–Morocco 61k raw rows → **0** top-of-book changes; the same token in-play had 156k). It is
  **genuinely frozen, not a downsampling artifact**. Corrected accounting (both reviews): **17 matches
  with data** (Turkey–USA was dropped by a filename mismatch; South Africa–Canada is zero-*data* not
  zero-*moves*), the "67" total is a 1s-bucketed count (true ~150–175, still ~16× below FV), and the raw
  probe reproduces null (corrected 50 bps: 9/20 = 0.450, z=−0.45; valid anti-predictive placebo z≈−5.5).
  So the venue is either **FAST** (in-play) or **FROZEN** (pre-match); **TxLINE does not demonstrably
  lead a *moving* venue anywhere tested.** Scope supported by both reviews: this **closes the angle for the
  submission. It is NOT a universal statistical rejection** because the data set has four or fewer
  testable
  matches). The *stale-level catch-up* variant is also dead on
  data: at KO−2m the frozen mid already sits within 3–67 bps of FV (no stale level to catch up from).
- **TxLINE's value here is not speed**. It supplies a sharp de-margined fair value across many markets
  and cryptographic proof of when the data arrived. Veridex uses these properties to score agents.

## 9. What the tests established

The tests established three facts for the tested fixtures:

1. The venue usually changed about 6.5 seconds before the TxLINE goal signal. The tested
   directional and taker strategies had no repeatable edge.
2. The tested off-touch passive-maker strategies lost money because informed venue flow traded
   against their resting quotes.
3. The TxLINE goal signal arrived too late to protect those maker quotes.

These facts do not prove a result for all markets. Later tests below found no positive smarter-maker
variant and repeated the maker loss across six matches. The project has not tested touch joining with
real queue data, other liquidity conditions, other fair-value providers, or other sports.

## 10. Smarter-maker variants: none were positive
Reviewers identified three maker variants that the first test did not cover: inventory skew,
quiet-period-only quoting, and quote removal after an event. We tested them on France–Morocco (N=1,
exploratory, STRICT
print-through, mid-anchored + zero-fee = generous to the maker):
- **Naive baseline:** net@δ5s −0.048 (CI below 0). Reproduces the pilot.
- **Inventory-skew:** −0.030 (CI below 0). A damage-limiter (halves the bleed, collapses max inventory),
  NOT an edge.
- **Quiet-period-only:** −0.016 (CI [−0.027,+0.002]). **breakeven, not positive** (no profitable edge in quiet).
- **Event quote-pull on the real TxLINE signal:** −0.053. **WORSE than doing nothing.**
- **The crux:** 100% of toxic fills print BEFORE the TxLINE goal signal exists (Goal 1: 33/33 pre-signal
  shorts at −0.203 markout; only 7 benign post-signal fills). A ~6.5s-late signal can't avoid a fill that
  already happened. Quote-pull removes benign post-goal fills while keeping the toxic pre-goal sweep.
  Cost of the 6.5s lag ≈ 0.039/share (TxLINE-pull vs unachievable oracle-pull).
**Result:** no tested smarter-maker variant became positive. Avoiding goal periods reduced losses but
did not create an edge. Removing quotes after the TxLINE goal signal made the result worse because the
harmful fills occurred before the signal arrived.

## 11. Cross-market consistency: null
This test asks whether TxLINE's 1X2, OU, and AH StablePrice families conflict with one coherent
Dixon-Coles goal model. Such a conflict could show a mispricing inside TxLINE, independent of venue
timing. The test used 22 fixtures and pre-match full-time snapshots. All de-margined probability sets
summed to 1.0, with zero violations in 292 checks.
- The naive "1X2 → OU/AH" gap of 455 bps is a MODEL ARTIFACT (1X2 barely pins total goals; independent
  Poisson mis-links 1X2→total).
- Fitting ONE coherent goal model jointly across all three families → **~90 bps RMS** (Dixon-Coles),
  and the residual is **non-systematic** (mean signed gap −17.5 bps; 14/15 pooled CIs straddle 0; the one
  marginal AH −0.5 fails Bonferroni). ~80% of the apparent inconsistency dissolves once the total floats.
- **Verdict: no SYSTEMATIC cross-market inconsistency detected** under the tested Dixon-Coles model + corpus; the residual is
  within plain-model misspecification. There is also **no execution interface** because World Cup
  Polymarket markets list only 1X2 and do not list OU or AH. Any residual would therefore be a signal
  only, with no tested execution path.

## 12. Cross-venue convergence: suggestive but not tradeable
> **Correction from 2026-07-11.** The first result used a goal detector that did not process goal
> retractions. The fixed detector changed the result from null to positive. The goal-excluded
> five-minute net edge is **+1.86 percentage points [+0.70,+3.10]** for the corrected France–Morocco
> score of 2-0. It was positive in 32 of 36 grid cells, and 25 confidence intervals were above zero.
> The cleanest fair-value-specific test still includes zero: +1.35 [-1.56,+3.63]. The test uses 19
> fixture groups from one tournament, counterfactual fills, overlapping entries, and no out-of-sample
> data. The result is suggestive but is not tradeable evidence. It remains an R4-B candidate while
> Gate B is open.
>
> The bullets below show the old result for traceability. They used the incorrect goal set. Do not
> treat them as current findings.

This test asks whether the Polymarket midpoint moves toward TxLINE de-margined fair value after the two
prices differ. It uses non-goal periods during play, 19 fixtures, fixture-grouped errors, two recorders,
and several time offsets.
- **Naive read looks like a win** (sign-match 0.704, across-fixture t=4.44, beats placebo 0.423 + AR
  control). It does NOT survive the correct control.
- **Under a 20-second own-reversion control** (ordinary least squares with errors grouped by fixture): the venue's own short-window reversion
  dominates (t=2.95); the **fair-value-specific increase is not statistically significant (t=1.17)**.
  The fair-value gap overlaps with the venue's reversal of its own short-term price noise.
- **Placebo-nulled but dies at the spread:** the tradeable edge is mostly GOAL-capture (buying a team
  cheap that then scored, not convergence to fair). Excluding goal-window exits: 300s +2.53pp → +0.46pp
  (CI spans 0); at 60s ~0pp vs a 0.91pp round-trip spread.
- **Verdict: INCONCLUSIVE/NEGATIVE**. The venue direction toward fair is not refuted, but the
  FV-specific effect is statistically indistinguishable from zero at N=fixtures, and net of spread it is
  NOT an edge. → **No tradeable venue-executability path for TxLINE-FV directional signals** (drift /
  momentum / sharp): the venue doesn't reliably converge to the TxLINE fair beyond its own noise.

---
## 13. Research status

The frozen Polymarket World Cup test set is complete. The predeclared maker, taker, and directional
tests found no positive tradeable TxLINE edge in this data set.

## 14. SharpMomentum v2 result: few pre-match signals and null CLV
This section checks the last untested strategy in the set. It uses `robust-z`, Page-Hinkley change
detection, and persistence rules.
- **Pre-match (the scored window): under-fires**. 36 fires / 22 fixtures (10 never fire), only 15
  close-scoreable, all totals, and zero 1X2. The `robust-z≥2.5` gate blocks 99.97% of rising pre-match
  samples because TxLINE fair value is quiet before kickoff. This does not indicate a broken detector.
- **Full stream: 923 signals, with 95.7% during play.** Large moves caused by goals and other events
  occur during play. The strategy is mainly active in this period.
- **Connection to the other results:** SharpMomentum fires where TxLINE lags the venue by about 6.5
  seconds during play and stays quiet where the venue has almost no pre-match price changes. It is
  active where
  TxLINE has no timing edge. This agrees with the other null results.
- **Circular CLV of its 15 scoreable fires:** fixture-clustered −87 bps, CI [−282,+108] (straddles 0);
  pooled↔clustered sign-flip = pseudo-replication. NULL / uninterpretable; circular + not venue-tradeable
  regardless. The probe refused to p-hack (did NOT
  loosen thresholds to force fires).

The predeclared Polymarket World Cup test set is now complete. It covers drift, Momentum v1,
SharpMomentum v2, `value_vs_venue`, taker, maker, pre-match, cross-market, and cross-venue tests. None
showed a positive tradeable TxLINE edge in this data set. The venue changes quickly during play and
rarely changes before a match. TxLINE did not lead a moving venue. The tests do not cover makers with
real queue data, other fair-value providers, other sports, or other liquidity conditions.

## 15. Maker result across six matches
The France–Morocco maker pilot used one match, so its bootstrap confidence interval measured only
within-match variation. We extended the test to a frozen, predeclared six-match set. It included
France–Morocco, Spain–Belgium, and four other matches. Goal counts matched the predeclared values. The
test used fixture-grouped errors and 6,056 strict print-through fills:
- **Maker-negative replicates 6/6. ZERO matches positive.** Per-fixture net@δ5s h=0.005 ∈ [−0.023,−0.012];
  between-fixture SD tiny (0.0047 ≪ the −0.018 level).
- **Cross-match 95% CI = [−0.023, −0.013]** (t, df=5) and [−0.021,−0.013] (fixture bootstrap). Both
  intervals are below zero. The one-match pilot interval was [−0.078, +0.0004]. The six-match interval
  is narrower and fully negative.
- **Correction to the pilot's optimistic read:** quiet-period fills are NOT breakeven. Pooled −0.0083,
  negative in 5/6 matches. A goal-avoiding maker is loss-MINIMIZING, not a positive edge. Near-goal (−0.034)
  is ~4× the quiet loss; the pattern holds match-to-match.
- Every (h × δ) cell is 6/6 negative; wider spread = worse; breakeven fee is negative (no fee ≥0 works).
- **Limitation:** N=6, same-venue/same-competition (cross-MATCH, not cross-regime); counterfactual fills;
  5/6 goal-sets manifest-unvalidated (counts match pre-declaration, only FM settlement-verified).
**Result:** the negative maker result holds across all six matches.

## 16. Taker result across 16 fixtures
This test extends the France–Morocco taker result from section 3 across the played fixtures. The test
tool reproduced the France–Morocco timing to the second. It removed 11 provisional goals that were
later retracted. Goalless control fixtures produced zero goal signals.
- **Stable null result:** clean pool n=35 goals / 16 fixtures; fixture-clustered median Δ(venue onset − TxLINE
  signal) = **−5.18s**, 95% CI **[−6.06, −4.28]s** (excludes 0); **83% NO_POST_SIGNAL_STALE_QUOTE**;
  15/16 fixtures venue-led; **FM mid-pack (−5.14s) → not cherry-picked.**
- **Exception:** Belgium–Senegal had the reverse result. The venue lagged by a median of 6 seconds.
  One goal in the 88th minute had a real stale-quote window of about 8 seconds on a thin, late,
  low-probability
  token priced at about 1 to 10 cents. One thin-market case does not establish a venue-wide edge.
- **Supported claim:** the venue leads for most goals and in 15 of 16 fixtures. A
  durable stale-quote taker window is the RARE EXCEPTION seen once. Consistent with a *candidate* thin/late
  low-liquidity regime (one counterexample suggests the hypothesis; it does not prove the regime), not a
  repeatable edge.
