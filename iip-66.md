```
IIP: 66
Title: Pure-Hash Post-Quantum Roll-DPoS Consensus and Validator Control Plane
Author: Raullen Chai (@raullenchai)
Discussions-to: https://github.com/iotexproject/iips/pull/94
Status: Draft
Type: Standards Track
Category: Core
Created: 2026-12-03
Updated: 2026-12-11
Requires: 52, 59, 61
Stage-Prerequisites: Stage A (QConGuardHeight, §§2-3): 52, 59, 61 plus IIP-64 algorithm ID constants and IIP-65 §4/§6 encoding & shared ReceiptStatus codes (zero runtime dependency on 0x640001, 0x64000B, or 0x670001); Stage B (QConDualHeight, §§4-9): Stage A plus IIP-67 §5.3 epoch-start snapshot contract (standalone ParamsV1 {0x0012, 0x0030} anchors when 0x670001 is not yet deployed); Stage C (QConPureHeight, §§1-10): Stage B plus live IIP-67 CipherRegistry (0x670001), IIP-64 §6.2 emergency-hold compatibility, and MIN_GUARDED_VOTE_BPS (>= 6700 bps) guarded top-36 voting power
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
preserved. Draft 4 through Draft 6 harden the specification by eliminating
non-deterministic footer and local-cursor consensus validity dependencies,
restricting the 2-unregistered-inline-cert cap strictly to gossip/cache admission
policy while tracking `highestSubtreeSeq` on-chain, authorizing
`PUBLISH_SUBTREE_CERT` (`op = 7`) by the certificate's own issuer signature
(including pre-published standby certificates signed by `backupSubRoot`/`backupRoot`)
without cold-root involvement, splitting `rootGeneration` from
`subRootGeneration`, adding pre-authorized backup-anchor machinery (`SET_BACKUP_KEYS`
`op = 11` with `H_q + 1` post-quarantine cutover across consensus, checkpoints,
and `validatorSetHash`), bounding QCon readiness within a vote-ranked top
`36 + K` window plus a Stage C `MIN_GUARDED_VOTE_BPS` guarded voting-power gate,
separating candidate-owned from third-party endorsed self-stake rules, hardening
`EmergencyElectionFreeze` (with `freezeNonce`, extension invariants,
cross-episode `FREEZE_COOLDOWN` cumulative cold-root cap, normative
`PollSnapshotHeight(e)`, immutable `firstBoundHeight`, and `LiftElectionFreeze`),
enforcing `>= 8` intact-journal lock re-proposal on `ResumeHorizonCertificate`
plus rolled-back journal fencing, aligning 24-slot `validatorSetHash` and
persisted `H_e` `SMT-256` roots, binding delegated PQ transport keys in
`PEER_CERT` (`-v2`) with initiator DoS/PSK hardening, defining Stage C unsigned
deterministic system actions and `SlashableDoubleMintProof`, and publishing exact
XMSS compression and benchmark gates. This specification does not claim that full
Draft 6 changes are already deployed on mainnet.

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
| A: `QConGuardHeight` | Enable candidate guards, guarded operations (`ops 1–11`, including issuer-authorized `PUBLISH_SUBTREE_CERT` `op = 7`, `OpReleaseSelfStake` `op = 10`, and `SET_BACKUP_KEYS` `op = 11`), subtree certificate registration, and the shared mutation layer. Classical consensus remains unchanged. **Prerequisites:** `IIP-64` algorithm IDs (`0x0012`, `0x0022`, `0x0030`, `0x0032`); `IIP-65` canonical protobuf/ABI rules (§4), shared `ReceiptStatus` codes (`216–221`), protocol-address exclusion set (§6), and `BucketGuard` checks for third-party endorsed buckets (§3.2). Zero runtime dependency on `0x640001`, `0x64000B`, or `IIP-67` `CipherRegistry` (`0x670001`) at Stage A unless already active on-chain. |
| B: `QConDualHeight` | Require strict `ECDSA ∧ XMSS` (**AND** logic, never `OR` or single-leg fallback) for headers, proposals, and votes. Enable deterministic `SubmitEpochCheckpoint` (`ActionCore = 63`), incremental `SMT-256` state commitments, `EmergencyElectionFreeze` (`ActionCore = 64`), `LiftElectionFreeze` (`ActionCore = 78`), `SubmitResumeHorizon` (`ActionCore = 65`), and `/iotex-pqtls/1.0.0` transport. Filter for QCon-ready candidates strictly within the vote-ranked top `NumCandidateDelegates + K` (`K <= 12`, e.g., top `48` under `ParamsV1`) in `Proposers` / `Delegates` (requiring active guard, non-empty PoP-verified `consensusSubRootPK`, and usable cert/anchor) in addition to existing `IIP-61` eligibility. **Prerequisites:** All Stage A prerequisites, plus `IIP-67` §5.3 epoch-start snapshot contract (installing `IoTeX-IIP66-EpochValidatorSet-v1` using each active slot's `effectiveSubRoot` and its `quarantineAuthAlgId` — any active `TIER_2_ANCHOR` with `anchorRoles & 0x02`, initially `0x0012` — at and after `QConDualHeight` and consulting `CipherRegistry` `0x670001` historical parent-state tiers wherever `IIP-67` is deployed; if `IIP-67` is not yet deployed at `QConDualHeight`, `ParamsV1` enforces active anchors `{0x0012, 0x0030}` directly until `CipherRegistry` activates). |
| C: `QConPureHeight` | Require PQ headers, votes, and proposals exclusively; reject classical header/vote/proposal fields; switch deterministic system actions (`GrantReward`, `PutPollResult`, `ScheduleCandidateDeactivation`) to unsigned canonical envelopes resolved via `EpochCommitteeRecord` (§5.1). Retire `Candidate.BLSPubKey` registration and `EnforceBLSPoP` requirements; retain all existing proto/state fields and historical validation. Require new `CandidateRegister` to atomically bind a guard (§3.2). **Prerequisites:** All Stage B prerequisites, plus live `IIP-67` `CipherRegistry` (`0x670001`) enabling deterministic `H_q + 1` backup-anchor cutover (`0x0022`/`0x0032` via `SET_BACKUP_KEYS` and standby `op = 7` certificates, §2/§3.3) once a hard fork or future constitutional anchor-quarantine mechanism activates (under `ParamsV1`, `TIER_2_ANCHOR` quarantine occurs via **hard fork**; delegate canaries do not apply to `TIER_2_ANCHOR`), `IIP-64 §6.2` emergency coordination compatibility (`EmergencyElectionFreeze` bridges post-break epochs until `IIP-64 §6.2` account holds activate), AND the normative guarded voting-power readiness gate **`MIN_GUARDED_VOTE_BPS` (`>= 6700` bps of active top-36 consensus-delegate vote weight in `IIP-65` guarded buckets, measured at `H_sched`)**. |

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
   `consensusSubRootPK` under an unquarantined `TIER_2_ANCHOR`, and at least one
   valid registered `SubtreeCert` under `subRootGeneration` covering that epoch
   under an unquarantined `TIER_2_ANCHOR` vote algorithm) applies **strictly as a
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
weight held in active `IIP-65` guarded buckets — Class B `_bucketGuard` / Class
A `_vaultGuard` — or candidate-protected self-stake buckets, measured
deterministically in parent state at `H_sched`, with `totalTop36VoteWeight > 0`).
Quorum remains fixed at 17; filtering MUST NOT shrink its
denominator below 17. If fewer than 24 ready active epoch seats exist within the
top `NumCandidateDelegates + K` window at `H_sched` (including if a candidate
revokes, enters `IIP-61` exit, or is quarantined right before the boundary) —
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

**Post-activation degraded committee (`17..24` active epoch seats).** Once Stage B or
Stage C is active, subsequent epochs tolerate a partially ready or degraded
committee whenever the top `NumCandidateDelegates + K` rank window yields at
least **17** and at most **24** active rotated committee seats
(`17 <= activeCount <= 24`) holding valid PQ consensus authority. Unready
incumbents leave their slots empty/inactive (zeroed in fixed 24-slot structures,
§6.1) rather than admitting low-stake candidates from outside the top `36 + K`
window, so up to 7 revocations, exits, or quarantines inside the window do not
stall consensus. Quorum remains strictly **17** distinct active valid PQ seats
(never reduced below 17). Inactive/empty slots MUST NOT propose, mint, or vote at
Stage B/C (their slots time out cleanly to the next round); `EpochFinalityCheckpoint`,
`EmergencyElectionFreeze`, `LiftElectionFreeze`, `ResumeHorizonCertificate`, and
`IIP-67` §5.3 `quarantineScheme` all accept `17..24` valid seats with quorum `>= 17`.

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

For XMSS (`n = 24`, `w = 16`, `len1 = 48`, `len2 = 3`, `len = 51`, `h = 16`):

```
xmssPubKey    = uint32(xmssOID) || root(24) || SEED(24)
xmssSignature = uint32(leafIndex) || r(24) || sig_ots(1224) || auth_path(384)
```

where `xmssOID` MUST match the exact SP 800-208 OID of `SubtreeCert.subtreeAlgID`
(`0x0000000E` for `0x0030` `XMSS-SHA2_16_192`; `0x00000014` for `0x0032`
`XMSS-SHAKE256_16_192` once activated). Reject an incorrect or mismatched OID, an
index outside `[0, 65535]`, or inconsistent outer and inner indices. Unknown or
unactivated algorithm IDs MUST be rejected under `ParamsV1`.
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
(`XMSS-SHAKE256_16_192`, SP 800-208 OID `0x00000014`) as backup `TIER_2_ANCHOR`
schemes only after parameter/OID, encoding, known-answer, resource-bound and tier
activation vectors are published (`IIP-67` §3.3 / §5.4). Their 192-bit profiles
retain the 48/16,224 and 52/1,636 byte key/signature sizes; algorithm dispatch
MUST select the governed SHAKE-256 implementation, never reinterpret a SHA2 key
or signature. The SHA2 XMSS OID (`0x0000000E`) applies only to `0x0030`, and
`SubtreeCert.subtreeAlgID` MAY select any active `TIER_2_ANCHOR` vote anchor
authorized for `ANCHOR_ROLE_CONSENSUS_VOTE` (`0x01`, e.g., `0x0030` or `0x0032`).
All `0x12`/`0x30` role checks in this IIP mean the selected, activated
role-compatible `TIER_2_ANCHOR` scheme. Other parameter sizes require a new
version.

**Canonical `SchemeRecord.anchorRoles` bitmask (aligned identically with `IIP-67` §5.3(4)):**
- `ANCHOR_ROLE_CONSENSUS_VOTE = 1 << 0` (`0x01`): ephemeral BFT consensus votes
  and headers (`0x0030`, backup `0x0032`; `anchorRoles = 0x01`).
- `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT = 1 << 1` (`0x02`): online consensus
  sub-root, epoch finality checkpoints, P2P auth, and Stage B+ quarantine
  (`0x0012`, backup `0x0022`).
- `ANCHOR_ROLE_COLD_ROOT = 1 << 2` (`0x04`): offline cold-root custody
  (`0x0012`, backup `0x0022`; thus `0x0012` and `0x0022` carry immutable
  `anchorRoles = 0x06`).

**Backup-anchor pre-authorization and deterministic `H_q + 1` post-quarantine cutover.**
Each `CandidateGuardRecord` (§3.1) carries optional pre-authorized backup-anchor
slots `backupRoot{AlgID, PK}` (`ANCHOR_ROLE_COLD_ROOT`, `0x04`) and
`backupSubRoot{AlgID, PK}` (`ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT`, `0x02`),
configured with PoP acceptance signatures via `SET_BACKUP_KEYS` (`op = 11`, §3.3),
and delegates MAY pre-publish **standby** `SubtreeCert`s via `PUBLISH_SUBTREE_CERT`
(`op = 7`, §3.3) signed by their non-empty `backupSubRoot` (`signerRole = 0x02`)
or `backupRoot` (`signerRole = 0x01`) and/or targeting an active backup vote
anchor (e.g., `0x0032`). Standby certificates signed by a backup issuer are
stored in `_subtreeCert` and remain unusable for consensus headers, proposals,
or votes until that backup key becomes `effectiveSubRoot` / `effectiveRoot` at
`H_q + 1` following quarantine of the primary issuer anchor.
For any height `H` (evaluating parent state `H - 1`), define a candidate's live
anchor authorities deterministically:
- `effectiveRoot(guard, H)` equals `(guard.rootAlgID, guard.rootPubKey)` while
  `guard.rootAlgID` is an unquarantined `TIER_2_ANCHOR` in parent state; if
  `guard.rootAlgID` transitions to `TIER_3_QUARANTINED` in block `H_q`, then
  starting at **`H = H_q + 1`**, `effectiveRoot(guard, H)` **automatically cuts
  over** to `(guard.backupRootAlgID, guard.backupRootPK)` (provided
  `backupRootPK` is non-empty and `backupRootAlgID` is an unquarantined
  `TIER_2_ANCHOR`; otherwise root control-plane operations remain frozen until
  hard-fork rescue, never falling back to ECDSA). A subsequent `ROTATE_ROOT`
  (`op = 8`) or `TRANSFER_OWNERSHIP` (`op = 2`) supplying
  `newRootGuard == (backupRootAlgID, backupRootPK)` atomically promotes the
  surviving backup root into `(rootAlgID, rootPubKey)` and clears
  `backupRootAlgID = 0, backupRootPK = empty` in the same transition without
  violating pairwise key distinctness (§3.1, §3.3).
- `effectiveSubRoot(guard, H)` equals `(guard.subRootAlgID, guard.consensusSubRootPK)`
  while `guard.subRootAlgID` is an unquarantined `TIER_2_ANCHOR` in parent state;
  if `guard.subRootAlgID` transitions to `TIER_3_QUARANTINED` in block `H_q`,
  then starting at **`H = H_q + 1`**, `effectiveSubRoot(guard, H)` **automatically
  cuts over** to `(guard.backupSubRootAlgID, guard.backupSubRootPK)` (provided
  `backupSubRootPK` is non-empty and `backupSubRootAlgID` is an unquarantined
  `TIER_2_ANCHOR`, preserving `subRootGeneration`). Likewise, any `SubtreeCert`
  whose `subtreeAlgID` or issuer anchor was quarantined in `H_q` becomes invalid
  at **`H_q + 1`**, cutting consensus headers, proposals, and votes over at
  **`H_q + 1`** to pre-published standby `SubtreeCert`s signed by the newly
  active `effectiveSubRoot` (or `effectiveRoot`) under a surviving
  `TIER_2_ANCHOR` `subtreeAlgID`.

**`TIER_2_ANCHOR` quarantine path and per-role anchor survival.** Under
`ParamsV1`, **`TIER_2_ANCHOR` quarantine occurs via hard fork** (never via
advisory validator quorums, never via `0x0000` classical signatures, and **never
via delegate canaries** — delegate canaries apply exclusively to non-anchor
schemes and do not apply to `TIER_2_ANCHOR`). Pre-authorized standby backup
anchors (`SET_BACKUP_KEYS` `op = 11` and standby `op = 7` certificates) ensure
that once a hard fork or a future constitutional anchor-quarantine mechanism
transitions a primary anchor to `TIER_3_QUARANTINED` at height `H_q`, cutover
completes immediately at `H_q + 1` with zero classical fallback. Wherever
`CipherRegistry` (`0x670001`) evaluates non-fork `SCHEME_WIDE` cryptographic
evidence against a `TIER_2_ANCHOR` (`IIP-67` §5.3(4) / §5.4), it MUST enforce
anchor survival **separately for each distinct `SchemeRecord.anchorRoles` bit**
before transitioning any anchor to `TIER_3_QUARANTINED` (emitting
`CriticalAnchorBreakAlert` instead of quarantining if survival fails):
1. **Ephemeral consensus votes and headers (`ANCHOR_ROLE_CONSENSUS_VOTE = 0x01`, initially `{0x0030}`):**
   Quarantining `0x0030` MUST NOT execute unless a replacement vote anchor (e.g.,
   `0x0032` `XMSS-SHAKE256_16_192`) is already active as `TIER_2_ANCHOR` **AND**
   at least 17 distinct active members of the current `EpochCommitteeRecord`
   already have valid published `SubtreeCert`s (`_subtreeCert`) covering the
   current epoch under that surviving vote anchor and surviving issuer key.
2. **Online sub-root, checkpoints, P2P auth, and Stage B+ quarantine (`ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT = 0x02`, initially `{0x0012}`):**
   Quarantining `0x0012` MUST NOT execute unless a replacement stateless anchor
   (e.g., `0x0022` `SLH-DSA-SHAKE-192s`) is already active as `TIER_2_ANCHOR`
   **AND** at least 17 distinct active members of the current `EpochCommitteeRecord`
   already have non-empty pre-authorized `backupSubRoot{AlgID, PK}` registered via
   `SET_BACKUP_KEYS` (`op = 11`) under that surviving anchor (plus pre-published
   standby `SubtreeCert`s issued by that surviving authority).
3. **Offline cold root custody (`ANCHOR_ROLE_COLD_ROOT = 0x04`, initially `{0x0012}`):**
   Quarantining `0x0012` MUST also retain at least one surviving `TIER_2_ANCHOR`
   authorized for cold-root custody (`ANCHOR_ROLE_COLD_ROOT = 0x04`) with at
   least 17 active committee members holding pre-authorized `backupRoot{AlgID, PK}`
   under that surviving anchor (a quarantined key MUST NOT self-authorize its own
   replacement).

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

`rootPubKey` (with optional pre-authorized `backupRootPK`) is the offline cold
authority for ownership, profile, self-stake, reward routing, backup-key
registration, and emergency revocation/rotation. `consensusSubRootPK` (with
optional pre-authorized `backupSubRootPK`) is a separate online validator/HSM
authority for `SubtreeCert`, `EPOCH_FINAL`, `PEER_CERT`, `EmergencyElectionFreeze`,
`LiftElectionFreeze`, `ResumeHorizonCertificate`, and Stage B+ `QUARANTINE`; it
confers no candidate-management grant. An absent sub-root or backup key is empty,
not an all-zero key. Non-empty all-zero keys are invalid. Within a candidate, all
present keys among `{rootPubKey, consensusSubRootPK, backupRootPK, backupSubRootPK}`
MUST be pairwise distinct, and none may collide with any primary or backup PQ key
of another candidate (`ErrDuplicateCandidatePQKey`). When a post-quarantine
`ROTATE_ROOT` (`op = 8`) or `TRANSFER_OWNERSHIP` (`op = 2`) promotes a surviving
`backupRootPK` into `rootPubKey` (or `SET_CONSENSUS_SUBROOT` `op = 6` / atomic
sub-root replacement on `op = 2`/`8` promotes a surviving `backupSubRootPK` into
`consensusSubRootPK`), the corresponding backup slot MUST be cleared atomically
in the same transition so post-state pairwise distinctness holds without
self-collision (§3.3). Key uniqueness is checked
against all active records, not only the elected committee.

**Unified Cross-IIP 64–68 Wire & Storage Allocation Table.** All new `ActionCore`
oneof tags (`56–79`), `ReceiptStatus` values (`200–245`), and
`state.StakingNamespace` key prefix tags (`0–25` plus isolated `iip68`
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
| `ActionCore.action` | `62` | `guardedCandidateOp` | `IIP-66` | In `iotex-proto:pqai` (`e2cdc50`); ops `1–11` (`op = 7` issuer-only, `op = 11` `SET_BACKUP_KEYS`) |
| `ActionCore.action` | `63` | `submitEpochCheckpoint` | `IIP-66` | In `iotex-proto:pqai` (`e2cdc50`); primary & fallback checkpoints |
| `ActionCore.action` | `64` | `emergencyElectionFreeze` | `IIP-66` Draft 4/5 | `EmergencyElectionFreeze` (§6.2) |
| `ActionCore.action` | `65` | `submitResumeHorizon` | `IIP-66` Draft 4/5 | Mandatory on-chain anchor in first resumed block for 17/24 `ResumeHorizonCertificate` (§4.2) |
| `ActionCore.action` | `66–75` | Class A Vault & Class B `ParamsV2` (`10` slots) | `IIP-65` Draft 6 | Reserved for `IIP-65` `QSBHarmonizeHeight` (`ParamsV2`) actions (`BindBucketGuardV2` / `GuardedBucketOpV2` + Class A vault & recovery envelopes) |
| `ActionCore.action` | `76–77` | `attachBountyGuard`, `guardedBountyClaim` | `IIP-68` | Reserved for native `BountyGuard` actions |
| `ActionCore.action` | `78` | `liftElectionFreeze` | `IIP-66` Draft 5 | 17/24 `LiftElectionFreeze` (§6.2) |
| `ActionCore.action` | `79` | Reserved expansion | Cross-IIP `64–68` | Unallocated |
| `ReceiptStatus` | `200–215` | Existing staking codes | Core staking | Deployed (`iotex-proto` `v0.6.14`) |
| `ReceiptStatus` | `216–221` | `ErrBucketGuarded` (`216`), `ErrBucketNotGuarded` (`217`), `ErrGuardMismatch` (`218`), `ErrGuardSignature` (`219`), `ErrGuardScope` (`220`), `ErrCandidateMismatch` (`221`) | `IIP-65` | Shipped (`iotex-proto` `v0.6.14`); `218–220` shared with `IIP-66` & `IIP-68` |
| `ReceiptStatus` | `222–224` | `ErrCandidateGuarded` (`222`), `ErrCandidateNotGuarded` (`223`), `ErrDuplicateCandidatePQKey` (`224`) | `IIP-66` | Append-only integration allocation |
| `ReceiptStatus` | `225–240` | `ErrClassMismatch` (`225`), `ErrVaultUnbinding` (`226`), `ErrVaultClosed` (`227`), `ErrAlreadyUnbinding` (`228`), `ErrUnbindNotElapsed` (`229`), `ErrUnbindElapsed` (`230`), `ErrCancelCooldown` (`231`), `ErrStaleRequestId` (`232`), `ErrFutureRequestId` (`233`), `ErrBelowMinBalance` (`234`), `ErrGuardQuarantined` (`235`), `ErrPendingRecoveryFreeze` (`236`), `ErrBountyEncumbered` (`237`), `ErrUnsafeClassACustody` (`238`), `ErrQuarantineFrozenClassicalOwner` (`239`), `ErrOwnerIsPQOnly` (`240`) | `IIP-65` Stage 2 | Reserved (`16` `ParamsV2` statuses owned by `IIP-65` Stage 2) |
| `ReceiptStatus` | `241–245` | `IIP-68` & expansion | `IIP-68` / Reserved | Unallocated |
| `StakingNamespace` | `0–8` | `_const` (`0`), `_bucket` (`1`), `_voterIndex` (`2`), `_candIndex` (`3`), `_endorsement` (`4`), `_candidateRewardSnapshot` (`5`), `LSDVoterIndexPrefix` (`6`), `eracow.ControlPrefix` (`7`), `eracow.EntryPrefix` (`8`) | Core / `IIP-59` / LSD / EraCoW | Deployed |
| `StakingNamespace` | `9` | `_bucketGuard` | `IIP-65` Stage 1 | Class B guard; `key = 0x09 \|\| uint64_be(bucketIndex)` |
| `StakingNamespace` | `10–12` | `_vaultBucket` (`10`), `_vaultGuard` (`11`), `_vaultMeta` (`12`) | `IIP-65` Stage 2 | Reserved for `IIP-65` `QSBHarmonizeHeight` (`ParamsV2`) Class A vaults |
| `StakingNamespace` | `13` | `_anchorRing` | `IIP-65` Stage 1 | Active from `QSBHeight` (`IIP-65` Stage 1); in-state EIP-2935-style block-hash ring buffer |
| `StakingNamespace` | `14` | `_candGuard` | `IIP-66` | `candidateID(20)` -> `CandidateGuardRecord` |
| `StakingNamespace` | `15` | `_subtreeCert` | `IIP-66` | `candidateID(20) \|\| certID(32)` -> `StoredSubtreeCert` |
| `StakingNamespace` | `16` | `_consensusCursor` (Deprecated in consensus state) | `IIP-66` | **Retired from consensus state (`DeltaStateDigest`) per §5.2**; reserved tag never reused |
| `StakingNamespace` | `17` | `_epochCheckpoint` | `IIP-66` | `uint64(epochNum)` -> `StoredEpochCheckpoint` (via `SubmitEpochCheckpoint`) |
| `StakingNamespace` | `18` | `_epochCommittee` | `IIP-66` | `uint64(epochNum)` -> `EpochCommitteeRecord` (frozen epoch snapshot) |
| `StakingNamespace` | `19` | `_usedXMSSKey` | `IIP-66` | `candidateID(20) \|\| SHA256(xmssPubKey)` -> `UsedXMSSKeyRecord` |
| `StakingNamespace` | `20–21` | `_protectedBucket` (`20`), `_protectedBucketMeta` (`21`) | `IIP-66` | O(1) reverse index `bucketIndex -> candidateID` |
| `StakingNamespace` | `22` | `_electionFreeze` | `IIP-66` Draft 4/5 | `ElectionFreezeState` written by `EmergencyElectionFreeze` / `LiftElectionFreeze` (§6.2) |
| `StakingNamespace` | `23` | `_endorserConsent` | `IIP-66` Draft 4 | `uint64(bucketIndex)` -> `EndorserConsentRecord` (third-party endorsed self-stake PQ consent, §3.2) |
| `StakingNamespace` | `24` | `_epochSMTRoot` | `IIP-66` Draft 5 | `uint64(epochNum)` -> `bytes32(epochStateCommitment)` persisted at `H_e` (§6) |
| `StakingNamespace` | `25` | `_resumeHorizon` | `IIP-66` Draft 5 | Singleton `ResumeHorizonState` (`nextNonce` & last anchored stall/resume horizon, §4.2) |
| `iip68` namespace | `B`, `C`, `R` | `BountyRecord`, `BountySlot`, reservation | `IIP-68` | Dedicated namespace; zero collision with `StakingNamespace` |
| EVM system contracts & precompiles | `0x640001`, `0x640002`, `0x64000B`, `0x650001`, `0x650002`, `0x670001`, `0x670002`, `0x67000C` | `PQKeyRegistry`, `ZKStarkColdVerifier`, `PQVerifyPrecompile`, `PQAssetVault`, `QSBContextPrecompile`, `CipherRegistry`, `BountyVaultRegistry`, `RV64IMSandboxPrecompile` | `IIP-64`, `IIP-65`, `IIP-67` | Dedicated EVM contract storage / stateless precompiles; no `StakingNamespace` tag used |

Every active `StakingNamespace` record type (`14–15`, `17–25`) MUST receive its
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
  uint64 highestSubtreeSeq = 18;  // highest registered subtreeSeq in _subtreeCert for current subRootGeneration; resets to 0 on subRootGeneration increment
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
message ResumeHorizonState {
  uint64 nextNonce = 1;
  uint64 lastStalledHeight = 2;
  uint64 lastResumeHeight = 3;
  uint32 lastMinResumeRound = 4;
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
Verify root acceptance (under an active `TIER_2_ANCHOR` `ANCHOR_ROLE_COLD_ROOT`
scheme (`0x04`), `0x0012` initially or governed `0x0022`) with `newRootGeneration = 1`,
`resultingOwner = Owner`, and `callHash = 0^64`. A non-empty sub-root requires an
active `TIER_2_ANCHOR` `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT` scheme (`0x02`, `0x0012`
initially or governed `0x0022`), a 48-byte key, and a 16,224-byte `SUBROOT_ACCEPT`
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
active `TIER_2_ANCHOR` `rootAlgID` (`0x0012` or `0x0022`), 48-byte `rootPubKey`,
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
contains an active `TIER_2_ANCHOR` `ANCHOR_ROLE_COLD_ROOT` algorithm (`0x04`,
`0x0012` or governed `0x0022`), a nonzero 48-byte key, and one acceptance signature. A
profile's omitted field means unchanged; supplying its current value is
permitted. Every SLH signature field has exactly 16,224 bytes when required and
is empty otherwise.
If `UPDATE_PROFILE` changes `rewardAddress` while routing is locked, its scoped
grant also changes `routing.rewardAddress` to the signed value, preserving the
commission and compounding fields; it cannot silently unlock routing.

| Op | Name | Allowed payload fields and effect |
|---|---|---|
| 1 | `UPDATE_PROFILE` | `name`, `operatorAddress`, `rewardAddress`, optional `blsPubKey` with `blsPop`; at least one profile field present. Apply current name/address uniqueness and profile validation. BLS bytes are allowed only before `QConPureHeight`, with the existing BLS key/PoP validation (`VerifyBLSPop` bound to `candidateID`); PoP without a key is invalid. Both BLS fields MUST be empty in Stage C. |
| 2 | `TRANSFER_OWNERSHIP` | Required `newOwner`, optional `newRootGuard`, optional `subRootAlgID`/`consensusSubRootPK`/`subRootAcceptSig` (when replacing `newRootGuard`). Preserve `candidateID` and `firstBoundHeight`; apply existing owner uniqueness and self-stake-clear/vote-weight semantics. Without `newRootGuard`, retain the current root, sub-root, `rootGeneration`, and `subRootGeneration` (`subRoot*` fields MUST be empty). With `newRootGuard`, require `CAND_ACCEPT` (`newRootGeneration = rootGeneration + 1`), advance `rootGeneration` by 1, and **preserve `consensusSubRootPK` and `subRootGeneration` unchanged** when `subRoot*` fields are omitted (zero consensus downtime), or atomically replace `consensusSubRootPK` and advance `subRootGeneration` to `subRootGeneration + 1` (cutting over at `H + 1`, §4.1) when `subRoot*` + `SUBROOT_ACCEPT` are supplied. If `newRootGuard` promotes the candidate's own surviving post-quarantine `(backupRootAlgID, backupRootPK)` into `(rootAlgID, rootPubKey)`, atomically clear `backupRootAlgID = 0, backupRootPK = empty` (and likewise clear `backupSubRoot*` if an atomic sub-root replacement promotes the candidate's own surviving `backupSubRootPK`) so pairwise key distinctness holds without self-collision (§3.1). |
| 3 | `ACTIVATE_SELF_STAKE` | `selfStakeBucketIndex` (zero is valid) and optional `endorserConsentSig`. Reuse `CandidateActivate` checks, including bucket ownership/endorsement, maturity, and self-stake eligibility. If `bucket.Owner == cand.Owner`, add `selfStakeBucketIndex` to `protectedSelfStakeBuckets`. If `bucket.Owner != cand.Owner`, add to `protectedSelfStakeBuckets` + `_endorserConsent` **only** if the bucket has an active `IIP-65` `BucketGuard` and `endorserConsentSig` verifies under that `BucketGuard` key; otherwise keep the bucket outside `protectedSelfStakeBuckets` so the third-party endorser retains `IntentToRevoke`/`Revoke`. |
| 4 | `DEACTIVATE` | `deactivateOp` only: `0 = REQUEST`, `1 = CONFIRM`. Reuse `IIP-61` request/confirm timing, state and vote-weight transitions; no shortcut of the exit delay. |
| 5 | `SET_VOTER_REWARD_OPT_IN` | No payload fields. Reuse the one-way `IIP-59` opt-in, including its already-opted-in failure. |
| 6 | `SET_CONSENSUS_SUBROOT` | `subRootAlgID`, `consensusSubRootPK`, `subRootAcceptSig`, `minSubtreeSeqFloor`. Non-empty key requires active `TIER_2_ANCHOR` `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT` (`0x02`) `subRootAlgID` and `SUBROOT_ACCEPT` for `targetSubRootGeneration = subRootGeneration + 1` (if promoting the candidate's own surviving post-quarantine `backupSubRootPK` into `consensusSubRootPK`, atomically clear `backupSubRootAlgID = 0, backupSubRootPK = empty` to preserve pairwise distinctness); empty key requires zero algorithm and empty signature and revokes consensus authority immediately at `H + 1` (clearing an active delegate's sub-root to empty when fewer than 17 ready seats remain is allowed only as emergency revocation, never as an implicit side effect of op 2/8). Advances `subRootGeneration` to `subRootGeneration + 1` (**leaving `rootGeneration` unchanged**), takes effect immediately at `H + 1`, resets `highestSubtreeSeq = 0` and the new `subRootGeneration`'s `subtreeSeq` space (`0` / `minSubtreeSeqFloor`), and disregards all prior-`subRootGeneration` certificate sequence bounds (retaining `UsedXMSSKey` key-reuse tombstones). |
| 7 | `PUBLISH_SUBTREE_CERT` | `subtreeCert` and optional `sponsor` ONLY (`rootGeneration`, `nonce`, `deadline`, `anchorHeight`, `anchorHash`, `sig` MUST be zero/empty; **no cold-root `CAND_CALL` and no `guard.nonce` increment**, `k = 1`). Verify the fixed `SubtreeCert`'s active `TIER_2_ANCHOR` `subtreeAlgID` (`ANCHOR_ROLE_CONSENSUS_VOTE = 0x01`) and issuer signature: for `signerRole = 0x02`, accept either `effectiveSubRoot` **or** a non-empty unquarantined `backupSubRoot` (`ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT = 0x02`); for `signerRole = 0x01`, accept either `effectiveRoot` **or** a non-empty unquarantined `backupRoot` (`ANCHOR_ROLE_COLD_ROOT = 0x04`). Verify `certID`, exact `cert.subRootGeneration == guard.subRootGeneration`, parent-state-only `subtreeSeq` ordering and step bound (`<= highestSeq + 65,536`, §4.1), `UsedXMSSKey` non-reuse, and epoch window (`startEpoch ∈ {currentEpoch, currentEpoch + 1}`). Deterministically writes `_subtreeCert` and `_usedXMSSKey` and advances `guard.highestSubtreeSeq = max(guard.highestSubtreeSeq, cert.subtreeSeq)` in consensus state. Certificates signed by `backupSubRoot` or `backupRoot` while the primary anchor is still active are stored as **standby** certificates and remain unusable for consensus headers, proposals, or votes until that backup key becomes `effectiveSubRoot` / `effectiveRoot` at `H_q + 1` after quarantine (§2, §4.1). Cannot reserve arbitrary keys or grant candidate authority to a sub-root. |
| 8 | `ROTATE_ROOT` | Required `newRootGuard`, optional `subRootAlgID`/`consensusSubRootPK`/`subRootAcceptSig`; `CAND_ACCEPT` binds `newRootGeneration = rootGeneration + 1` and `SHA-512(CAND_CALL)`, advances `rootGeneration` once, and **preserves existing `consensusSubRootPK` and `subRootGeneration` unchanged** when `subRoot*` fields are omitted (active XMSS trees continue seamlessly across epoch boundaries with zero downtime, §4.1), or atomically replaces `consensusSubRootPK` and advances `subRootGeneration` to `subRootGeneration + 1` (cutting over at `H + 1`) with `SUBROOT_ACCEPT` when supplied. Same-key rotation is permitted and invalidates outstanding root `CAND_CALL` authorizations while retaining immutable `firstBoundHeight`. When `effectiveRoot` has cut over to `(backupRootAlgID, backupRootPK)` after quarantine of `rootAlgID`, supplying `newRootGuard == (backupRootAlgID, backupRootPK)` atomically promotes the backup root into `(rootAlgID, rootPubKey)` and clears `backupRootAlgID = 0, backupRootPK = empty` (and likewise clears `backupSubRoot*` if an atomic sub-root replacement promotes the candidate's own surviving `backupSubRootPK`), preserving pairwise key distinctness without triggering `ErrDuplicateCandidatePQKey` (§3.1). |
| 9 | `SET_REWARD_ROUTING` | Required `rewardRouting` only. Atomically replace the candidate's complete `IIP-59` routing, set `rewardRoutingLocked = true` permanently, and apply existing commission/compounding eligibility and snapshot timing. |
| 10 | `RELEASE_SELF_STAKE` (`OpReleaseSelfStake`) | `selfStakeBucketIndex` and `deactivateOp ∈ {0, 1, 2, 3}` only. Permitted ONLY when `selfStakeBucketIndex` is in `protectedSelfStakeBuckets`, is **no longer** `cand.SelfStakeBucketIdx` (retired via self-stake replacement, ownership transfer, or completed `IIP-61` `DEACTIVATE CONFIRM` exit), AND `bucket.Owner == cand.Owner` (`ErrGuardScope` on third-party buckets). `0 = MIGRATE_TO_BUCKET_GUARD` (moves the retired bucket out of `protectedSelfStakeBuckets` into an `IIP-65` `BucketGuard` under `effectiveRoot`, requiring `EnableBucketGuard` and `!bg.IsGuarded()`), `1 = DISABLE_AUTO_STAKE` (sets `autoStake = false` while keeping duration), `2 = UNSTAKE` (unstakes the retired bucket), `3 = WITHDRAW` (withdraws matured unstaked principal to `bucket.Owner`, emits `WITHDRAW_BUCKET`, and removes `selfStakeBucketIndex` from `protectedSelfStakeBuckets`). |
| 11 | `SET_BACKUP_KEYS` | `backupRootAlgID`, `backupRootPK`, `backupRootAcceptSig`, `backupSubRootAlgID`, `backupSubRootPK`, `backupSubRootAcceptSig` only. Configures or clears pre-authorized backup anchors for deterministic `H_q + 1` post-quarantine cutover (§2). An empty `backupRootPK` requires `backupRootAlgID = 0` and empty `backupRootAcceptSig` (clearing the backup root); a non-empty 48-byte `backupRootPK` requires an activated `TIER_2_ANCHOR` `ANCHOR_ROLE_COLD_ROOT` (`0x04`) scheme **distinct from `effectiveRoot.algID`** (e.g., `0x0022` backing up `0x0012`), global key uniqueness (`ErrDuplicateCandidatePQKey`), and a valid 16,224-byte `CAND_ACCEPT` (`backupRootAcceptSig`) with `newRootGeneration = guard.rootGeneration`, `resultingOwner = cand.Owner`, and `callHash = SHA-512(CAND_CALL)`. Likewise, an empty `backupSubRootPK` requires `backupSubRootAlgID = 0` and empty `backupSubRootAcceptSig`; a non-empty 48-byte `backupSubRootPK` requires an activated `TIER_2_ANCHOR` `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT` (`0x02`) scheme **distinct from `effectiveSubRoot.algID`**, global key uniqueness, and a valid 16,224-byte `SUBROOT_ACCEPT` (`backupSubRootAcceptSig`) with `targetSubRootGeneration = guard.subRootGeneration` and `callHash = SHA-512(CAND_CALL)`. Increments `guard.nonce` once and leaves `rootGeneration` and `subRootGeneration` unchanged. |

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
   `newRootGuard` and **omitted `subRoot*` fields**. Only `rootGeneration`
   increments; `consensusSubRootPK` and `subRootGeneration` remain completely
   unchanged, so active and standby XMSS trees certified under
   `(subRootGeneration, consensusSubRootPK)` continue validating across the
   current and subsequent epochs with zero missed votes or blocks and zero
   deferred-counter ambiguity.
2. Routine 8-epoch or restart XMSS tree publications invoke `PUBLISH_SUBTREE_CERT`
   (`op = 7`) using the certificate's own `consensusSubRootPK` signature alone
   (`k = 1`, no cold-root `CAND_CALL` and no `guard.nonce` consumption).
3. Only when rotating a **compromised** `consensusSubRootPK` (or migrating
   validator custody off an untrusted sub-root) should operators invoke
   `SET_CONSENSUS_SUBROOT` (`op = 6`) or supply replacement `subRoot*` fields on
   `op = 2` / `op = 8`, which increments `subRootGeneration` and cuts off all
   prior-`subRootGeneration` certificates immediately at `H + 1`.

**Sponsor.** The outer sender pays gas and advances only its own account nonce.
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
2. Check guard presence; for `ops 1–6, 8–11`, check exact `rootGeneration`/`nonce`,
   counter overflow, sponsor, anchor and deadline, in that order (`ErrGuardMismatch`
   except sponsor); for `op = 7`, require zero/empty `rootGeneration`/`nonce`/anchor/deadline/`sig`
   and check sponsor.
3. Check operation scope and existing business preconditions without writes:
   profile validity; transfer destination; activation bucket (+ optional
   endorser consent check); deactivation phase; opt-in state; sub-root floor;
   parent-state-only certificate window & `(subRootGeneration, subtreeSeq)` step/collision;
   new-root uniqueness; routing eligibility; retired self-stake owner & non-active
   check; backup-anchor distinct-scheme & key uniqueness, respectively for
   ops 1–11.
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
`BIND` arguments follow fields `1..8` of `BindCandidateGuard` (`endorserConsentSig`
and atomic sub-root replacement on `TRANSFER`/`ROTATE` use the native protobuf
envelope or dedicated companion ABI overloads if added in `ParamsV2`).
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
`effectiveRoot` (cold root or post-quarantine `backupRoot`); `0x02` selects the
non-empty `effectiveSubRoot` (consensus sub-root or post-quarantine
`backupSubRoot`); and `0x03` selects a dedicated P2P-only XMSS subtree under §8,
which MUST be rejected in all consensus contexts. For `PUBLISH_SUBTREE_CERT`
(`op = 7`, §3.3), `0x02` additionally accepts a non-empty unquarantined
`backupSubRoot` and `0x01` additionally accepts a non-empty unquarantined
`backupRoot`, storing the certificate in `_subtreeCert` as a **standby**
certificate that remains unusable for consensus headers, proposals, or votes
until that backup key becomes `effectiveSubRoot` / `effectiveRoot` at `H_q + 1`
following quarantine of the primary issuer anchor (§2). `subtreeAlgID` MUST be
an active `TIER_2_ANCHOR` vote algorithm authorized for
`ANCHOR_ROLE_CONSENSUS_VOTE` (`0x01`) in parent state (`0x0030`
`XMSS-SHA2_16_192` with OID `0x0000000E`, or `0x0032` `XMSS-SHAKE256_16_192`
with OID `0x00000014` once activated; reject inactive/quarantined `subtreeAlgID`
or mismatched `xmssPubKey` OID). The signature covers `SUBTREE_CERT` (§7),
excluding itself. Root-signed certificates remain an emergency fallback, but do
not waive the committee sub-root PoP requirement.

**Parent-state-only `(subRootGeneration, subtreeSeq)` ordering and bounded step.**
Certificate validity in both state transitions (`PUBLISH_SUBTREE_CERT`) and block /
proposal / vote validation MUST depend **exclusively on parent consensus state**
(`StateManager` / `DeltaStateDigest`), never on node-local `ConsensusCursor` state
or gossip arrival history:
- Certificates and sequence reservations are ordered lexicographically by
  `(subRootGeneration, subtreeSeq)`: `(g', s') > (g, s)` iff
  `g' > g || (g' == g && s' > s)`.
