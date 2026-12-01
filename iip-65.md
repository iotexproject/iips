```
IIP: 65
Title: Bunker Mode: Quantum-Safe Staking Buckets
Author: Raullen Chai (@raullenchai), Chen Chen (@envestcc)
Discussions-to: https://github.com/iotexproject/iips/pull/87
Status: Draft
Type: Standards Track
Category: Core
Created: 2026-10-19
Revised: 2026-12-01 (Draft 5)
Requires: 59, 61, 64
```

## Simple Summary

A doomsday bunker for staked IOTX. Nobody knows when a quantum computer, or an
AI-assisted mathematical result, will break the ECDSA keys that protect IoTeX
accounts today. A post-quantum upgrade for ordinary accounts needs Ethereum,
exchanges, wallets, and hardware vendors to move together, and that will take
years. IoTeX does not have to wait for them to build a shelter.

This IIP lets any holder put a native staking bucket into **bunker mode** by
locking it with a second, hash-based key (SLH-DSA, NIST FIPS 205). Once a bucket
is locked, nothing that moves, re-owns, unstakes, or re-votes it is accepted
unless that key has signed it. An ECDSA signature alone is no longer enough,
so the bucket's principal, ownership, and votes stay protected even if the
owner's secp256k1 key is broken, within the scope and exclusions defined below.

### The bunker in three steps

1. **Go in now.** The owner binds a guard key to the bucket, once, while the
   ECDSA key is still safe. The bunker only protects what is inside when the
   storm hits, so earlier is better.
2. **Wait it out.** Inside, the bucket keeps voting and earning staking
   rewards. The door is heavy: a guard signature is about 16 KB and is made
   offline. That is acceptable because the door is rarely opened, a few times a
   year at most.
3. **Come out later.** When post-quantum accounts exist (IIP-64) and the
   ecosystem has caught up, the owner signs one guard operation to move the IOTX
   out.

```mermaid
flowchart LR
    now["Today<br/>bucket protected by ECDSA only"]
    bunker["Bunker mode<br/>guard key bound<br/>keeps voting and earning"]
    out["Later<br/>post-quantum accounts (IIP-64)"]
    storm(["Q-day or an AI-assisted break:<br/>ECDSA falls"])
    now -->|"1. BindBucketGuard, once"| bunker
    bunker -->|"3. guard-signed WITHDRAW or TRANSFER"| out
    storm -.->|"blocked: ECDSA alone cannot move it"| bunker
    storm -.->|"exposed"| now
```

*Figure 1. Go in early, wait it out, and come out with the guard key. "Bunker
mode" is the informal name for a guarded bucket; the specification below says
"guard".*

## Abstract

This IIP adds an opt-in **bucket guard** to native staking buckets. A guard is an
SLH-DSA-SHA2-192s public key plus replay counters, stored in a new staking-state
namespace. It introduces three new staking actions:

* `BindBucketGuard`, sent by the bucket owner, attaches a guard to a bucket.
* `GuardedBucketOp` performs one of a closed set of bucket operations, authorized
  only by the guard.
* `UnbindBucketGuard` makes or finalizes an unbind request on a bucket that has
  an optional recovery window (§5.1).

On a guarded bucket, the existing ECDSA-authorized bucket actions fail. Any
account may sponsor (submit and pay for) a `GuardedBucketOp`. Hash-based
signatures rely on well-studied properties of hash functions and avoid the
elliptic-curve and structured-lattice assumptions, so a guard is robust to a
break of either.

This IIP is a self-contained first deliverable of the IIP-64 migration. It needs
no EVM precompile, no new address format, no emergency mode, no account-level
key change, and no support from exchanges, hardware wallets, or other chains.

An owner MAY also give a bucket a **recovery window** (§5.1) against loss of the
guard key. The ECDSA owner can then remove the guard after a public wait of
about 90 days, unless the guard cancels the request or turns the window off
first. The window is off by default; it trades part of the protection against
an ECDSA break for recovery from a lost guard key (Security Considerations).

Non-staking co-custody vaults, proposed in an earlier version of Draft 5, are
specified in a separate draft, `iip-draft-qsb-vaults.md`.

### Overview

A guard is an additional lock, not a new owner. The bucket keeps its ECDSA owner,
its votes, and its rewards. What changes is who may move it.

```mermaid
flowchart LR
    ecdsa["ECDSA owner key<br/>secp256k1, breakable"]
    guard["Guard key<br/>SLH-DSA-SHA2-192s, hash-only"]
    sponsor["Sponsor<br/>any account, pays gas"]
    op["GuardedBucketOp<br/>UNSTAKE · WITHDRAW · TRANSFER<br/>CHANGE_CANDIDATE · RESTAKE · ROTATE"]
    subgraph B["Guarded native bucket"]
        bucket["owner · candidate · amount · duration"]
        rec["guard record<br/>algID · publicKey · generation · nonce · boundHeight"]
    end
    ecdsa -->|"BindBucketGuard, while unguarded"| B
    ecdsa -->|"DepositToStake, IIP-59 compounding"| B
    ecdsa --x|"Unstake, WithdrawStake, TransferStake, ChangeCandidate,<br/>Restake, MigrateStake, CandidateActivate, CandidateEndorsement<br/>fail with ErrBucketGuarded"| B
    guard -->|"signs CALL offline"| op
    sponsor -->|"submits and pays"| op
    op -->|"verified against the guard record"| B
```

*Figure 2. Once a bucket is guarded, the ECDSA key can only add funds to it
(and, if the owner chose a recovery window, request an unbind, §5.1).
Every operation that moves, re-owns, unstakes, or re-votes the bucket needs a
signature from the guard key. Anyone can submit that signed operation.*

## Motivation

1. **A vault IoTeX can ship alone.** Post-quantum signatures for ordinary
   accounts (EOAs) depend on decisions that IoTeX does not control: which
   algorithms Ethereum adopts, and whether exchanges, wallets, and hardware
   vendors support them. A transaction format that nobody else signs gives
   users nothing. A staking bucket is different. Every component of a bucket
   guard is a published NIST standard (FIPS 205), signing happens offline in the
   user's wallet, and any account can submit the signed operation. IoTeX can
   therefore offer a safe place for IOTX now, and follow the industry on EOAs
   later.
2. **Time is what makes an opt-in vault work.** A cryptographically relevant
   quantum computer is not believed to be imminent, and Bitcoin and Ethereum
   have not settled their own migrations. That lead time is the opportunity: a
   guard protects only buckets bound before a break, so the vault has to be
   filled ahead of time. A break of a *structured* assumption may also come with
   no hardware warning (IIP-64 §1.5), for example from an AI-assisted classical
   result. Holders are therefore encouraged to bind early.

   ```mermaid
   timeline
       title What a guard protects, before and after an ECDSA break
       section Now
           QSB fork activates : Owners bind guards to their buckets
       section Lead time
           The vault fills : Guarded IOTX keeps staking and earning rewards
       section ECDSA break
           Guarded buckets : Principal and votes stay safe
           Unguarded buckets : An attacker withdraws them or binds its own guard first
       section Post-quantum accounts
           Exit : Holders move funds to post-quantum accounts under IIP-64
   ```

   *Figure 3. The vault only protects what is inside it when the break happens.*

3. **Low-frequency operations can afford conservative cryptography.** Owners
   act on a bucket a few times a year, unlike EOA or contract signatures that a
   DEX user may produce many times a day. Bucket operations can therefore use a
   slow-to-sign, small-signature, hash-only scheme at a high security category.
   The on-chain costs that matter are verification time and action size, and
   both must stay far below the per-block budgets (§8).
4. **Votes are consensus.** Delegates are elected by bucket votes. Someone who
   can forge an owner's ECDSA signature can redirect votes with
   `ChangeCandidate`. Guarding that operation removes a path to capturing
   consensus.
5. **The vault also covers loss of the everyday key.** If an owner loses their
   ECDSA key, the guard alone can withdraw the bucket to a new address or
   transfer it to a new owner, with any account paying the gas.

## Specification

The key words MUST, MUST NOT, SHOULD, and MAY are to be interpreted as in RFC 2119.

### 1. Activation and dependencies

All rules take effect at the height of a future hard fork (`QSBHeight`, set by
governance). Before that height, all three new actions (`BindBucketGuard`,
`GuardedBucketOp`, and `UnbindBucketGuard`) are invalid, in both their native
and Web3 forms. Activation MUST
NOT precede Zanzibar Gamma, because this IIP relies on the
`RevertStakingStateOnFailedReceipt` behavior (§9).

### 2. Algorithms

Algorithm identifiers are those of the canonical table in IIP-64 §4.1.3, which
is the single registry for post-quantum algorithm identifiers on IoTeX. This IIP
does not allocate identifiers. Identifier values are carried as `uint32` in the
messages and transcripts of this IIP.

The set accepted by this IIP is fixed by consensus and is identical on every
node:

| ID (IIP-64 §4.1.3) | Algorithm | NIST category | Public key | Signature | Interface | Standard |
|---|---|---|---|---|---|---|
| `0x12` | SLH-DSA-SHA2-192s | 3 | 48 bytes | 16,224 bytes | Pure, external (`slh_sign` / `slh_verify`) | FIPS 205 final, 2024-08-13 |

This table is normative for this IIP on its own. Consensus under `ParamsV1`
does not depend on later edits of the IIP-64 registry; changing any entry
requires a new parameter version (§8).

* Any other algorithm ID MUST be rejected. Accepting another identifier from
  the IIP-64 table requires a future fork and a new parameter version (§8).
* Signatures use the FIPS 205 **external, pure** interface (`slh_sign` /
  `slh_verify`) with the context strings of §7. Pre-hash (HashSLH-DSA) MUST NOT
  be used.
* Implementations MUST select the parameter set from the algorithm ID, never
  from the key or signature bytes.
* Implementations MUST conform to FIPS 205 as published (August 2024), not to
  the SPHINCS+ round-3 submission. In particular, for category 3 the SHA2
  instantiation uses SHA-512 for `H_msg`, `PRF_msg`, `H`, and `T`, and SHA-256
  for `F` and `PRF` (FIPS 205 §11.2.2). Conformance MUST be demonstrated with
  NIST ACVP vectors.

When this IIP activates, the IIP-64 §4.1.3 role column for `0x12` SHOULD list
"bucket guard (this IIP)".

### 3. Scope: which buckets can be guarded

A bucket MAY be guarded only if all of the following hold:

* (a) It is a native bucket (`ContractAddress` is empty). Contract-staking buckets
  are out of scope.
* (b) It is not the self-stake bucket of any candidate.
* (c) It has no endorsement record in any state, including an unendorse-requested
  endorsement.

While a bucket is guarded, the protocol MUST keep (b) and (c) true. A guarded
bucket MUST NOT become a self-stake bucket through `CandidateActivate`, and MUST
NOT receive an endorsement record through `CandidateEndorsement`. Both fail with
`ErrBucketGuarded`. `CandidateRegister` either creates a fresh, initially
unguarded bucket or (zero-stake registration) none, so it is unaffected.

Conditions (b) and (c) are **structural**:

* (b) means no candidate's `SelfStakeBucketIdx` equals the bucket index,
  regardless of unstake or exit status.
* (c) means an endorsement-state `Get` for the bucket returns
  `ErrStateNotExist`.

Implementations MUST NOT substitute `isSelfStakeBucket` or the endorsement
`Status`. Both can report false or none for records that are still referenced or
have expired.

An endorsement record is deleted only by an explicit `CandidateEndorsement`
revoke; it does not disappear when it expires. A bucket that was ever endorsed
and not revoked is therefore out of scope under (c). Wallets SHOULD detect this
and guide the owner to revoke the endorsement before binding.

*Rationale:* candidate-level operations (`CandidateActivate`,
`CandidateDeactivate`, `CandidateTransferOwnership`, and the scheduled exit queue
of IIP-61) can change a self-stake bucket's role and vote weight under the
candidate's ECDSA key. They cannot be guarded without migrating candidate keys.
Excluding self-stake and endorsed buckets in v1 keeps every path that changes a
guarded bucket inside §6. Protecting delegate self-stake is left to the
candidate-key migration of IIP-64 §4.7.

### 4. State

A new staking-namespace key prefix `_bucketGuard = 9` holds the guard records.
The tag is given explicitly rather than appended to the staking protocol's
enumeration (`_const = 0` … `_candidateRewardSnapshot = 5`), because tags 6–8
are already used in the same `StakingNamespace`: 6 by the contract-staking owner
index (`LSDVoterIndexPrefix`) and 7–8 by the `eracow` copy-on-write layer
(`ControlPrefix`, `EntryPrefix`). Each tag holds one record type.

```
key   = _bucketGuard || uint64_be(bucketIndex)
value = protobuf BucketGuard
```

```protobuf
message BucketGuard {
  uint32 algID           = 1;  // 0x12
  bytes  publicKey       = 2;  // empty iff cleared
  uint64 generation      = 3;  // incremented on every key change: bind, rotate, transfer, clear, unbind
  uint64 nonce           = 4;  // incremented on every successful GuardedBucketOp
  uint64 boundHeight     = 5;  // height of the most recent key change, kept in a tombstone
  uint64 unbindDelay     = 6;  // recovery window in blocks (§5.1); 0 = none
  uint64 unbindExpiresAt = 7;  // 0, or the height from which the pending unbind request may be finalized
  uint64 cancelCooldown  = 8;  // 0, or the first height at which a new unbind request may be made
}
```

* A bucket is **guarded** iff a record exists with a non-empty `publicKey`.
* An absent record is treated as `generation = 0, nonce = 0`.
* `generation` and `nonce` MUST NOT decrease or reset during a bucket's
  lifetime, including across a clear followed by a rebind. Clearing a guard (§6,
  TRANSFER with `clearGuard`, or §5.1 FINALIZE) keeps the record as a
  tombstone: `algID = 0`, an empty `publicKey`, both counters retained,
  `boundHeight` set to the clearing height, and fields 6–8 zero. A counter
  overflow fails the action with `ErrGuardMismatch`. Each increment costs a
  paid action, so this check is defensive and is not expected to trigger.
* `nonce` is the guard nonce. It advances only when a `GuardedBucketOp`
  succeeds. No other action changes it: not `BindBucketGuard`, not
  `UnbindBucketGuard` (§5.1), not `DepositToStake` (which any account may
  call, §10), and not IIP-59 compounding. No path other than a guard-signed op
  advances `nonce`. On a bucket with a recovery window, an outstanding
  guard-signed op is still subject to §5.1: it fails once a pending request
  has matured, and a FINALIZE advances `generation`.
* **Recovery fields.** An unbind request is **pending** iff
  `unbindExpiresAt ≠ 0`. If `unbindDelay = 0`, then `unbindExpiresAt` and
  `cancelCooldown` are also 0: every transition that sets `unbindDelay` to 0
  zeroes them. A record that violates this is invalid, and a decoder MUST
  reject it. Zero fields are omitted from the encoding (below), so a record
  without a recovery window, and every tombstone, is encoded as a record of
  fields 1–5 only.
