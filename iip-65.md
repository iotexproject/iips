```
IIP: 65
Title: Bunker Mode: Quantum-Safe Staking Buckets
Author: Raullen Chai (@raullenchai), Chen Chen (@envestcc)
Discussions-to: https://github.com/iotexproject/iips/pull/87
Status: Draft
Type: Standards Track
Category: Core
Created: 2026-10-19
Revised: 2026-12-11 (Draft 6)
Requires: 59, 61
Stage-Prerequisites: Stage 1 / Core (QSBHeight, §§1-12, ParamsV1): 59, 61 (standalone; zero runtime dependency on 64 or 67); Stage 2 / Harmonization (QSBHarmonizeHeight >= max(QSBHeight, BunkerEvolutionHeight, IIP64ActivationHeight), §13, ParamsV2): 64, 67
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

**Draft 5 & Draft 6 extensions: two non-convertible bucket classes, IIP-67
harmonization, and ERC-20 co-custody vaults.** Building on the same
SLH-DSA-SHA2-192s (`algID = 0x12`) verification engine, §13 distinguishes
two fixed-rule bucket classes that MUST NOT convert into one another, harmonized
in Draft 6 with IIP-64 (`Type 0x05` / `0x64000B`), IIP-67 (`CipherRegistry`
`0x670001`), and forward IIP-68 (`BountyGuard`) composition across a two-stage
Mainnet rollout (**Stage 1 Core Bunker** in **Phase I: Days 1–30 · Dec 2026**,
scaling staker & treasury rollout through **Phase III: Days 56–80 · Feb 2027**,
and **Stage 2 Harmonization & Vaults** in **Phase IV: Days 81–100 · By March
2027**):

* **Class B — Staking Bunker Bucket (Self-Custody, §§1–12).**
  Native PoS staking buckets earning rewards and voting, with **no emergency
  exit** (native maturity and withdrawal waits always apply) and guard-sovereign
  authority (**`Guard > Owner`**). Stage 2 (`QSBHarmonizeHeight`) adds an
  optional owner-initiated T+90-day dual-clock recovery window
  (`UNBIND_DELAY_SECONDS = 7,776,000` consensus seconds AND
  `MIN_UNBIND_BLOCKS = 2,592,000` blocks) with healthy guard `GuardUnbindCancel`
  (keeping `unbindDelay = 0`, i.e., healthy hard lock, as the default), plus a
  bind-time `recoveryCommit` (`SHA-512(uint16_be(algID2) || pk2)` backup anchor
  from a distinct hash family, or `bytes64(0)`). Under primary scheme quarantine
  (`TIER_3_QUARANTINED`), recovery (`GuardUnbindInitiate` and
  `GuardUnbindFinalize`) NEVER hands a bunker bucket back to a classical ECDSA
  owner and NEVER relies on bare live `isPQOnly(owner)`: it succeeds **only**
  with a valid signature from backup anchor `pk2` matching the `recoveryCommit`
  committed at bind or rotation while the guard was healthy (`TIER_2_ANCHOR`);
  if `recoveryCommit == bytes64(0)`, the bucket stays **frozen** (rescuable only
  by a future hard fork). Isolated `guardNonce` and `nextRequestId`
  (`recoveryNonce`) counters, immutable `firstBoundHeight`, monotonic
  `quarantineEpoch` non-cancellation, `Type 0x05` sponsor nonce decoupling, and
  IIP-68 `BountyGuard` non-bypass apply throughout.
* **Class A — Non-Staking Co-Custody Vault Bucket (Institutional Co-Custody,
  §13).** Zero-yield, zero-voting-power native vault buckets with owner-sovereign
  authority (**`Owner > Guard`**), designed for foundations, DAO treasuries,
  institutional holders, and independent post-quantum security custodians (as
  well as non-staking individual vaults). Co-signed (`Owner` + `Guard` SLH-DSA)
  withdrawals execute immediately (T+0) for an explicit `amount` directly to
  `recipient`. Unilateral `Owner` exit (`VaultInitiateExit`) enforces a
  mandatory **T+90-day** dual-clock public on-chain cooldown (`7,776,000`
  consensus seconds AND `2,592,000` blocks) that `Guard` MUST NOT cancel or
  extend when the vault's explicit `ownerPQConfirmed` bit is `true` (set ONLY if
  `isPQOnly(owner) == true` at `VaultCreate` or later acknowledged by a
  co-signed `(owner + guard)` operation), while allowing a healthy `Guard` to
  veto forged classical-owner DoS exits (`VaultCancelExit`) strictly when
  `ownerPQConfirmed == false`, and permanently closes the vault upon
  `VaultFinalizeExit`. `Guard` alone cannot move funds to arbitrary addresses or
  change ownership. Draft 6 adds `§13.7` (`IPQAssetVault` / `PQAssetVault` at
  `0x0000000000000000000000000000000000650001`, backed by `QSBContextPrecompile`
  at `0x0000000000000000000000000000000000650002`), extending the exact Class A
  state machine and T+0 / T+90-day semantics to natively issued `ERC-20` tokens
  on IoTeX, settled purely on IoTeX Layer-1 without external custody wrappers.

### Overview

A guard is an additional lock, not a new owner. The bucket keeps its ECDSA owner,
its votes, and its rewards. What changes is who may move it.

```mermaid
flowchart LR
    ecdsa["ECDSA owner key<br/>secp256k1, breakable"]
    guard["Guard key<br/>SLH-DSA-SHA2-192s, hash-only"]
    sponsor["Sponsor<br/>any account, pays gas"]
    op["GuardedBucketOp / V2<br/>UNSTAKE · WITHDRAW · TRANSFER<br/>CHANGE_CANDIDATE · RESTAKE · ROTATE<br/>SET_REWARD_PIN (Stage 2)"]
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
4. **Votes are consensus.** Delegates are elected by bucket votes. Someone who
   can forge an owner's ECDSA signature can redirect votes with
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

### 1. Activation and dependencies

Activation is partitioned into two strictly ordered hardfork stages so that core
Class B bunker protection has **zero circular or bootstrap dependency** on IIP-64
or IIP-67 registries:

1. **Stage 1 — Core Bunker (`QSBHeight`, §§1–12, `ParamsV1`):** Standalone Class B
   bucket guards (`BucketGuard`, `BindBucketGuard`, `GuardedBucketOp` ops `1–6`,
   `-v1` transcripts, and the `_anchorRing` in-state block-hash ring buffer of
   §4 / §9.2), targeting Mainnet activation in **Phase I (Days 1–30 · Dec 2026)**
   with staker & treasury rollout scaling through **Phase III (Days 56–80 · Feb
   2027)**. `QSBHeight` MUST NOT precede Zanzibar Gamma (requiring
   `RevertStakingStateOnFailedReceipt`, §9) or IIP-59 / IIP-61, and has **zero
   runtime dependency** on IIP-64 (`0x640001`, `0x64000B`, `Type 0x05`) or
   IIP-67 (`0x670001`). Before `QSBHeight`, all actions introduced by this IIP
   are invalid.
2. **Stage 2 — Harmonization & Vaults (`QSBHarmonizeHeight`, §13, `ParamsV2`):**
   Activates `BucketGuardV2`, `BindBucketGuardV2`, `GuardedBucketOpV2` (adding
   `SET_REWARD_PIN` as unified `op = 10`, `-v2` transcripts, and `recoveryCommit`),
   Class A Co-Custody Vaults, `PQAssetVault` (`0x650001`),
   `QSBContextPrecompile` (`0x650002`, §11), dual-clock T+90-day recovery,
   rejection of staking consignments from `PQ_ONLY` signers (§10), and
   execution-position reads of IIP-67 `ICipherRegistry` (`0x670001`) and IIP-64
   `IPQKeyRegistry` (`0x640001`) / `0x64000B` / `Type 0x05`.
   `QSBHarmonizeHeight` targets Mainnet activation in **Phase IV (Days 81–100 ·
   By March 2027)** alongside IIP-64 activation (after Phase II Mainnet
   `CipherRegistry` deployment at `BunkerEvolutionHeight` and testnet dry-runs)
   and MUST satisfy the strict partial order:

   ```
   ZanzibarGammaHeight <= QSBHeight <= QSBHarmonizeHeight
   max(BunkerEvolutionHeight, IIP64ActivationHeight) <= QSBHarmonizeHeight
   ```

   where `BunkerEvolutionHeight` is the IIP-67 (`ICipherRegistry` `0x670001`)
   activation height and `IIP64ActivationHeight` is the IIP-64 (`IPQKeyRegistry`
   `0x640001`, `0x64000B`, and `Type 0x05`) activation height. **Mandatory
   IIP-64 ratification gate:** `QSBHarmonizeHeight` MUST NOT be scheduled until
   IIP-64 ratifies (i) `IPQKeyRegistry(0x640001).isPQOnly(address)`, (ii) the
   `IPQKeyRegistry(0x640001).registry(address)` getter with the exact 7-tuple
   ABI of §13.2, (iii) the `0x64000B` version `0x02` context-bearing
   verification frame of §13.7, and (iv) `PQ_ONLY` semantics byte-identical to
   §13.2 (disabling all classical ECDSA envelopes, inner signatures, staking
   consignments, and EIP-7702 delegated code paths). Governance MAY set
   `QSBHarmonizeHeight == QSBHeight` when Stage 1 and Stage 2 activate in the
   same fork (provided `BunkerEvolutionHeight <= QSBHarmonizeHeight`,
   `IIP64ActivationHeight <= QSBHarmonizeHeight`, the IIP-64 ratification gate
   above is satisfied, and system contracts are initialized in the fork prologue
   before user actions execute). Endorsed-bucket guarding and ops `7–9` activate
   at `max(QSBHarmonizeHeight, QConGuardHeight)` per IIP-66 §3.2 (§3(c), §6).
   Forward IIP-68 `BountyGuard` encumbrance checks (§13.8) take effect once
   IIP-68 activates.

| Stage | Fork Height | Partial-Order Prerequisite | Parameter Set | Active Scope | Runtime Registry Reads (`0x640001`, `0x64000B`, `0x670001`) |
|---|---|---|---|---|---|
| Pre-activation | `height < QSBHeight` | — | — | All IIP-65 actions invalid | None |
| **Stage 1 (Core)** | `QSBHeight <= height < QSBHarmonizeHeight` | `QSBHeight >= ZanzibarGammaHeight` (IIP-59, IIP-61) | `ParamsV1` | §§1–12 standalone Class B (`BucketGuard`, `BindBucketGuard`, `GuardedBucketOp` ops `1–6`, `-v1` contexts, `_anchorRing`) | **None** (fixed consensus `{0x12}`) |
| **Stage 2 (Harmonization)** | `height >= QSBHarmonizeHeight` | `QSBHarmonizeHeight >= max(QSBHeight, BunkerEvolutionHeight, IIP64ActivationHeight)` + IIP-64 ratification gate | `ParamsV2` | §13 full profile (`BucketGuardV2`, `BindBucketGuardV2`, `GuardedBucketOpV2` ops `1–6, 10` & `7–9` at `QConGuardHeight`, `-v2` contexts, Class A vaults, `PQAssetVault` `0x650001`, `QSBContextPrecompile` `0x650002`, dual-clock recovery, `recoveryCommit`, `PQ_ONLY` consignment rejection) | **Required at execution position:** `ICipherRegistry(0x670001)` (`getScheme(schemeId).tier`, `quarantineEpoch(schemeId)`), `IPQKeyRegistry(0x640001)` (`isPQOnly`, `registry`), `0x64000B` (`0x02` frame) |

### 2. Algorithms

Algorithm identifiers follow the canonical post-quantum identifier space shared
with IIP-64 §4.1.3. This IIP does not allocate identifiers. Identifier values
are carried as `uint32` in the native messages and transcripts of this IIP (and
checked-narrowed to `uint16` at `QSBHarmonizeHeight` when querying `0x670001`,
§13.8).

The primary guard algorithm ceiling accepted by consensus under `ParamsV1` and
`ParamsV2` is fixed and identical on every node:

| ID (IIP-64 §4.1.3) | Algorithm | NIST category | Public key | Signature | Interface | Standard |
|---|---|---|---|---|---|---|
| `0x12` | SLH-DSA-SHA2-192s | 3 | 48 bytes | 16,224 bytes | Pure, external (`slh_sign` / `slh_verify`) | FIPS 205 final, 2024-08-13 |

Stage 1 and Stage 2 govern algorithm eligibility without contradiction:

* **Stage 1 (`QSBHeight <= height < QSBHarmonizeHeight`, `ParamsV1`):** `0x12`
  is accepted directly by consensus with **no** runtime read of IIP-64 or IIP-67
  contracts.
* **Stage 2 (`height >= QSBHarmonizeHeight`, `ParamsV2`):** Consensus still fixes
  the upper bound of admitted primary guard algorithms to `{0x12}` (so registry
  edits alone can **never** silently admit a new primary guard scheme without a
  hardfork and a new parameter version, §8), while §13.8 adds execution-position
  `ICipherRegistry(0x670001)` checks (`TIER_2_ANCHOR` required for active guard
  operations; `TIER_3_QUARANTINED` immediately revokes guard authority without
  waiting for a hardfork). For Stage 2 quarantine recovery (`recoveryCommit`,
  §13.4), a distinct-family backup anchor `(algID2, pk2)` (such as `0x0022`,
  SLH-DSA-SHAKE-192s, or another `TIER_2_ANCHOR` backup scheme from a hash family
  distinct from `0x0012`) is verified against `ICipherRegistry(0x670001)` at
  recovery execution time.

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
* (c) Prior to `max(QSBHarmonizeHeight, QConGuardHeight)`, it has no endorsement
  record in any state, including an unendorse-requested endorsement.
  **Stage 2 / IIP-66 §3.2 scoped exception (`height >= max(QSBHarmonizeHeight, QConGuardHeight)`):**
  Once both `QSBHarmonizeHeight` and IIP-66 Stage A (`QConGuardHeight`) are
  active, a native bucket carrying an active endorsement record MAY bind a
  `BucketGuardV2` under the endorser's own SLH-DSA key so the endorser can
  register IIP-66 `_endorserConsent` (tag `23` in `StakingNamespace`) per
  IIP-66 §3.2. On such a guarded endorsed bucket, classical ECDSA
  `CandidateEndorsement` continues to fail with `ErrBucketGuarded`, and the
  guard authorizes endorsement transitions exclusively via `GuardedBucketOpV2`
  ops `7 = INTENT_TO_REVOKE`, `8 = REVOKE`, and `9 = ENDORSE` (§6).

While a bucket is guarded, the protocol MUST keep (b) true (and, prior to
`max(QSBHarmonizeHeight, QConGuardHeight)`, keep (c) true). A guarded bucket
MUST NOT become a candidate-owned self-stake bucket through classical
`CandidateActivate`, and MUST NOT receive or mutate an endorsement record
through classical `CandidateEndorsement`. Both fail with `ErrBucketGuarded`.
Under the Stage 2 / IIP-66 §3.2 exception, an endorser-guarded bucket may enter
`protectedSelfStakeBuckets` solely via IIP-66 `BindCandidateGuard` or
`ACTIVATE_SELF_STAKE` with a verified `ENDORSER_CONSENT` signature from the
bucket's own `BucketGuardV2` key (recording `_endorserConsent`), and may mutate
endorsement state solely via `GuardedBucketOpV2` ops `7–9`. `CandidateRegister`
either creates a fresh, initially unguarded bucket or (zero-stake registration)
none, so it is unaffected.

Conditions (b) and (c) are **structural**:

* (b) means no candidate's `SelfStakeBucketIdx` equals the bucket index,
  regardless of unstake or exit status (except that a third-party endorsed
  bucket `bucket.Owner != cand.Owner` is governed by the §3(c) / IIP-66 §3.2
  exception at `height >= max(QSBHarmonizeHeight, QConGuardHeight)`, and a
  retired candidate-owned self-stake bucket migrates into a `BucketGuard` /
  `BucketGuardV2` only via IIP-66 `OpReleaseSelfStake` `op = 10`, sub-op `0`,
  §13.2).
* (c) means an endorsement-state `Get` for the bucket returns
  `ErrStateNotExist` (unless the Stage 2 / IIP-66 §3.2 exception applies to an
  active endorsement record).

Implementations MUST NOT substitute `isSelfStakeBucket` or the endorsement
`Status`. Both can report false or none for records that are still referenced or
have expired.

An endorsement record is deleted only by an explicit `CandidateEndorsement`
revoke (or guarded `REVOKE`, `op = 8`, under IIP-66 §3.2); it does not disappear
when it expires. Prior to `max(QSBHarmonizeHeight, QConGuardHeight)`, a bucket
that was ever endorsed and not revoked is therefore out of scope under (c), and
wallets SHOULD detect this and guide the owner to revoke the endorsement before
binding.

*Rationale:* candidate-level operations (`CandidateActivate`,
`CandidateDeactivate`, `CandidateTransferOwnership`, and the scheduled exit queue
of IIP-61) can change a self-stake bucket's role and vote weight under the
candidate's ECDSA key. They cannot be guarded without migrating candidate keys.
Excluding self-stake and endorsed buckets in Stage 1 keeps every path that
changes a guarded bucket inside §6. Protecting delegate self-stake and
third-party endorsed self-stake is handled by IIP-66 (specifically IIP-66 §3.2
for `_endorserConsent` and guarded endorsement ops `7–9`).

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
  uint32 algID            = 1;  // 0x12
  bytes  publicKey        = 2;  // empty iff cleared
  uint64 generation       = 3;  // incremented on every key change: bind, rotate, transfer, clear
  uint64 nonce            = 4;  // incremented on every successful GuardedBucketOp
  uint64 boundHeight      = 5;  // height of the most recent key change, kept in a tombstone
  uint64 firstBoundHeight = 6;  // immutable initial bind height from absent/tombstone; preserved across ROTATE & TRANSFER+newGuard; cleared (0) on clearGuard/tombstone
}
```

* A bucket is **guarded** iff a record exists with a non-empty `publicKey`.
* An absent record is treated as `generation = 0, nonce = 0, firstBoundHeight = 0`.
* `firstBoundHeight` is set to `blockHeight` on `BIND` from an absent or
  tombstone record, **preserved unchanged** across `ROTATE` and `TRANSFER` with
  `newGuard` (and across all non-clearing ops), and cleared to `0` ONLY on
  `clearGuard` / tombstone creation. **Read-normalization:** for any
  pre-existing guarded record (`publicKey` non-empty) stored without field `6`
  (`firstBoundHeight == 0`), readers MUST normalize `firstBoundHeight` to
  `boundHeight` (tombstone records retain `firstBoundHeight = 0`).
* `generation` and `nonce` MUST NOT decrease or reset during a bucket's
  lifetime, including across a clear followed by a rebind. Clearing a guard (§6,
  TRANSFER with `clearGuard`) keeps the record as a tombstone: `algID = 0`, an
  empty `publicKey`, `firstBoundHeight = 0`, both counters retained, and
  `boundHeight` set to the clearing height. A counter overflow fails the action
  with `ErrGuardMismatch`. Each increment costs a paid action, so this check is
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

**In-state anchor block-hash ring buffer (`_anchorRing = 13`, EIP-2935 style).**
To ensure validators restored from a state-only snapshot can deterministically
verify `anchorHash` without retaining `MAX_DEADLINE_WINDOW` (`241,920`)
historical block headers on disk, staking state maintains a bounded ring buffer
under key prefix `_anchorRing = 13` (tags `10–12` are allocated to Class A
vaults in §13.2) with capacity `ANCHOR_RING_SIZE = 262,144` (`2^18 >=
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

### 5. Action: `BindBucketGuard` (Stage 1) and `BindBucketGuardV2` (Stage 2)

```protobuf
// Stage 1 (QSBHeight <= height < QSBHarmonizeHeight, ParamsV1)
message BindBucketGuard {
  uint64 bucketIndex = 1;
  uint32 algID       = 2;
  bytes  publicKey   = 3;
  bytes  acceptSig   = 4;   // by publicKey over ACCEPT (IoTeX-PQ-Bucket-Accept-v1, §7)
}

// Stage 2 (height >= QSBHarmonizeHeight, ParamsV2, append-only extension)
message BindBucketGuardV2 {
  uint64 bucketIndex     = 1;
  uint32 algID           = 2;
  bytes  publicKey       = 3;
  bytes  acceptSig       = 4;   // by publicKey over ACCEPT_B_V2 (IoTeX-PQ-Bucket-Accept-v2, §7)
  uint64 unbindDelay     = 5;   // 0 (healthy hard lock, default) or UNBIND_DELAY_SECONDS (7,776,000)
  bool   rewardPinFlag   = 6;   // true = pin enforced autoStake compounding into this bucket
  bytes  rewardRecipient = 7;   // optional 20-byte guard-pinned reward recipient (empty if unpinned or rewardPinFlag == true)
  bytes  recoveryCommit  = 8;   // empty or 64 bytes: SHA-512(uint16_be(algID2) || pk2), or 0^64 (empty decoded as 0^64)
}
```

Stateless validation (failure = invalid action):
* Stage 1 (`QSBHeight <= height < QSBHarmonizeHeight`): size (§8, `QSBSizeV1`);
  `algID = 0x12`; `len(publicKey) = 48`; `len(acceptSig) = 16,224`; fields 5–8
  absent/default; intrinsic gas.
* Stage 2 (`height >= QSBHarmonizeHeight`): size (§8, `QSBSizeV2`);
  `algID = 0x12`; `len(publicKey) = 48`; `len(acceptSig) = 16,224`;
  `unbindDelay` in `{0, UNBIND_DELAY_SECONDS}`; `!(rewardPinFlag &&
  len(rewardRecipient) > 0)`; `len(rewardRecipient)` in `{0, 20}` (and non-zero
  if 20 bytes); `len(recoveryCommit)` in `{0, 64}` (where empty decodes to 64
  zero bytes `0^64`); intrinsic gas.

Execution (deterministic failures = failed receipt, §9.3):

1. Snapshot the state manager.
2. Load the bucket. It must exist (`ErrInvalidBucketIndex`) and be native
   (`ErrGuardScope`).
3. The authenticated outer sender MUST be the owner (`ErrUnauthorizedOperator`);
   from `QSBHarmonizeHeight`, Type `0x05` sender resolution follows §13.8.
   Unexposed hash-hidden `0x` accounts MAY authenticate `BindBucketGuardV2` via
   an `IIP-64` `Type 0x05` envelope after (or atomically with)
   `registerWithProof` in `PQKeyRegistry` (`0x640001`), establishing `PQ_ONLY`
   authority without ever exposing a classical `secp256k1` public key on chain.
4. §3 (b) and (c) must hold structurally (`ErrGuardScope`), subject to the
   Stage 2 / IIP-66 §3.2 scoped exception at
   `height >= max(QSBHarmonizeHeight, QConGuardHeight)` permitting a bucket
   carrying an active endorsement record to bind a `BucketGuardV2` under the
   endorser's key so the endorser can register IIP-66 `_endorserConsent`. In
   Stage 2, if `rewardPinFlag == true`, the bucket MUST NOT be unstaked and MUST
   have `autoStake == true` (`ErrInvalidBucketType`); if `rewardRecipient` is
   non-empty, it MUST NOT be a forbidden protocol address (`ErrGuardScope`).
5. The guard record must be absent or a tombstone (`ErrGuardScope`).
6. `generation + 1` must not overflow (`ErrGuardMismatch`).
7. Proof of possession (`ErrGuardSignature`):
   * Stage 1 (`height < QSBHarmonizeHeight`): verify `acceptSig` over
     `ACCEPT(newGeneration = generation+1, resultingOwner = owner, callHash =
     0^64)` under `ctx = IoTeX-PQ-Bucket-Accept-v1`.
   * Stage 2 (`height >= QSBHarmonizeHeight`): require the incoming algorithm to
     satisfy §13.8 (checked `uint32 -> uint16` adapter and execution-position
     `ICipherRegistry(0x670001)` `TIER_2_ANCHOR` check), then verify `acceptSig`
     over `ACCEPT_B_V2(bucketClass = 2, bucketIndex, newGeneration =
     generation+1, resultingOwner = owner, unbindDelay, rewardPinFlag,
     rewardRecipient, algID, publicKey, recoveryCommit64, callHash = 0^64)`
     under `ctx = IoTeX-PQ-Bucket-Accept-v2`.
   No staking or guard state is written before this step succeeds.
8. Write `{algID, publicKey, generation+1, nonce/guardNonce (unchanged),
   boundHeight = blockHeight, firstBoundHeight = blockHeight}` (and in Stage 2,
   `BucketGuardV2` fields `bucketClass = 2`, `nextRequestId` preserved or
   initialized to `1`, `unbindDelay`, `cancelCooldown` preserved,
   `pinAutoStake = rewardPinFlag`, `rewardPinRecipient = rewardRecipient`,
   `recoveryCommit = recoveryCommit64`, `firstBoundHeight = blockHeight`), emit
   the bind log, and settle.

Binding is never closed (no cutoff). After an ECDSA compromise, an attacker can
bind an unguarded bucket immediately, even while it is still locked by maturity
or withdraw delays; binding confers no recovery entitlement on the previous ECDSA
controller. **Protection requires binding before compromise.**

### 6. Action: `GuardedBucketOp` (Stage 1) and `GuardedBucketOpV2` (Stage 2)

