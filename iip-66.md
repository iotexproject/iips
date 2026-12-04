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

IIP-65 puts staked IOTX into a hash-based bunker, but the 24 Roll-DPoS delegates
who propose, endorse, and finalize IoTeX blocks still sign consensus messages
with elliptic-curve keys (`secp256k1` and `BLS12-381`), and still manage their
candidate operator and reward settings with `secp256k1` transactions. If an
adversary breaks elliptic-curve cryptography with a quantum computer or an
AI-assisted mathematical advance, it can forge a 17-of-24 supermajority of block
endorsements, reorganize finalized history, or hijack an elected candidate's
`operatorAddress`.

This IIP upgrades Roll-DPoS consensus, the candidate control plane, and the
validator P2P identity layer to **100% hash-based post-quantum cryptography**
(`SHA-256` / `SHA-512` under NIST FIPS 205 and NIST SP 800-208), with **zero
lattice or elliptic-curve assumptions in consensus** and less than **40 KB per
block** in steady-state signature overhead.

### Pure-hash consensus in three layers

1. **Cold root (`SLH-DSA-SHA2-192s`, stateless, 48 B key).** Each candidate binds
   a stateless hash-based guard key on-chain (`BindCandidateGuard`), locking its
   `operatorAddress`, `rewardAddress`, self-stake bucket, and reward routing
   against ECDSA compromise, and serving as the root authority for consensus.
2. **Hot BFT signer (`XMSS-SHA2_16_192`, volatile-only, 1,636 B signature).**
   Rather than putting 24×16 KB stateless signatures into every block, each
   active delegate generates a fresh, short-lived `XMSS` Merkle subtree
   (`65,536` one-time leaves, `< 25 ms` to generate on modern SHA2 hardware) in
   locked volatile RAM, certifies its 52-byte public key once with its
   `SLH-DSA` root (`SubtreeCert`), and signs `PROPOSAL`, `LOCK`, and `COMMIT`
   votes at **1,636 bytes per signature** (`27.8 KB` for 17 signers; `39.3 KB`
   for all 24). If a node restarts, it discards the volatile tree and activates
   a fresh subtree with a higher sequence number—never recovering leaf state
   from disk.
3. **Stateless epoch finality (`SLH-DSA-SHA2-192s`, once per epoch).** On the
   final block of every epoch (`1,440` blocks post-Wake), delegates co-sign an
   `EpochFinalityCheckpoint` directly with stateless `SLH-DSA-SHA2-192s`
   (`~3.4 GB/year`), anchoring finalized history to stateless FIPS 205 security
   and allowing nodes to prune old per-block `XMSS` witnesses.

```mermaid
flowchart LR
    root["Candidate Root Key<br/>SLH-DSA-SHA2-192s (48 B PK)<br/>Cold / Offline"]
    ctrl["GuardedCandidateOp<br/>Locks operatorAddress,<br/>rewardAddress & self-stake"]
    cert["SubtreeCert (once per rotation)<br/>52 B XMSS PK + epoch window<br/>16,224 B SLH-DSA sig"]
    xmss["Volatile XMSS-SHA2_16_192<br/>RAM-only, 65,536 leaves<br/>1,636 B per BFT vote/commit"]
    ckpt["Epoch Finality Checkpoint<br/>Every 1,440 blocks<br/>Stateless SLH-DSA-SHA2-192s"]

    root -->|"authorizes"| ctrl
    root -->|"certifies"| cert
    cert -->|"enables hot signing"| xmss
    root -->|"co-signs epoch boundary"| ckpt
```

---

## Abstract

This IIP specifies a three-stage consensus and staking upgrade that replaces
`secp256k1` block/vote endorsements (`endorsement/endorsement.go`), `IIP-52`
`BLS12-381` aggregate signatures, ECDSA-only candidate management
(`CandidateRegister` / `CandidateUpdate`), and `secp256k1` validator P2P
identities with hash-based post-quantum primitives:

* **Candidate control-plane guard (`§3`)**: Adds `BindCandidateGuard` and
  `GuardedCandidateOp` (reusing the `IIP-65` transcript and replay-counter
  discipline) so an elected candidate's `operatorAddress`, `rewardAddress`,
  self-stake bucket, and `IIP-59` reward routing cannot be modified by an
  ECDSA key alone.
* **Two-tier pure-hash Roll-DPoS endorsements (`§4–§5`)**: Introduces
  `SubtreeCert` and `EndorsementV2` using NIST SP 800-208 `XMSS-SHA2_16_192`
  (`algID = 0x30`, `52 B` public key, `1,636 B` signature) under an
  `SLH-DSA-SHA2-192s` (`algID = 0x12`) root or consensus sub-root key, with
  strict in-memory-only subtree lifecycle rules that eliminate stateful
  rollback hazards.
* **Stateless epoch finality checkpoints (`§6`)**: Adds a stateless
  `SLH-DSA-SHA2-192s` quorum checkpoint on the terminal block of every epoch,
  permitting safe pruning of historical per-block `XMSS` signatures.
* **Validator P2P mesh hardening (`§8`)**: Binds validator and sentry `go-libp2p`
  peer identities to rotating `SLH-DSA`-signed session certificates over
  `TLS 1.3` / `QUIC` with `X25519MLKEM768` key exchange (plus optional symmetric
  pre-shared keys on the 24-delegate mesh).