* Native bucket indices are never reused, because `totalBucketCount` is
  monotonic. Whenever a native bucket is permanently deleted, by any path
  (guarded WITHDRAW, or a legacy `WithdrawStake` or `MigrateStake` on a bucket
  that was cleared earlier), its guard record, including a tombstone, MUST be
  deleted in the same snapshot. A guard query for a deleted bucket returns the
  same empty record as for a bucket that was never guarded (§11).
* The record MUST be written through the same state manager and snapshot as the
  bucket, so that revert and historical reads cover it. On the Erigon backend it
  MUST be registered as a storage object.
* The record is stored in canonical protobuf form: fields in ascending order,
  each present field once, proto3 defaults omitted, minimal varints, and no
  unknown fields. A decoder MUST reject any other stored encoding.

### 5. Action: `BindBucketGuard`

```protobuf
message BindBucketGuard {
  uint64 bucketIndex = 1;
  uint32 algID       = 2;
  bytes  publicKey   = 3;
  bytes  acceptSig   = 4;   // by publicKey over ACCEPT or ACCEPT_R (§7)
  uint64 unbindDelay = 5;   // recovery window (§5.1): 0 (default) or UNBIND_DELAY_BLOCKS
}
```

Stateless validation (failure = invalid action): size (§8); `algID = 0x12`; `len(publicKey) = 48`; `len(acceptSig) = 16,224`;
`unbindDelay` is 0 or `UNBIND_DELAY_BLOCKS` (§8); intrinsic gas.

Execution (deterministic failures = failed receipt, §9.3):

1. Snapshot the state manager.
2. Load the bucket. It must exist (`ErrInvalidBucketIndex`) and be native
   (`ErrGuardScope`).
3. The caller (outer ECDSA sender) MUST be the owner (`ErrUnauthorizedOperator`).
4. §3 (b) and (c) must hold structurally (`ErrGuardScope`).
5. The guard record must be absent or a tombstone (`ErrGuardScope`).
6. `generation + 1` must not overflow (`ErrGuardMismatch`).
7. Verify `acceptSig` over `ACCEPT(newGeneration = generation+1, resultingOwner =
   owner, callHash = 0^64)` if `unbindDelay = 0`, or over the same fields in
   `ACCEPT_R` with `unbindDelay` otherwise (§7) (`ErrGuardSignature`). This is
   the proof of possession. No staking or guard state is written before this
   step succeeds.
8. Write `{algID, publicKey, generation+1, nonce (unchanged), boundHeight =
   blockHeight, unbindDelay}`, with no pending request and `cancelCooldown = 0`,
   emit the bind log, and settle.

Binding is never closed (no cutoff). After an ECDSA compromise, an attacker can
bind an unguarded bucket immediately, even while it is still locked by maturity
or withdraw delays; binding confers no recovery entitlement on the previous ECDSA
controller. **Protection requires binding before compromise.** A bucket bound
with a recovery window also needs a guard that stays online (§5.1).

#### 5.1 Recovery window: `UnbindBucketGuard`

With `unbindDelay = 0`, the default, only a guard signature can remove a
bucket's guard. An owner MAY instead bind with
`unbindDelay = UNBIND_DELAY_BLOCKS` (§8, about 90 days). The ECDSA owner can
then remove the guard without the guard key, by an unbind request that becomes
final only after `unbindDelay` blocks, and that the guard can cancel until then.
This protects against loss of the guard key, and costs part of the protection
against an ECDSA break (Security Considerations).

```protobuf
message UnbindBucketGuard {
  uint64 bucketIndex = 1;
  uint32 step        = 2;   // 1 = INITIATE, 2 = FINALIZE
}
```

Stateless validation (failure = invalid action): `step` is 1 or 2; intrinsic
gas (§8).

Execution: deterministic failures produce a failed receipt as in §9.3. In each
step the checks run in the order listed, and the order decides the receipt
status.

* **INITIATE**, sent by the owner:
  1. Snapshot the state manager.
  2. Load the bucket (`ErrInvalidBucketIndex`); require it native and guarded
     (`ErrBucketNotGuarded`).
  3. The caller (outer ECDSA sender) MUST be the owner
     (`ErrUnauthorizedOperator`).
  4. `unbindDelay ≠ 0` (`ErrGuardScope`).
  5. No request is pending (`ErrAlreadyUnbinding`).
  6. `blockHeight ≥ cancelCooldown` (`ErrCancelCooldown`).
  7. Write `unbindExpiresAt = blockHeight + unbindDelay`; no other field
     changes. Emit the event of §11 and settle.
* **FINALIZE**, sent by any account:
  1. Snapshot the state manager.
  2. Load the bucket (`ErrInvalidBucketIndex`); require it native and guarded
     (`ErrBucketNotGuarded`).
  3. A request is pending (`ErrNotUnbinding`).
  4. `blockHeight ≥ unbindExpiresAt` (`ErrUnbindNotElapsed`).
  5. `generation + 1` must not overflow (`ErrGuardMismatch`).
  6. Write a tombstone (§4): `generation + 1`, `nonce` unchanged,
     `boundHeight = blockHeight`, fields 6–8 zero. Emit the event of §11 and
     settle. The bucket is now unguarded and back under ECDSA control. No bucket
     field changes: staking maturity, `autoStake`, and the withdrawal wait apply
     as to any unguarded bucket.
* **CANCEL** is a guard-signed `GuardedBucketOp` with `op = 7` (§6). It
  requires a pending request (`ErrNotUnbinding`) and
  `blockHeight < unbindExpiresAt` (`ErrUnbindElapsed`, §9.2). It sets
  `unbindExpiresAt = 0` and `cancelCooldown = blockHeight +
  CANCEL_COOLDOWN_BLOCKS`, and advances `nonce` like every op.

`unbindExpiresAt` splits time for a pending request: below it only the guard
can act on the request (CANCEL), and from it on only FINALIZE can. From
`unbindExpiresAt` on, every `GuardedBucketOp` on the bucket fails with
`ErrUnbindElapsed` (§9.2), so the outcome of a matured request does not depend
on the order of transactions in a block.

While a request is pending and has not matured, the bucket is still guarded.
Every rule of §6 and §10 applies, and legacy actions still fail with
`ErrBucketGuarded`. UNSTAKE, CHANGE_CANDIDATE, and RESTAKE keep the request.
ROTATE and TRANSFER (with `newGuard` or `clearGuard`) clear it, and WITHDRAW
deletes it with the record. IIP-59 compounding is unaffected (§10).

**Changing the window.** BIND sets `unbindDelay`. After that, it can only be
kept or set to 0, by the incoming key of a ROTATE or of a TRANSFER with
`newGuard` (`NewGuard.unbindDelay`, §6). No action raises it. A ROTATE that
reinstalls the same key (§6) with `NewGuard.unbindDelay = 0` therefore turns the
window off for good without changing the key, and clears a pending request in
the same action. To have a window again, the bucket must be cleared and bound
again.

### 6. Action: `GuardedBucketOp`

```protobuf
message GuardedBucketOp {
  uint64 bucketIndex = 1;
  uint64 generation  = 2;
  uint64 nonce       = 3;
  uint64 deadline    = 4;   // last valid block height; MUST be > 0 (§9.1)
  uint32 op          = 5;   // tag below
  // op-specific (unused fields MUST be empty/zero):
  bytes  recipient            = 6;   // WITHDRAW: 20-byte address
  bytes  newOwner             = 7;   // TRANSFER: 20-byte address
  string candidateName        = 8;   // CHANGE_CANDIDATE
  bytes  expectedCandidateID  = 9;   // CHANGE_CANDIDATE: 20-byte candidate identifier
  uint32 duration             = 10;  // RESTAKE: days
  bool   autoStake            = 11;  // RESTAKE
  NewGuard newGuard           = 12;  // TRANSFER (or clearGuard), ROTATE
  bool   clearGuard           = 13;  // TRANSFER only
  bytes  sig                  = 14;  // current guard key over CALL (§7)
  bytes  sponsor              = 15;  // optional: empty, or the only 20-byte address that may submit
  uint64 anchorHeight         = 16;  // height of a recent block; MUST be > 0
  bytes  anchorHash           = 17;  // hash of block anchorHeight, 32 bytes
}
message NewGuard {
  uint32 algID       = 1;
  bytes  publicKey   = 2;
  bytes  acceptSig   = 3;   // by publicKey over ACCEPT or ACCEPT_R (§7)
  uint64 unbindDelay = 4;   // resulting recovery window: 0, or the stored unbindDelay (§5.1)
}
```

| `op` | Name | Effect (reuses existing handler semantics unless noted) |
|---|---|---|
| 1 | UNSTAKE | As `Unstake`, including the auto-stake, maturity, and endorsement preconditions |
| 2 | WITHDRAW | As `WithdrawStake`, but credits `recipient` rather than the caller. Deletes the bucket and the guard |
| 3 | TRANSFER | As `TransferStake` to `newOwner`. Exactly one of `newGuard` / `clearGuard` MUST be set. `newOwner` MUST differ from the current owner (use ROTATE instead). Sets `unbindDelay` to `newGuard.unbindDelay`, or to 0 with `clearGuard`, and clears a pending unbind request |
| 4 | CHANGE_CANDIDATE | As `ChangeCandidate`. `candidateName` MUST resolve, at execution time, to `expectedCandidateID` |
| 5 | RESTAKE | As `Restake` with `duration` and `autoStake`, including the existing duration validation (duration 0 is accepted, as for `Restake`) |
| 6 | ROTATE | Replace the key with `newGuard`. `generation += 1`. Rotating to the same key is permitted; it advances the counters and thereby invalidates every outstanding signed op. Sets `unbindDelay` to `newGuard.unbindDelay` and clears a pending unbind request |
| 7 | CANCEL_UNBIND | Cancel the pending unbind request (§5.1). No bucket effect |

`newGuard.unbindDelay` MUST be 0 or equal to the stored `unbindDelay` (§5.1).
Unknown `op` values MUST be rejected, including 8 and 9, which the event of §11
uses for `UnbindBucketGuard`. There is no generic inner-action wrapper.

**Roles.** The outer ECDSA sender is the **sponsor**. It pays gas and advances
its own account nonce, and has no other effect. The guard is the bucket
**authority**. The sponsor may be any account, including the owner. Handlers
MUST receive the guard authorization explicitly, as the grant of §10 scoped to
`(bucketIndex, generation, nonce, op)`. It MUST NOT be implemented as a general
flag that bypasses ownership checks, and every handler MUST act on
`GuardedBucketOp.bucketIndex` only.

**Sponsor binding.** If `sponsor` is non-empty, the outer ECDSA sender MUST equal
it (`ErrUnauthorizedOperator`). An empty `sponsor` makes the op a **bearer
authorization**: anyone who obtains it can submit it. Bearer mode lets an
adversary copy a broadcast op and execute it first, so that the original
sponsor's transaction fails and is charged gas (Security Considerations).
Wallets SHOULD bind the sponsor whenever it is known at signing time, and MAY
use bearer mode when it is not (for example, emergency recovery through an
unknown relayer).

**Anchor and deadline.** Every `GuardedBucketOp` names a recent block: its
height `anchorHeight` and its 32-byte hash `anchorHash`. A block hash cannot be
predicted before the block exists, so a matching anchor proves that the CALL
was signed after `anchorHeight`. A signed op can execute from `anchorHeight` to
its `deadline` height, unless another guarded op advances the nonce first. To
bound that exposure from signing time, `deadline` MUST NOT exceed
`anchorHeight + MAX_DEADLINE_WINDOW` (§8), and the block at `anchorHeight` MUST
have hash `anchorHash` at execution (§9.2). Wallets read the anchor together with
`generation` and `nonce`; an offline signer receives all three in the signing
request. Wallets SHOULD anchor to a recent block and SHOULD use a much shorter
window than the maximum by default (for example, one day). `BindBucketGuard`
carries no anchor: the owner submits it directly with its ECDSA key.

**Addresses.** Under `ParamsV1`, `recipient`, `newOwner`, and a non-empty
`sponsor` are 20-byte account addresses, and the zero address is rejected in
stateless validation. The transcript encodes them length-prefixed (§7), so a
later parameter version can admit post-quantum address types without a new
layout. In addition:

* `recipient` (WITHDRAW): the account is created if absent, and contract
  addresses are allowed. Withdrawn IOTX leaves the guard's protection; see
  Security Considerations for destination guidance.
* `newOwner` (TRANSFER): a contract cannot call the native staking protocol, so
  a contract-owned bucket can be managed only through its guard. A TRANSFER with
  `clearGuard` MUST therefore fail (`ErrGuardScope`) if `newOwner` has contract
  code at execution time or is a native protocol address. A TRANSFER with
  `newGuard` to such an address is permitted.

  Under `ParamsV1` the native protocol addresses are exactly the following
  seven. Each is the `hash160` (the last 20 bytes of Keccak-256) of the
  protocol ID string, as the node derives protocol addresses:

  | Protocol ID | Address |
  |---|---|
  | `account` | `io1enfa3p3aysdueq85vvprzzndjs4fp6z32hf7xs` |
  | `staking` | `io1qnpz47hx5q6r3w876axtrn6yz95d70cjl35r53` |
  | `rewarding` | `io154mvzs09vkgn0hw6gg3ayzw5w39jzp47f8py9v` |
  | `poll` | `io1ze4hg0pvrftuj0pw90p7z6wj3wae7mdrwws6d5` |
  | `rolldpos` | `io1qsfhpcq2wywds8dpjx8suj2ytx4d4egwxzqsg3` |
  | `smart_contract` | `io1x9z4hmwqjs54erfyasflusrcu60vzskvsp3sr2` |
  | `bucketPool` (the staking bucket pool) | `io1695255mrd2xflalqne9htvu3euvdy35raj4q3a` |

  A protocol added later joins this set only through a new parameter version.

**What the guard authorizes.** TRANSFER and WITHDRAW act on the bucket's
execution-time amount, including any deposits and IIP-59 compounding that
arrived after signing. On a guarded bucket the amount can only grow without a
guard signature, so the signed effect is "the whole bucket".

**Web3 entry.** All three actions MAY also be submitted as Ethereum-format
transactions to the native staking address, one ABI method per action and op.
The ABI form is only an envelope. It MUST decode to the same
`BindBucketGuard` / `GuardedBucketOp` / `UnbindBucketGuard` value, and validity, transcripts, and gas
are defined over that decoded value. The methods use standard Solidity ABI
encoding; the selector is the first 4 bytes of Keccak-256 of the signature:

```solidity
// 0xe2a85788
bindBucketGuard(uint64 bucketIndex, uint32 algID, bytes publicKey, bytes acceptSig)
// 0x1a5a08f3
guardedUnstake(uint64 bucketIndex, uint64 generation, uint64 nonce, uint64 deadline,
    uint64 anchorHeight, bytes32 anchorHash, address sponsor, bytes sig)
// 0xc09d7f79
guardedWithdraw(uint64 bucketIndex, uint64 generation, uint64 nonce, uint64 deadline,
    uint64 anchorHeight, bytes32 anchorHash, address recipient, address sponsor, bytes sig)
// 0x5803001c
guardedTransfer(uint64 bucketIndex, uint64 generation, uint64 nonce, uint64 deadline,
    uint64 anchorHeight, bytes32 anchorHash, address newOwner, bool clearGuard,
    uint32 newAlgID, bytes newPublicKey, bytes newAcceptSig, address sponsor, bytes sig)
// 0xf1617a20
guardedChangeCandidate(uint64 bucketIndex, uint64 generation, uint64 nonce, uint64 deadline,
    uint64 anchorHeight, bytes32 anchorHash, string candidateName,
    address expectedCandidateID, address sponsor, bytes sig)
// 0x47324d58
guardedRestake(uint64 bucketIndex, uint64 generation, uint64 nonce, uint64 deadline,
    uint64 anchorHeight, bytes32 anchorHash, uint32 duration, bool autoStake,
    address sponsor, bytes sig)
// 0x34e47380
guardedRotate(uint64 bucketIndex, uint64 generation, uint64 nonce, uint64 deadline,
    uint64 anchorHeight, bytes32 anchorHash, uint32 newAlgID, bytes newPublicKey,
    bytes newAcceptSig, address sponsor, bytes sig)
```

The recovery window (§5.1) adds the following methods:

```solidity
// 0x1e5fb042
bindBucketGuardWithRecovery(uint64 bucketIndex, uint32 algID, bytes publicKey, bytes acceptSig,
    uint64 unbindDelay)
// 0xfeb2edfd
guardedCancelUnbind(uint64 bucketIndex, uint64 generation, uint64 nonce, uint64 deadline,
    uint64 anchorHeight, bytes32 anchorHash, address sponsor, bytes sig)
// 0x94d3546c
guardedRotateWithRecovery(uint64 bucketIndex, uint64 generation, uint64 nonce, uint64 deadline,
    uint64 anchorHeight, bytes32 anchorHash, uint32 newAlgID, bytes newPublicKey,
    bytes newAcceptSig, uint64 newUnbindDelay, address sponsor, bytes sig)
// 0xfdd0baee
guardedTransferWithRecovery(uint64 bucketIndex, uint64 generation, uint64 nonce, uint64 deadline,
    uint64 anchorHeight, bytes32 anchorHash, address newOwner, uint32 newAlgID,
    bytes newPublicKey, bytes newAcceptSig, uint64 newUnbindDelay, address sponsor, bytes sig)
// 0x73bcc65a   UnbindBucketGuard, step = 1
unbindBucketGuard(uint64 bucketIndex)
// 0xd3facb62   UnbindBucketGuard, step = 2
finalizeUnbindBucketGuard(uint64 bucketIndex)
```

The op is given by the method. `anchorHash` is the 32-byte block hash. A
`sponsor` of the zero address decodes to an empty `sponsor`; a non-empty
`sponsor` cannot be the zero address, so the mapping is unambiguous.
`newGuard` is absent when `newAlgID`, `newPublicKey`, and `newAcceptSig` are
all empty, and present otherwise; a present but empty `newGuard`, which fails
the per-op field rules anyway, cannot be expressed in this form. The
`…WithRecovery` methods carry a non-zero `unbindDelay` / `newUnbindDelay`, and
a zero value there makes the action invalid. A zero value is expressed by the
method without it, so each decoded value has exactly one ABI form.

### 7. Signed transcripts

Domain separation uses the FIPS 205 context string. Each message type has its
own context, following the IIP-64 naming convention (`IoTeX-PQ-<Purpose>-v1`):

| Message | Signed by | `ctx` (ASCII) |
|---|---|---|
| CALL | current guard key | `IoTeX-PQ-Bucket-Call-v1` (23 bytes) |
| ACCEPT | incoming guard key, resulting `unbindDelay = 0` | `IoTeX-PQ-Bucket-Accept-v1` (25 bytes) |
| ACCEPT_R | incoming guard key, resulting `unbindDelay ≠ 0` (§5.1) | `IoTeX-PQ-Bucket-AcceptRecovery-v1` (33 bytes) |

FIPS 205 prepends `0x00 || uint8(len(ctx)) || ctx` to the signed message, so the
contexts are length-delimited and no context can be a prefix of another. The
transcripts below carry no further domain tag. Any change to a transcript layout
MUST change the `-vN` suffix of its context. (Layouts in Draft revisions of this
IIP were never deployed; `-v1` denotes the layout at activation.)

All integers are big-endian with the stated widths. Booleans are a single byte,
`0x00` or `0x01`. Addresses are their raw bytes. `bytes(x)` is
`uint32_be(len(x)) || x`. `candidateName` is signed as its exact UTF-8 byte
sequence, with no Unicode normalization; a `candidateName` that is not valid
UTF-8 makes the action invalid (§9.1). Messages are signed directly with pure
SLH-DSA, with no intermediate digest.

**Chain-instance domain.** Every transcript begins with a 32-byte domain that
identifies one chain instance, not just a chain ID:

```
qsbDomain = SHA-256("IoTeX-PQ-Bucket-Domain-v1" || uint32_be(chainID) || genesisHash(32))
```

`chainID` is the native chain ID `protocol.MustGetBlockchainCtx(ctx).ChainID`
(mainnet 1, testnet 2), **not** the EVM network ID (4689 / 4690), and
`genesisHash` is the network's genesis block hash, `block.GenesisHash()` in
iotex-core. It equals `genesis.Genesis.Hash()`: a Blake2b-256 over a fixed
subset of the genesis configuration (timestamp, gas limits, block interval,
delegate counts, initial balances, genesis delegates, poll and rewarding
parameters). Hardfork heights are not part of it, so it does not change at
upgrades. Wallets cannot recompute it from public data. They read it from a
node, as the parent hash of block 1 or as `eth_getBlockByNumber(0).hash`, or
use the published values:

| Network | `chainID` | `genesisHash` | `qsbDomain` |
|---|---|---|---|
| Mainnet | 1 | `b337983730981c2d50f114eed5da9dd20b83c8c5e130beefdb3001dc858cfe8b` | `49d87941a7e817ba842f0f3ec9252840a56d0d090ec50f1d6938fc8a82bed871` |
| Testnet | 2 | `5e31a9f95ca4de82bd6f5ed9b465c6474bba27f1c5d31747393a555ce1f41607` | `5f917f80a9bc0a0ed98df4b02f74ebe111f8289f4e467a92e48fb3a2ae9f997d` |

`qsbDomain` is a constant per network. Implementations MUST NOT derive the
replay domain from the numeric chain ID alone. A network started from a copy of
IoTeX state with a new genesis, or a private network reusing chain ID 1 or 2,
therefore has a different domain, provided its genesis differs in one of the
hashed fields.
A chain that forks away from IoTeX after `QSBHeight` shares both values and
MUST change its native chain ID, as with EIP-155 on Ethereum.

```
CALL   = qsbDomain(32) || uint64 bucketIndex || owner(20)
       || uint64 generation || uint64 nonce || uint64 deadline
       || uint64 anchorHeight || anchorHash(32) || uint32 op
       || bytes(recipient) || bytes(newOwner)
       || bytes(candidateName) || bytes(expectedCandidateID)
       || uint32 duration || uint8 autoStake
       || uint8 hasNewGuard || [uint32 algID || bytes(publicKey)]   // if hasNewGuard
       || uint8 clearGuard || bytes(sponsor)

ACCEPT = qsbDomain(32) || uint64 bucketIndex
       || uint64 newGeneration || resultingOwner(20)
       || uint32 algID || bytes(publicKey) || callHash(64)

ACCEPT_R = ACCEPT || uint64 unbindDelay
```

* CALL is signed by the current guard key. `owner` is the bucket owner at
  execution time. `anchorHash` is the raw 32-byte block hash, without a length
  prefix.
* ACCEPT is signed by the incoming key:
  * BIND: `newGeneration = generation+1`, `resultingOwner = owner`, and
    `callHash` = 64 zero bytes. A bind has no content beyond the fields ACCEPT
    already carries, and carries no anchor.
  * ROTATE: `newGeneration = generation+1`, `resultingOwner = owner`, and
    `callHash = SHA-512(CALL)`.
  * TRANSFER with `newGuard`: `newGeneration = generation+1`,
    `resultingOwner = newOwner`, and `callHash = SHA-512(CALL)`.
* The incoming key signs ACCEPT when the resulting `unbindDelay` is 0, and
  ACCEPT_R, with the same fields followed by that `unbindDelay`, otherwise. The
  verifier picks the message and context from the `unbindDelay` the action
  declares (`BindBucketGuard.unbindDelay` or `NewGuard.unbindDelay`). The two
  contexts differ, so a signature for one never verifies as the other, and an
  incoming key's consent to a bucket without a recovery window cannot be used to
  install it with one, or the reverse.
* CALL does not carry `NewGuard.unbindDelay`. The current guard authorizes the
  key change, and the incoming key chooses, through ACCEPT or ACCEPT_R, whether
  the window is kept or dropped. Neither choice can raise it (§5.1), and the
  incoming key receives the guard's full authority in either case.
* CANCEL_UNBIND (op 7) has no op fields. Its CALL is the common layout with
  `op = 7` and every op field empty.
* `SHA-512(CALL)` is taken over the CALL transcript bytes above (which contain
  no signature), so there is no circular dependency: the incoming key sees the
  complete operation before it accepts.
* A guarded operation that installs a new key therefore carries two signatures.
* ACCEPT is the incoming key's consent to **this exact operation**. An ACCEPT
  produced for one CALL cannot be combined with any other CALL. The operation
  itself is authorized by the current guard's CALL signature, which commits to
  the incoming key.

What each bound field rules out (non-normative):

| Field | Prevents |
|---|---|
| context (`-Call-` / `-Accept-`) | Using a CALL signature as an ACCEPT, or either as a signature from another IIP-64 domain |
| `qsbDomain` | Replay between mainnet, testnet, private networks, and networks started from copied state |
| `sponsor` | Front-running by another submitter when the sponsor is bound |
| `callHash` | Reusing one ACCEPT with a different CALL |
| `bucketIndex` | Replay on another bucket guarded by the same key |
| `owner` / `resultingOwner` | Execution after the owner changed in a way the signer did not approve |
| `generation` | Replay after a rotation, a transfer with a new guard, or a clear and rebind |
| `nonce` | Replay of an executed op under the same key |
| `deadline` | Execution of a stale op; at most `MAX_DEADLINE_WINDOW` after `anchorHeight` |
| `anchorHeight`, `anchorHash` | Execution of an op signed long ago: the op cannot predate the anchor block, and its lifetime counts from that block, not from execution |
| `op` and op fields | Using an authorization for one operation as another |
| `expectedCandidateID` | A candidate name that was re-registered by someone else after signing |
| `algID`, `publicKey` of `newGuard` | Swapping the incoming key after the current guard signed |
| ACCEPT_R context and `unbindDelay` | Installing a key with a recovery window it did not accept, or without one it did |

### 8. Parameters, encoding, size, and gas

Consensus parameters are grouped into a versioned set. This IIP defines
`ParamsV1`. A change to any value (gas recalibration, a new algorithm, a size
limit) is a new version activated at a new fork, so that historical blocks
always replay under the parameters they were produced with.

| Parameter | `ParamsV1` value | Notes |
|---|---|---|
| Accepted algorithms | `{0x12}` | §2 |
| `MAX_BIND_SIZE` | 17,000 bytes | `BindBucketGuard` |
| `MAX_OP_SIZE` | 17,000 bytes | `GuardedBucketOp` without `newGuard` |
| `MAX_OP_NEWGUARD_SIZE` | 34,000 bytes | `GuardedBucketOp` with `newGuard` |
| `G_BASE` | 10,000 | |
| `G_BYTE` | 100 per byte | Equal to the existing staking payload price |
| `G_VERIFY` | 150,000 per verification | From full-handler benchmarks on native linux/amd64 (below) |
| `MAX_DEADLINE_WINDOW` | 241,920 blocks | Counted from `anchorHeight`. About 7 days at the 2.5-second block interval in effect since the Wake upgrade |
| `UNBIND_DELAY_BLOCKS` | 3,110,400 blocks | The only non-zero `unbindDelay` (§5.1). About 90 days at 2.5-second blocks |
| `CANCEL_COOLDOWN_BLOCKS` | 241,920 blocks | Wait after a CANCEL_UNBIND before the next unbind request (§5.1). About 7 days |

* **Size (`QSBSizeV1`).** Validity and pricing are defined over the **decoded**
  `BindBucketGuard` / `GuardedBucketOp` value, not over received bytes (decoders
  upstream of staking, such as API, gossip, and block deserialization, see only
  decoded messages). `size` is computed from the semantic fields by the formula
  below, not by a protobuf serializer, so it does not depend on any protobuf
  runtime. It applies to `UnbindBucketGuard` as well. The tag length follows the
  protobuf wire format: every field of `BindBucketGuard`, `NewGuard`, and
  `UnbindBucketGuard`, and fields 1–15 of `GuardedBucketOp`, take a 1-byte
  tag, while `anchorHeight` (16) and `anchorHash` (17) take a 2-byte
  tag. Not every field number is ≤ 15, so a constant 1-byte tag is wrong for
  `GuardedBucketOp`.

  ```
  size(m)  = Σ over present fields f of m:  tlen(f) + payload(f)
  tlen(f)  = 1                             for field numbers 1–15
           = 2                             for field numbers 16–2047 (anchorHeight, anchorHash)
  payload(f) = vlen(v)                     for uint32 / uint64 fields, value v
             = 1                           for bool fields (only true is present)
             = vlen(n) + n                 for bytes / string fields of length n
             = vlen(size(g)) + size(g)     for newGuard, g = the nested message
  vlen(x)  = number of bytes in the minimal unsigned LEB128 varint of x (1 for x < 128)
  ```

  A scalar, `bytes`, or `string` field is present iff its value differs from the
  proto3 default (0, false, empty). `newGuard` is present iff it is set,
  including when every field inside it is empty; such a value then fails the
  per-op field rules. Unknown fields are not part of the decoded value and are
  ignored. `string` fields MUST be valid UTF-8 (otherwise the action is
  invalid). Lengths are checked against the limits before summing, so the sum
  cannot overflow. Ingress nodes SHOULD additionally reject non-canonical wire
  encodings, but this is relay policy, not consensus. Cross-language `size`
  vectors MUST cover each field, including the 2-byte tags of fields 16 and 17,
  and the empty-`newGuard` case. The anchor adds `37 + len(varint(anchorHeight))`
  bytes to every `GuardedBucketOp` (a 2-byte tag and the varint for
  `anchorHeight`; a 2-byte tag, a 1-byte length, and 32 bytes for
  `anchorHash`). That is 41 bytes, or 4,100 gas at `G_BYTE`, for
  `2^21 ≤ anchorHeight < 2^28`, which covers mainnet heights. A zero
  `unbindDelay` is not present (proto3 default) and adds nothing to `size`.
  `unbindDelay = UNBIND_DELAY_BLOCKS` adds 5
  bytes (a 1-byte tag and a 4-byte varint), 500 gas, to a bind or a `newGuard`.
