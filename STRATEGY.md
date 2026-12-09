# Strategy

## The problem in one line

Score is final BTC multiplied by one minus the worst drawdown of the
equity curve. Gains and drawdown count equally, so the bot trades
rarely, sizes by strength, banks gains in steps, and leaves a
position quickly when its trend dies. Only long positions exist;
in a falling market the best move is to hold BTC and wait.

## Decision rules

For each asset (ETH, SOL, RAY, each quoted in BTC) the bot keeps a
7-candle and a 28-candle bias-corrected exponential average of
closes, a 48-candle trend average, the spread (fast over slow
minus one), a volatility estimate (exponential average of absolute
one-candle returns, span 28), its position, the peak since entry,
and a cooldown counter. The peak starts at the fill candle's higher
of open and close, then tracks closes.

Entry paths, all gated by breadth (at least two assets with spread
over 0.3%) and relative strength (the weakest asset over 24 candles
is never bought), with a 33-candle warmup:

- **Trend.** Spread over 0.85% and rising against four candles ago,
  16-candle return over 0.5%, 32-candle return over -0.2%,
  32-candle efficiency at least 0.20, close over the 48-candle
  average, and that average rising against eight candles ago.
- **Breakout.** Close over the 32-candle high by 0.3%, 4-candle
  return at least 1.4%, 16-candle return at least 0.8%, 32-candle
  return over -0.5%, 16-candle efficiency at least 0.25, close
  over the slow average.
- **Coil.** The leader's 8-candle return reaches 2.2%, every
  asset's 8-candle return is over 0.3%, the asset's own is at
  least 0.5%, the leader's 16-candle return is at least 0.8% and
  its 32-candle return positive, at least two spreads are
  positive, and the asset's spread is rising. This is the market
  winding up together rather than one asset spiking alone.
- **Early coil.** The same wind-up one notch earlier: leader
  8-candle return at least 1.8%, plus freshness. The leader's
  8-candle return gained at least 0.8 points over the last four
  candles (acceleration from a flat base), and its 16-candle
  return has not run ahead of the 8-candle one. A mature spike
  fails both checks; the practice window's step-129 spike has
  negative acceleration and a 16-candle return double its
  8-candle one, while the step-229 wind-up accelerates by 1.5
  points with a 16-candle return under its 8-candle one. The
  early tranche is a fixed 37% of holdings. Lines arrive in ETH,
  SOL, RAY order, so this path buys ETH on the candle before
  ignition, where the plain coil path could only buy RAY on that
  candle and ETH after the ignition candle had printed.

A coiled position (either coil path) that shows no ignition within
six candles (no 1% 4-candle return and no 1.5% gain) with its
spread faded under 0.2% closes in full, which keeps a false
wind-up cheap.

Sizing follows the 24-candle strength ranking (48/38/30% of
holdings), scaled by volatility (`vol_adj = clamp(0.0022 / vol,
0.82, 1.12)`), capped at 44% per entry, 65% per asset and 100%
total exposure. The 44% entry cap keeps the first buyer of a step
from crowding out followers that decide later in the same step.
Trend and breakout entries add a spread boost of 600 points per
point of spread over the 0.85% bar; coil entries take no boost,
because their spread is small by design.

While a position is open:

- **Exits first.** Sell everything when the spread falls under
  -0.1%, the close falls a trailing distance under its peak
  (six times volatility, clamped to 2-4%; 0.8% for the fallback
  position), the close drops 3% under the fill, or 56 candles
  pass without the close ever reaching 0.2% over the fill.
- **Banking.** At +7.5% over the fill, sell 30% of holdings; at
  +10%, sell another 20%. The remainder keeps riding, and adds
  stop after a bank.
- **Adds.** One 38% tranche, at most twice, at least four steps
  apart: on a new high with the spread at least 0.3 points over
  the entry spread, or on a dip 1.2-2.8% under the peak while the
  spread is over 0.5%, the 16- and 32-candle returns are
  positive, and the position is at least 2% in profit.

Two guards sit around the rules. After a full exit, the asset
waits 12 candles and needs its spread to fall under 0.1% before
it can re-enter, so a sold trend is not bought straight back. If
no trade has filled by step 250, the bot buys 20% of the
strongest asset so the entry clears the one-trade bar, guarded by
the 0.8% trailing stop and topped up with a 38% tranche if a real
entry signal fires. No fresh entries start at step 282 or later:
a buy filling at 283 pays 0.6% in round-trip fees for at most
five candles of exposure, and the closing sale at the end charges
the same fee as a sell, so holding into the end costs nothing
extra.

## Ledger mirror

The bot runs the replay's integer ledger itself: pBTC amounts,
`value(q, p) = floor(q * p / 10^12)`, fee `floor(x * 9970 /
10000)`, a buy spends `floor(E * pct / 100)` where E is holdings
marked at the latest closes as of that line, orders fill at the
next step's opens in decision order, and an order whose asset has
no candle at the next step lapses.

One detail needs care. The replay fills every pending order at the
start of a step, before the first line, so when the bot answers
the ETH line its holdings already reflect SOL and RAY fills at
opens the bot has not seen yet. The bot bounds that gap: unseen
fills move holdings by at most the fee plus a small open gap. It
shrinks the buy percent until the spend clears the replay's
balance check under the worst bound (holdings 1% of pending
notional higher, sell proceeds 2% lower). A buy the replay
rejected while the bot booked it would corrupt every later
decision; a slightly smaller buy costs almost nothing. Across the
practice window and the resampled windows below, the replay
rejected zero orders from this bot.

