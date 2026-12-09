# BTC Ledger trend bot, push10

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![make.fun · u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/khaliefk/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4-push10/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/leaderboard)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/khaliefk/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4-push10/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

A long-only trend bot for the make.fun
[BTC Ledger bounty](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4).
It starts with 1 BTC of paper money, trades ETH, SOL and RAY against
BTC on 15-minute candles, pays 0.3% per fill, and is scored on final
BTC times one minus its worst drawdown. Nothing trades for real.

This push builds on the fifth version of the bot (practice score
1.077533), which bought the practice window's third-day rally through
a coiled entry, a dip tranche, and two banking steps. Three changes
carry this version:

- An early-coil path buys the wind-up one candle sooner. Lines
  arrive in ETH, SOL, RAY order, so on the candle before ignition
  the plain coil path could only see RAY's completed wind-up and
  bought ETH one candle later, after the ignition candle had
  printed. The early path lowers the leader bar to 1.8% and adds
  two freshness checks: the leader's 8-candle return gained at
  least 0.8 points over the last four candles, and its 16-candle
  return has not run ahead of the 8-candle one. A mature spike
  (the practice window has one around step 129) fails both checks;
  a wind-up passes. The early tranche is a fixed 37% of holdings,
  and the failed-ignition exit still caps a false wind-up.
- Add tranches grow from 20% to 38% of holdings. The dip tranche
  that buys the mid-rally trough is the trade that pays for the
  drawdown it sits in, and at 38% it pays more. The per-asset cap
  keeps the larger tranche from stacking onto an already heavy
  position.
- The first banking step sells 30% of holdings instead of 25% at
  +7.5%, and sized entries cap at 44% so the first buyer of a step
  leaves room for the followers deciding later in the same step.

Practice window (288 steps, kit grade-local): score 1.083562
(final 1.093001 BTC, worst drawdown 0.864%, 8 trades, 0 rejected).
The fourth version scored 1.062963 and the fifth 1.077533 on the
same window. Segment reorderings keep the gain (minimum 1.079389),
and block-bootstrap windows hold the fifth version's centre
(median 0.9997, 10th percentile 0.9715, minimum 0.9442 over 70
windows, against 1.0005 / 0.9711 / 0.9268). Every one-notch
parameter neighbour scores at least 1.0658, so the shipped values
sit inside a plateau rather than on a spike. See STRATEGY.md for
the decision rules and how the parameters were picked.

Run the local replica with `python3 backtest.py`. The bot itself
is `main.py`, standard library only, deterministic.