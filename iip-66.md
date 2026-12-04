```
IIP: 66
Title: Pure-Hash Post-Quantum Roll-DPoS Consensus and Validator Control Plane
Author: Raullen Chai (@raullenchai)
Discussions-to: https://github.com/iotexproject/iips/pull/94
Status: Draft
Type: Standards Track
Category: Core
Created: 2026-12-03
Requires: 52, 59, 61, 65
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
operator, deactivate it, or redirect locked rewards. The upgrade is staged at
three new fork heights; existing historical validation remains unchanged.

## Abstract

IIP-65 protects eligible voter buckets. This IIP extends hash-based authorization
to candidate control and replaces classical consensus authentication. It defines
candidate actions and shared mutation checks, canonical signed transcripts,
subtree lifecycle rules, separate mint and round-proposal signatures, delayed
epoch checkpoints, and authenticated validator connections.

The baseline inspected for this revision is `iotex-core-redtest` commit
`cf4bdf2aa810623532b6e3c9e8f03bbdc488f415` (`v2.5.2-5-gcf4bdf2aa`).
The v2.5.2 / Zanzibar architecture registers `Candidate.BLSPubKey` under
IIP-52 Part 1 (Xingu / Zanzibar); `BlockHeader.Signature`, footer endorsements,
and `ConsensusVote` endorsements still use 65-byte secp256k1 signatures.
BLS registration is not BLS consensus. This proposal supersedes the unmerged
BLS consensus/header work in iotex-core PRs #4843, #4851, and #4857; the intended
mainnet path never introduces BLS12-381 consensus signatures.

The IoTeX 3.0 End-to-End Post-Quantum Roadmap's cold custody, dedicated consensus
authority, ephemeral signing, checkpoint, and hybrid transport architecture is
preserved. This revision corrects its Draft 1-derived owner identity, timing,
wire accounting, and performance assumptions. Those roadmap estimates are not
consensus rules or measured results. This specification does not claim that
IIP-66 is implemented in the inspected checkout.

## Motivation

A compromise of candidate owner keys can bypass a profile-only guard by calling
`CandidateTransferOwnership`. A compromise of operator signing keys can forge
consensus votes regardless of voter bucket protection. Both surfaces need
protection, with enforcement below the individual action handlers.

Roll-DPoS also permits a different delegate to re-propose a locked block. The
block's original hash must survive that change of proposer. A single signature
serving both block minting and round proposal cannot express this correctly.

## Specification

The key words MUST, MUST NOT, SHOULD, and MAY are interpreted as in RFC 2119.
All new rules are fork-gated. `ParamsV1` denotes the parameters in this revision;
changes require a new version and preserve historical replay.

### 1. Activation and code boundaries

`QConGuardHeight < QConDualHeight < QConPureHeight` are governance-assigned new
fork heights, not changes to existing named forks. Dual and Pure heights MUST
be epoch boundaries. Before activation, the implementation MUST demonstrate a
full eligible committee and pass the release gates in §11. Insufficient eligible
candidates MUST NOT cause a fallback to unguarded delegates.

| Stage | Rules |
|---|---|
| A: `QConGuardHeight` | Enable candidate guards, guarded operations, certificate registration, and the shared mutation layer. Classical consensus remains unchanged. |
| B: `QConDualHeight` | Require both secp256k1 and XMSS for votes and proposals, and a PQ mint witness. Enable epoch checkpoints. Filter `Proposers` / `Delegates` by active guard and non-empty PoP-verified consensus sub-root, in addition to existing IIP-61 eligibility. |
| C: `QConPureHeight` | Require PQ headers, votes, and proposals exclusively. Retire BLS registration and `EnforceBLSPoP` requirements; retain all existing proto/state fields and historical validation. Require new `CandidateRegister` to atomically bind a guard, using the same BIND checks after computing its immutable ID. |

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
| `0x12` | SLH-DSA-SHA2-192s | 48 B | 16,224 B | Cold root, consensus sub-root, checkpoints, peer certificates |
| `0x30` | XMSS-SHA2_16_192, OID `0x0000000E` | 52 B | 1,636 B | Ephemeral BFT signatures |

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
and inner indices. Unknown algorithm IDs—including the IIP-64 §4.1.3 agility
reservations `0x14` (`SLH-DSA-SHA2-256s`), `0x22` (`SLH-DSA-SHAKE-192s`),
`0x31` (`XMSS-SHA2_16_256`), and `0x32` (`XMSS-SHAKE256_16_192`)—MUST be
rejected under `ParamsV1`. Algebraic hashes such as Poseidon, Poseidon2,
Rescue, and Monolith MUST NOT replace the specified hash functions.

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

#### 3.1 State and key roles

`rootPubKey` is the offline cold authority for ownership, profile, self-stake,
reward routing, and emergency revocation/rotation. `consensusSubRootPK` is a
separate online validator/HSM authority for `SubtreeCert`, `EPOCH_FINAL`, and
`PEER_CERT`; it confers no candidate-management grant. An absent sub-root is
empty, not an all-zero key. Non-empty all-zero keys are invalid. The root and
sub-root MUST differ, and neither may be shared with another candidate's root
or sub-root (`ErrDuplicateCandidatePQKey`). Key uniqueness is checked against
all active records, not only the elected committee.

All records below live in `state.StakingNamespace`:

| Proposed one-byte tag | Key suffix | Canonical protobuf value |
|---|---|---|
| `_candGuard = 14` | `candidateID(20)` | `CandidateGuardRecord` |
| `_subtreeCert = 15` | `candidateID(20) || certID(32)` | `StoredSubtreeCert` |
| `_consensusCursor = 16` | `candidateID(20)` | `ConsensusCursor` |
| `_epochCheckpoint = 17` | `uint64(epochNum)` | `StoredEpochCheckpoint` |

These explicit tags MUST be confirmed against the merged namespace registry
before activation. Tags 0–5 are used in `protocol.go`; 6–8 are already used by
contract staking / copy-on-write; 9–12 are used or proposed by IIP-65 / iips#93.
Do not allocate by appending to an unrelated `iota` enumeration.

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
  bytes protectedSelfStakeBuckets = 11; // sorted distinct uint64 indices
}
message StoredSubtreeCert { bytes certificate = 1; }
message ConsensusCursor {
  uint64 highestSubtreeSeq = 1;
  bytes certID = 2;
  uint32 lastFinalizedLeafIndex = 3;
  bool hasFinalizedLeaf = 4;
}
message StoredEpochCheckpoint { bytes checkpoint = 1; }
```

