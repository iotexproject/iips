```
IIP: 65
Title: Asset Shelter: Quantum-Safe Staking Buckets
Author: Raullen Chai (@raullenchai), Chen Chen (@envestcc)
Discussions-to: https://github.com/iotexproject/iips/pull/87
Status: Draft
Type: Standards Track
Category: Core
Created: 2026-10-19
Revised: 2026-12-16 (Draft 7)
Requires: 59, 61
Related: 63, 64, 66
```

## Simple Summary

*Historical note: Originally approved by IoTeX governance Proposal #65 (November
2026) under the working title "Bunker Mode"; renamed "Asset Shelter" under
IIP-63 to avoid confusion with the BunkerNet experimental testnet and external
wallet-hygiene terminology.*

A post-quantum shelter for staked IOTX. Nobody knows when a quantum computer, or
an AI-assisted mathematical result, will break the ECDSA keys that protect IoTeX
accounts today. A post-quantum upgrade for ordinary accounts needs Ethereum,
exchanges, wallets, and hardware vendors to move together, and that will take
years. IoTeX does not have to wait for them to build a shelter.

This IIP lets any holder place an eligible native staking bucket (excluding
delegate self-stake and, prior to IIP-66 activation, endorsed buckets; §3) into
an **Asset Shelter** by locking it with a hash-based guard key (SLH-DSA, NIST
FIPS 205). Once a bucket is sheltered, nothing that moves, re-owns, unstakes, or
re-votes it is accepted unless the guard authorizes it. An ECDSA signature alone
is no longer enough, so the bucket's principal, ownership, and votes stay
protected even if the owner's secp256k1 key is broken, within the scope and
exclusions defined below.

### Two scenarios, one simple model

Asset Shelter supports two opt-in operating modes on the same staking bucket
primitives, with zero runtime dependency on `IIP-64` or `IIP-67`:

* **Scenario 1 — Self-Custody (default, 1-of-1 `SLH-DSA`):** Exactly the
  standalone staking shelter approved by governance Proposal #65. The owner's
  primary hash-based guard key (`publicKey`) has sole authority over the
  sheltered bucket (`coSignerPubKey` empty, `coSignerExpiryHeight == 0`).
* **Scenario 2 — Optional Expiring Institutional Co-Custody (2-of-2 `SLH-DSA`):**
  An owner MAY optionally attach a second independent hash-based co-signer key
  (`coSignerPubKey`, e.g., an institutional custodian) with a finite expiration
  block height (`coSignerExpiryHeight`, up to 365 days = `12,614,400` blocks at
  2.5 seconds/block). While `blockHeight < coSignerExpiryHeight`, guarded
  mutations require **both** keys. Once `blockHeight >= coSignerExpiryHeight`,
  co-signer authority **expires passively** with zero on-chain cancellation or
  veto dance—the bucket seamlessly reverts to Scenario 1 (remaining protected by
  `publicKey`, never downgrading to ECDSA). Both parties may mutually renew
  (`RENEW_COSIGNER`) or release (`CLEAR_COSIGNER`) before expiry.

### The shelter in three steps

1. **Go in now.** The owner binds a guard key to an eligible bucket, once, while
   the ECDSA key is still safe. The shelter only protects what is inside when
   the storm hits, so earlier is better.
2. **Wait it out.** Inside, the sheltered bucket keeps voting and earning
   staking rewards. The door is heavy: a guard signature is about 16 KB and is
   made offline. That is acceptable because the door is rarely opened, a few
   times a year at most.
3. **Come out later.** When post-quantum accounts exist (IIP-64) and the
   ecosystem has caught up, the owner signs one guard operation to move the IOTX
   out.

```mermaid
flowchart LR
    now["Today<br/>bucket protected by ECDSA only"]
    shelter["Asset Shelter<br/>guard key bound<br/>keeps voting and earning"]
    out["Later<br/>post-quantum accounts (IIP-64)"]
    storm(["Q-day or an AI-assisted break:<br/>ECDSA falls"])
    now -->|"1. BindBucketGuard, once"| shelter
    shelter -->|"3. guard-signed WITHDRAW or TRANSFER"| out
    storm -.->|"blocked: ECDSA alone cannot move it"| shelter
    storm -.->|"exposed"| now
```

*Figure 1. Go in early, wait it out, and come out with the guard key. "Asset
Shelter" (or "sheltered bucket") is the plain-language name for a guarded
bucket; the normative specification below says "guard".*

## Abstract

This IIP adds an opt-in **bucket guard** to eligible native staking buckets. A
guard stores a primary `SLH-DSA-SHA2-192s` (`algID = 0x12`, NIST Category 3)
public key, monotonic replay counters (`generation`, `nonce`), and an optional
expiring second `SLH-DSA-SHA2-192s` co-signer (`coSignerPubKey`,
`coSignerExpiryHeight`) under a new staking-state namespace (`_bucketGuard =
9`). It introduces two native staking actions:

* `BindBucketGuard`, sent by the bucket owner, attaches a primary guard key (and
  optionally an expiring co-signer key) after verifying proof of possession.
* `GuardedBucketOp` executes one of a closed set of bucket operations—`UNSTAKE`,
  `WITHDRAW`, `TRANSFER`, `CHANGE_CANDIDATE`, `RESTAKE`, `ROTATE`, and optional
  co-signer lifecycle operations (`SET_COSIGNER`, `RENEW_COSIGNER`,
  `CLEAR_COSIGNER`), plus guarded endorsement operations when `IIP-66`
  activates—authorized over explicit domain-separated transcripts and an
  in-state recent-block anchor ring (`_anchorRing = 13`).

