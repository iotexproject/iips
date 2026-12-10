```
IIP: 65
Title: Bunker Mode: Quantum-Safe Staking Buckets
Author: Raullen Chai (@raullenchai), Chen Chen (@envestcc)
Discussions-to: https://github.com/iotexproject/iips/pull/87
Status: Draft
Type: Standards Track
Category: Core
Created: 2026-10-19
Revised: 2026-12-09 (Draft 6)
Requires: 59, 61, 64, 67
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
owner's secp256k1 key is broken, within the scope and exclusions defined below,
including the delayed recovery exception in §13.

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
namespace. It introduces two new staking actions:

* `BindBucketGuard`, sent by the bucket owner, attaches a guard to a bucket.
* `GuardedBucketOp` performs one of a closed set of bucket operations, authorized
  only by the guard.

On a guarded bucket, the existing ECDSA-authorized bucket actions fail. Any
account may sponsor (submit and pay for) a `GuardedBucketOp`. Hash-based
signatures rely on well-studied properties of hash functions and avoid the
elliptic-curve and structured-lattice assumptions, so a guard is robust to a
break of either.

This IIP is a self-contained first deliverable of the IIP-64 migration. It needs
no EVM precompile for native guard verification, no new address format, no
protocol-wide emergency freeze, no account-level key change, and no support from
exchanges, hardware wallets, or other chains.

**Draft 5 & Draft 6 extensions: modular two-stage activation, two non-convertible
bucket classes, IIP-66 third-party endorser interoperability, IIP-67
harmonization, and ERC-20 co-custody vaults.** Stage 1 Core `BucketGuard`
(`QSBHeight` / `EnableBucketGuard`, `ActionCore` `59–60`, `StakingNamespace` `9`,
`ReceiptStatus` `216–221`, already shipped in `iotex-proto` `v0.6.14` and
required by IIP-66 & IIP-68) activates independently without waiting for Class A
Vaults, EVM precompiles, or `CipherRegistry`. At `QConGuardHeight` (IIP-66 Stage
A), `GuardedBucketOp` adds guarded endorsement operations (`op = 7–9`:
`INTENT_TO_REVOKE`, `REVOKE`, `ENDORSE`) and pairs with IIP-66 `ENDORSER_CONSENT`
so third-party endorsers can protect endorsed self-stake and exit independently
under their own PQ `BucketGuard` key. Building on the same SLH-DSA-SHA2-192s
(`algID = 0x12`) verification engine under independent Stage 2 hardfork feature
flags (`QSBVaultHeight` / `QSBHarmonizeHeight`, `ActionCore` `66–75`,
`StakingNamespace` `10–13`, `ReceiptStatus` `225–238`, zero collision with
IIP-66's `61–65`, `14–23`, and `222–224`), §13 distinguishes two fixed-rule
bucket classes that MUST NOT convert into one another, harmonized with IIP-64
(`Type 0x05` / `0x64000B`), IIP-67 (`CipherRegistry` `0x670001`), and forward
IIP-68 (`BountyGuard`) composition:

* **Class B — Staking Bunker Bucket (Self-Custody, §§1–12).**
  Native PoS staking buckets earning rewards and voting, with **no emergency
  exit** (native maturity and withdrawal waits always apply) and guard-sovereign
  authority (**`Guard > Owner`**). Adds an optional owner-initiated T+90-day
  recovery window (`UNBIND_DELAY_SECONDS = 7,776,000` consensus seconds) with
  healthy guard `GuardUnbindCancel` (while keeping `unbindDelay = 0`, i.e.,
  healthy hard lock, as the default, with mandatory 90-day recovery unlocked if
  the guard scheme enters `TIER_3_QUARANTINED`), isolated `guardNonce` and
  `nextRequestId` (`recoveryNonce`) counters, monotonic `quarantineEpoch`
  non-cancellation, and `Type 0x05` sponsor nonce decoupling. Class B buckets
  encumbered by an active IIP-68 `BountyGuard` cannot bypass bounty locks via
  recovery.
* **Class A — Non-Staking Co-Custody Vault Bucket (Institutional Co-Custody,
  §13).** Zero-yield, zero-voting-power native vault buckets with owner-sovereign
  authority (**`Owner > Guard`**), designed for foundations, DAO treasuries,
  institutional holders, and independent post-quantum security custodians (as
  well as non-staking individual vaults). Co-signed (`Owner` + `Guard` SLH-DSA)
  withdrawals execute immediately (T+0) for an explicit `amount` directly to
  `recipient`. Unilateral `Owner` exit (`VaultInitiateExit`) enforces a
  mandatory **T+90-day** public on-chain cooldown (`7,776,000` consensus
  seconds) that `Guard` cannot cancel or extend, and permanently closes the
  vault upon `VaultFinalizeExit`. `Guard` alone cannot move funds or change
  ownership. Draft 6 adds `§13.7` (`IPQAssetVault` / `PQAssetVault` at
  `0x0000000000000000000000000000000000650001`), extending the exact Class A
  state machine and T+0 / T+90-day semantics to natively issued `ERC-20`
  tokens on IoTeX, settled purely on IoTeX Layer-1 without external custody
  wrappers.

### Overview

A guard is an additional lock, not a new owner. The bucket keeps its ECDSA owner,
its votes, and its rewards. What changes is who may move it.

```mermaid
flowchart LR
    ecdsa["ECDSA owner key<br/>secp256k1, breakable"]
    guard["Guard key<br/>SLH-DSA-SHA2-192s, hash-only"]
    sponsor["Sponsor<br/>any account, pays gas"]
    op["GuardedBucketOp<br/>UNSTAKE · WITHDRAW · TRANSFER<br/>CHANGE_CANDIDATE · RESTAKE · ROTATE<br/>+ QConGuardHeight: INTENT_TO_REVOKE · REVOKE · ENDORSE"]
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

*Figure 2. Once a bucket is guarded, the ECDSA key can only add funds to it.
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
4. **Votes are consensus.** IoTeX's 36 consensus delegates (rotating 24 active
   block producers per epoch, with a fixed BFT quorum of 17 across `17..24`
   active PQ-ready epoch seats under IIP-66) are elected by bucket votes.
   Someone who can forge an owner's ECDSA signature can redirect votes with
   `ChangeCandidate`. Guarding that operation removes a path to capturing
   consensus.
5. **The Class B vault also covers loss of the everyday key.** On a Class B
   staking bucket, if an owner loses their ECDSA key, the guard alone can
   withdraw the bucket to a new address or transfer it to a new owner, with any
   account paying the gas. (On Class A co-custody vaults, losing the Owner key
   freezes the vault until a co-signed operation or recovery policy applies.)
6. **Institutional co-custody without PoS distortion (Class A).** Foundations,
   DAO treasuries, venture funds, and large holders often manage assets across
   many wallets and require protocol-level co-custody with an independent
   post-quantum security custodian or co-signer—without consolidating funds into
   a single contract, without surrendering ultimate ownership to a third party
   that could deadlock funds, and without creating PoS yield-arbitrage paths.
   Separating a zero-yield, zero-voting **Class A Vault Bucket** (`Owner > Guard`,
   T+0 co-signed exit, mandatory T+90-day unilateral cooldown) from the staking
   **Class B Bunker Bucket** (`Guard > Owner`, PoS-bound) covers both personal
   sovereign self-custody and institutional co-custody cleanly on one shared
   SLH-DSA verification primitive.

## Specification

The key words MUST, MUST NOT, SHOULD, and MAY are to be interpreted as in RFC 2119.

### 1. Activation, staging, and dependencies

This IIP separates **Stage 1 Core BucketGuard** from **Stage 2 Class A
Co-Custody Vaults & Class B Recovery / IIP-67 Harmonization** using
**independent hardfork feature flags** and disjoint wire, status, and storage
allocations (§9.5), so Stage 1 activates cleanly on its own without waiting for
Class A Vault deployment, and Stage 2 can either activate at a separate fork
height or be split cleanly into a companion IIP document without changing any
protobuf tag, receipt status, or storage namespace number:

| Stage / Gate | Feature Flag & Fork Height | Wire / Storage / Status Scope | Exact Prerequisites |
|---|---|---|---|
| **Stage 1: Core `BucketGuard`** (§§2–12) | `FeatureCtx.EnableBucketGuard` (`QSBHeight`, governance-assigned) | `ActionCore` `59–60` (`bindBucketGuard`, `guardedBucketOp` ops `1–6`); `StakingNamespace` `9` (`_bucketGuard`); `ReceiptStatus` `216–221`; `BucketGuard` event & query APIs (shipped in `iotex-proto` `v0.6.14`) | Zanzibar Gamma (`RevertStakingStateOnFailedReceipt`, §9) and `IIP-64` algorithm ID `0x12`. Requires **no** EVM precompile (`0x64000B`), **no** `CipherRegistry` (`0x670001`), and **no** Stage 2 Vault deployment. Required upstream by `IIP-66` and `IIP-68`. |
| **IIP-66 Stage A Interoperability** (§3, §6, §9.2) | `FeatureCtx.EnableBucketGuard && FeatureCtx.EnableQConStageA` (`QConGuardHeight >= QSBHeight`) | `GuardedBucketOp` ops `7–9` (`INTENT_TO_REVOKE`, `REVOKE`, `ENDORSE`) on `_bucketGuard = 9`; third-party endorser `ENDORSER_CONSENT` (`IoTeX-PQ-Endorser-Consent-v1`) interoperability with `IIP-66` `_endorserConsent = 23` | Stage 1 (`EnableBucketGuard`) and `IIP-66` Stage A (`QConGuardHeight`). Preserves all Stage 1 schemas, tags, and test vectors unchanged. |
| **Stage 2: Class A Vaults, Class B Recovery & IIP-67 Harmonization** (§13) | `FeatureCtx.EnableQSBVault` / `FeatureCtx.EnableQSBHarmonize` (`QSBVaultHeight` / `QSBHarmonizeHeight`, each `>= QSBHeight`) | `ActionCore` `66–75` (`10` slots, non-overlapping with `IIP-66` `61–65`); `StakingNamespace` `10–13` (`_vaultBucket`, `_vaultGuard`, `_vaultMeta`, `_stakingGuardV2`, non-overlapping with `_bucketGuard = 9` and `IIP-66` `14–23`); `ReceiptStatus` `225–238` (non-overlapping with `IIP-66` `222–224`); `GuardedBucketOp` `op = 10` (`SET_REWARD_PIN`); companion `PQAssetVault` (`0x...650001`) | Stage 1 (`EnableBucketGuard`), `IIP-64` (`Type 0x05` / `0x64000B`), and `IIP-67` (`CipherRegistry` `0x670001`). `QSBVaultHeight` and `QSBHarmonizeHeight` MAY be assigned the same fork height or separate fork heights; before their respective activation heights, Stage 2 actions are invalid and earlier blocks retain historical rules. |

Before `QSBHeight`, `BindBucketGuard` (`59`) and `GuardedBucketOp` (`60`) are
invalid actions. Before `QConGuardHeight`, `GuardedBucketOp` ops `7–9` are
invalid actions. Before `QSBVaultHeight` / `QSBHarmonizeHeight`, Stage 2
actions (`66–75`) and `GuardedBucketOp` `op = 10` are invalid actions. Calendar
rollout targets appear only in the non-normative *Informative Rollout Notes*
section below and are not consensus rules.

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

This table pins algorithm parameters, not lifecycle authorization. From
`QSBHarmonizeHeight`, §13.8 requires execution-position
`CipherRegistry` (`0x670001`) tier checks and the checked `uint32 algID ↔
uint16 schemeId` adapter. Consensus under `ParamsV1` does not depend on later
edits of the IIP-64 or IIP-67 registries; expanding the accepted algorithm set
requires a new parameter version and fork (§8).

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
revoke (or, from `QConGuardHeight`, a guarded `REVOKE`, §6); it does not
disappear when it expires. Under Stage 1 (strictly before `QConGuardHeight`), a
bucket that was ever endorsed and not revoked is out of scope under (c), and
wallets SHOULD detect this and guide the owner to revoke the endorsement before
binding.

**IIP-66 Stage A (`QConGuardHeight`) third-party endorser PQ consent and
independent PQ exit.** Once `QConGuardHeight` (`FeatureCtx.EnableQConStageA`)
activates alongside `EnableBucketGuard`, IIP-66 separates **candidate-owned**
self-stake (`bucket.Owner == cand.Owner`, protected by IIP-66
`CandidateGuardRecord` and released via root-signed `OpReleaseSelfStake`) from
**third-party endorsed** self-stake (`bucket.Owner != cand.Owner`):

* **Binding on a third-party endorsed bucket:** At `BindBucketGuard`, if (b) or
  (c) holds, the bucket's candidate exists, `bucket.Owner != cand.Owner`, and
  the bucket is NOT already locked in a candidate's `protectedSelfStakeBuckets`
  (`_protectedBucket` absent), the third-party endorser MAY bind its own IIP-65
  `BucketGuard` (`_bucketGuard = 9`). Alternatively, a third-party holder MAY
  bind a `BucketGuard` first and then endorse a candidate (`bucket.Owner !=
  cand.Owner`) using `GuardedBucketOp` `OpEndorse` (`op = 9`, §6).
* **Explicit `ENDORSER_CONSENT` (no unilateral candidate lock-in):** Binding an
  IIP-66 `CandidateGuard` or calling `ACTIVATE_SELF_STAKE` MUST NEVER
  unilaterally lock a third-party endorser's principal. To protect a third-party
  endorsed self-stake bucket against forged classical ECDSA
  `IntentToRevoke`/`Revoke` after an ECDSA break, the third-party endorser MUST
  hold an active IIP-65 `BucketGuard` on `bucketIndex` and sign an explicit
  `ENDORSER_CONSENT` message under FIPS 205 context
  `IoTeX-PQ-Endorser-Consent-v1` (28 bytes, IIP-66 §3.2/§7):

  ```
  ENDORSER_CONSENT = qconDomain(32) || candidateID(20) || uint64(bucketIndex)
                   || uint64(bucketGuardGeneration) || uint64(consentNonce)
  ```

  where `consentNonce = 0` at `BindCandidateGuard` and `GuardedCandidateOp.nonce`
  at `ACTIVATE_SELF_STAKE`. Upon verifying that signature against the active
  `BucketGuard` key, IIP-66 records `_endorserConsent` (`StakingNamespace` `23`)
  and adds `bucketIndex` to `protectedSelfStakeBuckets` (tagged as third-party
  consented). Classical ECDSA `CandidateEndorsement` (`IntentToRevoke`/`Revoke`)
  on `bucketIndex` then fails with `ErrBucketGuarded` / `ErrCandidateGuarded`.
* **Independent PQ exit without candidate lock-in:** The candidate's cold root
  NEVER acquires authority over third-party principal (IIP-66
  `OpReleaseSelfStake` MUST reject `bucket.Owner != cand.Owner` with
  `ErrGuardScope`). Instead, the consenting third-party endorser exits
  **exclusively under its own `BucketGuard` PQ key** via `GuardedBucketOp`
  `OpIntentToRevoke` (`op = 7`) and `OpRevoke` (`op = 8`) (§6, §9.2), obeying
  the existing `EndorsementWithdrawWaitingBlocks` delay and any `IIP-61`
  candidate exit queue confirmation. Upon completed `OpRevoke`,
  `_endorserConsent`, `protectedSelfStakeBuckets`, `_protectedBucket`, and the
  endorsement record for `bucketIndex` are cleaned up atomically in the same
  snapshot, leaving the endorser free to execute guarded `RESTAKE`
  (`autoStake = false`), `UNSTAKE`, and `WITHDRAW` independently.

*Rationale:* candidate-level operations (`CandidateActivate`,
`CandidateDeactivate`, `CandidateTransferOwnership`, and the scheduled exit queue
of IIP-61) can change a self-stake bucket's role and vote weight under the
candidate's ECDSA key. They cannot be guarded without migrating candidate keys.
Excluding candidate-owned self-stake in Stage 1 keeps every path that changes a
guarded bucket inside §6. Protecting candidate-owned delegate self-stake is
handled by IIP-66 (`CandidateGuardRecord` + `OpReleaseSelfStake`, IIP-66
§3.2/§3.3), while third-party endorsed self-stake composes cleanly with this
IIP's `BucketGuard` via `ENDORSER_CONSENT` and guarded endorsement ops `7–9` at
`QConGuardHeight`.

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
  uint32 algID       = 1;  // 0x12
  bytes  publicKey   = 2;  // empty iff cleared
  uint64 generation  = 3;  // incremented on every key change: bind, rotate, transfer, clear
  uint64 nonce       = 4;  // incremented on every successful GuardedBucketOp
  uint64 boundHeight = 5;  // height of the most recent key change, kept in a tombstone
}
```

* A bucket is **guarded** iff a record exists with a non-empty `publicKey`.
* An absent record is treated as `generation = 0, nonce = 0`.
* `generation` and `nonce` MUST NOT decrease or reset during a bucket's
  lifetime, including across a clear followed by a rebind. Clearing a guard (§6,
  TRANSFER with `clearGuard`) keeps the record as a tombstone: `algID = 0`, an
  empty `publicKey`, both counters retained, and `boundHeight` set to the
  clearing height. A counter overflow fails the action with
  `ErrGuardMismatch`. Each increment costs a paid action, so this check is
  defensive and is not expected to trigger.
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
  bytes  acceptSig   = 4;   // by publicKey over ACCEPT (§7)
}
```

