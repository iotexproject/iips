```
IIP: 66
Title: Pure-Hash Post-Quantum Roll-DPoS Consensus and Validator Control Plane
Author: Raullen Chai (@raullenchai)
Discussions-to: https://github.com/iotexproject/iips/pull/94
Status: Draft
Type: Standards Track
Category: Core
Created: 2026-12-03
Updated: 2026-12-07
Requires: 52, 59, 61, 64, 65, 67
```

## Simple Summary

This IIP protects candidate administration and Roll-DPoS signatures with
hash-based keys. A cold SLH-DSA root authorizes candidate changes. A separate,
proof-of-possession-verified SLH-DSA consensus sub-root certifies short-lived
XMSS signing trees and signs epoch checkpoints and peer certificates. XMSS
signatures carry the frequent consensus messages; stateless checkpoints permit
historical witness pruning.

The guard follows the immutable candidate identifier through ownership changes.
An ECDSA owner key alone cannot transfer a guarded candidate, change its
operator, deactivate it, or redirect locked rewards. Candidate-owned retired
self-stake exits under root authority via `OpReleaseSelfStake`, while
third-party endorsed buckets require explicit endorser PQ consent to be locked
and exit under the endorser's own PQ key. An on-chain `EmergencyElectionFreeze`
prevents unmigrated ECDSA stake from capturing delegate elections after an
assumption break, and degraded/checkpoint/restart recovery paths prevent
unrecoverable liveness halts. The upgrade is staged at three new fork heights;
existing historical validation remains unchanged.

## Abstract

IIP-65 protects eligible voter buckets. This IIP extends hash-based authorization
to candidate control and replaces classical consensus authentication. It defines
candidate actions and shared mutation checks, canonical signed transcripts,
subtree lifecycle rules, separate mint and round-proposal signatures, delayed
incremental-SMT epoch checkpoints, emergency election-weight freezing, bounded
committee/restart recovery, and authenticated validator connections.

The baseline inspected for this revision is public `iotexproject/iotex-core`
commit `cf4bdf2aa810623532b6e3c9e8f03bbdc488f415` (`v2.5.2-5-gcf4bdf2aa`),
alongside public `iotexproject/iotex-proto` branch `pqai` (`e2cdc50`) and
`iotexproject/go-p2p` (`/iotex-pqtls/1.0.0`).
The v2.5.2 / Zanzibar architecture registers `Candidate.BLSPubKey` under
IIP-52 Part 1 (Xingu / Zanzibar); `BlockHeader.Signature`, footer endorsements,
and `ConsensusVote` endorsements still use 65-byte secp256k1 signatures.
BLS registration is not BLS consensus. This proposal supersedes the unmerged
BLS consensus/header work in iotex-core PRs #4843, #4851, and #4857; the intended
mainnet path never introduces BLS12-381 consensus signatures.

The IoTeX 3.0 End-to-End Post-Quantum Roadmap's cold custody, dedicated consensus
authority, ephemeral signing, checkpoint, and hybrid transport architecture is
preserved. Draft 4 resolves Draft 3 review findings by eliminating
non-deterministic footer state writes, separating candidate-owned from
third-party endorsed self-stake rules, adding post-break election capture
protection (`EmergencyElectionFreeze`), replacing permanent liveness halts with
deterministic postponement/degraded-committee/fallback-checkpoint/`ResumeHorizonCertificate`
recovery, unifying `SMT-256` commitment and `(generation, subtreeSeq)` lifecycle
rules, aligning wire/storage tables across IIP-64 through IIP-68 and
`iotex-proto:pqai`, tightening P2P DoS ordering, and updating XMSS compression and
measured benchmark figures. This specification does not claim that full Draft 4
changes are already deployed on mainnet.

## Motivation

A compromise of candidate owner keys can bypass a profile-only guard by calling
`CandidateTransferOwnership`. A compromise of operator signing keys can forge
consensus votes regardless of voter bucket protection. Both surfaces need
protection, with enforcement below the individual action handlers.

Roll-DPoS also permits a different delegate to re-propose a locked block. The
block's original hash must survive that change of proposer. A single signature
serving both block minting and round proposal cannot express this correctly.

Furthermore, under a "bind before owner-key compromise" migration model,
unmigrated ECDSA stake remains vulnerable after a break; without an immediate
committee-triggered freeze on post-break election re-points, compromised
unmigrated stake could capture the committee within a single 1-hour epoch and
subvert migrated users' consensus and `IIP-67` governance protections. Likewise,
every consensus liveness rule must fail safely without deadlocking recovery.

## Specification

The key words MUST, MUST NOT, SHOULD, and MAY are interpreted as in RFC 2119.
All new rules are fork-gated. `ParamsV1` denotes the parameters in this revision;
changes require a new version and preserve historical replay.

### 1. Activation, prerequisites, and code boundaries

`QConGuardHeight < QConDualHeight < QConPureHeight` are governance-assigned new
fork heights, not changes to existing named forks. Dual and Pure heights MUST
be epoch boundaries. Before activation, the implementation MUST pass the release
gates in §11 and demonstrate ready committee margin on-chain. Insufficient
eligible candidates MUST NOT cause a fallback to unguarded delegates. Calendar
rollout targets appear only in the non-normative *Informative Rollout Notes*
section below and are not consensus rules.

| Stage | Rules and exact per-stage cross-IIP prerequisites |
|---|---|
| A: `QConGuardHeight` | Enable candidate guards, guarded operations (including `OpReleaseSelfStake`), subtree certificate registration, and the shared mutation layer. Classical consensus remains unchanged. **Prerequisites:** `IIP-64` algorithm IDs (`0x0012`, `0x0022`, `0x0030`, `0x0032`); `IIP-65` canonical protobuf/ABI rules (§4), shared `ReceiptStatus` codes (`216–221`), protocol-address exclusion set (§6), and `BucketGuard` checks for third-party endorsed buckets (§3.2). `IIP-67` `CipherRegistry` (`0x670001`) is NOT required at Stage A unless already active on-chain. |
| B: `QConDualHeight` | Require strict `ECDSA ∧ XMSS` (**AND** logic, never `OR` or single-leg fallback) for headers, proposals, and votes. Enable deterministic `SubmitEpochCheckpoint` (`ActionCore = 63`), incremental `SMT-256` state commitments, `EmergencyElectionFreeze` (`ActionCore = 64`), and `/iotex-pqtls/1.0.0` transport. Prioritize QCon-ready candidates in `Proposers` / `Delegates` (with active guard, non-empty PoP-verified `consensusSubRootPK`, and usable cert/anchor) in addition to existing `IIP-61` eligibility. **Prerequisites:** All Stage A prerequisites, plus `IIP-67` §6.1 epoch-start snapshot contract (installing `IoTeX-IIP66-EpochValidatorSet-v1` with `0x0012` at and after `QConDualHeight` and consulting `CipherRegistry` `0x670001` historical parent-state tiers wherever `IIP-67` is deployed; if `IIP-67` is not yet deployed at `QConDualHeight`, `ParamsV1` enforces active anchors `{0x0012, 0x0030}` directly until `CipherRegistry` activates). |
| C: `QConPureHeight` | Require PQ headers, votes, and proposals exclusively; reject classical header/vote/proposal fields. Retire `Candidate.BLSPubKey` registration and `EnforceBLSPoP` requirements; retain all existing proto/state fields and historical validation. Require new `CandidateRegister` to atomically bind a guard (§3.2). **Prerequisites:** All Stage B prerequisites, plus live `IIP-67` `CipherRegistry` (`0x670001`) for forkless anchor quarantine/rotation (`0x0022`/`0x0032`), and `IIP-64 §6.2` emergency coordination compatibility (`EmergencyElectionFreeze` bridges post-break epochs until `IIP-64 §6.2` account holds activate). |

**Activation readiness and deterministic postponement.** On IoTeX mainnet,
Roll-DPoS elects **36 consensus delegates** (`NumCandidateDelegates = 36`), from
which **24 active block producers** (`NumDelegates = 24`) are rotated each epoch
with a fixed BFT quorum of **17 of 24**. At each Dual/Pure activation boundary
`H_sched`, the parent-state elected consensus pool MUST contain at least 24
distinct QCon-ready candidates (with valid sub-root PoP, usable active
`SubtreeCert`s covering that epoch, and unquarantined anchor algorithms) so that
the 24 active epoch block-producing seats are fully populated. Quorum remains
fixed at 17; filtering MUST NOT shrink its denominator below 17.
If fewer than 24 ready candidates exist at `H_sched` (including if a candidate
revokes, enters `IIP-61` exit, or is quarantined right before the boundary),
**activation MUST deterministically postpone to the next epoch boundary
`H_sched + k * EpochLength` at which at least 24 ready candidates exist** in the
parent poll snapshot; the chain continues cleanly in the prior stage until then
and MUST NEVER silently fall back to unguarded delegates. Governance SHOULD
NOT assign `QConDualHeight` or `QConPureHeight` until **all 36 consensus
delegates** (or at least **28–36 ready candidates**, providing comfortable
rotation headroom above the 24 active epoch seats) are bound and verified
on-chain. `IIP-61` scheduled exits MUST be applied before checking the next
committee; `lastExitEpoch` and `REQUEST`/`CONFIRM` timing MUST retain their
existing meanings. A guard MUST NOT accelerate an exit or keep an exited
delegate eligible.

**Post-activation degraded committee (`17..24` active epoch seats).** Once Stage B or
Stage C is active, subsequent epochs tolerate a partially ready or degraded
committee whenever at least **17** and at most **24** active committee seats
(`17 <= activeCount <= 24`) hold valid PQ consensus authority (valid guard,
unquarantined non-empty `consensusSubRootPK`, and usable `SubtreeCert` / anchor).
Quorum remains strictly **17** distinct active valid PQ seats (never reduced
below 17). Poll filtering (`CalculateCandidatesByHeight`) MUST prioritize
QCon-ready candidates ahead of unready candidates in vote-score order so up to 7
revocations, exits, or quarantines do not stall consensus. Seats without a valid
PQ consensus key MUST NOT propose, mint, or vote at Stage B/C (their slots time
out cleanly to the next round); `EpochFinalityCheckpoint`, `EmergencyElectionFreeze`,
`ResumeHorizonCertificate`, and `IIP-67` §6.1 `quarantineScheme` all accept
`17..24` valid seats with quorum `>= 17`.

`Candidate.GetIdentifier().Bytes()` is `candidateID(20)`. In
`action/protocol/staking/candidate.go`, a legacy candidate without `Identifier`
returns its owner. `handler_candidate_transfer_ownership.go` freezes that
original owner into `Identifier` before changing `Owner`. After Upernavik
(`!CandidateIdentifiedByOwner`), `state.CandidateNamespace` keys and
`state.Candidate.Identity` use this identifier. Guard keys MUST use the same
identifier, never the mutable owner, operator, reward address, or candidate name.
Binding a legacy candidate MUST freeze its effective identifier in the same
snapshot; it MUST NOT change the identifier's value.

`Header.HashHeaderCore()`, `Header.HashHeader()`, and `Block.HashBlock()` retain
`hash.Hash256b`, BLAKE2b-256. BLAKE2b is a ChaCha-derived ARX construction with
no algebraic ring/group assumption; this does not mean it has no mathematical
structure or makes it immune to cryptanalysis. IIP-66 domains and certificate
IDs use SHA-256, and acceptance call hashes use SHA-512. Neither
`ConsensusVote.Hash()` nor `blockProposal.Hash()` may construct IIP-66 signed
transcripts: their legacy `proto.Marshal` paths are not this IIP's canonical
encoding. No `BlockHeaderCore` schema change is required.

### 2. Algorithms and encoding

| ID | Algorithm | Public key | Signature | Use |
|---|---|---|---|---|
| `0x12` | SLH-DSA-SHA2-192s | 48 B | 16,224 B | Cold root, consensus sub-root, checkpoints, peer certificates, emergency freeze/resume |
| `0x30` | XMSS-SHA2_16_192, OID `0x0000000E` | 52 B | 1,636 B | Ephemeral BFT signatures (and optional P2P auth subtree role `0x03`) |