```protobuf
// Stage 1 (QSBHeight <= height < QSBHarmonizeHeight, ParamsV1)
message GuardedBucketOp {
  uint64 bucketIndex          = 1;
  uint64 generation           = 2;
  uint64 nonce                = 3;
  uint64 deadline             = 4;   // last valid block height; MUST be > 0 (§9.1)
  uint32 op                   = 5;   // 1..6 in Stage 1
  // op-specific (unused fields MUST be empty/zero):
  bytes  recipient            = 6;   // WITHDRAW (op 2): 20-byte address
  bytes  newOwner             = 7;   // TRANSFER (op 3): 20-byte address
  string candidateName        = 8;   // CHANGE_CANDIDATE (op 4)
  bytes  expectedCandidateID  = 9;   // CHANGE_CANDIDATE (op 4): 20-byte candidate identifier
  uint32 duration             = 10;  // RESTAKE (op 5): days
  bool   autoStake            = 11;  // RESTAKE (op 5)
  NewGuard newGuard           = 12;  // TRANSFER (op 3, unless clearGuard) or ROTATE (op 6)
  bool   clearGuard           = 13;  // TRANSFER (op 3) only
  bytes  sig                  = 14;  // current guard key over CALL (IoTeX-PQ-Bucket-Call-v1, §7)
  bytes  sponsor              = 15;  // optional: empty, or the only 20-byte address that may submit
  uint64 anchorHeight         = 16;  // height of a recent block in _anchorRing; MUST be > 0
  bytes  anchorHash           = 17;  // hash of block anchorHeight, 32 bytes
}
message NewGuard { uint32 algID = 1; bytes publicKey = 2; bytes acceptSig = 3; }

// Stage 2 (height >= QSBHarmonizeHeight, ParamsV2, append-only extension)
message GuardedBucketOpV2 {
  uint64 bucketIndex          = 1;
  uint64 generation           = 2;
  uint64 nonce                = 3;   // matched against BucketGuardV2.guardNonce
  uint64 deadline             = 4;   // last valid block height; MUST be > 0 (§9.1)
  uint32 op                   = 5;   // 1..10 per Cross-IIP unified table below
  // op-specific (unused fields MUST be empty/zero):
  bytes  recipient            = 6;   // WITHDRAW (op 2): 20-byte address
  bytes  newOwner             = 7;   // TRANSFER (op 3): 20-byte address
  string candidateName        = 8;   // CHANGE_CANDIDATE (op 4)
  bytes  expectedCandidateID  = 9;   // CHANGE_CANDIDATE (op 4): 20-byte candidate identifier
  uint32 duration             = 10;  // RESTAKE (op 5): days
  bool   autoStake            = 11;  // RESTAKE (op 5)
  NewGuardV2 newGuard         = 12;  // TRANSFER (op 3, unless clearGuard) or ROTATE (op 6)
  bool   clearGuard           = 13;  // TRANSFER (op 3) only
  bytes  sig                  = 14;  // current guard key over CALL-v2 (IoTeX-PQ-Bucket-Call-v2, §7)
  bytes  sponsor              = 15;  // optional: empty, or the only 20-byte address that may submit
  uint64 anchorHeight         = 16;  // height of a recent block in _anchorRing; MUST be > 0
  bytes  anchorHash           = 17;  // hash of block anchorHeight, 32 bytes
  bytes  rewardRecipient      = 18;  // SET_REWARD_PIN (op 10), or TRANSFER+newGuard pin: empty or 20-byte address
  bool   rewardPinFlag        = 19;  // SET_REWARD_PIN (op 10), or TRANSFER+newGuard pin: enforced autoStake pin
}
message NewGuardV2 {
  uint32 algID          = 1;
  bytes  publicKey      = 2;
  bytes  acceptSig      = 3;   // by publicKey over ACCEPT_B_V2 (IoTeX-PQ-Bucket-Accept-v2, §7)
  bytes  recoveryCommit = 4;   // empty or 64 bytes: SHA-512(uint16_be(algID2) || pk2), or 0^64
}
```

Operation tags follow the **Cross-IIP unified `op` numbering table** (`1–10`):

| `op` | Name | Activation | Effect (reuses existing handler semantics unless noted) |
|---|---|---|---|
| 1 | `UNSTAKE` | Stage 1 (`QSBHeight`) | As `Unstake`, including the auto-stake, maturity, and endorsement preconditions (in Stage 2, rejected with `ErrGuardScope` while `pinAutoStake == true`) |
| 2 | `WITHDRAW` | Stage 1 (`QSBHeight`) | As `WithdrawStake`, but credits `recipient` rather than the caller. Deletes the bucket and the guard |
| 3 | `TRANSFER` | Stage 1 (`QSBHeight`) | As `TransferStake` to `newOwner`. Exactly one of `newGuard` / `clearGuard` MUST be set. `newOwner` MUST differ from the current owner (use `ROTATE` instead). In Stage 2, `TRANSFER` with `newGuard` commits `(rewardPinFlag, rewardRecipient, newGuard.recoveryCommit)` in `CALL-v2` and `ACCEPT_B_V2`, while preserving existing `unbindDelay` |
| 4 | `CHANGE_CANDIDATE` | Stage 1 (`QSBHeight`) | As `ChangeCandidate`. `candidateName` MUST resolve, at execution time, to `expectedCandidateID` |
| 5 | `RESTAKE` | Stage 1 (`QSBHeight`) | As `Restake` with `duration` and `autoStake`, including the existing duration validation (duration 0 is accepted, as for `Restake`; in Stage 2, `autoStake = false` is rejected with `ErrGuardScope` while `pinAutoStake == true`) |
| 6 | `ROTATE` | Stage 1 (`QSBHeight`) | Replace the key with `newGuard`. `generation += 1`. Rotating to the same key is permitted; it advances the counters and thereby invalidates every outstanding signed op. In Stage 2, preserves `unbindDelay`, `pinAutoStake`, and `rewardPinRecipient`, and updates `recoveryCommit` to `newGuard.recoveryCommit` |
| 7 | `INTENT_TO_REVOKE` | Stage 2 + IIP-66 §3.2 (`max(QSBHarmonizeHeight, QConGuardHeight)`) | Unified table slot for `CandidateEndorsement(OpIntentToRevoke)` on a guarded endorsed bucket under IIP-66 §3.2. Rejected in stateless validation before `QSBHarmonizeHeight`, and rejected with `ErrGuardScope` prior to `QConGuardHeight` or on unendorsed buckets |
| 8 | `REVOKE` | Stage 2 + IIP-66 §3.2 (`max(QSBHarmonizeHeight, QConGuardHeight)`) | Unified table slot for `CandidateEndorsement(OpRevoke)` on a guarded endorsed bucket under IIP-66 §3.2 (obeying `EndorsementWithdrawWaitingBlocks` and atomically clearing IIP-66 `_endorserConsent`, `protectedSelfStakeBuckets`, and `_protectedBucket`). Same gating as `op = 7` |
| 9 | `ENDORSE` | Stage 2 + IIP-66 §3.2 (`max(QSBHarmonizeHeight, QConGuardHeight)`) | Unified table slot for `CandidateEndorsement(OpEndorse)` on a guarded bucket under IIP-66 §3.2 (reusing existing endorsement preconditions so an endorser-guarded bucket can endorse and register IIP-66 `_endorserConsent`). Same gating as `op = 7` |
| 10 | `SET_REWARD_PIN` | Stage 2 (`QSBHarmonizeHeight`) | Updates Class B per-bucket reward routing (§13.4): `(rewardPinFlag = true, rewardRecipient = empty)` pins enforced `autoStake` compounding; `(rewardPinFlag = false, rewardRecipient = 20B)` pins rewards to `rewardRecipient`; `(false, empty)` clears the pin |

Unknown `op` values (and `op` values `7–10` prior to `QSBHarmonizeHeight`) MUST
be rejected in stateless validation. There is no generic inner-action wrapper.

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

  A protocol added later joins this set only through a new parameter version
  (at `QSBHarmonizeHeight`, `ParamsV2` adds `vaultPool = hash160("vaultPool")`,
  §13.2).

**What the guard authorizes.** TRANSFER and WITHDRAW act on the bucket's
execution-time amount, including any deposits and IIP-59 compounding that
arrived after signing. On a guarded bucket the amount can only grow without a
guard signature, so the signed effect is "the whole bucket".

**Web3 entry.** Both actions MAY also be submitted as Ethereum-format
transactions to the native staking address, one ABI method per action and op.
The ABI form is only an envelope. It MUST decode to the same
`BindBucketGuard` / `GuardedBucketOp` (Stage 1) or `BindBucketGuardV2` /
`GuardedBucketOpV2` (Stage 2) value, and validity, transcripts, and gas are
defined over that decoded value. The methods use standard Solidity ABI encoding;
the selector is the first 4 bytes of Keccak-256 of the signature:

```solidity
// Stage 1 (QSBHeight <= height < QSBHarmonizeHeight)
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

// Stage 2 additions / V2 envelopes (height >= QSBHarmonizeHeight; ops 1, 2, 4, 5 reuse the selectors above, decoding to GuardedBucketOpV2 signed over CALL-v2, while Stage-1 bindBucketGuard, guardedTransfer, and guardedRotate selectors are rejected at height >= QSBHarmonizeHeight)
// 0xa676a297
bindBucketGuardV2(uint64 bucketIndex, uint32 algID, bytes publicKey, bytes acceptSig,
    uint64 unbindDelay, bool rewardPinFlag, address rewardRecipient, bytes recoveryCommit)
// 0x5c72a31f
guardedTransferV2(uint64 bucketIndex, uint64 generation, uint64 nonce, uint64 deadline,
    uint64 anchorHeight, bytes32 anchorHash, address newOwner, bool clearGuard,
    uint32 newAlgID, bytes newPublicKey, bytes newAcceptSig, bytes newRecoveryCommit,
    bool rewardPinFlag, address rewardRecipient, address sponsor, bytes sig)
// 0x9d014931
guardedRotateV2(uint64 bucketIndex, uint64 generation, uint64 nonce, uint64 deadline,
    uint64 anchorHeight, bytes32 anchorHash, uint32 newAlgID, bytes newPublicKey,
    bytes newAcceptSig, bytes newRecoveryCommit, address sponsor, bytes sig)
// 0x4aa789d8
guardedSetRewardPin(uint64 bucketIndex, uint64 generation, uint64 nonce, uint64 deadline,
    uint64 anchorHeight, bytes32 anchorHash, bool rewardPinFlag, address rewardRecipient,
    address sponsor, bytes sig)
```

The op is given by the method. `anchorHash` is the 32-byte block hash. A
`sponsor` or `rewardRecipient` of the zero address decodes to an empty `bytes`
field; a non-empty `sponsor` or `rewardRecipient` cannot be the zero address, so
the mapping is unambiguous. `newGuard` / `NewGuardV2` is absent when `newAlgID`,
`newPublicKey`, `newAcceptSig` (and `newRecoveryCommit` in V2) are all empty,
and present otherwise; a present but empty `newGuard`, which fails the per-op
field rules anyway, cannot be expressed in this form.

### 7. Signed transcripts

Domain separation uses the FIPS 205 context string. Each message type and layout
version has its own context, following the IIP-64 naming convention
(`IoTeX-PQ-<Purpose>-vN`):

| Message | Stage | Signed by | `ctx` (ASCII) |
|---|---|---|---|
| `CALL` | Stage 1 (`QSBHeight <= height < QSBHarmonizeHeight`) | current guard key | `IoTeX-PQ-Bucket-Call-v1` (23 bytes) |
| `ACCEPT` | Stage 1 (`QSBHeight <= height < QSBHarmonizeHeight`) | incoming guard key | `IoTeX-PQ-Bucket-Accept-v1` (25 bytes) |
| `CALL-v2` | Stage 2 (`height >= QSBHarmonizeHeight`) | current Class B guard key | `IoTeX-PQ-Bucket-Call-v2` (23 bytes) |
| `ACCEPT_B_V2` | Stage 2 (`height >= QSBHarmonizeHeight`) | incoming Class B guard key | `IoTeX-PQ-Bucket-Accept-v2` (25 bytes) |

FIPS 205 prepends `0x00 || uint8(len(ctx)) || ctx` to the signed message, so the
contexts are length-delimited and no context can be a prefix of another. The
transcripts below carry no further domain tag. Any change to a transcript layout
MUST change the `-vN` suffix of its context. From `QSBHarmonizeHeight`, Class B
actions MUST use `CALL-v2` and `ACCEPT_B_V2` (`-v1` contexts are rejected at
`height >= QSBHarmonizeHeight`); Class A and recovery contexts are specified in
§13.5.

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
| BunkerNet | `3` (`0x00000003`) | `4691` (`0x0000000000001253`) | `<BUNKERNET_GENESIS_HASH>` (pinned canonical block-0 header hash at BunkerNet cutover) | `SHA-256("IoTeX-PQ-Bucket-Domain-v1" \|\| 0x00000003 \|\| bytes32(BUNKERNET_GENESIS_HASH))` |

`BUNKERNET_GENESIS_HASH` MUST be the pinned canonical block-0 header hash for
that deployment, not a caller input; native `qsbDomain` MUST NOT substitute EVM
ChainID `4691` (while pre-launch BunkerNet genesis configuration hashes are
tracked during network bootstrap, the canonical block-0 header hash and
resulting 32-byte `qsbDomain` vector are pinned at network cutover).

*Network roles (see `IIP-63`):* **IoTeX Testnet** (`2` / `4690`) is IoTeX's
production-mirror **Canary Testnet** tightly tracking Mainnet (`1` / `4689`) for
release-candidate soaking and upgrade parity. **BunkerNet** (`3` / `4691`) is a
separate, disruptive **experimental PQAI Testnet** where radical post-quantum
and post-AI designs are tested openly without legacy constraints—experiments may
succeed or fail and be discarded, and only battle-tested, audited features
graduate via Canary Testnet into Mainnet.

`qsbDomain` is a constant per network. Implementations MUST NOT derive the
replay domain from the numeric chain ID alone. A network started from a copy of
IoTeX state with a new genesis, or a private network reusing chain ID 1 or 2,
therefore has a different domain, provided its genesis differs in one of the
hashed fields.
A chain that forks away from IoTeX after `QSBHeight` shares both values and
MUST change its native chain ID, as with EIP-155 on Ethereum.

```
// Stage 1 (QSBHeight <= height < QSBHarmonizeHeight)
CALL        = qsbDomain(32) || uint64 bucketIndex || owner(20)
            || uint64 generation || uint64 nonce || uint64 deadline
            || uint64 anchorHeight || anchorHash(32) || uint32 op
            || bytes(recipient) || bytes(newOwner)
            || bytes(candidateName) || bytes(expectedCandidateID)
            || uint32 duration || uint8 autoStake
            || uint8 hasNewGuard || [uint32 algID || bytes(publicKey)]   // iff hasNewGuard == 0x01
            || uint8 clearGuard || bytes(sponsor)

ACCEPT      = qsbDomain(32) || uint64 bucketIndex
            || uint64 newGeneration || resultingOwner(20)
            || uint32 algID || bytes(publicKey) || callHash(64)

// Stage 2 (height >= QSBHarmonizeHeight; bucketClass == 2 for Class B)
CALL-v2     = qsbDomain(32) || uint32 bucketClass || uint64 bucketIndex
            || owner(20) || uint64 generation || uint64 guardNonce || uint64 deadline
            || uint64 anchorHeight || anchorHash(32) || uint32 op
            || bytes(recipient) || bytes(newOwner)
            || bytes(candidateName) || bytes(expectedCandidateID)
            || uint32 duration || uint8 autoStake
            || uint8 rewardPinFlag || bytes(rewardRecipient)
            || uint8 hasNewGuard
            || [uint32 algID || bytes(publicKey) || recoveryCommit(64)]  // iff hasNewGuard == 0x01
            || uint8 clearGuard || bytes(sponsor)

ACCEPT_B_V2 = qsbDomain(32) || uint32 bucketClass || uint64 bucketIndex
            || uint64 newGeneration || resultingOwner(20) || uint64 unbindDelay
            || uint8 rewardPinFlag || bytes(rewardRecipient)
            || uint32 algID || bytes(publicKey) || recoveryCommit(64)
            || callHash(64)
```

* `CALL` / `CALL-v2` is signed by the current guard key. `owner` is the bucket
  owner at execution time. `anchorHash` is the raw 32-byte block hash, without a
  length prefix. In `CALL-v2`, `bucketClass` is `2` (`0x00000002`),
  `rewardPinFlag` (`0x00` or `0x01`) and `bytes(rewardRecipient)` carry the
  `SET_REWARD_PIN` (`op = 10`) or `TRANSFER`+`newGuard` (`op = 3`) pin parameters
  (and are `0x00` / empty for all other ops), and `recoveryCommit(64)` is the
  raw 64-byte backup-anchor commitment (`SHA-512(uint16_be(algID2) || pk2)` or
  64 zero bytes `0^64`) whenever `hasNewGuard == 0x01`.
* `ACCEPT` / `ACCEPT_B_V2` is signed by the incoming key:
  * BIND (`BindBucketGuard` / `BindBucketGuardV2`): `newGeneration = generation+1`,
    `resultingOwner = owner`, and `callHash` = 64 zero bytes (`0^64`). In
    `ACCEPT_B_V2`, `unbindDelay`, `rewardPinFlag`, `rewardRecipient`, and
    `recoveryCommit(64)` match the `BindBucketGuardV2` fields.
  * ROTATE: `newGeneration = generation+1`, `resultingOwner = owner`, and
    `callHash = SHA-512(CALL)` (Stage 1) or `SHA-512(CALL-v2)` (Stage 2). In
    `ACCEPT_B_V2`, `unbindDelay`, `rewardPinFlag = current.pinAutoStake`, and
    `rewardRecipient = current.rewardPinRecipient` are preserved from the live
    `BucketGuardV2` record, and `recoveryCommit(64)` equals
    `newGuard.recoveryCommit`.
  * TRANSFER with `newGuard`: `newGeneration = generation+1`,
    `resultingOwner = newOwner`, and `callHash = SHA-512(CALL)` (Stage 1) or
    `SHA-512(CALL-v2)` (Stage 2). In `ACCEPT_B_V2`, `unbindDelay` is preserved
    from `BucketGuardV2.unbindDelay`, `rewardPinFlag` and `rewardRecipient`
    equal the `GuardedBucketOpV2` fields, and `recoveryCommit(64)` equals
    `newGuard.recoveryCommit`.
* `SHA-512(CALL)` / `SHA-512(CALL-v2)` is taken over the transcript bytes above
  (which contain no signature), so there is no circular dependency: the incoming
  key sees the complete operation before it accepts.
* A guarded operation that installs a new key therefore carries two signatures.
* `ACCEPT` / `ACCEPT_B_V2` is the incoming key's consent to **this exact
  operation**. An `ACCEPT` / `ACCEPT_B_V2` produced for one `CALL` / `CALL-v2`
  cannot be combined with any other call. The operation itself is authorized by
  the current guard's call signature, which commits to the incoming key and its
  `recoveryCommit`.

What each bound field rules out (non-normative):

| Field | Prevents |
|---|---|
| context (`-Call-v1/v2` / `-Accept-v1/v2`) | Using a CALL signature as an ACCEPT, mixing Stage 1 and Stage 2 layouts, or replaying a signature from another IIP-64 / Class A domain |
| `qsbDomain` | Replay between mainnet, testnet, private networks, and networks started from copied state |
| `bucketClass` (V2) | Cross-class replay between Class A vaults (`1`) and Class B staking buckets (`2`) |
| `sponsor` | Front-running by another submitter when the sponsor is bound |
| `callHash` | Reusing one ACCEPT with a different CALL |
| `bucketIndex` | Replay on another bucket guarded by the same key |
| `owner` / `resultingOwner` | Execution after the owner changed in a way the signer did not approve |
| `generation` | Replay after a rotation, a transfer with a new guard, or a clear and rebind |
| `nonce` / `guardNonce` | Replay of an executed op under the same key |
| `deadline` | Execution of a stale op; at most `MAX_DEADLINE_WINDOW` after `anchorHeight` |
| `anchorHeight`, `anchorHash` | Execution of an op signed long ago: the op cannot predate the anchor block, and its lifetime counts from that block, not from execution |
| `op` and op fields | Using an authorization for one operation as another (including `rewardPinFlag` and `rewardRecipient` for `SET_REWARD_PIN`) |
| `expectedCandidateID` | A candidate name that was re-registered by someone else after signing |
| `unbindDelay`, `recoveryCommit` (V2) | Altering the recovery-delay policy or stripping/swapping the backup post-quantum recovery anchor at bind or rotation |
| `algID`, `publicKey` of `newGuard` | Swapping the incoming key after the current guard signed |

### 8. Parameters, encoding, size, and gas

Consensus parameters are grouped into a versioned set. This IIP defines
`ParamsV1` (activated at `QSBHeight`) and `ParamsV2` (activated at
`QSBHarmonizeHeight`, inheriting all `ParamsV1` values below and adding the §13
recovery, vault, and protocol-address parameters). A change to any value (gas
recalibration, a new algorithm, a size limit) is a new version activated at a
new fork, so that historical blocks always replay under the parameters they were
produced with.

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
| `ANCHOR_RING_SIZE` | 262,144 slots | `2^18 >= MAX_DEADLINE_WINDOW + 1`; in-state block-hash ring buffer `_anchorRing = 13` (§4, §9.2) |

