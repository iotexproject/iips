```
IIP: 66
Title: Pure-Hash Post-Quantum Roll-DPoS Consensus and Validator Control Plane
Author: Raullen Chai (@raullenchai)
Discussions-to: https://github.com/iotexproject/iips/pull/94
Status: Draft
Type: Standards Track
Category: Core
Created: 2026-12-03
Updated: 2026-12-16
Requires: 52, 59, 61, 63, 65
Stage-Prerequisites: Stage A (QConGuardHeight, §§2-3): 52, 59, 61, 63, plus IIP-64 algorithm ID constants and IIP-65 Asset Shelter §4/§6 encoding & shared ReceiptStatus codes (standalone on Mainnet; zero runtime dependency on IIP-64 contracts or IIP-67 BunkerNet); Stage B (QConDualHeight, §§4-9): Stage A plus hard-fork-governed Mainnet anchors {0x0012, 0x0030} and >= 24 ready active seats in the top 36 + K rank window; Stage C (QConPureHeight, §§1-10): Stage B plus >= 24 ready active seats and MIN_GUARDED_VOTE_BPS (>= 6700 bps) sheltered top-36 voting weight under active IIP-65 _bucketGuard records and IIP-66 protectedSelfStakeBuckets
```

## Simple Summary

This proposal upgrades IoTeX validator administration and Roll-DPoS consensus
(36 consensus delegates, 24 active block producers per epoch, 2.5-second nominal
blocks) to pure hash-based post-quantum cryptography under the `IIP-63` PQAI
Security Charter:

* **What changes:** Each delegate separates an offline `SLH-DSA` cold root
  (for candidate ownership, profile, self-stake, and reward routing) from an
  online `SLH-DSA` consensus sub-root (which certifies short-lived `XMSS`
  signing trees for frequent block/vote messages and signs delayed epoch
  checkpoints). The upgrade activates across three fork heights: Stage A
  (candidate guards), Stage B (dual `ECDSA ∧ XMSS` consensus, incremental
  `SMT-256` epoch checkpoints, and `EmergencyElectionFreeze`), and Stage C
  (pure hash-based consensus retiring legacy block/vote signatures and BLS
  registration).
* **Who is affected:** Consensus delegates, candidate owners/operators,
  delegated staking voters, node/indexer operators, and tooling maintainers.
  Historical block replay remains unchanged.
* **What approval authorizes:** Preparing audited client releases and Canary
  Testnet rehearsals for Stages A, B, and C, subject to explicit activation
  gates (including 24 ready active seats and `>= 67%` sheltered top-36 voting
  weight under `IIP-65` Asset Shelter before Stage C). Core hash anchors are
  governed exclusively by audited Mainnet hard forks.
* **Safety and recovery boundaries:** Consistent with `IIP-63` Law II (safety
  over liveness), bounded committee degradation (`17..24` active seats) and
  single-node/minor (`<= 7`) journal-loss abstention preserve liveness only
  within stated fault budgets; severe multi-validator journal amnesia or a
  catastrophic core-anchor break fails closed to a coordinated hard fork.
  Future post-quantum peer-identity authentication beyond today's shipped
  hybrid TLS transport is intentionally decoupled from `IIP-66` baseline
  activation.

## Abstract

`IIP-65` (Asset Shelter) protects eligible voter staking buckets with
hash-based guards. `IIP-66` extends pure hash-based authorization to candidate
administration and replaces classical Roll-DPoS consensus authentication across
IoTeX's 36 consensus delegates (24 active block producers per 1-hour / 1,440-block
epoch at 2.5-second nominal blocks).

This specification defines: (1) immutable candidate-ID guards, shared mutation
enforcement, safe self-stake release/migration across ownership transfers, and
locked `IIP-59` reward routing; (2) canonical fixed-layout signed transcripts
and FIPS 205 / NIST SP 800-208 encoding rules under hard-fork-governed hash
anchors; (3) parent-state-ordered `XMSS` subtree certificates, volatile-only
signing, and explicit crash/amnesia/Byzantine restart recovery boundaries;
(4) separate block-mint and round-proposal signatures, non-stateful footers,
Stage C unsigned deterministic system actions, and double-mint/double-vote
evidence; (5) delayed epoch checkpoints committing to an incremental `SMT-256`
state root, an immutable epoch-start 24-slot validator-set snapshot, and a
deterministic `EmergencyElectionFreeze` state projection; and (6) the honest
boundary between IoTeX's shipped hybrid PQ TLS peer transport and future
optional PQ peer-identity evolution.

IoTeX permanently rejects pairing-based (`BLS12-381`) consensus aggregation on
Mainnet, superseding the unactivated consensus portion of `IIP-52`. Current
implementation baseline references and repository status appear in the
*Implementation Status* section below.

## Motivation

A compromise of candidate owner keys can bypass a profile-only guard by calling
`CandidateTransferOwnership`. A compromise of operator signing keys can forge
consensus votes regardless of voter bucket protection. Both surfaces need
protection, with enforcement below the individual action handlers.

Roll-DPoS also permits a different delegate to re-propose a locked block. The
block's original hash must survive that change of proposer. A single signature
serving both block minting and round proposal cannot express this correctly.

Furthermore, under a "bind before owner-key compromise" migration model,
unmigrated ECDSA stake remains vulnerable after a break; without a bounded,
committee-triggered freeze on post-break election re-points, compromised
unmigrated stake could capture the committee within a single 1-hour epoch and
subvert migrated users' consensus protections before a coordinated Mainnet
emergency remediation hard fork deploys. Likewise, every consensus and
restart-recovery rule must state its exact fault model honestly and fail closed
to a coordinated hard fork whenever safety invariants cannot be preserved
automatically.

## Specification

The key words MUST, MUST NOT, SHOULD, and MAY are interpreted as in RFC 2119.
All new rules are fork-gated. `ParamsV1` denotes the parameters in this revision;
changes require a new version and preserve historical replay.

**Authoritative Mainnet time base (`IIP-63` alignment).** All durations and
derived block constants in this specification use IoTeX Mainnet's post-Wake
**2.5-second nominal block time**: `1,440` blocks per epoch (`1` hour),
`34,560` blocks per day (`24` epochs), `483,840` blocks per 14 days (`336`
epochs), and `12,614,400` blocks per 365-day year (`8,760` epochs).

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
| A: `QConGuardHeight` | Enable candidate guards, guarded operations (`ops 1–11`, including issuer-authorized `PUBLISH_SUBTREE_CERT` `op = 7`, `RELEASE_SELF_STAKE` `op = 10`, and `SET_BACKUP_KEYS` `op = 11`), subtree certificate registration, and the shared mutation layer. Classical consensus remains unchanged. **Prerequisites:** `IIP-52`, `IIP-59`, `IIP-61`, `IIP-63`, `IIP-64` algorithm ID constants (`0x0012`, `0x0022`, `0x0030`, `0x0032`), and `IIP-65` Asset Shelter canonical protobuf/ABI rules (§4), shared `ReceiptStatus` codes (`216–221`), and protocol-address exclusion set (§6). **Strictly standalone on Mainnet:** zero runtime dependency on `IIP-64` precompile/contracts (`0x64000B`, Hegotá `EIP-8141`/`EIP-7851`) or `IIP-67` `BunkerNet`. PQ-consented third-party endorsement locking (`endorserConsentSig`, §3.2) is gated on `QConEndorsedConsentHeight` (`max(QSBHeight, QConGuardHeight)`, or a later configured height if deferred, aligning with `IIP-65` `GuardedBucketOp` `ops 7–9`). |
| B: `QConDualHeight` | Require strict `ECDSA ∧ XMSS` (**AND** logic, never `OR` or single-leg fallback) for headers, proposals, and votes. Enable deterministic `SubmitEpochCheckpoint` (`ActionCore = 63`), incremental `SMT-256` state commitments, `EmergencyElectionFreeze` (`ActionCore = 64`), `LiftElectionFreeze` (`ActionCore = 78`), and immutable epoch-start 24-slot `IoTeX-IIP66-EpochValidatorSet-v1` snapshots (§6.1). Filter for QCon-ready candidates strictly within the vote-ranked top `NumCandidateDelegates + K` (`K <= 12`, e.g., top `48` under `ParamsV1`) in `Proposers` / `Delegates` (requiring active guard, non-empty PoP-verified `consensusSubRootPK`, and usable cert/anchor) in addition to existing `IIP-61` eligibility. **Prerequisites:** All Stage A prerequisites, hard-fork-governed Mainnet anchors `{0x0012, 0x0030}` (`IIP-63` Law II; no Mainnet runtime dependency on `IIP-67` `BunkerNet`), and `>= 24` ready active seats in the top `36 + K` window. Shipped `go-p2p` hybrid PQ TLS (`X25519MLKEM768`) is part of Base Hardening (§8); custom `/iotex-pqtls/1.0.0` peer identity is NOT a Stage B activation prerequisite. |
| C: `QConPureHeight` | Require PQ headers, votes, and proposals exclusively; reject classical header/vote/proposal fields; switch deterministic system actions (`GrantReward`, `PutPollResult`, `ScheduleCandidateDeactivation`) to unsigned canonical envelopes resolved via `EpochCommitteeRecord` (§5.1). Retire `Candidate.BLSPubKey` registration and `EnforceBLSPoP` requirements; retain all existing proto/state fields and historical validation. Require new `CandidateRegister` to atomically bind a guard (§3.2). **Prerequisites:** All Stage B prerequisites, `>= 24` ready active seats in the top `36 + K` window, AND the normative guarded voting-power readiness gate **`MIN_GUARDED_VOTE_BPS` (`>= 6700` bps of active top-36 consensus-delegate vote weight in active `IIP-65` Asset Shelter `_bucketGuard` records or `IIP-66` `protectedSelfStakeBuckets`, measured at `H_sched`)**. Hard-fork-governed backup anchors (`0x0022`/`0x0032`) remain configurable via `SET_BACKUP_KEYS` and standby `op = 7` certificates once admitted by Mainnet hard fork (§2). |

**Bounded rank-window readiness filter, activation readiness, and deterministic postponement.**
On IoTeX mainnet, Roll-DPoS elects **36 consensus delegates** (`NumCandidateDelegates = 36`),
from which **24 active block producers** (`NumDelegates = 24`) are rotated each
epoch with a fixed BFT quorum of **17 of 24**. QCon readiness MUST NEVER allow
low-stake Sybil candidates to outrank high-stake voters without a stake-rank
floor:
1. At and after `QConDualHeight` (and when evaluating `H_sched` activation
   readiness), poll calculation (`CalculateCandidatesByHeight`) MUST first rank
   all `IIP-61`-eligible candidates strictly by descending vote weight (preserving
   existing tie-breaking) and restrict consideration to the **bounded rank window
   of the top `NumCandidateDelegates + K` candidates**, where
   `K = QCON_RANK_WINDOW_SLACK` satisfies `0 <= K <= 12` (`K = 12`, i.e., top `48`
   in `ParamsV1`). **Candidates ranked outside the top `NumCandidateDelegates + K`
   window MUST NEVER enter the 36-delegate consensus pool or the 24-seat active
   epoch committee, regardless of QCon readiness.**
2. QCon readiness (active `CandidateGuardRecord`, non-empty PoP-verified
   `consensusSubRootPK` under an active Mainnet core anchor, and at least one
   valid registered `SubtreeCert` under `subRootGeneration` covering that epoch
   under an active core vote anchor) applies **strictly as a
   filter inside that top `NumCandidateDelegates + K` window**, preserving
   relative vote-weight order among passing candidates to select up to
   `NumCandidateDelegates` (`36`) consensus delegates and rotate up to
   `NumDelegates` (`24`) epoch seats. Unready incumbents inside the window are
   filtered out and **leave unfilled committee slots empty/inactive** rather than
   promoting candidates from outside the top `NumCandidateDelegates + K` rank
   window.

At each Dual/Pure activation boundary `H_sched`, the parent-state top
`NumCandidateDelegates + K` rank window MUST yield at least 24 distinct rotated
QCon-ready active epoch seats so that all 24 active epoch block-producing seats
are populated. In addition, at a **Stage C (`QConPureHeight`)** activation
boundary `H_sched`, parent-state guarded voting power across the active top-36
(`NumCandidateDelegates`) consensus delegates MUST satisfy the normative
guarded voting-power readiness gate:
`guardedTop36VoteWeight * 10000 >= totalTop36VoteWeight * MIN_GUARDED_VOTE_BPS`
(**`MIN_GUARDED_VOTE_BPS = 6700`**, i.e., `>= 67.00%` of active top-36 vote
weight held in active `IIP-65` Asset Shelter `_bucketGuard` records with
`len(publicKey) > 0` or `IIP-66` `protectedSelfStakeBuckets`, measured
deterministically in parent state at `H_sched`, with `totalTop36VoteWeight > 0`).
Quorum remains fixed at 17; filtering MUST NOT shrink its
denominator below 17. If fewer than 24 ready active epoch seats exist within the
top `NumCandidateDelegates + K` window at `H_sched` (including if a candidate
revokes, enters `IIP-61` exit, or loses an anchor right before the boundary) —
or, for Stage C, if guarded top-36 voting power is below `MIN_GUARDED_VOTE_BPS` —
**activation MUST deterministically postpone to the next epoch boundary
`H_sched + m * EpochLength` at which at least 24 ready seats exist within the
top `NumCandidateDelegates + K` window (and, for Stage C, guarded top-36 voting
power meets `MIN_GUARDED_VOTE_BPS`)** in the parent poll snapshot; the chain
continues cleanly in the prior stage until then and MUST NEVER silently fall back
to unguarded delegates or promote candidates outside the rank window. Governance
SHOULD NOT assign `QConDualHeight` or `QConPureHeight` until **all 36 consensus
delegates** (or at least **28–36 ready candidates** inside the top `36 + K`,
providing comfortable rotation headroom above the 24 active epoch seats) are
bound and verified on-chain. `IIP-61` scheduled exits MUST be applied before
checking the next committee; `lastExitEpoch` and `REQUEST`/`CONFIRM` timing MUST
retain their existing meanings. A guard MUST NOT accelerate an exit or keep an
exited delegate eligible.

**Post-activation degraded committee (`17..24` active epoch seats) and explicit availability limits.**
Once Stage B or Stage C is active, subsequent epochs continue operating whenever
the top `NumCandidateDelegates + K` rank window yields at least **17** and at
most **24** active rotated committee seats (`17 <= activeCount <= 24`) holding
valid PQ consensus authority. Unready incumbents leave their slots empty/inactive
(zeroed in fixed 24-slot structures, §6.1) rather than admitting low-stake
candidates from outside the top `36 + K` window. Quorum remains strictly **17**
distinct active valid PQ seats (never reduced below 17). Inactive/empty slots
MUST NOT propose, mint, or vote at Stage B/C (their slots time out cleanly to
the next round); `EpochFinalityCheckpoint`, `EmergencyElectionFreeze`, and
`LiftElectionFreeze` all accept `17..24` valid seats with quorum `>= 17`.

*Separated safety, liveness, and emergency-stop assumptions:*
- **Safety:** Holds under `f <= 7` Byzantine active seats because quorum is fixed
  at `17` of `24` (`17 + 17 - 24 = 10 > 7`).
- **Liveness margin:** An epoch with `activeCount` active seats tolerates at
  most `activeCount - 17` additional offline/faulty producers. When
  `activeCount == 17`, **zero additional outage margin remains** — any single
  additional offline or revoking producer halts block production until an
  inactive/offline producer recovers or a coordinated hard fork intervenes.
- **Backup readiness:** Optional `SET_BACKUP_KEYS` (`op = 11`) slots do **not**
  by themselves establish a 17-validator backup quorum; surviving a future
  hard-fork anchor retirement without downtime requires at least 17 active
  delegates to have registered backup keys and standby certificates beforehand.
- **Fail-closed emergency boundary (`IIP-63` Law II):** If active ready seats
  drop below 17, or if a surviving core hash anchor is retired without 17 ready
  backup seats, consensus intentionally halts (safety over liveness) pending a
  coordinated Mainnet hard fork rather than falling back to classical keys.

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
| `0x0012` | SLH-DSA-SHA2-192s | 48 B | 16,224 B | Cold root, consensus sub-root, checkpoints, emergency freeze/lift |
| `0x0030` | XMSS-SHA2_16_192, OID `0x0000000E` | 52 B | 1,636 B | Ephemeral BFT consensus signatures |