SLH-DSA uses the final [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final)
pure external interface, including its SHA-512 instantiation for this parameter
set. No intermediate prehash replaces the message. XMSS uses the parameter set
and algorithm in [NIST SP 800-208](https://csrc.nist.gov/pubs/sp/800/208/final).
Software RAM-only signing is an operational profile of this IIP, not a claim of
full SP 800-208 deployment compliance: that publication additionally requires
non-exportable hardware key/signature generation.

For XMSS, `n = 24`, `w = 16`, `len1 = 48`, `len2 = 3`, `len = 51`, `h = 16`:

```
xmssPubKey    = uint32(0x0000000E) || root(24) || SEED(24)
xmssSignature = uint32(leafIndex) || r(24) || sig_ots(1224) || auth_path(384)
```

Reject an incorrect OID, an index outside `[0, 65535]`, or inconsistent outer
and inner indices. Unknown or unactivated algorithm IDs MUST be rejected under `ParamsV1`.
Whenever `IIP-67` `CipherRegistry` (`0x0000000000000000000000000000000000670001`) is
active, every consensus verification MUST consult the historical
parent-state `CipherRegistry`.
Require `algID <= 65535` before converting to `uint16(algID)`; existing `uint32`
wire fields MUST NOT be narrowed or truncated. Standalone authority requires
`TIER_2_ANCHOR`. `TIER_1_COMBINER` requires both signatures in a versioned AND
bundle with an unquarantined anchor; it MUST NOT authorize alone. This draft's
single-signature layouts MUST reject combiner use until that bundle is specified.
`TIER_3_QUARANTINED`, unregistered, shadow and non-anchor active schemes MUST
NOT authorize new IIP-66 consensus messages. Historical replay uses historical
tiers. A tier change in block `H` applies to consensus witnesses at `H+1`.

Governance MAY activate `0x0022` (`SLH-DSA-SHAKE-192s`) and `0x0032`
(`XMSS-SHAKE256_16_192`) as backup anchors only after parameter/OID, encoding,
known-answer, resource-bound and tier activation vectors are published. Their
192-bit profiles retain the 48/16,224 and 52/1,636 byte key/signature sizes;
algorithm dispatch MUST select the governed SHAKE-256 implementation, never
reinterpret a SHA2 key or signature. The SHA2 XMSS OID (`0x0000000E`) applies
only to `0x0030`. All hard-coded `0x12`/`0x30` acceptance checks in this IIP
mean the selected, activated role-compatible anchor after that governance transition.
Other parameter sizes require a new version.

**Per-role quarantine anchor survival.** `CipherRegistry` (`0x670001`) MUST
enforce anchor survival **separately for each distinct IIP-66 role** before
executing `quarantineScheme`:
1. **Ephemeral consensus votes and headers (`ROLE_CONSENSUS_VOTE`, initially `{0x0030}`):**
   Quarantining `0x0030` MUST fail unless a replacement vote anchor (e.g.,
   `0x0032` `XMSS-SHAKE256_16_192`) is already active as `TIER_2_ANCHOR` **AND**
   at least 17 distinct active members of the current `EpochCommitteeRecord`
   already have valid published backup `SubtreeCert`s under that surviving vote
   anchor.
2. **Online sub-root, checkpoints, and P2P auth (`ROLE_SUBROOT_CHECKPOINT_P2P`, initially `{0x0012}`):**
   Quarantining `0x0012` MUST fail unless a replacement stateless anchor (e.g.,
   `0x0022` `SLH-DSA-SHAKE-192s`) is already active as `TIER_2_ANCHOR` **AND**
   at least 17 distinct active members of the current `EpochCommitteeRecord`
   already have pre-authorized backup online keys registered for that role.
3. **Offline cold root custody (`ROLE_COLD_ROOT`, initially `{0x0012}`):**
   Quarantining `0x0012` MUST also retain at least one surviving `TIER_2_ANCHOR`
   authorized for cold-root custody operations (and backup cold-root rotations
   must be pre-authorized independently before disabling the predecessor; a
   quarantined key MUST NOT self-authorize its own replacement).

Algebraic hashes such as Poseidon, Poseidon2, Rescue, and Monolith MUST NOT
replace the specified hash functions.

Every signer MUST verify its generated signature against the reconstructed
message before release. A failure aborts emission, zeroizes the result, and
retires the affected XMSS tree. This mitigates transient faults; it is not
protection against a malicious signer or a complete compromise of its host.

**Canonical encoding.** Integers in fixed transcripts and fixed records are
unsigned, big-endian, with stated widths. `bool` is one byte, zero or one.
`bytes(x) = uint32(len(x)) || x`; raw fixed-width addresses and hashes have no
length prefix. Strings use exact valid UTF-8, without normalization.

Protobuf action, nested-message, and storage encodings MUST have ascending
field order, each field once, minimal varints, omitted proto3 defaults, and no
unknown fields. Reject other encodings, including explicit defaults, duplicate
fields, invalid booleans and trailing bytes. Present message fields must be
non-empty except the defined empty operation payload. Proto3 message presence
is significant. This is the IIP-65 §4 rule, applied recursively; calling a
runtime's deterministic marshal option alone is insufficient. Fixed records
below are concatenations, not protobuf encodings. Protobuf storage wraps a
fixed record in a `bytes` field when specified.

### 3. Candidate guard and control plane

#### 3.1 State, key roles, and Cross-IIP 64–68 allocation table

`rootPubKey` is the offline cold authority for ownership, profile, self-stake,
reward routing, and emergency revocation/rotation. `consensusSubRootPK` is a
separate online validator/HSM authority for `SubtreeCert`, `EPOCH_FINAL`,
`PEER_CERT`, `EmergencyElectionFreeze`, `ResumeHorizonCertificate`, and Stage B+
`QUARANTINE`; it confers no candidate-management grant. An absent sub-root is
empty, not an all-zero key. Non-empty all-zero keys are invalid. The root and
sub-root MUST differ, and neither may be shared with another candidate's root
or sub-root (`ErrDuplicateCandidatePQKey`). Key uniqueness is checked against
all active records, not only the elected committee.

**Unified Cross-IIP 64–68 Wire & Storage Allocation Table.** All new `ActionCore`
oneof tags (`56–79`), `ReceiptStatus` values (`200–245`), and
`state.StakingNamespace` key prefix tags (`0–23` plus isolated `iip68`
namespace) MUST obey this unified registry without collision. No tag may be
allocated by appending blindly to an unrelated `iota` enumeration.

| Surface | ID / Tag | Symbol / Record | IIP / Source | Notes |
|---|---|---|---|---|
| `ActionCore.action` | `56` | `setCommissionRate` | `IIP-59` | Deployed (`iotex-proto` `v0.6.14`) |
| `ActionCore.action` | `57` | `setVoterRewardOptIn` | `IIP-59` | Deployed (`iotex-proto` `v0.6.14`) |
| `ActionCore.action` | `58` | `setVoterRewardDestination` | `IIP-59` | Deployed (`iotex-proto` `v0.6.14`) |
| `ActionCore.action` | `59` | `bindBucketGuard` | `IIP-65` | Shipped (`iotex-proto` `v0.6.14`) |
| `ActionCore.action` | `60` | `guardedBucketOp` | `IIP-65` | Shipped (`iotex-proto` `v0.6.14`); prototype Draft 5/6 vault multiplexing MUST migrate to `66–75` before activation |
| `ActionCore.action` | `61` | `bindCandidateGuard` | `IIP-66` | In `iotex-proto:pqai` (`e2cdc50`) |
| `ActionCore.action` | `62` | `guardedCandidateOp` | `IIP-66` | In `iotex-proto:pqai` (`e2cdc50`); ops `1–10` |
| `ActionCore.action` | `63` | `submitEpochCheckpoint` | `IIP-66` | In `iotex-proto:pqai` (`e2cdc50`); primary & fallback checkpoints |
| `ActionCore.action` | `64` | `emergencyElectionFreeze` | `IIP-66` Draft 4 | `EmergencyElectionFreeze` (§6.2) |
| `ActionCore.action` | `65` | `submitResumeHorizon` | `IIP-66` Draft 4 | Optional on-chain audit anchor for 17/24 `ResumeHorizonCertificate` (§4.2) |
| `ActionCore.action` | `66–75` | Class A Vault & Class B Recovery (`10` slots) | `IIP-65` Draft 6 | Reserved (`vaultCreate`, `vaultAddDeposit`, `vaultCoSignedOp`, `vaultGuardOp`, `vaultInitiateExit`, `vaultFinalizeExit`, `guardUnbindInitiate`, `guardUnbindCancel`, `cancelAndEscape`, `guardUnbindFinalize`) |
| `ActionCore.action` | `76–77` | `attachBountyGuard`, `guardedBountyClaim` | `IIP-68` | Reserved for native `BountyGuard` actions |
| `ActionCore.action` | `78–79` | Reserved expansion | Cross-IIP `64–68` | Unallocated |
| `ReceiptStatus` | `200–215` | Existing staking codes | Core staking | Deployed (`iotex-proto` `v0.6.14`) |
| `ReceiptStatus` | `216–221` | `ErrBucketGuarded` (`216`), `ErrBucketNotGuarded` (`217`), `ErrGuardMismatch` (`218`), `ErrGuardSignature` (`219`), `ErrGuardScope` (`220`), `ErrCandidateMismatch` (`221`) | `IIP-65` | Shipped (`iotex-proto` `v0.6.14`); `218–220` shared with `IIP-66` & `IIP-68` |
| `ReceiptStatus` | `222–224` | `ErrCandidateGuarded` (`222`), `ErrCandidateNotGuarded` (`223`), `ErrDuplicateCandidatePQKey` (`224`) | `IIP-66` | Append-only integration allocation |
| `ReceiptStatus` | `225–238` | `ErrClassMismatch` (`225`), `ErrVaultUnbinding` (`226`), `ErrVaultClosed` (`227`), `ErrAlreadyUnbinding` (`228`), `ErrUnbindNotElapsed` (`229`), `ErrUnbindElapsed` (`230`), `ErrCancelCooldown` (`231`), `ErrStaleRequestId` (`232`), `ErrFutureRequestId` (`233`), `ErrBelowMinBalance` (`234`), `ErrGuardQuarantined` (`235`), `ErrPendingRecoveryFreeze` (`236`), `ErrBountyEncumbered` (`237`), `ErrUnsafeClassACustody` (`238`) | `IIP-65` Draft 6 | Reserved (`14` Draft 6 statuses) |
| `ReceiptStatus` | `239–245` | `IIP-68` & expansion | `IIP-68` / Reserved | Unallocated |
| `StakingNamespace` | `0–8` | `_const` (`0`), `_bucket` (`1`), `_voterIndex` (`2`), `_candIndex` (`3`), `_endorsement` (`4`), `_candidateRewardSnapshot` (`5`), `LSDVoterIndexPrefix` (`6`), `eracow.ControlPrefix` (`7`), `eracow.EntryPrefix` (`8`) | Core / `IIP-59` / LSD / EraCoW | Deployed |
| `StakingNamespace` | `9` | `_bucketGuard` | `IIP-65` | Class B guard; `key = 0x09 \|\| uint64_be(bucketIndex)` |
| `StakingNamespace` | `10–13` | `_vaultBucket` (`10`), `_vaultGuard` (`11`), `_vaultMeta` (`12`), `_stakingGuardV2` (`13`) | `IIP-65` Draft 6 | Reserved (`10–12` Class A vaults; `13` Class B V2 migration/index) |
| `StakingNamespace` | `14` | `_candGuard` | `IIP-66` | `candidateID(20)` -> `CandidateGuardRecord` |
| `StakingNamespace` | `15` | `_subtreeCert` | `IIP-66` | `candidateID(20) \|\| certID(32)` -> `StoredSubtreeCert` |
| `StakingNamespace` | `16` | `_consensusCursor` (Deprecated in consensus state) | `IIP-66` | **Retired from consensus state (`DeltaStateDigest`) per §5.2**; reserved tag never reused |
| `StakingNamespace` | `17` | `_epochCheckpoint` | `IIP-66` | `uint64(epochNum)` -> `StoredEpochCheckpoint` (via `SubmitEpochCheckpoint`) |
| `StakingNamespace` | `18` | `_epochCommittee` | `IIP-66` | `uint64(epochNum)` -> `EpochCommitteeRecord` (frozen epoch snapshot) |
| `StakingNamespace` | `19` | `_usedXMSSKey` | `IIP-66` | `candidateID(20) \|\| SHA256(xmssPubKey)` -> `UsedXMSSKeyRecord` |
| `StakingNamespace` | `20–21` | `_protectedBucket` (`20`), `_protectedBucketMeta` (`21`) | `IIP-66` | O(1) reverse index `bucketIndex -> candidateID` |
| `StakingNamespace` | `22` | `_electionFreeze` | `IIP-66` Draft 4 | `ElectionFreezeState` written by `EmergencyElectionFreeze` (§6.2) |
| `StakingNamespace` | `23` | `_endorserConsent` | `IIP-66` Draft 4 | `uint64(bucketIndex)` -> `EndorserConsentRecord` (third-party endorsed self-stake PQ consent, §3.2) |
| `iip68` namespace | `B`, `C`, `R` | `BountyRecord`, `BountySlot`, reservation | `IIP-68` | Dedicated namespace; zero collision with `StakingNamespace` |
| EVM system contracts | `0x640001`, `0x670001`, `0x670002` | `PQKeyRegistry`, `CipherRegistry`, `BountyVaultRegistry` | `IIP-64`, `IIP-67` | Contract storage; no `StakingNamespace` tag used |

Every active `StakingNamespace` record type (`14–15`, `17–23`) MUST receive its
own `RegisterObjectStorage` registration in `state/factory/erigonstore/registry.go`,
distinct storage-object registration, and reversible canonical logical-export
adapter for `SMT-256` (§6).

```protobuf
message CandidateGuardRecord {
  uint32 rootAlgID = 1;
  bytes rootPubKey = 2;
  uint32 subRootAlgID = 3;
  bytes consensusSubRootPK = 4;
  uint64 generation = 5;
  uint64 nonce = 6;
  uint64 minSubtreeSeqFloor = 7;
  bool rewardRoutingLocked = 8;
  uint64 boundHeight = 9;
  RewardRouting routing = 10; // present only for locked routing
  bytes protectedSelfStakeBuckets = 11; // sorted distinct uint64 indices (candidate-owned or PQ-consented)
}
message StoredSubtreeCert { bytes certificate = 1; }
message StoredEpochCheckpoint { bytes checkpoint = 1; }
message EpochCommitteeRecord {
  uint64 epoch = 1;
  uint64 startHeight = 2;
  uint64 endHeight = 3;
  repeated EpochCommitteeMember members = 4;
  uint64 snapshotHeight = 5;
}
message EpochCommitteeMember {
  bytes candidateID = 1;          // 20 bytes
  bytes operatorAddr = 2;         // 20 bytes
  bytes rewardAddr = 3;           // 20 bytes
  bool rewardAddressUpdated = 4;
  bool hasGuard = 5;
  bytes guard = 6;                // canonical CandidateGuardRecord when hasGuard
}
message UsedXMSSKeyRecord {
  bytes certID = 1;               // 32 bytes
  uint64 sequence = 2;
}
message ElectionFreezeState {
  bool active = 1;
  uint64 triggerHeight = 2;
  uint64 preTriggerPollHeight = 3;
  uint64 freezeUntilHeight = 4;
  uint64 frozenEpoch = 5;
  bytes reasonHash = 6;           // 32 bytes
}
message EndorserConsentRecord {
  bytes candidateID = 1;          // 20 bytes
  uint64 bucketGuardGeneration = 2;
  uint64 boundHeight = 3;
}
```

Note on local consensus cursors: `ConsensusCursor { uint64 highestSubtreeSeq = 1; bytes certID = 2; uint32 lastFinalizedLeafIndex = 3; bool hasFinalizedLeaf = 4; uint64 generation = 5; }`
is maintained exclusively in **local node consensus storage** (`eManagerDB` /
`ConsensusCursorStore`, outside `DeltaStateDigest`, §5.2) as a local anti-regression
watermark and admission hint. It MUST NOT be written into `state.StakingNamespace`
from unhashed `BlockFooter` inputs.

An absent guard means `generation` and `nonce` zero. `BIND` sets `generation` to
`1` and `nonce` to `0`. Each successful guarded operation increments `nonce`
once, including rotation; it never resets. Root replacement (`ROTATE_ROOT`,
`TRANSFER_OWNERSHIP` with new root) and sub-root changes (`SET_CONSENSUS_SUBROOT`)
increment `generation` once. Guard `nonce` and `generation` never decrease;
overflow fails with `ErrGuardMismatch`. This version has no clear-guard
operation or ECDSA recovery.

Writes, including native candidate/bucket, consent, freeze, and routing effects,
MUST share one `StateManager` snapshot and revert atomically. Both legacy
`stateDB` and `Erigon` backends MUST pass replay, historical-read, and rollback
tests. Secondary indices (`_protectedBucket`, `_protectedBucketMeta`) are
derived lookups and cannot alter validity.

#### 3.2 `BindCandidateGuard`, self-stake classification, and Stage C `CandidateRegister`

```protobuf
message BindCandidateGuard {
  bytes candidateID = 1; // 20
  uint32 rootAlgID = 2;
  bytes rootPubKey = 3; // 48
  bytes acceptSig = 4; // 16224, CAND_ACCEPT
  uint32 subRootAlgID = 5;
  bytes consensusSubRootPK = 6;
  bytes subRootAcceptSig = 7; // SUBROOT_ACCEPT when sub-root present
  bool rewardRoutingLocked = 8;
  bytes endorserConsentSig = 9; // optional ENDORSER_CONSENT when self-stake is third-party endorsed
}
```

`BIND` has no sponsor field or anchor, matching IIP-65: the execution-time owner
submits it directly, and its account envelope authorizes the configuration.
It succeeds only for an existing unguarded candidate and that candidate's owner.
Verify root acceptance with `newGeneration = 1`, `resultingOwner = Owner`, and
`callHash = 0^64`. A non-empty sub-root requires algorithm `0x12`, a 48-byte key,
and a 16,224-byte `SUBROOT_ACCEPT` signature with `targetGeneration = 1` and
`callHash = 0^64`. Otherwise all three sub-root fields MUST be empty/zero.
The root's acceptance authorizes installing its key; it does not independently
authorize the owner's `BIND` configuration. Binding before ECDSA compromise is
therefore essential, as in IIP-65.

**Candidate-owned vs. third-party endorsed self-stake buckets.** At `BIND` (and
`ACTIVATE_SELF_STAKE`), if the candidate's active or target self-stake bucket
`b` (`isSelfStakeBucketSettled()`) is evaluated:
1. **Candidate-owned (`b.Owner == cand.Owner`):** Automatically enters
   `protectedSelfStakeBuckets` (and `_protectedBucket`) upon `BIND` or
   `ACTIVATE_SELF_STAKE`. Classical ECDSA unstake, withdraw, restake, transfer,
   changeCandidate, migrate, and endorsement ops are rejected with
   `ErrCandidateGuarded`. A retired candidate-owned bucket (`b.Index != cand.SelfStakeBucketIdx`)
   exits solely via root-signed `OpReleaseSelfStake` (`op = 10`).
2. **Third-party endorsed (`b.Owner != cand.Owner`):** Candidate `BIND` or
   `ACTIVATE_SELF_STAKE` MUST NEVER unilaterally lock another party's principal.
   - *Without explicit endorser PQ consent:* `b.Index` MUST NOT be added to
     `protectedSelfStakeBuckets` (if `endorserConsentSig` is absent at `BIND`,
     `BIND` succeeds while leaving `protectedSelfStakeBuckets` empty and
     recording no `_endorserConsent`!). The third-party endorser retains its
     ordinary `CandidateEndorsement` `IntentToRevoke` and `Revoke` lifecycle
     (including `EndorsementWithdrawWaitingBlocks` and `IIP-61` exit triggers).
   - *With explicit endorser PQ consent:* To protect a third-party endorsed
     self-stake bucket against forged ECDSA `IntentToRevoke`/`Revoke` after
     an ECDSA break, the endorser MUST first bind an `IIP-65` `BucketGuard`
     (`_bucketGuard = 9`) on `b.Index` using the endorser's own SLH-DSA key
     and provide an `ENDORSER_CONSENT` signature (`IoTeX-PQ-Endorser-Consent-v1`,
     §7, binding `qconDomain || candidateID || b.Index || bucketGuard.Generation || consentNonce`,
     with `consentNonce = 0` at `BIND` and `GuardedCandidateOp.nonce` at `ACTIVATE_SELF_STAKE`).
     Upon verifying
     the endorser's active `BucketGuard` signature, record `_endorserConsent`
     for `(b.Index -> candidateID)` and add `b.Index` to `protectedSelfStakeBuckets`
     (strictly tagged as third-party consented). Classical ECDSA `IntentToRevoke`
     and `Revoke` on `b.Index` then fail with `ErrBucketGuarded` /
     `ErrCandidateGuarded`. **The consenting endorser exits exclusively using
     its own `IIP-65` `BucketGuard` PQ key** (via `GuardedBucketOp` endorsement
     revoke / unstake / withdraw after the existing `EndorsementWithdrawWaitingBlocks`
     delay and any `IIP-61` exit confirmation); upon completed endorsement
     revocation or withdrawal, `_endorserConsent`, `protectedSelfStakeBuckets`, and
     `_protectedBucket` entries for `b.Index` are cleaned up atomically in the
     same snapshot. The candidate's cold root
     NEVER acquires authority over third-party principal (`OpReleaseSelfStake`
     MUST reject `b.Owner != cand.Owner` with `ErrGuardScope`).

If routing is locked, copy the execution-time effective IIP-59 routing into the
record atomically. Resolve and freeze its account association before the owner
can change it (§3.5). Verify every signature before any write. Invalid PoP fails
with `ErrGuardSignature`. A typo or unowned sub-root MUST NOT become eligible,
addressing the same key-possession failure addressed by Zanzibar's
`EnforceBLSPoP`. Ordinary voter buckets keep their independent `IIP-65` scope;
if an endorsed bucket carries both an `IIP-65` `BucketGuard` and `_endorserConsent`,
the endorser's `BucketGuard` retains exclusive control over principal and exit
timing while candidate self-stake invariants govern active self-stake status.

**Stage C (`>= QConPureHeight`) atomic `CandidateRegister` guard binding.**
Append fields `7..13` to `CandidateRegister` (`action.proto`):

```protobuf
message CandidateRegister {
  CandidateBasicInfo candidate = 1;
  string stakedAmount = 2;
  uint32 stakedDuration = 3;
  bool autoStake = 4;
  string ownerAddress = 5;
  bytes payload = 6;
  // IIP-66 Stage C atomic guard binding (MUST be unset/false before QConPureHeight):
  uint32 rootAlgID = 7;
  bytes rootPubKey = 8;
  bytes acceptSig = 9;
  uint32 subRootAlgID = 10;
  bytes consensusSubRootPK = 11;
  bytes subRootAcceptSig = 12;
  bool rewardRoutingLocked = 13;
}
```

Strictly before `QConPureHeight`, fields `7..13` MUST be zero/empty/false
(stateless validation rejects any non-default value with `ErrInvalidAct`).
At and after `QConPureHeight`, every `CandidateRegister` MUST carry a valid
`rootAlgID` (`0x12`), 48-byte `rootPubKey`, and 16,224-byte `acceptSig` (and
optional all-or-nothing `subRootAlgID`/`consensusSubRootPK`/`subRootAcceptSig`
plus `rewardRoutingLocked`). After computing the new candidate's immutable
`candidateID(20)` and resolving `resultingOwner` (`ownerAddress` if set, else
`Caller`), `handleCandidateRegister` executes the exact `BIND` verification
and state writes (`CAND_ACCEPT` with `newGeneration = 1`, `callHash = 0^64`,
optional `SUBROOT_ACCEPT`, `uniqueCandidateKeys`, `protectedSelfStakeBuckets`
for the newly created candidate-owned self-stake bucket, and `CandidateGuardRecord`)
atomically within the same `StateManager` snapshot.

#### 3.3 `GuardedCandidateOp`

```protobuf
message NewRootGuard {
  uint32 rootAlgID = 1;
  bytes rootPubKey = 2;
  bytes acceptSig = 3;
}
message RewardRouting {
  bytes rewardAddress = 1;       // 20, nonzero
  uint32 blockCommissionBps = 2; // 0..10000
  bool autoDeposit = 3;
  uint64 autoDepositBucketIndex = 4; // positive iff autoDeposit
  uint32 epochCommissionBps = 5; // 0..10000; separate IIP-59 reward stream
}
message GuardedCandidateOp {
  bytes candidateID = 1;
  uint64 generation = 2;
  uint64 nonce = 3;
  uint64 deadline = 4;
  uint32 op = 5;
  string name = 6;
  bytes operatorAddress = 7;
  bytes rewardAddress = 8;
  bytes blsPubKey = 9;
  bytes newOwner = 10;
  NewRootGuard newRootGuard = 11;
  uint64 selfStakeBucketIndex = 12;
  uint32 deactivateOp = 13;
  uint32 subRootAlgID = 14;
  bytes consensusSubRootPK = 15;
  bytes subRootAcceptSig = 16;
  uint64 minSubtreeSeqFloor = 17;
  bytes subtreeCert = 18;
  RewardRouting rewardRouting = 19;
  bytes sig = 20;                // current root over CAND_CALL
  bytes sponsor = 21;            // empty or exact nonzero 20-byte sender
  uint64 anchorHeight = 22;
  bytes anchorHash = 23;         // 32
  bytes blsPop = 24;             // existing BLS PoP, UPDATE_PROFILE only
  bytes endorserConsentSig = 25; // optional ENDORSER_CONSENT on op 3 for third-party endorsed bucket
}
```

Unknown ops and unused non-default fields are invalid actions. All operations
carry exactly one current-root signature. `newRootGuard` contains algorithm
`0x12`, a nonzero 48-byte key, and one acceptance signature. A profile's omitted
field means unchanged; supplying its current value is permitted. Every SLH
signature field has exactly 16,224 bytes when required and is empty otherwise.
If `UPDATE_PROFILE` changes `rewardAddress` while routing is locked, its scoped
grant also changes `routing.rewardAddress` to the signed value, preserving the
commission and compounding fields; it cannot silently unlock routing.

| Op | Name | Allowed payload fields and effect |
|---|---|---|
| 1 | `UPDATE_PROFILE` | `name`, `operatorAddress`, `rewardAddress`, optional `blsPubKey` with `blsPop`; at least one profile field present. Apply current name/address uniqueness and profile validation. BLS bytes are allowed only before `QConPureHeight`, with the existing BLS key/PoP validation (`VerifyBLSPop` bound to `candidateID`); PoP without a key is invalid. Both BLS fields MUST be empty in Stage C. |
| 2 | `TRANSFER_OWNERSHIP` | Required `newOwner`, optional `newRootGuard`, optional `subRootAlgID`/`consensusSubRootPK`/`subRootAcceptSig` (when replacing `newRootGuard`). Preserve `candidateID`; apply existing owner uniqueness and self-stake-clear/vote-weight semantics. Without `newRootGuard`, retain the current root and sub-root (`subRoot*` fields MUST be empty). With `newRootGuard`, require `CAND_ACCEPT`, advance `generation`, retain `consensusSubRootPK` when `subRoot*` fields are omitted (with generation cutover at the next epoch boundary, §4.1), or atomically replace `consensusSubRootPK` when `subRoot*` + `SUBROOT_ACCEPT` are supplied. |
| 3 | `ACTIVATE_SELF_STAKE` | `selfStakeBucketIndex` (zero is valid) and optional `endorserConsentSig`. Reuse `CandidateActivate` checks, including bucket ownership/endorsement, maturity, and self-stake eligibility. If `bucket.Owner == cand.Owner`, add `selfStakeBucketIndex` to `protectedSelfStakeBuckets`. If `bucket.Owner != cand.Owner`, add to `protectedSelfStakeBuckets` + `_endorserConsent` **only** if the bucket has an active `IIP-65` `BucketGuard` and `endorserConsentSig` verifies under that `BucketGuard` key; otherwise keep the bucket outside `protectedSelfStakeBuckets` so the third-party endorser retains `IntentToRevoke`/`Revoke`. |
| 4 | `DEACTIVATE` | `deactivateOp` only: `0 = REQUEST`, `1 = CONFIRM`. Reuse `IIP-61` request/confirm timing, state and vote-weight transitions; no shortcut of the exit delay. |
| 5 | `SET_VOTER_REWARD_OPT_IN` | No payload fields. Reuse the one-way `IIP-59` opt-in, including its already-opted-in failure. |
| 6 | `SET_CONSENSUS_SUBROOT` | `subRootAlgID`, `consensusSubRootPK`, `subRootAcceptSig`, `minSubtreeSeqFloor`. Non-empty key requires `SUBROOT_ACCEPT` for `generation+1`; empty key requires zero algorithm and empty signature and revokes consensus authority immediately at `H+1` (note: clearing an active delegate's sub-root to empty when fewer than 17 ready seats remain is allowed only as emergency revocation, never as an implicit side effect of op 2/8). Advances `generation` to `generation + 1`, takes effect at `H+1`, resets the new generation's `subtreeSeq` space (`0`/`minSubtreeSeqFloor`), and clears/disregards all prior-generation (`< generation + 1`) active certificate sequence reservations (retaining `UsedXMSSKey` key-reuse tombstones). |
| 7 | `PUBLISH_SUBTREE_CERT` | Exactly one fixed `SubtreeCert` in `subtreeCert`; verify its issuer, ID, generation, `(generation, subtreeSeq)` ordering and step bound (`<= highestSeq + 65,536`), `UsedXMSSKey` non-reuse, and epoch window (`startEpoch` in `{currentEpoch, currentEpoch + 1}`). Deterministically writes `_subtreeCert` and `_usedXMSSKey` into consensus state. Cannot reserve arbitrary keys or grant candidate authority to a sub-root. |
| 8 | `ROTATE_ROOT` | Required `newRootGuard`, optional `subRootAlgID`/`consensusSubRootPK`/`subRootAcceptSig`; `CAND_ACCEPT` binds `SHA-512(CAND_CALL)`, advances `generation` once, and preserves existing `consensusSubRootPK` when `subRoot*` fields are omitted (deferring the generation bump for consensus cert validation to the next epoch boundary so active trees finish the current epoch with zero downtime, §4.1), or atomically replaces `consensusSubRootPK` with `SUBROOT_ACCEPT` when supplied. Same-key rotation is permitted and invalidates outstanding root `CAND_CALL` authorizations. |
| 9 | `SET_REWARD_ROUTING` | Required `rewardRouting` only. Atomically replace the candidate's complete `IIP-59` routing, set `rewardRoutingLocked = true` permanently, and apply existing commission/compounding eligibility and snapshot timing. |
| 10 | `RELEASE_SELF_STAKE` (`OpReleaseSelfStake`) | `selfStakeBucketIndex` and `deactivateOp ∈ {0, 1, 2, 3}` only. Permitted ONLY when `selfStakeBucketIndex` is in `protectedSelfStakeBuckets`, is **no longer** `cand.SelfStakeBucketIdx` (retired via self-stake replacement, ownership transfer, or completed `IIP-61` `DEACTIVATE CONFIRM` exit), AND `bucket.Owner == cand.Owner` (`ErrGuardScope` on third-party buckets). `0 = MIGRATE_TO_BUCKET_GUARD` (moves the retired bucket out of `protectedSelfStakeBuckets` into an `IIP-65` `BucketGuard` under `rootPubKey`, requiring `EnableBucketGuard` and `!bg.IsGuarded()`), `1 = DISABLE_AUTO_STAKE` (sets `autoStake = false` while keeping duration), `2 = UNSTAKE` (unstakes the retired bucket), `3 = WITHDRAW` (withdraws matured unstaked principal to `bucket.Owner`, emits `WITHDRAW_BUCKET`, and removes `selfStakeBucketIndex` from `protectedSelfStakeBuckets`). |

At `BIND` and `ACTIVATE_SELF_STAKE`, candidate-owned (or explicitly PQ-consented)
self-stake indices enter `protectedSelfStakeBuckets`, encoded as concatenated
sorted distinct big-endian `uint64` values (empty omitted). Retired indices
remain protected in `protectedSelfStakeBuckets` after `ACTIVATE_SELF_STAKE`
replacement, `TRANSFER_OWNERSHIP`, or `DEACTIVATE CONFIRM` clears `cand.SelfStakeBucketIdx`
until explicitly released via `OpReleaseSelfStake` (`op = 10`, sub-ops `0` or `3`)
for candidate-owned buckets, or released via the consenting endorser's own
`IIP-65` PQ guard for third-party endorsed buckets. All bucket paths MUST
resolve these persistent links via `_protectedBucket` (`O(1)` reverse index);
an absent reverse index cannot bypass checks. A candidate cannot claim a bucket
already protected by another candidate.

The guard never authorizes taking a third-party endorser's principal. Additive
deposits (`DepositToStake`), deterministic `IIP-59` compounding, and deterministic
protocol accounting remain permitted under explicit field-scoped grants.

A transfer (`op = 2`) cannot clear the candidate guard. Zero and same-owner
destinations are rejected. Legacy unguarded transfers also reject contract and
native protocol destinations; the protocol-address set is exactly `IIP-65 §6`
(plus `vaultPool` when vaults are active). For this version guarded transfers
retain that restriction too, avoiding changes to the existing candidate-owner
account model. Transfers that clear a self-stake reference retain its persistent
protection link until retired and explicitly released via `OpReleaseSelfStake`.

**Zero-Downtime Root Rotation SOP (`ROTATE_ROOT` / `TRANSFER_OWNERSHIP`):**
1. Submit `ROTATE_ROOT` (`op = 8`) or `TRANSFER_OWNERSHIP` (`op = 2`) with
   `newRootGuard` and **omitted `subRoot*` fields** so `consensusSubRootPK` is
   preserved and the current epoch's frozen `EpochCommitteeRecord` continues
   verifying active XMSS trees until `H_e`.
2. Before `H_e`, have the online `consensusSubRootPK` (or new `rootPubKey`)
   generate/certify a standby XMSS tree under `(newGeneration = curGen + 1, subtreeSeq = 1)`
   covering `[currentEpoch + 1, currentEpoch + 8]` and submit it via
   `PUBLISH_SUBTREE_CERT` (`op = 7`).
3. At `EpochStartHeight(currentEpoch + 1)`, `EpochCommitteeRecord` seamlessly
   snapshots `(newGeneration, consensusSubRootPK)` and switches to the standby
   tree with zero missed votes or blocks.
4. Only when rotating a **compromised** `consensusSubRootPK` (or when migrating
   custody off an untrusted sub-root) should operators invoke `SET_CONSENSUS_SUBROOT`
   (`op = 6`) or supply replacement `subRoot*` fields, which cut off the old
   sub-root immediately at `H+1`.

**Sponsor.** The outer sender pays gas and advances only its own account nonce.
If `sponsor` is non-empty it MUST equal that sender (`ErrUnauthorizedOperator`).
Empty means bearer authorization. A relayer cannot change the effect, but can
execute a copied bearer operation first and cause another sponsor to pay for a
stale failed action. Wallets SHOULD bind a known sponsor. The current root,
not the sponsor's owner status, authorizes the operation.

**Anchor.** Require `0 < anchorHeight <= executionHeight <= deadline`, and
`deadline - anchorHeight <= MAX_DEADLINE_WINDOW = 100,800` blocks, using checked
arithmetic. The canonical ancestor at `anchorHeight` MUST hash to `anchorHash`.
At 2.5 seconds per block this is 70 hours, about 2.92 days, not 3.5 days.
An ancestor lookup backend error is fatal; an existing non-matching hash is
`ErrGuardMismatch`. The execution-time owner is signed as well as candidate ID.

#### 3.4 Shared enforcement and execution order

Guard enforcement MUST be in the shared `CandidateStateManager` and bucket /
endorsement mutation layer, including `Upsert`, direct `PutState`/`DelState`
paths, and self-stake reference changes. Handler checks alone are insufficient.
The layer compares old and proposed values and requires a verified grant scoped
to `(candidateID, generation, nonce, op, permitted field changes, bucket IDs)`.
Only successful root verification issues that grant; a general bypass flag or
caller substitution is forbidden.

Once guarded, ECDSA-only `CandidateUpdate`, `CandidateTransferOwnership`,
`CandidateActivate`, `CandidateDeactivate` (`Request` and `Confirm`),
`SetVoterRewardOptIn`, and unguarded candidate-owned self-stake mutations MUST
fail with `ErrCandidateGuarded`. For third-party endorsed buckets, ECDSA
`CandidateEndorsement` / `CandidateEndorsementOp` (`IntentToRevoke` / `Revoke`)
is blocked with `ErrCandidateGuarded` / `ErrBucketGuarded` **only** when
`_endorserConsent` (PQ endorser consent) is present; unconsented third-party
buckets remain mutable by their endorser via normal `IntentToRevoke` / `Revoke`.
Coverage for protected buckets includes unstake, withdrawal,
transfer/consignment, restake, migration, changing candidate, deleting or
revoking endorsements, and clearing a self-stake reference (except via
authorized `OpReleaseSelfStake` for candidate-owned retired buckets, or
consenting endorser `BucketGuard` revocation/exit after delay). Check the
candidate guard after resolving the candidate/bucket and caller authorization,
before later business preconditions. Unrelated voter bucket operations keep
`IIP-65` behavior.

Protocol rewards, vote accounting, slashing, **`ScheduleCandidateDeactivation`**
(`FieldDeactivatedAt` via `upsertCandidateSchedule`), and fork migrations
require explicit, narrow protocol grants (`candProtocolAuth`); no user-supplied
action can request one.

Stateless validation rejects malformed encoding, lengths, addresses, UTF-8,
unknown ops/algorithms, unused fields, invalid deadline shape, size excess and
insufficient intrinsic gas as invalid, non-includable actions. It does not
verify signatures against mutable state.

Execution order is fixed:

1. Snapshot; load sponsor and candidate, guard, and referenced records.
2. Check guard presence, exact generation/nonce, counter overflow, sponsor,
   anchor and deadline, in that order (`ErrGuardMismatch` except sponsor).
3. Check operation scope and existing business preconditions without writes:
   profile validity; transfer destination; activation bucket (+ optional
   endorser consent check); deactivation phase; opt-in state; sub-root floor;
   certificate window & sequence step/collision; new-root uniqueness; routing
   eligibility; retired self-stake owner & non-active check, respectively for
   ops 1–10.
4. Reconstruct `CAND_CALL` with the execution-time owner; verify the current-root
   signature, then incoming-root acceptance, then sub-root acceptance, then
   certificate or endorser consent signature, whichever the op requires
   (`ErrGuardSignature`).
5. Issue the scoped grant, apply existing handler effects, update the guard and
   nonce, emit success logs, and settle the sponsor exactly once.

Deterministic failures revert the snapshot, emit no success logs, and produce a
failed receipt charging gas and advancing the sponsor account nonce once; the
guard nonce stays unchanged. Storage/backend errors, corrupt stored encoding,
failed revert, or failed settlement are fatal block-processing errors, never
failed receipts. Backend classification takes precedence over legacy
`ReceiptError` wrappers. `ErrStateNotExist` retains its deterministic meaning.
Use `IIP-65` `ErrGuardMismatch` (`218`), `ErrGuardSignature` (`219`),
`ErrGuardScope` (`220`), existing candidate/bucket/authorization statuses where
applicable, and the allocated `IIP-66` statuses `ErrCandidateGuarded` (`222`),
`ErrCandidateNotGuarded` (`223`), and `ErrDuplicateCandidatePQKey` (`224`)
(§3.1 table). Missing guards use `ErrCandidateNotGuarded`.

#### 3.5 IIP-59 contract boundary

`DelegateProfileContract` and `AutoDepositRegister` are external EVM storage
surfaces. A native staking handler cannot intercept all of their writes.
When `rewardRoutingLocked == true`, direct ECDSA-only payout-routing changes
for the protected candidate/account MUST fail with `ErrCandidateGuarded`;
internal calls, alternate entry points and privileged contract writes MUST NOT
bypass the policy. For an EVM invocation this is an execution revert carrying
the guard error, not permission to overwrite the routing and fail afterwards.

The integration MUST gate writes to the protected logical routing at the EVM
state-adapter boundary as well as the candidate mutation layer, with an
unforgeable scoped grant for op 9. Consensus reward readers MUST use the frozen
candidate-ID routing record once locked, including direct-slot AutoDeposit
readers and epoch profile snapshots. This also prevents an address-transfer
alias from changing the effective route. A contract call may neither unlock
the record nor switch readers back to the legacy route. The guarded native
record is authoritative; op 9 need not impersonate an EVM `msg.sender`.

At binding, resolve the deployed contract's effective destination, commission
and positive bucket target using its current IIP-59 semantics. There are
separate block and epoch commission rates: each is `10000 - voterPortion` for
a configured profile. If the existing reader applies its unconfigured fallback,
freeze both effective rates at 10000 (all to delegate), not at zero. Persist these
values and protect the associated routing account until it is no longer an
input to any guarded candidate's payouts. On ownership transfer, the frozen
routing does not change. Shared routing accounts MUST NOT cause one candidate's
grant to authorize another candidate's changes. The deployment addresses,
bytecode hashes, affected selectors/storage slots and native-to-contract
commission conversion MUST be pinned in the integration release and tested
against deployed bytecode. Until this boundary is implemented, Stage A cannot
claim locked IIP-59 routing and MUST NOT activate this version.

`FreezeCandidateRewardSnapshots` in `poll_snapshot.go` MUST resolve locked
`BlockCommissionBasisPoints` and `EpochCommissionBasisPoints` from
`CandidateGuardRecord.routing`, not `delegateProfileReader`'s mutable contract
profile. Snapshot `TotalWeight`, `FreezeHeight`, and `SelfStakeBucketIdx` using
the existing era-boundary rules. Locked routing MUST NOT freeze vote weight or
self-stake state. Block, epoch and auto-deposit readers MUST share the same
candidate-ID routing resolution. A guarded update after a freeze affects the
next applicable snapshot, never rewrites an already frozen era. Rollback MUST
restore both snapshot and guard effects atomically.

#### 3.6 Web3 envelope

The following Solidity signatures use standard ABI encoding at the native
staking address. The first six arguments of every guarded method are
`candidateID, generation, nonce, deadline, anchorHeight, anchorHash`; the last
two are `sponsor, sig`. Intervening arguments follow the protobuf field order
in the operation table, with `blsPop` immediately after `blsPubKey` for
`UPDATE_PROFILE`, and a new root flattened as `rootAlgID, rootPubKey, acceptSig`.
`BIND` arguments follow fields `1..8` of `BindCandidateGuard` (`endorserConsentSig`
and atomic sub-root replacement on `TRANSFER`/`ROTATE` use the native protobuf
envelope or dedicated companion ABI overloads if added in `ParamsV2`).
The routing `bytes` argument is canonical `RewardRouting` protobuf; the publish
`bytes` argument is the fixed certificate. Profile empty addresses and sponsor
zero address decode to absent fields; required candidate/destination addresses
cannot be zero. An absent new root is all three flattened fields empty/zero.
Reject other non-canonical ABI forms by exact decode/re-encode comparison.
The envelope decodes to the same action, transcripts and gas as the native form.

| Solidity signature | Keccak-256 selector |
|---|---|
| `bindCandidateGuard(address,uint32,bytes,bytes,uint32,bytes,bytes,bool)` | `0x2efcca59` |
| `guardedCandidateUpdate(address,uint64,uint64,uint64,uint64,bytes32,string,address,address,bytes,bytes,address,bytes)` | `0x324e6ee1` |
| `guardedCandidateTransfer(address,uint64,uint64,uint64,uint64,bytes32,address,uint32,bytes,bytes,address,bytes)` | `0xef68af56` |
| `guardedCandidateActivate(address,uint64,uint64,uint64,uint64,bytes32,uint64,address,bytes)` | `0x9d0140c4` |
| `guardedCandidateDeactivate(address,uint64,uint64,uint64,uint64,bytes32,uint32,address,bytes)` | `0x17d75903` |
| `guardedCandidateOptIn(address,uint64,uint64,uint64,uint64,bytes32,address,bytes)` | `0x3ee0e55f` |
| `guardedCandidateSubRoot(address,uint64,uint64,uint64,uint64,bytes32,uint32,bytes,bytes,uint64,address,bytes)` | `0x475fe35a` |
| `guardedCandidatePublish(address,uint64,uint64,uint64,uint64,bytes32,bytes,address,bytes)` | `0xa1558616` |
| `guardedCandidateRotate(address,uint64,uint64,uint64,uint64,bytes32,uint32,bytes,bytes,address,bytes)` | `0x7ed287c7` |
| `guardedCandidateRouting(address,uint64,uint64,uint64,uint64,bytes32,bytes,address,bytes)` | `0x94ee8507` |
| `guardedCandidateRelease(address,uint64,uint64,uint64,uint64,bytes32,uint64,uint32,address,bytes)` | `0x670c46df` |

### 4. Subtree certificates and signer lifecycle

#### 4.1 Fixed certificate and authority

```
SubtreeCert = uint8(version = 1) || uint8(signerRole)
            || uint32(subtreeAlgID = 0x30) || candidateID(20)
            || uint64(generation) || uint64(subtreeSeq)
            || uint64(startEpoch) || uint64(endEpoch)
            || xmssPubKey(52) || slhSignature(16224)
certID      = SHA-256(SubtreeCert)
```

The fixed size is 16,334 bytes. `signerRole = 0x01` selects the cold root;
`0x02` selects the non-empty consensus sub-root (and `0x03` selects a dedicated
P2P-only XMSS subtree under §8, which MUST be rejected in all consensus contexts).
The signature covers `SUBTREE_CERT` (§7), excluding itself. Root-signed
certificates remain an emergency fallback, but do not waive the committee
sub-root PoP requirement.

**Per-generation `(generation, subtreeSeq)` ordering and bounded step.**
Certificates and sequence reservations are ordered lexicographically by
`(generation, subtreeSeq)`: `(g', s') > (g, s)` iff `g' > g || (g' == g && s' > s)`.
Require:
- `subtreeSeq > 0`, `subtreeSeq >= minSubtreeSeqFloor`, and
  `startEpoch <= endEpoch`, with `endEpoch - startEpoch + 1 <= 8`.
- Within any `generation`, let `highestSeq` be the maximum of any active
  registered certificate sequence for `(candidateID, generation)` in state,
  the local `ConsensusCursor.highestSubtreeSeq` (if matching `generation`),
  and `minSubtreeSeqFloor`. A new certificate MUST satisfy
  `subtreeSeq > highestSeq` (or `>= minSubtreeSeqFloor` when `highestSeq == 0`)
  **AND** MUST NOT exceed the single-step jump bound:
  `subtreeSeq <= highestSeq + MAX_SUBTREE_SEQ_STEP`, where
  `MAX_SUBTREE_SEQ_STEP = 65,536` (`2^16`), using checked arithmetic.
- On any `generation` increment (`SET_CONSENSUS_SUBROOT`, `ROTATE_ROOT`, or
  `TRANSFER_OWNERSHIP` with new root), `subtreeSeq` resets to `1` (`> 0`) for
  the new `generation`. `SET_CONSENSUS_SUBROOT` clears/disregards all
  prior-generation (`< newGeneration`) registered sequence reservations and
  allows resetting `minSubtreeSeqFloor` for the new generation (`0` or `1`),
  ensuring a compromised or misconfigured sub-root certifying `subtreeSeq = 2^64-1`
  cannot brick the candidate permanently.
- `UsedXMSSKey` (`_usedXMSSKey = 19`) remains candidate-global across all
  generations so a previously certified `xmssPubKey` can never be re-certified.
- Registration via `PUBLISH_SUBTREE_CERT` (`op = 7`) is allowed for
  `startEpoch ∈ {currentEpoch, currentEpoch + 1}` only. The identical known
  certificate is idempotent, while the same `(candidateID, generation, subtreeSeq)`
  with a different `certID` is rejected (`ErrGuardMismatch`).

**Epoch-snapshot authority and rotation cutover.** Consensus validation
verifies witnesses against the epoch's frozen `EpochCommitteeRecord`
(`startHeight - 1` boundary state, or `QConDualHeight - 1` for a mid-epoch
Stage B start).
- For **`SET_CONSENSUS_SUBROOT` (`op = 6`)** or atomic sub-root replacement:
  compromised-key revocation / sub-root replacement MUST take effect at the **next
  height (`H+1`)**, invalidating older-generation certificates from `H+1` onward.
- For **`ROTATE_ROOT` (`op = 8`)** or **`TRANSFER_OWNERSHIP` (`op = 2`)** that
  **preserves the existing `consensusSubRootPK`**: the `generation` bump for
  consensus certificates takes effect at the **next epoch boundary** so active
  XMSS subtrees certified under the unchanged `consensusSubRootPK` complete the
  current epoch with zero downtime (§3.3 SOP).
- Historical blocks always verify against their own historical epoch/parent state.
  Cached certificate verification MUST include `(domain, signerPK, certID, generation, signerRole, minSubtreeSeqFloor, epoch)`; a cache hit cannot skip these checks.

**Inline certificate delivery and verification order.** Certificates travel on
gossip ahead of use or via `OpPublishSubtreeCert` (`op = 7`). A `BlockProposal`
MUST supply in `inlineCerts` each certificate not already in ancestor state that
is necessary to verify its round-proposal, mint, or PoL/PoU witnesses; a
`BlockFooter` MUST retain certificates needed for its mint and commit witnesses
that are absent from ancestor state. Sort inline certificates by `(candidateID, certID)`,
reject duplicates and unreferenced entries, and cap at `MAX_INLINE_CERTS_PER_BLOCK = 24`.
**Verification order (fail-fast):** When validating a `BlockProposal`, verifiers
MUST locate and verify ONLY the inline/state certificate required for the
outer `ROUND_PROPOSAL` signature **first**, and verify that `ROUND_PROPOSAL`
signature before parsing or verifying `HEADER_MINT` or any PoL/PoU witness
certificates/votes. Stop at the first verification failure, discard the
proposal immediately, and charge verification/malformed failures to the sending
peer's reputation/rate-limit budget.

#### 4.2 Volatile-only signing, `WithStartupAbstention`, and restart recovery

XMSS private material and authentication-path state MUST remain in locked,
non-dumpable volatile memory. `SK_SEED || SK_PRF` is 48 bytes; adding public
`SEED` makes 72 bytes of seed material. No private seed or recoverable leaf
counter may be written to disk, swap, a core dump, hibernation image, or backup.
Generate each tree from fresh OS CSPRNG entropy; timer jitter or a VM generation
ID is not an entropy substitute. Public certificates may persist.

Atomically reserve a leaf before signing. A crash or failed signing attempt
burns the leaf. Retransmission reuses the exact previously signed message and
signature, never signs different bytes with that leaf. At `leafIndex == 60,000`
start background generation/certification of a standby tree. Continue using
the current tree until the standby is valid; switch before exhaustion. If none
is available at exhaustion, abstain. Pre-generation must also begin early
enough for certificate expiry, irrespective of the leaf count.

On restart, discard the entire old tree, synchronize finalized state and public
certificate observations, and select a strictly higher `(generation, subtreeSeq)`
within the `MAX_SUBTREE_SEQ_STEP = 65,536` bound. A durable public sequence
reservation or serialized HSM issuance is permitted; persisted XMSS private
state is not. A wall-clock timestamp alone cannot prove monotonicity.
Conflicting reservations require a new sequence and certificate. A pre-signed
public certificate without its corresponding still-live RAM private tree is
not a restart recovery mechanism.

Tree rotation prevents cryptographic WOTS+ leaf reuse. It does not prevent BFT
double-voting with two different trees. Preserve `WithStartupAbstention` and
`rolldposctx.go`'s `startupAbstention` whenever `eManagerDB` (BoltDB) signing
state is absent or stale: establish `abstainHeight` and
`abstainRound = roundNum + _abstainRounds`, and obey the existing round/lock
signing-state rules before resuming. This applies to minting, proposing and
voting; a new certificate never resets a consensus signing decision. Persistent
public signing decisions are allowed and distinct from XMSS leaf state.

Before secret-key use for every `HEADER_MINT`, `ROUND_PROPOSAL`, and vote,
the signer MUST synchronously commit a public pre-sign reservation to
`eManagerDB`: candidate ID, generation, height, round, kind, document hash,
certificate ID, subtree sequence, and maximum signed height/round (`MaxHeight`,
`MaxRound`). A failed durable write MUST abort signing and poison the in-memory
guard instance. A reservation without a completed signature MUST remain consumed;
only a retained identical signature may be retransmitted. The reservation MUST
preserve lock and round rules across certificate changes. It MUST NOT contain
private seeds or a recoverable private leaf counter. Presence of an older
`_signedVotesKey` alone MUST NOT establish current signing-state knowledge.

**Two deterministic restart recovery modes:**

1. **Mode (i) — Intact durable journal, unfinished-height restart (`tip + 1 == MaxHeight`):**
   If a validator restarts with an intact `eManagerDB` pre-sign journal and
   intact readable consensus lock state (`_lockStateKey`), and the canonical chain
   tip is either caught up (`tip >= MaxHeight`) OR stopped at the single
   unfinished height immediately below the durable watermark (`tip + 1 == MaxHeight`,
   with non-zero `Sequence` and `CertID`), the node does NOT have unknown
   multi-epoch signing history. After discarding any old RAM tree and certifying a
   fresh RAM XMSS tree with `(generation, subtreeSeq) > (lastGen, lastSeq)`:
   - If `tip >= MaxHeight`, synchronized signing resumes normally.
   - If `tip + 1 == MaxHeight`, the guard enters bounded pending-height mode at
     `H = MaxHeight`: for rounds `r <= MaxRound`, it MUST NOT generate fresh
     signatures and MAY retransmit ONLY exact matching retained signatures
     from `eManagerDB` reservations; for rounds `r > MaxRound`, it MAY sign fresh
     messages using the new XMSS tree while obeying the persisted `_lockStateKey`
     and round rules until `H` commits. If `_lockStateKey` is unreadable or
     `tip + 1 < MaxHeight`, fail closed into Mode (ii).

2. **Mode (ii) — Unknown signing history (missing/corrupt journal) & 8+ delegate `ResumeHorizonCertificate`:**
   `onChainOrPersistedWatermark` is the maximum of authenticated finalized
   heights signed by that candidate and durable local pre-sign height.
   - **Single-node or `< 8` simultaneous lost-journal outage (`<= 7` of 24):**
     When fewer than 8 active committee members lose signing state, a node MUST
     synchronize to a finalized epoch strictly beyond the last possible
     pre-outage signing epoch, abstain through that epoch's terminal height,
     and resume only at the following epoch with fresh higher-sequence
     authority. If that horizon cannot be authenticated, remain stopped. The
     existing `3*(n-len(mine)) > 2*n` process-level waiver MUST NOT waive
     abstention for any candidate (including when `len(mine) >= 8` for `n = 24`).
     *Operational note:* because up to 7 simultaneous abstainers leave the
     remaining committee at the exact 17/24 quorum floor with zero remaining
     fault tolerance until the epoch ends, operators MUST protect `eManagerDB`
     on redundant durable storage and stagger node restarts/upgrades.
   - **Correlated `>= 8` delegate lost-journal stall recovery (`ResumeHorizonCertificate`):**
     If **8 or more** of 24 active committee delegates lose `eManagerDB` signing
     state simultaneously (e.g., shared cloud outage or identical crash bug),
     the remaining `< 17` delegates cannot finalize blocks to reach the next
     epoch boundary and the chain stalls at finalized tip `(H_stall, Hash(H_stall))`.
     Recovery proceeds via a **17-of-24 `ResumeHorizonCertificate`**:

     ```text
     ResumeHorizonCertificate = uint64(stalledHeight) || stalledBlockHash(32)
                              || uint64(resumeHeight) || uint32(minResumeRound)
                              || uint64(epochNum) || uint64(nonce) || reasonHash(32)
                              || uint32(signerCount)
                              || concat_sorted(candidateID(20) || uint8(signerRole)
                                               || uint64(generation) || slhSignature(16224))
     ```

     - Signed by **17..24 distinct active members** of the `EpochCommitteeRecord`
       for `epochNum = EpochNum(resumeHeight)`, using `signerRole = 0x02`
       (`consensusSubRootPK`) or `signerRole = 0x01` (`rootPubKey`) under
       FIPS 205 context `IoTeX-PQ-Resume-Horizon-v1` (26 B) over `RESUME_HORIZON`
       (§7), with unquarantined anchor algorithms.
     - Enforce exact invariants: `stalledHeight == H_stall` (canonical finalized
       tip), `stalledBlockHash == Hash(H_stall)`, `resumeHeight == H_stall + 1`,
       and **`minResumeRound`** strictly greater than any round reachable before
       the stall (computed from `RoundInfo(H_stall + 1, coordinationTimeNano)`
       after waiting at least one full round window past the stall so
       `minResumeRound > maxPreCrashRound`, preventing same-`(height, round, kind)`
       double signing).
     - **Operator SOP:** (1) Verify identical finalized `(H_stall, Hash(H_stall))`
       across recovering validators; (2) each recovering validator discards any
       prior XMSS RAM state, generates a fresh XMSS tree, and selects `subtreeSeq`
       strictly above its highest sequence observed in on-chain `_subtreeCert`
       and recent committed blocks + safety margin (or calls `SET_CONSENSUS_SUBROOT`
       with `generation + 1` once resumed if sequence headroom is tight);
       (3) assemble and sign the 17/24 `ResumeHorizonCertificate` binding
       `(H_stall, Hash(H_stall), H_stall + 1, minResumeRound)` and load it at
       startup (`--qcon-resume-cert`); (4) every recovering `PreSignGuard`
       records a fresh pre-sign reservation with `MaxHeight = H_stall + 1` and
       `MaxRound = minResumeRound - 1` (abstaining for all `round < minResumeRound`
       and honoring any PoL/Commit lock presented by surviving nodes); (5) resume
       consensus at `(H_stall + 1, round >= minResumeRound)` and optionally
       submit `SubmitResumeHorizon` (`ActionCore = 65`) for on-chain auditability.

At Stage B and later, `prepareNextProposal` MUST either use `disablePremint`
or assemble only an unsigned core until the parent's finalization inputs and
local signing horizon are known. It MUST NOT allocate a leaf or emit a mint
signature asynchronously for the next height. `CachedMintedBlk` MUST be
discarded when its `certID` is absent from live volatile signer state, or its
parent finalization, generation, epoch window or signing context is stale.
Retained historical signed headers remain independently verifiable. An older
mint leaf MUST NOT be compared with a later local COMMIT cursor; newly signed
COMMIT leaves advance only local anti-regression cursors.

Live-memory snapshots, active-active clones and restoring signer RAM are
forbidden. Detect VM-generation changes before signing where supported; retire
all trees and re-enter startup synchronization/abstention on change. Without
reliable clone detection, deployment MUST prevent cloning operationally.
Neither RAM-only storage nor VMGENID alone guarantees safety against an
undetected live clone.

### 5. Headers, proposals, votes, and finalization

#### 5.1 Wire layout, proto alignment, and distinct signing roles

```
EndorsementV2 = candidateID(20) || certID(32) || uint64(subtreeSeq)
              || uint32(leafIndex) || uint64(timestampNano)
              || xmssSignature(1636)
HeaderSigV2   = certID(32) || uint64(subtreeSeq) || uint32(leafIndex)
              || uint64(timestampNano) || xmssSignature(1636)
```

These fixed sizes are 1,708 and 1,688 bytes, respectively. `HeaderSigV2`'s
candidate ID comes from `BlockHeader.producerCandidateID` (field `4`); it is
not omitted from identity resolution. Inline certificates travel in separate
`repeated bytes inlineCerts` proposal/footer fields, not inside `EndorsementV2`
or `HeaderSigV2`.

**Protobuf alignment (`iotex-proto:pqai` `e2cdc50` + Draft 4 alignment delta).**
This specification aligns normatively with `iotex-proto:pqai` (`e2cdc50`)
additive fields rather than field-length overloading:
- `BlockHeader`: retains `producerPubkey = 2`, `signature = 3`, and adds
  `bytes producerCandidateID = 4`, `bytes pqSignature = 5`.
  - Pre-Stage B (`< QConDualHeight`): fields `4, 5` MUST be empty; fields `2, 3`
    hold classical 65-byte ECDSA pubkey/signature.
  - Stage B (`QConDualHeight <= h < QConPureHeight`): **both** legs are
    mandatory — fields `2, 3` carry the 65-byte ECDSA pubkey/signature over
    `HashHeaderCore()`, and fields `4, 5` carry `candidateID(20)` + `HeaderSigV2(1688)`
    over `HEADER_MINT` (`HashHeaderCore()`), mapped to the same `EpochCommitteeRecord`
    member (`member.OperatorAddr == ECDSA_Address` and `member.CandidateID == producerCandidateID`).
  - Stage C (`>= QConPureHeight`): fields `2, 3` MUST be empty (reject classical
    and mixed headers); fields `4, 5` carry `candidateID(20)` + `HeaderSigV2(1688)`.
- `BlockFooter`: retains `endorsements = 1`, `timestamp = 2`, and adds
  `repeated bytes pqEndorsements = 3`, `bytes epochCheckpoint = 4` (optional
  relay/proof carrier), and `repeated bytes inlineCerts = 5` (pending pre-merge
  `iotex-proto` alignment commit).
- `BlockProposal`: retains `block = 1`, `endorsements = 2`, and adds
  `repeated bytes pqEndorsements = 3`, `uint32 round = 4`, `uint32 polRound = 5`,
  `bool hasPol = 6` (`e2cdc50`), plus pre-merge alignment fields `uint32 polMode = 7`,
  `bytes polDigest = 8`, `repeated bytes inlineCerts = 9` (until `7–9` land,
  implementations derive `polMode`/`polDigest` deterministically from `hasPol`
  and `pqProofOfLock` and MUST align `iotex-proto` before merge so proposals
  explicitly tag `polMode` and carry `inlineCerts`).
- `ConsensusMessage`: retains `height = 1`, `endorsement = 2`, and adds
  `uint32 round = 3`, `bytes pqEndorsement = 4`, `bytes epochCheckpoint = 5`,
  plus pre-merge alignment field `repeated bytes inlineCerts = 6`.
- `ActionCore`: `bindCandidateGuard = 61`, `guardedCandidateOp = 62`,
  `submitEpochCheckpoint = 63` (`e2cdc50`), `emergencyElectionFreeze = 64`,
  `submitResumeHorizon = 65` (§3.1 Unified Allocation Table).

```protobuf
message SubmitEpochCheckpoint {
  bytes checkpoint = 1;
  bool isFallback = 2; // false = EpochFinalityCheckpoint (epoch e); true = FallbackEpochCheckpoint (epoch >= e+1)
}
message SubmitResumeHorizon {
  bytes certificate = 1; // 17/24 ResumeHorizonCertificate audit payload
}
```

| `msgKind` | Signer, deterministic `timestampNano`, and `documentHash` |
|---|---|
| `0x10 HEADER_MINT` | Original minting proposer; `timestampNano = blockHeader.Timestamp()` (`roundStartTime`); `B.HashHeaderCore()` (32-byte BLAKE2b-256). Signed once. |
| `0x11 ROUND_PROPOSAL` | Designated proposer for `(height, round)`; `timestampNano = roundStartTime`; `SHA-256(B.HashBlock()(32) \|\| uint8(polMode) \|\| polDigest(32))`. |
| `0x00 PROPOSAL_VOTE` | Committee member; `timestampNano = roundStartTime + AcceptBlockTTL(height)`; `B.HashBlock()(32)` or `NIL_DOCUMENT_HASH`. |
| `0x01 LOCK_VOTE` | Committee member; `timestampNano = roundStartTime + AcceptBlockTTL(height) + AcceptProposalEndorsementTTL(height)`; `B.HashBlock()(32)` (never `NIL_DOCUMENT_HASH`). |
| `0x02 COMMIT_VOTE` | Committee member; `timestampNano = roundStartTime + AcceptBlockTTL(height) + AcceptProposalEndorsementTTL(height) + AcceptLockEndorsementTTL(height)`; `B.HashBlock()(32)` (never `NIL_DOCUMENT_HASH`). |

**Strict `(height, round, msgKind, timestampNano)` binding.** For EVERY consensus
message kind (`0x10`, `0x11`, `0x00`, `0x01`, `0x02`), verifiers MUST require:
1. `round == RoundInfo(height, timestampNano)` (and for `HEADER_MINT` /
   `ROUND_PROPOSAL`, the signer equals the designated proposer `proposer`
   returned by `RoundInfo(height, timestampNano)`), AND
2. `timestampNano` MUST equal the exact deterministic per-kind timestamp above
   (`roundStartTime + expectedKindOffset(height, msgKind)`), matching
   `newEndorsement`'s offset schedule (`AcceptBlockTTL`, `AcceptProposalEndorsementTTL`,
   `AcceptLockEndorsementTTL`) for `height`. Unknown kinds, non-representable
   timestamps, mismatched offsets, and round overflow are invalid. This prevents
   a signer from varying `timestampNano` inside a round window to evade
   `SlashableDoubleVoteProof`.

**`NIL_DOCUMENT_HASH` restriction.** `NIL_DOCUMENT_HASH = 0^32` represents the
legacy zero-byte empty-block hash **solely for `PROPOSAL_VOTE (0x00)`**
timeout/unlock votes (`NewLockEndorsement` in `iotex-core` never signs an empty
LOCK hash). An empty wire `PROPOSAL_VOTE` MUST be mapped to `0^32`.
**`LOCK_VOTE (0x01)`, `COMMIT_VOTE (0x02)`, `HEADER_MINT (0x10)`, and
`ROUND_PROPOSAL (0x11)` MUST REJECT `NIL_DOCUMENT_HASH` (`0^32`)** and any real
block hash colliding with `0^32`. Empty `PROPOSAL_VOTE`s do not mint, lock, or
finalize a block.

**Stage B `ECDSA ∧ XMSS` pairing.** In Stage B, `ConsensusMessage` pairs
`endorsement` (field `2`, ECDSA over classical `endorsementDigest(doc, timestamp) = Hash256b(doc.Hash() || uint64_le(unixSec) || uint32_le(unixNano))`)
with `pqEndorsement` (field `4`, 1,708 B `EndorsementV2` over `VOTE_MSG`).
Similarly, `BlockProposal` and `BlockFooter` pair `endorsements` with
`pqEndorsements`. Both legs MUST verify and resolve to the same committee
member; stripping either leg causes rejection (DoS only, never single-leg fallback).

In Stage C, dispatch strictly rejects classical header keys/signatures (`fields 2, 3`)
and classical `endorsement`/`endorsements`. Preserve raw header fields for
serialization/hashing rather than converting `candidateID` into a crypto public
key. `Header.PublicKey()` returns nil when classical pubkey is absent (unless
populated ephemerally in memory via resolved `SetProducerAddress`), and all
callers must handle the nil `ClassicalPublicKey()` path cleanly.

**EVM `COINBASE` and producer resolution.** `BlockCtx.Producer` resolves the
header's `candidateID(20)` through the epoch committee snapshot (`EpochCommitteeRecord`):
EVM `COINBASE` is `candidate.Reward` if `RewardAddressUpdated`, otherwise
`candidate.Operator`. This is an IIP-66 resolution rule, distinct from the
legacy `CandidateRewardAddress` helper (whose legacy fallback when `!RewardAddressUpdated`
is `Owner`). Rewarding block-reward attribution and slasher productivity use
`candidateID`; payout resolution separately retains `IIP-59` routing rules.
The later round proposer never replaces the mint producer. Indexers, APIs,
block validation, EVM context, rewards and productivity MUST stop assuming that
`PublicKey().Address()` exists for every header.

**Proof of lock.** If delegate A mints block `X` in round `r0`, a later delegate `B`
may re-propose the exact block `X` in `r1`. It MUST preserve all header and body
bytes, the mint signature and `B.HashBlock()` so `r0` lock evidence remains valid.
Only the outer `ROUND_PROPOSAL` endorsement changes. This is the path implemented
by `ProofOfLock` and `round.Block(HashOfBlockInLock())` in `rolldposctx.go`.

`ROUND_PROPOSAL` commits to explicit `polMode`: `0x00 = NONE`,
`0x01 = LOCK_QUORUM`, `0x02 = UNLOCK_QUORUM`; unknown modes are invalid.
For a fresh mint without a proof, mode is `NONE`, `polDigest = 0^32`, and the
proof MUST be empty. `NONE` MUST NOT bypass a receiver's existing lock rules.
For a locked re-proposal use `LOCK_QUORUM` and validate the proof first using
the existing proof-of-lock quorum semantics: a single-round `PROPOSAL` quorum,
possibly complemented by `COMMIT` votes, or a `COMMIT` quorum; `LOCK` votes alone
are not a transferable proof. All refer to `X`, and the proof round precedes the
new proposal round except the already-decided `COMMIT` case. Count distinct
candidates, never signatures. For `UNLOCK_QUORUM`, require at least 17 distinct
epoch committee candidates' `PROPOSAL_VOTE` signatures for `NIL_DOCUMENT_HASH`, at
this height and one `pouRound` strictly before the proposal round. Apply
`verifyProofOfUnlock`'s lock-release round checks; a proof older than the
applicable lock MUST NOT release it. The freshly minted block carries this
`proofOfUnlock`; its real hash need not equal the NIL votes' document. `LOCK` or
`COMMIT` votes MUST NOT substitute for these empty `PROPOSAL` votes. A proof and
mode mismatch is invalid.

```
polDigest = SHA-256(uint8(polMode) || uint32(tupleCount)
          || concat_sorted(candidateID(20) || certID(32) || uint32(leafIndex)))
```

Sort lexicographically by raw tuple bytes; reject duplicate tuples and multiple
entries for a candidate. Each tuple names its supplied, fully verified vote,
including its height, round and kind. The proof accompanies the proposal; the
digest is not a substitute for verifying it. This fixed encoding never uses
legacy proposal/vote protobuf hashes.

`LoadFromBlockHeaderProto` MUST dispatch on validated fork height: decode
pre-Stage-B headers using the legacy path; validate both classical and PQ fields
in Stage B; accept `producerCandidateID` + `HeaderSigV2` exclusively in Stage C.
Unknown lengths and mixed forms MUST fail. `Header.VerifySignature()` MUST be
split into legacy verification and a context-aware PQ path receiving parent
guard, certificate, and `EpochCommitteeRecord` state. A nil `pubkey` alone MUST
NOT reject a valid Stage C header, and MUST NOT imply successful verification.
Block sync, consensus validation, footer decoding and producer resolution MUST
use this same dispatch. Round-trip encoding MUST preserve the original header
hash; pruned records MUST never enter the full-header verification path.

#### 5.2 Verification, non-stateful footers, and slashable evidence

Check lengths, kind, height/round, deterministic per-kind timestamp, epoch
membership, designated proposer where applicable, certificate availability,
`(generation, subtreeSeq)` validity, and leaf index before XMSS verification.
Verify `ROUND_PROPOSAL` certificate and signature first (fail fast on first
error, charging failures to the sending peer, §4.1). Verify over `VOTE_MSG` (§7),
not a legacy vote hash. Stage B enforces strict **`ECDSA ∧ XMSS` (`AND` logic)**,
rejecting whenever either leg is missing or fails. Quorums require `17` distinct
active candidate IDs (from the `17..24` active members in `EpochCommitteeRecord`).

**Non-stateful `BlockFooter`s and deterministic consensus state (`DeltaStateDigest`).**
Because different validators and syncing peers can hold any valid 17-to-24
subset of `COMMIT` endorsements in `BlockFooter(H-1)` (`C(24, 17) = 346,104`
subsets of size 17 alone) and `BlockFooter` is unhashed by `HashBlock()`:
- **`BlockFooter` `COMMIT` endorsements and footer-carried inline certificates
  MUST NOT write to consensus state (`StateDB` / `Erigon` `StateManager`) or affect
  `DeltaStateDigest`!**
- `BlockFooter` `COMMIT` endorsements remain strictly non-hashed finality proofs
  and local admission/anti-regression hints (updating local `ConsensusCursorStore`
  in `eManagerDB` / consensus DB alongside committed `HeaderSigV2`, never consensus
  state).
- All on-chain certificate registrations, `(generation, subtreeSeq)` reservations,
  `UsedXMSSKey` tombstones, and epoch finality checkpoints MUST enter consensus
  state (`DeltaStateDigest`) **exclusively** via deterministic ordered transactions
  inside `BlockBody.Actions` (`GuardedCandidateOp` `op = 7` `PUBLISH_SUBTREE_CERT`,
  `op = 6` `SET_CONSENSUS_SUBROOT`, and `SubmitEpochCheckpoint` `ActionCore = 63`).
- Inline certificates in `BlockProposal` / `BlockFooter` serve only to verify
  their accompanying witnesses and MUST NOT mutate `StateManager`.

For newly observed local `COMMIT` endorsements, a node's local `ConsensusCursor`
advances monotonically by `(generation, subtreeSeq, leafIndex)`. `HEADER_MINT`
and historical `ProofOfLock` witnesses are validated against their signing-round
context and MUST NOT be rejected solely because a later local `COMMIT` cursor
moved ahead. Unknown same-`(generation, subtreeSeq)` certificates cannot
supersede known ones.

`SlashableLeafReuseProof` contains a certificate and two complete, valid,
distinct `VOTE_MSG` payloads and signatures with the same `(certID, leafIndex)`.
Identical retransmissions are not evidence. On verified evidence, immediately
blacklist that `certID` locally and invoke the slash/probation evidence hook.
`SlashableDoubleVoteProof` contains two valid signatures for the same
`candidateID, height, round, msgKind`, but different `documentHash` values
(enforced cleanly by Q1's unique deterministic `(height, round, msgKind, timestampNano)`
binding), even across different `certID`s or generations. Both issuers must have
been valid in the respective signing contexts; include certificates and
historical state proofs as needed. Startup abstention is mandatory even when
neither proof has yet been observed.

Gossip timing MUST NOT mutate consensus state or retroactively invalidate
finalized blocks. A consensus blacklist/slash requires evidence finalized by
a deterministic protocol transition; its penalty and evidence serialization
must be supplied by the activation release. Local blacklisting prevents further
live use, not historical replay. No unsupported automatic economic penalty is
implied by the current slasher implementation.

### 6. Epoch finality checkpoints, `SMT-256` state commitment, and pruning

Let `H_e = EpochStartHeight(e+1) - 1`. Commit `H_e` through normal XMSS BFT
first. Only afterwards do epoch `e` delegates broadcast `EPOCH_FINAL` signed by
the PoP-verified `consensusSubRootPK` frozen in `EpochCommitteeRecord(e)`. Cold
roots do not substitute for these primary checkpoint signatures. Later key
rotations must not change the historical checkpoint verification key. Nodes MUST
preserve the ability to finish the outgoing epoch checkpoint before retiring a
key.

This adds zero SLH-DSA work to `H_e`'s 450 ms `CommitTTL` or the `PutPollResult`
path at `H_e+1`. Obtain `nextEpochCommitteeRoot` from the finalized `H_e+1` poll
result before signing. Starting at `H_e+2`, any proposer or relayer holding at
least 17 valid distinct epoch `e` signatures submits **`SubmitEpochCheckpoint`**
(`ActionCore = 63`) in `BlockBody.Actions` (deterministic, included in `txRoot`
and `DeltaStateDigest`, writing `_epochCheckpoint = 17` and emitting
`EpochCheckpointSubmitted`). Proposers SHOULD prioritize including outstanding
checkpoints oldest epoch first (`MAX_CHECKPOINTS_PER_BLOCK = 1`). `BlockFooter.epochCheckpoint`
and `ConsensusMessage.epochCheckpoint` remain optional non-stateful proof/gossip
relays.

**Non-blocking `e+2` rule and `e+1`+ fallback co-signing.**
1. **Never halt validity or liveness:** A missing checkpoint for epoch `e`
   **MUST NOT invalidate blocks or halt consensus** in epoch `e+2` or any later
   epoch. All block validity, transactions, and rotations continue uninterrupted.
   Missing epoch `e` checkpoint blocks **ONLY** (a) historical XMSS witness /
   header pruning for epoch `e` (and subsequent uncheckpointed epochs), and
   (b) pruned light-client finality proofs covering epoch `e`.
2. **Fallback co-signing after `CHECKPOINT_FALLBACK_DELAY = 720` blocks:** If
   `EpochCheckpoint(e)` is still absent on-chain at height
   `blockHeight >= H_e + 2 + CHECKPOINT_FALLBACK_DELAY` (i.e., half an epoch /
   ~30 minutes into epoch `e+1` onward), `SubmitEpochCheckpoint` (`ActionCore = 63`,
   `isFallback = true`) accepts a **`FallbackEpochCheckpoint`** signed by
   **17..24 distinct active members of the current block's active committee**
   (`EpochCommitteeRecord(signingEpoch)`, where `signingEpoch == EpochNum(blockHeight) >= e + 1`)
   over `EPOCH_FINAL_FALLBACK` (`IoTeX-PQ-Epoch-Fallback-v1`, 26 B, §7),
   authenticated against the archived historical `H_e` hash, `H_e` `SMT-256`
   `epochStateCommitment`, and `H_e+1` `nextEpochCommitteeRoot`.

```text
EpochFinalityCheckpoint = uint64(epochNum) || uint64(terminalHeight)
                       || terminalBlockHash(32) || epochStateCommitment(32)
                       || nextEpochCommitteeRoot(32) || uint32(signerCount)
                       || concat_sorted(candidateID(20) || uint64(generation)
                                        || slhSignature(16224))

FallbackEpochCheckpoint = uint8(version = 2) || uint64(epochNum)
                       || uint64(signingEpoch) || uint64(terminalHeight)
                       || terminalBlockHash(32) || epochStateCommitment(32)
                       || nextEpochCommitteeRoot(32) || uint32(signerCount)
                       || concat_sorted(candidateID(20) || uint64(generation)
                                        || slhSignature(16224))
```

Require the exact terminal height/hash (`H_e`, `Hash(H_e)`), `epochStateCommitment`
defined normatively below, and `nextEpochCommitteeRoot` from `H_e+1`. A backend's
native commitment root or `Header.DeltaStateDigest` MUST NOT substitute for
`epochStateCommitment`. `nextEpochCommitteeRoot` is
`SHA-256(uint32(count) || concat(entries))`, where `count <= 24` follows
canonical poll/proposer order, at least `17` entries carry active valid
PQ consensus authority, and each entry is:
`candidateID(20) || operator(20) || reward(20) || bool(RewardAddressUpdated)
|| uint64(generation) || uint32(subRootAlgID) || bytes(consensusSubRootPK)`.
That order commits to scheduling as well as membership.

**Normative `epochStateCommitment` (Incremental `SMT-256`).**
`epochStateCommitment` is **normatively** the root hash of the canonical 256-bit
binary SHA-256 Sparse Merkle Tree (`SMT-256`, matching `pkg/pqcrypto/qcon/smt.go`)
computed over the backend-independent logical state immediately after executing
`H_e` (and before executing `H_e+1`):

- **Domain-separated leaf and node hashes:**
  - `leafKey(ns, key)    = SHA-256("IoTeX-PQ-SMT-Key-v1" || bytes(ns) || bytes(key))`
    where `"IoTeX-PQ-SMT-Key-v1"` is the 19-byte literal ASCII prefix without
    length prefix, followed by `bytes(ns) = uint32(len(ns)) || ns` and
    `bytes(key) = uint32(len(key)) || key`.
  - `leafHash(value)     = SHA-256("IoTeX-PQ-SMT-Val-v1" || bytes(value))`
    for present records (`"IoTeX-PQ-SMT-Val-v1"` = 19 ASCII bytes + `uint32(len(value)) || value`);
    absent or deleted leaves have value `emptyHash[0] = 0^32`.
  - `nodeHash(left, rig) = SHA-256("IoTeX-PQ-SMT-Node-v1" || left(32) || right(32))`
    where `"IoTeX-PQ-SMT-Node-v1"` is 20 ASCII bytes directly concatenated with raw
    32-byte child hashes.
- **Bit ordering and empty-subtree constants:**
  - Bit `d` (`0 <= d <= 255`, root to leaf) is `(leafKey[d/8] >> (7 - (d % 8))) & 1`
    (`0` = left child, `1` = right child).
  - Empty subtree of height `h` (`h = 0` leaf, `h = 256` root):
    - `emptyHash[0] = 0000000000000000000000000000000000000000000000000000000000000000`
    - `emptyHash[1] = 4fafc12fea568ecef3371f7ccf274658729e4eab90a227aaf761554cb425f216`
    - `emptyHash[2] = 175006a42d3de1b8e5285a29e613be9ba8073e196ffed852c0c610d7a9826801`
    - `emptyHash[h] = nodeHash(emptyHash[h-1], emptyHash[h-1])`
    - `emptyHash[256] (empty tree root) = 845b988abd25a30003e3c343571d14ac4f7e07c98b08f84dbc88595994aaebef`
- **Canonical `SMTProof` wire format (for pruned state verification):**
  - Siblings run root-to-leaf (`depth = 0..255`), omitting any sibling equal to
    `emptyHash[255 - depth]`; let `k = len(siblings)` (`0 <= k <= 256`).
  - `0 <= k <= 254`: `Mask(32) || concat(siblings)` (`32 + 32*k <= 8,160` bytes),
    where bit `d` (MSB-first in `Mask[d/8]`, `1 << (7 - (d % 8))`) is set iff
    the sibling at depth `d` is non-empty.
  - `k == 255`: `uint8(omittedDepth) || concat(siblings)` (`8,161` bytes).
  - `k == 256`: `concat(siblings)` (`8,192` bytes, `8 KiB` hard worst-case bound).
- **Logical export seeding and per-block maintenance:**
  - The integration MUST pin an exhaustive versioned logical export manifest
    covering accounts, contract code/storage, staking, poll, rewarding, and all
    protocol state. Exclude caches, local signing journals, physical trie nodes,
    and derived database indices; no consensus record may be omitted. Erigon's
    synthetic `ObjectStorageRegistry` contracts MUST be decoded into their
    canonical logical records exactly once, never hashed again as extra EVM
    state. Genuine EVM contracts remain included. Every new record type requires
    `RegisterObjectStorage` plus a reversible logical export adapter.
  - At `QConDualHeight` (or pre-fork snapshot seeding height), both `stateDB`
    and `Erigon` seed `SMT-256` from the deterministic logical state records
    (for mainnet scale `~10^6–10^7` logical keys, offline/pre-fork export +
    `SMT-256` construction completes in tens of seconds to a few minutes on NVMe
    SSD multi-core nodes and can be pre-computed cleanly prior to the fork height).
  - Every subsequent block `H` updates `SMT-256` incrementally from the sorted,
    deduplicated logical `WorkingSet` write queue (`(Namespace, Key, Value, Delete)`),
    requiring `O(|writes|)` updates (`<= 256` SHA-256 evaluations per modified key,
    typically `< 40` compressed-path / `< 0.1 ms` per key = single-digit
    milliseconds per block on SHA-NI / ARMv8 SHA2). Flat whole-state SHA-256
    hashing is NOT `epochStateCommitment` and MUST NOT be substituted.

Mixed `stateDB`/`Erigon` committees MUST obtain at least 17 identical
checkpoint transcripts before anchoring `SubmitEpochCheckpoint`. Different
native backend roots MUST NOT create two checkpoint domains or lower the quorum
threshold.

Signers are sorted by candidate ID, with one entry per candidate, and count
between 17 and 24. There can be different valid quorum subsets; canonical means
unique encoding of the selected set, not a globally unique signature set.
The first valid on-chain checkpoint for `e` is final; subsequent checkpoints for
`e` are invalid (`ErrGuardMismatch`; identical replay is idempotent). Persist
it under `_epochCheckpoint = 17` atomically with its containing block via
`SubmitEpochCheckpoint`.

Until `e`'s checkpoint is finalized on-chain, nodes MUST NOT prune XMSS witnesses
for `e`. Once finalized, non-archival nodes MAY prune witnesses for `e` only when
at least `FINALITY_RETENTION_EPOCHS = 720` later epochs have completed. Retain
headers/core data, original block hashes, signer/certificate/index/timestamp
metadata, committee/key history, checkpoints, certificates, `SMT-256` roots,
and proofs needed to authenticate checkpointed history. Pruning also removes
old header XMSS signature bytes; because these participate in the block hash,
a pruned header is an explicitly marked compact record, not a complete header
that can be reserialized and rehashed. APIs MUST distinguish them. Archival
nodes retain originals for full replay.

#### 6.1 Epoch-Start Quarantine Snapshot & Shared IIP-67 Backstop Contract

To anchor IIP-67 §5.3's emergency circuit breaker (`quarantineScheme`) deterministically
across Mainnet and `BunkerNet`, IIP-66 and IIP-67 share the following byte-identical
snapshot and signing contract:

1. **Nine-field `IoTeX-IIP67-Quarantine-v3` digest.** Seven action fields (scheme,
   code hash, epoch, validator-set hash, nonce, deadline, and reason hash) plus two
   deployment-domain fields (`evmChainId` and `CIPHER_REGISTRY_ADDR`) follow the literal
   ASCII tag without a NUL terminator or ABI padding:

   ```text
   D = SHA256("IoTeX-IIP67-Quarantine-v3"
       || uint64_be(evmChainId) || bytes20(CIPHER_REGISTRY_ADDR)
       || uint16_be(schemeId) || bytes32(codeHash)
       || uint64_be(epoch) || bytes32(validatorSetHash)
       || uint64_be(quarantineNonce) || uint64_be(deadlineBlock)
       || bytes32(reasonHash))
   ```

   The executing `CipherRegistry` MUST require its own `evmChainId` and address, the
   immutable `codeHash`, the current epoch and snapshot `validatorSetHash`, the next
   valid per-scheme `quarantineNonce`, and `block.number <= deadlineBlock`; reject
   duplicates, nonmembers, and stale fields; require at least **17** distinct identities
   from the `activeCount` (`17 <= activeCount <= 24`) active snapshot members;
   verify **per-role surviving anchor availability** (§2); and increment
   `quarantineNonce` atomically on success. New actions MUST NOT accept the v1 digest.

2. **Epoch-start snapshot and `validatorSetHash`.** Install an authenticated epoch-start
   identity, key, and activation-stage snapshot before the epoch's first transaction.
   Slots MUST use consensus-installed order, never signature arrival order:

   ```text
   validatorSetHash = keccak256(
       "IoTeX-IIP66-EpochValidatorSet-v1" || uint64_be(epoch)
       || uint8(activeCount)
       || concat_{slot=0..activeCount-1}(
            uint8(slot) || bytes20(operatorAddr)
            || uint16_be(quarantineAuthAlgId)
            || bytes32(quarantineAuthKeyHash)))
   ```

   `activeCount` MUST satisfy **`17 <= activeCount <= 24`** (supporting degraded
   committees under §1, with only active unrevoked PQ-authorized seats counted in
   `activeCount` at Stage B+); all `operatorAddr` values MUST be distinct.
   `quarantineAuthKeyHash = keccak256(canonicalPublicKeyBytes)`, where classical public
   keys use 65-byte uncompressed SEC1 encoding and `SLH-DSA-SHA2-192s` uses its canonical
   48-byte encoding. The installed stage selects one quarantine-authority key per slot.
   Stage and complete key bytes MUST be authenticated snapshot metadata;
   `validatorSetHash` commits to the selected authority projection and MUST NOT be aliased
   to `nextEpochCommitteeRoot` or a mutable parent-state key lookup. An executing action
   MUST additionally reject currently revoked or quarantined authority; snapshot pinning is
   not a bypass. Old-epoch attestations expire at the epoch boundary even if the same
   identities recur. Stage changes affecting this profile MUST occur at an epoch boundary.

3. **Stage B+ (`QConDualHeight`) signing (`0x0012` pure FIPS 205).** At and after
   `QConDualHeight` (Stage B), every epoch snapshot MUST select
   `quarantineAuthAlgId = 0x0012` (`SLH-DSA-SHA2-192s`) using the delegate's
   authenticated `consensusSubRootPK` (or an explicitly enrolled dedicated semi-cold
   `quarantineAuthKey` if configured by a deployment profile that separates online
   consensus from governance quarantine without altering `D`). Reject `0x0000`
   without fallback, including otherwise well-formed attestations created before
   the boundary. Require at least 17 distinct active members of the `17..24`-member
   snapshot using FIPS 205 **pure** `SLH-DSA-SHA2-192s` over the 32-byte `D`, using
   the exact **22-byte** ASCII context `IoTeX-PQ-Quarantine-v1` (outer FIPS 205
   pure-mode framing begins `0x00 || 0x16 || ctx`). Reject hash/prehash mode
   substitutions and consensus XMSS leaf signatures for this backstop.
   *Key-role note:* using online/HSM `consensusSubRootPK` enables sub-hour emergency
   quarantine without assembling 17 air-gapped cold roots, while terminal
   quarantine + per-role anchor survival (§2) prevents a compromised 17/24 sub-root
   coalition from downgrading scheme security; deployments preferring stricter
   separation MAY enroll a dedicated `quarantineAuthKey` in `IoTeX-IIP66-EpochValidatorSet-v1`.

4. **Pre-Stage-B (`< QConDualHeight`) transitional signing (`0x0000` EIP-191).** Strictly
   before `QConDualHeight` (including `BunkerNet` prior to Stage B and Stage A
   `QConGuardHeight`), the snapshot MUST set `quarantineAuthAlgId = 0x0000`
   (`CLASSICAL_SECP256K1_TRANSITIONAL`, intentionally outside the `0x0001..0xFFFF` PQ
   `schemeId` range so it shares a single unified `uint16` field with
   `0x0012 = SLH-DSA-SHA2-192s` without colliding with `0x0001 = ML-DSA-44`). Under this
   unambiguous EIP-191 profile, signatures MUST authenticate
   `keccak256(0x19 || ASCII("Ethereum Signed Message:\n32") || D)` (where `\n` denotes
   the single byte `0x0a`), encoded as `r(32) || s(32) || v(1)` with `v ∈ {27, 28}`,
   valid nonzero scalars, and low `s`; `ecrecover` MUST match both the pinned classical
   public key and `operatorAddr`. Bare ECDSA over raw `D` MUST NOT be accepted, and
   verifiers MUST NOT try both. `QConDualHeight` (Stage B) removes this transitional
   authority at the epoch boundary without fallback, installing the new snapshot before
   executing any transaction at that height.

#### 6.2 `EmergencyElectionFreeze` (Post-Break Election Capture Defense)

To defeat post-break election capture before `IIP-64 §6.2`'s emergency account-hold
fork deploys (which takes 48 hours to 2 weeks, versus ~1 hour / 1,440 blocks for
a Roll-DPoS poll shift), `ActionCore` tag `64` provides an immediate on-chain
circuit breaker **`EmergencyElectionFreeze`**:

```protobuf
message EmergencyElectionFreeze {
  uint64 epoch = 1;
  uint64 snapshotHeight = 2;
  bytes snapshotHash = 3;         // 32 bytes
  uint64 freezeUntilHeight = 4;
  bytes reasonHash = 5;           // 32 bytes
  repeated ElectionFreezeSigner signers = 6; // 17..24 sorted by candidateID
}
message ElectionFreezeSigner {
  bytes candidateID = 1;          // 20 bytes
  uint32 signerRole = 2;          // 0x01 = cold root, 0x02 = consensus sub-root
  uint64 generation = 3;
  bytes slhSignature = 4;         // 16,224 bytes over ELECTION_FREEZE
}
```

**Normative rules for `EmergencyElectionFreeze`:**
1. **Authorization and pre-execution checks:** `epoch` MUST equal the executing
   block's epoch; `0 < snapshotHeight < currentHeight`; `snapshotHash` MUST
   equal `GetBlockHash(snapshotHeight)`; `currentHeight < freezeUntilHeight <= currentHeight + MAX_EMERGENCY_FREEZE_BLOCKS`
   (`MAX_EMERGENCY_FREEZE_BLOCKS = 483,840`, ~14 days at 2.5 s/block).
   Verify **17 to 24** distinct active members of `EpochCommitteeRecord(epoch)`,
   sorted strictly ascending by `candidateID`, each signing `ELECTION_FREEZE` (§7)
   under FIPS 205 pure context `IoTeX-PQ-Election-Freeze-v1` (27 B) using either
   their snapshot-pinned `consensusSubRootPK` (`signerRole = 0x02`) or cold
   `rootPubKey` (`signerRole = 0x01`), where the signing key's algorithm is
   currently `TIER_2_ANCHOR` (and unrevoked).
2. **State transition at trigger block `H_trig`:** Writes `ElectionFreezeState`
   under `_electionFreeze = 22` (`active = true`, `triggerHeight = H_trig`,
   `preTriggerPollHeight` = the height of the latest finalized pre-trigger poll
   snapshot `<= snapshotHeight`, `freezeUntilHeight`, `frozenEpoch = epoch`,
   `reasonHash`).
3. **Deterministic delegate selection from block `H_trig + 1` until `freezeUntilHeight`
   (or until lifted by an `IIP-64 §6.2` emergency hold fork):**
   - Anchor baseline candidates and election vote weights to the finalized
     snapshot at `preTriggerPollHeight`.
   - **Ignore post-trigger ECDSA-only stake & registration changes:** Any
     `StakeCreate`, `StakeAddDeposit` on an unguarded bucket, `StakeChangeCandidate`
     on an unguarded bucket, `StakeRestake` on an unguarded bucket, unguarded
     `CandidateRegister` (or guard bindings on post-trigger candidates that were
     not registered/guarded prior to `H_trig`), and contract-staking deltas from
     non-PQ-guarded sources occurring at `height >= H_trig` MUST NOT modify
     candidate election weights or admit new candidates into poll snapshots.
     Unmigrated voters' votes stay exactly where they stood at `preTriggerPollHeight`.
   - **Admit ONLY pre-trigger PQ-guarded weight changes:** Weight updates from
     buckets whose `IIP-65` `BucketGuard` / `BucketGuardV2` was bound strictly
     before `H_trig` (`guard.BoundHeight < H_trig`, authorized by `GuardedBucketOp`)
     and candidate lifecycle/self-stake updates on candidates whose `CandidateGuardRecord`
     was bound strictly before `H_trig` (`candGuard.BoundHeight < H_trig`,
     authorized by `GuardedCandidateOp` or scheduled `IIP-61` deactivation exits)
     apply deterministically on top of the `preTriggerPollHeight` snapshot.
4. Once `IIP-64 §6.2`'s emergency account hold takes effect (or `height >= freezeUntilHeight`),
   normal poll calculation resumes against the post-hold state.

### 7. Signed transcripts

FIPS 205 adds `0x00 || uint8(len(ctx)) || ctx` for pure signing. Each transcript
has its own ASCII context. No further message tag is included. A deployed
layout change requires a new context version; draft layouts were never deployed.

| FIPS 205 context | Transcript | Exact length |
|---|---|---|
| `IoTeX-PQ-Cand-Accept-v1` | `CAND_ACCEPT` | 23 B |
| `IoTeX-PQ-Cand-Call-v1` | `CAND_CALL` | 21 B |
| `IoTeX-PQ-Cand-SubRoot-v1` | `SUBROOT_ACCEPT` | 24 B |
| `IoTeX-PQ-Subtree-Cert-v1` | `SUBTREE_CERT` | 24 B |
| `IoTeX-PQ-Epoch-Final-v1` | `EPOCH_FINAL` | 23 B |
| `IoTeX-PQ-Peer-Cert-v1` | `PEER_CERT` | 21 B |
| `IoTeX-PQ-Quarantine-v1` | `QUARANTINE` | 22 B |
| `IoTeX-P2P-Exporter-Auth-v1` | P2P RFC 9266 exporter channel binding (§8) | 26 B |
| `IoTeX-PQ-Election-Freeze-v1` | `ELECTION_FREEZE` (§6.2) | 27 B |
| `IoTeX-PQ-Resume-Horizon-v1` | `RESUME_HORIZON` (§4.2) | 26 B |
| `IoTeX-PQ-Epoch-Fallback-v1` | `EPOCH_FINAL_FALLBACK` (§6) | 26 B |
| `IoTeX-PQ-Endorser-Consent-v1` | `ENDORSER_CONSENT` (§3.2) | 28 B |

The chain domain is:

```
qconDomain = SHA-256("IoTeX-PQ-Consensus-Domain-v1"
                  || uint32(chainID) || genesisHash(32))
```

Use native `BlockchainCtx.ChainID`, not the EVM network ID. `genesisHash` is
`block.GenesisHash()` / `genesis.Genesis.Hash()`, as in IIP-65 §7. Hardfork
heights do not change it. A divergent chain sharing this genesis must change
its native chain ID to obtain replay separation.

| Network | chainID | genesisHash | qconDomain |
|---|---|---|---|
| Mainnet | 1 | `b337983730981c2d50f114eed5da9dd20b83c8c5e130beefdb3001dc858cfe8b` | `4b70545d6d93cab4cb3eddcf511f892e38b45c5cf72cca9ab0b3bc1a73cbd154` |
| Testnet | 2 | `5e31a9f95ca4de82bd6f5ed9b465c6474bba27f1c5d31747393a555ce1f41607` | `7130591019bb75ee91c56664fe9716836fd6474f90f0315f25e8f4e9ccc45090` |

`BunkerNet` MUST use `BUNKERNET_NATIVE_CHAIN_ID = 3`, not its EVM ChainID `4691`.
Its deployment MUST publish the pinned `block.GenesisHash()` and the exact
`SHA-256("IoTeX-PQ-Consensus-Domain-v1" || uint32(3) || genesisHash(32))`
vector before activation; neither the Mainnet nor Testnet genesis is implied.

`QUARANTINE` signs the exact 32-byte `D` (`quarantineDigest`) specified in §6.1 and
IIP-67 §5.3 (`IoTeX-IIP67-Quarantine-v3`). At and after `QConDualHeight` (Stage B),
each delegate signs using its snapshot-pinned `consensusSubRootPK` (`0x0012`) with
`IoTeX-PQ-Quarantine-v1` (22 B); strictly before `QConDualHeight`, the snapshot sets
`0x0000` and enforces the §6.1 EIP-191 transitional profile.

```
CAND_CALL = qconDomain(32) || candidateID(20) || owner(20)
          || uint64(generation) || uint64(nonce) || uint64(deadline)
          || uint64(anchorHeight) || anchorHash(32) || uint32(op)
          || bytes(opPayload) || bytes(sponsor)

CAND_ACCEPT = qconDomain(32) || candidateID(20) || uint64(newGeneration)
            || resultingOwner(20) || uint32(rootAlgID) || bytes(rootPubKey)
            || callHash(64)

SUBROOT_ACCEPT = qconDomain(32) || candidateID(20) || uint64(targetGeneration)
               || uint32(subRootAlgID) || bytes(consensusSubRootPK)
               || callHash(64)

SUBTREE_CERT = qconDomain(32) || uint8(version) || uint8(signerRole)
             || uint32(subtreeAlgID) || candidateID(20) || uint64(generation)
             || uint64(subtreeSeq) || uint64(startEpoch) || uint64(endEpoch)
             || xmssPubKey(52)

EPOCH_FINAL = qconDomain(32) || uint64(epochNum) || uint64(terminalHeight)
            || terminalBlockHash(32) || epochStateCommitment(32) || nextEpochCommitteeRoot(32)

EPOCH_FINAL_FALLBACK = qconDomain(32) || uint8(2) || uint64(epochNum)
                     || uint64(signingEpoch) || uint64(terminalHeight)
                     || terminalBlockHash(32) || epochStateCommitment(32)
                     || nextEpochCommitteeRoot(32)

PEER_CERT = qconDomain(32) || candidateID(20) || uint64(generation)
          || uint8(nodeRole) || peerIdentityHash(32) || tlsEphemeralSPKIHash(32)
          || uint64(notBeforeUnix) || uint64(notAfterUnix)

ELECTION_FREEZE = qconDomain(32) || uint64(epochNum)
                || uint64(snapshotHeight) || snapshotHash(32)
                || uint64(freezeUntilHeight) || reasonHash(32)

RESUME_HORIZON = qconDomain(32) || uint64(stalledHeight) || stalledBlockHash(32)
               || uint64(resumeHeight) || uint32(minResumeRound)
               || uint64(epochNum) || uint64(nonce) || reasonHash(32)

ENDORSER_CONSENT = qconDomain(32) || candidateID(20) || uint64(bucketIndex)
                 || uint64(bucketGuardGeneration) || uint64(consentNonce)

VOTE_MSG = qconDomain(32) || certID(32) || uint64(height) || uint32(round)
         || uint8(msgKind) || uint64(timestampNano) || documentHash(32)
```

`owner` is execution-time `Candidate.Owner`. `CAND_ACCEPT` is signed by the
incoming cold root. On `BIND` and Stage C `CandidateRegister`, `newGeneration = 1`,
resulting owner is the execution-time/resolved owner, and `callHash` is `0^64`.
On `ROTATE_ROOT` or `TRANSFER_OWNERSHIP` with a new root, `newGeneration = generation+1`
and `callHash = SHA-512(CAND_CALL)`; resulting owner is respectively current owner
or `newOwner`. `SUBROOT_ACCEPT` uses `0^64` on `BIND`/`CandidateRegister` and
`SHA-512(CAND_CALL)` on `SET_CONSENSUS_SUBROOT`, `TRANSFER_OWNERSHIP`, or
`ROTATE_ROOT`, with the resulting generation. `ENDORSER_CONSENT` uses
`consentNonce = 0` at `BIND` and `GuardedCandidateOp.nonce` at `ACTIVATE_SELF_STAKE`.
No acceptance transcript includes its own signature.

The following exact `opPayload` encodings use §2 primitives, not protobuf:

| Op | opPayload |
|---|---|
| 1 | `bytes(name) \|\| bytes(operatorAddress) \|\| bytes(rewardAddress) \|\| bytes(blsPubKey) \|\| bytes(blsPop)` |
| 2 | `newOwner(20) \|\| bool(hasNewRoot) \|\| [uint32(rootAlgID) \|\| bytes(rootPubKey)] \|\| bool(hasNewSubRoot) \|\| [uint32(subRootAlgID) \|\| bytes(consensusSubRootPK)]` (brackets iff respective bool is `1`) |
| 3 | `uint64(selfStakeBucketIndex)` |
| 4 | `uint32(deactivateOp)` |
| 5 | empty |
| 6 | `uint32(subRootAlgID) \|\| bytes(consensusSubRootPK) \|\| uint64(minSubtreeSeqFloor)` |
| 7 | `bytes(subtreeCert)` (includes the already-issued certificate signature) |
| 8 | `uint32(rootAlgID) \|\| bytes(rootPubKey) \|\| bool(hasNewSubRoot) \|\| [uint32(subRootAlgID) \|\| bytes(consensusSubRootPK)]` |
| 9 | `rewardAddress(20) \|\| uint32(blockCommissionBps) \|\| uint32(epochCommissionBps) \|\| bool(autoDeposit) \|\| uint64(autoDepositBucketIndex)` |
| 10 | `uint64(selfStakeBucketIndex) \|\| uint32(deactivateOp)` |

Incoming-root, sub-root, and endorser-consent acceptance signatures are excluded
from `opPayload`, so hashing the complete `CAND_CALL` has no circular dependency.
XMSS signs `VOTE_MSG` directly using the standardized randomized `H_msg` internals;
there is no FIPS context parameter for XMSS. `certID` binds candidate identity,
generation, subtree sequence and key; verify those bindings explicitly.

### 8. Validator P2P authentication and transport

At `QConDualHeight`, consensus validator and sentry connections in `go-p2p` MUST
negotiate the dedicated libp2p security protocol **`/iotex-pqtls/1.0.0`** over
TCP (`TLS 1.3` with `CurvePreferences = [tls.X25519MLKEM768]`) and disallow
classical Noise and classical-only `X25519` fallback on those channels.
(`go-p2p` uses TCP + multistream-select, not QUIC.) Enabling a default option is
not evidence that a libp2p transport actually negotiates it; integration tests
MUST inspect `ConnectionState().CurveID == tls.X25519MLKEM768` and reject
downgrade attempts. Hybrid KEM is a transport confidentiality layer, not an
assumption of the consensus signature scheme.

**Outer WireGuard-PSK tunnel for private validator↔sentry links.** Because Go's
standard `crypto/tls` does not support external TLS 1.3 pre-shared keys (PSKs),
private validator↔sentry and intra-cluster links requiring a 256-bit symmetric
PSK gate MUST run inside an authenticated **WireGuard tunnel configured with a
rotating 256-bit `PresharedKey` (NoisePSK / ChaCha20-Poly1305)** with no
unauthenticated plaintext fallback before exposing `/iotex-pqtls/1.0.0`. Against
a quantum adversary, WireGuard's 256-bit symmetric `PresharedKey` mixes into the
tunnel's Noise key schedule so even an attacker capable of breaking Curve25519
cannot decrypt recorded traffic or forge/probe unauthenticated handshake packets,
dropping unauthenticated traffic at the network boundary prior to TLS/PQ parsing.
A shared PSK does not replace per-peer PQ identity verification.

**Session-bound RFC 9266 mutual PQ authentication (`EXPORTER-iotex-p2p-pq-v1`).**
Because a classical `Ed25519`/`P-256` libp2p TLS identity key could be extracted
under live classical/quantum ECDLP cryptanalysis, classical TLS `CertificateVerify`
alone MUST NOT authenticate a consensus peer. Immediately after TLS 1.3
`Finished` (before accepting any consensus stream or session resumption — zero-RTT
consensus authorization is forbidden), `/iotex-pqtls/1.0.0` MUST perform
role-separated **RFC 9266 `ExportKeyingMaterial`** mutual authentication:

```text
bindingCtx(signer, verifier, role) = bytes(signerPeerID) || bytes(verifierPeerID) || bytes(role)
    where role ∈ {"client", "server"} and bytes(x) = uint32(len(x)) || x

E = TLS.ExportKeyingMaterial("EXPORTER-iotex-p2p-pq-v1", bindingCtx, 32)
```

1. **Canonical auth wire frame (`<= 64 KiB`):**
   ```text
   PQAuthFrame = uint32(payloadLen) || uint32(algID)
               || uint32(len(pubKey)) || pubKey
               || uint32(len(sig)) || sig
               || [uint32(len(authCert)) || authCert] // optional PEER_CERT or P2P SubtreeCert (role 0x03)
   ```
   Frames MUST NOT exceed `65,536` bytes (`64 KiB`).
2. **Permitted signing identities:**
   - **Validator direct / pinned mode:** `algID = 0x0012` (`SLH-DSA-SHA2-192s`),
     `pubKey` (48 B) is either the candidate's active `consensusSubRootPK` (verified
     against `EpochCommitteeRecord`) or a statically pinned / bounded-TOFU peer key
     (`trustedPQPeers`), signing the 32-byte `E` with FIPS 205 pure context
     `IoTeX-P2P-Exporter-Auth-v1` (26 B).
   - **Delegated sentry / P2P mode:** `consensusSubRootPK` signs a `PEER_CERT`
     (§7, context `IoTeX-PQ-Peer-Cert-v1`, 21 B, `nodeRole ∈ {0=validator, 1=sentry}`,
     `peerIdentityHash = SHA-256(signerPeerID)`, `tlsEphemeralSPKIHash = SHA-256(tlsPeerSPKI)`,
     `notBeforeUnix <= now <= notAfterUnix`, `notAfterUnix - notBeforeUnix <= 86,400 s`)
     authorizing a transport `SLH-DSA` key signing `E` under
     `IoTeX-P2P-Exporter-Auth-v1`, **OR** signs a dedicated P2P `SubtreeCert`
     (`signerRole = 0x03`, `startEpoch..endEpoch`, strictly forbidden in §5/§7
     consensus transcripts) whose P2P `XMSS` key signs `E` directly with durably
     non-reused P2P indices kept strictly disjoint from consensus trees.