Stateless validation (failure = invalid action): size (§8); `algID = 0x12`; `len(publicKey) = 48`; `len(acceptSig) = 16,224`; intrinsic
gas.

Execution (deterministic failures = failed receipt, §9.3):

1. Snapshot the state manager.
2. Load the bucket. It must exist (`ErrInvalidBucketIndex`) and be native
   (`ErrGuardScope`).
3. The authenticated outer sender MUST be the owner (`ErrUnauthorizedOperator`);
   Type `0x05` sender resolution follows §13.8. Under `W-04` / `Entry #023`,
   unexposed hash-hidden `0x` accounts MAY authenticate `BindBucketGuard` via
   an `IIP-64` `Type 0x05` envelope after (or atomically with) `registerWithProof`
   in `PQKeyRegistry`, establishing `PQ_ONLY` authority without ever exposing a
   classical `secp256k1` public key on chain.
4. §3 (b) and (c) must hold structurally (`ErrGuardScope`).
5. The guard record must be absent or a tombstone (`ErrGuardScope`).
6. `generation + 1` must not overflow (`ErrGuardMismatch`).
7. From `QSBHarmonizeHeight`, require the incoming algorithm to satisfy §13.8
   (execution-position `CipherRegistry` `0x670001` check and checked `uint32`
   to `uint16` adapter), then verify `acceptSig` over `ACCEPT(newGeneration =
   generation+1, resultingOwner = owner, callHash = 0^64)` (`ErrGuardSignature`).
   This is the proof of possession. No staking or guard state is written before
   this step succeeds.
8. Write `{algID, publicKey, generation+1, nonce (unchanged), boundHeight =
   blockHeight}`, emit the bind log, and settle.

Binding is never closed (no cutoff). After an ECDSA compromise, an attacker can
bind an unguarded bucket immediately, even while it is still locked by maturity
or withdraw delays; binding confers no recovery entitlement on the previous ECDSA
controller. **Protection requires binding before compromise.**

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
message NewGuard { uint32 algID = 1; bytes publicKey = 2; bytes acceptSig = 3; }
```

| `op` | Name | Effect (reuses existing handler semantics unless noted) |
|---|---|---|
| 1 | UNSTAKE | As `Unstake`, including the auto-stake, maturity, and endorsement preconditions |
| 2 | WITHDRAW | As `WithdrawStake`, but credits `recipient` rather than the caller. Deletes the bucket and the guard |
| 3 | TRANSFER | As `TransferStake` to `newOwner`. Exactly one of `newGuard` / `clearGuard` MUST be set. `newOwner` MUST differ from the current owner (use ROTATE instead) |
| 4 | CHANGE_CANDIDATE | As `ChangeCandidate`. `candidateName` MUST resolve, at execution time, to `expectedCandidateID` |
| 5 | RESTAKE | As `Restake` with `duration` and `autoStake`, including the existing duration validation (duration 0 is accepted, as for `Restake`) |
| 6 | ROTATE | Replace the key with `newGuard`. `generation += 1`. Rotating to the same key is permitted; it advances the counters and thereby invalidates every outstanding signed op |
| 7 | `INTENT_TO_REVOKE` (`OpIntentToRevoke`) | Gated at `QConGuardHeight` (`EnableQConStageA`): third-party endorser initiates endorsement revocation on a guarded bucket (no op-specific fields). Sets endorsement `ExpireHeight` (including `EndorsementWithdrawWaitingBlocks` if active self-stake), §9.2 |
| 8 | `REVOKE` (`OpRevoke`) | Gated at `QConGuardHeight` (`EnableQConStageA`): third-party endorser completes endorsement revocation (or requests/completes `IIP-61` candidate exit when active self-stake, no op-specific fields), atomically cleaning up `_endorserConsent`, `protectedSelfStakeBuckets`, `_protectedBucket`, and the endorsement record so the endorser can independently unstake/withdraw, §9.2 |
| 9 | `ENDORSE` (`OpEndorse`) | Gated at `QConGuardHeight` (`EnableQConStageA`): third-party endorser (`bucket.Owner != cand.Owner`) creates a non-expiring endorsement on a guarded bucket not in `protectedCandidateBucket` (no op-specific fields), §9.2 |
| 10 | `SET_REWARD_PIN` | Optional Stage 2 (`QSBVaultHeight` / `QSBHarmonizeHeight`): pin Class B bucket rewards either to enforced `autoStake` compounding or to a guard-pinned `rewardRecipient` (hash-hidden or `PQ_ONLY`), overriding account-level ECDSA reward routing (§13.4) |

Unknown `op` values MUST be rejected. Ops `7–9` are invalid actions strictly
before `QConGuardHeight`, carry no extra op-specific fields (`6–13` MUST be
empty/zero), and reuse the exact Stage 1 `GuardedBucketOp` protobuf layout and
`CALL` transcript (`IoTeX-PQ-Bucket-Call-v1`). Op `10` is invalid strictly
before Stage 2 activation (`QSBVaultHeight` / `QSBHarmonizeHeight`). There is no
generic inner-action wrapper.

**Roles.** The authenticated outer sender is the **sponsor** (§13.8). It pays
gas and advances its own account nonce, and has no other effect. The guard is
the bucket **authority**. The sponsor may be any account, including the owner.
Handlers MUST receive the guard authorization explicitly, as the grant of §10
scoped to `(bucketIndex, generation, nonce, op)`. It MUST NOT be implemented as
a general flag that bypasses ownership checks, and every handler MUST act on
`GuardedBucketOp.bucketIndex` only.

**Sponsor binding.** If `sponsor` is non-empty, the authenticated outer sender
MUST equal it (`ErrUnauthorizedOperator`). An empty `sponsor` makes the op a
**bearer authorization**: anyone who obtains it can submit it. Bearer mode lets
an adversary copy a broadcast op and execute it first, so that the original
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

**Web3 entry.** Both actions MAY also be submitted as Ethereum-format
transactions to the native staking address, one ABI method per action and op.
The ABI form is only an envelope. It MUST decode to the same
`BindBucketGuard` / `GuardedBucketOp` value, and validity, transcripts, and gas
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

The op is given by the method. `anchorHash` is the 32-byte block hash. A
`sponsor` of the zero address decodes to an empty `sponsor`; a non-empty
`sponsor` cannot be the zero address, so the mapping is unambiguous.
`newGuard` is absent when `newAlgID`, `newPublicKey`, and `newAcceptSig` are
all empty, and present otherwise; a present but empty `newGuard`, which fails
the per-op field rules anyway, cannot be expressed in this form.

### 7. Signed transcripts

Domain separation uses the FIPS 205 context string. Each message type has its
own context, following the IIP-64 naming convention (`IoTeX-PQ-<Purpose>-v1`):

| Message | Signed by | `ctx` (ASCII) |
|---|---|---|
| CALL | current guard key | `IoTeX-PQ-Bucket-Call-v1` (23 bytes) |
| ACCEPT | incoming guard key | `IoTeX-PQ-Bucket-Accept-v1` (25 bytes) |

*(Cross-IIP note: from `QConGuardHeight`, a third-party endorser's active
`BucketGuard` key MAY also sign IIP-66's `ENDORSER_CONSENT` message under the
dedicated 28-byte FIPS 205 context `IoTeX-PQ-Endorser-Consent-v1` over
`qconDomain`, IIP-66 §7. Because both the FIPS 205 context and the chain domain
differ, an `ENDORSER_CONSENT` signature can never replay as a `CALL` or
`ACCEPT`, and vice versa.)*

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
(Mainnet `1`, Testnet `2`, BunkerNet `3`), **not** the EVM network ID
(`4689` / `4690` / `4691`), and `genesisHash` is the network's genesis block
hash, `block.GenesisHash()` in iotex-core. It equals `genesis.Genesis.Hash()`:
a Blake2b-256 over a fixed subset of the genesis configuration (timestamp, gas
limits, block interval, delegate counts, initial balances, genesis delegates,
poll and rewarding parameters). Hardfork heights are not part of it, so it does
not change at upgrades. Wallets cannot recompute it from public data. They read
it from a node, as the parent hash of block 1 or as
`eth_getBlockByNumber(0).hash`, or use the published values:

| Network | Native `chainID` (`uint32`) | EVM `chainId` (`uint64`) | `genesisHash` | `qsbDomain` |
|---|---|---|---|---|
| Mainnet | `1` (`0x00000001`) | `4689` (`0x0000000000001251`) | `b337983730981c2d50f114eed5da9dd20b83c8c5e130beefdb3001dc858cfe8b` | `49d87941a7e817ba842f0f3ec9252840a56d0d090ec50f1d6938fc8a82bed871` |
| Testnet | `2` (`0x00000002`) | `4690` (`0x0000000000001252`) | `5e31a9f95ca4de82bd6f5ed9b465c6474bba27f1c5d31747393a555ce1f41607` | `5f917f80a9bc0a0ed98df4b02f74ebe111f8289f4e467a92e48fb3a2ae9f997d` |
| BunkerNet | `3` (`0x00000003`) | `4691` (`0x0000000000001253`) | `<BUNKERNET_GENESIS_HASH>` (pinned canonical block-0 header hash at BunkerNet cutover) | `SHA-256("IoTeX-PQ-Bucket-Domain-v1" || 0x00000003 || bytes32(BUNKERNET_GENESIS_HASH))` |

`BUNKERNET_GENESIS_HASH` MUST be the pinned canonical block-0 header hash for
that deployment, not a caller input; native `qsbDomain` MUST NOT substitute EVM
ChainID `4691` (while pre-launch BunkerNet genesis configuration hashes are
tracked during network bootstrap, the canonical block-0 header hash and
resulting 32-byte `qsbDomain` vector are pinned at network cutover).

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

* **Size (`QSBSizeV1`).** Validity and pricing are defined over the **decoded**
  `BindBucketGuard` / `GuardedBucketOp` value, not over received bytes (decoders
  upstream of staking, such as API, gossip, and block deserialization, see only
  decoded messages). `size` is computed from the semantic fields by the formula
  below, not by a protobuf serializer, so it does not depend on any protobuf
  runtime. The tag length follows the protobuf wire format: every field of
  `BindBucketGuard` and `NewGuard`, and fields 1–15 of `GuardedBucketOp`, take a
  1-byte tag, while `anchorHeight` (16) and `anchorHash` (17) take a 2-byte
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
  `2^21 ≤ anchorHeight < 2^28`, which covers mainnet heights.
* **Limits** are checked in stateless validation.
* **Intrinsic gas:** `G_BASE + G_BYTE·size + k·G_VERIFY`, where `k` is the number
  of SLH-DSA verifications the action requires (1, or 2 with `newGuard`). A bind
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

Size (§8); valid UTF-8 in `candidateName`; known `op` active at the block
height (`1–6` from `QSBHeight`; `7–9` additionally require `QConGuardHeight` /
`EnableQConStageA` and carry no op-specific fields; `10` additionally requires
Stage 2 `QSBVaultHeight` / `QSBHarmonizeHeight`); per-op field rules
(required fields present, all others at default); fixed lengths (20-byte
addresses, 48-byte keys, 16,224-byte signatures, 32-byte `anchorHash`,
`newGuard.algID = 0x12`); no zero address in `recipient`, `newOwner`, or
`sponsor`; `deadline > 0`; `anchorHeight > 0`; `anchorHeight ≤ deadline`;
`deadline − anchorHeight ≤ MAX_DEADLINE_WINDOW`; existing staking sanity checks
for the op (e.g. restake duration bound, candidate-name format); intrinsic gas.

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
5. Op-specific state preconditions, with the existing handlers' receipt
   statuses, in this order:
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
     `newOwner` is not a native protocol address and has no contract code.
   * CHANGE_CANDIDATE: from `QConGuardHeight` (when delegate endorsement is
     enabled), the bucket is not endorsed (`ErrInvalidBucketType`);
     `candidateName` resolves to a candidate
     (`ErrCandidateNotExist`); its identifier equals `expectedCandidateID`
     (`ErrCandidateMismatch`); the bucket's current candidate exists
     (`ErrCandidateNotExist`); the bucket is not unstaked
     (`ErrInvalidBucketType`); the new candidate differs from the current one
     (`ErrCandidateAlreadyExist`).
   * RESTAKE: the bucket's candidate exists (`ErrCandidateNotExist`); the
     bucket is not unstaked (`ErrInvalidBucketType`); if the duration is
     reduced, `autoStake` is off (`ErrInvalidBucketType`) and the staked
     duration has elapsed (`ErrReduceDurationBeforeMaturity`).
   * ROTATE: none.
   * `ENDORSE` (`op = 9`, from `QConGuardHeight`): the bucket is NOT in
     `protectedCandidateBucket` (`ErrCandidateGuarded`); the bucket's candidate
     exists (`ErrCandidateNotExist`); `bucket.Owner != candidate.Owner`
     (`ErrGuardScope` — candidate owners cannot endorse their own bucket via
     `BucketGuard`); existing `validateEndorsement` preconditions pass. On
     apply, writes an active non-expiring endorsement (`ExpireHeight =
     endorsementNotExpireHeight`) via `EndorsementStateManager.PutWithAuth`
     under the `OpEndorse` grant.
   * `INTENT_TO_REVOKE` (`op = 7`, from `QConGuardHeight`): the bucket's
     candidate exists (`ErrCandidateNotExist`); if `bucket.Owner ==
     candidate.Owner` and the bucket is in `protectedCandidateBucket`, fail
     `ErrCandidateGuarded`; existing `validateIntentToRevokeEndorsement`
     preconditions pass. On apply, writes `ExpireHeight = blockHeight` (plus
     `EndorsementWithdrawWaitingBlocks` if the bucket is active self-stake) via
     `PutWithAuth` under the `OpIntentToRevoke` grant.
   * `REVOKE` (`op = 8`, from `QConGuardHeight`): the bucket's candidate exists
     (`ErrCandidateNotExist`); if `bucket.Owner == candidate.Owner` and the
     bucket is in `protectedCandidateBucket`, fail `ErrCandidateGuarded`;
     existing `validateRevokeEndorsement` preconditions pass (including
     `EndorsementWithdrawWaitingBlocks`). If `candidate.SelfStakeBucketIdx ==
     bucket.Index`:
     * when the `IIP-61` candidate exit queue is active
       (`!NoCandidateExitQueue`): if `candidate.DeactivatedAt == 0`, apply
       requests third-party candidate deactivation (emitting
       `CandidateDeactivationRequested`) and retains the endorsement until the
       scheduled exit height; if `candidate.DeactivatedAt ==
       candidateExitRequested`, fail `ErrExitNotScheduled`; if
       `candidate.DeactivatedAt > blockHeight`, fail `ErrExitNotReady`;
     * once the scheduled exit height is reached (or when
       `NoCandidateExitQueue`), dry-run candidate self-stake clearing in step 5,
       and in step 7 complete third-party deactivation / clear self-stake (also
       deducting any frozen self-stake bonus from an active IIP-66
       `EmergencyElectionFreeze`), atomically remove `bucket.Index` from
       `_endorserConsent`, `protectedSelfStakeBuckets`, and `_protectedBucket`
       when `bucket.Owner != candidate.Owner`, and delete the endorsement via
       `DeleteWithAuth` under the `OpRevoke` grant.

   Then the vote updates of the existing handler, with its statuses. Strictly
   before `QConGuardHeight`, the scope rules of §3 keep a guarded bucket from
   being endorsed or a self-stake bucket, so the endorsement and self-stake
   checks cannot fail there; from `QConGuardHeight`, those checks MUST run so
   guarded third-party endorsed buckets obey `EndorsementWithdrawWaitingBlocks`,
   `IIP-61` exit timing, and active `EmergencyElectionFreeze` vote accounting.
6. From `QSBHarmonizeHeight`, enforce §13.8 execution-position `CipherRegistry`
   (`0x670001`) tier eligibility and §13.2/§13.4 pending-recovery freeze checks
   before granting authority. Verify CALL, then ACCEPT if present
   (`ErrGuardSignature`).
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
    state "Tombstone (no key, counters kept)" as Tombstone
    state "Deleted (bucket and record)" as Deleted

    [*] --> Unguarded
    Unguarded --> Guarded: BIND, generation + 1
    Guarded --> Guarded: UNSTAKE, CHANGE_CANDIDATE, RESTAKE, nonce + 1
    Guarded --> Guarded: ROTATE or TRANSFER with newGuard, new key, generation + 1, nonce + 1
    Guarded --> Tombstone: TRANSFER with clearGuard, generation + 1, nonce + 1
    Tombstone --> Guarded: BIND, generation + 1
    Guarded --> Deleted: WITHDRAW to the signed recipient
    Tombstone --> Deleted: legacy WithdrawStake or MigrateStake
    Unguarded --> Deleted: legacy WithdrawStake or MigrateStake
    Deleted --> [*]
```