SLH-DSA uses the final [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final)
pure external interface, including its SHA-512 instantiation for this parameter
set (NIST Category 3). No intermediate prehash replaces the message. XMSS uses
the parameter set and algorithm in [NIST SP 800-208](https://csrc.nist.gov/pubs/sp/800/208/final).
Software RAM-only signing is an operational profile of this IIP, not a claim of
full SP 800-208 deployment compliance: that publication additionally requires
non-exportable hardware key/signature generation.

For XMSS (`n = 24`, `w = 16`, `len1 = 48`, `len2 = 3`, `len = 51`, `h = 16`):

```
xmssPubKey    = uint32(xmssOID) || root(24) || SEED(24)
xmssSignature = uint32(leafIndex) || r(24) || sig_ots(1224) || auth_path(384)
```

where `xmssOID` MUST match the exact SP 800-208 OID of `SubtreeCert.subtreeAlgID`
(`0x0000000E` for `0x0030` `XMSS-SHA2_16_192`; `0x00000014` for `0x0032`
`XMSS-SHAKE256_16_192` if later activated by Mainnet hard fork). Reject an
incorrect or mismatched OID, an index outside `[0, 65535]`, or inconsistent
outer and inner indices. Unknown or unactivated algorithm IDs MUST be rejected
under `ParamsV1`. Require `algID <= 65535` before converting to `uint16(algID)`;
existing `uint32` wire fields MUST NOT be narrowed or truncated.

**Hard-fork-governed Mainnet core anchors (`IIP-63` Law II).**
Under `IIP-63`, IoTeX Mainnet does **not** deploy a runtime on-chain
cipher registry or automatic anchor-quarantine mechanism for consensus
algorithms. Core hash-based anchor schemes (roles below) are
admitted, activated, and retired **exclusively via audited Mainnet hard forks**
(parameterized in consensus `FeatureCtx` / `ParamsV*`). Historical replay
always validates blocks using the anchor set active at the historical block's
height. Under `ParamsV1`, the active Mainnet core anchor set is
`{0x0012, 0x0030}`. Standalone consensus or control-plane authority requires an
active, role-compatible core anchor; non-anchor, shadow, unactivated, or
retired algorithms MUST NOT authorize new `IIP-66` messages.

A future Mainnet hard fork MAY admit `0x0022` (`SLH-DSA-SHAKE-192s`) and
`0x0032` (`XMSS-SHAKE256_16_192`, SP 800-208 OID `0x00000014`) as backup core
anchors only after parameter/OID, encoding, known-answer, resource-bound, and
audit gates are published. Their 192-bit (NIST Category 3) profiles retain the
48/16,224 and 52/1,636 byte key/signature sizes; algorithm dispatch MUST select
the governed SHAKE-256 implementation, never reinterpret a SHA2 key or
signature. The SHA2 XMSS OID (`0x0000000E`) applies only to `0x0030`, and
`SubtreeCert.subtreeAlgID` MAY select any Mainnet-active vote anchor authorized
for `ANCHOR_ROLE_CONSENSUS_VOTE` (`0x01`, e.g., `0x0030`, or `0x0032` once
fork-activated). All `0x0012`/`0x0030` role checks in this IIP mean the
selected, fork-activated, role-compatible core anchor. Other parameter sizes
require a new specification version.

**Canonical `anchorRoles` bitmask:**
- `ANCHOR_ROLE_CONSENSUS_VOTE = 1 << 0` (`0x01`): ephemeral BFT consensus votes
  and headers (`0x0030`, backup `0x0032`; `anchorRoles = 0x01`).
- `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT = 1 << 1` (`0x02`): online consensus
  sub-root, epoch finality checkpoints, and emergency freeze/lift
  (`0x0012`, backup `0x0022`).
- `ANCHOR_ROLE_COLD_ROOT = 1 << 2` (`0x04`): offline cold-root custody
  (`0x0012`, backup `0x0022`; thus `0x0012` and `0x0022` carry immutable
  `anchorRoles = 0x06`).

**Backup-anchor pre-authorization and deterministic epoch/fork-boundary cutover.**
Each `CandidateGuardRecord` (§3.1) carries optional pre-authorized backup-anchor
slots `backupRoot{AlgID, PK}` (`ANCHOR_ROLE_COLD_ROOT`, `0x04`) and
`backupSubRoot{AlgID, PK}` (`ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT`, `0x02`),
configured with PoP acceptance signatures via `SET_BACKUP_KEYS` (`op = 11`, §3.3)
once a backup anchor (such as `0x0022`) has been admitted by a Mainnet hard
fork. Delegates MAY also pre-publish **standby** `SubtreeCert`s via
`PUBLISH_SUBTREE_CERT` (`op = 7`, §3.3) signed by their non-empty
`backupSubRoot` (`signerRole = 0x02`) or `backupRoot` (`signerRole = 0x01`)
and/or targeting a fork-activated backup vote anchor (e.g., `0x0032`). Standby
certificates signed by a backup issuer are stored in `_subtreeCert` and remain
unusable for consensus headers, proposals, or votes until a Mainnet hard fork
retires the primary anchor and activates the backup key.

To preserve **immutable epoch-start authentication snapshots** (§6.1) with zero
mid-epoch key-substitution contradiction:
- Any Mainnet hard fork retiring a core hash anchor (`0x0012` or `0x0030`) MUST
  activate either **(a) at an epoch boundary `EpochStartHeight(e)`** (installing
  the new `EpochCommitteeRecord(e)` and `IoTeX-IIP66-EpochValidatorSet-v1`
  snapshot using each candidate's surviving `effectiveSubRoot` before block
  execution), **OR (b) at an emergency hard-fork height `H_fork`** that
  explicitly installs a **versioned replacement snapshot** (`EpochCommitteeRecord`
  and `IoTeX-IIP66-EpochValidatorSet-v1`) in consensus pre-state at `H_fork`
  before executing any transactions or consensus votes at `H_fork` (invalidating
  any partial pre-fork attestations from the superseded snapshot).
- At and after the retirement fork height `H_fork` (evaluating parent state /
  fork active anchor set), define a candidate's live anchor authorities
  deterministically:
  - `effectiveRoot(guard, H)` equals `(guard.rootAlgID, guard.rootPubKey)` while
    `guard.rootAlgID` is an active core anchor; if `guard.rootAlgID` is retired
    by hard fork at `H_fork`, then starting at **`H_fork`**,
    `effectiveRoot(guard, H)` cuts over to `(guard.backupRootAlgID, guard.backupRootPK)`
    (provided `backupRootPK` is non-empty and `backupRootAlgID` is an active
    core anchor; otherwise root control-plane operations fail closed until
    hard-fork rescue, never falling back to ECDSA). A subsequent `ROTATE_ROOT`
    (`op = 8`) or `TRANSFER_OWNERSHIP` (`op = 2`) supplying
    `newRootGuard == (backupRootAlgID, backupRootPK)` atomically promotes the
    surviving backup root into `(rootAlgID, rootPubKey)` and clears
    `backupRootAlgID = 0, backupRootPK = empty` without violating pairwise key
    distinctness (§3.1, §3.3).
  - `effectiveSubRoot(guard, H)` equals `(guard.subRootAlgID, guard.consensusSubRootPK)`
    while `guard.subRootAlgID` is an active core anchor; if `guard.subRootAlgID`
    is retired by hard fork at `H_fork`, then starting at **`H_fork`** (via the
    epoch-boundary or fork-installed replacement snapshot),
    `effectiveSubRoot(guard, H)` cuts over to `(guard.backupSubRootAlgID, guard.backupSubRootPK)`
    (provided `backupSubRootPK` is non-empty and `backupSubRootAlgID` is an
    active core anchor, preserving `subRootGeneration`). Likewise, any
    `SubtreeCert` whose `subtreeAlgID` or issuer anchor was retired at `H_fork`
    becomes invalid at `H_fork`, cutting consensus over to pre-published
    standby `SubtreeCert`s under the surviving active anchor.
- **Per-role readiness requirement for a retirement hard fork:** Governance
  SHOULD NOT activate a hard fork retiring a primary anchor unless a replacement
  core anchor is already active for each affected role bit (`0x01`, `0x02`,
  `0x04`) and at least 17 distinct active committee members hold pre-authorized
  backup keys / standby certificates under the surviving anchor; if fewer than
  17 active seats survive after retirement, consensus intentionally fails closed
  (`IIP-63` Law II) pending coordinated hard-fork recovery rather than weakening
  verification.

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

#### 3.1 State, key roles, and Cross-IIP 64–67 allocation table

`rootPubKey` (with optional pre-authorized `backupRootPK`) is the offline cold
authority for ownership, profile, self-stake, reward routing, backup-key
registration, and emergency revocation/rotation. `consensusSubRootPK` (with
optional pre-authorized `backupSubRootPK`) is a separate online validator/HSM
authority for `SubtreeCert`, `EPOCH_FINAL`, `EmergencyElectionFreeze`, and
`LiftElectionFreeze`; it confers no candidate-management grant. An absent
sub-root or backup key is empty, not an all-zero key. Non-empty all-zero keys
are invalid. Within a candidate, all present keys among
`{rootPubKey, consensusSubRootPK, backupRootPK, backupSubRootPK}` MUST be
pairwise distinct, and none may collide with any primary or backup PQ key of
another candidate (`ErrDuplicateCandidatePQKey`). When a post-retirement-fork
`ROTATE_ROOT` (`op = 8`) or `TRANSFER_OWNERSHIP` (`op = 2`) promotes a surviving
`backupRootPK` into `rootPubKey` (or `SET_CONSENSUS_SUBROOT` `op = 6` / atomic
sub-root replacement on `op = 2`/`8` promotes a surviving `backupSubRootPK` into
`consensusSubRootPK`), the corresponding backup slot MUST be cleared atomically
in the same transition so post-state pairwise distinctness holds without
self-collision (§3.3). Key uniqueness is checked against all active records,
not only the elected committee.

**Unified Cross-IIP 64–67 Wire & Storage Allocation Table.** All new `ActionCore`
oneof tags (`56–79`), `ReceiptStatus` values (`200–245`), and
`state.StakingNamespace` key prefix tags (`0–25`) MUST obey this unified
registry without collision. No tag may be allocated by appending blindly to an
unrelated `iota` enumeration. Experimental `BunkerNet`-only contract addresses
are defined exclusively in `IIP-67` and are not deployed on Mainnet under this
specification.

| Surface | ID / Tag | Symbol / Record | IIP / Source | Notes |
|---|---|---|---|---|
| `ActionCore.action` | `56` | `setCommissionRate` | `IIP-59` | Deployed (`iotex-proto` `v0.6.14`) |
| `ActionCore.action` | `57` | `setVoterRewardOptIn` | `IIP-59` | Deployed (`iotex-proto` `v0.6.14`) |
| `ActionCore.action` | `58` | `setVoterRewardDestination` | `IIP-59` | Deployed (`iotex-proto` `v0.6.14`) |
| `ActionCore.action` | `59` | `bindBucketGuard` | `IIP-65` | Asset Shelter Stage 1 (`iotex-proto` `v0.6.14`) |
| `ActionCore.action` | `60` | `guardedBucketOp` | `IIP-65` | Asset Shelter Stage 1 (`iotex-proto` `v0.6.14`) |
| `ActionCore.action` | `61` | `bindCandidateGuard` | `IIP-66` | Candidate guard binding (§3.2) |
| `ActionCore.action` | `62` | `guardedCandidateOp` | `IIP-66` | Guarded candidate ops `1–11` (`op = 7` issuer-only, `op = 11` `SET_BACKUP_KEYS`) |
| `ActionCore.action` | `63` | `submitEpochCheckpoint` | `IIP-66` | Primary & fallback epoch checkpoints (§6) |
| `ActionCore.action` | `64` | `emergencyElectionFreeze` | `IIP-66` | `EmergencyElectionFreeze` (§6.2) |
| `ActionCore.action` | `65` | Reserved | `IIP-66` | Reserved (unused under `ParamsV1`; severe multi-validator amnesia uses coordinated hard-fork recovery, §4.2) |
| `ActionCore.action` | `66–75` | Reserved (`10` slots) | `IIP-65` | Reserved for future `IIP-65` Asset Shelter extensions |
| `ActionCore.action` | `76–77` | Reserved (`2` slots) | Reserved | Unallocated |
| `ActionCore.action` | `78` | `liftElectionFreeze` | `IIP-66` | 17/24 `LiftElectionFreeze` (§6.2) |
| `ActionCore.action` | `79` | Reserved expansion | Cross-IIP | Unallocated |
| `ReceiptStatus` | `200–215` | Existing staking codes | Core staking | Deployed (`iotex-proto` `v0.6.14`) |
| `ReceiptStatus` | `216–221` | `ErrBucketGuarded` (`216`), `ErrBucketNotGuarded` (`217`), `ErrGuardMismatch` (`218`), `ErrGuardSignature` (`219`), `ErrGuardScope` (`220`), `ErrCandidateMismatch` (`221`) | `IIP-65` | Asset Shelter (`iotex-proto` `v0.6.14`); `218–220` shared with `IIP-66` |
| `ReceiptStatus` | `222–224` | `ErrCandidateGuarded` (`222`), `ErrCandidateNotGuarded` (`223`), `ErrDuplicateCandidatePQKey` (`224`) | `IIP-66` | Append-only integration allocation |
| `ReceiptStatus` | `225–240` | Reserved (`16` slots) | `IIP-65` | Reserved for future `IIP-65` Asset Shelter extensions |
| `ReceiptStatus` | `241` | `ErrElectionFrozen` (`241`) | `IIP-66` | Rejects `CHANGE_CANDIDATE` targeting `c_new ∉ C_S` (or `!projActive[c_new]`) during active `EmergencyElectionFreeze` (§6.2) |
| `ReceiptStatus` | `242–245` | Reserved expansion | Reserved | Unallocated |
| `StakingNamespace` | `0–8` | `_const` (`0`), `_bucket` (`1`), `_voterIndex` (`2`), `_candIndex` (`3`), `_endorsement` (`4`), `_candidateRewardSnapshot` (`5`), `LSDVoterIndexPrefix` (`6`), `eracow.ControlPrefix` (`7`), `eracow.EntryPrefix` (`8`) | Core / `IIP-59` / LSD / EraCoW | Deployed |
| `StakingNamespace` | `9` | `_bucketGuard` | `IIP-65` | Asset Shelter bucket guard; `key = 0x09 \|\| uint64_be(bucketIndex)` |
| `StakingNamespace` | `10–12` | Reserved (`3` slots) | `IIP-65` | Reserved for future `IIP-65` extensions |
| `StakingNamespace` | `13` | `_anchorRing` | `IIP-65` | Active from `QSBHeight`; in-state EIP-2935-style block-hash ring buffer |
| `StakingNamespace` | `14` | `_candGuard` | `IIP-66` | `candidateID(20)` -> `CandidateGuardRecord` |
| `StakingNamespace` | `15` | `_subtreeCert` | `IIP-66` | `candidateID(20) \|\| certID(32)` -> `StoredSubtreeCert` |
| `StakingNamespace` | `16` | `_consensusCursor` (Deprecated in consensus state) | `IIP-66` | **Retired from consensus state (`DeltaStateDigest`) per §5.2**; reserved tag never reused |
| `StakingNamespace` | `17` | `_epochCheckpoint` | `IIP-66` | `uint64(epochNum)` -> `StoredEpochCheckpoint` (via `SubmitEpochCheckpoint`) |
| `StakingNamespace` | `18` | `_epochCommittee` | `IIP-66` | `uint64(epochNum)` -> `EpochCommitteeRecord` (immutable epoch-start snapshot) |
| `StakingNamespace` | `19` | `_usedXMSSKey` | `IIP-66` | `candidateID(20) \|\| SHA256(xmssPubKey)` -> `UsedXMSSKeyRecord` |
| `StakingNamespace` | `20–21` | `_protectedBucket` (`20`), `_protectedBucketMeta` (`21`) | `IIP-66` | O(1) reverse index `bucketIndex -> candidateID` |
| `StakingNamespace` | `22` | `_electionFreeze` | `IIP-66` | `ElectionFreezeState` & projected election baseline written by `EmergencyElectionFreeze` / `LiftElectionFreeze` (§6.2) |
| `StakingNamespace` | `23` | `_endorserConsent` | `IIP-66` | `uint64(bucketIndex)` -> `EndorserConsentRecord` (gated on `QConEndorsedConsentHeight`, §3.2) |
| `StakingNamespace` | `24` | `_epochSMTRoot` | `IIP-66` | `uint64(epochNum)` -> `bytes32(epochStateCommitment)` persisted at `H_e` (§6) |
| `StakingNamespace` | `25` | Reserved | `IIP-66` | Reserved (unused under `ParamsV1`; never reused without a versioned fork) |
| Mainnet EVM precompile | `0x64000B` | `PQVerifier` precompile | `IIP-64` | Stateless precompile; zero Stage A/B runtime dependency from `IIP-66` |

Every active `StakingNamespace` record type (`14–15`, `17–24`) MUST receive its
own `RegisterObjectStorage` registration in `state/factory/erigonstore/registry.go`,
distinct storage-object registration, and reversible canonical logical-export
adapter for `SMT-256` (§6).

```protobuf
message CandidateGuardRecord {
  uint32 rootAlgID = 1;
  bytes rootPubKey = 2;
  uint32 subRootAlgID = 3;
  bytes consensusSubRootPK = 4;
  uint64 rootGeneration = 5;
  uint64 nonce = 6;
  uint64 minSubtreeSeqFloor = 7;
  bool rewardRoutingLocked = 8;
  uint64 boundHeight = 9;
  RewardRouting routing = 10; // present only for locked routing
  bytes protectedSelfStakeBuckets = 11; // sorted distinct uint64 indices (candidate-owned or PQ-consented)
  uint64 subRootGeneration = 12;
  uint64 firstBoundHeight = 13; // immutable initial bind height (never reset on rotation or transfer)
  uint32 backupRootAlgID = 14;
  bytes backupRootPK = 15;
  uint32 backupSubRootAlgID = 16;
  bytes backupSubRootPK = 17;
  uint64 highestSubtreeSeq = 18;        // highest registered subtreeSeq in _subtreeCert for current staged subRootGeneration; resets to 0 on subRootGeneration increment
  uint64 revokedSubRootEpoch = 19;      // epoch in which empty-key emergency revocation occurred (0 = none); prevents revoke-then-install from resurrecting revoked epoch-start sub-root (§4.1)
  uint64 prevSubRootGeneration = 20;    // prior non-revoked subRootGeneration carried across mid-epoch routine rotation so restart op = 7 certs stay publishable (§4.1)
  uint64 prevHighestSubtreeSeq = 21;    // highest registered subtreeSeq in _subtreeCert for prevSubRootGeneration (§4.1)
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
  bytes reasonHash = 6;              // 32 bytes
  uint64 freezeNonce = 7;            // monotonic across episodes; never reset
  uint64 cumulativeFrozenBlocks = 8; // cumulative frozen block count carried across episodes within FREEZE_COOLDOWN
  uint64 lastFreezeEndHeight = 9;    // end height of latest freeze episode (freezeUntilHeight on expiry, or lift height on LiftElectionFreeze)
}
message EndorserConsentRecord {
  bytes candidateID = 1;          // 20 bytes
  uint64 bucketGuardGeneration = 2;
  uint64 boundHeight = 3;
}
```

Note on local consensus cursors: `ConsensusCursor { uint64 highestSubtreeSeq = 1; bytes certID = 2; uint32 lastFinalizedLeafIndex = 3; bool hasFinalizedLeaf = 4; uint64 subRootGeneration = 5; }`
is maintained exclusively in **local node consensus storage** (`eManagerDB` /
`ConsensusCursorStore`, outside `DeltaStateDigest`, §5.2) as a local signer
anti-regression watermark. It MUST NOT be written into `state.StakingNamespace`
from unhashed `BlockFooter` inputs and MUST NOT participate in consensus block,
proposal, vote, or certificate validity (§4.1, §5.2).

An absent guard means `rootGeneration = 0`, `subRootGeneration = 0`, and
`nonce = 0`. `BIND` (and Stage C `CandidateRegister`) sets `rootGeneration = 1`,
`subRootGeneration = 1`, `nonce = 0`, `boundHeight = currentHeight`, and
immutable `firstBoundHeight = currentHeight`. Each successful root-authorized
guarded operation (`ops 1–6, 8–11`) increments `nonce` once, including rotation;
it never resets. **`PUBLISH_SUBTREE_CERT` (`op = 7`) is authorized by the
certificate's own issuer signature without a cold-root `CAND_CALL` and does NOT
consume or increment `nonce` (§3.3).** Root replacement (`ROTATE_ROOT`,
`TRANSFER_OWNERSHIP` with `newRootGuard`) increments `rootGeneration` once and
**never modifies `subRootGeneration`** unless replacement `subRoot*` fields are
explicitly supplied. Sub-root changes (`SET_CONSENSUS_SUBROOT`, or atomic
sub-root replacement in `op = 2` / `op = 8`) increment `subRootGeneration` once
and leave `rootGeneration` untouched (unless `newRootGuard` is simultaneously
applied). Guard `nonce`, `rootGeneration`, and `subRootGeneration` never
decrease; overflow fails with `ErrGuardMismatch`. This version has no clear-guard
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
Verify root acceptance (under an active core anchor `ANCHOR_ROLE_COLD_ROOT`
scheme (`0x04`), `0x0012` initially or fork-admitted `0x0022`) with `newRootGeneration = 1`,
`resultingOwner = Owner`, and `callHash = 0^64`. A non-empty sub-root requires an
active core anchor `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT` scheme (`0x02`, `0x0012`
initially or fork-admitted `0x0022`), a 48-byte key, and a 16,224-byte `SUBROOT_ACCEPT`
signature with `targetSubRootGeneration = 1` and `callHash = 0^64`. Otherwise all
three sub-root fields MUST be empty/zero. Record `rootGeneration = 1`,
`subRootGeneration = 1`, `boundHeight = currentHeight`, and immutable
`firstBoundHeight = currentHeight`.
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
2. **Third-party endorsed (`b.Owner != cand.Owner`) — standalone Stage A boundary and `IIP-65` endorsement API gate:**
   Candidate `BIND` or `ACTIVATE_SELF_STAKE` MUST NEVER unilaterally lock
   another party's principal.
   - *Endorsement-consent activation gate (`QConEndorsedConsentHeight`):*
     `IIP-65` Asset Shelter already defines guarded endorsement operations
     (`GuardedBucketOp` `ops 7–9`) gated on `max(QSBHeight, QConGuardHeight)`.
     Accordingly, **`QConEndorsedConsentHeight = max(QSBHeight, QConGuardHeight)`**
     (or a later explicitly configured fork height if governance chooses to
     defer endorsed-bucket consent activation). Strictly before
     `QConEndorsedConsentHeight` (for example, if `QConGuardHeight` activates
     independently before `QSBHeight`, keeping Stage A standalone on Mainnet),
     any `BIND` or `ACTIVATE_SELF_STAKE` carrying a non-empty
     `endorserConsentSig` MUST fail with `ErrGuardScope`; `b.Index` MUST NOT be
     added to `protectedSelfStakeBuckets`; no `_endorserConsent` record is
     created; and the third-party endorser retains its normal unconsented
     `CandidateEndorsement` (`IntentToRevoke` / `Revoke`) lifecycle (including
     `EndorsementWithdrawWaitingBlocks` and `IIP-61` exit triggers).
   - *PQ-consented third-party endorsement locking (`height >= QConEndorsedConsentHeight`):*
     - Without `endorserConsentSig`, `b.Index` remains outside
       `protectedSelfStakeBuckets` and no `_endorserConsent` record is written
       (binding succeeds with `protectedSelfStakeBuckets` empty if no
       candidate-owned self-stake is present). An **unguarded** third-party
       bucket retains ordinary ECDSA `IntentToRevoke`/`Revoke`, whereas a bucket
       carrying an active `IIP-65` `_bucketGuard` exits via `IIP-65`
       `GuardedBucketOp` `ops 7–8` (never ECDSA, §3.4).
     - With explicit endorser PQ consent (`endorserConsentSig` non-empty): the
       endorser MUST first bind an active `IIP-65` `_bucketGuard` on `b.Index`
       under the endorser's own SLH-DSA key (`len(bucketGuard.publicKey) > 0`),
       **the target `BucketGuard` MUST NOT have an active co-signer**
       (reject with `ErrGuardScope` whenever
       `len(bucketGuard.coSignerPubKey) > 0 && blockHeight < bucketGuard.coSignerExpiryHeight`,
       so a single primary-key consent signature can never bypass an active
       dual-key custodian co-signer), and the caller MUST provide an
       `ENDORSER_CONSENT` signature (`IoTeX-PQ-Endorser-Consent-v1`, §7,
       binding `qconDomain || candidateID || b.Index || bucketGuard.Generation || consentNonce`,
       with `consentNonce = 0` at `BIND` and `GuardedCandidateOp.nonce` at
       `ACTIVATE_SELF_STAKE`). Upon verifying the endorser's active guard
       signature, record `_endorserConsent` for `(b.Index -> candidateID)` and
       add `b.Index` to `protectedSelfStakeBuckets` (strictly tagged as
       third-party consented). Classical ECDSA `IntentToRevoke` and `Revoke` on
       `b.Index` then fail with `ErrBucketGuarded` / `ErrCandidateGuarded`.
       **The consenting endorser exits exclusively using its own `IIP-65` PQ
       guard key** (via `IIP-65` `GuardedBucketOp` `ops 7–8` endorsement revoke
       and guarded unstake/withdraw after `EndorsementWithdrawWaitingBlocks` and
       any `IIP-61` exit confirmation); upon completed endorsement revocation or
       withdrawal, `_endorserConsent`, `protectedSelfStakeBuckets`, and
       `_protectedBucket` entries for `b.Index` are cleaned up atomically in
       the same snapshot. The candidate's cold root NEVER acquires authority
       over third-party principal (`OpReleaseSelfStake` MUST reject
       `b.Owner != cand.Owner` with `ErrGuardScope`).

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
active core anchor `rootAlgID` (`0x0012`, or fork-admitted `0x0022`), 48-byte `rootPubKey`,
and 16,224-byte `acceptSig` (and optional all-or-nothing
`subRootAlgID`/`consensusSubRootPK`/`subRootAcceptSig` plus `rewardRoutingLocked`).
After computing the new candidate's immutable `candidateID(20)` and resolving
`resultingOwner` (`ownerAddress` if set, else `Caller`), `handleCandidateRegister`
executes the exact `BIND` verification and state writes (`CAND_ACCEPT` with
`newRootGeneration = 1`, `callHash = 0^64`, optional `SUBROOT_ACCEPT` with
`targetSubRootGeneration = 1`, `uniqueCandidateKeys`, `protectedSelfStakeBuckets`
for the newly created candidate-owned self-stake bucket, and `CandidateGuardRecord`
with `rootGeneration = 1`, `subRootGeneration = 1`, and immutable
`firstBoundHeight = currentHeight`) atomically within the same `StateManager`
snapshot.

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
  uint64 rootGeneration = 2;     // required for ops 1–6, 8–11; MUST be 0 for op 7
  uint64 nonce = 3;              // required for ops 1–6, 8–11; MUST be 0 for op 7
  uint64 deadline = 4;           // required for ops 1–6, 8–11; MUST be 0 for op 7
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
  bytes sig = 20;                // current effectiveRoot over CAND_CALL (ops 1–6, 8–11; empty on op 7)
  bytes sponsor = 21;            // empty or exact nonzero 20-byte sender
  uint64 anchorHeight = 22;      // required for ops 1–6, 8–11; MUST be 0 for op 7
  bytes anchorHash = 23;         // 32 bytes for ops 1–6, 8–11; empty for op 7
  bytes blsPop = 24;             // existing BLS PoP, UPDATE_PROFILE only
  bytes endorserConsentSig = 25; // optional ENDORSER_CONSENT on op 3 for third-party endorsed bucket
  uint32 backupRootAlgID = 26;
  bytes backupRootPK = 27;
  bytes backupRootAcceptSig = 28;    // CAND_ACCEPT by backupRootPK on op 11 when non-empty
  uint32 backupSubRootAlgID = 29;
  bytes backupSubRootPK = 30;
  bytes backupSubRootAcceptSig = 31; // SUBROOT_ACCEPT by backupSubRootPK on op 11 when non-empty
  bool migrateSelfStakeOnTransfer = 32; // op 2 only: atomically migrate departing owner's protected self-stake to independent IIP-65 BucketGuard(s)
}
```

Unknown ops and unused non-default fields are invalid actions. Root-authorized
operations (`ops 1–6` and `ops 8–11`) carry exactly one current `effectiveRoot`
signature (`sig`) over `CAND_CALL`, verify `rootGeneration`, `nonce`, `anchorHeight`,
`anchorHash`, and `deadline`, and increment `guard.nonce` once. **Operation `7`
(`PUBLISH_SUBTREE_CERT`) is authorized solely by the `SubtreeCert`'s own issuer
signature (`k = 1`, `signerRole = 0x02` under `effectiveSubRoot` or non-empty
`backupSubRoot`, or `0x01` under `effectiveRoot` or non-empty `backupRoot`),
constructs no `CAND_CALL`, carries empty/zero `rootGeneration`,
`nonce`, `deadline`, `anchorHeight`, `anchorHash`, and `sig` (with optional
`sponsor`), and does NOT consume or increment `guard.nonce`** — replay is
prevented deterministically by `(subRootGeneration, subtreeSeq)` monotonicity
(advancing `guard.highestSubtreeSeq`) and
`certID` idempotence in `_subtreeCert`, keeping cold roots offline across routine
tree rotations, standby backup pre-publications, and mandatory inline-cert
registrations (§4.1). `newRootGuard`
contains an active core anchor `ANCHOR_ROLE_COLD_ROOT` algorithm (`0x04`,
`0x0012` or fork-admitted `0x0022`), a nonzero 48-byte key, and one acceptance signature. A
profile's omitted field means unchanged; supplying its current value is
permitted. Every SLH signature field has exactly 16,224 bytes when required and
is empty otherwise.
If `UPDATE_PROFILE` changes `rewardAddress` while routing is locked, its scoped
grant also changes `routing.rewardAddress` to the signed value, preserving the
commission and compounding fields; it cannot silently unlock routing.

| Op | Name | Allowed payload fields and effect |
|---|---|---|
| 1 | `UPDATE_PROFILE` | `name`, `operatorAddress`, `rewardAddress`, optional `blsPubKey` with `blsPop`; at least one profile field present. Apply current name/address uniqueness and profile validation. BLS bytes are allowed only before `QConPureHeight`, with the existing BLS key/PoP validation (`VerifyBLSPop` bound to `candidateID`); PoP without a key is invalid. Both BLS fields MUST be empty in Stage C. |
| 2 | `TRANSFER_OWNERSHIP` | Required `newOwner`, optional `newRootGuard`, optional `subRootAlgID`/`consensusSubRootPK`/`subRootAcceptSig` (when replacing `newRootGuard`), and optional `migrateSelfStakeOnTransfer` (`bool`, field `32`). Preserve `candidateID` and `firstBoundHeight`; apply existing owner uniqueness and self-stake-clear/vote-weight semantics. **Protected self-stake non-stranding rule (mandatory):** Let `D` be the set of all buckets `b` currently in `protectedSelfStakeBuckets` with `b.Owner == oldOwner` (candidate-owned protected self-stake, whether active or previously retired). Transferring a guarded candidate while `D` is non-empty is **FORBIDDEN** (`ErrGuardScope`) **UNLESS** `migrateSelfStakeOnTransfer == true` (otherwise the departing owner MUST first retire/release every bucket in `D` via `RELEASE_SELF_STAKE` `op = 10` before calling `TRANSFER_OWNERSHIP`). When `D` is non-empty and `migrateSelfStakeOnTransfer == true`, `TRANSFER_OWNERSHIP` MUST atomically migrate every bucket `b ∈ D` out of `candGuard.protectedSelfStakeBuckets` (and `_protectedBucket`) into an independent `IIP-65` Asset Shelter `BucketGuard` (`_bucketGuard = 9`) controlled by the **departing owner's** current `effectiveRoot` (preserving `firstBoundHeight = candGuard.firstBoundHeight` for freeze eligibility), **explicitly requiring** `EnableBucketGuard` active, `!bg.IsGuarded()` for each `b ∈ D`, **AND that the departing `effectiveRoot.algID` is an algorithm currently admitted by `IIP-65`** (rejecting the transfer cleanly with `ErrGuardScope` if `IIP-65` has not activated `effectiveRoot.algID`, e.g., `0x0022`, rather than stranding protection). Third-party consented buckets (`_endorserConsent`, `b.Owner != oldOwner`) remain controlled by their endorsers and are unaffected by `D`. Without `newRootGuard`, retain the current root, sub-root, `rootGeneration`, and `subRootGeneration` (`subRoot*` fields MUST be empty). With `newRootGuard`, require `CAND_ACCEPT` (`newRootGeneration = rootGeneration + 1`), advance `rootGeneration` by 1, and **preserve `consensusSubRootPK` and `subRootGeneration` unchanged** when `subRoot*` fields are omitted (zero consensus downtime), or atomically replace `consensusSubRootPK` and advance `subRootGeneration` to `subRootGeneration + 1` (taking effect for consensus at the **next epoch boundary**, §4.1/§6.1) when `subRoot*` + `SUBROOT_ACCEPT` are supplied. If `newRootGuard` promotes the candidate's own surviving post-retirement-fork `(backupRootAlgID, backupRootPK)` into `(rootAlgID, rootPubKey)`, atomically clear `backupRootAlgID = 0, backupRootPK = empty` (and likewise clear `backupSubRoot*` if an atomic sub-root replacement promotes the candidate's own surviving `backupSubRootPK`) so pairwise key distinctness holds without self-collision (§3.1). |
| 3 | `ACTIVATE_SELF_STAKE` | `selfStakeBucketIndex` (zero is valid) and optional `endorserConsentSig` (valid ONLY at `height >= QConEndorsedConsentHeight`, §3.2; rejected with `ErrGuardScope` earlier). Reuse `CandidateActivate` checks, including bucket ownership/endorsement, maturity, and self-stake eligibility. If `bucket.Owner == cand.Owner`, add `selfStakeBucketIndex` to `protectedSelfStakeBuckets`. If `bucket.Owner != cand.Owner`, add to `protectedSelfStakeBuckets` + `_endorserConsent` **only** when `height >= QConEndorsedConsentHeight`, the bucket has an active `IIP-65` `_bucketGuard` (`len(publicKey) > 0`) **with no active co-signer** (`!(len(coSignerPubKey) > 0 && blockHeight < coSignerExpiryHeight)`, rejecting with `ErrGuardScope` otherwise), and `endorserConsentSig` verifies under that guard key; otherwise keep the bucket outside `protectedSelfStakeBuckets` (unguarded third-party buckets retain ECDSA `IntentToRevoke`/`Revoke`; guarded buckets use `IIP-65` `GuardedBucketOp` `ops 7–8`). |
| 4 | `DEACTIVATE` | `deactivateOp` only: `0 = REQUEST`, `1 = CONFIRM`. Reuse `IIP-61` request/confirm timing, state and vote-weight transitions; no shortcut of the exit delay. |
| 5 | `SET_VOTER_REWARD_OPT_IN` | No payload fields. Reuse the one-way `IIP-59` opt-in, including its already-opted-in failure. |
| 6 | `SET_CONSENSUS_SUBROOT` | `subRootAlgID`, `consensusSubRootPK`, `subRootAcceptSig`, `minSubtreeSeqFloor`. Non-empty key requires an active Mainnet core anchor (`ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT = 0x02`) `subRootAlgID` and `SUBROOT_ACCEPT` for `targetSubRootGeneration = subRootGeneration + 1` (if promoting the candidate's own surviving post-retirement-fork `backupSubRootPK` into `consensusSubRootPK`, atomically clear `backupSubRootAlgID = 0, backupSubRootPK = empty` to preserve pairwise distinctness); empty key requires zero algorithm and empty signature and performs **immediate emergency revocation** at `H + 1` (sets `guard.revokedSubRootEpoch = currentEpoch`, clearing the active seat for the rest of the epoch, tolerated down to 17 active seats, and is never an implicit side effect of op 2/8). Advances `subRootGeneration` to `subRootGeneration + 1` (**leaving `rootGeneration` unchanged**): on a **non-empty** routine rotation where `guard.revokedSubRootEpoch != currentEpoch` and `guard.consensusSubRootPK != empty`, if `candidateID` is active in `EpochCommitteeRecord(currentEpoch)` and `oldSubRootGeneration == frozenMemberGuard.subRootGeneration`, snapshot `(prevSubRootGeneration, prevHighestSubtreeSeq) = (oldSubRootGeneration, oldHighestSubtreeSeq)` before resetting `highestSubtreeSeq = 0` — whereas on any **second or subsequent** mid-epoch rotation within `currentEpoch` (`oldSubRootGeneration != frozenMemberGuard.subRootGeneration`), **leave the existing `(prevSubRootGeneration, prevHighestSubtreeSeq)` untouched** so the epoch's actual frozen-active generation and sequence watermark remain preserved for restart `op = 7` certificates (§4.1); on an **empty-key** revocation, record `guard.revokedSubRootEpoch = currentEpoch` (which MUST NOT be cleared by any subsequent `op = 6` during `currentEpoch`) and clear `prevSubRootGeneration = 0, prevHighestSubtreeSeq = 0`. Resets `highestSubtreeSeq = 0` and `minSubtreeSeqFloor` for the new `subRootGeneration` (retaining `UsedXMSSKey` key-reuse tombstones). **Snapshot immutability rule (§4.1, §6.1):** a non-empty replacement `consensusSubRootPK` immediately allows `op = 7` certificate pre-publication for `currentEpoch + 1` and **takes effect for consensus signing, epoch checkpoints, and `validatorSetHash` cleanly at the next epoch boundary (`EpochStartHeight(e + 1)`)**; the current epoch's `EpochCommitteeRecord(e)` stays immutable until then, and a subsequent non-empty `op = 6` in `currentEpoch` after an empty-key revocation **NEVER resurrects** the revoked epoch-start sub-root key because `guard.revokedSubRootEpoch == currentEpoch` remains set. |
| 7 | `PUBLISH_SUBTREE_CERT` | `subtreeCert` and optional `sponsor` ONLY (`rootGeneration`, `nonce`, `deadline`, `anchorHeight`, `anchorHash`, `sig` MUST be zero/empty; **no cold-root `CAND_CALL` and no `guard.nonce` increment**, `k = 1`). Verify the fixed `SubtreeCert`'s active core vote anchor `subtreeAlgID` (`ANCHOR_ROLE_CONSENSUS_VOTE = 0x01`) and accept certificates signed under **either**: **(a) the live staged `CandidateGuardRecord` authority** (`cert.subRootGeneration == guard.subRootGeneration`, `startEpoch ∈ {currentEpoch, currentEpoch + 1}`, advancing `guard.highestSubtreeSeq`, signed by live `effectiveSubRoot` / active `backupSubRoot` for `0x02` or `effectiveRoot` / active `backupRoot` for `0x01`), **OR (b) the current epoch's frozen non-revoked active committee authority** (`cert.subRootGeneration == frozenMemberGuard.subRootGeneration` when `candidateID` is active in `EpochCommitteeRecord(currentEpoch)`, `guard.revokedSubRootEpoch != currentEpoch`, `guard.consensusSubRootPK != empty`, and `cert.subRootGeneration == guard.prevSubRootGeneration`, `startEpoch == currentEpoch`, advancing `guard.prevHighestSubtreeSeq`, signed by `frozenMemberGuard`'s `effectiveSubRoot` / `effectiveRoot` — enabling a validator that staged a routine mid-epoch sub-root rotation and then restarted to publish a fresh active-generation XMSS cert without conflict, §4.1). Verify `certID`, sequential intra-block `subtreeSeq` ordering and step bound (`<= currentHighestSeq + 65,536` for the matched generation, §4.1), and `UsedXMSSKey` non-reuse. Deterministically writes `_subtreeCert` (explicitly carrying `cert.subRootGeneration`) and `_usedXMSSKey` and advances the matched generation's `highestSubtreeSeq` in consensus state. Standby certificates signed by `backupSubRoot` or `backupRoot` while the primary anchor is still active remain unusable for consensus until a Mainnet hard fork retires the primary anchor and installs the backup key at the fork/epoch boundary (§2, §4.1, §6.1). Cannot reserve arbitrary keys or grant candidate authority to a sub-root. |
| 8 | `ROTATE_ROOT` | Required `newRootGuard`, optional `subRootAlgID`/`consensusSubRootPK`/`subRootAcceptSig`; `CAND_ACCEPT` binds `newRootGeneration = rootGeneration + 1` and `SHA-512(CAND_CALL)`, advances `rootGeneration` once, and **preserves existing `consensusSubRootPK` and `subRootGeneration` unchanged** when `subRoot*` fields are omitted (active XMSS trees continue across epoch boundaries with zero downtime, §4.1), or atomically replaces `consensusSubRootPK` and advances `subRootGeneration` to `subRootGeneration + 1` (taking effect for consensus at the **next epoch boundary**, §4.1/§6.1) with `SUBROOT_ACCEPT` when supplied. Same-key rotation is permitted and invalidates outstanding root `CAND_CALL` authorizations while retaining immutable `firstBoundHeight`. When `effectiveRoot` has cut over to `(backupRootAlgID, backupRootPK)` after a hard fork retiring `rootAlgID`, supplying `newRootGuard == (backupRootAlgID, backupRootPK)` atomically promotes the backup root into `(rootAlgID, rootPubKey)` and clears `backupRootAlgID = 0, backupRootPK = empty` (and likewise clears `backupSubRoot*` if an atomic sub-root replacement promotes the candidate's own surviving `backupSubRootPK`), preserving pairwise key distinctness without triggering `ErrDuplicateCandidatePQKey` (§3.1). |
| 9 | `SET_REWARD_ROUTING` | Required `rewardRouting` only. Atomically replace the candidate's complete `IIP-59` routing, set `rewardRoutingLocked = true` permanently, and apply existing commission/compounding eligibility and snapshot timing. |
| 10 | `RELEASE_SELF_STAKE` (`OpReleaseSelfStake`) | `selfStakeBucketIndex` and `deactivateOp ∈ {0, 1, 2, 3}` only. Permitted ONLY when `selfStakeBucketIndex` is in `protectedSelfStakeBuckets`, is **no longer** `cand.SelfStakeBucketIdx` (retired via self-stake replacement or completed `IIP-61` `DEACTIVATE CONFIRM` exit), AND `bucket.Owner == cand.Owner` (`ErrGuardScope` on third-party buckets). `0 = MIGRATE_TO_BUCKET_GUARD` (moves the retired bucket out of `protectedSelfStakeBuckets` into an `IIP-65` Asset Shelter `BucketGuard` under `effectiveRoot`, preserving `firstBoundHeight = candGuard.firstBoundHeight`; MUST require `EnableBucketGuard` active, `!bg.IsGuarded()`, **AND that `effectiveRoot.algID` is an algorithm currently admitted by `IIP-65`** — rejecting cleanly with `ErrGuardScope` if `IIP-65` has not yet activated `effectiveRoot.algID`, e.g., `0x0022`, so protection is never stranded; sub-ops `1–3` remain available under `effectiveRoot`), `1 = DISABLE_AUTO_STAKE` (sets `autoStake = false` while keeping duration), `2 = UNSTAKE` (unstakes the retired bucket), `3 = WITHDRAW` (withdraws matured unstaked principal to `bucket.Owner`, emits `WITHDRAW_BUCKET`, and removes `selfStakeBucketIndex` from `protectedSelfStakeBuckets`). |
| 11 | `SET_BACKUP_KEYS` | `backupRootAlgID`, `backupRootPK`, `backupRootAcceptSig`, `backupSubRootAlgID`, `backupSubRootPK`, `backupSubRootAcceptSig` only. Configures or clears pre-authorized backup anchors for deterministic epoch/fork-boundary anchor cutover (§2). An empty `backupRootPK` requires `backupRootAlgID = 0` and empty `backupRootAcceptSig` (clearing the backup root); a non-empty 48-byte `backupRootPK` requires a Mainnet-active `ANCHOR_ROLE_COLD_ROOT` (`0x04`) scheme **distinct from `effectiveRoot.algID`** (e.g., `0x0022` backing up `0x0012` once fork-admitted), global key uniqueness (`ErrDuplicateCandidatePQKey`), and a valid 16,224-byte `CAND_ACCEPT` (`backupRootAcceptSig`) with `newRootGeneration = guard.rootGeneration`, `resultingOwner = cand.Owner`, and `callHash = SHA-512(CAND_CALL)`. Likewise, an empty `backupSubRootPK` requires `backupSubRootAlgID = 0` and empty `backupSubRootAcceptSig`; a non-empty 48-byte `backupSubRootPK` requires a Mainnet-active `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT` (`0x02`) scheme **distinct from `effectiveSubRoot.algID`**, global key uniqueness, and a valid 16,224-byte `SUBROOT_ACCEPT` (`backupSubRootAcceptSig`) with `targetSubRootGeneration = guard.subRootGeneration` and `callHash = SHA-512(CAND_CALL)`. Increments `guard.nonce` once and leaves `rootGeneration` and `subRootGeneration` unchanged. |

At `BIND` and `ACTIVATE_SELF_STAKE`, candidate-owned (or, at
`height >= QConEndorsedConsentHeight`, explicitly PQ-consented) self-stake
indices enter `protectedSelfStakeBuckets`, encoded as concatenated sorted
distinct big-endian `uint64` values (empty omitted). Retired candidate-owned
indices remain protected in `protectedSelfStakeBuckets` after
`ACTIVATE_SELF_STAKE` replacement or `DEACTIVATE CONFIRM` clears
`cand.SelfStakeBucketIdx` until explicitly released via `OpReleaseSelfStake`
(`op = 10`, sub-ops `0` or `3`); third-party consented buckets exit via the
consenting endorser's own `IIP-65` PQ guard. All bucket paths MUST resolve
these persistent links via `_protectedBucket` (`O(1)` reverse index); an absent
reverse index cannot bypass checks. A candidate cannot claim a bucket already
protected by another candidate.

The guard never authorizes taking a third-party endorser's principal. Additive
deposits (`DepositToStake`), deterministic `IIP-59` compounding, and deterministic
protocol accounting remain permitted under explicit field-scoped grants.

A transfer (`op = 2`) cannot clear the candidate guard. Zero and same-owner
destinations are rejected. Legacy unguarded transfers also reject contract and
native protocol destinations; the protocol-address set is exactly `IIP-65 §6`.
For this version guarded transfers retain that restriction too, avoiding changes
to the existing candidate-owner account model. **Preventing self-stake stranding
on ownership transfer:** because `OpReleaseSelfStake` (`op = 10`) requires
`bucket.Owner == cand.Owner`, leaving a departing owner's bucket inside
`protectedSelfStakeBuckets` after `cand.Owner` changes to `newOwner` would trap
that bucket permanently. Accordingly, `TRANSFER_OWNERSHIP` (`op = 2`) MUST
reject any transfer while any bucket `b` in `protectedSelfStakeBuckets` has
`b.Owner == oldOwner` unless `migrateSelfStakeOnTransfer == true` atomically
moves every such bucket into an independent `IIP-65` Asset Shelter `BucketGuard`
controlled by the departing owner's `effectiveRoot` (with explicit `IIP-65`
algorithm admission check), or the departing owner first retires and releases
those buckets via `op = 10` before transferring.

**Zero-Downtime Root Rotation SOP (`ROTATE_ROOT` / `TRANSFER_OWNERSHIP`):**
1. Submit `ROTATE_ROOT` (`op = 8`) or `TRANSFER_OWNERSHIP` (`op = 2`) with
   `newRootGuard` and **omitted `subRoot*` fields** (and, on transfer with
   attached candidate-owned self-stake, `migrateSelfStakeOnTransfer = true` or
   prior `op = 10` release). Only `rootGeneration` increments;
   `consensusSubRootPK` and `subRootGeneration` remain completely unchanged, so
   active and standby XMSS trees certified under
   `(subRootGeneration, consensusSubRootPK)` continue validating across the
   current and subsequent epochs with zero missed votes or blocks.
2. Routine 8-epoch or restart XMSS tree publications invoke `PUBLISH_SUBTREE_CERT`
   (`op = 7`) using the certificate's own `consensusSubRootPK` signature alone
   (`k = 1`, no cold-root `CAND_CALL` and no `guard.nonce` consumption).
3. When rotating a **non-compromised** `consensusSubRootPK` cleanly, invoke
   `SET_CONSENSUS_SUBROOT` (`op = 6`) with the replacement key and immediately
   pre-publish a `SubtreeCert` (`op = 7`) for `currentEpoch + 1`; the current
   epoch finishes under the immutable epoch-start snapshot, and the new sub-root
   takes effect cleanly at `EpochStartHeight(e + 1)` with zero missed slots.
4. When revoking a **compromised** `consensusSubRootPK` immediately mid-epoch,
   invoke `SET_CONSENSUS_SUBROOT` (`op = 6`) with an **empty** key (recording
   `revokedSubRootEpoch = currentEpoch` and halting that seat immediately at
   `H + 1` for the entire remainder of the current epoch, tolerated down to 17
   active seats), then install a replacement sub-root via a subsequent `op = 6`
   to take effect at `EpochStartHeight(e + 1)` — `revokedSubRootEpoch == currentEpoch`
   stays set so staging the replacement key NEVER resurrects the revoked
   epoch-start sub-root key during `currentEpoch`.

**Sponsor.** The authenticated outer transaction sender advances only its own
account nonce (for `EIP-8141` `Type 0x06` frame transactions where sender and
gas payer may differ, `sponsor` binds strictly to `tx.sender`, while gas fees
are settled by the frame `payer`).
If `sponsor` is non-empty it MUST equal that sender (`ErrUnauthorizedOperator`).
Empty means bearer authorization. A relayer cannot change the effect, but can
execute a copied bearer operation first and cause another sponsor to pay for a
stale failed action. Wallets SHOULD bind a known sponsor. For `ops 1–6, 8–11`,
the current `effectiveRoot` (not the sponsor's owner status) authorizes the
operation; for `op = 7`, the certificate's own `SubtreeCert` issuer signature
authorizes registration.

**Anchor (`ops 1–6, 8–11`).** Require `0 < anchorHeight <= executionHeight <= deadline`, and
`deadline - anchorHeight <= QCON_MAX_DEADLINE_WINDOW = 100,800` blocks (named
distinctly from `IIP-65`'s `MAX_DEADLINE_WINDOW = 241,920`), using checked
arithmetic. The canonical ancestor at `anchorHeight` MUST hash to `anchorHash`.
At 2.5 seconds per block this is 70 hours, about 2.92 days, not 3.5 days.
An ancestor lookup backend error is fatal; an existing non-matching hash is
`ErrGuardMismatch`. The execution-time owner is signed as well as candidate ID.
(`op = 7` omits `anchorHeight`, `anchorHash`, and `deadline`, binding its
registration window via `SubtreeCert.startEpoch ∈ {currentEpoch, currentEpoch + 1}`.)

#### 3.4 Shared enforcement and execution order

Guard enforcement MUST be in the shared `CandidateStateManager` and bucket /
endorsement mutation layer, including `Upsert`, direct `PutState`/`DelState`
paths, and self-stake reference changes. Handler checks alone are insufficient.
The layer compares old and proposed values and requires a verified grant scoped
to `(candidateID, rootGeneration, subRootGeneration, nonce, op, permitted field changes, bucket IDs)`.
Only successful `effectiveRoot` verification (`ops 1–6, 8–11`) or `SubtreeCert`
issuer verification (`op = 7`, scoped strictly to `_subtreeCert`,
`_usedXMSSKey`, and `CandidateGuardRecord.highestSubtreeSeq`) issues that grant;
a general bypass flag or caller substitution is forbidden.

Once guarded, ECDSA-only `CandidateUpdate`, `CandidateTransferOwnership`,
`CandidateActivate`, `CandidateDeactivate` (`Request` and `Confirm`),
`SetVoterRewardOptIn`, and unguarded candidate-owned self-stake mutations MUST
fail with `ErrCandidateGuarded`. For third-party endorsed buckets (aligned with
`IIP-65`):
- **Unguarded third-party buckets** (no active `IIP-65` `_bucketGuard` and no
  `_endorserConsent`) retain ordinary classical ECDSA `CandidateEndorsement`
  (`IntentToRevoke` / `Revoke`).
- **Guarded third-party buckets** (carrying an active `IIP-65` `_bucketGuard`,
  with or without `_endorserConsent`) MUST reject classical ECDSA
  `CandidateEndorsement` (`IntentToRevoke` / `Revoke`) with `ErrBucketGuarded`
  (or `ErrCandidateGuarded` when `_endorserConsent` is present); their endorser
  MUST revoke exclusively via `IIP-65` `GuardedBucketOp` `op = 7`
  (`INTENT_TO_REVOKE`) and `op = 8` (`REVOKE_ENDORSEMENT`), never via ECDSA.
Coverage for protected buckets includes unstake, withdrawal,
transfer/consignment, restake, migration, changing candidate, deleting or
revoking endorsements, and clearing a self-stake reference (except via
authorized `OpReleaseSelfStake` for candidate-owned retired buckets, or
endorser `IIP-65` `GuardedBucketOp` `ops 7–8` / guarded exit after delay). Check
the candidate guard after resolving the candidate/bucket and caller
authorization, before later business preconditions. Unrelated voter bucket
operations keep `IIP-65` behavior.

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
2. Check guard presence; for `ops 1–6, 8–11`, check exact `rootGeneration`/`nonce`,
   counter overflow, sponsor, anchor and deadline, in that order (`ErrGuardMismatch`
   except sponsor); for `op = 7`, require zero/empty `rootGeneration`/`nonce`/anchor/deadline/`sig`
   and check sponsor.
3. Check operation scope and existing business preconditions without writes:
   profile validity; transfer destination, departing-owner self-stake
   non-stranding / `IIP-65` algorithm admission check; activation bucket (+
   `QConEndorsedConsentHeight` endorser consent gate); deactivation phase;
   opt-in state; sub-root floor; sequential certificate window &
   `(subRootGeneration, subtreeSeq)` step/collision; new-root uniqueness;
   routing eligibility; retired self-stake owner, non-active, and `IIP-65`
   algorithm admission check (`sub-op = 0`); backup-anchor distinct-scheme &
   key uniqueness, respectively for ops 1–11.
4. For `op = 7`, verify the `SubtreeCert`'s own issuer signature (`k = 1`,
   `ErrGuardSignature`); for `ops 1–6, 8–11`, reconstruct `CAND_CALL` with the
   execution-time owner and verify the current `effectiveRoot` signature, then
   incoming-root / backup-root acceptance, then sub-root / backup-sub-root
   acceptance, then endorser consent signature, whichever the op requires
   (`ErrGuardSignature`).
5. Issue the scoped grant, apply existing handler effects, update the guard (and
   increment `guard.nonce` for `ops 1–6, 8–11`; leave `guard.nonce` unchanged for
   `op = 7`), emit success logs, and settle the sponsor exactly once.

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
`candidateID, rootGeneration, nonce, deadline, anchorHeight, anchorHash`; the last
two are `sponsor, sig` (for `guardedCandidatePublish`, `rootGeneration`, `nonce`,
`deadline`, `anchorHeight`, `anchorHash`, and `sig` MUST be zero/empty, decoding
to absent protobuf fields per `op = 7`). Intervening arguments follow the protobuf
field order in the operation table, with `blsPop` immediately after `blsPubKey`
for `UPDATE_PROFILE`, a new root flattened as `rootAlgID, rootPubKey, acceptSig`,
and `SET_BACKUP_KEYS` flattened as `backupRootAlgID, backupRootPK, backupRootAcceptSig, backupSubRootAlgID, backupSubRootPK, backupSubRootAcceptSig`.
`BIND` arguments follow fields `1..8` of `BindCandidateGuard` (`endorserConsentSig`,
`migrateSelfStakeOnTransfer`, and atomic sub-root replacement on
`TRANSFER`/`ROTATE` use the native protobuf envelope or dedicated companion ABI
overloads if added in `ParamsV2`).
The routing `bytes` argument is canonical `RewardRouting` protobuf; the publish
`bytes` argument is the fixed certificate. Profile empty addresses and sponsor
zero address decode to absent fields; required candidate/destination addresses
cannot be zero. An absent new root or cleared backup key role is all three
flattened fields empty/zero. Reject other non-canonical ABI forms by exact
decode/re-encode comparison. The envelope decodes to the same action, transcripts
and gas as the native form.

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
| `guardedCandidateSetBackupKeys(address,uint64,uint64,uint64,uint64,bytes32,uint32,bytes,bytes,uint32,bytes,bytes,address,bytes)` | `0x471f6d03` |

### 4. Subtree certificates and signer lifecycle

#### 4.1 Fixed certificate and authority

```
SubtreeCert = uint8(version = 1) || uint8(signerRole)
            || uint32(subtreeAlgID) || candidateID(20)
            || uint64(subRootGeneration) || uint64(subtreeSeq)
            || uint64(startEpoch) || uint64(endEpoch)
            || xmssPubKey(52) || slhSignature(16224)