- Require `subtreeSeq > 0`, `subtreeSeq >= minSubtreeSeqFloor`, and
  `startEpoch <= endEpoch`, with `endEpoch - startEpoch + 1 <= MAX_SUBTREE_EPOCHS` (`8`).
- Within the candidate's current parent-state `subRootGeneration`, define
  `highestSeq` **strictly from parent consensus state** as
  `max(guard.highestSubtreeSeq, guard.minSubtreeSeqFloor)`, where
  `guard.highestSubtreeSeq` is the maximum `subtreeSeq` among all certificates
  registered in parent `_subtreeCert` for `(candidateID, guard.subRootGeneration)`
  (`0` when none is registered in `guard.subRootGeneration`). Node-local
  `ConsensusCursor` values MUST NOT enter `highestSeq` or any consensus validity
  check.
- For `PUBLISH_SUBTREE_CERT` (`op = 7`), a certificate not already present by
  `certID` in parent `_subtreeCert` MUST satisfy
  `cert.subRootGeneration == guard.subRootGeneration`,
  `subtreeSeq > highestSeq` (or `subtreeSeq >= max(1, minSubtreeSeqFloor)` when
  `guard.highestSubtreeSeq == 0` and `subtreeSeq == minSubtreeSeqFloor > 0`),
  **AND** `subtreeSeq <= highestSeq + MAX_SUBTREE_SEQ_STEP`, where
  `MAX_SUBTREE_SEQ_STEP = 65,536` (`2^16`), using checked arithmetic, with
  `SHA-256(xmssPubKey)` absent from parent `_usedXMSSKey` for `candidateID`.
  Registration via `PUBLISH_SUBTREE_CERT` (`op = 7`) is allowed for
  `startEpoch ∈ {currentEpoch, currentEpoch + 1}` only. Re-submitting an identical
  `certID` already present in parent `_subtreeCert` is idempotent, while any
  other certificate failing `subtreeSeq > highestSeq` is rejected (`ErrGuardMismatch`).