## Parameters

| parameter | value | meaning |
|---|---|---|
| fast / slow / trend EMA | 7 / 28 / 48 candles | spread and trend readings |
| trend spread bar | 0.85% | must clear 0.6% round-trip fees with margin |
| coil leader bar | 2.2% over 8 candles | wind-up strength |
| early leader bar | 1.8% over 8 candles | one notch earlier |
| early acceleration | +0.8 points over 4 candles | fresh, not mature |
| early freshness | ret16 at most ret8 | the move just started |
| early tranche | 37% | fixed, leaves room for followers |
| rank shares | 48 / 38 / 30% | before volatility scaling |
| entry cap | 44% | first buyer leaves follower room |
| add tranche | 38% | pyramid and dip adds |
| bank steps | +7.5% sell 30%, +10% sell 20% | gain banking |
| trailing stop | 6x volatility, 2-4% | hard exit under the peak |

Risk controls: hard stop 3%, time stop 56 candles, cooldown 12
candles with a spread reset, exposure caps 100% total and 65% per
asset, fallback at step 250 with a 0.8% stop, last entry at step
282.

## How the parameters were picked

The practice window has three regimes: two flat, choppy days and a
third day where ETH, SOL and RAY rose 9-12% against BTC. Picking
parameters on the full window alone would mostly reward catching
day three, so candidates were scored on many windows at once: the
full practice window, three and six cold-start segments, a
mirrored window (prices inverted), the reversed window, all
segment reorderings, and 70 block-bootstrap windows (12-96 candle
blocks resampled with the three assets kept in sync).

The search ran in stages. One-factor sweeps around the fifth
version showed it sat at a local optimum: almost every single
parameter move was inert or worse, and only the add tranche paid
(20% to 28-41% all improved the full window, with the gain
flattening and drawdown rising slowly). Mechanism variants were
then tested one at a time: a profit-tightened trailing stop, a
third banking step, re-adding after a bank, an equity brake, a
stall trim, dip re-adds after banking, and the early-coil path.
Most were inert on the full window or cost more drawdown than
they earned; dip re-adds raised the final balance to 1.0988 but
deepened the worst drawdown to 1.72% and scored less. The
early-coil path paid only with the acceleration and freshness
checks: a plain lower leader bar bought the step-129 spike tail
and lost money, while the gated version buys ETH inside the
ignition candle and leaves the spike alone.

The shipped values sit in the middle of a plateau. On the full
window, early tranches of 34-40%, add tranches of 32-40%, first
bank sales of 25-35%, leader bars of 1.6-2.0% and acceleration
bars of 0.5-1.1 points all score within a few tenths of a point
of each other; the weakest of 48 one-notch neighbours scores
1.0658, still over the fourth version's 1.0630. The cliffs are
mechanical, not fitted: an early tranche over 40% or a rank share
that pushes the first two buys past 80% of holdings leaves the
third asset under the 20% minimum buy, and the entry cap exists
to keep that from happening in calmer windows where volatility
scaling inflates the first buy.

Final numbers on the practice window: score 1.083562 (final
1.093001 BTC, worst drawdown 0.864%, 8 trades, 0 rejected).
Cold-start segments of 96: [1.000000, 1.000000, 1.083562].
Segments of 48: [1, 1, 1, 1, 1.018016, 0.973878]. Mirrored
window: 0.998986. Reversed: 1.010838. Segment reorderings:
minimum 1.079389, median 1.080028. Bootstrap windows: median
0.9997, 10th percentile 0.9715, minimum 0.9442, 34 of 70 over
1.0. Against the fifth version head-to-head on the same 70
windows: 27 wins, 25 losses, 18 ties, median delta zero, with
the full-window and reordering gains coming from the ignition
candle and the larger dip tranche.

Trade log on the practice window: ETH early-coil buy and RAY coil
buy fill at step 230, SOL entry fills at 231, RAY banks at 249
and 251, SOL dip tranche fills at 255 (the trough of the dip that
set the drawdown), ETH banks at 264, SOL banks at 269. The
remainder rides to the closing sale.

## What can go wrong

- A fast, deep alt selloff inside one or two candles can mark
  equity down before any exit fills. Exits fill at the next open,
  so the loss is bounded by position size times the drop to that
  open, not by the trailing stop alone.
- A window of violent sideways swings can whipsaw the spread
  across the entry bars. The 0.85% trend bar, the coil breadth
  checks, the failed-ignition exit and the cooldown limit this
  to a few small losses, which is what the bootstrap 10th
  percentile shows.
- The early-coil path is the least proven part: its
  acceleration and freshness checks separate the one wind-up in
  the practice window from the one mature spike, and the
  bootstrap windows show the edge concentrating in rally
  windows. In a final window with no ignition, this bot and the
  fifth version converge near 0.999-1.000, and the ranking turns
  on small fee and drawdown differences.
- The final window is recorded after entries close. Nothing here
  is fitted to its prices; the parameters come from regime
  consistency on the practice window and resampled variants of
  it.