3. **Normative initiator-first ordering & DoS defense:**
   - The **initiator (dialer, `"client"`) MUST send its `PQAuthFrame` first**
     (followed by `sig` over `E` with `role = "client"`).
   - **The responder (listener, `"server"`) MUST NOT invoke `Sign` (`SLH-DSA`
     signing or P2P XMSS leaf allocation) until AFTER it has received, parsed,
     membership/pin-checked, and cryptographically verified the initiator's
     `PQAuthFrame`!** Rejecting an unauthenticated initiator before responder
     signing prevents unauthenticated dialers from triggering responder CPU
     exhaustion (~hundreds of ms per `SLH-DSA-192s` signature) or burning P2P
     XMSS leaves.
   - Once verified, the responder computes and sends its own `PQAuthFrame`
     (`role = "server"`), the initiator verifies it against its local `E`, and
     sends a 1-byte `0x01` acknowledgement.
   - Signers MUST always derive `E` from their own local `tls.ConnectionState`
     and MUST NEVER sign a remote-supplied exporter.
   - Enforce pre-authentication per-IP and per-peer connection quotas, a
     `10–15 s` mutual-auth handshake timeout, bounded message sizes, and
     certificate revocation closing or re-authenticating affected live sessions.
     TLS session resumption MUST require fresh `X25519MLKEM768` exchange and
     fresh `PQAuthFrame` authentication.

