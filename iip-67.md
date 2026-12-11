```
IIP: 67
Title: BunkerNet — Permissionless Cryptographic Bounty Arena and Forkless Cipher Evolution
Author: Raullen Chai (@raullenchai)
Discussions-to: https://github.com/iotexproject/iips/pull/95
Status: Draft
Type: Standards Track
Category: Core
Created: 2026-12-04
Revised: 2026-12-11 (Draft 6)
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
   cryptographer, academic group, or protocol team can stake native units into
   an on-chain vault guarded by a candidate cipher—using zero-value proving-ground
   units on `BunkerNet` and real economic `IOTX` on Mainnet—with mandatory
   anti-honeypot soundness checks at creation and double-bound commit–reveal
   payouts, inviting global researchers and autonomous AI red-team agents to
   break the cipher and record a successful claim atomically, with the bounty
   released after its lock.
3. **Four-Tier Scheme Lifecycle and Rapid Circuit Breakers:** A unified
   per-scheme state machine (`SHADOW` -> `COMBINER_ONLY` -> `ACTIVE` ->
   `QUARANTINED`) governs `IIP-64` accounts, `IIP-65` staking bunkers, and
   `IIP-66` consensus subkeys, allowing compromised schemes to be quarantined in
   the evidence-accepting block under §5.4, subject to the per-role surviving
   `TIER_2_ANCHOR` floor.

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

* **BunkerNet Chain Profile (§2):** A domain-separated, zero-value public IoTeX
  adversarial proving ground (`BUNKERNET_EVM_CHAIN_ID = 4691`,
  `BUNKERNET_NATIVE_CHAIN_ID = 3`) running `IIP-66`, `IIP-65`, and `IIP-64` from
  genesis with all quantum-vulnerable elliptic-curve pairing and
  polynomial-commitment precompiles disabled (`BN254` `0x06..0x08`, `KZG` `0x0a`
  + `EIP-4844` `0x03`, `BLS12-381` `0x0b..0x11`) and `/iotex-pqtls/1.0.0`
  (`TLS 1.3 X25519MLKEM768` + RFC 9266 `EXPORTER-iotex-p2p-pq-v1` initiator-first
  mutual PQ authentication) enforced—distinct from IoTeX Mainnet (`4689`), which
  anchors the real-value economic promotion league alongside `IIP-68`.
* **Deterministic `RV64IM` Cipher Sandbox, `CipherRegistry`, and Pluggable Smart Accounts (§3):** Extends
  the `uint8` algorithm identifiers of `IIP-64` to a backward-compatible
  `uint16` namespace (`0x0001..0x00FF` native fast-paths, `0x0100..0x7FFF`
  governed pluggable schemes, `0x8000..0xFFFF` permissionless `BunkerNet` arena
  schemes) backed by deterministic, instruction-metered `RV64IM` bytecode at
  sandbox precompile `0x67000C`, plus the reference `PluggableCipherAccount`
  smart-account profile (§3.4) with normative stateful/OTS key-burn protection,
  and an on-chain PubKey-ID cache (§3.5) that lets large-key, compact-signature
  schemes (e.g., UOV, MAYO) be registered once and referenced by a deterministic
  32-byte `keyId`.
* **Permissionless Bounty Vaults (§4):** Defines `BountyVaultRegistry` with
  cryptanalytic games (`SIG_EUF_CMA`, `HASH_COLLISION`, legacy
  `HASH_SECOND_PREIMAGE`, and `CANONICAL_PREIMAGE`) plus delegate canaries, on-chain positive/negative creation self-tests to
  prevent unclaimable "fake verifier" honeypots, zero-allocation pre-decode
  canonical ABI validation, anti-sniping deposit eligibility, registrant-reserved
  qualified-vault slots (`128` total / `32` reserved), and a front-running-resistant
  two-phase commit–reveal claim flow with bounded quadratic bonds, at most 16
  concurrent unrevealed commits, and bounded permissionless cleanup of expired commits. Self-tests use a
  precommitted, finalized blockhash anchor; passing is not a soundness proof.
* **Scheme Lifecycle and Emergency Circuit Breaker (§5):** Defines normative
  graduation criteria (`SHADOW` -> `COMBINER_ONLY` -> `ACTIVE`), strictly isolates
  creator-keyed `VAULT_LOCAL` breaks from `SCHEME_WIDE` promotion disqualification
  and quarantine, and specifies an emergency `QUARANTINED` transition triggered
  by canonical `SCHEME_WIDE` evidence under §5.4—with a separate advisory
  `>= 17` (`17..24` active-seat degraded-committee) backstop and a per-role
  surviving `TIER_2_ANCHOR` floor—across `IIP-64`, `IIP-65`, and `IIP-66`
  without a client hard fork. Unilateral hybrid rotation is strictly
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

* **Cipher Authors & External Protocol Teams** deploy candidate verifiers
  permissionlessly on zero-value `BunkerNet`—with zero committee gatekeeping or
  cross-chain bridge risk—and stake real `IOTX` on Mainnet (paired with
  `IIP-68` `BountyGuard` staking buckets) to earn objective, collateral-and-time-denominated
  **Economic Proof-of-Resilience** (*IOTX-Days Survived*).
* **Cryptanalysts & AI Red-Team Agents** gain a 24/7 permissionless market with
  deterministic claim recording, locked payouts, cryptographic protection against
  mempool front-running, and finalized break proofs against which external
  research grants or Mainnet escrows can settle.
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
| `CONSTITUTIONAL_BURN_SINK` | `0x000000000000000000000000000000000000dEaD` | Irrecoverable anti-Sybil / griefing-deterrence burn sink (receives 100% of vetoed `PROMOTION_BOND`s, 90% of expired canary commit bonds, and 50% of expired ordinary vault commit bonds) |
| `MAX_MODULE_BYTES` | `131,072` (128 KiB) | Maximum `RV64IM` verifier blob size |
| `MAX_SANDBOX_MEM_BYTES` | `4,194,304` (4 MiB) | Maximum zero-initialized linear memory per sandbox invocation |
| `G_RV_BASE` | `2,500` gas | Base invocation overhead for `0x67000C` sandbox call |
| `G_RV_INST` | `1` gas | Per attempted instruction, except loads/stores cost 2 and DIV/REM families cost 8 |
| `G_RV_COPY_WORD` | `1` gas / 32 bytes | Copy code and input, rounded up once over their combined length |
| `G_RV_MEMORY_WORD` | `1` gas / 32 bytes | Charge all 4 MiB, including zero initialization, before execution |
| `MAX_SANDBOX_GAS_PER_BLOCK` | `5,000,000` Mainnet; `25,000,000` BunkerNet | Aggregate gas for all sandbox invocations, including creation tests |
| `ANCHOR_DELAY_BLOCKS` | `24` | Fixed delay from challenge reservation to its anchor |
| `MAX_SANDBOX_INPUT_BYTES` | `12,288` | Framed input length limit for sandbox ABI version 1 |
| `MAX_VERIFY_GAS_MAINNET` | `5,000,000` gas | Hard per-invocation sandbox gas cap on Mainnet |
| `MAX_VERIFY_GAS_BUNKERNET` | `25,000,000` gas | Hard per-invocation sandbox gas cap on `BunkerNet` |
| `MIN_BOUNTY_STAKE` | `10,000` native units (`10^22` Rau) | Minimum principal required to open a `BountyVault` (zero-value proving-ground units on `BunkerNet`; real economic `IOTX` on Mainnet, §2 / §5.4) |
| `MIN_LOCK_BLOCKS` | `1,036,800` (~30 days at 2.5s) | Minimum vault lock duration before creator expiry withdrawal |
| `MAX_ACTIVE_QV_VAULTS` | `128` | Maximum active qualified vaults tracked per scheme for bounded exposure accounting |
| `REGISTRANT_RESERVED_QV_SLOTS` | `32` | Active qualified-vault slots reserved exclusively for a scheme's original `registrant` (third-party creators capped at `96`) |
| `CLAIM_BOND` | `100` native units (`10^20` Rau) | Base anti-spam bond; `commitBreak` requires `CLAIM_BOND * (1 + k)^2`, refunded on valid reveal |
| `MAX_ACTIVE_COMMITS_PER_VAULT` | `16` | Maximum concurrent unrevealed commits per vault |
| `MIN_COMMIT_BLOCKS` | `24` blocks (~60s) | Minimum commit–reveal delay and scheme-registration-to-anchor delay |
| `MAX_REVEAL_BLOCKS` | `1,440` blocks (~1 hour) | Maximum reveal window after `commitBreak` before bond forfeiture |
| `CIRCUIT_BREAKER_QUORUM` | `17` (`floor(2*24/3) + 1`, strictly `> 2/3`) | Fixed supermajority quorum across `17..24` active epoch block-producing delegates (`17 <= activeCount <= 24`, rotated from 36 consensus delegates) for emergency `QUARANTINED` transition |
| `ANCHOR_ROLE_CONSENSUS_VOTE` | `1 << 0` (`0x01`) | Per-role `TIER_2_ANCHOR` floor bit for ephemeral BFT consensus votes/headers (e.g., `0x0030..0x003F`) |
| `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT` | `1 << 1` (`0x02`) | Per-role `TIER_2_ANCHOR` floor bit for online sub-root, epoch checkpoints, P2P auth, and Stage B+ quarantine (e.g., `0x0012`) |
| `ANCHOR_ROLE_COLD_ROOT` | `1 << 2` (`0x04`) | Per-role `TIER_2_ANCHOR` floor bit for offline cold-root custody (e.g., `0x0012`) |
| `GRADUATION_MIN_BLOCKS` | `6,220,800` (~180 days) | Minimum cumulative unbroken qualified survival before `COMBINER_ONLY` (and additional `ACTIVE`) eligibility |
| `PUBKEY_DOMAIN_TAG` | `"IOTEX_BUNKERNET_PUBKEY_V1"` | ASCII domain separator of the PubKey-ID cache identifier (§3.5) |
| `MAX_PUBKEY_BYTES` | `131,072` (128 KiB) | Maximum public key length accepted by `registerPubKey` (equal to `MAX_MODULE_BYTES`) |
| `G_PUBKEY_REGISTER_BASE` | `20,000` gas | Fresh-registration charge for the cache metadata word |
| `G_PUBKEY_STORE_BYTE` | `200` gas / byte | Linear storage charge per stored key byte on fresh registration (EVM code-deposit parity) |
| `G_PUBKEY_LOAD_BASE` | `2,100` gas | Per-lookup charge for reading a cache entry's metadata |
| `G_PUBKEY_LOAD_WORD` | `100` gas / 32 bytes | Per-word charge for loading cached key material |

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
   * `IIP-66` Roll-DPoS consensus lifecycle (supporting live 36-delegate / 24-active-producer epoch drills
     across Stage A guard binding, Stage B `ECDSA + XMSS` dual endorsements, and
     Stage C pure-hash cutover + hourly `SLH-DSA` checkpoints).
   * `IIP-65` Bunker Mode staking buckets and Co-Custody Vaults.
   * `IIP-64` precompile `0x64000B`, `PQKeyRegistry`, and `Type 0x05` envelopes.
   * **Quantum-Vulnerable Pairing & Polynomial-Commitment Precompile Sunset (`Height >= 1`):**
     Disable **all** quantum-vulnerable elliptic-curve pairing and polynomial-commitment
     precompiles on `BunkerNet` (`4691`) from genesis:
     * **BN254 (`alt_bn128`):** `0x06` (`ecAdd`), `0x07` (`ecMul`), and `0x08` (`ecPairing`);
     * **KZG & Blobs:** `0x0a` (`pointEvaluation`) and `EIP-4844` blob transactions (`0x03`);
     * **BLS12-381 (`EIP-2537`):** `0x0b..0x11` (G1/G2 arithmetic, MSM, pairing, and map-to-curve).
   * **Post-Quantum P2P Transport (`IIP-66 §8`):** Enforce **`/iotex-pqtls/1.0.0`**
     over TCP (`TLS 1.3` restricted to `X25519MLKEM768` hybrid post-quantum key
     exchange + RFC 9266 `EXPORTER-iotex-p2p-pq-v1` initiator-first mutual PQ
     authentication using `SLH-DSA-SHA2-192s` / `PEER_CERT` / P2P `XMSS`, with
     legacy classical TLS-only and `Noise` fallbacks disabled).
   * `IIP-67` `0x67000C` sandbox precompile, `CipherRegistry` (with permissionless
     `0x8000..0xFFFF` registration enabled), and `BountyVaultRegistry`.
3. **Two-Tier Economic & Deployment Profile (`BunkerNet` Proving Ground vs. Mainnet Economic League):**
   * **(a) `BunkerNet` (`BUNKERNET_EVM_CHAIN_ID = 4691`, `BUNKERNET_NATIVE_CHAIN_ID = 3`) — Zero-Value Open Adversarial Proving Ground:**
     Native on-chain gas and escrow units on `BunkerNet` carry **zero monetary value**
     (sponsored test gas, zero cross-chain bridge dependency, academic-friendly
     onboarding for researchers and autonomous AI red-team agents). Denominated
     stake and bond parameters (`MIN_BOUNTY_STAKE`, `CLAIM_BOND`, `PROMOTION_BOND`)
     enforce spam resistance, resource accounting, and exact conservation invariants
     on-chain. Real `USD`, `USDC`, or `IOTX` research grants and external bounties
     MAY settle off-chain or via Mainnet/EVM escrows against finalized `BunkerNet`
     `VaultBroken`, `CanaryBroken`, or `SchemeTierChanged` proofs.
   * **(b) IoTeX Mainnet (`EVM ChainID = 4689`, `Native ChainID = 1`, paired with `IIP-68` `BountyGuard` native staking buckets) — Economic Proof-of-Resilience League:**
     Mainnet carries real economic collateral at risk, where the constitutional
     `180,000,000` (`COMBINER`) and `540,000,000` (`ACTIVE`) IOTX-day promotion
     integrals measure genuine economic exposure. Because `BunkerNet` units carry
     zero monetary value, **cross-network promotion from `BunkerNet` to Mainnet is
     NEVER automatic** and MUST NOT enact Mainnet tiers without Mainnet's own
     authenticated constitutional, local readiness, per-role anchor-floor, and
     real-value economic exposure checks (§5.4). Non-normative rollout sequencing
     notes appear in *Informative Rollout Notes* below and are not consensus rules.

### 3. Deterministic `RV64IM` Cipher Sandbox and `CipherRegistry`

#### 3.1 `schemeId` Namespace Allocation

`IIP-67` widens algorithm identifiers to `uint16` while preserving 1-to-1
compatibility with the `uint8` identifiers allocated in `IIP-64` §4.1:

| Range | Authority | Semantics |
| :--- | :--- | :--- |
| `0x0000` | Reserved | Invalid / unset secondary slot in `CipherRegistry` (and `CLASSICAL_SECP256K1_TRANSITIONAL` solely in pre-Stage-B `< QConDualHeight` `IoTeX-IIP66-EpochValidatorSet-v1` snapshots, §5.3) |
| `0x0001 .. 0x00FF` | Core Protocol IIP | Zero-extended `IIP-64` `uint8` IDs (`SLH-DSA`, `ML-DSA`, `XMSS-SHA2_16_192 = 0x0030`); executed via native Go fast-paths in `0x64000B` |
| `0x0100 .. 0x7FFF` | On-Chain Governance | Forkless governed `RV64IM` cipher modules (enactable on Mainnet and `BunkerNet` without a hard fork; optionally promoted to native Go fast-paths in later client releases) |
| `0x8000 .. 0xFFFF` | Permissionless (`BunkerNet` only) | Sequential permissionless registration in `BunkerNet` `CipherRegistry`; MUST reject registration on Mainnet |

**Identifier width (`NARROW_SCHEME`).** Every logical account/registry `schemeId`
MUST be `uint16`; packed fields MUST use two bytes. Historical eight-bit numeric
assignments are zero-extended without changing their values. Native `uint32 algID`
containers (`IIP-65` / `IIP-66`) MUST remain four bytes and MUST be range-checked
(`<= 65535`) before mapping to `uint16`, never truncated; Solidity ABI words
remain 32 bytes and MUST reject nonzero high bits. Mode discriminators
(`ChallengeMode`, `polMode`) remain their specified width.

#### 3.2 Deterministic `RV64IM` Verifier Sandbox (`0x67000C`)

To allow arbitrary candidate signature and hash schemes to run deterministically
across `amd64` and `arm64` validators without CGO or floating-point divergence,
pluggable modules execute inside a deterministically resource-bounded **`RV64IM`
(64-bit RISC-V base integer + integer multiplication/division)** sandbox at
precompile `0x000000000000000000000000000000000067000C`:

1. **Permitted ISA:** Unprivileged `RV64I` + `M` standard extension only.
   Floating-point (`F`, `D`, `Q`), vector (`V`), atomic (`A`), and privileged
   CSR instructions are **prohibited**; encountering any prohibited or illegal
   opcode traps immediately.
2. **Division / Overflow Determinism:** Arithmetic wraps modulo `2^64`.
   Signed division truncates toward zero; remainder has the dividend's sign.
   `DIV` and `DIVU` with divisor zero return `0xffffffffffffffff`; `REM` and
   `REMU` return the dividend. `DIV(INT64_MIN,-1)` returns `INT64_MIN` and
   `REM(INT64_MIN,-1)` returns zero. The W forms apply these rules at 32 bits
   and sign-extend the result to 64 bits, including DIVUW and REMUW. Engines
   MUST handle exceptional operands before issuing native CPU division; host
   traps, floating-point division, and host-language floor division are invalid.
3. **Hermetic Isolation:** No host state, entropy, block headers, syscalls,
   floating point, atomics, or privileged state is available. The sole exit is
   `ECALL` with `a7=0`; `EBREAK` and other ECALLs trap. Only return values 0 and
   1 are valid. A successful rejection (0) is distinct from a trap.
4. **Sandbox ABI version 1:** Module bytes are raw little-endian 32-bit RV64IM
   instructions, entry PC `0x1000`, length a positive multiple of four, at most
   128 KiB. Compressed encodings are prohibited. Registers initially contain
   zero except `sp=0x400000`, `a0=0x21000`, `a1=inputLength`, `a2=0x24000`.
   Input is four `uint64_le` words `(selector, pubKeyLength, inputLength,
   auxLength)` followed immediately by the three byte strings, without padding
   or trailing bytes. The combined frame MUST fit `MAX_SANDBOX_INPUT_BYTES`.
   Selectors are VERIFY=1 and HASH=2; HASH requires empty pubKey and aux fields.
   VERIFY requires a 32-byte digest and registered key/signature length bounds.
   All unspecified bytes of the 4 MiB address space start at zero on every call.
   * `[0,0x1000)` is unmapped; `[0x1000,0x21000)` is read-only code storage.
     Only the actual module bytes are executable; PC MUST be four-byte aligned.
   * `[0x21000,0x24000)` is read-only input storage, never executable.
   * `[0x24000,0x400000)` is read/write heap and stack, never executable.
     HASH writes exactly 32 output bytes at `0x24000`; VERIFY uses `a0` only.
   All multi-byte accesses MUST be naturally aligned. Check the entire access
   range using non-wrapping arithmetic after architectural address calculation.
   Crossing the guard, memory limit, or a permission boundary traps. No writable
   byte may be executable; no invocation may observe another invocation's data.
5. **Metering:** Precharge `G_RV_BASE + ceil((codeBytes+frameBytes)/32) +
   MAX_SANDBOX_MEM_BYTES/32` before allocating, copying, or initializing memory.
   There is no later memory expansion fee: the full linear space is prepaid.
   Before each attempted instruction (including a trapping instruction and
   ECALL), charge 1 gas; loads/stores cost 2 instead; DIV/DIVU/REM/REMU and W
   forms cost 8 instead. Instruction fetch permission failures charge no new
   instruction. If a charge exceeds the remaining invocation budget, consume
   that remaining budget and fail without executing the operation. Other traps
   retain charges already incurred. Return `(success, valid, gasUsed)`; only
   successful execution can supply a positive or negative self-test result.
   The caller MUST enforce both the registered per-call ceiling and the network
   cap, reserve its ceiling from the aggregate block budget before each call,
   and refund unused gas to that budget afterward. Every nested creation/hash
   check counts separately. No wall-clock timeout is a consensus rule.
6. **Unified Dispatch:** All engines MUST use the same registered codeHash,
   ABI, result, trap semantics, and sandbox gas schedule. A native fast-path
   MUST NOT use a client-dependent gas price. Optional native acceleration is
   allowed only with consensus-equivalent metering and differential vectors;
   otherwise use the interpreter. Native IDs retain their separately specified
   consensus schedules. No gas or latency claim follows merely from an ISA cap.

Activation MUST publish repeatable worst-case benchmarks on supported ARM64 and
AMD64 validator profiles, including DIV-heavy loops, memory scans, initialization,
all creation calls, and aggregate block saturation. The aggregate execution budget
MUST fit within one second of the 2.5-second block interval on the slowest supported
profile, leaving time for other execution and consensus. If it does not, lower
limits by protocol configuration before activation. Hardware measurements are an
activation gate, never a nondeterministic run-time consensus input.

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

    event CriticalAnchorBreakAlert(uint16 indexed schemeId);

    /// @notice Emitted once, on the first registration of a cached public key (§3.5).
    event PubKeyRegistered(
        bytes32 indexed keyId,
        uint16 indexed schemeId,
        address indexed registrant,
        uint32 pubKeyLength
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

    /// @notice Register an unused governed ID; changing code or parameters requires a new ID.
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
        uint64 epoch,
        bytes32 validatorSetHash,
        uint64 quarantineNonce,
        uint64 deadlineBlock,
        bytes32 reasonHash,
        bytes[] calldata delegateSignatures
    ) external;

    function proveHashCollision(uint16 schemeId, bytes calldata m1, bytes calldata m2) external;
    function reserveCanonicalPreimage(uint16 schemeId) external returns (uint64 anchorBlock);
    function materializeCanonicalPreimage(uint16 schemeId) external returns (bytes32 canonicalSeed);
    // Encoded parameters MUST follow the exact versioned rules in section 5.4.
    function registerDelegateCanaryKey(uint16 schemeId, bytes calldata registration) external;
    function revealCanaryBreak(uint16 schemeId, bytes calldata committedProof) external;
    function proposePromotion(uint16 schemeId, SchemeTier targetTier, bytes32 reproBuildHash) external payable;
    function vetoPromotion(uint16 schemeId, bytes calldata boundAttestations) external;
    function finalizePromotion(uint16 schemeId) external;
    function expirePromotion(uint16 schemeId) external;
    function enactOptimisticPromotion(uint16 schemeId, bytes calldata finalizedReceipt) external;
    function finalizedBlock() external view returns (uint64);
    function getScheme(uint16 schemeId) external view returns (SchemeRecord memory);
    function getModuleCode(uint16 schemeId) external view returns (bytes memory);

    // On-chain PubKey-ID cache (§3.5).
    function registerPubKey(uint16 schemeId, bytes calldata pubKey) external returns (bytes32 keyId);
    function getPubKey(bytes32 keyId) external view returns (uint16 schemeId, bytes memory pubKey);
    function getPubKeyInfo(bytes32 keyId)
        external
        view
        returns (uint16 schemeId, uint32 pubKeyLength, uint64 registeredBlock);
    function verifyByKeyId(bytes32 keyId, bytes32 msgHash, bytes calldata sig) external view returns (bool);
}
```