- On any `subRootGeneration` increment (`SET_CONSENSUS_SUBROOT`, or atomic
  sub-root replacement on `ROTATE_ROOT` / `TRANSFER_OWNERSHIP`),
  `guard.highestSubtreeSeq` resets to `0` (`subtreeSeq` starts at `>= 1` for the
  new `subRootGeneration`), all prior-`subRootGeneration` sequence bounds are
  disregarded, and `SET_CONSENSUS_SUBROOT` resets `minSubtreeSeqFloor` for the
  new `subRootGeneration`, ensuring a compromised or misconfigured sub-root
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
     (certificates already in parent state MUST NOT be duplicated in `inlineCerts`);
  2. `C.signerRole` and `C.subtreeAlgID` are valid active `TIER_2_ANCHOR`
     consensus authorities (§2, §4.1), `C.startEpoch <= e <= C.endEpoch`,
     `C.endEpoch - C.startEpoch + 1 <= MAX_SUBTREE_EPOCHS`, and `C`'s issuer
     signature verifies against the candidate's frozen `EpochCommitteeRecord(e)`
     authority (or post-quarantine `effectiveSubRoot`/`effectiveRoot` at `H`)
     with `C.subRootGeneration == liveParentGuard.subRootGeneration`;
  3. `(C.subRootGeneration, C.subtreeSeq)` is **strictly above** the highest
     registered value in parent state (`C.subtreeSeq > highestSeq`, or
     `C.subtreeSeq >= max(1, minSubtreeSeqFloor)` when `guard.highestSubtreeSeq == 0`
     and `C.subtreeSeq == minSubtreeSeqFloor`) **and within the step bound**
     (`C.subtreeSeq <= highestSeq + MAX_SUBTREE_SEQ_STEP`, applied sequentially
     in ascending `subtreeSeq` order if multiple inline certs for `C.candidateID`
     appear in the same bundle); and
  4. `SHA-256(C.xmssPubKey)` is **not** in parent `_usedXMSSKey` for
     `C.candidateID` (and unique within the `inlineCerts` bundle).
