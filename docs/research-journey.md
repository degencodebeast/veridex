# Research decision log

*How I tested each strategy idea before I built it*

I started this project with no market-making or algorithmic-betting experience. I could not rely on
market intuition, so I wrote down each hypothesis, test, result, and decision. This document keeps
that record.

The stopped ideas matter most to me. A failed test saved me
from building a strategy around a result that did not hold.

> **Status update, 2026-07-11.** Where this log
> describes the **FV-lead directional taker** as the main live path, that reflects the decision
> *at the time*. It has since been **tested and found NULL**. The venue reprices ~6.5s *before* the
> TxLINE signal, so there is no stale-quote taker edge (and the naive/smarter maker is negative
> across N=6 matches). The FV-lead path is now a stopped idea, not a live edge. The
> current record is `docs/mm-research-findings.md`. I kept the older wording so the log
> shows the decision I made at that time and the later evidence that reversed it.
>
> A goal-lifecycle bug also forced a new check of every goal-dependent result. After the fix, the
> cross-venue convergence result changed from null to suggestive-positive. The sample remains too small,
> and the tested method is not tradeable. `docs/mm-research-findings.md` tracks the current values.

---

## 1. Starting idea and changes

TxLINE publishes a **de-margined StablePrice**. This is a consensus probability with the bookmaker
margin removed. My first idea was to use it to predict matches. I dropped that idea because I had no
model that beat the market's consensus forecast.

I narrowed the question to price differences:

> **Can TxLINE fair value and an executable venue price disagree long enough to trade the gap?**

StablePrice is a reference price. A possible trade exists only when that reference and a venue's
executable price disagree enough to cover costs before the gap closes.

I tested four versions of that idea:

1. **Fair-value difference.** Compare TxLINE fair value with an executable venue price. A
   probability difference explains the prices. Expected return after costs decides whether to
   trade. They are separate values because a probability difference is not an executable edge.
2. **Stale-line timing.** If fair value moves first and a venue has not changed its price, the gap
   can create a trade. This depends on timing, not on which price is true.
3. **Market-making**. Quote around fair value, earn the spread, let the timing edge protect the inventory.
4. **FV-lead directional taker**. Cross a stale quote only after the fair value moves first. Later
   tests found no repeatable edge, so I stopped this idea.

---

## 2. Ideas I stopped or delayed

These four tests stopped or delayed a strategy before it became a product claim.

### 2.1 Event-window test: inconclusive, later corrected to a weak fade signal

**Hypothesis:** After a goal or red card, does the venue lag fair value or move too far? A lag would
support a follower agent. An excessive move would support a fade agent.

**Test:** I ran an event-window fork probe over the sealed fixtures, aligning fair-value moves to venue moves around events.

**Result:** The sealed result from 2026-07-06 was **INCONCLUSIVE**. A correction on 2026-07-11
found that the goal extractor did not process goal retractions. After the fix, the result changed
to a weak `FADE` signal with a median-ratio 90% confidence interval of [1.0070, 1.0564]. The
original v2 remains unchanged and has the label `SUPERSEDED_BY_PROTOCOL_DEFECT`. Corrected v3 still
needs operator and external review.

**Decision:** I built neither `EventLagFollowerAgent` nor `EventFadeAgent`. The corrected result is a
weak fade signal, but it uses the same small sample and has not passed the Research Verification Gate.

### 2.2 Run-002 Polymarket executable-edge test: falsified

**Hypothesis:** the candidate CLV signal from the drift agent (see §3) translates into a real executable edge against Polymarket prices.

**Test:** I compared the drift agent's 1X2 decisions with time-aligned Polymarket midpoint prices.
A maximum-age rule limited stale prices. A saved coverage hash fixed the sample before analysis. The
test priced **94.7%** of the included decisions.

**Verdict:** apparent edge fell from about **+607 bps** in the 0 to 20% probability band to
**+33 bps** in the 80 to 100% band. This pattern points to a difference between the two price
scales, not a strategy-specific opportunity. The test used estimated mid-prices, not fills.
`real_executable_edge_bps` was `None`.

**Decision:** I did not treat the largest band as a profitable edge. The next test must normalize all
outcomes, use bid, ask, and depth instead of mid-prices, and include more fixtures.

### 2.3 Two-second live monitor: no confirmed lead

This result changed my direction more than any other test.

