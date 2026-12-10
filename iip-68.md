```
IIP: 68
Title: Protocol-Native BountyGuard Staking Buckets
Author: Raullen Chai (@raullenchai)
Status: Draft
Type: Standards Track
Category: Core
Created: 2026-12-04
Updated: 2026-12-09
Requires: 64, 65, 66, 67
```

## Abstract

This proposal attaches an immutable cryptographic challenge (`BountyGuard`) to
a native staking bucket. While the challenge is open, the bucket continues
voting and accruing IIP-59 rewards. A successful, locally verified
commitment/reveal claim moves the pledged principal into winner escrow until
the declared lock height. Ordinary staking authority and delayed owner recovery
cannot override the bounty's lock or unresolved commitments.

BunkerNet (`nativeChainId = 3`, `evmChainId = 4691`) operates with zero-value
test units as an open, bridge-free cryptographic proving ground backed by
external USD/USDC grants. IIP-68 complements BunkerNet by providing the
**Mainnet (`nativeChainId = 1`, `evmChainId = 4689`) real-collateral native
staking-bucket bounty layer**, where real IOTX collateral continues earning
IIP-59 staking rewards and voting in Roll-DPoS while backing live cryptographic
bounties and contributing genuine real-value IOTX-day exposure. Every Mainnet
award is verified and settled exclusively by Mainnet execution; BunkerNet
observations may motivate research or governance but are never a Mainnet debit
authorization.

At `BountyGuardHeight`, IIP-68 activates modularly on top of **IIP-65 Stage 1
`BucketGuard`** (`ActionCore` `59–60`, `_bucketGuard = 9`), **IIP-66 Draft 4**,
and **IIP-67 Draft 5** — without requiring IIP-65 Class A co-custody vaults
(`ActionCore` `66–75`). It supports fork-approved native predicates immediately
and composes seamlessly with general `RV64IM` (`0x67000C`) schemes upon Mainnet
IIP-67 sandbox activation.

## Motivation and scope

BunkerNet (EVM ChainID `4691`) provides a zero-value, bridge-free proving ground
for adversarial testing of candidate post-quantum schemes, funded via external
USD/USDC grants so experimental verifiers never put Mainnet balances at risk.
However, graduating candidate schemes to Mainnet security tiers also benefits
from economic exposure denominated in real staked Mainnet value. IIP-68 provides
that **Mainnet (EVM ChainID `4689`) real-collateral native staking-bucket bounty
layer**: IOTX holders encumber native staking principal `P` against a fixed
cryptographic challenge while retaining delegate voting weight and IIP-59 reward
accrual, generating verifiable real-value **IOTX-day exposure** without bridges
or idle opportunity cost.

Combining staking yield with adversarial bounty backing requires two independent
controls: an owner-authorizing BunkerGuard (IIP-65 Stage 1 `BucketGuard`,
`ActionCore` `59–60`, `StakingNamespace` `_bucketGuard = 9`) and a
principal-encumbering BountyGuard (this IIP, `ActionCore` `76–77`, `iip68`
namespace). A proof that wins a bounty is evidence about its fixed challenge; it
does not authorize arbitrary bucket operations. Crucially, IIP-68 depends **only**
on IIP-65 Stage 1 `BucketGuard` plus IIP-66 and IIP-67 — it does **not** depend
on IIP-65 Class A co-custody vaults (`ActionCore` `66–75`, `StakingNamespace`
`10–12`), keeping activation modular even when Class A vaults ship on a separate
schedule.

This specification harmonizes completely with **IIP-66 Draft 4** (§3.1 Unified
Cross-IIP 64–68 Allocation Table, §2 per-role anchor survival, and §6.1
degraded-committee `17 <= activeCount <= 24` epoch snapshots) and **IIP-67 Draft
5** (hardened commit–reveal, anti-honeypot self-tests, `50%` burn / `40%`
supplement / `10%` sweeper expired-bond slashing, `VAULT_LOCAL` vs `SCHEME_WIDE`
break scoping against 1-bucket self-break promotion griefing, per-role surviving
`TIER_2_ANCHOR` floor with `CriticalAnchorBreakAlert`, and `RV64IM` `0x67000C`
execution bounds). When IIP-65 Draft 6 Class B delayed recovery is active,
Section 5 additionally specifies the forward-compatible composition contract for
its `7,776,000` consensus-second recovery window, `POST_CANCEL_COOLDOWN = 86,400`
s, `CancelAndRotateOwner`, `quarantineEpoch` non-cancellation, and `Type 0x05`
(`0x64000B`) sponsor decoupling.

MUST, MUST NOT, SHOULD and MAY are normative requirements. All heights are
canonical block heights, and recovery timers use monotonic consensus timestamps
(`ctx.BlockCtx.BlockTimeStamp`), never host-clock readings. Amounts are integer
Rau.

## 1. Activation, parameters and state

`BountyGuardHeight` is a governance-assigned Mainnet fork height. Calendar
rollout targets are non-normative and appear only in the *Informative Rollout
Notes* section below; they are never consensus rules.

**Modular activation prerequisites.** Activation at `BountyGuardHeight` requires:

1. **IIP-65 Stage 1 `BucketGuard` (slim prerequisite):** `ActionCore` `59`
   (`bindBucketGuard`) and `60` (`guardedBucketOp`), `StakingNamespace` tag `9`
   (`_bucketGuard`), atomic staking snapshots, and shared `ReceiptStatus` codes
   `216–221` (plus `237 = ErrBountyEncumbered`). **IIP-68 does NOT depend on
   IIP-65 Class A co-custody vaults (`ActionCore` `66–75`, `StakingNamespace`
   `10–12`) or Class B delayed-recovery extensions (`StakingNamespace` `13`)**;
   IIP-68 activates cleanly even if Class A vaults ship on a separate schedule.
2. **IIP-66 Draft 4:** Authenticated active-epoch committee snapshots
   (`17 <= activeCount <= 24` active block-producing seats rotated from IoTeX's
   36 consensus delegates) and the §6.1 `IoTeX-IIP66-EpochValidatorSet-v1` /
   `IoTeX-IIP67-Quarantine-v3` quarantine contract.
3. **IIP-67 Draft 5:** `CipherRegistry` (`0x670001`), `BountyVaultRegistry`
   (`0x670002`), per-role surviving `TIER_2_ANCHOR` enforcement, and an
   available local verifier for every admitted scheme.

At `BountyGuardHeight`, IIP-68 supports fork-approved native predicates
immediately via an explicitly enumerated native-predicate subset and MUST reject
every unavailable scheme (`ErrBountySchemeUnavailable`). General `RV64IM`
(`0x67000C`) schemes compose seamlessly upon Mainnet IIP-67 sandbox activation
without altering the native BountyGuard state machine.

| Parameter | Value |
|---|---|
| `ActionCore.action` tags (IIP-66 §3.1) | `76 = attachBountyGuard`, `77 = guardedBountyClaim` |
| Dedicated `ReceiptStatus` range (IIP-66 §3.1) | `239–245` (plus shared `218–220` guard codes and `237 = ErrBountyEncumbered`) |
| Isolated storage namespace | `iip68` prefixes `'B'` (`BountyRecord`), `'C'` (`BountySlot`), `'R'` (reservation); zero overlap with `StakingNamespace` `0..23` |
| Minimum pledged principal | 10,000 IOTX = 10^22 Rau |
| Minimum lock duration | 1,036,800 blocks |
| Co-Custody recovery delay (optional IIP-65 Draft 6 profile) | 7,776,000 consensus seconds (90 × 86,400 s via `ctx.BlockCtx.BlockTimeStamp`) |
| Post-cancel recovery initiation cooldown (optional IIP-65 Draft 6 profile) | `POST_CANCEL_COOLDOWN = 86,400` consensus seconds (24 hours; bypassed unconditionally by `TIER_3_QUARANTINED`) |
| Base claim bond | 100 IOTX = 10^20 Rau |
| Expired bond slashing split | 50% irrecoverable burn (`CONSTITUTIONAL_BURN_SINK`) / 40% bounty supplement (`B_supp`) / 10% sweeper |
| `CONSTITUTIONAL_BURN_SINK` | `0x000000000000000000000000000000000000dEaD` |
| Concurrent commitments | 16 per attachment |
| Reveal window for commit height H | inclusive H+24 through H+1,440 |
| Reservation anchor | reservation height + 24 |
| Recent finalized anchor age | 1 through 256 blocks inclusive |
| Mainnet sandbox gas | 5,000,000 per call AND aggregate per block |
| Module / memory / framed input | 131,072 / 4,194,304 / 12,288 bytes |
| Maximum seed or collision operand | 4,096 bytes |
| Integer widths | bucket/serial/height/counters uint64; scheme uint16; amounts uint256 |

