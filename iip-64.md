```
IIP: 64
Title: PQAI Accounts — Post-Quantum Account Authentication and Legacy Signature Retirement
Author: Xinxin Fan (@cryptoxfan)
Discussions-to: https://community.iotex.io/c/governance-proposals
Status: Draft
Type: Standards Track
Category: Core
Created: 2026-05-14
Updated: 2026-12-16
Requires: 60, 61
Related: 63, 65, 66, 67
Replaces: N/A
```

## Simple Summary

`IIP-64` upgrades IoTeX user, contract-admin, and hardware/application accounts to post-quantum (PQ) cryptography while letting existing users keep their `0x` addresses. It introduces three account-layer primitives on IoTeX Mainnet: a unified PQ signature verification precompile (`0x64000B`, version `0x02`) supporting FIPS 204/205 pure-mode context strings; a singleton `PQKeyRegistry` (`0x640001`) that binds single PQ keys or cross-family 2-of-2 hybrid bundles to `0x` addresses and exposes `isPQOnly(address)`; and an EIP-2718 `Type 0x05` PQ transaction format governed by a four-state account machine. Activating PQ-only mode atomically clears any pre-existing `EIP-7702` delegation and permanently retires the account's legacy ECDSA key. `IIP-64` also retires quantum-vulnerable pairing precompiles and defines a governance-gated, staged retirement of legacy ECDSA transactions, while deferring any untouched cold-wallet rescue mechanism to a standalone future IIP.

## Abstract

This proposal specifies the **PQAI Accounts** pillar of IoTeX's Post-Quantum & Post-AI Security Charter (`IIP-63`). It defines the normative account-layer changes required on IoTeX Mainnet:

1. **Unified PQ Verification Precompile (`0x64000B`, version `0x02`):** A context-bearing, fail-closed verification interface supporting NIST-standardized `ML-DSA` (FIPS 204) and `SLH-DSA` (FIPS 205) schemes under a shared `uint16` Mainnet algorithm namespace, added or retired exclusively through audited governance hard forks.
2. **Same-`0x` `PQKeyRegistry` (`0x640001`):** A non-upgradeable system contract binding existing `0x` addresses—and newly derived `NATIVE_PQ` addresses—to single PQ keys or immutable 2-of-2 cross-family (`ML-DSA` AND `SLH-DSA`) hybrid bundles, exposing `isPQOnly(address)`, strict enrollment-versus-rotation authorization predicates, and successor Proof-of-Possession checks.
3. **`Type 0x05` PQ Transactions & Four-State Account Machine:** An EIP-2718 typed transaction envelope carrying inline PQ public keys and signatures, governed by one unambiguous **Account State × Fork Stage** acceptance matrix across `UNREGISTERED`, `TRANSITIONAL_HYBRID`, `PQ_ONLY`, and `NATIVE_PQ` states.
4. **Atomic `EIP-7702` Delegation Retirement & Pairing/ECDSA Sunset:** Atomic clearing of pre-existing `EIP-7702` delegation code upon `PQ_ONLY` activation, rejection of legacy inner-signature paths, consensus retirement of quantum-vulnerable pairing precompiles (`EIP-4844` `0x03`/`0x0a` KZG and pairing precompiles), and governance-gated staged ECDSA retirement.

Architectural charter rules reside in `IIP-63`, staking Asset Shelter in `IIP-65`, pure-hash Roll-DPoS consensus in `IIP-66`, and experimental verifier testing on `BunkerNet` in `IIP-67`.

---

## 1. Motivation and Scope

### 1.1 Account-Layer Threat Model and Security Bounds