**Hypothesis:** A fixed lead-lag test on backfilled venue data showed that TxLINE fair value moved
before the Polymarket midpoint. The result was NEXT-change 0.640 at 50 bps, fixture-level z about
+4.12, and the same direction in 17 of 18 fixtures. The placebo moved in the opposite direction.
The test is in `scripts/maker/leadlag_probe.py` at commit `524d27b`. I needed to test whether this
lead also existed in live quotes.

**Limit known before testing:** the backfill changed every 20 to 40 minutes. The historical endpoint
could cause that slow rate. A measured lead against stale backfill data can disappear against live
quotes, so I built a read-only live monitor.

**Test:** five live sessions across the World Cup quarterfinals, 12 markets each, ~2-second polling. The primary session (mainnet, ~39,700 rows, ~110 minutes) was the substantive one.

**Result:**
- **Cadence:** the live venue moves on a **seconds** cadence. Median ~4s between changes (p25 2s, p75 9s), not 20–40 minutes. The slow-venue-staleness edge **does not transfer**; the backfill cadence was a sampling artifact, exactly the risk I had flagged.
- **Lead:** The main session had a next-change result of **0.507**. Its 95% confidence interval was
  [0.475, 0.539], z was about +0.45, and n was 954 scored events. Two small sessions had values from
  0.73 to 0.75, but the session with 17 times more events on the same fixture did not reproduce
  them. The primary placebo was 0.42 with z about -4.89, so the test could detect an opposite
  relationship. I treated the main result as null.
- A useful side result: **mainnet and devnet agreed**, which refuted an assumption I had been carrying that devnet was 60s-delayed and therefore a different experiment.

**Decision:** I did not claim a live FV-lead edge. The two-second polling rate could not measure a
lead shorter than two seconds, so I built the tick-resolution monitor described in §3.

### 2.4 Maker-first plan: delayed for a taker test

**Hypothesis (the one I started with):** the natural home for a fair-value edge is market-making. Quote around fair value and earn the spread.

**What the research indicated:** a lead signal supports a taker action. If fair value moves before
the venue, the taker crosses the stale quote in that direction. A maker strategy needs separate
evidence about adverse selection, inventory, queue position, and cancellation delay. The fair-value
lead test does not provide that evidence. Polymarket's API and chain data also do not include a
historical order book. They provide fills and midpoint prices. Third-party level-two archives provide
price-level depth, but they cannot reconstruct the exact queue position of one order. A precise
maker-fill backtest is therefore not available from these sources.

**Decision:** I delayed maker-first and selected an FV-lead directional taker for the first live
test. A fair-value lead alone does not prove a maker edge. **Update from 2026-07-11:** Later tests
found a null taker result across the larger sample. The current R4-B candidate is the
venue-anchored, TxLINE-guarded `EXPERIMENTAL_DUST` maker described below.

---

## 3. What I kept

I kept the recording, measurement, and safety code. I did not keep a profitable-edge claim.

**Market-making test levels, R1 to R4-B.**
- **R1. Quote-quality markout.** Measure how a quote does against where the market goes next. The most basic "is this quote any good" diagnostic, report-only.
- **R1.5. Trade-aware diagnostics.** Where historical trades can be joined to markets by `condition_id` / `token_id`, enrich the markout with what actually traded.
- **R2. Sensitivity and fee stress.** Test a four-times fee adjustment, a taker-fee floor,
  quote-distance and stop sweeps, and prices near 0.05 and 0.95. Report every result. Do not rank
  these values or call them fills. A maker clears the test only when
  `spread > adverse-selection + taker-fee`.
- **R3. The live recorder.** `veridex/live_recorder/` records the live level-two order book, fair
  value, decisions, quote intents, and latency. The saved data can answer whether enough size was
  available at the required price when fair value moved.
- **R4-A. Small-order execution safety.** This code uses an isolated funded wallet, loss limits in
  the policy hash, cancel-all after a breaker or kill switch, open-order checks at startup and
  shutdown, and reconciliation before a retry after an uncertain response. It tests order handling,
  not strategy quality.
- **R4-B. Experimental strategy policy.** The first FV-lead taker policy is superseded because its
  larger test was null. The current candidate is a venue-anchored, TxLINE-guarded
  `EXPERIMENTAL_DUST` maker. The venue book sets the quote. TxLINE fair value and live match state
  determine whether the agent quotes, changes its inventory bias, widens, or abstains. The fixed
  label is `NOT_PROVEN_EDGE`. Saved input data can reproduce each policy decision. The policy does
  not use an LLM to decide whether to trade.

