# Judge quickstart: run the demo, verify the proof

These steps take a new machine to a verifiable proof in about two minutes.
Everything below runs **offline and deterministic** by default: no live network, no real-money
orders, no wallet, no secrets. You will run one command, then open a URL that **recomputes** the
result from saved evidence. You can compare the calculation with the displayed winner.

What you will see:

- **Sharp Momentum v2** replayed through the same runtime used for live data and scored on
  **closing-line value (CLV)**.
- A `demo_manifest.json` file with each run's `run_id` and `/runs/{run_id}/verify` URL.
- A **Verify** endpoint that runs the scoring law again over the saved event log. A changed event
  causes a failed check.

The offline demo has the label **Backtest** and uses **synthetic illustrative** odds from the
included pack. Each CLV value carries that source label. The run uses no live data, wallet, or
real-money order. The verification is real, but the input odds are illustrative.

---

## 1. Prerequisites

- **Python 3.11+** (`python --version`).
- **git**, to clone the repo.

No database, no wallet, no API keys, and no internet access are required for the default demo.

## 2. Install

From the repository root (`veridex-arena/`):

```bash
python -m venv .venv
source .venv/bin/activate                 # Windows: .venv\Scripts\activate
pip install -e ".[api]"                    # base engine + the read/verify API (FastAPI + uvicorn)
```

> The offline demo itself needs only the base install; the `[api]` extra adds the small
> FastAPI/uvicorn server used in step 4 so the verify URLs resolve locally.
>
> If you prefer `uv` (the repo ships a `uv.lock`): `uv sync --extra api`, then prefix the commands
> below with `uv run` instead of activating the venv.

## 3. Run the demo (offline)

```bash
python scripts/demo_phase2d.py
```

This replays the included ReplayPack, produces two saved runs, and
writes `demo_manifest.json` to the repo root. It prints a summary like:

```
=== Veridex Phase-2D demo ===
flagship strategy : Sharp Momentum v2
pack              : demo_pack  (content_hash cd7e0daa53a0…)
data provenance   : synthetic-illustrative
manifest          : demo_manifest.json
mode labels are HONEST — a Backtest over SYNTHETIC illustrative odds, never 'Live'; no real-money orders.

  [backtest] Backtest  run_id=bt_cd7e0daa53a0_wc_demo
             avg_clv=626.5 bps  sample=35  (high)
             ↳ CLV over SYNTHETIC illustrative odds — demonstrates the sealed-CLV metric pipeline, NOT a real strategy edge.
             verify → /runs/bt_cd7e0daa53a0_wc_demo/verify
  [paper   ] Backtest  run_id=paper_cd7e0daa53a0
             verify → /runs/paper_cd7e0daa53a0/verify
```

- **`backtest`**. Sharp Momentum v2 scored against the pack's reconstructed pre-match
  close. `avg_clv` is the mean closing-line value in basis points; `sample` is the number of scored
  decisions; the confidence tier reflects the sample size.
- **`paper`**. The same strategy through the standalone **paper** path, with no venue orders.
  A replay source gives this run the *Backtest* label. The `kind` field names the execution path.
  The mode label names the data source and execution mode.

The run ids are **deterministic** (pinned from the pack's content hash), so re-running produces the
same ids and the same numbers.

## 4. Verify the proof

Serve the read API against the same runs and open the printed URLs:

```bash
python scripts/demo_phase2d.py --serve        # boots the API on http://localhost:8080
```

The summary now prints fully-qualified URLs, e.g.
`http://localhost:8080/runs/bt_cd7e0daa53a0_wc_demo/verify`. Open one (or `POST` it) to see the
**recompute-from-sealed-evidence** verdict:

```bash
curl -X POST http://localhost:8080/runs/bt_cd7e0daa53a0_wc_demo/verify
```

The response re-derives the score root, recomputes the sealed evidence hash, and rebuilds the run
manifest. So `verified: true` means the numbers were **independently reproduced from the sealed
event log**, not asserted. This is the same `/runs/{id}/verify` path an arena run uses; the frontend
never re-implements the law, it renders this verdict.

Press `Ctrl-C` to stop the server.

## 5. How the demo labels its limits

- A replay with paper execution has the **Backtest** label. It does not use the "Live" or
  "Dry Run" labels. An unknown source and execution pair causes an error.
- **`real_executable_edge_bps` is `null`** on the paper/replay path. There is no live venue fill to
  claim, so the report says so explicitly instead of implying one.
- Every CLV number carries its data source in the same record. The pack declares `synthetic: true`,
  and each manifest run entry carries
  `data_provenance` / `synthetic_data` / an inline `clv_caveat` next to `avg_clv_bps`, and the
  console prints the caveat in the CLV block. So the `+626.5 bps` demonstrates the sealed-CLV
  calculation over illustrative odds. It does not show real strategy edge. Point `--pack` at
  a captured pack to use captured odds.
- `verified: true` means the endpoint recalculated the result. It is not a static status icon.

## 6. Running against a real captured pack (operator, optional)

The default `demo_pack` contains **synthetic illustrative** odds chosen to include the sustained
price movement that Sharp Momentum v2 detects. The endpoint verifies the run, but the odds are not
captured market history.

To produce a result from captured odds, point the demo at a captured ReplayPack. Recording odds is
read-only and does not place orders:

```bash
python scripts/demo_phase2d.py --pack /path/to/captured_pack --fixture-id <FIXTURE_ID> --serve
```

All other steps stay the same.