An absent guard means generation and nonce zero. BIND sets generation to one
and nonce to zero. Each successful guarded operation increments nonce once,
including rotation; it never resets. Root replacement increments generation
once. A sub-root change also increments generation, invalidating all existing
certificates. Counters and sequence floors never decrease; overflow fails with
`ErrGuardMismatch`. This version has no clear-guard operation or ECDSA recovery.

Writes, including native candidate/bucket and routing effects, MUST share one
state-manager snapshot and revert atomically. Each new storage type MUST have
`RegisterObjectStorage` registration in `state/factory/erigonstore/registry.go`,
with distinct storage-object indices and both legacy and Erigon backend replay,
historical-read, and rollback tests. The namespace registration alone is not
sufficient. Secondary indices are derived data and cannot change validity.

#### 3.2 `BindCandidateGuard`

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
}
```

BIND has no sponsor field or anchor, matching IIP-65: the execution-time owner
submits it directly, and its account envelope authorizes the configuration.
It succeeds only for an existing unguarded candidate and that candidate's owner.
Verify root acceptance with `newGeneration = 1`, `resultingOwner = Owner`, and
`callHash = 0^64`. A non-empty sub-root requires algorithm `0x12`, a 48-byte key,
and a 16,224-byte `SUBROOT_ACCEPT` signature with `targetGeneration = 1` and
`callHash = 0^64`. Otherwise all three sub-root fields MUST be empty/zero.
The root's acceptance authorizes installing its key; it does not independently
authorize the owner's BIND configuration. Binding before ECDSA compromise is
therefore essential, as in IIP-65.

If routing is locked, copy the execution-time effective IIP-59 routing into the
record atomically. Resolve and freeze its account association before the owner
can change it (§3.5). Verify every signature before any write. Invalid PoP fails
with `ErrGuardSignature`. A typo or unowned sub-root MUST NOT become eligible,
addressing the same key-possession failure addressed by Zanzibar's
`EnforceBLSPoP`. No implicit IIP-65 bucket bind is performed: its scope excludes
self-stake buckets; this IIP provides separate candidate self-stake protection.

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
}
```

Unknown ops and unused non-default fields are invalid actions. All operations
carry exactly one current-root signature. `newRootGuard` contains algorithm
`0x12`, a nonzero 48-byte key, and one acceptance signature. A profile's omitted
field means unchanged; supplying its current value is permitted. Every SLH
signature field has exactly 16,224 bytes when required and is empty otherwise.
If UPDATE_PROFILE changes rewardAddress while routing is locked, its scoped
grant also changes `routing.rewardAddress` to the signed value, preserving the
commission and compounding fields; it cannot silently unlock routing.

| Op | Name | Allowed payload fields and effect |
|---|---|---|
| 1 | `UPDATE_PROFILE` | `name`, `operatorAddress`, `rewardAddress`, optional `blsPubKey` with `blsPop`; at least one profile field present. Apply current name/address uniqueness and profile validation. BLS bytes are allowed only before `QConPureHeight`, with the existing BLS key/PoP validation (`VerifyBLSPop` bound to candidateID); PoP without a key is invalid. Both BLS fields MUST be empty in Stage C. |
| 2 | `TRANSFER_OWNERSHIP` | Required `newOwner`, optional `newRootGuard`. Preserve `candidateID`; apply existing owner uniqueness and self-stake-clear/vote-weight semantics. Without a replacement retain the current root. With a replacement require CAND_ACCEPT, advance generation, clear the sub-root, and retain the sequence floor. |
| 3 | `ACTIVATE_SELF_STAKE` | `selfStakeBucketIndex` only (zero is a valid bucket index). Reuse `CandidateActivate` checks, including bucket ownership/endorsement, maturity and self-stake eligibility. |
| 4 | `DEACTIVATE` | `deactivateOp` only: `0 = REQUEST`, `1 = CONFIRM`. Reuse IIP-61 request/confirm timing, state and vote-weight transitions; no shortcut of the exit delay. |
| 5 | `SET_VOTER_REWARD_OPT_IN` | No payload fields. Reuse the one-way IIP-59 opt-in, including its already-opted-in failure. |
| 6 | `SET_CONSENSUS_SUBROOT` | `subRootAlgID`, `consensusSubRootPK`, `subRootAcceptSig`, `minSubtreeSeqFloor`. Non-empty key requires SUBROOT_ACCEPT for `generation+1`; empty key requires zero algorithm and empty signature and revokes consensus authority. Advance generation in either case. Floor MUST be at least the current floor. |
| 7 | `PUBLISH_SUBTREE_CERT` | Exactly one fixed `SubtreeCert` in `subtreeCert`; verify its issuer, ID, generation, sequence and epoch window. This op cannot reserve arbitrary keys or grant candidate authority to a sub-root. |
| 8 | `ROTATE_ROOT` | Required `newRootGuard` only; CAND_ACCEPT binds SHA-512(CAND_CALL), advance generation, clear the sub-root, retain the floor. Same-key rotation is permitted and still invalidates outstanding authorizations. |
| 9 | `SET_REWARD_ROUTING` | Required `rewardRouting` only. Atomically replace the candidate's complete IIP-59 routing, set `rewardRoutingLocked = true` permanently, and apply existing commission/compounding eligibility and snapshot timing. |