---

## Motivation

### 1. Closing the consensus and candidate-control gap left by IIP-65

IIP-65 explicitly lists candidate operator keys, candidate reward keys,
candidate self-stake buckets, and `IIP-59` reward routing under *Residual
exposure*: even if 100% of voter buckets enter Bunker Mode, an adversary with a
Cryptographically Relevant Quantum Computer (CRQC) can still:

1. **Forge Roll-DPoS finality directly**: Recover the `secp256k1` operator keys
   or `BLS12-381` signing keys of 17 out of 24 active delegates via Shor's
   algorithm (full coherent Shor circuits for 256-bit elliptic curves are
   already down to `~1,243` logical qubits and `~23M` Toffoli gates in open
   literature) and sign arbitrary competing `COMMIT` quorums.
2. **Hijack elected candidates via staking control actions**: Recover a
   candidate owner's exposed `secp256k1` key and submit `CandidateUpdate` to
   point `operatorAddress` and `rewardAddress` to attacker-controlled keys.
3. **Isolate or spoof consensus nodes on P2P**: Forge `secp256k1` / `Ed25519`
   `go-libp2p` `PeerID` handshakes or decrypt recorded `X25519` Noise traffic.

### 2. Why IoTeX's 24-delegate Roll-DPoS unlocks 100% pure-hash consensus

Chains with hundreds of thousands of validators cannot easily adopt stateless
hash signatures per slot without complex STARK recursion, and often fall back to
structured lattices (`ML-DSA` / Falcon) or algebraic hashes (`Poseidon2`).
Meanwhile, naively attaching 24 stateless `SLH-DSA-SHA2-192s` (`16,224 B`) or
lattice+hash hybrid (`20,851 B`) signatures to every IoTeX block produces
`389–500 KB` of signatures per block (`4.9–6.3 TB/year` at 2.5-second blocks),
straining block propagation across multi-round BFT (`PROPOSAL`, `LOCK`,
`COMMIT`).

IoTeX's small, professionally operated **24-delegate** committee makes a much
cleaner point in the design space practical: **NIST SP 800-208 `XMSS-SHA2_16_192`
ephemeral subtrees** certified by cold **`SLH-DSA-SHA2-192s`** roots.

* **100% pure SHA-2 security (zero lattice or algebraic-hash assumptions)**:
  Both tiers rely exclusively on standard `SHA-256` / `SHA-512` preimage,
  second-preimage, and PRF properties—immune to both quantum period-finding and
  AI-driven algebraic attacks on structured lattices (`LIP` / module rings) or
  low-degree $\mathbb{F}_p$ hashes (`Poseidon2`).
* **Smaller and faster to verify than Category-5 lattices**: One
  `XMSS-SHA2_16_192` signature is **1,636 bytes**—nearly **3× smaller** than
  `ML-DSA-87` (`4,627 B`) and **10× smaller** than `SLH-DSA-SHA2-192s`
  (`16,224 B`), verifying in ~1,200 `SHA-256` compressions (`< 0.15 ms` on a
  single core with SHA extensions).
* **No persistent stateful-counter hazard**: A height-16 tree (`65,536` leaves)
  takes `< 25 ms` to build in RAM and covers `~15` full epochs of BFT signing.
  Because tree generation is cheap, a validator **never** reloads a partially
  used `XMSS` tree from disk: any process restart discards the old tree and
  activates a fresh subtree with a strictly higher `subtreeSeq`.

---

## Specification

The key words MUST, MUST NOT, SHOULD, and MAY are to be interpreted as in
RFC 2119.

### 1. Activation and three-stage rollout

This IIP activates across three governance-set hard-fork heights
(`QConGuardHeight < QConDualHeight < QConPureHeight`):

1. **Stage A — `QConGuardHeight` (Candidate Guard & Registry)**: Enables
   `BindCandidateGuard`, `GuardedCandidateOp`, and pre-registration of delegate
   `SubtreeCert` certificates. Consensus block/vote validation remains unchanged.
2. **Stage B — `QConDualHeight` (Dual-Signed Roll-DPoS)**: Active delegates MUST
   attach valid `EndorsementV2` (`XMSS`) signatures alongside legacy `secp256k1`
   / `IIP-52` `BLS12-381` endorsements on all `PROPOSAL`, `LOCK`, and `COMMIT`
   messages, and MUST produce `EpochFinalityCheckpoint` signatures at epoch
   boundaries. A consensus message is valid in Stage B only if **both** classical
   and post-quantum endorsements verify. Candidates without an active
   `CandidateGuardRecord` and valid `SubtreeCert` are ineligible for the active
   24-delegate set (`Proposers` / `Delegates` selection filters them out, just
   as `IIP-61` filters inactive candidates).
3. **Stage C — `QConPureHeight` (Pure-Hash Consensus; BLS & ECDSA Sunset)**:
   Legacy `secp256k1` consensus endorsements and `IIP-52` `BLS12-381` aggregate
   signatures are removed from new blocks and votes. `CandidateRegister` for new
   candidates MUST bind a PQ guard at creation, and unguarded candidates are
   excluded from consensus selection.

### 2. Algorithms (`ParamsV1`)

