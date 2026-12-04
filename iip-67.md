```
IIP: 67
Title: BunkerNet — Permissionless Cryptographic Bounty Arena and Forkless Cipher Evolution
Author: Raullen Chai (@raullenchai)
Discussions-to: https://github.com/iotexproject/iips/pull/95
Status: Draft
Type: Standards Track
Category: Core
Created: 2026-12-04
Revised: 2026-12-04 (Draft 2)
Requires: 64, 65, 66
```

## Simple Summary

This IIP specifies **BunkerNet**—a dedicated public IoTeX PQAI proving-ground
network—and the on-chain protocol machinery that turns IoTeX Layer-1 into a
self-evolving, self-healing cryptographic system:

1. **Sandboxed Forkless Cipher Modules (`CipherRegistry`):** Signature and hash
   verifiers are indexed by a unified `uint16` `schemeId` and may be registered
   on-chain as deterministic `RV64IM` RISC-V verifier modules, enabling new
   ciphers to be tested permissionlessly on `BunkerNet` and enacted on Mainnet
   without disruptive client binary hard forks.
2. **Permissionless Cryptographic Bounty Vaults (`BountyVaultRegistry`):** Any
   cryptographer, academic group, or protocol team can stake native `IOTX` into
   an on-chain vault guarded by a candidate cipher—with mandatory anti-honeypot
   soundness checks at creation and double-bound commit–reveal payouts—inviting
   global researchers and autonomous AI red-team agents to break the cipher and
   claim the vault automatically in a single block.
3. **Four-Tier Scheme Lifecycle and Rapid Circuit Breakers:** A unified
   per-scheme state machine (`SHADOW` -> `COMBINER_ONLY` -> `ACTIVE` ->
   `QUARANTINED`) governs `IIP-64` accounts, `IIP-65` staking bunkers, and
   `IIP-66` consensus subkeys, allowing compromised schemes to be quarantined in
   hours without halting the chain or changing user `0x` addresses.

## Abstract

`IIP-64`, `IIP-65`, and `IIP-66` migrate IoTeX accounts, native staking buckets,
and Roll-DPoS consensus away from elliptic-curve cryptography (`secp256k1` and
`BLS12-381`) onto NIST-standardized post-quantum primitives (`SLH-DSA`, `XMSS`,
and `ML-DSA`). However, in the Post-Quantum, Post-AI (**PQAI**) era, a one-time
static migration is insufficient: frontier AI accelerates cryptanalytic attacks
from decades to days while simultaneously producing young candidate ciphers that
lack multi-decade operational trust.

This IIP introduces the **IoTeX Cryptographic Immune System** across four
interlocking components:

* **BunkerNet Chain Profile (§2):** A domain-separated public IoTeX network
  (`BUNKERNET_EVM_CHAIN_ID = 4691`, `BUNKERNET_NATIVE_CHAIN_ID = 3`) running
  `IIP-66`, `IIP-65`, and `IIP-64` with `EIP-4844`
  (`0x03`/`0x0a`) disabled and `go-libp2p` `X25519MLKEM768` enforced.
* **Deterministic `RV64IM` Cipher Sandbox and `CipherRegistry` (§3):** Extends
  the `uint8` algorithm identifiers of `IIP-64` to a backward-compatible
  `uint16` namespace (`0x0001..0x00FF` native fast-paths, `0x0100..0x7FFF`
  governed pluggable schemes, `0x8000..0xFFFF` permissionless `BunkerNet` arena
  schemes) backed by deterministic, instruction-metered `RV64IM` bytecode at
  sandbox precompile `0x67000C`.
* **Permissionless Bounty Vaults (§4):** Defines `BountyVaultRegistry` with
  three cryptanalytic game modes (`SIG_EUF_CMA`, `HASH_COLLISION`, and
  `HASH_SECOND_PREIMAGE`), on-chain positive/negative creation self-tests to
  prevent unclaimable "fake verifier" honeypots, and a front-running-resistant
  two-phase commit–reveal claim flow with bounded quadratic bonds, at most 16
  concurrent unrevealed commits, and withdrawal blocked until pending commits
  are resolved. Self-tests use a post-registration blockhash anchor.
* **Scheme Lifecycle and Emergency Circuit Breaker (§5):** Defines normative
  graduation criteria (`SHADOW` -> `COMBINER_ONLY` -> `ACTIVE`) and an emergency
  `QUARANTINED` transition authorized by active Roll-DPoS delegate supermajority
  (`>= 17/24`) that isolates broken primitives across `IIP-64`, `IIP-65`, and
  `IIP-66` without a client hard fork. Unilateral hybrid rotation is strictly
  one-way from a surviving `TIER_2_ANCHOR`; the conservative SLH-DSA floor is
  `SLH-DSA-SHA2-192s` (NIST Category 3). EVM transcripts bind
  `uint64_be(evmChainId)` (`4691`), while native `IIP-65` / `IIP-66` envelopes
  bind `uint32_be(nativeChainId)` (`3`) per their respective specifications.

## Motivation

### 1. Protocol Ossification Fails Under AI-Accelerated Cryptanalysis

For four decades, public-key cryptography moved slowly enough that multi-year
blockchain hard-fork cycles were treated as a security virtue. In 2026, two
shifts invalidated that assumption:

* **Compressed Offense:** Published quantum resource estimates for 256-bit
  elliptic curves have dropped substantially across recent literature, while
  autonomous AI cryptanalysis uncovered a structural symmetry in NIST candidate
  `HAWK` in roughly 60 hours—demonstrating that mathematical assumptions can
  degrade on week-to-month timescales rather than 30-year cycles.
* **The Young-Cipher Paradox:** Cryptographers and AI-assisted design tools are
  producing promising new post-quantum and post-AI primitives, yet traditional
  academic peer review takes years and provides no continuous economic incentive
  for autonomous AI red-teaming. Live blockchains therefore face a dilemma:
  ossify around a static cipher set that may age poorly, or risk deploying
  insufficiently battle-tested primitives.

### 2. An Open Adversarial Arena for All of Blockchain and Cryptography

Existing bug-bounty platforms rely on off-chain triage committees, subjective
severity disputes, and manual payouts. Cryptography admits a cleaner primitive:
**mathematical ground truth**. Either a signature verifies against a challenge
public key (or two distinct inputs collide under a hash function), or it does
not.

By combining permissionless sandboxed verifier registration with on-chain staked
bounties on `BunkerNet`, IoTeX provides a neutral public good for the entire
cryptography and blockchain industry:

* **Cipher Authors & External Protocol Teams** stake native `IOTX` into a vault
  guarded by their candidate verifier—with zero committee gatekeeping—to earn
  objective, dollar-and-time-denominated **Economic Proof-of-Resilience**
  (*Bounty-Epochs Survived*).
* **Cryptanalysts & AI Red-Team Agents** gain a 24/7 permissionless market with
  deterministic, single-block settlement and cryptographic protection against
  mempool front-running.