certID      = SHA-256(SubtreeCert)
```

The fixed size is 16,334 bytes. For consensus verification (`HEADER_MINT`,
`ROUND_PROPOSAL`, votes, and inline certificates), `signerRole = 0x01` selects
`effectiveRoot` (cold root or post-retirement-fork `backupRoot`); `0x02` selects
the non-empty `effectiveSubRoot` (consensus sub-root or post-retirement-fork
`backupSubRoot`); and `0x03` is reserved for future optional P2P transport
profiles (§8) and MUST be rejected in all consensus contexts. For
`PUBLISH_SUBTREE_CERT` (`op = 7`, §3.3), `0x02` additionally accepts a non-empty
active `backupSubRoot` and `0x01` additionally accepts a non-empty active
`backupRoot`, storing the certificate in `_subtreeCert` as a **standby**
certificate that remains unusable for consensus headers, proposals, or votes
until a Mainnet hard fork retires the primary anchor and activates the backup
key at the epoch/fork boundary (§2, §6.1). `subtreeAlgID` MUST be a
Mainnet-active core vote anchor authorized for `ANCHOR_ROLE_CONSENSUS_VOTE`
(`0x01`) (`0x0030` `XMSS-SHA2_16_192` with OID `0x0000000E`, or `0x0032`
`XMSS-SHAKE256_16_192` with OID `0x00000014` if later fork-activated; reject
inactive/retired `subtreeAlgID` or mismatched `xmssPubKey` OID). The signature
covers `SUBTREE_CERT` (§7), excluding itself. Root-signed certificates remain an
emergency fallback, but do not waive the committee sub-root PoP requirement.

**Consensus-state `(subRootGeneration, subtreeSeq)` ordering, bounded step, and intra-block conflict rules.**
Certificate validity in both state transitions (`PUBLISH_SUBTREE_CERT`) and block /
proposal / vote validation MUST depend **exclusively on deterministic consensus
state** (`StateManager` / `DeltaStateDigest`), never on node-local
`ConsensusCursor` state or gossip arrival history:
- Certificates and sequence reservations are ordered lexicographically by
  `(subRootGeneration, subtreeSeq)`: `(g', s') > (g, s)` iff
  `g' > g || (g' == g && s' > s)`.