Algorithm identifiers follow the `IIP-64 §4.1.3` canonical registry (allocating
`0x30` from the `0x30–0x3F` consensus `XMSS` range reserved in `IIP-64 §4.1.3`,
and reusing `0x12` identically to `IIP-65 §2`):

| `algID` | Role | Algorithm | NIST Level | Public Key | Signature | Capacity | Standard / OID |
|---|---|---|---|---|---|---|---|
| `0x12` | Candidate Root, Consensus Sub-Root, Epoch Checkpoint, Peer Identity | `SLH-DSA-SHA2-192s` | Category 3 (192-bit) | 48 B | 16,224 B | Stateless | NIST FIPS 205 (`slh_sign` / `slh_verify`, pure external) |
| `0x30` | Ephemeral Consensus Subtree (`EndorsementV2`) | `XMSS-SHA2_16_192` | Category 3 (192-bit, $n=24, w=16, h=16$) | 52 B | 1,636 B | $2^{16} = 65,536$ one-time leaves | NIST SP 800-208 §5.1 (`OID = 0x0000000E`) |

Reserved identifiers for future `ParamsV2` agility forks (MUST be rejected under
`ParamsV1`):

* `0x14`: `SLH-DSA-SHA2-256s` (`64 B` PK, `29,792 B` Sig, Category 5)
* `0x16` (or `SHAKE` equivalent): `SLH-DSA-SHAKE-192s` (`48 B` PK, `16,224 B` Sig, orthogonal sponge kernel)
* `0x31`: `XMSS-SHA2_16_256` (`68 B` PK, `2,692 B` Sig, NIST SP 800-208 `OID = 0x00000002`, Category 5)
* `0x32`: `XMSS-SHAKE256_16_192` (`52 B` PK, `1,636 B` Sig, NIST SP 800-208 `OID = 0x00000012`, orthogonal sponge kernel)

**Normative cryptographic constraints:**

1. **No algebraic hashes**: Arithmetic/algebraic hash functions over prime or
   extension fields (including `Poseidon`, `Poseidon2`, `Rescue`, and `Monolith`)
   MUST NOT be used in any candidate guard, consensus subtree, or finality
   checkpoint.
2. **Exact `XMSS-SHA2_16_192` layout**: Per NIST SP 800-208 §5.1, $n = 24$,
   Winternitz parameter $w = 16$, $\mathrm{len}_1 = 48$, $\mathrm{len}_2 = 3$,
   $\mathrm{len} = 51$, tree height $h = 16$. The 52-byte public key is
   `uint32_be(0x0000000E) || root(24) || SEED(24)`. The 1,636-byte signature is
   `uint32_be(leafIndex) || r(24) || sig_ots(51 × 24 = 1,224) || auth_path(16 × 24 = 384)`.
   Implementations MUST verify that the first 4 bytes of the public key equal
   `0x0000000E` and that `leafIndex < 65536`.
3. **Verify-Before-Release (Fault-Injection Defense)**: Every node or offline
   tool producing an `SLH-DSA` (`0x12`) or `XMSS` (`0x30`) signature MUST run
   the full verification routine over the resulting signature bytes, public key,
   and reconstructed transcript in memory before writing to network sockets or
   output files. If verification fails, the signer MUST zeroize the buffer,
   abort emission, and (for `XMSS`) retire the active subtree immediately.

### 3. Candidate Guard and Validator Control Plane

#### 3.1 State: `CandidateGuardRecord`

Stored in the native staking state namespace under prefix `CandGuardPrefix`
keyed by candidate immutable `owner` address (`20 B`):

```
CandidateGuardRecord {
    rootAlgID:          uint32   // 0x12 under ParamsV1
    rootPubKey:         [48]byte // SLH-DSA-SHA2-192s cold root public key
    consensusSubRootPK: [48]byte // optional delegated SLH-DSA-192s key for SubtreeCerts (all-zero if unused)
    generation:         uint64   // increments on ROTATE_ROOT
    nonce:              uint64   // increments on every GuardedCandidateOp
    highestSubtreeSeq:  uint64   // highest SubtreeCert sequence registered on-chain or observed in finalized blocks
    rewardRoutingLocked: bool    // when true, IIP-59 reward destination changes require GuardedCandidateOp
    boundHeight:        uint64
}
```

Uniqueness invariant: Neither `rootPubKey` nor a nonzero `consensusSubRootPK`
may be shared across two distinct candidates (`ErrDuplicateCandidatePQKey`).

#### 3.2 Action: `BindCandidateGuard`

Sent once by the candidate's current ECDSA `owner` while unguarded (at or after
`QConGuardHeight`):

* Carries `candidateOwner(20)`, `rootAlgID`, `rootPubKey(48)`, optional
  `consensusSubRootPK(48)`, `rewardRoutingLocked(bool)`, `anchorHeight`,
  `anchorHash(32)`, `deadline`, and an `ACCEPT` signature (`16,224 B`) produced
  by `rootPubKey` over the `CAND_ACCEPT` transcript (`§7`) proving possession of
  the `SLH-DSA` secret key.
* If the candidate also owns a self-stake bucket that is not yet guarded under
  `IIP-65`, `BindCandidateGuard` MAY atomically bind `rootPubKey` as that
  self-stake bucket's `IIP-65` guard in the same state transition.

Once a `CandidateGuardRecord` exists for a candidate:

* Legacy ECDSA-authorized `CandidateUpdate`, `CandidateActivate`,
  `CandidateEndorsement`, self-stake `Unstake` / `WithdrawStake` /
  `TransferStake`, and (when `rewardRoutingLocked == true`) `IIP-59` reward
  destination changes targeting that candidate MUST fail with
  `ErrCandidateGuarded`.

#### 3.3 Action: `GuardedCandidateOp`

Any sponsor account may submit `GuardedCandidateOp` (paying gas in a legacy
envelope before `IIP-64`, or in a `Type 0x05` PQ envelope once `IIP-64` is
active). Authorization derives solely from `rootPubKey` signing the `CAND_CALL`
transcript (`§7`). Supported `op` codes:

| `op` | Operation | Effect |
|---|---|---|
| `1` | `UPDATE_PROFILE` | Updates candidate `name`, `operatorAddress`, and/or `rewardAddress`. |
| `2` | `SET_CONSENSUS_SUBROOT` | Sets, rotates, or revokes (zeros) `consensusSubRootPK`, incrementing `highestSubtreeSeq` floor if requested. |
| `3` | `PUBLISH_SUBTREE_CERT` | Optionally anchors one or more `SubtreeCert` records in staking state ahead of their target epoch window. |
| `4` | `ROTATE_ROOT` | Replaces `rootPubKey` (requires both current `rootPubKey` `CAND_CALL` signature and incoming `newRootPubKey` `CAND_ACCEPT` signature; increments `generation` and resets `nonce = 0`). |
| `5` | `SET_REWARD_ROUTING` | Updates locked `IIP-59` voter/delegate reward destination and compounding target. |

### 4. Ephemeral Subtree Certificates (`SubtreeCert`) and Volatile-Only Discipline

#### 4.1 `SubtreeCert` structure (`16,334 bytes`)

To avoid signing every 2.5-second BFT message with a 16 KB `SLH-DSA` signature,
each delegate certifies short-lived `XMSS-SHA2_16_192` subtrees using either its
`rootPubKey` (offline batch pre-signing) or its `consensusSubRootPK` (automated
epoch rotation):

```
SubtreeCert {
    version:        uint8    // 0x01
    signerRole:     uint8    // 0x01 = rootPubKey, 0x02 = consensusSubRootPK
    subtreeAlgID:   uint32   // 0x30 (XMSS-SHA2_16_192)
    candidateOwner: [20]byte // immutable candidate owner address
    generation:     uint64   // must match CandidateGuardRecord.generation
    subtreeSeq:     uint64   // strictly increasing sequence number per candidate
    startEpoch:     uint64   // inclusive first epoch valid for signing
    endEpoch:       uint64   // inclusive last epoch valid (endEpoch - startEpoch + 1 <= MAX_SUBTREE_EPOCHS = 8)
    xmssPubKey:     [52]byte // OID(4) || root(24) || SEED(24)
    slhSignature:   [16224]byte // FIPS 205 signature over SUBTREE_CERT transcript (§7)
}
```

`certID = SHA-256(SubtreeCert_bytes)` uniquely identifies the certified subtree.

* **Amortized distribution**: A delegate broadcasts its next `SubtreeCert` on
  the consensus P2P topic (or registers it via `PUBLISH_SUBTREE_CERT`) ahead of
  `startEpoch`, and attaches the full `SubtreeCert` **only on the first block
  footer** signed under `certID` (or whenever requested by a syncing peer). All
  subsequent votes and block footers under that subtree reference the 32-byte
  `certID` (`0 B` of `SLH-DSA` overhead on 99.9% of blocks).
* **Bounded lifetime**: `endEpoch - startEpoch + 1` MUST NOT exceed
  `MAX_SUBTREE_EPOCHS = 8` (`11,520` blocks post-Wake, consuming `~35,000` of
  the `65,536` leaves under normal 3-step BFT, leaving `> 30,000` leaves of
  headroom for view-change rounds).

#### 4.2 Mandatory Volatile-Only Signer Rules

Consensus nodes MUST implement the following state-safety rules for `0x30`
(`XMSS-SHA2_16_192`):

1. **RAM-only secret key**: The 72-byte `XMSS` secret seed (`SK_SEED || SK_PRF`)
   and BDS authentication-path state MUST reside exclusively in page-locked
   volatile memory (`mlock` / `VirtualLock` with `MADV_DONTDUMP`), derived fresh
   from OS CSPRNG mixed with hardware timer jitter and Linux `/sys/firmware/acpi/tables/VMGENID`
   (where present). **Writing an `XMSS` secret seed or checkpointed leaf index
   to disk is strictly prohibited.**
2. **Atomic one-way leaf counter**: An in-process atomic counter `nextLeaf`
   starts at `0`. Before signing a consensus digest, the signer atomically
   fetches-and-increments `nextLeaf`. If `nextLeaf >= 65536` (or `>= 60000` soft
   rotation mark), the node switches immediately to its next pre-generated
   standby `SubtreeCert`.