At BIND, record the current self-stake index, if settled, in
`protectedSelfStakeBuckets`; ACTIVATE_SELF_STAKE adds the new index. Encode the
set as concatenated sorted distinct big-endian uint64 values (empty is omitted).
Old indices remain protected after transfer, replacement or deactivation clears
the active reference. All bucket paths MUST resolve these persistent links,
including through a derived reverse index; an absent index cannot bypass checks.
A candidate cannot claim a bucket already protected by another candidate.

The guard never authorizes taking a third-party endorser's principal. An
activation affecting an independently IIP-65-guarded bucket remains forbidden
under IIP-65; grants are not interchangeable. Other self-stake principal
mutations have no guarded opcode in this version and remain forbidden while
the bucket is protected. Additive deposits/compounding and deterministic
protocol accounting remain permitted under explicit field-scoped grants.

A transfer cannot clear the candidate guard. Zero and same-owner destinations
are rejected. Legacy unguarded transfers also reject contract and native
protocol destinations; the protocol-address set is exactly IIP-65 §6. For this
version guarded transfers retain that restriction too, avoiding changes to the
existing candidate-owner account model. Transfers that clear a self-stake
reference retain its persistent protection link. A future principal-exit
operation requires its own specification; ownership transfer is not a
bucket-unlock mechanism.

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
endorsement mutation layer, including `Upsert`, direct `PutState` paths, and
self-stake reference changes. Handler checks alone are insufficient. The layer
compares old and proposed values and requires a verified grant scoped to
`(candidateID, generation, nonce, op, permitted field changes, bucket IDs)`.
Only successful root verification issues that grant; a general bypass flag or
caller substitution is forbidden.

Once guarded, ECDSA-only `CandidateUpdate`, `CandidateTransferOwnership`,
`CandidateActivate`, `CandidateDeactivate` (Request and Confirm),
`SetVoterRewardOptIn`, self-stake `CandidateEndorsement` / `CandidateEndorsementOp`,
and unguarded self-stake mutations MUST fail with `ErrCandidateGuarded`.
Coverage includes unstake, withdrawal, transfer/consignment, restake, migration,
changing candidate, deleting or revoking endorsements, and clearing a self-stake
reference. Check the candidate guard after resolving the candidate/bucket and
caller authorization, before later business preconditions. If both guard
schemes apply, the candidate check precedes the bucket check. Unrelated voter
bucket operations keep IIP-65 behavior. Protocol rewards, vote accounting,
slashing and fork migrations require explicit, narrow protocol grants; no
user-supplied action can request one.

Stateless validation rejects malformed encoding, lengths, addresses, UTF-8,
unknown ops/algorithms, unused fields, invalid deadline shape, size excess and
insufficient intrinsic gas as invalid, non-includable actions. It does not
verify signatures against mutable state.

Execution order is fixed:

1. Snapshot; load sponsor and candidate, guard, and referenced records.
2. Check guard presence, exact generation/nonce, counter overflow, sponsor,
   anchor and deadline, in that order (`ErrGuardMismatch` except sponsor).
3. Check operation scope and existing business preconditions without writes:
   profile validity; transfer destination; activation bucket; deactivation
   phase; opt-in state; sub-root floor; certificate window; new-root uniqueness;
   routing eligibility, respectively for ops 1–9.
4. Reconstruct CAND_CALL with the execution-time owner; verify the current-root
   signature, then incoming-root acceptance, then sub-root acceptance, then
   certificate signature, whichever the op requires (`ErrGuardSignature`).
5. Issue the scoped grant, apply existing handler effects, update the guard and
   nonce, emit success logs, and settle the sponsor exactly once.

Deterministic failures revert the snapshot, emit no success logs, and produce a
failed receipt charging gas and advancing the sponsor account nonce once; the
guard nonce stays unchanged. Storage/backend errors, corrupt stored encoding,
failed revert, or failed settlement are fatal block-processing errors, never
failed receipts. Backend classification takes precedence over legacy
`ReceiptError` wrappers. `ErrStateNotExist` retains its deterministic meaning.
Use IIP-65 `ErrGuardMismatch`, `ErrGuardSignature`, `ErrGuardScope`, and existing
candidate/bucket/authorization statuses where applicable. New
`ErrCandidateGuarded`, `ErrCandidateNotGuarded`, and
`ErrDuplicateCandidatePQKey` status numbers and ActionCore oneof tags MUST be
allocated append-only in the integration release; none is claimed as assigned
by this draft. Missing guards use `ErrCandidateNotGuarded`.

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

#### 3.6 Web3 envelope

The following Solidity signatures use standard ABI encoding at the native
staking address. The first six arguments of every guarded method are
`candidateID, generation, nonce, deadline, anchorHeight, anchorHash`; the last
two are `sponsor, sig`. Intervening arguments follow the protobuf field order
in the operation table, with `blsPop` immediately after `blsPubKey` for UPDATE_PROFILE, and a new root flattened as
`rootAlgID, rootPubKey, acceptSig`. BIND arguments follow its protobuf order.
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
`0x02` selects the non-empty consensus sub-root. The signature covers
SUBTREE_CERT (§7), excluding itself. Root-signed certificates remain an
emergency fallback, but do not waive the committee sub-root PoP requirement.

Require `subtreeSeq > 0`, `subtreeSeq >= minSubtreeSeqFloor`, and
`startEpoch <= endEpoch`, with `endEpoch - startEpoch + 1 <= 8`.
A new certificate's sequence MUST exceed the consensus cursor's highest
sequence; the same known certificate is idempotent, while the same sequence
with a different ID is rejected. Sequence numbers never reset across root
changes. Registration is allowed for the current or next epoch start only.
Pre-registration does not advance the consensus cursor: it records the public
certificate separately. For registered certificates with a sequence above the
cursor, reject a different certificate with the same candidate/sequence by
checking the registry as well. The highest registered sequence is a restart
reservation floor, not a reason to reject the still-active earlier tree.
Only finalized commits advance `ConsensusCursor`.

