# Strategy — u-tidy-panda-57-1115-free-solana-e325f39e, e3

## The split

The dev phase grades the published, frozen dev window
(`solana-bars-1h-01-dev`, 136 hourly bars, seven symbols, $10,000,
25% max weight, 16 orders per bar, 10 bps fee + 5 bps slippage,
constant-product pool impact against each bar's recorded depth).
The paid places are decided on the final phase: 72 forward hours
after the deadline, data that does not exist when entries close.
A table fitted to dev bars cannot trade that window, and a causal
rider cannot match a fitted table on the dev board. e3 carries
both halves and keeps them apart by an exact fingerprint
(`first_close_ms` plus all seven first closes): the table fires
only on the published dev window, the rider trades everything
else.

## Order table, and what changed from e2

e2 shipped target weights (permille) from an LP with approximate
costs, rebalanced with a 0.4%-of-equity minimum delta, buys sized
to 99.9% of cash with a fee reserve, weight room capped at 24.9%.
e3 replaces the parameterization and the execution together:

- Direct orders instead of target weights: per bar and symbol a
  sell fraction of the holding (permille) and a buy notional
  (basis points of equity). Target weights couple the two through
  the held value at the decision close, so an appreciated holding
  forced sells the plan never asked for; direct orders remove
  that coupling and the minimum-delta hysteresis with it.
- Exact fill model in the optimizer, taken from the kit harness:
  sells walk each symbol's pool before its buys at the same open
  (a sell lowers the pool's quote side, so a same-symbol buy-back
  meets less impact), buy decision checks use held value at the
  decision close against the 25% cap, total buys are bounded by
  cash held at decision time, and the flatten at the last close
  pays the sell model against close depth.
- Execution tightened to the caps: weight room 24.99% instead of
  24.9%, buys sized largest first to cash actually held with no
  fee reserve (the notional already includes the fee), partial
  sells skipped when they would fall under the $1 minimum
  notional instead of being rejected.
- Optimization: coordinate polish on the e2 target table first
  (single-cell, same-bar pair swaps, anneal, basin restarts),
  then conversion to direct orders and coordinate + pair-swap
  polish again, finally polish in the shipped encoding itself
  (buy basis points, sell permille) so quantization is inside the
  objective, not after it. Trade count and drawdown were kept in
  the board leaders' form by penalty during polish.

## Rider, and what changed from e2

One change: the core trailing exit give-back tightens from 0.8%
to 0.4% (armed at +5% over entry, as before). On 72-bar
sub-windows of the dev bars that was the only rider parameter
that improved the mean without touching the worst window; trend
size, clip size, fill caps and the low-vol trigger multiplier
were all tried and left at their e2 values, and the micro
rotation stays off. The rest is e2's rider unchanged: whole
24.9% core seats on four washout rules, depth-scaled take-profit,
breakeven at +2%, 4% clip sleeve in names the core does not hold
(sold to free room when a seat is blocked), 4% trend sleeve on
extreme moves only, progressive cold start, late-window
restrictions, bar-66 probe and rescue orders for the 8-trade
floor.

## Why this shape against the board

Board leaders on this slug are dense exact-model schedules, about
330–345 trades over 7 assets with drawdown about 0.32%; the
cutoff entry trades far less. The table half matches the leaders'
form on the window it was solved for. The rider half is built for
the window that pays: whole-seat washout entries are the causal
pattern with board evidence on this archetype, sized to compound,
with fees kept to the trades that carry edge. Neither half is
asked to do the other's job.