Registration MUST reject zero/invalid kind, empty or oversized code, invalid
length bounds, and gas ceilings above the network cap or below invocation setup
cost. Scheme IDs never wrap or recycle. Kind, codeHash, code, ABI version,
length bounds, gas schedule, and registration height are immutable; an algorithm
revision requires a fresh ID. The §5.4 optimistic league is the only ordinary
SHADOW -> COMBINER -> ACTIVE path. No affirmative approval or audit-attestation
vote is required; objective qualification and the scoped H02 veto apply.
QUARANTINED is terminal. Constitutional anchor installation remains separate and
must preserve the conservative security floor and deployed recovery-key rules.
Existing references never silently change verifier. An entry alone cannot prove
that every affected user holds an available backup key.

#### 3.4 Reference Pluggable Cipher Smart Account Profile (`PluggableCipherAccount`)

To allow any registered native or `RV64IM` signature scheme (`uint16 schemeId`
in `0x0001..0xFFFF`) to authorize arbitrary EVM interactions without modifying
downstream contracts, `IIP-67` defines a reference smart-account profile
(`PluggableCipherAccount` + `CipherAccountFactory`):

1. **Standards-Compatible Deployment & Verification Routing:**
   * `CipherAccountFactory` deploys deterministic `CREATE2` 45-byte **`EIP-1167`
     minimal proxies** delegating to a locked `PluggableCipherAccount`
     implementation, alongside a factory-less singleton for **`EIP-7702`**
     delegated EOAs (`initialize` / `initializeWithEOASig`).
   * The account implements **`ERC-4337` v0.7** (`validateUserOp`, `execute`,
     `executeBatch` bound to canonical `EntryPoint`
     `0x0000000071727De22E5E9d8BAf0edAc6f37da032`), **`ERC-1271`**
     (`isValidSignature`), **`ERC-165`**, and **`ERC-721` / `ERC-1155`** receiver
     hooks, plus relayer-friendly direct execution (`executeWithCipher`,
     `executeBatchWithCipher`, `deployCreate2WithCipher`) and recovery-key cipher
     rotation (`rotateCipher`, `rotateRecovery`,
     `replaceQuarantinedRecoveryWithActive`).
   * Each account stores `(activeSchemeId, activePubKey)` and an optional
     `(recoverySchemeId, recoveryPubKeyHash)`. On every authorization check, the
     account hashes a domain-separated 32-byte SHA-256 digest binding
     `(uint64(block.chainid), address(this), nonce, payload)`, preflights scheme
     kind/tier/length bounds via **`CipherRegistry` (`0x670001`)**, and issues a
     `STATICCALL` to **`IIP-64` `PQVerifier` (`0x64000B`)**, which verifies native
     schemes (`0x0001..0x00FF`) directly or dispatches pluggable schemes
     (`0x0100..0xFFFF`) through **`0x670001` -> `0x67000C` (`RV64IM` sandbox)**.
     Standard Solidity contracts, tokens, and dApps therefore remain **100%
     signature-scheme agnostic**.
   * Accounts MAY instead bind a registered PubKey-ID cache entry
     (`activeKeyId`, **keyId-reference mode**, §3.5.5), in which case the
     account stores only the 32-byte `keyId` and verifies through
     `CipherRegistry.verifyByKeyId`; inline mode is unchanged.
2. **Normative Stateful & One-Time Signature (OTS) Key-Burn Protection:**
   * Candidate ciphers registered on `BunkerNet` frequently include **One-Time
     Signature (OTS)** constructions (e.g., Lamport, Winternitz `WOTS` /
     `WOTS-w16`) or **bounded-leaf stateful schemes** (e.g., small-tree `XMSS`).
     Signing two distinct digests with the same OTS key reveals secret hash-chain
     preimages and allows trivial forgery of subsequent transactions.
   * **Mandatory account invariant:** Any smart account or wallet binding an OTS
     or bounded-leaf stateful `schemeId` **MUST** enforce either:
     1. **Single-use public-key burn**—invalidating `activePubKey` immediately
        upon accepting a valid signature so a second transaction can never verify
        under the spent key; **or**
     2. **Atomic public-key rotation**—committing `nextPubKeyHash` (or
        `(nextSchemeId, nextPubKey)`) inside the signed intent, batch, or
        `UserOperation` digest and atomically updating `activePubKey` (and
        optionally `activeSchemeId`) in the same state transition upon
        verification; **or**
     3. **Monotonic leaf-index consumption**—for bounded-leaf Merkle schemes
        (`XMSS`), persisting the consumed leaf watermark on-chain and rejecting
        reused or exhausted leaf indices.
   * Because `ERC-1271` `isValidSignature` is `view` and cannot mutate on-chain
     storage, accounts using bare single-use OTS keys **MUST NOT** expose
     reusable `ERC-1271` signing under the active OTS key unless the signing
     wallet enforces strict offline key burn or delegates `ERC-1271` to a
     distinct stateless or multi-use key.

#### 3.5 On-Chain PubKey-ID Cache

Several post-quantum signature families pair compact signatures with large
public keys: compressed UOV (`uov-Ip-pkc`, a 43,576-byte public key with a
128-byte signature), MAYO (roughly 1.4–5.6 KB public keys with 0.2–1 KB
signatures), and other large-key multivariate and lattice constructions.
Resending such a key with every authorization dominates transaction size and
cost. `CipherRegistry` (`0x670001`) therefore provides a content-addressed,
write-once **PubKey-ID cache**. A key is registered once under a deterministic
32-byte `keyId`. Later verification and smart-account authorization carry only
the `keyId` and the compact signature.

##### 3.5.1 Identifier