* **Size (`QSBSizeV1` and `QSBSizeV2`).** Validity and pricing are defined over the **decoded**
  `BindBucketGuard` / `GuardedBucketOp` (Stage 1, `QSBSizeV1`) or
  `BindBucketGuardV2` / `GuardedBucketOpV2` (Stage 2, `QSBSizeV2`) value, not
  over received bytes (decoders
  upstream of staking, such as API, gossip, and block deserialization, see only
  decoded messages). `size` is computed from the semantic fields by the formula
  below, not by a protobuf serializer, so it does not depend on any protobuf
  runtime. The tag length follows the protobuf wire format: every field of
  `BindBucketGuard` / `BindBucketGuardV2` (1–8) and `NewGuard` / `NewGuardV2`
  (1–4), and fields 1–15 of `GuardedBucketOp` / `GuardedBucketOpV2`, take a
  1-byte tag, while `anchorHeight` (16), `anchorHash` (17), `rewardRecipient`
  (18), and `rewardPinFlag` (19) take a 2-byte tag. Not every field number is
  ≤ 15, so a constant 1-byte tag is wrong for `GuardedBucketOp` /
  `GuardedBucketOpV2`.

  ```
  size(m)  = Σ over present fields f of m:  tlen(f) + payload(f)
  tlen(f)  = 1                             for field numbers 1–15
           = 2                             for field numbers 16–2047 (anchorHeight, anchorHash; plus rewardRecipient, rewardPinFlag in V2)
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
  vectors MUST cover each field, including the 2-byte tags of fields 16–17
  (`QSBSizeV1`) and 16–19 (`QSBSizeV2`),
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

Size (§8, `QSBSizeV1` in Stage 1 / `QSBSizeV2` in Stage 2); valid UTF-8 in
`candidateName`; known `op` (`1–6` in Stage 1; `1–10` in Stage 2); per-op field
rules (required fields present, all others at default; in Stage 2,
`rewardRecipient` and `rewardPinFlag` permitted only on `SET_REWARD_PIN` `op = 10`
and `TRANSFER` `op = 3` with `newGuard`, and mutually exclusive when both
non-default); fixed lengths (20-byte addresses, 48-byte keys, 16,224-byte
signatures, 32-byte `anchorHash`, `newGuard.algID = 0x12`, and in Stage 2
`len(newGuard.recoveryCommit)` in `{0, 64}`); no zero address in `recipient`,
`newOwner`, `sponsor`, or non-empty `rewardRecipient`; `deadline > 0`;
`anchorHeight > 0`; `anchorHeight ≤ deadline`;
`deadline − anchorHeight ≤ MAX_DEADLINE_WINDOW`; existing staking sanity checks
for the op (e.g. restake duration bound, candidate-name format); intrinsic gas.

#### 9.2 Execution

1. Snapshot the state manager before any guard or staking write.
2. Load the bucket (`ErrInvalidBucketIndex` if absent) and require it native and
   guarded (`ErrBucketNotGuarded`).
3. If `sponsor` is non-empty, require the outer sender to equal it
   (`ErrUnauthorizedOperator`).
4. Require, each with `ErrGuardMismatch`:
   * `generation` and `nonce` (Stage 1) / `guardNonce` (Stage 2) equal to the
     stored values, and counters that will not overflow;
   * `max(1, QSBHeight) - 1 ≤ anchorHeight < blockHeight ≤ deadline`
     (equivalently `anchorHeight + 1 ≥ QSBHeight` since §9.1 enforces
     `anchorHeight > 0`, avoiding `uint64` underflow when `QSBHeight == 0`);
   * `deadline ≤ anchorHeight + MAX_DEADLINE_WINDOW`;
   * the in-state anchor ring entry `_anchorRing[anchorHeight % ANCHOR_RING_SIZE]`
     exists, has `recordedHeight == anchorHeight`, and has
     `recordedHash == anchorHash`.

   The heights are compared first, and the `_anchorRing` state slot is read only
   when they pass. The block being executed (`blockHeight`) has not yet been
   written to `_anchorRing`, and heights prior to `max(1, QSBHeight) - 1` precede
   ring initialization, so `anchorHeight == blockHeight` and `anchorHeight <
   max(1, QSBHeight) - 1` deterministically return `ErrGuardMismatch`. Likewise, an
   absent ring slot (`ErrStateNotExist`) or a slot overwritten by a later block
   (`recordedHeight != anchorHeight`) deterministically returns
   `ErrGuardMismatch`; only an underlying state-database corruption/IO failure
   (other than `ErrStateNotExist`) is fatal (§9.3). Because `_anchorRing` is
   part of canonical protocol state (§4), **validators restored from a
   state-only snapshot require zero historical block headers on disk** and
   never halt or diverge when executing `GuardedBucketOp` / `GuardedBucketOpV2`.
5. Op-specific state preconditions, with the existing handlers' receipt
   statuses, in this order:
   * `UNSTAKE` (`op = 1`): in Stage 2, `pinAutoStake` is false (`ErrGuardScope`);
     the bucket's candidate exists (`ErrCandidateNotExist`); the bucket is not
     unstaked and `autoStake` is off (`ErrInvalidBucketType`); the staked
     duration has elapsed (`ErrUnstakeBeforeMaturity`); the bucket is not
     endorsed (`ErrInvalidBucketType`); a self-stake bucket may exit
     (`ErrUnstakeBeforeMaturity`).
   * `WITHDRAW` (`op = 2`): the bucket is unstaked (`ErrWithdrawBeforeUnstake`);
     the withdrawal waiting period has elapsed (`ErrWithdrawBeforeMaturity`);
     the bucket pool covers the amount (`ErrWriteAccount`).
   * `TRANSFER` (`op = 3`): the `newOwner` rules of §6, each with `ErrGuardScope`:
     `newOwner` differs from the current owner; then, with `clearGuard`,
     `newOwner` is not a native protocol address and has no contract code; in
     Stage 2 with `newGuard`, if `rewardPinFlag == true` the bucket is not
     unstaked and `autoStake` is true (`ErrInvalidBucketType`), and if
     `rewardRecipient` is non-empty it is not a native protocol address
     (`ErrGuardScope`).
   * `CHANGE_CANDIDATE` (`op = 4`): `candidateName` resolves to a candidate
     (`ErrCandidateNotExist`); its identifier equals `expectedCandidateID`
     (`ErrCandidateMismatch`); the bucket's current candidate exists
     (`ErrCandidateNotExist`); the bucket is not unstaked
     (`ErrInvalidBucketType`); the new candidate differs from the current one
     (`ErrCandidateAlreadyExist`).
   * `RESTAKE` (`op = 5`): in Stage 2, if `pinAutoStake` is true then
     `autoStake` MUST be true (`ErrGuardScope`); the bucket's candidate exists
     (`ErrCandidateNotExist`); the bucket is not unstaked
     (`ErrInvalidBucketType`); if the duration is reduced, `autoStake` is off
     (`ErrInvalidBucketType`) and the staked duration has elapsed
     (`ErrReduceDurationBeforeMaturity`).
   * `ROTATE` (`op = 6`): none.
   * `INTENT_TO_REVOKE` / `REVOKE` / `ENDORSE` (`op = 7, 8, 9`, Stage 2):
     rejected with `ErrGuardScope` prior to `QConGuardHeight`; at
     `height >= max(QSBHarmonizeHeight, QConGuardHeight)`, enabled under
     IIP-66 §3.2 and executes the existing `CandidateEndorsement` preconditions
     for `OpIntentToRevoke` (`op = 7`), `OpRevoke` (`op = 8`, enforcing
     `EndorsementWithdrawWaitingBlocks` and IIP-61 exit checks), and `OpEndorse`
     (`op = 9`) on the guarded bucket.
   * `SET_REWARD_PIN` (`op = 10`, Stage 2): if `rewardPinFlag == true`, the
     bucket is not unstaked and `autoStake` is true (`ErrInvalidBucketType`);
     if `rewardRecipient` is non-empty, it is not a native protocol address
     (`ErrGuardScope`).

   Then the vote updates of the existing handler, with its statuses. Prior to
   `max(QSBHarmonizeHeight, QConGuardHeight)`, the scope rules of §3 keep a
   guarded bucket from being endorsed or a self-stake bucket, so the endorsement
   and self-stake checks cannot fail there and an implementation MAY omit them;
   from `max(QSBHarmonizeHeight, QConGuardHeight)`, implementations MUST retain
   the endorsement check on `UNSTAKE` because third-party endorsed buckets may
   carry a `BucketGuardV2` under §3(c) / IIP-66 §3.2.
6. From `QSBHarmonizeHeight`, enforce §13.8 execution-position `ICipherRegistry`
   (`0x670001`) tier eligibility (`TIER_2_ANCHOR` required for the current guard,
   and for `newGuard` if present), §13.2/§13.4 pending-recovery freeze checks,
   and §13.8 `IIP-68` `BountyGuard` encumbrance checks before granting
   authority. Verify `CALL` (Stage 1) or `CALL-v2` (Stage 2), then `ACCEPT`
   (Stage 1) or `ACCEPT_B_V2` (Stage 2) if `newGuard` is present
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
    Guarded --> Guarded: UNSTAKE, CHANGE_CANDIDATE, RESTAKE, SET_REWARD_PIN (op 10), nonce + 1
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
guard signature leads out of the Guarded state (except under Stage 2 delayed
recovery, §13.4).*

| op | Bucket effect | Guard record after |
|---|---|---|
| `UNSTAKE` (1) / `CHANGE_CANDIDATE` (4) / `RESTAKE` (5) | existing handler effect | `nonce+1` (`guardNonce+1`); `firstBoundHeight` and other fields unchanged |
| `WITHDRAW` (2) | bucket deleted, amount credited to `recipient` | **deleted** (log reports consumed `nonce` and resulting `nonce+1`) |
| `TRANSFER` (3) + `newGuard` | owner := `newOwner` | key := new; `generation+1`; `nonce+1`; `boundHeight` := height; **`firstBoundHeight` preserved** (in Stage 2: `recoveryCommit` := `newGuard.recoveryCommit`, `pinAutoStake` := `rewardPinFlag`, `rewardPinRecipient` := `rewardRecipient`, `unbindDelay` preserved) |
| `TRANSFER` (3) + `clearGuard` | owner := `newOwner` | tombstone (`algID 0`, empty key, **`firstBoundHeight` := `0`**; in Stage 2 clears `pinAutoStake`, `rewardPinRecipient`, `recoveryCommit`); `generation+1`; `nonce+1`; `boundHeight` := height |
| `ROTATE` (6) | none | key := new; `generation+1`; `nonce+1`; `boundHeight` := height; **`firstBoundHeight` preserved** (in Stage 2: `recoveryCommit` := `newGuard.recoveryCommit`; `unbindDelay` and reward pin preserved) |
| `INTENT_TO_REVOKE` (7) / `REVOKE` (8) / `ENDORSE` (9) | Stage 2 + IIP-66 §3.2 (`max(QSBHarmonizeHeight, QConGuardHeight)`): existing `CandidateEndorsement` effect (`REVOKE` atomically clears IIP-66 `_endorserConsent`, `protectedSelfStakeBuckets`, and `_protectedBucket`) | `guardNonce+1`; `firstBoundHeight` and other fields unchanged (rejected with `ErrGuardScope` prior to `QConGuardHeight`) |
| `SET_REWARD_PIN` (10, Stage 2) | none | `guardNonce+1`; `pinAutoStake` := `rewardPinFlag`; `rewardPinRecipient` := `rewardRecipient`; `firstBoundHeight` and other fields unchanged |

#### 9.5 Receipt statuses and wire/storage allocations

Stage 1 `ReceiptStatus` values, as assigned in `iotex-proto` v0.6.14:
`ErrBucketGuarded = 216`, `ErrBucketNotGuarded = 217`, `ErrGuardMismatch = 218`,
`ErrGuardSignature = 219`, `ErrGuardScope = 220`, `ErrCandidateMismatch = 221`.
A counter overflow (§4) is reported as `ErrGuardMismatch`; there is no separate
status. Existing `ErrInvalidBucketIndex (202)` and
`ErrUnauthorizedOperator (203)` are reused as stated.

Stage 2 (`QSBHarmonizeHeight`, `ParamsV2`) allocates the following non-overlapping
wire and storage slots across the Cross-IIP `64–68` registry (detailed alongside
Stage 2 state transitions in §13.5):

* **`ActionCore` oneof fields:**
  * Stage 1 (`iotex-proto` v0.6.14): `bindBucketGuard = 59`, `guardedBucketOp = 60`.
  * Stage 2 (`66–75`, 10 slots owned by IIP-65):
    `bindBucketGuardV2 = 66`, `guardedBucketOpV2 = 67`,
    `guardUnbindInitiate = 68`, `guardUnbindCancel = 69`,
    `guardCancelEscape = 70` (`CancelAndRotateOwner` / `CancelAndTransfer`),
    `guardUnbindFinalize = 71`, `vaultCreate = 72`, `vaultAddDeposit = 73`,
    `vaultOp = 74` (Class A ops `1–6`), `vaultExit = 75` (`VaultInitiateExit` /
    `VaultCancelExit` / `VaultFinalizeExit`).
* **`ReceiptStatus` codes:**
  * Stage 1 (`216–221`): listed above (`222–224` are allocated to IIP-66).
  * Stage 2 (`225–240`, 16 slots owned by IIP-65):
    `ErrClassMismatch = 225`, `ErrVaultUnbinding = 226`, `ErrVaultClosed = 227`,
    `ErrAlreadyUnbinding = 228`, `ErrUnbindNotElapsed = 229`,
    `ErrUnbindElapsed = 230`, `ErrCancelCooldown = 231`,
    `ErrStaleRequestId = 232`, `ErrFutureRequestId = 233`,
    `ErrBelowMinBalance = 234`, `ErrGuardQuarantined = 235`,
    `ErrPendingRecoveryFreeze = 236`, `ErrBountyEncumbered = 237`,
    `ErrUnsafeClassACustody = 238`,
    `ErrQuarantineFrozenClassicalOwner = 239`, `ErrOwnerIsPQOnly = 240`.
* **`StakingNamespace` key prefix tags (`9–13` owned by IIP-65):**
  * `9 = _bucketGuard` (active from `QSBHeight`: Class B `BucketGuard`, upgraded
    in place to `BucketGuardV2` at `QSBHarmonizeHeight`).
  * `10 = _vaultBucket`, `11 = _vaultGuard`, `12 = _vaultMeta` (active from
    `QSBHarmonizeHeight`: Class A vaults).
  * `13 = _anchorRing` (active from `QSBHeight`: 262,144-slot EIP-2935-style
    in-state block-hash ring buffer, §4).
* **EVM system addresses (active from `QSBHarmonizeHeight`):**
  * `0x0000000000000000000000000000000000650001` (`PQAssetVault`, §13.7).
  * `0x0000000000000000000000000000000000650002` (`QSBContextPrecompile`, §11).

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
| IIP-59 `AddDepositForCompound` | Unchanged (permitted; guard state untouched) |

**Stage 2 rejection of staking consignments from `PQ_ONLY` signers (all native
buckets).** From `QSBHarmonizeHeight`, the native staking consignment verifier
in `TransferStake` (applying to **both guarded and unguarded** buckets) MUST
query `IPQKeyRegistry(0x640001).isPQOnly(signer)` at execution position for the
recovered classical consignment signer and MUST reject any consignment whose
signer has `IPQKeyRegistry(0x640001).isPQOnly(signer) == true` (failing
deterministically with `ErrOwnerIsPQOnly`, status `240`). This prevents a forged
classical `secp256k1` consignment from bypassing `PQ_ONLY` account protection on
any native staking bucket (including unguarded buckets or buckets cleared via
`clearGuard`).

**Voter rewards are account-level by default, with optional Stage 2 per-bucket
pinning.** Under IIP-59, a voter's reward routing is set per account, not per
bucket: the voter chooses a compounding bucket in the AutoDeposit contract and
may set a reward destination with `SetVoterRewardDestination`. Both remain
ECDSA-controlled in Stage 1 (`ParamsV1`). A guarded bucket with `autoStake`
enabled is an eligible compounding target, and rewards compounded into it become
part of the guarded principal. From `QSBHarmonizeHeight` (Stage 2), Class B
guards MAY additionally pin per-bucket reward routing via `BindBucketGuardV2`,
`SET_REWARD_PIN` (`op = 10`), or `CancelAndRotateOwner` (§13.4). See Security
Considerations for the residual exposure on unpinned buckets.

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
  covers only the fields that op changes: `UNSTAKE` (1) the unstake time;
  `WITHDRAW` (2) the deletion; `TRANSFER` (3) the owner (and Stage 2 reward pin /
  guard record); `CHANGE_CANDIDATE` (4) the candidate; `RESTAKE` (5) the
  duration, the stake start time, and `autoStake`; `ROTATE` (6) the guard key
  and `recoveryCommit`; `SET_REWARD_PIN` (10) `BucketGuardV2.pinAutoStake` and
  `BucketGuardV2.rewardPinRecipient` (ops `7–9` cover endorsement state when
  enabled by IIP-66 §3.2 at `height >= max(QSBHarmonizeHeight, QConGuardHeight)`).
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
  to 32 bytes). `op = 0` denotes `BIND` (`BindBucketGuard` / `BindBucketGuardV2`),
  `1–10` denote the unified `GuardedBucketOp` / `GuardedBucketOpV2` ops in §6
  (`1 = UNSTAKE`, `2 = WITHDRAW`, `3 = TRANSFER`, `4 = CHANGE_CANDIDATE`,
  `5 = RESTAKE`, `6 = ROTATE`, `7 = INTENT_TO_REVOKE`, `8 = REVOKE`,
  `9 = ENDORSE`, `10 = SET_REWARD_PIN`), and in Stage 2 (`QSBHarmonizeHeight`)
  `11 = GUARD_UNBIND_INITIATE`, `12 = GUARD_UNBIND_CANCEL`,
  `13 = CANCEL_AND_ESCAPE` (`CancelAndRotateOwner` / `CancelAndTransfer`), and
  `14 = GUARD_UNBIND_FINALIZE` (§13.4).
* `topic[3]` = `guardKeyID` of the bucket's guard key after the operation, where

  ```
  guardKeyID = SHA-256(uint32_be(algID) || publicKey)
  ```

  over the raw 48-byte key. It is 32 zero bytes when the bucket has no key after
  the operation (TRANSFER with `clearGuard`, `WITHDRAW`, and tombstone-clearing
  `GUARD_UNBIND_FINALIZE`). Ops that do not
  change the key carry the current key's `guardKeyID`, so every event of a
  bucket can be found by its key.
* `data` = `abi.encode(generation, nonce, sponsor, counterparty)`, which is
  128 bytes:
  * The counters are the resulting values (`nonce` is `guardNonce` in Stage 2).
    For WITHDRAW the record is deleted and `nonce` is the consumed value plus 1.
  * `sponsor` is the outer sender of the action: the bucket owner for BIND, and
    the submitting account for an op, whether or not the op binds a `sponsor`.
  * `counterparty` is `newOwner` for `TRANSFER` and `CANCEL_AND_ESCAPE` (or
    `GUARD_UNBIND_FINALIZE` when backup-anchor recovery rotates `owner`),
    `recipient` for `WITHDRAW`, `rewardRecipient` for `SET_REWARD_PIN` (`op = 10`,
    or zero address when `rewardPinFlag == true` / unpinning), and the zero
    address otherwise.

The legacy per-handler logs (`unstake`, `withdrawStake`, …) are **not** emitted
for guarded ops. Transaction logs are emitted as today: gas-fee logs always
(including on failure), and for WITHDRAW one `WITHDRAW_BUCKET` transaction log
from the bucket pool to `recipient`. On failure, only the gas-settlement
transaction logs and the failed status appear.

The guard of a bucket is queryable at any height through
`ReadStakingData` (method `BUCKET_GUARD = 27`, request `bucketGuard = 11`),
which returns an `iotextypes.BucketGuard` (`algID`, `publicKey`, `generation`,
`nonce`, `boundHeight`, `firstBoundHeight`), and through API-layer `eth_call` on
the native staking address of

```solidity
// 0xaf7df262 — API-layer eth_call on the native staking address
bucketGuard(uint64 index) view returns (bool guarded, uint32 algID, bytes publicKey,
    uint64 generation, uint64 nonce, uint64 boundHeight)
```

where `guarded` is true exactly when `publicKey` is non-empty. A tombstone
returns its counters with an empty key. A bucket without a guard record,
because it was never guarded or has been deleted, returns an all-zero record.
For off-chain wallets, nodes MAY additionally serve `anchorBlockHash(uint64)`
and `qsbDomain()` through API-layer `eth_call` on the native staking address
from `QSBHeight`.

**EVM-callable `QSBContextPrecompile` (`0x650002`, gated at `QSBHarmonizeHeight`).**
Because API-layer `eth_call` hooks on the native staking address are unreachable
via `STATICCALL` from EVM bytecode, Stage 2 (`height >= QSBHarmonizeHeight`)
activates a dedicated read-only EVM system precompile **`QSBContextPrecompile`**
at fixed address:

```
QSB_CONTEXT_PRECOMPILE_ADDR = 0x0000000000000000000000000000000000650002
```

* **Gas schedule:** Flat gas cost **`G_QSB_CONTEXT_VIEW = 200`** per valid call
  (added to `ParamsV2`).
* **ABI surface:**

  ```solidity
  interface IQSBContextPrecompile {
      // 0x5bb0d597 — in-state _anchorRing lookup for PQAssetVault (§13.7) and EVM callers
      function anchorBlockHash(uint64 height) external view returns (bytes32 blockHash);
      // 0x981f77c7 — canonical 32-byte chain-instance replay domain (§7, §13.7)
      function qsbDomain() external view returns (bytes32 domain);
  }
  ```

* **Semantics and validation:**
  * Inactive prior to `QSBHarmonizeHeight`.
  * MUST be invoked with zero `msg.value` and read-only (`STATICCALL` or
    zero-value `CALL`; any non-zero `msg.value` reverts). `PQAssetVault`
    (`0x650001`, §13.7) MUST invoke `0x650002` via `STATICCALL`.
  * `anchorBlockHash(uint64 height)` requires exact 36-byte calldata (`0x5bb0d597`
    followed by a canonical 32-byte ABI-encoded `uint64` whose upper 24 bytes
    are zero) and returns `recordedHash` from `_anchorRing[height %
    ANCHOR_RING_SIZE]` iff `max(1, QSBHeight) - 1 <= height < blockHeight` and
    `recordedHeight == height`, returning `bytes32(0)` otherwise.
  * `qsbDomain()` requires exact 4-byte calldata (`0x981f77c7`) and returns the
    network's 32-byte `qsbDomain` (§7).
  * Unknown selectors, truncated or overlong calldata, or non-zero upper 24
    bytes on `uint64 height` MUST revert deterministically.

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

### 13. Class A Co-Custody Vaults, IIP-67 Harmonization, and ERC-20 Extensions (Stage 2 / Draft 6)

Draft 5 extended the protocol with a second, strictly non-convertible bucket
class (**Class A**) and hardened the state machine, nonce isolation, and
recovery semantics across both classes. Draft 6 (Stage 2) harmonizes §13 with
IIP-64 (`IPQKeyRegistry` `0x640001`, `Type 0x05`, and `0x64000B`), IIP-67
(`ICipherRegistry` `0x670001` and terminal quarantine), and forward IIP-68
(`BountyGuard`) composition, and adds a companion EVM `ERC-20` co-custody vault
profile (`§13.7`), activating at
`QSBHarmonizeHeight >= max(QSBHeight, BunkerEvolutionHeight, IIP64ActivationHeight)`
in **Phase IV (Days 81–100 · By March 2027)** (§1). At `QSBHarmonizeHeight`,
`BucketGuardV2` supersedes §4's `BucketGuard` in place under `_bucketGuard = 9`
using a deterministic wire-level version discriminator: every serialized
`BucketGuardV2` record has `nextRequestId >= 1` (so protobuf field `7` is ALWAYS
present on disk), whereas Stage-1 `BucketGuard` records only ever serialize
fields `1–6` (where field `6` is `firstBoundHeight`, and field `7` is NEVER
present). On read of `_bucketGuard = 9` at `height >= QSBHarmonizeHeight`, if
field `7` is absent the node decodes the bytes as Stage-1 `BucketGuard` (fields
`1–6`) and normalizes them into `BucketGuardV2` with `bucketClass = 2`
(`CLASS_B_STAKING`), `nextRequestId = 1`, `unbindDelay = 0`,
`recoveryCommit = 0^64`, and `firstBoundHeight = (v1.firstBoundHeight != 0 ?
v1.firstBoundHeight : (v1.publicKey != empty ? v1.boundHeight : 0))` (avoiding
any wire collision between Stage-1 field `6 = firstBoundHeight` and Stage-2
field `6 = bucketClass`); if field `7` is present the node decodes
`BucketGuardV2` (fields `1–15`, normalizing `firstBoundHeight == 0 && publicKey
!= empty` to `boundHeight`). Stage-1 buckets MAY install a non-zero
`recoveryCommit` after `QSBHarmonizeHeight` via `GuardedBucketOpV2` `ROTATE`,
including same-key rotation.

#### 13.1 Bucket classes and strict non-convertibility

Every guarded bucket belongs to exactly one of two immutable classes assigned at
creation/binding time:

| Property | Class A — Non-Staking Vault Bucket | Class B — Staking Bunker Bucket (§§1–12) |
|---|---|---|
| Primary use case | Institutional co-custody (foundations, treasuries, VCs, security custodians) and non-staking individual vaults | Self-custody post-quantum staking protection |
| Staking yield & voting power | None (0 rewards, 0 vote weight; excluded from `totalStaked`) | Native PoS rewards, IIP-59 compounding, delegate voting |
| Ultimate authority | **`Owner > Guard`** (unconditional when `ownerPQConfirmed == true`; protected against forged classical-owner DoS when `ownerPQConfirmed == false`) | **`Guard > Owner`** (when healthy and `unbindDelay = 0`; subject to Guard liveness when `unbindDelay > 0`; under `TIER_3_QUARANTINED`, gated **exclusively** on backup PQ anchor `pk2` matching `recoveryCommit` — **never** downgrades to classical ECDSA or bare live `isPQOnly(owner)`) |
| Co-signed exit (`Owner` + `Guard`) | **T+0 immediate** (`VaultWithdraw` / `withdrawERC20`) for explicit `amount` directly to `recipient` | No emergency exit; native staking maturity and withdrawal wait always apply |
| Unilateral `Owner` exit / unbind | Mandatory **T+90-day dual-clock** cooldown (`VaultInitiateExit`: `UNBIND_DELAY_SECONDS = 7,776,000` consensus seconds AND `MIN_UNBIND_BLOCKS = 2,592,000` blocks), settling **exclusively** to `coldRecoveryRecipient` (or verified `PQ_ONLY` owner); `Guard` MUST NOT cancel or extend when `ownerPQConfirmed == true`, and MAY veto (`VaultCancelExit`) strictly when `ownerPQConfirmed == false` | Optional healthy recovery (`GuardUnbindInitiate`): `unbindDelay = 0` (healthy hard lock, default) or `UNBIND_DELAY_SECONDS`; healthy `Guard` MAY `GuardUnbindCancel` or atomic `CancelAndRotateOwner` while `!unbindMatured(pending)`, `irrevocable == false`, and `quarantineEpoch` is unchanged. Under `TIER_3_QUARANTINED`, `GuardUnbindInitiate` and `GuardUnbindFinalize` succeed **only** via a valid backup anchor `pk2` signature matching `recoveryCommit` (otherwise **frozen**, rescuable only by hard fork) |
| Unilateral `Guard` authority | `VaultRevokeSignatures` (`Active` & `TIER_2_ANCHOR`), `EvacuateToCold` (to immutable `coldRecoveryRecipient` only, while `!unbindMatured` and not quarantined), and `VaultCancelExit` (only when `ownerPQConfirmed == false`, `!unbindMatured`, and not quarantined) | Full `GuardedBucketOpV2` authority (§6 ops `1–6, 10`, plus `7–9` at `QConGuardHeight` per IIP-66 §3.2, when `TIER_2_ANCHOR` and no pending recovery), `GuardUnbindCancel`, atomic `CancelAndRotateOwner`, and independent post-quantum recovery |
| Cross-class conversion | **Forbidden** | **Forbidden** |

**Non-convertibility invariant.** The protocol provides no transition path from
Class B to Class A or from Class A to Class B. Moving funds from Class B to
Class A requires completing the full native Class B unstake and withdrawal
waiting period first, so Class A provides no bypass path for PoS maturity or
withdrawal cooldowns.

#### 13.2 State layout, storage namespace, cross-IIP interfaces, and nonce isolation

A single shared nonce incremented on every bucket mutation allows an adversarial
or automated ECDSA caller (or IIP-59 auto-compounding) to front-run and
repeatedly invalidate an offline-signed SLH-DSA cancel or rescue transaction.
From `QSBHarmonizeHeight`, `BucketGuardV2` supersedes §4's `BucketGuard`
(retaining prefix `_bucketGuard = 9` for Class B, alongside `_anchorRing = 13`
from §4) and adds dedicated native vault namespaces `_vaultBucket = 10` (for
`VaultBucket`), `_vaultGuard = 11` (for Class A `BucketGuardV2`, avoiding key
collision with `_bucketGuard = 9`), and `_vaultMeta = 12` (for the monotonic
`uint64 totalVaultCount` starting at `0`):

```protobuf
message BucketGuardV2 {
  uint32 algID                 = 1;  // 0x00000012 (SLH-DSA-SHA2-192s); matches §4 BucketGuard.algID
  bytes  publicKey             = 2;  // 48 bytes; empty iff cleared/tombstone; matches §4 BucketGuard.publicKey
  uint64 generation            = 3;  // incremented on every key/owner change (bind, rotate, transfer, clear, close); matches §4 BucketGuard.generation
  uint64 guardNonce            = 4;  // wire-compatible rename of §4 BucketGuard.nonce; incremented ONLY by guard-authorized ops, VaultRevokeSignatures, EvacuateToCold, VaultCancelExit, VaultConfirmOwnerPQ, GuardUnbindCancel, & CancelAndRotateOwner
  uint64 boundHeight           = 5;  // height of the most recent key change; matches §4 BucketGuard.boundHeight
  uint32 bucketClass           = 6;  // 1 = CLASS_A_VAULT, 2 = CLASS_B_STAKING (present when field 7 nextRequestId is present; Stage-1 records lack field 7 and normalize to 2)
  uint64 nextRequestId         = 7;  // starts at 1 (ALWAYS >= 1 on serialized BucketGuardV2, acting as the V2 wire discriminator); monotonically incremented on every exit/unbind initiation (recoveryNonce)
  uint64 unbindDelay           = 8;  // Class A: permanently UNBIND_DELAY_SECONDS; Class B: 0 or UNBIND_DELAY_SECONDS (immutable except via guard-signed CancelAndRotateOwner or tombstone rebind)
  uint64 cancelCooldown        = 9;  // earliest consensus timestamp (s) for non-quarantine GuardUnbindInitiate (B) or non-confirmed-PQ VaultInitiateExit (A) after guard cancel (POST_CANCEL_COOLDOWN = 86,400)
  PendingUnbind pending        = 10; // absent unless an exit/unbind request is active
  bytes  coldRecoveryRecipient = 11; // Class A immutable cold-recovery destination (20 bytes; mandatory unless owner is IIP-64 PQ_ONLY at creation)
  bytes  rewardPinRecipient    = 12; // Class B optional guard-pinned reward recipient (20 bytes; empty if unpinned or autoStake-pinned)
  bool   pinAutoStake          = 13; // Class B optional guard-enforced autoStake compounding flag
  bytes  recoveryCommit        = 14; // Class B 64-byte backup PQ anchor commit SHA-512(uint16_be(algID2) || pk2) or 0^64 (empty in Stage-1 / tombstone)
  uint64 firstBoundHeight      = 15; // immutable initial bind height from absent/tombstone; preserved across ROTATE & TRANSFER+newGuard; cleared (0) on clearGuard/tombstone (read-normalizes 0 -> boundHeight when publicKey != empty)
}

