# Veridex: system architecture

This document shows the components, data flow, and security boundaries. The
[technical design details](technical-deep-dive.md) give the reason and source reference for each design decision.

The diagrams show the current system. The Polymarket write path exists but has not placed a
real-money order. Custody and payouts are designed but not connected. Only an operator can supply
the values that enable the live write path.

---

## Contents

1. [System summary](#1-system-summary)
2. [The big picture (system diagram)](#2-the-big-picture-system-diagram)
3. [Layer responsibilities](#3-layer-responsibilities)
4. [Proof sequence](#4-proof-sequence)
5. [Three event types](#5-three-event-types)
6. [The deploy flow (sequence diagram)](#6-the-deploy-flow-sequence-diagram)
7. [Live-order conditions](#7-live-order-conditions)
8. [Security boundaries](#8-security-boundaries)
9. [Repository layout → architecture mapping](#9-repository-layout--architecture-mapping)

---

## 1. System summary

Veridex assigns each job to a separate component:

```
AGENT proposes → LAW recomputes → POLICY gates → VENUE executes → PROOF verifies → LEADERBOARD ranks
```

One normalizer converts TxLINE de-margined odds into frozen `MarketState` snapshots. The runtime
runs all agents on identical snapshots. It saves ticks, decisions, errors, and the closing line in
the hash-covered event list. The scoring law calculates edge and CLV from those saved events. It
does not read the agent's claimed edge. Policy checks an order before and after the venue quote.
Venue receipts cannot enter the score. Verification runs seven checks and builds the Merkle roots
and manifest hash. `POST /runs/{id}/verify` repeats those calculations. The leaderboard ranks only
on recalculated CLV. Studio, the API, the CLI, and the SDK all use the same runner and save the same
`AgentInstance` record.

---

## 2. The big picture (system diagram)

```mermaid
flowchart TB
    %% ============ EXTERNAL SYSTEMS ============
    subgraph EXT["External systems"]
        TXLINE["TxLINE API<br/>(StablePrice odds: SSE stream,<br/>updates history, snapshots)"]
        GAMMA["Polymarket Gamma API<br/>(market discovery)"]
        CLOB["Polymarket CLOB<br/>(order book + orders, mainnet)"]
        SOLANA["Solana devnet<br/>(Memo anchor + TxLINE subscribe)"]
    end

    %% ============ INGEST ============
    subgraph INGEST["Ingest: veridex/ingest/"]
        AUTH["txline_auth.py<br/>guest JWT + on-chain subscribe<br/>+ token activate"]
        NORM["txline_normalize.py<br/>ONE normalizer →<br/>frozen MarketState"]
        LIVE["live_client.py<br/>SSE stream"]
        HIST["txline_client.py<br/>odds updates + CON-040<br/>closing reconstruction"]
        REC["recorder.py + replay_pack.py<br/>content-hashed ReplayPacks"]
        FEEDH["feed_health.py<br/>ops telemetry: NEVER proof"]
    end

    %% ============ AGENTS ============
    subgraph AGENTS["Agents: propose only"]
        STRAT["strategies/<br/>momentum v1 · Sharp Momentum v2<br/>value · baseline · LLM shell"]
        ACTION["AgentAction<br/>market_key + side +<br/>UNTRUSTED claimed_edge"]
        STRAT --> ACTION
    end

    %% ============ RUNTIME ============
    subgraph RUNTIME["Runtime: veridex/runtime/"]
        ORCH["orchestrator.py: CompetitionRun<br/>one run / N agents,<br/>identical inputs per tick"]
        LRUN["live_runner.py<br/>stream → seal close → finalize"]
        WIN["window.py: RunWindow<br/>end rules + sealed window config"]
        SEAL["evidence.py<br/>evidence_hash = sha256 over<br/>canonical SEALED PREFIX"]
    end

    %% ============ TRUST CORE ============
    subgraph TRUST["Deterministic trust core: import-audited, zero LLM SDK"]
        LAW["law/recompute.py<br/>CLV from sealed entry vs close;<br/>refuses suspended/missing closes"]
        EDGE["law/edge.py<br/>executable edge = p·price − 1"]
        SCORE["scoring.py + leaderboard.py<br/>is_scored · CLV-only rank key"]
        CHECKS["checks/build.py<br/>7 falsifiable proof checks"]
        VERIF["verifier/recompute.py<br/>verify_run: recompute FRESH<br/>from sealed bytes"]
    end

    %% ============ POLICY + EXECUTION ============
    subgraph EXEC["Policy + execution: downstream of the seal"]
        GATE["policy/gate.py<br/>two-phase gate<br/>(pre-quote / post-quote)"]
        BREAKER["policy/circuit_breaker.py<br/>pure CLOSED/OPEN/HALF_OPEN"]
        EXECUTION["execution/runner.py<br/>execution path: receipts<br/>NON-SCORING (evidence=False)"]
        RESOLVER["venues/polymarket_resolver.py<br/>fail-closed market→token<br/>(MarketUnavailable, never guess)"]
        ADAPTER["venues/polymarket.py<br/>decimal-odds quotes;<br/>write path triple-locked"]
        FAKE["venues/sx_bet.py<br/>FakeVenueAdapter (dry-run)"]
        PREFL["venues/polymarket_preflight.py<br/>tri-state checks → live_ready"]
    end

    %% ============ CHAIN ============
    subgraph CHAIN["Chain: veridex/chain/"]
        MERKLE["merkle.py<br/>per-domain root-forest"]
        ANCHOR["anchor.py<br/>manifest hash → Memo tx"]
    end

    %% ============ PLATFORM ============
    subgraph PLATFORM["Deploy platform + API"]
        RUNNER["veridex_agent/run.py<br/>standalone_run:<br/>single runner interface"]
        DEPLOY["api/deploy.py + deploy/<br/>preflight → pin AgentInstance →<br/>async launch"]
        ROUTER["api/router.py<br/>/runs/:id/verify · /leaderboard ·<br/>/demo/run · WS event stream"]
        STORE["store.py<br/>Postgres / in-memory:<br/>runs · events · instances"]
        BT["backtest/<br/>runner + result report"]
    end

    %% ============ FRONTEND ============
    subgraph FE["Frontend: apps/web"]
        UI["Studio · Cockpit · Inspector<br/>Proof Card · Leaderboard · H2H"]
        WSC["lib/ws.ts: canonical events,<br/>gap ⇒ resync"]
        EGATE["lib/edge-gate.ts: edge renders<br/>ONLY behind a real venue quote"]
    end

    %% ============ FLOWS ============
    TXLINE --> AUTH
    AUTH --> LIVE
    TXLINE --> LIVE
    TXLINE --> HIST
    LIVE --> NORM
    HIST --> NORM
    REC --> NORM
    LIVE -.captured.-> REC
    NORM -->|"MarketState ticks"| ORCH
    LRUN --> ORCH
    HIST -->|"CON-040 close"| LRUN
    WIN --> LRUN
    AGENTS -->|"decide(snapshot)"| ORCH
    ORCH --> SEAL
    SEAL -->|"sealed prefix"| LAW
    LAW --> SCORE
    SCORE --> CHECKS
    SEAL --> CHECKS
    CHECKS --> VERIF
    SCORE --> MERKLE
    SEAL --> MERKLE
    MERKLE -->|"manifest hash"| ANCHOR
    ANCHOR --> SOLANA
    SOLANA -.subscribe tx.-> AUTH

    %% execution path (downstream of seal)
    SEAL -->|"sealed score_rows only"| EXECUTION
    EXECUTION --> GATE
    BREAKER --> GATE
    EDGE --> GATE
    GATE -->|approved| ADAPTER
    GATE -->|approved dry_run| FAKE
    RESOLVER --> ADAPTER
    PREFL -.live_ready.-> ADAPTER
    GAMMA --> RESOLVER
    ADAPTER <--> CLOB
    EXECUTION -."receipts (evidence=False)<br/>NEVER back into scoring".- SEAL

    %% platform
    RUNNER --> ORCH
    RUNNER --> LRUN
    RUNNER --> EXECUTION
    DEPLOY --> RUNNER
    BT --> ORCH
    STORE <--> ROUTER
    RUNNER --> STORE
    VERIF --> ROUTER
    FEEDH -.ops only.-> ROUTER

    %% frontend
    ROUTER --> UI
    ROUTER --> WSC
    WSC --> UI
    EGATE --> UI
```

How to read the diagram:

- Solid arrows show data or control flow. Dotted arrows show operations data or venue receipts
  that cannot flow back into scoring.
- Everything inside **"Deterministic trust core"** is statically import-audited to contain zero
  LLM SDK code (`veridex/verifier/import_audit.py`), and the audit itself runs as the live
  `llm_boundary` proof check.
- The execution path reads the saved run, not the agent. It consumes
  `score_rows` only, and nothing it produces can alter a score, a hash, or a rank
  (proven byte-for-byte in `tests/test_standalone_run.py:220` and
  `tests/test_execution_integration.py:165`).
- `veridex_agent/run.py::standalone_run` is the only path from a configured agent to a saved,
  verified run. The deploy endpoint, the CLI, and the SDK all
  route through it. No parallel runner exists.

---

## 3. Layer responsibilities

| Layer | Modules | Owns | Must never |
|---|---|---|---|
| **Ingest** | `veridex/ingest/` | Auth, SSE stream, odds history, the ONE normalizer, ReplayPacks, CON-040 closing reconstruction, feed health | Let telemetry (feed health) become evidence; parse live and replay through different code paths |
| **Agents** | `veridex/strategies/`, `veridex/runtime/agent.py` | Proposing constrained `AgentAction`s; strategy state over past ticks only | Score themselves; see a future tick; differ in inputs from a co-competing agent |
| **Runtime** | `veridex/runtime/` | The incremental run core (feed/finalize), live windows, the sealed prefix, evidence hashing, persist-then-broadcast | Let concurrency reach the deterministic seal; feed a tick after finalize; fabricate a closing line |
| **Trust core** | `veridex/law/`, `scoring.py`, `leaderboard.py`, `checks/`, `verifier/`, `policy/`, `ingest/` | Recomputing every number from sealed evidence; the 7 checks; CLV-only ranking | Import an LLM SDK; trust a claimed edge; hardcode a PASS; rank on anything but CLV |
| **Policy + execution** | `veridex/policy/`, `veridex/execution/`, `veridex/venues/` | Two-phase checks, the breaker, sizing, recorded receipts, fail-closed venue resolution, the operator-only live path | Add a second component that can approve orders; fabricate a fill; guess a token; place real money without every lock open |
| **Chain** | `veridex/chain/` | Merkle root-forest, the manifest, the Memo anchor | Anchor anything other than the manifest hash; claim an anchor that didn't happen |
| **Platform** | `veridex/api/`, `veridex/deploy/`, `veridex/backtest/`, `veridex/competition/`, `veridex/store.py`, `veridex_agent/` | The deploy loop, durable AgentInstances, the verify/read API, the canonical event log, backtests, the single runner interface | Launch without a persisted instance; pass live-money deps over HTTP; leak a raw trace into a record or response |
| **Frontend** | `apps/web/` | Displaying API data through typed adapters, the edge display check, the untrusted-LLM boundary, and explicit mode labels | Reimplement law/scoring/checks; compute a client-side "pinned" hash; render an edge without a real venue quote |

---

## 4. Proof sequence

One windowed live run, end to end. The flow a judge's Verify click retraces:

```mermaid
sequenceDiagram
    autonumber
    participant TX as TxLINE
    participant LR as live_runner
    participant CR as CompetitionRun
    participant AG as Agents (xN)
    participant LAW as law/recompute
    participant ST as Store
    participant CH as checks + verifier
    participant SOL as Solana devnet
    participant J as Anyone (judge)

    TX->>LR: SSE tick (StablePrice)
    LR->>LR: normalize → MarketState<br/>filter fixture + market allowlist
    LR->>CR: feed(snapshot)
    CR->>AG: decide(snapshot): concurrent,<br/>timeout-wrapped, fail-closed
    AG-->>CR: AgentAction (claimed edge = untrusted)
    CR->>CR: append tick + decision/error<br/>RunEvents (sealed prefix)
    Note over CR,ST: each event: persist FIRST,<br/>then broadcast to spectators

    TX-->>LR: first in-running tick (kickoff)
    LR->>TX: GET /odds/updates/{fid}
    TX-->>LR: full movement history
    LR->>LR: reconstruct CON-040 close<br/>(last pre-InRunning, per market)
    alt complete authoritative close
        LR->>CR: feed_closing(close): sealed, no decisions
    else fetch failed / no close / incomplete coverage
        LR->>LR: DEGRADE to window-CLV<br/>+ non-sealed ops marker (never fabricate)
    end

    LR->>CR: finalize(window)
    CR->>CR: seal window_config into prefix<br/>validate events → evidence_hash
    CR->>LAW: recompute(entry, action, closing) per decision
    LAW-->>CR: clv_bps | "pending" | invalid(reason)
    CR->>ST: persist sealed RunResult (run_id)

    LR->>CH: score_run → manifest → root-forest<br/>→ manifest_hash → 7 checks → proof card
    LR->>SOL: Memo tx (data = manifest hash)
    SOL-->>LR: signature (~1.3 s confirm)

    J->>CH: POST /runs/{id}/verify
    CH->>ST: load sealed run
    CH->>CH: recompute evidence_hash + scores +<br/>manifest FRESH: rebuild all 7 checks
    CH-->>J: verified + per-check verdict<br/>(⚠ NOT fully verified if any blocking check fails)
```

Two properties make this loop trustworthy rather than decorative:

1. **The proof is always downstream of the seal**. Scores, checks, manifest, and anchor are
   computed only after `finalize`, from sealed bytes (`veridex/runtime/live_runner.py:417-451`).
2. **Verify recomputes; it never echoes.** Step 20 re-derives the score rows and the manifest from
   the sealed prefix, so a doctored persisted score is caught even when the seal is intact
   (`veridex/verifier/recompute.py:171-233`; `metrics_recomputed` in
   `veridex/checks/build.py:182-318`).

---

## 5. Three event types

```mermaid
flowchart LR
    subgraph SEALED["Tier 1: SEALED PREFIX (evidence_hash covers exactly this)"]
        direction TB
        T1["tick RunEvents<br/>(full MarketState snapshots)"]
        T2["decision / error RunEvents<br/>(the sealed agent actions)"]
        T3["window_config RunEvent<br/>(end rule + horizon + end ts)"]
    end

    subgraph DERIVED["Tier 2: DERIVED TAIL (evidence=False, derived_from refs)"]
        direction TB
        D1["LAW_RESULT · SCORE_UPDATE"]
        D2["POLICY_RESULT · EXECUTION_SUBMITTED ·<br/>EXECUTION_RECEIPT · APPROVAL_AUDIT"]
        D3["PROOF_ANCHOR · EXECUTION_ROUTE ·<br/>COMPETITION_FINALIZED"]
    end

    subgraph OPS["Tier 3: OPS TELEMETRY (structurally unsealable)"]
        direction TB
        O1["RuntimeEvent: model calls,<br/>latency, tokens, status"]
        O2["feed health · degrade markers ·<br/>stream-interrupt causes"]
    end

    SEALED -->|"projected 1:1, hash-bound<br/>(payload_hash over the FULL sealed event)"| DERIVED
    SEALED -. "recompute inputs" .-> D1
    OPS -. "no sequence_no, no evidence flag,<br/>no payload_hash ⇒ CANNOT enter" .-> SEALED
```

- Tier 1 is what `evidence_integrity` protects; change one byte and verification fails.
- Tier 2 can be recalculated from Tier 1. The `metrics_recomputed` check therefore catches changes
  without including Tier 2 in the evidence hash. Receipts live here and can never
  become skill evidence (`receipt_separation`).
- Tier 3 is made unsealable by *shape*: a `RuntimeEvent` lacks the three fields the evidence path
  requires (`veridex/runtime/runtime_events.py:1-13`), so no bug or config can promote telemetry
  into proof.
- The live spectator stream is a verified projection of Tier 1 + 2: finalize asserts the
  live-persisted prefix is byte-equivalent to the offline projection before appending the tail
  (`veridex/competition/service.py:417-427`).

---

## 6. The deploy flow (sequence diagram)

`configure → preflight → deploy → observe → verify`, as actually wired:

```mermaid
sequenceDiagram
    autonumber
    participant U as User (Studio / API / CLI)
    participant EP as POST /agents/deploy
    participant PF as deploy preflight
    participant ST as Store (durable)
    participant BG as background task
    participant SR as standalone_run (single interface)
    participant V as POST /runs/:id/verify

    U->>EP: DeployConfig (typed at the wire: bad types ⇒ 422)
    EP->>PF: named checks: config (bounds +<br/>lookback ≥ min_movements) · feed_health ·<br/>market_mapped · policy_limits
    alt any check fails
        PF-->>U: 422 naming every failing check<br/>NO instance row, NO run
    else all pass
        EP->>EP: pin config_hash + policy_hash<br/>mint run_id (before any launch)
        EP->>ST: PERSIST AgentInstance (PENDING)<br/>+ the preflight audit that gated it
        EP->>BG: create tracked asyncio task
        EP-->>U: {instance_id, config_hash,<br/>policy_hash, run_id}: returns BEFORE seal
        BG->>ST: status → RUNNING
        BG->>SR: run (replay ticks OR live window)<br/>+ optional execution path (non-paper)
        SR->>ST: persist sealed run under the pre-known run_id
        alt clean seal
            BG->>ST: status → SEALED
        else pre-seal failure
            BG->>ST: status → FAILED +<br/>controlled reason enum (no raw trace)
        end
        U->>V: verify the deployed run
        V-->>U: same recompute, same proof shape<br/>as any arena run (one flow to proof)
    end
```

Design points visible in the diagram: **persist-then-launch** (a refused deploy leaves zero rows;
a crashed process leaves a durable record), **return-before-seal** (the response never blocks on a
multi-hour window), the **controlled failure vocabulary** (raw tracebacks go to logs only), and
**one flow to proof** (deployed runs verify through the identical endpoint as arena runs).

---

## 7. Live-order conditions

Every clause below must hold for one real order. Missing any clause does not error. It degrades
to a dry simulation that records *why*.

```mermaid
flowchart TB
    START(["execution requested"]) --> MODE{"execution_mode ==<br/>LIVE_GUARDED?<br/>(first condition)"}
    MODE -- "no: paper / dry_run /<br/>any future mode" --> DRY["dry-run simulation<br/>(FakeVenueAdapter)"]
    MODE -- yes --> DEPS{"operator LiveExecutionDeps<br/>supplied? (never via HTTP)"}
    DEPS -- no --> DEG1["degrade → dry<br/>reason: missing_live_deps"]
    DEPS -- yes --> READY{"live_ready is True?<br/>(requires operator-confirmed<br/>neg-risk approval AND 1-share FAK smoke)"}
    READY -- no --> DEG2["degrade → dry<br/>reason: live_ready_false"]
    READY -- yes --> REAL{"adapter declares<br/>PROVIDES_REAL_VENUE_QUOTE?"}
    REAL -- no --> DEG3["degrade → dry<br/>reason: non_real_adapter"]
    REAL -- yes --> ARMED["ROUTE ARMED<br/>(breaker cell constructed)"]

    ARMED --> PRE{"pre-quote gate:<br/>kill switch · breaker OPEN? ·<br/>live stake cap · allowlists ·<br/>order cap · eligibility"}
    PRE -- deny --> NOPE1["DENIED: zero venue I/O"]
    PRE -- pass --> QUOTE["depth-aware quote<br/>priced for_size = stake<br/>(the SAME size that submits)"]
    QUOTE --> POST{"post-quote gate:<br/>staleness · liquidity ·<br/>real slippage · executable edge"}
    POST -- deny --> NOPE2["DENIED"]
    POST -- pass --> LOCK2{"adapter's OWN lock:<br/>write_enabled AND dry_run=False<br/>AND write client injected<br/>(does NOT trust the route)"}
    LOCK2 -- fail --> REFUSE["PolymarketWriteDisabled: <br/>refused before the wire"]
    LOCK2 -- pass --> RESOLVE{"resolver: exact market + token<br/>(draw ⇒ YES on draw-binary;<br/>away ⇒ away-WINS token)"}
    RESOLVE -- "any ambiguity" --> MU["MarketUnavailable: <br/>never guess a token"]
    RESOLVE -- resolved --> SUBMIT["FAK order: native tick-rounded<br/>price on the wire, (0,1) guarded"]
    SUBMIT --> POLL["poll until terminal;<br/>timeout ⇒ UNRESOLVED<br/>(counts as executed failure → breaker)"]

    DEG1 & DEG2 & DEG3 --> ROUTEEVT["EXECUTION_ROUTE event:<br/>degraded_because_not_armed + reason<br/>(evidence=False: auditable, never sealed)"]

    style DRY fill:#e8f0e8,stroke:#4a4
    style DEG1 fill:#fdf3d8,stroke:#b90
    style DEG2 fill:#fdf3d8,stroke:#b90
    style DEG3 fill:#fdf3d8,stroke:#b90
    style SUBMIT fill:#fbe4e4,stroke:#c33
    style REFUSE fill:#e8f0e8,stroke:#4a4
    style MU fill:#e8f0e8,stroke:#4a4
```

The two shaded groups show the result. Green boxes are safe final states that the system reaches by
default. The single red box is a real order submission. The system can reach it only after every
condition passes. To date, **the path has never been
exercised with real funds** (the first 1-share smoke is a human decision in the
[operator runbook](operator-runbook.md)). Note also that the route gates and the adapter lock are
**independent**: the money gate does not trust the routing layer, so a bug in one lock still
leaves the other closed.

---

## 8. Security boundaries

```mermaid
flowchart LR
    subgraph UNTRUSTED["UNTRUSTED"]
        LLM["LLM / strategy claims<br/>(reason, confidence, claimed_edge)"]
        VENUE_IN["Venue responses<br/>(labels, statuses)"]
    end

    subgraph RECORDED["RECORDED, THEN VERIFIED"]
        ACTIONS["Sealed agent actions"]
        TICKS["Sealed market snapshots"]
    end

    subgraph AUTHORITATIVE["AUTHORITATIVE (recomputed)"]
        LAWX["Law recompute (CLV, validity)"]
        CHECKSX["7 proof checks"]
        RANK["CLV-only leaderboard"]
    end

    LLM -- "recorded as metadata,<br/>fenced NOT AN INPUT TO SCORE" --> ACTIONS
    ACTIONS --> LAWX
    TICKS --> LAWX
    LAWX --> RANK
    ACTIONS --> CHECKSX
    TICKS --> CHECKSX
    VENUE_IN -- "reconciled from matched-size<br/>numbers; receipts non-scoring" --> CHECKSX
```

The [full invariant registry](technical-deep-dive.md#14-the-trust-boundary-registry) lists 13 rules
and the test, source-code check, or database constraint that enforces each rule. The five
most important rules are:

1. **Checks ≠ metrics**. CLV is never a check; checks certify the record, metrics rank
   performance.
2. **No hardcoded PASS**. Every check recomputes from sealed evidence and fails closed.
3. **Receipts are non-scoring**. Tests confirm that adding a receipt does not change a score.
4. **CLV-only ranking**. Confidence, Kelly, and proof-completeness never enter a rank key.
5. **Zero LLM SDK in the trust path**. Statically audited, fail-closed if a trust directory is
   missing.

---

## 9. Repository layout → architecture mapping

```
veridex-arena/
├── veridex/                  # Python backend: the proof engine
│   ├── ingest/               #   §2 diagram: Ingest (auth, normalizer, packs, feed health)
│   ├── runtime/              #   Runtime (CompetitionRun, live runner, window, evidence seal)
│   ├── law/                  #   Trust core: the deterministic law + executable edge
│   ├── checks/               #   Trust core: the 7-check taxonomy
│   ├── verifier/             #   Trust core: verify_run + proof cards + the import audit
│   ├── scoring.py            #   Trust core: is_scored + the metric stack
│   ├── leaderboard.py        #   Trust core: cross-run CLV-only ranking
│   ├── policy/               #   Two-phase gate · envelope · pure circuit breaker
│   ├── execution/            #   Execution path (receipts non-scoring) + edge display data
│   ├── venues/               #   VenueAdapter interface · Polymarket read/write · resolver · preflight
│   │   └── _vendor/          #   Vendored, pinned MIT-licensed Polymarket CLOB client
│   ├── strategies/           #   Agents: momentum v1 · Sharp Momentum v2 · value · sharp stats
│   ├── backtest/             #   BacktestRunner + explicit-mode reports
│   ├── deploy/               #   Deploy preflight · durable AgentInstance
│   ├── competition/          #   Arena service · canonical event log · operator live routing
│   ├── chain/                #   Merkle root-forest + Solana Memo anchor
│   ├── api/                  #   FastAPI: verify · deploy · leaderboard · WS · demo
│   └── store.py              #   Postgres / in-memory persistence
├── veridex_agent/            # The SDK/CLI: routes through the same runner interface
├── apps/web/                 # Next.js frontend (Studio · Cockpit · Inspector · Proof Card)
├── scripts/                  # demo_phase2d.py (judge demo) · operator smoke · live tooling
├── tests/                    # 1,000+ offline tests incl. the byte-for-byte golden seal suite
└── docs/                     # this file · technical-deep-dive.md · runbooks · FAQ
```

For the depth behind any box in these diagrams. The design decision, its rejected alternative,
the enforcing test, and the file:line. Go to the
[technical deep-dive](technical-deep-dive.md): §2 data layer, §3 runtime, §4 law/scoring, §5
proof, §6 policy and execution, §7 price rules, §8 venues, §9 live-order conditions, §10
strategies, §11 deploy, §12 the real-data experiment, §16 the design-decision ledger.