All arithmetic MUST be checked before mutation; overflow rejects the action.
IDs and counters MUST NOT wrap or be reused. Tier changes never modify code,
ABI, parameters or cryptographic kind under a scheme ID.

For each bucket, distinguish pledged principal `P` from accrued/compounded
rewards `R`. A BountyGuard has immutable `(bucketIndex, serial, schemeId,
codeHash, ABI, parametersHash, mode, challengeData, openedAt, lockUntilBlock)`
and mutable `(state, supplement, escrow, winner, nextCommitId, slots[16])`.
States are `OPEN`, `WON`, `PAID`, `CLOSED`. `WON` and `PAID` retain per-bucket
break telemetry. A subsequent attachment gets a fresh serial, after `CLOSED` or
`PAID` only. Historical exposure records and scheme-wide break flags
(`schemeHistoricalBreak`) MUST survive detach, bucket deletion and reattachment.
They are not scanned during commitment cleanup.

Mainnet `CipherRegistry` is `0x0000000000000000000000000000000000670001`;
`BountyVaultRegistry` is `0x0000000000000000000000000000000000670002`;
`RV64IM` is `0x000000000000000000000000000000000067000C`. This proposal reuses
the registry as a read facade and domain identity; native actions own staking
writes.

**Isolated storage namespace (`iip68`).** All IIP-68 native state lives in a
dedicated storage namespace named `iip68` using three single-byte key prefixes:

* `'B' || uint64_be(bucketIndex)` -> `BountyRecord`
* `'C' || uint64_be(bucketIndex) || uint8(slot)` -> `BountySlot` (`slot ∈ 0..15`)
* `'R' || uint64_be(bucketIndex)` -> configuration reservation

This namespace has **zero overlap** with `state.StakingNamespace` prefix tags
`0..23` (`0..8` Core/IIP-59/LSD/EraCoW, `9` IIP-65 Stage 1 `_bucketGuard`,
`10..13` IIP-65 Draft 6 vaults/V2, and `14..23` IIP-66 candidate/consensus
records). Register all `iip68` record types with both `stateDB` and `Erigon`
(`RegisterObjectStorage`), snapshot them atomically with native staking, and
include their reversible logical-export adapters in IIP-66's `SMT-256`
`epochStateCommitment`.

## 2. Native actions, cross-IIP allocation binding, and canonical encodings

To guarantee zero protobuf oneof, receipt-status, or storage-prefix collision
across IIP-59, IIP-65, IIP-66, and IIP-68, IIP-68 binds normatively to the
**Unified Cross-IIP 64–68 Allocation Table** defined in IIP-66 Draft 4 §3.1:

| Surface | ID / Tag | Symbol / Record | IIP / Source | Notes |
|---|---|---|---|---|
| `ActionCore.action` | `56–58` | `setCommissionRate`, `setVoterRewardOptIn`, `setVoterRewardDestination` | `IIP-59` | Deployed |
| `ActionCore.action` | `59–60` | `bindBucketGuard` (`59`), `guardedBucketOp` (`60`) | `IIP-65` Stage 1 | Slim `BucketGuard` prerequisite for IIP-68 |
| `ActionCore.action` | `61–65` | `bindCandidateGuard`, `guardedCandidateOp`, `submitEpochCheckpoint`, `emergencyElectionFreeze`, `submitResumeHorizon` | `IIP-66` | Candidate control plane & PQ consensus |
| `ActionCore.action` | `66–75` | Class A Vault & Class B Recovery (`10` slots) | `IIP-65` Draft 6 | Optional/modular; NOT required to activate IIP-68 |
| **`ActionCore.action`** | **`76`** | **`attachBountyGuard` (`AttachBountyGuard`)** | **`IIP-68`** | **Normatively bound native action (`RESERVE` / `ATTACH`)** |
| **`ActionCore.action`** | **`77`** | **`guardedBountyClaim` (`GuardedBountyClaim`)** | **`IIP-68`** | **Normatively bound native action (`COMMIT` / `REVEAL` / `PRUNE` / `RELEASE` / `CLOSE`)** |
| `ActionCore.action` | `78–79` | Reserved expansion | Cross-IIP `64–68` | Unallocated |
| `ReceiptStatus` | `200–215` | Core staking statuses | Core staking | Deployed |
| `ReceiptStatus` | `216–221` | `ErrBucketGuarded` (`216`), `ErrBucketNotGuarded` (`217`), `ErrGuardMismatch` (`218`), `ErrGuardSignature` (`219`), `ErrGuardScope` (`220`), `ErrCandidateMismatch` (`221`) | `IIP-65` | `218–220` shared with `IIP-66` & `IIP-68` |
| `ReceiptStatus` | `222–224` | `ErrCandidateGuarded` (`222`), `ErrCandidateNotGuarded` (`223`), `ErrDuplicateCandidatePQKey` (`224`) | `IIP-66` | Candidate guard statuses |
| `ReceiptStatus` | `225–238` | IIP-65 Draft 6 vault/recovery statuses (includes `237 = ErrBountyEncumbered`) | `IIP-65` Draft 6 | `237` shared with `IIP-68` encumbrance checks (§5) |
| **`ReceiptStatus`** | **`239–245`** | **Dedicated `IIP-68` bounty statuses (table below)** | **`IIP-68`** | **Exact 7-code deterministic allocation** |
| `StakingNamespace` | `0–8` | Core / `IIP-59` / LSD / EraCoW prefixes | Core / `IIP-59` | Deployed |
| `StakingNamespace` | `9` | `_bucketGuard` | `IIP-65` Stage 1 | Slim `BucketGuard` prerequisite (`0x09 \|\| uint64_be(bucketIndex)`) |
| `StakingNamespace` | `10–13` | `_vaultBucket` (`10`), `_vaultGuard` (`11`), `_vaultMeta` (`12`), `_stakingGuardV2` (`13`) | `IIP-65` Draft 6 | Optional/modular; NOT required for IIP-68 |
| `StakingNamespace` | `14–23` | Candidate guard, certs, checkpoints, committees, freeze, endorser consent | `IIP-66` | `16` retired; zero overlap with `iip68` |
| **`iip68` namespace** | **`'B'`, `'C'`, `'R'`** | **`BountyRecord`, `BountySlot`, reservation** | **`IIP-68`** | **Isolated namespace; zero overlap with `StakingNamespace` `0..23`** |

**Normative `IIP-68` `ReceiptStatus` Allocation (`239–245`).** All IIP-68 action
failures map deterministically onto `239–245` (while `BountyAuth` / guard checks
reuse IIP-65 `218–220` and blocked staking mutations on `OPEN`/`WON` buckets
return `237 = ErrBountyEncumbered`):