message PendingUnbind {
  uint64 requestId       = 1;  // assigned from nextRequestId (which increments to requestId + 1)
  uint64 guardSchemeId   = 2;  // checked uint16 schemeId snapshot of the authorization guard
  bytes  owner           = 3;  // 20-byte owner snapshot at initiation
  bytes  payoutRecipient = 4;  // Class A settlement target (coldRecoveryRecipient if set, else PQ_ONLY owner); Class B backup-anchor target owner when backupAlgID != 0
  uint64 startedAt       = 5;  // consensus block timestamp (seconds) via ctx.BlockCtx.BlockTimeStamp
  uint64 expiresAt       = 6;  // startedAt + UNBIND_DELAY_SECONDS (7,776,000), checked uint64 addition
  uint64 quarantineEpoch = 7;  // monotonic ICipherRegistry(0x670001).quarantineEpoch(guardSchemeId) snapshot at initiation
  bool   irrevocable     = 8;  // true if guardSchemeId was TIER_3_QUARANTINED at initiation
  uint64 startHeight     = 9;  // blockHeight at initiation (for dual-clock MIN_UNBIND_BLOCKS check)
  uint32 backupAlgID     = 10; // Class B recovery: 0 for healthy opt-in path (irrevocable == false), or uint16(algID2) for quarantine pk2 backup-anchor path
}

message VaultBucket {
  uint64 vaultIndex       = 1; // assigned from totalVaultCount (starts at 0); never reused
  bytes  owner            = 2; // 20-byte address
  bytes  amount           = 3; // canonical minimal big-endian unsigned integer in Rau (no leading 0x00; empty iff 0)
  bool   ownerPQConfirmed = 4; // true ONLY if isPQOnly(owner) == true at VaultCreate OR later acknowledged by a co-signed (owner + guard) op (VaultRotateOwner / VaultConfirmOwnerPQ)
}
```

* **`BucketGuardV2` initialization for IIP-66 `OpReleaseSelfStake` (`op = 10`,
  sub-op `0 = MIGRATE_TO_BUCKET_GUARD`):** When an IIP-66 candidate guard
  executes `GuardedCandidateOp` `op = 10`, sub-op `0` (`MIGRATE_TO_BUCKET_GUARD`,
  IIP-66 §3.3) to move a retired candidate-owned self-stake bucket into an
  IIP-65 Class B guard under `_bucketGuard = 9`:
  * Prior to `QSBHarmonizeHeight` (Stage 1): writes `BucketGuard` with
    `algID = effectiveRoot.algID`, `publicKey = effectiveRoot.publicKey`,
    `generation = prev.generation + 1` (checked `uint64`), `nonce = prev.nonce`,
    `boundHeight = blockHeight`, `firstBoundHeight = blockHeight`.
  * At `height >= QSBHarmonizeHeight` (Stage 2): validates `effectiveRoot.algID`
    under §13.8 (`TIER_2_ANCHOR`) and writes `BucketGuardV2` with
    `algID = effectiveRoot.algID`, `publicKey = effectiveRoot.publicKey`,
    `generation = prev.generation + 1` (checked `uint64`, else
    `ErrGuardMismatch`), `guardNonce = prev.guardNonce` (preserved from
    tombstone or `0`), `boundHeight = blockHeight`, `bucketClass = 2`,
    `nextRequestId = (prev exists ? prev.nextRequestId : 1)`, `unbindDelay = 0`
    (healthy hard lock default), `cancelCooldown = prev.cancelCooldown`,
    `pending = nil`, `coldRecoveryRecipient = empty`,
    `rewardPinRecipient = empty`, `pinAutoStake = false`,
    `recoveryCommit = (candGuard.backupRootPK != empty ? SHA-512(uint16_be(uint16(candGuard.backupRootAlgID)) || candGuard.backupRootPK) : bytes64(0))`,
    and `firstBoundHeight = blockHeight`. Emits one `BucketGuard` event
    (`op = 0 = BIND`, §11).

* **Exact cross-IIP read-only interfaces consumed from `QSBHarmonizeHeight`:**
  At `height >= QSBHarmonizeHeight`, native staking/vault execution and
  `PQAssetVault` (§13.7) consume the following exact read-only interfaces at
  serial execution position (storage/execution errors on these system contracts
  are fatal per §9.3, never cached from mempool). **Normative Stage 2
  activation gate (§1):** `QSBHarmonizeHeight` MUST NOT be scheduled until
  IIP-64 ratifies `isPQOnly(address)`, the `registry(address)` getter below,
  the `0x64000B` version `0x02` context-bearing verification frame (§13.7), and
  `PQ_ONLY` semantics byte-identical to this section:

  ```solidity
  // IIP-67 CipherRegistry at 0x0000000000000000000000000000000000670001
  interface ICipherRegistry {
      enum SchemeKind {
          NONE,
          SIGNATURE,
          HASH
      }
      enum SchemeTier {
          UNREGISTERED,
          TIER_0_SHADOW,
          TIER_1_COMBINER,
          TIER_2_ACTIVE,
          TIER_2_ANCHOR,
          TIER_3_QUARANTINED
      }
      struct SchemeRecord {
          uint16 schemeId;
          SchemeKind kind;
          SchemeTier tier;
          uint8 anchorRoles;
          uint8 flags;
          bytes32 codeHash;
          uint32 pubKeyMinBytes;
          uint32 pubKeyMaxBytes;
          uint32 sigMaxBytes;
          uint64 maxVerifyGas;
          address registrant;
          uint64 registeredBlock;
          uint64 tierUpdatedBlock;
          string metadataURI;
      }
      function getScheme(uint16 schemeId) external view returns (SchemeRecord memory);
      function quarantineEpoch(uint16 schemeId) external view returns (uint64);
  }

  // IIP-64 PQKeyRegistry at 0x0000000000000000000000000000000000640001
  interface IPQKeyRegistry {
      function isPQOnly(address account) external view returns (bool);
      function registry(address account)
          external
          view
          returns (
              uint16 schemeId,
              bytes memory publicKey,
              uint16 secondarySchemeId,
              bytes memory secondaryPublicKey,
              uint64 registeredBlock,
              uint64 registrationNonce,
              bool active
          );
  }

  // IIP-65 QSBContextPrecompile at 0x0000000000000000000000000000000000650002 (§11, flat gas 200)
  interface IQSBContextPrecompile {
      function anchorBlockHash(uint64 height) external view returns (bytes32);
      function qsbDomain() external view returns (bytes32);
  }
  ```

* **`unbindDelay` mutability rule:**
  * On **Class A**, `unbindDelay` is permanently fixed to `UNBIND_DELAY_SECONDS`
    (`7,776,000`) and can never be modified.
  * On **Class B**, `unbindDelay` (`0` or `UNBIND_DELAY_SECONDS`) is committed in
    `BindBucketGuardV2` / `ACCEPT_B_V2` and is **immutable across all owner
    actions and all `GuardedBucketOpV2` operations (`op = 1–10`, including
    `ROTATE` and `TRANSFER`)**, with **one sole live-bucket exception**: a
    healthy guard-signed atomic `CancelAndRotateOwner` (or `CancelAndTransfer`)
    under `GUARD_CANCEL_ESCAPE` (`ctx = IoTeX-PQ-Bucket-CancelEscape-v1`), which
    commits `uint64 newUnbindDelay` (`0` or `UNBIND_DELAY_SECONDS`) under the
    `TIER_2_ANCHOR` guard's PQ signature (and inside incoming `ACCEPT_B_V2` when
    installing a replacement guard). Re-binding a cleared tombstone via
    `BindBucketGuardV2` likewise commits a fresh `unbindDelay` under the new
    `ACCEPT_B_V2` signature.
* **Class A storage and accounting:** Class A vault records use key
  `_vaultBucket || uint64_be(vaultIndex)`, and their `BucketGuardV2` records use
  key `_vaultGuard || uint64_be(vaultIndex)`. Vault balances are held in a
  dedicated native protocol pool address `vaultPool = hash160("vaultPool")`
  (derived identically to §6's native protocol addresses and added to the
  forbidden `recipient`/`newOwner` protocol address list). `vaultPool` is
  excluded from `totalStaked`, delegate voting power, and PoS reward
  distribution, while remaining part of circulating supply accounting.
* **Class A post-break cold-recovery creation & settlement invariants (anti-drain
  under classical `secp256k1` break):** At `VaultCreate` (and
  `PQAssetVault.createVault`), every Class A vault MUST satisfy **one** of:
  1. `IPQKeyRegistry(0x640001).isPQOnly(owner) == true` at execution position
     — where, as a normative Stage 2 activation prerequisite (§1), IIP-64 MUST
     guarantee that `isPQOnly(owner) == true` disables all classical ECDSA
     envelopes, inner signatures, staking consignments (§10), and EIP-7702
     delegated code paths for `owner` — setting `vault.ownerPQConfirmed = true`,
     OR
  2. The creation transcript (`VAULT_ACCEPT`) commits an immutable, non-zero
     **`coldRecoveryRecipient`** (an unexposed hash-hidden cold `0x` address or
     an `IIP-64` `PQ_ONLY` account, distinct from `owner`, `address(this)`, and
     forbidden protocol addresses), with `vault.ownerPQConfirmed = false`.
     Neither `Owner` nor `Guard` may alter `coldRecoveryRecipient` after
     creation. When `coldRecoveryRecipient` is set, `VaultFinalizeExit` MUST
     credit 100% of funds **exclusively to `coldRecoveryRecipient`**, never to
     the classical `owner` or a sponsor-selected address.
  3. **Post-break `EvacuateToCold` escape & `VaultCancelExit` anti-DoS (gated on
     explicit `ownerPQConfirmed`, never bare live `isPQOnly(owner)`):** When
     `coldRecoveryRecipient` is committed, a healthy `SLH-DSA Guard`
     (`TIER_2_ANCHOR` at execution position) MAY submit `EvacuateToCold` (in
     `Active`, or during non-quarantined `Unbinding` while `!unbindMatured(pending)`)
     to sweep 100% of vault funds exclusively to `coldRecoveryRecipient` and
     close the vault (`Closed` tombstone), without requiring the compromised
     classical `owner` to cooperate and without permitting `Guard` to redirect
     funds to any other address. Furthermore, because a forged classical ECDSA
     key could unilaterally register a PQ key in `0x640001` and flip bare live
     `isPQOnly(owner)` from `false` to `true`, every Class A vault stores an
     explicit `bool ownerPQConfirmed` bit (set `true` ONLY if
     `isPQOnly(owner) == true` at `VaultCreate` OR later acknowledged by a
     co-signed `(owner + guard)` operation: `VaultRotateOwner` to a `PQ_ONLY`
     `newOwner`, or `VaultConfirmOwnerPQ`). When `ownerPQConfirmed == false`, a
     healthy `TIER_2_ANCHOR` `Guard` MAY submit `VaultCancelExit(requestId)`
     during non-quarantined `Unbinding` while `!unbindMatured(pending)` to abort
     a forged classical-owner exit and return the vault to `Active` (setting
     `cancelCooldown = blockTimestamp + POST_CANCEL_COOLDOWN`);
     `VaultCancelExit` reverts with `ErrOwnerIsPQOnly` **ONLY** when
     `ownerPQConfirmed == true` (NEVER by reading bare live `isPQOnly(owner)`
     alone). Both `EvacuateToCold` and `VaultCancelExit` MUST fail if `pending`
     is `irrevocable == true`, if `quarantineEpoch` changed, if the guard is
     `TIER_3_QUARANTINED`, or if `unbindMatured(pending) == true` (preserving
     `IIP-67` quarantine recovery).
* **Owner authentication & `Type 0x05` decoupling:** Owner-only and co-signed
  actions MAY be authenticated either directly by the outer transaction sender
  (`msg.sender == owner`) OR, under §13.8, via a detached inner owner signature
  relayed inside a healthy IIP-64 `Type 0x05` sponsor envelope (`0x64000B`).
  Detached inner owner authorization ensures that a third-party sponsor never
  reads, reserves, or increments the owner's native account nonce, defeating
  compromised-ECDSA nonce-griefing races against recovery initiation. An
  unexposed hash-hidden `0x` account MAY execute `BindBucketGuardV2` /
  `VaultCreate` via `Type 0x05` after (or atomically with) `IIP-64`
  `registerWithProof`.
* **Nonce & counter isolation (`guardNonce`, `nextRequestId`, `generation`):**
  All counters are checked unsigned 64-bit integers; overflow rejects before
  writes. `nextRequestId` serves as the per-object `recoveryNonce` and starts at
  `1`, incrementing monotonically ONLY on `VaultInitiateExit` or
  `GuardUnbindInitiate`. INITIATE MUST reserve generation headroom for
  finalization (`generation < 2^64 - 1`). Owner-only actions (`DepositToStake`,
  `AddDepositForCompound`, `VaultAddDeposit`, `VaultInitiateExit`,
  `GuardUnbindInitiate` via owner) and `FINALIZE` MUST NOT increment
  `guardNonce`. On Class B, `DepositToStake` and compounding only increase
  principal (meaning a pre-signed whole-bucket `WITHDRAW` will include later
  deposits to the guard-chosen `recipient`); on Class A, `VaultWithdraw` signs
  an explicit `amount`, so deposits cannot alter the authorized payout.
* **Dual-clock 90-day recovery window (`7,776,000` s AND `2,592,000` blocks) and
  `quarantineEpoch` non-cancellation:**
  * A pure timestamp clock allows a chain halt or consensus stall to burn the
    guard's cancellation/evacuation window across a single post-halt block, while
    a pure block counter drifts under block-interval variance. Draft 6 mandates a
    **dual clock** requiring **both** `UNBIND_DELAY_SECONDS = 7,776,000`
    (`90 × 86,400` consensus seconds via `ctx.BlockCtx.BlockTimeStamp`, never
    host `time.Now()`) **and** `MIN_UNBIND_BLOCKS = 2,592,000` elapsed blocks
    (~75 nominal days at the 2.5 s target block interval, absorbing up to 20%
    block-time jitter without extending normal 90-day waits while guaranteeing at
    least `2,592,000` live blocks after any chain halt or censorship event):

    ```
    unbindMatured(pending) := (blockTimestamp >= pending.expiresAt)
                           && (blockHeight >= pending.startHeight + MIN_UNBIND_BLOCKS)
    ```

    All `FINALIZE` paths (`GuardUnbindFinalize`, `VaultFinalizeExit`,
    `PQAssetVault.finalizeExit`) require `unbindMatured(pending) == true`
    (reverting `ErrUnbindNotElapsed` otherwise), and all pre-expiry guard
    interventions (`GuardUnbindCancel`, `CancelAndRotateOwner`,
    `CancelAndTransfer`, `EvacuateToCold`, `VaultCancelExit`, and
    `PQAssetVault.evacuateToCold` / `cancelExit`) remain valid while the exact
    logical complement `!unbindMatured(pending)` holds (`blockTimestamp <
    pending.expiresAt || blockHeight < pending.startHeight + MIN_UNBIND_BLOCKS`).
  * `INITIATE` MUST snapshot `requestId`, `owner`, `generation`,
    `guardSchemeId` (via checked `§13.8` adapter), and the guard's live
    `ICipherRegistry(0x670001).quarantineEpoch(guardSchemeId)`, set `startedAt =
    ctx.BlockCtx.BlockTimeStamp`, `expiresAt = startedAt + 7,776,000` (checked
    `uint64` addition), and `startHeight = blockHeight` (requiring `startHeight +
    MIN_UNBIND_BLOCKS` not to overflow `uint64`), and set `irrevocable = true`
    if the guard scheme is currently `TIER_3_QUARANTINED`. An outstanding
    `PendingUnbind` MUST NOT be overwritten, renewed, shortened, or extended.
  * **Owner cancellation and owner-transfer cancellation MUST NOT be
    supported.** While `pending` is active, **all ordinary mutations are
    frozen**: deny all `GuardedBucketOpV2` operations (ops `1–10`: `UNSTAKE`,
    `WITHDRAW`, `TRANSFER`, `CHANGE_CANDIDATE`, `RESTAKE`, `ROTATE`,
    `INTENT_TO_REVOKE`, `REVOKE`, `ENDORSE`, `SET_REWARD_PIN`), all Class A
    ordinary withdrawals/rotations/deposits (`VaultWithdraw`,
    `VaultRotateOwner`, `VaultRotateGuard`, `VaultAddDeposit`), and all
    guard-only revocations (`VaultRevokeSignatures`). This prevents transfers,
    rotations, nonce churn, or restakes from indirectly cancelling, stalling, or
    delaying an admitted recovery.
  * **Class A `ownerPQConfirmed` non-cancellation:** When
    `vault.ownerPQConfirmed == true`, Class A `VaultCancelExit` MUST always fail
    (`ErrOwnerIsPQOnly`), even with a healthy `TIER_2_ANCHOR` guard. When
    `vault.ownerPQConfirmed == false`, a healthy `TIER_2_ANCHOR` guard MAY
    execute `VaultCancelExit(requestId)` under §13.3 to block forged
    classical-owner DoS exits (even if a forged classical key subsequently
    flipped live `IPQKeyRegistry(0x640001).isPQOnly(owner)` without guard
    co-signature).
* **`GuardUnbindCancel(requestId)` exact branches (Class B, and mirrored by
  Class A `VaultCancelExit(requestId)` when `ownerPQConfirmed == false`):** On
  Class B, after checking live `ICipherRegistry(0x670001)` eligibility
  (`TIER_2_ANCHOR` required), signature over `GUARD_CANCEL` (bound to exact
  `generation`, `guardNonce`, and `requestId`), `_anchorRing` membership, and
  `deadline`, `GuardUnbindCancel` evaluates these exhaustive, mutually exclusive
  branches:
  1. `requestId >= nextRequestId` → revert `ErrFutureRequestId`.
  2. `pending` present AND `pending.requestId == requestId` AND
     `!unbindMatured(pending)` (`blockTimestamp < pending.expiresAt ||
     blockHeight < pending.startHeight + MIN_UNBIND_BLOCKS`) AND
     `pending.irrevocable == false` AND
     `currentQuarantineEpoch == pending.quarantineEpoch` → clear `pending`,
     set `cancelCooldown = blockTimestamp + POST_CANCEL_COOLDOWN`
     (`86,400` consensus seconds = 24 hours), and increment `guardNonce` by
     `1`. Persist `cancelCooldown` across rotations, transfers, and tombstones
     so counter churn cannot erase it. (If invoked as Class B atomic
     `CancelAndRotateOwner` / `CancelAndTransfer` under §13.4, atomically
     rotate `owner` / transfer and set `unbindDelay := newUnbindDelay` /
     optional `newGuard` in the same snapshot while still setting
     `POST_CANCEL_COOLDOWN`.)
  3. `pending` present AND `pending.requestId == requestId` AND
     (`pending.irrevocable == true` OR
     `currentQuarantineEpoch != pending.quarantineEpoch`) → revert
     `ErrGuardQuarantined` (a request initiated under quarantine or touched by
     any subsequent quarantine permanently disables guard veto, even if a later
     profile restores eligibility).
  4. `pending` present AND `pending.requestId == requestId` AND
     `unbindMatured(pending)` (`blockTimestamp >= pending.expiresAt &&
     blockHeight >= pending.startHeight + MIN_UNBIND_BLOCKS`) → revert
     `ErrUnbindElapsed`.
  5. `pending` present AND `pending.requestId != requestId` (stale
     `requestId < pending.requestId`) → revert `ErrStaleRequestId` (MUST NOT
     alter the active `pending` or `cancelCooldown`).
  6. `pending` absent AND `requestId < nextRequestId` → fail deterministically
     without state writes (repeated cancellation of a consumed request fails
     cleanly with no writes so `guardNonce` cannot be burned after consumption).

#### 13.3 Class A Vault state machine and operations

Class A vaults enforce the following normative state transitions using the
dual-clock window (`UNBIND_DELAY_SECONDS = 7,776,000` consensus seconds AND
`MIN_UNBIND_BLOCKS = 2,592,000` blocks):

| State | Permitted Actions | Forbidden Actions |
|---|---|---|
| `Active` | `VaultAddDeposit` (owner), `VaultWithdraw` (co-signed), `VaultRotateOwner` (co-signed), `VaultRotateGuard` (co-signed), `VaultConfirmOwnerPQ` (co-signed), `VaultRevokeSignatures` (guard-only while `TIER_2_ANCHOR`), `EvacuateToCold` (guard-only while `TIER_2_ANCHOR` & `coldRecoveryRecipient` set), `VaultInitiateExit` (owner; subject to `cancelCooldown` iff `ownerPQConfirmed == false` and guard not `TIER_3_QUARANTINED`) | `VaultFinalizeExit`, `VaultCancelExit`, any unilateral Guard withdrawal/transfer to arbitrary address, any Guard op while quarantined |
| `Unbinding` | `EvacuateToCold` (guard-only strictly if `!unbindMatured(pending)`, `TIER_2_ANCHOR`, `irrevocable == false`, unchanged `quarantineEpoch`, and `coldRecoveryRecipient` set), `VaultCancelExit` (guard-only strictly if `ownerPQConfirmed == false`, `!unbindMatured(pending)`, `TIER_2_ANCHOR`, `irrevocable == false`, and unchanged `quarantineEpoch`), `VaultFinalizeExit` (permissionless once `unbindMatured(pending)`, paying `payoutRecipient` = `coldRecoveryRecipient` or `PQ_ONLY` owner) | `VaultAddDeposit`, `VaultWithdraw`, `VaultRotateOwner`, `VaultRotateGuard`, `VaultConfirmOwnerPQ`, `VaultRevokeSignatures`, `VaultInitiateExit`, any Owner cancellation/extension, any Guard `VaultCancelExit` when `ownerPQConfirmed == true` (`ErrOwnerIsPQOnly`) |
| `Closed` | None (vault deleted; `BucketGuardV2` tombstone retained so `vaultIndex` and counters are never reused) | All actions (`ErrVaultClosed`) |

```mermaid
stateDiagram-v2
    direction LR
    state "Active (Owner + Guard)" as Active
    state "Unbinding (requestId, expiresAt, startHeight)" as Unbinding
    state "Closed (Deleted + Tombstone)" as Closed

    [*] --> Active: VaultCreate (PQ_ONLY owner OR immutable coldRecoveryRecipient + Guard PoP)
    Active --> Active: VaultAddDeposit / Co-signed Partial VaultWithdraw / VaultRotateOwner / VaultRotateGuard / VaultConfirmOwnerPQ / Guard VaultRevokeSignatures
    Active --> Closed: Co-signed Full VaultWithdraw (to recipient)
    Active --> Closed: Guard EvacuateToCold (100% to coldRecoveryRecipient)
    Active --> Unbinding: Owner VaultInitiateExit (7,776,000s + 2,592,000 blocks, quarantineEpoch snapshot)
    Unbinding --> Active: Guard VaultCancelExit (ONLY if ownerPQConfirmed == false, !unbindMatured, TIER_2_ANCHOR)
    Unbinding --> Closed: Guard EvacuateToCold (non-quarantined, !unbindMatured, 100% to coldRecoveryRecipient)
    Unbinding --> Closed: VaultFinalizeExit (unbindMatured, 100% to payoutRecipient)
    Closed --> [*]