* **IoTeX Mainnet** gains a continuous, battle-tested pipeline of surviving
  ciphers that can graduate safely via `SLH-DSA AND NewCipher` co-signing
  before ever standing alone.

---

## Specification

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be
interpreted as described in RFC 2119.

### 1. Parameters and Constants

| Parameter | Value | Description |
| :--- | :--- | :--- |
| `BUNKERNET_EVM_CHAIN_ID` | `4691` (`0x1253`) | EVM chain ID (Mainnet = `4689`, Testnet = `4690`) |
| `BUNKERNET_NATIVE_CHAIN_ID` | `3` | Native `BlockchainCtx.ChainID` (Mainnet = `1`, Testnet = `2`) |
| `CIPHER_REGISTRY_ADDR` | `0x0000000000000000000000000000000000670001` | Protocol-designated `CipherRegistry` singleton address |
| `BOUNTY_VAULT_ADDR` | `0x0000000000000000000000000000000000670002` | Protocol-designated `BountyVaultRegistry` singleton address |
| `SANDBOX_PRECOMPILE_ADDR` | `0x000000000000000000000000000000000067000C` | Deterministic `RV64IM` cipher sandbox execution precompile (`0x67000C`) |
| `MAX_MODULE_BYTES` | `131,072` (128 KiB) | Maximum `RV64IM` verifier blob size |
| `MAX_SANDBOX_MEM_BYTES` | `4,194,304` (4 MiB) | Maximum zero-initialized linear memory per sandbox invocation |
| `G_RV_BASE` | `2,500` gas | Base invocation overhead for `0x67000C` sandbox call |
| `G_RV_INST` | `1` gas / 4 instructions | Deterministic gas per 4 retired `RV64IM` instructions (rounded up) |
| `MAX_VERIFY_GAS_MAINNET` | `5,000,000` gas | Hard per-invocation sandbox gas cap on Mainnet |
| `MAX_VERIFY_GAS_BUNKERNET` | `25,000,000` gas | Hard per-invocation sandbox gas cap on `BunkerNet` |
| `MIN_BOUNTY_STAKE` | `10,000 IOTX` (`10^22` Rau) | Minimum principal required to open a `BountyVault` on `BunkerNet` |
| `MIN_LOCK_BLOCKS` | `1,036,800` (~30 days at 2.5s) | Minimum vault lock duration before creator expiry withdrawal |
| `CLAIM_BOND` | `100 IOTX` (`10^20` Rau) | Base anti-spam bond; `commitBreak` requires `CLAIM_BOND * (1 + k)^2`, refunded on valid reveal |
| `MAX_ACTIVE_COMMITS_PER_VAULT` | `16` | Maximum concurrent unrevealed commits per vault |
| `MIN_COMMIT_BLOCKS` | `24` blocks (~60s) | Minimum commit–reveal delay and scheme-registration-to-anchor delay |
| `MAX_REVEAL_BLOCKS` | `1,440` blocks (~1 hour) | Maximum reveal window after `commitBreak` before bond forfeiture |
| `CIRCUIT_BREAKER_QUORUM` | `17` of `24` (`floor(2*24/3) + 1`, strictly `> 2/3`) | Active Roll-DPoS delegate quorum for emergency `QUARANTINED` transition |
| `GRADUATION_MIN_BLOCKS` | `6,220,800` (~180 days) | Minimum unbroken `BunkerNet` survival before Mainnet `COMBINER_ONLY` eligibility |

EVM contracts and Type `0x05` / SelfTest / Commit / Quarantine transcripts MUST
bind `uint64_be(evmChainId)` (`4691`); native `iotex-core` `IIP-65` / `IIP-66`
protocol envelopes MUST bind `uint32_be(nativeChainId)` (`3`) per their respective
specifications, as detailed in §2.

All consensus-critical timing rules in this IIP are expressed in **block
heights** or **epoch numbers** (`1,440` blocks per epoch); implementations MUST
NOT depend on host wall-clock time (`time.Now()`).

### 2. `BunkerNet` Network Profile

`BunkerNet` is a permanent, public, incentivized adversarial network running
`iotex-core` with the following genesis and protocol configuration:

1. **Domain Separation:** `BUNKERNET_EVM_CHAIN_ID = 4691` (`0x1253`, versus
   Mainnet `4689` / Testnet `4690`) and `BUNKERNET_NATIVE_CHAIN_ID = 3`
   (`BlockchainCtx.ChainID = 3`, versus Mainnet `1` / Testnet `2`). EVM contracts
   (`BountyVaultRegistry`, `CipherRegistry`), `Type 0x05`, and SelfTest / Commit /
   Quarantine transcripts MUST bind `uint64_be(evmChainId)` (`4691`). Native
   `iotex-core` protocol envelopes (`IIP-65` / `IIP-66`) MUST bind
   `uint32_be(nativeChainId)` (`3`) per their respective specifications. These
   distinct domains prevent cross-network replay; the two IDs are not interchangeable.
2. **Active PQAI Feature Set from Genesis (`Height >= 1`):**
   * `IIP-66` Roll-DPoS consensus lifecycle (supporting live 24-delegate drills
     across Stage A guard binding, Stage B `ECDSA + XMSS` dual endorsements, and
     Stage C pure-hash cutover + hourly `SLH-DSA` checkpoints).
   * `IIP-65` Bunker Mode staking buckets and Co-Custody Vaults.
   * `IIP-64` precompile `0x0B`, `PQKeyRegistry`, and `Type 0x05` envelopes.
   * `EIP-4844` blob transactions (`0x03`) and KZG precompile (`0x0a`) disabled.
   * `go-libp2p` TLS 1.3 restricted to `X25519MLKEM768` hybrid post-quantum key
     exchange (legacy classical `Noise` fallback disabled) plus `IIP-66`
     `PEER_CERT` delegate authentication.
   * `IIP-67` `0x67000C` sandbox precompile, `CipherRegistry` (with permissionless
     `0x8000..0xFFFF` registration enabled), and `BountyVaultRegistry`.

### 3. Deterministic `RV64IM` Cipher Sandbox and `CipherRegistry`

#### 3.1 `schemeId` Namespace Allocation

`IIP-67` widens algorithm identifiers to `uint16` while preserving 1-to-1
compatibility with the `uint8` identifiers allocated in `IIP-64` §4.1:

| Range | Authority | Semantics |
| :--- | :--- | :--- |
| `0x0000` | Reserved | Invalid / unset secondary slot |
| `0x0001 .. 0x00FF` | Core Protocol IIP | Zero-extended `IIP-64` `uint8` IDs (`SLH-DSA`, `ML-DSA`, `XMSS-SHA2_16_192 = 0x0030`); executed via native Go fast-paths in `0x0B` |
| `0x0100 .. 0x7FFF` | On-Chain Governance | Forkless governed `RV64IM` cipher modules (enactable on Mainnet and `BunkerNet` without a hard fork; optionally promoted to native Go fast-paths in later client releases) |
| `0x8000 .. 0xFFFF` | Permissionless (`BunkerNet` only) | Sequential permissionless registration in `BunkerNet` `CipherRegistry`; MUST reject registration on Mainnet |

