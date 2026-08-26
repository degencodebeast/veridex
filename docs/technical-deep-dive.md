# Veridex: technical design details

Veridex runs sports-trading agents and verifies their results outside the agent. This document
explains the design, security boundaries, and current limits. It links each claim to the relevant
source code so a reviewer can check it.

Audience. This document is for judges and developers who need implementation details.

Source references. Every guarantee names the code that implements it and, where
applicable, the test that enforces it. When something is designed but not connected, such as custody and payouts,
or built but never exercised with real money (the live order path), this document says so plainly.

Test commands. Most tests need no provider credentials or network access. Some backend tests
use a local PostgreSQL database on port `5433`. Start that database before you run:

```bash
APP_ENV=development AUTH_MODE=dev .venv/bin/python -m pytest tests -m "not live_network" -q
```

Run the frontend suite from `apps/web` with `npm test`.

---

## Table of contents

1. [Executive overview](#1-executive-overview)
2. [The data layer. TxLINE ingestion end-to-end](#2-the-data-layer-txline-ingestion-end-to-end)
3. [The runtime. One run, N agents, one seal](#3-the-runtime-one-run-n-agents-one-seal)
4. [The law and scoring](#4-the-law-and-scoring)
5. [The proof layer](#5-the-proof-layer)
6. [Policy and execution safety](#6-policy-and-execution-safety)
7. [Price units and display rules](#7-price-units-and-display-rules)
8. [Venues. The adapter interface and Polymarket](#8-venues-the-adapter-interface-and-polymarket)
9. [The live-money conjunction](#9-the-live-money-conjunction)
10. [Strategies. Momentum v1 and Sharp Momentum v2](#10-strategies-momentum-v1-and-sharp-momentum-v2)
11. [The deploy platform](#11-the-deploy-platform)
12. [Backtesting and the real-data experiment](#12-backtesting-and-the-real-data-experiment)
13. [The frontend](#13-the-frontend)
14. [The trust-boundary registry](#14-the-trust-boundary-registry)
15. [Test method](#15-test-method)
16. [Design-decision ledger](#16-design-decision-ledger)
17. [Glossary](#17-glossary)

---

## 1. Executive overview

### 1.1 The problem

An agent can select a favorable time window, use future data, recalculate odds incorrectly, or report
a false result. The same agent must not report and grade its own performance. A separate component
must calculate the result from saved input data.

Veridex assigns grading to code outside the agent. The agent may only *propose* a constrained action. Everything that becomes a
score, a rank, or a proof is recomputed by deterministic code from sealed evidence that the agent
cannot touch.

### 1.2 The six-link chain

The whole product is one chain, and no link trusts the previous one:

```
AGENT proposes → LAW recomputes → POLICY gates → VENUE executes → PROOF verifies → LEADERBOARD ranks
```

| Link | Code | What it may do | What it may NOT do |
|---|---|---|---|
| **Agent** | `veridex/strategies/`, `veridex/runtime/agent.py` | Emit a constrained `AgentAction` (`veridex/runtime/schemas.py:25`) with `market_key`, `side`, and *untrusted* rationale metadata | Score itself. Its `claimed_edge_bps` is recorded, then ignored (`veridex/law/recompute.py:156-157`) |
| **Law** | `veridex/law/recompute.py` | Deterministically recompute edge/CLV/validity from sealed market snapshots | Read any agent-claimed number as an input |
| **Policy** | `veridex/policy/gate.py` | Approve/deny/escalate execution under operator limits, in two phases around the venue quote | Alter a score; the gate is safety, never skill |
| **Venue** | `veridex/venues/` | Quote and (behind many locks) execute | Feed a receipt back into scoring. Receipts are structurally non-scoring (`evidence=False`, §5.5) |
| **Proof** | `veridex/checks/`, `veridex/verifier/` | Recompute everything fresh from sealed bytes and render a falsifiable verdict | Hardcode a PASS. Every check can fail (§5.3) |
| **Leaderboard** | `veridex/scoring.py`, `veridex/leaderboard.py` | Rank on recomputed CLV only | Rank on confidence, Kelly, proof-completeness, or anything an agent claims (`veridex/leaderboard.py:203-229`) |

### 1.3 Product pages and one user journey

The product gives each step a clear page and record:

| Page | What the user does | What Veridex saves or shows |
|---|---|---|
| **Markets** | Choose a captured TxLINE market set | Pack, fixture, market status, and content hash |
| **Studio and Instances** | Configure, check, and deploy a strategy | An `AgentInstance` with fixed configuration, policy, and run modes |
| **Competitions and Arena** | Start or open a replay competition | Shared inputs, participants, actions, scores, and sealed run identity |
| **Leaderboard and Public Agents** | Compare results within one scoring lane | Directional CLV or Maker toxicity loss, never a blended score |
| **Proof and Inspector** | Check a result and its decisions | Evidence identity, recalculated metrics, checks, modes, and limits |

The user journey follows this order:

```text
Markets → Studio → Competitions → Arena → Leaderboard → Proof
```

Four systems support these pages. Agent Studio creates checked agent instances
(`veridex/api/deploy.py`, `veridex/deploy/`). The Arena runs agents on the same sealed inputs
(`veridex/runtime/orchestrator.py`). The proof system recalculates results and exposes each check
through `POST /runs/{id}/verify` (`veridex/api/router.py:1098`). The execution system keeps policy and
order authority outside the agent (`veridex/policy/`, `veridex/execution/`).

| Status | Capability |
|---|---|
| **Running** | Public competitions over captured TxLINE replay data with paper execution |
| **Connected** | Live TxLINE authentication, ingestion, and captured-data packaging |
| **Built but disabled** | Guarded venue order path; no public HTTP route can enable it |
| **Not connected** | Custody, payouts, and a production prize vault |

### 1.4 The AgentInstance formula

```
AgentTemplate + AgentConfig + PolicyEnvelope + Evidence = AgentInstance
```

The template is the strategy family: `baseline`, `momentum`, `momentum-sharp`, or `llm`
(`veridex_agent/config.py:60`). The configuration sets the strategy behavior. Every setting is
typed, bounded, and included in a `config_hash` (`veridex/deploy/preflight.py:115-125`). The
policy envelope is the execution boundary, with its own `policy_hash`
(`veridex/policy/envelope.py:58-65`). A deploy pins all of it into a durable, store-backed
`AgentInstance` (`veridex/deploy/instance.py:78-125`). Two users can deploy the same template
with different configs, rank head-to-head on the same verifiable leaderboard, and get different
performance. Veridex records exactly what each one did.

The corollary is the platform's central rule: configs change behavior; no config can change the
trust rules. Nothing a user submits can bypass the law, the evidence hash, the checks, receipt
separation, or scoring immutability.

### 1.5 Verification rule

The verify endpoint runs the scoring law again over the sealed event log. A change to one sealed
byte makes verification fail. This process can report that an agent had no edge, as it did on the
World Cup data in section 12. It also records abstentions and closing prices that cannot be scored.

### 1.6 Two separate ranking lanes

Directional and Maker agents answer different questions. Veridex never puts them on one ranking
axis.

| Lane | Agent output | Rank axis | Better result | Public proof |
|---|---|---|---|---|
| **Directional** | A side to take or an abstention | Closing-Line Value (CLV) | Higher CLV | `/proof/{run_id}` |
| **Maker** | Bid and ask quotes or an abstention | Average toxicity loss | Lower loss | `/proof/maker/{agent_id}` |

CLV asks whether a directional action beat the later close. Maker toxicity asks how much a quote
moved against the market maker after the quote. Neither score proves fills, profit, or executable
edge.

---

## 2. The data layer: TxLINE ingestion end-to-end

### 2.1 Authentication: guest JWT → on-chain subscribe → API token

Live-feed access follows a three-step flow implemented in `veridex/ingest/txline_auth.py`:

1. `POST /auth/guest/start` mints an IP-bound guest JWT (`txline_auth.py:26-42`).
2. An on-chain `subscribe()` transaction is sent on Solana devnet. A real signed transaction
   (free for the World Cup tier), built from a typed-config keypair
   (`txline_auth.py:45-96`). The devnet signature is linked from the
   [README evidence index](../README.md#evidence-index).
3. `POST /api/token/activate` exchanges the JWT + subscribe signature for the `X-Api-Token`
   (`txline_auth.py:99-119`). `acquire_live_credentials` composes the whole flow
   (`txline_auth.py:122-129`).

Every data call then carries `Authorization: Bearer {jwt}` plus `X-Api-Token`
(`veridex/ingest/live_client.py:46-57`). Credentials come only from typed configuration or
environment variables. They do not come from the repository, logs, or events. The `ingest/`
package is inside the audited verification path, and `httpx`
and `solders` are imported lazily inside the async functions so the trust core stays offline-safe).

### 2.2 The two odds interfaces: SSE stream + full updates history

- `GET /api/odds/stream` (SSE). Live StablePrice odds movement. The async shell is
  `stream_marketstates` (`veridex/ingest/live_client.py:134-223`): it parses SSE lines
  (`veridex/ingest/marketstate.py:61-75`), buffers records per `FixtureId`, and folds each batch
  through the one normalizer into a `MarketState` snapshot.
- `GET /api/odds/updates/{fixtureId}`. The *full movement history* for a fixture in one call
  (`veridex/ingest/txline_client.py:82-104`). Empirically this returned many days of
  pre-match→in-play history (65k+ updates for one match) even though the OpenAPI describes it as a
  five-minute cache. `docs/txline-feedback.md:21-32` records this difference. This endpoint is the
  backbone of both closing-line reconstruction and the real-fixture backtest.
- `GET /api/odds/snapshot/{fixtureId}?asOf=`. Point-in-time odds, used for historical probes;
  notably it is *empty pre-match*, which is exactly why the closing line must be reconstructed
  from `/odds/updates` rather than snapshotted (CON-040; `veridex/ingest/txline_client.py:7-9`).
- `GET /api/odds/validation?messageId=`. TxLINE's own Merkle proof for a sealed odds record
  (`txline_client.py:107-132`). Odds validate through `validateOdds`, never
  `validateStat`, and an unknown evidence kind raises rather than mislabeling
  (`txline_client.py:53-62`).

### 2.3 Normalization: one projection for live and replay

All TxLINE-native odds messages fold through one normalizer,
`marketstate_from_txline_odds` (`veridex/ingest/txline_normalize.py:43-118`), producing the frozen
`MarketState` (`veridex/ingest/marketstate.py:15-29`): `fixture_id`, `tick_seq`, `ts` (max message
`Ts` in ms → seconds), `phase` (1 iff any folded message is `InRunning`), and a `markets` map.

The market key is the composed string
`{SuperOddsType}|{MarketPeriod or ''}|{MarketParameters or ''}`
(`txline_normalize.py:14-21`). This shape matters operationally: real TxLINE totals arrive as
`OVERUNDER_PARTICIPANT_GOALS|…`, *not* `OU|…`. The discrepancy that the real-data run exposed as
a strategy-eligibility bug (§12.2) and that `docs/txline-feedback.md:47-53` asks TxLINE to
document as a canonical `SuperOddsType` table.

Per market, the normalizer extracts:

- `stable_prob_bps`. TxLINE `Pct` × 100, i.e. the de-margined consensus probability in basis
  points (`txline_normalize.py:88-92`). A non-numeric `"NA"` outcome is dropped.
- `stable_price`. Decimal odds (TxLINE `Prices` are decimal × 1000; divided by 1000 at
  `txline_normalize.py:96-99`). Prices are retained on suspended markets as last-known odds.
- `suspended`. True iff no priced (non-NA) probability outcome remains
  (`txline_normalize.py:103`). This flag is what lets the law *refuse to score* a suspended close
  rather than impute one (§4.1, §12.2).

ReplayPacks feed raw recorded records through the same
normalizer the live stream uses (`veridex/ingest/replay_pack.py:110-133`), so a backtest can never
diverge from live semantics through a second parsing path.

### 2.4 Why StablePrice is the right fair-value input

TxLINE's StablePrice `Pct` is a de-margined consensus probability. Outcome probabilities sum
to about 100%, as shown in the [README TxLINE section](../README.md#how-veridex-uses-txline). That
is precisely the input CLV scoring needs:

- CLV is computed *within* this one probability space. Entry `stable_prob_bps[side]` vs closing
  `stable_prob_bps[side]` (`veridex/law/recompute.py:151-153`). So bookmaker margin never
  contaminates the skill metric.
- Because the feed is already de-vigged, Veridex never re-de-vigs anywhere. The edge module
  enforces this rule (`veridex/law/edge.py:18-22`). Re-de-vigging an already-fair
  probability would manufacture phantom edge.
- The same fair probability doubles as the EV input for forward executable edge at a venue price
  (`p × decimal_price − 1`, `veridex/law/edge.py:30-47`), keeping the entire quantitative
  vocabulary anchored to one consensus fair-value source.

### 2.5 ReplayPacks: tamper-evident recorded market data

A ReplayPack (`veridex/ingest/replay_pack.py`) is a self-describing directory:
`pack.json` (manifest) + `odds_<fid>.jsonl` (one raw native record per line) + optional
`updates_<fid>.json`.

- Recorder provenance. The capture recorder (`veridex/ingest/recorder.py`) writes raw records
  and receipt times to the append-only `records.jsonl` file. It adds a `gap` line when the stream
  breaks, so it never hides a splice (`recorder.py:40-42`). It also drops a truncated final line
  during a crash-safe read (`recorder.py:74-86`). `pack_from_session`
  (`replay_pack.py:60-107`) is a pure file transform from session → pack.
- `content_hash`. SHA-256 over length-prefixed `(name, bytes)` pairs for each
  manifest-referenced data file in sorted-filename order (`replay_pack.py:41-57`). The hash scope
  equals the `fixtures` manifest exactly: a stale unreferenced file in the directory is excluded;
  length-prefixing makes the decomposition provably injective. `load_pack_marketstates` verifies
  the hash by default and refuses to replay a tampered pack (`replay_pack.py:110-133`).
- Closing policy is pinned in the pack itself: `closing_policy =
  "con-040_last_pre_inrunning"` (`replay_pack.py:27`). The closing line is the last
  pre-`InRunning` update, because the pre-match snapshot endpoint is empty.

### 2.6 Closing-line reconstruction (CON-040)

`reconstruct_closing` (`veridex/ingest/txline_client.py:65-79`) walks the updates in order and
returns the last update with falsy `InRunning`. It returns `None` when the match was already in-running
for every update, in which case no close exists and none is fabricated. The live runner handles
each market through `_reconstruct_closing_state` (`veridex/runtime/live_runner.py:184-217`). One
update carries one market. The function folds the last pre-`InRunning` update for each
`market_key` into a closing snapshot that covers every scored market. It then filters the snapshot
to the window allowlist. If coverage is missing, the runner records a fallback and does not guess
(§3.4).

### 2.7 Feed health: ops-only, never proof

`FeedHealthReport` (`veridex/ingest/feed_health.py:26-48`) carries source mode, whether
credentials are configured (never the secrets), connection state, last-tick staleness, and tick
counts. Its module docstring states the boundary: feed health is read-only operational
telemetry. It is never scored, never part of `evidence_hash`, never a proof check, and never a leaderboard
input (`feed_health.py:8-11`). It interfaces in the UI's feed-health panel and gates deploys
(§11.3), but it can never become evidence.

---

## 3. The runtime: one run, N agents, one seal

### 3.1 The core design decision: one run / N agents on identical inputs

A competition is one run with N agents deciding concurrently on identical inputs, not N
per-agent runs (`veridex/runtime/orchestrator.py:10-13`). The reason is CLV comparability:

- Every agent decides on the same frozen tick snapshot. `CompetitionRun.feed()` gathers all
  agents' decisions concurrently per tick via `asyncio.gather` (`orchestrator.py:352`), each
  wrapped in `asyncio.timeout` and fail-closed (`_decide`, `orchestrator.py:231-252`): a timeout
  or exception becomes an `error` evidence event, never an aborted run.
- Every agent is scored against the same per-market closing snapshot, computed once per run
  over the full tick list (`_closing_snapshots`, `orchestrator.py:208-223`) and shared
  (carry-forward 3, `orchestrator.py:19`).

With per-agent runs, an agent could see a different feed, a later tick, or a friendlier close.
Rank differences could then come from the input data. Here, because the code requires it, rank differences are
strategy.

The async/sync split is equally deliberate (CON-010, `orchestrator.py:3-8`): `feed()` holds all
concurrency; `finalize()` holds the synchronous deterministic seal and scoring pass.
Concurrency never reaches the deterministic core, so the sealed output is a pure function of the
inputs.

### 3.2 RunWindow: the coverage window and its sealed config

A live run is framed by a `RunWindow` (`veridex/runtime/window.py:35-77`): `window_id`,
`fixture_id`, a `market_allowlist` (prefix-matched), and an `end_rule`.
- `pre_match`. Ends at kickoff; the close is the reconstructed CON-040 close → true CLV
  (`clv_bps`);
- `fixed_duration`. Ends after `duration_s` (validated present *iff* this rule,
  `window.py:63-77`);
- `manual_stop`. Ends on demand.

Two scoring rules apply to the window:

1. `clv_field_name` (`window.py:80-87`): only a `pre_match` window yields true CLV; the other
   rules close on the line *at window end*, which is window-CLV and is named `window_clv_bps`
   everywhere. The row's numeric value is physically renamed at finalize
   (`row[clv_field] = row.pop("clv_bps")`, `orchestrator.py:536-540`) so downstream can never
   mistake one for the other.
2. `is_pending_horizon` (`window.py:90-106`): an action entered strictly within
   `min_clv_horizon_s` of window close has too little runway to earn a meaningful closing move, so
   it is excluded from CLV means via the existing `"pending"` sentinel. Exactly like WAIT, never
   a numeric 0.

At finalize, a windowed run seals one `window_config` RunEvent. It contains
`{end_rule, min_clv_horizon_s, window_end_ts}` inside the evidence hash
(`orchestrator.py:461-482`). The pure window module owns the event-type constant
(`window.py:32`), so the writer and verifier use the same value. This closes a concrete attack. Score rows
are *not* evidence-hashed (§5.1), so an attacker could relabel a genuinely-scored losing row as
`reason="pending_horizon"`, `clv_bps="pending"`. Hiding a loser from the CLV mean while
`evidence_integrity` stays green. With the window config sealed, `METRICS_RECOMPUTED` re-derives
`is_pending_horizon(entry_ts, window_end_ts, min_clv_horizon_s)` from sealed data and fails
any row whose label doesn't genuinely qualify. Or whose label isn't derivable because no window
config was sealed (`veridex/checks/build.py:251-272`). The relabel evasion is pinned by
`tests/test_checks_integrity.py:490` (`test_relabel_evasion_is_caught`).

### 3.3 The event model: sealed prefix vs derived tail

There are three event tiers, and the boundaries between them are the trust architecture:

1. Sealed `RunEvent`s (`veridex/runtime/schemas.py:37-46`). `tick`, `decision`, `error`, and
   (windowed runs) `window_config`, each with a unique integer `sequence_no`. These are validated
   through the `RunEvent` schema *before* hashing (`validate_run_events`,
   `orchestrator.py:187-200`) and form the evidence-hash-covered prefix. Duplicate sequence
   numbers are a hard error (`veridex/runtime/evidence.py:28-33`). Ambiguous sort order would be
   a determinism hole.
2. Derived `CompetitionEvent`s (`veridex/competition/events.py:104-169`). These form the canonical
   spectator log. Every event carries an explicit `evidence` boolean. Evidence events (seq =
   `sequence_no + 1`, `events.py:543`) are hash-bound to the FULL sealed RunEvent via
   `payload_hash` (`events.py:551`). The hash covers the sealed record, not the smaller UI
   payload. Derived events such as `LAW_RESULT`, `SCORE_UPDATE`, `PROOF_ANCHOR`, `POLICY_RESULT`,
   `EXECUTION_SUBMITTED`, `EXECUTION_RECEIPT`, `APPROVAL_AUDIT`, `EXECUTION_ROUTE`, and
   `COMPETITION_FINALIZED` all have `evidence=False` and non-empty `derived_from` references.
   Scores, receipts, and route or telemetry events are outside the evidence hash.
3. `RuntimeEvent` ops telemetry (`veridex/runtime/runtime_events.py`). Model calls, latency,
   tokens, and status. The schema prevents sealing because a RuntimeEvent has no
   `sequence_no`, no `evidence` flag, no `payload_hash`. The three fields the evidence path
   requires. So it cannot masquerade as a RunEvent or CompetitionEvent
   (`runtime_events.py:1-13`). Its sink type is distinct from the orchestrator's evidence sink
   (`runtime_events.py:90-92`).

The live spectator stream reads the saved event log. Shared constructors build the first
`COMPETITION_STARTED` event and every later evidence event. Both the offline reader
(`build_event_log`, `events.py:556`) and live writer
(`veridex/competition/service.py:387-401`) use these constructors. Finalization verifies that the saved live prefix has the same
canonical bytes as the projection
prefix before appending only the derived tail (`service.py:417-427`,
`_assert_prefix_parity` at `service.py:564-592`).

### 3.4 The live runner: stream → seal → close → finalize → proof

`run_live_window` (`veridex/runtime/live_runner.py:225-461`) is the async shell for one windowed
live run:

1. Stream in real time. Ticks are fed into `CompetitionRun.feed()` *as they arrive*. Never
   buffered-then-replayed, which would be replay dressed as live (`live_runner.py:4-5`). Fixture
   filtering, allowlist filtering (`_filter_markets`, `live_runner.py:171-181`), and the end-rule
   checks happen per tick. For `manual_stop`, `_race_next_tick` waits for either the next tick or
   the stop event (`live_runner.py:98-119`). A stop therefore works during halftime or any other
   idle period.
2. Seal the authoritative close. For a `pre_match` window, the first in-running tick
   terminates the window *without being fed*. It is the line used for scoring, not a decision
   point (`live_runner.py:314-318`). The runner then fetches `/odds/updates` and reconstructs the
   CON-040 close. It calls `feed_closing` before `finalize` (`live_runner.py:363-400`).
   `CompetitionRun.feed_closing` emits a normal TICK evidence event and gathers no decisions
   (`orchestrator.py:381-409`). The verifier therefore recomputes true
   CLV from the authoritative close, not from the last stream tick a gap could have made stale.
3. Recorded closing-price fallback. Three conditions change a `pre_match` run to an effective
   `manual_stop`. The close request failed (`live_runner.py:375-378`), no pre-in-running update
   exists (`live_runner.py:401-407`), or the reconstructed close does not cover each market seen
   during the window. The result has window CLV, not true CLV. The completeness gate
   at `live_runner.py:385-399` (coverage is checked against `seen_markets`, a conservative
   superset of the scored set). Each degrade records a non-sealed ops marker
   (`closing_source: "stream_observed_fallback"`, `live_runner.py:58`). Stream-observed CLV is
   never presented as true CLV.
4. Recorded stream-interruption fallback. If the stream raises an error after at least one tick,
   the runner finalizes and returns the partial run. It keeps the sealed evidence and records the
   interruption in `ops["stream_interrupted"]`
   (`live_runner.py:339-358`). Zero ticks fed → the error re-raises (nothing to seal).
5. Proof only after the seal. `finalize` runs first (`live_runner.py:410`). The runner then
   creates the scores, manifest, anchor, checks, and proof card
   (`live_runner.py:417-451`). The proof is downstream of the seal because the code requires it (DEC-2D-3).

### 3.5 Persist-then-broadcast: a crash can't strand unproven claims

The competition service saves each evidence event before it broadcasts the event
(`veridex/competition/service.py:395-401`). `_safe_broadcast` catches broadcast errors, so a lost
spectator connection cannot stop the run (`service.py:556-561`). A spectator can therefore never
see an event that isn't durably persisted, and a crash between persist and broadcast leaves the
persisted record authoritative. Pinned by `tests/test_evidence_broadcast.py:134`
(`test_persist_happens_before_broadcast_for_every_evidence_event`) and neighbors (ordered
broadcast, raising-broadcast isolation, no-callback byte-identity).

### 3.6 Sequencing discipline

- Sealed `sequence_no` is a strictly increasing integer assigned by the run
  (`orchestrator.py:310, 350, 379`); the hash function rejects duplicates
  (`evidence.py:28-33`).
- Canonical `seq` is `sequence_no + 1` for evidence events (seq 0 is `COMPETITION_STARTED`), and
  the derived tail continues strictly after (`events.py:543, 610`).
- The execution block (§6.4) appends as a second derived block with seq strictly after the 2A
  tail, explicitly excluded from the prefix-parity check (`service.py:429-434`).
- The frontend WebSocket client treats a sequence gap or slow-client overflow as a disconnect +
  resync from the persisted log, never a silent drop (`apps/web/lib/ws.ts:1-5`).

---

## 4. The law and scoring

### 4.1 `law/recompute.py`: the deterministic law

`recompute(entry_state, action, *, closing, source_mode)` (`veridex/law/recompute.py:102-165`) is
the trust core the entire leaderboard ranks on. Its contract:

```
clv_bps = closing.stable_prob_bps[side] − entry.stable_prob_bps[side]     # de-vigged prob, bps
```

Key properties, each visible in the source:

- It never trusts agent numbers. The claimed edge is read out of `action.params` *only to be
  recorded as untrusted metadata* via `compute_clv_check` (`recompute.py:155-157`;
  `veridex/checks/clv.py:29-49` scores on `recomputed_edge_bps` only and stores
  `claimed_edge_bps_untrusted` in a rules block). Two code paths, no flow between them.
- WAIT is a valid abstention, never scored. `clv_bps == "pending"`, `valid=True`, reason
  `wait_unscored` (`recompute.py:115-117`). The non-numeric sentinel means the scorer *excludes*
  it from CLV means rather than counting a 0.
- Replay vs live semantics are explicit. `source_mode` is validated at the boundary
  (`recompute.py:110-113`). A misspelling raises an error rather than falling through to
  replay semantics, which would wrongly invalidate a live not-yet-closed action). In replay a
  missing closing is *invalid* with reason `closing_missing`. The fixture is complete, so there is no future
  tick to wait for); in live it is *pending* (`pending_closing`, `recompute.py:135-145`).
- Invalidity checks run in this order. Absent → suspended → side-missing, with entry validated before
  closing so the most upstream failure wins the reason code (`_validate_market`,
  `recompute.py:86-99`). This is where `closing_suspended` comes from. The reason that made the
  real-data run's two fires unscoreable (§12.2): the law refuses to fabricate a closing price
  for a suspended line.
- Kelly is advisory only. `_kelly_fraction` (`recompute.py:57-78`) computes
  `f* = (b·p − q)/b` clamped to [0,1] at entry from the sealed de-vigged prob + decimal price. It
  never gates validity and never enters any rank key; downstream it only sizes stakes under the
  policy cap (§6.4).
- Phase-1 edge equals CLV. With no independent fair-value source beyond TxLINE, the only
  evidence-derived edge is the closing-line value (`recompute.py:22-25, 160`). A separate function
  calculates the forward value at a venue price:
  `executable_edge_bps(prob_bps, executable_price) = round((p·price − 1)·10000)`
  (`veridex/law/edge.py:30-47`). This value can control execution but cannot change scoring (§6.2, §7).

The module is on the audited trust path. A source check blocks imports from any large language
model (LLM) software kit (§5.2).

### 4.2 `is_scored`: the single source of truth for "did this row score?"

```python
row.get("valid") is True and isinstance(row.get("clv_bps"), int) and not isinstance(row.get("clv_bps"), bool)
```

(`veridex/scoring.py:51-69`.) Three details are necessary:

- The Boolean guard handles a Python edge case. `isinstance(True, int)` is `True`, so a stray Boolean
  `clv_bps` could masquerade as a numeric score.
- The `"pending"` sentinel (WAIT, live-pending, pending_horizon) is a `str` and is excluded
  *without ever pattern-matching `reason`*. Scoring keys on `valid` + numeric `clv_bps` only.
- It is imported by everything that needs the predicate. The orchestrator's windowed overrides
  (`orchestrator.py:525-529`), the event-log projection (`events.py:663`), the backtest report
  (`report.py:196`). So the "scored set" can never silently desync across interfaces. Its window
  twin `is_window_scored` (`scoring.py:72-95`) keys on the distinct `window_clv_bps` field; the
  two are mutually exclusive per row because finalization renames the value
  (`scoring.py:81-86`).

### 4.3 The metric stack and the CLV-only rank key

`score_run` (`scoring.py:241-273`) produces one row per participating agent, including agents
with zero scored actions (`avg_clv_bps=None`, ranked last). It calculates pooled `avg_clv_bps`,
`total_clv_bps`, and `sim_pnl`. `sim_pnl` is a labeled closing-price flat-stake estimate equal to
total CLV. It defines the series that `max_drawdown` reads from
`scoring.py:19-26`), Brier (only when the agent emitted a usable numeric confidence;
closing-line direction as the outcome indicator, `scoring.py:142-163`), `max_drawdown` (≤ 0,
`scoring.py:120-139`), `action_count` (scored picks), `valid_pct`/`valid_count`
(law acceptance, including valid WAIT abstentions,
`scoring.py:193-197`), and the labeled window-CLV aggregate.

The rank key (`_rank_key`, `scoring.py:217-238`) is: avg CLV desc (None last) → total CLV desc →
Brier asc → drawdown desc → action count desc → agent_id (deterministic tiebreak). The cross-run
leaderboard uses the same ordering (`veridex/leaderboard.py:203-229`) with pooled
`avg_clv_bps = Σtotal / Σcount` (a true mean over scored actions, not a mean-of-run-means,
`leaderboard.py:147-148`). Confidence, Kelly, eligibility badges, and anchor status are
deliberately absent from both rank keys. Proof completeness is an eligibility badge, not a
performance score (`leaderboard.py:210-211`).

### 4.4 Window-CLV: a separate, labeled metric: never blended

A `fixed_duration`/`manual_stop` run's scored rows carry `window_clv_bps` *instead of* `clv_bps`
(§3.2). The aggregation honors that everywhere: `score_run` populates
`avg_window_clv_bps`/`total_window_clv_bps`/`window_action_count` as a labeled supporting
aggregate that is never folded into `avg_clv_bps` and never enters `_rank_key`
(`scoring.py:184-191, 210-212`); the leaderboard pools it the same way
(`leaderboard.py:150-158, 191-194`); the proof card interfaces it as a distinct `window_clv` metric
beside `clv` (`veridex/checks/build.py:518-558`); the event-log projection carries
`mean_window_clv_bps` beside `mean_clv_bps` (`events.py:667-687`); and the UI glossary defines it
as "never shown as CLV" (`apps/web/lib/glossary.ts:65-68`).

### 4.5 `clv_confidence`: and the bug the real-data run caught

`clv_confidence(n)` (`veridex/clv_confidence.py:21-39`) maps a sample size to a display-only tier:
≤9 → "low", ≤29 → "medium", else "high". Flagged, never reordered (it never enters a rank key).

Fixed confidence-count bug. The tier originally used `valid_count`, which counts law-valid
decisions. A valid WAIT is law-valid, so an agent that abstained a thousand times and scored zero
picks could show "high confidence." The real-data run in section 12 produced zero scored picks and
exposed this error. The tier now uses the scored-pick count on
both interfaces:

- Leaderboard: `clv_confidence(action_count)`. With `valid_count` kept exposed as the distinct
  law-acceptance sample and an explicit comment stating the rule
  (`veridex/leaderboard.py:196-199`).
- Backtest report: `clv_confidence(len(scored_clv))`, with the comment naming the old behavior an
  overclaim (`veridex/backtest/report.py:299-304`).

The report also separates the populations explicitly: `sample_size` is total decisions
(WAIT-inclusive, the `law_valid_rate` denominator), `clv_distribution.count` is the scored-pick
count and the confidence basis (`report.py:153-163`). `law_valid_rate` exists precisely so
law acceptance has a separate name. `policy_pass_fail_rate` stays `None` until a real policy
evaluation produces it. The report does not use law validity as a policy result
(`report.py:173-183, 320-324`).

---

## 5. The proof layer

### 5.1 `evidence_hash`: SHA-256 over the canonical sealed prefix

`compute_evidence_hash` (`veridex/runtime/evidence.py:19-36`) sorts the validated RunEvents by
`sequence_no`, rejects duplicate sequence numbers, canonically serializes the whole array
(`serialize_payload`. Sorted keys, compact separators, `evidence.py:14-16`. The ONE canonical
serializer reused by every hash in the system), and takes SHA-256 of the bytes. Hashing the whole
sorted array (rather than concatenating per-event strings) makes the wire format unambiguous.

`run_id` is deliberately NOT in the evidence hash. The hash input is the event list alone.
Consequence: identical inputs ⇒ identical evidence bytes, regardless of which run minted them.
This is not an accident. It is provable in the suite: a paper run and a dry-run over identical
fresh streams (different `run_id`s) produce byte-identical `proof_card["evidence"]` blocks and
identical score stacks (`tests/test_standalone_run.py:220-256`,
`test_standalone_dry_run_emits_nonscoring_receipts_leaving_proof_unchanged`). run_id-independence
is what makes "re-run it yourself and compare hashes" a meaningful third-party verification move.

The manifest binds the run identity. `run_manifest`
(`veridex/chain/anchor.py:13-32`) binds `run_id`, `fixture_or_window_id`, `agent_ids`,
`action_evidence_root` (= the evidence hash), `score_root`, `proof_mode_map`, and schema versions;
`run_manifest_hash` (`anchor.py:35-42`) is its canonical SHA-256 and the exact anchored payload.

The scoring pass reinforces the ordering "evidence before score": every score row binds a
`raw_prescore` record whose hash covers `{evidence_hash, raw_action, schema_version, agent_id,
config_hash, tick_seq, proof_mode}` (`evidence.py:39-67`), and the score row derives only from
that bound hash + recomputed values (`evidence.py:70-77`; wired at `orchestrator.py:500-512`).

### 5.2 Seven checks that can fail

The check list is a frozen seven-member enum (`veridex/checks/result.py:22-31`). Labels and
severity levels are fixed (`result.py:35-55`). The `anchor` check uses `info`, so an offline
replay does not treat `not_applicable` as a blocking failure. CLV is not a `CheckId`. Checks
certify the record, while metrics rank performance (SEC-001). Every verdict is
`pass | fail | pending | not_applicable`. The code does not hardcode a pass. Each builder returns a
failure when an exception occurs (`veridex/checks/build.py`).

Each check has one job:

- `evidence_integrity` recalculates the evidence hash. Changed or malformed evidence fails
  (`build.py:68-89`).
- `llm_boundary` scans `law/`, `scoring.py`, `leaderboard.py`, `verifier/`, `checks/`, `ingest/`,
  and `policy/` for blocked model software imports. A missing directory also fails
  (`build.py:40-49, 92-113`).
- `metrics_recomputed` rebuilds CLV from sealed ticks and actions. It detects changed values,
  actions, labels, and totals (`build.py:182-318`).
- `manifest_bound` checks the run ID, evidence root, score root, proof modes, and anchored manifest
  hash (`build.py:321-367`).
- `policy_obeyed` detects a submitted order that policy denied (`build.py:406-445`).
- `receipt_separation` detects an execution event marked as scoring evidence
  (`build.py:448-475`).
- `anchor` reports `pass`, `pending`, or `not_applicable` from the saved anchor state
  (`build.py:370-386`).

Three checks once had paths that could not fail. `llm_boundary` passed when a trust directory was
missing. `metrics_recomputed` read inputs that an attacker could change with the score. The
manifest, policy, and receipt checks were placeholders. The current code fixes those paths
(`build.py:6-9, 96-104, 186-201`). The suite tampers on purpose. A
doctored `clv_bps` fails `metrics_recomputed` even with an intact seal
(`tests/test_checks_integrity.py`), and the manifest check is falsifiable end-to-end
(`tests/test_standalone_run.py:161`).

### 5.3 Manifest, Merkle root-forest, and the Solana anchor

- Root-forest. `build_root_forest` (`veridex/chain/merkle.py:53-82`) computes per-domain
  Merkle roots for `event_log`, `score`, `receipt`, `policy`, `competition`, and `payout_reserved`.
  Each root is a deterministic binary Merkle tree over canonically hashed leaves (`merkle.py:19-50`,
  empty domain → a distinct `EMPTY_ROOT`). The forest is attached to the manifest before hashing
  (`veridex/verifier/recompute.py:109-138, 215`), so the anchored commitment binds sealed records
  for each domain. Receipts never enter the manifest binding on the demo path
  (`recompute.py:129`. Receipts domain empty; SEC-004).
- Anchor. `anchor_memo` (`veridex/chain/anchor.py:75-162`) sends ONE SPL Memo transaction on
  Solana devnet whose `data` is *verbatim* the 64-hex-char manifest hash. Validated before any
  I/O. One Memo per run, not per tick. Offline runs use `anchor_status="not_anchored"`,
  the ANCHOR check reads `not_applicable` (replay) or `pending` (live), and the explorer URL
  helper returns `None` rather than a dead link (`anchor.py:53-72`). A real anchored run confirmed
  in ~1.3 s on devnet. Only runs with a confirmed transaction are shown as *anchored*; others read
  *not anchored*. Solana is devnet, not mainnet. Mainnet anchoring is listed as next scope
  (§9.1), not claimed.
- Scope of the commitment. The anchor commits to the run-manifest hash
  (run_id + evidence root + score root + proof-mode map + per-domain Merkle root-forest). Production
  replay loads the *selected* verified pack's bytes and fixture or fails closed (§2.5). The
  resolved pack triple, `pack_id` + `fixture_id` + `content_hash`, is not yet sealed into the
  manifest or Proof Card. Binding the selected pack identity into the anchored commitment is tracked
  follow-up work; it is not claimed here.

### 5.4 `POST /runs/{id}/verify`: recompute from saved data

The verify endpoint (`veridex/api/router.py:1098-1164`) loads the sealed run from the store and
delegates to the trust-path core `verify_run` (`veridex/verifier/recompute.py:171-233`), which:

1. recomputes the evidence hash over the sealed prefix and compares (`evidence_match`);
2. re-derives the ranked score rows fresh via `score_run`. It never echoes persisted scores,
   which is what catches a doctored score row even when the seal is intact;
3. rebuilds the score root, root forest, and manifest with `manifest_from_run` and
   `root_forest_for_run` (`recompute.py:10-14`). The seal path uses the same functions, so the
   rebuilt `manifest_hash` matches the anchored Memo payload byte for byte;
4. fails closed: a malformed/tampered run that raises anywhere yields a structured
   `verified=False` report with the error captured instead of returning a 500 error
   (`recompute.py:217-219`).

The top-level `verified` value reports evidence-prefix integrity (`recompute.py:232`). The check
block reports all seven rebuilt checks (`router.py:1133-1144`). The frontend shows
"⚠ NOT fully verified" when a blocking check fails with an intact seal. Deployed agents, arena runs, backtests, and
the demo all verify through this one endpoint (one flow to proof, §11.6).

The read-only Proof Explainer (`router.py:1166+`) narrates an already-produced proof via an LLM but
receives only served response fields and the fixed glossary. It cannot receive the raw RunResult or
store handle. The explainer package has a reverse import check, so it may import
nothing from the trust path (`assert_no_trust_imports`,
`veridex/verifier/import_audit.py:80-104`).

### 5.5 Receipts cannot change a score

Three controls enforce this rule:

1. Execution events use `evidence=False` and `derived_from` references from
   dedicated constructors that `build_event_log` never calls
   (`veridex/competition/events.py:273-490`).
2. `receipt_separation` fails if any event leaks (§5.2).
3. Running the execution path produces score stacks and evidence blocks
   byte-identical to not running it. `tests/test_standalone_run.py:220-256` (dry vs paper) and
   `tests/test_execution_integration.py:165` (proof-card skill block byte-identical with fills).
   The path reads only sealed `score_rows` and never mutates the RunResult
   (`veridex/execution/runner.py:5-11, 249-250`).

### 5.6 Golden byte-for-byte tests

Before the incremental-runtime refactor, the then-current `run_competition` output was pinned as
two committed JSON fixtures. A happy path and a concurrent-error/timeout path. Produced by a
deterministic generator (`tests/golden/generate_golden.py`; fixed `run_id`, deterministic agents,
env-independent timeouts, stable exception strings). The pin test is four lines:
`run_case_dump(case) + "\n" == golden_text` (`tests/test_orchestrator_golden.py:17-19`). The
generator itself refuses to write a fixture if two consecutive runs differ
(`generate_golden.py:127-135`).

The golden tests covered the Phase-2D rebuild. The work extracted
`CompetitionRun.feed()/finalize()` and added the live runner, windowed scoring, event sink, and
execution path. The sealed bytes remained identical to the
pre-refactor baseline (window=None and sink=None paths are byte-identical because the code requires it,
`orchestrator.py:279-283, 446-447`). When a later change *should* alter sealed bytes, the golden
must be regenerated deliberately. SharpMomentum v2 was therefore added beside v1 (§10.6).

### 5.7 Maker Arena: separate scoring and proof

Maker Arena measures quote quality. It does not use the Directional score or leaderboard.
`run_maker_arena` first checks the fixed configuration and market mapping. It then builds one tape
from content-checked ReplayPack data and matching venue frames for 18 fixtures
(`veridex/maker/runner.py`, `veridex/maker/tape.py`). Both `naive-mm` and `txline-fair-mm` use the
same tape.

For each bid or ask, `score_r1_markout` compares the quote with TxLINE fair value at later time
horizons (`veridex/maker/scorer.py`). If the current or later fair value is missing, the scorer
records an abstention. It never fills in a missing value.

```text
toxicity_loss_bps = mean(max(0, -markout_bps))
```

Lower toxicity loss is better. The Maker leaderboard sorts by toxicity loss, then fewer
abstentions, then more scored quotes, then agent ID (`veridex/maker/leaderboard.py`). It does not
use average markout, Directional CLV, a fill model, or an agent claim.

The fixed result in `contracts/fixtures/maker_arena_result.json` reports 129 bps for
`txline-fair-mm` and 172 bps for `naive-mm`. The 43 bps difference has a 34 to 52 bps interval.
The result is marked as a small sample with 18 fixtures. It supports a quote-quality difference
for this test only. `real_executable_edge_bps` is always `null`, so it does not claim fills,
profit, or real executable edge.

`GET /maker/arena-result` serves the fixed Maker result. The frontend keeps it on a separate
leaderboard lane and gives each Maker agent a separate proof page at `/proof/maker/{agent_id}`.
`MakerArenaResult` and `assert_score_run_untouched` keep the Maker result separate from a prior
Directional result (`veridex/maker/result.py`).

The product also has a separate QuoteGuard behavior test. `run_guard_ablation` runs the same Maker
strategy on the same fixed tape twice and changes only `guard_enabled`
(`veridex/mm_strategy/composition.py`). `GET /maker/live-ab/{instance_id}` returns this owner-only
comparison. The result can show which decisions changed. It contains no rank, toxicity score,
winner, or performance claim. The suspension rule applies to both arms; the TxLINE fair-value
guard is the part that differs.

See [Market-making research findings](mm-research-findings.md) for the wider maker and taker tests,
including negative and unresolved results.

---

## 6. Policy and execution safety

### 6.1 The PolicyEnvelope

The `PolicyEnvelope` (`veridex/policy/envelope.py:18-65`) is the operator's committed guardrail
set: `max_stake`, per-run/session/day order caps, venue and market allowlists, `min_edge_bps`,
`max_slippage_bps`, `max_price`, `max_quote_age_s`, `cooldown_s`, `human_approval_threshold`, the
live-only `max_stake_live_guarded`, `circuit_breaker_threshold`, and `kill_switch`. Its
`policy_hash()` uses the one canonical serializer, so the commitment is byte-stable and directly
comparable to the rest of the evidence chain; it is recorded on every emitted `POLICY_RESULT`
event, binding the persisted execution block to the exact envelope that governed it
(`veridex/competition/service.py:498-502`).

### 6.2 The two-phase gate: deny before you pay for a quote

The gate is split around the venue quote (`veridex/policy/gate.py`):

- Pre-quote (`evaluate_pre_quote`, `gate.py:96-125`): kill-switch, circuit-breaker state,
  sealed-edge pre-screen, stake cap, live-only stake cap, venue allowlist, market allowlist,
  per-run order cap, cooldown, agent eligibility. All cheap, deterministic facts, all checked
  before any venue I/O. A pre-quote deny emits a `phase="pre_quote"` POLICY_RESULT and skips
  the quote entirely (`veridex/execution/runner.py:334-358`).
- Post-quote (`evaluate_post_quote`, `gate.py:128-154`): quote staleness, book-depth
  liquidity (`quoted_size < stake` denies), *real* slippage against the sealed reference price,
  forward `executable_edge_bps` at the actual quoted price, max price, stake. The
  price-dependent facts that only exist once a quote does. A clean pass at or above
  `human_approval_threshold` escalates to `REQUIRES_HUMAN` instead of auto-approving.

Why two phases. (1) Don't pay venue latency. Or reveal intent to a venue. For an order that
deterministic policy would kill anyway. (2) The split *fixed a real inert-gate bug*: the earlier
single-pass engine was fed `slippage_bps=0` by the runner, so the slippage rule could never fire
(`gate.py:5-8`). Post-quote now receives slippage computed from the actual quote vs the sealed
entry price (`runner.py:186-203, 365`) and the forward edge at the actual price (`runner.py:366`).

Both phases collect all failing reason codes (never short-circuit) from a single named-literal
vocabulary (`veridex/policy/engine.py:18-35`), so a deny always explains itself completely.

### 6.3 The circuit breaker: a pure, frozen state machine

`CircuitBreaker` (`veridex/policy/circuit_breaker.py:41-139`) is an immutable (frozen
pydantic) CLOSED/OPEN/HALF_OPEN state machine. Every transition returns a *new* instance. `record_failure` (opens at `threshold` consecutive failures, anchoring the cooldown at the
injected `now`), `record_success` (a HALF_OPEN probe success fully closes), `resolve` (the
time-based OPEN→HALF_OPEN recovery. Time is always injected, never a wall clock), `start_probe`
(HALF_OPEN admits exactly one probe). The same event sequence always yields the same state
(`tests/test_circuit_breaker.py:100`), which makes breaker behavior replayable and testable
without clocks or sleeps. The mutable bit lives in one place: `BreakerCell`
(`veridex/execution/runner.py:82-100`) threads the current immutable state through a path run,
reassigning it on each transition. A mid-path trip therefore blocks all remaining proposals.

Single authority. The breaker never decides anything on its own, and neither does the runner:
the policy gate alone reads `breaker.allows()` and mints the `circuit_open` deny reason
(`gate.py:102-105`). The runner only *constructs and threads* the cell and updates it around
executed outcomes. A real live fill/failure; a policy denial never reaches a receipt and so
can never trip the breaker (`runner.py:62-73, 454-464`). This is enforced by a source-level test
that greps the runner: `".allows(" not in src` and `"circuit_open" not in src`
(`tests/test_policy_gate.py:155-165`, `test_runner_has_no_second_authority`). There is exactly one
gate, and it cannot silently grow a shadow twin.

### 6.4 The execution path: strictly downstream of the seal

`run_execution_lane` (`veridex/execution/runner.py:206-501`) turns a sealed run into
policy-gated execution attempts:

1. Proposal selection is sealed-only. `value_proposals`
   (`veridex/strategies/value.py:110-177`) selects rows with `valid is True` and law
   `recomputed_edge_bps ≥ min_edge_bps`. The sealed action supplies `market_key` and `side`. The
   sealed tick supplies entry price and probability. The sealed law result supplies
   `kelly_fraction`. The function never reads a claimed edge, confidence, or venue quote as fair
   value.
2. Stake sizing is half-Kelly under the cap (`_size_stake`, `runner.py:162-183`):
   `0.5 × kelly × bankroll`, capped at `max_stake`, NaN-guarded, with a small deterministic
   fallback when the law advised no sizing. Sizing affects only execution. It is not a score.
3. Quote-size coupling. The quote is priced with `for_size=stake`, the same variable that later
   constructs the `Order` (`runner.py:362-364, 426-432`). The slippage and executable edge the
   post-quote gate acts on therefore reflect exactly the size that submits; there is no
   gate-approves-one-size-fills-another gap. Pinned by
   `tests/test_execution_safety_gates.py:154` (`test_quote_priced_for_the_size_that_submits`).
4. Mode branching. Each mode has one result:

   - `DENIED` records a rejection and does not submit.
   - `REQUIRES_HUMAN` records `awaiting_human`. `resolve_approval` checks the law, current policy,
     and eligibility before submission (`runner.py:509-733`).
   - `paper` does not enter the execution path.
   - `dry_run` creates a simulated receipt without calling the submission path
     (`runner.py:434-442`).
   - `live_guarded` calls `submit_order`, waits for a final state, and records the receipt (§8.2).
5. Lifecycle legality. Every record walks the explicit transition table
   (`veridex/execution/models.py:48-73`); an illegal skip/backward transition raises
   (`models.py:134-155`).

Failure isolation. In the standalone runner, execution starts only after sealing, verification,
and anchoring. An execution error, such as a venue outage or an adapter that is not connected,
returns the intact proof with `receipts=[]`. The proof can already have an on-chain anchor. The
non-sealed `ops` channel records the cause (`veridex_agent/run.py:414-432`; pinned by
`tests/test_standalone_run.py:284`, `test_standalone_lane_failure_preserves_sealed_proof`). An
execution failure can degrade execution; it can never vaporize a proof.

---

## 7. Price units and display rules

### 7.1 Price-unit rule: Veridex uses decimal odds

Venues price in incompatible native units. Polymarket's book is denominated in share prices
`q ∈ (0,1)`; other books quote implied odds. The trust core consumes exactly one unit: decimal
odds (`veridex/law/edge.py` computes `p·price − 1`; the policy gate and the UI read the same
unit). Adapters convert native prices to decimal prices exactly once at the venue boundary,
once, and the native value survives only as an audit field.

The quote contract requires this (`veridex/venues/base.py:43-69`): `Quote.price` is decimal odds
for the cost to fill `for_size`, not a midpoint.
`Quote.native_price` is the venue-native value it derived from, audit-only. There is no ambiguous
`.price` whose unit depends on the venue. The same split exists on `OrderStatus`
(`base.py:112-131`) and in the book levels (`QuoteLevel.native_price`, raw depth, never an edge
input, `base.py:27-41`). On the write side the inversion happens once at submit:
`round_to_tick(1/order.price)`. A decimal-odds value never reaches the wire
(`veridex/venues/polymarket.py:530-548`, §8.2). A native `q` leaking into `.price` would silently
corrupt every later edge, slippage, and policy number (`polymarket.py:14-17`). Separate fields
prevent this error.

### 7.2 An adapter must declare `real_venue_quote`

The POLICY_RESULT payload reads `real_venue_quote` from one explicit class marker,
`PROVIDES_REAL_VENUE_QUOTE = True` (`veridex/venues/polymarket.py:350-354`). Only a real venue
adapter can declare it. `_is_real_venue_quote` reads the marker and fails closed
(`veridex/execution/runner.py:75-110`). The offline `FakeVenueAdapter` returns a fixed 2.05 decimal
price, but its quotes still read `real_venue_quote: false`
(`tests/test_execution_safety_gates.py:260-281`). A future adapter that wants the flag must
declare it and meet the live-path requirements in section 9.

### 7.3 The frontend display gate

An edge number renders only when a genuine venue quote backs it:
`hasRealVenueQuote(s) = s.real_venue_quote === true && venue_decimal_price != null &&
executable_edge_bps != null` (`apps/web/lib/edge-gate.ts:16-18`). The gate keys on the
real-quote *signal*, never merely "a number is non-null". A Fake/paper quote's numbers must
never be presented as edge (`edge-gate.ts:1-7`). Fail-closed: any missing piece ⇒ no edge shown.

### 7.4 Mispricing gap and executable edge are separate values

- Mispricing gap (`mispricing_gap_bps`, `veridex/execution/legibility.py:41-57`) =
  `fair_prob_bps − round(10000/venue_decimal_price)`. A *probability-space dislocation*.
  Explanatory only; never labeled "edge," never scored.
- Executable edge (`veridex/law/edge.py:30-47`) = `round((p·price − 1)·10000)`. An
  *expected-value* quantity at the actual venue price, for the size that submits. It gates
  execution; it is never a score.

At the fair decimal price `1/p` both are exactly 0. A consistency property that holds only
because `prob_bps` is already de-margined and never re-vigged (`legibility.py:15-18`). Both travel
together on the post-quote POLICY_RESULT payload (`runner.py:395-412`) and are defined distinctly
in the single-source UI glossary (`apps/web/lib/glossary.ts:13-19`), which screens must pull from
verbatim.

### 7.5 Provenance travels WITH numbers

The judge demo records the data source at every step
(`scripts/demo_phase2d.py`):

- The synthetic pack records `capture.synthetic: true` and
  `capture.provenance: "synthetic-illustrative"` in `pack.json` (`demo_phase2d.py:143-148`). These
  fields stay outside the data-file `content_hash`, so they do not change run IDs.
- `_pack_provenance` (`demo_phase2d.py:152-181`) reads the label and fails closed.
  It treats the pack as synthetic if either the Boolean field or provenance text says synthetic.
  A marked non-synthetic pack reads as captured odds, with the paper or backtest limit. An
  unmarked pack reads `"unknown-provenance"` with a warning. It is never promoted to
  "real"/"captured" (`demo_phase2d.py:163-165, 180-181`).
- The manifest entry, console summary, and pack block show the data label beside each CLV value
  (`demo_phase2d.py:16-22, 68-74`).

---

## 8. Venues: the adapter interface and Polymarket

### 8.1 The VenueAdapter interface

`VenueAdapter` (`veridex/venues/base.py:271-355`) is a Python `Protocol` with four asynchronous I/O
methods. `quote_market(market_ref, for_size)`, `submit_order`, `get_order_status`,
`cancel_order`. Plus the sync, pure `normalize_receipt` bridge into the trust-path
`ExecutionReceipt`. HTTP imports must be lazy inside the async methods so importing any adapter
module is offline-safe.

Fill rules are part of the interface:

- `Order.tif` is `Literal["FAK", "FOK"]`. GTC is unrepresentable for this path
  (`base.py:72-97`); `client_order_id` is a required idempotency identity.
- `poll_order_terminal` (`base.py:187-225`) polls until a *terminal* native status or timeout, and
  on timeout returns the last observed status unchanged. It never fabricates a fill. A
  non-terminal status surviving to the receipt boundary maps to `UNRESOLVED`
  (`map_venue_status`, `base.py:150-184`). `UNRESOLVED` means that the final state is unknown. An
  UNRESOLVED live receipt counts as an executed *failure* for the breaker
  (`veridex/execution/runner.py:62-73`). Terminality is judged by native strings
  (`TERMINAL_STATUSES`) decoupled from the status map, so transient states poll through correctly.
- Elapsed time accumulates from `interval_s`, not a wall clock, so an injected no-op sleep makes
  polling deterministic in tests.

`veridex/venues/sx_bet.py` contains a second adapter skeleton. Its `FakeVenueAdapter`
(`sx_bet.py:85+`) is the fixed offline venue used by dry-run and offline tests. The constructor
selects fill, partial, reject, or pending behavior and returns a 2.05 decimal price. The real SX
adapter remains disabled by configuration. Future venue adapters must follow the same contract.

### 8.2 Polymarket: read and write

`PolymarketAdapter` (`veridex/venues/polymarket.py:331-615`) is bound at construction to a
resolved market + side + default size, with an injected book client (read) and optionally a write
client. Market resolution uses the public Gamma API (§8.3). Order-book reads and orders use the
pinned, MIT-licensed Polymarket CLOB client under
`veridex/venues/_vendor/polymarket_clob/`. The local copy changes import paths only. Its source,
file mapping, and license are in `veridex/venues/_vendor/README.md`. The reviewed bytes ship with the repo
rather than floating on a pip dependency.

The read path fetches the book for one side's token (`polymarket.py:392-468`). It drops malformed
levels and levels with zero size (`polymarket.py:175-195`). It uses the local order-book class to
sort the snapshot, but does not call helpers that fail on an empty book
(`polymarket.py:446-468`). `_fill_to_size` walks the ladder and calculates the average native fill
price for `for_size` shares (`polymarket.py:198-227`). The adapter converts that value to decimal
odds once. An empty, one-sided, or too-small book
returns an explicit no-price result: `price=0.0` (the sentinel that the edge law treats as no edge),
`size=0.0`, `native_price=None`. It does not return a midpoint or a fabricated price
(`polymarket.py:422-433`).

Write path (fail-closed by default): `get_order_status` requires
`settings.polymarket_write_enabled` (default false); a real `submit_order`/`cancel_order`
also requires `dry_run=False` (the safe default is `True`) and an injected write
client. The `_require_armed` triple gate (`polymarket.py:498-511`). When armed:

- Submit converts decimal odds → native share price → tick-rounded (`polymarket.py:530-533`), with
  a defense-in-depth guard: a native price outside `(0,1)` refuses before the wire
  (`polymarket.py:534-540`). The venue would also reject it, but the money path never relies on
  the wire to catch a pathological price. Orders go out FAK.
- Status reads the real matched fill from the venue's order record: `filled_size` is
  `size_matched`, `native_price` the matched price (audit), `price` its decimal inverse. The
  request size is never echoed as a fill (`_order_status_from_raw`, `polymarket.py:297-323`).
  Reconciliation trusts the matched-size *number* over the status *label*
  (`_reconcile_status`, `polymarket.py:276-294`): a positive match is a fill regardless of label;
  an unmatched live/resting label stays non-terminal so polling times out to UNRESOLVED rather
  than guessing.

### 8.3 The resolver: real market structure, fail-closed selection

`resolve_market` (`veridex/venues/polymarket_resolver.py:211-292`) converts a structured reference,
such as `"1X2|home|full"`, `"1X2|away|full"`, `"1X2|draw|full"`, or `"OU|<line>|full"`, into
on-chain identifiers. `ResolvedMarket` contains the condition id, yes/no token ids, tick size, and
`draw_market` flag; `polymarket_resolver.py:130-149`).

This code was checked against the live Gamma API (T13b,
`polymarket_resolver.py:8-30`): a World Cup fixture slug names an *event* containing many markets.
1X2 uses three separate Yes/No markets. One covers each team and one covers the draw. The O/U
totals ladder lives on the sibling `-more-markets` event. An OU lookup fetches that event and does
not fall back across events (`_lookup_slug`, `polymarket_resolver.py:312-320`). Selection rules:

- `1X2|home` / `1X2|away` match the "Will \<TEAM\> win…" market by normalized team name
  (accent-stripped, punctuation-collapsed, alias-mapped. "USA" → "United States", "Bosnia &
  Herzegovina" ≡ "Bosnia and Herzegovina"; `_normalize_team` + `_TEAM_ALIASES`,
  `polymarket_resolver.py:86-127`), never positionally. Missing team identity fails closed.
- `1X2|draw` selects the "…end in a draw?" market and flags it `draw_market=True`; a live
  `side="draw"` maps to that market's YES token (DRAW = YES on the draw binary), and
  `side="draw"` on any *other* market raises rather than routing to a wrong YES
  (`side_to_token`, `polymarket_resolver.py:194-203`).
- `OU|<line>` matches the numeric line on full-match markets only. Half/period totals and
  single-team totals are excluded by pattern (`_match_ou`, `polymarket_resolver.py:414-449`).
- Zero matches, multiple matches, an unknown reference type, an unsupported
  period, or any malformed field ⇒ `MarketUnavailable` (`polymarket_resolver.py:152-158,
  323-374`). The resolver never guesses a token. A wrong selection would route a real order
  to the wrong outcome.

### 8.4 Fixed away-side token error

Before the fix, one label set described both the market outcome and the requested bet side. The
code placed `"away"` in the NO set because it treated home and away as Yes and No. However,
`1X2|away` resolves the market that asks whether the away team will win. Its YES token means the
away team wins. The old mapping sent an away bet to the away-loses token.

A reviewer found the error by comparing the resolver with the live market structure before the
write path was connected. No order used the bad mapping.

The fix gives each meaning its own label set. `_OUTCOME_YES_LABELS` and `_OUTCOME_NO_LABELS` parse
market labels. `_SIDE_YES_LABELS` and `_SIDE_NO_LABELS` map the requested side to a token
(`veridex/venues/polymarket_resolver.py:64-81`). End-to-end tests in
`tests/test_polymarket_resolver.py` cover the away side.

The safety checks in §9 decide whether an order may run. The resolver decides which token the
order uses. A selection error can pass every later safety check, so the resolver raises
`MarketUnavailable` instead of guessing.

### 8.5 Write preflight: three-state result and `live_ready`

`run_preflight` (`veridex/venues/polymarket_preflight.py:175-370`) evaluates every real-order
precondition as a NAMED check with a tri-state verdict: `ok ∈ {True, False, None}`, where
`None` means "operator must verify. This code cannot" (`PreflightCheck`,
`polymarket_preflight.py:87-99`). Checks: `market_mapped`, `wallet_funded_usdc`,
`usdc_allowance`, `ctf_approval_exchange`, `ctf_approval_neg_risk`, `sig_type`,
`egress_reachable`, `kill_switch_ready`, `liquidity` (the only quote-dependent check. Skipped
with zero quote I/O when any cheap check fails, `polymarket_preflight.py:330-344`),
`dry_run_state` (informational), `operator_fak_smoke`.

Two verdict aggregates with deliberately different semantics
(`polymarket_preflight.py:363-370`):

- `report.ok` = AND over every check *with a boolean verdict*. `ok=None` items are excluded,
  so `ok=True` can NEVER arm live (it does not mean the operator confirmed anything).
- `live_ready` = `ok` AND `ctf_approval_neg_risk is True` AND `operator_fak_smoke is True`. Both
  operator-verify checks must be explicitly confirmed. Fail-closed default: `False`.

The bug this tri-state fixed. The neg-risk exchange is a separate contract needing its own
ERC-1155 approval, and the vendored balance-allowance interface cannot distinguish it. It has
no neg-risk selector. An earlier version returned a boolean "pass" for that check, which merely
mirrored the regular-exchange approval and fabricated a pass for an operator who had approved
the regular exchange but not the neg-risk one. The fix uses `ok=None` with an
explanation in the detail string, operator-suppliable as an explicit `True`/`False`
(`polymarket_preflight.py:278-299`). The 1-share FAK smoke is likewise recorded pending and
never auto-run (`polymarket_preflight.py:352-361`); it is a human decision by design
(`scripts/polymarket_smoke.py`, gated by `POLYMARKET_SMOKE=yes` + `POLYMARKET_WRITE_ENABLED`. deliberate friction; `docs/operator-runbook.md`).

---

## 9. The live-money conjunction

### 9.1 Mode labels

Source and execution are two separate fields. A total function labels every valid pair.
An unmapped pair raises rather than guessing (`mode_ladder_label`,
`veridex/backtest/report.py:60-80`):

| `source_mode` × `execution_mode` | Label |
|---|---|
| replay × (none) | Replay |
| replay × paper | **Backtest** |
| live × paper | Live Paper |
| live × dry_run | Dry Run |
| live × live_guarded | Live Guarded |

A replay cannot read as "Live," and a dry run cannot read as an executed order. The Polymarket
adapter starts with `dry_run=True` (`veridex/venues/polymarket.py:366`). Writes stay disabled until
an operator sets `POLYMARKET_WRITE_ENABLED`. Studio defaults to `execution_mode="paper"`
(`veridex/deploy/preflight.py:93`). The standalone runner defaults non-paper runs to `dry_run`
(`veridex_agent/run.py:342`).

### 9.2 The full conjunction for one real order

A real Polymarket order requires every clause below; missing any one degrades the run to a
dry simulation:

1. `execution_mode == LIVE_GUARDED` is the first condition. The route selector arms
   only inside `if execution_mode == ExecutionMode.LIVE_GUARDED and _live_arm_gate(live_deps) is
   None:` (`veridex/competition/service.py:191-210`). Any other mode, including `paper` or a future
   fourth `ExecutionMode` value, uses the Fake-adapter dry route. A parametrized test supplies
   unexpected mode values with fully
   armed deps and asserts no arming (`tests/test_service_live_path.py:258`).
2. Operator-supplied `LiveExecutionDeps` (`service.py:97-126`). The armed real-venue adapter
   bundle. Absent (the default `None`) ⇒ degrade, reason `missing_live_deps`.
3. `live_ready is True`. The preflight verdict that itself requires the two explicit operator
   confirmations (§8.5). Not `True` ⇒ degrade, reason `live_ready_false`.
4. A genuine real-venue adapter. The `PROVIDES_REAL_VENUE_QUOTE` marker check
   (`service.py:152-153`). A Fake ⇒ degrade, reason `non_real_adapter`.
5. The adapter's own second lock. Even a routed order must pass `_require_armed` inside the
   adapter. Write-enabled AND `dry_run=False` AND an injected write client
   (`veridex/venues/polymarket.py:498-511`). The route and adapter locks must both open.
6. Run-time guards. An OPEN breaker denies pre-quote with zero venue I/O
   (`veridex/policy/gate.py:102-105`; end-to-end at `tests/test_service_live_path.py:338`); the
   live-only `max_stake_live_guarded` cap applies (`gate.py:110-113`;
   `tests/test_execution_safety_gates.py:231-258` proves it engages live and not on dry-run);
   quote-size coupling (§6.4); and the resolver's `MarketUnavailable` fail-closed rule (§8.3).

The three money gates beyond the mode conjunct live in ONE predicate. `_live_arm_gate`
(`service.py:135-154`). Read by *both* the arm decision and the degrade telemetry, so the arm
outcome and the recorded reason can never disagree (single authority again, at the routing layer).

### 9.3 No HTTP path passes live deps

`POST /competitions/{id}/start` calls `start_competition(...)` with no `live_deps` argument
(`veridex/api/router.py:1525`). The parameter exists only on the Python API
(`service.py:300-307`). Only an operator can start the real-money path. The operator must build the
armed adapter and preflight verdict in code and hand them to
`start_competition` directly (`docs/operator-runbook.md`, step B6). No HTTP request, no deployed
agent, and no LLM proposal can arm the live path, because the arming inputs simply do not exist on
any wire interface.

### 9.4 An unarmed live request records its fallback reason

A configured `live_guarded` run that fails a money gate does not error and does not pretend: it
runs as a dry simulation AND emits an `EXECUTION_ROUTE` telemetry event. `{requested_execution_mode: "live_guarded", effective_execution_mode: "dry_run",
degraded_because_not_armed: true, degrade_reason: <enum>}`. Persisted before broadcast,
`evidence=False`, never sealed (`service.py:516-534`;
`build_execution_route_event`, `events.py:327-366`). The reason enum is exactly the
`_live_arm_gate` vocabulary: `missing_live_deps | live_ready_false | non_real_adapter`. An auditor
reads the degrade in the log instead of inferring it from config-vs-events; pinned end-to-end for
each reason by `tests/test_service_live_path.py:393-449`.

### 9.5 Status: no real order has ever been placed

The path is built and tested, and reviewers tried to find safety errors. No real-money order has
been placed. A human operator must choose to run the first one-share FAK smoke. It has
deliberate friction (env-gated script, wallet funding, on-chain approvals, then explicitly setting
`neg_risk_approved=True` / `fak_smoke_passed=True` into the preflight). The full sequence is
`docs/operator-runbook.md` Part B. The runbook defines the acceptance rule: a
smoke that comes back `dry_run` means the path was *not armed* and counts as a failed smoke,
never a pass.

---

## 10. Strategies: Momentum v1 and Sharp Momentum v2

The Arena and its replay and verification code do not depend on one strategy. SharpMomentum v2 is
one strategy in the set. This section gives more detail because it exercises the propose-only
contract. The set also includes
the `CumulativeDriftAgent` (the agent behind the featured 18-fixture real-data result, §12.2), the
market-making / QuoteGuard maker, and LLM-proposer variants. Every one of them only *proposes*; the
law scores them all the same way.

### 10.1 The strategy contract: propose, never grade

Every strategy is an `Agent` with an async `decide(market_state) -> AgentAction`
(`veridex/runtime/orchestrator.py:80-95`). Whatever it writes into `params` beyond
`market_key` and `side`. Values such as `reason`, `confidence`, and `claimed_edge_bps` are
untrusted display data that the law records and ignores (§4.1). Strategies keep state only for
ticks already seen and are fully
deterministic, so a `reproducible` proof mode is earnable (`veridex/strategies/momentum.py:13-17`).

### 10.2 Momentum v1 baseline

v1 (`MomentumStrategy`, `momentum.py:95-153`) flags the strongest-rising side whose net
`last − first` de-vigged probability move over a lookback window clears `min_momentum_bps`, with
deterministic tie-breaking (`select_momentum_action`, `momentum.py:49-92`). It is deliberately
naive. It false-positives on ordinary volatility that merely ends higher than it started
(`momentum.py:185-188`). It remains the baseline in the golden tests (§10.6).

### 10.3 SharpMomentum v2 line-movement detector

`SharpMomentumStrategy` (`momentum.py:251-433`) is a false-positive-controlled line-movement
shock detector, not an oracle. Per `(market_key, side)`, each tick flows through six stages
(`_score_side`, `momentum.py:325-372`; the pure math in `veridex/strategies/sharp_stats.py`):

1. Logit-space level. `logit(p) = ln(p/(1−p))` uses a symmetric clamp
   (`sharp_stats.py:41-54`). `_LOGIT_EPS = 1e-6` keeps a bad 0 or 1 feed value from creating a large
   false jump (`sharp_stats.py:26-31`). Probabilities move additively in log odds, which makes the
   move size comparable across starting levels. A 2%→3% move and a
   50%→51% move are not the same event, and logit space says so.
2. EWMA smoothing of the level (`s = α·x + (1−α)·s_prev`, applied incrementally,
   `momentum.py:343-345`) denoises single-tick spikes; the per-tick *movement* is the smoothed
   delta.
3. Robust z-score of the latest movement vs its own history: median/MAD with the 1.4826
   consistency constant, and the scored point excluded from its own reference
   (`robust_z`, `sharp_stats.py:83-111`). Median/MAD has a 50% breakdown point. A lone outlier in
   the window cannot corrupt the estimate the way a mean/std z would be corrupted. The scale
   floor matters for sports: a perfectly flat market has MAD = 0, and an unfloored z would
   return 0.0 and miss a flat market that suddenly changes price. The floor
   turns that jump into a finite, large z.
4. Directional Page-Hinkley change-point confirmation on the smoothed level
   (`PageHinkley`, `sharp_stats.py:114-168`). The original implementation returned one Boolean
   value that meant "a change-point fired." A downward change-point could therefore confirm an
   upward action. The return type now includes direction through
   `Literal["up","down"] | None` (`sharp_stats.py:38`). The class rejects a downward change as
   proof of an upward move. A regression test confirms that a down-then-up bounce does not fire
   the up side (`tests/test_momentum_v2.py:119`). The v2 gate requires `ph_dir == "up"` exactly
   (`momentum.py:368-369`).
5. Persistence confirmation. At least 2 of the last 3 smoothed movements share the shock's
   direction AND their cumulative logit move clears `persistence_logit`
   (`_persists_up`, `momentum.py:313-323`; the 2-of-3 constants are fixed invariants, not knobs,
   `momentum.py:244-248`). Both gates must pass. A lone PH trip (single spike)
   or lone persistence run (slow drift) is not enough. The false-positive reduction *is* the
   point (`momentum.py:365-371`).
6. Warmup, min-samples, and cooldown. No action occurs before `warmup_ticks`; no z occurs before
   `min_movements` per-side samples; a fired market is suppressed for `cooldown_ticks`
   (`momentum.py:355-359, 409-413`). Strongest z wins per tick, deterministic tie-break
   (`momentum.py:417-418`).

All ten behavioral parameters enter `config_hash`. Alpha, z_threshold, ph_delta, ph_lambda,
cooldown_ticks, warmup_ticks, min_movements, lookback, scale_floor, persistence_logit
(`sharp_momentum_agent`, `momentum.py:488-499`; pinned by
`tests/test_momentum_v2.py:254`). Same config ⇒ same sealed identity ⇒ reproducible backtests.

The market universe is gated to clean families. 1X2 and totals; player props are deferred
(noisier, less liquid price processes). Via `is_clean_family` and the `CLEAN_FAMILY_PREFIXES`
tuple, which now includes the real TxLINE totals key `OVERUNDER_PARTICIPANT_GOALS` after the
real-data run exposed its absence (`momentum.py:213-232`; §12.2).

### 10.4 Source and validation

The design is grounded in the line-movement literature. The claim class is "sharp, sustained
repricing carries information about the closing line" (Simon 2024, *Management Science*), not
"this model predicts soccer." Validation is by operating-curve tapes
(`tests/_sharp_momentum_tapes.py` + `tests/test_momentum_v2.py:81-132`): null noise stays under a
false-positive budget; an injected sharp move fires in the correct direction; slow drift is
quieter than v1; a single outlier never fires; sustained repricing fires after warmup; and v2
stays quiet on a tape where v1 demonstrably false-positives.

Two tests check important properties: determinism (same ticks ⇒ same actions,
`test_momentum_v2.py:186`) and no lookahead. For every k, the tick-k decision on the prefix
`[:k+1]` equals the tick-k decision on the full tape (`test_momentum_v2.py:190-196`). Prefix
invariance is the precise statement that no decision ever depended on a future tick.

### 10.5 The detector can only propose

v2's z-scores and `claimed_edge_bps` (`int(round(z*100))`, `momentum.py:427`) are untrusted UX
metadata like any agent's claims. Surfaced in the Inspector's fenced block, never scored
(`test_momentum_v2.py:234-252`). The demo claim is calibrated to what the tests prove: "v2 reduces
naive-momentum false positives while still catching sustained repricing". Never "this proves
sharp money" (`momentum.py:208-211`).

### 10.6 Why v2 was wired additively

v1 remains the default and keeps its agent id (`momentum`); v2 is a separate agent id
(`momentum-sharp`) with distinct UI labels (`STRATEGY_LABELS`, `momentum.py:236-242`). The golden
fixtures pin sealed bytes that include v1's config-hash inputs. Renaming or replacing v1 would
have invalidated the byte-for-byte baseline that guards the *seal path* during exactly the period
when the runtime was being rebuilt. Deliberate choice: the byte-pinned goldens outrank naming
purity. The offline demo runs v2 explicitly (`scripts/demo_phase2d.py:45, 58`).

---

## 11. The deploy platform

### 11.1 Typed and bounded configurations

A Studio deploy submits a `DeployConfig` (`veridex/deploy/preflight.py:62-148`). It contains the
template, agent, strategy, modes, allowlists, policy, window, and ten v2 detector settings. The
pydantic request model rejects a non-numeric setting with HTTP 422 before hashing. The named
`config` preflight check enforces numeric bounds from `_NUMERIC_BOUNDS`
(`preflight.py:37-54`). For example, `alpha ∈ (0,1]` and `min_movements ≥ 2`.

The cross-field validator requires `lookback ≥ min_movements` for
`momentum-sharp` (`preflight.py:197-198`, mirrored in the runner config's model validator,
`veridex_agent/config.py:89-101`). Both fields can be individually valid while their combination
cannot work. A lookback window that cannot retain enough samples for `robust-z` to fire produces
an agent that is deployable, hashable, and permanently silent. Rejecting valid-but-inert configs
before deployment prevents this silent configuration error.

### 11.2 Named deployment checks

`run_deploy_preflight` (`preflight.py:279-309`) is pure and offline over already-fetched inputs,
returning four named checks: `config` (bounds + cross-field), `feed_health` (mode-aware: a replay
deploy verifies its replay *source* resolved to non-empty ticks; a live deploy fail-closes on a
disconnected or stale feed, `preflight.py:205-233`), `market_mapped` (required only for
`live_guarded`; `ok=None` not-applicable otherwise, `preflight.py:236-253`), and `policy_limits`
(sane caps; a non-paper deploy with an empty market or venue allowlist is rejected as
nothing-to-trade, `preflight.py:256-276`).

The route (`veridex/api/deploy.py:269-310`) turns any `ok is False` into a 422 naming every
failing check, with the full check list in the response body. On failure: no instance row is
persisted and no run starts. A refused deploy leaves zero state. `config_hash` is pinned only
after validation passes (`deploy.py:312-321`).

### 11.3 Tracked asynchronous deployment

On a passing preflight the route mints `run_id` up front, persists the instance, then launches the
run as a tracked `asyncio.Task` and returns immediately. The response is exactly
`{instance_id, config_hash, policy_hash, run_id}` (`DeployResponse`, `deploy.py:57-70,
342-373`); no handles, secrets, or traces cross the wire. The task set lives on `app.state` and is
cancelled on shutdown via the lifespan hook (`cancel_deploy_tasks`, `deploy.py:376-389`). A
done-callback logs any background failure with the run id and full `exc_info`. A failed deploy
run is never lost to asyncio's GC warning, and an operator can explain why a subsequent
`/runs/{id}/verify` 404s (`deploy.py:347-366`).

### 11.4 The durable AgentInstance

The store is the source of truth; `app.state` holds only task handles (`deploy.py:183-186`).
Ordering is persist-then-launch (`deploy.py:336-345`): the durable row exists before the run
starts, so a deployed instance is never app-state-only and survives a process restart. Loadable
from a *fresh* store after `app.state` is cleared (exercised by `tests/test_deploy_endpoint.py`;
the Postgres round-trip is the one operator rehearsal step, `docs/operator-runbook.md` Part A).

The record (`veridex/deploy/instance.py:78-125`) pins: submitted + effective configs,
`config_hash`, `policy_hash`, modes, allowlists, and `run_id`. It also stores the named preflight
results that controlled the launch, so "why did this agent
launch?" is answerable from the durable record alone. Lifecycle: `PENDING → RUNNING →
SEALED | FAILED` (`DeployStatus`, `instance.py:25-42`), with the status vocabulary single-sourced
into the store's CHECK constraint (`deploy_status_values`, `instance.py:66-75`) so the enum and
the database can never drift. A shutdown-cancelled run stays `RUNNING` because it was
running when the process died (`deploy.py:252-254`).

`last_failure_reason` is a controlled enum. `preflight_failed | seal_failed | lane_failed |
runtime_error` (`DeployFailureReason`, `instance.py:45-63`). Raw tracebacks go to the server log
only; a framework trace shape can never leak through the durable record or a response
(`deploy.py:212-265`).

### 11.5 The single runner interface

`veridex_agent/run.py::standalone_run` (`run.py:333-458`) is THE one runner: it dispatches on
`window` to compose either the replay seal (`_seal_replay`, byte-identical to the pre-deploy
standalone core, `run.py:127-190`) or the live seal (`_seal_live`, which calls
`run_live_window` rather than re-implementing the live composition, `run.py:193-232`), then the
shared tail: self-verify, the optional downstream execution path, and the non-scoring
agent-instance pin (`config_hash` + `policy_hash` + window + modes, `run.py:435-442`).

The deploy endpoint calls it (`veridex/api/deploy.py:225-251`), the CLI calls it
(`veridex_agent/cli.py:42-101`). `veridex-agent run --config agent.toml` prints
`[VERIFIED] run_id=… manifest_hash=…`), and the SDK/Docker path is the same CLI
(`docs/deploy-your-own-agent.md`). Agent construction likewise flows through the single
`build_agent` dispatch (`veridex_agent/config.py:132-164`; the route maps its wire config onto
`AgentRunConfig` in exactly one place, `deploy.py:111-151`). There is no separate deploy path.
This also explains why an earlier defect ("the deploy loop only worked with test-injected
dependencies") could be fixed once, at the interface: the default app resolves a real replay source
(the deterministic in-code demo fixture) when no deps are injected (`deploy.py:188-199`), so the
headline Studio flow works in the real app with zero credentials.

### 11.6 One flow to proof

The system knows the `run_id` before sealing. At seal time,
`standalone_run(store=..., run_id=...)` saves the run under that ID (`deploy.py:225-251`). A
deployed run, arena run, and demo run all use `POST /runs/{id}/verify` (§5.4).

---

## 12. Backtesting and the real-data experiment

### 12.1 The backtest engine is the runtime

There is no external backtest library and no second engine: a backtest is a ReplayPack replayed
through the same `CompetitionRun` the live loop drives (`veridex/backtest/runner.py:1-10`).
`run_backtest` loads pack ticks through the normalizer with hash checking enabled
(`runner.py:38-96`). A changed pack does not replay. The pack `content_hash` and window ID set the
run ID as `bt_{hash[:12]}_{window_id}` (`runner.py:69-71`). The same pack and window therefore
produce the same sealed bytes. The runner feeds each decision tick, uses the final tick as the
`pre_match` close, and finalizes. Agents do not act on that closing tick.

The `BacktestReport` reads only the sealed run (`veridex/backtest/report.py:132-189`). It does not
read a venue, feed, or language model. It records the pack ID, `content_hash`, `run_id`,
`evidence_hash`, mode, and full CLV distribution. It also records the edge threshold sweep,
`law_valid_rate`, unset `policy_pass_fail_rate`, zero paper slippage and costs, and
`real_executable_edge_bps = None`. An explicit null on the fake/paper venue, never a
fabricated number (`report.py:17-20, 169-170`).

### 12.2 What the research established

The product keeps null and negative results. It does not turn them into zeroes or omit them from the
record.

| Test | Result | What the result supports |
|---|---|---|
| **Sharp Momentum v2 on one finished fixture** | Two totals actions fired after a real market-key fix. Both had a suspended close, so CLV stayed `None`. | The scorer rejects a result when the required close is unavailable. |
| **Run-001 cumulative drift on 18 fixtures** | The first sample averaged +61.19 bps CLV. A fixed out-of-sample test on two finished fixtures changed to −254 bps on the TxLINE-close measure and was near zero against settled outcomes. | Keep the strategy as a benchmark. Do not promote an edge claim. |
| **Run-002 venue comparison** | The estimate fell from +607 bps in the lowest probability band to +33 bps in the highest band. The pattern matched a probability-scale difference, not a strategy-specific advantage. | It does not show executable venue edge. The data used estimated mids, not fills. |
| **Maker Arena R1 on 18 fixtures** | `txline-fair-mm` had 129 bps toxicity loss and `naive-mm` had 172 bps. The difference was 43 bps, with a 34 to 52 bps interval. | It shows a quote-quality difference for this test. It does not show fills or profit. |
| **Historical maker and taker tests** | The tested taker signal was null. The tested passive maker variants were negative or unresolved under their stated data limits. | Do not claim a repeatable profitable edge from these tests. |

These tests also found real input and accounting errors. The fixes include the real TxLINE totals
key, the scored-action confidence count, timestamp units, venue market identity, and external
settlement checks. The sealed pipeline kept the failed and unavailable results visible.

### 12.3 Research records

The detailed methods, fixture counts, confidence limits, and open questions live in these records:

- [Research decision log](research-journey.md)
- [Market-making research findings](mm-research-findings.md)
- [TxLINE integration feedback](txline-feedback.md)
- [Submission account](submission.md)

This document keeps the implementation design in the main reading path. The research records keep
the experiment history and the evidence limits.

---

## 13. The frontend

### 13.1 Contracts-first wire types and adapters

The API client (`apps/web/lib/api.ts:1-16`) reads the fixed contract in `lib/wire.ts` and maps it to
screen data. The frontend does not recalculate laws, scores, or checks. Tests confirm that all
seven check states remain intact, CLV stays outside checks, leaderboard confidence fields remain,
and verification fields reach the screen model. Comments identify contract fields that the screen
cannot represent.
Fields that the frozen contract does not carry stay at their defaults or come from their actual sources.

The WebSocket client (`apps/web/lib/ws.ts:1-20`) consumes the canonical event log only (ops
telemetry is a separate channel and never enters the projection), normalizes the real
`CompetitionEvent` wire frame. A sequence gap or slow-client buffer overflow emits a gap notice
and disconnects so the cockpit reloads the saved log.

### 13.2 Display rules for unavailable data

- Unsupported fields do not render. Missing optional telemetry renders as unavailable, not a fabricated
  value (`veridex/runtime/runtime_events.py:35`).
- Replay is never dressed as live. Mode labels come from the total ladder (§9.1) and the
  glossary distinguishes source vs execution mode (`apps/web/lib/glossary.ts:33-40`).
- The "Config pinned ✓" affordance deliberately computes NO client-side hash. Real hashes come
  only from the backend at deploy/seal time; a client-computed digest would be a fake proof
  affordance. The Studio and competition-create screens render the words "Config pinned ✓" with a
  frozen-at-create caption and the tests assert no 0x-prefixed digest may ever appear there
  (`apps/web/components/screens/StudioScreen.test.tsx:136-152`,
  `CreateCompetitionScreen.test.tsx:107-113`; glossary entry `config_pinned`,
  `glossary.ts:49-52`: "post-run hashes live on the Proof Card").

### 13.3 The untrusted-LLM fence in the Inspector

The Decision Inspector puts the proposal beside the recalculated result. The backend puts
`reason`, `confidence`, and `claimed_edge_bps` in `untrusted_llm_metadata`
(`veridex/api/router.py:1020-1094`). The UI labels that block `NOT AN INPUT TO SCORE`. Separate
columns show the model output and the law result.

### 13.4 Edge display rule and shared glossary

§7.3 covers the gate (`lib/edge-gate.ts`). The glossary (`lib/glossary.ts:1-3`) is single-source
by a source comment: "This text IS the doctrine. Screens MUST pull from here, never inline their own
microcopy. Do not paraphrase." Every term of art a screen shows (fair value, mispricing gap,
executable edge, CLV, window CLV, pending, checks-vs-metrics, proof mode, Kelly, seq, anchor)
resolves to one pinned definition.

### 13.5 Shared design tokens

The design system is single-source tokens with build-enforced conformance. No raw hex in
components. Token-conformance tests enforce this rule in
`apps/web/__tests__/token-conformance.test.ts`. This is the same pattern used throughout the
product: one source defines the rule, and a test detects drift.

---

## 14. The trust-boundary registry

This table lists each fixed security rule and where the code enforces it. User configuration and
agent output cannot change these rules.

| # | Invariant | Meaning | Enforced at |
|---|---|---|---|
| 1 | **Checks ≠ metrics** | CLV is a metric, never a CheckId; checks certify the record, metrics rank performance | Frozen 7-member enum (`veridex/checks/result.py:22-31`); metrics in a separate block (`checks/build.py:518-558`); UI mapping tests keep CLV out of checks (`apps/web/lib/api.ts` tests) |
| 2 | **No hardcoded PASS** | Every check recomputes from sealed data and can fail; fail-closed on exception | Each builder in `checks/build.py` (§5.2); tamper tests in `tests/test_checks_integrity.py` |
| 3 | **Telemetry never sealed** | Runtime/ops events can never enter evidence, scores, or ranks | RuntimeEvent lacks `sequence_no`/`evidence`/`payload_hash` (`runtime/runtime_events.py:1-13`); feed health rule (`ingest/feed_health.py:8-11`) |
| 4 | **Receipts non-scoring** | A fill can never become proof or skill evidence | `evidence=False` constructors (`competition/events.py:369-448`); `receipt_separation` check (`checks/build.py:448-475`); causal-inertness tests (§5.5) |
| 5 | **CLV-only ranking** | Confidence, Kelly, eligibility, anchor status never enter a rank key | `_rank_key` in both `scoring.py:217-238` and `leaderboard.py:203-229` |
| 6 | **Unavailable states stay unavailable** | The system does not invent fills, closes, prices, labels, or data sources | `venues/base.py:187-225`; `runtime/live_runner.py:363-407`; `venues/polymarket.py:422-433`; `backtest/report.py:60-80`; `scripts/demo_phase2d.py:152-181` |
| 7 | **Pre-run config pinning** | `config_hash`/`policy_hash` are pinned before launch, only after validation | `api/deploy.py:312-339`; `veridex_agent/config.py:103-115`; `competition/service.py:268-297` |
| 8 | **Runtime-neutral proof contracts** | Any runtime feeds the same evidence/telemetry contracts via adapters; the proof layer doesn't know which runtime ran | `runtime/runtime_protocol.py`; `runtime_events.py:10-13` |
| 9 | **No secrets in repo/image** | Credentials live in typed config/env, resolved inside interfaces; receipts and configs are secret-free by contract | `veridex_agent/config.py:1-7`; `execution/models.py:76-95`; `ingest/txline_auth.py:1-9` |
| 10 | **Confidence keys off scored picks** | Abstentions can never dress up as a high-confidence record | `leaderboard.py:196-199`; `backtest/report.py:299-304` |
| 11 | **LLM boundary** | Zero LLM SDK imports in law/scoring/leaderboard/verifier/checks/ingest/policy; the explainer may import nothing *from* the trust path | Static AST audit (`verifier/import_audit.py`), run as a live check (`checks/build.py:92-113`) and as tests (`tests/test_explainer_boundary.py`) |
| 12 | **Single execution authority** | Only the policy gate decides; the runner never grows a shadow gate | Source-grep test (`tests/test_policy_gate.py:155-165`); single-authority `_live_arm_gate` at the route layer (`competition/service.py:135-154`) |
| 13 | **Sealed-prefix discipline** | Evidence hash covers exactly the sealed prefix; live stream is a verified projection of it | `runtime/evidence.py:19-36`; prefix-parity assertion (`competition/service.py:564-592`); store CHECK constraints on instance status (`deploy/instance.py:66-75`) |

---

## 15. Test method

### 15.1 Test-driven development

Trust-bearing modules were built test-first: the failing test exists before the behavior (visible
in module docstrings that name their driving tests, e.g. `runtime/evidence.py:3-4`,
`law/recompute.py:1`). Most tests use injected streams, close fetches, book clients, RPC clients,
and anchor functions. They need no provider credentials or network access. Database behavior tests
use the local PostgreSQL database described at the start of this document.

### 15.2 The golden byte-for-byte suite

§5.6 in full. One sentence for the interview: *every refactor since the baseline has left the
sealed bytes provably identical, because a four-line test compares the current runtime's output
byte-for-byte against committed fixtures* (`tests/test_orchestrator_golden.py:17-19`).

### 15.3 Tests that fail after a protected value changes

A verification test must fail when its guarantee breaks. The suite deliberately changes
`clv_bps` rows (§5.2), tests a false `pending_horizon` label
(`tests/test_checks_integrity.py:430-503`), a falsifiable manifest binding
(`tests/test_standalone_run.py:161`). It also tests expected absences. A Fake adapter with a plausible
venue price still reads `real_venue_quote=false` (`tests/test_execution_safety_gates.py:268`);
unexpected execution modes with fully-armed deps still never arm
(`tests/test_service_live_path.py:258`).

### 15.4 Source and boundary tests

- Trust-path import audit. AST-walks the seven trust targets for LLM SDK imports, asserting
  each target *exists* first so a deleted directory fails closed instead of passing vacuously
  (`checks/build.py:92-113`).
- Single-authority source grep. The runner's source may not contain `.allows(` or
  `circuit_open` (`tests/test_policy_gate.py:155-165`).
- Causal inertness. Dry-run vs paper over identical inputs: byte-identical scores and
  evidence blocks (`tests/test_standalone_run.py:220-256`); proof-card skill block identical with
  and without fills (`tests/test_execution_integration.py:165`).
- No-lookahead prefix invariance. Every prefix decision equals the full-tape decision
  (`tests/test_momentum_v2.py:190-196`).
- Persist-then-broadcast ordering. Asserted per event
  (`tests/test_evidence_broadcast.py:134`).

### 15.5 Errors found during review

Every task had a requirements review and a code review. Independent reviewers also tried to find
errors at release points. They found these errors before deployment:

1. The fabricated neg-risk preflight pass. A boolean the client couldn't actually back;
   fixed to tri-state `ok=None` operator-verify (§8.5).
2. The away side↔token swap. An away bet mapped to the away-loses token; caught while the
   live path was unwired (§8.4).
3. The confidence overclaim. WAIT abstentions counted as CLV sample (§4.5).
4. A deploy loop that only worked with test-injected dependencies. The default app had no
   real replay source; fixed at the single interface so the Studio flow works with zero
   credentials (§11.5).
5. A false-green environment break. A run that reads green because its environment silently
   changed under it is the same overclaim class; the golden generator's own determinism self-check
   (`tests/golden/generate_golden.py:127-135`) and env-independent fixtures
   (`generate_golden.py:31-34`) exist for exactly this reason.

Each fix has a regression test. Most also have a source comment that explains the error.

---

## 16. Design-decision ledger

This table records each major design choice, the rejected option, and the reason.

| Decision | Alternative rejected | Why |
|---|---|---|
| One run / N agents on identical inputs (`orchestrator.py:10-13`) | One run per agent | Head-to-head CLV comparability: same ticks, same per-market closing snapshot for everyone; rank differences are strategy, not feed luck. Also fixes a prior model where un-timeouted agent calls could hang the loop |
| Sealed-prefix hashing with a derived tail (§3.3) | Hash the whole event log including scores/receipts | Scores must be *recomputable* and receipts *non-scoring*; hashing them would freeze derived data into evidence and make "recompute fresh" meaningless. Instead: prefix sealed, tail derived, and `metrics_recomputed` catches doctored tail rows |
| `run_id` excluded from the evidence hash (§5.1) | Bind run identity into the hash | Identical inputs ⇒ identical evidence bytes. Third parties can re-run and compare; provable via the dry-vs-paper byte-equality test. Run identity binds at the manifest layer instead |
| Two-phase policy gate (§6.2) | Single-pass evaluation | Don't pay venue latency/exposure for an order deterministic policy would kill; and the single-pass design had a real inert-slippage bug (`gate.py:5-8`) |
| Pure frozen circuit breaker with injected clock (§6.3) | A stateful breaker service reading `time.time()` | Same events ⇒ same state: replayable, deterministic tests, no clocks/sleeps; the mutable cell is one small, visible carrier |
| Single execution authority + source-grep enforcement (§6.3) | Runner-side guardrails alongside the gate | Two gates drift; the deny reason must be minted in exactly one place, and a test greps the runner to keep it that way |
| Decimal-odds rule in the type (`Quote.price` + `native_price`) (§7.1) | Ambiguous `.price` in venue-native units | One internal price unit; a native `q` in `.price` corrupts every later number; separate fields prevent the error |
| `real_venue_quote` as an explicit class marker (§7.2) | Infer from a number's presence | A Fake adapter produces plausible numbers, so each real adapter must declare the flag |
| Additive v2 beside v1 (§10.6) | Rename/replace v1 and regenerate goldens | The byte-pinned goldens were guarding the seal path during the runtime rebuild; the safety net outranks naming purity |
| `ok=None` tri-state preflight (§8.5) | Boolean checks | A boolean for an unverifiable fact is a fabricated pass; `None` = "operator must verify" and can never arm live |
| Mode condition first (`service.py:191-210`) | Mode checks scattered at callers | A future fourth mode uses dry run by default; the unexpected-mode test checks this behavior |
| Dry-run fallback with a recorded reason (§9.4) | Reject an unarmed live run | Rejection loses the run and hides the cause. A dry-run fallback keeps the sealed proof and records an `EXECUTION_ROUTE` reason |
| Operator-direct-only live arming (§9.3) | An HTTP arming parameter with auth | Auth can be stolen or misconfigured; a wire interface that *doesn't exist* cannot be exploited. Real money enters only through code an operator writes |
| Persist-then-launch deploys (§11.4) | Launch-then-persist | A crash between the two must never leave a running run with no durable record; a refused deploy leaves zero rows |
| Controlled failure-reason enum (§11.4) | Persist raw tracebacks | Trace shapes leak stack internals through durable records and responses; the enum bounds the interface, logs keep the detail |
| Label-set decoupling in the resolver (§8.4) | One shared side/outcome vocabulary | The overlap held a real money-inverting bug; two meanings get two vocabularies |
| Provenance travels with numbers (§7.5) | A provenance page/footnote | A metric quoted apart from its provenance is an overclaim waiting to happen; the caveat rides inline on every interface, and unmarked never reads as real |
| Law refuses suspended/missing closes (§4.1, §12.2) | Impute last-known price | An imputed close creates a false score; `closing_suspended` and `closing_missing` record the cause, and pending is not zero |
| Window config sealed into evidence (§3.2) | Trust row labels | Score rows aren't hashed; sealing `{end_rule, horizon, end_ts}` lets the verifier re-derive `pending_horizon` and closes the relabel evasion |
| Persist-before-broadcast (§3.5) | Broadcast-then-persist (lower latency) | A spectator must never see an event that isn't durable; a crash can't strand claims that were shown but never sealed |
| One runner interface for deploy/CLI/SDK (§11.5) | A separate deploy runner | Parallel paths drift; one interface meant the injected-deps-only bug was fixable once, everywhere |
| Vendored, pinned venue client (§8.2) | A pip dependency | The exact reviewed bytes ship in-repo (MIT, provenance documented); no supply-chain float under the money path |
| FAK/FOK only; GTC unrepresentable (`base.py:96`) | Support resting orders | The receipt model cannot track the open-ended exposure of a resting order, so the type system forbids it |
| Confidence tiers off scored picks (§4.5) | Off law-valid decisions | A thousand WAITs must never read "high confidence"; the real-data run proved the failure mode exists |
| Backtest run id from `content_hash` (§12.1) | Fresh UUID per backtest | Same pack + window ⇒ same sealed run: reproducibility is a property, not a promise |

---

## 17. Glossary

| Term | Definition |
|---|---|
| **AgentAction** | The constrained, frozen decision an agent may emit: an action type plus params (`runtime/schemas.py:25-34`). The only channel from agent to system. |
| **AgentInstance** | The durable, pinned deployment record: template + config + policy envelope + evidence links (`deploy/instance.py:78`). The instance IS the deployment. |
| **Anchor** | One Solana Memo transaction whose data is the run-manifest SHA-256 (`chain/anchor.py:75`). A commitment to the manifest hash. Not a claim that every byte is on-chain. |
| **claimed_edge** | Whatever edge an agent asserts about its own pick. Recorded as untrusted metadata; never a scoring input (`law/recompute.py:155-157`). |
| **Closing policy (CON-040)** | The closing line is the last pre-`InRunning` odds update, reconstructed from `/odds/updates` (the pre-match snapshot is empty) (`ingest/txline_client.py:65`). |
| **CLV (closing-line value)** | `closing_prob_bps[side] − entry_prob_bps[side]` in the de-margined TxLINE probability space, recomputed from sealed entry vs close (`law/recompute.py:151-153`). The only scored/rank metric. |
| **clv_confidence** | Display-only sample-size tier (low ≤9 / medium ≤29 / high) keyed off **scored picks** (`clv_confidence.py:21`). Never a rank input. |
| **config_hash** | SHA-256 of the canonical serialization of a non-secret agent config; pins the exact behavioral interface of a deployed instance (`deploy/preflight.py:115`). |
| **Derived tail** | Every event outside the sealed prefix. Law results, score updates, policy results, receipts, route telemetry. All `evidence=False` with `derived_from` refs (§3.3). |
| **Dry run vs paper** | Paper = no execution path at all (proof-only). Dry run = the full policy/execution lifecycle with a simulated receipt from an offline fake venue. Both provably leave the sealed proof byte-identical (§5.5). |
| **evidence_hash** | SHA-256 over the canonically-serialized, sequence-ordered sealed RunEvents (`runtime/evidence.py:19`). run_id-independent: identical inputs ⇒ identical bytes. |
| **Executable edge** | Forward EV at the actual venue price for the size that submits: `round((p·price − 1)·10000)` bps (`law/edge.py:30`). Gates execution; never scored; renders only behind a real venue quote. |
| **FAK / FOK** | Fill-and-kill / fill-or-kill time-in-force. The only representable TIFs on this path. GTC is unrepresentable by type (`venues/base.py:96`). |
| **Fair value** | TxLINE's de-margined, market-implied consensus probability (StablePrice `Pct`). Market-implied, not guaranteed truth; never re-de-vigged (§2.4). |
| **Kelly (capped fractional)** | Advisory sizing from the sealed law output: half-Kelly against a fixed bankroll, capped at `max_stake` (`execution/runner.py:162`). Policy sizing only; never a metric or rank input. |
| **law_valid_rate** | Law-acceptance fraction (valid decisions / total decisions, WAIT-inclusive) (`backtest/report.py:180-183`). It is separate from scored coverage and any policy pass rate. |
| **live_ready** | The preflight verdict that arms the live route: every boolean check passed AND the operator explicitly confirmed neg-risk approval AND the 1-share FAK smoke (`venues/polymarket_preflight.py:365-370`). Default false. |
| **Manifest** | The per-run binding record: run_id, fixture/window id, agent ids, evidence root, score root, proof-mode map, schema versions, root forest (`chain/anchor.py:13`). Its hash is the anchored payload. |
| **MarketState** | The frozen per-tick snapshot agents decide on: fixture, tick_seq, ts, phase, per-market `{stable_prob_bps, stable_price, suspended}` (`ingest/marketstate.py:15`). |
| **Mispricing gap** | `fair_prob_bps − venue_implied_prob_bps`: a probability-space dislocation, explanatory only. Never an edge, never a score (`execution/legibility.py:41`). |
| **Neg-risk exchange** | Polymarket's separate exchange contract for negative-risk markets, requiring its own ERC-1155 approval. Not offline-verifiable, hence operator-verified (§8.5). |
| **Operating curve** | The behavioral test tapes for a detector: null noise, injected sharp move, slow drift, single outlier, sustained repricing. Each with an expected fire/quiet verdict (§10.4). |
| **Page-Hinkley** | A cumulative-sum change-point detector confirming a *sustained* level shift, returning its direction. Up/down/None, never a bare bool (`strategies/sharp_stats.py:114`). |
| **pending (sentinel)** | The non-numeric `clv_bps` value for unscoreable-but-valid rows: WAIT, live awaiting close, pending_horizon. Excluded from CLV means; never a fabricated 0 (`law/recompute.py:45`). |
| **pending_horizon** | An entry strictly within `min_clv_horizon_s` of window close. Too little runway to score; excluded like WAIT, and verifiable from the sealed window config (`runtime/window.py:90`). |
| **PolicyEnvelope** | The operator's committed guardrail set with a canonical `policy_hash` (`policy/envelope.py:18`). The execution boundary of an instance. |
| **Proof card** | The judge-visible artifact: run metadata, lineage, evidence block, the 7 checks, anchor status, and a separate metrics block (`verifier/proof_card.py:31`). |
| **Proof mode** | `reproducible` (deterministic rerun regenerates actions/scores) vs `verified` (recorded actions recomputed and checked; the LLM not byte-reproduced) vs `partial` (incomplete proof. Shown, not rank-eligible) (`docs/faq.md`). An eligibility label, never a score. |
| **real_venue_quote** | A per-quote flag set only by an adapter's explicit `PROVIDES_REAL_VENUE_QUOTE` marker. The UI needs this flag before it shows an edge number (§7.2-7.3). |
| **ReplayPack** | A self-describing, content-hashed directory of recorded raw TxLINE records + manifest + closing policy; refuses to replay if tampered (`ingest/replay_pack.py:23`). |
| **robust-z** | Median/MAD z-score (×1.4826) of the latest movement vs its own history, with a scale floor so a flat market's sudden repricing registers (`strategies/sharp_stats.py:83`). |
| **Root-forest** | Per-domain Merkle roots (event_log/score/receipt/policy/competition/payout_reserved) bound into the manifest before hashing (`chain/merkle.py:53`). |
| **RunEvent** | One sealed evidence record: `sequence_no`, `event_type`, and payload JSONs (`runtime/schemas.py:37`). The unit of the sealed prefix. |
| **RunWindow** | A live run's coverage frame: fixture, market allowlist, end rule, CLV horizon (`runtime/window.py:35`). Its effective config is sealed into evidence. |
| **Sealed prefix** | The RunEvent list covered by `evidence_hash`. Ticks, decisions, errors, window config. Change one byte and `evidence_integrity` fails (§3.3, §5.1). |
| **StablePrice** | TxLINE's de-margined consensus odds product: `Pct` sums to ~100% across outcomes; the fair-value input for everything (§2.4). |
| **True CLV vs window-CLV** | True CLV is measured against the reconstructed real close (`pre_match` only); window-CLV against the line at window end (`window_clv_bps`). Separate fields, separate aggregates, never conflated (§3.2, §4.4). |
| **UNRESOLVED** | The final state for an order whose result is unknown after a polling timeout. It is not a guessed fill and counts as an execution failure for the breaker (§8.1). |
| **WAIT** | The agent's explicit abstention action. Law-valid, never scored (`law/recompute.py:115-117`). |

---

*Related documents: `README.md` (the project overview), `docs/submission.md`
(the hackathon submission), `docs/operator-runbook.md` (the human-only real-money steps),
`docs/deploy-your-own-agent.md` (the SDK), `docs/txline-feedback.md` (integration findings),
`docs/faq.md` (product/trust Q&A).*
