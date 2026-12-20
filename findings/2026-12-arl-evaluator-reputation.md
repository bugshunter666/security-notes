# Two reputation-record issues in ARLVerifiedEvaluator, and what the team ruled

Reported to the ARL team by email on 20 December 2026, answered the same morning.
Neither issue was eligible for a reward. One of them the team accepted as a fair
point and listed for its next evaluator revision.

## Scope

`ARLVerifiedEvaluator.sol` at commit `42e4a56`, which the team describes as the
deployed v11, read at that commit. The review concentrated on the reputation
paths the previous release changed. Both issues were reproduced as Foundry tests
against the repository's own test harness. Nothing was broadcast and no mainnet
state was touched.

## 1. `retryFeedback` writes to an agent the provider no longer owns

`retryFeedback` (line 750) reads the agent id from `_configs[jobId].providerAgentId`
and calls `_writeFeedback` without asking `identity.ownerOf` again. Ownership is
checked once, in `approveCommittee` (line 423), and the flag it sets is never
refreshed.

So an outcome that was refused at settlement and kept in `feedbackPending` can be
written after the provider has transferred the agent. The reputation record then
lands on the new owner's agent: a rejection (value 0) or an approval (value 100)
recorded against an agent owned by a different party. No funds move and none are
locked.

The reproduction is a Foundry test on `42e4a56`: settle with the registry
refusing, assert `feedbackPending == 2`, transfer the agent to a stranger, let the
registry accept again, call `retryFeedback` from the stranger, and observe the
write land on the agent the stranger now owns.

**The team's ruling: intended behaviour, not eligible.** Their reasoning is
worth stating in their terms: the evaluator binds a job to the agent id when the
provider approves the committee, and from then on the outcome belongs to that
agent, whoever holds it. The write at settlement does not ask `ownerOf` again
either, on purpose, so that a provider cannot hand the agent away before
settlement and keep a rejection off its record. A retry that skipped the write
after a transfer would reopen exactly that route. An ERC-8004 agent carries its
history with it when transferred, and a buyer can read `unrecordedOf` for
outcomes still waiting.

That is a coherent answer, and it is the answer that matters: the behaviour is a
deliberate trade-off, and a transferable agent carries its record with it.

## 2. An outcome is lost for good when the identity registry does not answer

`approveCommittee` fails open when `ownerOf` does not answer, which leaves
`_agentBound` false. From then on `_feedback` returns before it counts the
outcome, nothing is kept in `feedbackPending`, and `retryFeedback` reverts
`WrongPhase`. The registry answering again changes nothing.

The reproduction: make the identity registry silent, approve the committee, let
the registry answer again, run the job to `finalize`, and observe
`reputation.count() == 0`, `feedbackPending == 0`, `outcomesOf(...).rejected == 0`,
and `retryFeedback` reverting `WrongPhase`. The outcome is not written, not
counted, and has no path to be sent later.

**The team's ruling: fail-open is deliberate and the trigger is outside the
reward table, but the point is accepted.** Their answer: `FeedbackFailed` is
emitted so the gap is visible on chain, and reaching it needs the canonical
identity registry itself to fail to answer, which no party to the job can cause
because the call is protected by a gas reserve check. A failure of a registry
they depend on is outside the reward table.

Then the part that matters for the next release, in their words:

> Your point that the outcome is then neither counted nor retryable is fair, and
> we have listed it for the next evaluator revision: bind the agent again at
> decision time when the first check got no answer, and count the outcome in
> `outcomesOf`.

v11 stays in place under their release policy, so that change ships with the next
version, with credit offered in the release notes.

## What this entry claims, and what it does not

- The team confirmed that the description of the code is correct in both cases.
  That is what is recorded here.
- Neither issue was rated. The report said both looked Low against the
  programme's table; the team ruled on eligibility, not on severity.
- No reward was paid on either. The first is intended behaviour. The second is
  an accepted improvement to how the next evaluator handles a silent registry.
- Nothing here claims either issue is exploitable for profit. The first moves a
  reputation record between two owners of the same agent. The second loses a
  record when a dependency fails.
- The team invited further findings in the same form. Nothing else from that
  work is published.

## Why it is written up

A review that ends in "the code is correct and the behaviour is intended" is
still a result, and a report that ends with one accepted change to the next
release is a better result than a list padded to look impressive. The useful part
of this exchange is the shape of it: two reproducible tests, a plain description
of the impact, and a ruling that can be checked against the code by anyone who
reads the commit.