* **Limits** are checked in stateless validation. `UnbindBucketGuard` is at most
  13 bytes and needs no size parameter.
* **Intrinsic gas:** `G_BASE + G_BYTE·size + k·G_VERIFY`, where `k` is the number
  of SLH-DSA verifications the action requires (0 for `UnbindBucketGuard`, 1,
  or 2 with `newGuard`). An `UnbindBucketGuard` costs about 10,500 gas. A bind
  or a single-key op of about 16.3 KB costs about 1.79 M gas; an op with
  `newGuard` of about 32.6 KB costs about 3.57 M gas. At the 1 Qev (10^12 Rau)
  minimum gas price, that is about 1.79 IOTX and 3.57 IOTX. Exact size and gas
  vectors are in `assets/iip-qsb/vectors/` (see Test Cases).
  The usual envelope rules (gas price, limit) apply unchanged.
* **Why `G_BYTE` equals the staking payload price.** A `GuardedBucketOp` whose
  signature fails is still includable and charged (§9.3), so its bytes are paid
  data on chain. Pricing them below other payloads would make this action the
  cheapest way to store arbitrary data. Bucket operations are rare, so the cost
  to honest users is small.
* **`G_VERIFY = 150,000`.** It is set from benchmarks of the full handler in
  the reference implementation: blocks filled to the 25 M gas limit with
  guarded actions go through the action pool and execution on the state
  database (decoding, state reads, verification, state writes, snapshot and
  revert, receipts), and the time per action is taken over an empty block.
  Median of five blocks per action:

  | Platform | 1 verification (UNSTAKE) | 2 verifications (ROTATE) |
  |---|---:|---:|
  | linux/amd64, AMD Ryzen 5 3600, SHA extensions | 0.70 ms | 1.21 ms |
  | linux/amd64, AMD Ryzen 5 3600, SHA extensions off | 1.29 ms | 2.53 ms |
  | linux/amd64, AMD EPYC 9V74 (4 vCPU), SHA extensions | 0.73 ms | 1.48 ms |
  | linux/arm64, Arm Neoverse-N2 (4 vCPU) | 0.65 ms | 1.11 ms |
  | darwin/arm64, Apple M1 Pro | 0.43 ms | 0.73 ms |

  An action whose signature fails, either a CALL signature over another
  message or an ACCEPT for another CALL, costs the same as a valid one. The
  slowest configuration measured, without SHA extensions as on Intel server
  processors before Ice Lake, costs about 77,000 gas per verification at the
  ≈16.7 ns/gas (~60 Mgas/s) execution budget assumed by current Ethereum
  repricing work. `G_VERIFY` keeps a 2× margin over it. linux/arm64 is
  faster than linux/amd64 on the machines measured. The earlier
  provisional value of 30,000 came from a single primitive measurement on
  Apple M3 Pro (0.233 ms). The benchmarks, platforms, and raw results are in
  `assets/iip-qsb/bench/`. Any change MUST be made by amending this IIP and its
  vectors. Validators MUST run native binaries; an emulated build (for
  example, Rosetta 2) measured about 8× slower.
* **No per-block verification cap.** The block gas limit is the per-block bound
  on verification work and QSB data. At the current 25 M block gas limit, a
  block holds 13 guarded actions of 16 KB: under 20 ms of execution on the
  slowest platform measured, and 0.25 MB of QSB data, far below the 2.5-second
  block interval and the default p2p `MaxMessageSize` (12 MB). Gas overpays
  verification: a single-verification action costs about 1.79 M gas for work
  worth about 77,000 gas there, so even a 10× higher block gas limit keeps
  execution under a tenth of the block interval. A separate block-validity rule would have to be enforced
  identically when packing a block, when executing a single action, and when
  validating a block, and a packing path that missed it would let honest
  proposers produce invalid blocks. This IIP therefore defines no such rule.
  `G_VERIFY` MUST be re-evaluated whenever the block gas limit is raised.
  Verification is the main cryptographic cost, not the only one; propagation,
  mempool memory, and state growth are bounded by the same size limits and by
  `G_BYTE`.

### 9. `GuardedBucketOp` validation, execution, and failure semantics

#### 9.1 Stateless validation (failure = invalid action, not includable)

Size (§8); valid UTF-8 in `candidateName`; known `op`; per-op field rules
(required fields present, all others at default); fixed lengths (20-byte
addresses, 48-byte keys, 16,224-byte signatures, 32-byte `anchorHash`,
`newGuard.algID = 0x12`); no zero address in `recipient`, `newOwner`, or
`sponsor`; `deadline > 0`; `anchorHeight > 0`; `anchorHeight ≤ deadline`;
`deadline − anchorHeight ≤ MAX_DEADLINE_WINDOW`; `newGuard.unbindDelay` is 0 or
`UNBIND_DELAY_BLOCKS`; existing staking sanity checks for the op (e.g. restake
duration bound, candidate-name format); intrinsic gas. CANCEL_UNBIND has no
required op fields.

#### 9.2 Execution

1. Snapshot the state manager before any guard or staking write.
2. Load the bucket (`ErrInvalidBucketIndex` if absent) and require it native and
   guarded (`ErrBucketNotGuarded`).
3. If `sponsor` is non-empty, require the outer sender to equal it
   (`ErrUnauthorizedOperator`).
4. Require, each with `ErrGuardMismatch`:
   * `generation` and `nonce` equal to the stored values, and counters that
     will not overflow;
   * `anchorHeight ≤ blockHeight ≤ deadline`;
   * `deadline ≤ anchorHeight + MAX_DEADLINE_WINDOW`;
   * the hash of block `anchorHeight` equals `anchorHash`.

   The heights are compared first, and the block hash is looked up only when
   they pass, so only the most recent `MAX_DEADLINE_WINDOW` blocks are ever
   looked up. A failed read of such a hash is a storage error (§9.3), not a
   mismatch. The block being executed has no hash yet, so
   `anchorHeight = blockHeight` fails the hash comparison. Validators MUST
   therefore keep the hashes of at least the most recent `MAX_DEADLINE_WINDOW`
   blocks. A node restored from a state-only snapshot without that history
   cannot execute a guarded op and stops at the first one.
5. If an unbind request is pending and `blockHeight ≥ unbindExpiresAt`, fail
   with `ErrUnbindElapsed`, whatever the op (§5.1). Then the op-specific state
   preconditions, with the existing handlers' receipt statuses, in this order:
   * UNSTAKE: the bucket's candidate exists (`ErrCandidateNotExist`); the
     bucket is not unstaked and `autoStake` is off (`ErrInvalidBucketType`);
     the staked duration has elapsed (`ErrUnstakeBeforeMaturity`); the bucket
     is not endorsed (`ErrInvalidBucketType`); a self-stake bucket may exit
     (`ErrUnstakeBeforeMaturity`).
   * WITHDRAW: the bucket is unstaked (`ErrWithdrawBeforeUnstake`); the
     withdrawal waiting period has elapsed (`ErrWithdrawBeforeMaturity`); the
     bucket pool covers the amount (`ErrWriteAccount`).
   * TRANSFER: the `newOwner` rules of §6, each with `ErrGuardScope`:
     `newOwner` differs from the current owner; then, with `clearGuard`,
     `newOwner` is not a native protocol address and has no contract code;
     with `newGuard`, `newGuard.unbindDelay` is 0 or the stored `unbindDelay`.
   * CHANGE_CANDIDATE: `candidateName` resolves to a candidate
     (`ErrCandidateNotExist`); its identifier equals `expectedCandidateID`
     (`ErrCandidateMismatch`); the bucket's current candidate exists
     (`ErrCandidateNotExist`); the bucket is not unstaked
     (`ErrInvalidBucketType`); the new candidate differs from the current one
     (`ErrCandidateAlreadyExist`).
   * RESTAKE: the bucket's candidate exists (`ErrCandidateNotExist`); the
     bucket is not unstaked (`ErrInvalidBucketType`); if the duration is
     reduced, `autoStake` is off (`ErrInvalidBucketType`) and the staked
     duration has elapsed (`ErrReduceDurationBeforeMaturity`).
   * ROTATE: `newGuard.unbindDelay` is 0 or the stored `unbindDelay`
     (`ErrGuardScope`).
   * CANCEL_UNBIND: an unbind request is pending (`ErrNotUnbinding`).

   Then the vote updates of the existing handler, with its statuses. The scope
   rules of §3 keep a guarded bucket from being endorsed or a self-stake
   bucket, so the endorsement and self-stake checks cannot fail here, and an
   implementation MAY omit them.
6. Verify CALL, then ACCEPT or ACCEPT_R if present (`ErrGuardSignature`).
7. Apply the transition (§9.4) through the guarded mutation layer of §10.
8. Emit success logs; settle.

```mermaid
sequenceDiagram
    actor Owner as Owner wallet (offline)
    actor Sponsor as Sponsor (any account)
    participant Node as Staking protocol

    Owner->>Node: Read the guard record (generation, nonce)<br/>and a recent block (anchorHeight, anchorHash)
    Note over Owner: Sign CALL with the guard key<br/>ctx IoTeX-PQ-Bucket-Call-v1
    Owner-->>Sponsor: Signed GuardedBucketOp (QR code or file)
    Sponsor->>Node: Submit in an ECDSA-signed envelope, pay gas
    Note over Node: Stateless checks (9.1)<br/>size, UTF-8, algID, fields, addresses,<br/>deadline > 0, anchorHeight > 0, deadline window
    Node->>Node: 1. Snapshot the state manager
    Node->>Node: 2. Bucket exists, is native and guarded
    Node->>Node: 3. Sponsor binding, if set
    Node->>Node: 4. generation, nonce, anchor heights and hash
    Node->>Node: 5. Op preconditions of the existing handler
    Node->>Node: 6. Verify CALL, and ACCEPT if a key is installed
    alt Any step fails
        Node-->>Sponsor: Revert to the snapshot, failed receipt, gas charged
    else All steps pass
        Node->>Node: 7. Apply the effect and the 9.4 guard transition
        Node-->>Sponsor: Success receipt and one BucketGuard event
    end
```

*Figure 4. Signing and submission are separate. The node evaluates the steps
in this order, and the order decides the receipt status.*

The step order fixes which receipt status is reported when several checks fail.
Implementations MUST verify every required guard signature (step 6) before any
persistent or in-memory staking or guard state is mutated. Speculative mutation
followed by rollback is not permitted under `ParamsV1`. Legacy handler logic
reused by step 7 MUST be split into a validation phase (run in step 5) and an
application phase (run in step 7) where it is not already. The step-1 snapshot
remains for failures after step 6, such as a settlement failure.

Splitting reused legacy handler logic into the two phases is fork-gated.
Pre-fork code paths MUST be preserved unchanged: before Zanzibar Gamma a failed
receipt kept partial writes, so the order of checks and writes is part of
history, and a replay from genesis depends on it. From `QSBHeight`, legacy
actions MAY use the split logic. The receipt status of every deterministic
outcome MUST NOT change. A storage error that the existing code reports as a
receipt (for example `ErrUnknown`) MAY instead become fatal, as §9.3 requires
for the new actions.

#### 9.3 Failure classification

* **Deterministic protocol failures**, meaning every condition named with a
  receipt status above or in the existing handlers, revert to the snapshot (no
  guard or staking change persists, **no success logs are emitted**), then
  produce a failed receipt that charges the sponsor's gas and advances the
  sponsor's account nonce exactly once. The guard nonce does not advance.
* **Non-deterministic or fatal errors**, such as storage backend errors,
  corruption, or a failed snapshot revert or settlement, MUST propagate as fatal
  block-processing errors exactly as non-`ReceiptError` errors do today; they
  never yield an includable failed receipt.
* **Classification precedence.** Backend/corruption classification takes
  precedence over legacy receipt wrappers: existing helpers that wrap any read or
  write error as a `ReceiptError` (e.g. `fetchBucket`, `fetchCaller`, the
  bucket-pool credit in withdraw) MUST, when called on behalf of these actions,
  distinguish `ErrStateNotExist`-type deterministic outcomes (which keep their
  statuses) from all other storage errors (which are fatal). Any change to legacy
  actions' classification is out of scope and MUST remain fork-gated if made.

#### 9.4 Guard state transitions (on success)

```mermaid
stateDiagram-v2
    direction LR
    state "Unguarded (no record)" as Unguarded
    state "Guarded (key K, generation g, nonce n)" as Guarded
    state "Guarded, unbind pending (unbindDelay > 0 only)" as Pending
    state "Tombstone (no key, counters kept)" as Tombstone
    state "Deleted (bucket and record)" as Deleted

    [*] --> Unguarded
    Unguarded --> Guarded: BIND, generation + 1
    Guarded --> Guarded: UNSTAKE, CHANGE_CANDIDATE, RESTAKE, nonce + 1
    Guarded --> Guarded: ROTATE or TRANSFER with newGuard, new key, generation + 1, nonce + 1
    Guarded --> Tombstone: TRANSFER with clearGuard, generation + 1, nonce + 1
    Guarded --> Pending: INITIATE by the ECDSA owner
    Pending --> Pending: UNSTAKE, CHANGE_CANDIDATE, RESTAKE, nonce + 1
    Pending --> Guarded: CANCEL_UNBIND, nonce + 1, cooldown starts
    Pending --> Guarded: ROTATE or TRANSFER with newGuard, generation + 1, nonce + 1
    Pending --> Tombstone: TRANSFER with clearGuard, generation + 1, nonce + 1
    Pending --> Tombstone: FINALIZE from unbindExpiresAt, generation + 1
    Tombstone --> Guarded: BIND, generation + 1
    Guarded --> Deleted: WITHDRAW to the signed recipient
    Pending --> Deleted: WITHDRAW to the signed recipient
    Tombstone --> Deleted: legacy WithdrawStake or MigrateStake
    Unguarded --> Deleted: legacy WithdrawStake or MigrateStake
    Deleted --> [*]
```

*Figure 5. Counters never decrease while the bucket exists, so a signature
from an earlier key or an earlier binding can never execute again. Only a guard
signature leads out of the Guarded state, or, on a bucket with a recovery
window, a FINALIZE after the request has waited `unbindDelay` blocks. The
guard ops of the Pending state are possible only before `unbindExpiresAt`.*

The table is the complete write set. "—" means unchanged. "Window fields" are
`unbindDelay`, `unbindExpiresAt`, and `cancelCooldown` (§4).

