# u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532

[![make.fun · u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532](https://make.fun/badge/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532.svg)](https://make.fun/bounty/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532)
[![rank](https://make.fun/badge/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532/Dimah28/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532/rank.svg)](https://make.fun/bounty/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532)
[![reward](https://make.fun/badge/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532/Dimah28/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532/reward.svg)](https://make.fun/bounty/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532)

Entry for the [Pump.fun Sharpe Sprint — Cleanest Paper Bot Wins](https://make.fun/bounty/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532) bounty on make.fun ($2 USDC, places by hourly Sharpe ratio).

## Strategy — Stampede Completer Hunter (Sharpe variant)

`main.py` (Python 3.13, standard library only) trades paper money on the
pump.fun replay. Ranking is hourly Sharpe, so the bot banks on the
steadiest edge found on the dev window: rare, high-conviction completer
holds with tiny drawdown, not frequent small trades. It watches every
coin for 60 slots and enters only on a proven stampede — ≥50 trades,
≥70 distinct buyers, ≥30 SOL net buying in the window, price ≥2.5×
create and within 30% of its window high, creator not sold — 0.05 SOL
per coin, max 4 elite positions. Then it holds for curve completion
(14.7× create); the only exit is 14,400 slots without a trade. Small
0.01 SOL probe round trips pace to 25 coins over 6 hours (the final
window is 6 hours) so the 20-distinct-mint minimum bar clears inside
the final. A take-profit cap was tested on this window and never fired
(winners complete between batches), so hold-to-completion stands.

## Local backtest (this competition's kit, driver process, 3 runs)

- **Net PnL +0.232097276 SOL, hourly Sharpe +0.2517, Sortino 7.82**
- 28 round trips over 28 distinct coins, win rate 28.6%, max drawdown 0.34%
- Deterministic: `action_log_sha256` identical every run
- Baselines on the same window: hold-cash 0, equal-weight −0.023 SOL
  (Sharpe −0.22), sniper −0.47 SOL, momentum −9.49 SOL, reversion −4.00 SOL

## Run

The entrypoint is `main.py` at the repository root; it speaks the
`agent-fun/replay/v2` protocol on stdin/stdout. See `main.py` for the
full design notes.
