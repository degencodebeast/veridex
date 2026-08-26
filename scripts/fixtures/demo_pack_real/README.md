# `demo_pack_real`: saved World Cup demo data

This [`ReplayPack`](../../../veridex/ingest/replay_pack.py) contains real TxLINE odds for FIFA World
Cup 2026 quarter-final fixtures. Its hash shows whether the files changed. The judge demo and the
SharpMomentum II-10 check use this pack. `../demo_pack/` contains synthetic fallback data for CI.

## Data source

- **`provenance: "genuine-txline"`**. Genuine TxLINE odds, **not** synthetic and **not** a Polymarket
  book capture. Reads `genuine` through R-0a's [`is_genuine_pack`](../../../veridex/ingest/capture_chain.py).
- **`evidence_rung: "backfilled-price-history"`**. The data came from a REST
  `/odds/updates` backfill (via `scripts/txline_live/backfill.py`, real credentials), **not** a live
  `/odds/stream` SSE recording. Each record is a verbatim native TxLINE record with a sealed
  `MessageId`/`Ts` provable against the txoracle Solana root. See
  [`EvidenceRung`](../../../veridex/provenance.py).
- **Curated**. The first 400 verbatim records per fixture (a bounded, contiguous, chronological
  prefix) so the committed artifact stays small (~0.6 MB); the full multi-GB raw
  `scripts/txline_live/packs/` tree is gitignored. No record is fabricated or altered.

## Fixtures (from `scripts/txline_live/wc-qf-fixtures.json`)

| fixture_id | match |
|-----------|-------|
| 18209181 | France – Morocco |
| 18213979 | Norway – England |
| 18218149 | Spain – Belgium |
| 18222446 | Argentina – Switzerland |

## File integrity

`content_hash` is PINNED as `DEMO_PACK_REAL_CONTENT_HASH` in `scripts/demo_phase2d.py`. A mutated data
file, or an edited pin, fails `resolve_real_demo_pack()` (fail-closed). Regenerate deterministically
with `scripts/fixtures/build_demo_pack_real.py` (requires the raw WC packs present).

## Data not included

A **live `/odds/stream` recording** (the `recorded-live-quote` evidence level) is still owed for any roster gate
that strictly requires a live-captured session. This pack is genuine TxLINE odds at the
backfilled-price-history evidence level. It is sufficient for the SharpMomentum test tool.