| `ReceiptStatus` | Symbol | Failure condition |
|---|---|---|
| `239` | `ErrBountyInvalidState` | Bucket ineligible (unstaked, `P < 10^22` Rau, candidate self-stake or endorsed, `lockUntilBlock < currentHeight + 1,036,800`), serial mismatch, terminal/wrong `BountyRecord` state for operation, or `OPEN`/`WON` attachment already exists. |
| `240` | `ErrBountyReservationInvalid` | Missing, mismatched, or expired configuration reservation (`'R' \|\| bucketIndex`), unavailable/zero finalized anchor hash, or anchor outside `registeredHeight + 24` / finalized age `1..256` blocks. |
| `241` | `ErrBountySchemeUnavailable` | `schemeId` zero or `> 65535`, unregistered, unqualified for Mainnet collateral, `TIER_3_QUARANTINED` on new `RESERVE`/`ATTACH`, or missing local verifier/code. |
| `242` | `ErrBountyCommitRejected` | `COMMIT` at/after `lockUntilBlock`, all 16 live slots occupied after bounded pruning, duplicate live commitment by same claimant, non-32-byte commitment, or bond not equal to exact `10^20 * (k+1)^2` Rau. |
| `243` | `ErrBountyRevealInvalid` | `REVEAL` outside inclusive `[H+24, H+1440]`, unknown `commitId` or claimant mismatch, commitment digest mismatch, malformed witness framing/bounds, or pinned verifier returned clean rejection. |
| `244` | `ErrBountyLockNotElapsed` | `RELEASE` or `CLOSE` invoked at `height < lockUntilBlock`, or `CLOSE` invoked while unresolved live commitments remain after bounded pruning. |
| `245` | `ErrBountyVerifierFailed` | Creation self-test failure, verifier trap / illegal opcode / malformed output, or per-call / per-block aggregate sandbox gas exhaustion. |

The following protobuf definitions are normative. In `ActionCore.action`, field
`76` MUST be `AttachBountyGuard attachBountyGuard = 76;` and field `77` MUST be
`GuardedBountyClaim guardedBountyClaim = 77;`. Enum zero is invalid. Canonical
protobuf requires ascending field order, no duplicate or unknown fields, omitted
defaults and minimal varints, recursively. Addresses are exactly 20 bytes,
hashes exactly 32 bytes, and Rau amounts exactly 32 unsigned big-endian bytes,
including zero. An absent optional message differs from an empty present
message.

```protobuf
syntax = "proto3";
// Outer ActionCore.action oneof bindings (IIP-66 Draft 4 §3.1):
//   AttachBountyGuard attachBountyGuard = 76;
//   GuardedBountyClaim guardedBountyClaim = 77;
message BountyAuth {
  uint64 generation = 1;
  uint64 nonce = 2;
  uint64 anchorHeight = 3;
  bytes anchorHash = 4;
  uint64 deadline = 5;
  bytes sponsor = 6;              // empty or bytes20
  bytes signature = 7;            // IIP-65 guard signature
}
message AttachBountyGuard {
  uint64 bucketIndex = 1;
  uint32 stage = 2;               // 1 RESERVE, 2 ATTACH
  uint32 schemeId = 3;            // range 1..65535
  uint32 mode = 4;                // 1 signature, 2 collision, 3 second preimage
  bytes challengeData = 5;       // key for mode 1; seed otherwise
  uint64 lockUntilBlock = 6;
  BountyAuth auth = 7;            // mandatory when BunkerGuard exists
  bytes testSigA = 8;             // ATTACH signature mode only
  bytes testSigB = 9;
}
message GuardedBountyClaim {
  uint64 bucketIndex = 1;
  uint64 serial = 2;
  uint32 operation = 3;           // 1 COMMIT, 2 REVEAL, 3 PRUNE, 4 RELEASE, 5 CLOSE
  uint64 commitId = 4;
  bytes commitment = 5;
  bytes bondRau = 6;
  bytes salt = 7;
  bytes proof = 8;
  BountyAuth auth = 9;            // CLOSE only, when BunkerGuard exists
}
message BountySlot {
  uint64 commitId = 1;
  bytes claimant = 2;
  bytes commitment = 3;
  uint64 committedAt = 4;
  bytes bondPaidRau = 5;
}
message BountyRecord {
  uint64 bucketIndex = 1;
  uint64 serial = 2;
  uint32 schemeId = 3;
  bytes codeHash = 4;
  uint32 abiVersion = 5;
  bytes parametersHash = 6;
  uint32 mode = 7;
  bytes challengeData = 8;
  uint64 openedAt = 9;
  uint64 lockUntilBlock = 10;
  uint32 state = 11;              // 1 OPEN, 2 WON, 3 PAID, 4 CLOSED
  bytes supplementRau = 12;
  bytes escrowRau = 13;
  bytes winner = 14;
  uint64 nextCommitId = 15;
  uint32 liveSlotBitmap = 16;     // bits 0..15 only
  bytes principalRau = 17;
  bytes rewardsRau = 18;
}
```

RESERVE forbids self-test fields. COMMIT requires commitment and exact bond,
forbids proof/salt/auth and uses no commitId. REVEAL requires commitId, salt and
proof, and no commitment/bond/auth. PRUNE and RELEASE carry only bucket, serial
and operation. CLOSE additionally carries auth when required. Unused fields MUST
be default; a supplied all-zero 32-byte amount is not an absent amount. Unknown
operations fail. Every claim checks the current attachment serial.

The outer sender is the claimant for COMMIT and REVEAL and pays the bond from
its own balance. Claimant signing uses the account rules active on Mainnet;
this IIP does not implicitly upgrade ordinary account authentication. PRUNE and
RELEASE are permissionless; CLOSE requires current bucket authority. A sponsor
may pay gas for owner-authorized attachment or close, but cannot redirect funds.

For new owner-authorized actions, use the IIP-65 pure external SLH-DSA interface
with context `IoTeX-IIP68-Owner-v1`. Signed message is:

```
qsbDomain(32) || uint32(nativeChainId) || uint64(evmChainId) || registry(20)
|| uint64(bucketIndex) || uint64(nextSerial for ATTACH/RESERVE; currentSerial for CLOSE)
|| owner(20) || uint64(generation) || uint64(nonce)
|| uint64(anchorHeight) || anchorHash(32) || uint64(deadline)
|| uint8(sponsorPresent) || sponsorOrZero(20) || SHA256(actionPayload)
```

`qsbDomain` retains IIP-65 genesis/fork binding. `actionPayload` is
`uint8(stage)` followed by the configuration below for RESERVE/ATTACH, and byte
`0x03` for CLOSE. Self-test signatures are checked independently against that
fixed configuration; they are not authority to change it. Anchor, deadline,
sponsor, generation and nonce checks follow IIP-65, including its 241,920-block
maximum deadline window. Advance the shared owner-operation nonce once on
success; never on failure. An unguarded bucket uses owner account authorization
and the same nonce advancement. Binding a BunkerGuard remains possible while a
BountyGuard is present, but cannot remove its encumbrance.

## 3. Attachment, reservation and verifier qualification

Eligible buckets MUST be native, currently staked, not structurally referenced
as candidate self-stake and have no endorsement record. Require `P >= 10^22`,
no OPEN/WON attachment, and `lockUntilBlock >= currentHeight+1,036,800`.
Attachment does not change owner, candidate, duration, auto-stake or maturity.

Configuration encoding is exactly
`uint16(schemeId) || uint8(mode) || uint32(len(challengeData)) || challengeData
|| uint64(lockUntilBlock)`. All fixed integers here and below are big-endian.
RESERVE stores its SHA-256 and anchor `height+24` under the authorized bucket.
Changing configuration requires a fresh reservation. ATTACH requires the exact
reservation, an available nonzero finalized anchor hash, registeredHeight+24 <=
anchor, and age 1..256. Consume the reservation atomically on success.

A scheme's code, parameters and ABI must be locally available and immutable.
A registry qualification record approved by audit/governance is mandatory for
Mainnet collateral, including a shadow scheme admitted solely for a bounty.
This is not admission to account or consensus authorization. Quarantined schemes
cannot receive new reservations or attachments.