#### 3.2 Deterministic `RV64IM` Verifier Sandbox (`0x67000C`)

To allow arbitrary candidate signature and hash schemes to run deterministically
across `amd64` and `arm64` validators without CGO or floating-point divergence,
pluggable modules execute inside a minimal, non-Turing-unbounded **`RV64IM`
(64-bit RISC-V base integer + integer multiplication/division)** sandbox at
precompile `0x000000000000000000000000000000000067000C`:

1. **Permitted ISA:** Unprivileged `RV64I` + `M` standard extension only.
   Floating-point (`F`, `D`, `Q`), vector (`V`), atomic (`A`), and privileged
   CSR instructions are **prohibited**; encountering any prohibited or illegal
   opcode traps immediately.
2. **Division / Overflow Determinism:** Per the ratified RISC-V `M`
   specification, integer division by zero (`DIV`/`DIVU`) and signed overflow
   (`INT64_MIN / -1`) do not trap and return the exact architectural bit
   patterns (`-1` and `INT64_MIN`, respectively), guaranteeing identical
   behavior across interpreters and AOT/JIT engines.
3. **Hermetic Isolation:** Zero syscalls (`ECALL`/`EBREAK` except canonical halt
   `ECALL` with `a7 = 0`), zero host state reads, zero block header access, and
   zero entropy sources.
4. **Memory Layout & Bounds:** Each call starts from a clean, zero-initialized
   `4 MiB` (`MAX_SANDBOX_MEM_BYTES`) linear address space:
   * `0x0000_0000 .. 0x0000_0FFF`: unmapped guard page (null-pointer dereference
     traps immediately).
   * Read-only code segment loaded from validated module blob (`<= 128 KiB`).
   * Read-only input buffer containing ABI-framed `(entrySelector, pubKey,
     digestOrInput, sigOrAux)`.
   * Read-write stack and heap within remaining `4 MiB` budget; misaligned
     accesses out of bounds trap immediately.
5. **Entry Point Signatures:**
   * `SELECTOR_VERIFY = 0x01`: `fn verify(pubKey: &[u8], msgDigest: &[u8; 32], sig: &[u8]) -> u32`. Returns `a0 = 1` if and only if `sig` is valid for `msgDigest` under `pubKey`; `a0 = 0` otherwise.
   * `SELECTOR_HASH = 0x02`: `fn hash(input: &[u8]) -> [u8; 32]` written to the designated 32-byte output slot with `a0 = 1` on success.
   * **Fail-Closed Evaluation:** Any trap, out-of-bounds memory access, invalid
     instruction, or gas exhaustion terminates sandbox execution, consumes the
     metered gas up to the trap, and returns `(success = false / valid = 0)`.
6. **Transparent Unified Dispatch with `0x0B`:** When `IIP-64` precompile `0x0B`
   (or native `Type 0x05` / `IIP-65` / `IIP-66` verification) is invoked with a
   `schemeId` in `0x0100..0x7FFF`, `iotex-core` checks whether the running
   binary ships a pinned native fast-path matching the registered `codeHash` in
   `CipherRegistry`; if present, it runs the native fast-path at native gas cost,
   and otherwise executes the on-chain `RV64IM` blob identically.

#### 3.3 `CipherRegistry` Interface

```solidity
// SPDX-License-Identifier: CC0-1.0
pragma solidity ^0.8.24;

interface ICipherRegistry {
    enum SchemeKind {
        NONE,
        SIGNATURE,
        HASH
    }

    enum SchemeTier {
        UNREGISTERED,
        TIER_0_SHADOW,      // BunkerNet arena & non-authoritative telemetry only
        TIER_1_COMBINER,    // Mainnet valid ONLY inside 2-of-2 AND bundle with TIER_2_ANCHOR
        TIER_2_ACTIVE,      // Standalone authorization permitted (e.g., ML-DSA on 0x accounts)
        TIER_2_ANCHOR,      // Conservative pure-hash anchor (e.g., SLH-DSA, XMSS)
        TIER_3_QUARANTINED  // Emergency circuit-breaker tripped; standalone use rejected
    }

    struct SchemeRecord {
        uint16     schemeId;
        SchemeKind kind;
        SchemeTier tier;
        bytes32    codeHash;        // keccak256 of RV64IM blob (or canonical spec tag for native IDs)
        uint32     pubKeyMinBytes;
        uint32     pubKeyMaxBytes;
        uint32     sigMaxBytes;
        uint64     maxVerifyGas;
        address    registrant;
        uint64     registeredBlock;
        uint64     tierUpdatedBlock;
        string     metadataURI;     // Spec / reference source / parameter documentation URI
    }

    event SchemeRegistered(
        uint16 indexed schemeId,
        SchemeKind kind,
        SchemeTier initialTier,
        bytes32 indexed codeHash,
        address indexed registrant
    );

    event SchemeTierChanged(
        uint16 indexed schemeId,
        SchemeTier oldTier,
        SchemeTier newTier,
        uint64 effectiveBlock
    );

    /// @notice Permissionless registration in 0x8000..0xFFFF (enabled on BunkerNet; reverts on Mainnet).
    function registerArenaScheme(
        SchemeKind kind,
        bytes calldata rv64imCode,
        uint32 pubKeyMinBytes,
        uint32 pubKeyMaxBytes,
        uint32 sigMaxBytes,
        uint64 maxVerifyGas,
        string calldata metadataURI
    ) external returns (uint16 schemeId);

    /// @notice Forkless Mainnet / BunkerNet governance registration or upgrade in 0x0100..0x7FFF.
    function enactGovernedScheme(
        uint16 schemeId,
        SchemeKind kind,
        SchemeTier targetTier,
        bytes calldata rv64imCode,
        uint32 pubKeyMinBytes,
        uint32 pubKeyMaxBytes,
        uint32 sigMaxBytes,
        uint64 maxVerifyGas,
        uint64 effectiveBlock,
        string calldata metadataURI
    ) external;

    /// @notice Emergency circuit-breaker quarantine authorized by >= 17/24 active Roll-DPoS delegates.
    function quarantineScheme(
        uint16 schemeId,
        uint64 deadlineBlock,
        bytes32 reasonHash,
        bytes[] calldata delegateSignatures
    ) external;

    function getScheme(uint16 schemeId) external view returns (SchemeRecord memory);
    function getModuleCode(uint16 schemeId) external view returns (bytes memory);
}
```

### 4. Permissionless Cryptographic Bounty Vaults (`BountyVaultRegistry`)

#### 4.1 Challenge Modes and Domain-Separated Transcripts

`BountyVaultRegistry` supports three deterministic cryptanalytic games:

1. **`MODE_SIG_EUF_CMA (0x01)` — Signature Forgery:**
   * At creation, the challenger supplies `(schemeId, challengePubKey,
     oracleCorpusRoot, oracleURI)` where `oracleCorpusRoot` optionally commits
     to a published set of valid `(message, signature)` pairs under
     `challengePubKey` to model real `EUF-CMA` exposure.
   * For a claimant address `claimant`, the canonical target digest is:
     ```text
     targetDigest(claimant) = SHA256(
         "IoTeX-BunkerNet-EUFCMA-v1" ||
         uint64_be(evmChainId)       ||
         uint64_be(vaultId)          ||
         bytes20(claimant)
     )
     ```
   * A proof `proofPayload = sigStar` wins if and only if
     `verify(schemeId, challengePubKey, targetDigest(claimant), sigStar) == 1`.
     Because `targetDigest` commits to `(evmChainId, vaultId, claimant)`, no
     pre-existing oracle signature can match unless the challenger signed for
     that exact `(vaultId, claimant)` tuple, and no third party can substitute a
     different `claimant` address.
2. **`MODE_HASH_COLLISION (0x02)` — Collision Finding:**
   * `proofPayload = abi.encode(bytes m1, bytes m2)` with `1 <= m1.length,
     m2.length <= 4096` and `keccak256(m1) != keccak256(m2)`.
   * Wins if and only if `hash(schemeId, m1) == hash(schemeId, m2)`.
3. **`MODE_HASH_SECOND_PREIMAGE (0x03)` — Second-Preimage Finding:**
   * At creation, the challenger supplies `seedInput` (`1 <= seedInput.length <=
     4096`); the contract computes and stores `targetHash = hash(schemeId,
     seedInput)` on-chain (proving a preimage actually exists!).
   * `proofPayload = m2` (`1 <= m2.length <= 4096`, `keccak256(m2) !=
     keccak256(seedInput)`) wins if and only if `hash(schemeId, m2) ==
     targetHash`.

#### 4.2 Mandatory Anti-Honeypot Soundness Gate at Vault Creation

Without creation-time soundness checks, a dishonest promoter could deploy a
degenerate verifier module whose `verify()` always returns `0`, lock funds, and
falsely advertise an "unbroken $1M cipher." `BountyVaultRegistry` enforces four
mandatory anti-honeypot checks inside `createSignatureVault` and
`createHashVault`:

1. **Public Bytecode Availability:** `CipherRegistry.getModuleCode(schemeId)`
   MUST be non-empty on-chain (or `schemeId` MUST be a native `0x0001..0x00FF`
   scheme) so any researcher or AI agent can decompile and audit the exact
   executable verifier before spending compute.
2. **Post-Registration Anchor & Dual Positive Verification (`MODE_SIG_EUF_CMA`):**
   The creator MUST supply `uint64 anchorBlock` and signatures `testSigA`,
   `testSigB`; caller-chosen test digests are not accepted. The contract MUST
   require `scheme.registeredBlock < anchorBlock` AND
   `anchorBlock >= scheme.registeredBlock + MIN_COMMIT_BLOCKS` (`24` blocks,
   exceeding Roll-DPoS finality), so module bytecode is irreversibly finalized
   on-chain before the anchor exists. Native `0x0001..0x00FF` schemes have
   `registeredBlock == 0`, so any recent anchor at height `>= 24` qualifies.
   It MUST also require `anchorBlock < block.number`,
   `block.number - anchorBlock <= 256`, and `blockhash(anchorBlock) != bytes32(0)`.
   The contract MUST derive the distinct 32-byte digests on-chain:
   ```text
   testDigestA = sha256(abi.encodePacked("IoTeX-IIP67-SelfTest-A", blockhash(anchorBlock), uint64(block.chainid), keccak256(challengePubKey)))
   testDigestB = sha256(abi.encodePacked("IoTeX-IIP67-SelfTest-B", blockhash(anchorBlock), uint64(block.chainid), keccak256(challengePubKey)))
   ```
   The contract MUST require `testDigestA != testDigestB`. BOTH corresponding
   signatures MUST evaluate to `verify == 1` within
   `maxVerifyGas`. `uint64(block.chainid)` encodes the EVM chain ID in eight
   big-endian bytes.
3. **Deterministic Negative Mutation (`MODE_SIG_EUF_CMA`):** The contract
   constructs two independent copies of the original test pair in memory:
   (a) mutate the lowest bit with `testDigestA[0] ^= 0x01`, keeping `testSigA`
   unchanged; (b) mutate the lowest bit with `testSigA[0] ^= 0x01`, keeping
   `testDigestA` unchanged. BOTH MUST evaluate to `verify == 0`, rejecting
   constant-`1` or message-ignoring verifiers.
4. **Post-Registration Anchor, Determinism & Non-Triviality (`HASH` modes):**
   `createHashVault` MUST also accept `uint64 anchorBlock` and enforce
   `scheme.registeredBlock < anchorBlock`,
   `scheme.registeredBlock + MIN_COMMIT_BLOCKS <= anchorBlock < block.number`,
   `block.number - anchorBlock <= 256`, and `blockhash(anchorBlock) != bytes32(0)`;
   native schemes use `registeredBlock == 0` as above. For `HASH_COLLISION`,
   the contract MUST derive `effectiveSeed = abi.encodePacked(blockhash(anchorBlock), seedInput)`
   and use it for both checks. For `HASH_SECOND_PREIMAGE`, it MUST retain
   `seedInput` for both checks and the stored `targetHash`. The chosen input is
   hashed twice to confirm deterministic output; a separate copy with bit 0 of
   its first byte flipped (`effectiveSeed[0] ^= 0x01` or `seedInput[0] ^= 0x01`)
   MUST produce a different hash, rejecting constant-hash modules.

If any check fails, vault creation MUST revert. The `rv64imCode` is committed
on-chain strictly before `anchorBlock` exists, and signature verifiers receive
only 32-byte SHA-256 digests, not their transcript preimages. Thus `testDigestA`
and `testDigestB` are unpredictable 256-bit hashes computationally
indistinguishable from `targetDigest(claimant)`, defeating hardcoded
`(digest, sig)` lookup-table honeypots. Pinning a caller-selected prior
`anchorBlock` within the 256-block window keeps those digests stable when an
honest transaction is delayed by a few blocks in the mempool, provided it remains
within that window. These gates do not replace auditing arbitrary verifier code.

#### 4.3 Double-Bound Anti-MEV Commit–Reveal Claim Protocol

In `MODE_HASH_COLLISION` and `MODE_HASH_SECOND_PREIMAGE` (and even in
`MODE_SIG_EUF_CMA` if a generalized mempool bot attempted griefing), broadcasting
a raw witness in cleartext would allow MEV searchers to extract `proofPayload`
and front-run the discoverer. Every claim MUST follow a two-phase commit–reveal:

1. **Phase 1 — `commitBreak(vaultId, commitHash)`:**
   * MUST require `vault.status == VaultStatus.ACTIVE` and
     `block.number < vault.lockUntilBlock`; new commits at or after expiry
     MUST revert, preventing endless post-expiry griefing.
   * Let `k = activeUnrevealedCommits[vaultId]`. MUST require
     `k < MAX_ACTIVE_COMMITS_PER_VAULT` (`16`) and
     `requiredBond = CLAIM_BOND * (1 + k) * (1 + k)`, with
     `msg.value == requiredBond`.
     Each address MAY hold at most one active unrevealed commit per vault.
     The exact posted amount MUST be stored as `commit.bondPaid`, and the
     active counter MUST increment on acceptance. At `k = 15`, the maximum
     bond is `100 * 256 = 25,600 IOTX`; all 16 concurrent bonds total
     `149,600 IOTX`, with no arithmetic overflow in the specified integer widths.
   * The commitment is:
     ```text
     commitHash = keccak256(
         "IoTeX-BunkerNet-Commit-v1" ||
         uint64_be(evmChainId)       ||
         uint64_be(vaultId)          ||
         bytes20(msg.sender)         ||
         bytes32(salt)               ||
         keccak256(proofPayload)
     )
     ```
   * Each `(vaultId, msg.sender, commitHash)` records `(commitBlock =
     block.number, commitIndex = monotonicVaultSeq++)`.
2. **Phase 2 — `revealBreak(vaultId, commitId, salt, proofPayload)`:**
   * MUST require `vault.status == VaultStatus.ACTIVE`. Executable only when
     `block.number >= commitBlock + MIN_COMMIT_BLOCKS`
     (`24` blocks, exceeding Roll-DPoS finality) and `block.number <=
     commitBlock + MAX_REVEAL_BLOCKS` (`1,440` blocks).
   * Priority ordering: if an earlier committed entry (`commitIndex_prev <
     commitIndex`) on the same `vaultId` is still inside its valid reveal window
     (`block.number <= commitBlock_prev + MAX_REVEAL_BLOCKS`) and unrevealed,
     later commits MUST wait until either the earlier commit reveals or its
     `MAX_REVEAL_BLOCKS` window expires—guaranteeing **strict first-discoverer
     fairness** even if a competitor notices the `commitBreak` transaction and
     races to compute or submit a copycat commit in the next block!
   * Upon valid cryptographic verification (`verify == 1` or valid hash
     collision/preimage):
     1. Vault status transitions atomically to `BROKEN`.
     2. If the vault's `schemeId` is in the `BunkerNet` arena namespace
        (`0x8000..0xFFFF`), `CipherRegistry` automatically marks its telemetry
        broken (`VaultBroken` event).
     3. Mark the commit revealed and decrement `activeUnrevealedCommits[vaultId]`.
        Caller receives `100%` of `vault.bountyBalance + commit.bondPaid`
        (the exact bond posted for that commit) in the same transaction via
        pull-safe/reentrancy-guarded native transfer. A pending pre-expiry
        commit MAY reveal after `lockUntilBlock` within its reveal window.
3. **Bond Slashing on Unrevealed Spam:** Any unresolved commit with
   `block.number > commit.commitBlock + MAX_REVEAL_BLOCKS` can be swept once
   via `slashExpiredCommit(vaultId, commitId)`. It MUST slash `90%` of
   `commit.bondPaid` into `vault.bountyBalance`, pay `10%` to the sweeper, mark
   the commit resolved, and decrement `activeUnrevealedCommits[vaultId]`.
   Expiry alone does not decrement the counter; expired entries MUST be swept.
4. **Expiry Withdrawal:** `withdrawExpiredVault` MUST require the caller to be
   the creator, `block.number >= vault.lockUntilBlock`,
   `vault.status == VaultStatus.ACTIVE`, AND
   `activeUnrevealedCommits[vaultId] == 0`, then atomically mark the vault
   `WITHDRAWN` and return its bounty balance. Pending pre-expiry commits MUST
   first reveal or expire and be swept via `slashExpiredCommit`. This prevents
   a malicious creator from stuffing a commit just before expiry to block a
   real breaker and then withdrawing the bounty at `lockUntilBlock`.

#### 4.4 `BountyVaultRegistry` Interface

```solidity
// SPDX-License-Identifier: CC0-1.0
pragma solidity ^0.8.24;

interface IBountyVaultRegistry {
    enum ChallengeMode {
        NONE,
        SIG_EUF_CMA,
        HASH_COLLISION,
        HASH_SECOND_PREIMAGE
    }

    enum VaultStatus {
        NONE,
        ACTIVE,
        BROKEN,
        WITHDRAWN
    }

    struct Vault {
        uint64        vaultId;
        uint16        schemeId;
        ChallengeMode mode;
        VaultStatus   status;
        address       creator;
        uint128       bountyBalance;
        uint64        createdBlock;
        uint64        lockUntilBlock;
        uint32        activeUnrevealedCommits; // Per-vault counter, denoted activeUnrevealedCommits[vaultId]
        bytes         challengePubKey;   // SIG_EUF_CMA
        bytes32       oracleCorpusRoot;  // SIG_EUF_CMA optional transcript Merkle root
        bytes32       targetHash;        // HASH_SECOND_PREIMAGE
        bytes32       seedInputHash;     // keccak256(seedInput) for second-preimage distinctness
        string        corpusURI;
    }

    event VaultCreated(
        uint64 indexed vaultId,
        uint16 indexed schemeId,
        ChallengeMode mode,
        address indexed creator,
        uint128 initialBounty,
        uint64 lockUntilBlock
    );

    event BountyToppedUp(uint64 indexed vaultId, address indexed contributor, uint128 amount, uint128 newTotal);
    event BreakCommitted(uint64 indexed vaultId, uint64 indexed commitId, address indexed claimant, bytes32 commitHash);
    event VaultBroken(uint64 indexed vaultId, uint16 indexed schemeId, address indexed winner, uint128 payout);
    event VaultWithdrawn(uint64 indexed vaultId, address indexed creator, uint128 amount);

    /// @notice Enforce registeredBlock < anchorBlock and registeredBlock + 24 <= anchorBlock.
    /// @dev Require anchorBlock < block.number, age <= 256, and nonzero blockhash.
    /// Derive both SHA-256 SelfTest digests on-chain per §4.2; require positive/negative checks.
    function createSignatureVault(
        uint16  schemeId,
        uint64  lockUntilBlock,
        bytes   calldata challengePubKey,
        bytes32 oracleCorpusRoot,
        string  calldata corpusURI,
        uint64  anchorBlock,
        bytes   calldata testSigA,
        bytes   calldata testSigB
    ) external payable returns (uint64 vaultId);

    /// @notice Enforce the same prior-block registration and 256-block anchor rules as §4.2.
    /// @dev HASH_COLLISION checks use blockhash(anchorBlock) || seedInput;
    /// HASH_SECOND_PREIMAGE checks and targetHash retain seedInput.
    function createHashVault(
        uint16        schemeId,
        ChallengeMode mode,
        uint64        lockUntilBlock,
        uint64        anchorBlock,
        bytes         calldata seedInput,
        string        calldata corpusURI
    ) external payable returns (uint64 vaultId);

    function topUpBounty(uint64 vaultId) external payable;

    /// @notice Require ACTIVE, block.number < lockUntilBlock, and k = activeUnrevealedCommits < 16.
    /// @dev One active commit per address/vault; require CLAIM_BOND * (1 + k)^2,
    /// store the exact commit.bondPaid, and increment the active counter.
    function commitBreak(uint64 vaultId, bytes32 commitHash) external payable returns (uint64 commitId);

    /// @notice Require ACTIVE, a valid proof, FIFO priority, and the §4.3 reveal window.
    /// @dev May reveal after vault expiry; mark BROKEN, resolve commit, decrement counter,
    /// and pay vault.bountyBalance + commit.bondPaid (the exact posted bond).
    function revealBreak(
        uint64  vaultId,
        uint64  commitId,
        bytes32 salt,
        bytes   calldata proofPayload
    ) external;

    /// @notice Sweep an unresolved commit only after commitBlock + MAX_REVEAL_BLOCKS.
    /// @dev Resolve once; add 90% of commit.bondPaid to bountyBalance, pay 10% to sweeper,
    /// and decrement activeUnrevealedCommits. Expiry alone does not clear the counter.
    function slashExpiredCommit(uint64 vaultId, uint64 commitId) external;

    /// @notice Creator only; require ACTIVE, block.number >= lockUntilBlock,
    /// and activeUnrevealedCommits == 0. Pending commits must reveal or expire and be swept.
    /// @dev Mark WITHDRAWN before transferring the bounty balance.
    function withdrawExpiredVault(uint64 vaultId) external;

    function survivedBountyBlocks(uint64 vaultId) external view returns (uint256);
}
```

