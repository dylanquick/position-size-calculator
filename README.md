# Position Size Calculator

A futures position size calculator built for prop firm evaluation
accounts: enter your stop distance and risk budget, get exact
contract count and drawdown-survival context before you enter.

Companion to the [Prop Eval Simulator](https://dylanquick.github.io/prop-eval-simulator/).

## What it does

- Contracts: MNQ, NQ, MES, ES, M2K, RTY, MYM, YM, MGC, GC, MCL, CL,
  with an editable $/point override
- Stop entered as distance in points, or as entry + stop prices
- Risk budget in dollars or as a % of remaining drawdown
- Live outputs: contract count (rounded down, fees counted against
  the budget), actual dollar risk, $/point exposure, risk as a share
  of remaining drawdown, and how many consecutive full-stop losses
  the drawdown survives
- R-multiple target prices (1R-3R) with dollar P&L when an entry
  price is given, plus an optional thirds scale-out plan
- Warning when a single loss would exceed 10% of the drawdown buffer
- Sweep table of contracts/risk across 10-50 point stops

## Why I built it

Position sizing is where prop evaluations are won or lost. Risking
$1,000 on a 50k eval with a $2,000 trailing drawdown means two
normal losses end the account. This calculator makes the math
explicit before entry: wide stop, fewer contracts, constant dollar
risk.

## Assumptions

Sizing rounds down so risk never exceeds budget. Fees and slippage
can add to losses beyond the modeled stop. Illustrative only, not
financial advice.

## Tech

Single self-contained HTML file, vanilla JavaScript, no dependencies.