```

Normative rules for Class A:

1. **Creation, post-break custody precondition, `ownerPQConfirmed`, minimum
   balance, and race-free Proof of Possession (PoP).** `VaultCreate` MUST carry
   an initial deposit `>= MIN_VAULT_BALANCE` (set in `ParamsV2` to prevent
   dust-vault state spam) and a `Guard` SLH-DSA `acceptSig` (PoP) over
   `VAULT_ACCEPT`, passing §13.8 execution-position `ICipherRegistry(0x670001)`
   eligibility (`TIER_2_ANCHOR`). `VaultCreate` MUST ALSO enforce either (a)
   `IPQKeyRegistry(0x640001).isPQOnly(owner) == true` at execution position
   (recording `vault.ownerPQConfirmed = true`), OR (b) a non-zero, immutable
   `coldRecoveryRecipient` (hash-hidden cold `0x` or `PQ_ONLY` account) is
   committed in `VAULT_ACCEPT` (recording `vault.ownerPQConfirmed = false`;
   reverting `ErrUnsafeClassACustody` if neither holds). `VaultCreate` sets
   `boundHeight = blockHeight` and immutable `firstBoundHeight = blockHeight`.
   To avoid offline signing races against global `totalVaultCount`,
   `VaultCreate`'s `VAULT_ACCEPT` binds to `vaultIndex = 0`, `owner`,
   `coldRecoveryRecipient`, and `ownerTxNonce` (the exact account nonce of the
   `VaultCreate` outer transaction, known offline, or via `Type 0x05` after
   `registerWithProof`), with `generation = 1`, `unbindDelay =
   UNBIND_DELAY_SECONDS`, `algID`, `publicKey`, and `callHash = 0^64`.
2. **Co-signed operations (requiring `Owner` authorization + execution-position
   `TIER_2_ANCHOR` `Guard` SLH-DSA signature over `VAULT_CALL`, permitted ONLY
   in `Active`):**
   * `VaultWithdraw(amount, recipient)` (`op = 1`): transfers an explicit
     `amount` (`> 0` and `<= balance`) atomically to `recipient` (MUST NOT be
     zero address, `vaultPool`, or any native protocol address listed in §6)
     with zero protocol waiting period. If
     `0 < balance - amount < MIN_VAULT_BALANCE`, the action MUST revert with
     `ErrBelowMinBalance`. If `balance - amount == 0`, the vault transitions to
     `Closed` (deleting `VaultBucket` and writing a tombstone with
     `firstBoundHeight = 0`).
   * `VaultRotateOwner(newOwner)` (`op = 2`): atomically updates `owner` (MUST
     differ from current `owner`, non-zero, have no contract code unless
     `PQ_ONLY`, not be a native protocol address, and if `coldRecoveryRecipient`
     is empty, `IPQKeyRegistry(0x640001).isPQOnly(newOwner)` MUST be `true`),
     updates `vault.ownerPQConfirmed = IPQKeyRegistry(0x640001).isPQOnly(newOwner)`,
     preserves `firstBoundHeight` and immutable `coldRecoveryRecipient`, and
     increments `generation` and `guardNonce`.
   * `VaultRotateGuard(newGuard)` (`op = 3`): verifies incoming guard is
     `TIER_2_ANCHOR` via §13.8, validates its `VAULT_ACCEPT` PoP (using the
     actual `vaultIndex`, `ownerTxNonce = 0`, and `callHash = SHA-512(VAULT_CALL)`),
     updates `boundHeight = blockHeight` while preserving `firstBoundHeight`,
     and increments `generation` and `guardNonce`.
   * `VaultConfirmOwnerPQ` (`op = 6`): co-signed `(owner + guard)`
     acknowledgment that an existing classical `owner` has legitimately upgraded
     to `PQ_ONLY`. Requires `vault.ownerPQConfirmed == false` and live
     execution-position `IPQKeyRegistry(0x640001).isPQOnly(owner) == true`
     (authenticating `owner` via `PQ_ONLY` key policy, never classical ECDSA);
     sets `vault.ownerPQConfirmed = true` and increments `guardNonce` by `1`
     (leaving `generation`, `boundHeight`, and `firstBoundHeight` unchanged).
3. **Unilateral `Owner` actions:**
   * `VaultAddDeposit`: caller MUST be `owner`; permitted ONLY in `Active`.
     **MUST revert with `ErrVaultUnbinding` in `Unbinding`** so fresh deposits
     cannot inherit an already-elapsed cooldown window.
   * `VaultInitiateExit`: authenticated by `owner` (outer sender or detached
     inner signature over `IoTeX-PQ-Vault-Recovery-v1` via a healthy `Type 0x05`
     sponsor). If `vault.ownerPQConfirmed == false` AND the guard scheme is not
     `TIER_3_QUARANTINED`, requires `blockTimestamp >= cancelCooldown`
     (`ErrCancelCooldown`); when `vault.ownerPQConfirmed == true` or the guard
     scheme is `TIER_3_QUARANTINED`, `cancelCooldown` is bypassed
     unconditionally. Transitions `Active -> Unbinding` with `requestId =
     nextRequestId`, `nextRequestId += 1`, `payoutRecipient =
     (coldRecoveryRecipient != 0 ? coldRecoveryRecipient : owner)`, `startedAt =
     blockTimestamp`, `expiresAt = startedAt + UNBIND_DELAY_SECONDS`,
     `startHeight = blockHeight`, `quarantineEpoch` snapshotted from
     `ICipherRegistry(0x670001).quarantineEpoch(schemeId)`, and `irrevocable =
     (tier == TIER_3_QUARANTINED)`. Reserves `generation < 2^64 - 1`. Reverts
     with `ErrAlreadyUnbinding` if already `Unbinding`.
   * `VaultFinalizeExit`: callable by **any** account once
     `unbindMatured(pending)` holds (`blockTimestamp >= expiresAt &&
     blockHeight >= startHeight + MIN_UNBIND_BLOCKS`, regardless of registry
     tier or sponsor identity). Credits the entire remaining balance
     **exclusively to the recorded `payoutRecipient` (`coldRecoveryRecipient`
     when set, otherwise the verified `PQ_ONLY` `owner` snapshot — NEVER an
     exposed classical ECDSA owner)** and **permanently closes and deletes the
     `VaultBucket`** while retaining a `BucketGuardV2` tombstone (`algID = 0`,
     `publicKey = empty`, `firstBoundHeight = 0`, `boundHeight = blockHeight`,
     `generation += 1`, `pending = nil`, while `guardNonce`, `nextRequestId`,
     and `cancelCooldown` are preserved).
   * Owner-initiated exit cancellation is forbidden to eliminate indirect
     recovery-stall and nonce-churn vectors.
4. **Unilateral `Guard` actions:**
   * `VaultRevokeSignatures` (`op = 4`): permitted ONLY in `Active` when the
     guard scheme is `TIER_2_ANCHOR`. `Guard` MAY unilaterally increment
     `guardNonce` (submitted by any gas sponsor) to invalidate outstanding
     unexecuted pre-signed ops. MUST NOT move funds or alter `owner`.
   * `EvacuateToCold` (`op = 5`, post-break emergency escape): permitted
     in `Active`, OR in `Unbinding` strictly when `!unbindMatured(pending)`,
     `pending.irrevocable == false`, AND `currentQuarantineEpoch ==
     pending.quarantineEpoch`. Requires non-empty immutable
     `coldRecoveryRecipient`, execution-position `TIER_2_ANCHOR` `Guard` SLH-DSA
     signature over `VAULT_CALL` (binding `vaultIndex`, `generation`,
     `guardNonce`, `coldRecoveryRecipient`, and active `pending.requestId` if
     `Unbinding`), and atomically transfers **100%** of remaining vault balance
     exclusively to `coldRecoveryRecipient` and closes the vault (`Closed`
     tombstone, `firstBoundHeight = 0`, `boundHeight = blockHeight`,
     `generation += 1`, `guardNonce += 1`). Must fail closed on any quarantine
     condition so `IIP-67` delayed recovery is never bypassed.
   * `VaultCancelExit(requestId)` (classical-owner DoS defense): permitted ONLY
     in `Unbinding` when `vault.ownerPQConfirmed == false` (reverting
     `ErrOwnerIsPQOnly` **ONLY** when `vault.ownerPQConfirmed == true` — NEVER
     by reading bare live `IPQKeyRegistry(0x640001).isPQOnly(owner)` alone),
     `!unbindMatured(pending)`, `pending.irrevocable == false`,
     `currentQuarantineEpoch == pending.quarantineEpoch`, and the guard scheme
     is `TIER_2_ANCHOR`. Verified under dedicated context
     `IoTeX-PQ-Vault-ExitCancel-v1` (`VAULT_EXIT_CANCEL`) following the exact
     6-branch discipline of §13.2: clears `pending` (`Unbinding -> Active`),
     sets `cancelCooldown = blockTimestamp + POST_CANCEL_COOLDOWN` (`86,400` s),
     and increments `guardNonce` by `1`. Thus a forged classical ECDSA signature
     cannot DoS-close an active Class A vault (nor disable `VaultCancelExit` by
     unilaterally registering a PQ key in `0x640001`), while an honest owner who
     upgrades to `PQ_ONLY` can co-sign `VaultConfirmOwnerPQ` (`op = 6`) or
     `VaultRotateOwner` (`op = 2`) with `Guard` to latch `ownerPQConfirmed =
     true` and permanently guarantee `Owner > Guard` uncancellable exit.
   * All other unilateral `Guard` actions MUST fail with `ErrUnauthorizedOperator`.

#### 13.4 Class B recovery, quarantine non-downgrade invariant, IIP-59 isolation, and IIP-68 composition

For Class B (personal staking buckets), Stage 2 (`QSBHarmonizeHeight`) preserves
`unbindDelay = 0` (healthy hard lock) as the default and supports an opt-in
`unbindDelay = UNBIND_DELAY_SECONDS` (`7,776,000` s, paired with
`MIN_UNBIND_BLOCKS = 2,592,000` blocks) healthy recovery policy committed inside
`BindBucketGuardV2` / `ACCEPT_B_V2` (modifiable thereafter **only** via a
healthy guard-signed atomic `CancelAndRotateOwner` / `CancelAndTransfer` under
§13.2).

* **Quarantine non-downgrade invariant (NEVER hand a bunker bucket back to a
  classical ECDSA owner or bare live `isPQOnly(owner)`):**
  * At bind/rotation time (while the primary guard is healthy `TIER_2_ANCHOR`),
    `ACCEPT_B_V2` MUST commit a 64-byte `recoveryCommit`:
    1. `recoveryCommit = SHA-512(uint16_be(algID2) || pk2)`, where `(algID2, pk2)`
       is an independent backup post-quantum anchor key from a **distinct hash
       family** (e.g., `0x0022` `SLH-DSA-SHAKE-192s` vs `0x0012`
       `SLH-DSA-SHA2-192s`, or a future distinct-family `TIER_2_ANCHOR` backup
       scheme registered in `0x670001`), OR
    2. `recoveryCommit = bytes64(0)` (`0^64`, 64 zero bytes), explicitly opting
       out of a backup anchor — with the **mandatory normative consequence**
       that if the bucket's primary guard scheme enters `TIER_3_QUARANTINED`,
       the bucket remains **frozen** rather than reverting to classical ECDSA
       or bare live `isPQOnly(owner)` control (rescuable only by a future
       post-quantum governance/hardfork migration; frozen funds can be rescued
       by hard fork, whereas stolen funds cannot).
  * Under primary scheme quarantine (`TIER_3_QUARANTINED`), **both
    `GuardUnbindInitiate` and `GuardUnbindFinalize` MUST ONLY succeed via the
    backup-anchor path below** (and `GuardUnbindFinalize` MUST enforce this
    same gate whenever `pending.irrevocable == true`, the guard scheme is
    `TIER_3_QUARANTINED` at finalize height, OR `currentQuarantineEpoch !=
    pending.quarantineEpoch`, closing mid-window quarantine transitions):
    * **Backup-anchor signature from `pk2` matching `recoveryCommit`:**
      `recoveryCommit != bytes64(0)`, constant-time
      `SHA-512(uint16_be(algID2) || pk2) == recoveryCommit`, `algID2` belongs to a
      **hash family distinct from `guardSchemeId`** (under `ParamsV2` where
      `guardSchemeId = 0x0012` uses `SHA-2`, `algID2` MUST be a non-`SHA-2`
      backup anchor such as `0x0022` `SLH-DSA-SHAKE-192s`, not merely
      `algID2 != guardSchemeId`), and live execution-position
      `ICipherRegistry(0x670001).getScheme(algID2).tier == SchemeTier.TIER_2_ANCHOR`.
      The caller supplies a valid pure signature by `pk2` over `BUCKET_RECOVERY`
      (`ctx = IoTeX-PQ-Bucket-Recovery-v1`, `recoveryOp = 1` for
      `GuardUnbindInitiate` and `recoveryOp = 2` for `GuardUnbindFinalize`),
      committing `recoveryNewOwner(20)` where
      `IPQKeyRegistry(0x640001).isPQOnly(recoveryNewOwner) == true` (upon
      `GuardUnbindFinalize`, `bucket.owner` is atomically set to
      `recoveryNewOwner` as the guard clears to a tombstone, so the bucket
      never lands under an unguarded classical ECDSA owner).
  * Bare live `IPQKeyRegistry(0x640001).isPQOnly(owner)` MUST **NOT** authorize
    quarantine `GuardUnbindInitiate` or `GuardUnbindFinalize` (a compromised
    classical ECDSA key could unilaterally flip `owner` to `PQ_ONLY` in
    `0x640001` and drain a quarantined bucket that had `recoveryCommit == 0`).
    If `recoveryCommit == bytes64(0)` or the `pk2` backup-anchor check fails
    under quarantine, `GuardUnbindInitiate` and `GuardUnbindFinalize` MUST
    revert with `ErrQuarantineFrozenClassicalOwner` (`239`), keeping the bucket
    **frozen** (rescuable only by hard fork).
* **Dual-clock recovery lifecycle & cancel-loop defense:**
  Using `ctx.BlockCtx.BlockTimeStamp` and `blockHeight`:
  * `GuardUnbindInitiate` (no active `pending`; `generation < 2^64 - 1`):
    * **Quarantine path (`TIER_3_QUARANTINED`):** Bypasses `unbindDelay == 0`
      and `cancelCooldown`, requires a valid backup-anchor `pk2` signature
      matching `recoveryCommit` (`recoveryCommit != bytes64(0)`, distinct hash
      family, `algID2` `TIER_2_ANCHOR`, `isPQOnly(recoveryNewOwner) == true`,
      reverting `ErrQuarantineFrozenClassicalOwner` otherwise), records
      `backupAlgID = algID2` and `payoutRecipient = recoveryNewOwner`, and
      creates `PendingUnbind` with `irrevocable = true`.
    * **Healthy opt-in path (`TIER_2_ANCHOR`):** Owner-authenticated (outer
      sender or detached `BUCKET_RECOVERY` signature under a healthy `Type 0x05`
      sponsor), requires `unbindDelay > 0` AND
      `blockTimestamp >= cancelCooldown` (`ErrCancelCooldown`), creating
      `PendingUnbind` with `irrevocable = false` and `backupAlgID = 0`.
    * Both paths set `requestId = nextRequestId`, `nextRequestId += 1`,
      `startedAt = blockTimestamp`, `expiresAt = startedAt + 7,776,000`,
      `startHeight = blockHeight`, and `quarantineEpoch` snapshot from
      `0x670001`.
  * `GuardUnbindCancel(requestId)` (guard-signed over `GUARD_CANCEL`,
    sponsorable) is valid iff `!unbindMatured(pending)`, the guard is currently
    `TIER_2_ANCHOR`, `pending.irrevocable == false`, AND
    `currentQuarantineEpoch == pending.quarantineEpoch`. It clears `pending`,
    increments `guardNonce`, and sets `cancelCooldown = blockTimestamp +
    POST_CANCEL_COOLDOWN` (`86,400` consensus seconds = 24 hours), persisted
    across rotations, transfers, and tombstones so a compromised ECDSA key
    cannot trap the bucket in an alternating `INITIATE`/`CANCEL` liveness loop.
  * **Atomic `CancelAndRotateOwner` (and `CancelAndTransfer`):** A
    healthy `SLH-DSA Guard` (`TIER_2_ANCHOR`) MAY execute `CancelAndRotateOwner`
    (or `CancelAndTransfer`) while `PendingUnbind` is active
    (`!unbindMatured(pending)`, `pending.irrevocable == false`,
    `currentQuarantineEpoch == pending.quarantineEpoch`, signed under
    `IoTeX-PQ-Bucket-CancelEscape-v1` plus incoming `ACCEPT_B_V2` PoP if
    installing a replacement guard). In a single atomic snapshot—only after
    verifying all preconditions and `IIP-68` encumbrance checks (`OPEN`/`WON`
    `IIP-68` buckets forbid transfer, so `CancelAndRotateOwner` is the permitted
    escape without changing principal or lock `L`)—it clears `pending`, rotates
    `owner` to a clean `PQ_ONLY` or unexposed cold address, sets
    `unbindDelay := newUnbindDelay` (`0` or `UNBIND_DELAY_SECONDS`, committed in
    `GUARD_CANCEL_ESCAPE`), optionally updates `guard` + `recoveryCommit` or
    `rewardPin` (updating `boundHeight = blockHeight` when rotating the key
    while preserving immutable `firstBoundHeight`), sets
    `cancelCooldown = blockTimestamp + POST_CANCEL_COOLDOWN` (`86,400` s), and
    increments `guardNonce` and `generation` once. Any failure rolls back
    cleanly, preserving `pending` and all counters.
  * `GuardUnbindFinalize` is valid iff `unbindMatured(pending)` holds
    (`blockTimestamp >= pending.expiresAt && blockHeight >= pending.startHeight
    + MIN_UNBIND_BLOCKS`), the bucket passes the `IIP-68` `BountyGuard`
    non-bypass rule below, AND—whenever `pending.irrevocable == true`, the guard
    scheme is currently `TIER_3_QUARANTINED`, or `currentQuarantineEpoch !=
    pending.quarantineEpoch`—the backup-anchor `pk2` gate passes (valid `pk2`
    signature matching `recoveryCommit` with `isPQOnly(recoveryNewOwner) ==
    true`, setting `bucket.owner := recoveryNewOwner`; if `recoveryCommit ==
    bytes64(0)` or `pk2` fails, MUST revert with
    `ErrQuarantineFrozenClassicalOwner`, keeping the bucket frozen). For a
    healthy non-quarantined opt-in finalize (`irrevocable == false`, guard
    scheme still `TIER_2_ANCHOR`, `currentQuarantineEpoch ==
    pending.quarantineEpoch`), finalization is permissionless. It transitions
    `BucketGuardV2` to a tombstone (`algID = 0`, `publicKey = empty`,
    `firstBoundHeight = 0`, `boundHeight = blockHeight`, `pinAutoStake = false`,
    `rewardPinRecipient = empty`, `recoveryCommit = empty`, `generation += 1`,
    `pending = nil`, while `guardNonce`, `nextRequestId`, and `cancelCooldown`
    are retained).
* **Pending-request freeze on Class B:** While `PendingUnbind` is active, **all
  ordinary `GuardedBucketOpV2` operations (`op = 1–10`: `UNSTAKE`, `WITHDRAW`,
  `TRANSFER`, `CHANGE_CANDIDATE`, `RESTAKE`, `ROTATE`, `INTENT_TO_REVOKE`,
  `REVOKE`, `ENDORSE`, `SET_REWARD_PIN`) are denied** (`ErrPendingRecoveryFreeze`;
  only healthy `GuardUnbindCancel` or atomic `CancelAndRotateOwner` /
  `CancelAndTransfer` may resolve a non-quarantined pending request). This
  ensures no ordinary mutation can indirectly cancel or delay recovery.
  Re-binding a cleared Class B tombstone preserves `generation`, `guardNonce`,
  `nextRequestId`, and `cancelCooldown`, and commits fresh `unbindDelay` and
  `recoveryCommit` values in the new `ACCEPT_B_V2` PoP.
* **Independence from PoS timers and `IIP-68` `BountyGuard` non-bypass:**
  Completing `GuardUnbindFinalize` on Class B clears only the guard; it does
  NOT withdraw principal, begin an unstake, or bypass native staking maturity,
  `autoStake`, or the native withdrawal waiting period. Furthermore, **Class B
  buckets encumbered by an active `IIP-68` `BountyGuard` lock (`OPEN` or
  `WON`) CANNOT bypass `lockUntilBlock` (`L`) or pending bounty commitments via
  `GuardUnbindFinalize`**:
  * The dual-clock recovery timer (`7,776,000` s + `2,592,000` blocks) and the
    bounty height lock `L` are independent; neither truncates the other.
  * An `OPEN` bounty can be recovery-closed only at `height >= L` after bounded
    pruning leaves zero live commitments; a `WON` bounty CANNOT be
    recovery-closed and MUST wait for permissionless `RELEASE` to `PAID` at
    `height >= L` (preserving winner escrow). Recovery may affect only residual
    owner balances thereafter and MUST obey ordinary Class B maturity and
    withdrawal delays. Quarantine of the bounty challenge scheme alone does NOT
    quarantine the authorization guard.
* **IIP-59 auto-compounding, `DepositToStake`, and guarded `rewardRecipient`
  pinning:** While a Class B bucket has an active `PendingUnbind`,
  `DepositToStake` and IIP-59 `AddDepositForCompound` remain permitted,
  increasing only protected principal and preserving `pending`, `guardNonce`,
  `nextRequestId`, `expiresAt`, `startHeight`, candidate, duration, and
  `autoStake` settings (never reverting an epoch reward batch and never altering
  voting/reward eligibility). Additionally, Class B
  `BindBucketGuardV2` (`ACCEPT_B_V2`), `SET_REWARD_PIN` (`GuardedBucketOpV2`
  `op = 10`), `TRANSFER` (`op = 3` with `newGuard`), and `CancelAndRotateOwner`
  MAY pin a bucket's reward routing (`pinAutoStake = true` enforced compounding
  into the guarded bucket, or an explicit hash-hidden / `PQ_ONLY`
  `rewardPinRecipient`). When pinned, shared reward accounting and settlement
  layers MUST enforce the per-bucket pin (rejecting or ignoring ECDSA
  account-level `SetVoterRewardDestination` / AutoDeposit overrides for that
  bucket and segregating attribution from any unguarded buckets owned by the
  same account). Quarantine cannot redirect already-earned liabilities or
  `IIP-68` winner escrow.
* **Post-quantum destination alignment (IIP-64):** Under `ParamsV1`/`ParamsV2`,
  `GuardedBucketOp` / `GuardedBucketOpV2` credits 20-byte addresses. Full
  end-to-end post-quantum migration of Class B funds relies on IIP-64
  (`Type 0x05` / `PQ_ONLY` accounts) or migrating into a newly guarded bucket;
  future parameter versions MAY admit extended IIP-64 address formats directly
  in `recipient` without changing the length-prefixed transcript layout (§6).

#### 13.5 Class A and Stage 2 transcript domain separation

Stage 2 Class B (`CALL-v2`, `ACCEPT_B_V2`, §7), Class A, recovery, and companion
ERC-20 vaults each use dedicated FIPS 205 contexts, preventing any cross-stage,
cross-class, or cross-purpose signature replay:

| Message | Signed by | `ctx` (ASCII) |
|---|---|---|
| `CALL-v2` (§7) | Class B `Guard` key (SLH-DSA) | `IoTeX-PQ-Bucket-Call-v2` (23 bytes) |
| `ACCEPT_B_V2` (§7) | incoming Class B `Guard` key (SLH-DSA) | `IoTeX-PQ-Bucket-Accept-v2` (25 bytes) |
| `VAULT_CALL` | Class A `Guard` key (SLH-DSA) | `IoTeX-PQ-Vault-Call-v1` (22 bytes) |
| `VAULT_ACCEPT` | incoming Class A `Guard` key (SLH-DSA) | `IoTeX-PQ-Vault-Accept-v1` (24 bytes) |
| `VAULT_EXIT_CANCEL` | Class A `Guard` key (SLH-DSA, when `ownerPQConfirmed == false`) | `IoTeX-PQ-Vault-ExitCancel-v1` (28 bytes) |
| `GUARD_CANCEL` | Class B `Guard` key (SLH-DSA) | `IoTeX-PQ-Bucket-Cancel-v1` (25 bytes) |
| `GUARD_CANCEL_ESCAPE` | Class B `Guard` key (SLH-DSA) | `IoTeX-PQ-Bucket-CancelEscape-v1` (31 bytes) |
| `BUCKET_RECOVERY` | detached Class B `Owner` auth (IIP-64) or backup anchor `pk2` (`recoveryCommit`) | `IoTeX-PQ-Bucket-Recovery-v1` (27 bytes) |
| `VAULT_RECOVERY` | detached Class A `Owner` auth (IIP-64) | `IoTeX-PQ-Vault-Recovery-v1` (26 bytes) |
| `ERC20_VAULT_CALL` | `PQAssetVault` `Guard` / detached PQ owner auth (§13.7, `0x64000B` `0x02` frame) | `IoTeX-PQ-ERC20Vault-v1` (22 bytes) |

Using the canonical big-endian encoding rules of §7 (where `(N)` always denotes
exact byte width, `uint256` is fixed 32-byte big-endian, and `bytes(x)` is
`uint32_be(len(x)) || x`; `bucketClass` is `uint32` with value `1` for Class A
and `2` for Class B; `CALL-v2` and `ACCEPT_B_V2` are as defined in §7):

```
VAULT_CALL          = qsbDomain(32) || uint32 bucketClass || uint64 vaultIndex
                    || owner(20) || guardKeyID(32) || uint64 generation
                    || uint64 guardNonce || uint64 deadline
                    || uint64 anchorHeight || anchorHash(32) || uint32 op
                    || uint256 amount || bytes(recipient) || bytes(newOwner)
                    || uint8 hasNewGuard || [uint32 algID || bytes(publicKey)]   // iff hasNewGuard == 0x01
                    || uint64 requestId                                          // non-zero only if op == 5 in Unbinding
                    || bytes(sponsor)

VAULT_ACCEPT        = qsbDomain(32) || uint32 bucketClass || uint64 vaultIndex
                    || uint64 ownerTxNonce || uint64 newGeneration || resultingOwner(20)
                    || bytes(coldRecoveryRecipient) || uint64 unbindDelay
                    || uint32 algID || bytes(publicKey) || callHash(64)

VAULT_EXIT_CANCEL   = qsbDomain(32) || uint32 bucketClass || uint64 vaultIndex
                    || uint64 generation || uint64 guardNonce || uint64 requestId
                    || uint64 deadline || uint64 anchorHeight || anchorHash(32)
                    || bytes(sponsor)

ACCEPT_B_V2         = qsbDomain(32) || uint32 bucketClass || uint64 bucketIndex
                    || uint64 newGeneration || resultingOwner(20) || uint64 unbindDelay
                    || uint8 rewardPinFlag || bytes(rewardRecipient)
                    || uint32 algID || bytes(publicKey) || recoveryCommit(64)
                    || callHash(64)