Rate limits on announcements are relay policy and MUST allow recovery requests;
they cannot make block validity depend on arrival order or prevent historical
certificate fetching. The release must test full nodes, sentries and relays as
well as the direct validator mesh.

### 9. Parameters, gas, and resource accounting

| Parameter | ParamsV1 |
|---|---|
| `G_BASE` | 10,000 |
| `G_BYTE` | 100 per byte |
| `G_SLH_VERIFY` | 150,000 per required SLH verification, subject to pre-activation full-handler calibration |
| `G_CHECKPOINT_BYTE` | 16 per byte (`SubmitEpochCheckpoint`, EIP-2028 calldata equivalence) |
| `MAX_QCAND_SIZE` | 65,536 bytes (`GuardedCandidateOp` / `BindCandidateGuard`) |
| `MAX_CHECKPOINT_TX_SIZE` | 400,000 bytes (`SubmitEpochCheckpoint`) |
| `MAX_QCAND_VERIFICATIONS_PER_BLOCK` | 32 action verifications |
| `MAX_INLINE_CERTS_PER_BLOCK` | 24 distinct new certificates |
| `MAX_CHECKPOINTS_PER_BLOCK` | 1, with at most 24 signatures |
| `MAX_SUBTREE_EPOCHS` | 8 |
| `MAX_SUBTREE_SEQ_STEP` | 65,536 (`2^16`) |
| `CHECKPOINT_FALLBACK_DELAY` | 720 blocks (`~30 min` after `H_e + 2`) |
| `MAX_EMERGENCY_FREEZE_BLOCKS` | 483,840 blocks (`~14 days` at 2.5 s/block) |
| `FINALITY_RETENTION_EPOCHS` | 720 |
| `MAX_DEADLINE_WINDOW` | 100,800 blocks |