3. **Discard-on-restart**: Because the secret seed is never persisted, any
   process crash, reboot, or container reschedule destroys the active `XMSS`
   tree. On startup, the node reads `highestSubtreeSeq` from chain state and
   peers, sets `newSubtreeSeq = max(localWallClockMillis, highestSubtreeSeq + 1)`
   (using millisecond Unix timestamp floor ensures monotonicity even before peer
   sync completes), generates a fresh `XMSS` tree in `< 25 ms`, signs a new
   `SubtreeCert` (or loads the next unused offline pre-signed `SubtreeCert` from
   an append-only one-time file slot shredded via `unlink+fsync` *before*
   loading into RAM), and resumes voting. **Zero `XMSS` leaf reuse is possible
   across restarts.**
4. **VM snapshot & clone protection**: Signers MUST monitor OS VM-generation ID
   (`/dev/vmgen0` / hypervisor generation counter) before each signature; if the
   generation ID changes, the signer MUST immediately zeroize the in-memory
   `XMSS` key and rotate to a fresh `SubtreeCert`. Operators MUST NOT run
   live-memory VM snapshots or active-active clones sharing the same
   `consensusSubRootPK`.

### 5. Roll-DPoS Consensus Votes, Proposals, and `BlockFooter`

#### 5.1 `EndorsementV2` wire layout

`EndorsementV2` extends `iotextypes.Endorsement` for `ConsensusVote`
(`PROPOSAL = 0`, `LOCK = 1`, `COMMIT = 2`), `blockProposal`, and `block.Footer`:

```
EndorsementV2 {
    candidateOwner: [20]byte // identifies the signing delegate in the active 24-delegate set
    certID:         [32]byte // SHA-256 of the active SubtreeCert
    subtreeSeq:     uint64   // mirrors SubtreeCert.subtreeSeq
    leafIndex:      uint32   // 0 .. 65535
    timestampNano:  uint64   // UTC Unix nanoseconds
    xmssSignature:  [1636]byte
    inlineCert:     optional SubtreeCert // present ONLY when introducing a new certID on-chain
}
```

Fixed per-endorsement size (without `inlineCert`): **`1,708 bytes`**.

#### 5.2 Consensus verification and anti-equivocation rules

For a message at block `height` (belonging to `epochNum`) and BFT `(round, topic)`:

1. `candidateOwner` MUST be an active member of the 24-delegate committee for
   `epochNum` (and the designated round proposer if the message is a
   `blockProposal`).
2. Look up `SubtreeCert` by `certID` (from state, verified `inlineCert`, or peer
   cert cache). Verify `SubtreeCert` against the candidate's `CandidateGuardRecord`
   as of the epoch start snapshot: `generation` MUST match, `epochNum` MUST
   satisfy `startEpoch <= epochNum <= endEpoch`, and `slh_verify` MUST succeed
   (cached after first verification—**0 `SLH-DSA` verifications on subsequent
   blocks!**).
3. **Subtree & leaf monotonicity**:
   * In finalized `BlockFooter` state, each delegate tracks
     `(lastFinalizedSubtreeSeq, lastFinalizedLeafIndex)`. In a newly finalized
     block, each `COMMIT` endorsement MUST satisfy either
     `subtreeSeq > lastFinalizedSubtreeSeq`, or
     `(subtreeSeq == lastFinalizedSubtreeSeq && leafIndex > lastFinalizedLeafIndex)`.
   * In live BFT gossip (`endorsementmanager.go`), a peer MUST reject any
     message from a delegate with `subtreeSeq < highestSeenSubtreeSeq`, and MUST
     reject two distinct messages carrying the **same `(certID, leafIndex)`**
     (`ErrXMSSEquivocation`). Because reusing a single WOTS+ leaf on two
     different digests weakens that leaf, observing two distinct valid
     signatures with identical `(certID, leafIndex)` immediately blacklists
     `certID` for all future rounds and emits slashable/ejectable evidence
     (`SlashableLeafReuseProof`).
4. Verify `xmssSignature` against `SubtreeCert.xmssPubKey` at `leafIndex` over
   the `VOTE_DIGEST` (`§7`).
5. **Quorum**: A block proposal Lock or `BlockFooter` Commit requires valid
   `EndorsementV2` signatures from at least `⌊2 * NumDelegates / 3⌋ + 1`
   distinct active delegates (`17` of `24` on mainnet).

### 6. Stateless `SLH-DSA` Epoch Finality Checkpoints & Pruning

On the last block of every epoch (`height == EpochStartHeight(epochNum + 1) - 1`,
every `1,440` blocks post-Wake):

1. Active delegates additionally broadcast an `EPOCH_FINALITY` vote signed
   directly with `SLH-DSA-SHA2-192s` (`rootPubKey` or `consensusSubRootPK`) over
   the `EPOCH_FINAL` transcript (`§7`), binding `(epochNum, height, blockHash,
   stateRoot, nextEpochCommitteeRoot)`.