**Controls kept in the system.**
- Every recorded event is immutable (`frozen`, `extra="forbid"`). The schema rejects added fill,
  PnL, or edge fields. A content hash covers the session.
- Fair-value and venue observations use both event time and receive time. A decision can only read
  information available at that time.
- The executability estimate has the fixed label `"COUNTERFACTUAL"`. It has no `fill_price`,
  `filled_size`, or `realized_pnl` field, so it cannot claim a fill.
- Source-code checks reject fill, PnL, and inventory fields from scoring. They also reject LLM SDK
  imports from the scoring and verification modules.
- **Single-clock WebSocket monitor below two seconds.** The polling test could not measure a lead
  below two seconds. This monitor records fair-value and venue receive times on the same local
  clock. The Spain–Belgium session used fixture 18218149 for about 149 minutes and scored about
  8,000 venue changes. Its NEXT-change result was **0.498 to 0.499**. The 95% confidence interval
  includes 0.5, and z is about 0. The anti-predictive placebo had z from -7.6 to -8.1. The apparent
  "2.5 seconds, almost 100% fair-value first" result came from measuring time since the previous
  event, not predictive information. This is a null result for one fixture. See section 3 of
  `docs/mm-research-findings.md`.

`CumulativeDriftAgent` also remains as a benchmark. It averaged **+61.19 bps CLV** across 18
fixtures and beat three fixed baselines in that sample. Ten fixtures were positive. The first
out-of-sample test had only two effective fixtures and did not reproduce the result. The agent
therefore remains a benchmark, not a profitable-edge claim.

---

## 4. My decision points: where the judgment was mine

Tools and reviewers helped find errors. I made the product and research decisions below.

- **I chose a small real-money path instead of only a simulation.** I wanted to test reconciliation,
  uncertain acknowledgements, and the kill switch with a funded wallet. R4-A therefore applies
  real-money safety rules even before the first live order.
- **The taker-over-maker pivot** (§2.4) was my call, made against my own starting instinct, because the evidence said a lead signal is a taker edge and I would not build the arena around a maker edge I had not proven.
- **I built the recording and verification code before proving an edge.** That code remains useful
  when a strategy fails because it records why the strategy failed.
- **I used three independent reviewers for execution safety.** They did not see each other's work or
  the first review. They found three code errors: `cancel_order` cancelled all orders, loss limits
  were missing from the policy hash, and a diagnostic field could enter ranking.
- **I did not count repeated reviewer agreement as independent evidence.** Reviewers can repeat the
  same error from the same text. A failing test against recorded input carries more weight than
  several reviews of one description.

---

## 5. Open questions and limits

- **A lead below two seconds. TESTED → NULL (updated 2026-07-11).** The two-second polling test
  could not measure shorter delays. The single-clock Spain–Belgium WebSocket test scored about
  8,000 price changes and returned **0.498 to 0.499**. Its confidence interval includes 0.5. The
  placebo worked. The apparent 2.5-second fair-value lead was a backward-recurrence error. There is
  no confirmed sub-two-second lead for this fixture. This does not establish a market-wide result,
  and Research Verification Gate B remains open.
- **The first dust run is an execution-safety and learning test, not an edge proof.** If it runs, it proves *one* bounded, reconciled real order lifecycle and that the safety gates fire. It proves nothing about profitability or generalization, and it is labelled accordingly (`DUST_LIVE` / `UNCALIBRATED` / `NOT_PROVEN_EDGE`).
- **No maker edge is claimed.** A *precise* maker-fill backtest isn't available. Polymarket serves no historical book, and third-party L2 archives give depth but not exact per-order queue position, so any maker-fill number is *modeled*, not measured. FV-lead does not prove maker profitability.
- **There is no realized-PnL claim, no fill claim, and no "profitable bot."** The candidate CLV signal is directional evidence over ~18 fixtures; its venue translation was falsified.

The Arena can replay and verify a run. The candidate signal did not pass its first out-of-sample
test and has not shown an executable venue edge. The remaining claims are limited to the samples
and methods stated above.

---

The saved runs and research log contain the source data for these claims. See the lead-lag probe at
commit `524d27b`, the live-monitor results, the R3 recorder contracts, and the run notes.