- Require `subtreeSeq > 0`, `subtreeSeq >= minSubtreeSeqFloor`, and
  `startEpoch <= endEpoch`, with `endEpoch - startEpoch + 1 <= MAX_SUBTREE_EPOCHS` (`8`).
- Within a given `subRootGeneration`, define `highestSeq(g)` strictly from
  consensus state:
  - for the current staged `g = guard.subRootGeneration`:
    `highestSeq(g) = max(guard.highestSubtreeSeq, guard.minSubtreeSeqFloor)`;
  - for the prior non-revoked active epoch generation `g = guard.prevSubRootGeneration`
    (when a routine mid-epoch `SET_CONSENSUS_SUBROOT` staged `g + 1` for
    `epoch + 1` without revoking epoch `e`):
    `highestSeq(g) = max(guard.prevHighestSubtreeSeq, frozenMemberGuard.minSubtreeSeqFloor)`.
  Node-local `ConsensusCursor` values MUST NOT enter `highestSeq` or any
  consensus validity check.
- **Sequential intra-block `PUBLISH_SUBTREE_CERT` (`op = 7`) conflict rules & routine-rotation restart support:**
  `op = 7` actions in `BlockBody.Actions` execute sequentially in canonical
  transaction order against the block's live `StateManager` (starting from
  parent state at `H - 1`):
  1. If `certID` is already present in `_subtreeCert` (either from parent state
     or from an earlier succeeding `op = 7` in the same block), re-submission is
     **idempotent** (succeeds with no state write and charges intrinsic gas).
  2. Otherwise, the certificate MUST match **one of two authorized issuer
     branches** (each certificate explicitly carries `cert.subRootGeneration`):
     - **(a) Live staged generation (`cert.subRootGeneration == guard.subRootGeneration`):**
       verified against live `effectiveSubRoot` / active `backupSubRoot`
       (`0x02`) or `effectiveRoot` / active `backupRoot` (`0x01`), with
       `startEpoch ∈ {currentEpoch, currentEpoch + 1}`, updating
       `guard.highestSubtreeSeq`; **OR**
     - **(b) Active epoch's frozen non-revoked generation (`cert.subRootGeneration == frozenMemberGuard.subRootGeneration`):**
       permitted ONLY when `candidateID` is an active member of
       `EpochCommitteeRecord(currentEpoch)`, `guard.revokedSubRootEpoch != currentEpoch`,
       `guard.consensusSubRootPK != empty`, and
       `cert.subRootGeneration == guard.prevSubRootGeneration`, verified
       against `frozenMemberGuard`'s `effectiveSubRoot` (`0x02`) or
       `effectiveRoot` (`0x01`), with `startEpoch == currentEpoch`, updating
       `guard.prevHighestSubtreeSeq`. *(This ensures a validator that performed
       a routine non-compromised sub-root rotation mid-epoch and then restarted
       can publish a fresh active-generation XMSS certificate cleanly via
       `op = 7` for the remainder of the current epoch without conflicting with
       its staged `epoch + 1` key.)*
  3. Within the matched generation `g = cert.subRootGeneration`, require
     `subtreeSeq > currentHighestSeq(g)` (or `subtreeSeq >= max(1, floor(g))`
     when that generation's `highestSubtreeSeq == 0` and
     `subtreeSeq == floor(g) > 0`), **AND**
     `subtreeSeq <= currentHighestSeq(g) + MAX_SUBTREE_SEQ_STEP`, where
     `MAX_SUBTREE_SEQ_STEP = 65,536` (`2^16`), using checked arithmetic, with
     `SHA-256(xmssPubKey)` absent from live `_usedXMSSKey` for `candidateID`.
  4. Consequently, if two distinct `op = 7` certificates (`certID_1 != certID_2`)
     for the same `candidateID` appear in the same block with the **same
     `xmssPubKey`** or **equal/decreasing `subtreeSeq` within the same
     `subRootGeneration`**, the first succeeds (writing `_subtreeCert`,
     `_usedXMSSKey`, and updating that generation's `highestSubtreeSeq`) and the
     second deterministically fails with `ErrGuardMismatch`. Two distinct
     certificates with distinct `xmssPubKey`s and strictly ascending
     `subtreeSeq` (each within `<= currentHighestSeq(g) + MAX_SUBTREE_SEQ_STEP`),
     or one active-epoch restart cert under branch (b) and one staged
     `epoch + 1` cert under branch (a), both succeed sequentially.
- On any `subRootGeneration` increment (`SET_CONSENSUS_SUBROOT`, or atomic
  sub-root replacement on `ROTATE_ROOT` / `TRANSFER_OWNERSHIP`), if the
  transition is a **non-empty** routine rotation with
  `guard.revokedSubRootEpoch != currentEpoch` and prior
  `consensusSubRootPK != empty`:
  - if `candidateID` is active in `EpochCommitteeRecord(currentEpoch)` and
    `oldSubRootGeneration == frozenMemberGuard.subRootGeneration`, snapshot
    `(prevSubRootGeneration, prevHighestSubtreeSeq) = (oldSubRootGeneration, oldHighestSubtreeSeq)`
    so branch (b) remains usable until `EpochStartHeight(currentEpoch + 1)`;
  - on any **second or subsequent** mid-epoch rotation within `currentEpoch`
    (`oldSubRootGeneration != frozenMemberGuard.subRootGeneration`), **preserve
    the existing `(prevSubRootGeneration, prevHighestSubtreeSeq)` untouched** so
    repeated rotations never overwrite the epoch's frozen-active generation or
    its sequence watermark;
  - on an **empty-key emergency revocation**, set `guard.revokedSubRootEpoch = currentEpoch`
    and clear `prevSubRootGeneration = 0, prevHighestSubtreeSeq = 0`. In all
  cases, reset `guard.highestSubtreeSeq = 0` (`subtreeSeq` starts at `>= 1` for
  the new `subRootGeneration`) and reset `minSubtreeSeqFloor` for the new
  `subRootGeneration`, ensuring a compromised or misconfigured sub-root
  certifying `subtreeSeq = 2^64-1` cannot brick the candidate permanently.
  Routine cold-root rotation (`ROTATE_ROOT` / `TRANSFER_OWNERSHIP` without
  replacing `consensusSubRootPK`) increments `rootGeneration` ONLY and **never**
  increments `subRootGeneration` or resets `highestSubtreeSeq`.
- `UsedXMSSKey` (`_usedXMSSKey = 19`) remains candidate-global across all
  generations so a previously certified `xmssPubKey` can never be re-certified.

**Deterministic inline certificate validity and mandatory body-action registration.**
- An inline certificate `C` carried in `inlineCerts` is consensus-valid at height
  `H` (epoch `e`) **if and only if**:
  1. `certID(C)` is **absent** from parent `_subtreeCert` for `C.candidateID`
     (certificates already in parent state MUST NOT be duplicated in `inlineCerts`),
     and within the `inlineCerts` bundle there are no duplicate `certID`s, no
     duplicate `(candidateID, xmssPubKey)` pairs, and no duplicate
     `(candidateID, subtreeSeq)` tuples;
  2. `C.signerRole` and `C.subtreeAlgID` are valid Mainnet-active core consensus
     anchors (§2, §4.1), `C.startEpoch <= e <= C.endEpoch`,
     `C.endEpoch - C.startEpoch + 1 <= MAX_SUBTREE_EPOCHS`, and `C`'s issuer
     signature verifies against the candidate's immutable frozen
     `EpochCommitteeRecord(e)` authority (matching
     `C.subRootGeneration == frozenMemberGuard.subRootGeneration`, with the
     candidate not emergency-revoked in live parent state);
  3. `(C.subRootGeneration, C.subtreeSeq)` is **strictly above** the highest
     registered value in parent state (`C.subtreeSeq > highestSeq`, or
     `C.subtreeSeq >= max(1, minSubtreeSeqFloor)` when `guard.highestSubtreeSeq == 0`
     and `C.subtreeSeq == minSubtreeSeqFloor`) **and within the step bound**
     (`C.subtreeSeq <= highestSeq + MAX_SUBTREE_SEQ_STEP`, applied sequentially
     in ascending `subtreeSeq` order per `C.candidateID` when multiple inline
     certs for the same candidate appear in the bundle); and
  4. `SHA-256(C.xmssPubKey)` is **not** in parent `_usedXMSSKey` for
     `C.candidateID`.
- **Mandatory deterministic registration in `BlockBody.Actions`:** Any block `B`
  whose header (`HeaderSigV2` `HEADER_MINT`) references a first-use inline
  certificate absent from parent `_subtreeCert`, and any freshly minted
  `BlockProposal` (`polMode != LOCK_QUORUM`) carrying one or more first-use
  `inlineCerts` (for `HEADER_MINT`, `ROUND_PROPOSAL`, or `UNLOCK_QUORUM`
  witnesses), **MUST** deterministically register every such first-use inline
  certificate in consensus state via a valid, succeeding `GuardedCandidateOp`
  (`op = 7`, `PUBLISH_SUBTREE_CERT`) action inside `B.Body.Actions` (authorized by
  the certificate's own issuer signature without cold-root involvement, §3.3,
  using the witness-byte schedule `G_CHECKPOINT_BYTE = 16` in §9 so up to 24
  first-use certificates fit comfortably inside a `25M`-gas block).
  A block whose `HEADER_MINT` certificate is neither in parent `_subtreeCert` nor
  registered by a succeeding `op = 7` action in `B.Body.Actions` (or a fresh
  `polMode != LOCK_QUORUM` proposal omitting `op = 7` for any carried inline
  cert) MUST be rejected as consensus-invalid. For post-mint `BlockFooter(H-1)`
  commit witnesses or immutable `LOCK_QUORUM` re-proposals, proposers minting the
  next fresh block SHOULD sweep observed unregistered inline certs into `op = 7`
  body actions. The `MAX_UNREGISTERED_INLINE_CERTS_PER_CANDIDATE_EPOCH = 2` limit
  is **gossip and local cache admission policy ONLY** (§8, §9) — proposal,
  footer, and block validation MUST depend solely on the deterministic §4.1
  parent-state predicate above (and per-block `MAX_INLINE_CERTS_PER_BLOCK = 24`),
  never on arrival order or local cache counts.

**Immutable epoch-snapshot verification rule and clean epoch-boundary cutover.**
Every consensus header, round proposal, and BFT vote at height `H` (in epoch `e`)
MUST satisfy **BOTH** of the following checks:
1. **Immutable `EpochCommitteeRecord(e)` authority (no mid-epoch key substitution):**
   The signer's `candidateID` MUST be an active member of the epoch's immutable
   `EpochCommitteeRecord(e)` (frozen at `EpochStartHeight(e) - 1`, or installed
   explicitly by a hard fork at `H_fork`, §2/§6.1), and the referenced
   `SubtreeCert` MUST satisfy
   **`cert.subRootGeneration == frozenMemberGuard.subRootGeneration`** and verify
   against that member's snapshot-pinned `effectiveSubRoot` (`signerRole = 0x02`)
   or `effectiveRoot` (`signerRole = 0x01`) under a Mainnet-active core anchor
   and active `subtreeAlgID`; **AND**
2. **Live parent-state revocation check (revocation-only, never resurrection or substitution):**
   The candidate's live parent-state `CandidateGuardRecord` (`H - 1`) MUST NOT
   be emergency-revoked in epoch `e`: require **BOTH**
   **`liveParentGuard.revokedSubRootEpoch != e`** AND
   **`liveParentGuard.consensusSubRootPK != empty`**. Because
   `revokedSubRootEpoch = e` persists across any subsequent non-empty
   `SET_CONSENSUS_SUBROOT` during epoch `e`, a **revoke-then-install** sequence
   (empty-key revocation followed by installing a replacement sub-root for
   `epoch + 1`) **NEVER resurrects** the revoked epoch-start sub-root key in
   epoch `e`. If
   `liveParentGuard.subRootGeneration == frozenMemberGuard.subRootGeneration`,
   additionally require `cert.subtreeSeq >= liveParentGuard.minSubtreeSeqFloor`.

Because `EpochCommitteeRecord(e)` is immutable for epoch `e` and `rootGeneration`
is separated from `subRootGeneration`:
- **`ROTATE_ROOT` (`op = 8`) and `TRANSFER_OWNERSHIP` (`op = 2`, without replacement `subRoot*`)**
  increment `rootGeneration` ONLY and **never touch `subRootGeneration`**, so
  active XMSS subtrees continue across the current and subsequent epochs with
  zero downtime (§3.3 SOP).
- **Non-empty `SET_CONSENSUS_SUBROOT` (`op = 6`) or atomic sub-root replacement (`op = 2`/`8`)**
  updates `CandidateGuardRecord` (`subRootGeneration += 1`, new key, while
  preserving `(prevSubRootGeneration, prevHighestSubtreeSeq)` when epoch `e`
  was not revoked) in staking state so the operator can both pre-publish
  certificates for `currentEpoch + 1` AND publish restart certificates under
  the active non-revoked epoch `e` generation via `op = 7`, while epoch `e`
  completes cleanly under the immutable `EpochCommitteeRecord(e)` snapshot and
  cuts over to the new sub-root at **`EpochStartHeight(e + 1)`** (zero
  mid-epoch snapshot contradiction!).
- **Emergency revocation (`SET_CONSENSUS_SUBROOT` `op = 6` with empty `consensusSubRootPK`)**
  immediately sets `liveParentGuard.consensusSubRootPK = empty` AND persists
  `liveParentGuard.revokedSubRootEpoch = e` in block `H` (clearing
  `prevSubRootGeneration`/`prevHighestSubtreeSeq`), causing check (2) to reject
  all further consensus messages and `op = 7` active-epoch publications from
  that seat from **`H + 1`** through the entire remainder of epoch `e`
  (tolerated down to 17 active seats); installing a replacement sub-root via a
  subsequent `op = 6` stages the new key for `EpochStartHeight(e + 1)` without
  clearing `revokedSubRootEpoch = e` or resurrecting the revoked epoch-`e` key.
- **Core anchor retirement hard fork (`H_fork`):** activates at an epoch
  boundary or explicitly installs a versioned replacement `EpochCommitteeRecord`
  at `H_fork` (§2, §6.1), avoiding any mid-epoch mismatch between snapshot keys
  and live anchors.
- Historical blocks always verify against their own historical epoch snapshot
  and parent state. Cached certificate verification MUST key on
  `(domain, signerAlgID, signerPK, subtreeAlgID, certID, subRootGeneration, signerRole, minSubtreeSeqFloor, epoch)`;
  a cache hit cannot skip these checks.

**Inline certificate delivery, per-epoch cap, and verification order.** Certificates
travel on gossip ahead of use or via `PUBLISH_SUBTREE_CERT` (`op = 7`). A
`BlockProposal` MUST supply in `inlineCerts` each certificate not already in
ancestor state that is necessary to verify its round-proposal, mint, or PoL/PoU
witnesses; a `BlockFooter` MUST retain certificates needed for its mint and
commit witnesses that are absent from ancestor state. Sort inline certificates by
`(candidateID, certID)`, reject duplicates and unreferenced entries, and cap
per-block entries at `MAX_INLINE_CERTS_PER_BLOCK = 24`. The per-epoch cap on
unregistered inline certificates
**`MAX_UNREGISTERED_INLINE_CERTS_PER_CANDIDATE_EPOCH = 2`** per
`(candidateID, epoch)` is **gossip and local vote/cert-cache admission policy
ONLY** (§8, §9): proposal, footer, and block validation MUST depend solely on
the deterministic §4.1 parent-state predicate (and `MAX_INLINE_CERTS_PER_BLOCK`),
never on local gossip arrival order or admission counts.
**Verification order (fail-fast):** When validating a `BlockProposal`, verifiers
MUST locate and verify ONLY the inline/state certificate required for the
outer `ROUND_PROPOSAL` signature **first**, and verify that `ROUND_PROPOSAL`
signature before parsing or verifying `HEADER_MINT` or any PoL/PoU witness
certificates/votes. Stop at the first verification failure, discard the
proposal immediately, and charge verification/malformed failures to the sending
peer's reputation/rate-limit budget.

#### 4.2 Volatile-only signing, fault model, and restart recovery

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
certificate observations, and select a strictly higher `(subRootGeneration, subtreeSeq)`
within the `MAX_SUBTREE_SEQ_STEP = 65,536` bound. A durable public sequence
reservation or serialized HSM issuance is permitted; persisted XMSS private
state is not. A wall-clock timestamp alone cannot prove monotonicity.
Conflicting reservations require a new sequence and certificate. A pre-signed
public certificate without its corresponding still-live RAM private tree is
not a restart recovery mechanism.

Before secret-key use for every `HEADER_MINT`, `ROUND_PROPOSAL`, and vote,
the signer MUST synchronously commit (`fsync`) a public pre-sign reservation to
`eManagerDB`: candidate ID, `subRootGeneration`, height, round, kind, document hash,
certificate ID, subtree sequence, and maximum signed height/round (`MaxHeight`,
`MaxRound`). A failed durable write MUST abort signing and poison the in-memory
guard instance. A reservation without a completed signature MUST remain consumed;
only a retained identical signature may be retransmitted. The reservation MUST
preserve lock and round rules across certificate changes. It MUST NOT contain
private seeds or a recoverable private leaf counter. Presence of an older
`_signedVotesKey` alone MUST NOT establish current signing-state knowledge.

**Explicit Fault Model and Recovery Boundaries.**
Fresh XMSS tree rotation prevents cryptographic WOTS+ leaf reuse; it does
**not** independently prevent BFT double-voting or lock violation after
consensus-journal loss. This specification explicitly separates five fault
classes rather than conflating them:

| Fault class | Supported automatic recovery | Safety & liveness boundary |
|---|---|---|
| **1. Clean restart / crash-stop with intact `eManagerDB`** (no disk/VM rollback) | **Mode (i):** discard RAM XMSS tree, certify fresh higher-`subtreeSeq` tree, obey persisted `_lockStateKey` & pre-sign reservations, resume signing. | Preserves full BFT safety (`f <= 7` Byzantine) and liveness provided combined offline + Byzantine `<= activeCount - 17`. |
| **2. Single-node or minor (`<= 7`) journal loss / corruption (amnesia)** | **Mode (ii):** unconditional abstention through `EpochStartHeight(e_resume) - 1`, resuming at **`e_resume = max(EpochNum(tip_sync), e_obs) + 2`** (skipping boundary epoch `e + 1`) with fresh higher-`subtreeSeq` tree. | Preserves BFT safety against equivocating on in-flight heights (including an uncommitted `H_e + 1` lock at epoch boundary `tip_sync = H_e`); each amnesiac node consumes one seat of liveness margin (at 7 amnesiac out of 24, zero additional outage margin remains until `e_resume`). |
| **3. Storage / VM snapshot rollback with uncommitted `tip + 1` votes or locks** | **Not detectable by committed-history scanning alone.** Committed header/footer scanning detects already-committed post-snapshot activity `<= tip` as defense-in-depth, but **cannot detect rolled-back uncommitted votes or locks emitted for `tip + 1`**, and waiting `_abstainRounds` alone does **not** reconstruct a lost lock. | **Operational prevention required:** operators MUST store `eManagerDB` on non-snapshotted local durable storage, disable live VM/disk snapshots, and enable VMGENID detection where available. A rolled-back node that signs inconsistently with an uncommitted pre-rollback lock is treated as a Byzantine equivocator (`f` budget). |
| **4. Correlated multi-validator journal amnesia (`>= 8` amnesiac causing a consensus stall, or amnesia + Byzantine overlap)** | **Mode (iii) — Explicit Coordinated Hard-Fork Procedure (no uncoordinated recovery certificate under `ParamsV1`).** | **Why `8` intact journals do NOT tolerate `f = 7` Byzantine:** the minimum intersection of `8` intact participants with a pre-stall 17-member quorum is `8 + 17 - 24 = 1`, which may be Byzantine (guaranteeing at least one honest intersection against `f = 7` Byzantine requires intersection `> 7`, i.e., `>= 15` intact journals — leaving at most 9 amnesiac nodes — and a fully consensus-deterministic rule). Consistent with `IIP-63` Law II (safety over liveness), correlated `>= 8` amnesia stalls fail closed to a coordinated hard fork. |
| **5. Active-active live clone / compromised sub-root or XMSS host** | **Out of automatic safety model:** immediately revoke compromised sub-root (`op = 6` with empty key) or slash via `SlashableLeafReuseProof` / `SlashableDoubleVoteProof` / `SlashableDoubleMintProof` (§5.2). | Neither RAM-only storage nor VMGENID alone prevents equivocation by a live memory clone; deployment MUST prevent active-active cloning operationally. |

**Deterministic restart recovery modes (`ParamsV1`):**

1. **Mode (i) — Intact durable journal (`eManagerDB` intact, no storage rollback):**
   On every restart with a readable `eManagerDB` pre-sign journal and readable
   consensus lock state (`_lockStateKey`), the validator MUST first synchronize to
   canonical finalized `tip` and perform a **defense-in-depth committed-history
   consistency check**:
   - Scan committed blocks and `BlockFooter`s above `journal.MaxHeight` (up to
     `tip`, and at `journal.MaxHeight` for rounds `> journal.MaxRound` or
     unrecorded `(certID, leafIndex)`). If any committed `BlockHeader`
     (`HeaderSigV2`) or committed `BlockFooter` (`pqEndorsements`) contains the
     validator's own signature/endorsement beyond its recorded journal watermark,
     treat `eManagerDB` as rolled back / stale and immediately fail closed into
     **Mode (ii)**. Likewise, if `_lockStateKey` is unreadable or
     `journal.MaxHeight > tip + 1`, fail closed into **Mode (ii)**. *(As stated in
     the Fault Model table above, this scan catches committed post-snapshot
     signatures `<= tip` only; it does NOT detect rolled-back uncommitted
     votes/locks for `tip + 1`, which operators MUST prevent operationally.)*
   - If the journal passes consistency validation, discard any old RAM tree and
     certify a fresh RAM XMSS tree with `(subRootGeneration, subtreeSeq)` strictly
     above both parent-state `highestSeq` and local `(lastGen, lastSeq)`:
     - **If `journal.MaxHeight == tip + 1`** (unfinished-height restart with
       non-zero `Sequence` and `CertID`): enter bounded pending-height mode at
       `H = tip + 1` — for rounds `r <= journal.MaxRound`, MUST NOT generate
       fresh signatures and MAY retransmit ONLY exact matching retained signatures
       from `eManagerDB` reservations; for rounds
       `journal.MaxRound < r <= max(journal.MaxRound, currentRound) + _abstainRounds`,
       MUST abstain; and ONLY for rounds
       **`r > max(journal.MaxRound, currentRound) + _abstainRounds`** MAY sign
       fresh messages using the new XMSS tree while strictly obeying persisted
       `_lockStateKey` and round rules until `H` commits.
     - **If `journal.MaxHeight <= tip`** (caught-up tip restart): preserve
       `WithStartupAbstention` / `rolldposctx.go`'s `startupAbstention` at
       height `tip + 1`, abstaining from minting, proposing, and voting for
       rounds `r <= currentRound + _abstainRounds` before resuming synchronized
       signing (note: this bounded abstention guards against minor clock/round
       desync on an intact journal and does NOT repair a rolled-back uncommitted
       lock).

2. **Mode (ii) — Single-node or minor (`<= 7`) missing/corrupt/stale journal:**
   When `eManagerDB` is missing, corrupt, or flagged stale under Mode (i), let
   `tip_sync` be the canonical authenticated chain tip height observed when the
   node completes its first post-restart block/checkpoint sync (`tip at first sync`),
   let `e = EpochNum(tip_sync)`, and let `e_obs` be the highest epoch of any
   observed on-chain signature/footer by this candidate (`0` if none exceeds `e`).
   Define the **normative journal-less safe resume epoch** as
   **`e_resume = max(e_obs, e) + 2`** (explicitly skipping the boundary epoch
   `max(e_obs, e) + 1`).
   *Why `+ 2` is mandatory:* if `tip_sync` equals the epoch-terminal block
   `H_e = EpochStartHeight(e + 1) - 1`, the validator may already have voted or
   locked on the uncommitted next height `H_e + 1` — which belongs to epoch
   `e + 1` — immediately before losing its journal. Resuming at `e + 1` would
   permit signing at `H_e + 1` and equivocating against that lost lock; skipping
   epoch `e + 1` (`e_resume = max(e_obs, e) + 2`) guarantees that `H_e + 1` (and
   every other height in epoch `e + 1`) has finalized before the recovering node
   ever signs again.
   Upon completing first sync, the node MUST persist `e_resume` durably in fresh
   `eManagerDB`, abstain unconditionally through `EpochStartHeight(e_resume) - 1`
   (the terminal height of epoch `e_resume - 1`), and resume signing ONLY at
   `height >= EpochStartHeight(e_resume)` with fresh higher-`(subRootGeneration, subtreeSeq)`
   authority. If `tip_sync` cannot be authenticated, remain stopped. The existing
   `3*(n-len(mine)) > 2*n` process-level waiver MUST NOT waive abstention for
   any candidate (including when `len(mine) >= 8` for `n = 24`).
   *Operational note:* because up to 7 simultaneous abstainers leave a 24-seat
   committee at the exact 17/24 quorum floor with zero remaining fault tolerance
   until `e_resume`, operators MUST protect `eManagerDB` on redundant low-latency
   NVMe storage and stagger node restarts/upgrades.

3. **Mode (iii) — Severe correlated multi-validator journal amnesia (`>= 8` amnesiac stall): Coordinated Hard-Fork Recovery:**
   If `>= 8` active committee delegates lose `eManagerDB` signing state
   simultaneously (or if combined amnesiac + offline seats leave fewer than 17
   active signers so the chain cannot reach `EpochStartHeight(e_resume)`), the
   network **intentionally fails closed** at finalized tip `(H_stall, Hash(H_stall))`
   (aligned with `IIP-63` Law II: safety over liveness). Under `ParamsV1`,
   operator-local recovery files (e.g., local certificate flags) and unverified
   wall-clock `coordinationTimeNano` inputs are **strictly forbidden** in
   consensus validation so identical parent state and block bytes always produce
   identical validity decisions across every validator and syncing node:
   - Recovery proceeds via a **coordinated Mainnet hard-fork release** whose
     immutable fork parameters pin:
     1. `stalledHeight = H_stall` and `stalledBlockHash = Hash(H_stall)`;
     2. `resumeHeight = H_stall + 1` and deterministic `minResumeRound` (chosen
        strictly above any pre-stall round observed during operator audit);
     3. `expectedLockedBlockHash` (`0^32` if operator audit of intact validators
        confirms no surviving pre-stall lock, or the exact `HashBlock()` of the
        highest audited locked block `B_lock` that MUST be committed at
        `resumeHeight`).
   - Every upgrading node validates block `resumeHeight` strictly from consensus
     parent state and those fork parameters (requiring `round >= minResumeRound`,
     and `HashBlock() == expectedLockedBlockHash` when non-zero), discards old
     RAM XMSS state, certifies fresh higher-`subtreeSeq` XMSS trees, and writes
     durable pre-sign reservations (`MaxHeight = resumeHeight`,
     `MaxRound = minResumeRound - 1`) before resuming.
   - `ActionCore = 65` and `StakingNamespace = 25` remain **Reserved** under
     `ParamsV1`; any future non-fork recovery mechanism would require a separate
     IIP establishing a provable Byzantine-safe threshold (`>= 15` intact
     journals against `f = 7` Byzantine) and 100% consensus-deterministic on-chain
     validation independent of local operator files or local wall-clock time.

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

**Additive protobuf fields (`iotex-proto` alignment).**
This specification appends dedicated protobuf fields rather than overloading
existing field lengths:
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
  relay/proof carrier), and `repeated bytes inlineCerts = 5`.