*Figure 5. Counters never decrease while the bucket exists, so a signature
from an earlier key or an earlier binding can never execute again. Only a
guard signature leads out of the Guarded state.*

| op | Bucket effect | Guard record after |
|---|---|---|
| UNSTAKE / CHANGE_CANDIDATE / RESTAKE | existing handler effect | `nonce+1`; other fields unchanged |
| WITHDRAW | bucket deleted, amount credited to `recipient` | **deleted** (log reports consumed `nonce` and resulting `nonce+1`) |
| TRANSFER + `newGuard` | owner := `newOwner` | key := new; `generation+1`; `nonce+1`; `boundHeight` := height |
| TRANSFER + `clearGuard` | owner := `newOwner` | tombstone (`algID 0`, empty key); `generation+1`; `nonce+1`; `boundHeight` := height |
| ROTATE | none | key := new; `generation+1`; `nonce+1`; `boundHeight` := height |
| `INTENT_TO_REVOKE` / `REVOKE` / `ENDORSE` (`QConGuardHeight`) | endorsement state transition (and IIP-61 deactivation + third-party consent/protection cleanup on completed `REVOKE`, §9.2) | `nonce+1`; other fields unchanged |
| `SET_REWARD_PIN` (Stage 2) | updates Class B reward pin in `_stakingGuardV2` (§13.4) | `nonce+1`; other fields unchanged |

#### 9.5 Receipt statuses and Unified Cross-IIP 64–68 Allocation Table

Stage 1 `ReceiptStatus` values, as assigned in `iotex-proto` v0.6.14:
`ErrBucketGuarded = 216`, `ErrBucketNotGuarded = 217`, `ErrGuardMismatch = 218`,
`ErrGuardSignature = 219`, `ErrGuardScope = 220`, `ErrCandidateMismatch = 221`.
A counter overflow (§4) is reported as `ErrGuardMismatch`; there is no separate
status. Existing `ErrInvalidBucketIndex (202)` and
`ErrUnauthorizedOperator (203)` are reused as stated. The Stage 1 `ActionCore`
oneof fields are `bindBucketGuard = 59` and `guardedBucketOp = 60`
(`iotex-proto` v0.6.14).

**Unified Cross-IIP 64–68 Wire & Storage Allocation Table.** All `ActionCore`
oneof tags (`56–79`), `ReceiptStatus` values (`200–245`), and
`state.StakingNamespace` key prefix tags (`0–23` plus isolated `iip68`
namespace) MUST obey this unified registry — identical to IIP-66 Draft 4 §3.1 —
with **zero overlap** across IIP-64 through IIP-68. Stage 2 IIP-65 extensions
explicitly avoid colliding with IIP-66's `ActionCore` `61–65`, `ReceiptStatus`
`222–224`, and `StakingNamespace` `14–23`:

| Surface | ID / Tag | Symbol / Record | IIP / Stage | Notes |
|---|---|---|---|---|
| `ActionCore.action` | `56–58` | `setCommissionRate` (`56`), `setVoterRewardOptIn` (`57`), `setVoterRewardDestination` (`58`) | `IIP-59` | Deployed (`iotex-proto` `v0.6.14`) |
| `ActionCore.action` | `59–60` | `bindBucketGuard` (`59`), `guardedBucketOp` (`60`) | `IIP-65` Stage 1 | Shipped (`iotex-proto` `v0.6.14`); prototype Stage 2 vault multiplexing MUST migrate to `66–75` before Stage 2 activation |
| `ActionCore.action` | `61–65` | `bindCandidateGuard` (`61`), `guardedCandidateOp` (`62`), `submitEpochCheckpoint` (`63`), `emergencyElectionFreeze` (`64`), `submitResumeHorizon` (`65`) | `IIP-66` | Reserved for `IIP-66`; `IIP-65` MUST NOT use `61–65` |
| `ActionCore.action` | `66–75` | `vaultCreate` (`66`), `vaultAddDeposit` (`67`), `vaultCoSignedOp` (`68`), `vaultGuardOp` (`69`), `vaultInitiateExit` (`70`), `vaultFinalizeExit` (`71`), `guardUnbindInitiate` (`72`), `guardUnbindCancel` (`73`), `cancelAndEscape` (`74`), `guardUnbindFinalize` (`75`) | `IIP-65` Stage 2 | Reserved (`10` slots for Class A Vaults & Class B Recovery) |
| `ActionCore.action` | `76–77` | `attachBountyGuard` (`76`), `guardedBountyClaim` (`77`) | `IIP-68` | Reserved for native `BountyGuard` actions |
| `ActionCore.action` | `78–79` | Reserved expansion | Cross-IIP `64–68` | Unallocated |
| `ReceiptStatus` | `200–215` | Existing staking codes | Core staking | Deployed (`iotex-proto` `v0.6.14`) |
| `ReceiptStatus` | `216–221` | `ErrBucketGuarded` (`216`), `ErrBucketNotGuarded` (`217`), `ErrGuardMismatch` (`218`), `ErrGuardSignature` (`219`), `ErrGuardScope` (`220`), `ErrCandidateMismatch` (`221`) | `IIP-65` Stage 1 | Shipped (`iotex-proto` `v0.6.14`); `218–220` shared with `IIP-66` & `IIP-68` |
| `ReceiptStatus` | `222–224` | `ErrCandidateGuarded` (`222`), `ErrCandidateNotGuarded` (`223`), `ErrDuplicateCandidatePQKey` (`224`) | `IIP-66` | Reserved for `IIP-66`; `IIP-65` MUST NOT use `222–224` |
| `ReceiptStatus` | `225–238` | `ErrClassMismatch` (`225`), `ErrVaultUnbinding` (`226`), `ErrVaultClosed` (`227`), `ErrAlreadyUnbinding` (`228`), `ErrUnbindNotElapsed` (`229`), `ErrUnbindElapsed` (`230`), `ErrCancelCooldown` (`231`), `ErrStaleRequestId` (`232`), `ErrFutureRequestId` (`233`), `ErrBelowMinBalance` (`234`), `ErrGuardQuarantined` (`235`), `ErrPendingRecoveryFreeze` (`236`), `ErrBountyEncumbered` (`237`), `ErrUnsafeClassACustody` (`238`) | `IIP-65` Stage 2 | Reserved (`14` Stage 2 statuses) |
| `ReceiptStatus` | `239–245` | `IIP-68` & expansion | `IIP-68` / Reserved | Unallocated |
| `StakingNamespace` | `0–8` | `_const` (`0`), `_bucket` (`1`), `_voterIndex` (`2`), `_candIndex` (`3`), `_endorsement` (`4`), `_candidateRewardSnapshot` (`5`), `LSDVoterIndexPrefix` (`6`), `eracow.ControlPrefix` (`7`), `eracow.EntryPrefix` (`8`) | Core / `IIP-59` / LSD / EraCoW | Deployed |
| `StakingNamespace` | `9` | `_bucketGuard` | `IIP-65` Stage 1 | Class B guard; `key = 0x09 \|\| uint64_be(bucketIndex)` |
| `StakingNamespace` | `10–13` | `_vaultBucket` (`10`), `_vaultGuard` (`11`), `_vaultMeta` (`12`), `_stakingGuardV2` (`13`) | `IIP-65` Stage 2 | Reserved (`10–12` Class A vaults; `13` Class B V2 recovery/reward-pin metadata); isolated from `9` and `14–23` |
| `StakingNamespace` | `14–23` | `_candGuard` (`14`), `_subtreeCert` (`15`), `_consensusCursor` (`16`, retired), `_epochCheckpoint` (`17`), `_epochCommittee` (`18`), `_usedXMSSKey` (`19`), `_protectedBucket` (`20`), `_protectedBucketMeta` (`21`), `_electionFreeze` (`22`), `_endorserConsent` (`23`) | `IIP-66` | Reserved for `IIP-66`; `IIP-65` MUST NOT use `14–23` |
| `iip68` namespace | `B`, `C`, `R` | `BountyRecord`, `BountySlot`, reservation | `IIP-68` | Dedicated namespace; zero collision with `StakingNamespace` |
| EVM system contracts | `0x640001`, `0x650001`, `0x670001`, `0x670002` | `PQKeyRegistry`, `PQAssetVault`, `CipherRegistry`, `BountyVaultRegistry` | `IIP-64`, `IIP-65`, `IIP-67` | Contract storage; no `StakingNamespace` tag used |

#### 9.6 Mempool policy (non-consensus)

Nodes SHOULD run §9.2 steps 2–6 against their current state when admitting a
`GuardedBucketOp` or `BindBucketGuard`, and SHOULD neither keep nor relay one
that fails. This keeps invalid-signature actions, which are 16–34 KB each, out
of gossip and out of honest proposers' blocks. It is relay policy only: every
step is re-evaluated against execution-time state, and a block containing a
failing action remains valid.

### 10. Effects on existing actions

On a guarded bucket:

| Existing action | Result |
|---|---|
| `Unstake`, `WithdrawStake`, `TransferStake` (including consignment), `ChangeCandidate`, `Restake` | Failed receipt `ErrBucketGuarded` |
| `MigrateStake` | Failed receipt `ErrBucketGuarded` (leaving to ERC-721 control is not permitted) |
| `CandidateActivate` targeting it / `CandidateEndorsement` on it | Failed receipt `ErrBucketGuarded` (from `QConGuardHeight`, `CandidateActivate` MAY target a guarded third-party bucket that holds an active non-expiring endorsement for that candidate; classical `CandidateEndorsement` remains rejected and endorsers use `GuardedBucketOp` ops `7–9`) |
| `DepositToStake` | Unchanged (permitted to anyone under the existing conditions; guard state untouched) |
| IIP-59 `AddDepositForCompound` | Unchanged (permitted; guard state untouched) |

**Voter rewards are account-level and unchanged.** Under IIP-59, a voter's
reward routing is set per account, not per bucket: the voter chooses a
compounding bucket in the AutoDeposit contract and may set a reward destination
with `SetVoterRewardDestination`. Both remain ECDSA-controlled under this IIP.
A guarded bucket with `autoStake` enabled is an eligible compounding target, and
rewards compounded into it become part of the guarded principal. See Security
Considerations for the residual exposure.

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
  covers only the fields or endorsement writes that op changes: UNSTAKE the
  unstake time; WITHDRAW the deletion; TRANSFER the owner; CHANGE_CANDIDATE the
  candidate; RESTAKE the duration, the stake start time, and `autoStake`; ROTATE
  none; and, from `QConGuardHeight`, `ENDORSE` / `INTENT_TO_REVOKE` the
  endorsement record write (`PutWithAuth`) and `REVOKE` the endorsement record
  deletion (`DeleteWithAuth`) plus third-party consent/protection cleanup.
* **Recovery grant**, only after §13.2/§13.4 delayed-recovery finalization
  checks; scoped to the exact bucket, generation, and pending request. It
  cannot bypass staking maturity, native withdrawal waits, or an active IIP-68
  `BountyGuard` encumbrance (§13.8).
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

Each successful `BindBucketGuard` or `GuardedBucketOp` emits **exactly one**
event log. The emitter is the staking protocol address, and the log is produced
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
  to 32 bytes). `op = 0` denotes BIND, `1–6` the Stage 1 ops in §6, `7–9` the
  `QConGuardHeight` guarded endorsement ops (`INTENT_TO_REVOKE`, `REVOKE`,
  `ENDORSE`), and `10` the Stage 2 `SET_REWARD_PIN` op.
* `topic[3]` = `guardKeyID` of the bucket's guard key after the operation, where

  ```
  guardKeyID = SHA-256(uint32_be(algID) || publicKey)
  ```

  over the raw 48-byte key. It is 32 zero bytes when the bucket has no key after
  the operation (TRANSFER with `clearGuard`, and WITHDRAW). Ops that do not
  change the key carry the current key's `guardKeyID`, so every event of a
  bucket can be found by its key.
* `data` = `abi.encode(generation, nonce, sponsor, counterparty)`, which is
  128 bytes:
  * The counters are the resulting values. For WITHDRAW the record is deleted and
    `nonce` is the consumed value plus 1.
  * `sponsor` is the outer sender of the action: the bucket owner for BIND, and
    the submitting account for an op, whether or not the op binds a `sponsor`.
  * `counterparty` is `newOwner` for TRANSFER, `recipient` for WITHDRAW, and the
    zero address otherwise.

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

### 13. Stage 2: Class A Co-Custody Vaults, Class B Recovery, IIP-67 Harmonization, and ERC-20 Extensions (Draft 6)

Draft 5 extended the protocol with a second, strictly non-convertible bucket
class (**Class A**) and hardened the state machine, nonce isolation, and
recovery semantics across both classes. Draft 6 harmonizes §13 with IIP-64
(`Type 0x05` / `0x64000B`), IIP-67 (`CipherRegistry` `0x670001` and terminal
quarantine), and forward IIP-68 (`BountyGuard`) composition, and adds a
companion EVM `ERC-20` co-custody vault profile (`§13.7`). Per §1, Stage 2 is
gated on **independent hardfork feature flags** (`QSBVaultHeight` /
`QSBHarmonizeHeight`, `>= QSBHeight`) with disjoint `ActionCore` tags
(`66–75`), `ReceiptStatus` codes (`225–238`), and `StakingNamespace` prefixes
(`10–13`), so Stage 1 Core `BucketGuard` (`_bucketGuard = 9`, actions `59–60`,
statuses `216–221`) activates independently and remains backward-compatible across
upgrades, and Stage 2 can either activate at a separate fork height or be split
into a companion IIP without changing any wire, status, or storage IDs.

#### 13.1 Bucket classes and strict non-convertibility

Every guarded bucket belongs to exactly one of two immutable classes assigned at
creation/binding time:

| Property | Class A — Non-Staking Vault Bucket | Class B — Staking Bunker Bucket (§§1–12) |
|---|---|---|
| Primary use case | Institutional co-custody (foundations, treasuries, VCs, security custodians) and non-staking individual vaults | Self-custody post-quantum staking protection |
| Staking yield & voting power | None (0 rewards, 0 vote weight; excluded from `totalStaked`) | Native PoS rewards, IIP-59 compounding, delegate voting |
| Ultimate authority | **`Owner > Guard`** | **`Guard > Owner`** (when healthy and `unbindDelay = 0`; subject to Guard liveness when `unbindDelay > 0`, and subject to delayed recovery under `TIER_3_QUARANTINED`) |
| Co-signed exit (`Owner` + `Guard`) | **T+0 immediate** (`VaultWithdraw` / `withdrawERC20`) for explicit `amount` directly to `recipient` | No emergency exit; native staking maturity and withdrawal wait always apply |
| Unilateral `Owner` exit / unbind | Mandatory **T+90-day** public cooldown (`VaultInitiateExit`, `UNBIND_DELAY_SECONDS = 7,776,000` consensus seconds via `ctx.BlockCtx.BlockTimeStamp`), settling **exclusively** to `coldRecoveryRecipient` (or verified `PQ_ONLY` owner); `Guard` MUST NOT cancel or extend | Optional (`GuardUnbindInitiate`): `unbindDelay = 0` (healthy hard lock, default) or `UNBIND_DELAY_SECONDS`; mandatory `7,776,000` s recovery unlocked if guard scheme is `TIER_3_QUARANTINED`; healthy `Guard` MAY `GuardUnbindCancel` or atomic `CancelAndRotateOwner` while `blockTimestamp < expiresAt`, `irrevocable == false`, and `quarantineEpoch` is unchanged |
| Unilateral `Guard` authority | `VaultRevokeSignatures` (`Active` & `TIER_2_ANCHOR`) and `EvacuateToCold` (to immutable `coldRecoveryRecipient` only, before expiry while not quarantined) | Full `GuardedBucketOp` authority (§6, when `TIER_2_ANCHOR` and no pending recovery), `GuardUnbindCancel`, atomic `CancelAndRotateOwner`, and independent post-quantum recovery |
| Cross-class conversion | **Forbidden** | **Forbidden** |

**Non-convertibility invariant.** The protocol provides no transition path from
Class B to Class A or from Class A to Class B. Moving funds from Class B to
Class A requires completing the full native Class B unstake and withdrawal
waiting period first, so Class A provides no bypass path for PoS maturity or
withdrawal cooldowns.