- **Mandatory deterministic registration in `BlockBody.Actions`:** Any block `B`
  whose header (`HeaderSigV2` `HEADER_MINT`) references a first-use inline
  certificate absent from parent `_subtreeCert`, and any freshly minted
  `BlockProposal` (`polMode != LOCK_QUORUM`) carrying one or more first-use
  `inlineCerts` (for `HEADER_MINT`, `ROUND_PROPOSAL`, or `UNLOCK_QUORUM`
  witnesses), **MUST** deterministically register every such first-use inline
  certificate in consensus state via a valid, succeeding `GuardedCandidateOp`
  (`op = 7`, `PUBLISH_SUBTREE_CERT`) action inside `B.Body.Actions` (authorized by
  the certificate's own issuer signature without cold-root involvement, §3.3).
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

**Unambiguous epoch-snapshot + live `subRootGeneration` verification rule and rotation cutover.**
Every consensus header, round proposal, and BFT vote at height `H` (in epoch `e`)
MUST satisfy **BOTH** of the following checks:
1. **Frozen `EpochCommitteeRecord(e)` authority (with `H_q + 1` backup-anchor cutover):**
   The signer's `candidateID` MUST be an active member of the epoch's frozen
   `EpochCommitteeRecord(e)` (`startHeight - 1` boundary state, or
   `QConDualHeight - 1` for a Stage B start), and the referenced `SubtreeCert`
   MUST verify against that member's `effectiveSubRoot` (`signerRole = 0x02`) or
   `effectiveRoot` (`signerRole = 0x01`) under an unquarantined `TIER_2_ANCHOR`
   issuer and `subtreeAlgID` as of parent state `H - 1` (cutting over
   deterministically at `H_q + 1` to pre-authorized `backupSubRoot`/`backupRoot`
   and surviving `subtreeAlgID` certificates if an anchor was quarantined at
   `H_q <= H - 1`, §2); **AND**
2. **Live parent-state `subRootGeneration` match:** The candidate's live parent-state
   `CandidateGuardRecord` (`H - 1`) MUST have a non-empty `effectiveSubRoot`,
   **`liveParentGuard.subRootGeneration == cert.subRootGeneration`**, and
   `cert.subtreeSeq >= liveParentGuard.minSubtreeSeqFloor` (if `SET_CONSENSUS_SUBROOT`
   or atomic sub-root replacement updated the sub-root key in block `H - 1` or
   earlier within epoch `e`, verify `SubtreeCert` against the live parent-state
   `effectiveSubRoot` at `liveParentGuard.subRootGeneration`).

Because `rootGeneration` and `subRootGeneration` are separate counters:
- **`ROTATE_ROOT` (`op = 8`) and `TRANSFER_OWNERSHIP` (`op = 2`, without replacement `subRoot*`)**
  increment `rootGeneration` ONLY and **never touch `subRootGeneration`**, so
  active XMSS subtrees satisfy `liveParentGuard.subRootGeneration == cert.subRootGeneration`
  continuously across the current and subsequent epochs with zero downtime and
  zero deferred-counter ambiguity (§3.3 SOP).
- **`SET_CONSENSUS_SUBROOT` (`op = 6`) or atomic sub-root replacement** increments
  `subRootGeneration` in block `H`, immediately failing
  `liveParentGuard.subRootGeneration == cert.subRootGeneration` for all older
  certificates at **`H + 1`** onward.
- Historical blocks always verify against their own historical epoch and parent
  state. Cached certificate verification MUST key on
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
certificate observations, and select a strictly higher `(subRootGeneration, subtreeSeq)`
within the `MAX_SUBTREE_SEQ_STEP = 65,536` bound. A durable public sequence
reservation or serialized HSM issuance is permitted; persisted XMSS private
state is not. A wall-clock timestamp alone cannot prove monotonicity.
Conflicting reservations require a new sequence and certificate. A pre-signed
public certificate without its corresponding still-live RAM private tree is
not a restart recovery mechanism.

Tree rotation prevents cryptographic WOTS+ leaf reuse. It does not prevent BFT
double-voting with two different trees. Preserve `WithStartupAbstention` and
`rolldposctx.go`'s `startupAbstention` whenever `eManagerDB` (BoltDB) signing
state is absent or stale, and on every restart where `journal.MaxHeight != tip + 1`:
establish `abstainHeight` and `abstainRound = currentRound + _abstainRounds`, and
obey the existing round/lock signing-state rules before resuming. This applies to
minting, proposing and voting; a new certificate never resets a consensus signing
decision. Persistent public signing decisions are allowed and distinct from XMSS
leaf state.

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

**Two deterministic restart recovery modes:**

1. **Mode (i) — Intact durable journal with rolled-back-journal fencing:**
   On every restart with a readable `eManagerDB` pre-sign journal and readable
   consensus lock state (`_lockStateKey`), the validator MUST first synchronize to
   canonical finalized `tip` and perform **rolled-back journal detection**:
   - **Rolled-back journal check (fail closed into Mode ii):** Scan committed
     blocks and `BlockFooter`s above `journal.MaxHeight` (up to `tip`, and at
     `journal.MaxHeight` for rounds `> journal.MaxRound` or unrecorded
     `(certID, leafIndex)`). **If any committed `BlockHeader` (`HeaderSigV2`) or
     committed `BlockFooter` (`pqEndorsements`) contains the validator's own
     signature/endorsement above `journal.MaxHeight` (or beyond its recorded
     journal watermark at `journal.MaxHeight`), the node MUST treat `eManagerDB`
     as rolled back / stale (e.g., disk or VM snapshot restore) and MUST
     immediately enter Mode (ii)!** Likewise, if `_lockStateKey` is unreadable or
     `tip + 1 < journal.MaxHeight` (`journal.MaxHeight > tip + 1`), fail closed
     into Mode (ii).
   - If the journal passes rolled-back validation, discard any old RAM tree and
     certify a fresh RAM XMSS tree with `(subRootGeneration, subtreeSeq)` strictly
     above both parent-state `highestSeq` and local `(lastGen, lastSeq)`:
     - **If `journal.MaxHeight == tip + 1`** (unfinished-height restart with
       non-zero `Sequence` and `CertID`): enter bounded pending-height mode at
       `H = tip + 1` — for rounds `r <= journal.MaxRound`, MUST NOT generate
       fresh signatures and MAY retransmit ONLY exact matching retained signatures
       from `eManagerDB` reservations; for rounds
       `journal.MaxRound < r <= max(journal.MaxRound, currentRound) + _abstainRounds`,
       MUST abstain (protecting against a stale `MaxRound` at
       `MaxHeight == tip + 1`); and ONLY for rounds
       **`r > max(journal.MaxRound, currentRound) + _abstainRounds`** MAY sign
       fresh messages using the new XMSS tree while strictly obeying persisted
       `_lockStateKey` and round rules until `H` commits.
     - **If `journal.MaxHeight != tip + 1` (`journal.MaxHeight <= tip`, caught-up
       tip or snapshot gap at `tip + 1`):** to prevent equivocating against any
       unrecorded in-flight vote emitted prior to a storage rollback at `tip + 1`,
       **on EVERY restart where `journal.MaxHeight != tip + 1`, the validator MUST
       abstain from minting, proposing, and voting at height `tip + 1` for all
       rounds up to `currentRound + _abstainRounds`** (`r <= currentRound + _abstainRounds`)
       before resuming synchronized signing.

2. **Mode (ii) — Unknown or stale signing history (missing/corrupt/rolled-back journal) & `8..16` delegate `ResumeHorizonCertificate`:**
   - **Single-node or `< 8` simultaneous lost-journal outage (`<= 7` of 24) and normative journal-less horizon:**
     When `eManagerDB` is missing, corrupt, or flagged stale under Mode (i) and
     fewer than 8 active committee members are affected, let `tip_sync` be the
     canonical authenticated chain tip height observed when the node completes its
     first post-restart block/checkpoint sync (`tip at first sync`), and let
     `e_obs` be the highest epoch of any observed on-chain signature/footer by
     this candidate (`0` if none exceeds `EpochNum(tip_sync)`). Define the
     **normative journal-less safe resume epoch** as
     **`e_resume = max(EpochNum(tip_sync), e_obs) + 1`** (i.e.,
     **`EpochNum(tip at first sync) + 1`**). Upon completing first sync, the node
     MUST persist `e_resume` durably in fresh `eManagerDB`, abstain unconditionally
     through `EpochStartHeight(e_resume) - 1` (the terminal height of epoch
     `e_resume - 1`), and resume signing ONLY at `height >= EpochStartHeight(e_resume)`
     with fresh higher-`(subRootGeneration, subtreeSeq)` authority. If `tip_sync`
     cannot be authenticated, remain stopped. The existing `3*(n-len(mine)) > 2*n`
     process-level waiver MUST NOT waive abstention for any candidate (including
     when `len(mine) >= 8` for `n = 24`).
     *Operational note:* because up to 7 simultaneous abstainers leave the
     remaining committee at the exact 17/24 quorum floor with zero remaining
     fault tolerance until the epoch ends, operators MUST protect `eManagerDB`
     on redundant low-latency NVMe storage and stagger node restarts/upgrades.
   - **Correlated `8..16` delegate lost-journal stall recovery (`ResumeHorizonCertificate`):**
     If **8 to 16** of 24 active committee delegates lose `eManagerDB` signing
     state simultaneously (e.g., shared cloud outage or identical crash bug),
     the remaining `< 17` delegates cannot finalize blocks to reach the next
     epoch boundary and the chain stalls at finalized tip `(H_stall, Hash(H_stall))`.
     - **Hard-fork safety boundary (`< 8` intact / `>= 17` amnesiac):** If
       **fewer than 8** active committee delegates retain an intact durable
       `eManagerDB` journal (`>= 17` of 24 amnesiac), quorum intersection with a
       pre-stall 17-delegate lock/commit quorum is lost (`17 + 7 - 24 = 0`), so
       no certificate can prove absence of a conflicting pre-stall commit. In
       that `>= 17`-amnesiac catastrophe, `ResumeHorizonCertificate` recovery is
       **strictly invalid/forbidden** and recovery **requires an explicit hard fork**
       pinning the canonical chain tip.
     - When **at least 8** active committee delegates retain intact durable
       journals (`journalIntact == true`, `8..16` amnesiac), recovery proceeds
       via a **17-of-24 `ResumeHorizonCertificate`** carrying per-signer journal
       and lock attestations:

     ```text
     ResumeHorizonSignerEntry = candidateID(20) || uint8(signerRole)
                              || uint64(generation) || bool(journalIntact)
                              || uint32(lockedRound) || lockedHash(32)
                              || slhSignature(16224)

     ResumeHorizonCertificate = uint64(stalledHeight) || stalledBlockHash(32)
                              || uint64(resumeHeight) || uint32(minResumeRound)
                              || uint64(epochNum) || uint64(nonce) || reasonHash(32)
                              || uint32(signerCount)
                              || concat_sorted(ResumeHorizonSignerEntry)
     ```

     - Signed by **`17 <= signerCount <= 24` distinct active members** of the
       `EpochCommitteeRecord` for `epochNum = EpochNum(resumeHeight)`, sorted
       strictly ascending by `candidateID`, using `signerRole = 0x02`
       (`consensusSubRootPK`, `generation = subRootGeneration`) or
       `signerRole = 0x01` (`rootPubKey`, `generation = rootGeneration`, or
       post-quarantine backup equivalents §2/§3.3) under FIPS 205 context
       `IoTeX-PQ-Resume-Horizon-v1` (26 B) over `RESUME_HORIZON` (§7), which
       cryptographically binds each signer's own `(candidateID, journalIntact, lockedRound, lockedHash)`
       under unquarantined `TIER_2_ANCHOR` algorithms.
     - **Mandatory intact-signer and lock-preservation invariants:**
       1. `stalledHeight == H_stall` (canonical finalized tip),
          `stalledBlockHash == Hash(H_stall)`, `resumeHeight == H_stall + 1`,
          `nonce == _resumeHorizon.nextNonce`, and **`minResumeRound`** strictly
          greater than any round reachable before the stall (computed from
          `RoundInfo(H_stall + 1, coordinationTimeNano)` after waiting at least
          one full round window past the stall so `minResumeRound > maxPreCrashRound`,
          preventing same-`(height, round, kind)` double signing).
       2. **At least 8 verified signers MUST attest `journalIntact == true`**
          (`count(journalIntact == true) >= 8`). Any certificate with fewer than
          8 `journalIntact == true` signers is **consensus-invalid**.
          *(Out-of-model safety limit: `>= 8` `journalIntact == true` signers
          guarantees intersection with a pre-stall 17-delegate quorum only under
          the assumption that those `journalIntact` signers are honest; a
          scenario combining `>= 1` equivocating intact signer with `>= 10`
          amnesiac delegates is outside the BFT fault assumption and is not
          covered by `ResumeHorizonCertificate` safety.)*
       3. Every amnesiac signer (`journalIntact == false`) MUST sign
          `lockedRound = 0` and `lockedHash = 0^32`. Every intact signer
          (`journalIntact == true`) MUST sign its exact durable `_lockStateKey`
          at `resumeHeight` (`lockedRound = 0, lockedHash = 0^32` if unlocked;
          otherwise `lockedHash != 0^32` and `lockedRound < minResumeRound`, and
          intact nodes MUST persist the full locked `Block` bytes alongside
          `_lockStateKey` in `eManagerDB`). Reject any certificate where
          `lockedHash == 0^32 && lockedRound != 0`, `lockedRound >= minResumeRound`
          when `lockedHash != 0^32`, or two `journalIntact == true` signers
          attest the same `lockedRound` with conflicting non-zero `lockedHash`.
       4. **Mandatory re-proposal of highest attested lock:** Let `S_locked` be
          all `journalIntact == true` entries with `lockedHash != 0^32`. If
          `S_locked` is non-empty, let `(r_max, H_max)` be the entry with the
          maximum `lockedRound`. Every recovering validator loading the
          `ResumeHorizonCertificate` MUST initialize its local consensus lock at
          `resumeHeight` to `(r_max, H_max)`, and **the first proposal at or
          after `minResumeRound` MUST re-propose the unmodified locked block
          `B_lock` (`B_lock.HashBlock() == H_max`)** (unless and until released
          by a valid 17-of-24 `UNLOCK_QUORUM` at `pouRound >= minResumeRound`).
       5. **Mandatory `SubmitResumeHorizon` (`ActionCore = 65`) in the first
          resumed block and normative handler validation:** `SubmitResumeHorizon`
          is **mandatory** on-chain in the first freshly minted resumed block —
          specifically at `resumeHeight` (`H_stall + 1`) when `S_locked` is empty
          (or unlocked at `pouRound >= minResumeRound`), or at `resumeHeight + 1`
          (`H_stall + 2`, verifying `GetBlockHash(resumeHeight) == H_max`) when
          `resumeHeight` commits the immutable pre-stall locked block `B_lock`
          (`HashBlock == H_max`, whose pre-stall `BlockBody` cannot be mutated).
          Validators resuming under a `ResumeHorizonCertificate` MUST reject that
          first freshly minted resumed block unless `BlockBody.Actions` includes
          a valid, succeeding `SubmitResumeHorizon` action. On-chain validation
          of `SubmitResumeHorizon` MUST enforce:
          - Canonical protobuf size `size <= MAX_CHECKPOINT_TX_SIZE` (`400,000` B),
            at most `MAX_RESUME_HORIZONS_PER_BLOCK = 1` per block, and intrinsic
            gas `G_BASE + G_CHECKPOINT_BYTE * size + signerCount * G_SLH_VERIFY` (§9);
          - Against `ResumeHorizonState` (`_resumeHorizon = 25`, absent record has
            `nextNonce = 0, lastStalledHeight = 0`): require
            `nonce == state.nextNonce`, `resumeHeight == stalledHeight + 1`,
            `epochNum == EpochNum(resumeHeight)`, `stalledHeight > state.lastStalledHeight`
            (when `state.nextNonce > 0`), `stalledBlockHash == GetBlockHash(stalledHeight)`,
            and `currentHeight ∈ {resumeHeight, resumeHeight + 1}` (requiring
            `GetBlockHash(resumeHeight) == H_max` and `H_max != 0^32` whenever
            `currentHeight == resumeHeight + 1`);
          - `17 <= signerCount <= 24` strictly ascending active `candidateID`s in
            `EpochCommitteeRecord(epochNum)`, `count(journalIntact == true) >= 8`,
            lock-consistency rules (3) above, and `signerCount` valid FIPS 205
            `RESUME_HORIZON` signatures (`IoTeX-PQ-Resume-Horizon-v1`, 26 B)
            verified against `effectiveSubRoot` (`0x02`, `subRootGeneration`) or
            `effectiveRoot` (`0x01`, `rootGeneration`); and
          - Persist `ResumeHorizonState { nextNonce: state.nextNonce + 1, lastStalledHeight: stalledHeight, lastResumeHeight: resumeHeight, lastMinResumeRound: minResumeRound }`
            under `_resumeHorizon = 25` and emit `ResumeHorizonSubmitted`.
     - **Operator SOP:** (1) Confirm at least 8 active committee validators have
       intact `eManagerDB` journals (`< 8` intact requires a hard fork) and
       identical finalized `(H_stall, Hash(H_stall))`; (2) each recovering
       validator discards any prior XMSS RAM state, generates a fresh XMSS tree,
       and selects `subtreeSeq` strictly above parent-state `highestSeq` within
       `MAX_SUBTREE_SEQ_STEP` (registering it via `op = 7` in the first freshly
       minted block); (3) collect 17..24 `RESUME_HORIZON` attestations (including
       `>= 8` `journalIntact == true` signers and any locked block `B_lock` for
       `(r_max, H_max)`), assemble `ResumeHorizonCertificate`, and load it via
       `--qcon-resume-cert`; (4) every recovering `PreSignGuard` writes a durable
       pre-sign reservation with `MaxHeight = H_stall + 1`,
       `MaxRound = minResumeRound - 1`, and lock `(r_max, H_max)` if `S_locked`
       is non-empty; (5) re-propose `B_lock` at `(H_stall + 1, minResumeRound)`
       when `H_max != 0^32` and include mandatory `SubmitResumeHorizon`
       (`ActionCore = 65`) in the first freshly minted resumed block.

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
  `submitResumeHorizon = 65`, `liftElectionFreeze = 78` (§3.1 Unified Allocation Table).

```protobuf
message SubmitEpochCheckpoint {
  bytes checkpoint = 1;
  bool isFallback = 2; // false = EpochFinalityCheckpoint (epoch e); true = FallbackEpochCheckpoint (epoch >= e+1)
}
message SubmitResumeHorizon {
  bytes certificate = 1; // mandatory 17/24 ResumeHorizonCertificate payload in first resumed block (§4.2)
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
each epoch `e` delegate's **`effectiveSubRoot` at signing time** (evaluated
against the guard frozen in `EpochCommitteeRecord(e)` and the parent state at
`SubmitEpochCheckpoint` execution height — normally the frozen
`consensusSubRootPK`, or cutting over to the frozen `backupSubRootPK` when
`subRootAlgID` was quarantined at a height `H_q` inside epoch `e` or before
checkpoint submission, §2). Cold roots do not substitute for these primary
checkpoint signatures. Normal non-quarantine key rotations in later epochs must
not change the historical checkpoint verification key. Nodes MUST preserve the
ability to finish the outgoing epoch checkpoint before retiring a key.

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
  - **Deterministic persistence of per-epoch `SMT-256` root at `H_e` (`_epochSMTRoot = 24`):**
    At the end of executing every epoch-terminal block `H_e = EpochStartHeight(e + 1) - 1`
    (in deterministic protocol `PreCommit`, after all `H_e` actions and
    `_epochCommittee[e + 1] = EpochCommitteeRecord(e + 1)` writes have been
    applied to `SMT-256`), the protocol snapshots `R_e = SMT256.Root()` as epoch
    `e`'s `epochStateCommitment` and **persists `R_e` (32 raw bytes) in consensus
    state under `_epochSMTRoot = 24` (`key = uint64_be(e)`)** as part of `H_e`'s
    committed state (applying the `_epochSMTRoot[e] = R_e` write into the
    incremental `SMT-256` accumulator immediately after snapshotting `R_e`, so
    `R_e` has zero self-referential circularity while `_epochSMTRoot[e]` is itself
    committed in `R_{e+1}` and all subsequent epoch `SMT-256` roots). Whenever
    `SubmitEpochCheckpoint` (`ActionCore = 63`, primary or fallback) executes at
    any later height `>= H_e + 2`, validators verify
    `checkpoint.epochStateCommitment == _epochSMTRoot[e]` and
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
   duplicates, nonmembers, inactive/zeroed slots, and stale fields; require at least
   **17** distinct active identities from the `activeCount` (`17 <= activeCount <= 24`)
   active snapshot members (accumulated on-chain via per-delegate `attestQuarantine` /
   `attestVetoPromotion` transactions in `IIP-67` §3.3 / §5.3 so 17 SLH-DSA signatures
   never exceed the 48 KiB EVM execution-data limit); reject the advisory 17-signer
   path for `TIER_2_ANCHOR` schemes and reject `0x0000` classical authority for
   `TIER_2_ACTIVE` or `TIER_2_ANCHOR` schemes (`IIP-67` §5.3); verify **per-role
   surviving anchor availability** (§2); and increment `quarantineNonce` atomically on
   execution. New actions MUST NOT accept the v1 digest.

2. **Epoch-start snapshot and fixed 24-slot `validatorSetHash` (aligned with `IIP-67` §5.3(2)).**
   Install an authenticated epoch-start identity, key, and activation-stage snapshot
   before the epoch's first transaction. **`validatorSetHash` MUST always hash all 24
   fixed committee slots (`slot = 0..23`) in consensus-installed proposer order**
   (never signature arrival order, and never truncating to `0..activeCount-1`):

   ```text
   validatorSetHash = keccak256(
       "IoTeX-IIP66-EpochValidatorSet-v1" || uint64_be(epoch)
       || uint8(activeCount)
       || concat_{slot=0..23}(
            uint8(slot) || bytes20(operatorAddr)
            || uint16_be(quarantineAuthAlgId)
            || bytes32(quarantineAuthKeyHash)))
   ```

   - **Inactive/empty slots:** Whenever a degraded committee (`17 <= activeCount < 24`,
     §1) leaves one or more of the 24 epoch slots unfilled, each inactive slot MUST be
     encoded in `slot = 0..23` as **`operatorAddr = 0^20`, `quarantineAuthAlgId = 0`,
     and `quarantineAuthKeyHash = 0^32`**, and `CipherRegistry` MUST reject any
     attestation referencing an inactive slot.
   - **`activeCount`:** MUST equal the exact count of non-zero active slots and satisfy
     **`17 <= activeCount <= 24`** (counting only active unrevoked PQ-authorized seats
     at Stage B+); all non-zero `operatorAddr` values MUST be distinct.
   - `quarantineAuthKeyHash = keccak256(canonicalPublicKeyBytes)` for active slots
     (`0^32` for inactive slots), where classical public keys use 65-byte uncompressed
     SEC1 encoding and `SLH-DSA-SHA2-192s` / `SLH-DSA-SHAKE-192s` use their canonical
     48-byte encoding. At and after `QConDualHeight` (Stage B), each active slot
     selects that delegate's **`effectiveSubRoot` and its `quarantineAuthAlgId`**
     (any active, unquarantined `TIER_2_ANCHOR` with
     `anchorRoles & ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT != 0`, i.e.,
     `anchorRoles & 0x02`, matching `IIP-67` §5.3(3)). Stage and complete key
     bytes MUST be authenticated snapshot metadata;
     `validatorSetHash` commits to the selected authority projection and MUST NOT be
     aliased to `nextEpochCommitteeRoot` or a mutable parent-state key lookup. An
     executing attestation MUST additionally reject currently revoked or quarantined
     authority; snapshot pinning is not a bypass. Old-epoch attestations expire at the
     epoch boundary even if the same identities recur. Stage changes affecting this
     profile MUST occur at an epoch boundary.

3. **Stage B+ (`QConDualHeight`) signing (`effectiveSubRoot` anchor with `anchorRoles & 0x02`, pure FIPS 205).**
   At and after `QConDualHeight` (Stage B), every epoch snapshot MUST select for
   each active slot its **`effectiveSubRoot` and its corresponding
   `quarantineAuthAlgId`** — any active, unquarantined `TIER_2_ANCHOR` carrying
   `anchorRoles & ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT != 0` (`anchorRoles & 0x02`,
   initially `0x0012` `SLH-DSA-SHA2-192s`, or `0x0022` `SLH-DSA-SHAKE-192s`
   after backup cutover or governance activation, matching `IIP-67` §5.3(3)
   rather than hardcoding `0x0012`; or an explicitly enrolled dedicated
   semi-cold `quarantineAuthKey` under such an active anchor if configured by a
   deployment profile that separates online consensus from governance quarantine
   without altering `D`). Reject `0x0000`
   without fallback, including otherwise well-formed attestations created before
   the boundary. Require at least 17 distinct active members of the `17..24`-member
   snapshot using FIPS 205 **pure** signing under each slot's snapshot-pinned
   `quarantineAuthAlgId` over the 32-byte `D`, using
   the exact **22-byte** ASCII context `IoTeX-PQ-Quarantine-v1` (outer FIPS 205
   pure-mode framing begins `0x00 || 0x16 || ctx`). Reject hash/prehash mode
   substitutions and consensus XMSS leaf signatures for this backstop.
   *Key-role note:* using online/HSM `effectiveSubRoot` enables sub-hour emergency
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

#### 6.2 `EmergencyElectionFreeze` and `LiftElectionFreeze` (Post-Break Election Capture Defense)

To defeat post-break election capture before `IIP-64 §6.2`'s emergency account-hold
fork deploys (which takes 48 hours to 2 weeks, versus ~1 hour / 1,440 blocks for
a Roll-DPoS poll shift), `ActionCore` tags `64` and `78` provide an immediate,
replay-protected, entrenchment-bounded on-chain circuit breaker
**`EmergencyElectionFreeze`** and explicit lift action **`LiftElectionFreeze`**:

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
  uint32 signerRole = 2;          // 0x01 = cold root, 0x02 = consensus sub-root (or post-quarantine backup §2)
  uint64 generation = 3;          // rootGeneration for 0x01; subRootGeneration for 0x02
  bytes slhSignature = 4;         // 16,224 bytes over ELECTION_FREEZE or LIFT_ELECTION_FREEZE
}
```

**Normative rules for `EmergencyElectionFreeze` and `LiftElectionFreeze`:**
1. **Normative `PollSnapshotHeight(e)`, replay protection, extension/cooldown inheritance, and cross-episode cumulative cap:**
   Define **`PollSnapshotHeight(e) = EpochStartHeight(e) - 1`** (the exact
   terminal block height `H_{e-1}` of epoch `e - 1` for `e >= 2`, and `0` for
   `e = 1`), i.e., the exact deterministic poll snapshot height consumed at the
   start of epoch `e`.
   Let `state` be the `ElectionFreezeState` stored under `_electionFreeze = 22`
   (an absent record has `active = false, freezeNonce = 0, cumulativeFrozenBlocks = 0, lastFreezeEndHeight = 0`),
   let `isCurrentlyFrozen = state.active && currentHeight < state.freezeUntilHeight`,
   and let `inCooldown = !isCurrentlyFrozen && state.lastFreezeEndHeight > 0 && currentHeight < state.lastFreezeEndHeight + FREEZE_COOLDOWN`
   (using checked addition, with **`FREEZE_COOLDOWN = 34,560` blocks** = `24`
   epochs of unfrozen polls at `1,440` blocks/epoch under `ParamsV1`).
   - In all cases, require `epoch == currentEpoch`, `freezeNonce == state.freezeNonce`,
     `0 < snapshotHeight < currentHeight`, `snapshotHash == GetBlockHash(snapshotHeight)`,
     and `currentHeight < freezeUntilHeight <= currentHeight + MAX_EMERGENCY_FREEZE_BLOCKS`
     (`MAX_EMERGENCY_FREEZE_BLOCKS = 483,840`, ~14 days at 2.5 s/block).
   - **Fresh freeze episode outside cooldown (`!isCurrentlyFrozen && !inCooldown`):**
     Require `snapshotHeight` (which sets `preTriggerPollHeight = snapshotHeight`)
     to equal **`PollSnapshotHeight(epoch)`** OR **`PollSnapshotHeight(epoch - 1)`**
     (when `epoch > 1`). Arbitrary older poll snapshots MUST be rejected
     (`ErrGuardMismatch`). Set `effectiveTriggerHeight = currentHeight`,
     `effectivePreTriggerPollHeight = snapshotHeight`,
     `newCumulativeFrozenBlocks = freezeUntilHeight - currentHeight`, and
     `newLastFreezeEndHeight = freezeUntilHeight`.
   - **Active-freeze extension (`isCurrentlyFrozen`):**
     While a freeze is active, accept **ONLY** an extension that:
     (a) **preserves the original `state.triggerHeight` and `state.preTriggerPollHeight`**
     (requiring `snapshotHeight == state.preTriggerPollHeight` and
     `snapshotHash == GetBlockHash(state.preTriggerPollHeight)`, keeping
     `effectiveTriggerHeight = state.triggerHeight` and
     `effectivePreTriggerPollHeight = state.preTriggerPollHeight` immutable), AND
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
     Verify **17 to 24** distinct active members of `EpochCommitteeRecord(epoch)`,
     sorted strictly ascending by `candidateID`, each signing `ELECTION_FREEZE` (§7)
     under FIPS 205 pure context `IoTeX-PQ-Election-Freeze-v1` (27 B) with an
     unquarantined `TIER_2_ANCHOR` key:
     - When `newCumulativeFrozenBlocks <= MAX_EMERGENCY_FREEZE_BLOCKS`,
       each signer MAY use either `signerRole = 0x02` (active `effectiveSubRoot`
       with `generation == subRootGeneration`) or `signerRole = 0x01` (active
       `effectiveRoot` with `generation == rootGeneration`).
     - **Cumulative cap & entrenchment guard:** Once `newCumulativeFrozenBlocks`
       exceeds `MAX_EMERGENCY_FREEZE_BLOCKS`
       (`newCumulativeFrozenBlocks > MAX_EMERGENCY_FREEZE_BLOCKS`), any further
       extension or re-trigger within `FREEZE_COOLDOWN` **MUST carry at least 17
       distinct active committee cold-root signatures (`signerRole = 0x01`,
       verified against live parent-state `effectiveRoot` and
       `rootGeneration`)**; any `signerRole = 0x02` sub-root signature MUST be
       rejected (`ErrGuardScope`).
2. **State transition on `EmergencyElectionFreeze`:** Writes `ElectionFreezeState`
   under `_electionFreeze = 22` with `active = true`,
   `triggerHeight = effectiveTriggerHeight`,
   `preTriggerPollHeight = effectivePreTriggerPollHeight`, `freezeUntilHeight`,
   `frozenEpoch = epoch`, `reasonHash`, **`freezeNonce = state.freezeNonce + 1`**
   (monotonic across episodes; never reset on expiry or lift),
   **`cumulativeFrozenBlocks = newCumulativeFrozenBlocks`**, and
   **`lastFreezeEndHeight = newLastFreezeEndHeight`**.
3. **Deterministic delegate selection from `triggerHeight + 1` until `freezeUntilHeight`
   (or until lifted via `LiftElectionFreeze` or an `IIP-64 §6.2` emergency hold fork):**
   - Anchor baseline candidates and election vote weights to the finalized
     snapshot at `preTriggerPollHeight`.
   - **Ignore ALL post-trigger ECDSA-only stake & registration mutations (both
     additions and subtractions):** Any `StakeCreate`, `StakeAddDeposit`,
     `StakeChangeCandidate`, `StakeRestake`, **`StakeUnstake` (`Unstake`)**,
     **`StakeWithdraw` (`Withdraw`)**, **`StakeTransferOwnership` (`TransferStake`)**,
     `StakeMigrate`, or unconsented `CandidateEndorsement` / `Revoke` on an
     unguarded bucket (or on a bucket guarded at or after `triggerHeight`), as
     well as any `CandidateRegister` or candidate guard binding occurring at
     `height >= triggerHeight` and any contract-staking deltas from non-PQ-guarded
     sources occurring at `height >= triggerHeight`, **MUST be ignored when
     computing candidate election vote weights and poll snapshots**. Unmigrated
     voters' election weights remain frozen at their exact `preTriggerPollHeight`
     values so compromised ECDSA keys can neither inflate Sybil candidates nor
     strip honest incumbents via forged unstakes, withdrawals, or transfers.
   - **Admit ONLY pre-trigger PQ-guarded weight changes via immutable `firstBoundHeight`:**
     Weight updates from buckets whose `IIP-65` `BucketGuard` / `BucketGuardV2`
     has an immutable initial bind height strictly before `triggerHeight`
     (**`bucketGuard.firstBoundHeight < triggerHeight`**, never mutable `boundHeight`
     which resets on `ROTATE` / `TRANSFER + newGuard`, authorized by `GuardedBucketOp`)
     and candidate lifecycle/self-stake updates on candidates whose
     `CandidateGuardRecord` was initially bound strictly before `triggerHeight`
     (**`candGuard.firstBoundHeight < triggerHeight`**, authorized by
     `GuardedCandidateOp` or scheduled `IIP-61` deactivation exits) apply
     deterministically on top of the `preTriggerPollHeight` snapshot.
4. **Explicit `LiftElectionFreeze` (`ActionCore = 78`) and natural expiry:**
   `LiftElectionFreeze` requires an active freeze (`isCurrentlyFrozen == true`),
   `epoch == currentEpoch`, `freezeNonce == state.freezeNonce`, and **17 to 24**
   distinct active members of `EpochCommitteeRecord(epoch)` sorted strictly
   ascending by `candidateID`, each signing `LIFT_ELECTION_FREEZE` (§7) under
   FIPS 205 pure context `IoTeX-PQ-Election-Lift-v1` (25 B) with
   `signerRole ∈ {0x01, 0x02}` (matching live parent-state `rootGeneration` /
   `subRootGeneration` and unquarantined `TIER_2_ANCHOR` authority). On success,
   let `unused = state.freezeUntilHeight - currentHeight`, update
   `state.cumulativeFrozenBlocks = (state.cumulativeFrozenBlocks > unused ? state.cumulativeFrozenBlocks - unused : 0)`,
   set `state.active = false`, `state.freezeUntilHeight = currentHeight`,
   `state.lastFreezeEndHeight = currentHeight`,
   `state.reasonHash = reasonHash`, increment `state.freezeNonce = state.freezeNonce + 1`,
   and emit `ElectionFreezeLifted`. Once lifted (or once `currentHeight >= freezeUntilHeight`
   or `IIP-64 §6.2`'s emergency account hold takes effect), normal poll
   calculation resumes from the next block while retaining `state.freezeNonce`,
   `state.cumulativeFrozenBlocks`, and `state.lastFreezeEndHeight` (so any
   re-trigger within `FREEZE_COOLDOWN` inherits the cumulative budget and
   original `preTriggerPollHeight`).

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
| `IoTeX-PQ-Peer-Cert-v2` | `PEER_CERT` | 21 B |
| `IoTeX-PQ-Quarantine-v1` | `QUARANTINE` | 22 B |
| `IoTeX-P2P-Exporter-Auth-v1` | P2P RFC 9266 exporter channel binding (§8) | 26 B |
| `IoTeX-PQ-Election-Freeze-v1` | `ELECTION_FREEZE` (§6.2) | 27 B |
| `IoTeX-PQ-Election-Lift-v1` | `LIFT_ELECTION_FREEZE` (§6.2) | 25 B |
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
each delegate signs using its snapshot-pinned `effectiveSubRoot` and
`quarantineAuthAlgId` (an active `TIER_2_ANCHOR` with `anchorRoles & 0x02`,
initially `0x0012`) with `IoTeX-PQ-Quarantine-v1` (22 B); strictly before
`QConDualHeight`, the snapshot sets `0x0000` and enforces the §6.1 EIP-191
transitional profile.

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

PEER_CERT = qconDomain(32) || candidateID(20) || uint64(subRootGeneration)
          || uint8(nodeRole) || peerIdentityHash(32) || tlsEphemeralSPKIHash(32)
          || uint64(notBeforeUnix) || uint64(notAfterUnix)
          || uint32(transportAlgID) || bytes(transportPubKey)

ELECTION_FREEZE = qconDomain(32) || uint64(epochNum) || uint64(freezeNonce)
                || uint64(snapshotHeight) || snapshotHash(32)
                || uint64(freezeUntilHeight) || reasonHash(32)

LIFT_ELECTION_FREEZE = qconDomain(32) || uint64(epochNum) || uint64(freezeNonce)
                     || uint64(triggerHeight) || reasonHash(32)

RESUME_HORIZON = qconDomain(32) || uint64(stalledHeight) || stalledBlockHash(32)
               || uint64(resumeHeight) || uint32(minResumeRound)
               || uint64(epochNum) || uint64(nonce) || reasonHash(32)
               || candidateID(20) || bool(journalIntact)
               || uint32(lockedRound) || lockedHash(32)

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
| 2 | `newOwner(20) \|\| bool(hasNewRoot) \|\| [uint32(rootAlgID) \|\| bytes(rootPubKey)] \|\| bool(hasNewSubRoot) \|\| [uint32(subRootAlgID) \|\| bytes(consensusSubRootPK)]` (brackets iff respective bool is `1`) |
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
2. **Permitted signing identities, Stage B+ TOFU prohibition, and top `36 + K` pre-connection:**
   - **Stage B+ TOFU prohibition (`>= QConDualHeight`):** Trust-on-first-use
     (TOFU / `bounded-TOFU`) peer keys are **strictly forbidden** at and after
     `QConDualHeight` (`Stage B` and `Stage C`), because unauthenticated first
     contact after a classical break allows trivial MITM key substitution. Every
     consensus validator or sentry peer MUST authenticate via an on-chain
     candidate guard authority or an explicit operator-configured static public-key
     pin (`staticPinnedPQPeers`, e.g., for private validator↔own-sentry pairing).
   - **Parent-state top `NumCandidateDelegates + K` (`36 + K`) pre-connection:**
     On-chain peer membership checks MUST admit any guarded candidate ranked
     within the **vote-ranked top `NumCandidateDelegates + K` (`36 + K`, top `48`
     under `ParamsV1`, §1) of live parent consensus state** (with non-empty active
     `effectiveSubRoot` and matching `subRootGeneration`), in addition to active
     members of `EpochCommitteeRecord(currentEpoch)`. This enables standby and
     incoming next-epoch delegates to pre-connect across epoch boundaries without
     causing an epoch-boundary re-handshake storm.
   - **Validator direct / statically pinned mode:** `algID` is an active
     `TIER_2_ANCHOR` `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT` (`0x02`) scheme (`0x0012`
     `SLH-DSA-SHA2-192s`, or `0x0022` once activated), `pubKey` (48 B) is either
     the candidate's active `effectiveSubRoot` or an explicit static entry in
     `staticPinnedPQPeers` (never TOFU), signing the 32-byte `E` with FIPS 205
     pure context `IoTeX-P2P-Exporter-Auth-v1` (26 B).
   - **Delegated sentry / P2P mode (`PEER_CERT` `-v2` PQ transport key binding):**
     The candidate's `effectiveSubRoot` signs a `PEER_CERT` (§7, FIPS 205 context
     **`IoTeX-PQ-Peer-Cert-v2`**, 21 B; `-v1` MUST be rejected) binding
     `subRootGeneration == liveParentGuard.subRootGeneration`,
     `nodeRole ∈ {0=validator, 1=sentry}`,
     `peerIdentityHash = SHA-256(signerPeerID)`,
     `tlsEphemeralSPKIHash = SHA-256(tlsPeerSPKI)`,
     `notBeforeUnix <= now <= notAfterUnix` (`notAfterUnix - notBeforeUnix <= 86,400 s`),
     **AND `uint32(transportAlgID) || bytes(transportPubKey)`**. Verifiers MUST
     require **`PQAuthFrame.algID == PEER_CERT.transportAlgID` (an active
     `TIER_2_ANCHOR` scheme) AND exact byte equality
     `PQAuthFrame.pubKey == PEER_CERT.transportPubKey`** before verifying
     `PQAuthFrame.sig` over `E` under `IoTeX-P2P-Exporter-Auth-v1`, preventing a
     quantum attacker who extracts classical libp2p/TLS keys from replaying a
     captured `PEER_CERT` with an attacker-chosen PQ key. Alternatively,
     `effectiveSubRoot` signs a dedicated P2P `SubtreeCert` (`signerRole = 0x03`,
     `subRootGeneration == liveParentGuard.subRootGeneration`, `startEpoch..endEpoch`,
     strictly forbidden in §5/§7 consensus transcripts) whose P2P `XMSS` key
     (`PQAuthFrame.pubKey == SubtreeCert.xmssPubKey`) signs `E` directly with
     durably non-reused P2P leaf indices kept strictly disjoint from consensus
     trees.
3. **Normative initiator-first ordering, initiator dial backoff & leaf budget, and 1-epoch PSK re-auth:**
   - The **initiator (dialer, `"client"`) MUST send its `PQAuthFrame` first**
     (carrying `sig` over `E` with `role = "client"`).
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
   - **Initiator DoS defense (per-peer dial backoff & P2P XMSS leaf budget):**
     To prevent a malicious listener or RST-injecting MITM that completes TLS and
     drops the connection from exhausting initiator `SLH-DSA` CPU or draining a
     65,536-leaf P2P XMSS tree across redials, initiators MUST enforce
     **exponential per-peer / per-endpoint dial backoff** (initial `>= 2 s`,
     doubling on consecutive failed/dropped handshakes up to `>= 120 s` with
     jitter) AND a **strict P2P XMSS (`signerRole = 0x03`) leaf budget**
     (`<= 4` leaves/minute per target peer and `<= 128` leaves/minute node-wide,
     deferring redials when the budget is full).
   - **Fast reconnect via 256-bit exporter-derived PSK (`<= 1` epoch):** After a
     full mutual PQ-authenticated handshake succeeds between two peers, both
     endpoints MAY derive a 256-bit session-resumption key from that session's
     RFC 9266 exporter:
     `K_reauth = TLS.ExportKeyingMaterial("EXPORTER-iotex-p2p-reauth-psk-v1", bytes(clientPeerID) || bytes(serverPeerID) || clientCandidateID(20) || serverCandidateID(20), 32)`,
     indexed by `ticketID = SHA-256("IoTeX-P2P-TicketID-v1" || K_reauth)` and
     valid for **at most 1 epoch (`<= 3,600 s` / `1,440` blocks)** — evicted
     immediately if either peer's `subRootGeneration` changes, `effectiveSubRoot`
     is revoked/quarantined, or the peer leaves the top `36 + K` + active
     committee set. Within that `<= 1`-epoch window, a reconnect over a fresh
     `X25519MLKEM768` TLS 1.3 handshake (`E_new`) MAY send `PQAuthFrame` with
     `algID = 0xFF01` (`P2P_REAUTH_HMAC_SHA256`, transport-local `uint16 <= 65535`,
     strictly rejected in all on-chain `CipherRegistry` and consensus contexts),
     `pubKey = ticketID(32)`,
     and `sig = HMAC-SHA256(K_reauth, "IoTeX-P2P-PSK-Reauth-v1" || bytes(role) || E_new)`
     (initiator-first, verified before responder replies), completing mutual
     re-authentication with **zero `SLH-DSA` signing and zero P2P XMSS leaf burn**.
   - Signers MUST always derive `E` from their own local `tls.ConnectionState`
     and MUST NEVER sign a remote-supplied exporter.
   - Enforce pre-authentication per-IP and per-peer connection quotas, a
     `10–15 s` mutual-auth handshake timeout, bounded message sizes, certificate
     revocation closing or re-authenticating affected live sessions, and the
     **`MAX_UNREGISTERED_INLINE_CERTS_PER_CANDIDATE_EPOCH = 2`** gossip and
     local cache admission cap on unregistered inline `SubtreeCert`s (§4.1;
     strictly relay/cache admission policy, never consensus proposal/footer/block
     validity) so Byzantine delegates cannot
     flood peers with unbounded fresh `SubtreeCert` verifications.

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
| `G_CHECKPOINT_BYTE` | 16 per byte (`SubmitEpochCheckpoint`, `EmergencyElectionFreeze`, `LiftElectionFreeze`, `SubmitResumeHorizon`; EIP-2028 calldata equivalence) |
| `MAX_QCAND_SIZE` | 65,536 bytes (`GuardedCandidateOp` / `BindCandidateGuard`) |
| `MAX_CHECKPOINT_TX_SIZE` | 400,000 bytes (`SubmitEpochCheckpoint`, `EmergencyElectionFreeze`, `LiftElectionFreeze`, `SubmitResumeHorizon`) |
| `MAX_QCAND_VERIFICATIONS_PER_BLOCK` | 32 action verifications |
| `MAX_INLINE_CERTS_PER_BLOCK` | 24 distinct new certificates |
| `MAX_UNREGISTERED_INLINE_CERTS_PER_CANDIDATE_EPOCH` | 2 unregistered inline certificates per `(candidateID, epoch)` (gossip and local cache admission policy only; never consensus validity, §4.1) |
| `MAX_CHECKPOINTS_PER_BLOCK` | 1, with at most 24 signatures (`SubmitEpochCheckpoint`) |
| `MAX_FREEZE_ACTIONS_PER_BLOCK` | 1, with at most 24 signatures (`EmergencyElectionFreeze` / `LiftElectionFreeze`) |
| `MAX_RESUME_HORIZONS_PER_BLOCK` | 1, with at most 24 signatures (`SubmitResumeHorizon`) |
| `QCON_RANK_WINDOW_SLACK` (`K`) | 12 (vote-ranked top `36 + 12 = 48` eligibility window, §1) |
| `MIN_GUARDED_VOTE_BPS` | 6,700 bps (`67.00%` of active top-36 vote weight in `IIP-65` guarded buckets / protected self-stake at Stage C `H_sched`, §1) |
| `MAX_SUBTREE_EPOCHS` | 8 |
| `MAX_SUBTREE_SEQ_STEP` | 65,536 (`2^16`) |
| `CHECKPOINT_FALLBACK_DELAY` | 720 blocks (`~30 min` after `H_e + 2`) |
| `MAX_EMERGENCY_FREEZE_BLOCKS` | 483,840 blocks (`~14 days` at 2.5 s/block) |
| `FREEZE_COOLDOWN` | 34,560 blocks (`24` epochs of unfrozen polls at `1,440` blocks/epoch; §6.2) |
| `FINALITY_RETENTION_EPOCHS` | 720 |
| `QCON_MAX_DEADLINE_WINDOW` | 100,800 blocks |

For `BindCandidateGuard` and `GuardedCandidateOp`:
`gas = G_BASE + G_BYTE * size + k * G_SLH_VERIFY`. `size` is the exact length
of the canonical protobuf action, including all signatures and nested messages,
excluding the `ActionCore`/envelope and ABI wrapper. Canonical encoding (§2)
makes this independent of encoder choice. Each scalar costs its minimal tag
varint plus its minimal value varint, and each present length-delimited field
costs tag varint plus length varint plus content; omit defaults. Check size and
arithmetic overflow before verification (`size <= MAX_QCAND_SIZE`).
For all 17-to-24 committee multi-signature actions — `SubmitEpochCheckpoint`
(`ActionCore = 63`), `EmergencyElectionFreeze` (`ActionCore = 64`),
`SubmitResumeHorizon` (`ActionCore = 65`), and `LiftElectionFreeze`
(`ActionCore = 78`) — enforce `size <= MAX_CHECKPOINT_TX_SIZE` (`400,000` bytes)
and charge:
`gas = G_BASE + G_CHECKPOINT_BYTE * size + k * G_SLH_VERIFY`
(`17 <= k <= 24` SLH verifications, `~10.0M` gas at `24` signers, fitting
comfortably within IoTeX's `25,000,000` block gas limit).

`k` is determined structurally: `BIND` (and Stage C `CandidateRegister`) has one
root verification, `+1` if a sub-root is present, and `+1` if
`endorserConsentSig` is present; **`PUBLISH_SUBTREE_CERT` (`op = 7`) has `k = 1`**
(certificate issuer signature alone, with no cold-root `CAND_CALL` verification);
ordinary single-sig guarded ops (`1, 2 without newRootGuard, 3 without endorserConsentSig, 4, 5, 6 with empty sub-root, 9, 10, 11 clearing both backups`)
have `k = 1`; transfer with `newRootGuard` (`+1` if replacement sub-root supplied),
rotation (`+1` if replacement sub-root supplied), non-empty sub-root installation
(`op = 6`), and `ACTIVATE_SELF_STAKE` with `endorserConsentSig` each have `k = 2`
(or `k = 3` when atomically replacing both root and sub-root); and
`SET_BACKUP_KEYS` (`op = 11`) has `k = 1 + (1 if backupRootPK != empty) + (1 if backupSubRootPK != empty)`
(`k ∈ {1, 2, 3}`). Charge these costs even for failed signatures or early
deterministic failures. Count the structural `k` for every included
`BindCandidateGuard` / `GuardedCandidateOp` (and Stage C `CandidateRegister`),
successful or not, against `MAX_QCAND_VERIFICATIONS_PER_BLOCK` (`32`), while
`SubmitEpochCheckpoint`, `EmergencyElectionFreeze` / `LiftElectionFreeze`, and
`SubmitResumeHorizon` each enforce their own `<= 24`-signer and `1`-per-block
caps (`MAX_CHECKPOINTS_PER_BLOCK = 1`, `MAX_FREEZE_ACTIONS_PER_BLOCK = 1`,
`MAX_RESUME_HORIZONS_PER_BLOCK = 1`). Exceeding block bounds invalidates the
block. Cache hits do not discount consensus resource accounting.
Across `BindCandidateGuard`/`GuardedCandidateOp` (`32`) + `inlineCerts` (`24`) +
`SubmitEpochCheckpoint` (`24`) + `EmergencyElectionFreeze`/`LiftElectionFreeze`
(`24`) + `SubmitResumeHorizon` (`24`), the structural ceiling is **`128` SLH
verifications per block**, and because each 24-signer committee action consumes
`~10.0M` gas against Wake's `25,000,000` block gas limit (admitting at most two
24-signer committee actions in one block alongside smaller actions), the
**gas-reachable worst-case ceiling is `<= 104` SLH verifications per block**
(`80` in steady-state blocks without simultaneous emergency freeze/resume). P2P
processing additionally enforces independent rate limiting (§8).

Calibration MUST follow `IIP-65 §8`: full handler timing including decoding,
state reads, transcript reconstruction, all required verifications and writes,
on native amd64 with and without SHA extensions and native arm64. Publish
hardware, compiler, library, samples and tails; calibrate before assigning fork
heights and reconsider gas whenever the block gas limit changes. Mempools SHOULD
preverify after cheap sender balance/nonce checks and discard stale copies;
this does not remove includable failed-signature actions from consensus.

**Exact storage & network accounting.** The following tables count fixed witness
payloads, not protobuf containers, transaction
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
indexed `candidateID` and effective root key ID
(`SHA-256(uint32(rootAlgID)||rootPubKey)`), and data containing `op`, consumed
`(rootGeneration, subRootGeneration, nonce)`, resulting
`(rootGeneration, subRootGeneration, nonce)` (`nonce` unchanged for `op = 7`),
execution-time owner, resulting owner, and actual sponsor. `BIND` and Stage C
`CandidateRegister` use op zero and their owner sender. Emit
`EpochCheckpointSubmitted` on `SubmitEpochCheckpoint`, `ElectionFreezeTriggered`
on `EmergencyElectionFreeze`, `ElectionFreezeLifted` on `LiftElectionFreeze`, and
`ResumeHorizonSubmitted` on `SubmitResumeHorizon`. The integration MUST publish
the exact append-only log schemas before activation. Queries by immutable
candidate ID return the canonical guard, certificate, election-freeze,
resume-horizon, endorser-consent, per-epoch `SMT-256` root, and checkpoint
records with the state height used. An absent guard is represented as an empty
record with zero counters; never synthesize a record from a mutable owner lookup.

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
`QConPureHeight`). Voter bucket guards retain their independent scope and
authorization.