- `BlockProposal`: retains `block = 1`, `endorsements = 2`, and adds
  `repeated bytes pqEndorsements = 3`, `uint32 round = 4`, `uint32 polRound = 5`,
  `bool hasPol = 6`, `uint32 polMode = 7`, `bytes polDigest = 8`, and
  `repeated bytes inlineCerts = 9` (all fields `7–9` MUST be published in
  `iotex-proto` before activation so proposals explicitly tag `polMode` and
  carry `inlineCerts`).
- `ConsensusMessage`: retains `height = 1`, `endorsement = 2`, and adds
  `uint32 round = 3`, `bytes pqEndorsement = 4`, `bytes epochCheckpoint = 5`,
  and `repeated bytes inlineCerts = 6`.
- `ActionCore`: `bindCandidateGuard = 61`, `guardedCandidateOp = 62`,
  `submitEpochCheckpoint = 63`, `emergencyElectionFreeze = 64`,
  `liftElectionFreeze = 78` (`65` reserved; §3.1 Unified Allocation Table).

```protobuf
message SubmitEpochCheckpoint {
  bytes checkpoint = 1;
  bool isFallback = 2; // false = EpochFinalityCheckpoint (epoch e); true = FallbackEpochCheckpoint (epoch >= e+1)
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

**EVM `COINBASE`, producer resolution, and Stage C unsigned deterministic system actions.**
At Stage B and Stage C, producer identity resolves the header's
`producerCandidateID(20)` through the frozen epoch committee snapshot
(`EpochCommitteeRecord(epoch)`):
- **`BlockCtx.Producer`:** resolves to `member.operatorAddr` (matching classical
  operator-address semantics without calling `Header.PublicKey().Address()`).
- **EVM `COINBASE`:** resolves to `member.rewardAddr` if
  `member.rewardAddressUpdated == true`, otherwise `member.operatorAddr`. This is
  an IIP-66 resolution rule, distinct from the legacy `CandidateRewardAddress`
  helper (whose legacy fallback when `!RewardAddressUpdated` is `Owner`).
- **Rewarding & productivity:** block-reward attribution and slasher productivity
  use `producerCandidateID`; payout resolution separately retains `IIP-59` routing
  rules. The later round proposer never replaces the mint producer.
- **Stage C (`>= QConPureHeight`) unsigned deterministic system actions:** Because
  Stage C headers omit classical `producerPubkey` / `signature`
  (`Header.PublicKey() == nil`) and validators retire classical secp256k1
  block-signing keys, in-protocol system actions (`action.IsSystemAction(selp)`:
  `GrantReward`, `PutPollResult`, and `ScheduleCandidateDeactivation`) at
  `height >= QConPureHeight` MUST use **unsigned deterministic system-action
  envelopes**:
  1. In `iotextypes.Action`, `senderPubKey` MUST be empty (`len == 0`),
     `signature` MUST be empty (`len == 0`), `nonce = 0`, `gasPrice = 0`, and
     `encoding = IOTEX_PROTOBUF`. Any Stage C system action carrying a non-empty
     `senderPubKey` or `signature` — and any non-system user action carrying an
     empty `senderPubKey` or `signature` — MUST be rejected (`ErrInvalidAct`).
  2. `GenericValidator` and `SealedEnvelopeValidator` bypass `VerifySignature()`
     strictly when `height >= QConPureHeight && action.IsSystemAction(selp)` after
     verifying empty `senderPubKey`/`signature` and `nonce == 0`;
     `WorkingSet.validatePostSystemActions` enforces exact count, ordering, and
     canonical `Envelope.Proto()` equality against locally generated
     `postSystemActions` (authenticated at the block level by `HeaderSigV2` over
     `txRoot` and `DeltaStateDigest`).
  3. `withActionCtx` and `SealedEnvelope.SenderAddress()` for unsigned Stage C
     system actions bind `actionCtx.Caller = BlockCtx.Producer`
     (`member.operatorAddr` resolved from `producerCandidateID` in
     `EpochCommitteeRecord`), satisfying `rewarding` and `poll` caller checks
     without a classical envelope key.

Indexers, APIs, block validation, system-action builders, EVM context, rewards
and productivity MUST stop assuming that `PublicKey().Address()` exists for every
header.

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
`(subRootGeneration, subtreeSeq)` validity, and leaf index before XMSS verification.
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
- All on-chain certificate registrations, `(subRootGeneration, subtreeSeq)` reservations,
  `UsedXMSSKey` tombstones, and epoch finality checkpoints MUST enter consensus
  state (`DeltaStateDigest`) **exclusively** via deterministic ordered transactions
  inside `BlockBody.Actions` (`GuardedCandidateOp` `op = 7` `PUBLISH_SUBTREE_CERT`,
  `op = 6` `SET_CONSENSUS_SUBROOT`, and `SubmitEpochCheckpoint` `ActionCore = 63`).
- Inline certificates in `BlockProposal` / `BlockFooter` serve only to verify
  their accompanying witnesses and MUST NOT mutate `StateManager` directly;
  instead, any block whose `HEADER_MINT` uses a first-use inline certificate (and
  any fresh `polMode != LOCK_QUORUM` proposal carrying first-use `inlineCerts`)
  MUST register each such certificate deterministically via a succeeding
  `PUBLISH_SUBTREE_CERT` (`op = 7`) body action inside `BlockBody.Actions` (§4.1).

For newly observed local `COMMIT` endorsements, a node's local `ConsensusCursor`
advances monotonically by `(subRootGeneration, subtreeSeq, leafIndex)` solely as
local signer/telemetry state; **`ConsensusCursor` MUST NEVER participate in
consensus block, proposal, vote, or certificate validity**. `HEADER_MINT` and
historical `ProofOfLock` witnesses are validated strictly against parent
consensus state and their signing-round context and MUST NOT be rejected because
a later local `COMMIT` cursor moved ahead or because a different unregistered
certificate was seen locally on gossip. An inline certificate is valid in proposal, footer, and block consensus
validation if and only if it satisfies §4.1's deterministic parent-state
predicate (absent from parent `_subtreeCert`, `(subRootGeneration, subtreeSeq)`
strictly above parent-state `highestSeq` and within `MAX_SUBTREE_SEQ_STEP`, and
`SHA-256(xmssPubKey)` absent from parent `_usedXMSSKey`); the
`MAX_UNREGISTERED_INLINE_CERTS_PER_CANDIDATE_EPOCH = 2` cap is **gossip and
local cache admission policy ONLY** and MUST NEVER affect proposal, footer, or
block validity or introduce arrival-order dependence.

`SlashableLeafReuseProof` contains a certificate and two complete, valid,
distinct `VOTE_MSG` payloads and signatures with the same `(certID, leafIndex)`.
Identical retransmissions are not evidence. On verified evidence, immediately
blacklist that `certID` locally and invoke the slash/probation evidence hook.
`SlashableDoubleVoteProof` contains two valid signatures for the same
`candidateID, height, round, msgKind`, but different `documentHash` values
(enforced cleanly by unique deterministic `(height, round, msgKind, timestampNano)`
binding), even across different `certID`s or `subRootGeneration`s.
**`SlashableDoubleMintProof` (double-mint equivocation, including identical `HashHeaderCore()`):**
Because `HEADER_MINT` (`msgKind = 0x10`) signs `documentHash = HashHeaderCore()`
while `HeaderSigV2` participates in `HashBlock()`, a Byzantine proposer signing
the *identical* `HashHeaderCore()` twice with two different XMSS leaves (or two
different certificates) produces two distinct `HashBlock()` values that can split
downstream `PROPOSAL`/`LOCK`/`COMMIT` votes without differing in `documentHash` or
reusing a single leaf. `SlashableDoubleMintProof` is therefore normatively defined
as **two valid `HEADER_MINT` signatures (and accompanying headers/certificates)
for the same `(candidateID, height, round)` having EITHER different
`(certID, leafIndex)` tuples OR different `HashBlock()` values** (even when
`HashHeaderCore()` is identical); byte-identical header retransmissions with the
same `(certID, leafIndex)` and `HashBlock()` are not evidence. Both issuers across
any slashable proof must have been valid in the respective signing contexts;
include certificates and historical state proofs as needed. Startup abstention is
mandatory even when no slashable proof has yet been observed.

Gossip timing MUST NOT mutate consensus state or retroactively invalidate
finalized blocks. A consensus blacklist/slash requires evidence finalized by
a deterministic protocol transition; its penalty and evidence serialization
must be supplied by the activation release. Local blacklisting prevents further
live use, not historical replay. No unsupported automatic economic penalty is
implied by the current slasher implementation.

### 6. Epoch finality checkpoints, `SMT-256` state commitment, and pruning

Let `H_e = EpochStartHeight(e+1) - 1`. Commit `H_e` through normal XMSS BFT
first. Only afterwards do epoch `e` delegates broadcast `EPOCH_FINAL` signed by
each epoch `e` delegate's snapshot-pinned `effectiveSubRoot` recorded in the
immutable `EpochCommitteeRecord(e)` (or the hard-fork-installed replacement
snapshot if an anchor-retirement fork activated at or before checkpoint
submission, §2/§6.1). Cold roots do not substitute for these primary checkpoint
signatures. Routine sub-root rotations in later epochs do not change the
historical checkpoint verification key. Nodes MUST preserve the ability to
finish the outgoing epoch checkpoint before retiring a key.

This adds zero SLH-DSA work to `H_e`'s 450 ms `CommitTTL` or the `PutPollResult`
path at `H_e+1`. Obtain `nextEpochCommitteeRoot = SHA-256(canonical_proto(EpochCommitteeRecord(e + 1)))`
and `epochStateCommitment = _epochSMTRoot[e]` persisted deterministically at `H_e`
before signing. Starting at `H_e+2`, any proposer or relayer holding at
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
   authenticated against `GetBlockHash(H_e)`, persisted `_epochSMTRoot[e]`
   (`epochStateCommitment`), and `SHA-256(canonical_proto(EpochCommitteeRecord(e + 1)))`
   (`nextEpochCommitteeRoot`).

```text
EpochFinalityCheckpoint = uint64(epochNum) || uint64(terminalHeight)
                       || terminalBlockHash(32) || epochStateCommitment(32)
                       || nextEpochCommitteeRoot(32) || uint32(signerCount)
                       || concat_sorted(candidateID(20) || uint64(subRootGeneration)
                                        || slhSignature(16224))

FallbackEpochCheckpoint = uint8(version = 2) || uint64(epochNum)
                       || uint64(signingEpoch) || uint64(terminalHeight)
                       || terminalBlockHash(32) || epochStateCommitment(32)
                       || nextEpochCommitteeRoot(32) || uint32(signerCount)
                       || concat_sorted(candidateID(20) || uint64(subRootGeneration)
                                        || slhSignature(16224))