Creation must execute IIP-67's anchored anti-honeypot self-tests locally. For signature mode, let D
be `uint32(native) || uint64(evm) || registry(20) || uint64(bucket) || uint64(nextSerial)
|| uint16(schemeId) || codeHash(32) || SHA256(configuration) || anchorHash(32)`.
Test digests are `SHA256("IoTeX-IIP68-SelfTest-A-v1" || D)` and the corresponding
`-B-v1` tag. Both signatures must verify. Flipping bit zero of digest A with its
original signature must produce successful rejection; independently flipping
bit zero of signature A with original digest A must produce successful rejection.
A trap or exhausted gas is not successful rejection.

For hash mode, hash the effective seed twice, requiring equal successful outputs;
flip bit zero of its first byte and require a successful different output. The
effective seed is anchorHash concatenated with challengeData for collision mode,
and challengeData alone for second preimage. Persist the latter target hash.
These tests detect simple degeneracy, not arbitrary hidden predicates. Independent
qualification remains necessary. All calls count toward the aggregate gas cap.

## 4. Commitments, settlement and accounting

Define the fixed-width domain:

```
D = uint32(nativeChainId) || uint64(evmChainId) || registry(20)
 || uint64(bucketIndex) || uint64(serial) || uint16(schemeId)
 || codeHash(32) || uint8(mode) || claimant(20)
target = SHA256("IoTeX-IIP68-Target-v1" || D)
commitment = SHA256("IoTeX-IIP68-Commit-v1" || D || salt(32) || SHA256(exactProof))
```

Tags are ASCII without terminator. Mainnet starts with `00000001 0000000000001251`;
BunkerNet starts with `00000003 0000000000001253`. Reject out-of-range widths;
never truncate. This new native transcript uses SHA-256 deliberately and is not
the IIP-67 EVM commitment encoding. No existing IIP-67 commitment is reinterpreted.

Games and break-evidence scopes (harmonized with IIP-67 Draft 5) are:

* **Mode 1 (`MODE_SIG_EUF_CMA`, `VAULT_LOCAL`):** Pinned verifier successfully
  accepts the bucket's challenge public key (`challengeData`), `target`, and
  proof signature. This is a fixed-target signature game on a specific bucket's
  public key, not a complete adaptive signing-oracle security experiment; a
  creator may know the secret key for their own bucket. Accordingly, a Mode 1
  break is strictly **`VAULT_LOCAL`**: it settles **ONLY** that encumbered
  bucket and **MUST NOT** trigger global `schemeId` quarantine
  (`TIER_3_QUARANTINED`), **MUST NOT** set `schemeHistoricalBreak`, and **MUST
  NOT** disqualify `schemeId` or unrelated promotion candidates (closing the
  1-bucket self-break promotion griefing vector).
* **Mode 2 (`MODE_HASH_COLLISION`, `SCHEME_WIDE`):** Proof is
  `uint32(len(a)) || a || uint32(len(b)) || b`, each length `1..4096`, no
  trailing bytes. Require `a != b` and successful equal pinned hash outputs.
  This native canonical framing deliberately differs from the IIP-67 EVM ABI.
  Because two distinct colliding inputs are objective mathematical evidence
  against the hash construction itself, Mode 2 is **`SCHEME_WIDE`**: in addition
  to settling the encumbered bucket, a valid reveal sets
  `schemeHistoricalBreak = true`, freezes scheme-wide eligible exposure,
  disqualifies `schemeId` from graduation, and invokes the §6 `SCHEME_WIDE`
  quarantine transition (subject to the per-role surviving `TIER_2_ANCHOR`
  floor).
* **Mode 3 (Bucket-seeded second preimage, `VAULT_LOCAL`):** Raw proof length
  `1..4096`, different from the bucket's retained creator-supplied seed, with
  successful pinned hash output equal to the stored target. Equality/distinctness
  is over exact bytes, not text normalization. Consistent with IIP-67 Draft 5,
  creator-seeded Mode 3 settles **ONLY** that bucket (`VAULT_LOCAL`) and does
  not by itself trigger `SCHEME_WIDE` canonical-preimage inference (authentic
  hash collisions qualify as `SCHEME_WIDE` via Mode 2 / IIP-67
  `proveHashCollision`, and anchor-derived canonical preimages qualify via
  IIP-67 `MODE_CANONICAL_PREIMAGE`).

COMMIT requires OPEN and height < L. Scan at most 16 live slots and prune entries
with `height > H+1440` before computing capacity and bond. An expired bond is
slashed using exact integer arithmetic matching IIP-67's Anti-Sybil burn split:
`burn = floor(bond / 2)` (`50%`) is transferred irrecoverably to
`CONSTITUTIONAL_BURN_SINK = 0x000000000000000000000000000000000000dEaD`,
`sweeper = floor(bond / 10)` (`10%`) is credited to the permissionless sweeper,
and `supplement = bond - burn - sweeper` (`40%`) is added to `B_supp` (so
`burn + supplement + sweeper == bond` with zero dust loss). Because creators
and attackers cannot recover the `50%` burn sink on `CLOSE`, self-rebated
queue-saturation spam is deterred (Anti-Sybil / griefing-deterrence
irrecoverable burn). Require no other live commitment by that claimant, k<16,
exact paid bond `10^20*(k+1)^2`, and a 32-byte commitment. Allocate the lowest
free physical slot and a monotonic logical commitId; store the exact payment.
Reject duplicate or under/overpaid deposits. Failure reverts pruning too; a
standalone PRUNE can always persist cleanup independently.

REVEAL requires OPEN, matching claimant/commitId, exact commitment and
`H+24 <= height <= H+1440`. Validate the witness before mutation. Any mature valid
claim may win; unrelated earlier commitments do not impose FIFO. Invalid reveals
leave bonds and slots unchanged. Quarantine does not reject existing challenges.

On success, in one snapshot:

1. Prune expired losing commitments, adding their supplements before the award.
2. Refund the exact winning bond and every live losing bond to pull credits.
3. Clear every slot and the live bitmap.
4. Move P plus supplements to winner escrow; set P and supplement to zero.
5. Set `WON`, `winner` and per-bucket break telemetry; terminate **this
   bucket's** exposure interval at `breakHeight`. Remove `P`'s vote contribution
   using the native staking vote-delta function. Keep owner reward balance `R`
   and its normal voting treatment.
6. **Apply break-scope rule (anti-griefing isolation):**
   * If `mode` is **`VAULT_LOCAL`** (Mode 1 `MODE_SIG_EUF_CMA` or bucket-seeded
     Mode 3): perform **NO** scheme-wide transition — MUST NOT quarantine
     `schemeId`, MUST NOT set `schemeHistoricalBreak`, and MUST NOT disqualify
     `schemeId` or unrelated promotion candidates.
   * If `mode` is **`SCHEME_WIDE`** (Mode 2 `MODE_HASH_COLLISION`): atomically
     set `schemeHistoricalBreak = true`, freeze scheme-wide eligible exposure,
     cancel any pending promotion of `schemeId`, and execute the §6
     `SCHEME_WIDE` quarantine transition subject to the **per-role surviving
     `TIER_2_ANCHOR` floor** (emitting `CriticalAnchorBreakAlert` without
     halting or reverting valid bucket settlement if any covered anchor role
     would lack an active unbroken surviving `TIER_2_ANCHOR`).

RELEASE requires WON, height >= L and no slots. Anyone may invoke it, but it
credits only the recorded winner and transitions to PAID exactly once. It does
not require creator or guard approval. Principal never reaches spendable credit
before L, including when winner and creator are identical or colluding.

CLOSE requires OPEN, height >= L and bucket authority. Prune expired entries;
reject if any remain. Credit supplement to the owner, clear supplement, set
CLOSED, and leave P staked. No new commitment at/after L is allowed. A commitment
at L-1 may reveal through L+1439; at L+1440 all unresolved entries are expired
and one bounded close can finish. Inclusion and chain progress remain necessary.