### 11. Required vectors and activation gates

The implementation release MUST publish and pass:

* Positive and negative FIPS 205 and XMSS known-answer tests; all transcript
  bytes, context lengths (`13` contexts in §7, including `IoTeX-PQ-Peer-Cert-v2`
  and `IoTeX-PQ-Election-Lift-v1`), domains, `SMT-256` empty-subtree constants
  (`emptyHash[0..256]`) and `SMTProof` vectors, and ABI selectors (including
  `guardedCandidateRelease` `0x670c46df` and `guardedCandidateSetBackupKeys`
  `0x471f6d03`); malformed, duplicate, unknown-field and non-minimal protobuf/ABI
  tests; cross-network, wrong-owner, stale nonce, anchor-fork,
  `QCON_MAX_DEADLINE_WINDOW`, sponsor and acceptance-splicing failures.
* Every operation (`ops 1–11`) and legacy escape hatch, including ownership
  transfer of a legacy empty-`Identifier` candidate, both deactivation phases,
  issuer-only `PUBLISH_SUBTREE_CERT` (`op = 7`, `k = 1`, no cold-root `CAND_CALL`
  and no `guard.nonce` increment, advancing `highestSubtreeSeq`, including
  standby certificates signed by `backupSubRoot`/`backupRoot` that remain
  unusable for votes until post-quarantine cutover), `SET_BACKUP_KEYS` (`op = 11`)
  with distinct backup-anchor PoPs, automatic `H_q + 1` post-quarantine cutover
  across consensus, `EPOCH_FINAL`, and `validatorSetHash` (§2, §6, §6.1), and
  backup-key promotion via `ROTATE_ROOT` / `TRANSFER_OWNERSHIP` /
  `SET_CONSENSUS_SUBROOT` clearing the backup slot without self-collision,
  candidate-owned retired `OpReleaseSelfStake` (`0..3`), third-party endorsed
  self-stake without consent (`IntentToRevoke`/`Revoke` preserved) and with
  explicit `IIP-65` `BucketGuard` + `ENDORSER_CONSENT` (candidate
  `OpReleaseSelfStake` blocked, endorser PQ exit after delay), Stage C
  `CandidateRegister` atomic guard binding, Stage C unsigned deterministic system
  actions (`GrantReward`, `PutPollResult`, `ScheduleCandidateDeactivation` when
  `Header.PublicKey() == nil`), `ScheduleCandidateDeactivation` protocol grant,
  direct mutation paths, contract internal calls, routing-slot writes and
  snapshot rollback on both `stateDB` and `Erigon` backends.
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
  `r > max(journal.MaxRound, currentRound) + _abstainRounds`, mandatory
  `tip + 1` abstention up to `currentRound + _abstainRounds` whenever
  `journal.MaxHeight != tip + 1`, and rolled-back journal detection scanning
  committed footers/headers above `journal.MaxHeight` into Mode ii), Mode (ii)
  journal-less abstention to normative horizon `EpochNum(tip at first sync) + 1`
  (`<= 7` abstainers without `3*(n-len(mine)) > 2*n` waiver) and `8..16` delegate
  `ResumeHorizonCertificate` recovery (requiring `>= 8` `journalIntact == true`
  signers, rejecting `< 8` intact / `>= 17` amnesiac without hard fork, enforcing
  re-proposal of highest attested lock `(r_max, H_max)`, and enforcing mandatory
  `SubmitResumeHorizon` in the first resumed block), tree exhaustion, background
  expiry rotation, parent-state-only `(subRootGeneration, subtreeSeq)` ordering
  with `MAX_SUBTREE_SEQ_STEP = 65,536`, `SET_CONSENSUS_SUBROOT` `2^64-1` recovery
  & old-`subRootGeneration` reset, zero-downtime `ROTATE_ROOT` /
  `TRANSFER_OWNERSHIP` incrementing `rootGeneration` without touching
  `subRootGeneration`, VM cloning, leaf reuse, and cross-certificate double voting.