Verify the issuer against the guard in the parent state of the block being
validated. Root/sub-root changes become effective for new consensus messages
at the next height after the action commits. The current block's witnesses
use its parent state, so rotating a key inside a block cannot invalidate that
block's own quorum. A root or sub-root rotation invalidates older-generation
certificates for future heights, even if their original window has not ended.
Historical blocks still use their own parent state. Cached verification MUST
include generation, signer role, key and revocation floor; a cache hit cannot
skip these checks.

Certificates travel on gossip ahead of use. A proposal MUST supply each
certificate not already in ancestor state that is necessary to verify its
mint/proposal/lock witnesses. A committed footer MUST retain all certificates
needed for its mint and commit witnesses that are absent from ancestor state.
Sort inline certificates by `(candidateID, certID)`, reject duplicates and
unreferenced entries. Packet-local caches cannot substitute for these syncing
requirements. Publication via op 7 can avoid inline transmission.

#### 4.2 Volatile-only signing and `WithStartupAbstention`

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
certificate observations, and select a strictly higher sequence. A durable
public sequence reservation or serialized HSM issuance is permitted; persisted
XMSS private state is not. A wall-clock timestamp alone cannot prove monotonicity.
Conflicting reservations require a new sequence and certificate. A pre-signed
public certificate without its corresponding still-live RAM private tree is
not a restart recovery mechanism.

Tree rotation prevents cryptographic WOTS+ leaf reuse. It does not prevent BFT
double-voting with two different trees. Preserve `WithStartupAbstention` and
`rolldposctx.go`'s `startupAbstention` whenever `eManagerDB` (BoltDB) signing state
is absent or stale: establish `abstainHeight` and
`abstainRound = roundNum + _abstainRounds`, and obey the existing round/lock
signing-state rules before resuming. This applies to minting, proposing and
voting; a new certificate never resets a consensus signing decision. Persistent
public signing decisions are allowed and distinct from XMSS leaf state.

Live-memory snapshots, active-active clones and restoring signer RAM are
forbidden. Detect VM-generation changes before signing where supported; retire
all trees and re-enter startup synchronization/abstention on change. Without
reliable clone detection, deployment MUST prevent cloning operationally.
Neither RAM-only storage nor VMGENID alone guarantees safety against an
undetected live clone.

### 5. Headers, proposals, votes, and finalization

#### 5.1 Wire layout and distinct signing roles

```
EndorsementV2 = candidateID(20) || certID(32) || uint64(subtreeSeq)
              || uint32(leafIndex) || uint64(timestampNano)
              || xmssSignature(1636)
HeaderSigV2   = certID(32) || uint64(subtreeSeq) || uint32(leafIndex)
              || uint64(timestampNano) || xmssSignature(1636)
```

These fixed sizes are 1,708 and 1,688 bytes, respectively. `HeaderSigV2`'s
candidate ID comes from `BlockHeader.ProducerPubkey`; it is not omitted from
identity resolution. Inline certificates are separate footer/proposal fields,
not part of these fixed sizes. New protobuf container fields are append-only;
field-number allocations are a release gate (§11).

| `msgKind` | Signer and `documentHash` |
|---|---|
| `0x10 HEADER_MINT` | Original minting proposer; `B.HashHeaderCore()` (32-byte BLAKE2b-256). Signed once. |
| `0x11 ROUND_PROPOSAL` | Designated proposer for `(height, round)`; `SHA-256(B.HashBlock()(32) || polDigest(32))`. |
| `0x00 PROPOSAL_VOTE` | Committee member; `B.HashBlock()(32)` directly. |
| `0x01 LOCK_VOTE` | Committee member; `B.HashBlock()(32)` directly. |
| `0x02 COMMIT_VOTE` | Committee member; `B.HashBlock()(32)` directly. |

For HEADER_MINT, `height` is the core height, `timestampNano` equals the core
mint timestamp, and `round` is the mint round derived from that timestamp by
the existing `RoundInfo` schedule. Verification checks the designated proposer
for that mint round, not the proposer of a later re-proposal. Other message
timestamps use the existing deterministic round-window checks; unknown kinds,
non-representable timestamps and round overflow are invalid.

In Stage B, `BlockHeader.ProducerPubkey` and `.Signature` retain the legacy
65-byte secp256k1 public key and signature. The PQ HEADER_MINT endorsement
travels in `BlockProposal` and `BlockFooter`. Its candidate ID MUST map to the
same original operator in the epoch snapshot. Both signatures must verify.

In Stage C, `BlockHeader.ProducerPubkey` contains `candidateID(20)` and
`.Signature` contains `HeaderSigV2`. Dispatch by fork height and exact length;
20-byte identity is distinct from a 65-byte secp256k1 public key. Reject
classical and mixed forms at this height. Preserve the raw header fields for
serialization/hashing rather than converting the ID into a crypto public key.
`Header.PublicKey()` returns nil, and all callers must handle that path.

`BlockCtx.Producer` resolves the header's candidate ID through the epoch
committee snapshot: EVM COINBASE is `candidate.Reward` if
`RewardAddressUpdated`, otherwise `candidate.Operator`. This is a new IIP-66
resolution rule, not the current `CandidateRewardAddress` helper (whose legacy
fallback is Owner). Rewarding block-reward attribution and slasher productivity
use `candidateID`; payout resolution separately retains IIP-59 routing rules.
The later round proposer never replaces the mint producer. Indexers, APIs,
block validation, EVM context, rewards and productivity MUST stop assuming that
`PublicKey().Address()` exists for every header.