GUARD_CANCEL        = qsbDomain(32) || uint32 bucketClass || uint64 bucketIndex
                    || uint64 generation || uint64 guardNonce || uint64 requestId
                    || uint64 deadline || uint64 anchorHeight || anchorHash(32)
                    || bytes(sponsor)

GUARD_CANCEL_ESCAPE = qsbDomain(32) || uint32 bucketClass || uint64 bucketIndex
                    || uint64 generation || uint64 guardNonce || uint64 requestId
                    || uint8 escapeMode || bytes(newOwner) || uint64 newUnbindDelay
                    || uint8 hasNewGuard
                    || [uint32 algID || bytes(publicKey) || recoveryCommit(64)]  // iff hasNewGuard == 0x01
                    || uint8 rewardPinFlag || bytes(rewardRecipient)
                    || uint64 deadline || uint64 anchorHeight || anchorHash(32)
                    || bytes(sponsor)

BUCKET_RECOVERY     = qsbDomain(32) || uint32 bucketClass || uint64 bucketIndex
                    || owner(20) || uint64 generation || uint64 requestSeq
                    || uint32 recoveryOp || bytes(recoveryNewOwner)
                    || bytes(sponsor) || uint64 anchorHeight
                    || anchorHash(32) || uint64 deadline

VAULT_RECOVERY      = qsbDomain(32) || uint32 bucketClass || uint64 vaultIndex
                    || owner(20) || uint64 generation || uint64 nextRequestId
                    || uint32 recoveryOp || bytes(sponsor) || uint64 anchorHeight
                    || anchorHash(32) || uint64 deadline
```

* **`VAULT_CALL` `op` values and field rules:** `1 = VAULT_WITHDRAW`,
  `2 = VAULT_ROTATE_OWNER`, `3 = VAULT_ROTATE_GUARD`,
  `4 = VAULT_REVOKE_SIGNATURES`, `5 = VAULT_EVACUATE_TO_COLD` (`recipient` MUST
  equal the immutable `coldRecoveryRecipient` committed at creation; `amount` is
  unused/zero because 100% of remaining vault balance is swept; `requestId` is
  `0` in `Active` and `pending.requestId` in `Unbinding`),
  `6 = VAULT_CONFIRM_OWNER_PQ` (co-signed `(owner + guard)` op setting
  `vault.ownerPQConfirmed = true` once live `isPQOnly(owner) == true`; `amount`,
  `recipient`, `newOwner`, `hasNewGuard`, and `requestId` MUST be zero/empty).
  Unused op-specific fields MUST be empty/zero (rejected in stateless
  validation, matching §9.1); `hasNewGuard` MUST be `0x00` or `0x01` (and `0x01`
  only for `op = 3`). `deadline`, `anchorHeight`, and `anchorHash` enforce the
  exact `_anchorRing` checks of §6 and §9.2. For co-signed ops
  (`op = 1, 2, 3, 6`), `sponsor` follows §6's explicit-sponsor or bearer binding
  when paired with a detached inner owner signature (signing `VAULT_CALL` under
  `owner`'s registered IIP-64 PQ key policy via `0x64000B` when
  `isPQOnly(owner) == true`, or canonical 65-byte low-`s` ECDSA over
  `SHA-256("IoTeX-PQ-Vault-OwnerAuth-v1" || VAULT_CALL)` when
  `isPQOnly(owner) == false` — noting `op = 6` requires `isPQOnly(owner) == true`,
  so classical ECDSA is always rejected on `op = 6` — or omitted when
  `outerSender == owner` with `sponsor == owner`); for guard-only `op = 4`,
  `op = 5`, `VAULT_EXIT_CANCEL`, `GUARD_CANCEL`, and `GUARD_CANCEL_ESCAPE`,
  `sponsor` follows §6's arbitrary-sponsor / bearer rules.
* **`GUARD_CANCEL_ESCAPE` fields:** `escapeMode` is `0x01` for
  `CancelAndRotateOwner` (in-place owner rotation preserving `IIP-68`
  `OPEN`/`WON` bounty state) and `0x02` for `CancelAndTransfer` (full
  `TransferStake` semantics, rejected on `IIP-68` `OPEN`/`WON` buckets); any
  other `escapeMode` value is rejected in stateless validation. `newUnbindDelay`
  MUST be in `{0, UNBIND_DELAY_SECONDS}`. When `hasNewGuard == 0x01`, the
  incoming guard's `ACCEPT_B_V2` binds `newGeneration = generation + 1`,
  `resultingOwner = newOwner`, `unbindDelay = newUnbindDelay`, `rewardPinFlag`,
  `rewardRecipient`, `algID`, `publicKey`, `recoveryCommit(64)`, and
  `callHash = SHA-512(GUARD_CANCEL_ESCAPE)`.
* **`BUCKET_RECOVERY` and `VAULT_RECOVERY` fields:** In `BUCKET_RECOVERY`,
  `recoveryOp = 1` for `GuardUnbindInitiate` (`requestSeq = nextRequestId`;
  `recoveryNewOwner` is empty for the healthy opt-in owner path, or 20-byte
  `PQ_ONLY` target owner for the quarantine backup-anchor `pk2` path) and
  `recoveryOp = 2` for quarantine backup-anchor `pk2` `GuardUnbindFinalize`
  (`requestSeq = pending.requestId`; `recoveryNewOwner` equals the 20-byte
  `PQ_ONLY` target owner matching `pending.payoutRecipient` when
  `pending.backupAlgID != 0`, or freshly committed `PQ_ONLY` owner if
  quarantine occurred mid-window). In `VAULT_RECOVERY`, `recoveryOp = 1` for
  detached owner-authenticated `VaultInitiateExit`.
* **`VAULT_ACCEPT.callHash` and `ACCEPT_B_V2.callHash`:** `0^64` (64 zero bytes)
  for `VaultCreate` / `BindBucketGuardV2`; `SHA-512(VAULT_CALL)` for
  `VaultRotateGuard`; `SHA-512(CALL-v2)` for Class B `ROTATE` / `TRANSFER` with
  `newGuard`; `SHA-512(GUARD_CANCEL_ESCAPE)` for `CancelAndRotateOwner` /
  `CancelAndTransfer` with `hasNewGuard == 0x01`.
* **Per-operation state write-set (normative):**

| Operation | `owner` | `publicKey` | `generation` | `guardNonce` | `nextRequestId` | `pending` | `cancelCooldown` | `firstBoundHeight` / `ownerPQConfirmed` |
|---|---|---|---|---|---|---|---|---|
| `VaultCreate` | set | set | `1` | `0` | `1` | `nil` | `0` | `firstBoundHeight := H`; `ownerPQConfirmed := isPQOnly(owner)` |
| `VaultAddDeposit` | — | — | — | — | — | `nil` | — | — |
| `VaultWithdraw` (partial, `Active` only) | — | — | — | `+1` | — | `nil` | — | — |
| `VaultWithdraw` (full, `Active` only) | deleted | `empty` | `+1` | `+1` | — | `nil` | — | `firstBoundHeight := 0` |
| `VaultRotateOwner` (`Active` only) | `newOwner` | — | `+1` | `+1` | — | `nil` | — | `firstBoundHeight` preserved; `ownerPQConfirmed := isPQOnly(newOwner)` |
| `VaultRotateGuard` (`Active` only) | — | `newKey` | `+1` | `+1` | — | `nil` | — | `firstBoundHeight` preserved |
| `VaultConfirmOwnerPQ` (`Active` only, co-signed) | — | — | — | `+1` | — | `nil` | — | `ownerPQConfirmed := true` (requires live `isPQOnly(owner) == true`) |
| `VaultRevokeSignatures` (`Active` only) | — | — | — | `+1` | — | `nil` | — | — |
| `EvacuateToCold` (`Active` or `!unbindMatured` non-quarantined `Unbinding`) | deleted | `empty` | `+1` | `+1` | — | `nil` | — | `firstBoundHeight := 0` |
| `VaultInitiateExit` | — | — | — | — | `+1` | set | — | — |
| `VaultCancelExit` (`ownerPQConfirmed==false`, `!unbindMatured`, active & eligible) | — | — | — | `+1` | — | `nil` | `ts+86400` | — |
| `VaultFinalizeExit` (`unbindMatured`, pays `payoutRecipient`) | deleted | `empty` | `+1` | — | — | `nil` | — | `firstBoundHeight := 0` |
| `GuardUnbindInitiate` (B; under quarantine requires `pk2` matching `recoveryCommit`) | — | — | — | — | `+1` | set | — | — |
| `GuardUnbindCancel` (B, `!unbindMatured`, active & eligible) | — | — | — | `+1` | — | `nil` | `ts+86400` | — |
| `CancelAndRotateOwner` / `CancelAndTransfer` (B, `!unbindMatured`, active & eligible) | `newOwner` | opt. `newKey` | `+1` | `+1` | — | `nil` | `ts+86400` | `firstBoundHeight` preserved |
| `GuardUnbindFinalize` (B, `unbindMatured`; under quarantine requires `pk2` matching `recoveryCommit`) | `recoveryNewOwner` (quarantine) | `empty` | `+1` | — | — | `nil` | — | `firstBoundHeight := 0` |
| Class B `GuardedBucketOpV2` ops `1–10` (`pending == nil`) | per §9.4 | per §9.4 | per §9.4 | `+1` | — | `nil` | — | per §9.4 (`firstBoundHeight` preserved except `0` on `clearGuard`) |

**Stage 2 (`ParamsV2`) wire, status, storage, and parameter allocations (aligned
with §9.5):**
* **`ActionCore` oneof tags (`66–75`):** `bindBucketGuardV2 = 66`,
  `guardedBucketOpV2 = 67`, `guardUnbindInitiate = 68`,
  `guardUnbindCancel = 69`, `guardCancelEscape = 70`,
  `guardUnbindFinalize = 71`, `vaultCreate = 72`, `vaultAddDeposit = 73`,
  `vaultOp = 74`, `vaultExit = 75` (alongside Stage 1's `59–60`).
* **`ReceiptStatus` codes (`225–240`):** `ErrClassMismatch = 225`,
  `ErrVaultUnbinding = 226`, `ErrVaultClosed = 227`,
  `ErrAlreadyUnbinding = 228`, `ErrUnbindNotElapsed = 229`,
  `ErrUnbindElapsed = 230`, `ErrCancelCooldown = 231`,
  `ErrStaleRequestId = 232`, `ErrFutureRequestId = 233`,
  `ErrBelowMinBalance = 234`, `ErrGuardQuarantined = 235`,
  `ErrPendingRecoveryFreeze = 236`, `ErrBountyEncumbered = 237`,
  `ErrUnsafeClassACustody = 238`,
  `ErrQuarantineFrozenClassicalOwner = 239`, `ErrOwnerIsPQOnly = 240`
  (alongside Stage 1's `216–221`; `ErrMaxTrackedTokensExceeded` is an EVM custom
  error on `PQAssetVault` `0x650001`).
* **`StakingNamespace` tags (`9–13`):** `9 = _bucketGuard` (Stage 1+),
  `10 = _vaultBucket`, `11 = _vaultGuard`, `12 = _vaultMeta` (Stage 2), and
  `13 = _anchorRing` (active from Stage 1 `QSBHeight`, §4).
* **Default `ParamsV2` values:** `UNBIND_DELAY_SECONDS = 7,776,000`,
  `MIN_UNBIND_BLOCKS = 2,592,000`, `POST_CANCEL_COOLDOWN = 86,400`,
  `MIN_VAULT_BALANCE = 100 IOTX` (`10^20` Rau), `MAX_TRACKED_TOKENS = 32`, and
  `G_QSB_CONTEXT_VIEW = 200` (flat gas for `QSBContextPrecompile` at `0x650002`,
  §11). `QSBSizeV2` entries, ABI selectors, and updated test vectors MUST be
  finalized in `ParamsV2` and `assets/iip-qsb/vectors/` before this IIP leaves
  Draft.

* **Mempool pre-verification and `eth_estimateGas` preflight (non-consensus):**
  The mempool admission policy of §9.6 extends to all Class A vault and Class B
  recovery actions: nodes SHOULD execute cheap state/counter/anchor/tier checks
  followed by SLH-DSA verification before admitting or gossiping 16–34 KB
  actions. Similarly, Web3 `eth_estimateGas` SHOULD run the same read-only
  preflight check and return an explicit RPC error for deterministically failing
  vault/guard calls rather than returning intrinsic gas. Web3 clients MUST check
  `receipt.status == 1` for success (native rejections may surface non-zero
  IoTeX `ReceiptStatus` codes such as `216–221` and `225–240`).

#### 13.6 Adversarial model summary

At the protocol layer, the chain observes `Owner`, `Guard (SLH-DSA)`, optional
Class B backup anchor `pk2` (`recoveryCommit`), and `ICipherRegistry(0x670001)`
tier status across four failure/adversary states:

1. **Compromised or adversarial `Owner`:** On Class B with a healthy guard,
   `Guard` cancels malicious recovery requests (`Guard > Owner`) across the
   dual-clock window (`7,776,000` s AND `2,592,000` blocks) and may atomically
   escape via `CancelAndRotateOwner` / `CancelAndTransfer` (including setting
   `unbindDelay = 0`), while `POST_CANCEL_COOLDOWN` (`86,400` s) blocks
   alternating `INITIATE`/`CANCEL` liveness griefing. Even if the primary guard
   scheme later enters `TIER_3_QUARANTINED`—and even if the compromised
   classical ECDSA owner unilaterally flips its account to `PQ_ONLY` in
   `0x640001`—the attacker can **never** unbind or claim a Class B bucket
   because quarantine recovery succeeds **only** with backup PQ anchor `pk2`
   matching the `recoveryCommit` committed while the guard was healthy
   (otherwise keeping the bucket frozen). On Class A, because `VaultCreate`
   requires either `isPQOnly(owner) == true` (setting `ownerPQConfirmed = true`)
   OR an immutable `coldRecoveryRecipient` (setting `ownerPQConfirmed = false`),
   a compromised classical `secp256k1` owner can **never** drain a Class A vault
   via 90-day exit, nor can it DoS-close an active vault or disable
   `VaultCancelExit` by flipping bare live `isPQOnly(owner)` in `0x640001`
   against a healthy `Guard` (which may `VaultCancelExit` while
   `ownerPQConfirmed == false` or `EvacuateToCold` to `coldRecoveryRecipient`),
   while `Guard` still can never redirect funds to an arbitrary address.
   Compromised ECDSA outer-account-nonce griefing against recovery relay is
   eliminated by detached inner owner signatures over healthy `Type 0x05`
   sponsors (§13.8).
2. **Adversarial or quarantined `Guard`:** On Class A, `Guard` cannot move
   funds to arbitrary addresses or alter `owner`; when `ownerPQConfirmed ==
   true` (either because `isPQOnly(owner) == true` at `VaultCreate` or after a
   co-signed `VaultConfirmOwnerPQ` / `VaultRotateOwner`), `Guard` cannot cancel
   or extend the dual-clock T+90-day cooldown (`Owner > Guard`). Across both
   classes, if the guard scheme enters `TIER_3_QUARANTINED` in
   `ICipherRegistry(0x670001)`, mathematical signature validity is overridden
   immediately: the quarantined guard loses all movement, rotation, transfer,
   revocation, evacuation, and cancellation authority (`quarantineEpoch`
   permanently disables veto for any affected request).
3. **Unavailable / lost `Guard`:** On Class A (and Class B when `unbindDelay > 0`
   under healthy cryptography, or under `TIER_3_QUARANTINED` when holding backup
   anchor `pk2` matching `recoveryCommit`), control is recovered after the
   dual-clock window (`7,776,000` consensus seconds AND `2,592,000` blocks). If
   a Class B bucket has `recoveryCommit == bytes64(0)` under
   `TIER_3_QUARANTINED`, it stays frozen for hardfork rescue.
4. **Lost / deprecated `Owner` (CRQC availability):** On Class B with a healthy
   `TIER_2_ANCHOR` guard, `Guard` retains full independent authority to manage
   and migrate funds without an ECDSA signature (and under primary scheme
   quarantine, backup PQ anchor `pk2` matching `recoveryCommit` recovers the
   bucket to a fresh `PQ_ONLY` owner). On Class A, losing the `Owner`
   credential freezes the vault unless `coldRecoveryRecipient` was committed and
   a healthy `Guard` executes `EvacuateToCold` (preventing unilateral external
   custodian seizure to arbitrary addresses).

#### 13.7 Multi-asset `ERC-20` Co-Custody Vault profile (`IPQAssetVault`, canonical companion contract)

To extend Class A Co-Custody Vault protection beyond native `IOTX` to **natively
issued `ERC-20` tokens on IoTeX** (including native stablecoins, tokenized
real-world assets, and institutional or AI-agent treasury tokens) —
settled purely on IoTeX Layer-1 without external custody wrappers — Draft 6
specifies a deterministic, non-upgradeable canonical companion EVM contract
profile **`PQAssetVault`** deployed at:

```
PQ_ASSET_VAULT_ADDR = 0x0000000000000000000000000000000000650001
```

`PQAssetVault` implements the normative `IPQAssetVault` interface below,
dispatching SLH-DSA (`0x0012`) guard signature verification through the IIP-64
verifier precompile (`0x000000000000000000000000000000000064000B`, shorthand
`0x64000B`) using the **version `0x02` context-bearing frame**, querying
`IPQKeyRegistry` (`0x0000000000000000000000000000000000640001`, shorthand
`0x640001`) for `isPQOnly` and `registry`, querying `ICipherRegistry`
(`0x0000000000000000000000000000000000670001`, shorthand `0x670001`) for
`getScheme(schemeId).tier` and `quarantineEpoch(schemeId)` at execution position,
and verifying `anchorHash` and `qsbDomain` via `STATICCALL` to
**`QSBContextPrecompile`** (`0x0000000000000000000000000000000000650002`,
shorthand `0x650002`, flat gas `G_QSB_CONTEXT_VIEW = 200`, §11).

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
        address coldRecoveryRecipient; // immutable cold-recovery destination (zero iff owner was PQ_ONLY at creation)
        uint32 algID;                  // checked to uint16 schemeId == 0x0012
        bytes guardPubKey;             // 48-byte SLH-DSA-SHA2-192s public key
        uint64 generation;
        uint64 ownerNonce;             // owner-authenticated co-sign / exit nonce
        uint64 guardNonce;             // guard-authorized op, evacuation, & cancel nonce
        uint64 nextRequestId;          // monotonic per-vault recovery sequence
        uint64 cancelCooldown;         // earliest block.timestamp for non-confirmed-PQ initiateExit after cancelExit
        bool ownerPQConfirmed;         // true ONLY if isPQOnly(owner) == true at createVault OR later acknowledged via co-signed confirmOwnerPQ
        bool evacuatedLatch;           // true if evacuateToCold latched terminal payout to coldRecoveryRecipient
        uint32 trackedTokenCount;      // number of distinct positive-balance tokens (<= MAX_TRACKED_TOKENS = 32)
    }

    struct PendingExit {
        bool active;
        uint64 requestId;
        uint16 guardSchemeId;
        address ownerSnapshot;
        address payoutRecipient; // coldRecoveryRecipient if non-zero, else PQ_ONLY ownerSnapshot
        uint64 startedAt;
        uint64 expiresAt;        // startedAt + 7,776,000 consensus seconds
        uint64 startHeight;      // block.number at initiateExit (dual-clock MIN_UNBIND_BLOCKS = 2,592,000)
        uint64 quarantineEpoch;  // ICipherRegistry(0x670001).quarantineEpoch(guardSchemeId) snapshot
        bool irrevocable;
    }

    event AssetVaultCreated(uint64 indexed vaultId, address indexed owner, address indexed coldRecoveryRecipient, bytes32 guardKeyID, uint32 algID);
    event AssetDeposited(uint64 indexed vaultId, address indexed token, address indexed owner, uint256 netAmount);
    event AssetWithdrawn(uint64 indexed vaultId, address indexed token, address indexed recipient, uint256 netAmount, uint64 ownerNonce, uint64 guardNonce);
    event OwnerPQConfirmed(uint64 indexed vaultId, address indexed owner, uint64 ownerNonce, uint64 guardNonce);
    event AssetEvacuatedToCold(uint64 indexed vaultId, address indexed coldRecoveryRecipient, address[] tokens, uint64 guardNonce, bool closed);
    event AssetExitInitiated(uint64 indexed vaultId, uint64 indexed requestId, address indexed payoutRecipient, uint64 expiresAt, uint64 startHeight, uint64 quarantineEpoch);
    event AssetExitCancelled(uint64 indexed vaultId, uint64 indexed requestId, uint64 guardNonce, uint64 cancelCooldown);
    event AssetExitFinalized(uint64 indexed vaultId, uint64 indexed requestId, address indexed payoutRecipient, address[] tokens, bool closed);
    event AssetSweepFailed(uint64 indexed vaultId, address indexed token, address indexed payoutRecipient, uint256 amount);
    event AssetResidualSwept(uint64 indexed vaultId, address indexed token, address indexed payoutRecipient, uint256 amount, bool closed);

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

    function confirmOwnerPQ(
        uint64 vaultId,
        uint64 anchorHeight,
        bytes32 anchorHash,
        uint64 deadline,
        address sponsor,
        bytes calldata ownerAuthSig,
        bytes calldata guardSig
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

    function cancelExit(
        uint64 vaultId,
        uint64 requestId,
        uint64 anchorHeight,
        bytes32 anchorHash,
        uint64 deadline,
        address sponsor,
        bytes calldata guardSig
    ) external;

    function finalizeExit(uint64 vaultId, address[] calldata tokens) external;

    function sweepResidual(uint64 vaultId, address token) external;

    function vaultView(uint64 vaultId) external view returns (VaultView memory);
    function pendingExit(uint64 vaultId) external view returns (PendingExit memory);
    function tokenBalance(uint64 vaultId, address token) external view returns (uint256);
    function trackedTokens(uint64 vaultId) external view returns (address[] memory);
    function createNonce(address owner) external view returns (uint64);
    function qsbDomain() external view returns (bytes32);
}
```

Normative invariants for `PQAssetVault`:

1. **Exact Class A state machine, explicit `ownerPQConfirmed`, tracked-token
   completion, and `sweepResidual`:**
   * `PQAssetVault` enforces `Active → Unbinding → Closed`. At `createVault`,
     `owner = msg.sender` MUST either have
     `IPQKeyRegistry(0x640001).isPQOnly(owner) == true` (setting
     `vault.ownerPQConfirmed = true`) OR commit an immutable, non-zero
     `coldRecoveryRecipient` (hash-hidden cold `0x` or `PQ_ONLY` account,
     distinct from `owner` and `address(this)`, setting
     `vault.ownerPQConfirmed = false`), recording
     `committedPayoutRecipient = (coldRecoveryRecipient != address(0) ?
     coldRecoveryRecipient : owner)`. If `initialAmount > 0`, `initialToken` is
     pulled from `msg.sender` using §13.7(5) balance-delta accounting and added
     to `trackedTokens[vaultId]` (if `initialAmount == 0`, `initialToken` MUST be
     `address(0)`).
   * **Co-signed `confirmOwnerPQ`:** Permitted ONLY in `Active` when
     `evacuatedLatch == false`, `vault.ownerPQConfirmed == false`, and live
     `IPQKeyRegistry(0x640001).isPQOnly(vault.owner) == true` (so `owner`
     authenticates exclusively under PQ-only key policy, never classical ECDSA),
     paired with a valid `TIER_2_ANCHOR` `Guard` signature over
     `ERC20_VAULT_CALL` (`op = 9 = CONFIRM_OWNER_PQ`); sets
     `vault.ownerPQConfirmed = true`, increments `ownerNonce` and `guardNonce`
     by `1`, and emits `OwnerPQConfirmed`.
   * **Owner-only `depositERC20` and `MAX_TRACKED_TOKENS = 32` cap:**
     `depositERC20(vaultId, token, amount)` MUST require `msg.sender ==
     vault.owner`, `vault.state == VaultState.Active`, and
     `vault.evacuatedLatch == false` (preventing third-party dust/malicious-token
     griefing). Each vault maintains an on-chain deduplicated swap-and-pop set
     `trackedTokens[vaultId]` of ERC-20 contracts with positive recorded
     `tokenBalance[vaultId][token] > 0`, capped at `MAX_TRACKED_TOKENS = 32`
     (depositing a 33rd distinct token reverts `ErrMaxTrackedTokensExceeded`;
     sweeping or withdrawing a token's recorded balance to `0` removes it from
     `trackedTokens[vaultId]`).
   * **T+0 co-signed `withdrawERC20`:** Permitted ONLY in `Active` when
     `evacuatedLatch == false`, transferring explicit `(token, recipient,
     amount)` with `owner` + `Guard` authorization (transitioning to `Closed`
     only if `trackedTokens[vaultId].length == 0` when closing out the final
     balance, or keeping `Active` for future deposits when partial).
   * **`evacuateToCold` (`tokens[]` binding, non-reverting token isolation, and
     no premature close):** Authorized solely by a healthy `TIER_2_ANCHOR`
     `SLH-DSA Guard` when `vault.evacuatedLatch == false`, in `Active`, OR in
     `Unbinding` strictly while `!unbindMatured(pending)` (`block.timestamp <
     expiresAt || block.number < startHeight + MIN_UNBIND_BLOCKS`),
     `irrevocable == false`, and `quarantineEpoch` is unchanged. Requires
     `coldRecoveryRecipient != address(0)` and `tokens.length > 0` (strictly
     ascending / duplicate-free addresses), latches `evacuatedLatch = true` and
     `committedPayoutRecipient = coldRecoveryRecipient` (permanently freezing
     `depositERC20`, `withdrawERC20`, `rotateGuard`, `confirmOwnerPQ`,
     `revokeGuardSignatures`, `initiateExit`, `cancelExit`, and repeat
     `evacuateToCold`), and sweeps 100% of recorded `tokenBalance[vaultId][t]`
     for each `t` in `tokens` exclusively to `coldRecoveryRecipient`. Each
     external token transfer uses a bounded-gas non-reverting `trySafeTransfer`
     (§13.7(5)): if one token is paused or reverts, its
     `tokenBalance[vaultId][t]` and membership in `trackedTokens[vaultId]` are
     restored and `AssetSweepFailed` is emitted **without reverting evacuation
     of the remaining healthy tokens**. The vault transitions to
     `VaultState.Closed` **ONLY when `trackedTokens[vaultId].length == 0`**
     (all tracked token balances swept to zero).
   * **Dual-clock `initiateExit`, `cancelExit` (gated strictly on
     `ownerPQConfirmed == false`), and `finalizeExit`:** `initiateExit` (in
     `Active` when `!evacuatedLatch`; requiring `block.timestamp >=
     cancelCooldown` iff `vault.ownerPQConfirmed == false` and guard scheme is
     not `TIER_3_QUARANTINED`) starts the dual-clock cooldown (`expiresAt =
     uint64(block.timestamp) + 7,776,000`, `startHeight = uint64(block.number)`),
     snapshots `owner`, `payoutRecipient = committedPayoutRecipient`,
     `generation`, and `ICipherRegistry(0x670001).quarantineEpoch(schemeId)`,
     sets `irrevocable`, and freezes `depositERC20`, `withdrawERC20`,
     `rotateGuard`, `confirmOwnerPQ`, and `revokeGuardSignatures`. When
     `vault.ownerPQConfirmed == false`, a healthy `TIER_2_ANCHOR` `Guard` MAY
     call `cancelExit` while `!unbindMatured` and `irrevocable == false` and
     `quarantineEpoch` is unchanged, clearing `PendingExit` (`Unbinding →
     Active`), incrementing `guardNonce`, and setting `cancelCooldown =
     uint64(block.timestamp) + 86,400`; `cancelExit` MUST revert
     `ErrOwnerIsPQOnly` **ONLY** when `vault.ownerPQConfirmed == true` (NEVER
     by reading bare live `IPQKeyRegistry(0x640001).isPQOnly(owner)` alone,
     which a forged classical key could flip). Once `unbindMatured` holds
     (`block.timestamp >= expiresAt && block.number >= startHeight +
     2,592,000`), `finalizeExit(vaultId, tokens)` is callable permissionlessly
     by any account, sweeping `tokens` via `trySafeTransfer` exclusively to
     `payoutRecipient` and transitioning to `VaultState.Closed` **ONLY when
     `trackedTokens[vaultId].length == 0`**.
   * **Permissionless `sweepResidual(vaultId, token)` (callable even after
     `Closed`):** Whenever `evacuatedLatch == true`, `vault.state ==
     VaultState.Closed`, OR (`vault.state == VaultState.Unbinding` and
     `unbindMatured` holds), **any** account MAY call
     `sweepResidual(vaultId, token)` to sweep any residual or post-close
     vault-attributed balance (`tokenBalance[vaultId][token]`, e.g., after a
     previously paused token unpauses) **strictly to `committedPayoutRecipient`**,
     transitioning the vault to `VaultState.Closed` if not yet `Closed` and
     `trackedTokens[vaultId].length == 0` (retaining the permanent tombstone so
     `vaultId` and counters never reset).