#### 13.2 State layout, storage namespace, and nonce isolation

A single shared nonce incremented on every bucket mutation allows an adversarial
or automated ECDSA caller (or IIP-59 auto-compounding) to front-run and
repeatedly invalidate an offline-signed SLH-DSA cancel or rescue transaction.
Stage 2 preserves Stage 1's `_bucketGuard = 9` (`BucketGuard`) intact for
backward compatibility and adds four dedicated `StakingNamespace` prefixes
(§9.5, strictly non-overlapping with `_bucketGuard = 9` and IIP-66's `14–23`):
`_vaultBucket = 10` (for Class A `VaultBucket`), `_vaultGuard = 11` (for Class A
`BucketGuardV2`), `_vaultMeta = 12` (for the monotonic `uint64 totalVaultCount`
starting at `0`), and `_stakingGuardV2 = 13` (for Class B `BucketGuardV2`
recovery and reward-pin metadata synchronized with `_bucketGuard = 9`):

```protobuf
message BucketGuardV2 {
  uint32 algID                 = 1;  // 0x00000012 (SLH-DSA-SHA2-192s)
  bytes  publicKey             = 2;  // 48 bytes; empty iff cleared/tombstone
  uint32 bucketClass           = 3;  // 1 = CLASS_A_VAULT, 2 = CLASS_B_STAKING
  uint64 generation            = 4;  // incremented on every key/owner change (bind, rotate, transfer, clear, close)
  uint64 guardNonce            = 5;  // incremented ONLY by guard-authorized ops, VaultRevokeSignatures, EvacuateToCold, GuardUnbindCancel, & CancelAndRotateOwner
  uint64 nextRequestId         = 6;  // starts at 1; monotonically incremented on every exit/unbind initiation (recoveryNonce)
  uint64 boundHeight           = 7;
  uint64 unbindDelay           = 8;  // immutable after bind: Class A = UNBIND_DELAY_SECONDS; Class B = 0 or UNBIND_DELAY_SECONDS
  uint64 cancelCooldown        = 9;  // Class B only: earliest consensus timestamp (s) for non-quarantine GuardUnbindInitiate (POST_CANCEL_COOLDOWN = 86,400)
  PendingUnbind pending        = 10; // absent unless an exit/unbind request is active
  bytes  coldRecoveryRecipient = 11; // Class A immutable W-01 destination (20 bytes; mandatory unless owner is IIP-64 PQ_ONLY at creation)
  bytes  rewardPinRecipient    = 12; // Class B optional W-04 guard-pinned reward recipient (20 bytes; empty if unpinned or autoStake-pinned)
  bool   pinAutoStake          = 13; // Class B optional W-04 guard-enforced autoStake compounding flag
}

message PendingUnbind {
  uint64 requestId       = 1; // assigned from nextRequestId (which increments to requestId + 1)
  uint64 guardSchemeId   = 2; // checked uint16 schemeId snapshot of the authorization guard
  bytes  owner           = 3; // 20-byte owner snapshot at initiation
  bytes  payoutRecipient = 4; // Class A immutable settlement target: coldRecoveryRecipient if set, else PQ_ONLY owner
  uint64 startedAt       = 5; // consensus block timestamp (seconds) via ctx.BlockCtx.BlockTimeStamp
  uint64 expiresAt       = 6; // startedAt + UNBIND_DELAY_SECONDS (7,776,000), checked uint64 addition
  uint64 quarantineEpoch = 7; // monotonic CipherRegistry (0x670001) quarantineEpoch snapshot at initiation
  bool   irrevocable     = 8; // true if guardSchemeId was TIER_3_QUARANTINED at initiation
}

message VaultBucket {
  uint64 vaultIndex = 1;      // assigned from totalVaultCount (starts at 0); never reused
  bytes  owner      = 2;      // 20-byte address
  bytes  amount     = 3;      // canonical minimal big-endian unsigned integer in Rau (no leading 0x00; empty iff 0)
}
```

* **Class A storage and accounting:** Class A vault records use key
  `_vaultBucket || uint64_be(vaultIndex)`, and their `BucketGuardV2` records use
  key `_vaultGuard || uint64_be(vaultIndex)`. Vault balances are held in a
  dedicated native protocol pool address `vaultPool = hash160("vaultPool")`
  (derived identically to §6's native protocol addresses and added to the
  forbidden `recipient`/`newOwner` protocol address list). `vaultPool` is
  excluded from `totalStaked`, delegate voting power, and PoS reward
  distribution, while remaining part of circulating supply accounting.
* **Class A `W-01` creation & settlement invariants (anti-drain under classical
  `secp256k1` break):** At `VaultCreate` (and `PQAssetVault.createVault`),
  every Class A vault MUST satisfy **one** of:
  1. `owner` is verified at execution position to have an active `IIP-64`
     **`PQ_ONLY`** account policy in `PQKeyRegistry` (disabling all classical
     ECDSA envelopes, inner signatures, and EIP-7702 delegated code paths), OR
  2. The creation transcript (`VAULT_ACCEPT`) commits an immutable, non-zero
     **`coldRecoveryRecipient`** (an unexposed hash-hidden cold `0x` address or
     an `IIP-64` `PQ_ONLY` account, distinct from `owner`, `address(this)`, and
     forbidden protocol addresses). Neither `Owner` nor `Guard` may alter
     `coldRecoveryRecipient` after creation. When `coldRecoveryRecipient` is
     set, `VaultFinalizeExit` MUST credit 100% of funds **exclusively to
     `coldRecoveryRecipient`**, never to the classical `owner` or a
     sponsor-selected address.
  3. **Post-break `EvacuateToCold` escape:** When `coldRecoveryRecipient` is
     committed, a healthy `SLH-DSA Guard` (`TIER_2_ANCHOR` at execution
     position) MAY submit `EvacuateToCold` (in `Active` or during non-quarantined
     `Unbinding` strictly before `expiresAt`) to sweep 100% of vault funds
     exclusively to `coldRecoveryRecipient` and close the vault (`Closed`
     tombstone), without requiring the compromised classical `owner` to
     cooperate and without permitting `Guard` to redirect funds to any other
     address. `EvacuateToCold` MUST fail if `pending` is `irrevocable == true`,
     if `quarantineEpoch` changed, if the guard is `TIER_3_QUARANTINED`, or if
     `blockTimestamp >= expiresAt` (preserving `IIP-67` quarantine recovery).
* **Owner authentication & `Type 0x05` decoupling:** Owner-only and co-signed
  actions MAY be authenticated either directly by the outer transaction sender
  (`msg.sender == owner`) OR, under §13.8, via a detached inner owner signature
  relayed inside a healthy IIP-64 `Type 0x05` sponsor envelope (`0x64000B`).
  Detached inner owner authorization ensures that a third-party sponsor never
  reads, reserves, or increments the owner's native account nonce, defeating
  compromised-ECDSA nonce-griefing races against recovery initiation. An
  unexposed hash-hidden `0x` account MAY execute `BindBucketGuard` /
  `VaultCreate` via `Type 0x05` after (or atomically with) `IIP-64`
  `registerWithProof`.
* **Nonce & counter isolation (`guardNonce`, `nextRequestId`, `generation`):**
  All counters are checked unsigned 64-bit integers; overflow rejects before
  writes. `nextRequestId` serves as the per-object `recoveryNonce` and starts at
  `1`, incrementing monotonically ONLY on `VaultInitiateExit` or
  `GuardUnbindInitiate`. INITIATE MUST reserve generation headroom for
  finalization (`generation < 2^64 - 1`). Owner-only actions (`DepositToStake`,
  `AddDepositForCompound`, `VaultAddDeposit`, `VaultInitiateExit`,
  `GuardUnbindInitiate`) and permissionless `FINALIZE` MUST NOT increment
  `guardNonce`. On Class B, `DepositToStake` and compounding only increase
  principal (meaning a pre-signed whole-bucket `WITHDRAW` will include later
  deposits to the guard-chosen `recipient`); on Class A, `VaultWithdraw` signs
  an explicit `amount`, so deposits cannot alter the authorized payout.
* **Consensus-timestamp recovery clock (`7,776,000` s) and `quarantineEpoch`
  non-cancellation:**
  * Draft 5's `UNBIND_DELAY_BLOCKS = 3,110,400` was only a 2.5 s/block
    approximation. Draft 6 mandates `UNBIND_DELAY_SECONDS = 7,776,000`
    (`90 × 86,400`) elapsed **consensus seconds** via
    `ctx.BlockCtx.BlockTimeStamp` (never host wall-clock `time.Now()`, and never
    mutable block-count drift).
  * `INITIATE` MUST snapshot `requestId`, `owner`, `generation`,
    `guardSchemeId` (via checked `§13.8` adapter), and the guard's live
    `quarantineEpoch` from `CipherRegistry` (`0x670001`), set `startedAt` to
    `ctx.BlockCtx.BlockTimeStamp`, set `expiresAt = startedAt + 7,776,000`
    using checked arithmetic, and set `irrevocable = true` if the guard is
    currently `TIER_3_QUARANTINED`. An outstanding `PendingUnbind` MUST NOT be
    overwritten, renewed, shortened, or extended.
  * **Owner cancellation and owner-transfer cancellation MUST NOT be
    supported.** While `pending` is active, **all ordinary mutations are
    frozen**: deny all six `GuardedBucketOp` mutations (`UNSTAKE`, `WITHDRAW`,
    `TRANSFER`, `CHANGE_CANDIDATE`, `RESTAKE`, `ROTATE`), all Class A ordinary
    withdrawals/rotations/deposits (`VaultWithdraw`, `VaultRotateOwner`,
    `VaultRotateGuard`, `VaultAddDeposit`), and all guard-only revocations
    (`VaultRevokeSignatures`). This prevents transfers, rotations, nonce churn,
    or restakes from indirectly cancelling, stalling, or delaying an admitted
    recovery.
  * **Class A cancellation MUST always fail** (including with a healthy guard).
* **`GuardUnbindCancel(requestId)` exact branches (Class B only):** On Class B,
  after checking live `CipherRegistry` (`0x670001`) eligibility (`TIER_2_ANCHOR`
  required), signature over `GUARD_CANCEL` (bound to exact `generation`,
  `guardNonce`, and `requestId`), `anchor`, and `deadline`,
  `GuardUnbindCancel` evaluates these exhaustive, mutually exclusive branches:
  1. `requestId >= nextRequestId` → revert `ErrFutureRequestId`.
  2. `pending` present AND `pending.requestId == requestId` AND
     `blockTimestamp < pending.expiresAt` AND `pending.irrevocable == false`
     AND `currentQuarantineEpoch == pending.quarantineEpoch` → clear `pending`,
     set `cancelCooldown = blockTimestamp + POST_CANCEL_COOLDOWN`
     (`86,400` consensus seconds = 24 hours), and increment `guardNonce` by
     `1`. Persist `cancelCooldown` across rotations, transfers, and tombstones
     so counter churn cannot erase it. (If invoked as atomic
     `CancelAndRotateOwner` / `CancelAndTransfer` under §13.4, atomically
     rotate `owner` / transfer and optionally update `unbindDelay` / `guard`
     in the same snapshot while still setting `POST_CANCEL_COOLDOWN`.)
  3. `pending` present AND `pending.requestId == requestId` AND
     (`pending.irrevocable == true` OR
     `currentQuarantineEpoch != pending.quarantineEpoch`) → revert
     `ErrGuardQuarantined` (a request initiated under quarantine or touched by
     any subsequent quarantine permanently disables guard veto, even if a later
     profile restores eligibility).
  4. `pending` present AND `pending.requestId == requestId` AND
     `blockTimestamp >= pending.expiresAt` → revert `ErrUnbindElapsed`.
  5. `pending` present AND `pending.requestId != requestId` (stale
     `requestId < pending.requestId`) → revert `ErrStaleRequestId` (MUST NOT
     alter the active `pending` or `cancelCooldown`).
  6. `pending` absent AND `requestId < nextRequestId` → fail deterministically
     without state writes (or if configured idempotent for already-cleared
     non-quarantined requests in legacy tooling, MUST still reject if guard is
     quarantined; in Draft 6, repeated cancellation of a consumed request fails
     cleanly with no writes so `guardNonce` cannot be burned after consumption).

#### 13.3 Class A Vault state machine and operations

Class A vaults enforce the following normative state transitions using
`UNBIND_DELAY_SECONDS = 7,776,000` (consensus block timestamp in seconds):

| State | Permitted Actions | Forbidden Actions |
|---|---|---|
| `Active` | `VaultAddDeposit` (owner), `VaultWithdraw` (co-signed), `VaultRotateOwner` (co-signed), `VaultRotateGuard` (co-signed), `VaultRevokeSignatures` (guard-only while `TIER_2_ANCHOR`), `EvacuateToCold` (guard-only while `TIER_2_ANCHOR` & `coldRecoveryRecipient` set), `VaultInitiateExit` (owner) | `VaultFinalizeExit`, any unilateral Guard withdrawal/transfer to arbitrary address, any Guard op while quarantined |
| `Unbinding` | `EvacuateToCold` (guard-only strictly if `blockTimestamp < expiresAt`, `TIER_2_ANCHOR`, `irrevocable == false`, unchanged `quarantineEpoch`, and `coldRecoveryRecipient` set), `VaultFinalizeExit` (permissionless at `blockTimestamp >= expiresAt`, paying `payoutRecipient` = `coldRecoveryRecipient` or `PQ_ONLY` owner) | `VaultAddDeposit`, `VaultWithdraw`, `VaultRotateOwner`, `VaultRotateGuard`, `VaultRevokeSignatures`, `VaultInitiateExit`, any Owner or Guard cancellation/extension |
| `Closed` | None (vault deleted; `BucketGuardV2` tombstone retained so `vaultIndex` and counters are never reused) | All actions (`ErrVaultClosed`) |

```mermaid
stateDiagram-v2
    direction LR
    state "Active (Owner + Guard)" as Active
    state "Unbinding (requestId, expiresAt)" as Unbinding
    state "Closed (Deleted + Tombstone)" as Closed

    [*] --> Active: VaultCreate (PQ_ONLY owner OR immutable coldRecoveryRecipient + Guard PoP)
    Active --> Active: VaultAddDeposit / Co-signed Partial VaultWithdraw / VaultRotateOwner / VaultRotateGuard / Guard VaultRevokeSignatures
    Active --> Closed: Co-signed Full VaultWithdraw (to recipient)
    Active --> Closed: Guard EvacuateToCold (100% to coldRecoveryRecipient)
    Active --> Unbinding: Owner VaultInitiateExit (T+7,776,000s, quarantineEpoch snapshot)
    Unbinding --> Closed: Guard EvacuateToCold (non-quarantined, pre-expiry, 100% to coldRecoveryRecipient)
    Unbinding --> Closed: VaultFinalizeExit (blockTimestamp >= expiresAt, 100% to payoutRecipient)
    Closed --> [*]
```

Normative rules for Class A:

1. **Creation, `W-01` custody precondition, minimum balance, and race-free Proof
   of Possession (PoP).** `VaultCreate` MUST carry an initial deposit
   `>= MIN_VAULT_BALANCE` (set in `ParamsV2` to prevent dust-vault state spam)
   and a `Guard` SLH-DSA `acceptSig` (PoP) over `VAULT_ACCEPT`, passing §13.8
   execution-position `CipherRegistry` (`0x670001`) eligibility (`TIER_2_ANCHOR`).
   Under `W-01`, `VaultCreate` MUST ALSO enforce either (a) `owner` has an active
   `IIP-64` `PQ_ONLY` account policy at execution position, OR (b) a non-zero,
   immutable `coldRecoveryRecipient` (hash-hidden cold `0x` or `PQ_ONLY` account)
   is committed in `VAULT_ACCEPT` (reverting `ErrUnsafeClassACustody` otherwise).
   To avoid offline signing races against global `totalVaultCount`, `VaultCreate`'s
   `VAULT_ACCEPT` binds to `vaultIndex = 0`, `owner`, `coldRecoveryRecipient`,
   and `ownerTxNonce` (the exact account nonce of the `VaultCreate` outer
   transaction, known offline, or via `Type 0x05` after `registerWithProof`),
   with `generation = 1`, `unbindDelay = UNBIND_DELAY_SECONDS`, `algID`,
   `publicKey`, and `callHash = 0^64`.
2. **Co-signed operations (requiring `Owner` authorization + execution-position
   `TIER_2_ANCHOR` `Guard` SLH-DSA signature over `VAULT_CALL`, permitted ONLY
   in `Active`):**
   * `VaultWithdraw(amount, recipient)` (`op = 1`): transfers an explicit
     `amount` (`> 0` and `<= balance`) atomically to `recipient` (MUST NOT be
     zero address, `vaultPool`, or any native protocol address listed in §6)
     with zero protocol waiting period. If
     `0 < balance - amount < MIN_VAULT_BALANCE`, the action MUST revert with
     `ErrBelowMinBalance`. If `balance - amount == 0`, the vault transitions to
     `Closed` (deleting `VaultBucket` and writing a tombstone).
   * `VaultRotateOwner(newOwner)` (`op = 2`): atomically updates `owner` (MUST
     differ from current `owner`, non-zero, not a native protocol address, and
     if `coldRecoveryRecipient` is empty, `newOwner` MUST already be `PQ_ONLY`)
     and increments `generation` and `guardNonce`. `coldRecoveryRecipient`
     remains immutable.
   * `VaultRotateGuard(newGuard)` (`op = 3`): verifies incoming guard is
     `TIER_2_ANCHOR` via §13.8, validates its `VAULT_ACCEPT` PoP (using the
     actual `vaultIndex`, `ownerTxNonce = 0`, and `callHash = SHA-512(VAULT_CALL)`),
     and increments `generation` and `guardNonce`.
3. **Unilateral `Owner` actions:**
   * `VaultAddDeposit`: caller MUST be `owner`; permitted ONLY in `Active`.
     **MUST revert with `ErrVaultUnbinding` in `Unbinding`** so fresh deposits
     cannot inherit an already-elapsed cooldown window.
   * `VaultInitiateExit`: authenticated by `owner` (outer sender or detached
     inner signature over `IoTeX-PQ-Vault-Recovery-v1` via a healthy `Type 0x05`
     sponsor). Transitions `Active -> Unbinding` with `requestId = nextRequestId`,
     `nextRequestId += 1`, `payoutRecipient = (coldRecoveryRecipient != 0 ?
     coldRecoveryRecipient : owner)`, `startedAt = blockTimestamp`, `expiresAt =
     startedAt + UNBIND_DELAY_SECONDS`, `quarantineEpoch` snapshotted from
     `0x670001`, and `irrevocable = (tier == TIER_3_QUARANTINED)`. Reserves
     `generation < 2^64 - 1`. Reverts with `ErrAlreadyUnbinding` if already
     `Unbinding`.
   * `VaultFinalizeExit`: callable by **any** account once
     `blockTimestamp >= expiresAt` (regardless of registry tier or sponsor
     identity). Credits the entire remaining balance **exclusively to the
     recorded `payoutRecipient` (`coldRecoveryRecipient` when set, otherwise the
     verified `PQ_ONLY` `owner` snapshot — NEVER an exposed classical ECDSA
     owner)** and **permanently closes and deletes the `VaultBucket`** while
     retaining a `BucketGuardV2` tombstone (`algID = 0`, `publicKey = empty`,
     `generation += 1`, `pending = nil`, `guardNonce` and `nextRequestId`
     preserved).
   * Owner-initiated `VaultCancelExit` is forbidden in Draft 6 to eliminate
     indirect recovery-stall and nonce-churn vectors.
4. **Unilateral `Guard` actions:**
   * `VaultRevokeSignatures` (`op = 4`): permitted ONLY in `Active` when the
     guard scheme is `TIER_2_ANCHOR`. `Guard` MAY unilaterally increment
     `guardNonce` (submitted by any gas sponsor) to invalidate outstanding
     unexecuted pre-signed ops. MUST NOT move funds or alter `owner`.
   * `EvacuateToCold` (`op = 5`, `W-01` post-break emergency escape): permitted
     in `Active`, OR in `Unbinding` strictly when `blockTimestamp < expiresAt`,
     `pending.irrevocable == false`, AND `currentQuarantineEpoch ==
     pending.quarantineEpoch`. Requires non-empty immutable
     `coldRecoveryRecipient`, execution-position `TIER_2_ANCHOR` `Guard` SLH-DSA
     signature over `VAULT_CALL` (binding `vaultIndex`, `generation`,
     `guardNonce`, `coldRecoveryRecipient`, and active `pending.requestId` if
     `Unbinding`), and atomically transfers **100%** of remaining vault balance
     exclusively to `coldRecoveryRecipient` and closes the vault (`Closed`
     tombstone, `generation += 1`, `guardNonce += 1`). Must fail closed on any
     quarantine condition so `IIP-67` delayed recovery is never bypassed.
   * All other unilateral `Guard` actions MUST fail with `ErrUnauthorizedOperator`.

#### 13.4 Class B recovery, quarantine exception, IIP-59 isolation, and IIP-68 composition

For Class B (personal staking buckets), Draft 6 preserves Draft 4's
`unbindDelay = 0` (healthy hard lock) as the default and supports an opt-in
`unbindDelay = UNBIND_DELAY_SECONDS` (`7,776,000` s) healthy recovery policy
selected immutably at `BindBucketGuard` time (committed inside `ACCEPT` PoP).
In addition, from `QSBHarmonizeHeight`, **if the bucket's guard scheme enters
`TIER_3_QUARANTINED` in `CipherRegistry` (`0x670001`), delayed 90-day recovery
is mandatory even for previously hard-locked (`unbindDelay = 0`) Class B
buckets** (`irrevocable = true`); healthy hard locks remain intact.

* **Deterministic consensus-timestamp boundary & `W-02` cancel-loop defense:**
  Using `ctx.BlockCtx.BlockTimeStamp`:
  * `GuardUnbindInitiate` (owner-authenticated via outer sender or detached
    `IoTeX-PQ-Bucket-Recovery-v1` signature under a healthy `Type 0x05` sponsor;
    no active `pending`; `generation < 2^64 - 1`):
    * **Quarantine path (`TIER_3_QUARANTINED`):** Bypasses opt-out (`unbindDelay == 0`)
      and `cancelCooldown` unconditionally, creating `PendingUnbind` with
      `irrevocable = true`.
    * **Healthy opt-in path (`TIER_2_ANCHOR`):** Requires `unbindDelay > 0` AND
      `blockTimestamp >= cancelCooldown` (checked timestamp arithmetic),
      creating `PendingUnbind` with `irrevocable = false`.
    * Both paths set `requestId = nextRequestId`, `nextRequestId += 1`,
      `startedAt = blockTimestamp`, `expiresAt = startedAt + 7,776,000`, and
      `quarantineEpoch` snapshot.
  * `GuardUnbindCancel(requestId)` (guard-signed over `GUARD_CANCEL`,
    sponsorable) is valid iff `blockTimestamp < pending.expiresAt`, the guard is
    currently `TIER_2_ANCHOR`, `pending.irrevocable == false`, AND
    `currentQuarantineEpoch == pending.quarantineEpoch`. It clears `pending`,
    increments `guardNonce`, and sets `cancelCooldown = blockTimestamp +
    POST_CANCEL_COOLDOWN` (`86,400` consensus seconds = 24 hours), persisted
    across rotations, transfers, and tombstones so a compromised ECDSA key
    cannot trap the bucket in an alternating `INITIATE`/`CANCEL` liveness loop.
  * **Atomic `CancelAndRotateOwner` (and `CancelAndTransfer`, `W-02`):** A
    healthy `SLH-DSA Guard` (`TIER_2_ANCHOR`) MAY execute `CancelAndRotateOwner`
    (or `CancelAndTransfer`) while `PendingUnbind` is active (`blockTimestamp <
    pending.expiresAt`, `pending.irrevocable == false`, `currentQuarantineEpoch
    == pending.quarantineEpoch`, signed under `IoTeX-PQ-Bucket-CancelEscape-v1`
    plus incoming `ACCEPT_B_V2` PoP if installing a replacement guard). In a
    single atomic snapshot—only after verifying all preconditions and `IIP-68`
    encumbrance checks (note: `OPEN`/`WON` `IIP-68` buckets forbid transfer, so
    `CancelAndRotateOwner` is the permitted escape without changing principal or
    lock `L`)—it clears `pending`, rotates `owner` to a clean `PQ_ONLY` or
    unexposed cold address (and optionally disables `unbindDelay = 0`, updates
    `guard`, or preserves/updates `rewardPin`), sets `cancelCooldown =
    blockTimestamp + POST_CANCEL_COOLDOWN` (`86,400` s), and increments
    `guardNonce` and `generation` once. Any failure rolls back cleanly,
    preserving `pending` and all counters.
  * `GuardUnbindFinalize` (permissionless, requiring no owner/guard signature
    and no account nonce) is valid iff `blockTimestamp >= pending.expiresAt` AND
    the bucket passes the `IIP-68` `BountyGuard` non-bypass rule below. It
    transitions `BucketGuardV2` to a tombstone (`algID = 0`, `publicKey = empty`,
    `generation += 1`, `pending = nil`, `guardNonce`, `nextRequestId`, and
    `cancelCooldown` retained), restoring owner staking control.
* **Pending-request freeze on Class B:** While `PendingUnbind` is active, **all
  ordinary `GuardedBucketOp` mutations (`UNSTAKE`, `WITHDRAW`, `TRANSFER`,
  `CHANGE_CANDIDATE`, `RESTAKE`, `ROTATE`, `INTENT_TO_REVOKE`, `REVOKE`,
  `ENDORSE`, `SET_REWARD_PIN`) are denied**
  (only healthy `GuardUnbindCancel` or atomic `CancelAndRotateOwner` /
  `CancelAndTransfer` may resolve a non-quarantined pending request). This
  ensures no ordinary mutation can indirectly cancel or delay recovery.
  Re-binding a cleared Class B tombstone preserves `generation`, `guardNonce`,
  `nextRequestId`, and `cancelCooldown`, and sets a fresh immutable
  `unbindDelay` committed in the new `ACCEPT` PoP.
* **Independence from PoS timers and `IIP-68` `BountyGuard` non-bypass:**
  Completing `GuardUnbindFinalize` on Class B clears only the guard; it does
  NOT withdraw principal, begin an unstake, or bypass native staking maturity,
  `autoStake`, or the native withdrawal waiting period. Furthermore, **Class B
  buckets encumbered by an active `IIP-68` `BountyGuard` lock (`OPEN` or
  `WON`) CANNOT bypass `lockUntilBlock` (`L`) or pending bounty commitments via
  `GuardUnbindFinalize`**:
  * The `7,776,000`-second recovery timer and the bounty height lock `L` are
    independent; neither truncates the other.
  * An `OPEN` bounty can be recovery-closed only at `height >= L` after bounded
    pruning leaves zero live commitments; a `WON` bounty CANNOT be
    recovery-closed and MUST wait for permissionless `RELEASE` to `PAID` at
    `height >= L` (preserving winner escrow). Recovery may affect only residual
    owner balances thereafter and MUST obey ordinary Class B maturity and
    withdrawal delays. Quarantine of the bounty challenge scheme alone does NOT
    quarantine the authorization guard.
* **IIP-59 auto-compounding, `DepositToStake`, and `W-04` guarded `rewardRecipient`
  pinning:** While a Class B bucket has an active `PendingUnbind`,
  `DepositToStake` and IIP-59 `AddDepositForCompound` remain permitted,
  increasing only protected principal and preserving `pending`, `guardNonce`,
  `nextRequestId`, `expiresAt`, candidate, duration, and `autoStake` settings
  (never reverting an epoch reward batch and never altering voting/reward
  eligibility). Additionally, under `W-04(c)`, Class B `BindBucketGuard`
  (`ACCEPT_B_V2`), `SET_REWARD_PIN` (`GuardedBucketOp` `op = 10`), and
  `CancelAndRotateOwner` MAY pin a bucket's reward routing (`pinAutoStake = true`
  enforced compounding into the guarded bucket, or an explicit hash-hidden /
  `PQ_ONLY` `rewardPinRecipient`). When pinned, shared reward accounting and
  settlement layers MUST enforce the per-bucket pin (rejecting or ignoring
  ECDSA account-level `SetVoterRewardDestination` / AutoDeposit overrides for
  that bucket and segregating attribution from any unguarded buckets owned by
  the same account). Quarantine cannot redirect already-earned liabilities or
  `IIP-68` winner escrow, and `TRANSFER` / `CancelAndRotateOwner` must either
  preserve or explicitly update the pin via `ACCEPT`.
