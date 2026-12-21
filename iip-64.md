```
IIP: 64
Title: PQAI Accounts — Post-Quantum Account Authentication and Legacy Signature Retirement
Author: Xinxin Fan (@cryptoxfan), Raullen Chai (@raullenchai)
Discussions-to: https://community.iotex.io/c/governance-proposals
Status: Draft
Type: Standards Track
Category: Core
Created: 2026-05-14
Updated: 2026-12-20
Requires: 60, 61
Related: 63, 65, 66, 67
Replaces: N/A
```

## Simple Summary

`IIP-64` upgrades IoTeX user, contract-admin, and hardware/application accounts to post-quantum (PQ) cryptography while letting existing users keep their `0x` addresses **and aligning IoTeX's transaction and account-upgrade shell with Ethereum's Hegotá (`EIP-8081`) architecture**.

Instead of inventing a proprietary IoTeX-only transaction envelope, `IIP-64` adopts Ethereum's **`EIP-8141` Frame Transactions (`Type 0x06`)**, Ethereum's Hegotá permanent EOA ECDSA-retirement mechanism (tracking the final frozen Hegotá choice between `EIP-8298` `SETCODEFROM` and `EIP-7851` `SETSELFDELEGATE`), **`EIP-8151` Account-Code Restricted `ecRecover`**, and **`EIP-8163` (`EXTENSION` opcode reservation)**—and pairs that standard EVM execution shell with IoTeX's native, high-speed **`PQVerifier` precompile (`0x64000B`, version `0x02`)** for NIST `ML-DSA` (FIPS 204) and `SLH-DSA` (FIPS 205).

Existing EOAs upgrade in place by installing an audited reference PQ smart-account implementation (`IoTeXPQAccount`) and permanently retiring legacy ECDSA origination at the same `0x` address. Keeping the outer transaction envelope byte-for-byte compatible with Ethereum Hegotá positions IoTeX for direct integration with Ethereum-ecosystem wallets and hardware signers (such as MetaMask, Ledger, Trezor, Rabby, Safe, and ioPay) as they roll out Hegotá `EIP-8141` and PQ signing support, while on-chain verification calls `0x64000B` directly for fast, low-gas NIST PQ verification. `IIP-64` also retires quantum-vulnerable pairing precompiles (`KZG`, `BN254`, `BLS12-381`) and defines a governance-gated, staged retirement of legacy ECDSA transactions, while deferring any untouched cold-wallet rescue mechanism to a standalone future IIP.

## Abstract

This proposal specifies the **PQAI Accounts** pillar of IoTeX's Post-Quantum & Post-AI Security Charter (`IIP-63`). It defines four normative account-layer components on IoTeX Mainnet:

1. **Unified PQ Verification Precompile (`0x64000B`, version `0x02`):** A context-bearing, fail-closed native verification precompile supporting NIST-standardized `ML-DSA` (FIPS 204) and `SLH-DSA` (FIPS 205) under a shared `uint16` Mainnet algorithm namespace, added or retired exclusively through audited governance hard forks.
2. **Ethereum Hegotá Execution Shell (`EIP-8141`, permanent EOA ECDSA-retirement via frozen Hegotá `EIP-8298` or `EIP-7851`, `EIP-8151`, `EIP-8163`):** Byte-for-byte adoption of Ethereum's native account-abstraction frame transaction format (`Type 0x06` with `PROOF` / `VERIFY` / `SENDER` frames), irreversible EOA ECDSA-origination retirement, precompile-level `ecRecover` (`0x01`) empty-output restriction with transient-storage vouching, and `EXTENSION` (`0xae`) opcode reservation—pinned explicitly to a frozen Hegotá EIP revision set and upstream `go-ethereum` release prior to activation.
3. **Canonical Reference PQ Account Contract (`IoTeXPQAccount`):** An audited, non-upgradeable smart-account implementation usable both by upgraded same-`0x` EOAs and by newly created native PQ contract accounts (`CREATE2`). It verifies `EIP-8141` `PROOF`-frame signatures and `ERC-1271` signatures via `0x64000B`, supports single-scheme keys and immutable 2-of-2 cross-family (`ML-DSA` AND `SLH-DSA`) hybrid bundles, enforces strict owner-authorized initialization, and supports in-place PQ key/algorithm rotation plus sponsorable hard-fork anchor recovery.
4. **Pairing Precompile Retirement & Staged ECDSA Sunset:** Consensus retirement of quantum-vulnerable pairing precompiles (`EIP-4844` `0x03`/`0x0a` KZG, `BN254` `0x06..0x08`, and `BLS12-381` `0x0b..0x11`) at or before `PQAccountHeight`, and governance-gated staged retirement of legacy ECDSA transactions.

Architectural charter rules reside in `IIP-63`, staking Asset Shelter in `IIP-65`, pure-hash Roll-DPoS consensus in `IIP-66`, and experimental verifier testing on `BunkerNet` in `IIP-67`.

---

## 1. Motivation and Scope

### 1.1 Why Hegotá Alignment + Native `0x64000B`

IoTeX Externally Owned Accounts (EOAs) currently derive 20-byte `0x` addresses from `Keccak-256(pk_secp256k1)[12:32]` and authenticate transactions with ECDSA over `secp256k1`. Upgrading accounts to post-quantum security requires more than a sound chain protocol—it requires real wallet, hardware signer, custodian, and dApp adoption.

A proprietary L1-only PQ transaction format creates permanent ecosystem fragmentation: every wallet, hardware signer, block explorer, and SDK would have to maintain custom IoTeX-only transaction codecs and signing flows. Conversely, Ethereum's **Hegotá (`EIP-8081`)** upgrade establishes the shared EVM native account-abstraction envelope (`EIP-8141` Frame Transactions) and `ecRecover` / EOA-retirement primitives, but does not yet bundle a native NIST `ML-DSA` / `SLH-DSA` verification precompile.