```
keyId = keccak256(abi.encodePacked(PUBKEY_DOMAIN_TAG, uint16 schemeId, bytes pubKey))
      = keccak256("IOTEX_BUNKERNET_PUBKEY_V1" || uint16_be(schemeId) || pubKey)
```

`keyId` binds the scheme and every key byte, so one key registered under two
schemes yields two distinct entries. The identifier carries no chain ID. Each
network's registry is an independent instance, and identical
`(schemeId, pubKey)` pairs have the same `keyId` on every network.

##### 3.5.2 `registerPubKey`

`registerPubKey(schemeId, pubKey)` MUST:

1. Reject nonzero call value and state-changing invocation under `STATICCALL`,
   like every other non-view `CipherRegistry` method.
2. Reject `len(pubKey) == 0` and `len(pubKey) > MAX_PUBKEY_BYTES`.
3. Reject unless `schemeId` resolves to a registered `SIGNATURE` scheme whose
   tier is not `TIER_3_QUARANTINED` and
   `pubKeyMinBytes <= len(pubKey) <= pubKeyMaxBytes`.
4. Compute `keyId` per §3.5.1. If the entry already exists, return `keyId`
   with no state change and no event. Re-registration is idempotent and
   permitted for any caller.
5. Otherwise, store `(schemeId, len(pubKey), registeredBlock = block.number,
   pubKey)` and emit `PubKeyRegistered(keyId, schemeId, msg.sender,
   len(pubKey))`. The registrant gains no rights over the entry.

Entries are immutable and are never modified or deleted. Quarantining the bound
scheme keeps the entry readable but disables `verifyByKeyId` (§3.5.4).

`getPubKey(keyId)` returns `(schemeId, pubKey)` and `getPubKeyInfo(keyId)`
returns `(schemeId, pubKeyLength, registeredBlock)`. Both MUST revert for an
unknown `keyId`, and both MUST fail closed on malformed stored metadata or on a
stored length that disagrees with the metadata.

*Reference storage layout (informative):* the metadata word lives at
`keccak256("bn:pk:meta:" || keyId)` and encodes
`0x01 || uint16 schemeId || uint32 length || uint64 registeredBlock || 17 zero
bytes`. The key bytes are stored as length-prefixed 32-byte chunks. The length
lives at `K = keccak256("bn:pk:data:" || keyId)` and chunk `i` lives at
`keccak256(K || uint64_be(i))`.

##### 3.5.3 Gas Schedule

Let `G_CALL = 30,000 + 16 * len(input)` for state-changing methods and
`5,000 + 16 * len(input)` for view methods. This is the uniform per-call base
charge of `0x670001`. Let `words(n) = ceil(n / 32)`. Gas is determined before
execution from the current state:

| Method | Required gas |
| :--- | :--- |
| `registerPubKey` (fresh `keyId`) | `G_CALL + G_PUBKEY_REGISTER_BASE + G_PUBKEY_STORE_BYTE * len(pubKey)` |
| `registerPubKey` (existing `keyId`) | `G_CALL + G_PUBKEY_LOAD_BASE` |
| `getPubKey` | `G_CALL + G_PUBKEY_LOAD_BASE + G_PUBKEY_LOAD_WORD * words(len)` |
| `getPubKeyInfo` | `G_CALL + G_PUBKEY_LOAD_BASE` |
| `verifyByKeyId` | `G_CALL + G_PUBKEY_LOAD_BASE + G_PUBKEY_LOAD_WORD * words(len) + V` |

`len` is the registered key length, or `0` for an unknown `keyId`. The storage
charge applies whenever the `keyId` is absent, including inputs that are later
rejected. This prices oversized or invalid submissions at their full storage
cost, so they cannot serve as a cheap denial-of-service vector. `V` is exactly
the verification gas that `0x64000B` meters for the same
`(schemeId, pubKey, msgHash, sig)`: the native fast-path fixed cost, or the
`RV64IM` sandbox gas (setup plus instructions, capped by `maxVerifyGas` and the
network cap). `V` is drawn from the same aggregate `MAX_SANDBOX_GAS_PER_BLOCK`
budget and is debited once across gas estimation and execution. If the
`keyId` is unknown or the bound record is unusable, `V = G_RV_BASE`.

A fresh 128 KiB registration therefore costs about 28.4M gas of registry
execution gas, and a 43,576-byte compressed UOV key costs about 9.5M. Both
figures exclude transaction intrinsic and calldata gas, and both are paid once.
Loading that UOV key later costs `2,100 + 1,362 * 100 = 138,300` gas, and the
transaction carries 32 bytes instead of 43,576. `MAX_PUBKEY_BYTES` is a
consensus ceiling. Network transaction-payload limits, such as IoTeX's 48 KiB
execution-data cap, can bound direct registration from an externally owned
account below that ceiling. A chunked multi-transaction upload path is out of
scope for this revision.

##### 3.5.4 `verifyByKeyId`

`verifyByKeyId(keyId, msgHash, sig)` loads the cached `(schemeId, pubKey)` and
verifies `sig` over the 32-byte `msgHash`, passed exactly as the `0x64000B`
message field. It MUST:

* revert for an unknown `keyId`;
* revert if the bound scheme is missing, is not `SIGNATURE`, is
  `TIER_3_QUARANTINED`, or if `len(pubKey)` or `len(sig)` (including an empty
  `sig`) lies outside the scheme's registered bounds;
* revert on a sandbox trap or call-gas exhaustion;
* otherwise return `true` or `false` as the verifier decides, without reverting
  for a well-formed invalid signature.

The result and the verification gas MUST equal those of `0x64000B` on the
inline `(schemeId, pubKey, msgHash, sig)`. The only difference is that the key
does not travel in the `0x64000B` frame and so is not bound by that frame's
two-byte length field. `verifyByKeyId` adds no verifier and lifts no verifier
limit. A cached key is verifiable only when its bound scheme's registered bounds
and execution engine accept it. In particular, sandbox ABI version 1 bounds
VERIFY framing to `MAX_SANDBOX_INPUT_BYTES`, so `RV64IM` modules can verify keys
up to roughly 12 KiB (e.g., MAYO). Larger keys, such as compressed UOV, require
either a native fast-path `schemeId` whose record admits them or a future
sandbox ABI revision with a dedicated key window. The cache is the shared
storage and reference layer for both.

##### 3.5.5 `PluggableCipherAccount` keyId-Reference Mode

The reference account (§3.4) supports binding a cached key instead of an inline
key:

1. **Storage:** `bytes32 activeKeyId` is appended after `activePubKey`, and
   all existing slots are unchanged. A nonzero `activeKeyId` selects keyId mode,
   with `activePubKey` empty. A zero `activeKeyId` selects inline mode.
2. **Initialization:** `initializeWithKeyId(bytes32 keyId, uint16
   recoverySchemeId, bytes32 recoveryPubKeyHash)` uses the same authorization
   as `initialize`: the factory, or the account itself for `EIP-7702`
   self-delegation. The account resolves `schemeId` via `getPubKeyInfo`. An
   unknown `keyId` reverts with `unregistered keyId`. The bound scheme MUST be
   a usable signature scheme: kind `SIGNATURE`, not `UNREGISTERED` or
   `QUARANTINED`,
   `0 < pubKeyMinBytes <= pubKeyMaxBytes <= MAX_PUBKEY_BYTES`, and
   `0 < sigMaxBytes <= 65535`. The cached length MUST lie within the bounds.
   `activeSchemeId` is set to the bound scheme, and the account emits
   `AccountInitializedWithKeyId(activeSchemeId, activeKeyId, recoverySchemeId,
   recoveryPubKeyHash)`.
3. **Factory:** `computeAddressWithKeyId(keyId, recoverySchemeId,
   recoveryPubKeyHash, userSalt)` and `createAccountWithKeyId(...)` deploy the
   same `EIP-1167` clone with
   `salt = keccak256(abi.encode(keccak256("IOTEX_BUNKERNET_KEYID_ACCOUNT_V1"),
   keyId, recoverySchemeId, recoveryPubKeyHash, userSalt))`. The 32-byte tag
   in the first word domain-separates these salts from inline-mode salts.
   Creation emits `AccountCreatedWithKeyId(account, schemeId, keyId,
   recoverySchemeId, recoveryPubKeyHash, userSalt)`.
4. **Verification:** in keyId mode, every active-key authorization check uses
   the unchanged §3.4 digests. These checks are `executeWithCipher`,
   `executeBatchWithCipher`, the deploy entry points, `validateUserOp`,
   `isValidSignature`, and `replaceQuarantinedRecoveryWithActive`. Each one
   preflights the scheme with `MAX_PUBKEY_BYTES` in place of the inline
   `65535` key cap. It then issues
   `STATICCALL 0x670001.verifyByKeyId(activeKeyId, digest, sig)` with
   `maxVerifyGas + 50,000 + G_PUBKEY_LOAD_BASE + G_PUBKEY_LOAD_WORD *
   words(pubKeyMaxBytes) + 16 * (len(sig) + 164)` gas, computed without the
   `GAS` opcode. A revert or a return other than a 32-byte word equal to `1`
   is an invalid signature.
5. **Rotation:** `rotateCipherToKeyId(bytes32 newKeyId, uint64 deadline,
   bytes recoveryPubKey, bytes recoverySig)` is authorized by the recovery key
   over
   `sha256("IOTEX_BUNKERNET_ROTATE_KEYID_V1" || uint64_be(chainid) ||
   address(this) || uint64_be(nonce) || newKeyId || uint64_be(deadline))`.
   It consumes the nonce before verification. It sets `activeSchemeId` to
   `newKeyId`'s bound scheme and `activeKeyId = newKeyId`, deletes
   `activePubKey`, and emits `CipherRotatedToKeyId(nonce, oldSchemeId,
   newSchemeId, newKeyId)`. An unregistered `newKeyId` reverts. Inline
   `rotateCipher` clears `activeKeyId`, so either rotation switches modes
   atomically. Recovery keys remain inline and hash-committed.
6. **OTS interaction:** a cache entry cannot be revoked or burned. For OTS or
   bounded-leaf schemes, the §3.4 key-burn obligation is met at the account
   level by rotating `activeKeyId` away atomically. Accounts MUST NOT rely on
   cache-entry revocation.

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
         "IoTeX-BunkerNet-EUFCMA-v3" ||
         uint64_be(evmChainId)       ||
         bytes20(BOUNTY_VAULT_ADDR)  ||
         uint16_be(schemeId)         ||
         uint8(MODE_SIG_EUF_CMA)     ||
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

All transcript tags are literal ASCII without a NUL terminator. Integers have
exactly the stated width, unsigned big-endian; out-of-range values MUST revert
before casting. Addresses are exactly 20 bytes and hashes/salts exactly 32 bytes.
`keccak256` means legacy Keccak-256, not NIST SHA3-256. Scheme IDs use two bytes,
including zero-extended native IDs. EVM chain ID 4691 encodes as
`0000000000001253`; native chain ID 3 encodes as `00000003`. Native envelopes
remain in their own IIP-65/66 domains and MUST NOT be accepted as EVM transcripts.

Collision payloads MUST be the unique canonical Solidity `abi.encode(bytes,bytes)`
encoding: first offset 64, second offset immediately after the padded first tail,
32-byte lengths, zero padding, no overlapping tails or trailing bytes. Decode,
validate 1..4096-byte bounds, re-encode, and require byte equality. Second-preimage
payloads are raw bytes with no ABI wrapper. Both HASH evaluations MUST succeed;
two failing calls MUST NOT be treated as equal hash outputs. Signature bytes MUST
meet registered bounds and the scheme's canonical encoding rules.

**Zero-allocation pre-decode canonical ABI frame validation:** Before hashing
calldata, allocating heap slices, unpacking dynamic tuples, or admitting any
invocation into `RV64IM` (`0x67000C`) or native signature verification,
`CipherRegistry` (`0x670001`), `BountyVaultRegistry` (`0x670002`), and
`0x67000C` MUST execute a zero-allocation structural ABI pre-validation pass over
the raw input frame. This pass MUST enforce the maximum ABI payload bound
(`<= 640 KiB` + 4-byte selector), 32-byte word alignment, monotonic
non-overlapping dynamic head offsets, bounded dynamic array lengths (`<= 24` for
delegate quorum arrays), zero-padded unused high bytes on narrow static types
(`uint8`/`uint16`/`uint32`/`uint64`/`address`/`bool`), zero-padded trailing
bytes on `bytes`/`string` tails, bounded nesting depth, and exact byte-length
consumption, rejecting malformed frames before any allocation, hashing, or VM
admission.

#### 4.2 Creation Checks and Precommitted Anchors

Creation MUST require the correct registered kind, public code availability
(or a specified native implementation), at least MIN_BOUNTY_STAKE, and
`lockUntilBlock >= block.number + MIN_LOCK_BLOCKS`, with checked height arithmetic.
Quarantined schemes cannot create new vaults. Bounds are checked before byte
mutation, allocation, or sandbox execution; signature vectors cannot be empty.

Before its anchor exists, a creator MUST call `reserveChallenge(configHash)`.
The reservation key is `(creator, configHash)` and records immutable height R;
its anchor is exactly `R + ANCHOR_DELAY_BLOCKS`, never caller-selectable afterward.
For the v3 core configuration, configHash is SHA256 of the fixed-width concatenation
`uint16_be(schemeId) || bytes20(creator) || uint64_be(lockUntilBlock) || uint8(mode)
|| uint32_be(pubKey.length) || pubKey || uint32_be(seedInput.length) || seedInput`.
Unused fields MUST be empty. Corpus metadata is informational, grants no verifier
capability, and MUST be fixed when creation succeeds. A successful creation consumes
the reservation once. Repeat reservations for the same creator/configuration revert.
All registration dependencies MUST precede R; native schemes use registeredBlock=0.
Reservation storage requires ordinary transaction/storage gas and is not a randomness
beacon: parallel identities, registrations, and reservations remain possible.

Both creation methods MUST require `registeredBlock + 24 <= anchorBlock`,
`anchorBlock == R + 24`, `1 <= block.number-anchorBlock <= 256`, a nonzero canonical
BLOCKHASH, and `anchorBlock <= CipherRegistry.finalizedBlock()`. The latter is a
consensus-authenticated finalized height exposed by the native registry, not an
oracle supplied by the caller. Age 256 is valid; age 257 and age zero are invalid.
If finality has not advanced before the lookup expires, creation fails and a fresh
configuration reservation is needed. A fixed delay alone MUST NOT be described as
proof of finality. Clients MUST roll back reservations, vaults, commits, telemetry,
and credits together on canonical-chain reorganization; never cache results by
height alone across different block hashes.