* Non-stateful `BlockFooter` & non-consensus `ConsensusCursor` tests proving two
  validators holding different valid `H-1` 17-of-24 `COMMIT` subsets or different
  local `ConsensusCursor` watermarks compute identical `op = 7` receipts, inline
  cert validity, and `DeltaStateDigest` at `H`; mandatory `op = 7` body-action
  registration for first-use inline certs; deterministic `_epochSMTRoot`
  persistence at `H_e` and `nextEpochCommitteeRoot == SHA-256(canonical_proto(EpochCommitteeRecord(e + 1)))`
  validation in `SubmitEpochCheckpoint`; `SMT-256` backend equivalence (`stateDB`
  vs `Erigon` across logical export seeding & per-block `WorkingSet` writes);
  non-blocking `e+2` continuation when `epoch e` checkpoint is missing, plus
  `e+1`+ `FallbackEpochCheckpoint` after `720` blocks; refusal to prune before
  finality; archival replay and authenticated pruned bootstrap.
* Bounded top `NumCandidateDelegates + K` (`36 + K`, `K <= 12`) rank-window
  readiness filter proving low-stake ready Sybils outside top `48` never enter
  the committee (leaving unready incumbent slots empty), activation gate
  deterministic postponement when `< 24` ready seats exist in the window at
  `H_sched` (or when Stage C guarded top-36 voting power is below
  `MIN_GUARDED_VOTE_BPS = 6700`), degraded committee (`17..24` active seats,
  fixed quorum `17`, byte-identical 24-slot `validatorSetHash` selecting each
  slot's `effectiveSubRoot` and `quarantineAuthAlgId` with `anchorRoles & 0x02`
  shared with `IIP-67` §5.3),
  `EmergencyElectionFreeze` (`freezeNonce` replay rejection, active-freeze
  extension preserving `triggerHeight`/`preTriggerPollHeight`, normative
  `PollSnapshotHeight(e)` bound, cross-episode `cumulativeFrozenBlocks` and
  `lastFreezeEndHeight` inheritance within `FREEZE_COOLDOWN`, 17-cold-root
  escalation beyond `MAX_EMERGENCY_FREEZE_BLOCKS`, ignoring unguarded
  `Unstake`/`Withdraw`/`TransferStake` while admitting pre-trigger
  `firstBoundHeight < triggerHeight` PQ-guarded updates) plus 17-signer
  `LiftElectionFreeze`, and per-role `CipherRegistry` quarantine anchor
  survival checks (`ANCHOR_ROLE_CONSENSUS_VOTE = 0x01`,
  `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT = 0x02`, `ANCHOR_ROLE_COLD_ROOT = 0x04`).