### 5. Four-Tier Scheme Lifecycle and Emergency Circuit Breaker

#### 5.1 Lifecycle State Transitions

```text
  [Register on BunkerNet]
            |
            v
    +---------------+     >= 180d unbroken BountyVaults     +------------------+
    | TIER_0_SHADOW | ------------------------------------> | TIER_1_COMBINER  |
    +---------------+      + Audit + Governance Vote        | (SLH-DSA AND X)  |
            |                                               +------------------+
            |                                                        |
            |                                   Mainnet soak + Gov   |
            |                                                        v
            |    >= 17/24 Delegate Circuit Breaker          +------------------+
            +---------------------------------------------> |  TIER_2_ACTIVE   |
            |                                               | / TIER_2_ANCHOR  |
            v                                               +--------+---------+
    +-------------------+   >= 17/24 Delegate Circuit Breaker        |
    | TIER_3_QUARANTINED| <------------------------------------------+
    +-------------------+
```

#### 5.2 Normative Enforcement Across `IIP-64`, `IIP-65`, and `IIP-66`

Every protocol verification path MUST consult `CipherRegistry.getScheme(schemeId).tier`
at the executing block height:

| Protocol Consumer | `TIER_0_SHADOW` | `TIER_1_COMBINER` | `TIER_2_ACTIVE` | `TIER_2_ANCHOR` | `TIER_3_QUARANTINED` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`BunkerNet` `BountyVault`** | Allowed | Allowed | Allowed | Allowed | New vaults rejected |
| **`IIP-64` Single-Key `0x` Account** | Rejected | Rejected | **Allowed** | **Allowed** | **Rejected** (recovery only) |
| **`IIP-64` 2-of-2 Hybrid Bundle** | Rejected | **Allowed** *(if paired leg is `TIER_2_ANCHOR`)* | **Allowed** | **Allowed** | Quarantined leg disabled; **surviving `ANCHOR` leg authorizes rotation** |
| **`IIP-65` Staking Bunker & Vault Guard** | Rejected | **Allowed** *(dual-guard mode)* | Rejected *(unless hash-based)* | **Allowed** | Guard suspended; **90-day delayed owner recovery remains active** |
| **`IIP-66` Validator Root / Consensus** | Rejected | **Allowed** *(dual endorsement)* | Rejected | **Allowed** | **Rejected**; validator rotates to backup `ANCHOR` subkey |

The conservative SLH-DSA anchor floor MUST be `SLH-DSA-SHA2-192s` (NIST
Category 3), matching `IIP-64`, `IIP-65`, and `IIP-66`. Upon quarantine,
`rotateHybridBundle` MUST be strictly one-way: ONLY a surviving unquarantined
`TIER_2_ANCHOR` leg may unilaterally rotate out a `TIER_3_QUARANTINED` companion
onto a new valid key/anchor. A non-anchor (`TIER_1_COMBINER` or `TIER_2_ACTIVE`)
leg MUST NEVER unilaterally remove or replace a `TIER_2_ANCHOR` leg.

#### 5.3 Rapid Self-Healing via `quarantineScheme`

If AI cryptanalysis or a `BunkerNet` `VaultBroken` event reveals a critical
weakness in an active scheme `S`:

1. Active Roll-DPoS delegates sign the canonical emergency quarantine digest:
   ```text
   quarantineDigest = SHA256(
       "IoTeX-IIP67-Quarantine-v1" ||
       uint64_be(evmChainId)       ||
       uint16_be(schemeId)         ||
       uint64_be(deadlineBlock)    ||
       bytes32(reasonHash)
   )
   ```
   using their active `IIP-66` consensus/root keys (or classical operator keys
   prior to `IIP-66` Stage C).
2. Any relayer submits `quarantineScheme(schemeId, deadlineBlock, reasonHash,
   delegateSignatures)` once `>= 17` distinct active delegates in the current
   epoch have signed and `block.number <= deadlineBlock`. This strict BFT
   supermajority is `floor(2*24/3) + 1 = 17`, matching `iotex-core` Roll-DPoS
   and `IIP-66`.
3. `CipherRegistry` transitions `schemeId` to `TIER_3_QUARANTINED` immediately
   without waiting for a client release or hard fork:
   * **Safety Preservation:** At least one `TIER_2_ANCHOR` scheme (with the
     `SLH-DSA-SHA2-192s` NIST Category 3 floor) MUST remain unquarantined unless
     superseded by another active `TIER_2_ANCHOR` scheme, preventing accidental total-lockout of
     consensus.
   * **Self-Healing Rotation:** Any `IIP-64` hybrid account (`SLH-DSA AND
     NewCipher`) can immediately call `rotateHybridBundle` authenticated by its
     surviving unquarantined `TIER_2_ANCHOR` key alone to replace a
     `TIER_3_QUARANTINED` companion with a new valid key/anchor. This permission
     MUST be strictly one-way: a `TIER_1_COMBINER` or `TIER_2_ACTIVE` leg MUST
     NEVER unilaterally remove or replace a `TIER_2_ANCHOR`, even when that
     anchor is quarantined.

---

## Rationale