* **Post-quantum destination alignment (IIP-64):** Under `ParamsV1`/`ParamsV2`,
  `GuardedBucketOp` credits 20-byte addresses. Full end-to-end post-quantum
  migration of Class B funds relies on IIP-64 (`Type 0x05` accounts) or
  migrating into a newly guarded bucket; future parameter versions MAY admit
  extended IIP-64 address formats directly in `recipient` without changing the
  length-prefixed transcript layout (§6).

#### 13.5 Class A and Draft 6 transcript domain separation

Class A, Class B recovery, and companion ERC-20 vaults use dedicated FIPS 205
contexts distinct from §7 (`CALL`/`ACCEPT`), preventing any cross-class or
cross-purpose signature replay:

| Message | Signed by | `ctx` (ASCII) |
|---|---|---|
| `VAULT_CALL` | Class A `Guard` key (SLH-DSA) | `IoTeX-PQ-Vault-Call-v1` (22 bytes) |
| `VAULT_ACCEPT` | incoming Class A `Guard` key (SLH-DSA) | `IoTeX-PQ-Vault-Accept-v1` (24 bytes) |
| `GUARD_CANCEL` | Class B `Guard` key (SLH-DSA) | `IoTeX-PQ-Bucket-Cancel-v1` (25 bytes) |
| `GUARD_CANCEL_ESCAPE` | Class B `Guard` key (SLH-DSA, `W-02`) | `IoTeX-PQ-Bucket-CancelEscape-v1` (31 bytes) |
| `BUCKET_RECOVERY` | detached Class B `Owner` auth (IIP-64) | `IoTeX-PQ-Bucket-Recovery-v1` (27 bytes) |
| `VAULT_RECOVERY` | detached Class A `Owner` auth (IIP-64) | `IoTeX-PQ-Vault-Recovery-v1` (26 bytes) |
| `ERC20_VAULT_CALL` | `PQAssetVault` `Guard` / detached auth (§13.7) | `IoTeX-PQ-ERC20Vault-v1` (20 bytes) |

Using the canonical big-endian encoding rules of §7 (where `(N)` always denotes
exact byte width, `uint256` is fixed 32-byte big-endian, and `bytes(x)` is
`uint32_be(len(x)) || x`; `bucketClass` is `uint32` with value `1` for Class A
and `2` for Class B):

```
VAULT_CALL      = qsbDomain(32) || uint32 bucketClass || uint64 vaultIndex
                || owner(20) || guardKeyID(32) || uint64 generation
                || uint64 guardNonce || uint64 deadline
                || uint64 anchorHeight || anchorHash(32) || uint32 op
                || uint256 amount || bytes(recipient) || bytes(newOwner)
                || uint8 hasNewGuard || [uint32 algID || bytes(publicKey)]   // iff hasNewGuard == 0x01
                || bytes(sponsor)

VAULT_ACCEPT    = qsbDomain(32) || uint32 bucketClass || uint64 vaultIndex
                || uint64 ownerTxNonce || uint64 newGeneration || resultingOwner(20)
                || bytes(coldRecoveryRecipient) || uint64 unbindDelay
                || uint32 algID || bytes(publicKey) || callHash(64)

ACCEPT_B_V2     = qsbDomain(32) || uint32 bucketClass || uint64 bucketIndex
                || uint64 newGeneration || resultingOwner(20) || uint64 unbindDelay
                || uint8 pinAutoStake || bytes(rewardPinRecipient)
                || uint32 algID || bytes(publicKey) || callHash(64)

GUARD_CANCEL    = qsbDomain(32) || uint32 bucketClass || uint64 bucketIndex
                || uint64 generation || uint64 guardNonce || uint64 requestId
                || uint64 deadline || uint64 anchorHeight || anchorHash(32)
                || bytes(sponsor)

GUARD_CANCEL_ESCAPE = qsbDomain(32) || uint32 bucketClass || uint64 bucketIndex
                    || uint64 generation || uint64 guardNonce || uint64 requestId
                    || uint8 escapeMode || bytes(newOwner) || uint64 newUnbindDelay
                    || uint8 hasNewGuard || [uint32 algID || bytes(publicKey)]
                    || uint8 pinAutoStake || bytes(rewardPinRecipient)
                    || uint64 deadline || uint64 anchorHeight || anchorHash(32)
                    || bytes(sponsor)

BUCKET_RECOVERY = qsbDomain(32) || uint32 bucketClass || uint64 bucketIndex
                || owner(20) || uint64 generation || uint64 nextRequestId
                || uint32 recoveryOp || bytes(sponsor) || uint64 anchorHeight
                || anchorHash(32) || uint64 deadline

VAULT_RECOVERY  = qsbDomain(32) || uint32 bucketClass || uint64 vaultIndex
                || owner(20) || uint64 generation || uint64 nextRequestId
                || uint32 recoveryOp || bytes(sponsor) || uint64 anchorHeight
                || anchorHash(32) || uint64 deadline
```