2. **Split nonce isolation (`ownerNonce`, `guardNonce`, `requestId`):**
   `ownerNonce` is bound (`boundOwnerNonce = vault.ownerNonce`) and incremented
   by `1` on every owner-authenticated mutation (`withdrawERC20`, `rotateGuard`,
   `confirmOwnerPQ`, `initiateExit`, whether submitted directly via
   `msg.sender == owner` with empty `ownerAuthSig` or via detached
   `ownerAuthSig`). `guardNonce` increments only on `withdrawERC20`,
   `rotateGuard`, `confirmOwnerPQ`, `revokeGuardSignatures`, `evacuateToCold`,
   and `cancelExit`. On unilateral guard-only interventions
   (`revokeGuardSignatures`, `evacuateToCold`, `cancelExit`), `boundOwnerNonce`
   in `ERC20_VAULT_CALL` is `0` and `vault.ownerNonce` is untouched so an
   owner-submitted `initiateExit` can never bump `ownerNonce` to invalidate an
   offline-signed guard intervention. `requestId` increments only on
   `initiateExit`. When relayed by a distinct healthy `Type 0x05` sponsor, the
   owner's outer account nonce is never read or incremented.
3. **Version `0x02` `0x64000B` frame (`ctx = IoTeX-PQ-ERC20Vault-v1`, 22 bytes),
   `QSBContextPrecompile` (`0x650002`) `qsbDomain` / anchor binding, and
   EIP-712 `ownerAuthSig`:**
   * **Guard PQ verification (`0x64000B` version `0x02` frame):** Every
     `PQAssetVault` guard signature (and detached PQ `ownerAuthSig` when
     `isPQOnly(owner) == true`) MUST invoke `0x64000B` via `STATICCALL` using the
     IIP-64 **version `0x02` context-bearing verification frame**:

     ```
     0x02 || uint16_be(schemeId) || uint8(22) || "IoTeX-PQ-ERC20Vault-v1"
          || uint16_be(len(pk))  || pk
          || uint16_be(297)      || ERC20_VAULT_CALL
          || uint16_be(len(sig)) || sig
     ```

     (requiring a 32-byte return word equal to `1`) over the fixed 297-byte
     `ERC20_VAULT_CALL` transcript:

     ```
     ERC20_VAULT_CALL = qsbDomain(32) || bytes20(address(this))
                      || uint64_be(vaultId) || bytes20(owner)
                      || uint64_be(generation) || uint64_be(boundOwnerNonce) || uint64_be(guardNonce)
                      || uint8(op) || bytes32(tokensHash)
                      || bytes20(recipient) || uint256_be(amount)
                      || bytes32(newGuardCommit) || uint64_be(requestId)
                      || bytes20(sponsor)
                      || uint64_be(anchorHeight) || anchorHash(32) || uint64_be(deadline)
     ```

     where all fields unused by a given `op` are zero-filled (`bytes32(0)`,
     `address(0)`, `0`) and:
     * `qsbDomain(32)` is the network's immutable 32-byte chain-instance domain
       from §7 (`SHA-256("IoTeX-PQ-Bucket-Domain-v1" || uint32_be(nativeChainID)
       || genesisHash(32))`), read via `STATICCALL` to
       `IQSBContextPrecompile(0x650002).qsbDomain()` (§11) and binding both
       native `chainID` and `genesisHash` rather than `block.chainid` alone;
     * `op` (`op = 2` is reserved unused for Class A op-number parity) is:
       * `0 = CREATE_ACCEPT`: `vaultId = 0`, `owner = msg.sender`,
         `generation = 1`, `boundOwnerNonce = createNonce[msg.sender]++`
         (per-creator contract nonce starting at `0`, avoiding non-existent EVM
         `tx.nonce` reads and global `vaultId` races), `guardNonce = 0`,
         `tokensHash = (initialToken == address(0) ? bytes32(0) :
         keccak256(abi.encode(initialToken)))`,
         `recipient = coldRecoveryRecipient`, `amount = initialAmount`,
         `newGuardCommit = sha256(abi.encodePacked(uint32_be(algID),
         guardPubKey))` (matching §11 `guardKeyID`, via EVM precompile `0x02`),
         `requestId = 0`, `sponsor = address(0)`, `anchorHeight = 0`,
         `anchorHash = bytes32(0)`, `deadline = 0`;
       * `1 = WITHDRAW_ERC20`: `boundOwnerNonce = vault.ownerNonce`,
         `tokensHash = keccak256(abi.encode(token))`, `recipient`, `amount`;
       * `3 = ROTATE_GUARD`: `boundOwnerNonce = vault.ownerNonce`,
         `newGuardCommit = sha256(abi.encodePacked(uint32_be(newAlgID),
         newGuardPubKey))`; `newAcceptSig` signs `op = 8 = ROTATE_ACCEPT` with
         `generation = vault.generation + 1`, `boundOwnerNonce = vault.ownerNonce`,
         `guardNonce = vault.guardNonce`, `callHash = SHA-512(ERC20_VAULT_CALL_op3)`
         (64 bytes, maintaining NIST Category-3 collision resistance consistently
         with §7 `ACCEPT` / `VAULT_ACCEPT`, encoded across the two unused
         32-byte slots of `ROTATE_ACCEPT` as `tokensHash = callHash[0:32]` and
         `amount = uint256(bytes32(callHash[32:64]))`), `newGuardCommit`,
         `sponsor`, `anchorHeight`, `anchorHash`, and `deadline` (while
         256-bit `tokensHash` on `op = 0, 1, 5` and `newGuardCommit` rely only
         on second-preimage resistance);
       * `4 = REVOKE_GUARD_SIGS`: `boundOwnerNonce = 0`;
       * `5 = EVACUATE_TO_COLD`: `boundOwnerNonce = 0`, **`tokensHash =
         keccak256(abi.encode(tokens))`**, `recipient = coldRecoveryRecipient`,
         `amount = 0`, `requestId = pending.active ? pending.requestId : 0`;
       * `6 = INITIATE_EXIT`: `boundOwnerNonce = vault.ownerNonce`,
         `recipient = committedPayoutRecipient` (used for detached owner auth);
       * `7 = CANCEL_EXIT`: `boundOwnerNonce = 0`,
         `requestId = pending.requestId`;
       * `9 = CONFIRM_OWNER_PQ`: `boundOwnerNonce = vault.ownerNonce`, all
         op-specific payload fields (`tokensHash`, `recipient`, `amount`,
         `newGuardCommit`, `requestId`) zero.
     * For every `op != 0`: if `sponsor != address(0)`, `msg.sender` MUST equal
       `sponsor` (`sponsor == address(0)` is bearer mode); and `anchorHeight`,
       `anchorHash`, and `deadline` enforce `anchorHeight < block.number <=
       deadline <= anchorHeight + MAX_DEADLINE_WINDOW` and
       `IQSBContextPrecompile(0x650002).anchorBlockHash(anchorHeight) ==
       anchorHash != bytes32(0)` via `STATICCALL` to `QSBContextPrecompile`
       (`0x650002`, §11) (on `initiateExit`, anchor/deadline and `sponsor` are
       checked whenever `msg.sender != owner`).
   * **Detached `ownerAuthSig` & classical EIP-712 typed-data specification:**
     When `msg.sender == owner`, `ownerAuthSig` MUST be empty (`""`) and
     `vault.ownerNonce` still increments by `1`. When `msg.sender != owner`:
     * If `IPQKeyRegistry(0x640001).isPQOnly(owner) == true`, classical ECDSA
       signatures MUST be rejected; `PQAssetVault` fetches `owner`'s active entry
       from `IPQKeyRegistry(0x640001).registry(owner)`, checks execution-position
       `ICipherRegistry(0x670001).getScheme(schemeId).tier` is `TIER_2_ACTIVE` or
       `TIER_2_ANCHOR` (for both slots if `secondarySchemeId != 0`), and verifies
       `ownerAuthSig` (raw signature for single-key accounts, or
       `abi.encode(primarySig, secondarySig)` for hybrid bundles) via `0x64000B`
       version `0x02` frame (`ctx = "IoTeX-PQ-ERC20Vault-v1"`) over
       `ERC20_VAULT_CALL`.
     * If `IPQKeyRegistry(0x640001).isPQOnly(owner) == false`, `ownerAuthSig`
       MUST be a canonical 65-byte low-`s` EIP-712 `secp256k1` signature
       recovering to `owner` (note: `confirmOwnerPQ` requires live
       `isPQOnly(owner) == true`, so classical EIP-712 is always rejected on
       `confirmOwnerPQ`) under domain
       `EIP712Domain(string name,string version,uint256 chainId,address verifyingContract,bytes32 salt)`
       with `name = "IoTeX PQAssetVault"`, `version = "1"`,
       `chainId = block.chainid`, `verifyingContract = address(this)`, and
       `salt = qsbDomain`, over the typed struct:

       ```solidity
       bytes32 constant OWNER_VAULT_AUTH_TYPEHASH = keccak256(
           "OwnerVaultAuth(bytes32 qsbDomain,uint64 vaultId,uint64 generation,uint64 ownerNonce,uint8 op,bytes32 tokensHash,address recipient,uint256 amount,bytes32 newGuardCommit,address sponsor,uint64 anchorHeight,bytes32 anchorHash,uint64 deadline)"
       );
       ```

4. **Live `ICipherRegistry(0x670001)` & checked `uint32` adapter:** Before
   honoring any guard signature (`createVault`, `withdrawERC20`, `rotateGuard`,
   `confirmOwnerPQ`, `revokeGuardSignatures`, `evacuateToCold`, `cancelExit`),
   `PQAssetVault` MUST query `ICipherRegistry(0x670001).getScheme(uint16(algID)).tier`
   at execution position after checking `0 < algID <= 0xffff` (`0x0012` only in
   `ParamsV2`), and require `SchemeTier.TIER_2_ANCHOR`. Any
   `SchemeTier.TIER_3_QUARANTINED` tier immediately overrides signature validity
   (blocking `evacuateToCold` and `cancelExit`).
5. **`SafeERC20` balance-delta accounting, `trySafeTransfer` isolation, &
   reentrancy guards:**
   * All ERC-20 interactions MUST execute inside a strict `nonReentrant`
     (`ReentrancyGuard`) lock following Checks-Effects-Interactions (updating
     internal `tokenBalance[vaultId][token]`, `globalTrackedBalance[token]`, and
     `trackedTokens[vaultId]` before external token calls).
   * `depositERC20` MUST use `SafeERC20.safeTransferFrom`, compute
     `netAmount = IERC20(token).balanceOf(address(this)) - balanceBefore`, require
     `netAmount > 0`, and credit only `netAmount` to `tokenBalance[vaultId][token]`
     and `globalTrackedBalance[token]`, isolating fee-on-transfer / deflationary
     tokens without corrupting other vaults' accounting.
   * `withdrawERC20` and `sweepResidual` debit `tokenBalance[vaultId][token]` and
     `globalTrackedBalance[token]` before `SafeERC20.safeTransfer`. In batch
     `evacuateToCold` and `finalizeExit`, each token transfer uses a bounded-gas
     low-level `call` (`gasleft() * 63 / 64`, requiring `token.code.length > 0`
     and empty or `abi.decode(ret, (bool)) == true` return data); on failure, that
     token's `tokenBalance[vaultId][token]`, `globalTrackedBalance[token]`, and
     `trackedTokens[vaultId]` entry are restored and `AssetSweepFailed` is
     emitted so one faulty/paused ERC-20 never bricks evacuation of healthy
     tokens. Zero-address `token` or `recipient`, self-targeting `address(this)`,
     and non-contract `token` addresses MUST revert. External rebasing tokens
     whose balances mutate outside `depositERC20` are unsupported.
   * `PQAssetVault` MUST be deployed deterministically without upgrade proxies
     (`delegatecall` / `UUPS` / `TransparentUpgradeableProxy` forbidden) so no
     admin key can alter custody invariants post-deployment.

#### 13.8 `IIP-67` harmonization, `Type 0x05` sponsor decoupling, and `IIP-68` composition

From `QSBHarmonizeHeight` (**Phase IV: Days 81–100 · By March 2027**), every
native Class A/B path and `PQAssetVault` enforces four cross-IIP conformance
contracts:

1. **Checked `uint32 algID ↔ uint16 schemeId` adapter & algorithm floor:**
   Native `uint32 algID` remains 4 bytes in §4/§7/§13.2. Before querying
   `ICipherRegistry` (`0x0000000000000000000000000000000000670001`), the adapter
   MUST check `0 < algID <= 0xffff`, require an exact allocated mapping, and
   only then narrow to `uint16 schemeId`. Reverse conversion zero-extends to
   `uint32`. Silent truncation or bitmasking is **forbidden**: e.g., `0x00010012`
   MUST revert rather than alias `0x0012`. `SLH-DSA-SHA2-192s` (`0x00000012` /
   `0x0012`, NIST Category 3, 48-byte key, 16,224-byte pure FIPS 205 signature)
   remains the conservative primary anchor floor under `ParamsV2` (while
   distinct-family `TIER_2_ANCHOR` backup anchors such as `0x0022`
   `SLH-DSA-SHAKE-192s` are eligible solely for `recoveryCommit` backup recovery
   under §13.4). Category 1 sets, `192f`, limited-use sets, unknown IDs,
   high-bit aliases, and promoted primary schemes outside the active parameter
   version are rejected unless admitted by a new fork and parameter version.
2. **Execution-position `ICipherRegistry(0x670001)` tier matrix & post-quantum
   registry authority requirement:**
   Every guard check MUST read `0x670001` (`getScheme(schemeId).tier` and
   `quarantineEpoch(schemeId)`) at its serial execution position in the block
   (never a signing-time or mempool cache). Registry storage errors are fatal
   (§9.3). Furthermore, aligned with `IIP-67`, on any `ICipherRegistry(0x670001)`
   deployment gating IIP-65, classical `0x0000` (`secp256k1`, including any
   pre-`QConDualHeight` transitional classical authority) MUST **never** hold
   quarantine authority over `TIER_2_ANCHOR` or `TIER_2_ACTIVE` schemes (and
   `TIER_2_ANCHOR` schemes may only be quarantined by on-chain `SCHEME_WIDE`
   cryptographic evidence or a hardfork per `IIP-67`). All six `IIP-67`
   `SchemeTier` enum states are mapped fail-closed:

| Object state | `UNREGISTERED` / `TIER_0_SHADOW` | `TIER_1_COMBINER` | `TIER_2_ACTIVE` | `TIER_2_ANCHOR` | `TIER_3_QUARANTINED` |
|---|---|---|---|---|---|
| `UNGUARDED` / `TOMBSTONE` | `BIND` denied | Standalone `BIND` denied | `BIND` denied in conservative profile | Owner `BIND` + eligible PoP | `BIND` denied |
| `GUARDED_ACTIVE` (B) | Guard ops denied | Single-guard ops denied | Denied in conservative profile | Eligible §6 ops (`1–6, 10`; plus `7–9` at `QConGuardHeight` per IIP-66 §3.2) allowed with preconditions | All guard ops denied; dual-clock 90d recovery succeeds **only** via `pk2` matching `recoveryCommit` (if `recoveryCommit == 0`, stays **frozen**, rescuable only by hard fork) |
| `CO_CUSTODY_LOCKED` (A) | Co-sign / revoke denied | Single co-sign denied | Denied in conservative profile | Owner AND guard for movement/rotation/`VaultConfirmOwnerPQ`; guard-only revoke & `EvacuateToCold` | Co-sign, revoke, & `EvacuateToCold` denied; dual-clock 90d owner exit to `payoutRecipient` remains |
| `RECOVERY_PENDING` (A / B) | No guard veto | No single-guard veto | No guard veto | While `!unbindMatured`: B cancel under §13.2 (`irrevocable=false`, unchanged `quarantineEpoch`); A `VaultCancelExit` only if `ownerPQConfirmed == false` (`ownerPQConfirmed == true` never) | Cannot cancel, reset, extend, rotate, evacuate, or stall finalization |
| `RECOVERY_MATURED` (A / B) | `FINALIZE` only | `FINALIZE` only | `FINALIZE` only | `FINALIZE` only | `FINALIZE` only (on B, succeeds **only** via `pk2` matching `recoveryCommit`, else stays **frozen**) |
| `DELETED` / `CLOSED` | Reject | Reject | Reject | Reject (`PQAssetVault.sweepResidual` allowed) | Reject (`PQAssetVault.sweepResidual` allowed) |

   Only `TIER_2_ANCHOR` is eligible for single-guard `BIND`, `ROTATE`,
   `TRANSFER` with `newGuard`, and ordinary guard authorization in this
   conservative profile (even for hash-based `TIER_2_ACTIVE` variants) until an
   explicit future parameter version activates `TIER_2_ACTIVE` or dual-guard
   `TIER_1_COMBINER` AND-bundles. Under `IIP-67` (`QUARANTINE_TERMINAL`), a
   quarantined `schemeId` remains terminal and replacement schemes receive a new
   ID. `IIP-65` nevertheless reads and snapshots monotonic
   `ICipherRegistry(0x670001).quarantineEpoch(schemeId)` per scheme so any
   historical or future eligibility change can never restore cancellation
   authority on an affected pending request, and enforces the §13.4 quarantine
   non-downgrade gate on `GuardUnbindFinalize` whenever `quarantineEpoch` has
   advanced.

3. **`Type 0x05` (`0x64000B`) healthy sponsor decoupling & four-domain nonce isolation:**
   Accept IIP-64 `Type 0x05` in Hybrid and PQ-Only modes as an outer transport
   envelope, authenticating the sponsor's registered key policy at execution
   position via `IIP-64` verifier adapter `0x000000000000000000000000000000000064000B`
   (`0x64000B`). Native §7 SLH-DSA guard verification is NOT replaced by
   `0x64000B`; `0x64000B` belongs to the checked IIP-64 account/sponsor path
   (and `PQAssetVault` EVM verification via version `0x02` context-bearing
   frames). Outer EVM chain IDs (`4689` / `4690` / `4691`) map explicitly to
   native chain IDs (`1` / `2` / `3`) and MUST NOT be substituted into
   `qsbDomain`.

| Nonce Domain | Owner / Consumer | Successful Change | Failure Behavior |
|---|---|---|---|
| Native owner account nonce | Owner's own outer txs | **Unchanged** for any distinct third-party sponsor | Never read, reserved, or incremented by inner verification |
| `BucketGuardV2.guardNonce` | Per-object guard | Ordinary guard ops (`1–6, 10`, plus `7–9` at `QConGuardHeight`), `VaultConfirmOwnerPQ`, `VaultRevokeSignatures`, `EvacuateToCold`, Class A `VaultCancelExit`, & Class B `GuardUnbindCancel` / `CancelAndRotateOwner` increment | Owner `INITIATE`, deposits, compounding, `FINALIZE`, & rejected actions leave unchanged |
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
5. **100-Day Infrastructure Rollout Alignment:** Stage 1 (`QSBHeight`, §§1–12,
   `ParamsV1`) targets **Phase I (Days 1–30 · Dec 2026)** (scaling staker &
   treasury rollout through **Phase III: Days 56–80 · Feb 2027**), and Stage 2
   (`QSBHarmonizeHeight`, §13, `ParamsV2`, together with `PQAssetVault` and
   forward `IIP-68` composition) targets **Phase IV (Days 81–100 · By March
   2027)** alongside `IIP-64` activation.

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
* **No ECDSA escape hatch on healthy default Class B, no quarantine downgrade to
  classical ECDSA, and no protocol-wide emergency mode.** On Class B with the
  default `unbindDelay = 0`, any ECDSA path to remove a healthy guard is a path
  an attacker could use; `clearGuard` is guard-authorized, not an ECDSA path,
  and losing a healthy guard key is mitigated by deriving it from a seed (§12)
  or opting into `unbindDelay = UNBIND_DELAY_SECONDS` (`7,776,000` s +
  `2,592,000` blocks dual clock, §13.4). If the primary guard scheme is
  quarantined (`TIER_3_QUARANTINED` in `ICipherRegistry(0x670001)`), Draft 6
  never hands the bucket back to a classical ECDSA owner or bare live
  `isPQOnly(owner)`: recovery succeeds **only** with a backup post-quantum
  anchor `pk2` matching the `recoveryCommit` committed while the guard was
  healthy (from a distinct hash family), keeping the bucket **frozen**
  otherwise (rescuable only by hard fork, §13.4). Class A vaults (§13.3, §13.7)
  intentionally grant `Owner > Guard` with a mandatory dual-clock T+90-day
  unilateral exit (uncancellable by `Guard` when explicit `ownerPQConfirmed ==
  true`, and protected by `Guard` `VaultCancelExit` against forged
  classical-owner DoS when `ownerPQConfirmed == false`, immune to unilateral
  classical-key `isPQOnly` flipping).
* **Explicit operations instead of wrapping existing actions.** Wrapping the
  existing actions would require signing over a byte encoding that does not
  uniquely identify the operation (`Unstake` and `WithdrawStake` share one
  payload encoding). A closed op set with a byte-exact transcript avoids this.
* **Two counters (and Stage 2 split nonces).** `nonce` (`guardNonce` in Stage 2)
  prevents replay of CALL: it never decreases, and every guard-authorized op
  advances it, while `nextRequestId` isolates owner-initiated recovery sequence
  numbers from `guardNonce`. The ACCEPT of a ROTATE or a TRANSFER commits to the
  call through `callHash`. `generation` is the key epoch: it is the only counter
  in the BIND ACCEPT, and it lets clients tell a key change from an executed op.
* **A recent-block anchor in CALL, backed by `_anchorRing` in protocol state.** A
  deadline checked against the execution height alone cannot tell when an op was
  signed. An op with a far-future deadline would be rejected for most of its
  life and then become valid in its last window, possibly years after the owner
  forgot it, for example a WITHDRAW to an ECDSA address submitted after an ECDSA
  break. Sponsor binding does not prevent this, because the sponsor may be an
  ECDSA account. A block hash cannot be predicted, so signing one proves that
  the CALL was made after `anchorHeight`, and `MAX_DEADLINE_WINDOW` then bounds
  its lifetime from signing time. Storing recent block hashes in the bounded
  `_anchorRing` protocol-state ring buffer (§4, §9.2) ensures validators
  restored from state-only snapshots verify anchors identically to archival
  nodes without needing historical block headers on disk. `deadline` is kept so
  that wallets can choose a shorter window. The cost is about 41 bytes per op
  and one more value for the offline signer, which already reads `generation`
  and `nonce`. BIND needs no anchor, because the owner submits it directly.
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