* **Why sandbox address `0x67000C`?** Ethereum Pectra `EIP-2537` BLS12-381
  precompiles occupy `0x0b..0x11` (integrated in IoTeX `IIP-60`). Placing
  `SANDBOX_PRECOMPILE_ADDR` at `0x67000C` avoids that address collision and
  aligns with the `0x67xxxx` namespace of `CipherRegistry` (`0x670001`) and
  `BountyVaultRegistry` (`0x670002`).
* **Why `RV64IM` over EVM or general WebAssembly for pluggable ciphers?**
  Cryptographic primitives (`Keccak`, `SHA-3`, lattice NTTs, MQ/code-based
  bit-slicing) are 64-bit integer and bitwise-heavy workloads. Executing them in
  256-bit EVM bytecode incurs 50–200× overhead, while full WebAssembly specifications
  require careful stripping of non-deterministic `NaN` propagation and dynamic
  table semantics. Unprivileged `RV64IM` has fewer than 50 integer instructions,
  fully specified division/overflow bit patterns, mature Rust/C `no_std`
  toolchains (`riscv64imac-unknown-none-elf` without `A`), and trivial
  1-instruction-counter metering—following the same architectural insight behind
  Polkadot's `PolkaVM`.
* **Why mandatory positive + bit-flipped negative self-tests at vault creation?**
  On an open arena, the cheapest attack on reputation is deploying a fake
  verifier (`return 0;`) with self-controlled funds, waiting 180 days, and
  claiming the cipher "survived $1M of AI attacks" before withdrawing the stake.
  Requiring public on-chain `RV64IM` bytecode plus dual positive vectors and
  automated negative bit-flip checks eliminates trivial constant-`0` and
  constant-`1` scams at protocol level while letting AI agents audit the exact
  binary before investing compute. The post-registration anchor is at least
  24 blocks after registration, so `rv64imCode` is irreversibly finalized before
  the anchor blockhash exists. The resulting 256-bit SHA-256 self-test digests
  are unpredictable and computationally indistinguishable from
  `targetDigest(claimant)` to a verifier receiving only 32-byte digests,
  defeating hardcoded `(digest, sig)` lookup-table honeypots. Anchored
  `effectiveSeed` similarly prevents preselected collision-mode test inputs.
  Pinning `anchorBlock` within the 256-block blockhash window permits a few
  blocks of mempool delay without changing the tests; stale anchors revert.
* **Why bounded quadratic commit bonds and expiry gating?** Strict FIFO
  priority among unexpired commits prevents latecomers from racing a breaker
  during `MIN_COMMIT_BLOCKS`. `CLAIM_BOND * (1 + k)^2`, with `k < 16`, bounds
  arithmetic and exposure: the maximum individual bond is `25,600 IOTX` and
  16 concurrent bonds total `149,600 IOTX`; the 17th commit MUST revert.
  Refunds and 90%/10% slashing use the exact `commit.bondPaid`. Requiring commits
  strictly before `lockUntilBlock` prevents endless post-expiry griefing, while
  blocking withdrawal until `activeUnrevealedCommits == 0` closes the race in
  which a creator blocks an honest reveal with a last-minute commit and
  withdraws at expiry. Pending entries must reveal or expire and be swept.
* **Why 17 delegates and one-way anchor rotation?** A strict BFT supermajority
  requires `floor(2*24/3) + 1 = 17`, consistent with Roll-DPoS and `IIP-66`.
  The `SLH-DSA-SHA2-192s` Category 3 floor matches `IIP-64` / `IIP-65` / `IIP-66`.
  Only a surviving unquarantined `TIER_2_ANCHOR` can unilaterally replace a
  quarantined companion; allowing a non-anchor to remove the anchor would
  bypass the conservative authorization guarantee.

---

## Backwards Compatibility

* All existing `IIP-64` `uint8` algorithm identifiers map unchanged into
  `uint16(algorithmId)` (`0x0001..0x00FF`). Existing `Type 0x05` transactions,
  `0x0B` precompile calls, `IIP-65` guard records, and `IIP-66` candidate guards
  continue functioning identically.
* On IoTeX Mainnet, activation of precompile `0x67000C`, `CipherRegistry`, and
  `BountyVaultRegistry` MUST be gated behind a dedicated hardfork height in
  `blockchain/genesis/genesis.go` (`BunkerEvolutionHeight`), preserving complete
  historical replay determinism prior to the fork.
* On `BunkerNet`, all features activate from genesis block 1, with
  `BUNKERNET_EVM_CHAIN_ID = 4691` (`0x1253`, Mainnet `4689` / Testnet `4690`)
  and `BUNKERNET_NATIVE_CHAIN_ID = 3` (`BlockchainCtx.ChainID`, Mainnet `1` /
  Testnet `2`). EVM contracts (`BountyVaultRegistry`, `CipherRegistry`),
  `Type 0x05`, and SelfTest / Commit / Quarantine transcripts bind
  `uint64_be(evmChainId)` (`4691`); native `iotex-core` `IIP-65` / `IIP-66`
  envelopes bind `uint32_be(nativeChainId)` (`3`) per their respective specs.
* Draft 2 vault-creation interfaces replace caller-chosen signature test digests
  with `uint64 anchorBlock` and add that parameter to `createHashVault`.
  Integrations MUST use the anchored self-tests, bounded quadratic commit bonds,
  pending-commit withdrawal gate, strict `17/24` quorum, and one-way anchor
  rotation rules specified above.

---

## Test Cases

Implementations MUST pass the following normative conformance vectors before
activation:

1. **`RV64IM` Determinism & Trap Handling:**
   * Reference `SLH-DSA-SHA2-192s` and `ML-DSA-65` compiled to `RV64IM` produce
     identical `1`/`0` outputs and identical retired-instruction gas counts on
     `linux/amd64` and `linux/arm64` hosts, matching native `0x0B` outputs on
     NIST ACVP vectors.
   * Executing `DIV` by zero and `INT64_MIN / -1` completes deterministically
     without host panic; executing a floating-point opcode (`FADD.S`),
     out-of-bounds load (`0x0000_0000` or `>= 4 MiB`), or exceeding
     `maxVerifyGas` returns `0` cleanly and charges exact metered gas.
2. **Anti-Honeypot Vault Creation Rejection:**
   * A module whose `verify` unconditionally returns `0` reverts on
     `createSignatureVault` (fails positive vector check).
   * A module whose `verify` unconditionally returns `1` reverts on
     `createSignatureVault` (fails mutated digest/signature negative check).
   * A `HASH_COLLISION` module returning a constant 32-byte digest reverts on
     `createHashVault` (fails the bit-0 mutation check on `effectiveSeed`).
   * Both creation methods reject `anchorBlock < registeredBlock + 24`,
     `anchorBlock >= block.number`, anchors older than 256 blocks, and zero
     blockhashes. An anchor at `registeredBlock + 24` is eligible once it is a
     prior block; ages 1 and 256 are accepted with otherwise valid inputs.
     Native schemes use `registeredBlock == 0` and require anchor height >= 24.
   * A signature verifier accepting only hardcoded `(digest, sig)` test vectors
     fixed before registration is rejected by the anchored positive tests.
     Caller-supplied digest parameters are absent from the interface.
   * Signature tests derive the exact §4.2 digests from the pinned anchor;
     a few blocks of transaction delay within the window leaves them unchanged.
     Collision-mode tests hash `blockhash(anchorBlock) || seedInput` and its
     bit-0 mutation; second-preimage tests and `targetHash` retain `seedInput`.