Deposits to an OPEN bucket increase P and inherit the same lock and challenge.
Deposit interfaces MUST disclose that consequence. Deposits to a terminal
attachment are rejected until a fresh attachment or an explicit ordinary-bucket
reset; this version provides reattachment but no reset action. IIP-59 reward
allocations increase R, not P, including allocations compounded in the bucket.
An owner may collect R under ordinary guard authorization without touching P.
Reward allocation and vote weighting use the existing IIP-59 rules, not a new
fixed interest rate. At an award, reward settlement for the preceding interval
occurs before the P debit; future intervals exclude that P. Existing earned
rewards are never confiscated as bounty principal.

Let `D` be cumulative funded inflows (principal, deposits, posted claim bonds,
and funded IIP-59 reward allocations), `P` and `R` live staking balances, `U`
unresolved live bonds, `B_supp` live bounty supplements (`40%` of expired
bonds), `E` locked winner escrows, `Burn` cumulative irrecoverable burns sent to
`CONSTITUTIONAL_BURN_SINK` (`0x000000000000000000000000000000000000dEaD`, `50%`
of expired bonds), `C` outstanding pull credits (refunded bonds, `10%` sweeper
rewards, owner-closed `B_supp` credits), and `Paid` completed payouts (`RELEASE`
awards and withdrawn pull credits). At every transition:

```
D = P + R + U + B_supp + E + Burn + C + Paid
```

Credits and `Burn` are explicitly tracked; `Burn` transfers leave live bucket
balances permanently to `0x000000000000000000000000000000000000dEaD` and are
never recycled to `B_supp`, `C`, or `P`. Gas fees belong to the existing fee
ledger, outside this equation. Production transfers MUST debit the payer/reward
pool in the same snapshot that credits this ledger. Failed actions revert all
protocol state, while the outer transaction retains existing gas/nonce semantics.

## 5. BunkerGuard, staking and recovery precedence

BunkerGuard authenticates owner intent. BountyGuard determines whether that
intent may dispose of pledged principal. Both predicates MUST hold. Valid
BunkerGuard signatures, quarantine, owner recovery and administrative paths
cannot cancel an `OPEN` or `WON` BountyGuard. These base encumbrance rules
activate immediately against **IIP-65 Stage 1 `BucketGuard`** (`ActionCore`
`59–60`, `_bucketGuard = 9`) and reject blocked staking mutations with
`ErrBountyEncumbered` (`237`).

| Operation | While OPEN or WON |
|---|---|
| UNSTAKE, WITHDRAW, TRANSFER, `CancelAndTransfer`, clear guard, migration, split/merge | Reject (`ErrBountyEncumbered`, `237`) |
| Candidate activation or endorsement | Reject structurally, as in IIP-65 |
| CHANGE_CANDIDATE | Allow only under existing owner/guard authority; preserve amounts and bounty |
| RESTAKE | Allow only while staked and without reducing existing maturity; preserve bounty |
| ROTATE / `CancelAndRotateOwner` | Allow with IIP-65 new-key / pending-cancel acceptance and generation increment; preserve bounty, P, R, escrow, commitments, and lock L |
| Funded rewards / reward claim | Preserve normal authorization; affect R only |
| Deposit | OPEN only, adds pledged principal |
| Bounty reveal / release | Apply Section 4, without an owner veto |

Every staking mutation path MUST call a shared encumbrance predicate, including
paths added by future forks. A capability authorizing a bounty award is scoped
to the exact bucket, serial and verified claim, and cannot be a generic bypass
flag. The reward split must apply to auto-compounding and candidate aggregate
vote deltas, not merely to the public query facade.

**Optional Co-Custody / Class B recovery composition profile (IIP-65 Draft 6).**
The remainder of this section applies if and when IIP-65 Draft 6 Class B delayed
recovery (and IIP-64 `Type 0x05` / `0x64000B` sponsor decoupling) is active on
Mainnet; it is **not** a prerequisite for activating IIP-68 on IIP-65 Stage 1
`BucketGuard`, and IIP-65 Class A co-custody vaults (`ActionCore` `66–75`) are
never required for IIP-68:

INITIATE MUST snapshot request ID, owner, generation, authorization-guard scheme
and its `quarantineEpoch`; set `startedAt` to the consensus block timestamp and
`expiresAt = startedAt + 7,776,000` consensus seconds using checked arithmetic.
`recoveryReady` means that timestamp, never `requestHeight + 3,110,400`. Use
monotonic consensus timestamps, not host clocks. An outstanding request MUST NOT
be overwritten, renewed, shortened or extended; its timer and the bounty's
height lock L are independent.

Class A cancellation MUST always fail. Class B cancellation is permitted only
before `expiresAt`, with the current eligible anchor signature bound to the
exact request ID, generation and guard nonce, with `irrevocable=false`, and with
the current authorization-guard `quarantineEpoch` equal to the snapshotted
value. A request initiated under quarantine MUST be irrevocable. Any subsequent
quarantine MUST permanently disable guard cancellation for that request, even if
a later profile restores eligibility. Owner cancellation and owner-transfer
cancellation MUST NOT be supported. Pending-request mutation freezes MUST
prevent transfer, rotation, nonce churn or other ordinary mutations from
indirectly cancelling or delaying recovery. Quarantine of the bounty challenge
scheme alone does not quarantine the authorization guard.

At `timestamp >= expiresAt`, cancellation MUST fail. Recovery MUST satisfy the
owning IIP-65 recovery finalization predicate and MUST NOT bypass BountyGuard encumbrance:
an OPEN bounty can close only at `height >= L` after bounded pruning leaves no
live commitments; a WON bounty cannot be recovery-closed and requires RELEASE to
PAID at or after L. Recovery MUST preserve winner escrow, ordinary maturity and
native withdrawal-delay rules. Repeated or failed requests MUST NOT reset the
timer or quarantine history.

**Wartime `W-02` cancel-loop defense (`CancelAndRotateOwner` &
`POST_CANCEL_COOLDOWN = 86,400` s):** Because `OPEN`/`WON` BountyGuard forbids
transfer, IIP-65 `CancelAndTransfer` MUST fail atomically while a bounty is
`OPEN` or `WON`. To defeat alternating `INITIATE`/`CANCEL` liveness griefing by
a compromised `secp256k1` owner, a healthy `SLH-DSA Guard` (`TIER_2_ANCHOR` at
execution position, `blockTimestamp < expiresAt`, `irrevocable == false`, and
`currentQuarantineEpoch == pending.quarantineEpoch`) MAY execute atomic
**`CancelAndRotateOwner`** in a single snapshot: after checking all shared
encumbrance predicates, it clears `pending`, rotates `owner` to a clean `PQ_ONLY`
or unexposed cold address (optionally updating guard / opt-in recovery policy),
and increments `guardNonce` and `generation` once—without permitting principal
transfer, unstake, or withdrawal while `OPEN` or `WON`, and preserving the
bounty's `serial`, `challengeData`, pledged principal `P`, rewards `R`, winner
escrow `E`, live commitments, and `lockUntilBlock` (`L`). Furthermore, every
successful healthy `GuardUnbindCancel` or `CancelAndRotateOwner` MUST persist
`POST_CANCEL_COOLDOWN = 86,400` consensus seconds (`cooldownUntil = blockTimestamp
+ 86,400` via checked timestamp arithmetic, retained across rotations,
transfers, and tombstones); non-quarantine `INITIATE` MUST reject before
`cooldownUntil`. If the authorization guard's execution-time tier in
`CipherRegistry` (`0x670001`) is `TIER_3_QUARANTINED`, `INITIATE` bypasses
`POST_CANCEL_COOLDOWN` and opt-out unconditionally and sets `irrevocable = true`.