**Proof of lock.** If delegate A mints block X in round r0, a later delegate B
may re-propose the exact block X in r1. It MUST preserve all header and body
bytes, the mint signature and `B.HashBlock()` so r0 lock evidence remains valid.
Only the outer ROUND_PROPOSAL endorsement changes. This is the path implemented
by `ProofOfLock` and `round.Block(HashOfBlockInLock())` in `rolldposctx.go`.

For a fresh mint, `polDigest = 0^32` and the proof is empty. For a locked
re-proposal, validate the proof first using the existing proof-of-lock quorum
semantics: a single-round PROPOSAL quorum, possibly complemented by COMMIT
votes, or a COMMIT quorum; LOCK votes alone are not a transferable proof.
All refer to X, and the proof round precedes the new proposal round except the
already-decided COMMIT case. Count distinct candidates, never signatures.
Then encode:

```
polDigest = SHA-256(uint32(tupleCount)
          || concat_sorted(candidateID(20) || certID(32) || uint32(leafIndex)))
```

Sort lexicographically by raw tuple bytes; reject duplicate tuples and multiple
entries for a candidate. Each tuple names its supplied, fully verified vote,
including its height, round and kind. The proof accompanies the proposal; the
digest is not a substitute for verifying it. This fixed encoding never uses
legacy proposal/vote protobuf hashes.

#### 5.2 Verification, cursors and slashable evidence

Check lengths, kind, height/round, epoch membership, designated proposer where
applicable, certificate availability, generation/floor/window, mirrored sequence,
and leaf index before XMSS verification. Verify over VOTE_MSG (§7), not a legacy
vote hash. Stage B additionally verifies the corresponding classical message
and identity. Quorums require `floor(2*N/3)+1` distinct active candidate IDs:
17 for a 24-member committee.

For newly finalized COMMIT endorsements, a candidate's cursor must advance:
a higher sequence, or the same certificate/sequence with a strictly greater
leaf index. Process each candidate once. Header mint and historical lock
witnesses are validated at their signing context and are NOT compared against
a later commit leaf cursor. A re-proposal must not be rejected just because
its original mint or proof uses older leaves. Gossip's highest-seen sequence
is a local admission hint, never a consensus validity rule for historical
proofs. Unknown same-sequence certificates cannot supersede known ones.

`SlashableLeafReuseProof` contains a certificate and two complete, valid,
distinct VOTE_MSG payloads and signatures with the same `(certID, leafIndex)`.
Identical retransmissions are not evidence. On verified evidence, immediately
blacklist that certID locally and invoke the slash/probation evidence hook.
`SlashableDoubleVoteProof` contains two valid signatures for the same
`candidateID, height, round, msgKind`, but different `documentHash` values,
even across different certIDs or generations. Both issuers must have been valid
in the respective signing contexts; include certificates and historical state
proofs as needed. Startup abstention is mandatory even when neither proof has
yet been observed.

Gossip timing MUST NOT mutate consensus state or retroactively invalidate
finalized blocks. A consensus blacklist/slash requires evidence finalized by
a deterministic protocol transition; its penalty and evidence serialization
must be supplied by the activation release. Local blacklisting prevents further
live use, not historical replay. No unsupported automatic economic penalty is
implied by the current slasher implementation.

**Footer state commitment.** Footer bytes are not hashed by `HashBlock()`.
Checkpoint selection and mint/proof inline-certificate registry writes that affect
staking state MUST therefore be part of the proposed pre-execution input, applied before
computing the existing `DeltaStateDigest`. Validators reproduce these writes
when validating the core. They MUST NOT add or replace a checkpoint after the
block is locked. Final COMMIT signatures and cursors depend on the block hash
and cannot be included in that same digest without a cycle. Their cursor
updates and any additional certificates first introduced by those commits are
applied deterministically as parent-finalization inputs when
executing the next block; its state digest commits to them. Alternate valid
footer quorums cannot be silently substituted for a parent whose successor
already commits to its cursor effects. Finalization inputs are retained for
replay and covered by the checkpointed history. Fork-specific tests MUST cover
both storage backends and avoid using post-commit arrival order as state input.

### 6. Epoch finality checkpoints and pruning

Let `H_e = EpochStartHeight(e+1) - 1`. Commit H_e through normal XMSS BFT first.
Only afterwards do epoch e delegates broadcast EPOCH_FINAL signed by the
PoP-verified consensus sub-root frozen in epoch e's committee snapshot. Cold
roots do not substitute for these checkpoint signatures. Later key rotations
must not change the historical checkpoint verification key. Nodes MUST preserve
the ability to finish the outgoing epoch checkpoint before retiring its key.

This adds zero SLH-DSA work to H_e's 450 ms CommitTTL or the PutPollResult path
at H_e+1. Obtain the next epoch committee root from the finalized H_e+1 poll
result before signing. Starting at H_e+2, the first proposer holding at least
17 valid distinct signatures MUST include the checkpoint in its proposed
`BlockFooter`. Peers MUST relay a completed quorum promptly. Availability is a
proposer duty, not a validity test based on what an individual verifier happened
to receive. Stage C block proposals in epoch e+2 are invalid unless epoch e's
checkpoint was finalized in an ancestor block. This deterministic backstop bounds
delay; lack of a checkpoint halts progress rather than relaxing finality.

```
EpochFinalityCheckpoint = uint64(epochNum) || uint64(terminalHeight)
                       || terminalBlockHash(32) || stateRoot(32)
                       || nextEpochCommitteeRoot(32) || uint32(signerCount)
                       || concat_sorted(candidateID(20) || uint64(generation)
                                        || slhSignature(16224))
```

Require the exact terminal height/hash, the authenticated global state root
obtained by executing that terminal block (not `Header.DeltaStateDigest`), and
the next committee from H_e+1. The integration MUST expose and independently
verify that state root on both backends. The next committee root is
`SHA-256(uint32(count) || concat(entries))`, where entries follow the canonical
poll/proposer order and each is
`candidateID(20) || operator(20) || reward(20) || bool(RewardAddressUpdated)
|| uint64(generation) || uint32(subRootAlgID) || bytes(consensusSubRootPK)`.
That order commits to scheduling as well as membership.

