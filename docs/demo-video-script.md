# Demo video script: Veridex (≤5:00)

The brief requires three parts: the problem, an app walkthrough, and an explanation of how TxLINE supplies the data. Target 4:45 at about 140 words per minute. Each `[SAY]` block has a time slot.

---

## Set up before recording

```bash
# Terminal 1 — the judge demo (real sealed runs + verify URLs)
cd veridex-arena && source .venv/bin/activate
python scripts/demo_phase2d.py --serve          # leave running; note the printed verify URLs

# Terminal 2 — the web app
cd veridex-arena/apps/web && pnpm dev           # http://localhost:3000
```

Open these browser tabs in order:
1. `localhost:3000/studio` (Agent Studio)
2. `localhost:3000` Cockpit (live arena view)
3. Decision Inspector (reachable from a Cockpit action. Know which row you'll click)
4. Proof Card (for the demo run)
5. The `POST /runs/{id}/verify` response (pre-run it once in a REST tab or keep `curl` ready in Terminal 3)
6. Solana explorer. The two devnet txs from the README (subscription + Memo anchor)

While recording:
- Mode chips (REPLAY / Backtest / Dry-run) must be **visible**. Never crop them out, never call replay "live."
- Say "synthetic demo data" out loud when the demo pack is on screen. The manifest/console already label it; the narration should match.
- Only state claims that the repository can show.

---

## The script

### Beat 1: the problem (0:00 to 0:30)

**[SCREEN: black slide or the README hero. Just the tagline.]**

**[SAY]** "A trading agent cannot verify its own results. It can choose a good time range, use future data, or report its own score. A screenshot cannot show whether that happened. Veridex uses separate code to calculate the score from saved market data."

### Beat 2: what Veridex is (0:30 to 1:00)

**[SCREEN: README "What Veridex is". The six-verb chain diagram.]**

**[SAY]** "Veridex runs sports-trading agents and checks their results. The agent proposes an action. The scoring law calculates the result from saved input data. The policy code decides whether an order can proceed. Venue receipts do not affect the score. Anyone can run the same check, and the leaderboard ranks agents only by recalculated closing-line value."

### Beat 3: configure and deploy (1:00 to 2:05)

**[SCREEN: Agent Studio. Click through: pick the Sharp Momentum template → show the config knobs → pin → Deploy (replay mode).]**

**[SAY]** "In Agent Studio, I configure an agent from a strategy template. This is Sharp Momentum v2. It detects sustained price changes and filters isolated spikes. The form checks each threshold, warmup value, market choice, and risk limit. Veridex saves those settings under a config hash, so this run always points to the exact settings shown here."

**[ACTION: hit Deploy. Point at the returned run id.]**

**[SAY]** "Deploy checks the settings, feed, market mapping, and policy. If a check fails, the page names the reason and does not start the agent. If all checks pass, Veridex saves the agent record and returns a run ID. This run uses recorded data, so the page labels it as a replay."

### Beat 4: inspect a decision (2:05 to 2:50)

**[SCREEN: Cockpit. The streaming decision trail. Click an AGENT_ACTION → Decision Inspector.]**

**[SAY]** "The Cockpit shows each decision as it happens. The Decision Inspector puts the model's claim beside the value calculated by the scoring law. The claim has the label 'untrusted, not an input to score.' A source-code check also rejects LLM SDK imports from the scoring and verification modules."

### Beat 5: verify the proof card (2:50 to 3:35)

**[SCREEN: Proof Card → click Verify. Show the per-check verdicts going green. Then flash the Solana explorer tab.]**

**[SAY]** "Each proof card has a hash for the saved events, seven checks, and a manifest that can be recorded on Solana. This is the devnet transaction. The Verify button runs the scoring law again and returns a result for each check. Changing a saved event breaks the hash. Changing only a score row fails the metrics-recomputed check. The test suite covers both cases."

### Beat 6: how TxLINE supplies the data (3:35 to 4:15)

**[SCREEN: Terminal 1. The demo_phase2d output. Then a quick flash of the endpoints table in docs/submission.md.]**

**[SAY]** "TxLINE supplies the market data. StablePrice removes the bookmaker margin, so the outcome probabilities add up to one. Live agents read the SSE odds stream. The fixture history endpoint returned sixty-five thousand updates for one World Cup match. Veridex saves those updates in a content-hashed ReplayPack. That lets judges run the same demo after the World Cup ends and calculate the same results offline."

### Beat 7: results from captured data (4:15 to 4:45)

**[SCREEN: README real-data section. Show the Run-001 and Run-002 results.]**

**[SAY]** "We tested the drift agent on eighteen finished World Cup fixtures. It averaged plus sixty-one basis points of closing-line value and beat three fixed baselines in that sample. The result did not hold in the first out-of-sample test, which had only two effective fixtures. We kept it as a benchmark. We then compared its decisions with Polymarket prices. The apparent edge fell from about six hundred basis points on longshots to thirty on favorites. That pattern points to a pricing-scale difference, not a usable trading edge. These were estimated mid-prices, not fills, so Veridex reports no executable edge."

**[SCREEN: end card. Repo URL + access link + "Trading agents cannot verify their own results."]**

---

## Timing summary

| Beat | Window | Content |
|---|---|---|
| 1 | 0:00–0:30 | The problem (tagline cold open) |
| 2 | 0:30–1:00 | The chain / what Veridex is |
| 3 | 1:00–2:05 | Studio: configure → preflight → deploy (replay label visible) |
| 4 | 2:05–2:50 | Cockpit + Inspector: the untrusted-LLM fence |
| 5 | 2:50–3:35 | Proof Card → Verify recompute → Solana anchor → changed-data example |
| 6 | 3:35–4:15 | TxLINE: StablePrice fair value, SSE live, 65k-update history → ReplayPacks, judges-can-rerun |
| 7 | 4:15 to 4:45 | Run-001 candidate CLV signal, failed out-of-sample test, and Run-002 venue comparison with no executable edge |

## If something breaks on camera
Show the failure. A failed preflight names the reason. An unverified proof shows "NOT verified." Explain the failed check and retake if needed. Do not edit the footage to show a pass that did not occur.
