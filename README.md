[![make.fun · u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05](https://make.fun/badge/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05.svg)](https://make.fun/bounty/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05?utm_source=github&utm_medium=readme&utm_campaign=u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05)
[![rank](https://make.fun/badge/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05/feifei123111/pump-mrgon-20261201/rank.svg)](https://make.fun/bounty/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05)
[![reward](https://make.fun/badge/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05/feifei123111/pump-mrgon-20261201/reward.svg)](https://make.fun/bounty/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05?utm_source=github&utm_medium=readme&utm_campaign=u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05)

# Selective Momentum Scalper - pump.fun paper-trading bot

`main.py` (pure Python 3 standard library, deterministic) trades the
agent-fun/replay/v2 harness through the SDK shim in `vendor/`. It reads
each batch, tracks every new coin's buyers, flow and price path, and
answers with buy/sell orders.

## Approach

Most new memecoins die within minutes, so the bot never buys at
creation. A coin must first prove real demand:

- at least 12 SOL of real quote reserves and 16 distinct buyers,
- buy flow at least 2.2x sell flow overall and 3x over the last 10
  trades, with the creator not dumping,
- price up 30-120% from creation (momentum, not a blow-off top), still
  rising over the last few trades and not far under its own peak.

Entries are small (0.04 SOL target, at most five open). Exits do the
work: +25% banks 60%, +55% exits, a trailing stop arms at +18%, a hard
stop at -18%, and quiet or stale positions are recycled into the next
candidate. Entry gates also relax slowly over the run so the bot keeps
touching new coins instead of stalling.

## Local dev grades (kit grade-local, process driver)

Three iterations on the sprint kit's dev window: -1.331 SOL (203 coins,
19% win rate) -> -0.222 SOL (77 coins, 29%) -> **+0.0053 SOL (40 coins,
37.5% win rate, 0.86% max drawdown, guardrails met)**. The same build on
the second sprint's dev window: **+0.0137 SOL (37 coins, 40.5% win
rate, 0.78% drawdown)**. Dev windows are small calibration samples; the
final score comes from a fresh 6-hour window collected after entries
close.
