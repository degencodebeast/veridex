# Deploy your own Veridex agent (WD-3)

Run one agent outside the competition container. It uses the same scoring law, policy, and
verification code as the Veridex Arena. Veridex records the manifest on Solana when you provide
anchoring credentials. The replay example below reports `anchor=not_anchored`.

## Quick start (replay)

```bash
pip install ".[agent,live,api]"
veridex-agent run --config veridex_agent/sample_agent.toml
# [VERIFIED] run_id=… source=replay avg_clv_bps=… manifest_hash=… anchor=not_anchored
```

## Docker

```bash
docker build -f Dockerfile.agent -t veridex-agent .
docker run --rm --env-file veridex/.env -v "$PWD/agent.toml:/app/agent.toml" veridex-agent
```

## Configuration (non-secret only)

The run config (`agent.toml`) holds only strategy and policy settings. Credentials never go in the
TOML** (COM-001): the TxLINE JWT + `X-Api-Token`, the Solana keypair (`SOLANA_KEYPAIR_PATH`), and
venue keys are read from `veridex/.env` via `veridex.config.Settings` at use time. See
`veridex_agent/sample_agent.toml`.

## Templates and config

A Veridex deploy is a pinned strategy instance:

```text
AgentTemplate + AgentConfig + PolicyEnvelope = AgentInstance
```

- **AgentTemplate** is the strategy family, such as value-vs-venue, stale-line, sharp-momentum,
  arb scanner, or market-maker/QuoteGuard.
- **AgentConfig** is the concrete strategy instance: market universe, signal thresholds, warmup /
  lookback windows, confirmation rules, quote freshness, liquidity/spread requirements, stake
  sizing, risk caps, cooldowns, source mode, and execution mode.
- **PolicyEnvelope** is the risk boundary: stake caps, order caps, allowlists, kill switch, quote
  freshness, and approval requirements.

Changing a strategy setting creates a new config hash. Two configs on the same template can produce
different CLV, PnL, and drawdown. The hash identifies the exact config that caused each action.

Configs can change trading behavior and profitability. They cannot bypass score recalculation,
policy, evidence checks, receipt separation, or the fixed ranking rules.

Before guarded live execution, run the config through replay/backtest, live-paper, and dry-run so
the strategy has a visible performance and policy record before real venue submission.

## Extension interfaces

Add custom code through these interfaces:

- **Strategy**. `veridex/strategies/` (e.g. `momentum.py`, `value.py`). A strategy proposes an
  `AgentAction`; it does not score itself. The scoring law (`veridex/law/recompute.py`)
  recomputes CLV. Add a new strategy and wire it in `veridex_agent/config.py::build_agent`.
- **PolicyEnvelope**. `veridex/policy/envelope.py`. Operator guardrails (stake caps, allowlists,
  min edge, quote freshness, kill switch). Built from your config by `build_policy_envelope`.
- **VenueAdapter**. `veridex/venues/base.py`. The execution interface (quote / submit / status /
  normalize). Only `ExecutionRunner` may reach `submit_order`, and only after the policy gate
  passes. An agent can trade, but cannot unguard itself.

## Verification flow

The LLM or strategy proposes an action. The law recalculates the score from saved evidence. The
proof records the evidence hash. Veridex can then record the run manifest on Solana. Verify a run with
`POST /runs/{run_id}/verify` (WD-1) or by re-running `veridex.verifier.recompute.verify_run`.
