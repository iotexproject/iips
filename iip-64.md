```
IIP: 64
Title: PQAI Accounts — Post-Quantum Account Authentication and Legacy Signature Retirement
Author: Xinxin Fan (@cryptoxfan), Raullen Chai (@raullenchai)
Discussions-to: https://community.iotex.io/c/governance-proposals
Status: Draft
Type: Standards Track
Category: Core
Created: 2026-05-14
Updated: 2026-12-25
Requires: 60, 61
Related: 63, 65, 66, 67
Replaces: N/A
```

## Simple Summary

`IIP-64` upgrades IoTeX user, contract-admin, and hardware/application accounts to post-quantum (PQ) cryptography while letting existing users keep their `0x` addresses **and aligning IoTeX's transaction and account-upgrade shell with Ethereum's Hegotá (`EIP-8081`) architecture**.

Instead of inventing a proprietary IoTeX-only transaction envelope, `IIP-64` adopts Ethereum's **`EIP-8141` Frame Transactions (`Type 0x06`)**, **`EIP-7851` (`SETSELFDELEGATE` / `0xef0101` permanent delegation)**, **`EIP-8151` Account-Code Restricted `ecRecover`**, and **`EIP-8163` (`EXTENSION` opcode reservation)**—and pairs that standard EVM execution shell with IoTeX's native, high-speed **`PQVerifier` precompile (`0x64000B`, version `0x02`)** for NIST `ML-DSA` (FIPS 204) and `SLH-DSA` (FIPS 205).

Existing EOAs upgrade in place by installing an audited reference PQ smart-account implementation (`IoTeXPQAccount`) and permanently retiring legacy ECDSA origination at the same `0x` address. Aligning the outer transaction shell with Ethereum's `EIP-8141` architecture lets IoTeX share framing, tooling, and wallet ergonomics with the Ethereum ecosystem (noting that because IoTeX pins `hegota-devnet-0` while upstream Ethereum drafts continue evolving, wallets will need IoTeX-pinned signing support unless IoTeX re-pins before activation; `§4`), while on-chain verification calls `0x64000B` directly for fast, low-gas NIST PQ verification. `IIP-64` also retires quantum-vulnerable pairing precompiles (`EIP-4844` blob tx `0x03` / `KZG` `0x0a`, `BN254`, `BLS12-381`) at the **`Atlantic`** upgrade (`AtlanticBlockHeight`), allows IoTeX native `Transfer` actions to credit `0xef0101` PQ accounts directly from `Atlantic`, and defines a governance-gated, staged retirement of legacy ECDSA transactions, while deferring any untouched cold-wallet rescue mechanism to a standalone future IIP.

## Abstract

This proposal specifies the **PQAI Accounts** pillar of IoTeX's Post-Quantum & Post-AI Security Charter (`IIP-63`). It defines four normative account-layer components on IoTeX Mainnet:

1. **Unified PQ Verification Precompile (`0x64000B`, version `0x02`):** A context-bearing, fail-closed native verification precompile supporting NIST-standardized `ML-DSA` (FIPS 204) and `SLH-DSA` (FIPS 205) under a shared `uint16` Mainnet algorithm namespace, added or retired exclusively through audited governance hard forks.
2. **Ethereum Hegotá Execution Shell (`EIP-8141`, `EIP-7851` `0xef0101` / `SETSELFDELEGATE`, `EIP-8151`, `EIP-8163`):** Adoption of Ethereum's native account-abstraction frame transaction format (`Type 0x06` with `PROOF` / `VERIFY` / `SENDER` frames), irreversible EOA ECDSA-origination retirement, precompile-level `ecRecover` (`0x01`) empty-output restriction, and `EXTENSION` (`0xae`) opcode reservation—pinned in development to `ethereum/go-ethereum#36378` (`hegota-devnet-0@189a6185d5265d5ee1d0132b29c7cdd86df3cfe2`) and frozen irreversibly at `AtlanticBlockHeight` prior to activation (`§4`).
3. **Canonical Reference PQ Account Contract (`IoTeXPQAccount`):** An audited, non-upgradeable smart-account implementation (2 non-zero storage slots single-key / 3 hybrid) usable both by upgraded same-`0x` EOAs and by newly created native PQ contract accounts (`CREATE2` factory or direct `CREATE`). It pins canonical `PQProofVerifierAdapter` and `EIP8141FrameOps` runtime codehashes, restricts account keys to schemes rotatable within IoTeX's `48 KiB` execution-data cap, supports single-scheme keys and immutable 2-of-2 cross-family (`ML-DSA-65/87` AND `SLH-DSA-192s`) hybrid bundles, enforces strict owner/factory-authorized initialization, and supports in-place rotation, `bumpKeyNonce()` revocation, and sponsorable anchor recovery via the fixed `0x64000c` oracle.
4. **Pairing Precompile Retirement, Native Transfer Compatibility & Staged ECDSA Sunset:** Consensus retirement of quantum-vulnerable pairing precompiles (`EIP-4844` blob tx `0x03` & `KZG` precompile `0x0a`, `BN254` `0x06..0x08` including `ecAdd`/`ecMul`/`ecPairing`, and `BLS12-381` `0x0b..0x11`) at `AtlanticBlockHeight` (after mandatory on-chain usage survey), direct balance-credit support for IoTeX native `Transfer` actions targeting `0xef0101` PQ accounts from `AtlanticBlockHeight`, and governance-gated staged retirement of legacy ECDSA transactions (`AtlanticBlockHeight < PQLegacyRestrictHeight < PQSunsetHeight`).

Architectural charter rules reside in `IIP-63`, staking Asset Shelter in `IIP-65`, pure-hash Roll-DPoS consensus in `IIP-66`, and experimental verifier testing on `BunkerNet` in `IIP-67`.

---

## 1. Motivation and Scope

### 1.1 Why Hegotá Alignment + Native `0x64000B`

IoTeX Externally Owned Accounts (EOAs) currently derive 20-byte `0x` addresses from `Keccak-256(pk_secp256k1)[12:32]` and authenticate transactions with ECDSA over `secp256k1`. Upgrading accounts to post-quantum security requires more than a sound chain protocol—it requires real wallet, hardware signer, custodian, and dApp adoption.

A proprietary L1-only PQ transaction format creates permanent ecosystem fragmentation: every wallet, hardware signer, block explorer, and SDK would have to maintain custom IoTeX-only transaction codecs and signing flows. Conversely, Ethereum's **Hegotá (`EIP-8081`)** upgrade establishes the shared EVM native account-abstraction envelope (`EIP-8141` Frame Transactions) and `ecRecover` / EOA-retirement primitives, but does not yet bundle a native NIST `ML-DSA` / `SLH-DSA` verification precompile.