`IIP-64` combines both strengths:
* **Outer shell = Ethereum Hegotá:** Byte-exact transaction format (`Type 0x06`), permanent EOA ECDSA-retirement semantics, and `EIP-8151` `ecRecover` protection so Ethereum-ecosystem tooling and wallets can target IoTeX through standard Hegotá interfaces as their PQ signing and firmware support matures.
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
| **IIP-64 (this spec)** | `0x64000B` (v`0x02`) precompile, Hegotá execution shell (`EIP-8141`, frozen Hegotá EOA ECDSA-retirement, `EIP-8151`, `EIP-8163`), `IoTeXPQAccount` reference contract, pairing precompile retirement, and account-layer ECDSA sunset. | Authoritative specification for all EVM account PQ verification and Hegotá account migration. |
| **[IIP-65](./iip-65.md)** | Voluntary pure-hash **Asset Shelter** (`SLH-DSA-SHA2-192s`) for staked IOTX buckets. | Standalone on Mainnet; `IIP-64` enables `EIP-8141` (`Type 0x06`) as a PQ-authenticated outer sponsor envelope for `IIP-65` operations and provides `0x64000B` (v`0x02`) for EVM consumers. |
| **[IIP-66](./iip-66.md)** | Pure-hash Roll-DPoS consensus (`SLH-DSA-SHA2-192s` cold roots + volatile `XMSS-SHA2_16_192` endorsements + hourly checkpoints) and hybrid PQ P2P transport. | Independent of `IIP-64`; `IIP-64` enables `EIP-8141` (`Type 0x06`) outer sponsor transport for `IIP-66` `GuardedCandidateOp` payloads. |
| **[IIP-67](./iip-67.md)** | Independent experimental **BunkerNet** testnet (`EVM ChainID = 4691` / `Native = 3`), sandboxed verifier trials, and open cryptanalytic bounties. | Zero runtime dependency on Mainnet; `BunkerNet` arena IDs (`0x8000..0xFFFF`) are **permanently rejected** on Mainnet. |

### 1.4 Conventions

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in RFC 2119. All multi-byte integers in binary frames and transcripts are big-endian (`uint16_be`, `uint32_be`, `uint64_be`).

---

## 2. Cryptographic Algorithms and Mainnet Namespace

### 2.1 Security Targets and Multi-Assumption Policy

NIST Security Categories compare attack costs against reference symmetric constructions (Category 1 ≈ AES-128, Category 2 ≈ SHA-256 collision, Category 3 ≈ AES-192, Category 5 ≈ AES-256) rather than asserting a single universal quantum bit-security number. Under `IIP-63` Laws II and III:

* **User account default:** Everyday accounts **MUST** default to **NIST Category 3** (`ML-DSA-65`, `0x0002`, or co-primary hash-based `SLH-DSA-SHA2-192s`, `0x0012`). Category 2 (`ML-DSA-44`, `0x0001`) and Category 1 (`SLH-DSA-SHA2-128s/f`, `0x0010`/`0x0011`) **MAY** be used only for explicitly bounded, short-lived, or low-value contexts and **MUST** be surfaced with their lower NIST Category in wallet metadata.
* **Co-primary hash-based option:** `SLH-DSA-SHA2-192s` (`0x0012`) and `SLH-DSA-SHA2-256s` (`0x0014`) are first-class account options so any user, custodian, or hardware credential can avoid lattice assumptions entirely without waiting for a protocol change.
* **Mandatory 2-of-2 cross-family hybrid for high-value admin roles:** Protocol-treasury, bridge, upgrade-proxy, and other designated high-value smart-contract admin accounts **MUST** configure a 2-of-2 cross-family hybrid bundle pairing a lattice key (`ML-DSA-87`, `0x0003`, Category 5; or `ML-DSA-65`, `0x0002`, Category 3) **AND** a hash-based anchor key (`SLH-DSA-SHA2-192s`, `0x0012`, or `SLH-DSA-SHA2-256s`, `0x0014`), locking the immutable `isHybridRequired` bit in `IoTeXPQAccount` (`§5.1`). Both signatures **MUST** verify on every ordinary transaction; a missing or failing component **MUST NEVER** silently relax `AND` to `OR`.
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

> **Anchor eligibility rule:** Only `SLH-DSA-SHA2-192s` (`0x0012`) and `SLH-DSA-SHA2-256s` (`0x0014`) qualify as **Core Hash Anchors** for mandatory 2-of-2 hybrid bundles (plus `0x0022`/`0x0024` only if explicitly activated by a future hard fork). Category 1 schemes (`0x0010`/`0x0011`) **MUST NOT** serve as anchors.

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

Consensus-critical verification in `iotex-core` (`pkg/pqcrypto`, merged in `iotex-core#5108` and `iotex-core#5111`) **MUST** use audited, deterministic, CGO-free pure-Go implementations conformance-tested against NIST ACVP vectors to eliminate C memory-safety bugs and cross-platform CGO nondeterminism.

---

## 4. Ethereum Hegotá Execution Shell (`EIP-8141`, EOA ECDSA-Retirement, `EIP-8151`, `EIP-8163`)

Rather than introducing a custom IoTeX-only transaction format or singleton protocol registry, `IIP-64` aligns IoTeX's execution-layer account shell with Ethereum's **Hegotá (`EIP-8081`)** upgrade family.

> **Upstream Hegotá status and explicit revision pinning (normative):** As of `2026-12-20`, Ethereum's live `EIP-8081` specification lists **`EIP-8141`** as *Scheduled for Inclusion (SFI)*; **`EIP-8151`**, **`EIP-8163`**, and **`EIP-8298`** (`SETCODEFROM`) as *Considered for Inclusion (CFI)*; and **`EIP-7851`** (`Code-Controlled EOA Delegation`, still referenced in `EIP-8141`'s `requires`) as *Declined for Inclusion (DFI)* pending Ethereum's Hegotá spec freeze. Prior to Canary Testnet (`4690`) and Mainnet (`4689`) activation, `IIP-64` **MUST** pin an explicit, mutually compatible EIP revision set (commit hashes and `execution-spec-tests` release) matching Ethereum's frozen Hegotá specification and upstream `go-ethereum` release—specifically adopting whichever permanent EOA ECDSA-retirement mechanism Ethereum freezes (`EIP-8298` `SETCODEFROM` or `EIP-7851` `0xef0101` / `SETSELFDELEGATE`). No unpinned wire divergence is permitted.

### 4.1 `EIP-8141`: Frame Transactions (`Type 0x06`)

`EIP-8141` defines EIP-2718 transaction type **`0x06`** (Frame Transactions), decoupling transaction authentication and gas payment from `secp256k1` ECDSA:

* **Multi-frame structure (`PROOF`, `VERIFY`, `SENDER`):** A `Type 0x06` transaction carries an ordered list of frames (up to `MAX_FRAMES = 64`), with payload `[chain_id, nonce_keys, nonce, sender, frames, fees, blob_versioned_hashes]` (note: `blob_versioned_hashes` MUST be empty on IoTeX because `EIP-4844` blobs are retired at or before `PQAccountHeight`).
* **Non-circular PQ verification via `PROOF` frames, `PQProofVerifierAdapter`, and `HASCLAIM`:** Under live `hegota-devnet-0` `EIP-8141`, every `PROOF` frame precedes all other frames and encodes `data = claim || proof`, where `claim = key(32B) || msg(32B)` (`64` bytes fixed). The transaction's canonical `sig_hash` commits to `chain_id`, `sender`, non-`PROOF` frames, and each `PROOF` frame's `claim` and proof length (excluding only the `proof` bytes themselves so signatures are non-circular); an all-zero 32-byte `msg` resolves automatically to `sig_hash`. Because `EIP-8141`'s pure context forbids targeting a precompile directly as a `PROOF` frame target—while permitting a deployed contract verifier to `STATICCALL` stateless precompiles—`IIP-64` deploys a minimal, non-upgradeable pure-context contract **`PQProofVerifierAdapter`** at a deterministic `CREATE2` address:
  1. `claim` carries `key = keyHash(algID, pk) = Keccak256(uint16_be(algID) || keccak256(pk))` (32 bytes, non-zero) and `msg = bytes32(0)` (32 bytes, resolved by `EIP-8141` to `sig_hash`, which already binds `chain_id` and `sender`).
  2. `proof` carries `uint16_be(algID) || uint16_be(pkLen) || pk || uint32_be(sigLen) || sig`.
  3. `PQProofVerifierAdapter` checks `key != 0`, verifies exact calldata length and `keyHash(algID, pk) == key`, and `STATICCALL`s **`0x64000B`** (v`0x02`) with `ctx = "IoTeX-PQ-FrameTx-v1"` and `msg = resolved_msg` (`sig_hash`), succeeding iff `0x64000B` returns `0x00...01` and reverting otherwise.
  4. In the subsequent `VERIFY` frame, `IoTeXPQAccount` does **not** read `PROOF` bytes; it reads `sig_hash = TXPARAM(0x08)`, queries `HASCLAIM(PQProofVerifierAdapter, storedPrimaryKeyHash, sig_hash)` (and `HASCLAIM` for `storedSecondaryKeyHash` for 2-of-2 hybrid accounts), and invokes `APPROVE`.
* **Native gas sponsorship / paymasters:** Any paymaster contract—or any PQ-authenticated sponsor account—can approve gas payment for a transaction in a dedicated `VERIFY` frame, enabling gasless migration and sponsored `IIP-65` / `IIP-66` operations without wrapping transactions in an ECDSA outer envelope.
* **Post-break sponsor transport for `IIP-65` and `IIP-66`:** `iotex-core` **MUST** accept `EIP-8141` (`Type 0x06`) as a valid PQ-authenticated outer sponsor envelope carrying `IIP-65` Asset Shelter actions (`GuardedBucketOp`) and `IIP-66` validator operations (`GuardedCandidateOp`), with a **`98,304`-byte (`96 KiB`)** outer `Type 0x06` envelope cap and a **`65,536`-byte (`64 KiB`)** inner frame-data cap for calls targeting the native staking/candidate system precompile (`§8.2`).

### 4.2 Permanent Same-`0x` EOA ECDSA Retirement (Pinned Hegotá Mechanism)

Under `EIP-7702` (`SetCodeTxType = 0x04`, live on IoTeX since `IIP-60`), an EOA delegates to a smart-account contract by installing the 23-byte designator `0xef0100 || target` in its code slot. However, `0xef0100` alone is **not** quantum-safe: anyone who recovers the EOA's `secp256k1` private key can still submit a new `0x04` authorization to overwrite the delegation or send legacy ECDSA transactions directly.

`IIP-64` adopts Ethereum's final frozen Hegotá mechanism for permanently retiring EOA ECDSA authority at the same `0x` address:

* **Option A — `EIP-8298` (`SETCODEFROM`, currently CFI in `EIP-8081`):** An EOA bootstraps via `EIP-7702` (`0xef0100 || bootstrapper`) and executes `SETCODEFROM` to copy a minimal, audited PQ proxy / `IoTeXPQAccount` bytecode hash directly into the EOA's account `codeHash`. Once written, the account holds regular deployed contract code (no longer an `0xef0100` designator), so **`EIP-3607` permanently rejects legacy ECDSA outer transactions**, `EIP-7702` rejects all future `0x04` re-delegations, and `EIP-8151` restricts `ecRecover` (`0x01`) for that address.
* **Option B — `EIP-7851` (`SETSELFDELEGATE` / `0xef0101`, referenced by `EIP-8141`):** If restored/retained in the pinned Hegotá revision, delegated code calls `SETSELFDELEGATE` (`0xA7`) to atomically flip the account's prefix from `0xef0100` to `0xef0101 || target`, permanently disabling legacy ECDSA outer transactions and `0x04` re-delegation while preserving code-controlled delegate updates.

In **either** frozen mechanism (referred to below as **`PQ_LOCKED_EOA`**), once locked:
1. Legacy ECDSA outer transactions (`0x00`, `0x01`, `0x02`, `0x04`, and IoTeX native ECDSA actions) from that `0x` address are permanently rejected by consensus.
2. New `EIP-7702` (`0x04`) authorization tuples signed by the old ECDSA key targeting that `0x` address are permanently rejected without mutating code or nonce.
3. Protocol-native inner ECDSA signatures attributed to that `0x` address (such as legacy staking consignment signatures) are rejected by consensus.
4. Future PQ key and algorithm rotations remain entirely under the account's PQ-authenticated code control (`§5.1`).

### 4.3 `EIP-8151`: Account-Code Restricted `ecRecover`

To stop third-party smart contracts (such as `EIP-2612` `permit` ERC-20 tokens, meta-transaction relayers, and DEX orderbooks) from continuing to accept a retired ECDSA key after an EOA migrates, `IIP-64` adopts **`EIP-8151`** byte-for-byte at `PQAccountHeight`:

* **Exact return semantics:** After ECDSA recovery succeeds on `ecRecover` (`0x01`), the precompile checks the recovered address's raw stored account code (charging the pinned `EIP-8151` account-access and code-query gas).
  * If raw code is **empty** or **exactly an `EIP-7702` delegation indicator (`len == 23 && code[0:3] == 0xef0100`)**, `ecRecover` returns the recovered address left-padded to 32 bytes.
  * Otherwise (i.e., any `PQ_LOCKED_EOA` or `NATIVE_PQ_CONTRACT`), `ecRecover` returns the recovered address **only if** the recovered account explicitly vouched for that exact `(hash, v, r, s)` call in its own `EIP-1153` transient storage per `EIP-8151`'s *Vouched Signatures* rule.
  * Otherwise, `ecRecover` returns **empty returndata (`0` bytes) with `success = 1`**—matching `ecRecover`'s existing invalid-signature convention (and NOT a 32-byte zero word).
* **Honest boundary disclosure:** `EIP-8151` closes on-chain `ecRecover` (`0x01`) bypasses for `PQ_LOCKED_EOA` and contract accounts, but does **not** protect accounts remaining on mutable `0xef0100` delegation, nor contracts that perform pure-Solidity `secp256k1` verification without calling `0x01`, nor off-chain signature systems. Wallets **MUST** still prompt users to complete `PQ_LOCKED_EOA` migration and audit legacy token approvals.

### 4.4 `EIP-8163`: Reserved `EXTENSION` Opcode (`0xae`)

`IIP-64` reserves opcode `0xae` per `EIP-8163` at `PQAccountHeight` to maintain strict bytecode and EVM compatibility with Ethereum Hegotá and subsequent upstream EVM upgrades.

### 4.5 Account Lifecycle × Fork Stage Acceptance Matrix

Three account-layer fork heights govern Mainnet progression (`§6.1`):
* **Stage 1 (`PQAccountHeight`):** Activates `0x64000B` (v`0x02`), the pinned Hegotá EL revision set (`EIP-8141`, frozen EOA ECDSA-retirement, `EIP-8151`, `EIP-8163`), `IoTeXPQAccount` deployment, protocol-native inner-ECDSA closure for `PQ_LOCKED_EOA` / contract accounts, and consensus retirement of quantum-vulnerable pairing precompiles (`§6.2`).
* **Stage 2 (`PQLegacyRestrictHeight`):** Governance-gated restriction phase encouraging remaining `0xef0100` / legacy accounts to lock into `PQ_LOCKED_EOA` or `NATIVE_PQ_CONTRACT`.
* **Stage 3 (`PQSunsetHeight`):** Separate governance-gated fork disabling legacy ECDSA outer transactions and ECDSA `0x04` authorization tuples network-wide.

| Account State | Raw Account Code | Stage 1 (`≥ PQAccountHeight`) | Stage 2 (`≥ PQLegacyRestrictHeight`) | Stage 3 (`≥ PQSunsetHeight`) |
| :--- | :--- | :--- | :--- | :--- |
| **`LEGACY_EOA`** | Empty (`0x`) | Legacy ECDSA txs & `0x04` upgrade accepted. | Legacy ECDSA accepted with wallet/RPC migration warnings. | **Legacy ECDSA & `0x04` rejected** *(unless a separate future recovery IIP applies; §7)*. |
| **`DELEGATED_7702`** (Transitional) | `0xef0100 \|\| target` | Legacy ECDSA, `0x04`, and `Type 0x06` (`EIP-8141`) accepted. *Not yet quantum-safe until locked to `PQ_LOCKED_EOA`.* | Legacy ECDSA & `0x04` restricted per governance schedule; wallets prompt one-click lock to `PQ_LOCKED_EOA`. | **Legacy ECDSA & `0x04` rejected;** any remaining `0xef0100` designator suppressed at EVM dispatch without lazy trie mutation. |
| **`PQ_LOCKED_EOA`** (Migrated same-`0x`) | Deployed code (`EIP-8298`) or `0xef0101 \|\| target` (`EIP-7851`) | **Legacy ECDSA & `0x04` permanently rejected; `ecRecover` returns empty output unless vouched.** Only `Type 0x06` (`EIP-8141`) authorized by PQ account code accepted. | **Identical to Stage 1.** | **Identical to Stage 1.** |
| **`NATIVE_PQ_CONTRACT`** (Fresh PQ account) | Deployed contract bytecode | **No ECDSA key ever existed.** `Type 0x06` (`EIP-8141`) authorized by PQ account code accepted; `ecRecover` returns empty output unless vouched. | **Identical to Stage 1.** | **Identical to Stage 1.** |

---

## 5. Canonical Reference PQ Account Contract (`IoTeXPQAccount`)

To give wallets, custodians, and developers a single audited, gas-efficient smart-account standard on day one—without locking IoTeX into a single hardcoded account design—`IIP-64` defines a non-upgradeable reference implementation **`IoTeXPQAccount`** deployed at a deterministic `CREATE2` address. Any user may upgrade an EOA to `IoTeXPQAccount` (`PQ_LOCKED_EOA`) or deploy a fresh `CREATE2` `NATIVE_PQ_CONTRACT` instance, while advanced teams remain free to deploy custom `EIP-8141` accounts that also call `0x64000B`.

### 5.1 Core Capabilities, Initialization Authorization, and Invariants

`IoTeXPQAccount` stores each account's PQ key configuration in an ERC-7201 namespaced storage slot (preventing storage collisions for upgraded EOAs):