* **`VAULT_CALL` `op` values and field rules:** `1 = VAULT_WITHDRAW`,
  `2 = VAULT_ROTATE_OWNER`, `3 = VAULT_ROTATE_GUARD`,
  `4 = VAULT_REVOKE_SIGNATURES`, `5 = VAULT_EVACUATE_TO_COLD` (`recipient` MUST
  equal the immutable `coldRecoveryRecipient` committed at creation; `amount`
  is unused/zero because 100% of remaining vault balance is swept). Unused
  op-specific fields MUST be empty/zero (rejected in stateless validation,
  matching §9.1); `hasNewGuard` MUST be `0x00` or `0x01` (and `0x01` only for
  `op = 3`). `deadline`, `anchorHeight`, and `anchorHash` enforce the exact
  normative checks of §6 and §9.2. For co-signed ops (`op = 1, 2, 3`), `sponsor`
  follows §6's explicit-sponsor or bearer binding when paired with a detached
  inner owner signature (or equals `owner` when owner-submitted); for guard-only
  `op = 4`, `op = 5`, `GUARD_CANCEL`, and `GUARD_CANCEL_ESCAPE`, `sponsor`
  follows §6's arbitrary-sponsor / bearer rules.
* **`VAULT_ACCEPT.callHash`:** `0^64` (64 zero bytes) for `VaultCreate` (with
  `vaultIndex = 0` and `ownerTxNonce` = outer tx nonce); `SHA-512(VAULT_CALL)`
  for `VaultRotateGuard` (with actual `vaultIndex` and `ownerTxNonce = 0`).
* **Per-operation state write-set (normative):**

| Operation | `owner` | `publicKey` | `generation` | `guardNonce` | `nextRequestId` | `pending` | `cancelCooldown` |
|---|---|---|---|---|---|---|---|
| `VaultCreate` | set | set | `1` | `0` | `1` | `nil` | `0` |
| `VaultAddDeposit` | — | — | — | — | — | `nil` | — |
| `VaultWithdraw` (partial, `Active` only) | — | — | — | `+1` | — | `nil` | — |
| `VaultWithdraw` (full, `Active` only) | deleted | `empty` | `+1` | `+1` | — | `nil` | — |
| `VaultRotateOwner` (`Active` only) | `newOwner` | — | `+1` | `+1` | — | `nil` | — |
| `VaultRotateGuard` (`Active` only) | — | `newKey` | `+1` | `+1` | — | `nil` | — |
| `VaultRevokeSignatures` (`Active` only) | — | — | — | `+1` | — | `nil` | — |
| `EvacuateToCold` (`Active` or pre-expiry non-quarantined `Unbinding`) | deleted | `empty` | `+1` | `+1` | — | `nil` | — |
| `VaultInitiateExit` | — | — | — | — | `+1` | set | — |
| `VaultFinalizeExit` (pays `payoutRecipient`) | deleted | `empty` | `+1` | — | — | `nil` | — |
| `GuardUnbindInitiate` (B) | — | — | — | — | `+1` | set | — |
| `GuardUnbindCancel` (B, active & eligible) | — | — | — | `+1` | — | `nil` | `ts+86400` |
| `CancelAndRotateOwner` / `CancelAndTransfer` (B, active & eligible) | `newOwner` | opt. `newKey` | `+1` | `+1` | — | `nil` | `ts+86400` |
| `GuardUnbindFinalize` (B) | — | `empty` | `+1` | — | — | `nil` | — |
| Class B `ROTATE` / `TRANSFER` / `WITHDRAW` (`pending == nil`) | per §9.4 | per §9.4 | `+1` (or del) | `+1` | — | `nil` | — |