For `BindCandidateGuard` and `GuardedCandidateOp`:
`gas = G_BASE + G_BYTE * size + k * G_SLH_VERIFY`. `size` is the exact length
of the canonical protobuf action, including all signatures and nested messages,
excluding the `ActionCore`/envelope and ABI wrapper. Canonical encoding (§2)
makes this independent of encoder choice. Each scalar costs its minimal tag
varint plus its minimal value varint, and each present length-delimited field
costs tag varint plus length varint plus content; omit defaults. Check size and
arithmetic overflow before verification.
For `SubmitEpochCheckpoint` (`ActionCore = 63`): `gas = G_BASE + G_CHECKPOINT_BYTE * size + k * G_SLH_VERIFY`
(`17..24` SLH verifications, `~10.0M` gas at `24` signers, fitting comfortably
within IoTeX's block gas limit).
For `EmergencyElectionFreeze` (`ActionCore = 64`): `gas = G_BASE + G_CHECKPOINT_BYTE * size + k * G_SLH_VERIFY`.

`k` is determined structurally: `BIND` has one root verification and one more
if a sub-root is present (`+1` if `endorserConsentSig` is present); ordinary
guarded ops (`1, 2 without newRootGuard, 3 without endorserConsentSig, 4, 5, 9, 10`)
have one; transfer with a new root (`+1` if replacement sub-root supplied),
rotation (`+1` if replacement sub-root supplied), non-empty sub-root installation,
`ACTIVATE_SELF_STAKE` with `endorserConsentSig`, and certificate publication each
have two (or three when atomically replacing both root and sub-root). Charge
these costs even for failed signatures or early deterministic failures. Count
the structural `k` for every included action, successful or not, against
`MAX_QCAND_VERIFICATIONS_PER_BLOCK` (for `BindCandidateGuard` and `GuardedCandidateOp`;
`SubmitEpochCheckpoint` and `EmergencyElectionFreeze` have their own explicit
`<= 24`-signer cap and `MAX_CHECKPOINTS_PER_BLOCK = 1` bound). Exceeding block
bounds invalidates the block. Inline certificates and checkpoints have separate
bounds above; cache hits do not discount consensus resource accounting.
Combined worst case across `GuardedCandidateOp` + `inlineCerts` +
`SubmitEpochCheckpoint` is 80 SLH verifications per block. P2P processing
additionally needs independent rate limiting.

Calibration MUST follow `IIP-65 §8`: full handler timing including decoding,
state reads, transcript reconstruction, all required verifications and writes,
on native amd64 with and without SHA extensions and native arm64. Publish
hardware, compiler, library, samples and tails; calibrate before assigning fork
heights and reconsider gas whenever the block gas limit changes. Mempools SHOULD
preverify after cheap sender balance/nonce checks and discard stale copies;
this does not remove includable failed-signature actions from consensus.

**Exact storage & network accounting.** The following tables count fixed witness
payloads (matching `verify_iip66.py`), not protobuf containers, transaction
bodies, database indices, classical Stage B witnesses, or gossip duplication.
A year means 365 days at 2.5-second blocks; an epoch is 1,440 blocks. There is
one mint signature per block in addition to its commit signers.

| Quantity | Exact value |
|---|---|
| XMSS public key | 52 |
| XMSS signature | 1,636 |
| SubtreeCert | 16,334 |
| EndorsementV2 | 1,708 |
| HeaderSigV2 | 1,688 |
| Blocks per day | 34,560 |
| Blocks per year | 12,614,400 |
| Epochs per year | 8,760 |
| WOTS+ F steps per leaf | 765 |
| WOTS+ F steps per tree | 50,135,040 |
| L-tree hashes per tree | 3,276,800 |
| Merkle internal hashes per tree | 65,535 |
| Baseline certificates per year (bytes) | 429,257,520 |
| Block witnesses, 17 signers (bytes) | 30,724 |
| Checkpoint signatures, 17 signers (bytes) | 275,808 |
| Checkpoint record, 17 signers (bytes) | 276,400 |
| Annual checkpoints, 17 signers (bytes) | 2,421,264,000 |
| Annual unpruned witnesses, 17 signers (bytes) | 390,415,347,120 |
| First-year pruned witnesses, 17 signers (bytes) | 49,478,182,320 |
| Block witnesses, 24 signers (bytes) | 42,680 |
| Checkpoint signatures, 24 signers (bytes) | 389,376 |
| Checkpoint record, 24 signers (bytes) | 390,164 |
| Annual checkpoints, 24 signers (bytes) | 3,417,836,640 |
| Annual unpruned witnesses, 24 signers (bytes) | 542,229,686,160 |
| First-year pruned witnesses, 24 signers (bytes) | 68,705,846,160 |

**Network traffic budget.**
- **Steady-state BFT votes:** 24 validators × 3 consensus rounds (`PROPOSAL_VOTE`,
  `LOCK_VOTE`, `COMMIT_VOTE`) = `72` votes/block × `1,708 B` (`EndorsementV2`) =
  **`122,976 B` (`~123 KB`) per block**, or **`49,190.4 B/s` (`~49.2 KB/s`) per
  node** before gossip fanout/deduplication (`~98.4 KB/s` in Stage B including
  classical ECDSA fields).
- **Worst-case `BlockProposal`:** carrying 24 inline `SubtreeCert`s (`24 × 16,334 = 392,016 B`),
  1 full 24-signer `EpochFinalityCheckpoint` (`390,164 B`), and 1 full 24-signer
  `ProofOfLock` (`24 × 1,708 = 40,992 B`) adds **`823,172 B` (`~0.82 MB`)** of
  witness payload (plus block transactions), well under the `12 MB` libp2p pubsub
  frame limit and deliverable within Wake's `800 ms` `AcceptBlockTTL` over
  validator meshes (while §11 requires tail-latency verification on full `0.82 MB`
  proposals).
- **Observed multi-region cluster telemetry:** In a live 24-validator stress and
  chaos rehearsal spanning four cloud regions (inter-region RTT up to `~71 ms`)
  across Stage A, Stage B (`ECDSA ∧ XMSS`), and Stage C (pure `XMSS` + 17/24
  `EpochFinalityCheckpoint`), the network sustained `~47.2 accepted tx/s`,
  consumed `2,160` XMSS leaves with zero leaf reuses, and recovered 4 `SIGKILL`'d
  nodes cleanly in `1m52.5s` while remaining fail-closed under wiped `consensus.db`.

Annual unpruned witnesses include commit envelopes, `HeaderSigV2`, full checkpoint
records and baseline certificates. Baseline certificates assume all 24 delegates
rotate every eight epochs with no restarts: `24 * (8760/8) * 16334` bytes/year.
First-year pruned witnesses retain all envelope metadata, one year of
checkpoints and certificates, and a rolling 30-day window of commit **and header**
XMSS signatures.

```
blocksYear = 365 * 86400 / 2.5
blocksWindow = 30 * 86400 / 2.5
metadataPerBlock = k * (1708 - 1636) + (1688 - 1636)
unpruned = blocksYear * (k * 1708 + 1688) + annualCheckpoints + annualCerts
pruned = blocksYear * metadataPerBlock + blocksWindow * (k+1) * 1636
       + annualCheckpoints + annualCerts
```

**Exact SP 800-208 XMSS compression counts and measured benchmarks.**
Using NIST SP 800-208 SHA-256/192 (`n = 24`, `w = 16`, `len = 51`, `h = 16`)
with 4-byte domain prefixes:
- Underlying hash primitives: `F` (52 B input) = `1` SHA-256 compression;
  `PRF` (60 B) = `2` compressions; `H` (76 B) = `2` compressions; `PRF_keygen`
  (84 B) = `2` compressions.
- One WOTS+ chain step (`2 PRF + 1 F`) = **`5` compressions**.
- **Per leaf:** `51 × 15 × 5 = 3,825` (WOTS+ chains) + `51 × 2 = 102`
  (`PRF_keygen` secret elements) + `50 × (3 × 2 + 2) = 400` (`L-tree` `randHash`)
  = **`4,327` SHA-256 compressions** (`2,546` SHA-256 calls).
- **Per full `h = 16` tree (`65,536` leaves + `65,535` internal `randHash` nodes):**
  `65,536 × 4,327 + 65,535 × 8 = 284,098,552` ≈ **`2.84 × 10^8` compressions**
  (`167,116,796` ≈ `1.67 × 10^8` SHA-256 calls).
- **Per signature verification:** `~7.5` F-steps/chain average across `51` chains
  + `50` L-tree + `16` Merkle path `randHash` nodes ≈ **`2,400` compressions**
  (`~1,400` SHA-256 calls).

Analytical and measured timings (`pkg/pqcrypto/xmss` Go microbenchmarks on Apple
M3 Ultra ARMv8 SHA2, `2026-12-07`, and multi-region 24-node cluster telemetry):
- **Tree generation (`h = 16`):** Analytical SHA-NI / ARMv8 SHA2 bound at
  `30–70 ns`/compression is **`~8.5–20 s` on 1 core** and **`~0.5–1.2 s` on 16 cores**.
  Measured on ARMv8 SHA2 (`BenchmarkXMSSTreeGenH16Parallel`): **`12.64 s` (1 core)**,
  **`0.827 s` (16 cores)**, and **`0.614 s` (28 cores)** (`3.18 MB` allocs/tree).
  Because standby trees build in the background starting at `leafIndex == 60,000`
  (each epoch consumes `~4,380` leaves, so one tree covers `~15` epochs against a
  `<= 8`-epoch certificate window), steady-state rotation takes **0 ms on the
  BFT critical path**; full 24-validator cold keygen + SLH-DSA certification
  completed in `4m3.4s` in cluster rehearsal.
- **Signing & verification:** Measured single-core `BenchmarkXMSSSign`: **`0.200 ms`**;
  single-core `BenchmarkXMSSVerifySingle`: **`0.111 ms`** (`0 B/op`, `0 allocs/op`,
  well within `< 0.15 ms`); 16-core `BenchmarkXMSSVerify24VotesParallel`:
  **`0.311 ms`** (well within Wake's `450 ms` `AcceptLockEndorsementTTL` and
  `CommitTTL`). Activation still requires measured end-to-end latency on both
  `amd64` (with/without SHA-NI) and `arm64` including parsing, locks, network
  propagation, and tail behavior.

### 10. Events, API, and compatibility

Emit `CandidateGuardChanged` only after a successful atomic transition, with
indexed `candidateID` and root key ID (`SHA-256(uint32(rootAlgID)||rootPubKey)`),
and data containing op, consumed generation/nonce, resulting generation/nonce,
execution-time owner, resulting owner and actual sponsor. `BIND` and Stage C
`CandidateRegister` use op zero and their owner sender. Emit
`EpochCheckpointSubmitted` on `SubmitEpochCheckpoint`, `ElectionFreezeTriggered`
on `EmergencyElectionFreeze`, and `ResumeHorizonSubmitted` on `SubmitResumeHorizon`.
The integration MUST publish the exact append-only log schemas before activation.
Queries by immutable candidate ID return the canonical guard, certificate,
election-freeze, endorser-consent, and checkpoint records with the state height
used. An absent guard is represented as an empty record with zero counters;
never synthesize a record from a mutable owner lookup.

Legacy blocks and actions replay with their original fork rules. Existing
candidate BLS proto/state fields are retained even after their requirements are
retired. New protobuf oneofs and header/proposal/footer fields are appended, not
reused. No `BlockHeaderCore` field is repurposed. Block-header public-key
dispatch, pruned-header API support, and **`COINBASE` producer-address resolution**
(`candidate.Reward` if `RewardAddressUpdated`, else `candidate.Operator` via
`EpochCommitteeRecord`, differing from legacy `CandidateRewardAddress`'s `Owner`
fallback when `!RewardAddressUpdated`) are coordinated compatibility changes at
the new gates (`QConDualHeight` / `QConPureHeight`). Voter bucket guards retain
their independent scope and authorization.

### 11. Required vectors and activation gates

The implementation release MUST publish and pass:

* Positive and negative FIPS 205 and XMSS known-answer tests; all transcript
  bytes, context lengths (`12` contexts in §7), domains, `SMT-256` empty-subtree
  constants (`emptyHash[0..256]`) and `SMTProof` vectors, and ABI selectors
  (including `guardedCandidateRelease` `0x670c46df`); malformed, duplicate,
  unknown-field and non-minimal protobuf/ABI tests; cross-network, wrong-owner,
  stale nonce, anchor-fork, deadline, sponsor and acceptance-splicing failures.
* Every operation (`ops 1–10`) and legacy escape hatch, including ownership
  transfer of a legacy empty-`Identifier` candidate, both deactivation phases,
  candidate-owned retired `OpReleaseSelfStake` (`0..3`), third-party endorsed
  self-stake without consent (`IntentToRevoke`/`Revoke` preserved) and with
  explicit `IIP-65` `BucketGuard` + `ENDORSER_CONSENT` (candidate `OpReleaseSelfStake`
  blocked, endorser PQ exit after delay), Stage C `CandidateRegister` atomic
  guard binding, `ScheduleCandidateDeactivation` protocol grant, direct
  mutation paths, contract internal calls, routing-slot writes and snapshot
  rollback on both `stateDB` and `Erigon` backends.
* `A` mints / `B` re-proposes a locked unmodified block; distinct mint/round
  hashes, Stage B `ECDSA ∧ XMSS` pairing/stripping failures, strict
  `round == RoundInfo(height, timestampNano)` and deterministic per-kind timestamp
  enforcement, rejection of `NIL_DOCUMENT_HASH` on `LOCK_VOTE`, fail-fast
  `ROUND_PROPOSAL` cert verification order, non-canonical PoL rejection, mixed
  proposal/commit proof semantics, `BlockHeader` fields `4/5` dispatch,
  `COINBASE`, rewards and productivity identity across ownership changes.
* Restart Mode (i) (`tip + 1 == MaxHeight` intact journal + lock recovery with
  idempotent retransmission `<= MaxRound` and fresh `> MaxRound`), Mode (ii)
  absent/corrupt journal abstention (`<= 7` abstainers without `3*(n-len(mine)) > 2*n`
  waiver) and `>= 8` delegate `ResumeHorizonCertificate` disaster recovery,
  tree exhaustion, background expiry rotation, `(generation, subtreeSeq)` ordering
  with `MAX_SUBTREE_SEQ_STEP = 65,536`, `SET_CONSENSUS_SUBROOT` `2^64-1`
  recovery & old-generation reservation clear, zero-downtime `ROTATE_ROOT` /
  `TRANSFER_OWNERSHIP` preserving `consensusSubRootPK`, VM cloning, leaf reuse,
  and cross-certificate double voting.
* Non-stateful `BlockFooter` tests proving two validators holding different valid
  `H-1` 17-of-24 `COMMIT` subsets compute identical `DeltaStateDigest` at `H`;
  deterministic `OpPublishSubtreeCert` & `SubmitEpochCheckpoint` state transitions;
  `SMT-256` backend equivalence (`stateDB` vs `Erigon` across logical export
  seeding & per-block `WorkingSet` writes); non-blocking `e+2` continuation
  when `epoch e` checkpoint is missing, plus `e+1`+ `FallbackEpochCheckpoint`
  after `720` blocks; refusal to prune before finality; archival replay and
  authenticated pruned bootstrap.
* Activation gate deterministic postponement when `< 24` ready candidates exist
  at `H_sched`, degraded committee (`17..24` ready seats, fixed quorum `17`,
  `IIP-67` §6.1 `17 <= activeCount <= 24`), `EmergencyElectionFreeze` freezing
  post-trigger ECDSA re-points while admitting pre-trigger PQ-guarded weight
  changes, and per-role `CipherRegistry` quarantine anchor survival checks.
* Full-handler gas and full-node timing benchmarks (`amd64` with/without SHA-NI
  and `arm64`, including worst-case `0.82 MB` proposal propagation within `800 ms`
  `AcceptBlockTTL`), DoS ceilings with failing actions and cache misses, P2P
  `/iotex-pqtls/1.0.0` negotiated-group/downgrade tests (`X25519MLKEM768`,
  `EXPORTER-iotex-p2p-pq-v1`, initiator-first ordering proving unauthenticated
  dialer causes zero responder SLH-DSA work, pre-auth quotas, `PEER_CERT` / P2P
  XMSS role `0x03`, WireGuard 256-bit PSK tunnel rejection), Stage-B `QConDualHeight`
  rejection of `0x0000` classical quarantine backstop signatures, and an
  external cryptographic and consensus review.

Before assigning activation heights, publish the confirmed `iotex-proto`
allocations, storage tags and Erigon object indices, pinned IIP-59 contract
bindings, deterministic evidence/penalty integration, `SMT-256` export manifest,
and all benchmark results. These are explicit release gates; a prose update and
an arithmetic script alone do not establish that a new consensus protocol is safe
to activate.

## Rationale

A cold root separates asset/control authority from the online consensus host.
Mandatory sub-root PoP makes committee eligibility depend on possession of a
usable key. Emergency root-issued certificates remain possible without requiring
the cold key to sign every epoch checkpoint or restart certificate, while
preserving `consensusSubRootPK` on routine root rotation eliminates mid-epoch
validator downtime.

Separating candidate-owned self-stake (`OpReleaseSelfStake`) from third-party
endorsed buckets (`BucketGuard` + `ENDORSER_CONSENT`) protects delegate self-stake
without ever trapping or confiscating third-party principal. Keeping `BlockFooter`
`COMMIT` quorums out of consensus state (`DeltaStateDigest`) eliminates footer-subset
non-determinism across validators and syncing peers, while `SubmitEpochCheckpoint`
and `OpPublishSubtreeCert` keep on-chain state 100% action-deterministic.

XMSS makes frequent messages smaller while SLH-DSA supplies stateless key
certification, epoch checkpoints, emergency election freezes, and disaster
resume horizons. Replacing permanent hard-halt rules with deterministic
postponement, degraded `17..24` committee operation, non-blocking `e+2` pruning
gates with `e+1` fallback checkpoints, and 17/24 `ResumeHorizonCertificate`
recovery guarantees both BFT safety and operational recoverability. Normative
incremental `SMT-256` ensures `stateDB` and `Erigon` converge on identical,
succinctly provable epoch commitments without hourly full-state scans.

## Security Considerations

Bind before owner-key compromise. After binding, loss of the cold root has no
ECDSA escape hatch. Following a sudden classical break, unmigrated ECDSA stake
remains exposed; `EmergencyElectionFreeze` gives the incumbent 17/24 committee
an immediate single-block freeze against post-break election capture while
`IIP-64 §6.2` prepares the ecosystem hold. An online sub-root compromise permits
consensus forgery and `subtreeSeq` exhaustion inside the compromised generation
until revoked, so `(generation, subtreeSeq)` ordering resets sequence space on
`SET_CONSENSUS_SUBROOT` (`MAX_SUBTREE_SEQ_STEP = 65,536`), and sub-roots never
confer candidate-management grants. Because Stage B+ quarantine uses online
`consensusSubRootPK` for rapid response, `CipherRegistry` quarantine is strictly
terminal and enforces per-role anchor survival (§2) so a sub-root coalition can
never downgrade cryptographic strength.

A compromised or cloned XMSS signer can reuse leaves. Immediate local
blacklisting limits further use, and strict unique `(height, round, msgKind, timestampNano)`
prevents double-vote evasion. Initiator-first `/iotex-pqtls/1.0.0` verification
paired with pre-auth quotas and outer WireGuard 256-bit PSKs prevents
unauthenticated SLH-DSA CPU exhaustion and quantum probing on private links.
Pruning trades independent historical replay for authenticated checkpoints and
retained `SMT-256` state proofs; archival nodes remain necessary.

## Informative Rollout Notes

*(Non-normative planning guidance; calendar targets do not alter consensus rules
or fork-height prerequisites in §1.)*

Within IoTeX's phased PQAI migration planning (`100-Day End-to-End PQAI Sprint`,
targeted across Q4 2026 – Q1 2027), `IIP-66` Stage A (`QConGuardHeight`) and
Stage B (`QConDualHeight`) target initial mainnet deployment once `>= 28`
candidates have bound guards/sub-roots and §11 calibration gates pass, followed by
`IIP-67` (`CipherRegistry` & `BunkerNet`), `IIP-65` Draft 6 vaults & `IIP-68`
bounty buckets, `IIP-64` (`Type 0x05` / `PQKeyRegistry` accounts), and `IIP-66`
Stage C (`QConPureHeight`) once live `CipherRegistry` and full committee readiness
are verified. Any stage whose §1 prerequisites or §11 verification/benchmark
gates remain incomplete MUST defer activation rather than weakening security
boundaries.

