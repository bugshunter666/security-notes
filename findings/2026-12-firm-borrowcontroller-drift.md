# Repository and deployment disagree: FiRM BorrowController

Public issue: [InverseFinance/FiRM#159](https://github.com/InverseFinance/FiRM/issues/159)

## What was checked

The `BorrowController` in the public repository at commit `6cd9f06` against the
`BorrowController` deployed on Ethereum at
`0x01ECA33e20a4c379Bd8A5361f896A7dd2bAE4ce8`.

## What differed

Two behaviours, both in the direction of the deployment being the safer one:

1. **Daily borrow limit.** The repository tracks per-UTC-day buckets
   (`dailyBorrows[msg.sender][day]`), so capacity resets at midnight UTC. The
   deployment refills continuously:
   `availableBorrowLimit = min(remaining + elapsed * dailyLimit / 1 days, dailyLimit)`.
2. **Contract whitelist.** The repository allows `msgSender == tx.origin`. The
   deployment additionally requires `msgSender.code.length == 0`, which is the
   EIP-7702 check: an EOA that has delegated to a contract does not pass.

## Why it matters

The project's own Security & Safety page describes the deployed behaviour, so
the page is right and the repository is the stale side. Anyone reviewing the
repository is reviewing a contract that is not running, and the rolling window
the page promises does not exist in the code they are reading.

## Severity

Informational for the protocol as deployed, because production is the stricter
of the two. It is not informational for anyone auditing from the repository, and
it is worth fixing so the next review starts from the truth.

## Method note

This is the cheapest check in the list and it keeps paying: fetch the bytecode at
the address, list the function selectors, compare constants and branches against
the commit the project points at. It has produced a lead in more than one target.