Stage 2 `ReceiptStatus` values (`225–238`, allocated in the Unified Cross-IIP
64–68 Allocation Table in §9.5 with zero overlap against Stage 1 `216–221` and
IIP-66 `222–224`): `ErrClassMismatch = 225`, `ErrVaultUnbinding = 226`,
`ErrVaultClosed = 227`, `ErrAlreadyUnbinding = 228`, `ErrUnbindNotElapsed =
229`, `ErrUnbindElapsed = 230`, `ErrCancelCooldown = 231`, `ErrStaleRequestId =
232`, `ErrFutureRequestId = 233`, `ErrBelowMinBalance = 234`,
`ErrGuardQuarantined = 235`, `ErrPendingRecoveryFreeze = 236`,
`ErrBountyEncumbered = 237`, `ErrUnsafeClassACustody = 238`. Stage 2
`ActionCore.action` oneof tags are `66–75` (`vaultCreate = 66` through
`guardUnbindFinalize = 75`, non-overlapping with IIP-66's `61–65`), and Stage 2
`StakingNamespace` prefixes are `10–13` (`_vaultBucket`, `_vaultGuard`,
`_vaultMeta`, `_stakingGuardV2`, non-overlapping with `_bucketGuard = 9` and
IIP-66's `14–23`). Default Stage 2 parameters (`UNBIND_DELAY_SECONDS =
7,776,000`, `POST_CANCEL_COOLDOWN = 86,400`, `MIN_VAULT_BALANCE = 100 IOTX` =
`10^20` Rau), `QSBSizeV2` entries, ABI selectors, and updated test vectors MUST
be finalized in `ParamsV2` and `assets/iip-qsb/vectors/` before Stage 2 leaves
Draft.

* **Mempool pre-verification and `eth_estimateGas` preflight (non-consensus):**
  The mempool admission policy of §9.6 extends to all Class A vault and Class B
  recovery actions: nodes SHOULD execute cheap state/counter/anchor/tier checks
  followed by SLH-DSA verification before admitting or gossiping 16–32 KB
  actions. Similarly, Web3 `eth_estimateGas` SHOULD run the same read-only
  preflight check and return an explicit RPC error for deterministically failing
  vault/guard calls rather than returning intrinsic gas. Web3 clients MUST check
  `receipt.status == 1` for success (native rejections may surface non-zero
  IoTeX `ReceiptStatus` codes such as `216–221` for Stage 1 and `225–238` for
  Stage 2).

#### 13.6 Adversarial model summary

At the protocol layer, the chain observes only two cryptographic principals —
`Owner` and `Guard (SLH-DSA)` — across four failure/adversary states, plus
`CipherRegistry` quarantine:

1. **Compromised or adversarial `Owner`:** On Class B with a healthy guard,
   `Guard` cancels malicious recovery requests (`Guard > Owner`) and may
   atomically escape via `CancelAndRotateOwner` / `CancelAndTransfer`, while
   `POST_CANCEL_COOLDOWN` (`86,400` s) blocks alternating `INITIATE`/`CANCEL`
   liveness griefing. On Class A (`W-01`), because `VaultCreate` requires either
   an `IIP-64` `PQ_ONLY` owner OR an immutable `coldRecoveryRecipient` (plus
   pre-expiry `EvacuateToCold` signed by the healthy `SLH-DSA Guard`), a
   compromised classical `secp256k1` owner can **never** drain a Class A vault
   via uncancellable 90-day exit, while `Guard` still can never redirect funds
   to an arbitrary address. Compromised ECDSA outer-account-nonce griefing
   against recovery relay is eliminated by detached inner owner signatures over
   healthy `Type 0x05` sponsors (§13.8). Note the fundamental impossibility when
   both credentials fail (or after owner compromise plus guard quarantine):
   when two actors can produce the same valid owner credential and the guard is
   ineffective, an owner-only delayed exit available to the honest actor is
   equally available to the holder of the compromised owner credential after the
   same 90-day delay (unless `coldRecoveryRecipient` is a distinct cold
   credential).
2. **Adversarial or quarantined `Guard`:** On Class A, `Guard` cannot move
   funds, alter `owner`, or extend/cancel the T+90-day cooldown (`Owner >
   Guard`). Across both classes, if the guard scheme enters
   `TIER_3_QUARANTINED` in `CipherRegistry` (`0x670001`), mathematical signature
   validity is overridden immediately: the quarantined guard loses all
   movement, rotation, transfer, revocation, and recovery-cancellation authority
   (`quarantineEpoch` permanently disables veto for any affected request).
3. **Unavailable / lost `Guard`:** On Class A (and Class B when `unbindDelay > 0`
   or under `TIER_3_QUARANTINED`), `Owner` recovers control after `7,776,000`
   consensus seconds, eliminating permanent deadlock.
4. **Lost / deprecated `Owner` (CRQC availability):** On Class B with a healthy
   `TIER_2_ANCHOR` guard, `Guard` retains full independent authority to manage
   and migrate funds without an ECDSA signature. On Class A, losing the `Owner`
   credential permanently freezes the vault (by design, preventing unilateral
   external custodian seizure).

#### 13.7 Multi-asset `ERC-20` Co-Custody Vault profile (`IPQAssetVault`, canonical companion contract)

To extend Class A Co-Custody Vault protection beyond native `IOTX` to **natively
issued `ERC-20` tokens on IoTeX** (including native stablecoins, tokenized
real-world assets, and institutional, DePIN, or AI-agent treasury tokens) —
settled purely on IoTeX Layer-1 without external custody wrappers — Draft 6
specifies a deterministic, non-upgradeable canonical companion EVM contract
profile **`PQAssetVault`** deployed at:

```
PQ_ASSET_VAULT_ADDR = 0x0000000000000000000000000000000000650001
```

`PQAssetVault` implements the normative `IPQAssetVault` interface below,
dispatching SLH-DSA (`0x0012`) guard signature verification through the IIP-64
account-abstraction precompile (`0x000000000000000000000000000000000064000B`,
shorthand `0x64000B`) and querying `CipherRegistry`
(`0x0000000000000000000000000000000000670001`, shorthand `0x670001`) at
execution position before granting any guard authority.

```solidity
// SPDX-License-Identifier: CC0-1.0
pragma solidity ^0.8.24;

interface IPQAssetVault {
    enum VaultState {
        None,
        Active,
        Unbinding,
        Closed
    }

    struct VaultView {
        VaultState state;
        address owner;
        address coldRecoveryRecipient; // immutable W-01 destination (zero iff owner was PQ_ONLY at creation)
        uint32 algID;          // checked to uint16 schemeId == 0x0012
        bytes guardPubKey;     // 48-byte SLH-DSA-SHA2-192s public key
        uint64 generation;
        uint64 ownerNonce;     // detached inner owner recovery/co-sign nonce
        uint64 guardNonce;     // guard-authorized op & revocation nonce
        uint64 nextRequestId;  // monotonic per-vault recovery sequence
    }

    struct PendingExit {
        bool active;
        uint64 requestId;
        uint16 guardSchemeId;
        address ownerSnapshot;
        address payoutRecipient; // coldRecoveryRecipient if non-zero, else PQ_ONLY ownerSnapshot
        uint64 startedAt;
        uint64 expiresAt;        // startedAt + 7,776,000 consensus seconds
        uint64 quarantineEpoch;  // CipherRegistry (0x670001) epoch snapshot
        bool irrevocable;
    }

    event AssetVaultCreated(uint64 indexed vaultId, address indexed owner, address indexed coldRecoveryRecipient, bytes32 guardKeyID, uint32 algID);
    event AssetDeposited(uint64 indexed vaultId, address indexed token, address indexed sender, uint256 netAmount);
    event AssetWithdrawn(uint64 indexed vaultId, address indexed token, address indexed recipient, uint256 netAmount, uint64 guardNonce);
    event AssetEvacuatedToCold(uint64 indexed vaultId, address indexed coldRecoveryRecipient, address[] tokens, uint64 guardNonce);
    event AssetExitInitiated(uint64 indexed vaultId, uint64 indexed requestId, address indexed payoutRecipient, uint64 expiresAt, uint64 quarantineEpoch);
    event AssetExitFinalized(uint64 indexed vaultId, uint64 indexed requestId, address indexed payoutRecipient, address[] tokens);

    function createVault(
        uint32 algID,
        bytes calldata guardPubKey,
        bytes calldata acceptSig,
        address coldRecoveryRecipient,
        address initialToken,
        uint256 initialAmount
    ) external returns (uint64 vaultId);

    function depositERC20(uint64 vaultId, address token, uint256 amount) external;

    function withdrawERC20(
        uint64 vaultId,
        address token,
        address recipient,
        uint256 amount,
        uint64 anchorHeight,
        bytes32 anchorHash,
        uint64 deadline,
        address sponsor,
        bytes calldata ownerAuthSig,
        bytes calldata guardSig
    ) external;

    function rotateGuard(
        uint64 vaultId,
        uint32 newAlgID,
        bytes calldata newGuardPubKey,
        bytes calldata newAcceptSig,
        uint64 anchorHeight,
        bytes32 anchorHash,
        uint64 deadline,
        address sponsor,
        bytes calldata ownerAuthSig,
        bytes calldata guardCallSig
    ) external;

    function revokeGuardSignatures(
        uint64 vaultId,
        uint64 anchorHeight,
        bytes32 anchorHash,
        uint64 deadline,
        address sponsor,
        bytes calldata guardSig
    ) external;

    function evacuateToCold(
        uint64 vaultId,
        address[] calldata tokens,
        uint64 anchorHeight,
        bytes32 anchorHash,
        uint64 deadline,
        address sponsor,
        bytes calldata guardSig
    ) external;

    function initiateExit(
        uint64 vaultId,
        uint64 anchorHeight,
        bytes32 anchorHash,
        uint64 deadline,
        address sponsor,
        bytes calldata ownerAuthSig
    ) external returns (uint64 requestId);

    function finalizeExit(uint64 vaultId, address[] calldata tokens) external;

    function vaultView(uint64 vaultId) external view returns (VaultView memory);
    function pendingExit(uint64 vaultId) external view returns (PendingExit memory);
    function tokenBalance(uint64 vaultId, address token) external view returns (uint256);
}
```

Normative invariants for `PQAssetVault`:

1. **Exact Class A state machine, `W-01` custody precondition, and recovery
   parity:** `PQAssetVault` enforces `Active → Unbinding → Closed`. At
   `createVault`, the vault MUST either have an `IIP-64` `PQ_ONLY` `owner`
   (verified in `PQKeyRegistry`) OR commit an immutable, non-zero
   `coldRecoveryRecipient` (hash-hidden cold `0x` or `PQ_ONLY` account,
   distinct from `owner` and `address(this)`). In `Active`, co-signed
   `withdrawERC20` executes at **T+0** for explicit `(token, recipient, amount)`
   with `owner` + `Guard` authorization. `evacuateToCold` (authorized solely by
   the healthy `TIER_2_ANCHOR` `SLH-DSA Guard` in `Active`, or in `Unbinding`
   strictly before `expiresAt` when `irrevocable == false` and
   `quarantineEpoch` is unchanged) sweeps 100% of held balances in `tokens`
   exclusively to `coldRecoveryRecipient` and closes the vault (`Closed`
   tombstone), closing the `W-01` 90-day classical ECDSA drain vector without
   allowing `Guard` to redirect funds to an arbitrary address. `initiateExit`
   starts a mandatory **T+90-day** (`UNBIND_DELAY_SECONDS = 7,776,000` via
   `block.timestamp`, which equals `ctx.BlockCtx.BlockTimeStamp` on IoTeX EVM),
   snapshots `owner`, `payoutRecipient` (`coldRecoveryRecipient` when non-zero,
   otherwise the verified `PQ_ONLY` `owner`), `generation`, and `CipherRegistry`
   (`0x670001`) `quarantineEpoch`, sets `irrevocable`, and freezes
   `depositERC20`, `withdrawERC20`, `rotateGuard`, and `revokeGuardSignatures`
   while `Unbinding`. `Guard` MUST NOT cancel or extend `expiresAt`, and owner
   cancellation is forbidden. At `block.timestamp >= expiresAt`,
   `finalizeExit(vaultId, tokens)` may be called permissionlessly by any
   `Type 0x05` or EOA sponsor, sweeping all held balances in `tokens`
   exclusively to `payoutRecipient` (`coldRecoveryRecipient` when set) and
   transitioning the vault to `Closed` once all tracked token balances reach
   zero (retaining a permanent tombstone so `vaultId` and counters never reset).
2. **Split nonce isolation (`ownerNonce`, `guardNonce`, `requestId`):**
   `ownerNonce` increments only on owner-authenticated detached calls
   (`withdrawERC20`, `rotateGuard`, `initiateExit`), `guardNonce` increments
   only on `withdrawERC20`, `rotateGuard`, and `revokeGuardSignatures`, and
   `requestId` increments only on `initiateExit`. When submitted via a distinct
   healthy `Type 0x05` sponsor, the owner's outer account nonce is never touched.
   If `msg.sender == owner`, `ownerAuthSig` MAY be empty (direct submission);
   otherwise `ownerAuthSig` MUST verify against `owner`'s active `IIP-64` /
   account policy.
3. **Dedicated FIPS 205 context `IoTeX-PQ-ERC20Vault-v1`:** Every `PQAssetVault`
   guard signature (dispatched via `0x64000B`) MUST sign over the dedicated
   20-byte ASCII context `IoTeX-PQ-ERC20Vault-v1` with explicit binding to
   `uint64_be(block.chainid) || bytes20(address(this)) || uint64_be(vaultId) ||
   bytes20(token) || bytes20(owner) || uint64_be(generation) ||
   uint64_be(guardNonce) || uint8(op) || bytes20(recipient) || uint256_be(amount)
   || bytes20(sponsor) || uint64_be(anchorHeight) || anchorHash ||
   uint64_be(deadline)`. Signatures produced for native Class A/B buckets
   (`IoTeX-PQ-Vault-Call-v1`, `IoTeX-PQ-Bucket-Call-v1`) MUST fail domain
   separation here.
4. **Live `CipherRegistry` (`0x670001`) & checked `uint32` adapter:** Before
   honoring any guard signature (`createVault`, `withdrawERC20`, `rotateGuard`,
   `revokeGuardSignatures`, `evacuateToCold`), `PQAssetVault` MUST query
   `0x670001` at execution position, convert `algID` strictly via
   `0 < algID <= 0xffff` (`0x0012` only in `ParamsV2`), and require
   `TIER_2_ANCHOR`. Any `TIER_3_QUARANTINED` tier immediately overrides
   signature validity (and blocks `evacuateToCold`).
5. **`SafeERC20` balance-delta accounting & reentrancy/fee-on-transfer guards:**
   * All ERC-20 interactions MUST use `SafeERC20` (`safeTransferFrom` /
     `safeTransfer`) inside a strict `nonReentrant` (`ReentrancyGuard`) lock
     following Checks-Effects-Interactions (updating internal `tokenBalance`
     before external token calls on withdrawals).
   * `depositERC20` MUST compute `netAmount = IERC20(token).balanceOf(address(this)) - balanceBefore`
     after `safeTransferFrom` and credit only `netAmount`, safely accounting for
     fee-on-transfer / deflationary tokens without corrupting other vaults'
     accounting.
   * `withdrawERC20` and `finalizeExit` MUST debit the vault's recorded
     `tokenBalance[vaultId][token]` before `safeTransfer` (or measure outgoing
     delta so a token transfer cannot underflow pooled balances). Zero-address
     `token` or `recipient`, self-targeting `address(this)`, and non-contract
     `token` addresses MUST revert. Rebasing tokens whose balances mutate
     externally without `depositERC20` are unsupported and MUST NOT be relied
     upon for exact per-vault solvency invariants.
   * `PQAssetVault` MUST be deployed deterministically without upgrade proxies
     (`delegatecall` / `UUPS` / `TransparentUpgradeableProxy` forbidden) so no
     admin key can alter custody invariants post-deployment.

#### 13.8 `IIP-67` harmonization, `Type 0x05` sponsor decoupling, and `IIP-68` composition

From `QSBHarmonizeHeight`, every native Class A/B path and `PQAssetVault`
enforces four cross-IIP conformance contracts:

1. **Checked `uint32 algID ↔ uint16 schemeId` adapter & algorithm floor:**
   Native `uint32 algID` remains 4 bytes in §4/§7/§13.2. Before querying
   `CipherRegistry` (`0x0000000000000000000000000000000000670001`), the adapter
   MUST check `0 < algID <= 0xffff`, require an exact allocated mapping, and
   only then narrow to `uint16 schemeId`. Reverse conversion zero-extends to
   `uint32`. Silent truncation or bitmasking is **forbidden**: e.g., `0x00010012`
   MUST revert rather than alias `0x0012`. `SLH-DSA-SHA2-192s` (`0x00000012` /
   `0x0012`, NIST Category 3, 48-byte key, 16,224-byte pure FIPS 205 signature)
   remains the conservative anchor floor. Category 1 sets, `192f`, `SHAKE`
   variants, limited-use sets, unknown IDs, high-bit aliases, and promoted
   schemes outside the active parameter version are rejected unless admitted by
   a new fork and parameter version.
2. **Execution-position `CipherRegistry` (`0x670001`) tier matrix:**
   Every guard check MUST read `0x670001` at its serial execution position in the
   block (never a signing-time or mempool cache). Registry storage errors are
   fatal (§9.3). All five `IIP-67` enum states are mapped fail-closed:

| Object state | `TIER_0_SHADOW` (`EXPERIMENTAL`) | `TIER_1_COMBINER` | `TIER_2_ACTIVE` | `TIER_2_ANCHOR` | `TIER_3_QUARANTINED` |
|---|---|---|---|---|---|
| `UNGUARDED` / `TOMBSTONE` | `BIND` denied | Standalone `BIND` denied | `BIND` denied in conservative profile | Owner `BIND` + eligible PoP | `BIND` denied |
| `GUARDED_ACTIVE` (B) | Guard ops denied | Single-guard ops denied | Denied in conservative profile | Six §6 ops allowed with preconditions | All guard ops denied; delayed 90d recovery enabled |
| `CO_CUSTODY_LOCKED` (A) | Co-sign / revoke denied | Single co-sign denied | Denied in conservative profile | Owner AND guard for movement/rotation; guard-only revoke | Co-sign & revoke denied; delayed 90d owner exit remains |
| `RECOVERY_PENDING` (A / B) | No guard veto | No single-guard veto | No guard veto | B cancel only under §13.2 (`irrevocable=false`, unchanged `quarantineEpoch`); A never | Cannot cancel, reset, extend, rotate, or stall finalization |
| `RECOVERY_MATURED` (A / B) | `FINALIZE` only | `FINALIZE` only | `FINALIZE` only | `FINALIZE` only | `FINALIZE` only |
| `DELETED` / `CLOSED` | Reject | Reject | Reject | Reject | Reject |

   Only `TIER_2_ANCHOR` is eligible for single-guard `BIND`, `ROTATE`,
   `TRANSFER` with `newGuard`, and ordinary guard authorization in this
   conservative profile (even for hash-based `TIER_2_ACTIVE` variants) until an
   explicit future parameter version activates `TIER_2_ACTIVE` or dual-guard
   `TIER_1_COMBINER` AND-bundles. **Per-role anchor survival:** aligned with
   `IIP-67` and `IIP-66 §2`, `CipherRegistry` (`0x670001`) MUST enforce
   `TIER_2_ANCHOR` survival **separately per distinct cryptographic role**
   (never as a single undifferentiated global pool): `IIP-65` bucket/vault guard
   verification (`ROLE_BUCKET_GUARD`, initially `{0x0012}` `SLH-DSA-SHA2-192s`)
   is tracked independently from `IIP-66`'s consensus vote (`ROLE_CONSENSUS_VOTE`),
   sub-root/checkpoint/P2P (`ROLE_SUBROOT_CHECKPOINT_P2P`), and cold-root
   (`ROLE_COLD_ROOT`) roles. Quarantining `0x0012` MUST fail unless a
   role-compatible surviving stateless-hash `TIER_2_ANCHOR` (e.g., `0x0022`
   `SLH-DSA-SHAKE-192s` after activation under a new parameter version) is
   already active for each affected role; an anchor from an incompatible role
   (such as stateful `XMSS` `0x0030`) NEVER satisfies `ROLE_BUCKET_GUARD`
   survival. Under `IIP-67` (`QUARANTINE_TERMINAL`), a quarantined `schemeId`
   remains terminal and replacement schemes receive a new ID. `IIP-65`
   nevertheless maintains and snapshots monotonic `quarantineEpoch` per scheme
   so any historical or future eligibility change can never restore cancellation
   authority on an affected pending request.

3. **`Type 0x05` (`0x64000B`) healthy sponsor decoupling & four-domain nonce isolation:**
   Accept IIP-64 `Type 0x05` in Hybrid and PQ-Only modes as an outer transport
   envelope, authenticating the sponsor's registered key policy at execution
   position via `IIP-64` verifier adapter `0x000000000000000000000000000000000064000B`
   (`0x64000B`). Native §7 SLH-DSA guard verification is NOT replaced by
   `0x64000B`; `0x64000B` belongs to the checked IIP-64 account/sponsor path
   (and `PQAssetVault` EVM verification). Outer EVM chain IDs (`4689` / `4690` /
   `4691`) map explicitly to native chain IDs (`1` / `2` / `3`) and MUST NOT be
   substituted into `qsbDomain`.

| Nonce Domain | Owner / Consumer | Successful Change | Failure Behavior |
|---|---|---|---|
| Native owner account nonce | Owner's own outer txs | **Unchanged** for any distinct third-party sponsor | Never read, reserved, or incremented by inner verification |
| `BucketGuardV2.guardNonce` | Per-object guard | Ordinary guard ops, `VaultRevokeSignatures`, & Class B `GuardUnbindCancel` increment | Owner `INITIATE`, deposits, compounding, `FINALIZE`, & rejected actions leave unchanged |
| `nextRequestId` / `requestId` | Per-object recovery requests | `INITIATE` increments (`nextRequestId += 1`) | `CANCEL` / `FINALIZE` & rejected actions leave `nextRequestId` unchanged |
| `Type 0x05` sponsor outer nonce | Authenticated outer sender | Increments once per includable envelope | Deterministic inner failure still charges sponsor; invalid outer consumes nothing |

   *(Note: if `sponsor == owner` in a self-sponsored transaction, that account's
   outer nonce naturally advances as sponsor; nonce-independence requires a
   distinct relayer.)*

4. **Forward composition hook with `IIP-68` (`BountyGuard`):**
   Every Class B mutation and Class B `GuardUnbindFinalize` MUST enforce
   `IIP-68`'s shared encumbrance predicate when an `IIP-68` `BountyGuard` record
   exists for `bucketIndex`:
   * Recovery (`GuardUnbindInitiate` / `GuardUnbindFinalize`) CANNOT bypass an
     active `BountyGuard` `lockUntilBlock` (`L`) or unresolved commitments.
   * An `OPEN` bounty may be recovery-closed only at `height >= L` after bounded
     pruning leaves zero live commitments.
   * A `WON` bounty CANNOT be recovery-closed; permissionless `RELEASE` to `PAID`
     at `height >= L` MUST execute first, preserving winner escrow and
     restricting recovery to residual owner balances (still subject to Class B
     maturity and withdrawal-wait rules).
   * Quarantine of an `IIP-68` bounty challenge scheme alone does NOT quarantine
     the bucket's `IIP-65` authorization guard.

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
* **No ECDSA escape hatch on healthy default Class B, and no protocol-wide
  emergency mode.** On Class B with the default `unbindDelay = 0`, any ECDSA
  path to remove a healthy guard is a path an attacker could use; `clearGuard`
  is guard-authorized, not an ECDSA path, and losing a healthy guard key is
  mitigated by deriving it from a seed (§12) or opting into
  `unbindDelay = UNBIND_DELAY_SECONDS` (`7,776,000` s, §13.4). If a guard scheme
  is quarantined (`TIER_3_QUARANTINED` in `CipherRegistry` `0x670001`), Draft 6
  unlocks mandatory 90-day delayed recovery even for previously hard-locked
  Class B buckets (§13.4). Class A vaults (§13.3, §13.7) intentionally grant
  `Owner > Guard` with a mandatory T+90-day unilateral exit for institutional
  co-custody.
* **Explicit operations instead of wrapping existing actions.** Wrapping the
  existing actions would require signing over a byte encoding that does not
  uniquely identify the operation (`Unstake` and `WithdrawStake` share one
  payload encoding). A closed op set with a byte-exact transcript avoids this.
* **Two counters.** `nonce` alone prevents replay of CALL: it never decreases,
  and every guarded op advances it. The ACCEPT of a ROTATE or a TRANSFER
  commits to it through `callHash`. `generation` is the key epoch: it is the
  only counter in the BIND ACCEPT, and it lets clients tell a key change from an
  executed op. It also keeps replay protection of key installations independent
  of the invariant that every transition from guarded to unguarded advances
  `nonce`, which later IIPs would otherwise have to preserve.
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
exactly as before. Indexers see two new action types, new receipt statuses, and
one new event.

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
* **Draft 5 & Draft 6 invariants (§13):**
  * Non-convertibility: every path attempting to convert Class B → Class A or
    Class A → Class B fails.
  * Nonce isolation & `Type 0x05` decoupling: Owner-only deposits, IIP-59
    auto-compounding, `GuardUnbindInitiate`, and `VaultInitiateExit` submitted
    via a distinct healthy `Type 0x05` (`0x64000B`) sponsor MUST NOT read,
    reserve, or increment the owner's native account nonce or `guardNonce`.
  * Checked `algID` adapter & live `0x670001` tier checks: `0x00010012` MUST
    revert rather than truncate to `0x0012`; `TIER_0_SHADOW`, `TIER_1_COMBINER`,
    `TIER_2_ACTIVE`, and `TIER_3_QUARANTINED` MUST fail guard authorization at
    execution position; quarantine overrides mathematical signature validity
    immediately, including intra-block ordering.
  * Consensus-timestamp recovery & `quarantineEpoch` non-cancellation: `expiresAt`
    equals `startedAt + 7,776,000` consensus seconds (`ctx.BlockCtx.BlockTimeStamp`);
    `GuardUnbindCancel` fails if `irrevocable == true`, if `quarantineEpoch`
    changed since initiation (even if a later profile restores eligibility), or
    if `blockTimestamp >= expiresAt`; `GuardUnbindFinalize` / `VaultFinalizeExit`
    fail at `expiresAt - 1` and succeed permissionlessly at `expiresAt`;
    repeated `GuardUnbindCancel` of a consumed request fails without writes.
  * Pending-recovery mutation freeze: while `PendingUnbind` is active, all six
    Class B `GuardedBucketOp` mutations, all Class A ordinary operations
    (`VaultAddDeposit`, `VaultWithdraw`, `VaultRotateOwner`, `VaultRotateGuard`,
    `VaultRevokeSignatures`), owner cancellation, and request renewal revert;
    Class B `DepositToStake` and IIP-59 `AddDepositForCompound` remain permitted
    and preserve `PendingUnbind` and stake settings.
  * Class A `W-01` custody & `EvacuateToCold`: `VaultCreate` / `PQAssetVault.createVault`
    rejects (`ErrUnsafeClassACustody`) when `owner` is not `PQ_ONLY` and
    `coldRecoveryRecipient` is zero; `VaultFinalizeExit` / `finalizeExit` pays
    100% exclusively to `coldRecoveryRecipient` when set (never the classical
    `owner`); `EvacuateToCold` / `evacuateToCold` sweeps 100% exclusively to
    `coldRecoveryRecipient` before expiry and rejects on `irrevocable == true`,
    changed `quarantineEpoch`, `TIER_3_QUARANTINED`, or `blockTimestamp >= expiresAt`.
  * Class B `W-02` cancel-loop defense & `W-04` reward pinning:
    `CancelAndRotateOwner` / `CancelAndTransfer` atomically clears `pending`,
    rotates/transfers `owner`, and persists `POST_CANCEL_COOLDOWN = 86,400` s
    in one snapshot (failing atomically under `IIP-68` `OPEN`/`WON` transfer);
    non-quarantine `GuardUnbindInitiate` rejects before `cancelCooldown` across
    rotations/transfers/tombstones, while `TIER_3_QUARANTINED` bypasses
    `POST_CANCEL_COOLDOWN` and opt-out unconditionally with `irrevocable = true`;
    guarded `SET_REWARD_PIN` / `rewardPinRecipient` / `pinAutoStake` rejects
    ECDSA account-level reward redirections; `BindBucketGuard` succeeds via
    `Type 0x05` after `IIP-64` `registerWithProof` without exposing a classical
    `secp256k1` public key.
  * Cross-class & ERC-20 domain separation: a `VAULT_CALL` / `VAULT_ACCEPT` /
    `ERC20_VAULT_CALL` signature MUST fail on Class B, and a Class B `CALL` /
    `ACCEPT` / `GUARD_CANCEL` / `GUARD_CANCEL_ESCAPE` signature MUST fail on
    Class A and `PQAssetVault`.
  * `PQAssetVault` (`0x...650001`, §13.7): `depositERC20` balance-delta
    accounting handles fee-on-transfer tokens without corrupting other vaults;
    reentrant ERC-20 callbacks are blocked by `nonReentrant`; `0x64000B`
    dispatch and `0x670001` live tier checks match Class A semantics; `BunkerNet`
    (`chainID = 3` / EVM `4691`) `qsbDomain` vectors reject EVM ID substitution.
  * `IIP-68` composition (§13.8): Class B `GuardUnbindFinalize` cannot bypass
    an `OPEN` bounty before `lockUntilBlock` or with live commitments, and
    cannot close a `WON` bounty before permissionless `RELEASE` to `PAID`;
    `CancelAndRotateOwner` preserves `IIP-68` bounty state and `lockUntilBlock`,
    while `CancelAndTransfer` rejects on `OPEN`/`WON`.
  * `IIP-66` Stage A third-party endorser PQ consent & independent PQ exit
    (§3, §6, §9.2): `OpEndorse` (`op = 9`), `OpIntentToRevoke` (`op = 7`), and
    `OpRevoke` (`op = 8`) are rejected strictly before `QConGuardHeight` and
    carry no op-specific fields; `OpEndorse` rejects `bucket.Owner ==
    cand.Owner` with `ErrGuardScope`; a third-party endorser binds
    `BucketGuard`, endorses via `OpEndorse`, and consents via
    `ENDORSER_CONSENT` (`IoTeX-PQ-Endorser-Consent-v1`); classical ECDSA
    `IntentToRevoke`/`Revoke` is blocked while consented; the consenting
    endorser exits independently via `OpIntentToRevoke` → waiting period
    (`EndorsementWithdrawWaitingBlocks`, failing 1 block early) → `OpRevoke`
    (requesting and completing `IIP-61` candidate deactivation when active
    self-stake), atomically clearing `_endorserConsent`,
    `protectedSelfStakeBuckets`, `_protectedBucket`, and the endorsement record,
    followed by independent PQ `RESTAKE`/`UNSTAKE`/`WITHDRAW`.
  * Independent Stage 1 / Stage 2 feature-gate boundaries (§1, §9.5): verify
    Stage 1 (`EnableBucketGuard`, actions `59–60`, `_bucketGuard = 9`, statuses
    `216–221`) operates cleanly while `EnableQConStageA`, `EnableQSBVault`, and
    `EnableQSBHarmonize` are disabled, and verify zero tag/status/namespace
    overlap with `IIP-66` (`61–65`, `222–224`, `14–23`) and `IIP-68`.

## Informative Rollout Notes

*(Non-normative planning guidance; calendar targets do not alter consensus rules
or fork-height prerequisites in §1.)*

Stage 1 Core `BucketGuard` (`QSBHeight` / `EnableBucketGuard`, actions `59–60`,
`_bucketGuard = 9`, statuses `216–221`) is designed to activate first as a
self-contained upgrade requiring no EVM precompile or `CipherRegistry`, serving
as the upstream foundation for `IIP-66` (`QConGuardHeight`, activating ops `7–9`
and third-party endorser `ENDORSER_CONSENT`) and `IIP-68`. Stage 2 Class A
Co-Custody Vaults, Class B Recovery Window, `PQAssetVault` (`0x...650001`), and
`IIP-67` harmonization (`QSBVaultHeight` / `QSBHarmonizeHeight`, actions
`66–75`, namespaces `10–13`, statuses `225–238`, `GuardedBucketOp` `op = 10`)
activate independently once `IIP-64` (`Type 0x05` / `0x64000B`) and `IIP-67`
(`CipherRegistry` `0x670001`) are live and all Stage 2 test vectors and audits
are complete. Because Stage 1 and Stage 2 are decoupled by independent feature
flags and disjoint wire/status/storage allocations, Stage 2 may either activate
at a later fork height or be spun out into a companion IIP without altering any
Stage 1 or cross-IIP identifier.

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
* **Transport after a break.** Type `0x05` (§13.8) is the required post-break
  sponsor path. Legacy ECDSA sponsor accounts are vulnerable to forged fee
  spends and account-nonce consumption. Healthy IIP-64 `Type 0x05` sponsor
  authentication protects transport and decouples recovery relay from owner
  account-nonce griefing, but does not repair a compromised inner owner or
  guard credential.
* **Voter rewards (`W-04`).** By default, IIP-59 reward routing is account-level
  and ECDSA-controlled (§10). Rewards already compounded into a guarded bucket
  are protected principal. Under Draft 6 (`W-04(c)`), owners MAY pin Class B
  bucket rewards via `BindBucketGuard` / `SET_REWARD_PIN` / `CancelAndRotateOwner`
  either to enforced `autoStake` compounding or to a guard-pinned hash-hidden /
  `PQ_ONLY` `rewardPinRecipient`, preventing a compromised ECDSA owner key from
  redirecting future bucket rewards. For unpinned buckets, owners SHOULD enable
  `autoStake` and set the guarded bucket as their AutoDeposit target before a
  break.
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
* **Lost guard key.** A healthy hard-lock Class B bucket (`unbindDelay = 0` and
  `TIER_2_ANCHOR`) remains locked without its guard key. The opt-in
  (`unbindDelay = 7,776,000` s) and `TIER_3_QUARANTINED` recovery exceptions
  are defined in §13.4. Recovery provides a 90-day delay, not indefinite
  protection from owner-key compromise. Seed-derived keys (§12) mitigate
  accidental loss.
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
* **Residual exposure.** Under Stage 1 alone, delegate operator and consensus
  keys (governing IoTeX's 36 elected consensus delegates rotating 24 active
  block producers per epoch, with `17..24` active PQ-ready epoch seats and
  fixed BFT quorum 17), candidate-owned self-stake buckets, contract-staking
  buckets, liquid balances, and account-level IIP-59 reward routing remain
  ECDSA-controlled until companion IIPs activate. Delegate operator/consensus
  keys and candidate-owned self-stake buckets are migrated by IIP-66
  (`CandidateGuardRecord` + `OpReleaseSelfStake`), while third-party endorsed
  self-stake buckets compose with this IIP's `BucketGuard` via
  `ENDORSER_CONSENT` and guarded endorsement ops `7–9` at `QConGuardHeight`.
* **Implementation risk.** This IIP adds consensus-critical SLH-DSA verification.
  The library version MUST be pinned, the implementation MUST be tested against
  ACVP vectors, decoding MUST be fuzzed, and the implementation SHOULD receive an
  external audit before activation. Two independent implementations with
  differential fuzzing are RECOMMENDED for consensus verification.
* **Class A and optional/quarantined Class B recovery security scope.**
  Because Class A (`VaultCreate`) requires either an `IIP-64` `PQ_ONLY` owner OR
  an immutable `coldRecoveryRecipient` (receiving 100% of funds on both
  `VaultFinalizeExit` and pre-expiry `EvacuateToCold`), a compromised classical
  `secp256k1` owner cannot drain a Class A vault via the 90-day
  (`7,776,000`-second) exit, nor can `Guard` redirect funds to an arbitrary
  address. On Class B, healthy `Guard` cancels forged recovery requests
  (`Guard > Owner`) and may atomically escape via `CancelAndRotateOwner` /
  `CancelAndTransfer`, while `POST_CANCEL_COOLDOWN` (`86,400` s) blocks
  alternating `INITIATE`/`CANCEL` griefing loops. Quarantined or opt-in Class B
  recovery enforces `7,776,000` consensus seconds; users requiring unconditional
  post-quantum protection against an owner-key break under healthy cryptography
  MUST use Class B with `unbindDelay = 0`.
* **ERC-20 co-custody vault asset scope (`PQAssetVault`, §13.7).** Balance-delta
  accounting isolates fee-on-transfer tokens per vault, and `nonReentrant` blocks
  token callback reentrancy; however, external rebasing tokens that alter pool
  balances outside `depositERC20` / `withdrawERC20` are unsupported.
* **Block-level SLH-DSA congestion and `GuardUnbindCancel` liveness.** Because
  each SLH-DSA-SHA2-192s signature is 16,224 bytes, sustained congestion or
  deliberate block filling with valid PQ operations can delay
  `GuardUnbindCancel` transactions on Class B. Nodes SHOULD enforce strict
  pre-verification mempool admission (§9.6), per-sender/per-bucket rate limits,
  and prioritization for valid `GuardUnbindCancel` operations referencing an
  active `PendingUnbind`.
* **Explorer and UI disclosure for Class A.** Block explorers and wallets MUST
  NOT label a Class A vault as permanently locked; they SHOULD clearly display
  its Class A co-custody status, whether a `PendingUnbind` is active, and its
  exact `expiresAt` consensus timestamp.
* **Class B Guard delegation warning.** Because Class B grants `Guard > Owner`
  sovereignty, delegating a Class B guard key to an untrusted third party grants
  that party unilateral control over the bucket. Third-party co-custody MUST use
  Class A vaults.

## Revision History

**Draft 6 (2026-12-04, harmonized 2026-12-09)** harmonizes IIP-65 with IIP-64
(`Type 0x05` / `0x64000B`), IIP-66 Draft 4 (Unified Cross-IIP 64–68 allocation
table & B2 third-party endorser PQ consent/exit), IIP-67 (`CipherRegistry`
`0x670001` & per-role anchor survival), and forward IIP-68 (`BountyGuard`)
composition, adds the companion `PQAssetVault` ERC-20 co-custody profile, and
decouples Stage 1 BucketGuard from Stage 2 Class A Vaults & Class B Recovery
via independent hardfork feature flags:

* **2026-12-09 Cross-IIP 64–68 harmonization & modular staging:**
  * §1, §9.5, §13, §13.2, §13.5: publishes the Unified Cross-IIP 64–68 Wire &
    Storage Allocation Table aligned 100% with IIP-66 Draft 4 §3.1 — Stage 1
    BucketGuard (`ActionCore` `59–60`, `ReceiptStatus` `216–221`,
    `StakingNamespace` `9` `_bucketGuard`) and Stage 2 Class A Vaults / Class B
    Recovery (`ActionCore` `66–75`, `ReceiptStatus` `225–238`,
    `StakingNamespace` `10–13` `_vaultBucket`, `_vaultGuard`, `_vaultMeta`,
    `_stakingGuardV2`), explicitly avoiding IIP-66's `61–65`, `222–224`, and
    `14–23`; decouples Stage 1 (`EnableBucketGuard`) and Stage 2
    (`EnableQSBVault` / `EnableQSBHarmonize`) on independent hardfork feature
    flags so Stage 1 activates without waiting for Class A Vaults and preserves
    `_bucketGuard = 9` unchanged.
  * §3, §6, §7, §9.1, §9.2, §9.4, §10, §11, Test Cases: adds IIP-66 Stage A
    (`QConGuardHeight`) guarded endorsement operations (`op = 7`
    `INTENT_TO_REVOKE`, `op = 8` `REVOKE`, `op = 9` `ENDORSE`) and documents
    `ENDORSER_CONSENT` (`IoTeX-PQ-Endorser-Consent-v1`) so third-party
    endorsers can protect endorsed self-stake and independently revoke/exit
    under their own PQ `BucketGuard` key without candidate lock-in; reassigns
    Stage 2 `SET_REWARD_PIN` to `op = 10` to eliminate collision with
    `OpIntentToRevoke = 7`.
  * §1, §2, §13, §13.8, Motivation, Security Considerations, Informative
    Rollout Notes: adds the per-role `TIER_2_ANCHOR` survival rule for
    `CipherRegistry`, aligns delegate terminology with IoTeX's 36 consensus
    delegates rotating 24 active block producers per epoch (`17..24` active
    epoch seats, quorum 17), and removes calendar sprint dates from normative
    Specification rules into non-normative *Informative Rollout Notes*.

* §1, §2, §5, §6, §9.2, §10, §13.8: integrates execution-position
  `CipherRegistry` (`0x670001`) tier enforcement across all five IIP-67 enum
  states (`TIER_3_QUARANTINED` overrides signature validity immediately), checked
  `uint32 algID ↔ uint16 schemeId` adapter (rejecting non-zero upper 16 bits
  such as `0x00010012` with `SLH-DSA-SHA2-192s` / `0x0012` as conservative
  Category 3 floor), `Type 0x05` (`0x64000B`) healthy sponsor envelope
  decoupling across four isolated nonce domains, and `IIP-68` `BountyGuard`
  non-bypass forward composition.
* §7: adds the `BunkerNet` (`Native ChainID = 3` / `EVM ChainID = 4691`)
  network profile row to `IoTeX-PQ-Bucket-Domain-v1`.
* §13.1–§13.6: replaces Draft 5's `3,110,400`-block recovery approximation with
  consensus-timestamp `UNBIND_DELAY_SECONDS = 7,776,000` (`ctx.BlockCtx.BlockTimeStamp`),
  adds `quarantineEpoch` and `irrevocable` snapshots at recovery initiation so
  a quarantined guard can never cancel an admitted recovery request even across
  subsequent profile changes, unlocks mandatory 90-day recovery on quarantined
  Class B hard-lock buckets, tightens `PendingUnbind` / `Unbinding` mutation
  freezes (removing Class A partial withdrawals and owner cancellation during
  `Unbinding` and Class B mutations during `PendingUnbind`), binds `GUARD_CANCEL`
  to `guardNonce`, and adds detached recovery contexts
  (`IoTeX-PQ-Bucket-Recovery-v1`, `IoTeX-PQ-Vault-Recovery-v1`).
* §13.7: specifies `IPQAssetVault` / `PQAssetVault` at
  `0x0000000000000000000000000000000000650001` for natively issued `ERC-20`
  tokens on IoTeX, reusing exact Class A semantics (`Active → Unbinding → Closed`,
  split nonces, T+0 co-signed `withdrawERC20`, T+90-day `7,776,000` s
  unilateral exit, `IoTeX-PQ-ERC20Vault-v1`, `0x64000B` + `0x670001`,
  `SafeERC20` balance-delta accounting, and `nonReentrant`).
* Wartime `secp256k1` hardening (`W-01`, `W-02`, `W-04`, `Entry #023`):
  * `W-01` (Class A & `PQAssetVault` anti-drain): requires either an `IIP-64`
    `PQ_ONLY` owner OR an immutable `coldRecoveryRecipient` at creation, locks
    `VaultFinalizeExit` / `finalizeExit` exclusively to `coldRecoveryRecipient`
    when set, and adds guard-signed `EvacuateToCold` / `evacuateToCold` (closed
    under `TIER_3_QUARANTINED` / `irrevocable` / changed `quarantineEpoch`).
  * `W-02` (Class B cancel-loop defense): adds atomic `CancelAndRotateOwner`
    (`CancelAndTransfer`) under `IoTeX-PQ-Bucket-CancelEscape-v1` and
    `POST_CANCEL_COOLDOWN = 86,400` consensus seconds (24h) persisted across
    rotations/transfers/tombstones (bypassed unconditionally by
    `TIER_3_QUARANTINED`).
  * `W-04` / `Entry #023`: adds optional Class B `SET_REWARD_PIN`
    (`rewardPinRecipient` / `pinAutoStake`) and supports `BindBucketGuard` /
    `VaultCreate` via `IIP-64` `Type 0x05` after `registerWithProof` without
    exposing a classical `secp256k1` public key.
* Test Cases, Security Considerations, Rationale: updated for Draft 6 invariants.

**Draft 5 (2026-11-20)** introduces Class A non-staking co-custody vaults and
hardens the state machine, nonce isolation, and recovery semantics. **All
transcript, size, and gas vectors will be updated in `ParamsV2` before leaving
Draft.**

* Simple Summary, Abstract, Motivation, §13: defines two strictly
  non-convertible native bucket classes sharing the same SLH-DSA-SHA2-192s
  (`0x12`) verification engine — **Class B** (PoS staking bunker,
  `Guard > Owner`, no emergency exit) and **Class A** (zero-yield, zero-voting
  co-custody vault under `_vaultBucket = 10`, `Owner > Guard`, T+0 co-signed
  `VaultWithdraw` to explicit `recipient` and `amount`, mandatory T+90-day
  unilateral `VaultInitiateExit`).
* §13.2: supersedes §4's `BucketGuard` with `BucketGuardV2`, isolating
  `guardNonce` from owner-only/compounding actions and adding monotonic
  `nextRequestId` to prevent nonce-starvation attacks and support idempotent
  `GuardUnbindCancel`.
* §13.3: specifies the complete Class A state machine (`Active -> Unbinding ->
  Closed`), `MIN_VAULT_BALANCE`, forbids `VaultAddDeposit` / `VaultRotateOwner`
  / `VaultRotateGuard` during `Unbinding`, permanently closes vaults upon
  `VaultFinalizeExit` (retaining tombstones), and adds `VaultRevokeSignatures`
  and `VaultRotateOwner`.
* §13.4: adds optional T+90-day recovery for Class B (`GuardUnbindInitiate`,
  `GuardUnbindCancel` with `CANCEL_COOLDOWN_BLOCKS`, `GuardUnbindFinalize`)
  with deterministic `blockHeight < expiresAt` vs `blockHeight >= expiresAt`
  semantics, deterministic IIP-59 auto-compounding skip during `PendingUnbind`,
  and alignment with IIP-64 (ML-DSA EOAs).
* §13.5, §13.6, Security Considerations, Test Cases: adds dedicated FIPS 205
  contexts (`IoTeX-PQ-Vault-Call-v1`, `IoTeX-PQ-Vault-Accept-v1`,
  `IoTeX-PQ-Bucket-Cancel-v1`), exact transcript encodings, four-state
  adversarial model, and Draft 5 test invariants.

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