Signers are sorted by candidate ID, with one entry per candidate, and count
between 17 and 24. There can be different valid quorum subsets; canonical means
unique encoding of the selected set, not a globally unique signature set.
The first on-chain checkpoint for e is final; subsequent checkpoints for e are
invalid. Persist it under `_epochCheckpoint` atomically with its containing
block using §5.2. Do not wait for all delegates or a lexicographically preferred
quorum. Incoming checkpoints consume bounded footer verification resources (§9).
At most one checkpoint may be introduced per block, oldest outstanding epoch
first, and it MUST be included before minting/signing that block.

Until e's checkpoint is finalized on-chain, nodes MUST NOT prune XMSS witnesses
for e. Once finalized, non-archival nodes MAY prune witnesses for e only when
at least `FINALITY_RETENTION_EPOCHS = 720` later epochs have completed. Retain
headers/core data, original block hashes, signer/certificate/index/timestamp
metadata, committee/key history, checkpoints, certificates, state commitments
and proofs needed to authenticate checkpointed history. Pruning also removes
old header XMSS signature bytes; because these participate in the block hash,
a pruned header is an explicitly marked compact record, not a complete header
that can be reserialized and rehashed. APIs MUST distinguish them. Archival
nodes retain originals for full replay. Pruned bootstrap needs a trusted or
independently authenticated checkpoint and state commitment; this IIP does not
make missing historical signatures independently verifiable.

### 7. Signed transcripts

FIPS 205 adds `0x00 || uint8(len(ctx)) || ctx` for pure signing. Each transcript
has its own ASCII context. No further message tag is included. A deployed
layout change requires a new context version; draft layouts were never deployed.

| FIPS 205 context | Exact length |
|---|---|
| `IoTeX-PQ-Cand-Accept-v1` | 23 B |
| `IoTeX-PQ-Cand-Call-v1` | 21 B |
| `IoTeX-PQ-Cand-SubRoot-v1` | 24 B |
| `IoTeX-PQ-Subtree-Cert-v1` | 24 B |
| `IoTeX-PQ-Epoch-Final-v1` | 23 B |
| `IoTeX-PQ-Peer-Cert-v1` | 21 B |

CAND_ACCEPT, CAND_CALL, SUBROOT_ACCEPT, SUBTREE_CERT, EPOCH_FINAL, and PEER_CERT
use the corresponding context in table order. The chain domain is:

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
            || terminalBlockHash(32) || stateRoot(32) || nextEpochCommitteeRoot(32)

PEER_CERT = qconDomain(32) || candidateID(20) || uint64(generation)
          || uint8(nodeRole) || tlsEphemeralSPKIHash(32)
          || uint64(notBeforeUnix) || uint64(notAfterUnix)

VOTE_MSG = qconDomain(32) || certID(32) || uint64(height) || uint32(round)
         || uint8(msgKind) || uint64(timestampNano) || documentHash(32)
