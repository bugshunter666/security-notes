# Accepted: replayed signature can roll a fragment back (VaultKeepR)

Public issue: [VaultKeepR/vaultkeepr-public#117](https://github.com/VaultKeepR/vaultkeepr-public/issues/117)
Filed 18 December 2026, confirmed by the maintainer on 19 December 2026.

This is the first report of mine that a team has accepted in public, so it is
written here plainly rather than dressed up.

## What I reported

`storeFragmentMeta()` in `contracts/src/VaultKeeperFragments.sol` recovers the
signer from a struct containing only `(lookupIdHash, keccak256(encryptedPayload),
owner)`. There is no nonce, version or deadline in what the owner signs, so a
signature the owner produced earlier stays valid forever. Anyone who saw an
earlier signed payload, in a relayer log or in old calldata, can resubmit it and
put a fragment back to bytes the owner has already rotated away from.

The fix I proposed was a per-`lookupIdHash` nonce or version inside the typehash,
checked against a stored value, with the alternative of a deadline if staleness
was acceptable.

## What the maintainer said

From the issue, 19 December 2026:

> Thanks for the report, and for the clear write-up. You are right:
> `storeFragmentMeta` signed only `(lookupIdHash, keccak256(encryptedPayload),
> owner)`, so an older valid signature could be replayed to roll a fragment back.
>
> The fix is done: the signed struct now includes a per-`lookupIdHash` nonce,
> checked against a stored value and incremented on every write. The client
> signers read the current nonce first, and a replayed signature is rejected (the
> relay returns 409). Regression tests cover replay after a rotation.
>
> The updated contract will be redeployed today. No need to send a test or patch.

## Scope of the claim

The maintainer confirmed the flaw, explained it in their own words, and described
the fix they made. That is what this entry says, and nothing more.

- The fix is a code change plus a redeploy that, as of the maintainer's reply,
  had not happened yet. Nothing here claims a deployed contract was updated.
- Nothing here claims the flaw was exploitable against a live deployment. The
  issue is about the contract in the repository.
- The issue is still open; the discussion lives there, not here.

## Why it is worth writing down

It is a small, clean example of the class of bug that only shows up when you read
what a function signs rather than what it does: the storage write is correct, the
signature check is correct, and the gap is in what the signature covers. It is
also the first time the method in the rest of this repository produced something
a team agreed with in public.