When an OPEN bounty closes at `height >= L` (with zero live commitments after
bounded pruning) and recovery finalizes, the owner MAY initiate ordinary
unstaking subject to maturity, and withdraw only after the native withdrawal
delay (mapping the executable profile's 103,680-block delay to the chain's
canonical staking delay rules rather than introducing a second inconsistent
clock). Recovery may disable auto-stake for that authorized exit. Because WON
cannot be recovery-closed and RELEASE moves it to PAID at/after L, its award
always belongs to the winner; owner recovery can affect only residual owner
balances and never recovers winner escrow.

This conjunctive rule covers the case where the `7,776,000`-second timer expires
before `L`, and the case where `L` expires with valid commitments outstanding.
A quarantined authorization guard uses IIP-65's delayed recovery route;
quarantine of the challenge scheme alone is not permission to disable a healthy
BunkerGuard or accelerate recovery. Last-anchor availability globally does not
prove any particular owner possesses its recovery key.

## 6. Lifecycle, quarantine, per-role anchor floor, and exposure

Scheme identity is immutable across `TIER_0_SHADOW`, `TIER_1_COMBINER`,
`TIER_2_ACTIVE` / `TIER_2_ANCHOR` and terminal `TIER_3_QUARANTINED`. A different
verifier requires a new ID and a fresh attachment. Existing bounties MUST keep
their pinned verifier executable as evidence, including new commits before `L`
and reveals after quarantine; tier checks govern new exposure, not old
entitlements. Code availability persists until all references and historical
replay needs end.

**Break-scope isolation (`VAULT_LOCAL` vs `SCHEME_WIDE`).**

