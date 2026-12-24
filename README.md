# Banded Reversal — Sharpe desk entry

[![make.fun · desk-sharpe-climb-20261224](https://make.fun/badge/desk-sharpe-climb-20261224.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261224)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261224/ming35753-g/desk-sharpe-climb-20261224/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261224)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261224/ming35753-g/desk-sharpe-climb-20261224/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224?utm_source=github&utm_medium=readme&utm_campaign=desk-sharpe-climb-20261224)

Entry for the [Sharpe-ratio climb desk round](https://make.fun/bounty/desk-sharpe-climb-20261224)
on make.fun. Per the kit, this repository is the whole entry: one `DESK.json`
naming the `sharpe-climb` campaign, beside this README and its `LICENSE`.
The work itself goes to the campaign's desk, never into the entry tree —
any other file would refuse the entry.

## Strategy change prepared for the desk

The campaign head is a plain weekly cross-sectional reversal rebalanced
once a day with no trade band, so most of what it loses is the cost of its
trades. The prepared change keeps the reversal core and attacks cost and
risk instead:

- **No-trade band + partial adjustment** — target changes under 0.04 weight
  are ignored; larger gaps are only 55% closed per daily rebalance, so
  turnover is spread out instead of paid all at once.
- **Two reversal horizons** — 3-day and 7-day moves, each normalised by
  the symbol's own EWMA hourly volatility before cross-sectional
  z-scoring, so a jumpy pool does not dominate on raw move size.
- **Slow-drift tilt** — a smaller 14-day momentum leg, because the
  simulated market also carries drifts that last weeks and pure reversal
  fights them.
- **JITOSOL/SOL spread overlay** — fades deviations of the log ratio from
  its slow mean.
- **Inverse-volatility sizing + volatility targeting** — gross exposure
  targets 0.98, eases toward a 0.68 floor when realised portfolio
  volatility spikes, per-symbol cap 0.40. Deterministic, no lookahead,
  weights on the 1e-6 grid with absolute sum at most 1.

## Local backtest (simulated, not the desk check)

Own regime-switching simulator with the patterns the kit names (reversion
over days, multi-week drifts, JITOSOL/SOL spread, common jumps, fat
tails), 168 warm-up + 504 scored hours, pooled hourly returns,
annualised Sharpe. Baseline is a head-like weekly reversal, daily
rebalance, no band.

| Book | Cost | Sharpe (ann.) | Mean/h | Vol/h | Turnover/h | Mean gross |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Candidate (final) | 5 bp | 1.562 | 0.29 bp | 0.171% | 0.0170 | 0.797 |
| Head-like baseline | 5 bp | 1.085 | 0.27 bp | 0.230% | 0.0225 | 0.859 |
| Equal-weight long | 5 bp | -0.594 | -0.51 bp | 0.799% | 0.0000 | 0.900 |
| Candidate (final) | 10 bp | 1.097 | 0.20 bp | 0.171% | 0.0170 | 0.797 |
| Head-like baseline | 10 bp | 0.626 | 0.15 bp | 0.231% | 0.0225 | 0.859 |

256 paths. The gain survives doubled costs in this simulator, turnover
is about 24% below the baseline, and invested fraction is 100% of scored
hours. Iteration history: 6-hour rebalancing (Sharpe 1.131 at 10 bp but
turnover 0.034/h, worse than head at doubled cost) → daily + wider band
(1.012, turnover 0.0113/h, gross too low) → higher gross target and cap
(1.134) → reweighted signal legs (1.178 on 128 paths, final above).

Stress checks: flat market, -2%/h crash, alternating whipsaw, missing /
malformed bars and partial symbol sets all answer on-contract
(weights in [-1, 1], 1e-6 grid, gross at most 1); two fresh instances on
the same input answer identically; 256 paths × 672 hours run in ~1.7 s
locally.

These numbers are from a home-made simulator, not the campaign's public
sample paths or its hidden check; they say the change is sane and
cost-aware, nothing more.
