# Negative result: Fraxlend pair sweep

What was tested, and why nothing was submitted. Written down because "we looked
and it held" is information too, and because the next reviewer of the same
target should not have to repeat the sweep.

## Scope

Fraxlend pairs on Ethereum and Base, read from the live deployments rather than
from the repository.

## What was done

- Enumerated the deployed pairs: 84 in total (18 on Ethereum, 66 on Base), plus
  one Arbitrum pair sampled directly.
- For each pair, read `maxLTV`, `borrowLimit`, the oracle, the collateral and the
  asset, and compared the configured borrow limit against the cap the market
  enforces.
- Ran a fork-based invariant harness over a representative pair, with handlers
  for `borrowAsset`, `addCollateral`, `removeCollateral` and `liquidate`, and
  invariants for debt accounting, collateral accounting and the borrow limit.
- Checked the deployer address against the other chains to see whether the
  deployment and the repository were in step.

## What held

- Every pair in the sweep sat at its configured borrow limit. None was left open
  in a way that lets a position exceed the cap.
- The debt and collateral accounting invariants held across the runs: no path
  found where a user removes more collateral than allowed or repays less than
  owed.
- The repository is behind the deployment rather than ahead of it, which is the
  safer direction but still means the repository is not the thing to audit.

## Why nothing was submitted

No extraction path was found. A governance parameter being reachable is not the
same as money leaving the system, and reporting it as a vulnerability would have
been wrong.

## What would be worth looking at next

Liquidation paths under a manipulated oracle, and the interest accrual rounding
over long periods. Neither was covered here.