For SIG_EUF_CMA, derive two distinct digests:
```text
testDigestA = SHA256("IoTeX-IIP67-SelfTest-A-v3" || bytes32(blockhash(anchorBlock))
    || uint64_be(evmChainId) || bytes20(CIPHER_REGISTRY_ADDR)
    || uint16_be(schemeId) || keccak256(challengePubKey))
testDigestB = SHA256("IoTeX-IIP67-SelfTest-B-v3" || bytes32(blockhash(anchorBlock))
    || uint64_be(evmChainId) || bytes20(CIPHER_REGISTRY_ADDR)
    || uint16_be(schemeId) || keccak256(challengePubKey))
```
Both supplied signatures MUST successfully verify. Two independent negative calls
MUST successfully return 0: flip bit 0 of testDigestA[0] with its signature unchanged;
then flip bit 0 of testSigA[0] with its digest unchanged. A trap or out-of-gas result
MUST reject creation, including during a negative test.

For HASH_COLLISION, use `effectiveSeed = blockhash(anchorBlock) || seedInput`;
for HASH_SECOND_PREIMAGE, use seedInput and store its hash as targetHash. Seed input
is 1..4096 bytes; the collision self-test input can be 4128 bytes. Hash the chosen
input twice successfully and require equal results, then require a successful,
different result after flipping bit 0 of its first byte. Pin codeHash and all
verification parameters into the vault at creation.

These are finite sanity checks, not proofs of soundness, unforgeability, or the
absence of secret keys. A predicate-gated verifier can pass both positive and
negative samples and reject other digest classes. Creator-selected keys or
reservations and proposer-controlled block contents introduce selection bias.
The protocol MUST NOT use an 8-bit sample as a cryptographic security parameter
or map bytes modulo 24 and call the result uniform (16 residues have 11 preimages,
8 have 10). No new delegate-selection rule is introduced here. Where uniform
sampling is required by another protocol, use that protocol's independently
specified entropy and rejection sampling. Audit and key-generation provenance
are required for qualification; self-tests alone never certify resilience.

#### 4.3 Commit–Reveal, Locked Awards, and Bounded Cleanup

1. `commitBreak` requires ACTIVE and `block.number < lockUntilBlock`. First
   prune expired unresolved commits, scanning at most 16 live slot records.
   Let k be the resulting live count; require k<16, one live commit per address,
   and exact bond `CLAIM_BOND*(1+k)^2`. Store bondPaid and a monotonically
   increasing uint64 commit ID with checked overflow. No historical list scan
   is permitted in consensus execution. There is still paid capacity denial:
   16 identities can occupy every slot until their deadlines. No finite bonded
   queue guarantees admission against an adversary willing to replenish it.
   ```text
   commitHash = keccak256(
       "IoTeX-BunkerNet-Commit-v3" || uint64_be(evmChainId)
       || bytes20(BOUNTY_VAULT_ADDR) || uint16_be(schemeId) || uint8(mode)
       || uint64_be(vaultId) || bytes20(msg.sender) || bytes32(salt)
       || keccak256(proofPayload))
   ```
2. `revealBreak` requires ACTIVE, unresolved commit owned by msg.sender, an
   exact matching commitment, and inclusive window `[commitBlock+24,
   commitBlock+1440]`. A pre-expiry commit remains revealable after lock expiry.
   Any mature valid commit may win; an earlier unrevealed commitment MUST NOT
   block another valid reveal. This removes FIFO head-of-line denial, but is
   transaction-order settlement, not proof of first discovery. Invalid proofs
   revert without consuming the commit or modifying balances. All arithmetic
   and verifier checks MUST complete before state changes; external transfers
   use pull credits after effects, with reentrancy protection.
3. On success, atomically mark BROKEN, record winner and brokenBlock, apply
   scheme-level effects strictly according to §5.4 evidence scope (for
   `VAULT_LOCAL` modes `MODE_SIG_EUF_CMA` and legacy `MODE_HASH_SECOND_PREIMAGE`,
   settle ONLY that vault and stop its own future exposure accrual without
   setting `schemeBroken`, invalidating other vaults' exposure, or cancelling a
   pending `proposePromotion`; for `SCHEME_WIDE` modes `MODE_HASH_COLLISION` and
   `MODE_CANONICAL_PREIMAGE`, additionally set `schemeBroken = true` and trigger
   automatic quarantine), refund the winning bond, and resolve every
   other slot (at most 15). Refund unexpired losing bonds in full; for expired losing bonds,
   credit `sweeper = floor(bondPaid / 10)` (10%) to the transaction caller,
   `bountyShare = floor((bondPaid * 4) / 10)` (40%) into `bountyBalance`, and burn the remaining
   `bondPaid - sweeper - bountyShare` (50%) irrecoverably to `CONSTITUTIONAL_BURN_SINK`
   (`0x000000000000000000000000000000000000dEaD`), preventing vault creators from recycling
   self-slashed queue-saturation bonds while preserving exact `D = B + E + U + P_bond + C + P`
   accounting. Then move the entire `bountyBalance` to `winnerEscrow` and clear `bountyBalance`. Principal,
   top-ups, and forfeiture proceeds MUST NOT be released before lockUntilBlock,
   regardless of winner identity. Creator-controlled addresses are indistinguishable
   from independent claimants; banning only the creator address is insufficient.
   `releaseAward` credits the stored winner exactly once at or after lockUntilBlock.
   This intentional payout delay preserves the lock even for a known-key self-claim.
4. Anyone may prune or sweep at `block.number > commitBlock+1440`. At equality
   reveal is still valid and sweeping MUST revert. Resolve each slot once; credit
   `sweeper = floor(bondPaid / 10)` (10%) to the sweeper,
   `bountyShare = floor((bondPaid * 4) / 10)` (40%) to `bountyBalance`, and the remaining
   `bondPaid - sweeper - bountyShare` (50%) to `CONSTITUTIONAL_BURN_SINK`
   (`0x000000000000000000000000000000000000dEaD`) as an irrecoverable anti-Sybil burn.
   Expiry alone does not write state. `commitBreak` and `withdrawExpiredVault`
   MUST perform this bounded cleanup themselves before inspecting the live count.
   A BROKEN vault has no unresolved slots, so no later sweep can strand funds there.
5. Creator withdrawal requires ACTIVE, `block.number >= lockUntilBlock`, and no
   live commits after cleanup. Mark WITHDRAWN and clear the balance before crediting
   the creator. A last possible commit at lockUntilBlock-1 expires strictly at
   lockUntilBlock+1440, giving a finite worst-case withdrawal height if no break
   succeeds. Top-ups require ACTIVE, pre-expiry height, positive value, and checked
   accounting; they inherit the original lock and create no extra survival clock.
6. **Anti-sniping deposit eligibility for shared/co-funded vaults:** Where a
   deployment enables shared or co-funded break-side backing pools on a vault
   (e.g., co-funded attacker-side pools settling on `VaultBroken`), each deposit
   MUST record its `depositBlock` and ONLY participates in break payout
   distribution if `depositBlock < winningCommitBlock` (or, for direct commitless
   verification tickets without a prior commit slot, `brokenBlock - depositBlock
   >= MIN_COMMIT_BLOCKS = 24`). Any deposit made at or after `winningCommitBlock`
   MUST be excluded from break payout distribution and refunded in full,
   preventing mempool or reveal-window sniping once a break commitment is visible.

All balances, including bonds, awards and credits, MUST use checked uint256
accounting. At every successful transition, cumulative deposits equal held bounty
balances plus winner escrows plus unresolved bonds plus pull credits plus completed
payments. No terminal vault may acquire new bountyBalance or unresolved bonds.
A failed transaction MUST revert cleanup and accounting effects atomically.

#### 4.3.1 Qualified Survival Accounting

`survivedBountyBlocks(vaultId)` counts qualified half-open exposure clipped at
lock, break, withdrawal and quarantine. The scheme-level union and capped
Rau-block integral in §5.4 are the sole promotion measurements. Qualification
uses §5.4 deterministic creation predicates, without a discretionary approval
attestation. Existing Draft 3 qualified intervals retain their original start.

**Vault-local isolation (anti-self-break griefing):** Creator-keyed and
creator-seeded `VAULT_LOCAL` modes (`MODE_SIG_EUF_CMA (0x01)`, legacy
`MODE_HASH_SECOND_PREIMAGE (0x03)`) allow any third party to open a vault for
someone else's registered scheme using the attacker's own freshly generated
keypair (or planted weak seed) and immediately self-break it. Consequently, a
`VAULT_LOCAL` break MUST settle ONLY that vault's escrow (marking that vault
`BROKEN` and halting that vault's own future exposure accrual) and **MUST NOT**
set `schemeHistoricalBreak` / `schemeBroken`, invalidate other vaults' qualified
exposure, quarantine the scheme, or cancel a pending `proposePromotion`. ONLY
`SCHEME_WIDE` breaks (`MODE_HASH_COLLISION (0x02)`, `MODE_CANONICAL_PREIMAGE
(0x04)`, or `>= 8` distinct delegate canary breaks in one cohort) set
`schemeBroken`, permanently disqualify promotion, cancel pending promotions, and
trigger automatic quarantine (§5.4). Historical telemetry remains visible.

**Active qualified-vault slot reservation (anti-slot-griefing):** To bound
per-scheme exposure tracking without allowing third parties to exhaust a scheme's
survival capacity, each scheme caps its live tracked set at
`MAX_ACTIVE_QV_VAULTS = 128` active qualified vaults (after retiring expired or
settled vaults via bounded checkpoint advancement `advanceExposure`). Of those
`128` slots, **`REGISTRANT_RESERVED_QV_SLOTS = 32`** slots are reserved
exclusively for the scheme's original `registrant`; non-registrant third-party
creators are capped at **`96`** active qualified-vault slots
(`MAX_ACTIVE_QV_VAULTS - REGISTRANT_RESERVED_QV_SLOTS`). Any third-party
qualified vault creation that would exceed `96` active third-party slots (or any
creation exceeding `128` total active slots after expiry retirement) MUST revert.

#### 4.4 `BountyVaultRegistry` Interface

```solidity
// SPDX-License-Identifier: CC0-1.0
pragma solidity ^0.8.24;

interface IBountyVaultRegistry {
    enum ChallengeMode {
        NONE,
        SIG_EUF_CMA,
        HASH_COLLISION,
        HASH_SECOND_PREIMAGE,
        CANONICAL_PREIMAGE // 0x04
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
        uint256       bountyBalance;
        uint64        createdBlock;
        uint64        lockUntilBlock;
        bytes32       pinnedCodeHash;
        uint64        brokenBlock;
        address       winner;
        uint256       winnerEscrow;
        bytes32       qualificationCommitment;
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
        uint256 initialBounty,
        uint64 lockUntilBlock
    );

    event BountyToppedUp(uint64 indexed vaultId, address indexed contributor, uint256 amount, uint256 newTotal);
    event BreakCommitted(uint64 indexed vaultId, uint64 indexed commitId, address indexed claimant, bytes32 commitHash);
    event VaultBroken(uint64 indexed vaultId, uint16 indexed schemeId, address indexed winner, uint256 payout);
    event VaultWithdrawn(uint64 indexed vaultId, address indexed creator, uint256 amount);

    function reserveChallenge(bytes32 configHash) external returns (uint64 anchorBlock);

    /// @notice Enforce reservation, finality, registration delay, and anchor age in [1,256].
    /// @dev Require correct kind, minimum principal/lock, nonempty vectors, and pinned codeHash.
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

    /// @notice Enforce the same reservation, finality, and 256-block anchor rules as §4.2.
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

    /// @notice Prune expired slots; require ACTIVE, pre-expiry height, and k < 16.
    /// @dev One active commit per address/vault; require CLAIM_BOND * (1 + k)^2,
    /// store the exact commit.bondPaid, and increment the active counter.
    function commitBreak(uint64 vaultId, bytes32 commitHash) external payable returns (uint64 commitId);

    /// @notice Require ACTIVE, caller-owned matching commit, valid proof, and the §4.3 window.
    /// @dev Mark BROKEN, settle all slots, refund bonds, escrow bounty until the lock expires.
    function revealBreak(
        uint64  vaultId,
        uint64  commitId,
        bytes32 salt,
        bytes   calldata proofPayload
    ) external;

    /// @notice Sweep an unresolved commit only after commitBlock + MAX_REVEAL_BLOCKS.
    /// @dev Resolve once; burn 50% (remainder) of commit.bondPaid to CONSTITUTIONAL_BURN_SINK (0x...dEaD),
    /// add 40% to bountyBalance, pay 10% to sweeper, and decrement the counter.
    /// Terminal vaults have no unresolved commits.
    function slashExpiredCommit(uint64 vaultId, uint64 commitId) external;

    /// @notice Creator only; require ACTIVE, block.number >= lockUntilBlock,
    /// and no live commits after automatic bounded pruning of expired slots.
    /// @dev Mark WITHDRAWN before transferring the bounty balance.
    function withdrawExpiredVault(uint64 vaultId) external;

    function pruneExpiredCommits(uint64 vaultId) external;
    function releaseAward(uint64 vaultId) external;
    function schemeSurvivedBountyBlocks(uint16 schemeId) external view returns (uint256);
    function survivedBountyBlocks(uint64 vaultId) external view returns (uint256);
}
```

### 5. Four-Tier Scheme Lifecycle and Emergency Circuit Breaker

#### 5.1 Lifecycle State Transitions

```text
SHADOW -- objective gates + 403,200-block unvetoed window --> COMBINER
COMBINER -- additional 180-day exposure + unvetoed window --> ACTIVE
Any live tier -- canonical scheme-wide evidence --> QUARANTINED
Any live tier -- >= 17 advisory circuit breaker --> QUARANTINED
Last per-role ANCHOR -- valid canonical evidence --> CriticalAnchorBreakAlert
```

All edges obey §5.4. COMBINER requires ANCHOR AND NewCipher. ANCHOR is never
an optimistic target; its separate constitutional admission preserves §5.3.

#### 5.2 Normative Enforcement Across `IIP-64`, `IIP-65`, and `IIP-66`

Every protocol verification path MUST consult `CipherRegistry.getScheme(schemeId).tier`
at the executing block height:

| Protocol Consumer | `TIER_0_SHADOW` | `TIER_1_COMBINER` | `TIER_2_ACTIVE` | `TIER_2_ANCHOR` | `TIER_3_QUARANTINED` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`BunkerNet` `BountyVault`** | Allowed | Allowed | Allowed | Allowed | New vaults rejected; existing vaults keep pinned verifier for claims and withdrawals |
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