2. The first block of `epochNum + 1` (or the terminal block's extended footer)
   records the `EpochFinalityCheckpoint` containing `>= 17` distinct `SLH-DSA`
   signatures (`17 × 16,224 B = 275,808 B`, or `389,376 B` for 24 signers).
3. **Stateless security & historical pruning**: Once an `EpochFinalityCheckpoint`
   is finalized, the entire preceding epoch is anchored directly to stateless
   FIPS 205 `SLH-DSA-SHA2-192s` without relying on the historical secrecy of any
   retired `XMSS` subtree. Full (non-archival) nodes MAY prune per-block
   `EndorsementV2.xmssSignature` payloads for epochs older than
   `FINALITY_RETENTION_EPOCHS = 720` (~30 days), retaining only block headers,
   `certID`/`leafIndex` metadata, and the hourly stateless `EpochFinalityCheckpoint`
   records.

### 7. Canonical Signed Transcripts (`qconDomain`)

All integers are big-endian. `bytes(x) = uint32_be(len(x)) || x`. Every
transcript begins with the 32-byte chain-instance domain (matching the `IIP-65`
construction with a distinct consensus domain tag):

```
qconDomain = SHA-256("IoTeX-PQ-Consensus-Domain-v1" || uint32_be(chainID) || genesisHash(32))
```

| Network | `chainID` | `genesisHash` | `qconDomain` |
|---|---|---|---|
| Mainnet | 1 | `b337983730981c2d50f114eed5da9dd20b83c8c5e130beefdb3001dc858cfe8b` | `4b70545d6d93cab4cb3eddcf511f892e38b45c5cf72cca9ab0b3bc1a73cbd154` |
| Testnet | 2 | `5e31a9f95ca4de82bd6f5ed9b465c6474bba27f1c5d31747393a555ce1f41607` | `7130591019bb75ee91c56664fe9716836fd6474f90f0315f25e8f4e9ccc45090` |

#### 7.1 `SLH-DSA` (`0x12`) transcripts and FIPS 205 contexts

Signed directly with pure external `slh_sign(M, ctx, SK)` (no pre-hashing):

| Transcript | Signed By | FIPS 205 `ctx` (ASCII) |
|---|---|---|
| `CAND_ACCEPT` | incoming `rootPubKey` | `IoTeX-PQ-Cand-Accept-v1` (23 B) |
| `CAND_CALL` | current `rootPubKey` | `IoTeX-PQ-Cand-Call-v1` (21 B) |
| `SUBTREE_CERT` | `rootPubKey` or `consensusSubRootPK` | `IoTeX-PQ-Subtree-Cert-v1` (24 B) |
| `EPOCH_FINAL` | `rootPubKey` or `consensusSubRootPK` | `IoTeX-PQ-Epoch-Final-v1` (23 B) |
| `PEER_CERT` | `rootPubKey`, `consensusSubRootPK`, or sentry `SLH-DSA` key | `IoTeX-PQ-Peer-Cert-v1` (21 B) |

```
CAND_ACCEPT  = qconDomain(32) || candidateOwner(20) || uint64 generation
             || uint32 rootAlgID || bytes(rootPubKey)
             || bytes(consensusSubRootPK) || bool rewardRoutingLocked
             || uint64 anchorHeight || anchorHash(32) || uint64 deadline

CAND_CALL    = qconDomain(32) || candidateOwner(20) || uint64 generation
             || uint64 nonce || uint64 deadline
             || uint64 anchorHeight || anchorHash(32)
             || uint32 op || bytes(opPayload)

SUBTREE_CERT = qconDomain(32) || uint8 version || uint8 signerRole
             || uint32 subtreeAlgID || candidateOwner(20)
             || uint64 generation || uint64 subtreeSeq
             || uint64 startEpoch || uint64 endEpoch || xmssPubKey(52)

EPOCH_FINAL  = qconDomain(32) || uint64 epochNum || uint64 terminalHeight
             || terminalBlockHash(32) || stateRoot(32)
             || nextEpochCommitteeRoot(32)

PEER_CERT    = qconDomain(32) || candidateOwner(20) || uint8 nodeRole
             || tlsEphemeralSPKIHash(32) || uint64 notBeforeUnix
             || uint64 notAfterUnix
```

#### 7.2 `XMSS-SHA2_16_192` (`0x30`) consensus message transcript

Signed via NIST SP 800-208 `XMSS_sign` (which internally applies randomized
`H_msg` with per-leaf `r(24)` and `SEED(24)`):

```
VOTE_MSG = qconDomain(32) || certID(32) || uint64 height || uint32 round
         || uint8 msgKind          // 0x00=PROPOSAL_VOTE, 0x01=LOCK_VOTE, 0x02=COMMIT_VOTE, 0x10=BLOCK_PROPOSAL
         || uint64 timestampNano
         || documentHash(32)       // blockHash for votes; BlockProposal.Hash() for proposals
```

### 8. Validator P2P Mesh Authentication & Post-Quantum Transport

Consensus security requires that an attacker with a CRQC cannot impersonate
validator `PeerID`s (Eclipse/MITM) or decrypt recorded validator-to-sentry BFT
streams:

1. **Transport Key Exchange (`X25519MLKEM768`)**: At or before `QConDualHeight`,
   all `iotex-core` consensus and sentry nodes MUST use `go-libp2p` `TLS 1.3` or
   `QUIC` transport configured with Go 1.26 standard-library hybrid
   `X25519MLKEM768` enabled and required for consensus-topic peers, disabling
   legacy `X25519`-only `Noise` fallback on validator/sentry ports.
2. **Hash-Based Peer Authentication (`PEER_CERT`)**: During handshake, a
   validator or authorized sentry presents a 24-hour (`notAfter - notBefore <= 86400s`)
   `PEER_CERT` binding its ephemeral TLS SubjectPublicKeyInfo SHA-256 digest to
   its on-chain `candidateOwner` via an `SLH-DSA-SHA2-192s` signature. Peers
   verify `PEER_CERT` once per connection setup (`< 4 ms`), eliminating reliance
   on long-lived `secp256k1` or `Ed25519` `PeerID` keys for validator authentication.
3. **Optional Symmetric PSK Defense-in-Depth**: Delegates SHOULD additionally
   configure rotating 256-bit symmetric Pre-Shared Keys (PSKs) on private
   validator-to-sentry tunnels (e.g., WireGuard PSK or TLS 1.3 external PSK
   mixed with `X25519MLKEM768`), preserving confidentiality even against a
   simultaneous break of `X25519` and `ML-KEM`.

### 9. Bandwidth, Storage, and Verification Cost

Assuming 24 active delegates, 2.5-second blocks (`34,560` blocks/day; `24`
epochs/day of `1,440` blocks each):

| Scheme | Per-Signature | Per-Block (`17` / `24` Signers) | Unpruned Annual Growth | Pruned Annual Retention (Checkpoints + 30d Window) | Block Verify CPU (4 cores, SHA-NI/ARMv8) |
|---|---|---|---|---|---|
| Classical `IIP-52` `BLS12-381` *(quantum-broken)* | 48 B / 96 B agg | ~0.2 KB | ~2.5 GB/yr | ~2.5 GB/yr | ~1.5 ms |
| Naive Hybrid (`ML-DSA-87 + SLH-DSA-192s`, `IIP-64 §4.7`) | 20,851 B | 354.5 KB / 500.4 KB | **6.31 TB/yr** | 6.31 TB/yr | ~28 ms |
| Naive Pure `SLH-DSA-SHA2-192s` per block | 16,224 B | 275.8 KB / 389.4 KB | **4.91 TB/yr** | 4.91 TB/yr | ~24 ms |
| **This IIP (`XMSS-SHA2_16_192` + Hourly `SLH-DSA` Checkpoint)** | **1,636 B** (`1,708 B` env) | **29.0 KB / 41.0 KB** | **~520 GB/yr** | **~46 GB/yr** (`~3.4 GB/yr` permanent `SLH-DSA` checkpoints + 30d rolling `XMSS`) | **`< 1.2 ms`** |

* Subtree rotation (`SubtreeCert = 16,334 B` once every up to 8 epochs per
  delegate) adds `< 60 KB` per 8 hours across all 24 delegates (`< 70 MB/year`,
  negligible).
* Generating a fresh `XMSS-SHA2_16_192` subtree on node startup requires
  $65{,}536 \times 51 \approx 3.34\times 10^6$ `SHA-256` compressions (`~15–25 ms`
  on a single modern server core with hardware SHA2 instructions).

---

## Rationale

* **Why pure hash instead of a lattice+hash hybrid in consensus?** Adding a
  lattice signature (`ML-DSA-87`, `+4,627 B` per signer) increases every BFT
  vote and block footer by `3.7×` (`+111 KB/block`) while adding **zero**
  security over `SHA-256` / `SHA-512`: `SLH-DSA` and `XMSS` already achieve
  Category-3 post-quantum security under standard SHA-2 assumptions alone, which
  every blockchain already depends on for block hashing and Merkle state roots.
  Removing lattices from consensus aligns consensus directly with `IIP-65`
  Bunker Mode.
* **Why `XMSS-SHA2_16_192` (`h = 16`) specifically?** `XMSS-SHA2_16_192` is an
  off-the-shelf NIST SP 800-208 standard parameter set (`OID = 0x0000000E`) at
  the exact same 192-bit Category-3 security level as `IIP-65`'s
  `SLH-DSA-SHA2-192s`. Compared to `h = 10` (`1,492 B` signature, `1,024`
  leaves—too small even for a single `1,440`-block epoch of 3-phase BFT votes),
  `h = 16` adds only `144 bytes` (`+9.6%`) to the signature while raising leaf
  capacity `64×` to `65,536` leaves (`~15` full epochs of BFT headroom), still
  generating in `< 25 ms` in RAM.
* **Why volatile-only RAM subtrees instead of HSM monotonic counters?** Requiring
  all 24 community delegates to procure custom PKCS#11 HSMs supporting stateful
  `XMSS` creates severe operational friction and vendor lock-in. Because a
  height-16 tree builds in `< 25 ms` and `SubtreeCert` delegation is cheap,
  never persisting `XMSS` secret state to disk eliminates crash/restore index
  reuse by construction on commodity Linux servers.
* **Why keep hourly stateless `SLH-DSA` checkpoints?** Checkpoints provide two
  major benefits at `< 3.5 GB/year`: (1) long-range historical finality depends
  purely on **stateless** FIPS 205 signatures, even if an operator later
  mishandles an expired subtree; and (2) full nodes can safely prune `90%+` of
  historical per-block `XMSS` witness bytes after 30 days.

---

## Backward Compatibility

* Before `QConGuardHeight`, no consensus, staking, or P2P rule changes.
* Between `QConGuardHeight` and `QConDualHeight`, candidate guarding is opt-in
  and backward-compatible with existing block explorers and voter staking tools.
* `QConDualHeight` and `QConPureHeight` are consensus-breaking hard forks
  requiring coordinated delegate upgrades. Historical blocks prior to each fork
  height continue to validate under the rules active at their respective heights
  (`secp256k1` or `IIP-52` `BLS12-381`).
* Voter staking actions (`CreateStake`, `DepositToStake`, `IIP-65`
  `BindBucketGuard` / `GuardedBucketOp`) remain 100% compatible.

---

## Test Cases

Implementations MUST include automated unit, fuzz, and multi-node `e2etest`
vectors covering at least:

1. **ACVP & RFC/NIST Conformance**: `SLH-DSA-SHA2-192s` (`0x12`) against NIST
   FIPS 205 ACVP vectors; `XMSS-SHA2_16_192` (`0x30`, `OID = 0x0000000E`)
   against NIST SP 800-208 reference vectors; exact `qconDomain` check for
   Mainnet and Testnet (`§7`).
2. **Candidate Control-Plane Lock**: Bind a candidate guard via
   `BindCandidateGuard`; verify that subsequent ECDSA-signed `CandidateUpdate`,
   `CandidateActivate`, self-stake `Unstake`, and locked `IIP-59` reward
   redirection fail with `ErrCandidateGuarded`, while `GuardedCandidateOp`
   (`UPDATE_PROFILE`, `ROTATE_ROOT`) succeeds and increments `nonce` /
   `generation`.
3. **Restart Subtree Rotation (Zero Index Reuse)**: Kill (`SIGKILL`) a running
   Roll-DPoS validator mid-epoch, restart it without persistent `XMSS` state,
   and verify it generates a fresh `SubtreeCert` with
   `subtreeSeq > highestSubtreeSeq`, attaches `inlineCert` once, and resumes
   BFT voting with zero rejected or duplicate `(certID, leafIndex)` pairs.
4. **Equivocation & Leaf-Reuse Rejection**: Inject two distinct `ConsensusVote`
   messages signed with the same `(certID, leafIndex)` (and separately a
   `BlockFooter` with a non-increasing `leafIndex` under the same `subtreeSeq`);
   verify immediate rejection with `ErrXMSSEquivocation`, blacklisting of
   `certID`, and generation of `SlashableLeafReuseProof`.
5. **Fault-Injection Self-Check (`Verify-Before-Release`)**: Inject a 1-bit flip
   into an intermediate WOTS+ chain during `SLH-DSA` and `XMSS` signing; verify
   the signer aborts in memory without transmitting the corrupted signature and
   rotates its active `XMSS` subtree.
6. **Expired / Wrong-Epoch `SubtreeCert`**: Verify rejection of `EndorsementV2`
   when `epochNum < startEpoch`, `epochNum > endEpoch`,
   `endEpoch - startEpoch + 1 > 8`, or after `ROTATE_ROOT` increments
   `CandidateGuardRecord.generation`.
7. **Epoch Finality Checkpoint & Pruning**: Execute across an epoch boundary
   (`height = 1440`), verify creation and validation of the 17-of-24 stateless
   `SLH-DSA` `EpochFinalityCheckpoint`, prune prior-epoch `EndorsementV2`
   signatures on a syncing full node, and verify fast-sync verification against
   the checkpoint.

---

## Security Considerations

* **Live VM Snapshot / Memory-Clone Hazard**: While never writing `XMSS` keys to
  disk eliminates crash/backup rollback, pausing and cloning a live VM's RAM or
  reverting a hypervisor memory snapshot could duplicate an active in-memory
  `nextLeaf` counter. Validator operators MUST run consensus signers on
  bare-metal hosts or VMs with live memory snapshotting disabled, and `iotex-core`
  MUST enforce `VMGENID` change detection (`§4.2`) plus immediate peer-reported
  `certID` blacklisting if duplicate `(certID, leafIndex)` votes ever appear on
  gossip.
* **Sub-Root vs. Cold Root Separation**: If a delegate enables an online
  `consensusSubRootPK` (`0x12`) for automated `SubtreeCert` rotation, compromise
  of the consensus host exposes `consensusSubRootPK` (allowing rogue votes until
  revoked) but **cannot** steal the candidate's self-stake, change
  `rewardAddress`, or rotate `rootPubKey`—all of which require the offline cold
  `rootPubKey`. The candidate owner can immediately revoke a compromised
  `consensusSubRootPK` via `GuardedCandidateOp(SET_CONSENSUS_SUBROOT)` from cold
  storage.
* **Gossip DoS Protection**: Before running `XMSS` (`~0.15 ms`) or `SLH-DSA`
  (`~3.5 ms`) verification on inbound P2P consensus messages, nodes MUST verify:
  (a) the peer connection is authenticated under an active delegate/sentry
  `PEER_CERT` (or rate-limited relay budget), (b) `candidateOwner` is in the
  current 24-delegate set, (c) `inlineCert` is only accepted when
  `subtreeSeq > highestSeenSubtreeSeq` with a rate cap of at most 2 new
  `SubtreeCert` announcements per delegate per epoch, and (d) malformed byte
  lengths fail immediately prior to hashing.
* **Relationship to IIP-64 §4.7**: This IIP provides the concrete, deployable
  Roll-DPoS consensus specification referenced at a high level in IIP-64 §4.7,
  replacing the `500 KB/block` lattice+hash per-block strawman with a pure-hash
  two-tier design that cuts steady-state block signature size by more than `12×`.

---

## Copyright

Copyright and related rights waived via
[CC0](https://creativecommons.org/publicdomain/zero/1.0/).
