# security notes

Working notes from smart contract reviews: how a review is run, what it covers,
what a report looks like, and a few results written up in public.

This is not a portfolio of findings. It is the method, plus the parts of the work
that can be shown without disclosing anything that belongs to someone else.

## The method

1. **Read the deployment, not only the repository.** Bytecode at the address,
   the admin and proxy setup, the parameters that are actually set. A repository
   that has drifted from what is running makes every later conclusion wrong, so
   this check comes first.
2. **Write down what must always be true** before looking for a bug. Money in
   equals money out plus what is still held. Shares outstanding equal the sum of
   holders' shares. Only the owner can change the owner. An invariant you cannot
   state is a part of the system you do not understand yet.
3. **Turn each statement into a test.** Fork the chain at a pinned block, write a
   handler that only does what a real user could do, and let Foundry try to break
   the invariant. `evm-invariant-harness` in the repositories is the template I
   use for this.
4. **Check the economics, not only the code path.** A function that lets a user
   withdraw one wei too much is a rounding note. The same function with a
   repeatable path, a flash loan and a thin market is a finding. If the money
   does not actually come out, the lead is dropped and written down as a
   negative result.
5. **Write it as the fix.** The report says what breaks, what it costs, how to
   reproduce it, and what to change. If the fix is one line, say the line.

## What a review covers

- Access control: who can call what, and what happens when the owner key is
  wrong, shared or a contract.
- Accounting: share price, debt, escrow per user, rounding direction, first
  depositor, donations into the balance.
- External calls: reentrancy, return values that are ignored, tokens that do not
  behave like ERC20.
- Oracles and limits: staleness, decimals, the difference between the price a
  contract reads and the price a user can trade at.
- Upgrade and deployment: initialisers, proxy admin, storage layout, the gap
  between repository and chain.

## What a report contains

Scope with addresses and commit hashes, the invariant or assumption that breaks,
a numbered reproduction, the impact in money or authority, severity with the
reasoning, and a recommended fix. A finding without a reproduction is a
hypothesis.

## Public write-ups

- [Accepted: a replayed signature could roll a fragment back](findings/2026-12-vaultkeepr-fragment-replay.md)
  (public issue: VaultKeepR/vaultkeepr-public#117, maintainer confirmed the report and described the fix)
- [Repository and deployment disagree: FiRM BorrowController](findings/2026-12-firm-borrowcontroller-drift.md)
  (public issue: InverseFinance/FiRM#159)
- [Docs overstate borrowing capacity: FiRM PPO example](findings/2026-12-firm-ppo-docs.md)
  (public issue: InverseFinance/FiRM#160)
- [Two reputation-record issues in ARLVerifiedEvaluator, and the team's ruling](findings/2026-12-arl-evaluator-reputation.md)
  (one ruled intended behaviour, one accepted for the next evaluator revision)
- [Negative result: Fraxlend pair sweep](negative-results/2026-12-fraxlend.md)

Everything else stays private until the project has fixed it or published it.
That includes reports still open on a bounty program and anything a client has
not agreed to disclose.

## License

MIT for the text here.