* **`VAULT_LOCAL` breaks** (bucket-specific `MODE_SIG_EUF_CMA` signature breaks
  on a BountyGuard bucket's target public key, and creator-seeded Mode 3) settle
  **ONLY** that encumbered bucket (§4). They **MUST NOT** trigger global
  `schemeId` quarantine (`TIER_3_QUARANTINED`), **MUST NOT** set
  `schemeHistoricalBreak`, and **MUST NOT** disqualify `schemeId` or unrelated
  promotion candidates. This eliminates 1-bucket self-break promotion griefing.
* **`SCHEME_WIDE` quarantine transitions** occur **ONLY** via:
  1. **Objective mathematical `SCHEME_WIDE` evidence:** canonical hash collision
     (Mode 2 `MODE_HASH_COLLISION` or IIP-67 `proveHashCollision`), canonical
     anchor-derived preimage (IIP-67 `MODE_CANONICAL_PREIMAGE`), or **`>= 8`
     distinct delegate cohort canary breaks** (IIP-67 `revealCanaryBreak`); OR
  2. **Emergency advisory quarantine** authorized by **`17..24`** distinct
     active epoch delegates over IIP-66 Draft 4 §6.1's authenticated committee
     snapshot.

**Authenticated degraded-committee snapshot (`17 <= activeCount <= 24`) and
IIP-66 §6.1 quarantine binding.** IoTeX Roll-DPoS elects **36 consensus
delegates**, rotating up to **24 active block-producing seats** per epoch with a
fixed BFT quorum of **17**. Before each epoch's first transaction, install
IIP-66 Draft 4 §6.1's authenticated epoch-start committee snapshot committing to
`validatorSetHash` (`IoTeX-IIP66-EpochValidatorSet-v1`) with
**`17 <= activeCount <= 24`** active unrevoked PQ-authorized seats (tolerating
degraded committees without ever shrinking quorum below 17). Emergency advisory
quarantine consumes the shared `CipherRegistry` (`0x670001`) contract and
verifies IIP-66 §6.1's nine-field `IoTeX-IIP67-Quarantine-v3` SHA-256 digest:

```text
D = SHA256("IoTeX-IIP67-Quarantine-v3"
    || uint64_be(evmChainId) || bytes20(CIPHER_REGISTRY_ADDR)
    || uint16_be(schemeId) || bytes32(codeHash)
    || uint64_be(epoch) || bytes32(validatorSetHash)
    || uint64_be(quarantineNonce) || uint64_be(deadlineBlock)
    || bytes32(reasonHash))
```

At and after `QConDualHeight` (IIP-66 Stage B+), advisory quarantine requires at
least **17** distinct active members of the `17 <= activeCount <= 24` snapshot
signing `D` with pure FIPS 205 `SLH-DSA-SHA2-192s` (`0x0012`) using their
snapshot-pinned `consensusSubRootPK` (or an explicitly enrolled dedicated
`quarantineAuthKey`) and the exact 22-byte ASCII context
`IoTeX-PQ-Quarantine-v1` (rejecting cold-root substitutions, XMSS leaf
signatures, and transitional `0x0000` keys). Strictly before `QConDualHeight`,
the snapshot uses IIP-66 §6.1's transitional `0x0000` EIP-191 profile, which is
retired without fallback at `QConDualHeight`. Verify current `epoch`,
`validatorSetHash`, `deadlineBlock`, and per-scheme `quarantineNonce` before any
mutation; reject duplicates, nonmembers, currently revoked or quarantined keys,
stale epochs even when the same delegates are reelected, and repeated
quarantines. Increment `quarantineNonce` atomically on success.

**Per-role surviving `TIER_2_ANCHOR` floor.** Every `SCHEME_WIDE` quarantine
transition MUST enforce the surviving `TIER_2_ANCHOR` floor **independently
across each covered IIP-66 anchor role** (harmonized with IIP-66 Draft 4 §2 and
IIP-67 Draft 5):

1. **`ConsensusVote`** (`ROLE_CONSENSUS_VOTE`, initially `0x0030`
   `XMSS-SHA2_16_192`): requires an active, unbroken surviving `TIER_2_ANCHOR`
   (e.g., `0x0032` `XMSS-SHAKE256_16_192`) with at least `17` distinct active
   members of the current `17..24` epoch committee holding valid backup
   `SubtreeCert`s under that surviving anchor.
2. **`SubRootAndCheckpoint`** (`ROLE_SUBROOT_CHECKPOINT_P2P`, initially `0x0012`
   `SLH-DSA-SHA2-192s`): requires an active, unbroken surviving `TIER_2_ANCHOR`
   (e.g., `0x0022` `SLH-DSA-SHAKE-192s`) with at least `17` distinct active
   members of the current `17..24` epoch committee holding pre-authorized backup
   online keys for that role.
3. **`ColdRoot`** (`ROLE_COLD_ROOT`, initially `0x0012` `SLH-DSA-SHA2-192s`):
   requires at least one active, unbroken surviving `TIER_2_ANCHOR` authorized
   for cold-root custody operations.

A scheduled future anchor does not count.

* **Advisory quarantine:** MUST reject the transition if quarantining `schemeId`
  would leave any covered anchor role (`ConsensusVote`, `SubRootAndCheckpoint`,
  or `ColdRoot`) without an active unbroken surviving `TIER_2_ANCHOR`.
* **Objective mathematical `SCHEME_WIDE` break evidence** (canonical hash
  collision, canonical preimage, or `>= 8` cohort canary breaks): if
  quarantining `schemeId` would leave any covered anchor role (`ConsensusVote`,
  `SubRootAndCheckpoint`, or `ColdRoot`) without an active unbroken surviving
  `TIER_2_ANCHOR`, execution **MUST NOT halt the chain** and **MUST NOT revert**
  valid break evidence, bucket escrow settlement, or `schemeHistoricalBreak =
  true`. Instead, retain `schemeId`'s active tier for liveness, cancel any
  pending promotion of `schemeId`, freeze eligible exposure, and emit
  **`CriticalAnchorBreakAlert`** (identifying `schemeId`, affected anchor
  role(s), evidence identity, and block height).

Surviving-anchor rotation is one-way as specified by IIP-67; a companion
(`TIER_1_COMBINER`) can never remove its anchor.

**Eligible real-value IOTX-day exposure.** Each qualified Mainnet BountyGuard
bucket contributes genuine real-value **IOTX-day exposure** over its half-open
interval `[openedAt, min(currentHeight, L, bucketBreakHeight, schemeBreakHeight,
quarantineHeight)]`. For scheme-wide canary duration, overlapping bucket
intervals count once; deposits increase pledged principal `P` (accruing
principal-weighted IOTX-days) without creating a new clock interval. A
`VAULT_LOCAL` break terminates ONLY that bucket's own interval at
`bucketBreakHeight` and does **not** set `schemeHistoricalBreak` or invalidate
unbroken buckets or graduation eligibility for `schemeId`. Only a `SCHEME_WIDE`
break sets `schemeHistoricalBreak = true`, freezes all scheme-wide eligible
exposure at `schemeBreakHeight`, and permanently disqualifies `schemeId` from
graduation. Maintain persistent interval-union summaries and
`schemeHistoricalBreak` flags across detach and bucket deletion. New tiers
require audit and governance as well as IIP-67's `6,220,800`-block minimum
canary exposure. Mainnet soak and authorization-consumer admission remain
separate governance decisions. Elapsed unbroken time is not a cryptographic
soundness proof.

## 7. Native integration and read interfaces

These Go signatures define required typed boundaries, not a completed client
implementation. `Amount` is checked uint256; `Hash` bytes32; `Address` bytes20;
`Context` contains canonical height, authenticated epoch and block gas meter.
`Snapshot` includes staking, reward, bounty and credit namespaces.

```go
type Amount [32]byte
type Hash [32]byte
type Address [20]byte
type VerifiedOwnerGrant struct {
    Bucket, Generation, Nonce uint64
    ActionHash Hash
}
type VerifiedBountyDebit struct {
    Bucket, Serial, CommitID uint64
    Principal Amount
    Winner Address
}
type BountyProtocol interface {
    Attach(ctx Context, tx AttachBountyGuard, state Snapshot) (Receipt, error)
    Claim(ctx Context, tx GuardedBountyClaim, state Snapshot) (Receipt, error)
    CheckMutation(ctx Context, bucket uint64, op StakingOp) error
    ApplyAward(ctx Context, grant VerifiedBountyDebit, state Snapshot) error
    ReadBounty(ctx Context, bucket uint64) (BountyRecord, error)
    ReadSlots(ctx Context, bucket uint64) ([]BountySlot, error) // <=16
}
type PinnedVerifier interface {
    Verify(codeHash Hash, abi uint32, input []byte, gas uint64) (success bool, valid bool, used uint64)
}
```

Only the validated reveal handler may construct `VerifiedBountyDebit`; do not
export a constructor accepting unchecked caller data. State rollback and vote
updates MUST occur in the same snapshot. Purge IIP-65 guard/tombstone and native
bucket records on final withdrawal, retaining only necessary bounty history and
non-reusable index allocation.

The following Solidity read interface is normative at BountyVaultRegistry after
activation. No write method bypasses native staking. It adds selectors and does
not alter IIP-67 vault selectors. Empty bucket returns `exists=false`, zero
fields and empty arrays. Historical reads use the caller's selected block state.

```solidity
interface IIIP68BountyBuckets {
    struct View {
        bool exists;
        uint64 serial;
        uint16 schemeId;
        bytes32 codeHash;
        uint8 mode;
        uint8 state;
        uint64 openedAt;
        uint64 lockUntilBlock;
        uint256 principal;
        uint256 rewards;
        uint256 supplement;
        uint256 escrow;
        address winner;
        uint16 liveSlots;
    }
    struct Slot {
        uint64 commitId;
        address claimant;
        bytes32 commitment;
        uint64 committedAt;
        uint256 bondPaid;
    }
    function bountyBucket(uint64 bucket) external view returns (View memory);
    function bountySlots(uint64 bucket) external view returns (Slot[] memory);
    function bountyCredit(address beneficiary) external view returns (uint256);
    function bountyChallenge(uint64 bucket) external view
        returns (bytes memory challengeData, uint32 abiVersion, bytes32 parametersHash);
}
```

Emit native/EVM-compatible logs for `Reserved`, `Attached`, `Committed`, `Pruned`
(including `supplementDelta`, `burnedAmount` to `CONSTITUTIONAL_BURN_SINK`, and
`sweeperReward`), `AwardEscrowed`, `AwardReleased`, and `Closed` with bucket,
serial, scheme and relevant claimant/amount/height. When a `SCHEME_WIDE` break
targets a scheme whose quarantine would violate the per-role surviving
`TIER_2_ANCHOR` floor across `ConsensusVote`, `SubRootAndCheckpoint`, or
`ColdRoot`, emit `CriticalAnchorBreakAlert` (with `schemeId`, affected role(s),
evidence identity, and block height) without halting execution; a `VAULT_LOCAL`
break emits only bucket-scoped `AwardEscrowed` and no scheme-level quarantine
event. Events are observability; authenticated state is authority. Credits use a
beneficiary-authenticated withdrawal route or direct native credit; a caller
never supplies a replacement beneficiary to RELEASE.

## 8. Resource bounds and deterministic execution

All native actions charge `10,000 + 100*canonicalPayloadBytes` intrinsic gas,
plus IIP-65's 150,000 per guard verification, plus 2,000 per live-slot inspection
and 10,000 per resolved-slot write. Attachment charge additionally includes
20,000 per persistent record written. Reserve/attach body including auth and
self-test bytes is capped at 65,536 bytes; claim body at 34,000. The key/proof
lengths must fit the registered ABI; the aggregate sandbox frame limit may reject
a scheme whose nominal signature does not fit. Native IIP-65 signatures use
their own path and size limits, not the RV64IM frame.

A prune scans at most 16 slots (32,000 scan gas); a terminal reveal may perform
one prune pass and one refund pass, at most 32 inspections total, 16 resolutions
and a constant number of ledger writes. Charge both passes. No handler scans
historical commitments or all buckets. Live slot storage is bounded by 16 times
160 bytes including encoding allowance; record plus challenge <=8,192 bytes;
reservation <=128 bytes. Code is shared by immutable scheme ID, not duplicated
per bucket. Historical telemetry grows with attachments and belongs in indexed
history/interval summaries, not the bounded live cleanup array.

RV64IM adopts IIP-67's deterministic gas schedule: 2,500 invocation gas plus full 4 MiB memory
initialization at one gas per 32 bytes, plus ceil((code+frame)/32) copy gas;
ordinary attempted instructions cost 1, loads/stores 2, DIV/REM families 8.
Use fresh zeroed memory, read-only executable code, read-only framed input,
non-executable writable data, aligned accesses and deterministic integer semantics.
Trap, illegal opcode, malformed output or exhaustion fails closed (`ErrBountyVerifierFailed`, `245`). Native
acceleration of a module must reproduce sandbox gas and results exactly.

Reserve each call's cap from the aggregate block sandbox meter and refund unused
gas. Creation's four signature calls or three hash calls count separately and
can fail if they do not fit the remaining aggregate budget. No host timeout is a
consensus rule. Before activation, benchmark the complete handler on supported
ARM64 and AMD64 profiles and fit IIP-67's one-second aggregate sandbox budget;
otherwise reduce versioned limits before activation. These proposed prices are
bounds for this candidate, not measured production calibration.

## 9. Concrete conformance vectors

The Python model uses Rau and the exact Section 4 native transcript. Its toy
signature scheme codeHash is SHA256(`"sig" || 0100`), schemeId=256, bucket=7,
serial=1, mode=1, challengeData=`6b6579`, claimant=`22` repeated 20 times,
salt=`44` repeated 32 times, registry=0x670002 left-padded to 20 bytes.

```
Mainnet target:
ccd30d970921ce0c0783a86b3defab46da8dd8f1a27a7074a58104280ea2e888
Toy proof = SHA256(challengeData || target)
Mainnet commitment:
1c2aeb417350d3ed4688fc4065f0d917dc5e5b130b050327c66da52ae4c2429c
```

These are framing vectors, not secure signature vectors. For a deliberately
weak toy hash `sum(bytes) mod 256`, padded to 32 bytes, collision proof
`00000002 6162 00000002 6261` succeeds; a trailing zero rejects. With seed `6162`,
raw second-preimage `6261` succeeds and identical `6162` rejects.

| Transition vector | Required result |
|---|---|
| H+23 / H+24 / H+1440 / H+1441 reveal | reject / accept / accept / reject |
| Prune at H+1440 / H+1441 | retain / slash |
| Bonds for k=0,1,15 | 100, 400, 25,600 IOTX |
| Sixteen slots total | 149,600 IOTX; seventeenth rejects |
| All sixteen expire | 74,800 burn (`0x...dEaD`), 59,840 supplement, 14,960 cleaner credit; capacity reusable |
| Creator wins with P=10,000 before L | P in escrow, bond refundable, early release rejects |
| Claim at L-1, close at L | close rejects; reveal allowed through L+1439 |
| No resolution by L+1440 | bounded pruning and close succeeds |
| Recovery timer elapsed (`timestamp >= expiresAt`) but height<L | recovery close/unstake/withdraw reject |
| Recovery timer elapsed, height>=L, live commit | recovery close/unstake reject |
| `CancelAndTransfer` while `OPEN` or `WON` | reject atomically; preserve pending and counters |
| `CancelAndRotateOwner` while `OPEN` or `WON` | succeed; clear pending, rotate owner, set `86,400`s cooldown, preserve P/R/E/L |
| Non-quarantine `INITIATE` before / at `86,400`s cooldown (`TIER_3_QUARANTINED` anytime) | reject / accept (quarantine bypasses cooldown with `irrevocable=true`) |
| 17 old-epoch signatures, same identities reelected | reject |
| `VAULT_LOCAL` Mode 1 (`MODE_SIG_EUF_CMA`) bucket break | settle ONLY that bucket into escrow until `L`; MUST NOT quarantine `schemeId`, set `schemeHistoricalBreak`, or disqualify unrelated promotion candidates |
| `SCHEME_WIDE` break (Mode 2 collision / canonical preimage / `>= 8` cohort canaries) with surviving per-role `TIER_2_ANCHOR` | settle bucket/evidence, set `schemeHistoricalBreak = true`, cancel pending promotion, transition `schemeId` to `TIER_3_QUARANTINED` |
| `SCHEME_WIDE` break when any covered anchor role (`ConsensusVote`, `SubRootAndCheckpoint`, `ColdRoot`) lacks an active unbroken surviving `TIER_2_ANCHOR` | settle bucket/evidence, set `schemeHistoricalBreak = true`, cancel pending promotion, retain tier for liveness, emit `CriticalAnchorBreakAlert` without halting |
| Advisory quarantine with degraded committee (`17 <= activeCount <= 24`, rotated from 36 consensus delegates) | accept `>= 17` distinct active signatures over `IoTeX-IIP67-Quarantine-v3`; reject if any covered role lacks a surviving `TIER_2_ANCHOR` |
| Quarantine challenge after attachment | existing proof accepted; new attachment rejected (`ErrBountySchemeUnavailable`, `241`) |
| Blocked staking op (`UNSTAKE`/`TRANSFER`/`WITHDRAW`) while `OPEN` or `WON` | reject atomically (`ErrBountyEncumbered`, `237`) |
| Substitute either network ID | commitment mismatch (`ErrBountyRevealInvalid`, `243`) or local target verification failure |

## 10. Security considerations and executable scope

The release predicate, not claimant identity detection, prevents creator
self-claim early release. Paid live-slot saturation remains possible; pruning
eliminates stale-slot denial only. Censorship can prevent a timely reveal and
cause bond loss. There is no guarantee of first discovery or uncensorable
inclusion. Quarantine can stop new exposure but cannot confiscate an existing
award, replace its predicate, or make a still-open challenge unclaimable.

A consensus or verifier implementation defect can violate native settlement.
Audit qualification and sparse self-tests do not prove arbitrary code sound.
Boundary checks, deterministic gas, historical availability, nonce binding,
and atomic storage semantics are essential. Reward integration must not count
the same principal simultaneously in staking and escrow. A fork changing
staking weights must preserve P/R attribution and historical accounting.

The reference state-transition model `bounty_bucket_ref.py` implements the
composed transition and accounting model, with complete modeled action paths for attachment,
commit/reveal, cleanup, reward allocations, owner operations, delayed recovery
and lifecycle. Its cryptographic and host integration boundaries are explicit:
`Grant` is the trusted output of owner authentication, signer lists are verified
quarantine-signature capabilities, and finalized heights/committee installation
are consensus inputs. Production must verify signatures, block anchors, committee
roots and account funding; constructing these Python objects is not verification.
The fixture committee root hashes identity bytes and is not IIP-66 serialization.
The fixture `selftests` flag represents the successful bounded calls in Section 3;
it is not an executable soundness test. The model uses deliberately weak
signature/hash predicates rather than an RV64IM interpreter or SLH-DSA library.

Rewards are externally funded allocations, and voting uses unit weight to expose
P/R deltas; production duration multipliers and candidate distribution are
unchanged IIP-59 inputs. The model's RESTAKE payload is an absolute maturity
height and TRANSFER implements the clear-guard branch; production retains the
full IIP-65 duration, new-key proof-of-possession and recipient checks. Promotion
uses an authenticated exposure input, not a remote-proof verifier. These adapters
are prerequisites for client conformance; unit tests do not establish them.

Run the sibling test suite with `PYTHONDONTWRITEBYTECODE=1 python3 -B` and with
`PYTHONDONTWRITEBYTECODE=1 python3 -BO`. It uses unittest checks that survive
optimization and contains no external package dependency. The suite demonstrates
finite state-machine properties; it is not a cryptographic security proof.

## Informative Rollout Notes

*(Non-normative deployment guidance; rollout sequencing does not alter consensus
rules or fork-height prerequisites in §1.)*

BunkerNet (EVM ChainID `4691`) operates first as a zero-value, bridge-free
proving ground incentivized by external USD/USDC grants. Once IIP-65 Stage 1
`BucketGuard` (`ActionCore` `59–60`, `_bucketGuard = 9`), IIP-66 Draft 4
authenticated epoch snapshots (`17 <= activeCount <= 24`), and IIP-67 Draft 5
`CipherRegistry` / local verifiers pass their activation gates on Mainnet (EVM
ChainID `4689`), governance may schedule `BountyGuardHeight` to enable
real-collateral Mainnet staking-bucket bounties with fork-approved native
predicates immediately and general `RV64IM` (`0x67000C`) predicates upon Mainnet
IIP-67 sandbox activation. Because IIP-68 depends only on IIP-65 Stage 1
`BucketGuard` (and not on IIP-65 Class A co-custody vaults `ActionCore`
`66–75`), `BountyGuardHeight` may activate independently of the Class A vault
rollout schedule.

## Backwards compatibility and copyright

Before `BountyGuardHeight`, `ActionCore` tags `76–77`, `ReceiptStatus` codes
`239–245`, and `IIIP68BountyBuckets` read selectors are unavailable. Existing
buckets are unchanged until explicit attachment. Old IIP-65 envelopes and old
IIP-67 EVM transcripts retain their historical interpretation. No existing
scheme ID, commitment, lock or registry entry is silently migrated. The `iip68`
namespace (`'B'`, `'C'`, `'R'`), `ActionCore` oneof tags (`76 = attachBountyGuard`,
`77 = guardedBountyClaim`), and `ReceiptStatus` codes (`239–245`) are
normatively bound to IIP-66 Draft 4 §3.1's Unified Cross-IIP 64–68 Allocation
Table; resource calibration on target AMD64/ARM64 profiles remains an activation
release gate, not permission for clients to choose divergent rules.

Copyright and related rights waived via CC0.