| Action | Bucket effect | Key, `generation`, `nonce`, `boundHeight` | Window fields |
|---|---|---|---|
| BIND (no record or a tombstone) | none | key := new; `generation+1`; `nonce` —; `boundHeight` := height | `unbindDelay` := declared value; others 0 |
| UNSTAKE / CHANGE_CANDIDATE / RESTAKE | existing handler effect | `nonce+1` | — (a pending request is kept) |
| WITHDRAW | bucket deleted, amount credited to `recipient` | record **deleted** (log reports consumed `nonce` and resulting `nonce+1`) | deleted with the record |
| TRANSFER + `newGuard` | owner := `newOwner` | key := new; `generation+1`; `nonce+1`; `boundHeight` := height | `unbindDelay` := `newGuard.unbindDelay`; `unbindExpiresAt` := 0; `cancelCooldown` — (0 if `unbindDelay` becomes 0) |
| TRANSFER + `clearGuard` | owner := `newOwner` | tombstone (`algID 0`, empty key); `generation+1`; `nonce+1`; `boundHeight` := height | all 0 |
| ROTATE | none | key := new; `generation+1`; `nonce+1`; `boundHeight` := height | as TRANSFER + `newGuard` |
| CANCEL_UNBIND | none | `nonce+1` | `unbindExpiresAt` := 0; `cancelCooldown` := height + `CANCEL_COOLDOWN_BLOCKS` |
| `UnbindBucketGuard` INITIATE | none | — | `unbindExpiresAt` := height + `unbindDelay` |
| `UnbindBucketGuard` FINALIZE | none | tombstone (`algID 0`, empty key); `generation+1`; `nonce` —; `boundHeight` := height | all 0 |
| Legacy `WithdrawStake` / `MigrateStake` on an unguarded bucket | existing effect, bucket deleted | a tombstone, if any, is **deleted** (§4) | deleted with the record |
| `DepositToStake`, IIP-59 compounding | amount increases | — | — |

`nonce` counts guard-authorized operations: it advances on every successful
`GuardedBucketOp` and on nothing else. `generation` counts key epochs: it
advances whenever a key is installed, replaced, or removed. FINALIZE removes
the key without a guard signature, so it advances `generation` but not `nonce`;
the new `generation` still invalidates every op signed before it.

#### 9.5 Receipt statuses

New `ReceiptStatus` values, as assigned in `iotex-proto` v0.6.14:
`ErrBucketGuarded = 216`, `ErrBucketNotGuarded = 217`, `ErrGuardMismatch = 218`,
`ErrGuardSignature = 219`, `ErrGuardScope = 220`, `ErrCandidateMismatch = 221`.
A counter overflow (§4) is reported as `ErrGuardMismatch`; there is no separate
status.
Existing `ErrInvalidBucketIndex (202)` and `ErrUnauthorizedOperator (203)` are
reused as stated. The `ActionCore` oneof fields are `bindBucketGuard = 59` and
`guardedBucketOp = 60` (`iotex-proto` v0.6.14).

The recovery window (§5.1) adds `ErrAlreadyUnbinding = 222`,
`ErrNotUnbinding = 223`, `ErrUnbindNotElapsed = 224`, `ErrUnbindElapsed = 225`,
and `ErrCancelCooldown = 226`, and the `ActionCore` oneof field
`unbindBucketGuard = 61`. These numbers are proposed and become final when
they are released in `iotex-proto`. Native actions do not revert: each of
these is the status of a failed receipt (§9.3).

#### 9.6 Mempool policy (non-consensus)

Nodes SHOULD run §9.2 steps 2–6 against their current state when admitting a
`GuardedBucketOp` or `BindBucketGuard`, and SHOULD neither keep nor relay one
that fails. This keeps invalid-signature actions, which are 16–34 KB each, out
of gossip and out of honest proposers' blocks. It is relay policy only: every
step is re-evaluated against execution-time state, and a block containing a
failing action remains valid.

The same applies to `UnbindBucketGuard` (the checks of §5.1). Nodes MAY give
a CANCEL_UNBIND for a pending request priority over other guarded actions
when the mempool is full. `eth_estimateGas` SHOULD run the same read-only
checks and return an error for an action that would fail, rather than its
intrinsic gas. Web3 clients MUST check `receipt.status == 1`: a failed guarded
action is included with a non-zero IoTeX receipt status.

### 10. Effects on existing actions

On a guarded bucket:

| Existing action | Result |
|---|---|
| `Unstake`, `WithdrawStake`, `TransferStake` (including consignment), `ChangeCandidate`, `Restake` | Failed receipt `ErrBucketGuarded` |
| `MigrateStake` | Failed receipt `ErrBucketGuarded` (leaving to ERC-721 control is not permitted) |
| `CandidateActivate` targeting it / `CandidateEndorsement` on it | Failed receipt `ErrBucketGuarded` |
| `DepositToStake` | Unchanged (permitted to anyone under the existing conditions; guard state untouched) |
| IIP-59 `AddDepositForCompound` | Unchanged (permitted; guard state untouched) |

**Voter rewards are account-level and unchanged.** Under IIP-59, a voter's
reward routing is set per account, not per bucket: the voter chooses a
compounding bucket in the AutoDeposit contract and may set a reward destination
with `SetVoterRewardDestination`. Both remain ECDSA-controlled under this IIP.
A guarded bucket with `autoStake` enabled is an eligible compounding target, and
rewards compounded into it become part of the guarded principal. See Security
Considerations for the residual exposure.

A pending unbind request (§5.1) does not change IIP-59 eligibility, and
compounding into such a bucket continues. Compounding never reads or writes the
guard record, so it cannot fail because of a request. Excluding the bucket
would not protect the rewards either: whoever holds the owner's ECDSA key
already controls where future rewards go (Security Considerations).

Receipt status numbers are listed in §9.5.

**Enforcement point.** Guard enforcement MUST sit in one shared mutation layer
that every native staking path goes through, not only in individual handlers.
The layer covers three stores: native buckets, the candidate record's
`SelfStakeBucketIdx`, and endorsement records. Every write that changes a
bucket's owner, candidate, amount (decrease), unstake state, duration,
`autoStake`, or existence, a self-stake reference to a bucket, or a bucket's
endorsement record carries an explicit authorization:

* **Legacy owner authorization.** On a guarded bucket it may only add stake
  (`DepositToStake` and IIP-59 compounding). Any other write under it is
  rejected with `ErrBucketGuarded`.
* **Guard grant.** A grant is produced only by successful verification
  (§9.2 step 6). It is scoped to `(bucketIndex, generation, nonce, op)` and
  covers only the fields that op changes: UNSTAKE the unstake time; WITHDRAW the
  deletion; TRANSFER the owner; CHANGE_CANDIDATE the candidate; RESTAKE the
  duration, the stake start time, and `autoStake`; ROTATE and CANCEL_UNBIND
  none. `UnbindBucketGuard` writes only the guard record and changes no bucket
  field, so it needs no grant.
* **Protocol migration**, fork-gated.

Handler-level checks remain and decide the receipt status: a legacy action on a
guarded bucket reports `ErrBucketGuarded` before its later preconditions. For
example, a legacy `Restake` on a guarded bucket that is also unstaked fails with
`ErrBucketGuarded`, not with the status of its unstake check. The guard check
runs right after the checks below, which keep their existing statuses:

| Existing action | Checks before `ErrBucketGuarded` |
|---|---|
| `Unstake`, `WithdrawStake`, `Restake` | the caller's account; the bucket exists; the caller owns it |
| `ChangeCandidate` | the caller's account; `candidateName` resolves; the bucket exists; the caller owns it; it is not a self-stake bucket |
| `TransferStake` | the caller's account; the bucket exists; the caller owns it and it is not a self-stake bucket, or the caller presents a valid consignment |
| `MigrateStake` | the bucket exists; the caller's account; the bucket's candidate exists; the caller owns the bucket |
| `CandidateEndorsement` | the bucket exists |
| `CandidateActivate` | the bucket exists |

`DepositToStake` is not rejected: it only adds stake. The layer is a
second line of defense, and handler-level checks alone do not satisfy this
requirement. The layer is active only from `QSBHeight`; blocks below it replay
through the existing code paths.

*Rationale:* some writes already bypass the handlers, for example slashing a
self-stake bucket, and vote revision that deletes endorsements and resets
self-stake references. They are safe today because of the scope rules of §3 and
because they apply at historical heights, not because of the guard. A layer
that refuses unauthorized writes keeps a later change from adding an unguarded
path. Naming all three stores prevents an implementation from guarding buckets
alone.

Every future IIP that adds or changes a native-bucket mutation MUST classify it
as guard-neutral, guard-authorized, or forbidden on guarded buckets.

### 11. Events and API

Each successful `BindBucketGuard`, `GuardedBucketOp`, or `UnbindBucketGuard`
emits **exactly one** event log. The emitter is the staking protocol address, and the log is produced
by a single `AddEvent(topics, data)` call.

The log is a standard Solidity ABI event, decodable by Ethereum tooling:

```solidity
event BucketGuard(uint64 indexed bucketIndex, uint64 indexed op, bytes32 indexed guardKeyID,
                  uint64 generation, uint64 nonce, address sponsor, address counterparty);
```

* `topic[0]` =
  `0x4f1fdf0147920455e35f6845574ab0c83ec3a3a8dd8f8c5fcce1be972acc5a49`, which is
  Keccak-256 of
  `BucketGuard(uint64,uint64,bytes32,uint64,uint64,address,address)`.
* `topic[1]` = `bucketIndex`, and `topic[2]` = `op`, each ABI-encoded (left-padded
  to 32 bytes). `op = 0` denotes BIND, 1–7 the ops in §6, 8 an
  `UnbindBucketGuard` INITIATE, and 9 a FINALIZE.
* `topic[3]` = `guardKeyID` of the bucket's guard key after the operation, where

  ```
  guardKeyID = SHA-256(uint32_be(algID) || publicKey)
  ```

  over the raw 48-byte key. It is 32 zero bytes when the bucket has no key after
  the operation (TRANSFER with `clearGuard`, WITHDRAW, and FINALIZE). Ops that do not
  change the key carry the current key's `guardKeyID`, so every event of a
  bucket can be found by its key.
* `data` = `abi.encode(generation, nonce, sponsor, counterparty)`, which is
  128 bytes:
  * The counters are the resulting values. For WITHDRAW the record is deleted and
    `nonce` is the consumed value plus 1.
  * `sponsor` is the outer sender of the action: the bucket owner for BIND and
    INITIATE, the submitting account for an op, whether or not the op binds a
    `sponsor`, and any account for FINALIZE.
  * `counterparty` is `newOwner` for TRANSFER, `recipient` for WITHDRAW, and the
    zero address otherwise.

An INITIATE event at height `h` means that the request can be finalized from
`h + unbindDelay`. Wallets and monitoring services watch for it (§12.5).

The legacy per-handler logs (`unstake`, `withdrawStake`, …) are **not** emitted
for guarded ops. Transaction logs are emitted as today: gas-fee logs always
(including on failure), and for WITHDRAW one `WITHDRAW_BUCKET` transaction log
from the bucket pool to `recipient`. On failure, only the gas-settlement
transaction logs and the failed status appear.

The guard of a bucket is queryable at any height through
`ReadStakingData` (method `BUCKET_GUARD = 27`, request `bucketGuard = 11`),
which returns an `iotextypes.BucketGuard` (`algID`, `publicKey`, `generation`,
`nonce`, `boundHeight`), and through `eth_call` on the native staking address
of

```solidity
// 0xaf7df262
bucketGuard(uint64 index) view returns (bool guarded, uint32 algID, bytes publicKey,
    uint64 generation, uint64 nonce, uint64 boundHeight)
```

where `guarded` is true exactly when `publicKey` is non-empty. A tombstone
returns its counters with an empty key. A bucket without a guard record,
because it was never guarded or has been deleted, returns an all-zero record.

The recovery fields of §4 are returned by `ReadStakingData` as fields 6–8 of
`iotextypes.BucketGuard` (`unbindDelay`, `unbindExpiresAt`, `cancelCooldown`;
zero, and therefore absent, on a bucket without a window), and through
`eth_call` of

```solidity
// 0xecc21bbb
bucketGuardRecovery(uint64 index) view returns (uint64 unbindDelay, uint64 unbindExpiresAt,
    uint64 cancelCooldown)
```

The `bucketGuard` method and its return layout are unchanged.

Wallet recovery (§12.4) finds buckets by `guardKeyID` through off-chain
indexers of the `BucketGuard` event's `topic[3]`. Nodes MAY also serve such an
index, outside consensus, from `guardKeyID` to the indices of the live buckets
whose current guard has that key (`ReadStakingData` method
`BUCKETS_BY_GUARD_KEY`). An index can omit results but cannot forge them:
clients MUST check every result against the guard record at the queried
height.

### 12. Wallet profile `QSB-KDF-v1`

This section is a **wallet interoperability requirement**, not a consensus rule:
consensus verifies possession (ACCEPT), and cannot verify derivation.

#### 12.1 Derivation

```
prk = HKDF-Extract(salt = "IoTeX-PQ-Bucket-KDF-v1", IKM = bip39_seed)     // HMAC-SHA-512
okm = HKDF-Expand(prk, info = "slh-dsa-sha2-192s" || uint32_be(vaultIndex)
                             || uint32_be(keyIndex), L = 72)
(SK.seed, SK.prf, PK.seed) = okm[0:24], okm[24:48], okm[48:72]
(sk, pk) = slh_keygen_internal(SK.seed, SK.prf, PK.seed)                  // FIPS 205 Alg. 18
```

* `bip39_seed` is the 64-byte BIP-39 seed (PBKDF2 output), not any BIP-32 node.
  The mnemonic and the optional passphrase are NFKD-normalized as BIP-39
  specifies; the passphrase is part of the seed, and KDF vectors MUST cover the
  cases with and without one.
* `vaultIndex` is independent of BIP-44 account numbering, so recovery does not
  depend on which ECDSA account owns a bucket. It is 0 by default; a wallet MAY
  use further vault indices to keep separate groups of buckets apart.
* `keyIndex` is allocated per `(seed, vaultIndex)`, starting at 0, and
  incremented each time a new guard key is derived (bind, rotate, or receiving a
  transfer; for a TRANSFER with `newGuard`, the **new owner's** wallet derives
  the key and signs ACCEPT). A wallet MAY reuse one key across several buckets,
  as transcripts are bucket-scoped. There is no upper bound on `keyIndex`. A
  wallet MAY ask for confirmation before deriving a new key beyond its default
  recovery scan window (§12.4), which a later recovery with that window would
  not search.
* Because SLH-DSA is stateless, reusing a key index (across buckets or after a
  lost high-water mark) is **safe**; index allocation is a convenience, not a
  security requirement.

#### 12.2 Key-material requirements

* The input key material MUST NOT be a secp256k1 private key, a BIP-32 extended
  key, or any value computable from them. A party that recovers the owner's
  ECDSA key after a break must learn nothing about the guard key. A seedless
  account (imported private key, keystore) MUST NOT derive a guard key from its
  private key; it MUST use a dedicated vault mnemonic or a randomly generated
  guard key with an explicit backup.