* **Tier timing (`TIER_TIME`):** Consensus witnesses for height `H` MUST use
  historical parent state `H - 1`; tier transitions executed in `H` affect `H + 1`
  witnesses. User, registry, and bucket actions MUST use state at their serial
  execution position, including earlier transactions in the same block. Emergency
  signer identity/key selection MUST use `§5.3`'s epoch snapshot with the separately
  required live-authority check. No later transition may retroactively invalidate an
  already accepted `H` witness.
* **Consumer capabilities (`CONSENSUS_CAPABILITY`, `GUARD_CAPABILITY`):** Tier
  eligibility MUST be intersected with the consuming native module's activated
  capability version, allowed algorithm/parameter set, and witness format. A
  `COMBINER` requires an explicit versioned `AND` bundle and verification of both
  legs. Current single-guard/single-PQ-signature profiles MUST reject unsupported
  combiners and `ACTIVE` variants; `IIP-66` Stage B's classical-plus-XMSS witnesses
  do not enable an arbitrary two-PQ-scheme bundle. Registry promotion alone MUST
  NOT activate a native capability.

#### 5.3 Rapid Self-Healing via `quarantineScheme`

For off-chain cryptanalytic advisories about a scheme S, retain this
pre-incident circuit breaker (sharing the exact normative snapshot contract with
`IIP-66 §6.1`). Canonical evidence instead follows §5.4 without
a vote; an ordinary local VaultBroken event is not scheme-wide evidence:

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
   The executing `CipherRegistry` MUST require its own chain/address, immutable
   `codeHash`, current epoch/snapshot, next valid per-scheme `quarantineNonce`, and
   `block.number <= deadlineBlock`; reject duplicates/nonmembers and stale fields;
   require at least 17 distinct identities from the 24 active epoch block-producing delegates (rotated each epoch from the 36 consensus delegates, or `17..24` active seats under `IIP-66` degraded-committee rules); and
   increment `quarantineNonce` atomically on success. New actions MUST NOT accept
   the v1 digest.

2. **Epoch-start snapshot and `IoTeX-IIP66-EpochValidatorSet-v1` hash.** Install an
   authenticated epoch-start identity, key, and stage snapshot before the epoch's first
   transaction. Slots MUST use consensus-installed order, never signature arrival order:
   ```text
   validatorSetHash = keccak256(
       "IoTeX-IIP66-EpochValidatorSet-v1" || uint64_be(epoch)
       || uint8(activeCount)
       || concat_{slot=0..activeCount-1}(
            uint8(slot) || bytes20(operatorAddr)
            || uint16_be(quarantineAuthAlgId)
            || bytes32(quarantineAuthKeyHash)))
   ```
   `activeCount` represents the epoch's active block-producing seats rotated from
   the 36 consensus delegates (`17 <= activeCount <= 24`, `24` in steady state;
   matching `IIP-66` Draft 4 `B4(b)` degraded-committee rules with fixed quorum
   `17`). In fixed 24-slot runtime snapshots, any empty/inactive slot MUST be
   zeroed (`operatorAddr = 0x0`, `quarantineAuthAlgId = 0`, empty
   `authPubKey`) and MUST be rejected if referenced by a signature; all non-zero
   `operatorAddr` values MUST be distinct and at least `17` slots MUST be active.
   `quarantineAuthKeyHash = keccak256(canonicalPublicKeyBytes)`, where classical public
   keys use 65-byte uncompressed SEC1 encoding and `SLH-DSA-SHA2-192s` uses its canonical
   48-byte encoding. The installed stage selects exactly one quarantine-authority role
   per active slot. Stage and complete key bytes MUST be authenticated snapshot metadata;
   `validatorSetHash` commits to the selected authority projection and MUST NOT be aliased
   to `nextEpochCommitteeRoot` or a mutable parent-state key lookup. An executing action
   MUST additionally reject currently revoked or quarantined authority; pinning is not a
   bypass. Old-epoch attestations expire at the epoch boundary even if the same identities
   recur. Stage changes affecting this profile MUST occur at an epoch boundary.

3. **Stage B+ (`QConDualHeight`) signing (`0x0012` pure FIPS 205) and pre-Stage-B transition (`0x0000` EIP-191).**
   * **Stage B+ (`QConDualHeight`) signing:** At and after `IIP-66` Stage B
     (`QConDualHeight`), every epoch snapshot MUST select `quarantineAuthAlgId = 0x0012`
     (`SLH-DSA-SHA2-192s`) and each active delegate's authenticated `consensusSubRootPK`.
     Reject `0x0000` without fallback, including otherwise well-formed attestations
     created before the boundary. Require at least `17` distinct active members of
     the `17..24`-active-member snapshot (rejecting empty/inactive zeroed slots)
     using FIPS 205 **pure** `SLH-DSA-SHA2-192s` over the 32-byte
     `D`, with the exact **22-byte** ASCII context `IoTeX-PQ-Quarantine-v1` (outer FIPS
     context framing begins `0x00 || 0x16 || ctx`). Reject hash/prehash mode
     substitutions and consensus XMSS leaf signatures for this backstop. Any successor
     algorithm requires a separately activated profile.
   * **Pre-Stage-B (`< QConDualHeight`) transition:** Strictly before `QConDualHeight`
     (including `BunkerNet` prior to Stage B and Stage A `QConGuardHeight`), the
     snapshot MUST set `quarantineAuthAlgId = 0x0000` (`CLASSICAL_SECP256K1_TRANSITIONAL`,
     intentionally outside the `0x0001..0xFFFF` PQ `schemeId` range so it shares a
     single unified `uint16` field with `0x0012 = SLH-DSA-SHA2-192s` without colliding
     with `0x0001 = ML-DSA-44`). For an unambiguous EIP-191 profile, signatures MUST
     authenticate `keccak256(0x19 || ASCII("Ethereum Signed Message:\n32") || D)`, where
     `\n` denotes the single byte `0x0a`. Encode signatures as `r(32) || s(32) || v(1)`,
     with `v ∈ {27, 28}`, valid nonzero scalars, and low `s`; recovery MUST match both
     the pinned public key and `operatorAddr`. Bare ECDSA over `D` MUST NOT be accepted
     as an alternative in this profile; verifiers MUST NOT try both. `QConDualHeight`
     (Stage B) removes this transitional authority at the epoch boundary without
     fallback, installing the new snapshot before executing any transaction at that
     height.

