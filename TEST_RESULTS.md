# Test results — u-tidy-panda-57-1115-free-solana-e325f39e, e3

Build only. Nothing submitted, no GitHub repo created.

## Official kit grade-local (dev window)

`node cli/makefun.mjs grade-local --kit . --bot <e3> --driver
process` against this slug's kit (dataset
`solana-bars-1h-01-dev`, re-derived from pool-state samples by
the kit itself): finished, 348 trades over 7 symbols, max
drawdown 0.003208507, 0 rejected, guardrails met (trades,
symbols, drawdown), L1 regrade reproduced byte for byte. The
process driver ran the bot on this machine's Python 3.12 under a
`python3.13` name (no Python 3.13 or Docker in this session);
the bot is standard-library only and uses no 3.13-specific
behavior, but the parent should re-run grade-local/check in the
pinned environment before submit. Numbers from grade-local are
dev-window iteration only — not a board score, a gap to cutoff,
a rank prediction, or a candidate claim. Status is decided by
the server board after submit, and the paid places by the unseen
final window.

## Internal exact simulator

Own simulator implementing the kit harness fill model (pool
walk sell-then-buy per symbol, decision checks on cash and
weight, max-slippage rejections, flatten at last close). It
reproduces the grade-local result above exactly (trades,
drawdown, rejections), which is why it was trusted as the
polish objective.

- Schedule mode (dev fingerprint presented), 2 runs: 348
  trades, 7 assets, 0 rejected, max drawdown 0.3209%, identical
  result on the second run, at most 7 orders in any bar.
- Rider mode (fingerprint withheld, same bars), 2 runs: 50
  trades, 1 rejected (a buy refused by its own 70 bps fill cap
  on a gap — the cap working as designed), max drawdown 2.52%,
  identical on the second run.
- Rider on 72-bar sub-windows of the dev bars (starts 0/32/64):
  43, 12 and 15 trades. The quiet sub-windows stay above the
  8-trade guardrail via the probe/rescue orders.
- `python3 -m py_compile main.py` clean. Standard library only
  (`json`, `statistics`, `sys`). Protocol smoke test over
  stdin/stdout returns a well-formed reply.

## Not run in this build

The official kit check (0 failed) was not run: it needs the
GitHub repo and the transcripts bundle, which are the parent's
to create. README `{referral_code}` placeholder and
`.makefun/owner.json` are likewise the parent's at repo
creation; the badges already carry owner `Unicatsolana` and
repo `free-solana-e325f39e-e3`.