IoTeX Externally Owned Accounts (EOAs) currently derive 20-byte `0x` addresses from `Keccak-256(pk_secp256k1)[12:32]` and authenticate transactions with ECDSA over `secp256k1`. Both elliptic-curve cryptography (via Shor's algorithm on a future cryptographically relevant quantum computer, CRQC) and newer algebraic assumptions (via classical or AI-accelerated cryptanalysis) represent long-horizon risks that require years of ecosystem, wallet, and custody migration lead time.

This specification evaluates account mechanisms against two distinct timelines:

| Timeline | Definition | Security Consequence |
| :--- | :--- | :--- |
| **`T-governance`** | Legacy ECDSA is restricted or retired by governance policy while `secp256k1` remains unbroken. | An ECDSA signature still distinguishes the key holder from an attacker. |
| **`T-break`** | A CRQC or classical algorithmic break allows extracting `sk` from an exposed `secp256k1` public key. | Any mechanism authenticated solely by an exposed `secp256k1` key is forgeable and **MUST NOT** be treated as post-break rescue. |

**IoTeX network and cryptographic bounds:**

* **Block interval (`2.5 seconds`):** Post-Wake (`IIP-42`), IoTeX produces blocks every **2.5 seconds** (`34,560 blocks/day`, `12,614,400 blocks/year`) across 36 consensus delegates (24 active block producers per epoch). While a 2.5-second confirmation window narrows mempool on-spend attacks compared to slower chains, any EOA that has ever signed a transaction has an exposed public key vulnerable to offline at-rest attacks (`Class 2` CRQC) and harvest-now-decrypt-later collection.
* **Hash-hidden address bound (`~2^80` quantum preimage):** An EOA whose `secp256k1` public key has never been published on-chain is protected only by the **160-bit truncated target** of its 20-byte address. Under Grover's algorithm, generic quantum preimage search against a 160-bit output requires approximately `~2^80` work (not `2^128`, which applies only to an untruncated 256-bit digest). Unexposed accounts therefore retain meaningful at-rest protection today, but still warrant migration to PQ keys.
* **256-bit message-digest collision bound:** `Keccak-256` and `SHA-256` provide `~2^128` generic quantum preimage resistance. Against generic quantum collision search, the BHT bound is `~2^(n/3) ≈ 2^85` query work (requiring 768 output bits for 256-bit generic quantum collision resistance), while memory-constrained quantum models (CNS) give `~2^(2n/5) ≈ 2^102`. Because `Type 0x05` and registry signing hashes use 256-bit `Keccak-256` commitments, choosing a NIST Category 3 or Category 5 signature algorithm does **not** raise collision resistance of the signed digest above 256-bit hash collision strength (consistent with FIPS 204). Protocol transcripts mitigate multi-target collision exposure through explicit domain separation and FIPS pure-mode context strings (`§3.2`, `§4.5`), and future hard forks may widen transcript digests if hash collision margins ever tighten.

### 1.2 Scope Boundaries and Relationship to Sister IIPs

Under `IIP-63`, each PQAI proposal owns exactly one layer so rules never conflict across documents:

| Proposal | Normative Owner Of | Interface with `IIP-64` |
| :--- | :--- | :--- |
| **[IIP-63](./iip-63.md)** | Three Laws of PQAI Cryptography, Two-Track architecture, Mainnet delivery order, and governance approval gates. | Governs `IIP-64` readiness gates, hard-fork-only Mainnet algorithm admission, and sunset voting prerequisites. |
| **IIP-64 (this spec)** | `0x64000B` (v`0x02`) precompile, `PQKeyRegistry` (`0x640001`), `Type 0x05` tx format, 4-state account machine, atomic `EIP-7702` retirement, pairing precompile retirement, and account-layer ECDSA sunset. | Authoritative specification for all EVM account PQ verification and `isPQOnly(address)` queries. |
| **[IIP-65](./iip-65.md)** | Voluntary pure-hash **Asset Shelter** (`SLH-DSA-SHA2-192s`) for staked IOTX buckets. | Standalone on Mainnet; `IIP-64` enables `Type 0x05` as an outer sponsor envelope for `IIP-65` operations and provides `0x64000B` (v`0x02`) + `isPQOnly(address)` for EVM consumers. |
| **[IIP-66](./iip-66.md)** | Pure-hash Roll-DPoS consensus (`SLH-DSA-SHA2-192s` cold roots + volatile `XMSS-SHA2_16_192` endorsements + hourly checkpoints) and hybrid PQ P2P transport. | Independent of `IIP-64`; `IIP-64` enables `Type 0x05` outer sponsor transport for `IIP-66` `GuardedCandidateOp` payloads. |
| **[IIP-67](./iip-67.md)** | Independent experimental **BunkerNet** testnet (`EVM ChainID = 4691` / `Native = 3`), sandboxed verifier trials, and open cryptanalytic bounties. | Zero runtime dependency on Mainnet; `BunkerNet` arena IDs (`0x8000..0xFFFF`) are **permanently rejected** on Mainnet. |

### 1.3 Conventions

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in RFC 2119. All multi-byte integers in binary frames and transcripts are big-endian (`uint16_be`, `uint32_be`, `uint64_be`).

---

## 2. Cryptographic Algorithms and Mainnet Namespace

### 2.1 Security Targets and Multi-Assumption Policy

NIST Security Categories compare attack costs against reference symmetric constructions (Category 1 ≈ AES-128, Category 2 ≈ SHA-256 collision, Category 3 ≈ AES-192, Category 5 ≈ AES-256) rather than asserting a single universal quantum bit-security number. Under `IIP-63` Laws II and III:

* **User account default:** Everyday EOA accounts **MUST** default to **NIST Category 3** (`ML-DSA-65`, `0x0002`, or co-primary hash-based `SLH-DSA-SHA2-192s`, `0x0012`). Category 2 (`ML-DSA-44`, `0x0001`) and Category 1 (`SLH-DSA-SHA2-128s/f`, `0x0010`/`0x0011`) **MAY** be used only for explicitly bounded, short-lived, or low-value contexts and **MUST** be surfaced with their lower NIST Category in wallet metadata.
* **Co-primary hash-based option:** `SLH-DSA-SHA2-192s` (`0x0012`) and `SLH-DSA-SHA2-256s` (`0x0014`) are first-class account options so any user, custodian, or hardware credential can avoid lattice assumptions entirely without waiting for a protocol change.
* **Mandatory 2-of-2 cross-family hybrid for high-value admin roles:** Protocol-treasury, bridge, upgrade-proxy, and other designated high-value smart-contract admin accounts **MUST** enroll a 2-of-2 cross-family hybrid bundle pairing a lattice key (`ML-DSA-87`, `0x0003`, Category 5; or `ML-DSA-65`, `0x0002`, Category 3) **AND** a hash-based anchor key (`SLH-DSA-SHA2-192s`, `0x0012`, or `SLH-DSA-SHA2-256s`, `0x0014`), locking the immutable `isHybridRequired` bit in `PQKeyRegistry` (`§4.4`). Both signatures **MUST** verify on every ordinary transaction; a missing or failing component **MUST NEVER** silently relax `AND` to `OR`.
* **Hard-fork-only Mainnet admission & retirement (`IIP-63` Law II):** IoTeX Mainnet does **not** deploy a live permissionless algorithm registry or on-chain verifier sandbox VM (experimental verifier sandboxes belong strictly to `BunkerNet` under `IIP-67`). Adding, re-parameterizing, or retiring any algorithm—and especially any core hash-based anchor—on Mainnet **REQUIRES** an audited, governance-approved Mainnet hard fork.
* **Prohibited constructions:**
  * Unnoised / Lattice Isomorphism (`LIP`) schemes (`HAWK`, `BLIP`, `BLS26`) and low-degree prime-field algebraic hashes (`Poseidon`, `Poseidon2`, `Rescue`) are **PROHIBITED** for account and custody signing. All hash-based account signatures **MUST** instantiate over standard bit-mixing or sponge hashes (`SHA-2`, `SHAKE-256` / `Keccak`).
  * Stateful `XMSS` (`0x0030`) is restricted strictly to volatile RAM-only Roll-DPoS consensus signing under `IIP-66` and **MUST NOT** be accepted for `PQKeyRegistry` accounts or `Type 0x05` transactions.
  * `FN-DSA / FALCON` (`0x0080`) is reserved and inactive pending final FIPS 206 standardization and constant-time hardware-safe review.

### 2.2 Canonical `uint16` Algorithm Namespace and Active Mainnet Table

All algorithm identifiers across `IIP-64` use canonical `uint16` values (`uint16_be` in binary frames and transcripts; zero-padded `uint16` in Solidity ABI, rejecting nonzero high bits):

| Range | Authority & Mainnet Dispatch Rule |
| :--- | :--- |
| `0x0000` | Invalid / unset secondary slot marker ONLY. MUST revert in `0x64000B`. |
| `0x0001 .. 0x00FF` | **Core Mainnet Protocol IIPs** — native pure-Go verified schemes listed below. |
| `0x0100 .. 0x7FFF` | **Reserved for future governance-approved Mainnet hard-fork upgrades** (e.g., audited algorithms graduating from `BunkerNet` + Canary Testnet per `IIP-63`). Unassigned IDs MUST revert. |
| `0x8000 .. 0xFFFF` | **Strictly `BunkerNet` experimental arena (`IIP-67`)** — **MUST ALWAYS REVERT** on IoTeX Mainnet (`4689`) and Canary Testnet (`4690`). |

**Active and reserved core Mainnet identifiers (single source of truth):**

| Algorithm | `algID` (`uint16`) | NIST Cat. | PubKey (B) | Sig (B) | OID | Mainnet Account Status |
| :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| `ML-DSA-44` | `0x0001` | 2 | 1,312 | 2,420 | `2.16.840.1.101.3.4.3.17` | Active (bounded/low-value only) |
| `ML-DSA-65` | `0x0002` | 3 | 1,952 | 3,309 | `2.16.840.1.101.3.4.3.18` | **Active (default user key)** |
| `ML-DSA-87` | `0x0003` | 5 | 2,592 | 4,627 | `2.16.840.1.101.3.4.3.19` | **Active (recommended lattice half of 2-of-2 admin hybrid)** |
| `SLH-DSA-SHA2-128s` | `0x0010` | 1 | 32 | 7,856 | `2.16.840.1.101.3.4.3.20` | Active (short-lived only; NOT an anchor) |
| `SLH-DSA-SHA2-128f` | `0x0011` | 1 | 32 | 17,088 | `2.16.840.1.101.3.4.3.21` | Active (short-lived only; NOT an anchor) |
| `SLH-DSA-SHA2-192s` | `0x0012` | 3 | 48 | 16,224 | `2.16.840.1.101.3.4.3.22` | **Active — Core Hash Anchor** (co-primary account, hybrid anchor, `IIP-65`/`IIP-66`) |
| `SLH-DSA-SHA2-192f` | `0x0013` | 3 | 48 | 35,664 | `2.16.840.1.101.3.4.3.23` | Active (high-frequency signing / hardware telemetry) |
| `SLH-DSA-SHA2-256s` | `0x0014` | 5 | 64 | 29,792 | `2.16.840.1.101.3.4.3.24` | **Active — Core Hash Anchor** (maximum-margin hash anchor) |
| `SLH-DSA-SHA2-256f` | `0x0015` | 5 | 64 | 49,856 | `2.16.840.1.101.3.4.3.25` | Active in `0x64000B` (note: exceeds 49,152 B standard calldata limit; see `§8`) |
| `SP 800-230` limited-use SLH-DSA | `0x0016–0x001B` | 1/3/5 | per set | per set | pending final | **Reserved — inactive** (hard `2^24` sig cap; low-count identity only if later activated) |
| `SLH-DSA-SHAKE-{128s..256f}` | `0x0020–0x0025` | 1/3/5 | `0x0022`: 48 | `0x0022`: 16,224 | `2.16.840.1.101.3.4.3.26–31` | **Reserved — inactive** (Keccak/sponge hash-family backup via hard fork) |
| `XMSS-SHA2_16_192` | `0x0030` | 3 | 52 | 1,636 | `0x0000000E` | **Consensus-only (`IIP-66`) — REJECTED in `0x64000B` / `PQKeyRegistry`** |
| `XMSS` additional sets | `0x0031–0x003F` | 3/5 | per set | per set | SP 800-208 | **Reserved for `IIP-66` consensus agility — REJECTED for accounts** |
| `FN-DSA-512` | `0x0080` | pending | 897 | 666 | pending FIPS 206 | **Reserved — inactive** |

> **Anchor eligibility rule:** Only `SLH-DSA-SHA2-192s` (`0x0012`) and `SLH-DSA-SHA2-256s` (`0x0014`) qualify as **Core Hash Anchors** for mandatory 2-of-2 hybrid bundles (plus `0x0022`/`0x0024` only if explicitly activated by a future hard fork). Category 1 schemes (`0x0010`/`0x0011`) **MUST NOT** serve as anchors.

---

## 3. Unified PQ Signature Verification Precompile (`0x64000B`, Version `0x02`)

A stateless precompiled contract is deployed at protocol address **`0x000000000000000000000000000000000064000B`** (shorthand `0x64000B`; relocated away from `0x0b` to avoid colliding with `EIP-2537` `BLS12_G1ADD` live since `IIP-60`). It provides the single authoritative EVM verification interface for `IIP-64`, `PQKeyRegistry`, smart-contract wallets, and EVM consumers of `IIP-65`.

### 3.1 Canonical Version `0x02` Input Frame

Every call to `0x64000B` **MUST** encode its calldata in the following packed binary frame (version `0x02` is the **sole** active frame version; version `0x01` is obsolete and **MUST REVERT**):

```text
// Byte offsets are half-open [start : end); all multi-byte integers are big-endian.
//
//   [0 : 1]                               version  (uint8,  MUST equal 0x02)
//   [1 : 3]                               algID    (uint16, big-endian; see §2.2)
//   [3 : 4]                               ctxLen   (uint8,  0 <= C <= 255)
//   [4 : 4+C]                             ctx      (C = ctxLen bytes; FIPS 204/205 context)
//   [4+C : 6+C]                           pkLen    (uint16, big-endian)
//   [6+C : 6+C+P]                         pk       (P = pkLen bytes)
//   [6+C+P : 10+C+P]                      msgLen   (uint32, big-endian; 1 <= M <= 65,536)
//   [10+C+P : 10+C+P+M]                   msg      (M = msgLen bytes)
//   [10+C+P+M : 14+C+P+M]                 sigLen   (uint32, big-endian)
//   [14+C+P+M : 14+C+P+M+S]               sig      (S = sigLen bytes)
//
// Exact length invariant: len(calldata) MUST equal 14 + C + P + M + S.
```

### 3.2 FIPS 204 / FIPS 205 Pure-Mode Context Semantics

* **Pure-mode verification only:** For `ML-DSA` (`0x0001..0x0003`, FIPS 204 §5.3) and `SLH-DSA` (`0x0010..0x0015`, FIPS 205 §10.2), `0x64000B` executes **pure-mode** verification with the supplied `ctx` byte string: internally constructing `M' = 0x00 || uint8(ctxLen) || ctx || msg` per the NIST standards. Pre-hash variants (`HashML-DSA` / `HashSLH-DSA`) are not used by version `0x02`.
* **Explicit separation of `ctx` and `msg`:** Protocol callers pass a fixed ASCII domain tag in `ctx` (e.g., `ctx = "IoTeX-PQ-Tx-v1"` for `Type 0x05`, `"IoTeX-PQ-Register-v1"` for registration, `"IoTeX-PQ-Rotate-v1"` for rotation, `"IoTeX-PQ-Activate-v1"` for PQ-only activation) and pass their 32-byte signing digest or fixed-length binary transcript in `msg`.
* **No implicit message inspection:** `0x64000B` does **not** parse `msg` for an embedded tag or chain ID and does **not** reject 32-byte hashes. Domain separation and chain-ID binding are enforced by each caller's `ctx` string and transcript definition (`§4.5`). External dapp callers **SHOULD** supply a non-empty application-specific `ctx` (1–255 ASCII bytes) and bind `evmChainId` and `address(this)` inside `msg`.
* **Native protocol preservation:** Native Go handlers in `IIP-65` (`qsbDomain`, `uint32_be(nativeChainID)`) and `IIP-66` (`qconDomain`, `uint32_be(nativeChainID)`) retain their exact native transcripts and invoke the shared pure-Go `pkg/pqcrypto` verifier directly without altering historical wire encodings.

### 3.3 Fail-Closed Error Handling and Output

* **Valid signature:** Returns a 32-byte big-endian word `0x0000...0001`.
* **Well-formed input, invalid signature:** Returns a 32-byte word `0x0000...0000`.
* **Malformed or disallowed input (`REVERT` — fail closed):** The precompile **MUST REVERT** (never returning `0x00`) if any of the following hold:
  1. `len(calldata) < 14`, or `version != 0x02`, or `len(calldata) != 14 + ctxLen + pkLen + msgLen + sigLen` (truncation or trailing bytes).
  2. `algID` is `0x0000`, unknown, reserved/inactive, retired/disabled at the current block height, consensus-only (`0x0030..0x003F`), or in the `BunkerNet` arena range (`0x8000..0xFFFF`).
  3. `pkLen` or `sigLen` does not equal the exact canonical byte length of `algID` in `§2.2`.
  4. `msgLen == 0` or `msgLen > 65,536` (`MAX_MSG_BYTES`).
  5. Insufficient gas to cover the precompile's deterministic gas cost (`§3.4`).

### 3.4 Provisional Gas Schedule and Pure-Go Verification Baseline

Total precompile gas is:

```text
gas(algID, msgLen) = baseVerifyGas(algID) + 6 * ceil(msgLen / 32)
```

where `6 * ceil(msgLen / 32)` charges message-hashing work (matching EVM `KECCAK256` word pricing) and `baseVerifyGas` is benchmarked provisionally against `ecrecover` (`3,000` gas). Final constants **MUST** be pinned from reproducible pure-Go benchmarks before `PQAccountHeight` activation.

| Algorithm | `algID` | Relative Verify Cost vs `ecrecover` | Provisional `baseVerifyGas` |
| :--- | :---: | :---: | :---: |
| `ML-DSA-44` | `0x0001` | ~0.9× | `2,700` |
| `ML-DSA-65` | `0x0002` | ~1.5× | `4,500` |
| `ML-DSA-87` | `0x0003` | ~2.0× | `6,000` |
| `SLH-DSA-SHA2-128s` | `0x0010` | ~37× | `111,000` |
| `SLH-DSA-SHA2-128f` | `0x0011` | ~65× | `195,000` |
| `SLH-DSA-SHA2-192s` | `0x0012` | ~85× | `255,000` |
| `SLH-DSA-SHA2-192f` | `0x0013` | ~120× | `360,000` |
| `SLH-DSA-SHA2-256s` | `0x0014` | ~140× | `420,000` |
| `SLH-DSA-SHA2-256f` | `0x0015` | ~180× | `540,000` |

Consensus-critical verification in `iotex-core` (`pkg/pqcrypto`) **MUST** use audited, deterministic, CGO-free pure-Go implementations conformance-tested against NIST ACVP vectors to eliminate C memory-safety bugs and cross-platform CGO nondeterminism.

---

## 4. Account-Mode State Machine and `PQKeyRegistry` (`0x640001`)

### 4.1 Account Modes

Every IoTeX account is in exactly one of four deterministic authentication modes tracked by `PQKeyRegistry` (`0x0000000000000000000000000000000000640001`):

| Mode ID | Name | Stored Flags | Meaning |
| :---: | :--- | :--- | :--- |
| `0` | **`UNREGISTERED`** | `active = false`, `pqOnly = false`, `isNativePQ = false` | Classical `secp256k1` EOA with no registered PQ key. |
| `1` | **`TRANSITIONAL_HYBRID`** | `active = true`, `pqOnly = false`, `isNativePQ = false` | Legacy `0x` EOA that has bound a PQ key (or 2-of-2 hybrid bundle) and temporarily requires **both** PQ and ECDSA signatures on `Type 0x05` transactions before retiring ECDSA. |
| `2` | **`PQ_ONLY`** | `active = true`, `pqOnly = true`, `isNativePQ = false` | Legacy `0x` EOA that has irreversibly retired its `secp256k1` key and cleared any `EIP-7702` delegation. Authenticated exclusively by its registered PQ key (or 2-of-2 bundle). |
| `3` | **`NATIVE_PQ`** | `active = true`, `pqOnly = true`, `isNativePQ = true` | Account whose `0x` address was derived directly from a PQ key or 2-of-2 hybrid bundle (`§4.4`). No `secp256k1` key ever existed; `isPQOnly(addr)` is `true` from creation. |

**Valid one-way state transitions:**
* `UNREGISTERED` → `TRANSITIONAL_HYBRID` (via `registerDualSignature` or `registerHybridBundle` with `enablePQOnly = false`)
* `UNREGISTERED` → `PQ_ONLY` (via `registerDualSignature` or `registerHybridBundle` with `enablePQOnly = true`, atomically clearing any `EIP-7702` delegation)
* `TRANSITIONAL_HYBRID` → `PQ_ONLY` (via `activatePQOnly`, `activatePQOnlyWithSignature`, or automatically at `PQSunsetHeight`, atomically clearing any `EIP-7702` delegation)
* `UNREGISTERED` (counterfactual `native_addr`) → `NATIVE_PQ` (via `registerNativePQ` or `registerNativePQHybrid`)

No state transition may ever revert an account to `UNREGISTERED` or from `PQ_ONLY` / `NATIVE_PQ` back to `TRANSITIONAL_HYBRID`.

### 4.2 Authoritative Account State × Fork Stage Acceptance Matrix

Three account-layer fork heights govern Mainnet progression (`§6.1`):
* **Stage 1 (`PQAccountHeight`):** Activates `0x64000B` (v`0x02`), `PQKeyRegistry` (`0x640001`), `Type 0x05`, atomic `EIP-7702` delegation retirement, and pairing precompile sunset.
* **Stage 2 (`PQLegacyRestrictHeight`):** Rejects legacy outer transactions from any account with `active == true`.
* **Stage 3 (`PQSunsetHeight`):** Separate governance-gated fork retiring legacy ECDSA outer transactions network-wide and enforcing `PQ_ONLY` semantics for all remaining `TRANSITIONAL_HYBRID` accounts.

| Account State | Stage 1 (`≥ PQAccountHeight`) | Stage 2 (`≥ PQLegacyRestrictHeight`) | Stage 3 (`≥ PQSunsetHeight`) |
| :--- | :--- | :--- | :--- |
| **`UNREGISTERED`** | **Legacy (`0x00..0x02`, `0x04`, native):** Accepted (ECDSA).<br>**`Type 0x05`:** Rejected. | **Legacy:** Accepted (ECDSA; optional fee/UI warning).<br>**`Type 0x05`:** Rejected. | **Legacy:** **Rejected.**<br>**`EIP-7702` dispatch:** Any `0xef0100` designator treated as empty code (no trie mutation; `§5.3`).<br>**`Type 0x05`:** Rejected *(unless a separate future recovery IIP applies; §7)*. |
| **`TRANSITIONAL_HYBRID`** | **Legacy (`0x00..0x02`, native):** Accepted (ECDSA); **`0x04` inner tuples targeting `addr` Rejected.**<br>**`Type 0x05`:** Accepted — **MUST verify BOTH PQ sig(s) AND valid ECDSA sig recovering `addr`.** | **Legacy (`0x00..0x04`, native):** **Rejected.**<br>**`EIP-7702` dispatch:** Any `0xef0100` designator treated as empty code (no trie mutation; `§5.3`).<br>**`Type 0x05`:** Accepted — **MUST verify BOTH PQ sig(s) AND valid ECDSA sig recovering `addr`.** | **Treated as `PQ_ONLY`** *(any residual `0xef0100` designator treated as empty code at EVM dispatch without trie mutation; `§5.3`)*:<br>**Legacy:** **Rejected.**<br>**`Type 0x05`:** Accepted — **PQ sig(s) ONLY; legacy fields MUST be empty.** |
| **`PQ_ONLY`** | **Legacy (`0x00..0x04`, native):** **Rejected.**<br>**`0x04` inner tuples targeting `addr`:** **Rejected** *(existing delegation cleared at transition)*.<br>**`Type 0x05`:** Accepted — **PQ sig(s) ONLY; legacy fields MUST be empty.** | **Identical to Stage 1:**<br>**Legacy:** **Rejected.**<br>**`Type 0x05`:** Accepted — **PQ sig(s) ONLY; legacy fields MUST be empty.** | **Identical to Stage 1:**<br>**Legacy:** **Rejected.**<br>**`Type 0x05`:** Accepted — **PQ sig(s) ONLY; legacy fields MUST be empty.** |
| **`NATIVE_PQ`** | **Legacy (`0x00..0x04`, native):** **Rejected.**<br>**`0x04` inner tuples targeting `addr`:** **Rejected.**<br>**`Type 0x05`:** Accepted — **PQ sig(s) ONLY; legacy fields MUST be empty.** | **Identical to Stage 1:**<br>**Legacy:** **Rejected.**<br>**`Type 0x05`:** Accepted — **PQ sig(s) ONLY; legacy fields MUST be empty.** | **Identical to Stage 1:**<br>**Legacy:** **Rejected.**<br>**`Type 0x05`:** Accepted — **PQ sig(s) ONLY; legacy fields MUST be empty.** |

> **Zero-contradiction guarantee:** `PQ_ONLY` and `NATIVE_PQ` accounts **never** supply ECDSA signatures in any stage—including Stage 1 and Stage 2—eliminating any conflict between hybrid enforcement and PQ-only operation.

### 4.3 `PQKeyRegistry` System Contract Interface (`0x640001`)

`PQKeyRegistry` is a non-upgradeable singleton system contract deployed at `0x0000000000000000000000000000000000640001`. Its `registry(address)` tuple layout and `isPQOnly(address)` view preserve exact ABI compatibility with `IIP-65` and external EVM consumers.

```solidity
interface IPQKeyRegistry {
    // Account mode constants:
    //   0 = UNREGISTERED, 1 = TRANSITIONAL_HYBRID, 2 = PQ_ONLY, 3 = NATIVE_PQ
    struct PQKey {
        uint16  schemeId;
        bytes   publicKey;
        uint16  secondarySchemeId;  // 0x0000 for single-scheme keys
        bytes   secondaryPublicKey; // empty for single-scheme keys
        uint64  registeredBlock;
        uint64  registrationNonce;
        bool    active;
    }

    // Core views (IIP-65 compatible)
    function registry(address account) external view returns (
        uint16 schemeId,
        bytes memory publicKey,
        uint16 secondarySchemeId,
        bytes memory secondaryPublicKey,
        uint64 registeredBlock,
        uint64 registrationNonce,
        bool active
    );
    function isPQOnly(address account) external view returns (bool);
    function accountMode(address account) external view returns (uint8);
    function isHybridRequired(address account) external view returns (bool);
    function activeKeyOwner(bytes32 keyOrBundleHash) external view returns (address);

    // Events
    event KeyRegistered(address indexed addr, uint16 schemeId, uint16 secondarySchemeId, bytes32 bundleHash, bool hybridRequired, bool pqOnly, uint64 nonce);
    event KeyRotated(address indexed addr, uint16 newSchemeId, uint16 newSecondarySchemeId, bytes32 newBundleHash, uint64 nonce);
    event PQOnlyActivated(address indexed addr, uint64 blockNumber, bool delegationCleared);

    // 1. Initial enrollment for UNREGISTERED legacy EOAs (T-governance-only; relayer-sponsorable)
    function registerDualSignature(
        address addr,
        uint16  schemeId,
        bytes calldata pqPublicKey,
        bool    enablePQOnly,
        uint64  deadlineBlock,
        bytes calldata pqSignature,    // PoP over IoTeX-PQ-Register-v1
        bytes calldata ecdsaSignature  // Legacy ECDSA sig over identical transcript
    ) external;

    // 2. Initial enrollment of a 2-of-2 cross-family hybrid bundle for UNREGISTERED legacy EOAs
    function registerHybridBundle(
        address addr,
        uint16  primarySchemeId,       // Lattice (e.g., 0x0003 ML-DSA-87 or 0x0002 ML-DSA-65)
        bytes calldata primaryPublicKey,
        uint16  secondarySchemeId,     // Core Hash Anchor (0x0012 or 0x0014)
        bytes calldata secondaryPublicKey,
        bool    lockHybridPolicy,      // Sets immutable isHybridRequired[addr] = true
        bool    enablePQOnly,
        uint64  deadlineBlock,
        bytes calldata primarySignature,
        bytes calldata secondarySignature,
        bytes calldata ecdsaSignature
    ) external;

    // 3. Initial enrollment for NATIVE_PQ accounts (no legacy ECDSA key; relayer-sponsorable)
    function registerNativePQ(
        uint16  schemeId,
        bytes calldata pqPublicKey,
        uint64  deadlineBlock,
        bytes calldata pqSignature     // PoP over IoTeX-PQ-Register-v1
    ) external returns (address nativeAddr);

    function registerNativePQHybrid(
        uint16  primarySchemeId,
        bytes calldata primaryPublicKey,
        uint16  secondarySchemeId,     // Core Hash Anchor (0x0012 or 0x0014)
        bytes calldata secondaryPublicKey,
        bool    lockHybridPolicy,
        uint64  deadlineBlock,
        bytes calldata primarySignature,
        bytes calldata secondarySignature
    ) external returns (address nativeAddr);

    // 4. Irreversible PQ-only activation (TRANSITIONAL_HYBRID -> PQ_ONLY; clears EIP-7702 delegation)
    function activatePQOnly() external;

    function activatePQOnlyWithSignature(
        address addr,
        uint64  deadlineBlock,
        bytes calldata primarySignature,
        bytes calldata secondarySignature // MUST be empty for single-key; REQUIRED for hybrid bundles
    ) external;

    // 5. Key rotation and monotonic single-key -> hybrid upgrade (authenticated by CURRENT PQ key(s))
    function rotateKey(
        address addr,
        uint64  deadlineBlock,
        uint16  newSchemeId,
        bytes calldata newPublicKey,
        bytes calldata currentSignature,
        bytes calldata newKeyPoPSignature
    ) external;

    function upgradeToHybridBundle(
        address addr,
        uint64  deadlineBlock,
        uint16  newPrimarySchemeId,
        bytes calldata newPrimaryPublicKey,
        uint16  newSecondarySchemeId,  // Core Hash Anchor (0x0012 or 0x0014)
        bytes calldata newSecondaryPublicKey,
        bool    lockHybridPolicy,
        bytes calldata currentSingleSignature,
        bytes calldata newPrimaryPoPSignature,
        bytes calldata newSecondaryPoPSignature
    ) external;

    function rotateHybridBundle(
        address addr,
        uint64  deadlineBlock,
        uint16  newPrimarySchemeId,
        bytes calldata newPrimaryPublicKey,
        uint16  newSecondarySchemeId,
        bytes calldata newSecondaryPublicKey,
        bytes calldata currentPrimarySignature,
        bytes calldata currentSecondarySignature,
        bytes calldata newPrimaryPoPSignature,
        bytes calldata newSecondaryPoPSignature
    ) external;
}
```

`isPQOnly(account)` **MUST** return `true` if `accountMode(account)` is `PQ_ONLY` (`2`) or `NATIVE_PQ` (`3`), OR if `block.number >= PQSunsetHeight` and `registry[account].active == true`. Otherwise it returns `false`.

### 4.4 Strict Enrollment vs. Rotation Authorization Rules

Every entry point enforces the exact state precondition below; any call violating its precondition **MUST REVERT** with zero state mutation:

| Entry Point | Permitted Account State(s) | Required Authorization | Forbidden / Key Invariant |
| :--- | :--- | :--- | :--- |
| `registerDualSignature` | **`UNREGISTERED` ONLY** | Valid `ecdsaSignature` recovering `addr` **AND** valid `pqSignature` (PoP) over `registration_hash`; `block.number <= deadlineBlock`. | **MUST REVERT if `active == true`.** A retired ECDSA key can **NEVER** overwrite or re-enroll an already-registered PQ key. |
| `registerHybridBundle` | **`UNREGISTERED` ONLY** | Valid `ecdsaSignature` recovering `addr` **AND** PoP from **both** `primary` and `secondary` keys over `registration_hash`. | **MUST REVERT if `active == true`.** `secondarySchemeId` MUST be an active Core Hash Anchor (`0x0012`/`0x0014`). |
| `registerNativePQ` / `registerNativePQHybrid` | **`UNREGISTERED` ONLY** (`nonce == 0`, `codeSize == 0`) | Valid PoP from new key(s) over `registration_hash`. | Derives `native_addr` deterministically; initializes directly in `NATIVE_PQ` (`isPQOnly = true`). |
| `activatePQOnly` | **`TRANSITIONAL_HYBRID` ONLY** | `msg.sender == addr` (authenticated via valid outer `Type 0x05` or legacy tx during Stage 1). | Atomically clears any pre-existing `EIP-7702` delegation (`§5.3`). |
| `activatePQOnlyWithSignature` | **`TRANSITIONAL_HYBRID` ONLY** | Valid `primarySignature` (and `secondarySignature` if bundle) from current active PQ key(s) over `activate_hash`; `block.number <= deadlineBlock`. | Relayer-sponsorable (`msg.sender` may be any address); atomically clears any pre-existing `EIP-7702` delegation. |
| `rotateKey` | **`TRANSITIONAL_HYBRID`, `PQ_ONLY`, or `NATIVE_PQ`** with `secondarySchemeId == 0` AND `!isHybridRequired[addr]` | Valid `currentSignature` by current active PQ key **AND** valid `newKeyPoPSignature` by new PQ key over `rotate_hash`. | **MUST REVERT** if `isHybridRequired[addr] == true` or `secondarySchemeId != 0` (blocks silent hybrid downgrade). |
| `upgradeToHybridBundle` | **`TRANSITIONAL_HYBRID`, `PQ_ONLY`, or `NATIVE_PQ`** with `secondarySchemeId == 0` | Valid `currentSingleSignature` by current active PQ key **AND** PoP from both new bundle keys over `rotate_hash`. | Never accepts ECDSA; `lockHybridPolicy` is monotonic (`false -> true` only). |
| `rotateHybridBundle` | **`TRANSITIONAL_HYBRID`, `PQ_ONLY`, or `NATIVE_PQ`** with `secondarySchemeId != 0` | Normally BOTH current signatures **AND** BOTH successor PoPs over `rotate_hash` (sole exception: hard-fork-disabled companion rule in `§4.6`). | Preserves `isHybridRequired[addr]`; never relaxes `AND` to `OR`; never allows a lattice key to replace a hash anchor unilaterally. |

**Key uniqueness, retired `keyOwner` cleanup, and `NATIVE_PQ` derivation:**

1. **Bundle and component hashes:**
   ```text
   keyHash(id, pk)                  = Keccak256(uint16_be(id) || keccak256(pk))
   bundleHash(id1, pk1, id2, pk2)   = Keccak256(uint16_be(id1) || keccak256(pk1) ||
                                                uint16_be(id2) || keccak256(pk2))
   ```
   For single-scheme keys, `id2 = 0x0000` and `pk2 = ""`.
2. **Active lookup vs. permanent non-reuse:** On registration, `PQKeyRegistry` writes `activeKeyOwner[h] = addr` and `everBoundOwner[h] = addr` for `bundleHash` and for each non-zero component `keyHash`.
   * No two distinct addresses may ever bind the same `keyHash` or `bundleHash`: registration and rotation **MUST REVERT** if `everBoundOwner[h] != address(0) && everBoundOwner[h] != addr` (and if `activeKeyOwner[h] != address(0)` for any newly installed component not retained by the same account during `rotateHybridBundle`).
   * Upon rotation, `PQKeyRegistry` **atomically deletes** `activeKeyOwner[oldHash]` for the retired bundle and every retired component (so retired keys can never resolve a `Type 0x05` sender), while preserving `everBoundOwner[oldHash] == addr` so retired keys can never be re-bound to another account.
3. **`NATIVE_PQ` address derivation and probabilistic collision handling:**
   ```text
   // Single-key NATIVE_PQ:
   native_addr = Keccak256(bytes("IoTeX-PQ-Addr-v1") || uint64_be(evmChainId) ||
                           bundleHash(schemeId, pk, 0x0000, ""))[12:32]

   // Hybrid-bundle NATIVE_PQ:
   native_addr = Keccak256(bytes("IoTeX-PQ-Addr-v1") || uint64_be(evmChainId) ||
                           bundleHash(primaryId, primaryPk, secondaryId, secondaryPk))[12:32]
   ```
   Because `native_addr` is truncated to 160 bits, it shares the same 160-bit address space as legacy EOAs (`~2^80` generic classical birthday collision queries, i.e., `2^(n/2)` for `n = 160` bits, not mathematically zero). Domain separation prevents accidental key-format confusion, and `registerNativePQ` / `registerNativePQHybrid` **MUST** fail closed if `accountMode(native_addr) != UNREGISTERED`, `nonce(native_addr) != 0`, or `codeSize(native_addr) != 0`. Counterfactual funding (receiving IOTX or tokens to `native_addr` with `nonce == 0` and `codeSize == 0` before calling `registerNativePQ`) is explicitly supported.
4. **Monotonic `registrationNonce`:** Every successful registration, activation-with-signature, upgrade, or rotation **MUST** verify the current `registrationNonce` inside the signed transcript and atomically increment `registrationNonce += 1`.

### 4.5 Domain-Separated Signing Transcripts

Every PQ signature in `IIP-64` is verified via `0x64000B` (version `0x02`) passing the exact ASCII `ctx` string in the precompile's `ctx` field and the 32-byte signing digest in `msg`:

| Operation | FIPS `ctx` String | 32-Byte `msg` Digest Formula (`Keccak-256`) |
| :--- | :--- | :--- |
| **`Type 0x05` Transaction** | `"IoTeX-PQ-Tx-v1"` | `Keccak256(bytes("IoTeX-PQ-Tx-v1") \|\| rlp(unsigned_0_to_12))` (see `§5.1`) |
| **Enrollment (`register*`)** | `"IoTeX-PQ-Register-v1"` | `Keccak256(bytes("IoTeX-PQ-Register-v1") \|\| uint64_be(evmChainId) \|\| address(registry) \|\| addr \|\| bundleHash \|\| uint8(lockHybridPolicy) \|\| uint8(enablePQOnly) \|\| uint64_be(registrationNonce) \|\| uint64_be(deadlineBlock))` |
| **Rotation / Hybrid Upgrade (`rotate*`, `upgradeToHybridBundle`)** | `"IoTeX-PQ-Rotate-v1"` | `Keccak256(bytes("IoTeX-PQ-Rotate-v1") \|\| uint64_be(evmChainId) \|\| address(registry) \|\| addr \|\| currentBundleHash \|\| newBundleHash \|\| uint8(lockHybridPolicy) \|\| uint64_be(registrationNonce) \|\| uint64_be(deadlineBlock))` |
| **Sponsored PQ-Only Activation (`activatePQOnlyWithSignature`)** | `"IoTeX-PQ-Activate-v1"` | `Keccak256(bytes("IoTeX-PQ-Activate-v1") \|\| uint64_be(evmChainId) \|\| address(registry) \|\| addr \|\| currentBundleHash \|\| uint64_be(registrationNonce) \|\| uint64_be(deadlineBlock))` |

* For `registerNativePQ` / `registerNativePQHybrid`, `addr` is the derived `native_addr`, `enablePQOnly` is `1`, and `registrationNonce` is `0`.
* For `registerDualSignature`, `lockHybridPolicy` is `0` and `ecdsaSignature` signs the identical 32-byte `registration_hash`.
* Smart-contract checkpoint consumers of `0x64000B` (outside native `IIP-66` consensus) **MAY** use `ctx = "IoTeX-PQ-Consensus-v1"` over `Keccak256(bytes("IoTeX-PQ-Consensus-v1") || uint64_be(evmChainId) || uint64_be(height) || block_hash || state_root || tx_root || uint64_be(epoch) || validator_set_root)`. Native `IIP-65` and `IIP-66` handlers follow their own `qsbDomain` / `qconDomain` specifications.

### 4.6 Key Rotation, Hybrid Bundles, and Hard-Fork Anchor Recovery

* **Ordinary rotation:** `rotateKey` (single-key accounts where `!isHybridRequired`) requires a valid signature from the current active PQ key and a valid Proof-of-Possession from the new PQ key over `IoTeX-PQ-Rotate-v1`. `rotateHybridBundle` normally requires valid signatures from **both** current keys AND Proofs-of-Possession from **both** successor keys over `IoTeX-PQ-Rotate-v1`.
* **Hard-fork-disabled companion recovery (mandatory, strictly one-way):** When an explicit lattice-retirement hard fork disables one or more non-anchor lattice `algID`s on Mainnet and activates this anchor-only rotation rule while an account's registered **Core Hash Anchor** (`0x0012` or `0x0014`) remains active at execution height:
  1. `rotateHybridBundle` **MUST** accept an empty `currentPrimarySignature` (`""`) strictly under that lattice-retirement hard fork when (and **ONLY** when) the current primary `algID` is disabled by protocol state at execution height AND the surviving secondary scheme is an active Core Hash Anchor. Outside such a fork-defined disablement, an empty `currentPrimarySignature` **MUST REVERT**.
  2. The surviving Core Hash Anchor **MUST** remain unchanged in the successor bundle (`newSecondarySchemeId == currentSecondarySchemeId && newSecondaryPublicKey == currentSecondaryPublicKey`) and **MUST** sign `IoTeX-PQ-Rotate-v1` (with `currentSecondarySignature` and `newSecondaryPoPSignature` both valid, or identical valid signature over the same transcript).
  3. The new primary scheme **MUST** be an active Mainnet scheme permitted by the account's policy, and `newPrimaryPoPSignature` **MUST** verify.
  4. A lattice key **MUST NEVER** unilaterally remove or replace a Core Hash Anchor, even if a Core Hash Anchor were ever disabled by hard fork.
  5. This exception authorizes **key rotation only**—never spending, arbitrary calls, or converting an `AND` bundle into an `OR` rule. A healthy sponsor account may pay gas via `Type 0x05` to deliver the `rotateHybridBundle` call without relaxing the affected account's outer transaction predicate.
* **Fail-closed halt if no surviving anchor exists:** If both legs of a hybrid bundle are disabled—or if an account's sole active key algorithm is disabled by hard fork—ordinary transactions from that account fail closed until a separately governed hard-fork recovery rule is enacted (`IIP-63` Law II: safety over liveness).

---

## 5. `Type 0x05` PQ-Authenticated Transaction and `EIP-7702` Delegation Retirement

### 5.1 Canonical EIP-2718 Envelope

Following `EIP-2718`, `Type 0x05` is defined as:

```text
0x05 || rlp([
    chain_id,                 // [0]  8-byte big-endian RLP byte string (evmChainId: 4689 Mainnet, 4690 Canary)
    nonce,                    // [1]  canonical RLP integer
    max_priority_fee_per_gas, // [2]  canonical RLP integer
    max_fee_per_gas,          // [3]  canonical RLP integer
    gas_limit,                // [4]  canonical RLP integer
    to,                       // [5]  20-byte address or empty (contract creation)
    value,                    // [6]  canonical RLP integer
    data,                     // [7]  calldata bytes
    access_list,              // [8]  EIP-2930 access list
    pq_algorithm_id,          // [9]  2-byte big-endian RLP byte string (e.g., 0x0002 -> 82 00 02)
    pq_public_key,            // [10] full inline primary PQ public key bytes
    secondary_scheme_id,      // [11] 2-byte big-endian RLP byte string (0x0000 -> 82 00 00 if single-key)
    secondary_public_key,     // [12] full inline secondary PQ public key bytes (empty if single-key)
    pq_signature,             // [13] primary PQ signature bytes
    secondary_signature,      // [14] secondary PQ signature bytes (empty if single-key)
    legacy_v,                 // [15] canonical RLP integer (or empty byte string in PQ-only / NATIVE_PQ)
    legacy_r,                 // [16] canonical RLP integer (or empty byte string in PQ-only / NATIVE_PQ)
    legacy_s                  // [17] canonical RLP integer (or empty byte string in PQ-only / NATIVE_PQ)
])
```

* **Inline full keys (no PubKey-ID indirection):** Mainnet `Type 0x05` carries full public keys directly in indices `10` and `12`. No PubKey-ID cache or indirection mode exists in `IIP-64` on Mainnet (off-chain/experimental key caching belongs strictly to `BunkerNet` under `IIP-67`).
* **Strict canonical RLP:** Reject missing, extra, non-canonical, or mis-sized fields. `chain_id` **MUST** be exactly 8 bytes; `pq_algorithm_id` and `secondary_scheme_id` **MUST** each be exactly 2 bytes.
* **Signed preimage:** Indices `0..12` form `unsigned_0_to_12`. `pq_signing_hash = Keccak256(bytes("IoTeX-PQ-Tx-v1") || rlp(unsigned_0_to_12))`. Both `pq_signature` and (if present) `secondary_signature` verify over `pq_signing_hash` with `ctx = "IoTeX-PQ-Tx-v1"`. In `TRANSITIONAL_HYBRID` mode, `(legacy_v, legacy_r, legacy_s)` signs the identical `pq_signing_hash` with low-`s` canonical `secp256k1` ECDSA.

### 5.2 Validation, Sender Resolution, and Sponsor Transport

At execution height `H >= PQAccountHeight`, `iotex-core` validates a `Type 0x05` transaction as follows:

1. Verify canonical RLP structure, `chain_id == evmChainId`, and that `pq_algorithm_id` is an active Mainnet account algorithm at height `H` (and if `secondary_scheme_id != 0x0000`, that `secondary_scheme_id` is also active at height `H`).
2. Compute `bHash = bundleHash(pq_algorithm_id, pq_public_key, secondary_scheme_id, secondary_public_key)` and resolve `sender = PQKeyRegistry.activeKeyOwner(bHash)`. If `sender == address(0)`, **REJECT**.
3. Load `PQKeyRegistry.registry(sender)` and verify exact match of `active == true`, `(schemeId, publicKey, secondarySchemeId, secondaryPublicKey)` against indices `9..12`. Reject any single-key submission for a hybrid-registered account.
4. Compute `pq_signing_hash` and verify `pq_signature` via the `0x64000B` (v`0x02`) logic with `ctx = "IoTeX-PQ-Tx-v1"`. If `secondary_scheme_id != 0x0000`, verify `secondary_signature` identically; if `secondary_scheme_id == 0x0000`, require `secondary_public_key` and `secondary_signature` to be empty.
5. Enforce the **Account State × Fork Stage** rule (`§4.2`):
   * If `isPQOnly(sender) == true` (`PQ_ONLY`, `NATIVE_PQ`, or `TRANSITIONAL_HYBRID` at `H >= PQSunsetHeight`): `legacy_v`, `legacy_r`, and `legacy_s` **MUST** all be empty (`0x80` in RLP); no `ecrecover` is performed.
   * If `accountMode(sender) == TRANSITIONAL_HYBRID` and `H < PQSunsetHeight`: recover `ecdsaSender = ecrecover(pq_signing_hash, legacy_v, legacy_r, legacy_s)` and require `ecdsaSender == sender`.
6. Check account `nonce`, balance/fee coverage, and gas limits against `sender`, then execute the transaction.
7. **Post-break sponsor transport and outer envelope cap for `IIP-65` and `IIP-66`:** `iotex-core` **MUST** accept `Type 0x05` (in both `TRANSITIONAL_HYBRID` and `PQ_ONLY` / `NATIVE_PQ` modes) as a valid outer gas-paying sponsor envelope carrying `IIP-65` Asset Shelter actions (`GuardedBucketOp`) and `IIP-66` validator operations (`GuardedCandidateOp`), ensuring sheltered stake and validator administration remain fully operable after legacy ECDSA envelopes are disabled. To guarantee headroom for PQ-signed sponsors wrapping multi-signature payloads, `Type 0x05` raises the maximum outer transaction envelope cap to **`65,536` bytes (`64 KiB`)** while retaining the **`49,152`-byte** inner execution-data cap (`§8.2`)—allowing a `PQ_ONLY` or 2-of-2 hybrid `Type 0x05` sponsor (`~16–23 KiB` outer PQ auth) to cleanly wrap a 2-signature `IIP-65` Asset Shelter action (`~33 KiB` inner payload, total `≤ 64 KiB`).

### 5.3 Atomic Retirement of Pre-Existing `EIP-7702` Delegations and Inner-Signature Closure

Under `EIP-7702` (`SetCodeTxType = 0x04`, active since `IIP-60`), a third-party sponsor can submit inner `authorization_list` tuples signed by an EOA's `secp256k1` key, and any **already-installed** delegation designator (`0xef0100 || 20-byte target`) continues executing in the EOA's storage context whenever called—even if no new `0x04` tuple is ever sent. To close both attack vectors across all stages with a single state-root-deterministic rule:

1. **Atomic trie clearing on explicit `PQ_ONLY` transition (normative):** Whenever an account explicitly transitions to `PQ_ONLY` via `PQKeyRegistry` (`registerDualSignature(..., enablePQOnly=true)`, `registerHybridBundle(..., enablePQOnly=true)`, `activatePQOnly()`, or `activatePQOnlyWithSignature(...)`), the `iotex-core` state transition **MUST** inspect the account's current bytecode:
   * If the account's code is an `EIP-7702` delegation designator (`len(code) == 23` and `code[0:3] == 0xef0100`), the protocol **atomically clears the account's code to empty (`0x`, `EMPTY_CODE_HASH`) in the state trie** in the same state transition and sets `delegationCleared = true` in `PQOnlyActivated`.
   * Normal deployed contract bytecode (not matching a 23-byte `0xef0100` designator) is never modified.
2. **Deterministic EVM dispatch suppression without lazy trie mutation (normative):** At EVM call/execution dispatch (including `CALL`, `CALLCODE`, `DELEGATECALL`, `STATICCALL`, and top-level transaction target execution), `iotex-core` **MUST** treat any `0xef0100 || target` delegation designator as empty code (non-delegated)—**without mutating the state trie lazily**—whenever any of the following hold at execution height `H`:
   * **(a)** `isPQOnly(account) == true`, OR
   * **(b)** `H >= PQLegacyRestrictHeight` and `PQKeyRegistry.registry(account).active == true` (closing any pre-existing delegation bypass on `TRANSITIONAL_HYBRID` accounts in Stage 2), OR
   * **(c)** `H >= PQSunsetHeight` (all accounts, including unmigrated legacy accounts).
   This guarantees identical state roots across all nodes with zero eager sweep and zero lazy state-trie side effects.
3. **Rejection of new `EIP-7702` authorization tuples:** At height `H >= PQAccountHeight`, during `0x04` transaction processing, for every `authorization_list` tuple whose recovered `authority` has `PQKeyRegistry.registry(authority).active == true` (`TRANSITIONAL_HYBRID`, `PQ_ONLY`, or `NATIVE_PQ`), `iotex-core` **MUST** reject/skip that tuple immediately without mutating `authority`'s code or nonce. At `H >= PQSunsetHeight`, ECDSA-signed `0x04` authorization tuples are disabled network-wide.
4. **Protocol-native inner-signature closure:** At height `H >= PQAccountHeight`, whenever `isPQOnly(signer) == true`, `iotex-core` **MUST** reject protocol-native inner ECDSA signatures attributed to `signer` (including native staking consignment transfers signed by `signer`'s retired ECDSA key).
5. **Honest scope boundary for external smart contracts (normative disclosure):** Migrating an EOA to `PQ_ONLY` and retiring its `EIP-7702` delegation protects the account at the Layer-1 protocol boundary, **but does NOT automatically patch external third-party smart contracts** (such as `EIP-2612` `permit` tokens, meta-transaction relayers, DEX orderbooks, or legacy multisigs) that independently verify `ecrecover` signatures against the account's `0x` address off-protocol. Wallets **MUST** warn users to revoke legacy allowances/permits or move assets away from `ecrecover`-dependent contracts when upgrading to `PQ_ONLY`.

---

## 6. Account-Layer Lifecycle, Pairing Precompile Retirement, and Staged ECDSA Sunset

### 6.1 Three Account-Layer Activation Stages

Per `IIP-63`, calendar targets are informative planning goals, not binding consensus schedules. No Mainnet fork activates until its external security audit, deterministic replay tests, and Canary Testnet (`4690`) soak complete.

| Stage | Fork Height Gate | Capabilities Activated | Mandatory Readiness Gates |
| :--- | :--- | :--- | :--- |
| **Stage 1: PQ Account Activation** | `PQAccountHeight` | Deploys `0x64000B` (v`0x02`), `PQKeyRegistry` (`0x640001`), `Type 0x05`, atomic `EIP-7702` delegation clearing, protocol-native inner-ECDSA closure for `PQ_ONLY` accounts, and retires `EIP-4844` `0x03`/`0x0a` KZG (`iotex-core#5089`). | Published third-party audit of `pkg/pqcrypto`, `0x64000B`, `PQKeyRegistry`, and `Type 0x05`; conformance vector pass (`§10.2`); Canary Testnet soak; wallet (`ioPay`) & SDK (`iotex-antenna`) release readiness. |
| **Stage 2: Registered-Account Legacy Restriction** | `PQLegacyRestrictHeight` | Rejects legacy outer transactions (`0x00..0x04`, native legacy) from any account with `active == true` (enforcing `Type 0x05` for `TRANSITIONAL_HYBRID` as well as `PQ_ONLY`/`NATIVE_PQ`); retires remaining quantum-vulnerable pairing precompiles (`§6.2`). | Separate governance approval; verified `ioPay`, exchange, and custodian `Type 0x05` support; published on-chain census of exposed vs. migrated value. |
| **Stage 3: Network-Wide Legacy ECDSA Sunset** | `PQSunsetHeight` | Disables all legacy ECDSA outer transactions and ECDSA `0x04` tuples network-wide; promotes remaining `TRANSITIONAL_HYBRID` accounts to `PQ_ONLY`; initiates `ecrecover` (`0x01`) deprecation window. | Explicit community governance vote deciding dormant/unmigrated account policy (and, if desired, ratifying a standalone recovery IIP per `§7`); Canary Testnet rehearsal. |

### 6.2 Consensus Retirement of Quantum-Vulnerable Pairing Precompiles and `ecrecover`

Consistent with `IIP-63` Law II (no pairing-based consensus and retirement of quantum-vulnerable pairing precompiles):

* **`EIP-4844` Blob Txs (`0x03`) & KZG Point Evaluation (`0x0a`):** IoTeX operates as a monolithic L1 with no production rollup blob-DA dependency. Because KZG over `BLS12-381` relies on both pairing hardness and a trusted-setup secret $\tau$, `BlobTxType` (`0x03`) and precompile `0x0a` **MUST** be deactivated at or before `PQAccountHeight` ([`iotex-core#5089`](https://github.com/iotexproject/iotex-core/issues/5089)). Historical blocks remain deterministically verifiable under their historical height rules.
* **Elliptic-curve pairing precompiles (`BN254` `0x06..0x08` and `BLS12-381` `0x0b..0x11`):** Quantum-vulnerable pairing and pairing-curve precompiles (`EIP-196`/`197` and `EIP-2537` from `IIP-60`) are scheduled for consensus retirement at `PQLegacyRestrictHeight` (or a dedicated pre-sunset fork) after an on-chain usage census and notice period, ensuring new zero-knowledge and aggregation systems on Mainnet use transparent hash-based constructions rather than pairing wrappers.
* **`ecrecover` (`0x01`) deprecation:** Retaining `ecrecover` indefinitely leaves a permanent forgery surface for legacy contracts. Starting at `PQLegacyRestrictHeight`, IoTeX tooling and governance **SHOULD** publish a census of active `ecrecover`-dependent contracts and apply a deprecation schedule targeting removal no later than 2 years after `PQSunsetHeight`.
* **`EIP-7951` (`0x100` `P256VERIFY`) classical boundary:** If `0x100` (`secp256r1`) is enabled for upstream EVM/WebAuthn bytecode parity, it is strictly a **classical compatibility precompile**—it **MUST NOT** be assigned a PQ `algID`, grants zero authority over `PQ_ONLY` accounts or `IIP-65` Asset Shelters, and follows classical-key sunset policies.

### 6.3 Contract Accounts, Multisigs, and Hardware / Application Credentials

* **Contract accounts & multisigs:** EOA migration does not upgrade smart-contract wallets automatically. A public-good `PQVerifierLib.sol` library wrapping `0x64000B` (v`0x02`) and a reference multisig/AA PQ module **SHOULD** ship alongside Stage 1 so contract wallets can migrate before Stage 2. Note that collecting ECDSA multisig confirmations off-chain only hides *non-executing* signers' keys; any signer whose ECDSA signature is submitted on-chain during execution reveals its public key at execution time. Contract wallets holding material value **MUST** therefore migrate on-chain verification to `0x64000B` rather than relying on off-chain collection as a PQ defense.
* **Hardware, secure-element, and autonomous application credentials:** Newly provisioned hardware modules, HSMs, secure elements, and autonomous agent credentials **SHOULD** enroll directly via `registerNativePQ` or `registerNativePQHybrid` (`NATIVE_PQ` mode), avoiding `secp256k1` entirely.
  * Low-count identity/certificate keys: `SLH-DSA-SHA2-192s` (`0x0012`) today (or `SP 800-230` `0x0016–0x001B` only if later finalized and activated, where the `2^24`-signature cap is enforceably bounded).
  * High-count operational/telemetry keys: `ML-DSA-65` (`0x0002`) or `SLH-DSA-SHA2-192f` (`0x0013`); `SP 800-230` limited-use sets **MUST NOT** be used for programmatic high-frequency signing.

---

## 7. Deferred Future Work: Untouched Legacy Account Recovery

IoTeX Mainnet does **not** include an untouched cold-wallet rescue circuit (such as zkSTARK address-binding proofs, mnemonic-preimage proofs, or timestamped pre-commitment registries) in core `IIP-64`. Specifying a sound post-break recovery mechanism requires complete zero-knowledge proof statements bound to chain ID, registry, nonce, and successor keys, authenticated cross-chain timestamp finality (if external timestamps are used), explicit native balance-transfer privileges, and resolved dormant-asset governance policy. Users holding unexposed legacy EOAs today can protect their funds immediately by keeping assets in an `IIP-65` Asset Shelter, moving balances to a fresh `NATIVE_PQ` account once `PQAccountHeight` activates, or migrating in-place with `enablePQOnly = true` prior to `T-break`. If a dedicated rescue path for untouched legacy cold wallets is required prior to `PQSunsetHeight` years later, it will be proposed and audited in a standalone recovery IIP.

---

## 8. Performance, Gas Economics, and Mempool DoS Controls

### 8.1 Transaction Size and Gas Overhead

Every `Type 0x05` transaction is subject to the **`65,536`-byte (`64 KiB`)** outer transaction envelope cap (with inner execution `data` capped at `49,152` bytes; `§8.2`) and pays standard EVM intrinsic gas (`21,000`), calldata/witness byte gas (`16` gas per non-zero byte / `4` gas per zero byte, unless governance pins a separate witness-byte pricing constant), plus `0x64000B` signature verification gas (`§3.4`) for each required PQ signature:

| Transaction Profile | PubKey (B) | Sig (B) | Auth Overhead (B) | Size Ratio vs ECDSA | Verify Gas (`0x64000B`) | Total Simple-Transfer Gas (incl. ~16 gas/B witness) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Legacy ECDSA (`0x02`) | 0 | ~65 | ~65 | 1× | 3,000 *(intrinsic)* | `21,000` |
| `Type 0x05` `ML-DSA-65` (`PQ_ONLY`) | 1,952 | 3,309 | 5,261 | ~81× | `4,500` | `~109,700` |
| `Type 0x05` `ML-DSA-65` + ECDSA (Transitional) | 1,952 | 3,374 | 5,326 | ~82× | `4,500` | `~110,700` |
| `Type 0x05` `ML-DSA-87` (`PQ_ONLY`) | 2,592 | 4,627 | 7,219 | ~111× | `6,000` | `~142,500` |
| `Type 0x05` `SLH-DSA-SHA2-192s` (`PQ_ONLY`) | 48 | 16,224 | 16,272 | ~250× | `255,000` | `~536,400` |
| `Type 0x05` 2-of-2 Hybrid (`ML-DSA-87` + `SLH-DSA-192s`, `PQ_ONLY`) | 2,640 | 20,851 | 23,491 | ~361× | `261,000` | `~657,900` |
| `Type 0x05` 2-of-2 Hybrid + ECDSA (Transitional) | 2,640 | 20,916 | 23,556 | ~362× | `261,000` | `~658,900` |

### 8.2 Transaction Size Limits and Mempool DoS Mitigations

* **Per-transaction size limits (`65,536 B` outer `Type 0x05` cap / `49,152 B` inner `data` cap):** At `PQAccountHeight`, `Type 0x05` sets the maximum outer serialized transaction envelope size to **`65,536` bytes (`64 KiB`)** while retaining IoTeX's **`49,152`-byte** inner execution-data (`data` field) cap. This accommodates standard `ML-DSA-65`, `ML-DSA-87`, `SLH-DSA-SHA2-192s`, and 2-of-2 `ML-DSA-87 + SLH-DSA-192s` transactions—including a `PQ_ONLY` or 2-of-2 hybrid `Type 0x05` sponsor (`~16–23 KiB` outer PQ auth) wrapping a 2-signature `IIP-65` Asset Shelter action (`~33 KiB` inner payload, total `≤ 64 KiB`). `SLH-DSA-SHA2-256f` (`49,856 B` signature alone) remains supported in `0x64000B` (`MAX_MSG_BYTES = 65,536`), and fits inside a `64 KiB` outer `Type 0x05` envelope only with small inner payloads. Before `PQAccountHeight`, the client release **MUST** publish pinned per-block witness-byte / gas caps calibrated to IoTeX's **2.5-second** block interval (`34,560 blocks/day`) and multi-region 24-producer propagation benchmarks.
* **Mempool admission policy:** Because `Type 0x05` payloads are ~81×–362× larger than legacy transactions, nodes **MUST** enforce before mempool gossip:
  1. Strict `algID` allowlist and exact `pk`/`sig` length checks prior to running any cryptographic verification.
  2. Registry lookup confirming an active bound owner before queuing `Type 0x05` transactions.
  3. Per-peer bandwidth and PQ-verification CPU budgets to prevent mempool amplification DoS.
  4. Revalidation of queued transactions across fork activation boundaries (`PQAccountHeight`, `PQLegacyRestrictHeight`, `PQSunsetHeight`).
* **Migration incentives:** Any temporary gas subsidy for `PQKeyRegistry` enrollment requires a separate governance funding authorization specifying source and cap (`IIP-63`).

---

## 9. Security Considerations

* **`T-governance` vs. `T-break` honesty:** `registerDualSignature` and `registerHybridBundle` rely on an ECDSA signature from the legacy address and are **strictly `T-governance-only`**. Furthermore, calling them on a previously unexposed EOA publishes its `secp256k1` public key on-chain. Holders of unexposed high-value EOAs **SHOULD** either keep staked funds in an `IIP-65` Asset Shelter, transfer funds to a fresh `NATIVE_PQ` account once Stage 1 activates, or pass `enablePQOnly = true` during in-place registration so the ECDSA key is retired atomically in the same block while `secp256k1` remains sound.
* **Side-channel protection and mandatory Verify-Before-Release:** All `ML-DSA` and `SLH-DSA` wallet and HSM signers **MUST** use constant-time implementations, **SHOULD** use FIPS 204/205 hedged (randomized) signing to mitigate fault-injection attacks, and **MUST** execute **Verify-Before-Release**: verify every generated signature in memory against the reconstructed transcript and intended public key before releasing it, zeroizing the signature and temporary state on mismatch. During `TRANSITIONAL_HYBRID` operation, the ECDSA half **SHOULD** use RFC-6979 deterministic nonces as standard key-hygiene practice; because `TRANSITIONAL_HYBRID` enforces an **AND** check (requiring both ECDSA and PQ signatures), breaking ECDSA alone does not forge a `Type 0x05` transaction.
* **Multi-assumption robustness boundaries:** For accounts with `isHybridRequired == true`, forging one signature family alone cannot satisfy the `AND` verification predicate. This diversifies mathematical assumptions but does not eliminate shared implementation bugs, shared 256-bit digest collisions, custody compromise, or malicious governance upgrades. High-value admin custody teams **MUST** verify hardware/HSM support and rehearse complete-bundle rotation on Canary Testnet (`4690`) before Mainnet reliance (`IIP-63` Law I).
* **Residual external `ecrecover` exposure:** As detailed in `§5.3`, protocol-level `PQ_ONLY` enforcement and atomic `EIP-7702` clearing cannot patch external smart contracts that trust `ecrecover` signatures off-protocol. Ecosystems and wallets must track and retire `ecrecover`-dependent contracts prior to `T-break`.
* **Dormant-account governance prerequisite:** Before `PQSunsetHeight` can be proposed, governance **MUST** publicly decide the policy for unmigrated legacy accounts (preserve/freeze vs. standalone recovery IIP vs. other disposition) well ahead of activation.

---

## 10. Parameters, Conformance Vectors, and Reference Components

### 10.1 Canonical Mainnet Parameters

| Parameter | Value | Authority |
| :--- | :--- | :--- |
| Precompile address (`0x64000B`) | `0x000000000000000000000000000000000064000B` | This IIP |
| Precompile frame version | `0x02` (`version(1) \|\| algID(2) \|\| ctxLen(1) \|\| ctx \|\| pkLen(2) \|\| pk \|\| msgLen(4) \|\| msg \|\| sigLen(4) \|\| sig`) | This IIP |
| Precompile `MAX_MSG_BYTES` | `65,536` bytes | This IIP |
| `PQKeyRegistry` address (`0x640001`) | `0x0000000000000000000000000000000000640001` (non-upgradeable system contract) | This IIP |
| `Type 0x05` EIP-2718 prefix & size caps | Prefix `0x05`; max outer envelope `65,536` bytes (`64 KiB`); max inner execution `data` `49,152` bytes | This IIP |
| EVM Chain IDs | Mainnet `4689`, Canary Testnet `4690` (`uint64_be`) | IoTeX Network |
| Mainnet block interval | `2.5 seconds` (`34,560 blocks/day`, `12,614,400 blocks/year`, post-Wake `IIP-42`) | IoTeX Mainnet |
| Protocol FIPS `ctx` strings | `IoTeX-PQ-Tx-v1`, `IoTeX-PQ-Register-v1`, `IoTeX-PQ-Rotate-v1`, `IoTeX-PQ-Activate-v1`, `IoTeX-PQ-Consensus-v1` (EVM consumers only) | This IIP |
| `NATIVE_PQ` address tag | `IoTeX-PQ-Addr-v1` | This IIP |
| Core Hash Anchor IDs | `0x0012` (`SLH-DSA-SHA2-192s`), `0x0014` (`SLH-DSA-SHA2-256s`) | This IIP / Hard Fork Only |
| Fork heights (`PQAccountHeight`, `PQLegacyRestrictHeight`, `PQSunsetHeight`) | Announced per audited release once readiness gates pass | Governance (`IIP-63`) |

### 10.2 Mandatory Conformance Test Vectors

Concrete JSON test vectors generated from the pure-Go reference implementation **MUST** be published and pass cross-client verification prior to `PQAccountHeight`:

1. **`0x64000B` version `0x02` precompile:** Positive and wrong-context vectors for all active schemes (`0x0001..0x0003`, `0x0010..0x0015`); malformed-frame `REVERT` vectors (`version = 0x01`, `version = 0x03`, truncated/trailing bytes, `msgLen = 0`, `msgLen > 65,536`, mismatched `pkLen`/`sigLen`, consensus-only `0x0030`, reserved `0x0022`/`0x0080`, and `BunkerNet` arena `0x8000` / `0xFFFF` on Mainnet).
2. **Account State × Fork Stage matrix:** Positive and negative tests covering all 4 states (`UNREGISTERED`, `TRANSITIONAL_HYBRID`, `PQ_ONLY`, `NATIVE_PQ`) across Stage 1, Stage 2, and Stage 3 boundaries (`height = fork - 1` and `height = fork`), explicitly verifying that `PQ_ONLY` and `NATIVE_PQ` reject non-empty legacy fields on `Type 0x05` and never require ECDSA in Stage 1 or Stage 2.
3. **Atomic `EIP-7702` delegation retirement & deterministic dispatch suppression:** (a) An EOA with an active `0xef0100 || target` delegation enters `PQ_ONLY` (both via `activatePQOnly` / `activatePQOnlyWithSignature` and via `registerDualSignature(..., enablePQOnly=true)`) and verifies account code is atomically cleared to `EMPTY_CODE_HASH` in the state trie, subsequent external calls do not execute delegated code, and new sponsored `0x04` tuples signed by the retired ECDSA key are rejected without mutating code or nonce; (b) a `TRANSITIONAL_HYBRID` account with a pre-existing `0xef0100 || target` delegation at `H >= PQLegacyRestrictHeight` and an unmigrated account at `H >= PQSunsetHeight` verify EVM dispatch treats the delegation as empty code **without** modifying the state trie.
4. **Mandatory negative vector — ECDSA re-enrollment after `PQ_ONLY` (and `TRANSITIONAL_HYBRID`):** An attacker possessing the legacy `secp256k1` private key submits `registerDualSignature` or `registerHybridBundle` with a valid ECDSA signature and new PQ key PoP for an account already in `PQ_ONLY` (or `TRANSITIONAL_HYBRID`) and **MUST** trigger unconditional revert with zero state mutation.
5. **Rotation, hybrid policy, and `keyOwner` cleanup:** Valid and invalid `rotateKey`, `upgradeToHybridBundle`, and `rotateHybridBundle` calls covering missing successor PoP, wrong nonce, expired `deadlineBlock`, attempted single-key `rotateKey` on an `isHybridRequired` account, attempted reuse of a retired key by a second address, verification that a retired key can no longer resolve a `Type 0x05` sender, and unilateral Core Hash Anchor rotation of a hard-fork-disabled lattice leg (plus rejection of any lattice-only attempt to replace an anchor).
6. **Sponsor transport:** `Type 0x05` `PQ_ONLY` and `NATIVE_PQ` outer envelopes carrying `IIP-65` `GuardedBucketOp` and `IIP-66` `GuardedCandidateOp` payloads.

### 10.3 Reference Implementation Components

Public-good open-source deliverables required prior to `PQAccountHeight`:

* **`iotex-core` (`pkg/pqcrypto`, `action`, `state`):** Audited pure-Go FIPS 204/205 verifiers, `0x64000B` (v`0x02`) precompile, `Type 0x05` decoder/validator, atomic `EIP-7702` delegation clearing hook, and `0x03`/`0x0a` KZG retirement (`iotex-core#5089`).
* **`PQKeyRegistry` (`0x640001`) & `PQVerifierLib.sol`:** Audited system contract implementation and EVM contract-wallet verification helper library.
* **`iotex-antenna` & `ioPay`:** Client/wallet `ML-DSA` and `SLH-DSA` key generation (hedged signing + Verify-Before-Release), `Type 0x05` construction, `PQ_ONLY` migration UX, and legacy `ecrecover`/allowance warnings.

---

## 11. Changelog

* **2026-12-16 (Rev 13):** Slimmed strictly to the **PQAI Accounts** pillar aligned with `IIP-63` Rev 2; added Simple Summary and focused Abstract; standardized `0x64000B` to context-bearing version `0x02` (`version(1) || algID(2) || ctxLen(1) || ctx || pkLen(2) || pk || msgLen(4) || msg || sigLen(4) || sig`) with FIPS 204/205 pure-mode semantics; defined the complete 4-state × 3-stage account acceptance matrix and `isPQOnly(address)` ABI; added atomic clearing of pre-existing `EIP-7702` delegations on `PQ_ONLY` transition; locked enrollment strictly to `UNREGISTERED`, added immutable `isHybridRequired`, explicit `rotateKey`/`rotateHybridBundle` PoP transcripts, and retired `keyOwner` cleanup; removed Mainnet experimental-registry/sandbox-VM dependencies and out-of-scope proposal references; deferred untouched cold-wallet rescue to a standalone future IIP; updated all block-time calculations to `2.5 seconds` (`34,560 blocks/day`, post-Wake `IIP-42`) and corrected hash/collision security bounds.
* **2026-05-14 – 2026-12-04 (Revs 1–12):** Earlier monolithic umbrella drafts predating the `IIP-63` Charter split across `IIP-64`–`IIP-67`; superseded in full by Rev 13.

---

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