4. **Atomic execution and per-role `TIER_2_ANCHOR` survival floor.** Verify every
   signature against the same pre-transition snapshot and transition immediately to
   `TIER_3_QUARANTINED`. Reject repeated quarantine and all attempts to reactivate
   that scheme ID. Instead of a flat global anchor count, `CipherRegistry` MUST
   enforce a **per-role surviving `TIER_2_ANCHOR` floor** across the three
   signature anchor roles (matching `IIP-66` Draft 4 `S4`):
   * `ANCHOR_ROLE_CONSENSUS_VOTE = 1 << 0` (`0x01`): ephemeral BFT consensus votes
     and headers (built-in mapping: `0x0030..0x003F`, e.g., `0x0030 = XMSS-SHA2_16_192`,
     backup `0x0032 = XMSS-SHAKE256_16_192`).
   * `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT = 1 << 1` (`0x02`): online consensus
     sub-root, epoch finality checkpoints, P2P auth, and Stage B+ quarantine
     (built-in mapping: `0x0012 = SLH-DSA-SHA2-192s`).
   * `ANCHOR_ROLE_COLD_ROOT = 1 << 2` (`0x04`): offline cold-root custody
     (built-in mapping: `0x0012 = SLH-DSA-SHA2-192s`).

   For other native or governed signature anchors (`0x0010..0x002F` and
   `0x0100..0x7FFF`), roles are parsed from `metadataURI` `role=` tags
   (`consensus_vote`, `subroot` / `subroot_and_checkpoint`, `cold_root`,
   delimited by whitespace or `;`/`&`/`?`/`#` with multi-role separators
   `,`/`|`/`+`), defaulting to `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT |
   ANCHOR_ROLE_COLD_ROOT` when no explicit `role=` tag is present. Before
   quarantining any `TIER_2_ANCHOR` scheme `S`, `quarantineScheme` MUST compute
   `neededRoles = anchorRoles(S)` and verify that **every bit** of `neededRoles`
   remains covered by the bitwise union of roles (`coveredRoles`) across all
   **other** active, unbroken (`!other.Broken`), unquarantined
   (`other.Tier == TIER_2_ANCHOR`) schemes registered **strictly prior to the
   current block** (`other.registeredBlock < block.number`). If
   `neededRoles & ~coveredRoles != 0`, manual `quarantineScheme` MUST **revert**
   (and on `IIP-66` consensus chains, quarantining a consensus anchor additionally
   requires `IIP-66 §2`'s per-role active-committee backup readiness checks).
   A scheduled, broken, quarantined, or same-block-registered replacement does
   not count. Serial execution MUST reject the second of two transactions that
   would uncover any anchor role bit. Only an unquarantined `ANCHOR`
   may unilaterally replace a quarantined companion; a `COMBINER` or `ACTIVE` leg never
   removes an anchor. Existing bounty claims keep executing pinned verifier code as
   mathematical evidence, not authorization; quarantine MUST NOT disable their reveals,
   bond cleanup, locked awards, or expiry withdrawal. Stop eligible survival at
   quarantine. Do not promise user recovery solely from a nonempty global anchor set:
   usable backup keys and the recovery mechanisms of IIP-64/65/66 are separate
   preconditions.

Native integration contract (illustrative Go interface; all decisions are deterministic):
```go
type SandboxResult struct {
    Success bool
    Valid bool
    GasUsed uint64
    Output [32]byte
}
type SandboxContext interface {
    FinalizedHeight() uint64
    // Snapshot is installed before transactions at the epoch boundary.
    ActiveDelegateSnapshot() (epoch uint64, setHash [32]byte)
    ReserveSandboxGas(limit uint64) error
    RefundSandboxGas(unused uint64)
}
// Execute uses ABI v1, the pinned code hash, and the exact instruction schedule.
// No optional client fast-path may change GasUsed, result, or trap behavior.
type CipherSandbox interface {
    Execute(code, frame []byte, gasLimit uint64) SandboxResult
}
```

#### 5.4 Constitutional League Rules

These rules supersede affirmative promotion approval and independent qualification-attestation approval in earlier lifecycle prose. They do not weaken Draft 3 sandbox execution, pinned-code claims, commit cleanup, finality checks, H01 award custody, or the per-role surviving anchor floor. The constitutional constants are fixed at activation; changing them requires a versioned protocol amendment, never a per-candidate exception.

| Constant | Value / unit |
|---|---|
| `N`, `f`, `CANARY_QUARANTINE_THRESHOLD` | `17..24` active delegates (`24` nominal, empty slots zeroed), `f = 7`, `8` distinct delegate identities |
| `CANARY_READINESS` | `17` distinct active delegates with unbroken registered canaries |
| `MAX_ACTIVE_QV_VAULTS`, `REGISTRANT_RESERVED_QV_SLOTS` | `128` active qualified vaults per scheme; `32` reserved for original `registrant` (`96` cap for third parties) |
| `ANCHOR_ROLE_*` floor bits | `CONSENSUS_VOTE (1<<0)`, `SUBROOT_AND_CHECKPOINT (1<<1)`, `COLD_ROOT (1<<2)` |
| `MAX_VERIFY_GAS_MAINNET` | 5,000,000 gas per invocation; retain aggregate block budget |
| `GRADUATION_MIN_BLOCKS` | 6,220,800 blocks; 180 nominal days |
| `MIN_LOCK_BLOCKS` | 1,036,800 blocks; 30 nominal days |
| `BLOCKS_PER_DAY` | 34,560 at nominal 2.5 seconds/block |
| `EXPOSURE_CAP_RAU` | 3,000,000 times 10^18 Rau per block per scheme |
| `MIN_BOUNTY_DAYS_COMBINER` | 180,000,000 IOTX-days (Mainnet real-value economic league) |
| `MIN_BOUNTY_DAYS_ACTIVE` | 540,000,000 IOTX-days cumulative (Mainnet real-value economic league) |
| `OPTIMISTIC_PROMOTION_WINDOW` | 403,200 blocks; 14 nominal days |
| `PROMOTION_BOND` | 50,000 times 10^18 Rau |
| `CONSTITUTIONAL_BURN_SINK` | `0x000000000000000000000000000000000000dEaD` (irrecoverable anti-Sybil burn sink) |
| Constitutional anchor floor | `SLH-DSA-SHA2-192s`, `0x0012`, pure-hash NIST Category 3 |

**Constitutional roles.** Governance sets the sandbox, thresholds and mandatory `TIER_2_ANCHOR AND NewCipher` probation once. Permissionless transactions apply the league rules. `TIER_2_ANCHOR` can NEVER be reached through arena promotion. Anchor installation uses the separately versioned constitutional security-floor and recovery-key procedure. Neither `enactGovernedScheme` nor an administrative tier setter may bypass promotion or mutate an existing identity. Retain the `>= 17` (`17..24` active-seat) `quarantineScheme` path of §5.3 solely as an off-chain cryptanalytic advisory circuit breaker, with its exact epoch, validatorSetHash, codeHash, quarantineNonce, deadline and registry bindings.

**Evidence scope (`VAULT_LOCAL` vs. `SCHEME_WIDE`).** Creator-keyed and creator-seeded game modes (`MODE_SIG_EUF_CMA (0x01)` and legacy `MODE_HASH_SECOND_PREIMAGE (0x03)`) are strictly **`VAULT_LOCAL`**. Treating a `VAULT_LOCAL` break as a scheme-wide disqualification or promotion-cancelling event would open a trivial 1-tx third-party griefing attack: any adversary could open a `MODE_SIG_EUF_CMA` vault on another author's scheme using the attacker's own freshly generated keypair (or a creator-seeded `MODE_HASH_SECOND_PREIMAGE` vault with a planted preimage) and immediately self-break it to permanently taint the scheme and cancel pending promotions. Therefore, a valid `revealBreak` on a `VAULT_LOCAL` vault settles **ONLY that vault's escrow**—marking that vault `BROKEN`, stopping that vault's own future exposure accrual, resolving its commit slots, emitting `VaultBroken`, and holding its bounty in `winnerEscrow` until `lockUntilBlock`—and **MUST NOT** set `schemeHistoricalBreak` / `schemeBroken`, invalidate other vaults' qualified exposure, quarantine the scheme, or cancel a pending `proposePromotion`.

**ONLY `SCHEME_WIDE` breaks**—`MODE_HASH_COLLISION (0x02)`, `MODE_CANONICAL_PREIMAGE (0x04)`, or `>= 8` distinct delegate canary breaks in one cohort—set `schemeBroken = true`, permanently disqualify the scheme from promotion, cancel any pending promotion (awarding `PROMOTION_BOND` once to the accepted breaker), and trigger automatic quarantine (subject to the per-role surviving `TIER_2_ANCHOR` floor below).

`MODE_HASH_COLLISION (0x02)` is `SCHEME_WIDE`. `proveHashCollision(schemeId,m1,m2)` is available without a vault or creation self-tests, including for a degenerate registered hash. Require HASH kind, distinct 1..4096-byte inputs, two successful pinned RV64IM evaluations and equal exact 32-byte outputs. Vault proofs retain Draft 3 canonical `abi.encode(bytes,bytes)` framing. Direct calls use the two decoded byte arrays with the same bounds. A valid witness MUST invoke the automatic quarantine transition in that transaction. Direct submission exposes the witness publicly and provides no first-discoverer ordering guarantee; when a promotion bond exists it is awarded to the executing caller. Vault commit-reveal is the protected award route.

`MODE_CANONICAL_PREIMAGE (0x04)` is `SCHEME_WIDE`. Before the anchor exists, reserve one immutable canonical target slot per scheme at height R strictly after registration; `anchorBlock = R + 24`. The reservation cannot be replaced to select a favorable target. Materialization requires the Draft 3 registration delay, nonzero canonical blockhash, age 1..256 inclusive and consensus finality. Anyone may materialize. Persist the seed once so every later canonical vault uses the same seed; the seed itself never expires. If the reserved anchor is not materialized within the lookup window, the canonical-preimage route is unavailable for that identity, but collision evidence/readiness remains available. No caller-supplied seed is accepted.

```text
canonicalSeed = SHA256("IoTeX-IIP67-CanonPreimage-v4"
    || bytes32(blockhash(anchorBlock)) || uint64_be(evmChainId)
    || bytes20(CIPHER_REGISTRY_ADDR) || uint16_be(schemeId) || bytes32(codeHash))
```

At creation, apply the successful repeated-hash and bit-flip negative sanity calls to canonicalSeed, store its target hash and pin codeHash. Resolution requires raw `m2`, length 1..4096, `m2 != canonicalSeed`, successful HASH evaluations of both values and equality with the stored target. On valid `revealBreak`, settle H01 custody and automatically quarantine in the same transaction.

**Delegate canaries.** `registerDelegateCanaryKey` applies to SIGNATURE schemes seeking or holding COMBINER/ACTIVE and is also available in SHADOW to prepare admission. Each authenticated active IIP-66 delegate reserves exactly one dedicated public key per `(schemeId, cohortEpoch, delegateId)` before its R+24 anchor. The registration call is authenticated by that delegate's active consensus identity, not merely possession of the candidate key. Store the full immutable cohort snapshot, its native validatorSetHash, codeHash, reserved key, anchor hash, and the two self-test digests. Reuse of a public key within or across cohorts is rejected. Check all four anchored SelfTest-A/B-v3 calls from §4.2 with `success == true`, two positives and two independent negatives. Reject duplicate identity registrations. Dedicated canary keys MUST NOT sign any external message or claim target. Their only allowed signatures are those two self-tests. A cohort has `17..24` active delegate identities (at most 24, with empty/inactive slots zeroed under `IIP-66` degraded-committee rules).

`revealCanaryBreak` requires a caller-bound commitment, exact key/cohort identity, a fresh target distinct from both self-test digests, and successful pinned VERIFY returning 1. Its target is SHA256 of literal `IoTeX-IIP67-CanaryTarget-v4`, uint64 chain, bytes20 registry, uint16 scheme, bytes32 codeHash, uint64 cohortEpoch, bytes32 cohortSetHash, uint64 delegateId, and bytes20 claimant, in that order. Its commitment is SHA256 of literal `IoTeX-IIP67-CanaryCommit-v4`, that target, bytes32 salt, uint32 proofLength and exact proof bytes. Enforce registered signature bounds before decoding. Use the inclusive 24..1440-block delay, exact quadratic bonds and 16 live slots per canary; forbid duplicate live claimant slots, and prune expired entries before admission. Refund the winning and live losing bonds; for expired canary slots, credit 10% (`floor(bondPaid / 10)`) to the sweeper and 90% (remainder) to `CONSTITUTIONAL_BURN_SINK` (`0x000000000000000000000000000000000000dEaD`) as an irrecoverable anti-Sybil burn, since there is no underlying canary bounty. Termination resolves all slots. Forged canaries cannot acquire new commitments.

Count each `(cohortEpoch, delegateId)` once, never count two keys for one delegate or combine cohorts. Seven disclosures emit individual `CanaryBroken` events only. The eighth distinct valid witness in one cohort sets schemeBroken and invokes automatic quarantine immediately. With cohort-lifetime at most seven non-honest delegates, that event requires at least one honest-key forgery. Historical registered-cohort acceptance requires that lifetime assumption; an activation profile supporting only a per-epoch bound MUST restrict evidence to current-epoch cohorts. This choice is fixed constitutionally, not selectable by a claimant. Current readiness always uses the currently active snapshot and excludes broken keys.

**Automatic quarantine and ordering (per-role anchor survival floor).** On `SCHEME_WIDE` break evidence, set historical `schemeBroken = true`, freeze qualified exposure, and emit evidence identity and block. Transition any nonterminal scheme to `TIER_3_QUARANTINED` in the executing transaction, without signatures or delegate vote—subject to the **per-role surviving `TIER_2_ANCHOR` floor** of §5.3. Specifically, if the scheme is a `TIER_2_ANCHOR` and any anchor role bit in `anchorRoles(S)` (`ANCHOR_ROLE_CONSENSUS_VOTE`, `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT`, `ANCHOR_ROLE_COLD_ROOT`) would not remain covered by at least one other active, unbroken (`!other.Broken`) `TIER_2_ANCHOR` registered **strictly prior to the current block** (`other.registeredBlock < block.number`), automatic quarantine MUST retain `S`'s `TIER_2_ANCHOR` tier and emit `CriticalAnchorBreakAlert(schemeId)` without reverting valid evidence, custody settlement, or `schemeBroken = true`. The constitutional guard is not a claim that a broken anchor remains cryptographically safe. Every consumer reads the resulting tier on its next execution, including later transactions in the same block. Earlier completed transactions are not undone. Quarantine is terminal; repeat evidence cannot duplicate awards. Existing vault proofs, cleanup, escrow release and withdrawals remain executable using pinned code. Only a surviving unquarantined anchor can unilaterally rotate out a quarantined companion; a new combiner can never remove its anchor.

**Objective qualification, slot reservation, and exposure.** Replace discretionary attestation gating with deterministic qualification at creation: immutable code/ABI available, bounded successful creation checks, a nonzero content commitment to public source and ELF, correct kind, minimum principal and minimum original duration. Qualification begins at creation, never retroactively when artifacts are later published. Artifact availability and reproduction are review obligations during the veto window, not established by storing a hash. Old Draft 3 vaults retain their existing qualified start; changing versions cannot backdate qualification. Local signature vaults may contribute custody exposure but cannot satisfy canary readiness by themselves. A `VAULT_LOCAL` break (`MODE_SIG_EUF_CMA` or legacy `MODE_HASH_SECOND_PREIMAGE`) halts future exposure accrual for *that specific vault only* and MUST NOT set `schemeBroken`, invalidate other vaults' qualified exposure, or cancel a pending `proposePromotion`. ONLY a `SCHEME_WIDE` break (`MODE_HASH_COLLISION`, `MODE_CANONICAL_PREIMAGE`, or `>= 8` distinct delegate canary breaks in one cohort) sets `schemeBroken = true`, freezes scheme-wide exposure, and permanently disqualifies the scheme from promotion; historical measurements remain queryable. The first seven canary disclosures are not `schemeBroken` and only remove those keys from readiness.

To prevent third-party qualified-vault slot exhaustion, each scheme caps live tracked qualified vaults at **`MAX_ACTIVE_QV_VAULTS = 128`**, reserving **`REGISTRANT_RESERVED_QV_SLOTS = 32`** exclusively for the scheme's original `registrant` (capping non-registrant creators at **`96`** active qualified vaults). Before enforcing capacity on creation, settled or expired vaults MUST be retired via bounded exposure checkpoint advancement (`advanceExposure`).

Let every deposit/top-up tranche j have amount `a_j` Rau, inclusion height `s_j` and original vault lock `L_j`. It is eligible only if its vault was qualified at creation and `L_j - s_j >= MIN_LOCK_BLOCKS`. Let `e_j` be the earliest of L_j, vault break/withdrawal, scheme quarantine or present query height. At block h,

```text
A_s(h) = min(EXPOSURE_CAP_RAU, sum_j a_j * 1[s_j <= h < e_j])
I_s(H) = sum_{h < H} A_s(h)                         [Rau-blocks]
schemeBountyDays(s,H) = I_s(H) / (10^18 * 34,560)   [IOTX-days]
```

Compare integer Rau-blocks to the threshold multiplied by `10^18 * 34,560`; never round each tranche or each block into days. On zero-value `BunkerNet` (`4691`), `I_s(H)` measures proving-ground unit-blocks for testing, telemetry, and external grant/bounty verification; on Mainnet (`4689`, paired with `IIP-68` `BountyGuard` native staking buckets), `I_s(H)` measures genuine economic `IOTX`-days at risk. Forfeited commitment bonds do not contribute qualified principal. Top-ups inherit the original lock and have no retroactive weight; a top-up with less than MIN_LOCK_BLOCKS remaining contributes zero. Scheme survival is the length of the union of qualified vault intervals, clipped at their terminal/lock/quarantine heights. Gaps contribute zero; overlaps count once. This is cumulative unbroken exposure, not a promise of a contiguous 180-day interval. A `SCHEME_WIDE` break invalidates eligibility even if a historical integral remains nonzero. For ACTIVE admission also intersect the union with `[combinerEnactmentBlock,H)` and require 6,220,800 blocks in that intersection. Counters use checked uint256 arithmetic and authenticated chain heights; production implementations checkpoint at changes and scheduled lock expiries without scanning past blocks. Maintain bounded resumable expiry processing with an authenticated cursor; no proposal may use a stale checkpoint. Transactions can permissionlessly advance the cursor in gas-bounded batches. All same-height tranche additions and removals are processed before the next positive-length interval, so intra-block transaction ordering cannot create exposure. The reference scans interval endpoints for clarity and makes no production complexity claim.

**Optimistic promotion.** `proposePromotion(schemeId,targetTier,reproBuildHash)` accepts exactly SHADOW -> COMBINER or COMBINER -> ACTIVE, with no existing pending proposal. Check immutable identity, `maxVerifyGas <= 5,000,000`, no `SCHEME_WIDE` historical breaks (`!schemeBroken`), union survival >= 6,220,800 blocks, integral >= 180,000,000 IOTX-days (COMBINER) or >= 540,000,000 cumulative IOTX-days (ACTIVE), and the additional combiner interval for ACTIVE. For SIGNATURE require at least 17 unbroken registered keys in the current active cohort. For HASH require at least one active qualified COLLISION or CANONICAL_PREIMAGE vault with its constitutional minimum lock and principal. Reject zero reproBuildHash; it commits to source, reproducible build recipe, RV64IM ELF, ABI and codeHash. Store proposer, target, codeHash, build hash, proposal nonce, start and `windowEndBlock = start + 403,200`. Require exactly PROMOTION_BOND.

While a proposal is pending, including `[start,windowEndBlock)` and any later readiness grace period, a `SCHEME_WIDE` break cancels promotion and awards the bond once to the accepted breaker (a `VAULT_LOCAL` break MUST NOT cancel a pending promotion or touch `PROMOTION_BOND`). Vault-routed awards inherit that vault's original lock; canary/direct awards have no vault lock and become pull credits at the executing height. The per-role anchor-floor alert path still cancels any invalid pending promotion and records evidence. If no `SCHEME_WIDE` break or valid veto occurs, no affirmative vote is required.

`vetoPromotion` requires at least 17 distinct valid current-snapshot delegate signatures before windowEndBlock. Its only permitted reason class is H02 non-cryptographic RV64IM predicate selectivity, including mismatched build/predicate behavior. Bind literal `IoTeX-IIP67-PromotionVeto-v4`, uint64 chain, bytes20 registry, uint16 scheme, bytes32 codeHash, uint64 executing epoch, bytes32 validatorSetHash, uint64 proposalNonce, uint8 targetTier, bytes32 reproBuildHash, uint64 windowEndBlock, uint64 deadlineBlock, bytes32 defectReportHash. Require a nonzero content hash of a concrete defect report, deadline not passed, and a signature by each distinct active identity. Unknown reason classes, duplicate identities, stale epochs/sets, altered builds/targets/nonces and signatures from previous proposals revert. Cryptanalytic suspicion uses advisory quarantine; preference is not an authorized veto reason. A report's semantic truth remains an honest-quorum assumption. A valid veto cancels the proposal and locks 100% of the `PROMOTION_BOND` to `CONSTITUTIONAL_BURN_SINK` (`0x000000000000000000000000000000000000dEaD`) until its original window end (irrecoverable upon release, never rebated to signers or the proposer). Resubmission requires a new nonce and bond; the scheme's immutable code cannot change.

At `block.number >= windowEndBlock`, anyone may call `finalizePromotion`. Recheck unbroken identity, source tier and readiness against the current snapshot (including epoch changes); elapsed exposure cannot decrease absent a recorded disqualifying event. Promotion and refund to the stored proposer are atomic. At equality veto is closed and finalization is open. A readiness failure keeps the proposal pending, without resetting the window or accepting an affirmative approval; new cohort keys can restore readiness. After one additional 403,200-block grace interval, anyone may expire an unfinalizable proposal, refunding its bond to the proposer, without promoting. This avoids indefinite bond custody on permanent readiness loss. A subsequent SCHEME_WIDE break can still quarantine but cannot recover an already refunded proposal bond. Advisory quarantine cancels a pending proposal and refunds its bond no earlier than its original window end; it is not a mathematical-break award.

Finalization on the same execution chain changes the tier immediately. Distinct execution chains MUST NOT treat an unauthenticated event or file as authorization. In particular, because `BunkerNet` (`4691`) native units carry zero monetary value (§2), survival or promotion on `BunkerNet` MUST NEVER automatically enact a tier on IoTeX Mainnet (`4689`). `enactOptimisticPromotion` on Mainnet requires consensus-verified finalized source state proving identity, code/build hashes, proposal nonce, completed window, exposure, current non-quarantine status and target—AND MUST still satisfy Mainnet's own authenticated constitutional/economic-exposure checks (backed by real Mainnet `BountyVaultRegistry` / `IIP-68` `BountyGuard` collateral), local readiness, per-role anchor-floor rules, and single-use receipt replay protection. Source status updates, including quarantine, require the same authenticated ordering and finality mechanism. Same-block guarantees are chain-local; no cross-network instantaneous guarantee is made. Until that verification mechanism exists, autonomous cross-network enactment MUST remain disabled. Mainnet can implement the whole league locally without that dependency. Import of an already registered arena ID is allowed only through authenticated enactment with identical immutable identity; permissionless fresh Mainnet arena registration remains forbidden, and ID collisions revert.

**Conservation and atomicity.** Let D be cumulative received deposits, B held vault bounties, E all unreleased award/refund/sink escrows, U unresolved claim bonds, P_bond pending promotion bonds, C pull credits including credits owed to `CONSTITUTIONAL_BURN_SINK` (`0x000000000000000000000000000000000000dEaD`), and P completed external payments (including irrecoverable burns transferred to `CONSTITUTIONAL_BURN_SINK`). Require at every successful transition:

`D = B + E + U + P_bond + C + P`.

Validate before effects or revert the full transaction including automatic cleanup. Use checked uint256 values, pull transfers and reentrancy guards. Terminal vaults have B=U=0. Quarantine does not seize other vaults' balances. Each award, refund, slash and payment is resolved exactly once.

| Transition | Source -> destination | Ledger transfer |
|---|---|---|
| Vault creation / top-up | Eligible ACTIVE vault | external -> D and B, equal amounts |
| Commit admission | Live slot | external -> D and U, exact quadratic bond |
| Valid ordinary vault break | ACTIVE -> BROKEN; `VAULT_LOCAL` leaves `P_bond` & other vaults untouched; `SCHEME_WIDE` triggers quarantine | U -> C for winner/live losers; expired U -> 50% (remainder) `CONSTITUTIONAL_BURN_SINK` C + 40% B + 10% (`floor(U/10)`) caller C; all B -> E until original lock |
| Canary proof below eight | Unbroken canary -> broken | Resolve slot bonds; no scheme-tier change |
| Eighth canary / canonical hash proof | Live scheme -> QUARANTINED or per-role anchor-floor alert | Pending P_bond -> breaker E/C once; no other bounty confiscation |
| Expired ordinary commit | Unresolved -> resolved | U -> 10% (`floor(U/10)`) sweeper C + 40% (`floor(4*U/10)`) B + 50% (remainder) `CONSTITUTIONAL_BURN_SINK` C |
| Expired canary commit | Unresolved -> resolved | U -> 10% (`floor(U/10)`) sweeper C + 90% (remainder) `CONSTITUTIONAL_BURN_SINK` C |
| Mature award / locked refund | Escrow -> released | E -> stored beneficiary C (or `CONSTITUTIONAL_BURN_SINK` C for veto) |
| Expired vault withdrawal | ACTIVE -> WITHDRAWN, no live slots | B -> creator C |
| Proposal | SHADOW/COMBINER -> pending same tier | external -> D and P_bond |
| Veto | Pending -> cancelled same tier | P_bond -> `CONSTITUTIONAL_BURN_SINK` E until original window end |
| Advisory quarantine | Pending -> cancelled | P_bond -> proposer E until original window end |
| Finalize | SHADOW -> COMBINER; COMBINER -> ACTIVE | P_bond -> proposer C |
| Readiness grace expiry | Pending -> cancelled same tier | P_bond -> proposer C |
| Pull payment | Credit -> paid | C -> P |
| Any rejected call | Identical pre-state | No transfer, no events or counter changes |

These transitions activate as version 4 (with Draft 5 refinements: `VAULT_LOCAL` non-propagation, registrant-reserved QV slots, anti-sniping deposit eligibility, zero-allocation ABI pre-validation, and per-role surviving anchor enforcement). Historical v1/v3 commitments retain their old validation rules and cannot be reinterpreted as v4 canary evidence. New local claims preserve existing v3 transcript encodings. New canary and canonical-preimage domains are explicitly v4. The `0x64000B` IIP-64 dispatch address applies to all surviving prose references; the sandbox remains `0x67000C`.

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
  toolchains (`riscv64im-unknown-none-elf` with exact ISA validation), and trivial
  deterministic instruction metering—following the same architectural insight behind
  Polkadot's `PolkaVM`.
* **Why finite self-tests and explicit qualification?** Positive and negative
  checks reject trivial constant modules and some malformed implementations.
  They cannot establish arbitrary verifier soundness. Fixed reservations reduce
  retrospective anchor selection, while finality prevents accepting an unfinalized
  anchor as irreversible. Neither removes proposer influence or parallel trials.
  Open review and challenge provenance remain necessary; §5.4 defines qualification.
* **Why locked awards and bounded cleanup?** A creator knows a supplied signature
  secret key and can claim through another address; locking every award preserves
  principal custody without pretending to identify that relationship. Cleanup
  bounds storage-slot occupancy after expiry. Removing FIFO avoids one spam
  commitment blocking a mature valid proof. The 16-slot cap still allows paid
  temporary capacity denial: it is a resource bound, not an admission guarantee.
* **Why 17 delegates and one-way anchor rotation?** A strict BFT supermajority
  requires `floor(2*24/3) + 1 = 17`, consistent with Roll-DPoS and `IIP-66`.
  The `SLH-DSA-SHA2-192s` Category 3 floor matches `IIP-64` / `IIP-65` / `IIP-66`.
  Only a surviving unquarantined `TIER_2_ANCHOR` can unilaterally replace a
  quarantined companion; allowing a non-anchor to remove the anchor would
  bypass the conservative authorization guarantee.
* **Why a content-addressed PubKey-ID cache inside `CipherRegistry`?** Large
  keys with compact signatures (UOV, MAYO) make the key, not the signature, the
  dominant per-transaction cost. Hosting the cache at `0x670001` keeps scheme
  validation, quarantine status, and verification dispatch in one place, and it
  adds no precompile address. Content addressing makes registration permissionless,
  idempotent, and unsquattable. Write-once entries let `keyId` be committed
  safely in digests and `CREATE2` salts. Storage is priced at EVM code-deposit
  parity (`200` gas/byte) because both are immutable blobs, and the
  `MAX_PUBKEY_BYTES = MAX_MODULE_BYTES` cap bounds per-entry state growth.
  Equivalence with `0x64000B` keeps a single verification semantics whichever
  way a key is supplied.

---

## Backwards Compatibility

* **Wire activation (`WIRE_COMPATIBILITY`):** All existing `IIP-64` `uint8`
  algorithm identifiers map numerically unchanged into `uint16(schemeId)`
  (`0x0001..0x00FF`). However, `IIP-67` integration MUST activate in coordination
  with `IIP-64 Rev 12` at a declared fork/version boundary (`BunkerEvolutionHeight`
  on Mainnet; genesis on `BunkerNet`). Historical envelopes MUST retain historical
  decoding; new envelopes MUST use `IIP-64 Rev 12`'s two-byte scheme strings and
  prescribed `uint64` EVM-chain encoding (`0x64000B` precompile calls, `Type 0x05`).
  Clients MUST NOT reinterpret old signed bytes or claim byte compatibility.
  Pre-/post-boundary acceptance and rejection vectors are release requirements.
* On IoTeX Mainnet, activation of precompile `0x67000C`, `CipherRegistry`, and
  `BountyVaultRegistry` MUST be gated behind a dedicated hardfork height in
  `blockchain/genesis/genesis.go` (`BunkerEvolutionHeight`), preserving complete
  historical replay determinism prior to the fork.
* On `BunkerNet`, all features activate from genesis block 1, with
  `BUNKERNET_EVM_CHAIN_ID = 4691` (`0x1253`, Mainnet `4689` / Testnet `4690`)
  and `BUNKERNET_NATIVE_CHAIN_ID = 3` (`BlockchainCtx.ChainID`, Mainnet `1` /
  Testnet `2`), zero-value proving-ground native units, and quantum-vulnerable
  pairing/polynomial-commitment precompiles disabled (`BN254` `0x06..0x08`,
  `KZG` `0x0a` + `EIP-4844` `0x03`, `BLS12-381` `0x0b..0x11`). EVM contracts
  (`BountyVaultRegistry`, `CipherRegistry`), `Type 0x05`, and SelfTest / Commit /
  Quarantine transcripts bind `uint64_be(evmChainId)` (`4691`); native
  `iotex-core` `IIP-65` / `IIP-66` envelopes bind `uint32_be(nativeChainId)`
  (`3`) per their respective specs.
* Draft 3 changes transcripts, ABI, gas rules, reservation and quarantine inputs,
  commit priority, and payout timing. Activate behind a versioned protocol height;
  never reinterpret historical Draft 2 records, commits, or signatures as v3.
  Existing records retain their creation-version semantics. Deployments MUST not
  mix v1 and v3 transcripts within a vault. Native IIP-64/65/66 encodings are
  unchanged unless separately versioned by their owning specifications.
* The PubKey-ID cache (§3.5) is additive. It introduces four new `0x670001`
  selectors and one event, and it leaves existing selectors, `0x64000B` frames,
  and inline `PluggableCipherAccount` behavior unchanged. The account appends one
  storage slot (`activeKeyId`) and existing slots keep their positions. The cache
  activates under the same gate as `CipherRegistry`. A network that has already
  activated `CipherRegistry` without the cache MUST gate these selectors behind
  a new fork height.

### Informative Rollout Notes

*(Non-normative planning guidance; calendar targets do not alter consensus rules,
hardfork gates, or protocol prerequisites in `## Specification`.)*

Under IoTeX's phased PQAI migration planning (`100-Day End-to-End PQAI Sprint`,
targeted across `Dec 2026 – March 2027`):