## Implementation

This revision specifies changes to staking actions/state managers, block header
serialization and producer resolution, Roll-DPoS proposals/endorsement manager,
non-stateful footer finalization, rewarding/slashing identity, Erigon storage
registration, incremental `SMT-256` state commitment, `IIP-59` execution
adapters, and validator transport (`/iotex-pqtls/1.0.0`). No claim is made that
every Draft 4 change is active on mainnet. Baseline references inspect public
`iotexproject/iotex-core` (`cf4bdf2aa810623532b6e3c9e8f03bbdc488f415`),
`iotexproject/iotex-proto` (`pqai` `e2cdc50`), and `iotexproject/go-p2p`.

## Revision History

**Draft 4 (2026-12-07)** resolves Draft 3 review findings (`envestcc` on `iips#94`):
adds normative `EmergencyElectionFreeze` (`B1`); distinguishes candidate-owned
self-stake (`OpReleaseSelfStake`) from third-party endorsed buckets requiring
explicit `IIP-65` `BucketGuard` + `ENDORSER_CONSENT` (`B2`); removes `H-1`
`BlockFooter` cursor writes from `DeltaStateDigest` while reserving on-chain
certificate sequences deterministically via `OpPublishSubtreeCert` (`B3`); replaces
hard liveness halts with deterministic activation postponement + `>= 28` margin,
`17..24` degraded committee support across consensus and `IIP-67` §6.1,
non-blocking `e+2` checkpoint rules with `e+1`+ fallback co-signing after 720
blocks, intact-journal `tip+1 == MaxHeight` restart recovery, and 17/24
`ResumeHorizonCertificate` 8+ delegate disaster recovery (`B4`); establishes
incremental `SMT-256` normatively with exact `smt.go` hashes, `emptyHash`
vectors, and cost estimates (`S1`); orders certs by `(generation, subtreeSeq)`
with per-generation reset and `65,536` jump cap (`S2`); preserves/replaces
`consensusSubRootPK` on root rotation/transfer with zero-downtime SOP (`S3`);
enforces per-role `CipherRegistry` anchor survival (`S4`); aligns §8 with
`/iotex-pqtls/1.0.0`, initiator-first auth, and outer WireGuard-PSK tunnels (`S5`);
publishes exact SP 800-208 XMSS compression math (`4,327`/leaf, `2.84e8`/tree)
and measured benchmarks (`S6`); publishes the Unified Cross-IIP 64–68 Allocation
Table and `iotex-proto:pqai` alignment (`S7`); moves rollout dates to
Informative Rollout Notes with explicit per-stage prerequisites (`S8`); and
resolves minor items `Q1–Q10`.

**Draft 3 (2026-12-04)** closes Roll-DPoS `NIL_DOCUMENT_HASH` timeout-vote and
`UNLOCK_QUORUM` gaps, enforces durable pre-sign reservations and crash-restart
fencing, aligns `HeaderSigV2` dispatch and footer execution ordering, specifies
incremental `SMT-256` `epochStateCommitment`, embeds the shared §6.1
`IoTeX-IIP67-Quarantine-v3` / `IoTeX-IIP66-EpochValidatorSet-v1` snapshot contract,
and hardens §8 with RFC 8446/9266 session-bound peer authentication.

**Draft 2 (2026-12-03)** replaces mutable-owner guard indexing with immutable
candidate IDs, closes control-plane escape hatches, defines all operations and
acceptance transcripts, requires sub-root PoP, splits mint from round proposal,
delays checkpoints, retains startup abstention, and corrects resource accounting.
All undeployed Draft 1 transcripts and action schemas are superseded.

## Copyright

Copyright and related rights waived via
[CC0](https://creativecommons.org/publicdomain/zero/1.0/).