* Behavior at both fork boundaries: Stage 1 (`QSBHeight − 1` vs `QSBHeight`,
  verifying standalone execution with zero runtime reads of `0x640001`,
  `0x64000B`, or `0x670001`) and Stage 2 (`QSBHarmonizeHeight − 1` vs
  `QSBHarmonizeHeight`, verifying partial order `QSBHarmonizeHeight >=
  max(QSBHeight, BunkerEvolutionHeight, IIP64ActivationHeight)` and in-place
  upgrade of Stage-1 `BucketGuard` records to `BucketGuardV2`).
* Each op's success and precondition failures across Stage 1 (`1–6`) and Stage 2
  (`1–6, 10`, plus `ErrGuardScope` on ops `7–9` prior to `QConGuardHeight` and
  guarded endorsed-bucket `INTENT_TO_REVOKE` / `REVOKE` / `ENDORSE` at
  `height >= max(QSBHarmonizeHeight, QConGuardHeight)` per IIP-66 §3.2).
* Every rejected path in §10, including consignment, migration, and Stage 2
  rejection (`ErrOwnerIsPQOnly`) of classical `TransferStake` consignments
  signed by an `IPQKeyRegistry(0x640001).isPQOnly(signer) == true` account on
  both guarded and unguarded buckets.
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
* Anchor rules & state-snapshot validator parity (`_anchorRing`, §4 / §9.2): a
  validator restored from a state-only snapshot with zero historical block
  headers on disk executes valid and invalid `GuardedBucketOp` /
  `GuardedBucketOpV2` actions identically to an archival node; a wrong
  `anchorHash`, an overwritten ring slot (`recordedHeight != anchorHeight`), or
  `anchorHeight < max(1, QSBHeight) - 1` (including `QSBHeight == 0` underflow
  safety) fails deterministically with `ErrGuardMismatch`
  (never a fatal storage error); an anchor with a deadline beyond
  `anchorHeight + MAX_DEADLINE_WINDOW` (invalid action) or executed after its
  deadline; an anchor exactly `MAX_DEADLINE_WINDOW` blocks before the deadline
  (accepted); `anchorHeight >= blockHeight` (`ErrGuardMismatch`, with no state
  lookup when `anchorHeight > blockHeight`); `anchorHeight = 0`,
  `anchorHeight > deadline`, and an `anchorHash` that is not 32 bytes (invalid
  action).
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
* **Scope invariant:** prior to `max(QSBHarmonizeHeight, QConGuardHeight)`, no
  sequence of actions makes a guarded bucket a self-stake bucket or gives it an
  endorsement record (every writer of `SelfStakeBucketIdx` and of endorsement
  records is exercised); from `max(QSBHarmonizeHeight, QConGuardHeight)`,
  endorsed-bucket guarding and ops `7–9` obey the IIP-66 §3.2 `_endorserConsent`
  exception and atomically clean up `_endorserConsent`,
  `protectedSelfStakeBuckets`, and `_protectedBucket` on `REVOKE` (`op = 8`).
* Withdraw deleting the guard.
* Both storage backends, including historical guard reads.
* FIPS 205 ACVP vectors for the primitive, plus protocol transcript vectors and
  KDF vectors.
* `callHash` vectors: `SHA-512(CALL)` for ROTATE and for TRANSFER with
  `newGuard`, and the 64 zero bytes of BIND.
* Exact `size` and intrinsic gas vectors for bind and every op variant,
  including the sponsor field, the 2-byte tags of fields `16–17` (`QSBSizeV1`)
  and `16–19` (`QSBSizeV2`), and an empty `newGuard`, reproduced by at least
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
* **Stage 2 / Draft 6 invariants (§13):**
  * Non-convertibility: every path attempting to convert Class B → Class A or
    Class A → Class B fails.
  * V2 wire formats, `firstBoundHeight`, & `unbindDelay` immutability (§4, §5,
    §6, §7, §13.2): `BindBucketGuardV2`, `GuardedBucketOpV2`, `CALL-v2`
    (`IoTeX-PQ-Bucket-Call-v2`), and `ACCEPT_B_V2` (`IoTeX-PQ-Bucket-Accept-v2`)
    vectors cover `unbindDelay`, `rewardPinFlag`, `rewardRecipient`,
    `recoveryCommit`, `QSBSizeV2` 2-byte tags on fields `16–19`, and
    `SET_REWARD_PIN` (`op = 10`); `-v1` signatures fail at
    `height >= QSBHarmonizeHeight`; `firstBoundHeight` is set on bind from
    absent/tombstone, preserved across `ROTATE` and `TRANSFER`+`newGuard` (and
    read-normalized from `0` to `boundHeight` on pre-existing guarded records,
    with wire-safe Stage-1 -> Stage-2 decoding via field `7` `nextRequestId`
    presence even when `firstBoundHeight` is `1` or `2`), and cleared to `0` on
    `clearGuard` / tombstone; `unbindDelay` is immutable across all owner
    actions and all `GuardedBucketOpV2` ops `1–10`, changing solely under
    guard-signed `CancelAndRotateOwner` / `CancelAndTransfer`
    (`GUARD_CANCEL_ESCAPE`) or tombstone rebind; IIP-66 `OpReleaseSelfStake`
    (`op = 10`, sub-op `0 = MIGRATE_TO_BUCKET_GUARD`) initializes all
    `BucketGuardV2` fields per §13.2.
  * Nonce isolation & `Type 0x05` decoupling: Owner-only deposits, IIP-59
    auto-compounding, `GuardUnbindInitiate`, and `VaultInitiateExit` submitted
    via a distinct healthy `Type 0x05` (`0x64000B`) sponsor MUST NOT read,
    reserve, or increment the owner's native account nonce or `guardNonce`.
  * Checked `algID` adapter, live `ICipherRegistry(0x670001)` reads, & PQ-only
    active/anchor quarantine governance: `0x00010012` MUST revert rather than
    truncate to `0x0012`; `TIER_0_SHADOW`, `TIER_1_COMBINER`, `TIER_2_ACTIVE`,
    and `TIER_3_QUARANTINED` MUST fail guard authorization at execution
    position; quarantine overrides mathematical signature validity immediately,
    including intra-block ordering; classical `0x0000` authority is barred from
    quarantining `TIER_2_ANCHOR` or `TIER_2_ACTIVE` schemes per `IIP-67`.
  * Class B quarantine non-downgrade (`recoveryCommit` only — zero bare
    `isPQOnly(owner)` bypass): under `TIER_3_QUARANTINED` (and when quarantine
    occurs mid-window after a healthy opt-in `GuardUnbindInitiate`, advancing
    `quarantineEpoch`), both `GuardUnbindInitiate` and `GuardUnbindFinalize`
    succeed **only** via a valid signature from backup anchor `pk2` matching the
    `recoveryCommit` committed at bind/rotate while healthy `TIER_2_ANCHOR`
    (`algID2` in `TIER_2_ANCHOR` from a distinct hash family, rotating `owner`
    to a verified `PQ_ONLY` `recoveryNewOwner`), and revert
    (`ErrQuarantineFrozenClassicalOwner`, keeping the bucket frozen) whenever
    `recoveryCommit == bytes64(0)` — **even if** `IPQKeyRegistry(0x640001).isPQOnly(owner) == true`.
  * Dual-clock recovery (`7,776,000` s AND `2,592,000` blocks) &
    `quarantineEpoch` non-cancellation: `expiresAt` equals
    `startedAt + 7,776,000` consensus seconds (`ctx.BlockCtx.BlockTimeStamp`);
    `GuardUnbindFinalize`, `VaultFinalizeExit`, and `PQAssetVault.finalizeExit`
    fail when `blockTimestamp >= expiresAt` if `blockHeight < startHeight +
    2,592,000` (simulated chain halt) AND fail when `blockHeight >= startHeight
    + 2,592,000` if `blockTimestamp < expiresAt`, succeeding only once both
    clocks mature (`unbindMatured`); `GuardUnbindCancel`, `EvacuateToCold`, and
    `VaultCancelExit` remain valid whenever `!unbindMatured` (unless
    `irrevocable == true` or `quarantineEpoch` changed), and repeated cancel of
    a consumed request fails without writes.
  * Pending-recovery mutation freeze: while `PendingUnbind` is active, all
    Class B `GuardedBucketOpV2` operations (`op = 1–10`), all Class A ordinary
    operations (`VaultAddDeposit`, `VaultWithdraw`, `VaultRotateOwner`,
    `VaultRotateGuard`, `VaultConfirmOwnerPQ`, `VaultRevokeSignatures`), owner
    cancellation, and request renewal revert; Class B `DepositToStake` and
    IIP-59 `AddDepositForCompound` remain permitted and preserve `PendingUnbind`
    and stake settings.
  * Class A post-break custody, `EvacuateToCold`, & `ownerPQConfirmed`-gated
    `VaultCancelExit`:
    `VaultCreate` / `PQAssetVault.createVault` rejects (`ErrUnsafeClassACustody`)
    when `isPQOnly(owner) == false` and `coldRecoveryRecipient` is zero, and
    sets `ownerPQConfirmed = isPQOnly(owner)`; `VaultFinalizeExit` /
    `finalizeExit` pays 100% exclusively to `coldRecoveryRecipient` when set
    (never the classical `owner`); `EvacuateToCold` / `evacuateToCold` sweeps
    exclusively to `coldRecoveryRecipient` while `!unbindMatured` and rejects on
    `irrevocable == true`, changed `quarantineEpoch`, `TIER_3_QUARANTINED`, or
    `unbindMatured`; healthy `Guard` `VaultCancelExit` / `PQAssetVault.cancelExit`
    cancels `VaultInitiateExit` whenever `ownerPQConfirmed == false` (even if a
    forged classical key flipped live `isPQOnly(owner)` to `true` in `0x640001`)
    and sets `POST_CANCEL_COOLDOWN = 86,400` s, reverting with
    `ErrOwnerIsPQOnly` **only** when `ownerPQConfirmed == true` (set at
    creation or via co-signed `VaultConfirmOwnerPQ` / `VaultRotateOwner` /
    `PQAssetVault.confirmOwnerPQ`).
  * Class B cancel-loop defense & per-bucket reward pinning:
    `CancelAndRotateOwner` / `CancelAndTransfer` atomically clears `pending`,
    rotates/transfers `owner`, updates `unbindDelay` to `newUnbindDelay`, and
    persists `POST_CANCEL_COOLDOWN = 86,400` s in one snapshot (failing
    atomically under `IIP-68` `OPEN`/`WON` transfer); non-quarantine
    `GuardUnbindInitiate` rejects before `cancelCooldown` across
    rotations/transfers/tombstones; guarded `SET_REWARD_PIN` (`op = 10`) /
    `rewardPinRecipient` / `pinAutoStake` rejects ECDSA account-level reward
    redirections; `BindBucketGuardV2` succeeds via `Type 0x05` after `IIP-64`
    `registerWithProof` without exposing a classical `secp256k1` public key.
  * Cross-class & ERC-20 domain separation: a `VAULT_CALL` / `VAULT_ACCEPT` /
    `VAULT_EXIT_CANCEL` / `ERC20_VAULT_CALL` signature MUST fail on Class B, and
    a Class B `CALL` / `CALL-v2` / `ACCEPT` / `ACCEPT_B_V2` / `GUARD_CANCEL` /
    `GUARD_CANCEL_ESCAPE` signature MUST fail on Class A and `PQAssetVault`.
  * `QSBContextPrecompile` (`0x...650002`, §11) & `PQAssetVault` (`0x...650001`,
    §13.7): `0x650002` is inactive before `QSBHarmonizeHeight`, charges flat
    `G_QSB_CONTEXT_VIEW = 200` gas on `STATICCALL`, reverts on non-zero value
    or malformed calldata, and serves `anchorBlockHash(uint64)` and `qsbDomain()`
    to EVM callers; `PQAssetVault` queries `0x650002` via `STATICCALL`, enforces
    owner-only `depositERC20` and `MAX_TRACKED_TOKENS = 32`, isolates
    fee-on-transfer tokens via balance-delta accounting, binds
    `keccak256(abi.encode(tokens))` on `evacuateToCold`, verifies 64-byte
    `SHA-512(ERC20_VAULT_CALL_op3)` on `ROTATE_ACCEPT` (`op = 8`) and
    `sha256` `newGuardCommit`, verifies `ERC20_VAULT_CALL` (`qsbDomain` and
    `boundOwnerNonce`, `0` on guard-only ops) via `0x64000B` version `0x02`
    frame (`ctx = IoTeX-PQ-ERC20Vault-v1`, 22 bytes), gates `cancelExit` and
    `cancelCooldown` strictly on explicit `ownerPQConfirmed` (upgradable via
    co-signed `confirmOwnerPQ`, `op = 9`), verifies EIP-712 `OwnerVaultAuth`
    with `salt = qsbDomain` for classical `ownerAuthSig` (rejected if
    `isPQOnly(owner) == true`), isolates reverting/paused ERC-20s via bounded-gas
    `trySafeTransfer`, transitions to `Closed` strictly when
    `trackedTokens[vaultId].length == 0`, allows permissionless `sweepResidual`
    strictly to `committedPayoutRecipient`, and validates `BunkerNet`
    (`chainID = 3` / EVM `4691`) `qsbDomain` vectors rejecting EVM ID
    substitution.
  * `IIP-68` composition (§13.8): Class B `GuardUnbindFinalize` cannot bypass
    an `OPEN` bounty before `lockUntilBlock` or with live commitments, and
    cannot close a `WON` bounty before permissionless `RELEASE` to `PAID`;
    `CancelAndRotateOwner` preserves `IIP-68` bounty state and `lockUntilBlock`,
    while `CancelAndTransfer` rejects on `OPEN`/`WON`.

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
* **Voter rewards and Stage 2 per-bucket pinning.** By default, IIP-59 reward
  routing is account-level and ECDSA-controlled (§10). Rewards already compounded
  into a guarded bucket are protected principal. From `QSBHarmonizeHeight`,
  owners and guards MAY pin Class B bucket rewards via `BindBucketGuardV2`,
  `SET_REWARD_PIN` (`GuardedBucketOpV2` `op = 10`), `TRANSFER`, or
  `CancelAndRotateOwner` either to enforced `autoStake` compounding
  (`rewardPinFlag = true`) or to a guard-pinned hash-hidden / `PQ_ONLY`
  `rewardRecipient`, preventing a compromised ECDSA owner key from redirecting
  future bucket rewards. For unpinned buckets, owners SHOULD enable `autoStake`
  and set the guarded bucket as their AutoDeposit target before a break.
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
* **Lost guard key and scheme quarantine.** A healthy hard-lock Class B bucket
  (`unbindDelay = 0` and `TIER_2_ANCHOR`) remains locked without its guard key;
  seed-derived keys (§12) and optional `unbindDelay = UNBIND_DELAY_SECONDS`
  mitigate accidental loss. If the guard's primary scheme enters
  `TIER_3_QUARANTINED`, recovery (`GuardUnbindInitiate` / `GuardUnbindFinalize`)
  succeeds **only** with a backup post-quantum anchor `pk2` matching the
  `recoveryCommit` committed at bind/rotate while healthy `TIER_2_ANCHOR` (from
  a distinct hash family); buckets with `recoveryCommit == bytes64(0)` remain
  **frozen** (rescuable only by hard fork), even if `owner` is later flipped to
  `PQ_ONLY` in `0x640001`, preventing a compromised classical ECDSA key from
  exploiting `PQ_ONLY` registration to bypass quarantine protection (§13.4).
  Holders SHOULD therefore commit a distinct-family backup anchor `pk2` in
  `recoveryCommit` at bind time.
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
* **Class A and optional/quarantined Class B recovery security scope.**
  Because Class A (`VaultCreate`) requires either an `IIP-64` `PQ_ONLY` owner
  (setting `ownerPQConfirmed = true`) OR an immutable `coldRecoveryRecipient`
  (setting `ownerPQConfirmed = false`, receiving 100% of funds on both
  `VaultFinalizeExit` and pre-expiry `EvacuateToCold`), a compromised classical
  `secp256k1` owner cannot drain a Class A vault via the dual-clock 90-day
  (`7,776,000` s + `2,592,000` blocks) exit, nor can it DoS-close an active
  Class A vault or disable `VaultCancelExit` by flipping bare live
  `isPQOnly(owner)` against a healthy `Guard` (which may `VaultCancelExit`
  whenever `ownerPQConfirmed == false`), nor can `Guard` redirect funds to an
  arbitrary address or cancel an `ownerPQConfirmed == true` owner's exit. On
  Class B, healthy `Guard` cancels forged recovery requests (`Guard > Owner`)
  across the dual-clock window and may atomically escape via
  `CancelAndRotateOwner` / `CancelAndTransfer`, while `POST_CANCEL_COOLDOWN`
  (`86,400` s) blocks alternating `INITIATE`/`CANCEL` griefing loops, and
  primary scheme quarantine never downgrades a bucket to classical ECDSA or
  bare live `isPQOnly(owner)` control. Users requiring unconditional
  post-quantum protection against an owner-key break under healthy cryptography
  MUST use Class B with `unbindDelay = 0`.
* **ERC-20 co-custody vault asset scope (`PQAssetVault`, §13.7).** Owner-only
  `depositERC20` and `MAX_TRACKED_TOKENS = 32` prevent third-party token spam;
  balance-delta accounting isolates fee-on-transfer tokens per vault;
  `nonReentrant` blocks token callback reentrancy; bounded-gas `trySafeTransfer`
  isolates paused or reverting tokens during `evacuateToCold` and
  `finalizeExit`; vaults close strictly when `trackedTokens` is empty; and
  permissionless `sweepResidual` rescues late-unpaused balances strictly to
  `committedPayoutRecipient`. External rebasing tokens that alter pool balances
  outside `depositERC20` / `withdrawERC20` remain unsupported.
* **Block-level SLH-DSA congestion and `GuardUnbindCancel` liveness.** Because
  each SLH-DSA-SHA2-192s signature is 16,224 bytes, sustained congestion or
  deliberate block filling with valid PQ operations can delay
  `GuardUnbindCancel` transactions on Class B. Nodes SHOULD enforce strict
  pre-verification mempool admission (§9.6), per-sender/per-bucket rate limits,
  and prioritization for valid `GuardUnbindCancel` operations referencing an
  active `PendingUnbind`.
* **Explorer and UI disclosure for Class A.** Block explorers and wallets MUST
  NOT label a Class A vault as permanently locked; they SHOULD clearly display
  its Class A co-custody status, whether a `PendingUnbind` is active, and both
  dual-clock maturity thresholds (`expiresAt` consensus timestamp and
  `startHeight + MIN_UNBIND_BLOCKS` block height).
* **Class B Guard delegation warning.** Because Class B grants `Guard > Owner`
  sovereignty, delegating a Class B guard key to an untrusted third party grants
  that party unilateral control over the bucket. Third-party co-custody MUST use
  Class A vaults.

## Revision History

**Draft 6 (2026-12-04, revised 2026-12-11)** harmonizes IIP-65 with IIP-64
(`IPQKeyRegistry` `0x640001`, `Type 0x05`, and `0x64000B`), IIP-67
(`ICipherRegistry` `0x670001`), and forward IIP-68 (`BountyGuard`) composition,
adds the companion `PQAssetVault` ERC-20 co-custody profile, and splits Mainnet
activation into **Stage 1 (`QSBHeight`, Phase I: Days 1–30 · Dec 2026, scaling
through Phase III)** and **Stage 2 (`QSBHarmonizeHeight`, Phase IV: Days 81–100 ·
By March 2027)** while preserving 100% of Draft 5's Class B + Class A
architecture:

* Header, §1, §2, §10, §13.8: breaks circular prerequisites into explicit
  two-stage partial-order activation — Stage 1 (`QSBHeight`, §§1–12, `ParamsV1`,
  zero runtime dependency on IIP-64 or IIP-67) and Stage 2
  (`QSBHarmonizeHeight >= max(QSBHeight, BunkerEvolutionHeight, IIP64ActivationHeight)`,
  gated on IIP-64 ratification of `isPQOnly(address)`, `registry(address)`,
  `0x64000B` version `0x02` frames, and `PQ_ONLY` semantics, §13, `ParamsV2`,
  enabling execution-position `ICipherRegistry(0x670001)`
  `getScheme(schemeId).tier` / `quarantineEpoch(schemeId)` reads,
  `IPQKeyRegistry(0x640001)` reads, rejection of `TransferStake` consignments
  signed by `PQ_ONLY` accounts, `IIP-67`-aligned prohibition on classical
  `0x0000` quarantine authority over `TIER_2_ANCHOR` / `TIER_2_ACTIVE` schemes,
  checked `uint32 algID ↔ uint16 schemeId` narrowing, `Type 0x05` sponsor
  decoupling, and `IIP-68` `BountyGuard` non-bypass composition).
* §4, §8, §9.2, §9.5, §11: replaces local disk block-header lookups for
  `anchorHash` with an in-state EIP-2935-style block-hash ring buffer
  (`_anchorRing = 13`, `ANCHOR_RING_SIZE = 262,144`, active from `QSBHeight`)
  and adds the EVM-callable **`QSBContextPrecompile`** at `0x650002` (gated at
  `QSBHarmonizeHeight`, flat gas `G_QSB_CONTEXT_VIEW = 200`, exposing
  `anchorBlockHash(uint64)` and `qsbDomain()` via `STATICCALL`), so both
  state-snapshot validators and EVM contracts (`PQAssetVault`) verify anchors
  deterministically without historical headers on disk.
* §3(c), §4, §5, §6, §7, §8, §9.2, §9.4, §9.5, §10, §11, §13.2, §13.5: adds
  immutable `firstBoundHeight` to `BucketGuard` (field `6`) and `BucketGuardV2`
  (field `15`, with wire-safe Stage-1 -> Stage-2 decoding via field `7`
  `nextRequestId` and read-normalization `0 -> boundHeight`), finalizes Stage 2
  allocations (`ActionCore 66–75`, `ReceiptStatus 225–240` including
  `239 = ErrQuarantineFrozenClassicalOwner` and `240 = ErrOwnerIsPQOnly`, and
  `StakingNamespace 13 = _anchorRing`), specifies `BucketGuardV2` initialization
  for IIP-66 `OpReleaseSelfStake` (`op = 10`, sub-op `0`), reconciles
  endorsed-bucket guarding and ops `7–9` (`INTENT_TO_REVOKE`, `REVOKE`,
  `ENDORSE`) with IIP-66 §3.2 (`_endorserConsent`, active at
  `max(QSBHarmonizeHeight, QConGuardHeight)`), completes Stage 2 wire formats
  (`BindBucketGuardV2`, `NewGuardV2`, `GuardedBucketOpV2`, `CALL-v2`,
  `ACCEPT_B_V2`, `QSBSizeV2`, `SET_REWARD_PIN` `op = 10`), adds the `BunkerNet`
  (`chainID = 3` / EVM `4691`) `qsbDomain` profile, and specifies that Class B
  `unbindDelay` is immutable except via guard-signed `CancelAndRotateOwner` /
  `CancelAndTransfer` or tombstone rebind.
* §13.1–§13.6: enforces a dual-clock 90-day recovery window
  (`UNBIND_DELAY_SECONDS = 7,776,000` consensus seconds AND
  `MIN_UNBIND_BLOCKS = 2,592,000` blocks) so chain halts cannot burn guard
  cancel/evacuation windows; requires `ACCEPT_B_V2` to commit `recoveryCommit`
  (`SHA-512(uint16_be(algID2) || pk2)` distinct-family backup anchor or
  `bytes64(0)`) and restricts quarantined Class B `GuardUnbindInitiate` /
  `GuardUnbindFinalize` **exclusively** to `pk2` matching `recoveryCommit`
  (freezing buckets with `recoveryCommit == 0` for hardfork rescue, with zero
  bare `isPQOnly(owner)` bypass); gates Class A `VaultCancelExit`
  (`IoTeX-PQ-Vault-ExitCancel-v1`) and `cancelCooldown` on explicit
  `VaultBucket.ownerPQConfirmed` (set `true` only if `isPQOnly(owner) == true`
  at `VaultCreate` or later acknowledged via co-signed `VaultConfirmOwnerPQ` /
  `VaultRotateOwner`, never bare live `isPQOnly(owner)`); and retains post-break
  cold-recovery custody (`coldRecoveryRecipient` + `EvacuateToCold`),
  cancel-loop defense (`CancelAndRotateOwner` + `POST_CANCEL_COOLDOWN = 86,400`
  s), and per-bucket reward pinning (`SET_REWARD_PIN` `op = 10` and `Type 0x05`
  hash-hidden `BindBucketGuardV2`).
* §13.7: specifies `IPQAssetVault` / `PQAssetVault` at
  `0x0000000000000000000000000000000000650001` (reading `anchorBlockHash` and
  `qsbDomain` via `STATICCALL` to `QSBContextPrecompile` `0x650002`) with
  owner-only `depositERC20`, per-creator `createNonce(owner)` in `CREATE_ACCEPT`,
  `MAX_TRACKED_TOKENS = 32`, `keccak256(abi.encode(tokens))` binding in
  `evacuateToCold`, 64-byte `SHA-512(ERC20_VAULT_CALL_op3)` in `ROTATE_ACCEPT`
  (`op = 8`) and `sha256` `newGuardCommit`, `0x64000B` version `0x02`
  context-bearing verification (`ctx = IoTeX-PQ-ERC20Vault-v1`, 22 bytes) over
  `qsbDomain` and `boundOwnerNonce`, explicit `ownerPQConfirmed` (with co-signed
  `confirmOwnerPQ`, `op = 9`) gating `cancelExit` and `cancelCooldown`, EIP-712
  `OwnerVaultAuth` (`salt = qsbDomain`) for classical `ownerAuthSig`,
  bounded-gas `trySafeTransfer` fault isolation, `Closed` transition strictly
  when `trackedTokens` is empty, and permissionless `sweepResidual(vaultId,
  token)`.
* Test Cases, Security Considerations, Rationale: updated for all Stage 1 /
  Stage 2 invariants.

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