```

`owner` is execution-time Candidate.Owner. CAND_ACCEPT is signed by the
incoming cold root. On BIND, `newGeneration = 1`, resulting owner is the current
owner and callHash is `0^64`. On ROTATE_ROOT or TRANSFER_OWNERSHIP with a new
root, `newGeneration = generation+1` and `callHash = SHA-512(CAND_CALL)`;
resulting owner is respectively current owner or newOwner. SUBROOT_ACCEPT uses
`0^64` on BIND and `SHA-512(CAND_CALL)` on SET_CONSENSUS_SUBROOT, with the
resulting generation. No acceptance transcript includes its own signature.

The following exact opPayload encodings use §2 primitives, not protobuf:

| Op | opPayload |
|---|---|
| 1 | `bytes(name) || bytes(operatorAddress) || bytes(rewardAddress) || bytes(blsPubKey) || bytes(blsPop)` |
| 2 | `newOwner(20) || bool(hasNewRoot) || [uint32(rootAlgID) || bytes(rootPubKey)]` (brackets iff present) |
| 3 | `uint64(selfStakeBucketIndex)` |
| 4 | `uint32(deactivateOp)` |
| 5 | empty |
| 6 | `uint32(subRootAlgID) || bytes(consensusSubRootPK) || uint64(minSubtreeSeqFloor)` |
| 7 | `bytes(subtreeCert)` (includes the already-issued certificate signature) |
| 8 | `uint32(rootAlgID) || bytes(rootPubKey)` |
| 9 | `rewardAddress(20) || uint32(blockCommissionBps) || uint32(epochCommissionBps) || bool(autoDeposit) || uint64(autoDepositBucketIndex)` |

Incoming-root and sub-root acceptance signatures are excluded from opPayload,
so hashing the complete CAND_CALL has no circular dependency. The accepted keys,
operation, replay counters, anchor, destination and sponsor are all committed.
XMSS signs VOTE_MSG directly using the standardized randomized H_msg internals;
there is no FIPS context parameter for XMSS. The certID binds candidate identity,
generation, subtree sequence and key; verify those bindings explicitly.

### 8. Validator P2P authentication and transport

At QConDualHeight, consensus validator/sentry connections MUST negotiate
TLS 1.3 / QUIC with X25519MLKEM768 and disallow a classical-only Noise fallback
on those channels. Enabling a Go default is not evidence that a libp2p transport
actually negotiates it; integration tests MUST inspect the negotiated group
and reject downgrade attempts. Hybrid KEM is a transport confidentiality layer,
not an assumption of the consensus signature scheme. Optional rotating
256-bit PSKs on private validator/sentry tunnels provide another confidentiality
layer.

A PEER_CERT is signed by the candidate's active consensus sub-root and binds
the ephemeral TLS SPKI digest to candidate ID and current generation. Node roles
are `0 = validator`, `1 = sentry`; sentries receive a certificate from the
candidate sub-root rather than claiming independent committee membership.
Require `notBeforeUnix <= now <= notAfterUnix` and a validity interval no longer
than 86,400 seconds. Wall-clock validity is connection policy only, never block
validity. Bind proof of possession of the ephemeral key to the live TLS session;
a certificate copied to another session is insufficient. Reject a stale
generation and renew/re-authenticate connections on revocation. Legacy libp2p
PeerID possession alone does not authorize a consensus peer.

Before expensive verification, enforce authenticated peer quotas, bounded
message sizes, valid committee membership, and certificate cache limits.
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
| `MAX_QCAND_SIZE` | 65,536 bytes |
| `MAX_QCAND_VERIFICATIONS_PER_BLOCK` | 32 action verifications |
| `MAX_INLINE_CERTS_PER_BLOCK` | 24 distinct new certificates |
| `MAX_CHECKPOINTS_PER_BLOCK` | 1, with at most 24 signatures |
| `MAX_SUBTREE_EPOCHS` | 8 |
| `FINALITY_RETENTION_EPOCHS` | 720 |
| `MAX_DEADLINE_WINDOW` | 100,800 blocks |

`gas = G_BASE + G_BYTE * size + k * G_SLH_VERIFY`. `size` is the exact length
of the canonical protobuf action, including all signatures and nested messages,
excluding the ActionCore/envelope and ABI wrapper. Canonical encoding (§2)
makes this independent of encoder choice. Each scalar costs its minimal tag
varint plus its minimal value varint, and each present length-delimited field
costs tag varint plus length varint plus content; omit defaults. Check size and
arithmetic overflow before verification.

`k` is determined structurally: BIND has one root verification and one more if
a sub-root is present; ordinary guarded ops have one; transfer with a new root,
rotation, non-empty sub-root installation and certificate publication each have
two. Charge these costs even for failed signatures or early deterministic
failures. Count the structural `k` for every included action, successful or not,
against MAX_QCAND_VERIFICATIONS_PER_BLOCK. Exceeding it invalidates the block;
this explicit bound is additional to gas and intentionally differs from IIP-65's
latest gas-only limit. Inline certificates and checkpoints have separate bounds
above; cache hits do not discount consensus resource accounting. Combined worst
case is 80 SLH verifications per block across these three categories. P2P
processing additionally needs independent rate limiting.

Calibration MUST follow IIP-65 §8: full handler timing including decoding,
state reads, transcript reconstruction, all required verifications and writes,
on native amd64 with and without SHA extensions and native arm64. Publish
hardware, compiler, library, samples and tails; calibrate before assigning fork
heights and reconsider gas whenever the block gas limit changes. Mempools SHOULD
preverify after cheap sender balance/nonce checks and discard stale copies;
this does not remove includable failed-signature actions from consensus.

**Exact accounting.** The following tables are independently computed by
`verify_iip66.py` (outside this repository). They count fixed witness payloads,
not protobuf containers, transaction bodies, database indices, classical Stage B
witnesses, P2P proposal/lock traffic, or repeated certificate introductions.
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

Annual unpruned witnesses include commit envelopes, HeaderSigV2, full checkpoint
records and baseline certificates. Baseline certificates assume all 24 delegates
rotate every eight epochs with no restarts: `24 * (8760/8) * 16334` bytes/year.
This is not the Draft 1 estimate of a few certificates for the whole committee.

First-year pruned witnesses retain all envelope metadata, one year of
checkpoints and certificates, and a rolling 30-day window of commit **and header**
XMSS signatures. For k commit signers, the formula is:

```
blocksYear = 365 * 86400 / 2.5
blocksWindow = 30 * 86400 / 2.5
metadataPerBlock = k * (1708 - 1636) + (1688 - 1636)
unpruned = blocksYear * (k * 1708 + 1688) + annualCheckpoints + annualCerts
pruned = blocksYear * metadataPerBlock + blocksWindow * (k+1) * 1636
       + annualCheckpoints + annualCerts