```

Require the exact terminal height/hash (`H_e`, `Hash(H_e)`), `epochStateCommitment`
equal to `_epochSMTRoot[e]` persisted at `H_e`, and **`nextEpochCommitteeRoot`
equal to `SHA-256(canonical_proto(EpochCommitteeRecord(e + 1)))`** — the SHA-256
digest of the canonical §2 protobuf encoding of the exact frozen
`EpochCommitteeRecord(e + 1)` stored under `_epochCommittee = 18` at the `H_e`
boundary (including all 24 fixed committee slots / `17..24` active members in
consensus proposer-rotation order and their frozen `CandidateGuardRecord` bytes).
Deriving `nextEpochCommitteeRoot` directly from `EpochCommitteeRecord(e + 1)`
rather than `H_e + 1`'s `PutPollResult` action (which may target epoch `e + 2` or
precede boundary guard projection) prevents any drift between the checkpointed
committee commitment and the actual `EpochCommitteeRecord(e + 1)` used to verify
epoch `e + 1`. A backend's native commitment root or `Header.DeltaStateDigest`
MUST NOT substitute for `epochStateCommitment`.

**Normative `epochStateCommitment` (Incremental `SMT-256`, Pre-Metadata Terminal State `H_e^-`).**
`epochStateCommitment` is **normatively** the root hash of the canonical 256-bit
binary SHA-256 Sparse Merkle Tree (`SMT-256`, matching `pkg/pqcrypto/qcon/smt.go`)
computed over the **Pre-Metadata Terminal State (`H_e^-`)** — defined precisely
as the backend-independent logical state immediately after executing all user
transactions, protocol system actions, and the `_epochCommittee[e + 1]`
snapshot write of block `H_e`, and **strictly before** writing
`_epochSMTRoot[e] = R_e` into consensus state (so `_epochSMTRoot[e]` is the
sole post-snapshot metadata write of `H_e` excluded from `R_e`, avoiding
circularity while committing `_epochSMTRoot[e]` into `R_{e+1}` and all
subsequent epoch roots):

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
    requiring `O(|writes|)` leaf-to-root path updates (up to `256` SHA-256
    evaluations per modified key along the fixed-depth binary tree; storage
    compression reduces disk footprint but does not eliminate internal hash
    evaluations along populated paths). Flat whole-state SHA-256 hashing is NOT
    `epochStateCommitment` and MUST NOT be substituted. The pinned logical
    export manifest, canonical `SMT-256` test fixtures, and measured per-block
    update costs on target `amd64`/`arm64` hardware are mandatory Stage B
    activation gates (§11).
  - **Deterministic persistence of per-epoch `SMT-256` root at `H_e` (`_epochSMTRoot = 24`):**
    At the end of executing every epoch-terminal block `H_e = EpochStartHeight(e + 1) - 1`,
    in deterministic protocol `PreCommit` at phase **`H_e^-`** (after all `H_e`
    transactions, system actions, and `_epochCommittee[e + 1] = EpochCommitteeRecord(e + 1)`
    writes have been applied to `SMT-256`, and strictly before writing
    `_epochSMTRoot[e]`), the protocol snapshots `R_e = SMT256.Root()` as epoch
    `e`'s `epochStateCommitment` and **persists `R_e` (32 raw bytes) in consensus
    state under `_epochSMTRoot = 24` (`key = uint64_be(e)`)** as the final
    committed write of `H_e` (applying `_epochSMTRoot[e] = R_e` into the
    incremental `SMT-256` accumulator immediately after snapshotting `R_e`, so
    `R_e` commits to the exact `H_e^-` state excluding only `_epochSMTRoot[e]`,
    while `_epochSMTRoot[e]` itself is committed in `R_{e+1}` and all
    subsequent epoch roots). Whenever `SubmitEpochCheckpoint` (`ActionCore = 63`,
    primary or fallback) executes at any later height `>= H_e + 2`, validators
    verify `checkpoint.epochStateCommitment == _epochSMTRoot[e]` and
    `checkpoint.nextEpochCommitteeRoot == SHA-256(canonical_proto(_epochCommittee[e + 1]))`
    directly from consensus state in `O(1)`.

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

#### 6.1 Immutable Epoch-Start Validator-Set Snapshot (`IoTeX-IIP66-EpochValidatorSet-v1`)

At and after `QConDualHeight` (Stage B), every epoch `e` installs an
authenticated, **immutable** epoch-start committee and key snapshot before the
epoch's first transaction (`EpochCommitteeRecord(e)` persisted at `H_{e-1}`,
plus its fixed 24-slot `validatorSetHash` digest). Under `IIP-63` Law II,
IoTeX Mainnet governs core hash anchors exclusively by hard fork and carries
**zero Mainnet runtime dependency on `IIP-67` `BunkerNet`** (which is an
independent experimental testnet on `ChainID = 3` / `EVM ChainID = 4691` that
may reuse this same 24-slot snapshot encoding for its own experimental testing).

1. **Fixed 24-slot `validatorSetHash` encoding:**
   **`validatorSetHash` MUST always hash all 24 fixed committee slots
   (`slot = 0..23`) in consensus-installed proposer order** (never signature
   arrival order, and never truncating to `0..activeCount-1`):

   ```text
   validatorSetHash = keccak256(
       "IoTeX-IIP66-EpochValidatorSet-v1" || uint64_be(epoch)
       || uint8(activeCount)
       || concat_{slot=0..23}(
            uint8(slot) || bytes20(operatorAddr)
            || uint16_be(authAlgId)
            || bytes32(authKeyHash)))
   ```

   - **Inactive/empty slots:** Whenever a degraded committee
     (`17 <= activeCount < 24`, §1) leaves one or more of the 24 epoch slots
     unfilled, each inactive slot MUST be encoded in `slot = 0..23` as
     **`operatorAddr = 0^20`, `authAlgId = 0`, and `authKeyHash = 0^32`**, and
     verifiers MUST reject any message or attestation referencing an inactive
     slot.
   - **`activeCount`:** MUST equal the exact count of non-zero active slots and
     satisfy **`17 <= activeCount <= 24`** (counting only active unrevoked
     PQ-authorized seats at Stage B+); all non-zero `operatorAddr` values MUST
     be distinct.
   - **`authKeyHash`:** `keccak256(canonicalPublicKeyBytes)` for active slots
     (`0^32` for inactive slots), using canonical 48-byte `SLH-DSA` public keys
     at Stage B+ (selecting each slot's snapshot-pinned `effectiveSubRoot` and
     its active `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT` `authAlgId`, initially
     `0x0012`, or `0x0022` after a Mainnet hard fork admits/activates it).
     `validatorSetHash` commits to the immutable authority projection and MUST
     NOT be aliased to `nextEpochCommitteeRoot` or a mutable parent-state key
     lookup.

2. **Eliminating mid-epoch snapshot vs. key-cutover contradiction (epoch-boundary & hard-fork rule):**
   To ensure the epoch-start snapshot is strictly immutable with zero mid-epoch
   key-substitution conflict:
   - **Routine sub-root rotation (`SET_CONSENSUS_SUBROOT` `op = 6` with non-empty key, or atomic replacement on `op = 2`/`8`):**
     Updates staking state immediately so the delegate can pre-publish
     `SubtreeCert`s for `epoch + 1`, while **the current epoch's
     `EpochCommitteeRecord(e)` and `validatorSetHash` remain strictly immutable
     through `H_e`**. The new sub-root key takes effect cleanly at
     **`EpochStartHeight(e + 1)`** when `EpochCommitteeRecord(e + 1)` is
     installed.
   - **Emergency sub-root revocation (`SET_CONSENSUS_SUBROOT` `op = 6` with empty key):**
     Takes effect immediately at `H + 1` by recording
     `guard.revokedSubRootEpoch = e` and **rejecting** further consensus
     messages and attestations from that revoked seat for the entire remainder
     of epoch `e` (revocation only removes authority; it never substitutes a new
     key into the immutable snapshot, and staging a replacement sub-root for
     `epoch + 1` during epoch `e` never clears `revokedSubRootEpoch = e` or
     resurrects the revoked epoch-`e` key). The interim availability tradeoff is
     explicit: revoking a compromised seat mid-epoch leaves that seat inactive
     until `EpochStartHeight(e + 1)` (`<= 1` hour at 2.5 s blocks), tolerated as
     long as at least 17 active seats remain.
   - **Core anchor cutover (`0x0012 -> 0x0022` / `0x0030 -> 0x0032`):**
     Because core hash anchors are governed exclusively by Mainnet hard fork
     (§2), any hard fork retiring a primary anchor either **(a) activates at an
     epoch boundary `EpochStartHeight(e)`** (installing the new epoch snapshot
     with surviving backup keys), **OR (b) activates at an emergency hard-fork
     height `H_fork`** that deterministically installs a **versioned replacement
     snapshot** in consensus pre-state at `H_fork` before any transaction or
     consensus vote at `H_fork` executes (invalidating any partial pre-fork
     attestations).
   - **Stage boundary transitions:** Transitions into Stage B (`QConDualHeight`)
     and Stage C (`QConPureHeight`) MUST occur at epoch boundaries (§1); old-epoch
     attestations expire at the epoch boundary even if the same delegate
     identities recur.

#### 6.2 `EmergencyElectionFreeze` and `LiftElectionFreeze` (Post-Break Election Capture Defense)

To defend against rapid post-break election capture before a coordinated Mainnet
emergency remediation hard fork deploys (which takes 48 hours to 2 weeks, versus
`1` hour / `1,440` blocks per epoch at 2.5-second nominal blocks for a Roll-DPoS
poll shift), `ActionCore` tags `64` and `78` provide an on-chain,
replay-protected, entrenchment-bounded circuit breaker
**`EmergencyElectionFreeze`** and explicit 17/24 PQ-quorum election-resume
action **`LiftElectionFreeze`** (also referred to operationally as
`ResumeElections`). Resuming normal elections after an active freeze requires
either a coordinated Mainnet emergency hard fork, natural expiry
(`currentHeight >= freezeUntilHeight`), or an explicit 17/24 PQ-quorum
`LiftElectionFreeze` once the underlying trigger is remediated.

*Honest security boundary:* `EmergencyElectionFreeze` cannot guarantee
prevention of every election capture or liveness halt. It requires timely
submission by an uncompromised 17-of-24 committee quorum *before* an attacker
captures a subsequent poll calculation, and freezing election weights does not
automatically preserve committee liveness if key revocations, exits, or anchor
retirements reduce QCon-ready active seats below 17.

```protobuf
message EmergencyElectionFreeze {
  uint64 epoch = 1;
  uint64 snapshotHeight = 2;
  bytes snapshotHash = 3;         // 32 bytes
  uint64 freezeUntilHeight = 4;
  bytes reasonHash = 5;           // 32 bytes
  repeated ElectionFreezeSigner signers = 6; // 17..24 sorted by candidateID
  uint64 freezeNonce = 7;         // must equal ElectionFreezeState.freezeNonce
}
message LiftElectionFreeze {
  uint64 epoch = 1;
  uint64 freezeNonce = 2;         // must equal ElectionFreezeState.freezeNonce
  bytes reasonHash = 3;           // 32 bytes
  repeated ElectionFreezeSigner signers = 4; // 17..24 sorted by candidateID
}
message ElectionFreezeSigner {
  bytes candidateID = 1;          // 20 bytes
  uint32 signerRole = 2;          // 0x01 = cold root, 0x02 = consensus sub-root
  uint64 generation = 3;          // rootGeneration for 0x01; subRootGeneration for 0x02
  bytes slhSignature = 4;         // 16,224 bytes over ELECTION_FREEZE or LIFT_ELECTION_FREEZE
}
```

**Normative rules for `EmergencyElectionFreeze` and `LiftElectionFreeze`:**

1. **Reconciling IoTeX's poll calculation height vs. epoch-boundary snapshot height:**
   In IoTeX's `action/protocol/poll` pipeline (`createPostSystemActions` in
   `action/protocol/poll/util.go`), the delegate election result for epoch `e`
   is computed from staking state during epoch `e - 1` at the midpoint block
   **`PollCalcHeight(e) = EpochStartHeight(e - 1) + EpochLength / 2`**
   (normally `EpochStartHeight(e - 1) + 720` blocks at `EpochLength = 1,440`)
   via `PutPollResult(EpochStartHeight(e), candidates)`, whereas
   **`EpochBoundaryHeight(e) = EpochStartHeight(e) - 1`** (`H_{e-1}`) is the
   terminal block of epoch `e - 1` at which `EpochCommitteeRecord(e)` is frozen.
   Therefore, for a fresh freeze triggered during epoch `epoch` at trigger
   block `T = currentHeight`, the allowed baseline snapshot heights `S = snapshotHeight`
   are **strictly**:
   - `EpochBoundaryHeight(epoch)` (`EpochStartHeight(epoch) - 1`, i.e., `H_{epoch - 1}`), OR
   - `PollCalcHeight(epoch)` (`EpochStartHeight(epoch - 1) + EpochLength / 2`, when `epoch > 1`), OR
   - `EpochBoundaryHeight(epoch - 1)` (`EpochStartHeight(epoch - 1) - 1`, i.e., `H_{epoch - 2}`, when `epoch > 2`).
   Arbitrary older heights MUST be rejected (`ErrGuardMismatch`). Because every
   allowed `S` lies within the immediately preceding 2 epochs (`T - S <= 2,880`
   blocks, well inside every active node's state-retention window), executing
   `EmergencyElectionFreeze` at block `T` deterministically reads the finalized
   historical staking/candidate state at height `S` once and materializes the
   initial **`ProjectedElectionState`** in consensus storage under
   `_electionFreeze = 22` so all subsequent blocks `T + 1 .. freezeUntilHeight`
   maintain the projection incrementally without re-reading historical height `S`.

2. **Replay protection, extension/cooldown inheritance, and cross-episode cumulative cap:**
   Let `state` be the `ElectionFreezeState` stored under `_electionFreeze = 22`
   (an absent record has `active = false, freezeNonce = 0, cumulativeFrozenBlocks = 0, lastFreezeEndHeight = 0`),
   let `isCurrentlyFrozen = state.active && currentHeight < state.freezeUntilHeight`,
   and let `inCooldown = !isCurrentlyFrozen && state.lastFreezeEndHeight > 0 && currentHeight < state.lastFreezeEndHeight + FREEZE_COOLDOWN`
   (using checked addition, with **`FREEZE_COOLDOWN = 34,560` blocks** = `24`
   epochs = `1` day of unfrozen polls at 2.5 s/block under `ParamsV1`).
   - In all cases, require `epoch == currentEpoch`, `freezeNonce == state.freezeNonce`,
     `0 < snapshotHeight < currentHeight`, `snapshotHash == GetBlockHash(snapshotHeight)`,
     and `currentHeight < freezeUntilHeight <= currentHeight + MAX_EMERGENCY_FREEZE_BLOCKS`
     (`MAX_EMERGENCY_FREEZE_BLOCKS = 483,840` blocks = `336` epochs = `14` days at 2.5 s/block).
   - **Fresh freeze episode outside cooldown (`!isCurrentlyFrozen && !inCooldown`):**
     Require `snapshotHeight` to be one of the allowed `S` heights in Rule 1
     above. Set `effectiveTriggerHeight = currentHeight`,
     `effectivePreTriggerPollHeight = snapshotHeight`,
     `newCumulativeFrozenBlocks = freezeUntilHeight - currentHeight`, and
     `newLastFreezeEndHeight = freezeUntilHeight`.
   - **Active-freeze extension (`isCurrentlyFrozen`):**
     While a freeze is active, accept **ONLY** an extension that:
     (a) **preserves the original `state.triggerHeight` and `state.preTriggerPollHeight`**
     (requiring `snapshotHeight == state.preTriggerPollHeight` and
     `snapshotHash == GetBlockHash(state.preTriggerPollHeight)`, keeping
     `effectiveTriggerHeight = state.triggerHeight`,
     `effectivePreTriggerPollHeight = state.preTriggerPollHeight`, and the
     materialized `ProjectedElectionState` unchanged), AND
     (b) strictly extends the horizon (`freezeUntilHeight > state.freezeUntilHeight`).
     Compute `newCumulativeFrozenBlocks = state.cumulativeFrozenBlocks + (freezeUntilHeight - state.freezeUntilHeight)`
     (checked arithmetic) and `newLastFreezeEndHeight = freezeUntilHeight`.
     Any action attempting to re-anchor `triggerHeight` or `preTriggerPollHeight`
     during an active freeze MUST be rejected (`ErrGuardMismatch`).
   - **Back-to-back re-trigger within `FREEZE_COOLDOWN` (`inCooldown`):**
     Any new freeze episode starting before `FREEZE_COOLDOWN` (`24` epochs =
     `34,560` blocks) of unfrozen polls have elapsed after
     `state.lastFreezeEndHeight` MUST **inherit `state.cumulativeFrozenBlocks`,
     `state.preTriggerPollHeight`, and `state.triggerHeight`** (requiring
     `snapshotHeight == state.preTriggerPollHeight` and
     `snapshotHash == GetBlockHash(state.preTriggerPollHeight)`, setting
     `effectiveTriggerHeight = state.triggerHeight` and
     `effectivePreTriggerPollHeight = state.preTriggerPollHeight`). Compute
     `newCumulativeFrozenBlocks = state.cumulativeFrozenBlocks + (freezeUntilHeight - currentHeight)`
     (checked arithmetic) and `newLastFreezeEndHeight = freezeUntilHeight`. This
     prevents a sub-root coalition from letting a freeze expire (or lifting it)
     for a short gap and immediately re-triggering to reset the cumulative cap.
   - **Signature verification and 17-cold-root escalation beyond `MAX_EMERGENCY_FREEZE_BLOCKS`:**
     Verify **17 to 24** distinct active members of immutable
     `EpochCommitteeRecord(epoch)` (rejecting any member whose live parent-state
     `revokedSubRootEpoch == epoch` or `consensusSubRootPK == empty` when
     signing with `0x02`), sorted
     strictly ascending by `candidateID`, each signing `ELECTION_FREEZE` (§7)
     under FIPS 205 pure context `IoTeX-PQ-Election-Freeze-v1` (27 B) with an
     active core anchor:
     - When `newCumulativeFrozenBlocks <= MAX_EMERGENCY_FREEZE_BLOCKS`,
       each signer MAY use either `signerRole = 0x02` (snapshot-pinned
       `effectiveSubRoot` with `generation == frozenSubRootGeneration`) or
       `signerRole = 0x01` (live `effectiveRoot` with `generation == rootGeneration`).
     - **Cumulative cap & entrenchment guard:** Once `newCumulativeFrozenBlocks`
       exceeds `MAX_EMERGENCY_FREEZE_BLOCKS`
       (`newCumulativeFrozenBlocks > MAX_EMERGENCY_FREEZE_BLOCKS`), any further
       extension or re-trigger within `FREEZE_COOLDOWN` **MUST carry at least 17
       distinct active committee cold-root signatures (`signerRole = 0x01`,
       verified against live parent-state `effectiveRoot` and
       `rootGeneration`)**; any `signerRole = 0x02` sub-root signature MUST be
       rejected (`ErrGuardScope`).
   - **State write:** Writes `ElectionFreezeState` under `_electionFreeze = 22`
     with `active = true`, `triggerHeight = effectiveTriggerHeight`,
     `preTriggerPollHeight = effectivePreTriggerPollHeight`, `freezeUntilHeight`,
     `frozenEpoch = epoch`, `reasonHash`, **`freezeNonce = state.freezeNonce + 1`**
     (monotonic across episodes; never reset on expiry or lift),
     **`cumulativeFrozenBlocks = newCumulativeFrozenBlocks`**, and
     **`lastFreezeEndHeight = newLastFreezeEndHeight`**.

3. **Normative Frozen Election Projection Table (executable state machine from `S` through `T` and `T + 1 .. freezeUntilHeight`):**
   **Crucial distinction:** `ProjectedElectionState` governs **solely**
   `CalculateCandidatesByHeight` / `PutPollResult` delegate ranking while
   `isCurrentlyFrozen == true`. It is strictly separate from **live asset
   custody and exit rights** (real bucket balances, unstake timers, withdrawals,
   and unconsented third-party endorsement exits continue executing in live
   staking state without confiscation).

   At trigger block `T`, initialize `ProjectedElectionState` from finalized
   state at snapshot `S = preTriggerPollHeight`:
   - `C_S`: set of candidates active at `S`, each with `projActive[c] = true`,
     `projSelfStakeIdx[c] = cand_S.SelfStakeBucketIdx`, and frozen
     contract-staking contribution `projContractVotes[c] = contractStakingVotes_S(c)`.
   - `B_S`: set of all native staking buckets existing at `S`, each initialized
     with `projWeight[b] = voteWeight_S(b)`, `projCand[b] = candidate_S(b)`,
     and immutable pre-snapshot active-guard PQ flag:
     **`isPreSnapshotPQ[b] = (bucketGuard_S(b) exists && len(bucketGuard_S(b).publicKey) > 0 && bucketGuard_S(b).firstBoundHeight > 0 && bucketGuard_S(b).firstBoundHeight <= S) || (b ∈ protectedSelfStakeBuckets_S(c) && candGuard_S(c) exists && len(candGuard_S(c).rootPubKey) > 0 && candGuard_S(c).firstBoundHeight > 0 && candGuard_S(c).firstBoundHeight <= S)`**.
     *(Explicitly requiring `len(publicKey) > 0 && firstBoundHeight > 0`
     excludes cleared `IIP-65` guard tombstones where `publicKey` is empty and
     `firstBoundHeight == 0`. Gating on `firstBoundHeight <= S` rather than
     `< T` closes the entire `(S, T]` window: an attacker who steals an ECDSA
     key after `S` and binds a guard before `T` obtains `firstBoundHeight > S`
     and cannot inject or shift election weight.)*
   - For any pre-snapshot PQ bucket (`isPreSnapshotPQ[b] == true`) that executed
     PQ-authorized `GuardedBucketOp` or `GuardedCandidateOp` transitions during
     the interval `(S, T]`, replay those exact PQ-authorized transitions onto
     `(projWeight[b], projCand[b])` at block `T` using the rules in the table
     below; all non-PQ mutations in `(S, T]` are ignored in the projection.

   Every staking, endorsement, contract-staking, and candidate mutation during
   `(S, T]` and at heights `H ∈ [T + 1, freezeUntilHeight]` updates
   `ProjectedElectionState` strictly according to this deterministic table:

   | Event / Mutation | Scope & timing | Effect on `ProjectedElectionState` (Election Accounting) | Effect on Live Staking State (Custody) |
   |---|---|---|---|
   | **Bucket created (`StakeCreate`)** | In `(S, T]` or after `T` (even if subsequently guarded) | **Ignored (`projWeight[b] = 0`).** Buckets absent from `S` carry zero projected election weight during the freeze. | Normal live bucket creation. |
   | **Bucket topped up (`DepositToStake`), restaked, transferred, candidate-changed, unstaked, withdrawn, or migrated — unguarded OR newly guarded after `S` (`!isPreSnapshotPQ[b]`)** | In `(S, T]` or after `T` | **Ignored.** `projWeight[b]` and `projCand[b]` remain frozen at their exact `S` values (preventing both forged Sybil inflation and forged unstake/withdraw stripping of incumbents). | Normal live custody rules apply. |
   | **Pre-snapshot PQ-guarded bucket (`isPreSnapshotPQ[b] == true`): `CHANGE_CANDIDATE`** via `GuardedBucketOp` | In `(S, T]` or after `T` | If target candidate `c_new ∈ C_S` and `projActive[c_new]`: set `projCand[b] = c_new`, moving `projWeight[b]` to `c_new`. If `c_new ∉ C_S` (or `!projActive[c_new]`), **reject deterministically with `ErrElectionFrozen` (`ReceiptStatus = 241`)** (for any `(S, T]` pre-trigger re-point onto `c_new ∉ C_S` already committed before `T`, exclude `b` from `c_new` by retaining `projCand[b] = candidate_S(b)`). | Rejected with `ErrElectionFrozen` after `T` when targeting `c_new ∉ C_S` (or `!projActive[c_new]`); normal live `GuardedBucketOp` otherwise. |
   | **Pre-snapshot PQ-guarded bucket (`isPreSnapshotPQ[b] == true`): `UNSTAKE` / `WITHDRAW`** via `GuardedBucketOp` or `OpReleaseSelfStake` | In `(S, T]` or after `T` | **Set `projWeight[b] = 0`** (removes `b`'s remaining projected weight from `projCand[b]`). | Normal live unstake/withdraw. |
   | **Pre-snapshot PQ-guarded bucket (`isPreSnapshotPQ[b] == true`): `RESTAKE` / `ADD_DEPOSIT` / `TRANSFER`** | In `(S, T]` or after `T` | **Capped at snapshot ceiling:** set **`projWeight[b] = min(projWeight_S[b], liveVoteWeight(b))`** (prevents an attacker from inflating a pre-snapshot PQ bucket via permissionless `DepositToStake` with post-`S` ECDSA-stolen IOTX, while honoring genuine weight reductions; `TRANSFER` via `GuardedBucketOp` preserves `isPreSnapshotPQ[b]` and `projCand[b]`). | Normal live custody rules. |
   | **Candidate registration (`CandidateRegister`)** | In `(S, T]` or after `T` | **Excluded (`c ∉ C_S`).** Newly registered candidates cannot enter projected elections during the freeze. | Normal live registration. |
   | **Candidate deactivation (`DEACTIVATE` / `IIP-61`)** | In `(S, T]` or after `T` | **PQ-authorized `GuardedCandidateOp` `op = 4` (`CONFIRM`)** on a candidate with `candGuard.firstBoundHeight <= S`, OR completion of an `IIP-61` exit whose `REQUEST` occurred at `<= S`, sets **`projActive[c] = false`**. Unguarded ECDSA `CandidateDeactivate` initiated at `height > S` is **ignored** in `projActive[c]`. | Normal live deactivation rules. |
   | **Candidate consensus readiness (`SET_CONSENSUS_SUBROOT` empty revocation, anchor retirement, missing `SubtreeCert`)** | After `T` | Live §1 QCon readiness filter **still applies** after projected vote-weight ranking: a candidate with revoked sub-root or no valid `SubtreeCert` is filtered out of active seats even while its projected vote weight remains recorded. | Live guard/sub-root state applies immediately. |
   | **Third-party endorsement revocation (`b.Owner != cand.Owner`)** | In `(S, T]` or after `T` | **Unconsented ECDSA `IntentToRevoke` / `Revoke` initiated at `height > S`:** **ignored** in `ProjectedElectionState` (`projWeight[b]` and `projActive[c]` stay frozen at `S`, preventing forged endorser-ECDSA knockouts of honest delegates). **PQ-authorized revocation** (when `height >= QConEndorsedConsentHeight` and `isPreSnapshotPQ[b] == true`) sets `projWeight[b] = 0` and applies normal self-stake eligibility checks to `projActive[c]`. | **Custody preserved:** unconsented third-party endorsers retain full live `IntentToRevoke` / `Revoke` exit rights over their principal. |
   | **Contract-staking (NFT / EVM staking) contributions (`contractStakingVotesFromView`)** | In `(S, T]` or after `T` | **Strictly frozen at `projContractVotes[c] = contractStakingVotes_S(c)`** for all `c ∈ C_S` (zero for `c ∉ C_S`); all post-`S` contract-staking deposits, withdrawals, or re-delegations are ignored in projected election accounting under `ParamsV1` because contract-staking buckets lack native `IIP-65` guard provenance. | Normal live contract-staking state. |

   For any poll calculation (`CalculateCandidatesByHeight`) executed while
   `isCurrentlyFrozen == true`, each candidate `c ∈ C_S` with `projActive[c] == true`
   receives total projected vote weight:
   `projVotes[c] = projContractVotes[c] + sum_{b ∈ B_S : projCand[b] == c} projWeight[b]`,
   ranked strictly by descending `projVotes[c]` (existing tie-breaking) and then
   filtered by §1's bounded top `NumCandidateDelegates + K` QCon readiness rule.

4. **Explicit `LiftElectionFreeze` (`ActionCore = 78`, `ResumeElections`) and natural expiry:**
   `LiftElectionFreeze` requires an active freeze (`isCurrentlyFrozen == true`),
   `epoch == currentEpoch`, `freezeNonce == state.freezeNonce`, and **17 to 24**
   distinct active members of immutable `EpochCommitteeRecord(epoch)` (rejecting
   any member with `liveParentGuard.revokedSubRootEpoch == epoch` or
   `consensusSubRootPK == empty` when signing with `0x02`), sorted strictly
   ascending by `candidateID`, each signing `LIFT_ELECTION_FREEZE` (§7) under
   FIPS 205 pure context `IoTeX-PQ-Election-Lift-v1` (25 B) with
   `signerRole ∈ {0x01, 0x02}` under an active core anchor. On success, let
   `unused = state.freezeUntilHeight - currentHeight`, update
   `state.cumulativeFrozenBlocks = (state.cumulativeFrozenBlocks > unused ? state.cumulativeFrozenBlocks - unused : 0)`,
   set `state.active = false`, `state.freezeUntilHeight = currentHeight`,
   `state.lastFreezeEndHeight = currentHeight`, `state.reasonHash = reasonHash`,
   increment `state.freezeNonce = state.freezeNonce + 1`, clear the active
   `ProjectedElectionState` delta tables, and emit `ElectionFreezeLifted`. Once
   lifted by this explicit 17/24 PQ-quorum action (or once
   `currentHeight >= freezeUntilHeight`, or a coordinated Mainnet emergency
   remediation hard fork takes effect), normal live poll calculation resumes
   from the next block while retaining `state.freezeNonce`,
   `state.cumulativeFrozenBlocks`, and `state.lastFreezeEndHeight` (so any
   re-trigger within `FREEZE_COOLDOWN` inherits the cumulative budget and
   original `preTriggerPollHeight`).

### 7. Signed transcripts

FIPS 205 adds `0x00 || uint8(len(ctx)) || ctx` for pure signing. Each transcript
has its own ASCII context. No further message tag is included. A deployed
layout change requires a new context version; draft layouts were never deployed.

| FIPS 205 context | Transcript | Exact length | Status under `ParamsV1` |
|---|---|---|---|
| `IoTeX-PQ-Cand-Accept-v1` | `CAND_ACCEPT` | 23 B | Normative (Stage A+) |
| `IoTeX-PQ-Cand-Call-v1` | `CAND_CALL` | 21 B | Normative (Stage A+) |
| `IoTeX-PQ-Cand-SubRoot-v1` | `SUBROOT_ACCEPT` | 24 B | Normative (Stage A+) |
| `IoTeX-PQ-Subtree-Cert-v1` | `SUBTREE_CERT` | 24 B | Normative (Stage A+) |
| `IoTeX-PQ-Epoch-Final-v1` | `EPOCH_FINAL` | 23 B | Normative (Stage B+) |
| `IoTeX-PQ-Epoch-Fallback-v1` | `EPOCH_FINAL_FALLBACK` (§6) | 26 B | Normative (Stage B+) |
| `IoTeX-PQ-Election-Freeze-v1` | `ELECTION_FREEZE` (§6.2) | 27 B | Normative (Stage B+) |
| `IoTeX-PQ-Election-Lift-v1` | `LIFT_ELECTION_FREEZE` (§6.2) | 25 B | Normative (Stage B+) |
| `IoTeX-PQ-Endorser-Consent-v1` | `ENDORSER_CONSENT` (§3.2) | 28 B | Gated (`>= QConEndorsedConsentHeight`) |

*(Reserved / non-Mainnet-baseline contexts: `IoTeX-PQ-Quarantine-v1` (22 B) is
used solely where an external/experimental deployment such as `BunkerNet`
`IIP-67` implements validator-attested non-anchor quarantine; `IoTeX-PQ-Peer-Cert-v2`
(21 B) and `IoTeX-P2P-Exporter-Auth-v1` (26 B) are reserved for future optional
PQ P2P peer-identity specifications, §8. None of these is required for `IIP-66`
Mainnet baseline activation.)*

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

`BunkerNet` (the independent `IIP-67` experimental testnet) MUST use
`BUNKERNET_NATIVE_CHAIN_ID = 3`, not its EVM ChainID `4691`, and publish its
pinned `block.GenesisHash()` and derived `qconDomain` vector independently.

```
CAND_CALL = qconDomain(32) || candidateID(20) || owner(20)
          || uint64(rootGeneration) || uint64(nonce) || uint64(deadline)
          || uint64(anchorHeight) || anchorHash(32) || uint32(op)
          || bytes(opPayload) || bytes(sponsor)

CAND_ACCEPT = qconDomain(32) || candidateID(20) || uint64(newRootGeneration)
            || resultingOwner(20) || uint32(rootAlgID) || bytes(rootPubKey)
            || callHash(64)

SUBROOT_ACCEPT = qconDomain(32) || candidateID(20) || uint64(targetSubRootGeneration)
               || uint32(subRootAlgID) || bytes(consensusSubRootPK)
               || callHash(64)

SUBTREE_CERT = qconDomain(32) || uint8(version) || uint8(signerRole)
             || uint32(subtreeAlgID) || candidateID(20) || uint64(subRootGeneration)
             || uint64(subtreeSeq) || uint64(startEpoch) || uint64(endEpoch)
             || xmssPubKey(52)

EPOCH_FINAL = qconDomain(32) || uint64(epochNum) || uint64(terminalHeight)
            || terminalBlockHash(32) || epochStateCommitment(32) || nextEpochCommitteeRoot(32)

EPOCH_FINAL_FALLBACK = qconDomain(32) || uint8(2) || uint64(epochNum)
                     || uint64(signingEpoch) || uint64(terminalHeight)
                     || terminalBlockHash(32) || epochStateCommitment(32)
                     || nextEpochCommitteeRoot(32)

ELECTION_FREEZE = qconDomain(32) || uint64(epochNum) || uint64(freezeNonce)
                || uint64(snapshotHeight) || snapshotHash(32)
                || uint64(freezeUntilHeight) || reasonHash(32)

LIFT_ELECTION_FREEZE = qconDomain(32) || uint64(epochNum) || uint64(freezeNonce)
                     || uint64(triggerHeight) || reasonHash(32)

ENDORSER_CONSENT = qconDomain(32) || candidateID(20) || uint64(bucketIndex)
                 || uint64(bucketGuardGeneration) || uint64(consentNonce)

VOTE_MSG = qconDomain(32) || certID(32) || uint64(height) || uint32(round)
         || uint8(msgKind) || uint64(timestampNano) || documentHash(32)