* **Strict owner-authorized initialization (normative):**
  1. `initializeAndLock(...)` **MUST REVERT** if the account is already initialized (`primaryAlgID != 0`).
  2. **Authorization precondition:** For an EOA upgrading in place via `EIP-7702`, `initializeAndLock(...)` **MUST** require either `msg.sender == address(this)` (executed atomically inside the EOA's own self-call upgrade transaction) **OR** a valid owner ECDSA authorization bound to `(block.chainid, address(this), bundleHash, lockHybridPolicy, deadlineBlock)` verified before locking; a third-party frontrunner holding only a PQ key Proof-of-Possession **MUST NOT** be able to hijack an uninitialized delegated EOA. For a fresh `NATIVE_PQ_CONTRACT`, initialization runs atomically inside the `CREATE2` deployment constructor / factory initcode bound to the deterministic salt `keccak256(bundleHash, lockHybridPolicy, userSalt)`.
  3. **Failure semantics and `EIP-7702` persistence:** `initializeAndLock(...)` **MUST** verify successor-key Proof-of-Possession via `0x64000B` **before** writing storage or invoking the account-locking instruction (`SETCODEFROM` / `SETSELFDELEGATE`), reverting the execution frame on any failure so an EOA is never locked without valid initialized keys. Note that under `EIP-7702`, authorization-list delegation (`0xef0100 || target`) and its authority nonce increment are applied prior to execution and **are not rolled back** if execution reverts; on revert, the EOA safely remains in an uninitialized `0xef0100` state (still protected against third-party front-running by precondition (2) above), and the owner may either retry `initializeAndLock(...)` or clear the delegation via a new `0x04` authorization.
* **Single-scheme or 2-of-2 cross-family hybrid configuration:** Stores `(primaryAlgID, primaryKeyHash, secondaryAlgID, secondaryKeyHash, isHybridRequired, keyNonce)` where `keyHash(algID, pk) = Keccak256(uint16_be(algID) || keccak256(pk))`. Storing 32-byte `keyHash` values keeps storage minimal and matches `PQProofVerifierAdapter`'s 32-byte `PROOF`-frame `key` directly (`§4.1`), so `VERIFY` frames validate signatures solely via `HASCLAIM` without reading `PROOF` frame data.
* **Monotonic hybrid lock (`isHybridRequired`):** High-value admin, treasury, and bridge accounts set `isHybridRequired = true` with a lattice primary (`ML-DSA-65`/`87`) and a Core Hash Anchor secondary (`SLH-DSA-SHA2-192s`/`256s`). Once set, `isHybridRequired` can **never** be cleared, and both signatures **MUST** verify via `0x64000B` on every ordinary validation.
* **In-place PQ key & algorithm rotation:** Provides `rotateKey(...)`, `upgradeToHybridBundle(...)`, and `rotateHybridBundle(...)` authenticated exclusively by the current PQ key(s) via `0x64000B` plus successor PoP, monotonically incrementing `keyNonce`.
* **Standard EVM interfaces:** Implements `EIP-8141` validation (`APPROVE` over `PROOF`-frame signatures), `ERC-1271` (`isValidSignature`), and `ERC-165` / token receiver hooks (`ERC-721`, `ERC-1155`).

### 5.2 Domain-Separated Signing Transcripts

Every `IoTeXPQAccount` verification call to `0x64000B` (version `0x02`) supplies an explicit ASCII FIPS `ctx` string and a 32-byte `Keccak-256` digest bound to `block.chainid` and `address(this)`:

| Operation | FIPS `ctx` String | 32-Byte `msg` Digest Formula (`Keccak-256`) |
| :--- | :--- | :--- |
| **`EIP-8141` Frame Validation (`PQProofVerifierAdapter`)** | `"IoTeX-PQ-FrameTx-v1"` | `sig_hash_32` *(32-byte `EIP-8141` canonical transaction signature hash resolved from `msg = bytes32(0)` in the `PROOF` frame; already binds `chain_id`, `sender`, non-`PROOF` frames, and `PROOF` claims/lengths)* |
| **Initial Key Binding & Lock** | `"IoTeX-PQ-Init-v1"` | `Keccak256(bytes("IoTeX-PQ-Init-v1") \|\| uint64_be(block.chainid) \|\| address(this) \|\| bundleHash \|\| uint8(lockHybridPolicy) \|\| uint64_be(keyNonce) \|\| uint64_be(deadlineBlock))` |
| **PQ Key / Algorithm Rotation** | `"IoTeX-PQ-Rotate-v1"` | `Keccak256(bytes("IoTeX-PQ-Rotate-v1") \|\| uint64_be(block.chainid) \|\| address(this) \|\| currentBundleHash \|\| newBundleHash \|\| uint8(lockHybridPolicy) \|\| uint64_be(keyNonce) \|\| uint64_be(deadlineBlock))` |
| **Hard-Fork Anchor Recovery** | `"IoTeX-PQ-Recover-v1"` | `Keccak256(bytes("IoTeX-PQ-Recover-v1") \|\| uint64_be(block.chainid) \|\| address(this) \|\| currentBundleHash \|\| newBundleHash \|\| uint64_be(keyNonce) \|\| uint64_be(deadlineBlock))` |
| **`ERC-1271` Contract Signature** | `"IoTeX-PQ-ERC1271-v1"` | `Keccak256(bytes("IoTeX-PQ-ERC1271-v1") \|\| uint64_be(block.chainid) \|\| address(this) \|\| appHash)` |

where `bundleHash = Keccak256(uint16_be(id1) || keccak256(pk1) || uint16_be(id2) || keccak256(pk2))` (with `id2 = 0x0000`, `pk2 = ""` for single-scheme accounts).

### 5.3 Hard-Fork-Disabled Companion Anchor Recovery

Because `0x64000B` fails closed identically on malformed input, insufficient gas, and disabled algorithms (`§3.3`), `IoTeXPQAccount` **MUST NOT** infer algorithm retirement by probing `0x64000B`. Instead:

1. **Authoritative protocol status source:** Any future Mainnet lattice-retirement hard fork that disables a non-anchor lattice `algID` **MUST** expose an explicit, deterministic protocol-maintained `isAlgorithmDisabled(uint16 algID) -> bool` status view (either via a dedicated read-only system contract/precompile activated at that fork height, or via a fork-pinned status bitmap). Until such a hard fork activates, `isAlgorithmDisabled` is `false` for all active Mainnet `algID`s and `recoverDisabledLattice(...)` **MUST REVERT**.
2. **Non-deadlocking transport & one-way anchor authorization:** Because an affected 2-of-2 hybrid account's normal `EIP-8141` `VERIFY` frame requires both keys and therefore fails closed once the lattice leg is disabled, `recoverDisabledLattice(...)` **MUST** be callable by any external sponsor or paymaster transaction (`msg.sender` unrestricted), authenticated strictly by:
   * Protocol confirmation that `isAlgorithmDisabled(primaryAlgID) == true` AND `secondaryAlgID` is an active Core Hash Anchor (`0x0012` or `0x0014`);
   * A valid signature from the surviving Core Hash Anchor over `IoTeX-PQ-Recover-v1` (binding `currentBundleHash`, `newBundleHash`, `keyNonce`, and `deadlineBlock`);
   * A valid Proof-of-Possession from the new active primary key over `IoTeX-PQ-Recover-v1`;
   * Preservation of the surviving Core Hash Anchor unchanged (`newSecondaryAlgID == secondaryAlgID && newSecondaryKeyHash == secondaryKeyHash`) and monotonic `keyNonce += 1`.
3. **Strict limits:** A lattice key **MUST NEVER** unilaterally remove or replace a Core Hash Anchor, and `recoverDisabledLattice(...)` authorizes key rotation only—never spending or arbitrary calls. If no surviving active anchor exists, affected operations fail closed until a separately governed hard-fork recovery rule is enacted (`IIP-63` Law II: safety over liveness).

---

## 6. Account-Layer Lifecycle, Pairing Precompile Retirement, and Staged ECDSA Sunset

### 6.1 Three Account-Layer Activation Stages

Per `IIP-63`, calendar targets are informative planning goals, not binding consensus schedules. No Mainnet fork activates until Ethereum Hegotá spec freeze, external security audits, deterministic replay tests, and Canary Testnet (`4690`) soak complete.

| Stage | Fork Height Gate | Capabilities Activated | Mandatory Readiness Gates |
| :--- | :--- | :--- | :--- |
| **Stage 1: Hegotá PQ Accounts & Pairing Sunset** | `PQAccountHeight` | Activates `0x64000B` (v`0x02`), pinned Hegotá EL (`EIP-8141` `Type 0x06`, frozen EOA ECDSA-retirement, `EIP-8151`, `EIP-8163`), `IoTeXPQAccount` deployment, protocol-native inner-ECDSA closure for `PQ_LOCKED_EOA` / contract accounts, and consensus retirement of quantum-vulnerable pairing precompiles (`0x03`/`0x0a` KZG, `BN254` `0x06..0x08`, `BLS12-381` `0x0b..0x11`; may also activate earlier at `PQPairingSunsetHeight <= PQAccountHeight`). | Frozen Ethereum Hegotá EIP revision set & upstream `go-ethereum` parity; published third-party audit of `pkg/pqcrypto`, `0x64000B`, Hegotá EL integration, and `IoTeXPQAccount`; conformance vector pass (`§10.2`); Canary Testnet soak; `ioPay` and target Hegotá wallet/SDK integration readiness. |
| **Stage 2: Legacy Transition & Restriction** | `PQLegacyRestrictHeight` | Restricts mutable `0xef0100` delegations and applies governance-approved legacy ECDSA transition controls; publishes on-chain census of remaining exposed ECDSA value and active `ecrecover` consumers. | Separate governance approval; verified exchange, custodian, and major wallet Hegotá `EIP-8141` + `PQ_LOCKED_EOA` support. |
| **Stage 3: Network-Wide Legacy ECDSA Sunset** | `PQSunsetHeight` | Disables all legacy ECDSA outer transactions and ECDSA `0x04` authorization tuples network-wide; suppresses any remaining `0xef0100` designators at dispatch without lazy trie mutation; initiates final `ecRecover` (`0x01`) deprecation window. | Explicit community governance vote deciding dormant/unmigrated account policy (and, if desired, ratifying a standalone recovery IIP per `§7`); Canary Testnet rehearsal. |

### 6.2 Consensus Retirement of Quantum-Vulnerable Pairing Precompiles and `ecRecover`

Consistent with `IIP-63` Law II, all quantum-vulnerable pairing and polynomial-commitment precompiles retire at or before **`PQAccountHeight`** (a single normative deadline; governance may optionally activate the already-merged retirement gates earlier at a dedicated `PQPairingSunsetHeight <= PQAccountHeight` following an on-chain usage census):

* **`EIP-4844` Blob Txs (`0x03`) & KZG Point Evaluation (`0x0a`):** Merged behind `ToBeEnabled` in `iotex-core#5090`. Deactivates at or before `PQAccountHeight`.
* **Elliptic-curve pairing precompiles (`BN254` `0x06..0x08` and `BLS12-381` `0x0b..0x11`):** Merged behind `ToBeEnabled` in `iotex-core#5109`. Deactivates at or before `PQAccountHeight`, ensuring new ZK systems on Mainnet use transparent hash-based constructions.
* **`ecRecover` (`0x01`) restriction and deprecation:** `EIP-8151` restricts `ecRecover` (empty output unless empty code, `0xef0100`, or transiently vouched) at `PQAccountHeight`. Complete removal of `0x01` is targeted no later than 2 years after `PQSunsetHeight`.
* **`EIP-7951` (`0x100` `P256VERIFY`) classical boundary:** If `0x100` (`secp256r1`) is enabled for upstream EVM/WebAuthn parity, it is strictly a **classical compatibility precompile**—it **MUST NOT** be assigned a PQ `algID` and grants zero authority over `PQ_LOCKED_EOA` accounts or `IIP-65` Asset Shelters.

### 6.3 Contract Accounts, Multisigs, and Hardware / Application Credentials

* **Contract accounts & multisigs:** A public-good `PQVerifierLib.sol` library wrapping `0x64000B` (v`0x02`) and a reference Safe/multisig PQ module **SHOULD** ship ahead of Stage 1 so contract wallets can adopt `0x64000B` and `ERC-1271` smoothly.
* **Hardware, secure-element, and autonomous application credentials:** Newly provisioned hardware modules, HSMs, and autonomous credentials **SHOULD** deploy directly as `NATIVE_PQ_CONTRACT` accounts (zero ECDSA key material ever generated), using `SLH-DSA-SHA2-192s` (`0x0012`) for low-count root identities and `ML-DSA-65` (`0x0002`) or `SLH-DSA-SHA2-192f` (`0x0013`) for high-frequency operational signing.

---

## 7. Deferred Future Work: Untouched Legacy Account Recovery

IoTeX Mainnet does **not** include an untouched cold-wallet rescue circuit (such as zkSTARK address-binding proofs or timestamped pre-commitment registries) in core `IIP-64`. Users holding unexposed legacy EOAs today can protect their funds by placing staked balances in an `IIP-65` Asset Shelter, moving liquid balances to a fresh `NATIVE_PQ_CONTRACT` account once `PQAccountHeight` activates, or upgrading in place to `PQ_LOCKED_EOA` prior to `T-break`. If a dedicated rescue path for untouched legacy cold wallets is required prior to `PQSunsetHeight` years later, it will be proposed and audited in a standalone recovery IIP.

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

> **IoTeX calldata floor note:** Under IoTeX's post-Pectra `EIP-7623` `FloorDataGas` (`250` gas/non-zero byte), a `16.3 KiB` `SLH-DSA-192s` payload consumes ~`4.1M`–`4.4M` gas unless `EIP-8141`'s dedicated `PROOF_FLOOR_GAS_PER_BYTE` pricing applies specifically to `PROOF` frames upon Hegotá adoption—in both cases remaining well within IoTeX's `25,000,000` Wake block gas limit.

### 8.2 Transaction Size Limits, Sponsor Headroom, and Mempool DoS Mitigations

* **Per-transaction size limits (`98,304 B` outer `Type 0x06` cap / `49,152 B` standard EVM inner frame cap / `65,536 B` staking-system inner frame exception):** At `PQAccountHeight`, `Type 0x06` enforces a **`98,304`-byte (`96 KiB`)** outer serialized envelope cap. Ordinary EVM execution frames retain IoTeX's **`49,152`-byte (`48 KiB`)** inner `data` cap, while `SENDER` execution frames targeting IoTeX's native staking/candidate system precompile (`IIP-65` / `IIP-66 §3.6` ABI dispatch) permit up to **`65,536` bytes (`64 KiB`)** of inner frame `data`. This explicitly accommodates all standard PQ-sponsored operations:
  * **`IIP-65` 2-signature `GuardedBucketOp` (`~32.8 KiB` inner)** + standard PQ sponsor (`~5.3 KiB` `ML-DSA-65`, `~16.3 KiB` `SLH-DSA-192s`, or `~23.6 KiB` 2-of-2 `ML-DSA-87 + SLH-DSA-192s` hybrid) = `~38–57 KiB ≤ 96 KiB`.
  * **`IIP-66` 3-signature `GuardedCandidateOp` (`~49–50 KiB` inner)** + standard PQ sponsor (`~5.3 KiB` `ML-DSA-65`, `~16.3 KiB` `SLH-DSA-192s`, or `~23.6 KiB` 2-of-2 `ML-DSA-87 + SLH-DSA-192s` hybrid) = `~55–75 KiB ≤ 96 KiB`. *(Outlier `SLH-DSA-256f`, whose `49,856 B` signature alone plus three inner `SLH-DSA-192s` signatures totals `98,528 B`, is intentionally excluded from sponsoring 3-signature `IIP-66` operations.)*
* **Mempool admission policy (aligned with `EIP-8141` validation rules):** Because `EIP-8141` `VERIFY` frames execute account code and `PROOF` frames carry larger PQ payloads, nodes **MUST** enforce before mempool gossip:
  1. Standard `EIP-8141` static validation-frame restrictions (bounded verification gas, no external state access during `VERIFY`).
  2. Strict envelope size bounds (`≤ 96 KiB`) and pre-execution format checks before queuing or relaying `Type 0x06` transactions.
  3. Per-peer bandwidth and PQ-verification CPU budgets to prevent mempool amplification DoS.
  4. Revalidation of queued transactions across fork activation boundaries (`PQAccountHeight`, `PQLegacyRestrictHeight`, `PQSunsetHeight`).

---

## 9. Security Considerations

* **`T-governance` vs. `T-break` honesty:** Upgrading an existing EOA in place to `PQ_LOCKED_EOA` uses one final `secp256k1` authorization and is **strictly `T-governance-only`**. Furthermore, submitting that authorization on a previously unexposed EOA publishes its `secp256k1` public key on-chain. Holders of unexposed high-value EOAs **SHOULD** either keep staked funds in an `IIP-65` Asset Shelter, move liquid balances to a fresh `NATIVE_PQ_CONTRACT` account once Stage 1 activates, or execute delegation + `IoTeXPQAccount.initializeAndLock` atomically in a single transaction while `secp256k1` remains sound.
* **Side-channel protection and mandatory Verify-Before-Release:** All `ML-DSA` and `SLH-DSA` wallet and HSM signers **MUST** use constant-time implementations, **SHOULD** use FIPS 204/205 hedged (randomized) signing to mitigate fault-injection attacks, and **MUST** execute **Verify-Before-Release**: verify every generated signature in memory against the reconstructed transcript and intended public key before releasing it, zeroizing the signature and temporary state on mismatch.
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
| Hegotá Account Standards | `EIP-8141` (`Type 0x06`), frozen Hegotá EOA ECDSA-retirement (`EIP-8298` or `EIP-7851`), `EIP-8151` (`ecRecover` guard), `EIP-8163` (`0xae`) | Pinned Ethereum Hegotá (`EIP-8081`) revision set |
| `Type 0x06` size caps | Max outer envelope `98,304` bytes (`96 KiB`); standard EVM inner calldata cap `49,152` bytes | This IIP |
| EVM Chain IDs | Mainnet `4689`, Canary Testnet `4690` (`uint64_be`) | IoTeX Network |
| Mainnet block interval | `2.5 seconds` (`34,560 blocks/day`, `12,614,400 blocks/year`, post-Wake `IIP-42`) | IoTeX Mainnet |
| `IoTeXPQAccount` FIPS `ctx` strings | `IoTeX-PQ-FrameTx-v1`, `IoTeX-PQ-Init-v1`, `IoTeX-PQ-Rotate-v1`, `IoTeX-PQ-Recover-v1`, `IoTeX-PQ-ERC1271-v1` | This IIP |
| Core Hash Anchor IDs | `0x0012` (`SLH-DSA-SHA2-192s`), `0x0014` (`SLH-DSA-SHA2-256s`) | This IIP / Hard Fork Only |
| Fork heights (`PQAccountHeight`, `PQLegacyRestrictHeight`, `PQSunsetHeight`) | Announced per audited release once readiness gates pass | Governance (`IIP-63`) |

### 10.2 Mandatory Conformance Test Vectors

Concrete JSON test vectors **MUST** be published and pass cross-client verification prior to `PQAccountHeight`:

1. **`0x64000B` version `0x02` precompile:** Positive and wrong-context vectors for all active schemes (`0x0001..0x0003`, `0x0010..0x0015`); malformed-frame fail-closed vectors (`version = 0x01`, `version = 0x03`, truncated/trailing bytes, `msgLen = 0`, `msgLen > 65,536`, mismatched `pkLen`/`sigLen`, consensus-only `0x0030`, reserved `0x0022`/`0x0080`, and `BunkerNet` arena `0x8000` / `0xFFFF` on Mainnet).
2. **Ethereum Hegotá EL parity vectors:** Full upstream `execution-spec-tests` pass for the pinned `EIP-8141` (`Type 0x06`, `PROOF` frames, `HASCLAIM`, `APPROVE`), frozen EOA ECDSA-retirement (`EIP-8298` `SETCODEFROM` or `EIP-7851` `0xef0101`), `EIP-8151` (`ecRecover` returning **empty returndata with `success = 1`** for `PQ_LOCKED_EOA` and contract addresses, plus `EIP-1153` transient-storage vouched-signature positive and cross-tx-expiry cases), and `EIP-8163` (`0xae`).
3. **Same-`0x` EOA upgrade, authorization guard & ECDSA permanent retirement:** (a) Attempted front-run initialization of a delegated EOA by an unrelated caller holding only a PQ PoP **MUST REVERT**; (b) atomic owner-authorized `initializeAndLock` locks the EOA to `PQ_LOCKED_EOA`; (c) subsequent legacy ECDSA transactions, `0x04` re-delegation tuples, and protocol-native inner ECDSA signatures are rejected, `ecRecover` (`0x01`) returns empty output unless vouched, and `EIP-8141` (`Type 0x06`) transactions carrying `PROOF`-frame signatures verified via `0x64000B` succeed.
4. **Rotation, hybrid policy, and sponsorable anchor recovery:** Valid and invalid `rotateKey`, `upgradeToHybridBundle`, `rotateHybridBundle`, and sponsor-delivered `recoverDisabledLattice` calls covering missing successor PoP, wrong nonce, expired `deadlineBlock`, attempted single-key downgrade on an `isHybridRequired` account, rejection of `recoverDisabledLattice` when `isAlgorithmDisabled(primaryAlgID) == false`, and unilateral Core Hash Anchor recovery when `isAlgorithmDisabled(primaryAlgID) == true` (plus rejection of any lattice-only attempt to replace an anchor).
5. **Sponsor transport:** `EIP-8141` (`Type 0x06`) outer envelopes carrying both 2-signature `IIP-65` `GuardedBucketOp` (`~32.8 KiB` inner) and 3-signature `IIP-66` `GuardedCandidateOp` (`~50 KiB` inner) payloads under `ML-DSA-65`, `SLH-DSA-192s`, and 2-of-2 hybrid sponsors within the `96 KiB` outer cap across a multi-validator testnet.

### 10.3 Reference Implementation Components

Public-good open-source deliverables required prior to `PQAccountHeight`:

* **`iotex-core` (`pkg/pqcrypto`, `action`, `state`, `api`):** Audited pure-Go FIPS 204/205 verifiers (`#5108`), `0x64000B` (v`0x02`) precompile (`#5111`), KZG/BN254/BLS12-381 retirement (`#5090`, `#5109`), non-ECDSA sender safety (`#5126`), and byte-exact pinned Ethereum Hegotá EL integration via upstream `go-ethereum`.
* **`IoTeXPQAccount.sol`, `PQProofVerifierAdapter.sol` & `PQVerifierLib.sol`:** Audited canonical reference PQ smart-account implementation (supporting `PQ_LOCKED_EOA`, native `CREATE2` PQ accounts, `EIP-8141` `HASCLAIM` validation, `ERC-1271`, and 2-of-2 hybrid bundles), pure-context `EIP-8141` `PROOF`-frame verifier adapter calling `0x64000B`, and Solidity verification helper library.
* **`ioPay`, `ioctl pqkey` (`#5110`), & Hegotá wallet adapters:** Client/CLI `ML-DSA` and `SLH-DSA` key generation (hedged signing + Verify-Before-Release), atomic same-`0x` upgrade UX, and `EIP-8141` (`Type 0x06`) `PROOF`-frame transaction builders targeting interoperability with Ethereum-ecosystem Hegotá wallets and hardware signers as their PQ signing support ships.

---

## 11. Changelog

* **2026-12-20 (Rev 14):** Aligned `IIP-64`'s transaction envelope and same-`0x` EOA upgrade architecture with **Ethereum Hegotá (`EIP-8081`)**—replacing Rev 13's proprietary `Type 0x05` transaction format and singleton `PQKeyRegistry (0x640001)` with **`EIP-8141` Frame Transactions (`Type 0x06`, `PROOF`/`VERIFY`/`SENDER` frames)**, Ethereum's pinned Hegotá permanent EOA ECDSA-retirement mechanism (`EIP-8298` `SETCODEFROM` or `EIP-7851` `0xef0101` per final Hegotá freeze), **`EIP-8151` Account-Code Restricted `ecRecover`** (empty returndata with `success = 1` plus `EIP-1153` transient-storage vouching), **`EIP-8163` (`EXTENSION` opcode)**, and a canonical reference **`IoTeXPQAccount`** smart-account contract calling IoTeX's already-merged native **`0x64000B` (v`0x02`) `PQVerifier` precompile** (`iotex-core#5111`). Added strict owner-authorized initialization rules, authoritative fork-status anchor recovery transport, `96 KiB` outer `Type 0x06` sponsor headroom covering 3-signature `IIP-66` ops, unified pairing-retirement deadline (`≤ PQAccountHeight`), and honest wallet-readiness framing.
* **2026-12-16 (Rev 13):** Slimmed strictly to the **PQAI Accounts** pillar aligned with `IIP-63` Rev 2; standardized `0x64000B` to context-bearing version `0x02`; removed Mainnet experimental-registry/sandbox-VM dependencies; deferred untouched cold-wallet rescue to a standalone future IIP; unified all block-time calculations to `2.5 seconds`.
* **2026-05-14 – 2026-12-04 (Revs 1–12):** Earlier monolithic umbrella drafts predating the `IIP-63` Charter split across `IIP-64`–`IIP-67`; superseded in full.

---

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