`IIP-64` combines both strengths:
* **Outer shell = Ethereum Hegotá (`Atlantic` pinned baseline):** Shared `Type 0x06` Frame Transaction format (`EIP-8141`), permanent `0xef0101` EOA ECDSA-retirement (`EIP-7851`, IoTeX's explicit choice), and `EIP-8151` `ecRecover` protection so tooling shares Hegotá's transaction architecture. Because upstream Ethereum drafts have already diverged from `hegota-devnet-0` on `sig_hash`, claim framing, and `SET_DELEGATE` encoding, transactions signed for current upstream Ethereum drafts are invalid on IoTeX unless IoTeX re-pins before activation; wallets targeting IoTeX **MUST** sign for the pinned `Atlantic` baseline (`§4`).
* **Inner verification = IoTeX `0x64000B`:** Account validation code calls IoTeX's native pure-Go `PQVerifier` precompile directly, delivering fast, low-gas NIST `ML-DSA` and `SLH-DSA` verification instead of expensive pure-EVM emulation.

### 1.2 Account-Layer Threat Model and Security Bounds

This specification evaluates account mechanisms against two distinct timelines:

| Timeline | Definition | Security Consequence |
| :--- | :--- | :--- |
| **`T-governance`** | Legacy ECDSA is restricted or retired by governance policy while `secp256k1` remains unbroken. | An ECDSA signature still distinguishes the key holder from an attacker. |
| **`T-break`** | A CRQC or classical algorithmic break allows extracting `sk` from an exposed `secp256k1` public key. | Any mechanism authenticated solely by an exposed `secp256k1` key is forgeable and **MUST NOT** be treated as post-break rescue. |

**IoTeX network and cryptographic bounds:**

* **Block interval (`2.5 seconds`):** Post-Wake (`IIP-42`), IoTeX produces blocks every **2.5 seconds** (`34,560 blocks/day`, `12,614,400 blocks/year`) across 36 consensus delegates (24 active block producers per epoch). While a 2.5-second confirmation window narrows mempool on-spend attacks compared to slower chains, any EOA that has ever signed a transaction has an exposed public key vulnerable to offline at-rest attacks and harvest-now-decrypt-later collection.
* **Hash-hidden address bound (`~2^80` quantum preimage):** An EOA whose `secp256k1` public key has never been published on-chain is protected only by the **160-bit truncated target** of its 20-byte address. Under Grover's algorithm, generic quantum preimage search against a 160-bit output requires approximately `~2^80` work (not `2^128`, which applies only to an untruncated 256-bit digest). Unexposed accounts therefore retain meaningful at-rest protection today, but still warrant migration to PQ keys.
* **256-bit message-digest collision bound:** `Keccak-256` and `SHA-256` provide `~2^128` generic quantum preimage resistance. Against generic quantum collision search, the BHT bound is `~2^(n/3) ≈ 2^85` query work, while memory-constrained quantum models (CNS) give `~2^(2n/5) ≈ 2^102`. Because `EIP-8141` signature hashes and contract signing digests use 256-bit `Keccak-256` commitments, choosing a NIST Category 3 or Category 5 signature algorithm does **not** raise collision resistance of the signed digest above 256-bit hash collision strength (consistent with FIPS 204). Protocol transcripts mitigate multi-target collision exposure through explicit domain separation and FIPS pure-mode context strings (`§3.2`, `§5.2`), and future hard forks may widen transcript digests if hash collision margins ever tighten.

### 1.3 Scope Boundaries and Relationship to Sister IIPs

Under `IIP-63`, each PQAI proposal owns exactly one layer so rules never conflict across documents:

| Proposal | Normative Owner Of | Interface with `IIP-64` |
| :--- | :--- | :--- |
| **[IIP-63](./iip-63.md)** | Three Laws of PQAI Cryptography, Two-Track architecture, Mainnet delivery order, and governance approval gates. | Governs `IIP-64` readiness gates, hard-fork-only Mainnet algorithm admission, and sunset voting prerequisites. |
| **IIP-64 (this spec)** | `0x64000B` (v`0x02`) precompile, Hegotá execution shell (`EIP-8141`, `EIP-7851` `0xef0101`/`SETSELFDELEGATE`, `EIP-8151`, `EIP-8163`), `IoTeXPQAccount` reference contract, pairing precompile retirement, native `Transfer` credit to `0xef0101`, and account-layer ECDSA sunset. | Authoritative specification for all EVM account PQ verification and Hegotá account migration. |
| **[IIP-65](./iip-65.md)** | Voluntary pure-hash **Asset Shelter** (`SLH-DSA-SHA2-192s`) for staked IOTX buckets. | Standalone on Mainnet; provides `0x64000B` (v`0x02`) for EVM consumers. A subsequent staking-channel fork will enable `EIP-8141` (`Type 0x06`) outer sponsor transport for `GuardedBucketOp` (`§4.1`). |
| **[IIP-66](./iip-66.md)** | Pure-hash Roll-DPoS consensus (`SLH-DSA-SHA2-192s` cold roots + volatile `XMSS-SHA2_16_192` endorsements + hourly checkpoints) and hybrid PQ P2P transport. | Independent of `IIP-64`; a subsequent staking-channel fork will enable `EIP-8141` (`Type 0x06`) outer sponsor transport for `GuardedCandidateOp` (`§4.1`). |
| **[IIP-67](./iip-67.md)** | Independent experimental **BunkerNet** testnet (`EVM ChainID = 4691` / `Native = 3`), sandboxed verifier trials, and open cryptanalytic bounties. | Zero runtime dependency on Mainnet; `BunkerNet` arena IDs (`0x8000..0xFFFF`) are **permanently rejected** on Mainnet. |

### 1.4 Conventions

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in RFC 2119. All multi-byte integers in binary frames and transcripts are big-endian (`uint16_be`, `uint32_be`, `uint64_be`).

---

## 2. Cryptographic Algorithms and Mainnet Namespace

### 2.1 Security Targets and Multi-Assumption Policy

NIST Security Categories compare attack costs against reference symmetric constructions (Category 1 ≈ AES-128, Category 2 ≈ SHA-256 collision, Category 3 ≈ AES-192, Category 5 ≈ AES-256) rather than asserting a single universal quantum bit-security number. Under `IIP-63` Laws II and III:

* **User account default:** Everyday accounts **MUST** default to **NIST Category 3** (`ML-DSA-65`, `0x0002`, or co-primary hash-based `SLH-DSA-SHA2-192s`, `0x0012`). Category 2 (`ML-DSA-44`, `0x0001`) and Category 1 (`SLH-DSA-SHA2-128s/f`, `0x0010`/`0x0011`) **MAY** be used only for explicitly bounded, short-lived, or low-value contexts and **MUST** be surfaced with their lower NIST Category in wallet metadata.
* **Co-primary hash-based option:** `SLH-DSA-SHA2-192s` (`0x0012`) is the primary hash-based account and hybrid anchor option in `IoTeXPQAccount` so any user, custodian, or hardware credential can avoid lattice assumptions entirely while staying strictly rotatable within IoTeX's `48 KiB` execution-data cap (`§8.1`). (`SLH-DSA-SHA2-256s`, `0x0014`, remains active in `0x64000B` for direct contract verification, but is excluded from `IoTeXPQAccount` registration because single-tx rotation exceeds `48 KiB`.)
* **Mandatory 2-of-2 cross-family hybrid for high-value admin roles:** Protocol-treasury, bridge, upgrade-proxy, and other designated high-value smart-contract admin accounts **MUST** configure a 2-of-2 cross-family hybrid bundle pairing a NIST Category 3/5 lattice key (`ML-DSA-87`, `0x0003`, or `ML-DSA-65`, `0x0002` — `ML-DSA-44` is **prohibited** in hybrid bundles) **AND** the rotatable Core Hash Anchor (`SLH-DSA-SHA2-192s`, `0x0012`), locking the monotonic `isHybridRequired` bit in `IoTeXPQAccount` (`§5.1`). Both signatures **MUST** verify on every ordinary transaction; a missing or failing component **MUST NEVER** silently relax `AND` to `OR`.
* **Hard-fork-only Mainnet admission & retirement (`IIP-63` Law II):** IoTeX Mainnet does **not** deploy a live permissionless algorithm registry or on-chain verifier sandbox VM (experimental verifier sandboxes belong strictly to `BunkerNet` under `IIP-67`). Adding, re-parameterizing, or retiring any algorithm—and especially any core hash-based anchor—on Mainnet **REQUIRES** an audited, governance-approved Mainnet hard fork.
* **Prohibited constructions:**
  * Unnoised / Lattice Isomorphism (`LIP`) schemes (`HAWK`, `BLIP`, `BLS26`) and low-degree prime-field algebraic hashes (`Poseidon`, `Poseidon2`, `Rescue`) are **PROHIBITED** for account and custody signing. All hash-based account signatures **MUST** instantiate over standard bit-mixing or sponge hashes (`SHA-2`, `SHAKE-256` / `Keccak`).
  * Stateful `XMSS` (`0x0030`) is restricted strictly to volatile RAM-only Roll-DPoS consensus signing under `IIP-66` and **MUST NOT** be accepted in `0x64000B` or account contracts.
  * `FN-DSA / FALCON` (`0x0080`) is reserved and inactive pending final FIPS 206 standardization and constant-time hardware-safe review.

### 2.2 Canonical `uint16` Algorithm Namespace and Active Mainnet Table

All algorithm identifiers across `IIP-64` use canonical `uint16` values (`uint16_be` in binary frames and transcripts; zero-padded `uint16` in Solidity ABI, rejecting nonzero high bits):

| Range | Authority & Mainnet Dispatch Rule |
| :--- | :--- |
| `0x0000` | Invalid / unset secondary slot marker ONLY. MUST fail in `0x64000B`. |
| `0x0001 .. 0x00FF` | **Core Mainnet Protocol IIPs** — native pure-Go verified schemes listed below. |
| `0x0100 .. 0x7FFF` | **Reserved for future governance-approved Mainnet hard-fork upgrades** (e.g., audited algorithms graduating from `BunkerNet` + Canary Testnet per `IIP-63`). Unassigned IDs MUST fail. |
| `0x8000 .. 0xFFFF` | **Strictly `BunkerNet` experimental arena (`IIP-67`)** — **MUST ALWAYS FAIL** on IoTeX Mainnet (`4689`) and Canary Testnet (`4690`). |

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
| `SLH-DSA-SHA2-256f` | `0x0015` | 5 | 64 | 49,856 | `2.16.840.1.101.3.4.3.25` | Active in `0x64000B` (note: exceeds 49,152 B standard inner calldata limit; see `§8`) |
| `SP 800-230` limited-use SLH-DSA | `0x0016–0x001B` | 1/3/5 | per set | per set | pending final | **Reserved — inactive** (hard `2^24` sig cap; low-count identity only if later activated) |
| `SLH-DSA-SHAKE-{128s..256f}` | `0x0020–0x0025` | 1/3/5 | `0x0022`: 48 | `0x0022`: 16,224 | `2.16.840.1.101.3.4.3.26–31` | **Reserved — inactive** (Keccak/sponge hash-family backup via hard fork) |
| `XMSS-SHA2_16_192` | `0x0030` | 3 | 52 | 1,636 | `0x0000000E` | **Consensus-only (`IIP-66`) — REJECTED in `0x64000B` / account contracts** |
| `XMSS` additional sets | `0x0031–0x003F` | 3/5 | per set | per set | SP 800-208 | **Reserved for `IIP-66` consensus agility — REJECTED for accounts** |
| `FN-DSA-512` | `0x0080` | pending | 897 | 666 | pending FIPS 206 | **Reserved — inactive** |

> **Anchor eligibility and 48 KiB rotatability rule:** In `0x64000B`, both `SLH-DSA-SHA2-192s` (`0x0012`) and `SLH-DSA-SHA2-256s` (`0x0014`) are recognized Core Hash Anchors. Because IoTeX enforces a `49,152`-byte (`48 KiB`) per-frame execution-data cap, **`IoTeXPQAccount` enforces strict rotatability** (`§8.1`): single-key accounts accept `ML-DSA-44/65/87` and `SLH-DSA-128s/128f/192s` (rejecting `192f`, `256s`, and `256f` whose single-tx rotation or init exceeds `48 KiB`), and 2-of-2 hybrid accounts accept `ML-DSA-65/87` primary + `SLH-DSA-192s` (`0x0012`) anchor (max `rotateHybridBundle` = `47,748 B < 49,152 B`). Category 1 schemes (`0x0010`/`0x0011`) and `ML-DSA-44` (`0x0001`) **MUST NOT** serve in hybrid bundles.

---

## 3. Unified PQ Signature Verification Precompile (`0x64000B`, Version `0x02`)

A stateless precompiled contract is deployed at protocol address **`0x000000000000000000000000000000000064000B`** (shorthand `0x64000B`; relocated away from `0x0b` to avoid colliding with `EIP-2537` `BLS12_G1ADD` live since `IIP-60`). It provides the single authoritative EVM verification interface for `IoTeXPQAccount`, custom `EIP-8141` smart accounts, multisigs, bridges, and EVM consumers of `IIP-65`.

### 3.1 Canonical Version `0x02` Input Frame

Every call to `0x64000B` **MUST** encode its calldata in the following packed binary frame (version `0x02` is the **sole** active frame version; version `0x01` is obsolete and **MUST FAIL**):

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
* **Explicit separation of `ctx` and `msg`:** Callers pass a fixed ASCII domain tag in `ctx` (e.g., `ctx = "IoTeX-PQ-FrameTx-v1"` for `EIP-8141` frame validation in `IoTeXPQAccount`, `"IoTeX-PQ-Init-v1"` for initialization, `"IoTeX-PQ-Rotate-v1"` for key rotation, `"IoTeX-PQ-Recover-v1"` for hard-fork anchor recovery, `"IoTeX-PQ-ERC1271-v1"` for contract signatures) and pass their 32-byte signing digest or fixed-length binary transcript in `msg`.
* **No implicit message inspection:** `0x64000B` does **not** parse `msg` for an embedded tag or chain ID and does **not** reject 32-byte hashes. Domain separation and chain-ID binding are enforced by each caller's `ctx` string and transcript definition (`§5.2`). External dApp callers **SHOULD** supply a non-empty application-specific `ctx` (1–255 ASCII bytes) and bind `block.chainid` and `address(this)` inside `msg`.
* **Native protocol preservation:** Native Go handlers in `IIP-65` (`qsbDomain`, `uint32_be(nativeChainID)`) and `IIP-66` (`qconDomain`, `uint32_be(nativeChainID)`) retain their exact native transcripts and invoke the shared pure-Go `pkg/pqcrypto` verifier directly without altering historical wire encodings.

### 3.3 Fail-Closed Error Handling and Output

* **Valid signature:** Succeeds and returns a 32-byte big-endian word `0x0000...0001`.
* **Well-formed input, invalid signature:** Succeeds and returns a 32-byte word `0x0000...0000`.
* **Malformed or disallowed input (fail closed):** Consistent with standard Ethereum precompile execution semantics (`go-ethereum` precompile errors), `0x64000B` **MUST FAIL** (returning an execution error and consuming forwarded gas, never returning a 32-byte `0x00` result) if any of the following hold:
  1. `len(calldata) < 14`, or `version != 0x02`, or `len(calldata) != 14 + ctxLen + pkLen + msgLen + sigLen` (truncation or trailing bytes).
  2. `algID` is `0x0000`, unknown, reserved/inactive, retired/disabled at the current block height, consensus-only (`0x0030..0x003F`), or in the `BunkerNet` arena range (`0x8000..0xFFFF`).
  3. `pkLen` or `sigLen` does not equal the exact canonical byte length of `algID` in `§2.2`.
  4. `msgLen == 0` or `msgLen > 65,536` (`MAX_MSG_BYTES`).
  5. Insufficient gas to cover the precompile's deterministic gas cost (`§3.4`).

Callers **MUST** check both the `STATICCALL` success flag and that `returndata.length == 32 && abi.decode(returndata, (uint256)) == 1`.

### 3.4 Provisional Gas Schedule and Pure-Go Verification Baseline

Total precompile gas is:

```text
gas(algID, msgLen) = baseVerifyGas(algID) + 6 * ceil(msgLen / 32)
```

where `6 * ceil(msgLen / 32)` charges message-hashing work (matching EVM `KECCAK256` word pricing) and `baseVerifyGas` is benchmarked provisionally against `ecrecover` (`3,000` gas). Final constants **MUST** be pinned from reproducible pure-Go benchmarks before `AtlanticBlockHeight` activation.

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

Consensus-critical verification in `iotex-core` (`pkg/pqcrypto`, merged in `iotex-core#5108` and `iotex-core#5111`) **MUST** use audited, deterministic, CGO-free pure-Go implementations conformance-tested against NIST ACVP vectors to eliminate C memory-safety bugs and cross-platform CGO nondeterminism.

---

## 4. Ethereum Hegotá Execution Shell (`EIP-8141`, `EIP-7851`, `EIP-8151`, `EIP-8163`)

Rather than introducing a custom IoTeX-only transaction format or singleton protocol registry, `IIP-64` aligns IoTeX's execution-layer account shell with Ethereum's **Hegotá (`EIP-8081`)** upgrade family.

> **Upstream Hegotá baseline, IoTeX divergences, and post-activation immutability (normative):**
> 1. **Pinned `Atlantic` baseline & EVM rule set:** IoTeX's **`Atlantic`** baseline activates **Prague rules plus the explicitly listed EIPs below**—**zero Osaka or Amsterdam rules are enabled** even though the underlying `iotexproject/go-ethereum` base is `v1.17.11`. It pins **`ethereum/go-ethereum#36378` (`hegota-devnet-0@189a6185d5265d5ee1d0132b29c7cdd86df3cfe2`)** together with the exact matching EIP revisions:
>    * **`EIP-8141` & `EIP-7851`:** `ethereum/EIPs@2a8d5a46622e01fe04eb602965c33fdd1cc6d57f` (fixed 64-byte `PROOF` claim `key(32) || msg(32)`, Keccak-256 `sig_hash` with witness-inclusive tx hash, `TXPARAM(0x08)`, 3-word `HASCLAIM(verifier, key, msg)`, `APPROVE(offset, length, scope)`, `12,000` base intrinsic gas, codeless `SET_DELEGATE` selector `0xca5eb5e1`, and `EIP-7851` `0xef0101` / `SETSELFDELEGATE`).
>    * **`EIP-8151`:** `ethereum/EIPs@aa898f9d7fb96663cb153d90f97319749a0bffa0` (`2,800` base gas + `3,000` cold / `100` warm account access + `100` warm code check = `5,900` cold / `3,000` warm / `2,800` failed recovery; `EIP-1153` transient-storage vouch check).
>    * **Explicit IoTeX differences from upstream `hegota-devnet-0` (`2a8d5a46` / `aa898f9d`):** (a) protocol verifier `0x81a3` is not deployed on IoTeX; (b) `EIP-8037` multi-dimensional state gas is not adopted, so `frame.GasLimits.State` **MUST equal `0`** statically, and `EIP-7976` is not adopted (IoTeX retains its `250` gas/B non-proof floor alongside `64` gas/B for canonical `PROOF` frames); (c) split floor data gas charges **`64` gas/B** strictly on `PROOF` frames targeting `0x81a1` or the pinned canonical `PQProofVerifierAdapter` codehash, and **`250` gas/B** on all other frames (`§8.1`); (d) `ecrecover` (`0x01`) uses the `aa898f9d` pricing (`2,800` base: `5,900` cold, `3,000` warm = `2,800 + 100 + 100`, `2,800` failed recovery); (e) `EIP-7825` (`16,777,216` gas cap) applies only to `Type 0x06` transactions in `Atlantic`; (f) **permanent-lock target and gas rules (`§4.2`):** accepted lock targets reject zero address, self, active precompiles, `0x81a1`, addresses with no deployed code, and addresses whose code is an `0xef0100`/`0xef0101` delegation indicator; both `SETSELFDELEGATE` and codeless `SET_DELEGATE` charge a unified `EIP-2929` cold target access cost (`2,600` cold / `100` warm) for the code inspection; and passing the zero address to codeless `SET_DELEGATE` reverts cleanly per `EIP-8141@2a8d5a46` (rather than halting and consuming all frame gas).
>    * **Freeze choice:** IoTeX freezes `Atlantic` explicitly on the pinned `devnet-0` baseline above (unless an explicit pre-activation IIP revision re-pins to a later Ethereum Hegotá release before setting `AtlanticBlockHeight`). Note that later moving Ethereum drafts diverge on `sig_hash` (SHAKE256), claim layout (`k || m || key || msg`), `HASCLAIM`, `TXPARAM(0x08)`, and `SET_DELEGATE` selector (`0x00`), so transactions signed for moving Ethereum drafts are invalid on `Atlantic` unless re-pinned before activation.
> 2. **Immutability after activation (with Stage 2/3 ECDSA sunset exception):** Once `AtlanticBlockHeight` activates on Mainnet, `Type 0x06` wire encoding, opcode semantics, and `0xef0101` delegation behavior are **permanently fixed** for `Type 0x06` so non-upgradeable `IoTeXPQAccount` instances can never be bricked—subject solely to the planned Stage 2 restriction and Stage 3 disablement of legacy `secp256k1` transition paths (`0x81a1` and codeless default-code `SET_DELEGATE`; `§4.5`, `§6.1`). Any later Ethereum Hegotá wire divergence after Mainnet activation **MUST** be introduced under a distinct transaction type or new opcodes.
> 3. **Direction on Ethereum's native keyed account (`EIP-8141` `DEFAULT_ACCOUNT`, `ethereum/EIPs#12975`):** The pinned `devnet-0` baseline does not include Ethereum's later native keyed account (`0xef0101 || DEFAULT_ACCOUNT`), so `IoTeXPQAccount` serves both single-key and 2-of-2 hybrid accounts in `Atlantic`. If IoTeX re-pins before activation (or in a future account version), native keyed accounts could cover simple single-key accounts while `IoTeXPQAccount` remains the canonical implementation for 2-of-2 hybrid bundles, anchor recovery, and `ERC-1271`. Note that accounts locked to `IoTeXPQAccount` v1 are intentionally non-upgradeable and do not switch implementation after locking.

### 4.1 `EIP-8141`: Frame Transactions (`Type 0x06`)

`EIP-8141` defines EIP-2718 transaction type **`0x06`** (Frame Transactions), decoupling transaction authentication and gas payment from `secp256k1` ECDSA:

* **Multi-frame structure (`PROOF`, `VERIFY`, `SENDER`):** A `Type 0x06` transaction carries an ordered list of frames (up to `MAX_FRAMES = 64`), with payload `[chain_id, nonce_keys, nonce, sender, frames, fees, blob_versioned_hashes]` (note: `blob_versioned_hashes` MUST be empty on IoTeX because `EIP-4844` blobs are retired at `AtlanticBlockHeight`).
* **Non-circular PQ verification via `PROOF` frames, `PQProofVerifierAdapter`, and `HASCLAIM`:** Under pinned `hegota-devnet-0` `EIP-8141`, every `PROOF` frame precedes all other frames and encodes `data = claim || proof`, where `claim = key(32B) || msg(32B)` (`64` bytes fixed). The transaction's canonical `sig_hash` commits to `chain_id`, `sender`, non-`PROOF` frames, and each `PROOF` frame's `claim` and proof length (excluding only the `proof` bytes themselves so signatures are non-circular); an all-zero 32-byte `msg` resolves automatically to `sig_hash`. Because `EIP-8141`'s pure context forbids targeting a precompile directly as a `PROOF` frame target—while permitting a deployed contract verifier to `STATICCALL` stateless precompiles—`IIP-64` deploys a minimal, non-upgradeable pure-context contract **`PQProofVerifierAdapter`** at a deterministic `CREATE2` address:
  1. `claim` carries `key = keyHash(algID, pk) = Keccak256(uint16_be(algID) || keccak256(pk))` (32 bytes, non-zero) and `msg = bytes32(0)` (32 bytes, resolved by `EIP-8141` to `sig_hash`, which already binds `chain_id` and `sender`).
  2. `proof` carries `uint16_be(algID) || uint16_be(pkLen) || pk || uint32_be(sigLen) || sig`.
  3. `PQProofVerifierAdapter` checks `key != 0`, verifies exact calldata length and `keyHash(algID, pk) == key`, validates exact FIPS 204/205 `(algID, pkLen, sigLen)`, and `STATICCALL`s **`0x64000B`** (v`0x02`) with `ctx = "IoTeX-PQ-FrameTx-v1"` and `msg = resolved_msg` (`sig_hash`), succeeding iff `0x64000B` returns `0x00...01` and reverting otherwise.
  4. In the subsequent `VERIFY` frame, `IoTeXPQAccount` does **not** read `PROOF` bytes; it reads `sig_hash = TXPARAM(0x08)`, derives `keyHash(primaryAlgID, primaryPubKeyHash)` on the fly (and `keyHash(secondaryAlgID, secondaryPubKeyHash)` for 2-of-2 hybrid accounts), queries `HASCLAIM(PQProofVerifierAdapter, keyHash, sig_hash)` for each configured key, and invokes `APPROVE`.
* **Native gas sponsorship / paymasters:** Any paymaster contract—or any PQ-authenticated sponsor account—can approve gas payment for a transaction in a dedicated `VERIFY` frame, enabling gasless migration and sponsored operations without wrapping transactions in an ECDSA outer envelope.
* **Fees, failure semantics, receipts, nonce advancement, and IoTeX fee sink:**
  * **Payer & nonce:** Payment approval (`APPROVE` with `ApprovePayment`) increments `tx.sender`'s account nonce by `1` and escrows `maxCost` from the approving frame's target (**`Payer`**), which may be `tx.sender` or a third-party paymaster.
  * **Validation failures (`PROOF`, `VERIFY`, or no `Payer`):** Invalidate the entire transaction atomically (full state revert, zero nonce change, zero fee charged).
  * **Execution failures (`SENDER` / `DEFAULT`) & consensus `Type 0x06` receipt encoding:** The transaction settles, `Payer` pays for `gasUsed = max(intrinsicGas + sum(frameGasUsed) - refund, floorDataGas)` (with `maxCost - burnedFee - priorityFee` refunded to `Payer`). Because frames outside an `AtomicBatchFlag` (`0x04`) batch execute independently, an earlier `SENDER` frame may transfer funds while a later frame fails. The transaction-level `Receipt.status` (an **IoTeX addition**—`EIP-8141` receipts do not carry a top-level status) is `Success (1)` iff every frame succeeded and `Failure (0)` if any frame failed. To make `Type 0x06` receipt hashing consensus-unambiguous, `iotextypes.Receipt` defines two append-only protobuf fields (`iotexproject/iotex-proto#186`, `proto/types/action.proto`, omitted for all non-`FrameTx` receipts):
    * field `12`: `string payer = 12;` (protobuf wire type `2`, UTF-8 string);
    * field `13`: `repeated FrameReceipt frameReceipts = 13;` (protobuf wire type `2`, repeated embedded message), where `message FrameReceipt { uint64 status = 1; uint64 gasUsed = 2; }` (both varints, wire type `0`), with per-frame `status` values **`0` = failed**, **`1` = succeeded**, **`2` = skipped**.
    * **Atomic-batch rollback caveat (critical for exchanges & indexers):** Per `EIP-8141`, a frame that succeeded before a later frame reverted an `AtomicBatchFlag` (`0x04`) atomic batch **retains per-frame `status = 1`** in `frameReceipts` even though its state effects and logs were rolled back. Exchanges, wallets, and indexers **MUST** verify the overall transaction / atomic-batch outcome (and emitted logs) and **MUST NOT** credit transfers solely from a per-frame `status = 1`.
  * **IoTeX fee routing:** `burnedFee` and `priorityFee` are routed through IoTeX's native rewarding/fee-sink deposit path (`SkipCoinbaseFeeCredit = true`), matching standard IoTeX EVM transaction settlement.
* **Native `Transfer` compatibility for `0xef0101` vs. `NATIVE_PQ_CONTRACT` accounts (normative in `Atlantic`):** Prior to `Atlantic`, IoTeX native `Transfer` actions fail (while still charging gas) whenever the recipient address has non-empty code (`IsContract()`). Starting at **`AtlanticBlockHeight`**, IoTeX native `Transfer` **MUST** allow crediting any recipient whose account code is an `EIP-7851` permanent delegation (`len == 23 && code[0:3] == 0xef0101`) directly to its IOTX balance **without invoking delegated code or executing `receive()`**, so exchanges and legacy IoTeX wallets using native `Transfer` can fund migrated PQ EOAs seamlessly. Native IoTeX `Transfer` actions targeting **`NATIVE_PQ_CONTRACT`** accounts (or any other non-`0xef0101` contract code) **continue to fail and still consume the sender's fee** after `Atlantic`; exchanges and wallets **MUST** use Ethereum-format transfers (EVM calls) to fund `NATIVE_PQ_CONTRACT` accounts.
* **Deferred native staking/candidate channel (`IIP-65` / `IIP-66`):** `Atlantic` does **not** ship a frame-to-native staking/candidate dispatch precompile. Adding a dedicated native staking/candidate system channel (and any per-frame `> 48 KiB` exception and conformance vectors for `GuardedBucketOp` / `GuardedCandidateOp`) is deferred to a subsequent hard fork alongside `IIP-65`/`IIP-66` frame dispatch activation.

### 4.2 Permanent Same-`0x` EOA ECDSA Retirement (`EIP-7851` `0xef0101` / `SETSELFDELEGATE`)

Under `EIP-7702` (`SetCodeTxType = 0x04`, live on IoTeX since `IIP-60`), an EOA delegates to a smart-account contract by installing the 23-byte designator `0xef0100 || target` in its code slot. However, `0xef0100` alone is **not** quantum-safe: anyone who recovers the EOA's `secp256k1` private key can still submit a new `0x04` authorization to overwrite the delegation or send legacy ECDSA transactions directly.

`IIP-64` explicitly adopts **`EIP-7851` (`SETSELFDELEGATE` `0xA7` / permanent `0xef0101 || target` delegation)** as IoTeX's permanent same-`0x` EOA ECDSA-retirement mechanism (noting that Ethereum `EIP-8081` declined `EIP-7851` for upstream Hegotá; this is an explicit IoTeX protocol choice aligned with `hegota-devnet-0`):

* Either via `EIP-8141` codeless default-code `SET_DELEGATE` (`0xca5eb5e1 || impl`) or via `EIP-7702` (`0xef0100`) calling `SETSELFDELEGATE` (`0xA7`), the EOA atomically installs `0xef0101 || target` in its code slot.
* **Consensus target safety checks (`O(1)` only):** Both `SETSELFDELEGATE` (`0xa7`) and codeless `SET_DELEGATE` (`0xca5eb5e1`) **MUST REJECT** locking to: (a) `target == address(0)`, (b) `target == sender` (self-delegation), (c) any active precompile or protocol verifier (`0x81a1`), (d) any address with **no deployed code** (`len(GetCode(target)) == 0`), or (e) **any address whose code is an `0xef0100` or `0xef0101` delegation indicator**, preventing accidental permanent freezing to a non-executable target.

Once locked (referred to below as **`PQ_LOCKED_EOA`**):
1. Legacy ECDSA outer transactions (`0x00`, `0x01`, `0x02`, `0x04`, and IoTeX native ECDSA actions) from that `0x` address are permanently rejected by consensus.
2. New `EIP-7702` (`0x04`) authorization tuples signed by the old ECDSA key targeting that `0x` address are permanently rejected without mutating code or nonce.
3. Protocol-native inner ECDSA signatures attributed to that `0x` address—specifically **`TransferStake` consignments**—are rejected by consensus after `AtlanticBlockHeight`. *(Roll-DPoS block and endorsement consensus signatures are governed separately by `IIP-66` and are out of scope here.)*
4. Future PQ key and algorithm rotations remain entirely under the account's PQ-authenticated code control (`§5.1`).

* **No consensus staking/candidate lock guard (preventing third-party migration griefing):** Because IoTeX's native staking protocol allows third parties to register a candidate naming another address as owner/operator/reward or transfer a stake bucket via `TransferStake` without the recipient's consent, consensus **MUST NOT** block `0xef0101` locking based on native staking buckets, candidate roles, or unclaimed rewards (doing so would let an adversary permanently block any victim from migrating to PQ for 100 IOTX, and scanning candidate state is expensive). Instead, wallets **MUST** query and display any native staking buckets, candidate roles, and unclaimed rewards to the user and require explicit confirmation before locking, warning that native staking/claim actions on that `0x` address remain inaccessible until the future native staking channel fork activates (users with active positions SHOULD unstake/claim or transfer buckets before locking).
* **EIP-8141 default-code `SET_DELEGATE` & `0x81a1` secp256k1 verifier policy:** In Stage 1 (`Atlantic`), the EIP-8141 protocol `secp256k1` verifier (`0x81a1`) and codeless default-code `SET_DELEGATE` (`0xca5eb5e1 || impl`) are enabled to allow single-tx EOA migration. Wallets **MUST** pair `SET_DELEGATE` + `IoTeXPQAccount.initializeSingle` / `initializeHybrid` inside a single **`AtomicBatchFlag` (`0x04`)** batch (or use atomic `initializeSingleAndLock` / `initializeHybridAndLock` via EIP-7702) so any initialization failure rolls back `0xef0101`, and **MUST** verify the canonical singleton's address and runtime codehash before signing.

### 4.3 `EIP-8151`: Account-Code Restricted `ecRecover` (and Vouching Policy)

To stop third-party smart contracts (such as `EIP-2612` `permit` ERC-20 tokens, meta-transaction relayers, and DEX orderbooks) from continuing to accept a retired ECDSA key after an EOA migrates, `IIP-64` adopts **`EIP-8151`** (`ethereum/EIPs@aa898f9d`) at `AtlanticBlockHeight`:

* **Exact return semantics and gas repricing:** After ECDSA recovery succeeds on `ecRecover` (`0x01`), the precompile checks the recovered address's raw stored account code, charging **`5,900` gas** when the recovered signer is cold (`2,800` base + `3,000` cold account access + `100` warm code check), **`3,000` gas** when warm (`2,800 + 100 + 100`), and **`2,800` gas** when recovery fails. **Impact disclosure:** Deployed contracts forwarding a hard-coded `3,000`-gas stipend to `0x01` will run out of gas on cold signers; a Mainnet trace survey of fixed-stipend `0x01` callers is **mandatory** before setting `AtlanticBlockHeight`.
  * If raw code is **empty** or **exactly an `EIP-7702` delegation indicator (`len == 23 && code[0:3] == 0xef0100`)**, `ecRecover` returns the recovered address left-padded to 32 bytes.
  * Otherwise (i.e., any `PQ_LOCKED_EOA` or `NATIVE_PQ_CONTRACT`), `ecRecover` returns **empty returndata (`0` bytes) with `success = 1`** unless vouched.
* **Vouching rule in `Atlantic` (normative):** `Atlantic` implements the pinned `EIP-8151@aa898f9d` `EIP-1153` transient-storage vouch check—valid only within a single frame inside `Type 0x06` transactions, and until the end of the transaction outside `Type 0x06`—and does **not** adopt `EIP-8565` (`VOUCH`). Canonical `IoTeXPQAccount` intentionally exposes **no** `ecrecover` vouch entry point; therefore, locking an EOA to `IoTeXPQAccount` permanently retires `ecrecover`-based approvals (`EIP-2612` `permit`, legacy meta-txs) for that address, and dApps must verify `ERC-1271` (`0x64000B`) instead.
* **Honest boundary disclosure:** `EIP-8151` closes on-chain `ecRecover` (`0x01`) bypasses for `PQ_LOCKED_EOA` and contract accounts, but does **not** protect accounts remaining on mutable `0xef0100` delegation, nor contracts that perform pure-Solidity `secp256k1` verification without calling `0x01`, nor off-chain signature systems. Wallets **MUST** still prompt users to complete `PQ_LOCKED_EOA` migration and audit legacy token approvals.

### 4.4 `EIP-8163`: Reserved `EXTENSION` Opcode (`0xae`)

`IIP-64` reserves opcode `0xae` per `EIP-8163` at `AtlanticBlockHeight` to maintain strict bytecode and EVM compatibility with Ethereum Hegotá and subsequent upstream EVM upgrades.

### 4.5 Account Lifecycle × Fork Stage Acceptance Matrix

Three account-layer fork heights govern Mainnet progression (`§6.1`), strictly ordered **`AtlanticBlockHeight < PQLegacyRestrictHeight < PQSunsetHeight`**:
* **Stage 1 (`AtlanticBlockHeight`):** Activates `0x64000B` (v`0x02`), pinned `Atlantic` Hegotá EL (`EIP-8141`, `EIP-7851` `0xef0101` / `SETSELFDELEGATE`, `EIP-8151`, `EIP-8163`), `IoTeXPQAccount` deployment, native `Transfer` credit to `0xef0101`, protocol-native inner-ECDSA closure for `PQ_LOCKED_EOA` / contract accounts, and consensus retirement of quantum-vulnerable pairing precompiles (`§6.2`).
* **Stage 2 (`PQLegacyRestrictHeight`):** Governance-gated restriction phase rejecting new mutable `EIP-7702` (`0x04`) delegation tuples while **keeping `0x81a1` and codeless default-code `SET_DELEGATE` open for one-way locking to `0xef0101`**, so remaining legacy EOAs still have a direct on-chain migration exit ahead of Stage 3.
* **Stage 3 (`PQSunsetHeight`):** Separate governance-gated fork disabling legacy ECDSA outer transactions, `0x81a1`, codeless default-code `SET_DELEGATE`, and ECDSA `0x04` authorization tuples network-wide.

| Account State | Raw Account Code | Stage 1 (`≥ AtlanticBlockHeight`) | Stage 2 (`≥ PQLegacyRestrictHeight`) | Stage 3 (`≥ PQSunsetHeight`) |
| :--- | :--- | :--- | :--- | :--- |
| **`LEGACY_EOA`** | Empty (`0x`) | Legacy ECDSA txs, `0x04`, and `0x81a1` `SET_DELEGATE` accepted. | New `0x04` rejected; `0x81a1` + codeless `SET_DELEGATE` remain open for one-way PQ lock; wallets/RPC emit migration warnings. | **Legacy ECDSA, `0x04`, and `0x81a1` rejected** *(unless a separate future recovery IIP applies; §7)*. |
| **`DELEGATED_7702`** (Transitional) | `0xef0100 \|\| target` | Legacy ECDSA, `0x04`, and `Type 0x06` (`EIP-8141`) accepted. *Not yet quantum-safe until locked to `PQ_LOCKED_EOA`.* | New `0x04` rejected; existing `0xef0100` accounts may still call `lock()` / `initialize*AndLock` to lock permanently to `0xef0101`. | **Legacy ECDSA & `0x04` rejected;** any remaining `0xef0100` designator suppressed at EVM dispatch without lazy trie mutation. |
| **`PQ_LOCKED_EOA`** (Migrated same-`0x`) | `0xef0101 \|\| target` (`EIP-7851`) | **Legacy ECDSA & `0x04` permanently rejected; `ecRecover` returns empty output unless vouched; native `Transfer` credits balance directly.** Only `Type 0x06` (`EIP-8141`) authorized by PQ account code accepted. | **Identical to Stage 1.** | **Identical to Stage 1.** |
| **`NATIVE_PQ_CONTRACT`** (Fresh PQ account) | Deployed contract bytecode | **No ECDSA key ever existed.** `Type 0x06` (`EIP-8141`) authorized by PQ account code accepted; `ecRecover` returns empty output unless vouched. | **Identical to Stage 1.** | **Identical to Stage 1.** |

---

## 5. Canonical Reference PQ Account Contract (`IoTeXPQAccount`)

To give wallets, custodians, and developers a single audited, gas-efficient smart-account standard on day one—without locking IoTeX into a single hardcoded account design—`IIP-64` defines a non-upgradeable reference implementation **`IoTeXPQAccount`** deployed at a deterministic `CREATE2` address. Any user may upgrade an EOA to `IoTeXPQAccount` (`PQ_LOCKED_EOA`) or deploy a fresh `CREATE2` `NATIVE_PQ_CONTRACT` instance, while advanced teams remain free to deploy custom `EIP-8141` accounts that also call `0x64000B`. To let wallets build `PROOF` and `VERIFY` frames for custom accounts without per-contract special cases, custom accounts are **RECOMMENDED** (not required) to expose `IoTeXPQAccount`'s read/validation interface: `validateFrame(uint8 scope)`, `proofVerifier() returns (address)`, and `getAccountConfig()`.

### 5.1 Core Capabilities, Initialization Authorization, and Invariants

`IoTeXPQAccount` stores each account's PQ key configuration in an ERC-7201 namespaced storage slot (preventing storage collisions for upgraded EOAs), **strictly bounded to 2 non-zero storage slots for single-key accounts and 3 non-zero slots for 2-of-2 hybrid accounts** (`slot+0`: packed `primaryAlgID | secondaryAlgID | isHybridRequired | keyNonce`; `slot+1`: `primaryPubKeyHash`; `slot+2`: `secondaryPubKeyHash`, left `0` for single-key accounts). Canonical `keyHash` values (`Keccak256(uint16_be(algID) || pkHash)`) are derived on the fly rather than stored redundantly.

* **Constructor codehash pinning & non-upgradeability:** `IoTeXPQAccount` pins the exact runtime codehashes of canonical `PQProofVerifierAdapter` (`EXPECTED_PROOF_VERIFIER_CODEHASH`) and `EIP8141FrameOps` (`EXPECTED_FRAME_OPS_CODEHASH`) in its constructor (and requires both addresses to be non-zero whenever initial keys are passed) so a malicious unconditional-`APPROVE` helper cannot be substituted. Because `SELF` and `deployer` are immutables baked into runtime bytecode, every distinct deployment has a distinct runtime codehash; wallets **MUST** verify both the canonical singleton's **address** and its pinned **runtime codehash** before signing.
* **Strict owner-authorized initialization, target-less atomic lock, & non-circular `CREATE2` factory path (normative):**
  1. All initialization entry points **MUST REVERT** if the account is already initialized (`primaryAlgID != 0`).
  2. **EOA upgrade path (atomic, zero uninitialized-lock gap, no arbitrary lock target):**
     * **Via `EIP-8141` default-code `SET_DELEGATE` (`0xca5eb5e1`):** Wallets **MUST** bundle the `SET_DELEGATE` frame and `initializeSingle` / `initializeHybrid` (`msg.sender == address(this)`) inside a single **`AtomicBatchFlag` (`0x04`)** batch so any init failure rolls back `0xef0101`.
     * **Via `EIP-7702` (`0xef0100`):** Call `initializeSingleAndLock` / `initializeHybridAndLock` (`onlySelf`), which take **no `targetImpl` parameter** and **always lock strictly to `SELF`** (the canonical singleton immutable), verifying PoP via `0x64000B`, writing storage, and invoking `SETSELFDELEGATE(SELF)` atomically in one call. An account that was initialized earlier without locking can call `lock()` (`onlySelf`, requires initialized state) to lock to `SELF` via `SETSELFDELEGATE(SELF)` at any time prior to Stage 3.
  3. **Non-circular `CREATE2` native PQ account path:** Because embedding a PoP bound to `address(this)` inside `initCode` creates a circular dependency under `CREATE2`, native `CREATE2` accounts deploy an uninitialized instance using a **constant, signature-free `initCode`** via the canonical factory (`IoTeXPQAccountFactory`, whose address, adapter/FrameOps dependencies, bytecode, and salt derivation are pinned in `§10.1` prior to activation). The factory **MUST** compute its domain-prefixed `CREATE2` salt directly from the exact same initial keys it passes to `initializeSingleFromFactory` / `initializeHybridFromFactory` in the same transaction:
     * **Single-key salt:** `keccak256(abi.encodePacked("IoTeX-PQ-Factory-Single-v1", uint16(algID), keccak256(pk), userSalt))`
     * **Hybrid salt:** `keccak256(abi.encodePacked("IoTeX-PQ-Factory-Hybrid-v1", uint16(primaryAlgID), keccak256(primaryPk), uint16(secondaryAlgID), keccak256(secondaryPk), lockHybridPolicy, userSalt))`
     If the predicted `CREATE2` address already has deployed code (`predicted.code.length > 0`), `deploySingle` / `deployHybrid` **MUST** return `predicted` immediately without attempting a colliding `CREATE2` (preventing a front-run/copied deployment transaction from burning gas). `IoTeXPQAccount` enforces `address(this) == SELF && msg.sender == deployer` (`OnlyFactory`) and non-zero `proofVerifier`/`frameOps` (`FrameValidationNotConfigured`) inside `initialize*FromFactory`, guaranteeing zero circularity, zero front-running, and total isolation from delegated EOAs (where `address(this) != SELF`).
  4. **Storage persistence on re-delegation:** Because ERC-7201 state lives in the EOA's own storage slots, re-delegating an already-initialized `0xef0100` EOA back to `IoTeXPQAccount` retains its prior keys and `keyNonce` (preventing re-initialization).
* **48 KiB rotatable allowlist, PQ-only hybrid invariant & multi-frame batching:** `IoTeXPQAccount` admits only schemes rotatable within IoTeX's `48 KiB` execution-data cap (`ML-DSA-44/65/87`, `SLH-DSA-128s/128f/192s` for single-key; `ML-DSA-65/87` + `SLH-DSA-192s` for 2-of-2 hybrid). Hybrid bundles in `IoTeXPQAccount` **MUST** pair two post-quantum schemes (never ECDSA as a permanent leg). Hybrid accounts with `isHybridRequired == false` may downgrade to single-key via 2-of-2 `downgradeToSingleKey(...)`; once `isHybridRequired == true` is set, downgrade is permanently blocked (`HybridPolicyLocked`), and both signatures **MUST** verify on every ordinary validation. Because `EIP-8141` `Type 0x06` natively permits multiple `SENDER` execution frames following a single `PROOF` + `VERIFY` prefix, wallets can amortize large stateless hash-based signatures across batched actions from v1 without requiring a later account migration.
* **In-place PQ key & algorithm rotation + `bumpKeyNonce()` revocation:** Provides sponsorable `rotateKey(...)`, `upgradeToHybridBundle(...)`, `rotateHybridBundle(...)`, and `downgradeToSingleKey(...)` plus `onlySelf` `bumpKeyNonce()` to revoke any signed-but-unsubmitted rotation before its deadline.
* **Permanent key-loss semantics, single-key emergency-break risk, & non-upgradeable design:** Losing the sole private key of a single-key `IoTeXPQAccount`, or losing either key of a 2-of-2 hybrid `IoTeXPQAccount` while both algorithms remain active, **permanently locks the account** (matching non-custodial EOA semantics; users seeking social recovery or threshold guardianship should deploy a custom multisig/recovery `EIP-8141` account). Furthermore, because `recoverDisabledLattice(...)` applies only to 2-of-2 hybrid accounts, an emergency simultaneous break disabling a single-key scheme in both `0x64000c` and `0x64000B` freezes unrotated single-key accounts using that scheme (planned retirements follow the two-step grace-period policy in `§5.3`); wallets **MUST** clearly disclose this emergency-break risk when creating a single-key account. Minimal `IoTeXPQAccount` v1 does not expose arbitrary post-lock implementation replacement (`SETSELFDELEGATE`) to preserve strict non-upgradeability.
* **Standard EVM interfaces & wrong-length gas protection:** Implements `EIP-8141` `validateFrame` (`HASCLAIM` + `APPROVE`), fail-closed `ERC-1271` (`isValidSignature`), and `ERC-165` / `ERC-721` / `ERC-1155` receiver hooks. Both `PQVerifierLib` and `PQProofVerifierAdapter` validate exact NIST FIPS 204/205 `(algID, pkLen, sigLen)` **before** invoking `STATICCALL` to `0x64000B` so wrong-length payloads fail cheaply without burning forwarded gas.

### 5.2 Domain-Separated Signing Transcripts

Every `IoTeXPQAccount` verification call to `0x64000B` (version `0x02`) supplies an explicit ASCII FIPS `ctx` string and a 32-byte `Keccak-256` digest bound to `block.chainid` and `address(this)`:

| Operation | FIPS `ctx` String | 32-Byte `msg` Digest Formula (`Keccak-256`) |
| :--- | :--- | :--- |
| **`EIP-8141` Frame Validation (`PQProofVerifierAdapter`)** | `"IoTeX-PQ-FrameTx-v1"` | `sig_hash_32` *(32-byte `EIP-8141` canonical transaction signature hash resolved from `msg = bytes32(0)` in the `PROOF` frame; already binds `chain_id`, `sender`, non-`PROOF` frames, and `PROOF` claims/lengths)* |
| **Initial Key Binding & Lock** | `"IoTeX-PQ-Init-v1"` | `Keccak256(bytes("IoTeX-PQ-Init-v1") \|\| uint64_be(block.chainid) \|\| address(this) \|\| bundleHash \|\| uint8(lockHybridPolicy) \|\| uint64_be(keyNonce) \|\| uint64_be(deadlineBlock))` |
| **PQ Key / Algorithm Rotation** | `"IoTeX-PQ-Rotate-v1"` | `Keccak256(bytes("IoTeX-PQ-Rotate-v1") \|\| uint64_be(block.chainid) \|\| address(this) \|\| currentBundleHash \|\| newBundleHash \|\| uint8(lockHybridPolicy) \|\| uint64_be(keyNonce) \|\| uint64_be(deadlineBlock))` |
| **Hard-Fork Anchor Recovery** | `"IoTeX-PQ-Recover-v1"` | `Keccak256(bytes("IoTeX-PQ-Recover-v1") \|\| uint64_be(block.chainid) \|\| address(this) \|\| currentBundleHash \|\| newBundleHash \|\| uint8(lockHybridPolicy) \|\| uint64_be(keyNonce) \|\| uint64_be(deadlineBlock))` |
| **`ERC-1271` Contract Signature** | `"IoTeX-PQ-ERC1271-v1"` | `Keccak256(bytes("IoTeX-PQ-ERC1271-v1") \|\| uint64_be(block.chainid) \|\| address(this) \|\| appHash)` |

where `bundleHash = Keccak256(uint16_be(id1) || keccak256(pk1) || uint16_be(id2) || keccak256(pk2))` (with `id2 = 0x0000`, `pk2 = ""` for single-scheme accounts).

### 5.3 Hard-Fork-Disabled Companion Anchor Recovery & Two-Step Retirement Policy

Because `0x64000B` fails closed identically on malformed input, insufficient gas, and disabled algorithms (`§3.3`), `IoTeXPQAccount` **MUST NOT** infer algorithm retirement by probing `0x64000B`. Instead:

1. **Fixed protocol oracle address, ABI, gas cap, & fail-open behavior:** `IoTeXPQAccount` pins the fixed oracle address **`DISABLED_ALG_ORACLE = 0x000000000000000000000000000000000064000c`** with ABI `function isAlgorithmDisabled(uint16 algID) external view returns (bool)`. The oracle **MUST** be deployed contract bytecode (not a codeless precompile, because `IoTeXPQAccount` checks `code.length > 0`) returning a canonical 32-byte boolean word (`0` or `1`, decoded defensively as `uint256 != 0`). `IoTeXPQAccount` invokes `0x64000c` via `STATICCALL` with a **`50,000`-gas cap** (`ORACLE_STATICCALL_GAS = 50_000`) and treats any revert, out-of-gas, or non-32-byte return as **`false` ("not disabled" / fail-open-as-enabled)**. Consequently, any deployed governance oracle contract at `0x64000c` **MUST** consume **`<= 10,000` gas** on every call and **MUST NEVER revert** for any `uint16` input. Until a hard fork deploys code at `0x64000c`, `code.length == 0` evaluates to `false` for all active Mainnet `algID`s and `recoverDisabledLattice(...)` **MUST REVERT** (`AlgorithmNotDisabled`).
2. **Two-step graceful algorithm retirement policy (protecting single-key accounts):** Because `recoverDisabledLattice(...)` applies only to 2-of-2 hybrid accounts while single-key accounts rotate via `rotateKey(...)` (which calls `0x64000B` to verify the outgoing key), **planned algorithm retirements MUST execute in two steps**:
   * **Step 1 (Oracle-first grace period):** A governance hard fork first deploys/updates `0x64000c` to return `true` for the retiring `algID`—immediately blocking new enrollments and rotations *into* that scheme and enabling hybrid `recoverDisabledLattice(...)`—while **`0x64000B` continues verifying the retiring scheme for a fixed, publicly announced grace period** so single-key `ML-DSA` users can call `rotateKey(...)` to migrate to a healthy algorithm without losing access.
   * **Step 2 (Precompile disablement):** Only after the grace period closes does a subsequent hard fork disable the scheme in `0x64000B`.
   * **Emergency cryptographic break exception:** Only an active cryptographic break warrants disabling a scheme in both `0x64000c` and `0x64000B` in the same emergency hard fork. In that emergency scenario, single-key accounts on the broken scheme are frozen (while 2-of-2 hybrid accounts recover via their Core Hash Anchor), and wallets **MUST** disclose this risk at single-key account creation (`§5.1`).
3. **Non-deadlocking transport & one-way anchor authorization:** Because an affected 2-of-2 hybrid account's normal `EIP-8141` `VERIFY` frame requires both keys and therefore fails closed once the lattice leg is disabled, `recoverDisabledLattice(...)` **MUST** be callable by any external sponsor or paymaster transaction (`msg.sender` unrestricted), authenticated strictly by:
   * Oracle confirmation that `isAlgorithmDisabled(primaryAlgID) == true` AND `secondaryAlgID` is an active, non-disabled rotatable Core Hash Anchor (`0x0012` with `!isAlgorithmDisabled(secondaryAlgID)`);
   * A valid signature from the surviving Core Hash Anchor over `IoTeX-PQ-Recover-v1` (binding `currentBundleHash`, `newBundleHash`, `lockHybridPolicy`, `keyNonce`, and `deadlineBlock`);
   * Valid Proof(s)-of-Possession from the successor key(s) over `IoTeX-PQ-Recover-v1`, recovering either into a new healthy 2-of-2 hybrid bundle (`isHybridLatticeScheme` && `!isAlgorithmDisabled` + non-disabled `0x0012`, preserving `isHybridRequired`) or—if all active hybrid lattice schemes (`ML-DSA-65` and `ML-DSA-87`) are disabled simultaneously—falling back to a single-key Core Hash Anchor (`newSecondary.algID == 0`, non-disabled `newPrimary.algID == 0x0012`, clearing `isHybridRequired`), incrementing `keyNonce += 1`.
4. **Strict limits:** A lattice key **MUST NEVER** unilaterally remove or replace a Core Hash Anchor, and `recoverDisabledLattice(...)` authorizes key rotation only—never spending or arbitrary calls. If no surviving active anchor exists (or a key was lost while its algorithm remains active), affected operations fail closed (`IIP-63` Law II: safety over liveness).

---

## 6. Account-Layer Lifecycle, Pairing Precompile Retirement, and Staged ECDSA Sunset

### 6.1 Three Account-Layer Activation Stages

Per `IIP-63`, calendar targets are informative planning goals, not binding consensus schedules. No Mainnet fork activates until the pinned `Atlantic` baseline, external security audits, deterministic replay tests, and Canary Testnet (`4690`) soak complete.

| Stage | Fork Height Gate | Capabilities Activated | Mandatory Readiness Gates |
| :--- | :--- | :--- | :--- |
| **Stage 1: `Atlantic` — Hegotá PQ Accounts & Pairing Sunset** | `AtlanticBlockHeight` | Activates `0x64000B` (v`0x02`), pinned `Atlantic` Hegotá EL (`EIP-8141` `Type 0x06`, `EIP-7851` `0xef0101` / `SETSELFDELEGATE`, `EIP-8151`, `EIP-8163`), `IoTeXPQAccount` + `PQProofVerifierAdapter` + `EIP8141FrameOps` + `IoTeXPQAccountFactory` + `FrameTxExpiryVerifier` deployment, native `Transfer` direct credit to `0xef0101`, `FrameTx` receipt `payer` + `frameReceipts`, and consensus retirement of quantum-vulnerable pairing precompiles (`EIP-4844` blob tx `0x03` / `KZG` `0x0a`, `BN254` `0x06..0x08`, `BLS12-381` `0x0b..0x11`). | Tagged `iotexproject/go-ethereum` release (on `v1.17.11` base, Prague + listed EIPs only); **mandatory Mainnet trace survey of `BN254` (`0x06..0x08`, including `ecAdd`/`ecMul`), `BLS12-381` (`0x0b..0x11`), and fixed-3,000-gas `ecrecover` (`0x01`) callers**; published block-size propagation benchmark across a realistic WAN validator topology; third-party audit of `pkg/pqcrypto`, `0x64000B`, Hegotá EL, and `IoTeXPQAccount`; conformance vectors (`§10.2`); Canary Testnet soak; `ioPay` and wallet/SDK readiness. |
| **Stage 2: Legacy Transition & Restriction** | `PQLegacyRestrictHeight` (`> AtlanticBlockHeight`) | Rejects new mutable `0x04` (`EIP-7702`) delegations while keeping `0x81a1` / codeless `SET_DELEGATE` open for one-way PQ lock; publishes on-chain census of remaining exposed ECDSA value and active `ecrecover` consumers. | Separate governance approval; verified exchange, custodian, and major wallet `Atlantic` `EIP-8141` + `PQ_LOCKED_EOA` support. |
| **Stage 3: Network-Wide Legacy ECDSA Sunset** | `PQSunsetHeight` (`> PQLegacyRestrictHeight`) | Disables all legacy ECDSA outer transactions, `0x81a1` secp256k1 verifier, codeless `SET_DELEGATE`, and ECDSA `0x04` authorization tuples network-wide; suppresses any remaining `0xef0100` designators at dispatch without lazy trie mutation; initiates final `ecRecover` (`0x01`) deprecation window. | Explicit community governance vote deciding dormant/unmigrated account policy (and, if desired, ratifying a standalone recovery IIP per `§7`); **ecosystem multi-party Cover Condition audit** (`§6.3`) confirming major bridges, channels, and pre-signed custody contracts have equivalent PQ exit coverage; explicit advance notice window and PQ relay headroom; Canary Testnet rehearsal. |

### 6.2 Consensus Retirement of Quantum-Vulnerable Pairing Precompiles and `ecRecover`

Consistent with `IIP-63` Law II, all quantum-vulnerable pairing and polynomial-commitment precompiles retire at **`AtlanticBlockHeight`** following a **mandatory Mainnet on-chain usage survey** covering `0x06` (`ecAdd`), `0x07` (`ecMul`), `0x08` (`ecPairing`), `0x0a` (`KZG`), `0x0b..0x11` (`BLS12-381`), and fixed-3,000-gas `0x01` (`ecRecover`) callers:

* **`EIP-4844` Blob Txs (`0x03`) & KZG Point Evaluation (`0x0a`):** Merged in `iotex-core#5090` / `#5127`, gated on `AtlanticBlockHeight`.
* **Elliptic-curve pairing precompiles (`BN254` `0x06..0x08` including `ecAdd`/`ecMul`/`ecPairing`, and `BLS12-381` `0x0b..0x11`):** Merged in `iotex-core#5109`, gated on `AtlanticBlockHeight`, ensuring new ZK systems on Mainnet use transparent hash-based constructions.
* **`ecRecover` (`0x01`) restriction and deprecation:** `EIP-8151` restricts `ecRecover` (`5,900` cold / `3,000` warm; empty output unless empty code, `0xef0100`, or vouched) at `AtlanticBlockHeight`. Complete removal of `0x01` is targeted no later than 2 years after `PQSunsetHeight`.
* **`EIP-7951` (`0x100` `P256VERIFY`) classical boundary:** If `0x100` (`secp256r1`) is enabled for upstream EVM/WebAuthn parity, it is strictly a **classical compatibility precompile**—it **MUST NOT** be assigned a PQ `algID` and grants zero authority over `PQ_LOCKED_EOA` accounts or `IIP-65` Asset Shelters.

### 6.3 Contract Accounts, Multisigs, Sunset Cover Condition, and Hardware Credentials

* **Contract accounts & multisigs:** A public-good `PQVerifierLib.sol` library wrapping `0x64000B` (v`0x02`) and a reference Safe/multisig PQ module **SHOULD** ship ahead of Stage 1 so contract wallets can adopt `0x64000B` and `ERC-1271` smoothly.
* **Multi-party ECDSA Sunset Cover Condition (normative governance gate):** Disabling ECDSA at `PQSunsetHeight` costs a single-owner `PQ_LOCKED_EOA` nothing beyond higher PQ signature gas, but it can **permanently freeze or misdirect funds** in multi-party contracts (bridges, payment channels, timelocked escrows, or pre-signed exit protocols) whenever a party relies on a counterparty's pre-signed ECDSA authorization that has no equivalent pre-signed PQ authorization—especially if the original counterparty becomes uncooperative or deleted its keys after pre-signing. Before proposing `PQSunsetHeight`, ecosystem readiness reviews **MUST** verify this *cover condition* across major bridges, multisigs, and pre-signed custody protocols (every unilateral exit available via an ECDSA path must have an unaided equivalent via a PQ path) and provide an explicit advance notice window and PQ transaction relay headroom so live deadlines can clear safely prior to cutoff.
* **No Sunset exemption for mutable `0xef0100` or hybrid-ECDSA paths (anti-tripwire-bypass policy):** Neither mutable `EIP-7702` (`0xef0100`) delegations nor custom contract paths that pair ECDSA with a publicly known or weak PQ key ("Luke Childs tripwire bypass") qualify for Stage 2/3 Sunset exemptions, fee incentives, or PQ-migrated census credit—because an on-chain node cannot distinguish a leaked PQ key from an intentionally published placeholder key. Only irreversibly locked `0xef0101` (`PQ_LOCKED_EOA`) accounts or native PQ contract accounts whose active validation path has **zero ECDSA fallback** count as migrated. This policy is strictly a governance/census and reference-contract invariant and adds **zero** divergence from the Ethereum Hegotá execution shell (`§4`).
* **Hardware, secure-element, and autonomous application credentials:** Newly provisioned hardware modules, HSMs, and autonomous credentials **SHOULD** deploy directly as `NATIVE_PQ_CONTRACT` accounts (zero ECDSA key material ever generated), using `SLH-DSA-SHA2-192s` (`0x0012`) for low-count root identities and `ML-DSA-65` (`0x0002`) or `SLH-DSA-SHA2-192f` (`0x0013`) for high-frequency operational signing.

---

## 7. Deferred Future Work: Untouched Legacy Account Recovery

IoTeX Mainnet does **not** include an untouched cold-wallet rescue circuit (such as zkSTARK address-binding proofs or timestamped pre-commitment registries) in core `IIP-64`. Users holding unexposed legacy EOAs today can protect their funds by placing staked balances in an `IIP-65` Asset Shelter, moving liquid balances to a fresh `NATIVE_PQ_CONTRACT` account once `AtlanticBlockHeight` activates, or upgrading in place to `PQ_LOCKED_EOA` prior to `T-break`. If a dedicated rescue path for untouched legacy cold wallets is required prior to `PQSunsetHeight` years later, it will be proposed and audited in a standalone recovery IIP.

---

## 8. Performance, Gas Economics, and Mempool DoS Controls

### 8.1 Transaction Size and Gas Overhead

Because `EIP-8141` carries PQ public keys and signatures inside `PROOF` frames alongside `0x64000B` verification gas, wallets and paymasters **MUST** estimate both frame-data floor gas (`EIP-8141` `PROOF_FLOOR_GAS_PER_BYTE` / IoTeX `EIP-7623` `FloorDataGas`) and `0x64000B` verification gas accurately:

| Transaction Profile (`EIP-8141` `Type 0x06` + `0x64000B`) | PubKey (B) | Sig (B) | Auth Proof Data (B) | Size Ratio vs ECDSA | Verify Gas (`0x64000B`) | Practical Gas Note |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| Legacy ECDSA (`0x02`) | 0 | ~65 | ~65 | 1× | 3,000 *(intrinsic)* | `21,000` gas |
| `ML-DSA-65` (`0x0002`, default user) | 1,952 | 3,309 | ~5,350 | ~82× | `4,500` | Compact; low verification & data gas |
| `ML-DSA-87` (`0x0003`) | 2,592 | 4,627 | ~7,300 | ~112× | `6,000` | Compact; suitable for admin lattice leg |
| `SLH-DSA-SHA2-192s` (`0x0012`, pure-hash) | 48 | 16,224 | ~16,350 | ~252× | `255,000` | Comfortably within 25M Wake block gas limit |
| 2-of-2 Hybrid (`ML-DSA-87` + `SLH-DSA-192s`) | 2,640 | 20,851 | ~23,600 | ~363× | `261,000` | Fits comfortably within 96 KiB outer cap and 25M block gas limit |

> **IoTeX split frame-data floor pricing (normative):** To keep PQ `PROOF` frames affordable while preventing arbitrary `STOP`-verifier `PROOF` frames or non-`PROOF` frames from undercutting IoTeX's `EIP-7623` calldata floor by 3.9×, `Type 0x06` enforces **`64` gas/byte** (`FrameTxFloorGasPerByte`) **strictly on `ModeProof` frames targeting protocol verifier `0x81a1` or a deployed contract whose runtime codehash equals the pinned canonical `PQProofVerifierAdapter` codehash**, and **`250` gas/byte** (`FrameTxNonProofFloorGasPerByte`) on all other frames (including non-canonical `PROOF` targets, `DEFAULT`, `VERIFY`, and `SENDER`), on top of `12,000` base intrinsic gas. Under IoTeX's `25,000,000` Wake block gas limit, a block can carry at most **~`100 KiB`** of non-canonical/non-`PROOF` frame data (identical to ordinary EVM transactions) or up to **~`380 KiB`** of canonical PQ `PROOF` witness data. Final Mainnet block-size limits **MUST** be published alongside a reproducible WAN block-propagation benchmark prior to `AtlanticBlockHeight` activation (`§6.1`).

**Per-operation calldata size table (`IoTeXPQAccount` vs. `49,152`-byte `48 KiB` execution-data limit):**

| Operation (`IoTeXPQAccount`) | Scheme(s) | Calldata Size (B) | Fits `48 KiB` (`49,152 B`)? |
| :--- | :--- | :---: | :---: |
| `initializeSingle` | `ML-DSA-65` (`0x0002`) | ~`5,500` | Yes |
| `initializeSingle` | `SLH-DSA-192s` (`0x0012`) | ~`16,500` | Yes |
| `rotateKey` (same-alg) | `ML-DSA-87` (`0x0003`) | ~`14,800` | Yes |
| `rotateKey` (same-alg) | `SLH-DSA-192s` (`0x0012`) | ~`32,800` | Yes |
| `rotateKey` (same-alg) | `SLH-DSA-128f` (`0x0011`) | ~`34,500` | Yes |
| `upgradeToHybridBundle` | `SLH-192s` -> `ML-DSA-87 + SLH-192s` | ~`40,300` | Yes |
| `rotateHybridBundle` (worst-case allowed) | `ML-DSA-87 + SLH-192s` -> `ML-DSA-87 + SLH-192s` | `47,748` | **Yes** (`< 49,152`) |
| `rotateKey` / `rotateHybridBundle` *(excluded)* | `SLH-192f` (`71.8 KB`), `SLH-256s` (`60.0 KB` / `74.9 KB`), `SLH-256f` (`50.1 KB` init) | `> 49,152` | **No — rejected by `IoTeXPQAccount`** |

### 8.2 Transaction Size Limits, Sponsor Headroom, and IoTeX Mempool Admission Policy

* **Per-transaction and per-frame size limits (enforced prior to full decoding/allocation):**
  * **Outer serialized `Type 0x06` cap:** `98,304` bytes (`96 KiB`), rejected on wire arrival before RLP allocation, with streaming RLP decode capping frame count at `MAX_FRAMES = 64`.
  * **Per-frame data cap (all frames in `Atlantic`):** `49,152` bytes (`48 KiB`) per frame (note: `SLH-DSA-256f`'s `49,856 B` signature exceeds `48 KiB` and is therefore excluded from single `PROOF` frames and `IoTeXPQAccount`). Any future `64 KiB` exception for a native staking/candidate channel will require revisiting `EIP-7825`'s `16,777,216` tx gas cap (since `64 KiB * 250 + SLH-DSA-192s proof` needs ~`17.4M` gas) and is deferred to that later fork.
* **IoTeX-specific `Type 0x06` consensus envelope & mempool admission rules (normative):** Because standard EIP-8141 public mempool rules (protocol verifiers only, `100,000` gas prefix cap, sender-only payment) cannot admit contract-verified `SLH-DSA-192s` (`255,000` gas) or sponsored paymaster transactions, IoTeX nodes **MUST** enforce the following rules:
  1. **Canonical outer envelope (validity rule) & hash deduplication:** `TX_CONTAINER` envelopes carrying `Type 0x06` **MUST** set outer `ActionCore.ChainID` to the network's native chain ID, **MUST** set all unused outer `ActionCore` fields (`Version`, `Nonce`, `GasLimit`, `GasPrice`, `GasTipCap`, `GasFeeCap`, `TxType`, `AccessList`, `SetCodeAuthList`, `BlobTxData`) and outer `SenderPubKey`/`Signature` to zero/empty with zero unknown protobuf fields on both `ActionCore` and `TxContainer`, and **MUST** carry canonical `FrameTx.MarshalBinary()` raw bytes; gossip deduplicates strictly by inner transaction hash.
  2. **Contiguous prefix structure:** All `PROOF` and `VERIFY` frames **MUST** precede any `SENDER` or `DEFAULT` frame (`PROOF*` -> `VERIFY+` -> body).
  3. **Allowed `PROOF` verifier allowlist:** Public mempool admission accepts `PROOF` frames targeting only protocol verifier `0x81a1` (while Stage 1/2 active) or deployed pure-context verifiers matching the pinned canonical `PQProofVerifierAdapter` codehash.
  4. **Prefix-only simulation (`ExecuteFramePrefix`), real environment, & read-set / block-env tracking:** Admission executes **only** the leading `PROOF` + `VERIFY` prefix (never executing `SENDER` or `DEFAULT` body frames) using the **next block's `baseFee`** (not `0`), the current tip's real block timestamp, real recent block hashes, and the transaction's explicit nonce (without mutating/panicking on `SetNonce`). Admission caps cumulative prefix execution gas (initially **`5,000,000` gas**, which may be tightened prior to activation since a hybrid sender + hybrid payer needs only ~`0.54M` gas, with `scryptGuard` active and `250 ms` wall-clock timeout returning a distinct cancellation error so peers are not penalized for local timeouts), enforces a per-transaction **read-set cap** on distinct accounts read by the prefix, requires both execution and payment approval within the prefix, records the set of accounts read by the prefix, and records an interpreter flag whenever the executed prefix reads block-environment opcodes (`TIMESTAMP`, `NUMBER`, `BLOCKHASH`, `COINBASE`, `PREVRANDAO`, `GASLIMIT`, `BASEFEE`, `BLOBBASEFEE`) or `GASPRICE`.
  5. **Exact `Payer` reservation, per-peer / per-account limits, & non-evicting targeted revalidation:** `actpool` reserves balance up to `max_fee` (recomputing and re-checking when `baseFee` changes) strictly against the authenticated `res.Payer` returned by `ExecuteFramePrefix`, caps queued `Type 0x06` transactions per sender, per payer, and with nonce gaps (default `16`), checks per-forwarding-peer (transport peer ID, never self-generated signed publisher ID) gossip rate limits before consuming global gossip budget without letting failed checks burn global budget (skipping only affected actions rather than dropping entire `Actions` batches), and rejects `Type 0x06` in `BundlePool`. On each new block head (`Reset`) and across **fork boundaries** (`Atlantic`, `PQLegacyRestrictHeight`, `PQSunsetHeight`), nodes revalidate outside the worker lock **only** pooled `Type 0x06` transactions whose sender, payer, or recorded read-set accounts changed, or whose executed prefix read block-environment opcodes / `GASPRICE`, or when `baseFee` changed, bounded by a strict per-block revalidation budget—**transactions over the per-block revalidation budget MUST remain in the pool for subsequent blocks rather than being evicted as invalid**.

---

## 9. Security Considerations

* **`T-governance` vs. `T-break` honesty:** Upgrading an existing EOA in place to `PQ_LOCKED_EOA` uses one final `secp256k1` authorization and is **strictly `T-governance-only`**. Furthermore, submitting that authorization on a previously unexposed EOA publishes its `secp256k1` public key on-chain. Holders of unexposed high-value EOAs **SHOULD** either keep staked funds in an `IIP-65` Asset Shelter, move liquid balances to a fresh `NATIVE_PQ_CONTRACT` account once Stage 1 activates, or execute delegation + `IoTeXPQAccount.initializeSingleAndLock` / `initializeHybridAndLock` (or `AtomicBatchFlag` `SET_DELEGATE` + `initializeSingle` / `initializeHybrid`) atomically in a single transaction while `secp256k1` remains sound.
* **Side-channel protection, best-effort memory zeroization, and mandatory Verify-Before-Release:** All `ML-DSA` and `SLH-DSA` wallet and HSM signers **MUST** use constant-time implementations, **SHOULD** make best-effort attempts to zeroize temporary secret buffers in memory before returning (noting that managed runtimes such as Go and third-party libraries cannot guarantee elimination of all stack frames or internal copies), **SHOULD** use FIPS 204/205 hedged (randomized) signing to mitigate fault-injection attacks, and **MUST** execute **Verify-Before-Release**: verify every generated signature in memory against the reconstructed transcript and intended public key before releasing it, zeroizing the returned signature buffer on mismatch.
* **Wallet & signing-device keygen hygiene (256-bit entropy, no mixed hypertree pruning, on-device fingerprint verification):**
  1. **256-bit (24-word) seed entropy:** Newly provisioned PQ wallet seeds (especially for hash-based `SLH-DSA` anchors) **SHOULD** use 256-bit (24-word) entropy rather than 128-bit (12-word) seeds to preserve full multi-target security margins at network scale (`10^8+` addresses).
  2. **No mixed hypertree pruning across a shared seed:** `FIPS 205` (`SLH-DSA`) signers **MUST NOT** share a seed or derivation path between a non-standard pruned-hypertree signer (which substitutes dummy subtrees to accelerate constrained MCUs) and a standard unpruned signer. Otherwise both signers derive the same top-layer `WOTS+` one-time keys and sign distinct child subtree roots, enabling an attacker observing two signatures to graft a forged subtree and forge arbitrary signatures under *both* public keys. Any constrained device using non-standard pruning **MUST** enforce strict domain separation on its seed/derivation path.
  3. **On-device PQ key fingerprint verification (Day-1 hijack defense):** Because an initialized `0xef0101` delegation immediately controls the address from day one, `ioPay` and hardware signers **MUST** display and confirm the exact PQ public-key commitment/fingerprint (and pinned `IoTeXPQAccount` address/codehash) on the trusted signing screen during `SET_DELEGATE` / `initializeSingleAndLock` / `initializeHybridAndLock`—never blind-signing a PQ binding behind a routine ECDSA prompt.
* **Multi-assumption robustness boundaries:** For accounts with `isHybridRequired == true`, forging one signature family alone cannot satisfy the `AND` verification predicate. High-value admin custody teams **MUST** verify hardware/HSM support and rehearse complete-bundle rotation on Canary Testnet (`4690`) before Mainnet reliance (`IIP-63` Law I).
* **Residual off-chain / non-`0x01` `ecrecover` exposure:** While `EIP-8151` closes on-chain `ecRecover` (`0x01`) bypasses for `PQ_LOCKED_EOA` and contract accounts, contracts implementing pure-Solidity `secp256k1` recovery or off-chain sign-in systems must migrate to `ERC-1271` + `0x64000B`.
* **Dormant-account governance prerequisite:** Before `PQSunsetHeight` can be proposed, governance **MUST** publicly decide the policy for unmigrated legacy accounts well ahead of activation.

---

## 10. Parameters, Conformance Vectors, and Reference Components

### 10.1 Canonical Mainnet Parameters

| Parameter | Value | Authority |
| :--- | :--- | :--- |
| Precompile address (`0x64000B`) | `0x000000000000000000000000000000000064000B` | This IIP (`iotex-core#5111`) |
| Precompile frame version | `0x02` (`version(1) \|\| algID(2) \|\| ctxLen(1) \|\| ctx \|\| pkLen(2) \|\| pk \|\| msgLen(4) \|\| msg \|\| sigLen(4) \|\| sig`) | This IIP |
| Precompile `MAX_MSG_BYTES` | `65,536` bytes | This IIP |
| Hegotá Account Standards | Prague rules + `EIP-8141` (`Type 0x06`), `EIP-7851` (`0xef0101` / `SETSELFDELEGATE`), `EIP-8151` (`ecRecover` guard), `EIP-8163` (`0xae`), `EIP-7825` (`16.7M` tx gas cap for `Type 0x06` only); zero Osaka/Amsterdam rules enabled; `limits.state == 0` (no `EIP-8037`, no `EIP-7976`) | Pinned `Atlantic` baseline (`ethereum/go-ethereum#36378@189a6185d` on `v1.17.11` base, `EIP-8141/7851@2a8d5a46`, `EIP-8151@aa898f9d`) |
| `Type 0x06` size & floor caps | Max outer `98,304` B (`96 KiB`), max frame `49,152` B (`48 KiB`), max `64` frames; floor `64` gas/B (canonical `0x81a1` / `PQProofVerifierAdapter` `PROOF` only) / `250` gas/B (all other frames) | This IIP |
| `Type 0x06` Receipt fields | `Receipt` field `12`: `string payer`; field `13`: `repeated FrameReceipt frameReceipts` (`FrameReceipt { uint64 status = 1; uint64 gasUsed = 2; }`, status `0=failed, 1=succeeded, 2=skipped`) | `iotexproject/iotex-proto#186` |
| Canonical contract codehashes & addresses | `PQProofVerifierAdapter` runtime codehash `0x51d2221479a0b4326a1653ca5c8956d78481474d45430eeb6a198710392366c1` (446 B), `EIP8141FrameOps` runtime codehash `0x50260acb8a6813e85c714a1890c018190c72a715fd42ea94ee05ca52dc1ddb71` (118 B), `IoTeXPQAccount` runtime `14,367 B`, `IoTeXPQAccountFactory` runtime `20,410 B`, `FrameTxExpiryVerifier` `0x81413f0cF12e9b6a49B1D0439E081c577D57FfFf` (26 B); **all four canonical `CREATE2` addresses** (adapter, FrameOps, `IoTeXPQAccount` singleton, and `IoTeXPQAccountFactory`) **MUST** be deployed at identical deterministic addresses on Mainnet and Testnet and pinned here prior to `AtlanticBlockHeight` activation | This IIP (`iotex-core#5129`, `#5131`) |
| Disabled-algorithm oracle (`§5.3`) | `0x000000000000000000000000000000000064000c` (deployed contract bytecode, `isAlgorithmDisabled(uint16) -> bool`; caller cap `50,000` gas, oracle MUST use `<= 10,000` gas and NEVER revert) | This IIP |
| `IoTeXPQAccount` storage bound | `2` non-zero slots (single-key) / `3` non-zero slots (2-of-2 hybrid) in ERC-7201 namespace | This IIP |
| EVM Chain IDs | Mainnet `4689`, Canary Testnet `4690` (`uint64_be` in contracts; RLP int in `Type 0x06`) | IoTeX Network |
| Mainnet block interval | `2.5 seconds` (`34,560 blocks/day`, `12,614,400 blocks/year`, post-Wake `IIP-42`) | IoTeX Mainnet |
| `IoTeXPQAccount` FIPS `ctx` strings | `IoTeX-PQ-FrameTx-v1`, `IoTeX-PQ-Init-v1`, `IoTeX-PQ-Rotate-v1`, `IoTeX-PQ-Recover-v1`, `IoTeX-PQ-ERC1271-v1` | This IIP |
| Rotatable Core Hash Anchor (`IoTeXPQAccount`) | `0x0012` (`SLH-DSA-SHA2-192s`); `0x0014` (`SLH-DSA-SHA2-256s`) active in `0x64000B` only | This IIP / Hard Fork Only |
| Fork heights (`AtlanticBlockHeight < PQLegacyRestrictHeight < PQSunsetHeight`) | Announced per audited release once readiness gates pass (`AtlanticBlockHeight = MaxUint64` until set) | Governance (`IIP-63`) |

### 10.2 Mandatory Conformance Test Vectors

Concrete JSON test vectors **MUST** be published and pass cross-client verification prior to `AtlanticBlockHeight`:

1. **`0x64000B` version `0x02` precompile:** Positive and wrong-context vectors for all active schemes (`0x0001..0x0003`, `0x0010..0x0015`); malformed-frame fail-closed vectors (`version = 0x01`, `version = 0x03`, truncated/trailing bytes, `msgLen = 0`, `msgLen > 65,536`, mismatched `pkLen`/`sigLen`, consensus-only `0x0030`, reserved `0x0022`/`0x0080`, and `BunkerNet` arena `0x8000` / `0xFFFF` on Mainnet); plus independent clause-by-clause differential conformance and malformed-input refusal tests (including differential fuzzing against an independent FIPS 204 / FIPS 205 reference oracle) prior to Mainnet activation.
2. **`Atlantic` Hegotá EL, opcode/precompile, & stage-boundary conformance vectors:** Pinned conformance vectors matching `EIP-8141/7851@2a8d5a46` and `EIP-8151@aa898f9d` plus IoTeX's documented divergences (`§4`): (a) an exact Prague + `Atlantic` opcode and precompile matrix asserting zero Osaka/Amsterdam rules are enabled on the `v1.17.11` base; (b) `Type 0x06` (`PROOF` frames, `HASCLAIM`, `APPROVE`, `64`/`250` floor pricing, `limits.state == 0`, no `0x81a3`), `EIP-7851` `0xef0101` / `SETSELFDELEGATE` (including rejection of `0xef0100`/`0xef0101` targets, unified `2,600` cold access charge, and zero-address revert on `SET_DELEGATE`), `EIP-8151` (`ecRecover` returning **empty returndata with `success = 1`** for `PQ_LOCKED_EOA` and contract addresses, `5,900` cold / `3,000` warm / `2,800` failed pricing, plus `EIP-1153` transient-storage vouch), native `Transfer` direct credit to `0xef0101` vs. failure on `NATIVE_PQ_CONTRACT`, `TransferStake` consignment rejection for locked accounts, `FrameTx` receipt fields `12`/`13` (including atomic-batch rollback status `1`), and `EIP-8163` (`0xae`); and (c) stage-boundary vectors at `H - 1` and `H` for every fork stage (`AtlanticBlockHeight`, `PQLegacyRestrictHeight`, `PQSunsetHeight`), including mempool revalidation across fork boundaries.
3. **Same-`0x` EOA upgrade, authorization guard & ECDSA permanent retirement:** (a) Attempted front-run initialization of a delegated EOA by an unrelated caller holding only a PQ PoP **MUST REVERT**; (b) atomic owner-authorized `initializeSingleAndLock` / `initializeHybridAndLock` (locking strictly to `SELF`) and `AtomicBatchFlag` `SET_DELEGATE` + `initializeSingle` / `initializeHybrid` lock the EOA to `PQ_LOCKED_EOA` (and roll back `0xef0101` on init failure); (c) subsequent legacy ECDSA transactions, `0x04` re-delegation tuples, and protocol-native inner ECDSA signatures are rejected, `ecRecover` (`0x01`) returns empty output unless vouched, and `EIP-8141` (`Type 0x06`) transactions carrying `PROOF`-frame signatures verified via `0x64000B` succeed.
4. **Rotation, hybrid policy, and sponsorable anchor recovery:** Valid and invalid `rotateKey`, `upgradeToHybridBundle`, `rotateHybridBundle`, `downgradeToSingleKey`, `lock`, and sponsor-delivered `recoverDisabledLattice` calls covering missing successor PoP, wrong nonce, expired `deadlineBlock`, attempted single-key downgrade on an `isHybridRequired` account, rejection of `recoverDisabledLattice` when `isAlgorithmDisabled(primaryAlgID) == false`, and unilateral Core Hash Anchor recovery when `isAlgorithmDisabled(primaryAlgID) == true` (plus rejection of any lattice-only attempt to replace an anchor).

### 10.3 Reference Implementation Components

Public-good open-source deliverables required prior to `AtlanticBlockHeight`:

* **`iotex-core` (`pkg/pqcrypto`, `action`, `state`, `api`):** Audited pure-Go FIPS 204/205 verifiers (`#5108`), `0x64000B` (v`0x02`) precompile (`#5111`), KZG/BN254/BLS12-381 retirement (`#5090`, `#5109`), non-ECDSA sender safety (`#5126`), and pinned `Atlantic` Hegotá EL integration via tagged `iotexproject/go-ethereum` (`v1.17.11` base).
* **`IoTeXPQAccount.sol`, `PQProofVerifierAdapter.sol` & `PQVerifierLib.sol`:** Audited canonical reference PQ smart-account implementation (supporting `PQ_LOCKED_EOA`, native `CREATE2` PQ accounts, `EIP-8141` `HASCLAIM` validation, `ERC-1271`, and 2-of-2 hybrid bundles), pure-context `EIP-8141` `PROOF`-frame verifier adapter calling `0x64000B`, and Solidity verification helper library.
* **`ioPay`, `ioctl pqkey` (`#5110`), & Hegotá wallet adapters:** Client/CLI `ML-DSA` and `SLH-DSA` key generation (hedged signing + Verify-Before-Release), atomic same-`0x` upgrade UX (with native staking/candidate/reward warnings), and `EIP-8141` (`Type 0x06`) `PROOF`-frame transaction builders targeting the pinned `Atlantic` baseline.

---

## 11. Changelog

* **2026-12-25 (Rev 18):** Addressed all Round 3 review findings across `IIP-64`, `IIP-65`, and `IIP-67`: aligned `IoTeXPQAccountFactory` single/hybrid `CREATE2` salt formulas with the contract (`"IoTeX-PQ-Factory-Single-v1"` / `"IoTeX-PQ-Factory-Hybrid-v1"`, duplicate-deploy early return, and identical Mainnet/Testnet deterministic addresses for all four canonical contracts in `§10.1`); added `(e)` delegated-account (`0xef0100`/`0xef0101`) target rejection to `§4.2` and completed the `§4` lock-rule divergence list (unified `EIP-2929` `2,600` cold target access, zero-address `SET_DELEGATE` revert, Prague + listed EIPs only with zero Osaka/Amsterdam rules, and restored `EIP-7976` note); fixed warm `ecrecover` price (`3,000` = `2,800 + 100 + 100`, `5,900` cold, `2,800` failed); defined exact `Type 0x06` receipt protobuf fields `12` (`payer`) and `13` (`frameReceipts`, `iotexproject/iotex-proto#186`), per-frame status values (`0`/`1`/`2`), atomic-batch rollback caveat, and IoTeX top-level `Receipt.status`; added the two-step graceful algorithm retirement policy for single-key accounts and oracle gas limits (`50,000`-gas `STATICCALL` cap, fail-open-as-enabled, oracle MUST use `<= 10,000` gas and never revert) in `§5.1`/`§5.3`; hardened `§8.2` mempool rules (next-block `baseFee` + `max_fee` reservation, block-env/`GASPRICE` revalidation, read-set cap, non-evicting budget overflow, forwarding-peer gossip rate limiting, fork-boundary revalidation) and restored stage-boundary/opcode-matrix vectors and WAN block-propagation benchmark prerequisite; clarified `TransferStake` consignment rejection, native `Transfer` behavior for `NATIVE_PQ_CONTRACT` vs. `0xef0101` (no `receive()`), outer `ChainID` equality, `keyHash` derivation, outside-`Type 0x06` vouch lifetime, `~17.4M` gas figure, and honest best-effort secret zeroization (`§9` / `IIP-65 §12.3`); updated `IIP-65` (`Type 0x06` staking transport deferred to later fork, sponsor vs. payer consistency) and `IIP-67` (restored RLP `chain_id = 4691` sentence and `TXPARAM`).

* **2026-12-24 (Rev 17):** Zero-Hegotá-divergence security hardening across Sunset governance, reference account invariants, and wallet/signing-device hygiene: added the multi-party ECDSA Sunset *Cover Condition* prerequisite (`§6.1`, `§6.3`) and anti-tripwire-bypass migration policy (no Sunset exemption for mutable `0xef0100` or hybrid-ECDSA paths; strict PQ-only hybrid invariant and v1 multi-frame batch amortization note in `§5.1`); added signing-device hardening in `§9` (secret buffer zeroization, 256-bit / 24-word seed entropy, strict prohibition on sharing seeds between pruned-hypertree and standard `FIPS 205` signers, and mandatory on-device PQ key fingerprint verification during Day-1 binding); and required independent clause-by-clause FIPS 204/205 differential refusal & fuzz-oracle verification in `§10.2`.

* **2026-12-24 (Rev 16):** Addressed Round 2 technical review: corrected pinned EIP revisions (`EIP-8141/7851@2a8d5a46622e01fe04eb602965c33fdd1cc6d57f`, `EIP-8151@aa898f9d7fb96663cb153d90f97319749a0bffa0`) and listed all explicit IoTeX divergences from `hegota-devnet-0` (`ecrecover` 2,800+3,000+100, `limits.state == 0`, no `0x81a3`, `EIP-7825` scoped to `Type 0x06`); removed consensus staking/candidate lock guard (replaced with O(1) target checks requiring deployed code + wallet-side warnings to prevent third-party migration griefing); restricted `64` gas/B floor strictly to `0x81a1` and canonical `PQProofVerifierAdapter`; deferred the native staking/candidate frame channel (`GuardedBucketOp`/`GuardedCandidateOp`) to a later fork; specified target-less `initializeSingleAndLock`/`initializeHybridAndLock` (always `SELF`) plus `lock()`; allowed native `Transfer` direct balance credit to `0xef0101` accounts from `Atlantic`; required `payer` + per-frame `frameReceipts` on `Type 0x06` receipts; cleaned up EIP-8298 leftovers, vouching policy, Stage 2/3 `0x81a1` rules, oracle deployed-code requirements, recommended custom-account interface, and `IIP-67` atomic-batch rejection for `revealBreak`.

* **2026-12-22 (Rev 15):** Addressed all technical review items and named Stage 1 hardfork **`Atlantic`** (`AtlanticBlockHeight < PQLegacyRestrictHeight < PQSunsetHeight`): pinned `ethereum/go-ethereum#36378` (`hegota-devnet-0@189a6185d`) and `ethereum/EIPs@1465ee1f` as the `Atlantic` development baseline with post-activation immutability rule; corrected vouching attribution to `EIP-8565` and disclosed permanent `ecrecover` retirement on `IoTeXPQAccount`; added IoTeX-specific `Type 0x06` mempool policy (`ExecuteFramePrefix`, `5M` prefix cap, `res.Payer` reservation, canonical outer envelope, per-head revalidation), split floor pricing (`64` gas/B `PROOF` vs `250` gas/B non-`PROOF`), fee/failure/nonce/fee-sink rules, native staking/candidate/reward `SET_DELEGATE` safety guard, mandatory `AtomicBatchFlag` for default-code EOA upgrades, non-circular `CREATE2` factory init, `48 KiB` per-operation size table and rotatable scheme allowlist, fixed `0x64000c` `isAlgorithmDisabled` oracle + permanent key-loss semantics, 2/3-slot storage bound, mandatory pairing + `3,000`-gas `ecrecover` Mainnet usage surveys, and sister-IIP consistency updates (`IIP-63`/`65`/`66`/`67`).
* **2026-12-20 (Rev 14):** Aligned `IIP-64`'s transaction envelope and same-`0x` EOA upgrade architecture with **Ethereum Hegotá (`EIP-8081`)**—replacing Rev 13's proprietary `Type 0x05` transaction format and singleton `PQKeyRegistry (0x640001)` with **`EIP-8141` Frame Transactions (`Type 0x06`, `PROOF`/`VERIFY`/`SENDER` frames)**, Ethereum's pinned Hegotá permanent EOA ECDSA-retirement mechanism (`EIP-8298` `SETCODEFROM` or `EIP-7851` `0xef0101` per final Hegotá freeze), **`EIP-8151` Account-Code Restricted `ecRecover`** (empty returndata with `success = 1` plus `EIP-1153` transient-storage vouching), **`EIP-8163` (`EXTENSION` opcode)**, and a canonical reference **`IoTeXPQAccount`** smart-account contract calling IoTeX's already-merged native **`0x64000B` (v`0x02`) `PQVerifier` precompile** (`iotex-core#5111`). Added strict owner-authorized initialization rules, authoritative fork-status anchor recovery transport, `96 KiB` outer `Type 0x06` sponsor headroom covering 3-signature `IIP-66` ops, unified pairing-retirement deadline (`≤ PQAccountHeight`), and honest wallet-readiness framing.
* **2026-12-16 (Rev 13):** Slimmed strictly to the **PQAI Accounts** pillar aligned with `IIP-63` Rev 2; standardized `0x64000B` to context-bearing version `0x02`; removed Mainnet experimental-registry/sandbox-VM dependencies; deferred untouched cold-wallet rescue to a standalone future IIP; unified all block-time calculations to `2.5 seconds`.
* **2026-05-14 – 2026-12-04 (Revs 1–12):** Earlier monolithic umbrella drafts predating the `IIP-63` Charter split across `IIP-64`–`IIP-67`; superseded in full.

---

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