```

`owner` is execution-time `Candidate.Owner`. `CAND_CALL` is signed by
`effectiveRoot` for `ops 1–6` and `ops 8–11` (`op = 7` `PUBLISH_SUBTREE_CERT`
constructs no `CAND_CALL` and is authorized directly by `SubtreeCert.slhSignature`
over `SUBTREE_CERT`, §3.3). `CAND_ACCEPT` is signed by the incoming cold root (or
incoming `backupRootPK` on `op = 11`). On `BIND` and Stage C `CandidateRegister`,
`newRootGeneration = 1`, resulting owner is the execution-time/resolved owner,
and `callHash` is `0^64`. On `ROTATE_ROOT` or `TRANSFER_OWNERSHIP` with a new
root, `newRootGeneration = rootGeneration + 1` and `callHash = SHA-512(CAND_CALL)`;
resulting owner is respectively current owner or `newOwner`. `SUBROOT_ACCEPT`
uses `targetSubRootGeneration = 1` and `callHash = 0^64` on
`BIND`/`CandidateRegister`, and `targetSubRootGeneration = subRootGeneration + 1`
with `callHash = SHA-512(CAND_CALL)` on `SET_CONSENSUS_SUBROOT` or atomic sub-root
replacement in `TRANSFER_OWNERSHIP` / `ROTATE_ROOT`. On `SET_BACKUP_KEYS`
(`op = 11`), `backupRootAcceptSig` signs `CAND_ACCEPT` with
`newRootGeneration = rootGeneration`, `resultingOwner = owner`,
`rootAlgID = backupRootAlgID`, `rootPubKey = backupRootPK`, and
`callHash = SHA-512(CAND_CALL)`; `backupSubRootAcceptSig` signs `SUBROOT_ACCEPT`
with `targetSubRootGeneration = subRootGeneration`,
`subRootAlgID = backupSubRootAlgID`, `consensusSubRootPK = backupSubRootPK`, and
`callHash = SHA-512(CAND_CALL)`. `ENDORSER_CONSENT` uses `consentNonce = 0` at
`BIND` and `GuardedCandidateOp.nonce` at `ACTIVATE_SELF_STAKE`. No acceptance
transcript includes its own signature.

The following exact `opPayload` encodings use §2 primitives, not protobuf:

| Op | opPayload |
|---|---|
| 1 | `bytes(name) \|\| bytes(operatorAddress) \|\| bytes(rewardAddress) \|\| bytes(blsPubKey) \|\| bytes(blsPop)` |
| 2 | `newOwner(20) \|\| bool(hasNewRoot) \|\| [uint32(rootAlgID) \|\| bytes(rootPubKey)] \|\| bool(hasNewSubRoot) \|\| [uint32(subRootAlgID) \|\| bytes(consensusSubRootPK)] \|\| bool(migrateSelfStakeOnTransfer)` (brackets iff respective bool is `1`) |
| 3 | `uint64(selfStakeBucketIndex)` |
| 4 | `uint32(deactivateOp)` |
| 5 | empty |
| 6 | `uint32(subRootAlgID) \|\| bytes(consensusSubRootPK) \|\| uint64(minSubtreeSeqFloor)` |
| 7 | *N/A — no `CAND_CALL` constructed; authorized directly by `SubtreeCert.slhSignature` over `SUBTREE_CERT` (`k = 1`)* |
| 8 | `uint32(rootAlgID) \|\| bytes(rootPubKey) \|\| bool(hasNewSubRoot) \|\| [uint32(subRootAlgID) \|\| bytes(consensusSubRootPK)]` |
| 9 | `rewardAddress(20) \|\| uint32(blockCommissionBps) \|\| uint32(epochCommissionBps) \|\| bool(autoDeposit) \|\| uint64(autoDepositBucketIndex)` |
| 10 | `uint64(selfStakeBucketIndex) \|\| uint32(deactivateOp)` |
| 11 | `uint32(backupRootAlgID) \|\| bytes(backupRootPK) \|\| uint32(backupSubRootAlgID) \|\| bytes(backupSubRootPK)` |

Incoming-root, sub-root, backup-root, backup-sub-root, and endorser-consent
acceptance signatures are excluded from `opPayload`, so hashing the complete
`CAND_CALL` has no circular dependency. XMSS signs `VOTE_MSG` directly using the
standardized randomized `H_msg` internals; there is no FIPS context parameter for
XMSS. `certID` binds candidate identity, `subRootGeneration`, subtree sequence,
`subtreeAlgID`, and key; verify those bindings explicitly.

### 8. Validator P2P transport baseline and future PQ identity evolution

This section explicitly separates **(a) IoTeX's shipped, industry-standard P2P
transport baseline** (deployed under `IIP-63` Base Hardening, no fork) from
**(b) future optional post-quantum peer-identity authentication** (which is
**not** shipped in `go-p2p` today and is **not** a blocking prerequisite for
`IIP-66` baseline activation).

#### 8.1 Shipped industry-standard baseline (`go-p2p v0.3.9` / `v0.3.10`)

IoTeX's shipped `go-p2p` baseline (`v0.3.9` and `v0.3.10`) builds on
`go-libp2p v0.52` and Go 1.26's standard `crypto/tls` TLS 1.3 implementation
over standard `/tls/1.0.0` (TCP + multistream-select):

- **Hybrid PQ key exchange (`X25519MLKEM768`):** Provides post-quantum
  confidentiality for peer-to-peer transport key agreement against
  harvest-now-decrypt-later adversaries. Hybrid KEM is a transport
  confidentiality layer, not a cryptographic assumption of `IIP-66`'s pure-hash
  consensus signature scheme.
- **Opt-in `DisableNoise` (`v0.3.9`) and inbound unicast quotas (`v0.3.10`):**
  Operators can disable the legacy Noise security transport via `DisableNoise`
  so peers negotiate standard `/tls/1.0.0` exclusively, and enforce inbound
  unicast quotas and connection telemetry.
- **Honest security boundary of the shipped baseline:**
  1. **Hybrid key exchange is NOT post-quantum peer identity authentication.**
     Standard libp2p `/tls/1.0.0` still authenticates peer identities with
     classical keys (`Ed25519`/`ECDSA`), so under a live quantum break of
     classical signatures an active MITM could still impersonate peer IDs at
     the transport layer — while `IIP-66` Stage B/C consensus safety itself
     remains protected at the consensus layer by pure-hash `XMSS` and `SLH-DSA`
     signatures.
  2. **Disabling Noise does not alone enforce an exclusively
     `X25519MLKEM768`-only TLS curve policy.** Validator client releases
     SHOULD explicitly pin `CurvePreferences = [tls.X25519MLKEM768]` on
     validator/sentry channels and include integration tests inspecting
     `ConnectionState().CurveID == tls.X25519MLKEM768` to verify downgrade
     rejection.
- **Gossip & relay DoS bounds (normative relay policy at Stage B+):**
  Regardless of transport identity scheme, validators and sentries MUST enforce
  pre-auth per-IP/per-peer connection quotas, bounded message sizes, and the
  **`MAX_UNREGISTERED_INLINE_CERTS_PER_CANDIDATE_EPOCH = 2`** gossip and local
  cache admission cap on unregistered inline `SubtreeCert`s (§4.1; strictly
  relay/cache admission policy, never consensus proposal/footer/block validity)
  so Byzantine delegates cannot flood peers with unbounded `SubtreeCert`
  verifications. Rate limits on announcements are relay policy and MUST allow
  recovery requests; they cannot make block validity depend on arrival order or
  prevent historical certificate fetching.

**Operational hardening for private validator↔sentry links (WireGuard PSK).**
Operators connecting a private validator to its own sentry nodes MAY encapsulate
that link inside a **WireGuard tunnel configured with a rotating 256-bit
`PresharedKey` (NoisePSK / ChaCha20-Poly1305)**. Mixing a 256-bit symmetric PSK
into the responder's handshake message and Noise key schedule protects session
confidentiality and post-handshake traffic against a quantum adversary capable
of breaking Curve25519. *Protocol accuracy note:* in the WireGuard protocol, the
PSK is mixed into the **responder's** handshake message rather than
authenticating the initiator's initial handshake packet, so a WireGuard PSK
protects session secrecy and responder authentication rather than blocking
unauthenticated initiation/probing packets at the first packet; pair it with
network-level allowlists/firewalls and per-peer authentication.

#### 8.2 Future optional P2P peer-identity evolution (non-blocking for `IIP-66` baseline)

`go-p2p v0.3.9` and `v0.3.10` do **not** implement a custom `/iotex-pqtls/1.0.0`
protocol, RFC 9266 exporter-bound mutual PQ authentication, or on-chain
`PEER_CERT` lifecycles, and **none of those mechanisms is required for `IIP-66`
Stage A, B, or C baseline activation**. Consistent with `IIP-63`:

- **Primary path:** IoTeX will track and adopt upstream `libp2p` post-quantum
  peer-identity standards as they mature so IoTeX nodes stay interoperable with
  standard `go-libp2p` tooling.
- **Optional future companion spec:** If IoTeX later specifies a custom
  validator-mesh mutual PQ identity protocol (e.g., `/iotex-pqtls/1.0.0` over
  RFC 9266 `ExportKeyingMaterial` bound to `effectiveSubRoot`, `PEER_CERT`
  `-v2`, or dedicated `signerRole = 0x03` P2P XMSS subtrees with initiator-first
  verification, per-peer dial backoff, leaf budgets, and `<= 1`-epoch
  exporter-PSK re-auth), it MUST be published and audited as a separate
  companion transport specification without delaying `IIP-66` consensus
  activation.

The release must test full nodes, sentries and relays as well as the direct
validator mesh under the shipped `go-p2p` hybrid TLS configuration.

### 9. Parameters, gas, and resource accounting

All durations below use IoTeX Mainnet's authoritative **2.5-second nominal block
time** (`1,440` blocks/epoch = `1` hour; `34,560` blocks/day; `483,840`
blocks = `14` days; `12,614,400` blocks = `365` days).

| Parameter | ParamsV1 |
|---|---|
| `G_BASE` | 10,000 |
| `G_BYTE` | 100 per byte (`BindCandidateGuard` and admin `GuardedCandidateOp` `ops 1–6, 8–11`) |
| `G_SLH_VERIFY` | 150,000 per required SLH verification, subject to pre-activation full-handler calibration |
| `G_CHECKPOINT_BYTE` | 16 per byte (`PUBLISH_SUBTREE_CERT` `op = 7`, `SubmitEpochCheckpoint`, `EmergencyElectionFreeze`, `LiftElectionFreeze`; EIP-2028 calldata equivalence) |
| `MAX_QCAND_SIZE` | 65,536 bytes (`GuardedCandidateOp` / `BindCandidateGuard`) |
| `MAX_CHECKPOINT_TX_SIZE` | 400,000 bytes (`SubmitEpochCheckpoint`, `EmergencyElectionFreeze`, `LiftElectionFreeze`) |
| `MAX_QCAND_VERIFICATIONS_PER_BLOCK` | 32 action verifications |
| `MAX_INLINE_CERTS_PER_BLOCK` | 24 distinct new certificates |
| `MAX_UNREGISTERED_INLINE_CERTS_PER_CANDIDATE_EPOCH` | 2 unregistered inline certificates per `(candidateID, epoch)` (gossip and local cache admission policy only; never consensus validity, §4.1) |
| `MAX_CHECKPOINTS_PER_BLOCK` | 1, with at most 24 signatures (`SubmitEpochCheckpoint`) |
| `MAX_FREEZE_ACTIONS_PER_BLOCK` | 1, with at most 24 signatures (`EmergencyElectionFreeze` / `LiftElectionFreeze`) |
| `QCON_RANK_WINDOW_SLACK` (`K`) | 12 (vote-ranked top `36 + 12 = 48` eligibility window, §1) |
| `MIN_GUARDED_VOTE_BPS` | 6,700 bps (`67.00%` of active top-36 vote weight in `IIP-65` Asset Shelter guarded buckets / protected self-stake at Stage C `H_sched`, §1) |
| `MAX_SUBTREE_EPOCHS` | 8 (`8` hours = `11,520` blocks) |
| `MAX_SUBTREE_SEQ_STEP` | 65,536 (`2^16`) |
| `CHECKPOINT_FALLBACK_DELAY` | 720 blocks (`30` minutes after `H_e + 2`) |
| `MAX_EMERGENCY_FREEZE_BLOCKS` | 483,840 blocks (`336` epochs = `14` days at 2.5 s/block) |
| `FREEZE_COOLDOWN` | 34,560 blocks (`24` epochs = `1` day of unfrozen polls at 2.5 s/block; §6.2) |
| `FINALITY_RETENTION_EPOCHS` | 720 (`30` days = `1,036,800` blocks) |
| `QCON_MAX_DEADLINE_WINDOW` | 100,800 blocks (`70` epochs = `70` hours ≈ `2.92` days at 2.5 s/block) |

**Intrinsic gas and bulk certificate reachability against the `25,000,000` block gas limit.**
- For `BindCandidateGuard` and admin `GuardedCandidateOp` (`ops 1–6, 8–11`):
  `gas = G_BASE + G_BYTE * size + k * G_SLH_VERIFY`.
- For `GuardedCandidateOp` `op = 7` (`PUBLISH_SUBTREE_CERT`), which carries a
  16,334-byte consensus `SubtreeCert` witness (and is mandatory in
  `BlockBody.Actions` for first-use inline certificates, §4.1):
  `gas = G_BASE + G_CHECKPOINT_BYTE * size + k * G_SLH_VERIFY` (`k = 1`,
  `~421,760` gas for a `~16,360`-byte canonical `op = 7` payload). Under
  `G_BYTE = 100`, 17 `op = 7` actions would consume `> 30.48M` gas and exceed
  IoTeX's `25,000,000` block gas limit; using `G_CHECKPOINT_BYTE = 16` ensures
  that even a worst-case recovery/unlock block registering all
  `MAX_INLINE_CERTS_PER_BLOCK = 24` first-use certificates consumes only
  `~10.12M` gas (`~7.17M` for 17 certificates), remaining fully gas-reachable
  inside a `25,000,000`-gas block alongside normal traffic. In steady-state
  operation, delegates SHOULD stagger pre-publication across the 8-epoch
  validity window (`startEpoch ∈ {currentEpoch, currentEpoch + 1}`) so typical
  blocks carry `0–2` `op = 7` actions.
- `size` is the exact length of the canonical protobuf action, including all
  signatures and nested messages, excluding the `ActionCore`/envelope and ABI
  wrapper. Canonical encoding (§2) makes this independent of encoder choice.
  Each scalar costs its minimal tag varint plus its minimal value varint, and
  each present length-delimited field costs tag varint plus length varint plus
  content; omit defaults. Check size and arithmetic overflow before verification
  (`size <= MAX_QCAND_SIZE`).
- For 17-to-24 committee multi-signature actions — `SubmitEpochCheckpoint`
  (`ActionCore = 63`), `EmergencyElectionFreeze` (`ActionCore = 64`), and
  `LiftElectionFreeze` (`ActionCore = 78`) — enforce
  `size <= MAX_CHECKPOINT_TX_SIZE` (`400,000` bytes) and charge:
  `gas = G_BASE + G_CHECKPOINT_BYTE * size + k * G_SLH_VERIFY`
  (`17 <= k <= 24` SLH verifications, `~9.85M` gas at `24` signers, fitting
  comfortably within IoTeX's `25,000,000` block gas limit).

`k` is determined structurally: `BIND` (and Stage C `CandidateRegister`) has one
root verification, `+1` if a sub-root is present, and `+1` if
`endorserConsentSig` is present (at `>= QConEndorsedConsentHeight`);
**`PUBLISH_SUBTREE_CERT` (`op = 7`) has `k = 1`** (certificate issuer signature
alone, with no cold-root `CAND_CALL` verification); ordinary single-sig guarded
ops (`1, 2 without newRootGuard, 3 without endorserConsentSig, 4, 5, 6 with empty sub-root, 9, 10, 11 clearing both backups`)
have `k = 1`; transfer with `newRootGuard` (`+1` if replacement sub-root supplied),
rotation (`+1` if replacement sub-root supplied), non-empty sub-root installation
(`op = 6`), and `ACTIVATE_SELF_STAKE` with `endorserConsentSig` each have `k = 2`
(or `k = 3` when atomically replacing both root and sub-root); and
`SET_BACKUP_KEYS` (`op = 11`) has `k = 1 + (1 if backupRootPK != empty) + (1 if backupSubRootPK != empty)`
(`k ∈ {1, 2, 3}`). Charge these costs even for failed signatures or early
deterministic failures. Count the structural `k` for every included
`BindCandidateGuard` / `GuardedCandidateOp` (and Stage C `CandidateRegister`),
successful or not, against `MAX_QCAND_VERIFICATIONS_PER_BLOCK` (`32`), while
`SubmitEpochCheckpoint` and `EmergencyElectionFreeze` / `LiftElectionFreeze`
each enforce their own `<= 24`-signer and `1`-per-block caps
(`MAX_CHECKPOINTS_PER_BLOCK = 1`, `MAX_FREEZE_ACTIONS_PER_BLOCK = 1`).
Exceeding block bounds invalidates the block. Cache hits do not discount
consensus resource accounting. Across `BindCandidateGuard`/`GuardedCandidateOp`
(`32`) + `inlineCerts` (`24`) + `SubmitEpochCheckpoint` (`24`) +
`EmergencyElectionFreeze`/`LiftElectionFreeze` (`24`), the structural ceiling is
**`104` SLH verifications per block** (`80` in steady-state blocks without an
emergency freeze/lift action), all gas-reachable under the `25,000,000` block
gas limit. P2P processing additionally enforces independent rate limiting (§8).

Calibration MUST follow `IIP-65 §8`: full handler timing including decoding,
state reads, transcript reconstruction, all required verifications and writes,
on native amd64 with and without SHA extensions and native arm64. Publish
hardware, compiler, library, samples and tails; calibrate before assigning fork
heights and reconsider gas whenever the block gas limit changes. Mempools SHOULD
preverify after cheap sender balance/nonce checks and discard stale copies;
this does not remove includable failed-signature actions from consensus.

**Exact storage & network accounting.** The following tables count fixed witness
payloads, not protobuf containers, transaction bodies, database indices,
classical Stage B witnesses, or gossip duplication. A year means 365 days at
2.5-second blocks; an epoch is 1,440 blocks (`1` hour). There is one mint
signature per block in addition to its commit signers.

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
- **Steady-state BFT votes (Stage C pure PQ):** 24 validators × 3 consensus
  rounds (`PROPOSAL_VOTE`, `LOCK_VOTE`, `COMMIT_VOTE`) = `72` votes/block ×
  `1,708 B` (`EndorsementV2`) = **`122,976 B` (`~123 KB`) per block**, or
  **`49,190.4 B/s` (`~49.2 KB/s`) per node** before gossip fanout/deduplication
  and protobuf framing.
- **Steady-state BFT votes (Stage B dual `ECDSA ∧ XMSS`):** Each classical
  `Endorsement` adds a 65-byte uncompressed secp256k1 public key, a 65-byte
  signature, and protobuf/timestamp metadata (`~150 B` total per vote, NOT a
  doubling of the PQ witness). Across `72` votes/block, Stage B adds
  `~10,800 B/block`, yielding **`~133,776 B` (`~134 KB`) per block**, or
  **`~53.5 KB/s` per node** before gossip fanout/deduplication and header
  overhead.
- **Worst-case `BlockProposal`:** carrying 24 inline `SubtreeCert`s
  (`24 × 16,334 = 392,016 B`), 1 full 24-signer `EpochFinalityCheckpoint`
  (`390,164 B`), and 1 full 24-signer `ProofOfLock` (`24 × 1,708 = 40,992 B`)
  adds **`823,172 B` (`~0.82 MB`)** of witness payload (plus block
  transactions), well under the `12 MB` libp2p pubsub frame limit. Delivering
  and verifying full `0.82 MB` proposals within Wake's `800 ms`
  `AcceptBlockTTL` over multi-region validator meshes is an explicit Stage B
  release gate (§11).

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

**Exact SP 800-208 XMSS compression counts and preliminary benchmarks.**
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

*Preliminary / unverified pre-audit measurements (informative only; NOT release
evidence until reproducible code commits, configurations, and logs are published
under §11):*
- Analytical SHA-NI / ARMv8 SHA2 tree-generation bound (`h = 16`) at
  `30–70 ns`/compression is `~8.5–20 s` (1 core) and `~0.5–1.2 s` (16 cores).
  Preliminary local Go microbenchmarks (`pkg/pqcrypto/xmss` on Apple M3 Ultra
  ARMv8 SHA2) reported `12.64 s` (1 core), `0.827 s` (16 cores), and `0.614 s`
  (28 cores) for `h = 16` tree generation, `0.200 ms` single-core XMSS signing,
  `0.111 ms` single-core XMSS verification, and `0.311 ms` 16-core parallel
  24-vote verification. Because standby trees build in the background starting
  at `leafIndex == 60,000` (each epoch consumes `~4,380` leaves, so one tree
  covers `~15` epochs against a `<= 8`-epoch certificate window), steady-state
  rotation aims for `0 ms` on the BFT critical path.
- An internal preliminary 24-validator, 4-region prototype rehearsal exercised
  Stage A/B/C transitions and `SIGKILL` recovery; full reproducible benchmark
  and multi-region rehearsal artifacts (commits, hardware specs, configs, p99/p99.9
  logs) on both `amd64` (with/without SHA-NI) and `arm64` remain mandatory
  pre-activation release gates (§11).

### 10. Events, API, and compatibility

Emit `CandidateGuardChanged` only after a successful atomic transition, with
indexed `candidateID` and effective root key ID
(`SHA-256(uint32(rootAlgID)||rootPubKey)`), and data containing `op`, consumed
`(rootGeneration, subRootGeneration, nonce)`, resulting
`(rootGeneration, subRootGeneration, nonce)` (`nonce` unchanged for `op = 7`),
execution-time owner, resulting owner, and actual sponsor. `BIND` and Stage C
`CandidateRegister` use op zero and their owner sender. Emit
`EpochCheckpointSubmitted` on `SubmitEpochCheckpoint`, `ElectionFreezeTriggered`
on `EmergencyElectionFreeze`, and `ElectionFreezeLifted` on `LiftElectionFreeze`.
The integration MUST publish the exact append-only log schemas before
activation. Queries by immutable candidate ID return the canonical guard,
certificate, election-freeze, endorser-consent, per-epoch `SMT-256` root, and
checkpoint records with the state height used. An absent guard is represented as
an empty record with zero counters; never synthesize a record from a mutable
owner lookup.

Legacy blocks and actions replay with their original fork rules. Existing
candidate BLS proto/state fields are retained even after their requirements are
retired. New protobuf oneofs and header/proposal/footer fields are appended, not
reused. No `BlockHeaderCore` field is repurposed. Block-header public-key
dispatch, Stage C unsigned deterministic system actions (`GrantReward`,
`PutPollResult`, `ScheduleCandidateDeactivation` resolved via
`EpochCommitteeRecord`), pruned-header API support, and **`COINBASE`
producer-address resolution** (`member.rewardAddr` if `rewardAddressUpdated`,
else `member.operatorAddr` via `EpochCommitteeRecord`, differing from legacy
`CandidateRewardAddress`'s `Owner` fallback when `!RewardAddressUpdated`) are
coordinated compatibility changes at the new gates (`QConDualHeight` /
`QConPureHeight`). Voter bucket guards (`IIP-65` Asset Shelter) retain their
independent scope and authorization.

### 11. Required vectors and activation gates

The implementation release MUST publish and pass:

* Positive and negative FIPS 205 and XMSS known-answer tests; all transcript
  bytes, context lengths (all `9` active/gated `ParamsV1` contexts in §7),
  domains, `SMT-256` empty-subtree constants (`emptyHash[0..256]`) and
  `SMTProof` vectors, and ABI selectors (including `guardedCandidateRelease`
  `0x670c46df` and `guardedCandidateSetBackupKeys` `0x471f6d03`); malformed,
  duplicate, unknown-field and non-minimal protobuf/ABI tests; cross-network,
  wrong-owner, stale nonce, anchor-fork, `QCON_MAX_DEADLINE_WINDOW`, sponsor
  and acceptance-splicing failures.
* Every operation (`ops 1–11`) and legacy escape hatch, including:
  - ownership transfer of a legacy empty-`Identifier` candidate;
  - **mandatory P0-66.1 custody-stranding regression suite:** (a) Guard candidate
    with candidate-owned self-stake → reject `TRANSFER_OWNERSHIP` (`op = 2`)
    with `migrateSelfStakeOnTransfer == false` (`ErrGuardScope`); (b) Guard →
    `TRANSFER_OWNERSHIP` with `migrateSelfStakeOnTransfer == true` atomically
    migrating the departing owner's bucket to an independent `IIP-65` Asset
    Shelter `BucketGuard` → original bucket owner completes full unstake and
    withdraw lifecycle; (c) negative test rejecting both `op = 2` transfer
    migration and `op = 10` `MIGRATE_TO_BUCKET_GUARD` when `effectiveRoot.algID`
    (e.g., `0x0022`) is not yet admitted by `IIP-65` (`ErrGuardScope`);
  - both deactivation phases, issuer-only `PUBLISH_SUBTREE_CERT` (`op = 7`,
    `k = 1`, `G_CHECKPOINT_BYTE = 16`, no cold-root `CAND_CALL` or `guard.nonce`
    increment, advancing per-generation `highestSubtreeSeq`, including **intra-block
    conflict tests** covering duplicate `certID` idempotence, duplicate
    `xmssPubKey` rejection, non-ascending `subtreeSeq` rejection, **routine
    mid-epoch rotation + validator restart publishing a fresh active-epoch cert
    via `op = 7` alongside a staged `epoch + 1` cert**, and 24-certificate
    single-block gas reachability `< 25M` gas);
  - `SET_BACKUP_KEYS` (`op = 11`) with distinct backup-anchor PoPs, standby
    `op = 7` certificates remaining unusable until a Mainnet hard fork retires
    the primary anchor at an epoch boundary or versioned-snapshot fork block
    (§2, §6.1), and backup-key promotion clearing the backup slot without
    self-collision;
  - candidate-owned retired `OpReleaseSelfStake` (`0..3`); third-party endorsed
    self-stake strictly rejecting `endorserConsentSig` prior to
    `QConEndorsedConsentHeight` (`max(QSBHeight, QConGuardHeight)`) AND
    rejecting `ENDORSER_CONSENT` when the target `IIP-65` bucket has an active
    co-signer (`blockHeight < coSignerExpiryHeight`), preserving ECDSA
    `IntentToRevoke`/`Revoke` on unguarded buckets while enforcing `IIP-65`
    `GuardedBucketOp` `ops 7–8` on guarded buckets;
  - Stage C `CandidateRegister` atomic guard binding, Stage C unsigned
    deterministic system actions (`GrantReward`, `PutPollResult`,
    `ScheduleCandidateDeactivation` when `Header.PublicKey() == nil`),
    `ScheduleCandidateDeactivation` protocol grant, direct mutation paths,
    contract internal calls, routing-slot writes, and snapshot rollback on both
    `stateDB` and `Erigon` backends.
* `A` mints / `B` re-proposes a locked unmodified block; distinct mint/round
  hashes, `SlashableDoubleMintProof` catching two `HEADER_MINT` signatures for
  the same `(candidateID, height, round)` with identical `HashHeaderCore()` but
  different `(certID, leafIndex)` / `HashBlock()`, Stage B `ECDSA ∧ XMSS`
  pairing/stripping failures, strict `round == RoundInfo(height, timestampNano)`
  and deterministic per-kind timestamp enforcement, rejection of
  `NIL_DOCUMENT_HASH` on `LOCK_VOTE`, fail-fast `ROUND_PROPOSAL` cert verification
  order, non-canonical PoL rejection, mixed proposal/commit proof semantics,
  `BlockHeader` fields `4/5` dispatch, `COINBASE`, rewards and productivity
  identity across ownership changes.
* Restart Mode (i) (`tip + 1 == MaxHeight` intact journal + lock recovery with
  idempotent retransmission `<= MaxRound` and fresh signing only for
  `r > max(journal.MaxRound, currentRound) + _abstainRounds`, `tip + 1`
  abstention when `journal.MaxHeight <= tip`, and defense-in-depth committed
  header/footer scan failing closed into Mode ii), Mode (ii) journal-less
  abstention to normative horizon **`e_resume = max(e_obs, EpochNum(tip_sync)) + 2`**
  (explicitly testing boundary `tip_sync == H_e` skipping epoch `e + 1`, `<= 7`
  abstainers without `3*(n-len(mine)) > 2*n` waiver), Mode (iii) deterministic
  coordinated hard-fork recovery from fork-pinned `(H_stall, Hash(H_stall), resumeHeight, minResumeRound, expectedLockedBlockHash)`
  proving zero dependence on operator-local files or local wall-clock time, tree
  exhaustion, background expiry rotation, sequential `(subRootGeneration, subtreeSeq)`
  ordering with `MAX_SUBTREE_SEQ_STEP = 65,536`, `SET_CONSENSUS_SUBROOT`
  non-empty epoch-boundary cutover vs. immediate empty-key revocation
  (**including revoke-then-install in the same epoch proving `revokedSubRootEpoch`
  never resurrects the revoked epoch-start sub-root**) and `2^64-1` sequence
  reset, zero-downtime `ROTATE_ROOT` / `TRANSFER_OWNERSHIP` incrementing
  `rootGeneration` without touching `subRootGeneration`, VM cloning, leaf reuse,
  and cross-certificate double voting.
* Non-stateful `BlockFooter` & non-consensus `ConsensusCursor` tests proving two
  validators holding different valid `H-1` 17-of-24 `COMMIT` subsets or different
  local `ConsensusCursor` watermarks compute identical `op = 7` receipts, inline
  cert validity, and `DeltaStateDigest` at `H`; mandatory `op = 7` body-action
  registration for first-use inline certs; deterministic `H_e^-` `_epochSMTRoot`
  persistence at `H_e` (proving `_epochSMTRoot[e]` is excluded from `R_e` and
  included in `R_{e+1}`) and `nextEpochCommitteeRoot == SHA-256(canonical_proto(EpochCommitteeRecord(e + 1)))`
  validation in `SubmitEpochCheckpoint`; `SMT-256` backend equivalence (`stateDB`
  vs `Erigon` across logical export seeding & per-block `WorkingSet` writes)
  with canonical fixtures and measured per-block update costs; non-blocking
  `e+2` continuation when `epoch e` checkpoint is missing, plus `e+1`+
  `FallbackEpochCheckpoint` after `720` blocks; refusal to prune before
  finality; archival replay and authenticated pruned bootstrap.
* Bounded top `NumCandidateDelegates + K` (`36 + K`, `K <= 12`) rank-window
  readiness filter proving low-stake ready Sybils outside top `48` never enter
  the committee (leaving unready incumbent slots empty), activation gate
  deterministic postponement when `< 24` ready seats exist in the window at
  `H_sched` (or when Stage C guarded top-36 voting power is below
  `MIN_GUARDED_VOTE_BPS = 6700`), degraded committee (`17..24` active seats,
  fixed quorum `17`, immutable 24-slot `validatorSetHash` with epoch-boundary
  routine rotation and fork-installed anchor replacement), and complete
  **`EmergencyElectionFreeze` projection suite** (`PollCalcHeight(e)` /
  `EpochBoundaryHeight(e)` snapshot validation, `freezeNonce` replay rejection,
  active-freeze extension preserving `triggerHeight`/`preTriggerPollHeight`,
  cross-episode `cumulativeFrozenBlocks` and `lastFreezeEndHeight` inheritance
  within `FREEZE_COOLDOWN`, 17-cold-root escalation beyond
  `MAX_EMERGENCY_FREEZE_BLOCKS`, every row of the §6.2 Frozen Election
  Projection Table — buckets created/topped-up/transferred/newly guarded in
  `(S, T]`, active-guard `len(publicKey) > 0 && firstBoundHeight > 0 && firstBoundHeight <= S`
  excluding cleared `IIP-65` tombstones, `CHANGE_CANDIDATE` targeting `c_new ∉ C_S`
  deterministically rejected with `ErrElectionFrozen` (`241`), pre-snapshot PQ
  weight capped at `min(projWeight_S, liveVoteWeight)`, unguarded/post-`S`
  mutations ignored, unconsented third-party endorser live exit preserved while
  frozen election eligibility stays anchored at `S`, contract-staking votes
  frozen at `S`, and live QCon readiness filtering — plus 17-signer
  `LiftElectionFreeze`).
* Full-handler gas, synchronous **`eManagerDB` pre-sign journal `fsync`
  tail-latency gate** (measured under concurrent block/state I/O on target NVMe
  validator storage, requiring `p99.9 < 25 ms` and `p99.99 < 80 ms` so 3
  per-block durable pre-sign reservations fit cleanly within Wake's `450 ms`
  `AcceptLockEndorsementTTL` and `CommitTTL`), and reproducible full-node timing
  benchmarks (`amd64` with/without SHA-NI and `arm64`, including worst-case
  `0.82 MB` proposal propagation within `800 ms` `AcceptBlockTTL`, `SMT-256`
  block update timings, and `<= 104` SLH-DSA per-block verification ceiling),
  DoS ceilings with failing actions and cache misses, shipped `go-p2p` hybrid
  TLS (`X25519MLKEM768` curve inspection + downgrade rejection, `DisableNoise`,
  inbound unicast quotas, and `<= 2` unregistered inline certs per
  candidate/epoch enforced strictly as gossip/cache admission policy), and an
  external cryptographic and consensus review.

Before assigning activation heights, publish the confirmed `iotex-proto`
allocations, storage tags and Erigon object indices, pinned IIP-59 contract
bindings, deterministic evidence/penalty integration, `SMT-256` export manifest,
and all reproducible benchmark results. These are explicit release gates; a
prose update and an arithmetic script alone do not establish that a new
consensus protocol is safe to activate.

## Rationale

A cold root separates asset/control authority from the online consensus host.
Mandatory sub-root PoP makes committee eligibility depend on possession of a
usable key. Emergency root-issued certificates remain possible without requiring
the cold key to sign every epoch checkpoint or restart certificate, while
preserving `consensusSubRootPK` on routine root rotation eliminates mid-epoch
validator downtime.

Separating candidate-owned self-stake (`OpReleaseSelfStake`, with atomic
non-stranding migration on `TRANSFER_OWNERSHIP`) from third-party endorsed
buckets (preserving unconsented endorser exit rights until an explicit future
`QConEndorsedConsentHeight` API activates) protects delegate self-stake without
ever trapping departing owners or confiscating third-party principal. Keeping
`BlockFooter` `COMMIT` quorums out of consensus state (`DeltaStateDigest`)
eliminates footer-subset non-determinism across validators and syncing peers,
while `SubmitEpochCheckpoint` and `PUBLISH_SUBTREE_CERT` keep on-chain state
100% action-deterministic.

XMSS makes frequent messages smaller while SLH-DSA supplies stateless key
certification, epoch checkpoints, and emergency election freezes. Keeping
epoch-start snapshots immutable (taking routine sub-root rotations at the next
epoch boundary and core anchor retirements at hard forks) eliminates mid-epoch
snapshot contradictions. Bounding automatic recovery to intact journals and
minor (`<= 7`) journal loss while failing closed to a coordinated hard fork on
severe correlated amnesia (`>= 8`) reflects `IIP-63` Law II: safety takes
precedence over liveness whenever quorum intersection cannot be proved under
an active Byzantine adversary.

## Security Considerations

Bind before owner-key compromise. After binding, loss of the cold root has no
ECDSA escape hatch. Following a sudden classical break, unmigrated ECDSA stake
remains exposed; `EmergencyElectionFreeze` gives an uncompromised 17/24
committee a single-block circuit breaker against post-break election capture
(bounded by `freezeNonce`, immutable `triggerHeight`/`preTriggerPollHeight`,
immutable `firstBoundHeight <= S`, cross-episode `FREEZE_COOLDOWN` cumulative
accounting with a 17-cold-root cap beyond `MAX_EMERGENCY_FREEZE_BLOCKS`, an
explicit Frozen Election Projection Table, and `LiftElectionFreeze`) while a
coordinated Mainnet emergency remediation hard fork or governed recovery is
prepared. Timely quorum execution is still
required before an attacker captures a subsequent poll, and freezing weights
does not preserve liveness if active QCon-ready seats drop below 17.

An online sub-root compromise permits consensus forgery and `subtreeSeq`
exhaustion inside the compromised `subRootGeneration` until revoked via
empty-key `SET_CONSENSUS_SUBROOT` (immediate revocation at `H + 1`, trading up
to one epoch of single-seat availability for immutable epoch snapshots);
`subRootGeneration` reset bounds sequence exhaustion, and sub-roots never
confer candidate-management grants. Core hash anchors are governed solely by
audited Mainnet hard forks (`IIP-63` Law II); optional pre-authorized backup
anchors (`SET_BACKUP_KEYS` `op = 11` and standby `op = 7` certificates) prepare
delegates for a future anchor-retirement fork, though actual zero-downtime
cutover requires at least 17 delegates to configure them beforehand.

A compromised or cloned XMSS signer or a storage-snapshot rollback of
uncommitted `tip + 1` votes/locks can equivocate across trees: committed-history
scanning catches already-committed post-snapshot activity only and cannot
detect rolled-back uncommitted locks, so operators MUST enforce non-snapshotted
durable `eManagerDB` storage and prevent active-active clones operationally.
Validator cold-root `SLH-DSA` keys MUST be generated with at least 256-bit
entropy using standard unpruned `FIPS 205` implementations—operators MUST NOT
share a seed between a pruned-hypertree signer and a standard signer (which
reuses top-layer `WOTS+` keys across distinct child subtree roots and enables
tree-grafting forgery against both public keys)—and offline/hardware signers
SHOULD make best-effort attempts to zeroize temporary secret workspace buffers
(noting that managed runtimes and third-party libraries cannot guarantee
elimination of all stack or internal copies) and MUST verify the cold-root
public-key fingerprint on screen prior to signing `BindCandidateGuard` or
sub-root certificates (complementing `ErrDuplicateCandidatePQKey` against
placeholder key reuse).
Immediate local blacklisting limits further leaf reuse, and strict unique
`(height, round, msgKind, timestampNano)` plus `SlashableDoubleMintProof`
prevents double-vote and identical-core double-mint evasion. Severe correlated
journal amnesia (`>= 8` amnesiac validators) intentionally fails closed to a
coordinated hard fork rather than risking Byzantine safety violation.

At the P2P layer, IoTeX's shipped `go-p2p` hybrid TLS (`X25519MLKEM768` +
opt-in `DisableNoise` + inbound unicast quotas) protects transport key exchange
against harvest-now-decrypt-later attacks, while consensus authenticity relies
on `IIP-66`'s pure-hash `XMSS`/`SLH-DSA` layer until upstream `libp2p` PQ
peer-identity standards or a separate companion transport specification mature.
Pruning trades independent historical replay for authenticated checkpoints and
retained `SMT-256` state proofs; archival nodes remain necessary.

## Informative Rollout Notes

*(Non-normative planning guidance aligned with `IIP-63`; calendar targets do not
alter consensus rules or fork-height prerequisites in §1.)*

Under the `IIP-63` **Two-Track Architecture (Mainnet Linear Path + `BunkerNet`
Parallel Sidecar)**:

1. **Mainnet Track 1 — Base Hardening (No Fork):** Shipped `go-p2p` (`v0.3.9` /
   `v0.3.10`) hybrid PQ TLS (`X25519MLKEM768`) with opt-in `DisableNoise` and
   inbound unicast quotas, plus offline hash-based signing tooling.
2. **Mainnet Track 2 — Asset Shelter (`IIP-65`):** Standalone voluntary
   hash-based staking bucket guards on Mainnet (`QSBHeight`), audited and
   rehearsed on Canary Testnet (`ChainID = 2` / `EVM ChainID = 4690`).
3. **Mainnet Track 3 — PQAI Consensus (`IIP-66`):** Staged audited Mainnet
   hard forks rehearsed on Canary Testnet:
   - **Stage A (`QConGuardHeight`):** Standalone candidate guards, `ops 1–11`,
     and `IIP-59` locked routing.
   - **Stage B (`QConDualHeight`):** Dual `ECDSA ∧ XMSS` consensus, incremental
     `SMT-256` epoch checkpoints, immutable 24-slot epoch-start snapshots, and
     `EmergencyElectionFreeze` / `LiftElectionFreeze` once `>= 24` ready active
     seats (recommended `>= 28–36`) exist in the top `36 + K` window and §11
     calibration gates pass.
   - **Stage C (`QConPureHeight`):** Pure hash-based consensus retiring
     classical header/vote signatures and BLS registration once `>= 24` ready
     active seats and the normative **`MIN_GUARDED_VOTE_BPS` (`>= 6700` bps of
     active top-36 vote weight sheltered in active `IIP-65` `_bucketGuard`
     records and `IIP-66` `protectedSelfStakeBuckets`)** readiness gate (§1)
     are verified on-chain.
4. **Mainnet Track 4 — PQAI Accounts & Legacy Sunset (`IIP-64`):** Same-`0x` PQ
   accounts, verifier interface, and governance-gated legacy retirement.
5. **Parallel Sidecar — `BunkerNet` (`IIP-67`, `ChainID = 3` / `EVM ChainID = 4691`):**
   Runs continuously alongside Mainnet as an independent, zero-value
   experimental PQAI testnet. Mainnet `IIP-66` has **zero runtime dependency**
   on `BunkerNet`; any cryptographic primitive validated on `BunkerNet` enters
   Mainnet only through independent audit, Canary Testnet rehearsal, and an
   explicit Mainnet hard fork (`IIP-63`).

Any stage whose §1 prerequisites or §11 verification/benchmark gates remain
incomplete MUST defer activation rather than weakening security boundaries.

## Implementation Status

This specification is **Draft** and does not claim that Stage A, B, or C
consensus rules are active on IoTeX Mainnet.

| Component / Repository | Inspected Baseline & Status |
|---|---|
| `iotexproject/iotex-core` | Public `v2.5.2` / Zanzibar baseline (`cf4bdf2aa810623532b6e3c9e8f03bbdc488f415`): registers `Candidate.BLSPubKey` under `IIP-52` Part 1; headers, footers, and votes still use 65-byte secp256k1 signatures. Unmerged BLS consensus PRs (`#4843`, `#4851`, `#4857`) are permanently superseded by `IIP-66`. Prototype `IIP-66` changes remain pre-audit development work. |
| `iotexproject/iotex-proto` | Additive `IIP-65` Stage 1 actions shipped in `v0.6.14`; `IIP-66` candidate/checkpoint fields prototyped on branch `pqai` (`e2cdc50`) and require pre-activation alignment for `BlockProposal` fields `7–9`, `BlockFooter.inlineCerts`, `EmergencyElectionFreeze`, `LiftElectionFreeze`, and `GuardedCandidateOp.migrateSelfStakeOnTransfer`. |
| `iotexproject/go-p2p` | **Shipped (`v0.3.9` / `v0.3.10`):** `go-libp2p v0.52`, Go 1.26 standard `/tls/1.0.0` with `X25519MLKEM768` hybrid key exchange, opt-in `DisableNoise`, and inbound unicast quotas. **Not shipped (and not required for `IIP-66` baseline):** custom `/iotex-pqtls/1.0.0`, RFC 9266 exporter auth, or `PEER_CERT` lifecycles (§8). |