* Full-handler gas, synchronous **`eManagerDB` pre-sign journal `fsync`
  tail-latency gate** (measured under concurrent block/state I/O on target NVMe
  validator storage, requiring `p99.9 < 25 ms` and `p99.99 < 80 ms` so 3
  per-block durable pre-sign reservations fit cleanly within Wake's `450 ms`
  `AcceptLockEndorsementTTL` and `CommitTTL`), and full-node timing benchmarks
  (`amd64` with/without SHA-NI and `arm64`, including worst-case `0.82 MB`
  proposal propagation within `800 ms` `AcceptBlockTTL` and `<= 104` / `128`
  SLH-DSA per-block verification ceilings), DoS ceilings with failing actions and
  cache misses, P2P `/iotex-pqtls/1.0.0` negotiated-group/downgrade tests
  (`X25519MLKEM768`, `EXPORTER-iotex-p2p-pq-v1`, initiator-first ordering proving
  unauthenticated dialer causes zero responder SLH-DSA work, initiator dial
  backoff + P2P XMSS leaf budget + `<= 1`-epoch 256-bit exporter-PSK re-auth,
  Stage B+ TOFU rejection, top `36 + K` pre-connection, `PEER_CERT` `-v2`
  `transportPubKey` equality enforcement, `<= 2` unregistered inline certs per
  candidate/epoch enforced strictly as gossip/cache admission policy (never
  causing arrival-order divergence in proposal/footer/block validation),
  WireGuard 256-bit PSK tunnel rejection), Stage-B
  `QConDualHeight` rejection of `0x0000` classical quarantine backstop
  signatures, and an external cryptographic and consensus review.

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
an immediate single-block freeze against post-break election capture (bounded by
`freezeNonce`, immutable `triggerHeight`/`preTriggerPollHeight`, immutable
`firstBoundHeight`, cross-episode `FREEZE_COOLDOWN` cumulative accounting with a
17-cold-root cap beyond `MAX_EMERGENCY_FREEZE_BLOCKS`, and `LiftElectionFreeze`)
while `IIP-64 §6.2` prepares the ecosystem hold. An online
sub-root compromise permits consensus forgery and `subtreeSeq` exhaustion inside
the compromised `subRootGeneration` until revoked, so `(subRootGeneration, subtreeSeq)`
ordering resets sequence space on `SET_CONSENSUS_SUBROOT`
(`MAX_SUBTREE_SEQ_STEP = 65,536`), and sub-roots never confer candidate-management
grants. Pre-authorized backup anchors (`SET_BACKUP_KEYS` `op = 11` and standby
`op = 7` certificates) enable deterministic `H_q + 1` post-quarantine cutover
across consensus, `EPOCH_FINAL`, and `validatorSetHash` without falling back to
classical keys; under `ParamsV1`, `TIER_2_ANCHOR` quarantine occurs via hard
fork (delegate canaries do not apply to `TIER_2_ANCHOR`), and `IIP-67` §5.3
enforces per-role anchor survival (§2).