While an optional co-signer is active (`blockHeight < coSignerExpiryHeight`),
guarded mutations require both the primary key and co-signer key (2-of-2); upon
reaching `coSignerExpiryHeight`, co-signer authority expires passively and the
bucket reverts to 1-of-1 primary `SLH-DSA` protection without ever downgrading to
ECDSA. Every inner action strictly requires at most two `SLH-DSA` signatures
(`<= 34,000` bytes decoded / `~32.8 KiB` Web3 ABI calldata, comfortably inside
the `48 KiB` execution-data cap with ECDSA sponsors; when a later post-`Atlantic`
staking-channel fork enables `EIP-8141` (`Type 0x06`) transport for staking
operations, `ML-DSA-65`, `SLH-DSA`, and hybrid PQ sponsors use `Type 0x06` under
`IIP-64`'s `48 KiB` per-frame and `96 KiB` outer transaction caps).

Once sheltered, legacy ECDSA mutations fail with `ErrBucketGuarded`, while
deposits and `IIP-59` compounding continue unchanged. Any account may sponsor a
`GuardedBucketOp`. This IIP is completely standalone under `IIP-63` with zero
runtime dependency on `IIP-64` or `IIP-67`.

### Overview

A guard is an additional lock, not a new owner. The sheltered bucket keeps its
ECDSA owner, its votes, and its rewards. What changes is who may move it.

```mermaid
flowchart LR
    ecdsa["ECDSA owner key<br/>secp256k1, breakable"]
    guard["Guard key<br/>SLH-DSA-SHA2-192s, hash-only"]
    sponsor["Sponsor<br/>any account, pays gas"]
    op["GuardedBucketOp<br/>UNSTAKE · WITHDRAW · TRANSFER<br/>CHANGE_CANDIDATE · RESTAKE · ROTATE<br/>SET / RENEW / CLEAR_COSIGNER"]
    subgraph B["Sheltered native bucket"]
        bucket["owner · candidate · amount · duration"]
        rec["guard record<br/>algID · publicKey · generation · nonce · boundHeight · firstBoundHeight<br/>optional: coSignerAlgID · coSignerPubKey · coSignerExpiryHeight"]
    end
    ecdsa -->|"BindBucketGuard, while unguarded"| B
    ecdsa -->|"DepositToStake, IIP-59 compounding"| B
    ecdsa --x|"Unstake, WithdrawStake, TransferStake, ChangeCandidate,<br/>Restake, MigrateStake, CandidateActivate, CandidateEndorsement<br/>fail with ErrBucketGuarded"| B
    guard -->|"signs CALL offline"| op
    sponsor -->|"submits and pays"| op
    op -->|"verified against the guard record"| B
```

*Figure 2. Once a bucket is sheltered, the ECDSA key can only add funds to it.
Every operation that moves, re-owns, unstakes, or re-votes the bucket needs a
signature from the guard key. Anyone can submit that signed operation.*

### Scope Boundary & Deferred Extensions

This specification strictly defines standalone, opt-in protection for native
staking buckets (**Core / `ParamsV1`**, zero runtime dependency on `IIP-64` or
`IIP-67`): **Scenario 1** (default, `coSignerPubKey == empty`) preserves 100% of
the standalone self-custody staking shelter approved by IoTeX governance
Proposal #65, while **Scenario 2** is a lightweight, opt-in expiring 2-of-2
post-quantum co-signer amendment requiring no classical ECDSA veto state
machines and no external registry contracts. General M-of-N multi-signature
custody, non-staking vaults, delayed owner-override recovery state machines, and
ERC-20 token custody vaults are explicitly out of scope for `IIP-65` and belong
in separate future proposals.

## Motivation

1. **A shelter IoTeX can ship alone.** Post-quantum signatures for ordinary
   accounts (EOAs) depend on decisions that IoTeX does not control: which
   algorithms Ethereum adopts, and whether exchanges, wallets, and hardware
   vendors support them. A transaction format that nobody else signs gives
   users nothing. A staking bucket is different. Every component of a bucket
   guard is a published NIST standard (FIPS 205), signing happens offline in the
   user's wallet, and any account can submit the signed operation. IoTeX can
   therefore offer a safe place for IOTX now, and follow the industry on EOAs
   later.
2. **Time is what makes an opt-in shelter work.** A cryptographically relevant
   quantum computer is not believed to be imminent, and Bitcoin and Ethereum
   have not settled their own migrations. That lead time is the opportunity: a
   guard protects only buckets bound before a break, so the shelter has to be
   filled ahead of time. A break of a *structured* assumption may also come with
   no hardware warning, for example from an AI-assisted classical result
   (IIP-63). Holders are therefore encouraged to bind early.

   ```mermaid
   timeline
       title What Asset Shelter protects, before and after an ECDSA break
       section Now
           QSB fork activates : Owners bind guards to eligible buckets
       section Lead time
           The shelter fills : Sheltered IOTX keeps staking and earning rewards
       section ECDSA break
           Sheltered buckets : Principal and votes stay safe
           Unguarded buckets : An attacker withdraws them or binds its own guard first
       section Post-quantum accounts
           Exit : Holders move funds to post-quantum accounts under IIP-64
   ```

   *Figure 3. Asset Shelter only protects what is inside it when the break
   happens.*

3. **Low-frequency operations can afford conservative cryptography.** Owners
   act on a bucket a few times a year, unlike EOA or contract signatures that a
   DEX user may produce many times a day. Bucket operations can therefore use a
   slow-to-sign, small-signature, hash-only scheme at a high security category.
   The on-chain costs that matter are verification time and action size, and
   both must stay far below the per-block budgets (§8).
4. **Votes are consensus.** Delegates are elected by bucket votes. Someone who
   can forge an owner's ECDSA signature can redirect votes with
   `ChangeCandidate`. Guarding that operation removes a path to capturing
   consensus—and under `IIP-63` / `IIP-66`, achieving at least 67% sheltered
   voting weight across the top-36 delegates is a mandatory readiness gate for
   pure hash-based consensus cutover.
5. **The shelter also covers loss of the everyday key.** If an owner loses their
   ECDSA key, the guard alone (or primary guard + co-signer while a co-signer is
   active) can withdraw the bucket to a new address or transfer it to a new
   owner, with any account paying the gas.
6. **Optional expiring institutional co-custody without veto deadlocks.**
   Foundations, treasuries, and high-value stakers often want a second
   independent post-quantum approver (such as an institutional custodian or
   internal risk key) without surrendering permanent unilateral lockout power.
   An expiring 2-of-2 `SLH-DSA` co-signer requires both keys during a bounded
   block term (e.g., 90 or 180 days at 2.5 seconds/block) and expires passively
   back to the owner's primary `SLH-DSA` guard key if the custodian becomes
   unavailable—avoiding classical-owner veto deadlocks, on-chain unbind state
   machines, and external registry dependencies.

## Specification

The key words MUST, MUST NOT, SHOULD, and MAY are to be interpreted as in RFC
2119.

### 1. Activation and dependencies

This IIP activates in a single standalone hard fork at `QSBHeight` under
parameter set `ParamsV1`.

* `QSBHeight` MUST NOT precede Zanzibar Gamma (requiring
  `RevertStakingStateOnFailedReceipt`, §9) or `IIP-59` / `IIP-61`.
* `IIP-65` has **zero runtime dependency** on `IIP-64` or `IIP-67`.
* Before `QSBHeight`, all actions introduced by this IIP (`BindBucketGuard` and
  `GuardedBucketOp`) are invalid, and `_anchorRing` is not written.
* Overall PQAI rollout ordering, readiness gates (external security audit,
  Canary Testnet replay, and client release sign-off), and the Three Laws of
  PQAI Cryptography are governed by `IIP-63`. Exact activation heights are
  announced per release once readiness gates pass.
* **Coordination with `IIP-66` (`QConGuardHeight`):** Endorsed-bucket guarding
  (§3(c)) and guarded endorsement operations (`op = 7, 8, 9` in §6) are inactive
  under standalone `IIP-65` and activate only when both `QSBHeight` and `IIP-66`
  Stage A (`QConGuardHeight`) are active (`height >= max(QSBHeight,
  QConGuardHeight)`).

### 2. Algorithms

Algorithm identifiers follow the canonical post-quantum identifier space shared
across IoTeX PQAI proposals (see `IIP-64`). This IIP does not allocate new
identifiers. Identifier values are carried as `uint32` in the native messages
and transcripts of this IIP.

Under standalone `IIP-65` (`ParamsV1`), the sole active primary guard algorithm
accepted by consensus is fixed directly in client rules (zero runtime registry
reads) and identical on every node:

| ID | Algorithm | NIST category | Public key | Signature | Interface | Standard |
|---|---|---|---|---|---|---|
| `0x0012` (`0x12`) | SLH-DSA-SHA2-192s | 3 | 48 bytes | 16,224 bytes | Pure, external (`slh_sign` / `slh_verify`) | FIPS 205 final, 2024-08-13 |

* Any other algorithm ID MUST be rejected. Consistent with `IIP-63` Law II,
  admitting another primary guard algorithm requires an explicit audited hard
  fork and a new parameter version (§8).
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

**Cross-protocol handoff compatibility (`IIP-66` `MIGRATE_TO_BUCKET_GUARD`).**
Under standalone `IIP-65` (`ParamsV1`), `0x0012` (`SLH-DSA-SHA2-192s`) is the
sole active primary guard algorithm. Any handoff from `IIP-66`
(`GuardedCandidateOp` `OpReleaseSelfStake` / `MIGRATE_TO_BUCKET_GUARD`) that
installs a retired candidate's effective root key into `_bucketGuard` MUST
verify that the incoming key's algorithm ID is in `IIP-65`'s active admitted
primary set (`{0x0012}` under `ParamsV1`) and MUST reject unsupported
algorithms (such as an unactivated backup root like `0x0022`
`SLH-DSA-SHAKE-192s`) **before** removing candidate protection, unless a future
hard fork explicitly activates that backup algorithm in a new `IIP-65`
parameter version (or the handoff supplies an eligible replacement primary guard
key with valid Proof of Possession).

### 3. Scope: which buckets can be guarded

A bucket MAY be guarded only if all of the following hold:

* (a) It is a native bucket (`ContractAddress` is empty). Contract-staking
  buckets are out of scope.
* (b) It is not the self-stake bucket of any candidate.
* (c) Prior to `max(QSBHeight, QConGuardHeight)`, it has no endorsement record
  in any state, including an unendorse-requested endorsement.
  **`IIP-66` scoped exception (`height >= max(QSBHeight, QConGuardHeight)`):**
  Once both `QSBHeight` and `IIP-66` Stage A (`QConGuardHeight`) are active, a
  native bucket carrying an active endorsement record MAY bind a `BucketGuard`
  under the endorser's own SLH-DSA key so the endorser can register `IIP-66`
  `_endorserConsent`, and an already-guarded eligible bucket MAY establish or
  revoke an endorsement exclusively via `GuardedBucketOp` ops `7 =
  INTENT_TO_REVOKE`, `8 = REVOKE`, and `9 = ENDORSE` (§6). On any guarded
  bucket (`BucketGuard` active), legacy ECDSA `CandidateEndorsement` (including
  `IntentToRevoke` and `Revoke`) ALWAYS fails with `ErrBucketGuarded`; guarded
  buckets MUST use `GuardedBucketOp` `op = 7 / 8` (which also require
  `coSignerSig` whenever a co-signer is active), while unguarded buckets retain
  normal ECDSA revocation.

While a bucket is guarded, the protocol MUST keep (b) true (and, prior to
`max(QSBHeight, QConGuardHeight)`, keep (c) true). A guarded bucket MUST NOT
become a candidate-owned self-stake bucket through classical
`CandidateActivate`, and MUST NOT receive or mutate an endorsement record
through classical `CandidateEndorsement`. Both fail with `ErrBucketGuarded`.
Under the `IIP-66` scoped exception (`height >= max(QSBHeight,
QConGuardHeight)`), an endorser-guarded bucket may enter
`protectedSelfStakeBuckets` solely via `IIP-66` `BindCandidateGuard` or
`ACTIVATE_SELF_STAKE` with a verified `ENDORSER_CONSENT` signature from the
bucket's own `BucketGuard` key (recording `_endorserConsent`), and may establish
or mutate endorsement state solely via `GuardedBucketOp` ops `7–9`.
**Active co-signer protection on `ENDORSER_CONSENT`:** Any `IIP-66`
`ENDORSER_CONSENT` handoff MUST be rejected with `ErrGuardScope` whenever the
bucket currently has an active co-signer (`len(coSignerPubKey) > 0 &&
blockHeight < coSignerExpiryHeight`); this prevents a compromised primary key
from unilaterally attaching consented candidate self-stake protection without
co-signer approval (the user MUST first execute `CLEAR_COSIGNER` jointly or
wait for passive expiry). `CandidateRegister` either creates a fresh, initially
unguarded bucket or (zero-stake registration) none, so it is unaffected.

Conditions (b) and (c) are **structural**:

* (b) means no candidate's `SelfStakeBucketIdx` equals the bucket index,
  regardless of unstake or exit status (except that a third-party endorsed
  bucket `bucket.Owner != cand.Owner` is governed by the §3(c) / `IIP-66`
  exception at `height >= max(QSBHeight, QConGuardHeight)`, and a retired
  candidate-owned self-stake bucket may migrate into a `BucketGuard` via
  `IIP-66` `OpReleaseSelfStake` / `MIGRATE_TO_BUCKET_GUARD` strictly subject to
  §2's admitted-algorithm check).
* (c) means an endorsement-state `Get` for the bucket returns
  `ErrStateNotExist` (unless the `IIP-66` scoped exception applies to an active
  endorsement record at `height >= max(QSBHeight, QConGuardHeight)`).

Implementations MUST NOT substitute `isSelfStakeBucket` or the endorsement
`Status`. Both can report false or none for records that are still referenced or
have expired.

An endorsement record is deleted only by an explicit `CandidateEndorsement`
revoke (or guarded `REVOKE`, `op = 8`, once `IIP-66` Stage A is active); it does
not disappear when it expires. Prior to `max(QSBHeight, QConGuardHeight)`, a
bucket that was ever endorsed and not revoked is therefore out of scope under
(c), and wallets SHOULD detect this and guide the owner to revoke the
endorsement before binding.

*Rationale:* candidate-level operations (`CandidateActivate`,
`CandidateDeactivate`, `CandidateTransferOwnership`, and the scheduled exit
queue of `IIP-61`) can change a self-stake bucket's role and vote weight under
the candidate's ECDSA key. They cannot be guarded without migrating candidate
keys. Excluding self-stake and endorsed buckets under standalone `IIP-65` keeps
every path that changes a guarded bucket inside §6. Protecting delegate
self-stake and third-party endorsed self-stake is handled by `IIP-66`.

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
  uint32 algID                = 1;  // 0x12
  bytes  publicKey            = 2;  // empty iff cleared
  uint64 generation           = 3;  // incremented on every key-set change: bind, rotate, transfer, clear, set/clear co-signer
  uint64 nonce                = 4;  // incremented on every successful GuardedBucketOp
  uint64 boundHeight          = 5;  // height of the most recent key-set change, kept in a tombstone
  uint64 firstBoundHeight     = 6;  // immutable initial bind height from absent/tombstone; preserved across ROTATE, TRANSFER+newGuard, and co-signer ops; cleared (0) on clearGuard/tombstone
  uint32 coSignerAlgID        = 7;  // 0 if absent; 0x12 when expiring co-signer attached (Scenario 2)
  bytes  coSignerPubKey       = 8;  // empty if absent; 48 bytes (!= publicKey) when attached (Scenario 2)
  uint64 coSignerExpiryHeight = 9;  // 0 if absent; passive expiry block height (active iff len(coSignerPubKey) > 0 && blockHeight < coSignerExpiryHeight)
}
```

* A bucket is **guarded** iff a record exists with a non-empty `publicKey`.
* An absent record is treated as `generation = 0, nonce = 0, firstBoundHeight =
  0`, with no co-signer (`coSignerAlgID = 0, coSignerPubKey = empty,
  coSignerExpiryHeight = 0`).
* **Active co-signer predicate (deterministic block height only):** A bucket has
  an **active co-signer** at execution block height `blockHeight`
  (`BlockCtx.BlockHeight`, NEVER host wall-clock time) iff:

  ```
  isCoSignerActive(guard, blockHeight) :=
      len(guard.coSignerPubKey) > 0 && blockHeight < guard.coSignerExpiryHeight
  ```

  Under proto3 canonical encoding, Scenario 1 records (no co-signer) omit fields
  `7–9` completely and are byte-for-byte identical to the original `BucketGuard`
  record. Once `blockHeight >= coSignerExpiryHeight`, the co-signer expires
  **passively** with no on-chain transaction required; the bucket remains
  guarded under `publicKey`, and the next mutating `GuardedBucketOp` that writes
  the record deterministically clears any expired co-signer fields (`coSignerAlgID
  = 0, coSignerPubKey = empty, coSignerExpiryHeight = 0`) unless installing a
  new co-signer via `SET_COSIGNER`.
* `firstBoundHeight` is set to `blockHeight` on `BIND` from an absent or
  tombstone record, **preserved unchanged** across `ROTATE`, `TRANSFER` with
  `newGuard`, and all co-signer operations (`SET_COSIGNER`, `RENEW_COSIGNER`,
  `CLEAR_COSIGNER`), and cleared to `0` ONLY on `clearGuard` / tombstone
  creation. **Read-normalization:** for any pre-existing guarded record
  (`publicKey` non-empty) stored without field `6` (`firstBoundHeight == 0`),
  readers MUST normalize `firstBoundHeight` to `boundHeight` (tombstone records
  retain `firstBoundHeight = 0`).
* `generation` and `nonce` MUST NOT decrease or reset during a bucket's
  lifetime, including across a clear followed by a rebind. Clearing a guard (§6,
  `TRANSFER` with `clearGuard`) keeps the record as a tombstone: `algID = 0`, an
  empty `publicKey`, `firstBoundHeight = 0`, cleared co-signer fields (`0`,
  empty, `0`), both counters retained, and `boundHeight` set to the clearing
  height. A counter overflow fails the action with `ErrGuardMismatch`. Each
  increment costs a paid action, so this check is defensive and is not expected
  to trigger.
* Native bucket indices are never reused, because `totalBucketCount` is
  monotonic. Whenever a native bucket is permanently deleted, by any path
  (guarded `WITHDRAW`, or a legacy `WithdrawStake` or `MigrateStake` on a bucket
  that was cleared earlier), its guard record, including a tombstone, MUST be
  deleted in the same snapshot. A guard query for a deleted bucket returns the
  same empty record as for a bucket that was never guarded (§11).
* The record MUST be written through the same state manager and snapshot as the
  bucket, so that revert and historical reads cover it. On the Erigon backend it
  MUST be registered as a storage object.
* The record is stored in canonical protobuf form: fields in ascending order,
  each present field once, proto3 defaults omitted, minimal varints, and no
  unknown fields. A decoder MUST reject any other stored encoding.

**In-state anchor block-hash ring buffer (`_anchorRing = 13`, EIP-2935 style).**
To ensure validators restored from a state-only snapshot can deterministically
verify `anchorHash` without retaining `MAX_DEADLINE_WINDOW` (`241,920`)
historical block headers on disk, staking state maintains a bounded ring buffer
under key prefix `_anchorRing = 13` (leaving tags `10–12` reserved in
`StakingNamespace`) with capacity `ANCHOR_RING_SIZE = 262,144` (`2^18 >=
MAX_DEADLINE_WINDOW + 1`):

```
key   = _anchorRing || uint32_be(uint32(h % ANCHOR_RING_SIZE))
value = uint64_be(recordedHeight) || blockHash(32)   // fixed 40-byte record
```

At the prologue (`CreatePreStates`) of every block `H >= QSBHeight` (with
`H > 0`), before any action in block `H` executes, the protocol writes
`(recordedHeight = H - 1, blockHash = parentBlockHash)` into slot
`(H - 1) % ANCHOR_RING_SIZE` through the same state manager and snapshot (and as
a registered storage object on Erigon). At steady state the ring occupies at
most `262,144 × 40` bytes (~10.5 MB) and performs one 40-byte state write per
block.

### 5. Action: `BindBucketGuard`

```protobuf
message BindBucketGuard {
  uint64 bucketIndex          = 1;
  uint32 algID                = 2;
  bytes  publicKey            = 3;
  bytes  acceptSig            = 4;  // by publicKey over ACCEPT (IoTeX-PQ-Bucket-Accept-v1, §7)
  // Optional expiring co-signer (Scenario 2; all four MUST be set together or all empty/zero):
  uint32 coSignerAlgID        = 5;  // 0x12
  bytes  coSignerPubKey       = 6;  // 48 bytes, MUST NOT equal publicKey
  uint64 coSignerExpiryHeight = 7;  // blockHeight < coSignerExpiryHeight <= blockHeight + MAX_COSIGNER_TERM_BLOCKS
  bytes  coSignerAcceptSig    = 8;  // by coSignerPubKey over CO_ACCEPT (IoTeX-PQ-Bucket-CoAccept-v1, §7)
}
```

Stateless validation (failure = invalid action):

* `algID = 0x12`; `len(publicKey) = 48`; `len(acceptSig) = 16,224`.
* Optional co-signer fields `5–8` MUST either **all be empty/zero** (Scenario 1:
  `k = 1`, size `<= MAX_BIND_SIZE = 17,000` bytes under `QSBSizeV1`) or **all be
  present** with `coSignerAlgID = 0x12`, `len(coSignerPubKey) = 48`,
  `coSignerPubKey != publicKey`, `coSignerExpiryHeight > 0`, and
  `len(coSignerAcceptSig) = 16,224` (Scenario 2: `k = 2`, size `<=
  MAX_BIND_2SIG_SIZE = 34,000` bytes under `QSBSizeV1`).
* Intrinsic gas (§8).

Execution (deterministic failures = failed receipt, §9.3):

1. Snapshot the state manager.
2. Load the bucket. It must exist (`ErrInvalidBucketIndex`) and be native
   (`ErrGuardScope`).
3. The authenticated outer sender MUST be the bucket owner
   (`ErrUnauthorizedOperator`).
4. §3(b) and §3(c) must hold structurally (`ErrGuardScope`), subject to the
   `IIP-66` scoped exception at `height >= max(QSBHeight, QConGuardHeight)`
   permitting a bucket carrying an active endorsement record to bind a
   `BucketGuard` under the endorser's key so the endorser can register `IIP-66`
   `_endorserConsent`.
5. The guard record must be absent or a tombstone (`ErrGuardScope`).
6. `generation + 1` must not overflow (`ErrGuardMismatch`). If a co-signer is
   present, `coSignerExpiryHeight` MUST satisfy `blockHeight <
   coSignerExpiryHeight <= blockHeight + MAX_COSIGNER_TERM_BLOCKS` (checked
   `uint64` arithmetic; `ErrGuardMismatch` otherwise).
7. Proof of possession (`ErrGuardSignature`):
   * Without co-signer (Scenario 1): verify `acceptSig` over
     `ACCEPT(newGeneration = generation+1, resultingOwner = owner, callHash =
     0^64)` under `ctx = IoTeX-PQ-Bucket-Accept-v1`.
   * With co-signer (Scenario 2): verify `acceptSig` over `ACCEPT(newGeneration
     = generation+1, resultingOwner = owner, callHash = bindCoSignerCommit)`
     under `ctx = IoTeX-PQ-Bucket-Accept-v1`, AND verify `coSignerAcceptSig`
     over `CO_ACCEPT(newGeneration = generation+1, resultingOwner = owner,
     primaryAlgID = algID, primaryPublicKey = publicKey, coSignerAlgID,
     coSignerPubKey, coSignerExpiryHeight, callHash = 0^64)` under `ctx =
     IoTeX-PQ-Bucket-CoAccept-v1` (§7).
   No staking or guard state is written before this step succeeds.
8. Write `{algID, publicKey, generation+1, nonce (unchanged), boundHeight =
   blockHeight, firstBoundHeight = blockHeight, coSignerAlgID, coSignerPubKey,
   coSignerExpiryHeight}`, emit the bind log (§11), and settle.

Binding is never closed (no cutoff). After an ECDSA compromise, an attacker can
bind an unguarded bucket immediately, even while it is still locked by maturity
or withdraw delays; binding confers no recovery entitlement on the previous
ECDSA controller. **Protection requires binding before compromise.**

### 6. Action: `GuardedBucketOp`

```protobuf
message GuardedBucketOp {
  uint64 bucketIndex          = 1;
  uint64 generation           = 2;
  uint64 nonce                = 3;
  uint64 deadline             = 4;   // last valid block height; MUST be > 0 (§9.1)
  uint32 op                   = 5;   // 1..6, 10..12 (plus 7..9 at height >= max(QSBHeight, QConGuardHeight))
  // op-specific (unused fields MUST be empty/zero):
  bytes  recipient            = 6;   // WITHDRAW (op 2): 20-byte address
  bytes  newOwner             = 7;   // TRANSFER (op 3): 20-byte address
  string candidateName        = 8;   // CHANGE_CANDIDATE (op 4)
  bytes  expectedCandidateID  = 9;   // CHANGE_CANDIDATE (op 4): 20-byte candidate identifier
  uint32 duration             = 10;  // RESTAKE (op 5): days
  bool   autoStake            = 11;  // RESTAKE (op 5)
  NewGuard newGuard           = 12;  // TRANSFER (op 3, unless clearGuard) or ROTATE (op 6)
  bool   clearGuard           = 13;  // TRANSFER (op 3) only
  bytes  sig                  = 14;  // current primary guard key over CALL (IoTeX-PQ-Bucket-Call-v1, §7)
  bytes  sponsor              = 15;  // optional: empty, or the only 20-byte address that may submit
  uint64 anchorHeight         = 16;  // height of a recent block in _anchorRing; MUST be > 0
  bytes  anchorHash           = 17;  // hash of block anchorHeight, 32 bytes
  // Scenario 2 co-signer fields (unused fields MUST be empty/zero):
  bytes  coSignerSig          = 18;  // active co-signer over CALL (IoTeX-PQ-Bucket-CoSign-v1, §7)
  uint32 coSignerAlgID        = 19;  // SET_COSIGNER (op 10): 0x12
  bytes  coSignerPubKey       = 20;  // SET_COSIGNER (op 10): 48 bytes (!= current publicKey)
  uint64 coSignerExpiryHeight = 21;  // SET_COSIGNER (op 10) or RENEW_COSIGNER (op 11)
  bytes  coSignerAcceptSig    = 22;  // SET_COSIGNER (op 10): by coSignerPubKey over CO_ACCEPT (IoTeX-PQ-Bucket-CoAccept-v1, §7)
}
message NewGuard { uint32 algID = 1; bytes publicKey = 2; bytes acceptSig = 3; }
```

| `op` | Name | Fork Gate | Operation Preconditions & Effect (reuses existing handler semantics unless noted) |
|---|---|---|---|
| 1 | `UNSTAKE` | `height >= QSBHeight` | As `Unstake`, including the auto-stake, maturity, and endorsement preconditions. Requires `coSignerSig` if co-signer is active |
| 2 | `WITHDRAW` | `height >= QSBHeight` | As `WithdrawStake`, but credits `recipient` rather than the caller. Deletes the bucket and the guard. Requires `coSignerSig` if co-signer is active |
| 3 | `TRANSFER` | `height >= QSBHeight` | As `TransferStake` to `newOwner`. Exactly one of `newGuard` / `clearGuard` MUST be set. `newOwner` MUST differ from the current owner (use `ROTATE` instead). While a co-signer is active, `TRANSFER` with `clearGuard` requires `coSignerSig` (clearing both guard and co-signer), whereas `TRANSFER` with `newGuard` is rejected (`ErrGuardScope`; clear the co-signer first, §6.1) |
| 4 | `CHANGE_CANDIDATE` | `height >= QSBHeight` | As `ChangeCandidate`. `candidateName` MUST resolve, at execution time, to `expectedCandidateID`. Requires `coSignerSig` if co-signer is active |
| 5 | `RESTAKE` | `height >= QSBHeight` | As `Restake` with `duration` and `autoStake`, including the existing duration validation (duration 0 is accepted, as for `Restake`). Requires `coSignerSig` if co-signer is active |
| 6 | `ROTATE` | `height >= QSBHeight` | Replace the primary guard key with `newGuard`. `generation += 1`. Rotating to the same key is permitted; it advances the counters and invalidates outstanding ops. **Allowed ONLY when no co-signer is active** (`ErrGuardScope` while active; §6.1) |
| 7 | `INTENT_TO_REVOKE` | `height >= max(QSBHeight, QConGuardHeight)` | Guarded `CandidateEndorsement(OpIntentToRevoke)` under `IIP-66`. All op-specific fields empty/zero (except `coSignerSig` if co-signer active). Precondition: bucket carries an existing active endorsement record |
| 8 | `REVOKE` | `height >= max(QSBHeight, QConGuardHeight)` | Guarded `CandidateEndorsement(OpRevoke)` under `IIP-66`. All op-specific fields empty/zero (except `coSignerSig` if co-signer active). Precondition: bucket carries an existing endorsement record satisfying `EndorsementWithdrawWaitingBlocks` and `IIP-61` exit checks; atomically clears `IIP-66` `_endorserConsent`, `protectedSelfStakeBuckets`, and `_protectedBucket` |
| 9 | `ENDORSE` | `height >= max(QSBHeight, QConGuardHeight)` | Guarded `CandidateEndorsement(OpEndorse)` under `IIP-66`. All op-specific fields empty/zero (except `coSignerSig` if co-signer active). Precondition: bucket is eligible to establish a new endorsement (not already endorsed and not a candidate-owned self-stake bucket, satisfying existing `OpEndorse` checks) |
| 10 | `SET_COSIGNER` | `height >= QSBHeight` | Attach an expiring co-signer (`coSignerAlgID = 0x12`, `coSignerPubKey != current.publicKey`, `blockHeight < coSignerExpiryHeight <= blockHeight + MAX_COSIGNER_TERM_BLOCKS`, `coSignerAcceptSig` PoP). **Allowed ONLY when no co-signer is currently active** (`coSignerPubKey` empty OR `blockHeight >= coSignerExpiryHeight`; `ErrGuardScope` otherwise). Advances `generation += 1`, `nonce += 1` |
| 11 | `RENEW_COSIGNER` | `height >= QSBHeight` | Extend `coSignerExpiryHeight` while co-signer is active (`current.coSignerExpiryHeight < coSignerExpiryHeight <= blockHeight + MAX_COSIGNER_TERM_BLOCKS`). Requires both `sig` and `coSignerSig`. Rejected (`ErrGuardScope`) if no co-signer is active. Advances `nonce += 1` |
| 12 | `CLEAR_COSIGNER` | `height >= QSBHeight` | Immediately clear active co-signer (`coSignerAlgID = 0`, `coSignerPubKey = empty`, `coSignerExpiryHeight = 0`) by mutual consent. Requires both `sig` and `coSignerSig`. Rejected (`ErrGuardScope`) if no co-signer is active. Advances `generation += 1`, `nonce += 1` |

Fork gating and per-operation preconditions are strictly separate (§9.1–§9.2):
ops `7–9` share the `height >= max(QSBHeight, QConGuardHeight)` fork gate, while
`INTENT_TO_REVOKE` (`7`) and `REVOKE` (`8`) require an existing endorsement and
`ENDORSE` (`9`) establishes an endorsement on an eligible unendorsed guarded
bucket. Unknown `op` values (and ops `7–9` prior to `max(QSBHeight,
QConGuardHeight)`) MUST be rejected in stateless validation. There is no generic
inner-action wrapper.

#### 6.1 Optional Expiring 2-of-2 PQ Co-Signer (Scenario 2)

Scenario 2 adds optional institutional co-custody directly on `BucketGuard` using
pure `SLH-DSA-SHA2-192s` (`0x12`), with zero on-chain unbind/veto machinery and
zero runtime dependency on `IIP-64` or `IIP-67`:

* **Deterministic expiry clock (`BlockCtx.BlockHeight`):** Co-signer authority
  is active iff `len(coSignerPubKey) > 0 && blockHeight < coSignerExpiryHeight`.
  `coSignerExpiryHeight` is checked solely against consensus block height, never
  wall-clock time. Every newly set or renewed expiry MUST satisfy `1 <=
  coSignerExpiryHeight - blockHeight <= MAX_COSIGNER_TERM_BLOCKS`, where
  `MAX_COSIGNER_TERM_BLOCKS = 12,614,400` blocks (365 days at post-Wake
  2.5 seconds/block; e.g., a 90-day term is `3,110,400` blocks and a 180-day
  term is `6,220,800` blocks). `coSignerPubKey` MUST differ from `publicKey`.
* **2-of-2 enforcement while active (`blockHeight < coSignerExpiryHeight`):**
  Every bucket mutation (`UNSTAKE`, `WITHDRAW`, `TRANSFER + clearGuard`,
  `CHANGE_CANDIDATE`, `RESTAKE`, `IIP-66` ops `7–9`, `RENEW_COSIGNER`, and
  `CLEAR_COSIGNER`) requires **both** a valid primary signature `sig` (`ctx =
  IoTeX-PQ-Bucket-Call-v1`) **and** a valid co-signer signature `coSignerSig`
  (`ctx = IoTeX-PQ-Bucket-CoSign-v1`). On a guarded bucket, legacy ECDSA
  `IntentToRevoke` / `Revoke` are always rejected with `ErrBucketGuarded`
  (guarded buckets MUST use `GuardedBucketOp` `op = 7 / 8`, requiring
  `coSignerSig` while active), and any `IIP-66` `ENDORSER_CONSENT` handoff MUST
  be rejected with `ErrGuardScope` while a co-signer is active (§3; clear the
  co-signer jointly via `CLEAR_COSIGNER` or wait for passive expiry first).
  Because both sign the same signature-free `CALL` transcript under distinct
  FIPS 205 contexts, the owner and institution can sign offline in parallel.
  Neither party can unilaterally move funds while the term is active.
* **Passive expiry (`blockHeight >= coSignerExpiryHeight`) & ECDSA Sunset Cover Condition:** When the chain
  reaches `coSignerExpiryHeight`, co-signer authority expires automatically with
  **no** on-chain transaction, cancellation race, or veto window. The bucket
  seamlessly reverts to Scenario 1 (1-of-1 `SLH-DSA` under `publicKey`, never
  downgrading to classical ECDSA), and the owner may operate, rotate, or attach
  a new co-signer unilaterally with `publicKey`. Because **both** the active
  2-of-2 path and the post-expiry unilateral owner fallback are pure `SLH-DSA`
  (zero ECDSA dependency), Scenario 2 inherently satisfies the ECDSA Sunset
  *cover condition* (`IIP-64` §6.3): retiring legacy ECDSA at `PQSunsetHeight`
  cannot allow either party to freeze the other's staked funds. To maintain
  continuous co-custody with a trusted institution, both parties mutually
  co-sign `RENEW_COSIGNER` before `coSignerExpiryHeight`.
* **Strict `<= 2 SLH-DSA signatures` cap (never 3 signatures):** Operations that
  introduce a new primary guard key (`ROTATE` and `TRANSFER + newGuard`, which
  carry `newGuard.acceptSig`) and `SET_COSIGNER` (which carries
  `coSignerAcceptSig`) are **permitted ONLY when no co-signer is currently
  active** (`ErrGuardScope` while active; if a co-signer is active, clear it
  first via `CLEAR_COSIGNER` in a prior transaction, or wait for passive
  expiry). This guarantees **every single action in `IIP-65` carries at most 2
  `SLH-DSA` signatures (`32,448` bytes of signature material)**:

  | Operation | Sigs when co-signer inactive | Sigs when co-signer active | Max inner `QSBSizeV1` | Max Web3 ABI calldata |
  |---|---:|---:|---:|---:|
  | `BindBucketGuard` (Scenario 1 / Scenario 2) | `1` (`acceptSig`) / `2` (`acceptSig` + `coSignerAcceptSig`) | N/A | 16,300 B / 32,580 B | ~16.2 KiB / ~32.2 KiB |
  | `UNSTAKE`, `WITHDRAW`, `TRANSFER + clearGuard`, `CHANGE_CANDIDATE`, `RESTAKE`, `IIP-66` `7–9` | `1` (`sig`) | `2` (`sig` + `coSignerSig`) | 16,380 B / 32,606 B | ~16.3 KiB / ~32.3 KiB |
  | `TRANSFER + newGuard`, `ROTATE` | `2` (`sig` + `newGuard.acceptSig`) | Rejected (`ErrGuardScope`) | 32,646 B | ~32.3 KiB |
  | `SET_COSIGNER` (`op = 10`) | `2` (`sig` + `coSignerAcceptSig`) | Rejected (`ErrGuardScope`) | 32,636 B | ~32.3 KiB |
  | `RENEW_COSIGNER` (`op = 11`), `CLEAR_COSIGNER` (`op = 12`) | Rejected (`ErrGuardScope`) | `2` (`sig` + `coSignerSig`) | 32,582 B | ~32.2 KiB |

  **Inner action size vs. full outer sponsor envelope:** Every 2-signature
  inner action fits strictly inside `MAX_OP_2SIG_SIZE = MAX_BIND_2SIG_SIZE =
  34,000` bytes native (`~32.8 KiB` max Web3 ABI calldata), remaining well
  inside the existing `49,152`-byte (`48 KiB`) execution-data cap under ECDSA
  sponsors (`~33.0 KiB` total). Because PQ sponsors (`ML-DSA-65`,
  `SLH-DSA-192s`, or hybrid) authenticate exclusively via `EIP-8141`
  (`Type 0x06`) rather than the legacy ECDSA envelope, and `Atlantic` does not
  yet ship a `Type 0x06` native staking channel (`IIP-64 §4.1`), PQ-sponsored
  staking relay activates with the subsequent post-`Atlantic` staking-channel
  fork—where `GuardedBucketOp` inside a `Type 0x06` outer envelope (`~38.2 KiB`
  with an `ML-DSA-65` sponsor, `~49.2 KiB` with an `SLH-DSA-192s` sponsor, or
  `~56.4 KiB` with a hybrid `ML-DSA-87 + SLH-DSA-192s` sponsor) fits within
  `IIP-64`'s `48 KiB` per-frame calldata cap and `98,304`-byte (`96 KiB`)
  `Type 0x06` outer transaction cap (with outer signature verification gas
  billed to the `ApprovePayment` **payer**). Inner verification costs `2 ×
  G_VERIFY = 300,000` gas (~3.57 M inner intrinsic gas total, §8).

**Roles.** The authenticated outer transaction **sender** is the **sponsor**
(for `EIP-8141` `Type 0x06` frame transactions where execution sender and gas
payer can differ, `sponsor` binds strictly to `tx.sender`, while gas payment is
settled by the `ApprovePayment` **payer**). It advances its own account nonce
and has no other effect on bucket authority. The guard is the bucket
**authority**. The sponsor may be any account, including the owner. Handlers
MUST receive the guard authorization explicitly, as the grant of §10 scoped to
`(bucketIndex, generation, nonce, op)`. It MUST NOT be implemented as a general
flag that bypasses ownership checks, and every handler MUST act on
`GuardedBucketOp.bucketIndex` only. *(Note: native `G_VERIFY` calibration
MUST be reconciled with `IIP-64 §3.4` pure-Go `SLH-DSA-192s` benchmarks prior
to Mainnet activation.)*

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
predicted before the block exists, so a matching anchor proves that the `CALL`
was signed after `anchorHeight`. A signed op can execute from `anchorHeight` to
its `deadline` height, unless another guarded op advances the nonce first. To
bound that exposure from signing time, `deadline` MUST NOT exceed
`anchorHeight + MAX_DEADLINE_WINDOW` (§8), and the block at `anchorHeight` MUST
have hash `anchorHash` in `_anchorRing` at execution (§9.2). Wallets read the
anchor together with `generation` and `nonce`; an offline signer receives all
three in the signing request. Wallets SHOULD anchor to a recent block and SHOULD
use a much shorter window than the maximum by default (for example, one day =
34,560 blocks at 2.5 seconds/block). `BindBucketGuard` carries no anchor: the
owner submits it directly with its ECDSA key.

**Addresses.** Under `ParamsV1`, `recipient`, `newOwner`, and a non-empty
`sponsor` are 20-byte account addresses, and the zero address is rejected in
stateless validation. The transcript encodes them length-prefixed (§7), so a
later parameter version can admit post-quantum address types without a new
layout. In addition:

* `recipient` (`WITHDRAW`): the account is created if absent, and contract
  addresses are allowed. Withdrawn IOTX leaves the guard's protection; see
  Security Considerations for destination guidance.
* `newOwner` (`TRANSFER`): a contract cannot call the native staking protocol,
  so a contract-owned bucket can be managed only through its guard. A `TRANSFER`
  with `clearGuard` MUST therefore fail (`ErrGuardScope`) if `newOwner` has
  contract code at execution time or is a native protocol address. A `TRANSFER`
  with `newGuard` to such an address is permitted.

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

**What the guard authorizes.** `TRANSFER` and `WITHDRAW` act on the bucket's
execution-time amount, including any deposits and `IIP-59` compounding that
arrived after signing. On a guarded bucket the amount can only grow without a
guard signature, so the signed effect is "the whole bucket".

**Web3 entry.** Both actions MAY also be submitted as Ethereum-format
transactions to the native staking address, one ABI method per action and op.
The ABI form is only an envelope. It MUST decode to the same `BindBucketGuard`
or `GuardedBucketOp` value, and validity, transcripts, and gas are defined over
that decoded value. The methods use standard Solidity ABI encoding; the selector
is the first 4 bytes of Keccak-256 of the signature:

```solidity
// Scenario 1 (1-of-1, unchanged)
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

// Scenario 2 (optional expiring 2-of-2 co-signer)
// 0x09f43289
bindBucketGuardWithCoSigner(uint64 bucketIndex, uint32 algID, bytes publicKey, bytes acceptSig,
    uint32 coSignerAlgID, bytes coSignerPubKey, uint64 coSignerExpiryHeight, bytes coSignerAcceptSig)
// 0xa522eb1e
guardedSetCoSigner(uint64 bucketIndex, uint64 generation, uint64 nonce, uint64 deadline,
    uint64 anchorHeight, bytes32 anchorHash, uint32 coSignerAlgID, bytes coSignerPubKey,
    uint64 coSignerExpiryHeight, bytes coSignerAcceptSig, address sponsor, bytes sig)
// 0x26ef8136
guardedRenewCoSigner(uint64 bucketIndex, uint64 generation, uint64 nonce, uint64 deadline,
    uint64 anchorHeight, bytes32 anchorHash, uint64 coSignerExpiryHeight,
    address sponsor, bytes sig, bytes coSignerSig)
// 0x7ee4a887
guardedClearCoSigner(uint64 bucketIndex, uint64 generation, uint64 nonce, uint64 deadline,
    uint64 anchorHeight, bytes32 anchorHash, address sponsor, bytes sig, bytes coSignerSig)
// 0x7fbc8122
guardedCoSignedUnstake(uint64 bucketIndex, uint64 generation, uint64 nonce, uint64 deadline,
    uint64 anchorHeight, bytes32 anchorHash, address sponsor, bytes sig, bytes coSignerSig)
// 0x3a2c8bbb
guardedCoSignedWithdraw(uint64 bucketIndex, uint64 generation, uint64 nonce, uint64 deadline,
    uint64 anchorHeight, bytes32 anchorHash, address recipient, address sponsor,
    bytes sig, bytes coSignerSig)
// 0xfee72153
guardedCoSignedTransferClear(uint64 bucketIndex, uint64 generation, uint64 nonce, uint64 deadline,
    uint64 anchorHeight, bytes32 anchorHash, address newOwner, address sponsor,
    bytes sig, bytes coSignerSig)
// 0xd15609f0
guardedCoSignedChangeCandidate(uint64 bucketIndex, uint64 generation, uint64 nonce, uint64 deadline,
    uint64 anchorHeight, bytes32 anchorHash, string candidateName, address expectedCandidateID,
    address sponsor, bytes sig, bytes coSignerSig)
// 0xc599f61f
guardedCoSignedRestake(uint64 bucketIndex, uint64 generation, uint64 nonce, uint64 deadline,
    uint64 anchorHeight, bytes32 anchorHash, uint32 duration, bool autoStake,
    address sponsor, bytes sig, bytes coSignerSig)
```

The op is given by the method. `anchorHash` is the 32-byte block hash. A
`sponsor` of the zero address decodes to an empty `bytes` field; a non-empty
`sponsor` cannot be the zero address, so the mapping is unambiguous. `newGuard`
is absent when `newAlgID`, `newPublicKey`, and `newAcceptSig` are all empty, and
present otherwise; a present but empty `newGuard`, which fails the per-op field
rules anyway, cannot be expressed in this form.

### 7. Signed transcripts

Domain separation uses the FIPS 205 context string. Each message type and layout
version has its own context, following the `IIP-64` naming convention
(`IoTeX-PQ-<Purpose>-vN`):

| Message | Signed by | `ctx` (ASCII) |
|---|---|---|
| `CALL` | current primary guard key (`publicKey`) | `IoTeX-PQ-Bucket-Call-v1` (23 bytes) |
| `ACCEPT` | incoming primary guard key (`publicKey` / `newGuard.publicKey`) | `IoTeX-PQ-Bucket-Accept-v1` (25 bytes) |
| `COSIGN` | active co-signer key (`coSignerPubKey`) over `CALL` bytes | `IoTeX-PQ-Bucket-CoSign-v1` (25 bytes) |
| `CO_ACCEPT` | incoming co-signer key (`coSignerPubKey`) | `IoTeX-PQ-Bucket-CoAccept-v1` (27 bytes) |

FIPS 205 prepends `0x00 || uint8(len(ctx)) || ctx` to the signed message, so the
contexts are length-delimited and no context can be a prefix of another. The
transcripts below carry no further domain tag. Any change to a transcript layout
MUST change the `-vN` suffix of its context.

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
hash, `block.GenesisHash()` in iotex-core. It equals `genesis.Genesis.Hash()`: a
Blake2b-256 over a fixed subset of the genesis configuration (timestamp, gas
limits, block interval, delegate counts, initial balances, genesis delegates,
poll and rewarding parameters). Hardfork heights are not part of it, so it does
not change at upgrades. Wallets cannot recompute it from public data. They read
it from a node, as the parent hash of block 1 or as
`eth_getBlockByNumber(0).hash`, or use the published values:

| Network | Native `chainID` (`uint32`) | EVM `chainId` (`uint64`) | `genesisHash` | `qsbDomain` |
|---|---|---|---|---|
| Mainnet | `1` (`0x00000001`) | `4689` (`0x0000000000001251`) | `b337983730981c2d50f114eed5da9dd20b83c8c5e130beefdb3001dc858cfe8b` | `49d87941a7e817ba842f0f3ec9252840a56d0d090ec50f1d6938fc8a82bed871` |
| Testnet (Canary) | `2` (`0x00000002`) | `4690` (`0x0000000000001252`) | `5e31a9f95ca4de82bd6f5ed9b465c6474bba27f1c5d31747393a555ce1f41607` | `5f917f80a9bc0a0ed98df4b02f74ebe111f8289f4e467a92e48fb3a2ae9f997d` |
| BunkerNet | `3` (`0x00000003`) | `4691` (`0x0000000000001253`) | `<BUNKERNET_GENESIS_HASH>` (pinned canonical block-0 header hash at BunkerNet cutover) | `SHA-256("IoTeX-PQ-Bucket-Domain-v1" \|\| 0x00000003 \|\| bytes32(BUNKERNET_GENESIS_HASH))` |

`BUNKERNET_GENESIS_HASH` MUST be the pinned canonical block-0 header hash for
that deployment, not a caller input; native `qsbDomain` MUST NOT substitute EVM
ChainID `4691`.

*Network roles (see `IIP-63`):* **IoTeX Mainnet** (`1` / `4689`) is the
production Layer-1. **IoTeX Testnet** (`2` / `4690`) is IoTeX's release
rehearsal **Canary Testnet** mirroring Mainnet for release-candidate soaking and
upgrade parity. **BunkerNet** (`3` / `4691`) is an independent experimental PQAI
testnet using valueless test units; Mainnet does not depend on BunkerNet to
operate.

`qsbDomain` is a constant per network. Implementations MUST NOT derive the
replay domain from the numeric chain ID alone. A network started from a copy of
IoTeX state with a new genesis, or a private network reusing chain ID 1 or 2,
therefore has a different domain, provided its genesis differs in one of the
hashed fields. A chain that forks away from IoTeX after `QSBHeight` shares both
values and MUST change its native chain ID, as with EIP-155 on Ethereum.

```
CALL      = qsbDomain(32) || uint64 bucketIndex || owner(20)
          || uint64 generation || uint64 nonce || uint64 deadline
          || uint64 anchorHeight || anchorHash(32) || uint32 op
          || bytes(recipient) || bytes(newOwner)
          || bytes(candidateName) || bytes(expectedCandidateID)
          || uint32 duration || uint8 autoStake
          || uint8 hasNewGuard || [uint32 algID || bytes(publicKey)]                        // iff hasNewGuard == 0x01
          || uint8 clearGuard || bytes(sponsor)
          || [uint32 coSignerAlgID || bytes(coSignerPubKey) || uint64 coSignerExpiryHeight] // iff op == 10 (SET_COSIGNER)
          || [uint64 coSignerExpiryHeight]                                                  // iff op == 11 (RENEW_COSIGNER)

ACCEPT    = qsbDomain(32) || uint64 bucketIndex
          || uint64 newGeneration || resultingOwner(20)
          || uint32 algID || bytes(publicKey) || callHash(64)

CO_ACCEPT = qsbDomain(32) || uint64 bucketIndex
          || uint64 newGeneration || resultingOwner(20)
          || uint32 primaryAlgID || bytes(primaryPublicKey)
          || uint32 coSignerAlgID || bytes(coSignerPubKey)
          || uint64 coSignerExpiryHeight || callHash(64)
```

* `CALL` is signed by the current primary guard key under
  `IoTeX-PQ-Bucket-Call-v1`. For ops `1–9` and `12`, no trailing co-signer
  parameter bytes are appended, keeping `CALL` **byte-for-byte identical** to
  Scenario 1. Because `op` precedes the conditional trailing fields, `CALL` is
  unambiguously prefix-free. `owner` is the bucket owner at execution time.
  `anchorHash` is the raw 32-byte block hash, without a length prefix.
* `COSIGN` is signed by the active co-signer key (`coSignerPubKey`) over the
  exact `CALL` bytes above under the distinct context
  `IoTeX-PQ-Bucket-CoSign-v1`. Because `CALL` contains neither `sig` nor
  `coSignerSig`, the primary key and co-signer can sign in parallel.
* `ACCEPT` is signed by the incoming primary guard key under
  `IoTeX-PQ-Bucket-Accept-v1`:
  * `BIND` without co-signer (Scenario 1): `newGeneration = generation+1`,
    `resultingOwner = owner`, and `callHash` = 64 zero bytes (`0^64`).
  * `BIND` with co-signer (Scenario 2): `newGeneration = generation+1`,
    `resultingOwner = owner`, and
    `callHash = bindCoSignerCommit = SHA-512("IoTeX-PQ-Bucket-BindCoSigner-v1" || uint32 coSignerAlgID || bytes(coSignerPubKey) || uint64 coSignerExpiryHeight)`
    (64 bytes), committing the primary key to the exact co-signer and expiry
    height at bind time.
  * `ROTATE`: `newGeneration = generation+1`, `resultingOwner = owner`, and
    `callHash = SHA-512(CALL)`.
  * `TRANSFER` with `newGuard`: `newGeneration = generation+1`,
    `resultingOwner = newOwner`, and `callHash = SHA-512(CALL)`.
* `CO_ACCEPT` is signed by the incoming co-signer key (`coSignerPubKey`) under
  `IoTeX-PQ-Bucket-CoAccept-v1`:
  * `BIND` with co-signer: `newGeneration = generation+1`, `resultingOwner =
    owner`, `primaryAlgID = algID`, `primaryPublicKey = publicKey`, and
    `callHash` = 64 zero bytes (`0^64`).
  * `SET_COSIGNER` (`op = 10`): `newGeneration = generation+1`,
    `resultingOwner = owner`, `primaryAlgID = current.algID`,
    `primaryPublicKey = current.publicKey`, and `callHash = SHA-512(CALL)`.
* `SHA-512(CALL)` is taken over the transcript bytes above (which contain no
  signature), so there is no circular dependency: the incoming key sees the
  complete operation before it accepts.
* Any operation that installs a new key (`ROTATE`, `TRANSFER + newGuard`,
  `SET_COSIGNER`, or `BindBucketGuard` with co-signer) or executes under an
  active co-signer therefore carries exactly **two** `SLH-DSA` signatures (never
  three, §6.1).
* `ACCEPT` and `CO_ACCEPT` are the incoming key's consent to **this exact
  operation**. An `ACCEPT` or `CO_ACCEPT` produced for one `CALL` cannot be
  combined with any other call.

What each bound field rules out (non-normative):

| Field | Prevents |
|---|---|
| context (`-Call-v1` / `-Accept-v1` / `-CoSign-v1` / `-CoAccept-v1`) | Mixing primary and co-signer roles, using a CALL as an ACCEPT/CO_ACCEPT, or replaying a signature from another IIP-64 / IIP-66 domain |
| `qsbDomain` | Replay between mainnet, testnet, BunkerNet, private networks, and networks started from copied state |
| `sponsor` | Front-running by another submitter when the sponsor is bound |
| `callHash` / `bindCoSignerCommit` | Reusing one ACCEPT/CO_ACCEPT with a different CALL, or tampering with co-signer parameters on BIND |
| `bucketIndex` | Replay on another bucket guarded by the same key |
| `owner` / `resultingOwner` | Execution after the owner changed in a way the signer did not approve |
| `generation` | Replay after a rotation, a transfer with a new guard, a co-signer attach/clear, or a clear and rebind |
| `nonce` | Replay of an executed op under the same key |
| `deadline` | Execution of a stale op; at most `MAX_DEADLINE_WINDOW` after `anchorHeight` |
| `anchorHeight`, `anchorHash` | Execution of an op signed long ago: the op cannot predate the anchor block, and its lifetime counts from that block, not from execution |
| `op` and op fields | Using an authorization for one operation as another |
| `expectedCandidateID` | A candidate name that was re-registered by someone else after signing |
| `algID`, `publicKey` of `newGuard` | Swapping the incoming primary key after the current guard signed |
| `coSignerAlgID`, `coSignerPubKey`, `coSignerExpiryHeight` | Tampering with the co-signer key or expiration block height in flight on `BIND`, `SET_COSIGNER`, or `RENEW_COSIGNER` |

### 8. Parameters, encoding, size, and gas

Consensus parameters are grouped into a versioned set. This IIP defines
`ParamsV1`, activated at `QSBHeight`. A change to any value (gas recalibration,
a new algorithm, a size limit) is a new version activated at a new hard fork, so
that historical blocks always replay under the parameters they were produced
with. All block-count conversions below use IoTeX's post-Wake **2.5-second block
interval** (`34,560 blocks/day`, `1,440 blocks/epoch`).

| Parameter | `ParamsV1` value | Notes |
|---|---|---|
| Accepted algorithms | `{0x0012}` | §2 (`SLH-DSA-SHA2-192s`, primary guard and optional co-signer) |
| `MAX_BIND_SIZE` | 17,000 bytes | `BindBucketGuard` without co-signer (1 SLH-DSA sig) |
| `MAX_BIND_2SIG_SIZE` | 34,000 bytes | `BindBucketGuard` with co-signer (2 SLH-DSA sigs; worst-case 32,580 B) |
| `MAX_OP_SIZE` | 17,000 bytes | `GuardedBucketOp` with 1 SLH-DSA sig (`sig` only) |
| `MAX_OP_2SIG_SIZE` | 34,000 bytes | `GuardedBucketOp` with 2 SLH-DSA sigs (`newGuard`, `SET_COSIGNER`, or `coSignerSig`; worst-case 32,646 B native / ~32.8 KiB ABI inner payload; see outer envelope sizing below) |
| `G_BASE` | 10,000 | |
| `G_BYTE` | 100 per byte | Equal to the existing staking payload price |
| `G_VERIFY` | 150,000 per verification | From full-handler benchmarks on native linux/amd64 (below); `k ∈ {1, 2}` strictly (`2 × G_VERIFY = 300,000` gas max) |
| `MAX_DEADLINE_WINDOW` | 241,920 blocks | Counted from `anchorHeight`. Exactly 7 days (168 epochs) at 2.5 seconds/block (`34,560 blocks/day`, `1,440 blocks/epoch`) |
| `MAX_COSIGNER_TERM_BLOCKS` | 12,614,400 blocks | Maximum co-signer term from `blockHeight`: 365 days (8,760 epochs) at 2.5 s/block (e.g. 90d = `3,110,400`, 180d = `6,220,800` blocks) |
| `ANCHOR_RING_SIZE` | 262,144 slots | `2^18 >= MAX_DEADLINE_WINDOW + 1` (~7.58 days at 2.5 s/block); in-state block-hash ring buffer `_anchorRing = 13` (§4, §9.2) |

* **Size (`QSBSizeV1`).** Validity and pricing are defined over the **decoded**
  `BindBucketGuard` / `GuardedBucketOp` value, not over received bytes (decoders
  upstream of staking, such as API, gossip, and block deserialization, see only
  decoded messages). `size` is computed from the semantic fields by the formula
  below, not by a protobuf serializer, so it does not depend on any protobuf
  runtime. The tag length follows the protobuf wire format: every field of
  `BindBucketGuard` (1–8) and `NewGuard` (1–3), and fields 1–15 of
  `GuardedBucketOp`, take a 1-byte tag, while fields 16–22 of `GuardedBucketOp`
  (`anchorHeight`, `anchorHash`, `coSignerSig`, `coSignerAlgID`,
  `coSignerPubKey`, `coSignerExpiryHeight`, `coSignerAcceptSig`) take a 2-byte
  tag. Not every field number is ≤ 15, so a constant 1-byte tag is wrong for
  `GuardedBucketOp`.

  ```
  size(m)  = Σ over present fields f of m:  tlen(f) + payload(f)
  tlen(f)  = 1                             for field numbers 1–15
           = 2                             for field numbers 16–2047 (fields 16–22 of GuardedBucketOp)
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
  vectors MUST cover each field, including the 2-byte tags of fields 16–22, and
  the empty-`newGuard` case. The anchor adds `37 + len(varint(anchorHeight))`
  bytes to every `GuardedBucketOp` (a 2-byte tag and the varint for
  `anchorHeight`; a 2-byte tag, a 1-byte length, and 32 bytes for
  `anchorHash`). That is 41 bytes, or 4,100 gas at `G_BYTE`, for `2^21 ≤
  anchorHeight < 2^28`, which covers mainnet heights.
* **Limits and full-envelope sizing:** Inner action limits are checked in
  stateless validation (`MAX_BIND_SIZE` / `MAX_OP_SIZE` = `17,000` B for
  `k = 1`; `MAX_BIND_2SIG_SIZE` / `MAX_OP_2SIG_SIZE` = `34,000` B for `k = 2`).
  Because `k` never exceeds 2 (§6.1), every inner action fits within `34,000`
  bytes native (`~32.8 KiB` Web3 ABI calldata), remaining comfortably inside
  the existing `49,152`-byte (`48 KiB`) execution-data cap under ECDSA
  sponsors. `Type 0x06` outer transport for staking operations (required for
  `ML-DSA-65`, `SLH-DSA-192s`, and hybrid PQ sponsors) is deferred to a later
  post-`Atlantic` staking-channel fork (`IIP-64 §4.1`); once enabled, full
  outer `IIP-64` `EIP-8141` (`Type 0x06`) PQ-relayed envelopes (`~38.2 KiB`
  with an `ML-DSA-65` sender, `~49.2 KiB` with an `SLH-DSA-192s` sender, and
  `~56.4 KiB` with a hybrid `ML-DSA-87 + SLH-DSA-192s` sender) fit inside
  `IIP-64`'s `48 KiB` per-frame calldata cap and `98,304`-byte (`96 KiB`)
  `Type 0x06` outer transaction cap, with outer signature verification gas
  billed to the `ApprovePayment` **payer** (which may differ from `tx.sender` /
  `sponsor`; §6.1).
* **Intrinsic gas:** `G_BASE + G_BYTE·size + k·G_VERIFY`, where `k ∈ {1, 2}` is
  the number of inner `SLH-DSA` verifications the action carries (`k = 1` for
  single-sig bind or op; `k = 2` when carrying `newGuard`, `coSignerAcceptSig`,
  or `coSignerSig`). A 1-sig bind or op of about 16.3 KB costs about 1.79 M gas;
  a 2-sig bind or op of about 32.6 KB costs about 3.57 M gas (`2 × G_VERIFY =
  300,000` verification gas). At the 1 Qev (10^12 Rau) minimum gas price, that
  is about 1.79 IOTX and 3.57 IOTX (when `EIP-8141` `Type 0x06` staking
  transport is later activated, outer PQ verification gas is billed
  additionally to the `ApprovePayment` **payer**). Exact
  size and gas vectors are in `assets/iip-qsb/vectors/` (see Test Cases). The
  usual envelope rules (gas price, limit) apply unchanged.
* **Why `G_BYTE` equals the staking payload price.** A `GuardedBucketOp` whose
  signature fails is still includable and charged (§9.3), so its bytes are paid
  data on chain. Pricing them below other payloads would make this action the
  cheapest way to store arbitrary data. Bucket operations are rare, so the cost
  to honest users is small.
* **`G_VERIFY = 150,000`.** It is set from benchmarks of the full handler in the
  reference implementation: blocks filled to the 25 M gas limit with guarded
  actions go through the action pool and execution on the state database
  (decoding, state reads, verification, state writes, snapshot and revert,
  receipts), and the time per action is taken over an empty block. Median of
  five blocks per action:

  | Platform | 1 verification (UNSTAKE) | 2 verifications (ROTATE) |
  |---|---:|---:|
  | linux/amd64, AMD Ryzen 5 3600, SHA extensions | 0.70 ms | 1.21 ms |
  | linux/amd64, AMD Ryzen 5 3600, SHA extensions off | 1.29 ms | 2.53 ms |
  | linux/amd64, AMD EPYC 9V74 (4 vCPU), SHA extensions | 0.73 ms | 1.48 ms |
  | linux/arm64, Arm Neoverse-N2 (4 vCPU) | 0.65 ms | 1.11 ms |
  | darwin/arm64, Apple M1 Pro | 0.43 ms | 0.73 ms |

  An action whose signature fails, either a `CALL` signature over another
  message or an `ACCEPT` for another `CALL`, costs the same as a valid one. The
  slowest configuration measured, without SHA extensions as on Intel server
  processors before Ice Lake, costs about 77,000 gas per verification at the
  ≈16.7 ns/gas (~60 Mgas/s) execution budget assumed by current Ethereum
  repricing work. `G_VERIFY` keeps a 2× margin over it. linux/arm64 is faster
  than linux/amd64 on the machines measured. The earlier provisional value of
  30,000 came from a single primitive measurement on Apple M3 Pro (0.233 ms).
  The benchmarks, platforms, and raw results are in `assets/iip-qsb/bench/`. Any
  change MUST be made by amending this IIP and its vectors. Validators MUST run
  native binaries; an emulated build (for example, Rosetta 2) measured about 8×
  slower.
* **No per-block verification cap.** The block gas limit is the per-block bound
  on verification work and QSB data. At the current 25 M block gas limit, a
  block holds 13 guarded actions of 16 KB: under 20 ms of execution on the
  slowest platform measured, and 0.25 MB of QSB data, far below the 2.5-second
  block interval and the default p2p `MaxMessageSize` (12 MB). Gas overpays
  verification: a single-verification action costs about 1.79 M gas for work
  worth about 77,000 gas there, so even a 10× higher block gas limit keeps
  execution under a tenth of the block interval. A separate block-validity rule
  would have to be enforced identically when packing a block, when executing a
  single action, and when validating a block, and a packing path that missed it
  would let honest proposers produce invalid blocks. This IIP therefore defines
  no such rule. `G_VERIFY` MUST be re-evaluated whenever the block gas limit is
  raised. Verification is the main cryptographic cost, not the only one;
  propagation, mempool memory, and state growth are bounded by the same size
  limits and by `G_BYTE`.

### 9. `GuardedBucketOp` validation, execution, and failure semantics

#### 9.1 Stateless validation (failure = invalid action, not includable)

Size (§8, `QSBSizeV1`, checking `MAX_OP_SIZE` for `k = 1` or `MAX_OP_2SIG_SIZE`
for `k = 2`); valid UTF-8 in `candidateName`; known `op` (`1–6, 10–12` prior to
`max(QSBHeight, QConGuardHeight)`, `1–12` from `max(QSBHeight,
QConGuardHeight)`); per-op field rules (required fields present, all others at
default):

* `op = 1, 2, 4, 5, 7, 8, 9` and `op = 3` (`TRANSFER` with `clearGuard`):
  `coSignerSig` MUST be either empty (`k = 1`) or `16,224` bytes (`k = 2`);
  fields `19–22` MUST be empty/zero.
* `op = 3` (`TRANSFER` with `newGuard`) and `op = 6` (`ROTATE`): `newGuard`
  present (`k = 2`); `coSignerSig` and fields `19–22` MUST be empty/zero.
* `op = 10` (`SET_COSIGNER`): `coSignerAlgID = 0x12`, `len(coSignerPubKey) =
  48`, `coSignerExpiryHeight > 0`, `len(coSignerAcceptSig) = 16,224` (`k = 2`);
  `coSignerSig` and fields `6–13` MUST be empty/zero.
* `op = 11` (`RENEW_COSIGNER`): `coSignerExpiryHeight > 0`, `len(coSignerSig) =
  16,224` (`k = 2`); fields `6–13`, `19`, `20`, `22` MUST be empty/zero.
* `op = 12` (`CLEAR_COSIGNER`): `len(coSignerSig) = 16,224` (`k = 2`); fields
  `6–13` and `19–22` MUST be empty/zero.

Fixed lengths (20-byte addresses, 48-byte keys, 16,224-byte signatures, 32-byte
`anchorHash`, `newGuard.algID = 0x12`); no zero address in `recipient`,
`newOwner`, or `sponsor`; `deadline > 0`; `anchorHeight > 0`; `anchorHeight ≤
deadline`; `deadline − anchorHeight ≤ MAX_DEADLINE_WINDOW`; existing staking
sanity checks for the op (e.g. restake duration bound, candidate-name format);
intrinsic gas (`k ∈ {1, 2}`).

#### 9.2 Execution

1. Snapshot the state manager before any guard or staking write.
2. Load the bucket (`ErrInvalidBucketIndex` if absent) and require it native and
   guarded (`ErrBucketNotGuarded`).
3. If `sponsor` is non-empty, require the outer sender to equal it
   (`ErrUnauthorizedOperator`).
4. Require, each with `ErrGuardMismatch`:
   * `generation` and `nonce` equal to the stored values, and counters that will
     not overflow;
   * `max(1, QSBHeight) - 1 ≤ anchorHeight < blockHeight ≤ deadline`
     (equivalently `anchorHeight + 1 ≥ QSBHeight` since §9.1 enforces
     `anchorHeight > 0`, avoiding `uint64` underflow when `QSBHeight == 0`);
   * `deadline ≤ anchorHeight + MAX_DEADLINE_WINDOW`;
   * the in-state anchor ring entry `_anchorRing[anchorHeight % ANCHOR_RING_SIZE]`
     exists, has `recordedHeight == anchorHeight`, and has `recordedHash ==
     anchorHash`.

   The heights are compared first, and the `_anchorRing` state slot is read only
   when they pass. The block being executed (`blockHeight`) has not yet been
   written to `_anchorRing`, and heights prior to `max(1, QSBHeight) - 1` precede
   ring initialization, so `anchorHeight == blockHeight` and `anchorHeight <
   max(1, QSBHeight) - 1` deterministically return `ErrGuardMismatch`. Likewise,
   an absent ring slot (`ErrStateNotExist`) or a slot overwritten by a later
   block (`recordedHeight != anchorHeight`) deterministically returns
   `ErrGuardMismatch`; only an underlying state-database corruption/IO failure
   (other than `ErrStateNotExist`) is fatal (§9.3). Because `_anchorRing` is
   part of canonical protocol state (§4), **validators restored from a
   state-only snapshot require zero historical block headers on disk** and never
   halt or diverge when executing `GuardedBucketOp`.
5. Op-specific state preconditions, with the existing handlers' receipt
   statuses, in this order:
   * `UNSTAKE` (`op = 1`): the bucket's candidate exists
     (`ErrCandidateNotExist`); the bucket is not unstaked and `autoStake` is off
     (`ErrInvalidBucketType`); the staked duration has elapsed
     (`ErrUnstakeBeforeMaturity`); the bucket is not endorsed
     (`ErrInvalidBucketType`); a self-stake bucket may exit
     (`ErrUnstakeBeforeMaturity`).
   * `WITHDRAW` (`op = 2`): the bucket is unstaked (`ErrWithdrawBeforeUnstake`);
     the withdrawal waiting period has elapsed (`ErrWithdrawBeforeMaturity`);
     the bucket pool covers the amount (`ErrWriteAccount`).
   * `TRANSFER` (`op = 3`): if `newGuard` is present, require
     `!isCoSignerActive(guard, blockHeight)` (`ErrGuardScope`); the `newOwner`
     rules of §6, each with `ErrGuardScope`: `newOwner` differs from the current
     owner; then, with `clearGuard`, `newOwner` is not a native protocol address
     and has no contract code.
   * `CHANGE_CANDIDATE` (`op = 4`): `candidateName` resolves to a candidate
     (`ErrCandidateNotExist`); its identifier equals `expectedCandidateID`
     (`ErrCandidateMismatch`); the bucket's current candidate exists
     (`ErrCandidateNotExist`); the bucket is not unstaked
     (`ErrInvalidBucketType`); the new candidate differs from the current one
     (`ErrCandidateAlreadyExist`).
   * `RESTAKE` (`op = 5`): the bucket's candidate exists
     (`ErrCandidateNotExist`); the bucket is not unstaked
     (`ErrInvalidBucketType`); if the duration is reduced, `autoStake` is off
     (`ErrInvalidBucketType`) and the staked duration has elapsed
     (`ErrReduceDurationBeforeMaturity`).
   * `ROTATE` (`op = 6`): require `!isCoSignerActive(guard, blockHeight)`
     (`ErrGuardScope`).
   * `INTENT_TO_REVOKE` (`op = 7`), `REVOKE` (`op = 8`), `ENDORSE` (`op = 9`)
     — **fork gate vs. per-op preconditions**:
     * *Fork gate (common to ops `7–9`):* disabled prior to `max(QSBHeight,
       QConGuardHeight)` (rejected in §9.1 stateless validation, or with
       `ErrGuardScope` if reached).
     * *`INTENT_TO_REVOKE` (`op = 7`):* requires an existing active endorsement
       record on the bucket (reusing `CandidateEndorsement(OpIntentToRevoke)`
       preconditions).
     * *`REVOKE` (`op = 8`):* requires an existing endorsement record on the
       bucket satisfying `EndorsementWithdrawWaitingBlocks` and `IIP-61` exit
       preconditions (reusing `CandidateEndorsement(OpRevoke)` preconditions).
     * *`ENDORSE` (`op = 9`):* requires the bucket to be eligible to establish a
       new endorsement (reusing `CandidateEndorsement(OpEndorse)` preconditions:
       the bucket MUST NOT already have an endorsement record and MUST NOT be a
       candidate-owned self-stake bucket, and must satisfy existing duration /
       amount checks), enabling a guarded bucket to endorse its candidate and
       register `IIP-66` `_endorserConsent`.
   * `SET_COSIGNER` (`op = 10`): require `!isCoSignerActive(guard, blockHeight)`
     (`ErrGuardScope`); `coSignerPubKey != guard.publicKey` (`ErrGuardScope`);
     `blockHeight < coSignerExpiryHeight <= blockHeight +
     MAX_COSIGNER_TERM_BLOCKS` (checked `uint64` arithmetic; `ErrGuardMismatch`).
   * `RENEW_COSIGNER` (`op = 11`): require `isCoSignerActive(guard,
     blockHeight)` (`ErrGuardScope`); `guard.coSignerExpiryHeight <
     coSignerExpiryHeight <= blockHeight + MAX_COSIGNER_TERM_BLOCKS` (checked
     `uint64` arithmetic; `ErrGuardMismatch`).
   * `CLEAR_COSIGNER` (`op = 12`): require `isCoSignerActive(guard,
     blockHeight)` (`ErrGuardScope`).

   **Co-signer signature presence check:** If `!isCoSignerActive(guard,
   blockHeight)` and `len(coSignerSig) > 0`, fail deterministically with
   `ErrGuardScope` (preventing spurious co-signer signatures on 1-of-1 or
   passively expired buckets). If `isCoSignerActive(guard, blockHeight)` and
   `len(coSignerSig) == 0`, fail deterministically with `ErrGuardSignature` in
   step 6.

   Then the vote updates of the existing handler, with its statuses. Prior to
   `max(QSBHeight, QConGuardHeight)`, the scope rules of §3 keep a guarded
   bucket from being endorsed or a self-stake bucket, so the endorsement and
   self-stake checks cannot fail there and an implementation MAY omit them; from
   `max(QSBHeight, QConGuardHeight)`, implementations MUST retain the
   endorsement check on `UNSTAKE` because third-party endorsed buckets may carry
   a `BucketGuard` under §3(c) / `IIP-66`.
6. Signature verification (`ErrGuardSignature`, strictly `k ∈ {1, 2}`
   verifications, before any state write):
   * Always verify `sig` by `guard.publicKey` over `CALL`
     (`IoTeX-PQ-Bucket-Call-v1`).
   * If `isCoSignerActive(guard, blockHeight)`: verify `coSignerSig` by
     `guard.coSignerPubKey` over `CALL` (`IoTeX-PQ-Bucket-CoSign-v1`).
   * Else if `newGuard` is present (`ROTATE` or `TRANSFER + newGuard`): verify
     `newGuard.acceptSig` by `newGuard.publicKey` over `ACCEPT`
     (`IoTeX-PQ-Bucket-Accept-v1`).
   * Else if `op == 10` (`SET_COSIGNER`): verify `coSignerAcceptSig` by
     `coSignerPubKey` over `CO_ACCEPT` (`IoTeX-PQ-Bucket-CoAccept-v1`).
7. Apply the transition (§9.4) through the guarded mutation layer of §10.
8. Emit success logs (§11); settle.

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

*Figure 4. Signing and submission are separate. The node evaluates the steps in
this order, and the order decides the receipt status.*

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
  precedence over legacy receipt wrappers: existing helpers that wrap any read
  or write error as a `ReceiptError` (e.g. `fetchBucket`, `fetchCaller`, the
  bucket-pool credit in withdraw) MUST, when called on behalf of these actions,
  distinguish `ErrStateNotExist`-type deterministic outcomes (which keep their
  statuses) from all other storage errors (which are fatal). Any change to
  legacy actions' classification is out of scope and MUST remain fork-gated if
  made.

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
    Guarded --> Guarded: UNSTAKE, CHANGE_CANDIDATE, RESTAKE (and IIP-66 ops 7–9), nonce + 1
    Guarded --> Guarded: ROTATE or TRANSFER with newGuard, new key, generation + 1, nonce + 1
    Guarded --> Tombstone: TRANSFER with clearGuard, generation + 1, nonce + 1
    Tombstone --> Guarded: BIND, generation + 1
    Guarded --> Deleted: WITHDRAW to the signed recipient
    Tombstone --> Deleted: legacy WithdrawStake or MigrateStake
    Unguarded --> Deleted: legacy WithdrawStake or MigrateStake
    Deleted --> [*]
```

*Figure 5. Counters never decrease while the bucket exists, so a signature from
an earlier key or an earlier binding can never execute again. Only a guard
signature leads out of the Guarded state.*

| op | Bucket effect | Guard record after |
|---|---|---|
| `UNSTAKE` (1) / `CHANGE_CANDIDATE` (4) / `RESTAKE` (5) | existing handler effect | `nonce+1`; `firstBoundHeight` preserved; active co-signer preserved (any expired co-signer fields cleared to zero/empty) |
| `WITHDRAW` (2) | bucket deleted, amount credited to `recipient` | **deleted** (log reports consumed `nonce` and resulting `nonce+1`) |
| `TRANSFER` (3) + `newGuard` (co-signer inactive only) | owner := `newOwner` | key := new; `generation+1`; `nonce+1`; `boundHeight` := height; **`firstBoundHeight` preserved**; co-signer fields cleared |
| `TRANSFER` (3) + `clearGuard` | owner := `newOwner` | tombstone (`algID 0`, empty key, **`firstBoundHeight` := `0`**, co-signer fields cleared); `generation+1`; `nonce+1`; `boundHeight` := height |
| `ROTATE` (6) (co-signer inactive only) | none | key := new; `generation+1`; `nonce+1`; `boundHeight` := height; **`firstBoundHeight` preserved**; co-signer fields cleared |
| `INTENT_TO_REVOKE` (7) / `REVOKE` (8) / `ENDORSE` (9) | at `height >= max(QSBHeight, QConGuardHeight)`: existing `CandidateEndorsement` effect (`REVOKE` atomically clears `IIP-66` `_endorserConsent`, `protectedSelfStakeBuckets`, and `_protectedBucket`) | `nonce+1`; `firstBoundHeight` preserved; active co-signer preserved (expired co-signer cleared) |
| `SET_COSIGNER` (10) (co-signer inactive only) | none | `coSignerAlgID`, `coSignerPubKey`, `coSignerExpiryHeight` set; `generation+1`; `nonce+1`; `boundHeight` := height; **`firstBoundHeight` preserved** |
| `RENEW_COSIGNER` (11) (co-signer active only) | none | `coSignerExpiryHeight` updated; `nonce+1`; `generation`, `boundHeight`, `firstBoundHeight` unchanged |
| `CLEAR_COSIGNER` (12) (co-signer active only) | none | `coSignerAlgID = 0`, `coSignerPubKey = empty`, `coSignerExpiryHeight = 0`; `generation+1`; `nonce+1`; `boundHeight` := height; **`firstBoundHeight` preserved** |

#### 9.5 Receipt statuses and wire/storage allocations

Wire, receipt-status, and storage allocations (finalized in `iotex-proto`
v0.6.14):

* **`ActionCore` oneof fields:** `bindBucketGuard = 59`, `guardedBucketOp = 60`.
* **`ReceiptStatus` values:** `ErrBucketGuarded = 216`, `ErrBucketNotGuarded =
  217`, `ErrGuardMismatch = 218`, `ErrGuardSignature = 219`, `ErrGuardScope =
  220`, `ErrCandidateMismatch = 221`. A counter overflow (§4) is reported as
  `ErrGuardMismatch`; there is no separate status. Existing
  `ErrInvalidBucketIndex (202)` and `ErrUnauthorizedOperator (203)` are reused
  as stated.
* **`StakingNamespace` key prefix tags:** `_bucketGuard = 9`, `_anchorRing = 13`
  (tags `10–12` reserved).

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
| `CandidateActivate` targeting it / `CandidateEndorsement` on it | Failed receipt `ErrBucketGuarded` |
| `DepositToStake` | Unchanged (permitted to anyone under the existing conditions; guard state untouched) |
| `IIP-59` `AddDepositForCompound` | Unchanged (permitted; guard state untouched) |

**Voter rewards are account-level and unchanged.** Under `IIP-59`, a voter's
reward routing is set per account, not per bucket: the voter chooses a
compounding bucket in the AutoDeposit contract and may set a reward destination
with `SetVoterRewardDestination`. Both remain ECDSA-controlled under standalone
`IIP-65` (`ParamsV1`). A guarded bucket with `autoStake` enabled is an eligible
compounding target, and rewards compounded into it become part of the guarded
principal. See Security Considerations for the residual exposure.

Receipt status numbers are listed in §9.5.

**Enforcement point.** Guard enforcement MUST sit in one shared mutation layer
that every native staking path goes through, not only in individual handlers.
The layer covers three stores: native buckets, the candidate record's
`SelfStakeBucketIdx`, and endorsement records. Every write that changes a
bucket's owner, candidate, amount (decrease), unstake state, duration,
`autoStake`, or existence, a self-stake reference to a bucket, or a bucket's
endorsement record carries an explicit authorization:

* **Legacy owner authorization.** On a guarded bucket it may only add stake
  (`DepositToStake` and `IIP-59` compounding). Any other write under it is
  rejected with `ErrBucketGuarded`.
* **Guard grant.** A grant is produced only by successful verification (§9.2
  step 6). It is scoped to `(bucketIndex, generation, nonce, op)` and covers
  only the fields that op changes: `UNSTAKE` (1) the unstake time; `WITHDRAW`
  (2) the deletion; `TRANSFER` (3) the owner and guard record;
  `CHANGE_CANDIDATE` (4) the candidate; `RESTAKE` (5) the duration, the stake
  start time, and `autoStake`; `ROTATE` (6) the guard key; ops `7–9`
  endorsement state once enabled at `height >= max(QSBHeight, QConGuardHeight)`;
  and ops `10–12` (`SET_COSIGNER`, `RENEW_COSIGNER`, `CLEAR_COSIGNER`) the
  guard record's co-signer fields only.
* **Protocol migration**, fork-gated (including `IIP-66` `OpReleaseSelfStake` /
  `MIGRATE_TO_BUCKET_GUARD`, subject to §2's admitted-algorithm check).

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

`DepositToStake` is not rejected: it only adds stake. The layer is a second line
of defense, and handler-level checks alone do not satisfy this requirement. The
layer is active only from `QSBHeight`; blocks below it replay through the
existing code paths.

*Rationale:* some writes already bypass the handlers, for example slashing a
self-stake bucket, and vote revision that deletes endorsements and resets
self-stake references. They are safe today because of the scope rules of §3 and
because they apply at historical heights, not because of the guard. A layer that
refuses unauthorized writes keeps a later change from adding an unguarded path.
Naming all three stores prevents an implementation from guarding buckets alone.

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
* `topic[1]` = `bucketIndex`, and `topic[2]` = `op`, each ABI-encoded
  (left-padded to 32 bytes). `op = 0` denotes `BIND` (`BindBucketGuard`), `1–6`
  denote the core `GuardedBucketOp` operations in §6 (`1 = UNSTAKE`, `2 =
  WITHDRAW`, `3 = TRANSFER`, `4 = CHANGE_CANDIDATE`, `5 = RESTAKE`, `6 =
  ROTATE`), `7–9` (`7 = INTENT_TO_REVOKE`, `8 = REVOKE`, `9 = ENDORSE`) denote
  guarded endorsement operations once `max(QSBHeight, QConGuardHeight)`
  activates, and `10–12` (`10 = SET_COSIGNER`, `11 = RENEW_COSIGNER`, `12 =
  CLEAR_COSIGNER`) denote Scenario 2 co-signer lifecycle operations.
* `topic[3]` = `guardKeyID` of the bucket's guard key after the operation, where

  ```
  guardKeyID = SHA-256(uint32_be(algID) || publicKey)
  ```

  over the raw 48-byte key. It is 32 zero bytes when the bucket has no key after
  the operation (`TRANSFER` with `clearGuard`, or `WITHDRAW`). Ops that do not
  change the key carry the current key's `guardKeyID`, so every event of a
  bucket can be found by its key.
* `data` = `abi.encode(generation, nonce, sponsor, counterparty)`, which is 128
  bytes:
  * The counters are the resulting values. For `WITHDRAW` the record is deleted
    and `nonce` is the consumed value plus 1.
  * `sponsor` is the outer sender of the action: the bucket owner for `BIND`,
    and the submitting account for an op, whether or not the op binds a
    `sponsor`.
  * `counterparty` is `newOwner` for `TRANSFER`, `recipient` for `WITHDRAW`, and
    the zero address otherwise.

The legacy per-handler logs (`unstake`, `withdrawStake`, …) are **not** emitted
for guarded ops. Transaction logs are emitted as today: gas-fee logs always
(including on failure), and for `WITHDRAW` one `WITHDRAW_BUCKET` transaction log
from the bucket pool to `recipient`. On failure, only the gas-settlement
transaction logs and the failed status appear.

The guard of a bucket is queryable at any height through `ReadStakingData`
(method `BUCKET_GUARD = 27`, request `bucketGuard = 11`), which returns an
`iotextypes.BucketGuard` (`algID`, `publicKey`, `generation`, `nonce`,
`boundHeight`, `firstBoundHeight`, `coSignerAlgID`, `coSignerPubKey`,
`coSignerExpiryHeight`), and through API-layer `eth_call` on the native staking
address of

```solidity
// 0xaf7df262 — API-layer eth_call on the native staking address (unchanged)
bucketGuard(uint64 index) view returns (bool guarded, uint32 algID, bytes publicKey,
    uint64 generation, uint64 nonce, uint64 boundHeight)
// 0x5aaa6bd7 — API-layer eth_call for optional Scenario 2 co-signer state
bucketGuardCoSigner(uint64 index) view returns (bool active, uint32 coSignerAlgID,
    bytes coSignerPubKey, uint64 coSignerExpiryHeight)
```

where `guarded` is true exactly when `publicKey` is non-empty, and `active` is
true iff `coSignerPubKey` is non-empty and `queryHeight < coSignerExpiryHeight`. A tombstone
returns its counters with an empty key. A bucket without a guard record, because
it was never guarded or has been deleted, returns an all-zero record. For
off-chain wallets, nodes MAY additionally serve `anchorBlockHash(uint64)` and
`qsbDomain()` through API-layer `eth_call` on the native staking address from
`QSBHeight`.

Wallet recovery (§12.4) finds buckets by `guardKeyID` through off-chain indexers
of the `BucketGuard` event's `topic[3]`. Nodes MAY also serve such an index,
outside consensus, from `guardKeyID` to the indices of the live buckets whose
current guard has that key (`ReadStakingData` method `BUCKETS_BY_GUARD_KEY`). An
index can omit results but cannot forge them: clients MUST check every result
against the guard record at the queried height.

### 12. Wallet profile `QSB-KDF-v1`

This section is a **wallet interoperability requirement**, not a consensus rule:
consensus verifies possession (`ACCEPT`), and cannot verify derivation.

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
  transfer; for a `TRANSFER` with `newGuard`, the **new owner's** wallet derives
  the key and signs `ACCEPT`). A wallet MAY reuse one key across several
  buckets, as transcripts are bucket-scoped. There is no upper bound on
  `keyIndex`. A wallet MAY ask for confirmation before deriving a new key beyond
  its default recovery scan window (§12.4), which a later recovery with that
  window would not search.
* Because SLH-DSA is stateless, reusing a key index (across buckets or after a
  lost high-water mark) is **safe**; index allocation is a convenience, not a
  security requirement.

#### 12.2 Key-material requirements

* The input key material MUST NOT be a secp256k1 private key, a BIP-32 extended
  key, or any value computable from them. A party that recovers the owner's
  ECDSA key after a break must learn nothing about the guard key. A seedless
  account (imported private key, keystore) MUST NOT derive a guard key from its
  private key; it MUST use a dedicated shelter mnemonic or a randomly generated
  guard key with an explicit backup.
* The mnemonic SHOULD have 24 words (256 bits of entropy) from a
  cryptographically secure generator. The guard key is no stronger than its
  seed, and a 12-word mnemonic (128 bits) caps it below the category-3 target of
  §2 and compresses multi-target security margins across large wallet
  populations.
* **No mixed hypertree pruning across a shared seed:** Signers MUST NOT share a
  seed or derivation path between a non-standard pruned-hypertree `SLH-DSA`
  implementation (which substitutes dummy subtrees to accelerate constrained
  devices) and a standard unpruned `FIPS 205` signer. Otherwise both signers
  derive the same top-layer `WOTS+` one-time keys and sign distinct child
  subtree roots, enabling an attacker observing two signatures to graft a forged
  subtree and forge arbitrary signatures under *both* public keys.
* **No placeholder / shared-secret dummy keys:** Wallets and custodians MUST
  NOT register publicly known or intentionally published `SLH-DSA` keys as
  primary guards or Scenario 2 co-signers to superficially satisfy compliance or
  migration checks (preventing Luke Childs–style dummy-backup bypasses).
* After creating a guard seed, wallets SHOULD have the user verify the backup by
  re-deriving the key from it and comparing the public key before the first
  bind.
* Wallets SHOULD offer a **dedicated shelter mnemonic**, separate from the
  mnemonic of everyday accounts. This keeps the guard a true second factor
  against malware and phishing that steal an everyday seed, and lets
  hardware-wallet users keep their device seed off general-purpose computers.

#### 12.3 Signing

* Wallets SHOULD sign with the FIPS 205 **hedged** variant (fresh randomness),
  not the deterministic variant. Deterministic signing is used only to produce
  test vectors.
* Wallets MUST verify every signature they produce before releasing it. This
  defends against transient fault attacks on hash-based signatures, in which one
  faulty signature can leak material that enables forgery. It does not defend
  against a compromised signing device, which can alter both signing and
  verification.
* Wallets SHOULD rebuild the transcript from the fields shown to the user,
  rather than signing bytes supplied by another component, and SHOULD check that
  the derived public key equals the on-chain guard before signing. Because a
  bound `SLH-DSA` guard key controls the bucket immediately from day one (not
  only after an ECDSA break or sunset), signing devices and `ioPay` MUST
  display and confirm the exact `publicKey` / `guardKeyID` (and `coSignerPubKey`
  for Scenario 2) on the trusted signing screen during `BindBucketGuard`,
  `ROTATE`, and `SET_COSIGNER`—preventing a compromised host from silently
  substituting an attacker-controlled guard key behind a routine ECDSA bind.
  Signers SHOULD make best-effort attempts to zeroize temporary secret buffers
  in memory before returning (noting that managed runtimes such as Go and
  third-party libraries cannot guarantee elimination of all stack frames or
  internal copies). Where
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
   guard has used the key, including buckets transferred to an owner address the
   wallet has not yet restored, and buckets that share one key;
3. checks each result against the current guard record on chain, because an
   event may name a key that has since been replaced;
4. continues allocating from the highest matched index + 1 (or any index; reuse
   is safe).

Without an indexer, a wallet can instead read the guard record of every bucket
owned by its restored addresses. Scanning the logs itself is not practical,
because nodes limit the block range of a log query. Wallets MAY keep
non-consensus metadata (vault and key indices per bucket) to speed this up.

## Rationale

### Why buckets first

* **Ecosystem independence.** An EOA migration needs a signature format that
  exchanges, wallets, hardware vendors, and the EVM tooling accept, and that
  decision is being made elsewhere. A bucket guard needs only an IoTeX wallet to
  sign and any account to submit. It is the part of IoTeX's PQAI plan (`IIP-63`)
  that IoTeX can deliver without waiting for others.
* **A shelter does not need an immediate exit.** Sheltered IOTX keeps earning
  staking rewards while it waits. Holders can leave the shelter once
  post-quantum accounts exist (`IIP-64`). Until then, the guard protects
  principal and votes, which are the assets worth protecting first.

### Why hash-based: a hedge against quantum computers and AI-accelerated mathematics

A shelter should rest on the assumption that is least likely to fail. There are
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
   cryptanalysis exploits, and a better algorithm needs no new hardware. This
   has happened to schemes deep in the NIST process itself: in 2022 the
   isogeny-based SIKE (a round-4 candidate) was broken by a classical attack
   that recovers a key in about an hour on a single core ([Castryck–Decru,
   ePrint 2022/975](https://eprint.iacr.org/2022/975)), and the multivariate
   Rainbow signature (a round-3 finalist) fell to a key-recovery attack that
   takes about a weekend on a laptop ([Beullens, ePrint
   2022/214](https://eprint.iacr.org/2022/214)). Older precedents include the
   number field sieve, which forced RSA keys to grow several-fold. AI-assisted
   mathematical research raises the rate at which such results can appear.
   Vitalik Buterin made this argument for Ethereum in October 2026, writing that
   "there is a good chance that the concrete security of lattices will take
   serious hits" and concluding "hash-based > lattice-based, in those situations
   where hash-based is possible at all" ([post,
   2026-10-07](https://x.com/VitalikButerin/status/2107976296320106851)).
   Ethereum's own post-quantum roadmap has moved toward hash-based signatures
   for the same reason.

SLH-DSA is the scheme that hedges both threats. Its security rests primarily on
well-studied properties of the hash function (preimage and second-preimage
resistance, and pseudorandomness), and it avoids the discrete-log and
structured-lattice assumptions used by the other families. It is not free of
design complexity (FORS, WOTS+, the hypertree, and address-based domain
separation must all be implemented correctly), but none of it depends on a hard
algebraic problem. The best known attacks are generic: Grover's algorithm gives
at most a quadratic speedup, which the NIST security categories already account
for. A practical break of SHA-2 at this level would also break most of the
internet's existing security infrastructure, so it is the most conservative
assumption available.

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
high-frequency signing, and `IIP-64` keeps identifiers for them for EOAs and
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
| SLH-DSA-128s | 1 | 7,856 B | 0.14 s | 0.13 ms | Smaller, but less margin than a long-term shelter calls for |
| **SLH-DSA-192s** | **3** | **16,224 B** | **0.36 s** | **0.23 ms** | **Chosen** |
| SLH-DSA-256s | 5 | 29,792 B | 0.26 s | 0.34 ms | 1.84× the size for little practical gain |
| SLH-DSA-192f | 3 | 35,664 B | 0.01 s | 0.63 ms | Designed for frequent signing; larger and slower to verify |
| SLH-DSA-SHAKE-192s | 3 | 16,224 B | 1.14 s | 1.01 ms | Same security, 4× slower verification |

* **Hash-based only.** `ParamsV1` admits no lattice or other structured scheme,
  for the reasons in the previous subsection.
* **Stateless SLH-DSA, not WOTS/XMSS.** Stateful keys fail when users sign from
  several devices or restore from a seed.
* **SHA2 over SHAKE.** 4–5× faster verification. The SPHINCS+ round-3 weakness
  of the SHA2 variants at categories 3 and 5 (Perlner, Kelsey, and Cooper, 2022)
  is fixed in FIPS 205 by the SHA-512 instantiation required in §2.
* **Pure interface, no pre-hash.** Signing the full transcript avoids a 256-bit
  intermediate digest, which would cap collision resistance below the category-3
  target.
* **`callHash` is SHA-512.** The `ACCEPT` of a key installation commits to its
  `CALL` through `callHash`. NIST defines category 2 as collision search on
  SHA-256, so a 256-bit `callHash` would sit below the category-3 claim, for the
  same reason as a pre-hash. SHA-512 meets the category-3 collision target and
  is the hash that SLH-DSA-SHA2-192s already uses internally. Transcripts are
  not stored on chain, so action size and gas are unchanged.
* **Limited-signature parameter sets.** NIST SP 800-230 defines SLH-DSA sets
  with smaller signatures and a hard cap of 2^24 signatures per key; `IIP-64`
  reserves `0x16`–`0x1B` for them. A guard key signs a few times a year, so
  these sets fit the use case, and a future parameter version MAY admit one
  after SP 800-230 is final. `ParamsV1` does not.

### Other design choices

* **Guard record, not a new owner.** The owner, bucket index, voting, and
  rewards keep working unchanged. The guard is an additional lock.
* **No ECDSA escape hatch and no protocol-wide emergency mode.** Any ECDSA path
  to remove a guard is a path an attacker with a broken ECDSA key could use;
  `clearGuard` is guard-authorized, not an ECDSA path, and losing a guard key is
  mitigated by deriving it from a seed (§12). Consistent with `IIP-63` Law II
  (safety over liveness), a sheltered bucket never silently falls back to
  classical ECDSA control; any future algorithm transition or recovery requires
  an explicit audited hard fork.
* **Explicit operations instead of wrapping existing actions.** Wrapping the
  existing actions would require signing over a byte encoding that does not
  uniquely identify the operation (`Unstake` and `WithdrawStake` share one
  payload encoding). A closed op set with a byte-exact transcript avoids this.
* **Two counters.** `nonce` prevents replay of `CALL`: it never decreases, and
  every guarded op advances it. The `ACCEPT` of a `ROTATE` or a `TRANSFER`
  commits to the call through `callHash`. `generation` is the key epoch: it is
  the only counter in the `BIND` `ACCEPT`, and it lets clients tell a key change
  from an executed op.
* **A recent-block anchor in `CALL`, backed by `_anchorRing` in protocol
  state.** A deadline checked against the execution height alone cannot tell
  when an op was signed. An op with a far-future deadline would be rejected for
  most of its life and then become valid in its last window, possibly years
  after the owner forgot it, for example a `WITHDRAW` to an ECDSA address
  submitted after an ECDSA break. Sponsor binding does not prevent this, because
  the sponsor may be an ECDSA account. A block hash cannot be predicted, so
  signing one proves that the `CALL` was made after `anchorHeight`, and
  `MAX_DEADLINE_WINDOW` then bounds its lifetime from signing time. Storing
  recent block hashes in the bounded `_anchorRing` protocol-state ring buffer
  (§4, §9.2) ensures validators restored from state-only snapshots verify
  anchors identically to archival nodes without needing historical block headers
  on disk. `deadline` is kept so that wallets can choose a shorter window. The
  cost is about 41 bytes per op and one more value for the offline signer, which
  already reads `generation` and `nonce`. `BIND` needs no anchor, because the
  owner submits it directly.
* **`guardKeyID` in the event.** Recovery starts from the shelter mnemonic and
  has to find buckets by public key. An indexed `guardKeyID` lets any off-chain
  event indexer serve that lookup, so a node-side index, with its own storage
  and API method, becomes optional.
* **Per-message contexts instead of in-transcript domain tags.** The FIPS 205
  context is length-delimited, so it separates `CALL` from `ACCEPT`, and both
  from every `IIP-64` and `IIP-66` domain, without a hand-rolled tag format.

## Backward Compatibility

This IIP activates at `QSBHeight` under `ParamsV1` as a strictly opt-in protocol
upgrade with **zero forced lock** on unguarded buckets:

* **Unguarded buckets:** Every existing native bucket that has not bound a guard
  continues to behave identically under all existing staking actions.
* **Opted-in sheltered buckets:** Once a bucket binds a guard via
  `BindBucketGuard`, legacy ECDSA bucket-mutating actions (`Unstake`,
  `WithdrawStake`, `TransferStake` including consignment, `ChangeCandidate`,
  `Restake`, `MigrateStake`, `CandidateActivate`, and `CandidateEndorsement`)
  deterministically fail with `ErrBucketGuarded` (`216`). `DepositToStake` and
  `IIP-59` auto-compounding remain unchanged.
* **New protocol surface from `QSBHeight`:** Adds two native staking actions
  (`BindBucketGuard` = `59`, `GuardedBucketOp` = `60`, with append-only
  optional Scenario 2 co-signer fields that are omitted on Scenario 1 wires)
  with corresponding Web3 ABI envelopes (§6), two `StakingNamespace` prefixes
  (`_bucketGuard = 9` and `_anchorRing = 13`, updated at every block prologue
  from `QSBHeight`, §4), six new `ReceiptStatus` codes (`216–221`, §9.5), one
  Solidity-decodable event (`BucketGuard`, §11), and one `ReadStakingData` query
  (`BUCKET_GUARD = 27`, §11). Scenario 1 wires and transcripts remain 100%
  byte-identical when no co-signer is attached.
* **Historical replay:** Blocks prior to `QSBHeight` continue executing
  unchanged legacy code paths, preserving deterministic state replay from
  genesis.

## Test Cases

The following must be covered before activation:

* Behavior at the fork boundary (`QSBHeight − 1` vs `QSBHeight`), verifying
  standalone execution with zero runtime reads of external registries.
* Each op's success and precondition failures (`1–6`).
* Every rejected path in §10, including consignment and migration.
* Wrong bucket, operation, owner, or candidate ID.
* Chain-instance replay: an op signed for one `qsbDomain` rejected on a network
  with the same chain ID but a different genesis hash, and vice versa; plus
  `BunkerNet` (`chainID = 3`) `qsbDomain` rejection of EVM ID `4691`
  substitution.
* Sponsor binding: a sponsor-bound op submitted by another sender fails with
  `ErrUnauthorizedOperator`; a bearer op succeeds from any sender.
* An `ACCEPT` produced for one `CALL` rejected with a different `CALL` that has
  the same bucket, generation, owner, and key.
* Address rules: zero `recipient` / `newOwner` / `sponsor`; `TRANSFER` to the
  current owner; `clearGuard` to a contract address and to each of the seven
  native protocol addresses; `newGuard` to a contract address (permitted).
* `candidateName` with invalid UTF-8 (invalid action).
* Counter overflow, for bind and for every op (`ErrGuardMismatch`).
* Expired deadline.
* `firstBoundHeight` lifecycle: set on bind from absent/tombstone, preserved
  unchanged across `ROTATE` and `TRANSFER` + `newGuard`, read-normalized from
  `0` to `boundHeight` on pre-existing guarded records, and cleared to `0` on
  `clearGuard` / tombstone.
* Anchor rules & state-snapshot validator parity (`_anchorRing`, §4 / §9.2): a
  validator restored from a state-only snapshot with zero historical block
  headers on disk executes valid and invalid `GuardedBucketOp` actions
  identically to an archival node; a wrong `anchorHash`, an overwritten ring
  slot (`recordedHeight != anchorHeight`), or `anchorHeight < max(1, QSBHeight)
  - 1` (including `QSBHeight == 0` underflow safety) fails deterministically with
  `ErrGuardMismatch` (never a fatal storage error); an anchor with a deadline
  beyond `anchorHeight + MAX_DEADLINE_WINDOW` (invalid action) or executed after
  its deadline; an anchor exactly `MAX_DEADLINE_WINDOW` (`241,920`) blocks
  before the deadline (accepted); `anchorHeight >= blockHeight`
  (`ErrGuardMismatch`, with no state lookup when `anchorHeight > blockHeight`);
  `anchorHeight = 0`, `anchorHeight > deadline`, and an `anchorHash` that is not
  32 bytes (invalid action).
* A signature made with the wrong context (`CALL` signed under the `ACCEPT`
  context and vice versa).
* Malformed or invalid `ACCEPT`.
* Replay after rotation, and after clear and rebind.
* Competing sponsors for the same signed op.
* Failed execution: snapshot rollback of the guard, bucket, indexes, and pool,
  with the sponsor still charged.
* **Rollback invariant:** for every op, a `CALL` or `ACCEPT` signature failure
  leaves the state root and every protocol view byte-identical to their state
  before the action, apart from the sponsor's gas and nonce.
* **Verify-before-mutate:** instrumentation shows no staking or guard write
  before signature verification completes, for every op.
* **Enforcement-layer coverage:** every native staking path that mutates a
  bucket (including consignment, migration, candidate activation, endorsement,
  and exit processing) is exercised against a guarded bucket and is rejected by
  the shared mutation layer of §10, not only by its handler.
* **Scope invariant & `IIP-66` coordination:** prior to `max(QSBHeight,
  QConGuardHeight)`, no sequence of actions makes a guarded bucket a self-stake
  bucket or gives it an endorsement record (every writer of `SelfStakeBucketIdx`
  and of endorsement records is exercised), and ops `7–9` fail stateless
  validation. At `height >= max(QSBHeight, QConGuardHeight)`, `ENDORSE` (`op =
  9`) succeeds on an eligible unendorsed guarded bucket and rejects an
  already-endorsed bucket; `INTENT_TO_REVOKE` (`op = 7`) and `REVOKE` (`op = 8`)
  require an existing endorsement record, and `REVOKE` atomically cleans up
  `IIP-66` `_endorserConsent`, `protectedSelfStakeBuckets`, and
  `_protectedBucket`.
* **`IIP-66` handoff algorithm gate (§2):** `MIGRATE_TO_BUCKET_GUARD` with an
  admitted `0x0012` key succeeds, while a handoff carrying an unactivated
  algorithm (e.g., `0x0022` under `ParamsV1`) is rejected **before** removing
  candidate protection.
* **Scenario 2 expiring 2-of-2 PQ co-signer invariants (§6.1, §7, §8, §9):**
  * `BindBucketGuard` with co-signer (2 sigs: `ACCEPT` committing
    `bindCoSignerCommit` + `CO_ACCEPT`) succeeds when `coSignerPubKey !=
    publicKey` and `1 <= coSignerExpiryHeight - blockHeight <=
    MAX_COSIGNER_TERM_BLOCKS`, and rejects partial co-signer fields,
    `coSignerPubKey == publicKey`, out-of-range expiry, or tampered expiry.
  * While `blockHeight < coSignerExpiryHeight`, `UNSTAKE`, `WITHDRAW`,
    `TRANSFER + clearGuard`, `CHANGE_CANDIDATE`, `RESTAKE`, `RENEW_COSIGNER`,
    and `CLEAR_COSIGNER` require both `sig` (`Call-v1`) and `coSignerSig`
    (`CoSign-v1`), failing on missing/invalid/swapped context signatures;
    `ROTATE`, `TRANSFER + newGuard`, and `SET_COSIGNER` fail with
    `ErrGuardScope` (strictly preserving `k <= 2` signatures on every action).
  * Passive expiry boundary (`blockHeight == coSignerExpiryHeight - 1` vs
    `blockHeight == coSignerExpiryHeight`): at `coSignerExpiryHeight`, a 1-sig
    primary `GuardedBucketOp` (`UNSTAKE`, `WITHDRAW`, `ROTATE`, `SET_COSIGNER`,
    etc.) succeeds unilaterally without any prior cancel tx, clears expired
    co-signer fields on state write, and rejects legacy ECDSA mutations
    (`ErrBucketGuarded`, never downgrading to ECDSA); a stale 2-sig op carrying
    `coSignerSig` fails with `ErrGuardScope`.
  * `RENEW_COSIGNER` (`op = 11`) extends `coSignerExpiryHeight` within
    `MAX_COSIGNER_TERM_BLOCKS` (rejecting non-increasing or > 365-day terms);
    `CLEAR_COSIGNER` (`op = 12`) immediately clears co-signer fields and
    advances `generation += 1`, enabling `ROTATE` or `TRANSFER + newGuard` in a
    subsequent tx.
  * `IIP-66` `ENDORSER_CONSENT` handoff fails with `ErrGuardScope` while a
    co-signer is active (`blockHeight < coSignerExpiryHeight`), succeeding only
    after `CLEAR_COSIGNER` or passive expiry; legacy ECDSA `IntentToRevoke` /
    `Revoke` fail with `ErrBucketGuarded` on all guarded buckets (while
    unguarded buckets retain normal ECDSA revocation).
  * Worst-case size & gas vectors for all 2-sig Scenario 2 actions (including
    2-byte protobuf tags on fields `16–22`) confirm inner decoded size `<=
    32,646` B (`<= MAX_OP_2SIG_SIZE = 34,000` B, `~32.8 KiB` max Web3 ABI
    calldata, fitting inside `49,152` B with ECDSA sponsors, and fitting inside
    `IIP-64`'s `48 KiB` per-frame cap and `98,304`-byte `96 KiB` outer cap for
    `ML-DSA-65`, `SLH-DSA-192s`, and hybrid PQ sponsors once the later
    post-`Atlantic` staking-channel fork enables `EIP-8141` `Type 0x06`
    transport) and `2 × G_VERIFY = 300,000` inner
    verification gas.
* `WITHDRAW` deleting the guard.
* Both storage backends, including historical guard reads and `_anchorRing`
  registration on Erigon.
* FIPS 205 ACVP vectors for the primitive, plus protocol transcript vectors and
  KDF vectors.
* `callHash` vectors: `SHA-512(CALL)` for `ROTATE` and for `TRANSFER` with
  `newGuard`, and the 64 zero bytes of `BIND`.
* Exact `size` (`QSBSizeV1`) and intrinsic gas vectors for bind and every op
  variant, including the sponsor field, the 2-byte tags of fields `16–17`, and
  an empty `newGuard`, reproduced by at least two independent implementations in
  different languages.
* `qsbDomain` values for mainnet and testnet.
* Exact receipt and log vectors (success and failure), including the
  `guardKeyID` topic of every op and its zero value after a clear and after a
  `WITHDRAW`.
* A recovery vector for one bucket rotated 64 times (the active key at
  `keyIndex = 64`).
* Bind/activate and bind/endorse in both orders within one block; pending exits;
  expired endorsement records; transfers to and from candidate owners.
* A clear followed by a legacy withdraw, and a clear followed by migration, each
  deleting the tombstone.
* A bind by a compromised ECDSA owner before any guard exists, installing an
  attacker-chosen guard key (the pre-bind compromise case).
* Injected storage failures on bucket reads, account reads, and pool writes.
  Each must abort block processing rather than produce a receipt.
* Fuzzing of action decoding, of the guard record decoder, and of the ABI
  envelope.
* A recovery vector for a bucket transferred to a new owner, found through the
  `guardKeyID` event topic, and KDF vectors with and without a BIP-39
  passphrase.
* The full-handler benchmarks of §8 on every listed platform.
* Vectors MUST be published with the reference implementation, before this IIP
  leaves Draft. The transcript, size, gas, and KDF vectors are in
  `assets/iip-qsb/vectors/vectors.json`, generated by `qsb_vectors.py` in the
  same directory with the Python standard library only, independently of the
  reference implementation, whose tests assert the same values.

## Implementation

The reference implementation is iotex-core
[PR #5059](https://github.com/iotexproject/iotex-core/pull/5059), based on
`master`:

* `pkg/pqcrypto`: domain-neutral verification, the algorithm registry, and a
  transcript builder. `pkg/pqcrypto/signer` holds the wallet-side derivation and
  signing, and is not imported by consensus code.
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
  * the legacy operations split into check and apply (§9.2), used from the fork;
  * the write layer of §10 over buckets, self-stake references, and
    endorsements;
  * the guard checks in the existing handlers;
  * the `BucketGuard` event and the query API.
* `ioctl stake2 guard`: a wallet with an encrypted `QSB-KDF-v1` vault, one-step
  and offline signing (§12.3), and two-party transfers.

The transcript, size, gas, and KDF vectors were computed independently of the Go
code. The implementation has run every op end to end on a test network.

Not yet done:

* wiring the named `QSBHeight` hardfork gate, `_anchorRing = 13` prologue
  writes, and `firstBoundHeight` field `6` in `BucketGuard`;
* the mempool policy (§9.6) and the optional `BUCKETS_BY_GUARD_KEY` index (§11);
* the Test Cases items still open: fuzzing of action and ABI decoding in CI, and
  the recovery vectors.

Done since Draft 4 was first published: hedged signing in the wallet (§12.3),
the guard record registered as an Erigon storage object (§4), the NIST ACVP
vectors for SLH-DSA-SHA2-192s in CI, and the full-handler benchmarks of §8 on
linux/amd64 and native linux/arm64.

## Security Considerations

* **Bind before compromise.** Only buckets bound before a break are protected.
  Binding is authorized by the current ECDSA owner, so an attacker who
  compromises that key first can bind the bucket to an attacker-chosen guard
  key. There is no protocol-level way to distinguish this from the owner's bind.
  The adoption rate is therefore the main security metric of this IIP, and
  wallets and the community SHOULD encourage early binding. A later IIP MAY
  define an emergency response for buckets still unbound at a break; this IIP
  does not.
* **Preparation: longer exit windows.** In preparation for this IIP and the
  migration it starts, the network intends to lengthen the waiting windows of
  unstake and withdrawal (today the withdrawal wait is 3 days, i.e., 103,680
  blocks at 2.5 seconds/block) to several weeks, by a separate parameter change.
  Staked IOTX can then leave staking only weeks after an unstake, which gives
  holders time to bind a guard and the network time to respond to a break before
  unbound buckets can be emptied. The longer windows apply to sheltered buckets
  too. A signed op lives at most `MAX_DEADLINE_WINDOW` (`241,920` blocks = 7
  days at 2.5 s/block), so wallets sign a guarded `WITHDRAW` once the withdrawal
  wait has passed, not together with the `UNSTAKE`.
* **Exits land in ECDSA accounts.** `WITHDRAW` credits, and `TRANSFER` assigns
  to, a 20-byte ECDSA address. After a break, funds taken out of the shelter are
  exposed again. Holders SHOULD keep IOTX in the shelter until post-quantum
  accounts exist (`IIP-64`). A fresh, never-spent address only delays exposure
  until it is first spent from. Wallets MUST distinguish a fresh address from an
  independently secured one, SHOULD generate the destination from a seed other
  than the compromised one, and, after a publicly credible ECDSA break, SHOULD
  warn against or disable ordinary EOA destinations by default.
* **Transaction transport after a break.** Under standalone `IIP-65`, outer
  envelopes remain legacy ECDSA transactions, though any account (including a
  fresh relayer or validator) may sponsor a `GuardedBucketOp` without exposing
  the owner's key. Post-quantum outer transaction envelopes are introduced later
  by `IIP-64`.
* **Voter rewards.** Under standalone `IIP-65` (`ParamsV1`), `IIP-59` reward
  routing is account-level and remains ECDSA-controlled (§10). Rewards already
  compounded into a sheltered bucket are protected principal. Owners SHOULD
  enable `autoStake` and set their sheltered bucket as their AutoDeposit target
  before a break.
* **Guard key compromise, delegation, and expiring co-signer tradeoffs.** The
  guard protects against a break of ECDSA, not against theft of the guard key
  itself. A dedicated shelter mnemonic (§12.2) separates the two keys. Under
  Scenario 1, the primary guard key holds sole authority over a sheltered bucket
  and MUST NOT be delegated to an untrusted third party. Holders seeking
  institutional co-custody SHOULD use **Scenario 2** (§6.1), attaching the
  institution's independent `SLH-DSA` key as an expiring 2-of-2 co-signer:
  while active (`blockHeight < coSignerExpiryHeight`), neither a stolen primary
  key nor a compromised custodian can unilaterally move funds; if the custodian
  becomes unavailable or uncooperative, the co-signer expires passively at
  `coSignerExpiryHeight` without downgrading to ECDSA. Holders SHOULD select
  `coSignerExpiryHeight` to balance operational agility against the risk of a
  stolen primary key waiting out expiry (for example, 90 days = `3,110,400`
  blocks or 180 days = `6,220,800` blocks at 2.5 seconds/block, renewed
  periodically via `RENEW_COSIGNER`). If the primary key itself is compromised
  while a co-signer is active, the honest co-signer refuses attacker
  transactions and instead co-signs an orderly exit (`UNSTAKE` and `WITHDRAW`
  to a fresh destination, or `TRANSFER` with `clearGuard` to a fresh
  uncompromised owner address for immediate re-binding) before
  `coSignerExpiryHeight`, rather than calling `CLEAR_COSIGNER` while the
  primary key is untrusted. Two intentional co-signer properties follow from
  this minimal design: (a) passive expiry does not invalidate a previously
  signed primary-key `CALL`—if a co-signed operation was not broadcast before
  expiry, its primary signature alone becomes executable after
  `coSignerExpiryHeight` (until its `deadline`) unless its `nonce` was already
  consumed; and (b) rotating away from a suspected-compromised primary key
  while a co-signer is active requires out-of-band coordination rather than an
  atomic single-transaction swap because `CLEAR_COSIGNER` and `ROTATE` are
  separate transactions.
* **Seed strength.** The guard key is no stronger than its seed (§12.2).
* **Fault attacks on signing.** Hash-based signatures are vulnerable to fault
  injection during signing. Hedged signing and verify-before-release (§12.3)
  mitigate transient faults. They do not protect against a compromised signing
  device; transcript reconstruction from displayed fields and an independent
  verifier (§12.3) narrow that risk.
* **ClearGuard is an opt-out.** A guard-signed `TRANSFER` with `clearGuard`
  returns the bucket to ECDSA control. A later legacy withdraw or migration
  deletes the tombstone. This is intentional and requires the guard key; it is
  not a recovery path for a lost guard key. A clear to a contract or protocol
  address is rejected (§6), because such a bucket could not be managed
  afterwards.
* **Lost guard key and catastrophic anchor failure.** A sheltered bucket remains
  locked without its guard key; seed-derived keys (§12) mitigate accidental loss.
  Consistent with `IIP-63` Law II, a sheltered bucket never silently falls back
  to classical ECDSA control; if the primary hash anchor were ever broken,
  affected operations would fail closed pending a coordinated hard fork.
* **Bearer authorizations and sponsor griefing.** An op with an empty `sponsor`
  can be submitted by anyone until its deadline; the anchor and
  `MAX_DEADLINE_WINDOW` bound the exposure from signing time (§6). A copied op
  executes only the identical signed effect, but a competing submitter can
  execute it first, causing another already-broadcast transaction carrying the
  same op to fail with `ErrGuardMismatch` and incur gas. A malicious proposer
  can include both. Wallets and relayers SHOULD bind the sponsor (§6) whenever
  it is known; the mempool policy (§9.6) drops stale copies at honest nodes.
* **Paid data.** Invalid-signature actions are includable. `G_BYTE` (§8) and the
  mempool policy (§9.6) keep them from becoming a cheap data channel.
* **Hardware wallets & Day-1 bind hijacking.** Current hardware wallets cannot
  produce SLH-DSA signatures; the offline-signing workflow of §12.3 is the
  interim answer. Once hardware or companion signers support `BindBucketGuard`
  and `GuardedBucketOp`, they MUST display and verify the bound `publicKey` /
  `guardKeyID` (and `coSignerPubKey` when attaching a Scenario 2 co-signer) on
  the trusted device screen so a compromised host cannot silently install an
  attacker-controlled shelter key on day one, and MUST NOT share seeds between
  pruned-hypertree and standard `FIPS 205` signers (§12.2).
* **ECDSA Sunset Cover Condition for integrators.** While Scenario 2's native
  on-chain 2-of-2 and post-expiry fallback paths are 100% `SLH-DSA` (§6.1), any
  external custodian or protocol that routes `IIP-65` withdrawals into a
  downstream multi-party contract relying on pre-signed ECDSA exits MUST ensure
  equivalent PQ exit coverage prior to `IIP-64`'s `PQSunsetHeight`.
* **Residual exposure.** Delegate operator and reward keys, delegate self-stake
  buckets (addressed by `IIP-66`), contract-staking buckets, liquid balances
  (addressed by `IIP-64`), and `IIP-59` reward routing all remain
  ECDSA-controlled under standalone `IIP-65`. An elected candidate's operator
  identity remains ECDSA-controlled even when the votes for it are sheltered.
* **Implementation risk.** This IIP adds consensus-critical SLH-DSA
  verification. The library version MUST be pinned, the implementation MUST be
  tested against ACVP vectors, decoding MUST be fuzzed, and the implementation
  SHOULD receive an external audit before activation. Two independent
  implementations with differential fuzzing are RECOMMENDED for consensus
  verification.

## Revision History

**Draft 7 (2026-12-16)** aligns `IIP-65` with the `IIP-63` PQAI Security Charter
and restores the clean, standalone scope approved by IoTeX governance
Proposal #65:

* Title, Simple Summary, Abstract, Figures 1–3, §6.1: renamed to **Asset
  Shelter: Quantum-Safe Staking Buckets** with a single historical note
  referencing governance Proposal #65; unified standalone protection around two
  opt-in scenarios with zero dependency on `IIP-64` or `IIP-67`: **Scenario 1**
  (default 1-of-1 `SLH-DSA` self-custody, preserving 100% of Proposal #65) and
  **Scenario 2** (optional expiring 2-of-2 `SLH-DSA` institutional co-signer
  with append-only `BucketGuard` fields `7–9`, ops `10 = SET_COSIGNER`, `11 =
  RENEW_COSIGNER`, `12 = CLEAR_COSIGNER`, contexts `IoTeX-PQ-Bucket-CoSign-v1`
  and `IoTeX-PQ-Bucket-CoAccept-v1`, deterministic block-height passive expiry up
  to `MAX_COSIGNER_TERM_BLOCKS = 12,614,400` blocks = 365 days at 2.5 s/block,
  and a strict `<= 2 SLH-DSA signatures` / `<= 34,000` B decoded cap across
  every operation). Added an explicit **Scope Boundary & Deferred Extensions**
  statement deferring general M-of-N vaults, non-staking vaults, delayed
  owner-override recovery, and ERC-20 token vaults to separate future proposals.
* Removed the temporary Draft 5/6 exploratory extensions (non-staking co-custody
  vaults, 90-day owner-vs-guard veto state machine, EVM token-vault contract,
  external runtime registry coupling, and sprint calendar tables) so `IIP-65`
  remains a single standalone hard fork (`QSBHeight`, `ParamsV1`) with zero
  runtime dependency on `IIP-64` or `IIP-67`.
* Retained sound Draft 6 core hardening: EIP-2935-style in-state `_anchorRing =
  13` (`ANCHOR_RING_SIZE = 262,144`) for state-snapshot validator parity,
  immutable `firstBoundHeight` (field `6` of `BucketGuard`), and the `BunkerNet`
  (`chainID = 3`) `qsbDomain` profile.
* §2: added normative cross-protocol handoff compatibility requiring `IIP-66`
  `MIGRATE_TO_BUCKET_GUARD` to verify the incoming algorithm is in `IIP-65`'s
  active admitted set (`{0x0012}` under `ParamsV1`) and reject unsupported
  backup algorithms before removing candidate protection.
* §6, §9.1, §9.2: separated fork gating (`height >= max(QSBHeight,
  QConGuardHeight)`) from per-operation preconditions for `INTENT_TO_REVOKE`
  (`7`), `REVOKE` (`8`), and `ENDORSE` (`9`) so `ENDORSE` can establish an
  endorsement on an eligible unendorsed guarded bucket.
* §8, Security Considerations, Backward Compatibility: verified all block-time
  conversions at post-Wake **2.5 seconds/block** (`34,560 blocks/day`, `1,440
  blocks/epoch`) and updated Backward Compatibility to enumerate exact `ParamsV1`
  actions, namespaces, receipt statuses, and replay boundaries.

**Draft 5–6 (2026-11-20 – 2026-12-11, superseded by Draft 7)** introduced
in-state `_anchorRing = 13`, `firstBoundHeight`, `BunkerNet` `qsbDomain`, and
`IIP-66` guarded endorsement coordination (`ops 7–9`), alongside exploratory
non-staking co-custody vault, delayed recovery, and external-registry extensions
that were removed in Draft 7 to preserve the standalone governance Proposal #65
mandate and defer institutional/ERC-20 custody to separate proposals.

**Draft 4 (2026-11-03, revised 2026-11-09)** settles the Draft 3 review topics
raised in the IIP discussion. **All transcript and size/gas vectors change.**

* §6, §7, §8, §9.1, §9.2: a `GuardedBucketOp` carries a recent-block anchor
  (`anchorHeight = 16`, `anchorHash = 17`), signed in `CALL` after `deadline`.
  The deadline window counts from `anchorHeight` rather than from the execution
  height, and execution checks the anchor block's hash (`ErrGuardMismatch`).
  `BIND` carries no anchor.
* §7: `callHash = SHA-512(CALL)`, 64 bytes (64 zero bytes for `BIND`), to meet
  the category-3 collision target.
* §8: `QSBSizeV1` uses a 2-byte tag for fields 16 and 17; the anchor adds 41
  bytes per op at mainnet heights.
* §8: `MAX_QSB_VERIFICATIONS_PER_BLOCK` and its block-validity rule are removed;
  `G_VERIFY` MUST be re-evaluated whenever the block gas limit is raised.
* §4, §5, §9.2, §9.5: status 222 is removed; a counter overflow fails with
  `ErrGuardMismatch` (218). Receipt statuses are 216–221.
* §9.2: splitting legacy handler logic into validation and application phases is
  fork-gated; pre-fork code paths are preserved.
* §10: the shared mutation layer covers buckets, `SelfStakeBucketIdx`, and
  endorsement records; handler checks still decide the receipt status; the layer
  is active from `QSBHeight`; the guard grant and its per-op field scope are
  defined.
* §11, §12.4: the `BucketGuard` event gains an indexed `guardKeyID` (new
  `topic[0]`, data unchanged); recovery uses indexers of that topic, and the
  node-side `BUCKETS_BY_GUARD_KEY` index becomes MAY.
* Rationale, Test Cases, Implementation: updated for the above.

Revised 2026-11-09 after checking the text against the reference implementation,
and after the full-handler benchmarks of §8. No transcript or encoding changes.
One parameter changes, and behaviour that was left open is now specified:

* §8: `G_VERIFY` is 150,000, set from full-handler benchmarks on native
  linux/amd64 with and without SHA extensions, and checked on native
  linux/arm64, replacing the provisional 30,000. Every gas vector rises by
  120,000 per verification. The measurements are in `assets/iip-qsb/bench/` and
  the vectors in `assets/iip-qsb/vectors/`.
* Security Considerations: the network intends to lengthen the unstake and
  withdrawal waiting windows to several weeks, as preparation for the migration.
* §6: the native protocol addresses refused by `TRANSFER` with `clearGuard` are
  listed exactly; the Web3 methods, their selectors, and the zero-address
  `sponsor` convention are specified.
* §9.2: the order of the checks inside step 5 is fixed per op. Legacy actions that
  use the split logic keep the status of every deterministic outcome, and their
  storage errors may become fatal.
* §10: where each existing handler checks `ErrBucketGuarded` is fixed.
* §4, §11: the query result for a bucket without a guard record, the `eth_call`
  return layout, and the event's `sponsor` for `BIND` are specified.
* §8: the anchor size is stated exactly; the size of ops with `newGuard` is
  corrected to about 32.6 KB.
* §9.5: the receipt statuses and oneof numbers are final in `iotex-proto`
  v0.6.14.
* §12.1: a wallet may confirm before deriving a key beyond its scan window.
* Test Cases, Implementation: the vectors are published with a generator, and
  the current state of the reference implementation is described.

**Draft 3 corrections (2026-10-30)** fix inconsistencies left by the Draft 2 and
Draft 3 edits. No transcript, encoding or rule changes; two parameter values are
corrected:

* §4: the state tag is given explicitly as `_bucketGuard = 9`. Appending it to
  the enumeration would give 6, which the contract-staking owner index already
  uses in the same namespace.
* §8: `MAX_DEADLINE_WINDOW` is 241,920 blocks (7 days at the post-Wake
  2.5-second block interval, replacing an earlier pre-Wake calculation).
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
  height; counter overflow has its own status `ErrGuardCounterOverflow` (§9.5).
* §6: optional `sponsor` binding (field 15) against front-running and gas
  griefing; address rules (no zero address, no `TRANSFER` to the current owner,
  no `clearGuard` to a contract or protocol address); same-key `ROTATE`
  documented as invalidating outstanding ops.
* §7: transcripts begin with a chain-instance domain `qsbDomain` (chain ID and
  genesis hash) instead of the bare chain ID; `CALL` commits to `sponsor`;
  `ACCEPT` commits to `SHA-256(CALL)` instead of the deadline, so an `ACCEPT` is
  bound to one operation; `candidateName` is signed as exact UTF-8 bytes. **All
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

* Title and Simple Summary: working title and the three-step shelter picture (go
  in now, wait it out, come out later).
* Motivation and Rationale: the shelter framing; why buckets come before EOAs;
  the low-frequency principle and the parameter comparison; why hash-based (a
  hedge against both quantum computers and AI-accelerated cryptanalysis of
  structured assumptions).
* §2: identifiers come from `IIP-64`; FIPS 205 final conformance (SHA-512
  instantiation at category 3) is required.
* §6: `MAX_DEADLINE_WINDOW` bounds signed-op lifetime; `RESTAKE` duration 0 and
  same-key `ROTATE` are stated explicitly; the web3 entry is specified.
* §7: domain separation moves into per-message FIPS 205 contexts
  (`IoTeX-PQ-Bucket-Call-v1`, `IoTeX-PQ-Bucket-Accept-v1`), replacing `ctx =
  "IOTEX-PQ-BUCKET-v1"` and the in-transcript tags `IOTX-QSB-CALL` /
  `IOTX-QSB-ACCEPT`. **All transcript vectors change.**
* §8: parameters are grouped as `ParamsV1`; `G_BYTE` rises from 16 to 100 per
  byte, equal to the staking payload price. **All gas vectors change.**
* §9.6: mempool pre-verification policy.
* §10: `IIP-59` reward routing is documented as account-level and unchanged.
* §11: query API names.
* §12: the KDF salt becomes `IoTeX-PQ-Bucket-KDF-v1` (**all KDF vectors
  change**); new requirements on key material (no derivation from ECDSA keys,
  24-word mnemonic, dedicated shelter mnemonic) and on signing (hedged, verify
  before release, offline signing).
* Test Cases: rollback and scope invariants, context-confusion, deadline window,
  fuzzing of the envelope and record decoder.

## Copyright

Copyright and related rights waived via
[CC0](https://creativecommons.org/publicdomain/zero/1.0/).