## Revision History

**Draft 7 (2026-12-16)** aligns `IIP-66` 100% with the `IIP-63` PQAI Security
Charter and resolves all P0 and P1 review findings:
- **Custody non-stranding (`P0-66.1`, `65-P0-4`):** Forbids `TRANSFER_OWNERSHIP`
  (`op = 2`) while candidate-owned protected self-stake remains attached unless
  previously released via `op = 10` or atomically migrated
  (`migrateSelfStakeOnTransfer = true`) into an independent `IIP-65` Asset
  Shelter `BucketGuard` controlled by the departing owner; requires explicit
  `IIP-65` algorithm admission checks on both `op = 2` transfer migration and
  `op = 10` `MIGRATE_TO_BUCKET_GUARD`.
- **Restart fault model & determinism (`P0-66.2`):** Adds an explicit 5-class
  fault model table; removes the invalid claim that 8 intact journals tolerate
  `f = 7` Byzantine participants and the false claim that committed-history
  scanning detects uncommitted `tip + 1` lock rollbacks; retires
  `--qcon-resume-cert` / uncoordinated `ResumeHorizonCertificate` in favor of a
  consensus-deterministic coordinated hard-fork recovery procedure (`IIP-63`
  Law II: safety over liveness; `ActionCore = 65` and `StakingNamespace = 25`
  reserved).
- **`EmergencyElectionFreeze` state projection (`P0-66.3`):** Reconciles
  IoTeX's actual `PollCalcHeight(e)` (`EpochStartHeight(e - 1) + EpochLength / 2`)
  with `EpochBoundaryHeight(e)` (`EpochStartHeight(e) - 1`), specifies a
  complete executable Frozen Election Projection Table (anchoring pre-snapshot
  PQ eligibility at `firstBoundHeight <= S`, capping weight at
  `min(projWeight_S, liveVoteWeight)`, preserving live unconsented endorser
  custody while freezing election accounting, and freezing contract-staking
  votes at `S`), and states honest quorum-timing limits.
- **Round-2 surgical P1 hardening:** Removed dangling `IIP-64 §6.2`
  emergency-hold dependency from Stage C and freeze-resume rules (relying on
  coordinated Mainnet emergency hard fork or explicit 17/24 PQ-quorum
  `LiftElectionFreeze`/`ResumeElections`); removed stale non-staking vault
  references from the 67% sheltered voting-weight gate; hardened journal-loss
  abstention to `e_resume = max(e_obs, e) + 2` (closing the `tip_sync = H_e`
  uncommitted `H_e + 1` lock window); added persistent `revokedSubRootEpoch` so
  revoke-then-install in the same epoch never resurrects a revoked epoch-start
  sub-root; allowed `op = 7` to accept both staged `epoch + 1` and active
  non-revoked frozen-epoch restart certificates via per-generation
  `prevSubRootGeneration`/`prevHighestSubtreeSeq` (preserving frozen-active
  state across repeated mid-epoch rotations); required active guard checks
  (`len(publicKey) > 0 && firstBoundHeight > 0 && firstBoundHeight <= S`) to
  exclude cleared `IIP-65` tombstones and standardized deterministic rejection
  with `ErrElectionFrozen` (`ReceiptStatus = 241`); and reconciled
  `IIP-65` active co-signer rejection on `ENDORSER_CONSENT`, guarded vs.
  unguarded endorsement revocation (`GuardedBucketOp` `ops 7–8`), and
  `QConEndorsedConsentHeight = max(QSBHeight, QConGuardHeight)`.
- **Immutable epoch-start snapshots (`Shared P0`):** Removes Mainnet runtime
  dependency on `BunkerNet` / dynamic anchor registries (`IIP-63` Law II hard-fork-only
  core anchors); makes routine non-empty sub-root rotations take effect at the
  next epoch boundary (`EpochStartHeight(e + 1)`), immediate empty-key
  revocation remove authority without mid-epoch substitution, and core anchor
  cutovers occur cleanly at epoch/fork boundaries installing a versioned
  snapshot.
- **P2P baseline & P1 hardening:** Accurately separates shipped `go-p2p`
  `v0.3.9`/`v0.3.10` hybrid TLS (`X25519MLKEM768`) from future optional PQ
  peer-identity evolution and corrects WireGuard PSK wording (§8); adds
  sequential intra-block `op = 7` conflict rules (§4.1), aligns `op = 7` to
  `G_CHECKPOINT_BYTE = 16` so 24 certificates fit under the `25M` block gas
  limit (§9), names the exact `H_e^-` `SMT-256` commitment phase and removes
  unverified SMT speed claims (§6), separates safety/liveness/backup-readiness
  assumptions (§1), corrects Stage B traffic math (`~53.5 KB/s`) and labels
  prototype benchmarks as preliminary (§9), anchors 2.5-second nominal blocks
  consistently, rewrites Simple Summary/Abstract cleanly, moves implementation
  commits to *Implementation Status*, and aligns *Informative Rollout Notes*
  with `IIP-63`'s Mainnet Linear Path + `BunkerNet` Parallel Sidecar.

**Draft 6 (2026-12-11)** added `highestSubtreeSeq`, standby backup
certificates, `FREEZE_COOLDOWN`, `MIN_GUARDED_VOTE_BPS` (`>= 6700` bps),
atomic backup-slot promotion, and unified allocation updates.

**Draft 5 (2026-12-11)** made certificate validity parent-state-only with
issuer-only `PUBLISH_SUBTREE_CERT` (`op = 7`), split `rootGeneration` from
`subRootGeneration`, added `SET_BACKUP_KEYS` (`op = 11`), bounded the top
`36 + K` rank window, added `LiftElectionFreeze`, persisted `_epochSMTRoot` at
`H_e`, and added `SlashableDoubleMintProof` and Stage C unsigned system actions.

**Draft 4 (2026-12-07)** added `EmergencyElectionFreeze`, `OpReleaseSelfStake`,
non-stateful `BlockFooter` finalization, degraded `17..24` committees,
non-blocking `e+2` checkpoint rules with `e+1`+ fallback co-signing, normative
incremental `SMT-256`, `(subRootGeneration, subtreeSeq)` ordering, and SP
800-208 XMSS compression math.

**Draft 3 (2026-12-04)** closed Roll-DPoS `NIL_DOCUMENT_HASH` timeout-vote and
`UNLOCK_QUORUM` gaps, added durable pre-sign reservations and crash-restart
fencing, aligned `HeaderSigV2` dispatch, and specified incremental `SMT-256`.

**Draft 2 (2026-12-03)** replaced mutable-owner guard indexing with immutable
candidate IDs, closed control-plane escape hatches, defined all operations and
acceptance transcripts, required sub-root PoP, split mint from round proposal,
delayed checkpoints, and corrected resource accounting. All undeployed Draft 1
transcripts and action schemas are superseded.

## Copyright

Copyright and related rights waived via
[CC0](https://creativecommons.org/publicdomain/zero/1.0/).