* The mnemonic SHOULD have 24 words (256 bits of entropy) from a
  cryptographically secure generator. The guard key is no stronger than its
  seed, and a 12-word mnemonic (128 bits) caps it below the category-3 target of
  §2.
* After creating a guard seed, wallets SHOULD have the user verify the backup
  by re-deriving the key from it and comparing the public key before the first
  bind.
* Wallets SHOULD offer a **dedicated vault mnemonic**, separate from the
  mnemonic of everyday accounts. This keeps the guard a true second factor
  against malware and phishing that steal an everyday seed, and lets
  hardware-wallet users keep their device seed off general-purpose computers.

#### 12.3 Signing

* Wallets SHOULD sign with the FIPS 205 **hedged** variant (fresh randomness),
  not the deterministic variant. Deterministic signing is used only to produce
  test vectors.
* Wallets MUST verify every signature they produce before releasing it. This
  defends against transient fault attacks on hash-based signatures, in which
  one faulty signature can leak material that enables forgery. It does not
  defend against a compromised signing device, which can alter both signing and
  verification.
* Wallets SHOULD rebuild the transcript from the fields shown to the user,
  rather than signing bytes supplied by another component, and SHOULD check that
  the derived public key equals the on-chain guard before signing. Where
  feasible, the signature SHOULD also be checked by an independent verifier (for
  example, the submitting device).
* Signing and submission are separate. Wallets SHOULD support signing on an
  offline device and transferring the signed operation (for example by QR code
  or file) to any online account for submission.

#### 12.4 Recovery

Recovery requires no extra backup, because guard public keys are on chain. A
restoring wallet, for each vault index it uses (default 0):

1. derives `pk` for `keyIndex` in a scan window, by default `0 … 1023`
   (exhaustive, no gap limit; ≈ 26 s on an Apple M3 Pro, ≈ 30 s on an Apple M2
   Pro, several minutes on emulated or slow devices; resumable). The window is a
   default, not a limit: users MAY extend it or supply their own range;
2. computes `guardKeyID` for each key and looks up the `BucketGuard` events
   whose `topic[3]` equals it, through an indexer of that topic or a node's
   `BUCKETS_BY_GUARD_KEY` where served (§11). This finds every bucket whose
   guard has used the key, including buckets transferred to an owner address
   the wallet has not yet restored, and buckets that share one key;
3. checks each result against the current guard record on chain, because an
   event may name a key that has since been replaced;
4. continues allocating from the highest matched index + 1 (or any index; reuse
   is safe).

Without an indexer, a wallet can instead read the guard record of every bucket
owned by its restored addresses. Scanning the logs itself is not practical,
because nodes limit the block range of a log query. Wallets MAY keep
non-consensus metadata (vault and key indices per bucket) to speed this up.

#### 12.5 Wallet handling of the recovery window

* Wallets MUST bind with `unbindDelay = 0` unless the user explicitly asks for
  a recovery window (§5.1).
* Before binding with a window, wallets MUST tell the user that protection then
  requires the guard to stay online: after an ECDSA break, an attacker can make
  an unbind request, and the bucket is lost unless the guard cancels it, or
  turns the window off, before it matures. Without a window, binding before
  compromise is enough.
* Wallets SHOULD watch the INITIATE events (§11) of the buckets they manage and
  alert the user at once, with the height at which the request matures.
* Wallets SHOULD offer to turn the window off with a ROTATE to the same key
  (§5.1), and SHOULD recommend it once an ECDSA break looks close.
* Wallets and explorers SHOULD show whether a bucket has a window, whether a
  request is pending, and its `unbindExpiresAt`.

## Rationale

### Why buckets first

* **Ecosystem independence.** An EOA migration needs a signature format that
  exchanges, wallets, hardware vendors, and the EVM tooling accept, and that
  decision is being made elsewhere. A bucket guard needs only an IoTeX wallet to
  sign and any account to submit. It is the part of IIP-64 that IoTeX can
  deliver without waiting for others.
* **A vault does not need an exit.** Guarded IOTX keeps earning staking rewards
  while it waits. Holders can leave the vault once post-quantum accounts exist.
  Until then, the guard protects principal and votes, which is the asset worth
  protecting.

### Why hash-based: a hedge against quantum computers and AI-accelerated mathematics

A vault should rest on the assumption that is least likely to fail. There are
two separate ways a signature scheme can fail, and they point to the same
choice.

1. **Quantum computers.** Shor's algorithm breaks elliptic-curve signatures,
   including the ECDSA keys that control buckets today. ML-DSA (lattice-based,
   FIPS 204) and SLH-DSA (hash-based, FIPS 205) both resist every known quantum
   algorithm. On this threat alone, either would do.