* **Phase I (Days 1–30 · Dec 2026):** `IIP-66` Pure-Hash Consensus & P2P Hardening (Mainnet).
* **Phase II (Days 31–55 · Jan 2027):** `BunkerNet` Parallel Network Launch (`IIP-67`), running continuously alongside Mainnet as a permanent zero-value adversarial proving ground.
* **Phase III (Days 56–80 · Feb 2027):** `IIP-65` & `IIP-68` PQAI Assets & `BountyGuard` Buckets (Mainnet), anchoring canonical Mainnet real-value staking-bucket bounties.
* **Phase IV (Days 81–100 · By March 2027):** `IIP-64` PQAI Accounts (`0x64000B` modular verifier, `Type 0x05`, `EIP-7702` key guard, relayer-sponsored gasless ZK cold-wallet rescue `registerWithProof`) — End-to-End Mainnet Activation.

Any phase whose normative prerequisites or conformance gates remain incomplete
MUST defer activation rather than weakening security invariants.

---

## Test Cases

Implementations MUST pass these normative conformance cases before activation:

1. RV64 arithmetic: DIV/DIVU by zero return all ones; REM/REMU by zero return
   the dividend; signed minimum/-1 yields minimum and remainder zero. Include
   positive/negative ordinary division, all W forms, and sign extension. Compare
   ARM64/AMD64 output, errors, and gas on actual engines, including native paths.
   Illegal instructions, unaligned accesses, guard/upper-bound accesses, code/input
   writes, execution from data, nonboolean return, and exhaustion fail closed.
   No memory is retained between invocations. Charge setup and attempted traps
   exactly, test exact gas limit and one less, and enforce aggregate block gas.
2. Creation: constant-0 and constant-1 verifiers fail. A negative-test trap fails.
   Constant hashes fail; two hash traps cannot prove a collision. A predicate-gated
   verifier may pass finite tests but does not thereby prove universal predicate correctness; §5.4 governs admission.
   Reject empty vectors, wrong kind, inadequate principal/lock, malformed framing,
   and quarantine. Allow collision self-test inputs up to 4128 bytes, claim inputs
   only up to 4096. Every sandbox invocation contributes to transaction/block gas.
3. Anchors: age 1 and 256 pass the lookup predicate; age 0 and 257 fail. Registration
   delay 24 is inclusive. Reject zero blockhash, a different anchor from R+24,
   reused reservation, or an anchor above finalized height. Reorganizing the
   canonical chain rolls back all derived state; reexecution uses its new hash.
   Test same elected proposer over repeated reservations without claiming unbiased
   entropy. For 24 independent 8-bit target trials, success is `1-(255/256)^24`,
   not `1/256`; byte modulo 24 is biased.
4. Commit and accounting: exact bonds for k=0..15 are 100 through 25,600 IOTX,
   totaling 149,600 IOTX. Reject slot 17, duplicate live owner, and wrong bond.
   Prune expired slots before admission; do not evict unexpired slots. An earlier
   spam commit cannot block a mature valid reveal. Reject incorrect sender, salt,
   payload, chain, contract, scheme, mode, or vault binding. Invalid reveals revert
   every effect. Reveal at H+24 and H+1440 is valid; H+23 and H+1441 are invalid.
   Sweep at H+1440 fails; H+1441 succeeds exactly once with exact `bondPaid`
   anti-Sybil split: `floor(bondPaid/10)` (10%) to the sweeper, `floor(4*bondPaid/10)`
   (40%) to `bountyBalance`, and the remaining `bondPaid - sweeper - bountyShare` (50%)
   irrecoverably to `CONSTITUTIONAL_BURN_SINK` (`0x000000000000000000000000000000000000dEaD`);
   canary expiry credits `floor(bondPaid/10)` to the sweeper and 90% remainder to
   `CONSTITUTIONAL_BURN_SINK`; vetoed `PROMOTION_BOND`s burn 100% to `CONSTITUTIONAL_BURN_SINK`.
   Creator and creator-controlled winners receive only bond refunds before the
   lock; award release at lock succeeds once. Resolve and refund live losers when
   BROKEN, slash expired losers before escrowing the award, and never strand funds
   by sweeping into a terminal vault. Assert the deposit conservation equation.