A compromised or cloned XMSS signer can reuse leaves. Immediate local
blacklisting limits further use, strict unique `(height, round, msgKind, timestampNano)`
plus `SlashableDoubleMintProof` prevents double-vote and identical-core
double-mint evasion, and rolled-back journal detection prevents snapshot-restored
validators from equivocating across trees. Initiator-first `/iotex-pqtls/1.0.0`
verification paired with `PEER_CERT` `-v2` PQ transport-key binding, Stage B+ TOFU
prohibition, dial backoff, leaf budgets, `<= 1`-epoch exporter-PSK re-auth,
pre-auth quotas, and outer WireGuard 256-bit PSKs prevents both responder and
initiator exhaustion as well as quantum probing on private links. Pruning trades
independent historical replay for authenticated checkpoints and retained `SMT-256`
state proofs; archival nodes remain necessary.

## Informative Rollout Notes

*(Non-normative planning guidance; calendar targets do not alter consensus rules
or fork-height prerequisites in §1.)*

Within IoTeX's four-phase post-quantum migration roadmap:
- **Phase I:** `IIP-65` Stage 1 (`QSBHeight`, standalone Class B bucket guards
  and `_anchorRing`) alongside `IIP-66` Stage A (`QConGuardHeight`) and Stage B
  (`QConDualHeight`, hybrid `ECDSA ∧ XMSS`) once `>= 28` candidates within the
  top `36 + K` rank window have bound guards/sub-roots and §11 calibration
  gates pass.
- **Phase II:** `IIP-67` **`BunkerNet` Experimental PQAI Testnet** (`ChainID = 3`,
  `EVM ChainID = 4691`) and, once proven and audited, Mainnet `CipherRegistry`
  absorption (`BunkerEvolutionHeight`). Distinct from IoTeX's existing
  production-mirror **Canary Testnet** (`2` / `4690`), `BunkerNet` is a
  disruptive experimental testnet where radical PQAI consensus and cipher designs
  are stress-tested openly—experiments may succeed or be discarded, and only
  validated designs graduate via Canary Testnet (`4690`) into Mainnet (`4689`)
  per `IIP-63`.
- **Phase III / IV:** Bunker Mode, `IIP-64` (`Type 0x05` / `PQKeyRegistry`
  accounts and §6.2 emergency-hold readiness), and `IIP-65` Stage 2
  (`QSBHarmonizeHeight`, Class A vaults and `ParamsV2` harmonization) alongside
  `IIP-68` bounty buckets.
- **Post-sprint:** `IIP-66` Stage C (`QConPureHeight`, pure-hash consensus)
  activates once live `CipherRegistry`, pre-authorized backup anchors, full
  committee readiness, and the normative `MIN_GUARDED_VOTE_BPS` (`>= 6700` bps
  of active top-36 vote weight in `IIP-65` guarded buckets) readiness gate (§1)
  are verified on-chain.

Any stage whose §1 prerequisites or §11 verification/benchmark gates remain
incomplete MUST defer activation rather than weakening security boundaries.

## Implementation

This revision specifies changes to staking actions/state managers, block header
serialization and producer/system-action resolution, Roll-DPoS
proposals/endorsement manager, non-stateful footer finalization,
rewarding/slashing identity, Erigon storage registration, incremental `SMT-256`
state commitment, `IIP-59` execution adapters, and validator transport
(`/iotex-pqtls/1.0.0`). No claim is made that every Draft 6 change is active on
mainnet. Baseline references inspect public `iotexproject/iotex-core`
(`cf4bdf2aa810623532b6e3c9e8f03bbdc488f415`), `iotexproject/iotex-proto`
(`pqai` `e2cdc50`), and `iotexproject/go-p2p`.

## Revision History

**Draft 6 (2026-12-11)** resolves follow-up verification findings: adds
`uint64 highestSubtreeSeq = 18` to `CandidateGuardRecord` and restricts the
2-unregistered-inline-cert cap per `(candidateID, epoch)` strictly to gossip
and local cache admission policy (proposal, footer, and block validation depend
solely on the §4.1 parent-state predicate); makes backup sub-root cutover fully
reachable by accepting standby certificates signed by `backupSubRoot`/`backupRoot`
in `op = 7` (unusable for votes until post-quarantine cutover), generalizing
Stage B+ `validatorSetHash` snapshots to each active slot's `effectiveSubRoot`
and `quarantineAuthAlgId` (`anchorRoles & 0x02`), and signing `EPOCH_FINAL`
with `effectiveSubRoot` at signing time; adds `cumulativeFrozenBlocks`,
`lastFreezeEndHeight`, `FREEZE_COOLDOWN` (`24` epochs = `34,560` blocks), and
normative `PollSnapshotHeight(e)` to `EmergencyElectionFreeze` so the
17-cold-root cumulative cap survives back-to-back episodes; clarifies that
under `ParamsV1`, `TIER_2_ANCHOR` quarantine occurs via hard fork (delegate
canaries do not apply to `TIER_2_ANCHOR`); adds the normative Stage C
`MIN_GUARDED_VOTE_BPS` (`>= 6700` bps) guarded voting-power readiness gate and
aligns the Informative Rollout Notes with the four-phase rollout order; updates
the §3.1 unified allocation table (`_anchorRing` at tag `13` from `QSBHeight`,
`IIP-65` Stage 2 `ReceiptStatus` `225–240` with `ErrQuarantineFrozenClassicalOwner`
and `ErrOwnerIsPQOnly`, and `0x650002` `QSBContextPrecompile`); tightens Mode (i)
fresh signing at `MaxHeight == tip + 1` to
`r > max(journal.MaxRound, currentRound) + _abstainRounds`; documents the
out-of-model limit for 8 `journalIntact` signers in Mode (ii); aligns anchor
role constant names and bit values identically with `IIP-67`
(`ANCHOR_ROLE_CONSENSUS_VOTE = 0x01`, `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT = 0x02`,
`ANCHOR_ROLE_COLD_ROOT = 0x04`); clears promoted backup slots atomically during
`ROTATE_ROOT` / `TRANSFER_OWNERSHIP` / `SET_CONSENSUS_SUBROOT` without
violating pairwise key distinctness; and brings the P2P re-auth transport
`algID` (`0xFF01`) within `uint16` (`<= 65535`).

**Draft 5 (2026-12-11)** resolves Round 1 adversarial audit findings: makes
certificate and inline-cert validity depend exclusively on parent consensus state
with mandatory `op = 7` body-action registration for first-use inline certs;
authorizes `PUBLISH_SUBTREE_CERT` (`op = 7`) solely by the certificate's own
issuer signature (`k = 1`, no cold-root `CAND_CALL` or `guard.nonce` increment);
splits `generation` into `rootGeneration` and `subRootGeneration` with an
unambiguous frozen-committee + live-`subRootGeneration` vote verification rule;
adds pre-authorized backup-anchor slots and `SET_BACKUP_KEYS` (`op = 11`) with
active vote-anchor `subtreeAlgID` dispatch and `H + 1` post-quarantine cutover;
restricts QCon readiness to a filter inside the vote-ranked top `36 + K`
(`K <= 12`) window; hardens `EmergencyElectionFreeze` (`freezeNonce`,
active-freeze extension invariants, current/previous epoch poll snapshot bound,
17-cold-root cumulative duration cap, ignored unguarded
`Unstake`/`Withdraw`/`TransferStake`, immutable `firstBoundHeight`) and adds
17-signer `LiftElectionFreeze` (`ActionCore = 78`); requires `>= 8`
`journalIntact == true` signers, signed `(lockedRound, lockedHash)` re-proposal,
`< 8`-intact hard-fork boundary, and mandatory `SubmitResumeHorizon` on
`ResumeHorizonCertificate`, plus Mode (i) rolled-back journal fencing, normative
`EpochNum(tip at first sync) + 1` journal-less horizon, and an `eManagerDB`
`fsync` tail-latency gate; aligns fixed 24-slot `validatorSetHash` and `IIP-67`
§5.3 cross-references; commits `SHA-256(EpochCommitteeRecord(e + 1))` and
persists `_epochSMTRoot` at `H_e`; binds `transportAlgID`/`transportPubKey` in
`PEER_CERT` (`IoTeX-PQ-Peer-Cert-v2`) with Stage B+ TOFU prohibition, top
`36 + K` pre-connection, initiator dial backoff/leaf budget, 1-epoch
exporter-PSK re-auth, and `<= 2` unregistered inline certs/candidate/epoch; adds
`SlashableDoubleMintProof` and Stage C unsigned deterministic system actions;
renames `QCON_MAX_DEADLINE_WINDOW`, completes the system-contract table, and
breaks circular `Requires` into per-stage prerequisites.

**Draft 4 (2026-12-07)** resolves Draft 3 review findings (`envestcc` on `iips#94`):
adds normative `EmergencyElectionFreeze` (`B1`); distinguishes candidate-owned
self-stake (`OpReleaseSelfStake`) from third-party endorsed buckets requiring
explicit `IIP-65` `BucketGuard` + `ENDORSER_CONSENT` (`B2`); removes `H-1`
`BlockFooter` cursor writes from `DeltaStateDigest` while reserving on-chain
certificate sequences deterministically via `OpPublishSubtreeCert` (`B3`); replaces
hard liveness halts with deterministic activation postponement + `>= 28` margin,
`17..24` degraded committee support across consensus and `IIP-67` §5.3,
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
