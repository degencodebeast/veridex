# Veridex: hackathon submission

**Track:** TxLINE / TxODDS World Cup hackathon. Agents & Trading (Solana)

> **Veridex runs sports-trading agents on TxLINE data. Separate scoring code checks each result from saved input data. The proof can also record its manifest hash on Solana.**

---

## The problem

An agent can choose a favorable time range, use future data, or report a score that no one can reproduce. Screenshots do not expose these errors. The same component should not choose an action and grade that action.

Veridex gives each job to separate code. The agent proposes an action. The scoring law calculates the score from saved evidence. Policy checks the order. The venue executes an approved order. Anyone, including a judge, can repeat the verification.

```
AGENT proposes → LAW recomputes → POLICY gates → VENUE executes → PROOF verifies → LEADERBOARD ranks
```

## What we built

1. **Agent Studio** configures and deploys strategy templates. The form checks types and limits before launch. A deploy saves the template, settings, policy, evidence links, and their hashes in an `AgentInstance` record.
2. **Live Agent Arena** runs agents on the same ticks, scoring law, and policy. It streams each proposal, recalculated score, policy result, and venue receipt. Agents rank by closing-line value.
3. **Verification** hashes the saved evidence and runs seven checks. `POST /runs/{id}/verify` calculates the score and manifest again. A changed event breaks the evidence hash. A changed score row fails the recalculation check. The score ignores the LLM's claimed edge.
4. **Execution and risk controls** connect to Polymarket through read and write paths. Policy checks an order before and after the venue quote. A circuit breaker, stake limits, and exact market mapping can stop the order. Only an operator can supply the values that enable real-money execution.

## The five-minute judge demo

```bash
cd veridex-arena
python -m venv .venv && source .venv/bin/activate && pip install -e ".[api,agent,live]"
pytest -q                              # 1,000+ tests, fully offline
python scripts/demo_phase2d.py --serve # real sealed runs + a manifest of verify URLs
```

Open the printed `/runs/{id}/verify` URLs. Each URL runs the scoring law again over the saved evidence and returns one result per check. Then start the web app:

```bash
cd apps/web && pnpm install && pnpm dev   # http://localhost:3000
```

Use this path: Agent Studio → pin a config → **Deploy** → **Cockpit** → **Decision Inspector** → **Proof Card** → **Verify**. Replay mode needs no credentials. The Decision Inspector shows the LLM proposal beside the value calculated by the scoring law. See [`docs/deploy-judges.md`](deploy-judges.md) for all steps.

On-chain evidence (Solana devnet): a TxLINE data subscription and a run-manifest anchor, both clickable in the README's "Proof it's real" table. Anchor confirmation measured at ~1.3 s.

## Results: what we ran on real World Cup data

We saved TxLINE history for **18 finished World Cup fixtures** in content-hashed ReplayPacks. We then ran two experiments. The research log contains the full methods and limits.

**Run-001: candidate CLV signal.** `CumulativeDriftAgent` averaged **+61.19 bps CLV** in the 18-fixture sample. It beat the favorite, threshold-move, and seeded-random baselines. Ten of 18 fixtures were positive. This result measures price movement against the later TxLINE close. It does not use venue fills, and the effective sample is about 18 fixtures. The first out-of-sample test had only two effective fixtures and did not reproduce the result. We kept the agent as a benchmark and made no profitable-edge claim.

**Run-002: Polymarket price comparison.** The test matched **94.7% of the agent's 1X2 decisions** with time-aligned Polymarket mid-prices. Apparent edge fell from **+607 bps** in the 0 to 20% probability band to **+33 bps** in the 80 to 100% band. This longshot pattern points to a difference between the two price scales. It does not show strategy-specific or executable edge. The values are estimated mid-prices, not fills. `real_executable_edge_bps` remains `None`.

The system reported no executable edge instead of using the largest number as a headline. `VenueBehaviorReport` exposed the result by probability band. Veridex also checks sampled inputs against TxLINE's published Merkle root, so a reviewer can test whether those odds match TxLINE data. Full run notes are in the research record.

> **C/P2: next Polymarket test.** Normalize all outcomes, measure every matched decision, test later-price convergence, use bid, ask, and depth instead of mid-prices, and add more fixtures.

## Checks a judge can repeat

- Sharp Momentum v2 implements the track's price-movement detector idea. The Arena implements the same-feed competition idea. Judges can replay both after the World Cup ends.
- Verification recalculates scores. Tamper tests cover changed event bytes and changed score rows. Venue receipts cannot enter the rank calculation.
- In one sample, 269 of 270 odds records passed TxLINE inclusion-proof checks against its Merkle root.
- The SDK sends custom agents through the same runner and verification endpoint as built-in agents.
- Real-money execution needs two independent code locks and operator-confirmed `live_ready`. The market resolver rejects ambiguous tokens. A regression test covers the fixed away-side token bug.
- The repository has more than 1,000 backend tests, about 420 frontend tests, and byte-for-byte expected results for the saved event path.

## Current limits

- No real-money order has been placed. The first one-share smoke test requires a human operator. See the [operator runbook](operator-runbook.md).
- Run-001 did not pass its first out-of-sample test. Run-002 did not show executable venue edge. No profit or fillability claim follows from either run.
- The Prize Vault screen does not have working custody or payouts.
- The repository includes a 400-record prefix for each fixture, about 0.6 MB. The full multi-gigabyte capture stays local.

## Stack

Python 3.11 · FastAPI + Pydantic v2 · Solana (Memo anchor, devnet) · TxLINE StablePrice (de-margined consensus) · Polymarket CLOB (vendored, pinned client) · Agno + OpenRouter for the propose-only LLM layer (outside the audited trust path) · Next.js / React / TypeScript strict.

## TxLINE endpoints used

| Endpoint | How Veridex uses it |
|---|---|
| `POST /auth/guest/start` | Guest JWT mint/refresh for all data calls |
| `POST /api/token/activate` | Activates the API token after the on-chain devnet subscription |
| `GET /api/fixtures/sports/competitions` | Fixture bundle. Fixture ids, kickoff times, team identities (drives market resolution) |
| `GET /api/odds/stream` (SSE) | Live StablePrice odds into the live runner / recorder |
| `GET /api/odds/updates/{fixtureId}` | Full odds movement history for a fixture. The backbone of ReplayPacks and the real-fixture backtest (65k+ updates for one match) |
| `GET /api/odds/snapshot/{fixtureId}?asOf=` | Point-in-time odds (closing-line reconstruction, historical probes) |
| `GET /api/odds/validation` | Merkle proof of an odds message (data-integrity probe) |
| `GET /api/scores/stream` (SSE) · `GET /api/scores/updates/{fixtureId}` | Live and updated scores. Match phase for correct closing-line handling |

Integration experience feedback (what worked, where we hit friction): [`docs/txline-feedback.md`](txline-feedback.md).

## Links

- **Project overview:** [`README.md`](../README.md)
- **Judge demo steps**. [`docs/deploy-judges.md`](deploy-judges.md)
- **Operator runbook (real-money path)**. [`docs/operator-runbook.md`](operator-runbook.md)
- **Deploy your own agent**. [`docs/deploy-your-own-agent.md`](deploy-your-own-agent.md)
- **TxLINE integration feedback**. [`docs/txline-feedback.md`](txline-feedback.md)
- **FAQ**. [`docs/faq.md`](faq.md)