5. Expiry, survival, and griefing isolation: reject commits at lock height,
   preserve prior commits' reveal windows after lock, and block withdrawal for
   any live commit. Withdrawal at lock+1440 cleans the last possible expired
   commit. Dust adds no time; union overlapping qualified intervals once; stop
   at lock, withdrawal, quarantine or break. Verify that a third-party
   `VAULT_LOCAL` self-break (`MODE_SIG_EUF_CMA` or legacy
   `MODE_HASH_SECOND_PREIMAGE`) settles only that vault and MUST NOT set
   `schemeBroken`, invalidate other vaults' qualified exposure, or cancel a
   pending `proposePromotion`, whereas `SCHEME_WIDE` evidence (`MODE_HASH_COLLISION`,
   `MODE_CANONICAL_PREIMAGE`, or the 8th distinct cohort canary break) sets
   `schemeBroken`, permanently disqualifies graduation, and awards any pending
   `PROMOTION_BOND`. Verify active qualified-vault slot reservation: third-party
   creators are capped at `96` slots while the scheme's original `registrant`
   can still occupy the `32` reserved slots up to `MAX_ACTIVE_QV_VAULTS = 128`
   (after retiring settled vaults via `advanceExposure`). Verify anti-sniping
   deposit eligibility: shared/co-funded break-side deposits at or after
   `winningCommitBlock` receive zero break-payout share and are refunded in
   full. Unqualified modules and `SCHEME_WIDE`-broken scheme IDs cannot graduate.
   Top-ups and repeated terminal calls cannot restart a clock or create new
   obligations.
6. Quarantine and per-role anchor floor: 16 signatures fail; 17 distinct valid
   active-member signatures succeed across both full `24`-seat and degraded
   `17..24`-seat snapshots (empty/inactive zeroed slots MUST be rejected as
   signers). Duplicate identities, altered set/key, deadline+1, wrong nonce, or
   cross-epoch replay fail, including reelection of identical keys. Enforce the
   **per-role surviving `TIER_2_ANCHOR` floor** across
   `ANCHOR_ROLE_CONSENSUS_VOTE (1<<0)`, `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT (1<<1)`,
   and `ANCHOR_ROLE_COLD_ROOT (1<<2)`: manual `quarantineScheme` MUST revert if
   any covered role bit would lack another active, unbroken `TIER_2_ANCHOR`
   registered strictly prior to the current block (rejecting same-block or
   scheduled replacements, and rejecting the second of two removals in one
   block); automatic quarantine MUST retain `TIER_2_ANCHOR` and emit
   `CriticalAnchorBreakAlert(schemeId)` while preserving `schemeBroken = true`
   and escrow settlement. Reject code/parameter mutation under an existing ID.
   Quarantine blocks new vaults while preserving old pinned-code claims and all
   payout/cleanup paths. Only a surviving unquarantined `ANCHOR` authorizes
   one-way hybrid rotation.
7. Encoding, precompile sunset, and smart accounts: reject integer overflow
   before truncation. The EVM/native chain IDs and uint16 schemeId vectors in
   §4.1 MUST match byte-for-byte. Verify zero-allocation pre-decode canonical
   ABI validation rejects oversized payloads (`> 640 KiB`), non-canonical
   offsets, overlapping tails, non-zero static high bytes, and non-zero trailing
   padding before hashing or VM admission; distinguish Keccak-256 from SHA3-256.
   The historical v1 EUFCMA vector for chain=4691, vault=1,
   claimant=0x0000000000000000000000000000000000000001 remains
   `5e633711f5044793fa02dbf38555f1b72bf46a022d1cda0f9ac98f66b4dd778c`;
   v3 MUST produce a different digest and MUST NOT accept a v1 commitment. On
   `BunkerNet` (`4691`, `Height >= 1`), verify disabled pairing and
   polynomial-commitment precompiles (`0x06..0x08` BN254, `0x0a` KZG + `0x03`
   EIP-4844 blobs, `0x0b..0x11` BLS12-381) and `/iotex-pqtls/1.0.0`
   (`X25519MLKEM768` + `EXPORTER-iotex-p2p-pq-v1` initiator-first auth). For
   `PluggableCipherAccount` (§3.4), verify end-to-end `0x64000B -> 0x670001 ->
   0x67000C` verification routing and OTS single-use key-burn / atomic
   public-key rotation preventing second-transaction key reuse.
8. PubKey-ID cache (§3.5): `keyId` equals
   `keccak256("IOTEX_BUNKERNET_PUBKEY_V1" || uint16_be(schemeId) || pubKey)` and
   changes with any key byte or with `schemeId`. Register a UOV-sized (~46 KB)
   key under a record admitting it. The required gas MUST equal
   `G_CALL + 20,000 + 200 * len(pubKey)`, and the stored bytes and metadata MUST
   round-trip. Re-registration by another caller returns the same `keyId` with
   no state change, no event, and `G_CALL + 2,100` gas. Accept exactly
   `MAX_PUBKEY_BYTES` and reject `MAX_PUBKEY_BYTES + 1`, an empty key, an unknown,
   reserved (`0x0000`), `HASH`, or `QUARANTINED` scheme, an out-of-bounds
   length, nonzero value, and `STATICCALL`, all without writing state. For both
   a native and an `RV64IM` scheme, `verifyByKeyId` returns `true` for a valid
   signature, matching `0x64000B`, and `false` for a modified signature or
   digest. It reverts for an unknown `keyId`, a signature of another scheme, an
   empty signature, a call gas limit one below the required gas, and a
   quarantined bound scheme. It debits the block sandbox budget once across
   estimation and execution. For `PluggableCipherAccount`, cover
   `createAccountWithKeyId` address parity with `computeAddressWithKeyId`,
   rejection of an unregistered `keyId`, keyId-mode execution and `ERC-1271`,
   nonce-replay rejection, `rotateCipherToKeyId` (unregistered target and wrong
   recovery signature fail; the old key stops authorizing), and inline
   `rotateCipher` clearing keyId mode.

---

## Security Considerations

* **Sandbox resources:** Instruction, initialization, memory, copy, invocation,
  and aggregate block bounds are deterministic. Gas alone establishes no latency
  guarantee; activation requires measured supported-hardware headroom. An optional
  native optimization cannot change consensus-visible gas.
* **Challenge integrity & griefing isolation:** Known-key self-claims are valid
  evidence of a local vault's game predicate, not proof of cryptanalysis.
  Keeping `VAULT_LOCAL` breaks (`MODE_SIG_EUF_CMA`, legacy
  `MODE_HASH_SECOND_PREIMAGE`) strictly isolated to their own vault defeats
  1-tx third-party self-break griefing of rival schemes and pending promotions,
  while `REGISTRANT_RESERVED_QV_SLOTS = 32` prevents third parties from
  exhausting `MAX_ACTIVE_QV_VAULTS = 128` qualified survival capacity. Anti-sniping
  deposit checks (`depositBlock < winningCommitBlock`) prevent reveal-window
  extraction on shared/co-funded vaults, and zero-allocation ABI pre-validation
  blocks malformed calldata before hashing or VM execution. Awards remain locked
  for all identities. Passing finite self-tests does not prove verifier
  soundness. Anchor reservations and finality reduce specific selection and
  reorganization risks but do not create unbiasable randomness. Qualification
  follows §5.4; review remains necessary for selective predicates.
* **Smart account OTS safety:** Accounts binding one-time or bounded-leaf
  stateful schemes (`Lamport`, `WOTS`, small-tree `XMSS`) MUST enforce
  single-use key burn or atomic public-key rotation (§3.4) so sending a second
  EVM transaction never leaks private-key material.
* **PubKey-ID cache:** Per-entry state is capped at `MAX_PUBKEY_BYTES`. The
  storage charge is collected whenever a `keyId` is absent, before validation,
  so oversized or invalid submissions cannot write state cheaply. Loads are
  charged per word. Registration front-running is harmless because the `keyId`
  is content-addressed and the registrant gains no rights. Because `keyId`
  binds `schemeId`, a key cannot be reinterpreted under another scheme. Entries
  cannot be revoked, so compromise of a key or scheme is handled by account
  rotation (§3.5.5) and scheme quarantine, which disables `verifyByKeyId` for
  every entry bound to that scheme. The cache does not establish that a key is
  well-formed beyond length bounds; the verifier remains authoritative.
* **Liveness:** Permissionless bounded cleanup prevents expired slots indefinitely
  blocking withdrawal. The paid 16-slot capacity attack remains possible until
  expiry; FIFO is not used to magnify it. Locked payouts intentionally delay honest
  winners as well as creators. Persist exact bondPaid and conserve every deposit.
* **Recovery:** Epoch-bound distinct-delegate quorum (supporting degraded
  `17..24` active committees with fixed quorum `17`) and atomic per-role
  surviving `TIER_2_ANCHOR` checks (`CONSENSUS_VOTE`, `SUBROOT_AND_CHECKPOINT`,
  `COLD_ROOT`) preserve registry invariants, not a proof that every account owns
  an available recovery key. Consumer recovery and consensus safety assumptions
  remain explicit. A quarantined scheme is terminal and old bounty evidence
  remains executable.

## Changelog

* **Draft 6 (2026-12-11):** Add §3.5, the on-chain PubKey-ID cache in
  `CipherRegistry`. It defines content-addressed `keyId = keccak256("IOTEX_BUNKERNET_PUBKEY_V1"
  || uint16_be(schemeId) || pubKey)`, idempotent write-once `registerPubKey`
  bounded by `MAX_PUBKEY_BYTES = 128 KiB` and the scheme's key bounds,
  `getPubKey` / `getPubKeyInfo`, a linear storage and load gas schedule
  (`G_PUBKEY_REGISTER_BASE`, `G_PUBKEY_STORE_BYTE`, `G_PUBKEY_LOAD_BASE`,
  `G_PUBKEY_LOAD_WORD`), and `verifyByKeyId` with exact `0x64000B` result and
  gas equivalence. Add the `PluggableCipherAccount` keyId-reference mode
  (`activeKeyId`, `initializeWithKeyId`, `createAccountWithKeyId` /
  `computeAddressWithKeyId`, `rotateCipherToKeyId`) for large-key,
  compact-signature schemes such as UOV and MAYO, and add the matching
  interface, parameter, rationale, compatibility, test, and security text.

* **Draft 5 (2026-12-09):** Absorb implementation and game-theory findings from
  the `iotex-core` `pqai` reference engine and align with `IIP-66` Draft 4:
  (1) isolate creator-keyed `VAULT_LOCAL` breaks (`MODE_SIG_EUF_CMA`, legacy
  `MODE_HASH_SECOND_PREIMAGE`) so they settle only that vault's escrow and never
  set `schemeBroken`, invalidate other vaults' exposure, or cancel pending
  promotions—closing the 1-tx third-party self-break griefing vector—while
  reserving `REGISTRANT_RESERVED_QV_SLOTS = 32` of `MAX_ACTIVE_QV_VAULTS = 128`
  active qualified-vault slots for the scheme's original registrant (`96` cap for
  third parties), adding anti-sniping deposit eligibility (`depositBlock <
  winningCommitBlock`), and specifying zero-allocation pre-decode canonical ABI
  frame validation; (2) replace the flat global last-anchor check with a
  per-role surviving `TIER_2_ANCHOR` floor across `ANCHOR_ROLE_CONSENSUS_VOTE`
  (`1<<0`), `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT` (`1<<1`), and
  `ANCHOR_ROLE_COLD_ROOT` (`1<<2`) requiring strictly prior active unbroken
  replacements, and align §5.3 with `IIP-66` Draft 4 `B4(b)` degraded
  `17..24`-seat committees (fixed quorum `17`, zeroed inactive slots);
  (3) expand `BunkerNet` (`4691`, `Height >= 1`) precompile sunset to disable
  all quantum-vulnerable elliptic-curve pairing and polynomial-commitment
  precompiles (`BN254` `0x06..0x08`, `KZG` `0x0a` + `EIP-4844` `0x03`,
  `BLS12-381` `0x0b..0x11`) and align P2P transport with `IIP-66 §8`
  (`/iotex-pqtls/1.0.0` TCP, `X25519MLKEM768` + RFC 9266
  `EXPORTER-iotex-p2p-pq-v1` initiator-first mutual PQ auth); (4) distinguish
  the two-tier economic profile between zero-value `BunkerNet` (`4691`) and
  real-value Mainnet (`4689` + `IIP-68` `BountyGuard`), prohibiting automatic
  cross-network promotion without Mainnet's own authenticated checks; (5) add
  §3.4 specifying `PluggableCipherAccount` (`EIP-1167` / `ERC-4337` v0.7 /
  `EIP-7702` / `ERC-1271`, `0x64000B -> 0x670001 -> 0x67000C` routing) with
  normative OTS/stateful key-burn and atomic rotation rules; and (6) move the
  calendar sprint schedule out of normative §2 into non-normative *Informative
  Rollout Notes*.

* **Draft 4 (2026-12-04):** Add scoped canonical evidence, same-block automatic
  quarantine, cohort canaries, capped custody-duration integrals and optimistic
  promotion with a narrow veto. Preserve locked awards and last-anchor dispatch;
  align IIP-64 dispatch prose with `0x64000B`; align `§5.3` with the shared
  `IIP-66 §6.1` `IoTeX-IIP67-Quarantine-v3` / `IoTeX-IIP66-EpochValidatorSet-v1`
  snapshot contract (`0x0000` EIP-191 strictly pre-Stage-B and `0x0012` FIPS 205
  `IoTeX-PQ-Quarantine-v1` at and after `IIP-66` Stage B `QConDualHeight`); incorporate `NARROW_SCHEME`, `WIRE_COMPATIBILITY`,
  `TIER_TIME`, and capability-intersection clauses; specify irrecoverable anti-Sybil
  burn to `CONSTITUTIONAL_BURN_SINK = 0x000000000000000000000000000000000000dEaD`
  (100% vetoed `PROMOTION_BOND`s, 90% expired canary commits, 50%/40%/10% expired
  ordinary vault commits); and align `BunkerNet` Phase II (Jan 2027) / `IIP-68`
  Phase III (Feb 2027) with the 100-Day End-to-End PQAI Sprint.

* **Draft 3 (2026-12-04):** Define locked winner awards, terminal bond settlement,
  bounded cleanup, qualified interval-union survival, fixed finalized anchor
  reservations, canonical v3 transcripts, immutable scheme identity, epoch/set/nonce
  quarantine binding, precise sandbox ABI/resource rules, aggregate budgets, and
  native-path gas equivalence. Remove unsupported soundness and latency claims.

* **Draft 2 (2026-12-04):** Move the sandbox to `0x67000C` to avoid EIP-2537;
  distinguish EVM chain ID `4691` from native chain ID `3`; anchor creation
  self-tests to a finalized post-registration blockhash; bound quadratic bonds
  to 16 concurrent commits and close expiry-withdrawal races; require a strict
  `17/24` quarantine quorum, the `SLH-DSA-SHA2-192s` Category 3 floor, and
  strictly one-way anchor rotation. Update interfaces and conformance cases.

## Copyright

Copyright and related rights waived via
[CC0](https://creativecommons.org/publicdomain/zero/1.0/).