2. **Mathematics, now accelerated by AI.** ECDSA, ML-DSA, and FN-DSA (Falcon)
   are secure because a specific *algebraic* problem is believed to be hard:
   discrete logarithms on an elliptic curve, or short vectors in a structured
   lattice (Module-LWE/SIS, NTRU). Algebraic structure is exactly what
   cryptanalysis exploits, and a better algorithm needs no new hardware. This has
   happened to schemes deep in the NIST process itself: in 2022 the
   isogeny-based SIKE (a round-4 candidate) was broken by a classical attack that recovers a key in
   about an hour on a single core ([Castryck–Decru, ePrint
   2022/975](https://eprint.iacr.org/2022/975)), and the multivariate Rainbow
   signature (a round-3 finalist) fell to a key-recovery attack that takes about a weekend on a
   laptop ([Beullens, ePrint 2022/214](https://eprint.iacr.org/2022/214)).
   Older precedents include the number field sieve, which forced RSA keys to
   grow several-fold. AI-assisted mathematical research raises the rate at which
   such results can appear. Vitalik Buterin made this argument for Ethereum in
   October 2026, writing that "there is a good chance that the concrete security
   of lattices will take serious hits" and concluding "hash-based >
   lattice-based, in those situations where hash-based is possible at all"
   ([post, 2026-10-07](https://x.com/VitalikButerin/status/2107976296320106851)).
   Ethereum's own post-quantum roadmap has moved toward hash-based signatures
   for the same reason.

SLH-DSA is the scheme that hedges both threats. Its security rests primarily on
well-studied properties of the hash function (preimage and second-preimage
resistance, and pseudorandomness), and it avoids the discrete-log and
structured-lattice assumptions used by the other families. It is not free of
design complexity (FORS, WOTS+, the hypertree, and address-based domain
separation must all be implemented correctly), but none of it depends on a hard
algebraic problem. The best known attacks are generic: Grover's algorithm gives at most a quadratic
speedup, which the NIST security categories already account for. A practical
break of SHA-2 at this level would also break most of the internet's existing
security infrastructure, so it is the most conservative assumption available.

| Scheme | Security rests on | Shor (quantum) | Algebraic or AI-assisted breakthrough | Signature |
|---|---|---|---|---|
| ECDSA secp256k1 (today) | Elliptic-curve discrete log | **Broken** | Exposed | 64–65 B |
| ML-DSA-65 (FIPS 204), cat. 3 | Module-LWE / SIS lattices | Resists | Exposed | 3,309 B |
| FN-DSA / Falcon (FIPS 206) | NTRU lattices | Resists | Exposed | 666 B (cat. 1), 1,280 B (cat. 5) |
| **SLH-DSA-SHA2-192s (FIPS 205), cat. 3** | **Hash function properties** | **Resists** | **No algebraic assumption** | **16,224 B** |

The price is size: an SLH-DSA-192s signature is about five times an ML-DSA-65
signature. Bucket operations happen a few times a year, so this IIP pays that
cost to get the narrowest assumption (Motivation 3). This is a hedge, not a
claim that lattices will fall. Lattice schemes remain the practical choice for
high-frequency signing, and IIP-64 keeps identifiers for them for EOAs and
other uses. The same argument also applies to ECDSA: a classical break may
arrive with no quantum hardware warning, which is why holders should bind early
(Motivation 2).

### Why these parameters

The guiding rule is the one in Motivation (3): bucket operations are rare, so
the design takes the most conservative option whose on-chain cost stays
reasonable. Signing speed is not a constraint at all, because signing happens
offline. Verification speed is a constraint only relative to the block interval,
and every candidate below is four orders of magnitude under it. What decides the
choice is the security category and the on-chain size.

| Parameter set (SHA2) | NIST cat. | Signature | Sign (M3 Pro) | Verify (M3 Pro) | Assessment |
|---|---|---|---|---|---|
| SLH-DSA-128s | 1 | 7,856 B | 0.14 s | 0.13 ms | Smaller, but less margin than a long-term vault calls for |
| **SLH-DSA-192s** | **3** | **16,224 B** | **0.36 s** | **0.23 ms** | **Chosen** |
| SLH-DSA-256s | 5 | 29,792 B | 0.26 s | 0.34 ms | 1.84× the size for little practical gain |
| SLH-DSA-192f | 3 | 35,664 B | 0.01 s | 0.63 ms | Designed for frequent signing; larger and slower to verify |
| SLH-DSA-SHAKE-192s | 3 | 16,224 B | 1.14 s | 1.01 ms | Same security, 4× slower verification |

* **Hash-based only.** v1 admits no lattice or other structured scheme, for the
  reasons in the previous subsection.
* **Stateless SLH-DSA, not WOTS/XMSS.** Stateful keys fail when users sign from
  several devices or restore from a seed.
* **SHA2 over SHAKE.** 4–5× faster verification. The SPHINCS+ round-3 weakness
  of the SHA2 variants at categories 3 and 5 (Perlner, Kelsey, and Cooper, 2022)
  is fixed in FIPS 205 by the SHA-512 instantiation required in §2.
* **Pure interface, no pre-hash.** Signing the full transcript avoids a 256-bit
  intermediate digest, which would cap collision resistance below the category-3
  target.
* **`callHash` is SHA-512.** The ACCEPT of a key installation commits to its
  CALL through `callHash`. NIST defines category 2 as collision search on
  SHA-256, so a 256-bit `callHash` would sit below the category-3 claim, for
  the same reason as a pre-hash. SHA-512 meets the category-3 collision target
  and is the hash that SLH-DSA-SHA2-192s already uses internally. Transcripts
  are not stored on chain, so action size and gas are unchanged.
* **Limited-signature parameter sets.** NIST SP 800-230 defines SLH-DSA sets
  with smaller signatures and a hard cap of 2^24 signatures per key; IIP-64
  reserves `0x16`–`0x1B` for them. A guard key signs a few times a year, so
  these sets fit the use case, and a future parameter version MAY admit one
  after SP 800-230 is final. v1 does not.

### Other design choices

* **Guard record, not a new owner.** The owner, bucket index, voting, and rewards
  keep working unchanged. The guard is an additional lock.
* **No ECDSA escape hatch by default, and no emergency mode.** Any ECDSA path
  to remove a guard is a path an attacker could use. `clearGuard` is
  guard-authorized, not an ECDSA path; it deliberately returns the bucket to
  ECDSA control and is covered in Security Considerations. Losing the guard key
  is mitigated by deriving it from a seed (§12). The recovery window (§5.1) is
  the one ECDSA path, and exists only on buckets whose owner chose it.
* **The recovery window is opt-in and can only be lowered.** It turns the
  guard's protection against an ECDSA break into protection that holds only
  while the guard responds (Security Considerations). It is useful while ECDSA
  is safe and the main risk is losing the guard key, and harmful once an ECDSA
  break is close. The guard can therefore turn it off with one action, and
  nothing turns it back on short of clearing and rebinding the guard. A
  one-way switch gives a simple guarantee: once a bucket shows
  `unbindDelay = 0`, no later signature, whether tricked out of a signing
  device or produced by a confused wallet, can reopen the ECDSA path for that
  binding. A dedicated "turn off" op would save one verification (about
  1.8 IOTX) over a ROTATE to the same key, but would add an op for an action
  taken at most once per binding.
* **The window is accepted in ACCEPT_R, under its own context.** The incoming
  key consents to the window it is installed with. Otherwise an attacker who
  already holds the owner's ECDSA key could take an honest BIND from the
  mempool and send it with a window; the bucket would show the owner's own key
  while being open to the attacker. A separate context, rather than a new field
  in ACCEPT, keeps ACCEPT unchanged for buckets without a window and keeps the
  two messages apart without relying on their lengths.
* **No request ID.** A CANCEL_UNBIND is bound to its request by `generation` and
  `nonce`. Every transition that ends a pending request (CANCEL_UNBIND, ROTATE,
  TRANSFER, WITHDRAW, FINALIZE) advances `nonce` or `generation` or deletes the
  record, so at most one request is ever pending under a given pair of counter
  values. An executed cancel cannot be replayed, and a signed cancel cannot
  reach a request made after the counters changed. A CANCEL_UNBIND signed before
  any request exists cancels one made during its lifetime (at most
  `MAX_DEADLINE_WINDOW` from its anchor), which is what its signer asked for.
  No ECDSA action advances `nonce` (§4), so the owner key cannot invalidate a
  signed cancel before the request matures. The cost is that a cancel and any
  other guard-signed op for the same `nonce` exclude each other: a block
  producer holding both can include the other op first, so that the cancel
  fails and the request stays pending. Wallets SHOULD therefore not release
  other signed ops for the same `nonce` while a cancel is outstanding. A
  separate counter would avoid this, at the cost of a field in the record and
  a cancel transcript of its own.
* **Cancel cooldown.** `CANCEL_COOLDOWN_BLOCKS` keeps an owner from making a new
  request right after a cancel, and so limits how often the guard has to sign.
  It does not end repeated requests; turning the window off does.
* **Explicit operations instead of wrapping existing actions.** Wrapping the
  existing actions would require signing over a byte encoding that does not
  uniquely identify the operation (`Unstake` and `WithdrawStake` share one
  payload encoding). A closed op set with a byte-exact transcript avoids this.
* **Two counters.** `nonce` alone prevents replay of CALL: it never decreases,
  and every guarded op advances it. The ACCEPT of a ROTATE or a TRANSFER
  commits to it through `callHash`. `generation` is the key epoch: it is the
  only counter in the BIND ACCEPT, and it lets clients tell a key change from an
  executed op. It also keeps replay protection independent of `nonce` when a key
  is removed without a guard signature: FINALIZE (§5.1) leaves `nonce`
  unchanged and advances `generation`, which invalidates every op signed
  before it.
* **A recent-block anchor in CALL.** A deadline checked against the execution
  height alone cannot tell when an op was signed. An op with a far-future
  deadline would be rejected for most of its life and then become valid in its
  last window, possibly years after the owner forgot it, for example a WITHDRAW
  to an ECDSA address submitted after an ECDSA break. Sponsor binding does not
  prevent this, because the sponsor is an ECDSA account. A block hash cannot be
  predicted, so signing one proves that the CALL was made after
  `anchorHeight`, and `MAX_DEADLINE_WINDOW` then bounds its lifetime from
  signing time. `deadline` is kept so that wallets can choose a shorter window.
  The cost is about 41 bytes per op and one more value for the offline signer,
  which already reads `generation` and `nonce`. BIND needs no anchor, because
  the owner submits it directly.
* **`guardKeyID` in the event.** Recovery starts from the vault mnemonic and has
  to find buckets by public key. An indexed `guardKeyID` lets any off-chain
  event indexer serve that lookup, so a node-side index, with its own storage
  and API method, becomes optional.
* **Per-message contexts instead of in-transcript domain tags.** The FIPS 205
  context is length-delimited, so it separates CALL from ACCEPT, and both from
  every IIP-64 domain, without a hand-rolled tag format.

## Backward Compatibility

The guard is opt-in. Unguarded buckets and every existing action on them behave
exactly as before. Indexers see three new action types, new receipt statuses, and
one new event.

The recovery window is additive to Draft 4 of this IIP. A bucket bound without
a window (`unbindDelay = 0`) has the Draft 4 actions, transcripts, record
bytes, sizes, gas, events, and query results: every new field is zero and
omitted, ACCEPT is unchanged, and the Draft 4 vectors remain valid. Only
actions that use the window add new bytes: the `unbindDelay` fields, ACCEPT_R,
CANCEL_UNBIND (op 7), and `UnbindBucketGuard`.

## Test Cases

The following must be covered before activation:

* Behavior at the fork boundary (`QSBHeight − 1` vs `QSBHeight`).
* Each op's success and precondition failures.
* Every rejected path in §10, including consignment and migration.
* Wrong bucket, operation, owner, or candidate ID.
* Chain-instance replay: an op signed for one `qsbDomain` rejected on a network
  with the same chain ID but a different genesis hash, and vice versa.
* Sponsor binding: a sponsor-bound op submitted by another sender fails with
  `ErrUnauthorizedOperator`; a bearer op succeeds from any sender.
* An ACCEPT produced for one CALL rejected with a different CALL that has the
  same bucket, generation, owner, and key.
* Address rules: zero `recipient` / `newOwner` / `sponsor`; TRANSFER to the
  current owner; `clearGuard` to a contract address and to each native protocol
  address; `newGuard` to a contract address (permitted).
* `candidateName` with invalid UTF-8 (invalid action).
* Counter overflow, for bind and for every op (`ErrGuardMismatch`).
* Expired deadline.
* Anchor rules: a wrong `anchorHash`; an anchor too old, either with a deadline
  beyond `anchorHeight + MAX_DEADLINE_WINDOW` (invalid action) or executed
  after its deadline; an anchor exactly `MAX_DEADLINE_WINDOW` blocks before the
  deadline (accepted); `anchorHeight` above the execution height, and equal to
  it (`ErrGuardMismatch`, with no block-hash lookup for the former);
  `anchorHeight = 0`, `anchorHeight > deadline`, and an `anchorHash` that is not
  32 bytes (invalid action).
* A signature made with the wrong context (CALL signed under the ACCEPT context
  and vice versa).
* Malformed or invalid ACCEPT.
* Replay after rotation, and after clear and rebind.
* Competing sponsors for the same signed op.
* Failed execution: snapshot rollback of the guard, bucket, indexes, and pool,
  with the sponsor still charged.
* **Rollback invariant:** for every op, a CALL or ACCEPT signature failure leaves
  the state root and every protocol view byte-identical to their state before
  the action, apart from the sponsor's gas and nonce.
* **Verify-before-mutate:** instrumentation shows no staking or guard write
  before signature verification completes, for every op.
* **Enforcement-layer coverage:** every native staking path that mutates a
  bucket (including consignment, migration, candidate activation, endorsement,
  and exit processing) is exercised against a guarded bucket and is rejected
  by the shared mutation layer of §10, not only by its handler.
* **Scope invariant:** no sequence of actions makes a guarded bucket a self-stake
  bucket or gives it an endorsement record (every writer of
  `SelfStakeBucketIdx` and of endorsement records is exercised).
* Withdraw deleting the guard.
* Both storage backends, including historical guard reads.
* FIPS 205 ACVP vectors for the primitive, plus protocol transcript vectors and
  KDF vectors.
* `callHash` vectors: `SHA-512(CALL)` for ROTATE and for TRANSFER with
  `newGuard`, and the 64 zero bytes of BIND.
* Exact `size` and intrinsic gas vectors for bind and every op variant,
  including the sponsor field, the 2-byte tags of `anchorHeight` and
  `anchorHash`, and an empty `newGuard`, reproduced by at least
  two independent implementations in different languages.
* `qsbDomain` values for mainnet and testnet.
* Exact receipt and log vectors (success and failure), including the
  `guardKeyID` topic of every op and its zero value after a clear and after a
  WITHDRAW.
* A recovery vector for one bucket rotated 64 times (the active key at
  `keyIndex = 64`).
* Bind/activate and bind/endorse in both orders within one block; pending exits;
  expired endorsement records; transfers to and from candidate owners.
* A clear followed by a legacy withdraw, and a clear followed by migration, each
  deleting the tombstone.
* A bind by a compromised ECDSA owner before any guard exists, installing an
  attacker-chosen guard key (the pre-bind compromise case).
* Injected storage failures on bucket reads, account reads, and pool writes. Each
  must abort block processing rather than produce a receipt.
* Fuzzing of action decoding, of the guard record decoder, and of the ABI
  envelope.
* A recovery vector for a bucket transferred to a new owner, found through the
  `guardKeyID` event topic, and KDF vectors with and without a BIP-39 passphrase.
* The full-handler benchmarks of §8 on every listed platform.
* Vectors MUST be published with the reference implementation, before this IIP
  leaves Draft. The transcript, size, gas, and KDF vectors are in
  `assets/iip-qsb/vectors/vectors.json`, generated by `qsb_vectors.py` in the
  same directory with the Python standard library only, independently of the
  reference implementation, whose tests assert the same values.
* **Draft 4 identity:** with `unbindDelay = 0`, every Draft 4 transcript,
  size, gas, record-encoding, and event vector is unchanged.
* **Recovery window:**
  * BIND with a window: ACCEPT_R accepted; an ACCEPT signed under the other
    context for the declared `unbindDelay` rejected, in both directions;
    `unbindDelay` other than 0 and `UNBIND_DELAY_BLOCKS` (invalid action).
  * INITIATE by a non-owner (`ErrUnauthorizedOperator`), on a bucket without a
    window (`ErrGuardScope`), with a request pending (`ErrAlreadyUnbinding`),
    and before `cancelCooldown` (`ErrCancelCooldown`).
  * Boundaries: CANCEL_UNBIND succeeds at `unbindExpiresAt − 1` and sets
    `cancelCooldown`, and fails at `unbindExpiresAt`; FINALIZE fails at
    `unbindExpiresAt − 1` and succeeds at `unbindExpiresAt`; every op fails
    with `ErrUnbindElapsed` from `unbindExpiresAt` until FINALIZE.
  * CANCEL_UNBIND with no request pending (`ErrNotUnbinding`); replay of an
    executed CANCEL_UNBIND (`ErrGuardMismatch`); a CANCEL_UNBIND signed before
    the request cancels it.
  * ROTATE to the same key with `unbindDelay = 0` clears a pending request and
    zeroes the window fields; ROTATE or TRANSFER that tries to raise the window
    (`ErrGuardScope`); TRANSFER clears a pending request; UNSTAKE,
    CHANGE_CANDIDATE, and RESTAKE keep it.
  * FINALIZE leaves a tombstone with fields 6–8 zero, after which legacy
    actions work and a rebind starts from fresh window fields.
  * `nonce` is not advanced by `DepositToStake` from a non-owner, by IIP-59
    compounding, by INITIATE, or by FINALIZE; compounding into a bucket with a
    pending request succeeds.
  * The record decoder rejects non-zero `unbindExpiresAt` or `cancelCooldown`
    with `unbindDelay = 0`.
  * Size, gas, and ABI vectors for the new fields, methods, and action, and
    event vectors for ops 7–9.

## Implementation

The reference implementation is iotex-core
[PR #5059](https://github.com/iotexproject/iotex-core/pull/5059), based on
`master`. It implements Draft 4:

* `pkg/pqcrypto`: domain-neutral verification, the algorithm registry, and a
  transcript builder. `pkg/pqcrypto/signer` holds the wallet-side derivation
  and signing, and is not imported by consensus code.
* `action/protocol/staking/bucketguard`: the rules of this IIP as pure functions
  (`AuthorizeBind`, `CheckOp`, `CheckCandidate`, `VerifyOp`, `Next`,
  `RejectIfGuarded`), the `Grant` that only `VerifyOp` issues, `Guard.KeyID`,
  and versioned `Params`.
* `action/`: the two action types and the Web3 envelope of §6, published in the
  native staking ABI. The protobuf messages are released in `iotex-proto`
  v0.6.14.
* `action/protocol/staking`:
  * the guard record under `_bucketGuard = 9`;
  * the two handlers, with the step order of §5 and §9.2;
  * the legacy operations split into check and apply (§9.2), used from the
    fork;
  * the write layer of §10 over buckets, self-stake references, and
    endorsements;
  * the guard checks in the existing handlers;
  * the `BucketGuard` event and the query API.
* `ioctl stake2 guard`: a wallet with an encrypted `QSB-KDF-v1` vault, one-step
  and offline signing (§12.3), and two-party transfers.

The transcript, size, gas, and KDF vectors were computed independently of the
Go code. The implementation has run every op end to end on a test network.

Not yet done:
* the recovery window (§5.1). A bucket without a window behaves as implemented;
* the fork is gated by a work-in-progress flag, not a named `QSBHeight`;
* the mempool policy (§9.6) and the optional `BUCKETS_BY_GUARD_KEY` index
  (§11);
* the Test Cases items still open: fuzzing of action and ABI decoding in CI,
  and the recovery vectors.

Done since Draft 4 was first published: hedged signing in the wallet
(§12.3), the guard record registered as an Erigon storage object (§4), the
NIST ACVP vectors for SLH-DSA-SHA2-192s in CI, and the full-handler
benchmarks of §8 on linux/amd64 and native linux/arm64.

## Security Considerations

* **Bind before compromise.** Only buckets bound before a break are protected.
  Binding is authorized by the current ECDSA owner, so an attacker who
  compromises that key first can bind the bucket to an attacker-chosen guard
  key. There is no protocol-level way to distinguish this from the owner's bind.
  The adoption rate is therefore the main security metric of this IIP, and
  wallets and the community SHOULD encourage early binding. A later IIP MAY
  define an emergency response for buckets still unbound at a break (for
  example, freezing legacy bucket actions and recovering by a hash-based proof
  of seed knowledge); this IIP does not.
* **Preparation: longer exit windows.** In preparation for this IIP and the
  migration it starts, the network intends to lengthen the waiting windows of
  unstake and withdrawal (today the withdrawal wait is 3 days) to several weeks,
  by a separate parameter change. Staked IOTX can then leave staking only weeks
  after an unstake, which gives holders time to bind a guard and the network
  time to respond to a break before unbound buckets can be emptied. The longer
  windows apply to guarded buckets too. A signed op lives at most
  `MAX_DEADLINE_WINDOW` blocks, so wallets sign a guarded WITHDRAW once the
  withdrawal wait has passed, not together with the UNSTAKE.
* **Exits land in ECDSA accounts.** WITHDRAW credits, and TRANSFER assigns to, a
  20-byte ECDSA address. After a break, funds taken out of the vault are exposed
  again. Holders SHOULD keep IOTX in the vault until post-quantum accounts
  exist. A fresh, never-spent address only delays exposure until it is first
  spent from. Wallets MUST distinguish a fresh address from an independently
  secured one, SHOULD generate the destination from a seed other than the
  compromised one, and, after a publicly credible ECDSA break, SHOULD warn
  against or disable ordinary EOA destinations by default.
* **Transport after a break.** The guard protects the authorization, but a
  `GuardedBucketOp` still travels in an ECDSA-signed sponsor envelope. After a
  break, an attacker can forge transactions from a sponsor whose public key is
  known, for example to drain its gas balance or consume its account nonces. It
  cannot alter or forge the guarded op itself. Holders can use a fresh sponsor
  account, or any third-party relayer with a bearer op. If a later IIP restricts
  ECDSA envelopes (for example an IIP-64 emergency mode), it MUST keep a path for
  submitting `GuardedBucketOp`, such as post-quantum sponsor accounts or a
  protocol relay; this IIP reserves that interaction for IIP-64.
* **Voter rewards.** IIP-59 reward routing is account-level and stays
  ECDSA-controlled (§10). Rewards already compounded into a guarded bucket are
  protected principal. After a break, an attacker holding the owner's ECDSA key
  can redirect *future* rewards by changing the AutoDeposit target or the reward
  destination, but cannot touch principal or votes. Owners SHOULD enable
  `autoStake` on a guarded bucket and set it as their AutoDeposit target before
  a break. Pinning reward routing to a guard is left to a future IIP.
* **Guard key compromise.** The guard protects against a break of ECDSA, not
  against theft of the guard key itself. A dedicated vault mnemonic (§12.2)
  separates the two keys. A stolen guard key allows an immediate TRANSFER; a
  cooling period with a backup-key veto is a candidate for a future version.
* **Seed strength.** The guard key is no stronger than its seed (§12.2).
* **Fault attacks on signing.** Hash-based signatures are vulnerable to fault
  injection during signing. Hedged signing and verify-before-release (§12.3)
  mitigate transient faults. They do not protect against a compromised signing
  device; transcript reconstruction from displayed fields and an independent
  verifier (§12.3) narrow that risk.
* **ClearGuard is an opt-out.** A guard-signed TRANSFER with `clearGuard`
  returns the bucket to ECDSA control. A later legacy withdraw or migration
  deletes the tombstone. This is intentional and requires the guard key; it is
  not a recovery path for a lost guard key. A clear to a contract or protocol
  address is rejected (§6), because such a bucket could not be managed
  afterwards.
* **Lost guard key.** Without a recovery window the bucket is permanently
  locked. This is mitigated by the seed-derived key (§12), and, for owners who
  accept its cost, by the recovery window (§5.1).
* **Bearer authorizations and sponsor griefing.** An op with an empty `sponsor`
  can be submitted by anyone until its deadline; the anchor and
  `MAX_DEADLINE_WINDOW` bound the exposure from signing time (§6). A copied op
  executes only the identical signed effect, but a competing submitter can
  execute it first, causing another already-broadcast transaction carrying the
  same op to fail with `ErrGuardMismatch` and incur gas. A malicious proposer can include both. Wallets and relayers SHOULD bind
  the sponsor (§6) whenever it is known; the mempool policy (§9.6) drops stale
  copies at honest nodes.
* **Paid data.** Invalid-signature actions are includable. `G_BYTE` (§8) and the
  mempool policy (§9.6) keep them from becoming a cheap data channel.
* **Hardware wallets.** Current hardware wallets cannot produce SLH-DSA
  signatures. The offline-signing workflow of §12.3 is the interim answer.
* **Residual exposure.** Delegate operator and reward keys, delegate self-stake
  buckets, contract-staking buckets, liquid balances, and IIP-59 reward routing
  all remain ECDSA-controlled until later IIPs. An elected candidate's operator
  identity remains ECDSA-controlled even when the votes for it are guarded.
* **Implementation risk.** This IIP adds consensus-critical SLH-DSA verification.
  The library version MUST be pinned, the implementation MUST be tested against
  ACVP vectors, decoding MUST be fuzzed, and the implementation SHOULD receive an
  external audit before activation. Two independent implementations with
  differential fuzzing are RECOMMENDED for consensus verification.
* **The recovery window needs a live guard.** Without a window, a bucket bound
  before an ECDSA break stays protected with no further action. With one, an
  attacker who breaks the owner's key can make an unbind request, and the
  bucket returns to the attacker's ECDSA control `unbindDelay` blocks later
  unless the guard cancels the request or turns the window off first. The
  guarantee changes from "bind before compromise" to "bind before compromise,
  and keep the guard online": it holds only while the guard key holder watches
  the chain, can sign, and can get an op included. Users who want the
  guarantee of this IIP without conditions MUST NOT enable the window, and
  wallets MUST say so before enabling it (§12.5).
* **Repeated unbind requests.** The attacker can make a new request each time
  `cancelCooldown` passes. Each request costs the attacker one small ECDSA
  action (about 10,500 gas) and the guard one ~16 KB CANCEL_UNBIND (about
  1.8 IOTX), and missing one window loses the bucket. The cooldown limits the
  rate, to one request per `CANCEL_COOLDOWN_BLOCKS` after each cancel, but does
  not end it. The way out is to turn the window off: a ROTATE to the same key
  with `unbindDelay = 0` (about 3.6 IOTX, once) clears the pending request and
  removes the ECDSA path for good. Owners SHOULD turn the window off once an
  ECDSA break looks close, which is when the window turns from a safety net
  into an attack path. Cancelling late in each window means fewer cancels,
  at a higher risk of missing the deadline (next item).
* **Inclusion before `unbindExpiresAt`.** A cancel works only if it is included
  before `unbindExpiresAt`. Sustained block filling with large valid actions,
  or block producers that censor guarded actions for the rest of the window,
  could let a request mature. The guard SHOULD act early in the window, not near
  its end. The mempool policy (§9.6) keeps invalid 16 KB actions out of blocks,
  but this remains a residual risk that rests on honest block producers
  including the cancel within about 90 days.
* **What an attacker controls in the recovery actions.** `UnbindBucketGuard`
  carries only `bucketIndex` and `step`. INITIATE requires the owner as sender,
  and FINALIZE depends only on state and height, so a third party gains nothing
  by sending either; on a bucket without a window both only fail at the
  sender's cost. A CANCEL_UNBIND is a guard-signed op with the bindings of §7.
  A bearer cancel can be submitted by anyone, which only carries out what the
  guard signed. It stops being valid at its deadline, or as soon as another
  guard op advances the counters. `NewGuard.unbindDelay` is chosen by the incoming key and can only keep or
  remove the window.
* **Third-party guards.** The guard has full authority over the bucket.
  Delegating a guard key to a third party gives that party unilateral control.
  Co-custody with a third party is the subject of the separate vault draft
  (`iip-draft-qsb-vaults.md`).

## Revision History

**Draft 5 (2026-11-20, revised 2026-12-01)** adds an optional recovery window
against loss of the guard key. Draft 4 was never activated, so its layout is
extended in place rather than replaced. Buckets without a window are unchanged:
**the Draft 4 transcript, size, gas, and record vectors remain valid**, and new
vectors are needed only for the window.

The first version of Draft 5 (iips#92, 2026-11-20) defined two bucket classes in
a new §13: Class A non-staking co-custody vaults, and Class B, the guarded
bucket of Draft 4 with an optional recovery window and split counters. After
review it was revised as follows:

* Class A vaults move to a separate draft, `iip-draft-qsb-vaults.md`, with
  their own threat model and open issues. The Abstract and Motivation return to
  the staking bucket, and the Abstract again states that no EVM precompile is
  needed.
* §13 is removed and the recovery window is folded into the existing sections.
  There are no bucket classes, and `bucketClass` and `ErrClassMismatch` are
  dropped: the key prefix and the context strings already identify the object.
* §4: the record keeps its name and fields 1–5 and gains `unbindDelay`,
  `unbindExpiresAt`, and `cancelCooldown` (fields 6–8, zero and omitted
  without a window). `nonce` is not renamed: it already advanced only on
  guard-authorized ops, and §4 now says so. `DepositToStake` is listed as open
  to any account, as in §10 and the reference implementation.
* §5, §5.1, §6, §7: BIND, ROTATE, and TRANSFER with `newGuard` carry the
  resulting `unbindDelay`, consented to by the incoming key in ACCEPT_R under
  the new context `IoTeX-PQ-Bucket-AcceptRecovery-v1`; ACCEPT is unchanged.
  The new action `UnbindBucketGuard` (INITIATE, FINALIZE) and the op
  CANCEL_UNBIND (7) replace `GuardUnbindInitiate`, `GuardUnbindFinalize`, and
  `GuardUnbindCancel`, its `GUARD_CANCEL` transcript, and `nextRequestId`; a
  cancel is bound to its request by `generation` and `nonce` (Rationale). The
  window can only be kept or turned off after BIND; a ROTATE to the same key
  turns it off. From `unbindExpiresAt` on, every op fails with
  `ErrUnbindElapsed`.
* §8, §9, §11: `UNBIND_DELAY_BLOCKS` and `CANCEL_COOLDOWN_BLOCKS` join
  `ParamsV1`; the new fields are covered by `QSBSizeV1`; the write-set table
  of §9.4 is complete; the new receipt statuses are proposed as 222–226 and the
  oneof as 61; the event gains op codes 7–9; the query API and Web3 ABI are
  extended without changing the Draft 4 methods.
* §10: the rule that skipped IIP-59 compounding into a bucket with a pending
  request is removed; §10 gives the reason.
* §12.5, Security Considerations, Test Cases: wallet requirements for the
  window, repeated unbind requests and guard liveness, and the matching tests.

**Draft 4 (2026-11-03, revised 2026-11-09)** settles the Draft 3 review topics
raised in the IIP discussion. **All transcript and size/gas vectors change.**

* §6, §7, §8, §9.1, §9.2: a `GuardedBucketOp` carries a recent-block anchor
  (`anchorHeight = 16`, `anchorHash = 17`), signed in CALL after `deadline`.
  The deadline window counts from `anchorHeight` rather than from the
  execution height, and execution checks the anchor block's hash
  (`ErrGuardMismatch`). BIND carries no anchor.
* §7: `callHash = SHA-512(CALL)`, 64 bytes (64 zero bytes for BIND), to meet
  the category-3 collision target.
* §8: `QSBSizeV1` uses a 2-byte tag for fields 16 and 17; the anchor adds 41
  bytes per op at mainnet heights.
* §8: `MAX_QSB_VERIFICATIONS_PER_BLOCK` and its block-validity rule are
  removed; `G_VERIFY` MUST be re-evaluated whenever the block gas limit is
  raised.
* §4, §5, §9.2, §9.5: status 222 is removed; a counter overflow fails with
  `ErrGuardMismatch` (218). Receipt statuses are 216–221.
* §9.2: splitting legacy handler logic into validation and application phases
  is fork-gated; pre-fork code paths are preserved.
* §10: the shared mutation layer covers buckets, `SelfStakeBucketIdx`, and
  endorsement records; handler checks still decide the receipt status; the
  layer is active from `QSBHeight`; the guard grant and its per-op field scope
  are defined.
* §11, §12.4: the `BucketGuard` event gains an indexed `guardKeyID` (new
  `topic[0]`, data unchanged); recovery uses indexers of that topic, and the node-side
  `BUCKETS_BY_GUARD_KEY` index becomes MAY.
* Rationale, Test Cases, Implementation: updated for the above.

Revised 2026-11-09 after checking the text against the reference
implementation, and after the full-handler benchmarks of §8. No transcript or
encoding changes. One parameter changes, and behaviour that was left open is
now specified:

* §8: `G_VERIFY` is 150,000, set from full-handler benchmarks on native
  linux/amd64 with and without SHA extensions, and checked on native
  linux/arm64, replacing the provisional 30,000. Every gas vector rises by 120,000 per verification. The
  measurements are in `assets/iip-qsb/bench/` and the vectors in
  `assets/iip-qsb/vectors/`.
* Security Considerations: the network intends to lengthen the unstake and
  withdrawal waiting windows to several weeks, as preparation for the
  migration.

* §6: the native protocol addresses refused by TRANSFER with `clearGuard` are
  listed exactly; the Web3 methods, their selectors, and the zero-address
  `sponsor` convention are specified.
* §9.2: the order of the checks inside step 5 is fixed per op. Legacy actions
  that use the split logic keep the status of every deterministic outcome, and
  their storage errors may become fatal.
* §10: where each existing handler checks `ErrBucketGuarded` is fixed.
* §4, §11: the query result for a bucket without a guard record, the
  `eth_call` return layout, and the event's `sponsor` for BIND are specified.
* §8: the anchor size is stated exactly; the size of ops with `newGuard` is
  corrected to about 32.6 KB.
* §9.5: the receipt statuses and oneof numbers are final in `iotex-proto`
  v0.6.14.
* §12.1: a wallet may confirm before deriving a key beyond its scan window.
* Test Cases, Implementation: the vectors are published with a generator, and
  the current state of the reference implementation is described.

**Draft 3 corrections (2026-10-30)** fix inconsistencies left by the Draft 2 and
Draft 3 edits. No transcript, encoding or rule changes; two parameter values
are corrected:

* §4: the state tag is given explicitly as `_bucketGuard = 9`. Appending it to
  the enumeration would give 6, which the contract-staking owner index already
  uses in the same namespace.
* §8: `MAX_DEADLINE_WINDOW` is 241,920 blocks. 120,960 blocks is 7 days only at
  5-second blocks, but mainnet has produced a block every 2.5 seconds since the
  Wake upgrade.
* §7: `genesisHash` is defined precisely, and the mainnet and testnet values of
  `genesisHash` and `qsbDomain` are published.
* §3: endorsement records persist until revoked; wallet guidance added.
* §8: intrinsic gas is also stated in IOTX.
* Rationale: why there are two counters.
* Implementation: base branch and current status of the reference
  implementation.
* Revision History: a Draft 3 clear sets `boundHeight` to the clearing height,
  as §4 states.
* `assets/iip-qsb/bench/`: marked as Draft 1 measurements.

**Draft 3 (2026-10-28)** addresses an external cryptography review of Draft 2:

* Simple Summary, Abstract, Rationale: the security claim is stated as the
  property actually implemented (a guarded bucket cannot be moved with ECDSA
  alone, within the stated scope); "no structure to attack" becomes "no
  algebraic assumption".
* §2: the full algorithm tuple is normative in this IIP, independent of later
  IIP-64 edits.
* §4: a clear increments `generation` and sets `boundHeight` to the clearing
  height; counter overflow
  has its own status `ErrGuardCounterOverflow` (§9.5).
* §6: optional `sponsor` binding (field 15) against front-running and gas
  griefing; address rules (no zero address, no TRANSFER to the current owner, no
  `clearGuard` to a contract or protocol address); same-key ROTATE documented
  as invalidating outstanding ops.
* §7: transcripts begin with a chain-instance domain `qsbDomain` (chain ID and
  genesis hash) instead of the bare chain ID; CALL commits to `sponsor`; ACCEPT
  commits to `SHA-256(CALL)` instead of the deadline, so an ACCEPT is bound to
  one operation; `candidateName` is signed as exact UTF-8 bytes. **All
  transcript vectors change.**
* §8: `size` is defined by an explicit formula (`QSBSizeV1`) rather than by a
  canonical protobuf encoder; new block validity rule
  `MAX_QSB_VERIFICATIONS_PER_BLOCK = 32`; `G_VERIFY` is marked provisional, with
  the required multi-platform full-handler benchmarks listed.
* §9.2: signatures MUST be verified before any state mutation; the option to
  apply and roll back is removed.
* §10: guard enforcement MUST sit in a shared bucket-mutation layer, and future
  IIPs MUST classify new bucket mutations.
* §11: the event data is ABI-encoded (128 bytes); an optional
  `BUCKETS_BY_GUARD_KEY` index supports recovery.
* §12: the KDF uses a `vaultIndex` independent of BIP-44 accounts (**all KDF
  vectors change**); BIP-39 normalization and passphrase vectors; backup
  verification; verify-before-release is scoped to transient faults; recovery
  scan window is a default, not a limit, and uses the guard-key index.
* Security Considerations: sponsor griefing, withdrawal destinations, and
  transaction transport after an ECDSA break.
* Test Cases: vectors and tests for all of the above.

**Draft 2 (2026-10-28)** changes Draft 1 as follows:

* Title and Simple Summary: "Bunker Mode" name and the three-step bunker
  picture (go in now, wait it out, come out later).
* Motivation and Rationale: the vault framing; why buckets come before EOAs; the
  low-frequency principle and the parameter comparison; why hash-based
  (a hedge against both quantum computers and AI-accelerated cryptanalysis of
  structured assumptions).
* §2: identifiers come from IIP-64 §4.1.3; FIPS 205 final conformance (SHA-512
  instantiation at category 3) is required.
* §6: `MAX_DEADLINE_WINDOW` bounds signed-op lifetime; RESTAKE duration 0 and
  same-key ROTATE are stated explicitly; the web3 entry is specified.
* §7: domain separation moves into per-message FIPS 205 contexts
  (`IoTeX-PQ-Bucket-Call-v1`, `IoTeX-PQ-Bucket-Accept-v1`), replacing
  `ctx = "IOTEX-PQ-BUCKET-v1"` and the in-transcript tags `IOTX-QSB-CALL` /
  `IOTX-QSB-ACCEPT`. **All transcript vectors change.**
* §8: parameters are grouped as `ParamsV1`; `G_BYTE` rises from 16 to 100 per
  byte, equal to the staking payload price. **All gas vectors change.**
* §9.6: mempool pre-verification policy.
* §10: IIP-59 reward routing is documented as account-level and unchanged.
* §11: query API names.
* §12: the KDF salt becomes `IoTeX-PQ-Bucket-KDF-v1` (**all KDF vectors
  change**); new requirements on key material (no derivation from ECDSA keys,
  24-word mnemonic, dedicated vault mnemonic) and on signing (hedged, verify
  before release, offline signing).
* Test Cases: rollback and scope invariants, context-confusion, deadline window,
  fuzzing of the envelope and record decoder.

## Copyright

Copyright and related rights waived via
[CC0](https://creativecommons.org/publicdomain/zero/1.0/).