3. **Commit–Reveal Anti-MEV & Griefing Resistance:**
   * Canonical `targetDigest` vector: for `evmChainId = 4691`, `vaultId = 1`, and
     `claimant = 0x0000000000000000000000000000000000000001`, the 61-byte
     preimage hashes under `SHA-256` to
     `0x5e633711f5044793fa02dbf38555f1b72bf46a022d1cda0f9ac98f66b4dd778c`.
   * Breaker `A` submits `commitBreak` at block `H`. Attacker `B` copies
     `commitHash` at block `H + 1`: `B`'s `revealBreak` fails because
     `bytes20(msg.sender)` inside `commitHash` (and inside `targetDigest(A)` for
     `SIG_EUF_CMA`) does not match `B`.
   * Attacker `B` computes an independent break at `H + 1` and attempts
     `revealBreak` at `H + 25` before `A`: `B`'s reveal reverts while `A`'s
     reveal window `[H + 24, H + 1440]` remains active; `A` reveals at `H + 30`
     and receives `100%` of `vault.bountyBalance + commit.bondPaid`, refunding
     the exact posted bond and decrementing `activeUnrevealedCommits[vaultId]`.
   * Unrevealed spam commit at `H` is swept at `H + 1441` via
     `slashExpiredCommit`, crediting `90 IOTX` to `vault.bountyBalance` and `10
     IOTX` to the sweeper for a `100 IOTX` bond, and decrementing the counter.
     A `400 IOTX` bond instead credits `360 IOTX` and pays `40 IOTX`; repeat
     sweeping MUST revert, and sweeping at `H + 1440` MUST revert.
   * For `k = 0..15`, require exactly `CLAIM_BOND * (1 + k)^2`; reject wrong
     bond amounts and a second active commit by the same address. Bonds start
     at `100`, `400`, `900 IOTX` and end at `25,600 IOTX`; the 16 bonds total
     `149,600 IOTX`. A 17th concurrent commit MUST revert, regardless of payment.
   * `commitBreak` at `block.number >= lockUntilBlock` or with non-`ACTIVE`
     status MUST revert. A pre-expiry commit can reveal after vault expiry
     within its reveal window.
   * `withdrawExpiredVault` MUST revert before expiry, for a non-creator,
     for non-`ACTIVE` status, or while `activeUnrevealedCommits[vaultId] > 0`.
     A creator's last-minute spam commit cannot enable withdrawal at expiry
     ahead of a real breaker. Expired but unswept commits still block withdrawal;
     after all pending commits expire and are swept, the creator can withdraw
     an `ACTIVE` vault at or after `lockUntilBlock`.
4. **Emergency `TIER_3_QUARANTINED` Self-Healing:**
   * Submitting `quarantineScheme` with `16` delegate signatures reverts; with
     `17` distinct valid active-epoch delegate signatures, `schemeId` transitions to
     `TIER_3_QUARANTINED` in the same block.
   * Subsequent standalone `Type 0x05` transactions under `schemeId` are
     rejected, whereas a 2-of-2 hybrid `IIP-64` account (`SLH-DSA-SHA2-192s` +
     `schemeId`) successfully executes `rotateHybridBundle` signed solely by its
     surviving unquarantined `SLH-DSA-SHA2-192s` anchor key (Category 3 floor).
   * Unilateral `rotateHybridBundle` signed only by a `TIER_1_COMBINER` or
     `TIER_2_ACTIVE` leg MUST revert when it attempts to remove or replace a
     `TIER_2_ANCHOR`, including a quarantined anchor. A quarantined anchor
     MUST NOT authorize unilateral rotation of its companion.

---

## Security Considerations

* **Sandbox Denial-of-Service:** Because `BunkerNet` allows permissionless
  module uploads in `0x8000..0xFFFF`, malicious bytecode may contain tight
  infinite loops or maximum memory scans. Strict pre-charging of `maxVerifyGas`,
  single-pass instruction metering (`G_RV_INST`), zero-syscall isolation, and
  hard per-call limits (`25M` gas on `BunkerNet`, `5M` on Mainnet) bound worst-case
  validator CPU time to single-digit milliseconds.
* **Oracle Key Leakage vs. True Cryptanalytic Break:** If a vault creator
  mishandles the private key corresponding to `challengePubKey`, the creator (or
  a thief) can claim their own bounty. Consumers evaluating `survivedBountyBlocks`
  for Mainnet graduation MUST treat **survival without being claimed** (alongside
  verifiable generation of `challengePubKey` or hash/XOF nothing-up-my-sleeve
  seeds where applicable) as a necessary—never sole—condition, paired with open
  source review before `TIER_1_COMBINER` enactment.
* **Anchored Self-Tests and Expiry Safety:** Post-registration blockhash anchors
  prevent hardcoded test-vector lookup tables; public code review remains
  necessary for other malicious verifier behavior. The 16-commit cap and
  bounded quadratic bonds limit concurrent exposure. New commits MUST stop at
  expiry, and withdrawal MUST wait for all pending commits to reveal or expire
  and be swept; refunds and slashing MUST use `commit.bondPaid` exactly.
* **Anchor Authorization:** `SLH-DSA-SHA2-192s` supplies the NIST Category 3
  floor. Only an unquarantined `TIER_2_ANCHOR` may unilaterally replace a
  quarantined companion. Non-anchor legs MUST NEVER unilaterally remove or
  replace an anchor, preventing quarantine from becoming an authorization bypass.
* **Circuit-Breaker Governance Capture:** A malicious `17/24` delegate coalition
  could quarantine a `TIER_1` or `TIER_2_ACTIVE` scheme to inconvenience users,
  but §5.3 forbids quarantining the last remaining `TIER_2_ANCHOR` scheme and
  preserves `IIP-65` 90-day owner exits and `IIP-64` seed-proof recovery,
  ensuring funds can never be stolen or permanently frozen by a quarantine
  event.

## Changelog

* **Draft 2 (2026-12-04):** Move the sandbox to `0x67000C` to avoid EIP-2537;
  distinguish EVM chain ID `4691` from native chain ID `3`; anchor creation
  self-tests to a finalized post-registration blockhash; bound quadratic bonds
  to 16 concurrent commits and close expiry-withdrawal races; require a strict
  `17/24` quarantine quorum, the `SLH-DSA-SHA2-192s` Category 3 floor, and
  strictly one-way anchor rotation. Update interfaces and conformance cases.

## Copyright

Copyright and related rights waived via
[CC0](https://creativecommons.org/publicdomain/zero/1.0/).
