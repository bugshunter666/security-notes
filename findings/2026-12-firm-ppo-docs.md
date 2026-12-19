# Docs overstate borrowing capacity: FiRM PPO example

Public issue: [InverseFinance/FiRM#160](https://github.com/InverseFinance/FiRM/issues/160)

## What was checked

The Pessimistic Price Oracles section of FiRM's Security & Safety page, against
the deployed oracle at `0xaBe146CF570FD27ddD985895ce9B138a7110cce8` and the
wstETH market at `0x3FD3daBB9F9480621C8A111603D3Ba70F17550BC`.

## What differs

The page divides the selected price by the collateral factor and calls the
result "borrowable value per unit of collateral". In the deployed system the
oracle returns a price, `min(spot, twoDayLow * 10000 / collateralFactorBps)`, and
the market applies the collateral factor again in
`getCreditLimit = collateralValue * collateralFactorBps / 10000`.

The division in the oracle and the multiplication in the market cancel, so the
borrowable amount per unit is `min(spot * CF, two-day low)`, not the low divided
by the factor.

In the page's own worked example (spot $1,500, 48-hour low $1,000, factor 80%)
that is $1,000 per wETH, not the $1,250 the page states.

## Impact

A reader sizes a borrow from the documented number and is reverted at the lower
one. No funds at risk; a support ticket and a bad first borrow on the page that
explains the protocol.

## Severity

Low. Documentation, not code, but it is the page a new integrator reads first.

## Method note

Two multiplications and one division in different contracts are easy to miss
when each file is read on its own. Reading the price path end to end, from oracle
output to credit limit, is what made it visible.