```

This is first-year retained witness storage, not a constant annual growth rate
or a complete node database estimate. Metadata and checkpoints continue growing;
restart traffic and retention delays increase storage. Pure-stage steady-state
witnesses with all 24 commit signers exceed 40 decimal KB once the header is
included.

**XMSS work and performance.** Exact WOTS+ parameters are given in §2. Each
leaf requires 51 chains of 15 F steps (765), secret-element generation, and
50 L-tree hashes. The full tree additionally requires 65,535 Merkle internal
hashes. Counting only `65536 * 51` omits the Winternitz factor and L-tree.
A common rough engineering budget is about 1,000+ SHA-256 calls per leaf and
about `6.7 × 10^7–1.1 × 10^8` compressions per tree. These are estimates, not
exact NIST compression counts: F/H expand into domain-separated hashes and
PRFs, and prefix/midstate caching changes actual compression work substantially.
The exact algorithmic F/L-tree/Merkle counts are in the table above.

The requested implementation targets are ~30–60 ms tree generation on an
8–16 core validator with SHA-NI / ARMv8 SHA2, ~350–600 ms on one core, and 0 ms
steady-state rotation on the BFT critical path when background generation and
certification finish in advance. These are unverified targets, not measurements
in the inspected code and not consensus timeouts. Cold startup includes
synchronization, PoP/certification and abstention, not just tree generation.

Verification has 51 partial chains (about 7.5 F steps on average, with the
checksum affecting the exact average), 50 L-tree hashes and 16 Merkle path
hashes. The approximate budget of 450–900 SHA-256 calls must distinguish logical
F/H operations from underlying PRF calls/compressions. The targets are <0.15 ms
single-signature verification on one core and <1.2 ms for all 24 votes on four
cores, within Wake's 450 ms AcceptLockEndorsementTTL and CommitTTL. Activation
requires measured end-to-end latency including hashing, parsing, locks, network
propagation and tail behavior. The arithmetic verifier cannot certify these
performance claims.

### 10. Events, API, and compatibility

Emit `CandidateGuardChanged` only after a successful atomic transition, with
indexed candidateID and root key ID (`SHA-256(uint32(rootAlgID)||rootPubKey)`),
and data containing op, consumed generation/nonce, resulting generation/nonce,
execution-time owner, resulting owner and actual sponsor. BIND uses op zero and
its owner sender. The integration MUST publish the exact append-only log schema
before activation. Queries by immutable candidate ID return the canonical guard,
certificate, cursor and checkpoint records with the state height used. An absent
guard is represented as an empty record with zero counters; never synthesize a
record from a mutable owner lookup.

Legacy blocks and actions replay with their original fork rules. Existing
candidate BLS proto/state fields are retained even after their requirements are
retired. New protobuf oneofs and footer/proposal fields are appended, not reused.
No block header core field is repurposed. Block-header public-key dispatch and
pruned-header API support are coordinated breaking changes at the new gates.
Voter bucket guards retain their independent scope and authorization.

### 11. Required vectors and activation gates

The implementation release MUST publish and pass:

* Positive and negative FIPS 205 and XMSS known-answer tests; all transcript
  bytes, context lengths, domains and ABI selectors; malformed, duplicate,
  unknown-field and non-minimal protobuf/ABI tests; cross-network, wrong-owner,
  stale nonce, anchor-fork, deadline, sponsor and acceptance-splicing failures.
* Every operation and legacy escape hatch, including ownership transfer of a
  legacy empty-Identifier candidate, both deactivation phases, endorsement
  variants, direct mutation paths, independent bucket guards, contract internal
  calls, routing-slot writes and snapshot rollback on both storage backends.
* A mints / B re-proposes a locked unmodified block; distinct mint/round hashes,
  non-canonical PoL rejection, mixed proposal/commit proof semantics, header
  dispatch, COINBASE, rewards and productivity identity across ownership changes.
* Restart with absent/stale eManagerDB, startup abstention, tree exhaustion,
  background expiry rotation, sequence collision, VM cloning, leaf reuse and
  cross-certificate double voting. Test old lock/mint leaves against a newer
  commit cursor and cached certificates across revocation.
* Epoch boundary tests proving no SLH dependency in H_e commit or H_e+1 poll;
  checkpoint inclusion no earlier than H_e+2; alternate quorum subsets; missing
  checkpoints at e+2; footer state commitments; refusal to prune before finality;
  archival replay and authenticated pruned bootstrap.
* Full-handler gas and full-node timing benchmarks, DoS ceilings with failing
  actions and cache misses, P2P negotiated-group/downgrade tests, and an external
  cryptographic and consensus review.

Before assigning activation heights, publish the actual proto field and receipt
status allocations, confirmed storage tags and Erigon object indices, pinned
IIP-59 contract bindings, deterministic evidence/penalty integration, state-root
API and pruning proof format, and all benchmark results. These are explicit
release gates; a prose update and an arithmetic script alone do not establish
that a new consensus protocol is safe to activate.

## Rationale

A cold root separates asset/control authority from the online consensus host.
Mandatory sub-root PoP makes committee eligibility depend on possession of a
usable key. Emergency root-issued certificates remain possible without requiring
the cold key to sign every epoch checkpoint or restart certificate.

XMSS makes frequent messages smaller while SLH-DSA supplies stateless key
certification and epoch checkpoints. Hash-based signatures avoid relying on
lattice or elliptic-curve hardness for consensus authentication; they do not
prove immunity to all mathematical attacks. BLAKE2b block hashes, SHA-256
certificate IDs and committee digests still have their own collision-security
bounds, distinct from a signature parameter's security category.

Volatile trees reduce disk rollback risk, but do not replace consensus locking,
startup abstention or clone prevention. Correct tree-build accounting includes
all WOTS+ chain steps and L-tree compression. Background preparation removes
rotation from the steady-state critical path only if it completes in time.

Delaying checkpoints until after the epoch's terminal commit and next poll
snapshot keeps stateless signing outside the terminal BFT deadline. The e+2
backstop gives a deterministic liveness cost if a stateless quorum is unavailable.

## Security Considerations

Bind before owner-key compromise. After binding, loss of the cold root has no
ECDSA escape hatch. An online sub-root compromise permits consensus forgery
until revoked, but cannot issue candidate-management grants. A root compromise
can change the candidate; a stateless checkpoint is not protection against a
later compromise of enough historical checkpoint keys. Trusted checkpoints,
key retirement and authenticated historical committee transitions remain part
of long-range security.

A compromised or cloned XMSS signer can reuse leaves. Immediate local
blacklisting limits further use but is not a substitute for deterministic
on-chain evidence handling. Bearer sponsorship permits copying and gas griefing;
authenticated transport and admission budgets do not replace signature checks.
Pruning trades independent historical replay for authenticated checkpoints and
retained state proofs; archives remain necessary.

## Implementation

This revision specifies changes to staking actions/state managers, block header
serialization and producer resolution, Roll-DPoS proposals/endorsement manager,
footer finalization, rewarding/slashing identity, Erigon storage registration,
IIP-59 execution adapters, and validator transport. No implementation or measured
latency is claimed by this document. The standalone `verify_iip66.py` computes
and checks the published arithmetic, selector, domain and encoding values using
only the Python standard library; it is not a cryptographic implementation.

## Revision History

**Draft 2 (2026-12-03)** replaces mutable-owner guard indexing with immutable
candidate IDs, closes control-plane escape hatches, defines all operations and
acceptance transcripts, requires sub-root PoP, splits mint from round proposal,
delays checkpoints, retains startup abstention, and corrects resource accounting.
All undeployed Draft 1 transcripts and action schemas are superseded.

## Copyright

Copyright and related rights waived via
[CC0](https://creativecommons.org/publicdomain/zero/1.0/).
