```
IIP: 67
Title: BunkerNet — Permissionless Cryptographic Bounty Arena and Forkless Cipher Evolution
Author: Raullen Chai (@raullenchai)
Discussions-to: https://github.com/iotexproject/iips/pull/95
Status: Draft
Type: Standards Track
Category: Core
Created: 2026-12-04
Revised: 2026-12-11 (Draft 8)
Requires: 60, 61
Stage-Prerequisites: BunkerNet Genesis (chainid 4691, Height >= 1, §2): standalone proving-ground genesis profile (co-launches PQ account, staking, and consensus primitives without Mainnet fork coupling); Mainnet Core (BunkerEvolutionHeight, §§1, 3-5): 60, 61 (standalone; independent of 64 and 65; consumes IIP-66 §6.1 active ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT epoch snapshot—initially 0x0012, cutting over to backupSubRoot such as 0x0022 if 0x0012 is quarantined—if Height >= QConDualHeight, else 0x0000 transitional snapshot); Cross-IIP Consumer Wiring: 64 (at IIP64ActivationHeight, 0x64000B / Type 0x05), 65 (at QSBHarmonizeHeight, §13.8), 66 (at QConDualHeight / QConPureHeight), 68 (Mainnet BountyGuard buckets)
```

## Simple Summary

This IIP specifies **BunkerNet**—IoTeX's brand-new, disruptive **experimental
PQAI Testnet** (`chainId 4691`), deliberately separate from IoTeX's existing
production-mirror **Canary Testnet** (`chainId 4690`)—and the on-chain protocol
machinery that turns IoTeX Layer-1 into a self-evolving, self-healing
cryptographic system. On `BunkerNet`, IoTeX tests radical, forward-looking
post-quantum and post-AI designs unconstrained by Mainnet backward compatibility;
experiments are free to succeed or fail and be discarded, and only battle-tested,
validated technologies graduate via Canary Testnet and independent audits to be
absorbed into IoTeX Mainnet (`chainId 4689`):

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

* **BunkerNet Experimental PQAI Testnet Profile (§2):** A domain-separated,
  zero-value **experimental PQAI Testnet** (`BUNKERNET_EVM_CHAIN_ID = 4691`,
  `BUNKERNET_NATIVE_CHAIN_ID = 3`)—distinct from both IoTeX's existing
  production-mirror **Canary Testnet** (`4690`, which tracks Mainnet tightly for
  release-candidate soaking) and **IoTeX Mainnet** (`4689`). Built as an
  unconstrained laboratory for disruptive PQAI experiments (not a competing L1 or
  token launch), `BunkerNet` runs `IIP-66`, `IIP-65`, and `IIP-64` from genesis
  with all quantum-vulnerable elliptic-curve pairing and polynomial-commitment
  precompiles disabled (`BN254` `0x06..0x08`, `KZG` `0x0a` + `EIP-4844` `0x03`,
  `BLS12-381` `0x0b..0x11`) and `/iotex-pqtls/1.0.0` (`TLS 1.3 X25519MLKEM768` +
  RFC 9266 `EXPORTER-iotex-p2p-pq-v1` initiator-first mutual PQ authentication)
  enforced. Experiments on `BunkerNet` may succeed or be discarded; only
  validated designs are hardened on Canary Testnet and absorbed into Mainnet.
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
  `HASH_SECOND_PREIMAGE`, `CANONICAL_PREIMAGE`, and canary-backed
  `SIG_CANARY_BACKED`) plus delegate canaries, on-chain positive/negative creation self-tests to
  prevent unclaimable "fake verifier" honeypots, zero-allocation pre-decode
  canonical ABI validation, anti-sniping deposit eligibility, registrant-reserved
  qualified-vault slots (`128` total / `32` reserved), and a front-running-resistant
  two-phase commit–reveal claim flow with bounded quadratic bonds, at most 16
  concurrent unrevealed commits, dedicated per-block break-reveal sandbox gas reservation with per-scheme congestion-paused reveal deadlines strictly capped at `2 * MAX_REVEAL_BLOCKS` (`2,880` blocks), rate-limited failed reveals, and bounded permissionless cleanup of expired commits. Self-tests use a
  precommitted, finalized blockhash anchor; passing is not a soundness proof.
* **Scheme Lifecycle and Emergency Circuit Breaker (§5):** Defines normative
  graduation criteria (`SHADOW` -> `COMBINER_ONLY` -> `ACTIVE` for `SIGNATURE`
  schemes, backed strictly by `SCHEME_WIDE` / canary-backed collateral, with
  `HASH`-kind promotion explicitly deferred under `ParamsV1`), strictly isolates
  creator-keyed `VAULT_LOCAL` breaks from `SCHEME_WIDE` promotion disqualification
  and quarantine, and specifies an emergency `QUARANTINED` transition triggered
  by canonical `SCHEME_WIDE` evidence under §5.4—with a separate epoch-scoped
  stateful `>= 17` (`17..24` active-seat degraded-committee) advisory attestation
  backstop (`attestQuarantine`, strictly barred from `TIER_2_ANCHOR`, and barred
  from `TIER_2_ACTIVE` under pre-Stage-B `0x0000` classical authority; under
  `ParamsV1`, delegate canaries likewise exclude `TIER_2_ANCHOR`, so anchors are
  quarantined only by hard fork) and a per-role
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
  rapid cryptanalytic advances on young post-quantum lattice candidates (such as
  `HAWK`)—increasingly assisted by automated and AI-driven search—demonstrate
  that mathematical assumptions can degrade on week-to-month timescales rather
  than 30-year cycles.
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
| `CONSTITUTIONAL_BURN_SINK` | `0x000000000000000000000000000000000000dEaD` | Irrecoverable anti-Sybil / griefing-deterrence burn sink (receives 100% of vetoed `PROMOTION_BOND`s, 90% of expired canary commit bonds, 50% of expired ordinary vault commit bonds, 50% of idle-reclaimed `ARENA_REGISTRATION_BOND`s, and 10% failed-reveal commit bond slashes) |
| `MAX_MODULE_BYTES` | `131,072` (128 KiB) | Consensus maximum `RV64IM` verifier blob size (single-tx EVM submissions remain subject to the 48 KiB execution-data limit) |
| `MAX_SANDBOX_MEM_BYTES` | `4,194,304` (4 MiB) | Maximum zero-initialized linear memory per sandbox invocation |
| `G_RV_BASE` | `2,500` gas | Base invocation overhead for `0x67000C` sandbox call |
| `G_RV_INST` | `1` gas | Per attempted instruction, except loads/stores cost 2 and DIV/REM families cost 8 |
| `G_RV_COPY_WORD` | `1` gas / 32 bytes | Copy code and input, rounded up once over their combined length |
| `G_RV_MEMORY_WORD` | `1` gas / 32 bytes | Charge all 4 MiB, including zero initialization, before execution |
| `MAX_SANDBOX_GAS_PER_BLOCK` | `20,000,000` Mainnet; `100,000,000` BunkerNet | Aggregate gas for all sandbox invocations per block (`4 * MAX_VERIFY_GAS_*`) |
| `RESERVED_BREAK_SANDBOX_GAS` | `5,000,000` Mainnet; `25,000,000` BunkerNet | Dedicated per-block sandbox gas lane (`1 * MAX_VERIFY_GAS_*`) reserved exclusively for `revealBreak`, `revealCanaryBreak`, and `proveHashCollision` |
| `MAX_SANDBOX_DEFER_ATTEMPTS_PER_BLOCK` | `16` | Maximum deferred sandbox-budget-exceeding transaction skips a block proposer attempts per block build before stopping further sandbox retries (proposer/mempool DoS cap, §3.2(5)) |
| `ANCHOR_DELAY_BLOCKS` | `24` | Fixed delay from challenge reservation to its anchor |
| `MAX_SANDBOX_INPUT_BYTES` | `12,288` | Framed input length limit for sandbox ABI version 1 (`64 + pubKeyMaxBytes + sigMaxBytes <= 12,288` for `RV64IM` `SIGNATURE` schemes) |
| `MAX_VERIFY_GAS_MAINNET` | `5,000,000` gas | Hard per-invocation sandbox gas cap on Mainnet |
| `MAX_VERIFY_GAS_BUNKERNET` | `25,000,000` gas | Hard per-invocation sandbox gas cap on `BunkerNet` |
| `ARENA_REGISTRATION_BOND` | `10,000` native units (`10^22` Rau) | Anti-exhaustion bond locked for `MIN_LOCK_BLOCKS` on `registerArenaScheme` (100% refundable if `>= 1` qualified vault was created; 50% burned to `CONSTITUTIONAL_BURN_SINK` on idle reclamation with zero qualified vaults, §3.1) |
| `MAX_ARENA_REGISTRATIONS_PER_BLOCK` | `2` | Hard per-block burst cap on `registerArenaScheme` calls to prevent `0x8000..0xFFFF` ID exhaustion |
| `MAX_ARENA_REGISTRATIONS_PER_EPOCH` | `8` | Hard per-epoch cap on `registerArenaScheme` calls (alongside the 2/block burst cap) to prevent `0x8000..0xFFFF` ID exhaustion (§3.1) |
| `ARENA_REGISTRANT_COOLDOWN_BLOCKS` | `24` blocks (~60s) | Minimum per-address cooldown between `registerArenaScheme` calls on zero-value testnets |
| `MIN_BOUNTY_STAKE` | `10,000` native units (`10^22` Rau) | Minimum principal required to open a `BountyVault` (zero-value proving-ground units on `BunkerNet`; real economic `IOTX` on Mainnet, §2 / §5.4) |
| `MIN_LOCK_BLOCKS` | `1,036,800` (~30 days at 2.5s) | Minimum vault and arena-registration bond lock duration |
| `MAX_ACTIVE_QV_VAULTS` | `128` | Maximum active qualified vaults tracked per scheme for bounded exposure accounting |
| `REGISTRANT_RESERVED_QV_SLOTS` | `32` | Active qualified-vault slots reserved exclusively for a scheme's original `registrant` (third-party creators capped at `96`) |
| `CLAIM_BOND` | `100` native units (`10^20` Rau) | Base anti-spam bond; `commitBreak` requires `CLAIM_BOND * (1 + k)^2`, refunded on valid reveal |
| `MAX_ACTIVE_COMMITS_PER_VAULT` | `16` | Maximum concurrent unrevealed commits per vault |
| `MIN_COMMIT_BLOCKS` | `24` blocks (~60s) | Minimum commit–reveal delay and scheme-registration-to-anchor delay |
| `MAX_REVEAL_BLOCKS` | `1,440` uncongested blocks (~1 hour; `2,880`-block hard wall) | Maximum uncongested reveal window after `commitBreak` before bond forfeiture; per-scheme congestion pause (`schemeCongestedBlocks[schemeId]`) is strictly capped at `MAX_REVEAL_BLOCKS`, giving a hard expiry wall of `2 * MAX_REVEAL_BLOCKS = 2,880` blocks (§3.2 / §4.3) |
| `FAILED_REVEAL_COOLDOWN` | `12` blocks (~30s) | Mandatory per-commit cooldown (paired with a 10% `bondPaid` slash to `CONSTITUTIONAL_BURN_SINK`) after a post-commitment failed `revealBreak` / `revealCanaryBreak` verification attempt (§4.3) |
| `CIRCUIT_BREAKER_QUORUM` | `17` (`floor(2*24/3) + 1`, strictly `> 2/3`) | Fixed supermajority quorum across `17..24` active epoch block-producing delegates (`17 <= activeCount <= 24`, rotated from 36 consensus delegates) for non-anchor `attestQuarantine` and `attestVetoPromotion` |
| `CANARY_QUARANTINE_THRESHOLD` | `17` | Distinct current-epoch broken delegate canaries required for standalone automatic `SCHEME_WIDE` canary quarantine on non-anchor `SIGNATURE` schemes (`TIER_2_ANCHOR` excluded under `ParamsV1`; `0x0000`-registered canaries excluded for `TIER_2_ACTIVE`; `8` broken canaries suffice only with the `17`-signer Stage B+ `attestQuarantine` quorum, §5.4) |
| `CANARY_QUORUM_ASSIST_THRESHOLD` | `8` | Minimum current-epoch broken delegate canaries (excluding `0x0000`-registered canaries for `TIER_2_ACTIVE`) that elevate a same-epoch `17`-signer `attestQuarantine` quorum on a non-anchor scheme to confirmed `SCHEME_WIDE` break (`schemeBroken = true`) |
| `ANCHOR_ROLE_CONSENSUS_VOTE` | `1 << 0` (`0x01`) | Immutable `SchemeRecord.anchorRoles` bit for ephemeral BFT consensus votes/headers (e.g., `0x0030`, `0x0032`) |
| `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT` | `1 << 1` (`0x02`) | Immutable `SchemeRecord.anchorRoles` bit for online sub-root, epoch checkpoints, P2P auth, and Stage B+ quarantine (e.g., `0x0012`, `0x0022`) |
| `ANCHOR_ROLE_COLD_ROOT` | `1 << 2` (`0x04`) | Immutable `SchemeRecord.anchorRoles` bit for offline cold-root custody (e.g., `0x0012`, `0x0022`) |
| `FLAG_OTS` | `1 << 0` (`0x01`) | Immutable `SchemeRecord.flags` bit marking one-time signature schemes (prohibits PubKey-ID cache & `ERC-1271`, mandates single-use key burn / atomic rotation) |
| `FLAG_BOUNDED_LEAF` | `1 << 1` (`0x02`) | Immutable `SchemeRecord.flags` bit marking bounded-leaf stateful schemes (prohibits PubKey-ID cache & `ERC-1271`, mandates monotonic leaf-watermark tracking) |
| `GRADUATION_MIN_BLOCKS` | `6,220,800` (~180 days) | Minimum cumulative unbroken `SCHEME_WIDE` / canary-backed survival before `COMBINER_ONLY` (and additional `ACTIVE`) eligibility |
| `PUBKEY_DOMAIN_TAG` | `"BUNKERNET_PUBKEY_V2"` | ASCII domain separator of the PubKey-ID cache identifier binding `(schemeId, codeHash, pubKey)` (§3.5.1) |
| `MAX_PUBKEY_BYTES` | `45,056` (44 KiB) | Maximum single-tx public key length accepted by `registerPubKey` (fits within the 48 KiB EVM execution-data limit alongside ABI framing; admits compressed UOV `uov-Ip-pkc` at 43,576 B) |
| `MAX_PUBKEY_BYTES_PER_BLOCK` | `65,536` (64 KiB) | Maximum aggregate fresh public-key bytes stored across all `registerPubKey` calls in a single block |
| `G_PUBKEY_REGISTER_BASE` | `20,000` gas | Fresh-registration charge for the cache metadata entry |
| `G_PUBKEY_STORE_BYTE` | `200` gas / byte | Linear storage charge per stored key byte in the flat content-addressed blob store (`625` gas/byte required if backed by 32-byte EVM storage slots; §3.5.2 mandates the flat blob store) |
| `G_PUBKEY_LOAD_BASE` | `2,100` gas | Per-lookup charge for reading a cache entry's metadata |
| `G_PUBKEY_LOAD_WORD` | `100` gas / 32 bytes | Per-word charge for loading cached key material |

EVM contracts and Type `0x05` / SelfTest / Commit / Quarantine transcripts MUST
bind `uint64_be(evmChainId)` (`4691`); native `iotex-core` `IIP-65` / `IIP-66`
protocol envelopes MUST bind `uint32_be(nativeChainId)` (`3`) per their respective
specifications, as detailed in §2.

All consensus-critical timing rules in this IIP are expressed in **block
heights** or **epoch numbers** (resolved via `iotex-core` `rolldpos`
`GetEpochLastBlockHeight(epoch)` across all sub-epoch regimes; nominally `1,440`
blocks per epoch in steady state); implementations MUST NOT depend on host
wall-clock time (`time.Now()`).

### 2. `BunkerNet` Network Profile

`BunkerNet` is IoTeX's **radical, disruptive experimental PQAI Testnet** running
`iotex-core` (see `IIP-63` for the three-network charter). Whereas the existing
**IoTeX Testnet (`chainId 4690`, native `2`)** functions as a production-mirror
**Canary Testnet** tightly coupled to Mainnet (`chainId 4689`, native `1`) for
release-candidate soaking and upgrade parity, `BunkerNet` (`chainId 4691`, native
`3`) is a clean-slate experimental testnet where bold PQAI designs are tested
openly without legacy constraints. `BunkerNet` is neither a separate Layer-1 nor
a token launch: experiments run on `BunkerNet` may succeed or fail and be
discarded, and **only proven, audited technologies graduate via Canary Testnet
and are absorbed into Mainnet**.

`BunkerNet` runs with the following genesis and protocol configuration:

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
| `0x0100 .. 0x7FFF` | On-Chain Governance | Forkless governed `RV64IM` cipher modules (enacted strictly into `TIER_0_SHADOW` on Mainnet and `BunkerNet` without a hard fork, advancing only via §5.4 promotion; optionally accelerated by consensus-equivalent native Go fast-paths in later client releases) |
| `0x8000 .. 0xFFFF` | Permissionless (`BunkerNet` only) | Permissionless registration in `BunkerNet` `CipherRegistry` (subject to `ARENA_REGISTRATION_BOND`, per-address cooldown, `MAX_ARENA_REGISTRATIONS_PER_BLOCK = 2`, `MAX_ARENA_REGISTRATIONS_PER_EPOCH = 8`, and permissionless idle reclamation after `MIN_LOCK_BLOCKS`); MUST reject fresh registration on Mainnet |

**Arena ID exhaustion defense & idle reclamation (`0x8000 .. 0xFFFF`).** Native
(`0x0001..0x00FF`) and governed (`0x0100..0x7FFF`) `schemeId`s never wrap or
recycle. To prevent rapid exhaustion or zero-cost squatting of the 32,768 arena
`schemeId`s (`0x8000..0xFFFF`), `registerArenaScheme` on `BunkerNet` MUST
enforce five anti-exhaustion controls simultaneously: (1) an exact bond
`msg.value == ARENA_REGISTRATION_BOND` (`10,000` native units = `10^22` Rau)
locked for `MIN_LOCK_BLOCKS` (`1,036,800` blocks, ~30 days); (2) a per-address
rate limit on zero-value testnets (`block.chainid == 4691`) rejecting more than
one `registerArenaScheme` call from the same `msg.sender` within
`ARENA_REGISTRANT_COOLDOWN_BLOCKS = 24` blocks; (3) a global per-block burst cap
rejecting any `registerArenaScheme` call beyond
`MAX_ARENA_REGISTRATIONS_PER_BLOCK = 2` registrations in the same block; (4) a
global per-epoch cap rejecting any `registerArenaScheme` call beyond
`MAX_ARENA_REGISTRATIONS_PER_EPOCH = 8` registrations in the same consensus
epoch (stretching worst-case saturated allocation of 32,768 IDs from ~11.4
hours to >170 days even before reclamation); and (5) **permissionless idle
reclamation with 50% bond burn**: at `block.number >= registeredBlock +
MIN_LOCK_BLOCKS`, `withdrawArenaRegistrationBond(schemeId)` refunds **100%** of
`ARENA_REGISTRATION_BOND` and retains `schemeId` permanently **only if**
`schemeId` has had at least one qualified vault (`qualifiedVaultCount[schemeId]
> 0`). If `schemeId` remains in `TIER_0_SHADOW` with **zero qualified vaults**
(`qualifiedVaultCount[schemeId] == 0`), zero active/unsettled vaults, zero
pending promotion proposals, and zero cached PubKey entries
(`cachedPubKeyCount[schemeId] == 0`) at `block.number >= registeredBlock +
MIN_LOCK_BLOCKS`, **anyone** may call `reclaimIdleArenaScheme(schemeId)` (or the
registrant may surrender it via `withdrawArenaRegistrationBond(schemeId)`),
which clears the idle `SchemeRecord`, returns `schemeId` to the deterministic
arena free pool (reallocated before advancing `nextArenaSchemeId`), and
**irrecoverably burns 50%** (`floor(ARENA_REGISTRATION_BOND / 2)`) of the locked
bond to `CONSTITUTIONAL_BURN_SINK` (`0x000000000000000000000000000000000000dEaD`)—crediting
10% (`floor(ARENA_REGISTRATION_BOND / 10)`) to a third-party caller as a keeper
bounty and the remaining 40% to `registrant` (or 50% to `registrant` on voluntary
surrender)—so ID squatting is economically penalized and cannot permanently
exhaust `0x8000..0xFFFF`.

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

1. **Permitted ISA & Normative `RV64IM` Opcode Whitelist:** Unprivileged 32-bit
   `RV64I` + `M` standard instructions (`instr[1:0] == 0b11`) ONLY, restricted
   to the exhaustive 63-mnemonic whitelist below. **Every encoding not matching
   this whitelist MUST trap immediately**, including compressed 16-bit encodings
   (`C`), floating-point (`F`, `D`, `Q`), vector (`V`), atomics (`A`), CSRs and
   privileged instructions, **`MISC-MEM` (`opcode = 0x0F`, including `FENCE`,
   `FENCE.TSO`, `PAUSE`, `FENCE.I`, and `CBO.*`)**, **`EBREAK`**, **all RISC-V
   architectural `HINT` encodings** (any `LUI`, `AUIPC`, `OP-IMM`, `OP-IMM-32`,
   `OP`, or `OP-32` instruction with destination `rd == x0`, **except** canonical
   `NOP = ADDI x0, x0, 0 = 0x00000013`; `JAL` and `JALR` with `rd == x0` remain
   permitted unconditional jumps/returns, and `x0` remains valid as a zero-valued
   source `rs1`/`rs2`), and **all reserved shift encodings**:
   * **Upper-immediate & Jumps (`4`):** `LUI` (`opcode=0x37`, `rd!=0`), `AUIPC`
     (`0x17`, `rd!=0`), `JAL` (`0x6F`), `JALR` (`0x67`, `funct3=0x0` only). Any
     control-transfer target address outside `[0x1000, 0x1000 + codeBytes)` or
     not 4-byte aligned (`target % 4 != 0`, evaluated after `(rs1 + imm) & ~1`
     for `JALR`) traps immediately.
   * **Branches (`6`, `opcode=0x63`):** `BEQ` (`funct3=0x0`), `BNE` (`0x1`),
     `BLT` (`0x4`), `BGE` (`0x5`), `BLTU` (`0x6`), `BGEU` (`0x7`). (`funct3` in
     `{0x2, 0x3}` traps; taken target misaligned or outside `[0x1000, 0x1000 + codeBytes)` traps.)
   * **Loads (`7`, `opcode=0x03`):** `LB` (`funct3=0x0`), `LH` (`0x1`), `LW`
     (`0x2`), `LD` (`0x3`), `LBU` (`0x4`), `LHU` (`0x5`), `LWU` (`0x6`).
     (`funct3=0x7` traps; load into `rd == x0` performs full address, alignment, and permission checks, charges the 2-gas load cost, and discards the loaded value.)
   * **Stores (`4`, `opcode=0x23`):** `SB` (`funct3=0x0`), `SH` (`0x1`), `SW`
     (`0x2`), `SD` (`0x3`). (`funct3` in `0x4..0x7` traps.)
   * **64-bit Immediate ALU (`9`, `opcode=0x13`, `rd!=0` except exact `NOP = 0x00000013`):**
     `ADDI` (`funct3=0x0`), `SLTI` (`0x2`), `SLTIU` (`0x3`), `XORI` (`0x4`),
     `ORI` (`0x6`), `ANDI` (`0x7`), `SLLI` (`0x1` with `instr[31:26]==0b000000`
     only), `SRLI` (`0x5` with `instr[31:26]==0b000000` only), `SRAI` (`0x5`
     with `instr[31:26]==0b010000` only; any other `instr[31:26]` traps).
   * **32-bit Immediate ALU (`4`, `opcode=0x1B`, `rd!=0`):** `ADDIW`
     (`funct3=0x0`), `SLLIW` (`0x1` with `instr[31:25]==0b0000000` only),
     `SRLIW` (`0x5` with `instr[31:25]==0b0000000` only), `SRAIW` (`0x5` with
     `instr[31:25]==0b0100000` only). Any `shamt[5]==1` or other `funct3`/`funct7` traps.
   * **64-bit Register ALU (`18`, `opcode=0x33`, `rd!=0`):**
     * `funct7==0x00`: `ADD` (`0x0`), `SLL` (`0x1`), `SLT` (`0x2`), `SLTU` (`0x3`), `XOR` (`0x4`), `SRL` (`0x5`), `OR` (`0x6`), `AND` (`0x7`);
     * `funct7==0x20`: `SUB` (`0x0`), `SRA` (`0x5`) only;
     * `funct7==0x01` (`M`): `MUL` (`0x0`), `MULH` (`0x1`), `MULHSU` (`0x2`), `MULHU` (`0x3`), `DIV` (`0x4`), `DIVU` (`0x5`), `REM` (`0x6`), `REMU` (`0x7`).
   * **32-bit Register ALU (`10`, `opcode=0x3B`, `rd!=0`):**
     * `funct7==0x00`: `ADDW` (`0x0`), `SLLW` (`0x1`), `SRLW` (`0x5`) only;
     * `funct7==0x20`: `SUBW` (`0x0`), `SRAW` (`0x5`) only;
     * `funct7==0x01` (`M`): `MULW` (`0x0`), `DIVW` (`0x4`), `DIVUW` (`0x5`), `REMW` (`0x6`), `REMUW` (`0x7`) only.
   * **System (`1`, `opcode=0x73`):** Exact 32-bit word `0x00000073` (`ECALL`)
     with runtime `a7 == 0` ONLY. `EBREAK` (`0x00100073`) and all other `0x73`
     words or `a7 != 0` values trap immediately.
2. **Division / Overflow Determinism:** Arithmetic wraps modulo `2^64`.
   Signed division truncates toward zero; remainder has the dividend's sign.
   `DIV` and `DIVU` with divisor zero return `0xffffffffffffffff`; `REM` and
   `REMU` return the dividend. `DIV(INT64_MIN,-1)` returns `INT64_MIN` and
   `REM(INT64_MIN,-1)` returns zero. The W forms apply these rules at 32 bits
   and sign-extend the result to 64 bits, including DIVUW and REMUW. Engines
   MUST handle exceptional operands before issuing native CPU division; host
   traps, floating-point division, and host-language floor division are invalid.
3. **Hermetic Isolation & Exit Semantics (`VERIFY` vs. `HASH`):** No host state,
   entropy, block headers, syscalls, floating point, atomics, or privileged
   state is available. The sole valid exit is `ECALL` (`0x00000073`) with
   `a7 == 0` and `a0 ∈ {0, 1}` (any `a0 > 1` traps).
   * For **`VERIFY` (`selector == 1`)**, `a0 == 1` indicates a valid signature
     (`success = true, valid = true`) and `a0 == 0` indicates clean cryptographic
     rejection (`success = true, valid = false`), distinct from a trap
     (`success = false`).
   * For **`HASH` (`selector == 2`)**, a valid hash computation **MUST** write
     the 32-byte digest at `[0x24000, 0x24020)` and exit via `ECALL` (`a7 == 0`)
     with **`a0 == 1`** (`success = true, valid = true, output = mem[0x24000..0x24020]`).
     Exiting `HASH` with `a0 == 0` denotes clean input rejection (`success = true,
     valid = false`), is **never** accepted as a valid hash output by self-tests,
     vaults, or collision proofs, and MUST NOT compare equal to another rejected
     call; exiting `HASH` with any `a0 > 1` traps (`success = false`).
4. **Sandbox ABI version 1 & Registration Frame-Bound Check:** Module bytes are
   raw little-endian 32-bit `RV64IM` instructions, entry PC `0x1000`, length a
   positive multiple of four, at most `MAX_MODULE_BYTES` (`131,072` B, 128 KiB).
   Compressed encodings are prohibited. The input frame copied into
   `[0x21000, 0x21000 + inputLength)` consists of four `uint64_le` header words
   `(selector, pubKeyLength, msgLength, auxLength)` (32 bytes total) followed
   immediately by `pubKey[pubKeyLength] || msg[msgLength] || aux[auxLength]`,
   without padding or trailing bytes, where **`inputLength = 32 + pubKeyLength +
   msgLength + auxLength`** is the **exact total frame length in bytes** and
   MUST satisfy `32 <= inputLength <= MAX_SANDBOX_INPUT_BYTES` (`12,288`).
   Registers initially contain zero except `sp = 0x400000`, `a0 = 0x21000`,
   **`a1 = inputLength` (the exact total byte length of the framed input at
   `0x21000`)**, and `a2 = 0x24000`.
   Selectors are `VERIFY = 1` and `HASH = 2`; `HASH` requires `pubKeyLength == 0`
   and `auxLength == 0`. `VERIFY` requires `msgLength == 32` (32-byte digest)
   and `pubKeyLength` / `auxLength` (signature length) within the scheme's
   registered bounds. Consequently, **registration of any `RV64IM` scheme
   (`0x0100..0xFFFF`) MUST revert if its declared bounds cannot fit inside the
   12,288-byte ABI v1 frame**: for `SIGNATURE`, `registerArenaScheme` and
   `enactGovernedScheme` MUST require `0 < pubKeyMinBytes <= pubKeyMaxBytes`,
   `0 < sigMaxBytes`, and **`64 + uint64(pubKeyMaxBytes) + uint64(sigMaxBytes)
   <= MAX_SANDBOX_INPUT_BYTES` (`12,288`, i.e., `pubKeyMaxBytes + sigMaxBytes <=
   12,224`)**; for `HASH`, registration MUST require `pubKeyMinBytes == 0 &&
   pubKeyMaxBytes == 0 && sigMaxBytes == 0`.
   All unspecified bytes of the 4 MiB address space start at zero on every call.
   * `[0, 0x1000)` is unmapped; `[0x1000, 0x21000)` is read-only code storage.
     Only `[0x1000, 0x1000 + codeBytes)` is executable; PC MUST be 4-byte aligned.
   * `[0x21000, 0x24000)` is read-only input storage, never executable.
   * `[0x24000, 0x400000)` is read/write heap and stack, never executable.
     `HASH` writes its 32-byte digest at `[0x24000, 0x24020)` and exits with `a0 == 1`; `VERIFY` returns via `a0` only.
   All multi-byte accesses MUST be naturally aligned. Check the entire access
   range using non-wrapping arithmetic after architectural address calculation.
   Crossing the guard, memory limit, or a permission boundary traps. No writable
   byte may be executable; no invocation may observe another invocation's data.
5. **Metering, Dedicated Break-Evidence Lane, and Non-Includable Block Budget:**
   Precharge `G_RV_BASE + ceil((codeBytes+frameBytes)/32) +
   MAX_SANDBOX_MEM_BYTES/32` before allocating, copying, or initializing memory.
   There is no later memory expansion fee: the full linear space is prepaid.
   Before each attempted instruction (including a trapping instruction and
   ECALL), charge 1 gas; loads/stores cost 2 instead; DIV/DIVU/REM/REMU and W
   forms cost 8 instead. Instruction fetch permission failures charge no new
   instruction. If a charge exceeds the remaining per-invocation budget, consume
   that remaining budget and fail without executing the operation. Other traps
   retain charges already incurred. Return `(success, valid, gasUsed)`; only
   successful execution can supply a positive or negative self-test result.
   The caller MUST enforce both the registered per-call ceiling (`maxVerifyGas`)
   and the network cap (`MAX_VERIFY_GAS_*`), reserve `maxVerifyGas` from the
   block sandbox budget before each call, and refund **only unused headroom
   (`maxVerifyGas - gasUsed`)** to that budget afterward. **Sandbox gas
   (`gasUsed`) consumed by a reverted call MUST stay debited from the block
   sandbox budget**—an EVM revert or trap rolls back contract state, never CPU
   work already executed inside `0x67000C`. Every nested creation/hash check
   counts separately. No wall-clock timeout is a consensus rule.
   * **Aggregate block budget & dedicated break-evidence reservation:**
     `MAX_SANDBOX_GAS_PER_BLOCK` MUST satisfy **`>= 4 * MAX_VERIFY_GAS_*`**
     (`20,000,000` gas on Mainnet vs. `5,000,000` per-call cap; `100,000,000`
     gas on `BunkerNet` vs. `25,000,000` per-call cap). Of each block's aggregate
     budget, **one full `RESERVED_BREAK_SANDBOX_GAS = MAX_VERIFY_GAS_*` lane**
     (`5,000,000` Mainnet / `25,000,000` `BunkerNet`) is **reserved exclusively**
     for break-evidence resolution calls (`BountyVaultRegistry.revealBreak`,
     `CipherRegistry.revealCanaryBreak`, and `CipherRegistry.proveHashCollision`).
     Ordinary sandbox consumers (`0x64000B`, `verifyByKeyId`, vault/canary
     creation self-tests) draw strictly from the general pool
     (`MAX_SANDBOX_GAS_PER_BLOCK - RESERVED_BREAK_SANDBOX_GAS`), while
     break-evidence calls draw from the reserved lane first and may spill into
     any remaining general pool up to `MAX_SANDBOX_GAS_PER_BLOCK`.
   * **Non-includable block-budget exhaustion, proposer/mempool admission cap, & bounded per-scheme congestion clock:**
     A transaction that cannot reserve its required `maxVerifyGas` ceiling from
     its eligible block sandbox pool is **non-includable in that block**
     (analogous to exceeding the EVM block gas limit): block proposers MUST skip
     / defer it to a later block without charging sender gas or mutating state,
     and validators MUST reject as invalid any block containing a transaction
     that breaches the block sandbox budget. To prevent attackers from DoS'ing
     block proposers with unbounded free mid-execution retries, block builders
     MUST enforce a hard per-block deferral attempt cap of
     **`MAX_SANDBOX_DEFER_ATTEMPTS_PER_BLOCK = 16`** total deferred
     sandbox-budget skips per block build (and at most **1** skip attempt per
     transaction per block), stopping further sandbox-tx retries for that block
     once reached and deprioritizing/evicting senders whose transactions
     repeatedly exceed the remaining block sandbox budget; mempool admission
     MUST reject any transaction targeting a scheme with `maxVerifyGas >
     MAX_VERIFY_GAS_*` and SHOULD cap per-sender pending sandbox transactions so
     their aggregate declared `maxVerifyGas` does not exceed
     `MAX_SANDBOX_GAS_PER_BLOCK`.
     At block epilogue, if the remaining break-eligible sandbox budget in block
     `H` is strictly less than `MAX_VERIFY_GAS_*` (i.e., an exhausted sandbox
     budget that could not admit another worst-case break reveal), the protocol
     increments the **per-scheme** monotonic counter
     `uint64 schemeCongestedBlocks[schemeId]` by `1` **exclusively for each
     `schemeId` that executed at least one break-evidence invocation
     (`revealBreak`, `revealCanaryBreak`, or `proveHashCollision`) in block `H`**
     (a bounded set of at most `floor(MAX_SANDBOX_GAS_PER_BLOCK / 133,572)`
     schemes per block)—never a global counter across unrelated schemes. Each
     commit's congestion pause credit is strictly capped at
     `min(schemeCongestedBlocks[schemeId] - commitCongestedBaseline,
     MAX_REVEAL_BLOCKS)` (§4.3), yielding an absolute hard reveal expiry wall of
     **`2 * MAX_REVEAL_BLOCKS = 2,880` blocks** so every commit is guaranteed to
     expire and `withdrawExpiredVault` can never be wedged indefinitely.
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
        uint8      anchorRoles;     // Immutable ANCHOR_ROLE_* bitmask (0x01..0x07 for TIER_2_ANCHOR; 0 otherwise)
        uint8      flags;           // Immutable FLAG_OTS (0x01) | FLAG_BOUNDED_LEAF (0x02) bitmask
        bytes32    codeHash;        // keccak256 of RV64IM blob (or canonical spec tag for native IDs)
        uint32     pubKeyMinBytes;
        uint32     pubKeyMaxBytes;
        uint32     sigMaxBytes;
        uint64     maxVerifyGas;
        address    registrant;
        uint64     registeredBlock;
        uint64     tierUpdatedBlock;
        string     metadataURI;     // Informational spec / source URI ONLY (never parsed by consensus)
    }

    event SchemeRegistered(
        uint16 indexed schemeId,
        SchemeKind kind,
        SchemeTier initialTier,
        uint8 anchorRoles,
        uint8 flags,
        bytes32 indexed codeHash,
        address indexed registrant
    );

    event SchemeTierChanged(
        uint16 indexed schemeId,
        SchemeTier oldTier,
        SchemeTier newTier,
        uint64 effectiveBlock
    );

    event QuarantineAttested(
        uint16 indexed schemeId,
        uint64 indexed epoch,
        uint8 slot,
        address indexed operator,
        uint8 attestationCount
    );

    event PromotionVetoAttested(
        uint16 indexed schemeId,
        uint64 indexed epoch,
        uint8 slot,
        address indexed operator,
        uint8 attestationCount
    );

    event CriticalAnchorBreakAlert(uint16 indexed schemeId);
    event CanaryBroken(
        uint16 indexed schemeId,
        uint64 indexed cohortEpoch,
        uint64 indexed delegateId,
        address claimant,
        uint8 epochBrokenCount
    );

    /// @notice Emitted once, on the first registration of a cached public key (§3.5).
    event PubKeyRegistered(
        bytes32 indexed keyId,
        uint16 indexed schemeId,
        address indexed registrant,
        uint32 pubKeyLength
    );

    /// @notice Emitted when an idle Arena scheme ID (0x8000..0xFFFF) with zero qualified vaults is reclaimed after MIN_LOCK_BLOCKS.
    event ArenaSchemeReclaimed(
        uint16 indexed schemeId,
        address indexed registrant,
        address indexed caller,
        uint256 burnedAmount
    );

    /// @notice Permissionless registration in 0x8000..0xFFFF (enabled on BunkerNet; reverts on Mainnet).
    /// @dev Requires msg.value == ARENA_REGISTRATION_BOND (locked for MIN_LOCK_BLOCKS),
    /// per-address 24-block cooldown on zero-value testnets, <= 2 registrations/block,
    /// <= 8 registrations/epoch, and 64 + pubKeyMaxBytes + sigMaxBytes <= MAX_SANDBOX_INPUT_BYTES (12,288) for SIGNATURE.
    function registerArenaScheme(
        SchemeKind kind,
        uint8 flags,
        bytes calldata rv64imCode,
        uint32 pubKeyMinBytes,
        uint32 pubKeyMaxBytes,
        uint32 sigMaxBytes,
        uint64 maxVerifyGas,
        string calldata metadataURI
    ) external payable returns (uint16 schemeId);

    /// @notice Reclaim ARENA_REGISTRATION_BOND at block.number >= registeredBlock + MIN_LOCK_BLOCKS.
    /// @dev Refunds 100% and keeps schemeId permanently if qualifiedVaultCount[schemeId] > 0;
    /// if zero qualified vaults (and idle), reclaims schemeId to the arena free pool and burns 50% to CONSTITUTIONAL_BURN_SINK.
    function withdrawArenaRegistrationBond(uint16 schemeId) external;

    /// @notice Permissionlessly reclaim an idle Arena scheme ID (0x8000..0xFFFF, TIER_0_SHADOW, zero qualified/active vaults/pubkeys)
    /// at block.number >= registeredBlock + MIN_LOCK_BLOCKS.
    /// @dev Returns schemeId to the arena free pool, burns 50% of ARENA_REGISTRATION_BOND to CONSTITUTIONAL_BURN_SINK,
    /// credits 10% to msg.sender, and credits 40% to registrant.
    function reclaimIdleArenaScheme(uint16 schemeId) external;

    /// @notice Register an unused governed ID (0x0100..0x7FFF) strictly into TIER_0_SHADOW.
    /// @dev targetTier MUST equal SchemeTier.TIER_0_SHADOW (reverts otherwise); anchorRoles is fixed to 0.
    /// TIER_2_ANCHOR installation is permitted ONLY via hard-fork ParamsVn until a constitutional IIP is ratified.
    function enactGovernedScheme(
        uint16 schemeId,
        SchemeKind kind,
        SchemeTier targetTier,
        uint8 flags,
        bytes calldata rv64imCode,
        uint32 pubKeyMinBytes,
        uint32 pubKeyMaxBytes,
        uint32 sigMaxBytes,
        uint64 maxVerifyGas,
        uint64 effectiveBlock,
        string calldata metadataURI
    ) external;

    /// @notice Stateful single-delegate advisory quarantine attestation (~16 KB per SLH-DSA tx, < 48 KiB cap).
    /// @dev Reverts unconditionally for TIER_2_ANCHOR, and reverts for TIER_2_ACTIVE under 0x0000 pre-Stage-B authority.
    /// The 17th unique valid slot attestation in the same epoch triggers execution to TIER_3_QUARANTINED.
    function attestQuarantine(
        uint16 schemeId,
        uint64 epoch,
        uint8 slot,
        bytes calldata sig
    ) external;

    /// @notice Stateful single-delegate predicate-selectivity promotion-veto attestation (~16 KB per SLH-DSA tx, < 48 KiB cap).
    /// @dev The 17th unique valid slot attestation in the same epoch before windowEndBlock cancels the proposal.
    function attestVetoPromotion(
        uint16 schemeId,
        uint64 epoch,
        uint8 slot,
        bytes calldata sig
    ) external;

    function proveHashCollision(uint16 schemeId, bytes calldata m1, bytes calldata m2) external;
    function reserveCanonicalPreimage(uint16 schemeId) external returns (uint64 anchorBlock);
    function materializeCanonicalPreimage(uint16 schemeId) external returns (bytes32 canonicalSeed);
    // Encoded parameters MUST follow the exact versioned rules in section 5.4:
    // authenticated under the exact §5.3 snapshot key/profile; reverts for TIER_2_ANCHOR under ParamsV1.
    function registerDelegateCanaryKey(uint16 schemeId, bytes calldata registration) external;
    function commitCanaryBreak(
        uint16 schemeId,
        uint64 cohortEpoch,
        uint64 delegateId,
        bytes32 commitHash
    ) external payable returns (uint64 commitId);
    function revealCanaryBreak(uint16 schemeId, bytes calldata committedProof) external;
    function proposePromotion(uint16 schemeId, SchemeTier targetTier, bytes32 reproBuildHash) external payable;
    function finalizePromotion(uint16 schemeId) external;
    function expirePromotion(uint16 schemeId) external;
    function enactOptimisticPromotion(uint16 schemeId, bytes calldata finalizedReceipt) external;
    function quarantineEpoch(uint16 schemeId) external view returns (uint64);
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

Registration MUST reject zero/invalid kind, invalid `flags` (`(flags & ~0x03) != 0`,
or `flags != 0` when `kind == SchemeKind.HASH`), empty or oversized code
(`> MAX_MODULE_BYTES`), invalid length bounds (including any `RV64IM`
`SIGNATURE` scheme with `64 + uint64(pubKeyMaxBytes) + uint64(sigMaxBytes) >
MAX_SANDBOX_INPUT_BYTES` or `HASH` scheme with nonzero key/sig bounds), and gas
ceilings above the network cap or below invocation setup cost. `registerArenaScheme`
MUST additionally enforce `msg.value == ARENA_REGISTRATION_BOND` (locked for
`MIN_LOCK_BLOCKS`), per-sender `ARENA_REGISTRANT_COOLDOWN_BLOCKS = 24` rate
limiting on zero-value testnets, `<= MAX_ARENA_REGISTRATIONS_PER_BLOCK = 2`
arena registrations per block, and `<= MAX_ARENA_REGISTRATIONS_PER_EPOCH = 8`
arena registrations per epoch. `enactGovernedScheme` MUST strictly require
`targetTier == SchemeTier.TIER_0_SHADOW` (reverting for any other tier) and set
`anchorRoles = 0`; **installing a `TIER_2_ANCHOR` scheme is permitted ONLY via
a hard-fork parameter upgrade (`ParamsVn` in `genesis.go`, which sets immutable
`anchorRoles` in `0x01..0x07`) until a formal constitutional anchor-admission
IIP is ratified**. Native (`0x0001..0x00FF`) and governed (`0x0100..0x7FFF`)
scheme IDs never wrap or recycle; Arena IDs (`0x8000..0xFFFF`) never wrap and
may be recycled ONLY via idle reclamation (`reclaimIdleArenaScheme` or idle
`withdrawArenaRegistrationBond` after `MIN_LOCK_BLOCKS` with zero qualified
vaults, zero active vaults/proposals, zero cached pubkeys, and 50% bond burn per
§3.1). For any active scheme, `kind`, `anchorRoles`, `flags`, `codeHash`, code,
ABI version, length bounds, gas schedule, and registration height are immutable
(`metadataURI` is informational only and MUST NEVER be parsed by consensus); an
algorithm revision requires a fresh ID. The §5.4 optimistic league is the only
`SHADOW -> COMBINER -> ACTIVE` path (active for `SIGNATURE` schemes under
`ParamsV1`; `HASH` promotion is deferred). `TIER_3_QUARANTINED` is terminal.
`quarantineEpoch(schemeId)` MUST return `0` for every unregistered or
non-quarantined scheme (including a last-per-role `TIER_2_ANCHOR` that emitted
`CriticalAnchorBreakAlert` without changing tier) and MUST return the exact
immutable consensus epoch (`>= 1`, via `iotex-core` `rolldpos`) at which
`schemeId` transitioned to `TIER_3_QUARANTINED` (consumed by `IIP-65 §13.2`).
Existing references never silently change verifier. An entry alone cannot prove
that every affected user holds an available backup key.

#### 3.4 Reference Pluggable Cipher Smart Account Profile (`PluggableCipherAccount`)

To allow any registered native or `RV64IM` signature scheme (`uint16 schemeId`
in `0x0001..0xFFFF`) to authorize arbitrary EVM interactions without modifying
downstream contracts, `IIP-67` defines a reference smart-account profile
(`PluggableCipherAccount` + `CipherAccountFactory`):

1. **Standards-Compatible Deployment, `ERC-7201` Namespaced Storage, & Tier/Recovery Rules:**
   * `CipherAccountFactory` deploys deterministic `CREATE2` 45-byte **`EIP-1167`
     minimal proxies** delegating to a locked `PluggableCipherAccount`
     implementation, alongside a factory-less singleton for **`EIP-7702`**
     delegated EOAs (`initialize` / `initializeWithEOASig`).
   * **`ERC-7201` storage isolation (`EIP-7702` safety):** To prevent slot-`0`
     storage collisions when an EOA re-delegates across `EIP-7702`
     implementations, `PluggableCipherAccount` MUST store all state
     (`initialized`, `activeSchemeId`, `recoverySchemeId`, `execNonce`,
     `recoveryNonce`, `leafWatermark`, `activePubKey`, `recoveryPubKeyHash`,
     `activeKeyId`) inside a dedicated **`ERC-7201`** namespaced struct rooted at:
     ```text
     PLUGGABLE_ACCOUNT_STORAGE_LOCATION =
         keccak256(abi.encode(uint256(keccak256("iotex.bunkernet.PluggableCipherAccount.v1")) - 1))
         & ~bytes32(uint256(0xff))
     ```
     Never place account state at slot `0`. **`uint64 recoveryNonce` MUST be
     strictly isolated from `uint64 execNonce`** (and from `ERC-4337` `EntryPoint`
     nonces): active-key execution methods increment only `execNonce` and MUST
     NEVER mutate `recoveryNonce`, preventing a compromised active key from
     front-running or invalidating recovery rotations.
   * **Normative tier & mandatory `TIER_2_ANCHOR` recovery enforcement:**
     * On **`block.chainid != 4691` (Mainnet and any non-`BunkerNet` production
       network)**, `initialize`, `initializeWithEOASig`, `initializeWithKeyId`,
       every active-key verification path, `rotateCipher`, and
       `rotateCipherToKeyId` MUST require the active scheme's live tier in
       `CipherRegistry` (`0x670001`) to be **`TIER_2_ACTIVE` or `TIER_2_ANCHOR`**,
       rejecting `TIER_0_SHADOW` and `TIER_1_COMBINER` for standalone account
       authorization. On `BunkerNet` (`block.chainid == 4691`), `TIER_0_SHADOW`
       and `TIER_1_COMBINER` are additionally permitted for proving-ground use.
     * **Mandatory `TIER_2_ANCHOR` recovery key:** Whenever the active scheme is
       **not** itself `TIER_2_ANCHOR` (e.g., `TIER_2_ACTIVE` on Mainnet, or
       `SHADOW` / `COMBINER` / `ACTIVE` on `BunkerNet`), the account **MUST**
       maintain a non-empty recovery key (`recoverySchemeId != 0 &&
       recoveryPubKeyHash != bytes32(0)`) whose `recoverySchemeId` resolves in
       `CipherRegistry` to a `SIGNATURE` scheme with `tier == TIER_2_ANCHOR` and
       `(flags & FLAG_OTS) == 0`. When the active scheme is itself
       `TIER_2_ANCHOR`, a separate recovery key is optional (`recoverySchemeId ==
       0 && recoveryPubKeyHash == bytes32(0)`), or if configured MUST also be a
       non-OTS `TIER_2_ANCHOR`. Initialization, active-key rotation, and
       `rotateRecovery` MUST revert if this invariant would be violated.
   * The account implements **`ERC-4337` v0.7** (`validateUserOp`, `execute`,
     `executeBatch` bound to canonical `EntryPoint`
     `0x0000000071727De22E5E9d8BAf0edAc6f37da032`), **`ERC-1271`**
     (`isValidSignature`), **`ERC-165`**, and **`ERC-721` / `ERC-1155`** receiver
     hooks, plus relayer-friendly direct execution (`executeWithCipher`,
     `executeBatchWithCipher`, `deployCreate2WithCipher`) and recovery-key cipher
     rotation (`rotateCipher`, `rotateCipherToKeyId`, `rotateRecovery`,
     `replaceQuarantinedRecoveryWithActive`).
   * In inline mode (`activeKeyId == bytes32(0)`), the account preflights scheme
     kind/tier/flags/length bounds via `CipherRegistry` (`0x670001`) and verifies
     via `STATICCALL` to `IIP-64` `PQVerifier` (`0x64000B`) when active (or
     directly through `0x670001 -> 0x67000C` / native verifier prior to `IIP-64`
     activation). In **keyId-reference mode** (`activeKeyId != bytes32(0)`,
     §3.5.5), it stores only the 32-byte `keyId` and verifies via
     `CipherRegistry.verifyByKeyId`. Standard Solidity contracts and dApps remain
     **100% signature-scheme agnostic**.
2. **Canonical Domain-Separated `SHA-256` Authorization & Recovery Digests:**
   Every digest uses literal ASCII tags (no NUL byte) and unsigned big-endian
   fixed-width fields (`block.number <= deadline` required on deadline-bearing calls):
   * `executeWithCipher(target, value, data, deadline, nextPubKey, sig)` (consumes `execNonce`):
     `SHA256("IOTEX_BUNKERNET_EXEC_V1" || uint64_be(block.chainid) || bytes20(address(this)) || uint64_be(execNonce) || uint64_be(deadline) || bytes20(target) || uint256_be(value) || keccak256(data) || keccak256(nextPubKey))`
   * `executeBatchWithCipher(calls, deadline, nextPubKey, sig)` (consumes `execNonce`):
     `SHA256("IOTEX_BUNKERNET_BATCH_V1" || uint64_be(block.chainid) || bytes20(address(this)) || uint64_be(execNonce) || uint64_be(deadline) || keccak256(abi.encode(calls)) || keccak256(nextPubKey))`
   * `deployCreate2WithCipher(value, salt, initCode, deadline, nextPubKey, sig)` (consumes `execNonce`):
     `SHA256("IOTEX_BUNKERNET_CREATE2_V1" || uint64_be(block.chainid) || bytes20(address(this)) || uint64_be(execNonce) || uint64_be(deadline) || uint256_be(value) || bytes32(salt) || keccak256(initCode) || keccak256(nextPubKey))`
   * `validateUserOp(userOp, userOpHash, missingAccountFunds)` (`EntryPoint` v0.7 only):
     `SHA256("IOTEX_BUNKERNET_USEROP_V1" || uint64_be(block.chainid) || bytes20(address(this)) || bytes20(ENTRY_POINT_V07) || bytes32(userOpHash))`
   * `isValidSignature(appHash, sig)` (`ERC-1271`, stateless `flags == 0` schemes ONLY):
     `SHA256("IOTEX_BUNKERNET_ERC1271_V1" || uint64_be(block.chainid) || bytes20(address(this)) || bytes32(appHash))`
   * `initializeWithEOASig(...)` (`EIP-7702` self-delegation, EIP-191 over):
     `SHA256("IOTEX_BUNKERNET_INIT7702_V1" || uint64_be(block.chainid) || bytes20(address(this)) || uint16_be(activeSchemeId) || keccak256(activePubKey) || bytes32(activeKeyId) || uint16_be(recoverySchemeId) || bytes32(recoveryPubKeyHash))`
   * `rotateCipher(newSchemeId, newPubKey, deadline, recoveryPubKey, recoverySig)` (consumes **`recoveryNonce`**):
     `SHA256("IOTEX_BUNKERNET_ROTATE_V1" || uint64_be(block.chainid) || bytes20(address(this)) || uint64_be(recoveryNonce) || uint64_be(deadline) || uint16_be(newSchemeId) || keccak256(newPubKey))`
   * `rotateRecovery(newRecSchemeId, newRecPubKeyHash, deadline, recoveryPubKey, recoverySig)` (consumes **`recoveryNonce`**):
     `SHA256("IOTEX_BUNKERNET_ROTATE_RECOVERY_V1" || uint64_be(block.chainid) || bytes20(address(this)) || uint64_be(recoveryNonce) || uint64_be(deadline) || uint16_be(newRecSchemeId) || bytes32(newRecPubKeyHash))`
   * `replaceQuarantinedRecoveryWithActive(newRecSchemeId, newRecPubKeyHash, deadline, nextPubKey, activeSig)` (requires existing `recoverySchemeId` in `TIER_3_QUARANTINED` and `newRecSchemeId` in `TIER_2_ANCHOR`; consumes **`recoveryNonce`**):
     `SHA256("IOTEX_BUNKERNET_REPLACE_QREC_V1" || uint64_be(block.chainid) || bytes20(address(this)) || uint64_be(recoveryNonce) || uint64_be(deadline) || uint16_be(newRecSchemeId) || bytes32(newRecPubKeyHash) || keccak256(nextPubKey))`
3. **Normative Stateful & One-Time Signature (`FLAG_OTS` / `FLAG_BOUNDED_LEAF`) Enforcement:**
   * `SchemeRecord.flags` immutably declares `FLAG_OTS = 0x01` (one-time
     signatures such as Lamport / `WOTS`) and `FLAG_BOUNDED_LEAF = 0x02`
     (bounded-leaf Merkle schemes such as `XMSS`). Signing two distinct digests
     with the same OTS key or leaf reveals hash-chain preimages and enables forgery.
   * **Prohibition of `keyId` cache & `ERC-1271` static verification:** Any
     scheme with `(flags & (FLAG_OTS | FLAG_BOUNDED_LEAF)) != 0` **MUST be
     rejected** by `CipherRegistry.registerPubKey`, `CipherRegistry.verifyByKeyId`,
     `PluggableCipherAccount.initializeWithKeyId`, and
     `PluggableCipherAccount.rotateCipherToKeyId`, and **MUST fail closed** in
     `ERC-1271` `isValidSignature` (returning `0xffffffff` without invoking the
     verifier, because a `view` `STATICCALL` cannot persist key burn or advance
     `leafWatermark`).
   * **Inline stateful protection:** When `(activeScheme.flags & FLAG_OTS) != 0`,
     every state-changing active-key verification MUST either atomically rotate
     `activePubKey = nextPubKey` (when `nextPubKey` is non-empty and within
     bounds) or burn `activePubKey` (clearing it so no second signature can ever
     verify until `rotateCipher` via the `TIER_2_ANCHOR` recovery key). When
     `(activeScheme.flags & FLAG_BOUNDED_LEAF) != 0`, verification MUST extract
     the signature's leading 4-byte `uint32_be` leaf index (`sig[0:4]`, requiring
     `len(sig) >= 4`), require `leafIndex >= leafWatermark` and within the tree
     height bound, and set `leafWatermark = uint64(leafIndex) + 1` before
     external calls.

#### 3.5 On-Chain PubKey-ID Cache

Several stateless post-quantum signature families pair compact signatures with
large public keys: compressed UOV (`uov-Ip-pkc`, a 43,576-byte public key with a
128-byte signature), MAYO (roughly 1.4–5.6 KB public keys with 0.2–1 KB
signatures), and other large-key multivariate and lattice constructions.
Resending such a key with every authorization dominates transaction size and
cost. `CipherRegistry` (`0x670001`) therefore provides a content-addressed,
write-once **PubKey-ID cache** for stateless (`flags == 0`) signature schemes.
A key is registered once under a deterministic 32-byte `keyId`. Later
verification and smart-account authorization carry only the `keyId` and the
compact signature.

##### 3.5.1 Identifier

```
keyId = keccak256(abi.encodePacked(PUBKEY_DOMAIN_TAG, uint16 schemeId, bytes32 codeHash, bytes pubKey))
      = keccak256("BUNKERNET_PUBKEY_V2" || uint16_be(schemeId) || bytes32(codeHash) || pubKey)
```

where `codeHash = CipherRegistry.getScheme(schemeId).codeHash`. Binding
`(schemeId, codeHash, pubKey)` guarantees that one key registered under two
schemes yields two distinct entries **and** prevents cross-network `keyId` /
`CREATE2` collisions when two independent networks assign the same governed or
arena `schemeId` (`0x0100..0xFFFF`) to different verifier modules. Networks that
enact the exact same `(schemeId, codeHash)` retain deterministic `keyId` parity.

##### 3.5.2 `registerPubKey`, Flat Blob Store, and Block Byte Cap

`registerPubKey(schemeId, pubKey)` MUST:

1. Reject nonzero call value and state-changing invocation under `STATICCALL`,
   like every other non-view `CipherRegistry` method.
2. Reject `len(pubKey) == 0` and `len(pubKey) > MAX_PUBKEY_BYTES` (`45,056`
   bytes = 44 KiB).
3. Reject unless `schemeId` resolves to a registered `SIGNATURE` scheme whose
   `flags` satisfy `(flags & (FLAG_OTS | FLAG_BOUNDED_LEAF)) == 0`, whose tier
   is not `TIER_3_QUARANTINED` (and on `block.chainid != 4691`, whose tier is
   `TIER_2_ACTIVE` or `TIER_2_ANCHOR`), and whose bounds satisfy
   `pubKeyMinBytes <= len(pubKey) <= pubKeyMaxBytes`.
4. Compute `keyId` per §3.5.1 using the bound scheme's immutable `codeHash`. If
   the entry already exists, return `keyId` with no state change, no per-block
   byte budget debit, and no event. Re-registration is idempotent and permitted
   for any caller.
5. Enforce the per-block state-growth cap: require
   `pubKeyBytesRegisteredInBlock + len(pubKey) <= MAX_PUBKEY_BYTES_PER_BLOCK`
   (`65,536` bytes = 64 KiB per block), reverting if exceeded, and increment
   `pubKeyBytesRegisteredInBlock += len(pubKey)`. This bounds worst-case
   zero-value `BunkerNet` public-key state growth to `<= 64 KiB` per 2.5s block.
6. Store metadata `(schemeId, codeHash, len(pubKey), registeredBlock =
   block.number)` and persist `pubKey` in the protocol's **flat content-addressed
   blob store keyed by `keyId` outside the 32-byte EVM storage-slot MPT trie**
   (analogous to immutable EVM contract bytecode storage keyed by `codeHash`),
   then emit `PubKeyRegistered(keyId, schemeId, msg.sender, len(pubKey))`. The
   registrant gains no rights over the entry.

Entries are immutable and are never modified or deleted. Quarantining the bound
scheme keeps the entry readable via `getPubKey` / `getPubKeyInfo` but disables
`verifyByKeyId` (§3.5.4).

`getPubKey(keyId)` returns `(schemeId, pubKey)` and `getPubKeyInfo(keyId)`
returns `(schemeId, pubKeyLength, registeredBlock)`. Both MUST revert for an
unknown `keyId`, and both MUST fail closed on malformed stored metadata or on a
blob length that disagrees with the metadata.

*Normative storage-architecture requirement:* Clients MUST store `pubKey` bytes
as a single flat immutable blob per `keyId` outside the 32-byte EVM storage-slot
trie so that `G_PUBKEY_STORE_BYTE = 200` gas/byte matches actual disk/state I/O
(EVM `CODEDEPOSIT` parity). Backing `pubKey` bytes with raw 32-byte EVM storage
trie slots (`SSTORE` at `20,000` gas / 32 bytes = `625` gas/byte) would
underprice trie overhead by `3.125x` at `200` gas/byte and is non-conforming
(any profile backed by raw 32-byte EVM storage slots MUST charge `>= 625`
gas/byte under a distinct parameter version).

##### 3.5.3 Gas Schedule and Single-Tx Reachability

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
rejected. This prices invalid submissions at their full storage cost, so they
cannot serve as a cheap denial-of-service vector. `V` is the exact verification
gas for `(schemeId, pubKey, msgHash, sig)`: the native fast-path fixed cost, or
the `RV64IM` sandbox gas (setup plus instructions, capped by `maxVerifyGas` and
`MAX_VERIFY_GAS_*`). `V` is drawn from the general pool of
`MAX_SANDBOX_GAS_PER_BLOCK` (leaving `RESERVED_BREAK_SANDBOX_GAS` untouched) and
is debited once across gas estimation and execution; if the block general
sandbox pool cannot reserve `maxVerifyGas`, the transaction is non-includable in
that block (§3.2(5)). If `keyId` is unknown or the bound record is unusable,
`V = G_RV_BASE`.

Setting `MAX_PUBKEY_BYTES = 45,056` (44 KiB) ensures every valid single-tx
`registerPubKey` call fits comfortably inside IoTeX's `49,152`-byte (48 KiB)
EVM execution-data limit alongside selector and ABI framing (`4 + 96 + 45,056 =
45,156` bytes `< 49,152` bytes) and within `MAX_PUBKEY_BYTES_PER_BLOCK =
65,536`. A fresh 44 KiB (`45,056`-byte) registration costs `30,000 + 16 * 45,156
+ 20,000 + 200 * 45,056 = 9,783,696` registry gas (~10.5M total tx gas including
intrinsic calldata), and a `43,576`-byte compressed UOV (`uov-Ip-pkc`) key costs
`9,464,144` registry gas—both 100% reachable in a single standard transaction on
Mainnet and `BunkerNet`. Loading that UOV key later costs `2,100 + 1,362 * 100 =
138,300` gas while carrying only 32 bytes instead of 43,576. Public keys larger
than 44 KiB (e.g., uncompressed UOV-III/V or Classic McEliece) require a future
fork adding multi-transaction chunked assembly (`registerPubKeyChunk`).

##### 3.5.4 `verifyByKeyId`

`verifyByKeyId(keyId, msgHash, sig)` loads the cached `(schemeId, pubKey)` and
verifies `sig` over the 32-byte `msgHash`, passed as the 32-byte digest field.
It MUST:

* revert for an unknown `keyId`;
* revert if the bound scheme is missing, has a `codeHash` mismatch against the
  entry's recorded `codeHash`, is not `SIGNATURE`, has
  `(flags & (FLAG_OTS | FLAG_BOUNDED_LEAF)) != 0`, is `TIER_3_QUARANTINED`, or
  **on `block.chainid != 4691` is not `TIER_2_ACTIVE` or `TIER_2_ANCHOR`**
  (rejecting `TIER_0_SHADOW` and `TIER_1_COMBINER` for standalone verification
  on Mainnet);
* revert if `len(pubKey)` or `len(sig)` (including an empty `sig`) lies outside
  the scheme's registered bounds;
* revert on a sandbox trap or call-gas exhaustion;
* otherwise return `true` or `false` as the verifier decides, without reverting
  for a well-formed invalid signature.

The result and verification gas MUST equal those of `0x64000B` (or the built-in
native / `0x67000C` verifier prior to `IIP-64` activation) on the inline
`(schemeId, pubKey, msgHash, sig)`, except that `pubKey` does not travel in the
`0x64000B` calldata frame. Because `RV64IM` ABI v1 registration enforces
`64 + pubKeyMaxBytes + sigMaxBytes <= 12,288` (§3.2(4)), `RV64IM` modules cache
and verify keys up to `12,224 - sigMaxBytes` bytes (covering all MAYO, ML-DSA,
and compact lattice/code candidates), whereas keys in `12,225 .. 45,056` bytes
(such as `43,576`-byte compressed UOV `uov-Ip-pkc`) execute via native fast-path
`schemeId`s (`0x0001..0x00FF`) or a future sandbox ABI v2 key window.

##### 3.5.5 `PluggableCipherAccount` keyId-Reference Mode

The reference account (§3.4) supports binding a cached stateless key instead of
an inline key:

1. **Storage:** `bytes32 activeKeyId` is the final field of the account's
   **`ERC-7201`** namespaced storage struct (`iotex.bunkernet.PluggableCipherAccount.v1`,
   §3.4(1)). A nonzero `activeKeyId` selects keyId mode, with `activePubKey`
   empty. A zero `activeKeyId` selects inline mode.
2. **Initialization:** `initializeWithKeyId(bytes32 keyId, uint16
   recoverySchemeId, bytes32 recoveryPubKeyHash)` uses the same authorization as
   `initialize`: the factory, or the account itself (`initializeWithEOASig`) for
   `EIP-7702` self-delegation. The account resolves `(schemeId, pubKeyLength, _)`
   via `getPubKeyInfo(keyId)` (reverting with `unregistered keyId` if unknown)
   and fetches `SchemeRecord` via `getScheme(schemeId)`. Initialization MUST
   require:
   * `kind == SIGNATURE`, `(flags & (FLAG_OTS | FLAG_BOUNDED_LEAF)) == 0`,
     `0 < pubKeyMinBytes <= pubKeyLength <= pubKeyMaxBytes <= MAX_PUBKEY_BYTES`,
     and `0 < sigMaxBytes <= 65535`;
   * on **`block.chainid != 4691`**, `tier == TIER_2_ACTIVE || tier == TIER_2_ANCHOR`
     (on `block.chainid == 4691`, `TIER_0_SHADOW` and `TIER_1_COMBINER` are also
     allowed); and
   * **mandatory `TIER_2_ANCHOR` recovery key** whenever `tier != TIER_2_ANCHOR`
     (`recoverySchemeId` MUST be a registered `SIGNATURE` `TIER_2_ANCHOR` with
     `(recoveryFlags & FLAG_OTS) == 0` and `recoveryPubKeyHash != bytes32(0)`,
     matching §3.4(1)).
   `activeSchemeId` is set to `schemeId`, `activeKeyId = keyId`, and the account
   emits `AccountInitializedWithKeyId(activeSchemeId, activeKeyId,
   recoverySchemeId, recoveryPubKeyHash)`.
3. **Factory:** `computeAddressWithKeyId(keyId, recoverySchemeId,
   recoveryPubKeyHash, userSalt)` and `createAccountWithKeyId(...)` deploy the
   same `EIP-1167` clone with
   `salt = keccak256(abi.encode(keccak256("IOTEX_BUNKERNET_KEYID_ACCOUNT_V1"),
   keyId, recoverySchemeId, recoveryPubKeyHash, userSalt))`. The 32-byte tag
   in the first word domain-separates these salts from inline-mode salts.
   Creation emits `AccountCreatedWithKeyId(account, schemeId, keyId,
   recoverySchemeId, recoveryPubKeyHash, userSalt)`.
4. **Verification:** in keyId mode, every active-key authorization check
   (`executeWithCipher`, `executeBatchWithCipher`, `deployCreate2WithCipher`,
   `validateUserOp`, `isValidSignature`, and
   `replaceQuarantinedRecoveryWithActive`) uses the exact §3.4(2) digests (with
   `nextPubKey = ""` required), preflights `(flags & (FLAG_OTS |
   FLAG_BOUNDED_LEAF)) == 0`, `MAX_PUBKEY_BYTES`, and the §3.4(1) chain-tier
   rule (`TIER_2_ACTIVE` or `TIER_2_ANCHOR` on `block.chainid != 4691`), and
   issues `STATICCALL 0x670001.verifyByKeyId(activeKeyId, digest, sig)` with
   `maxVerifyGas + 50,000 + G_PUBKEY_LOAD_BASE + G_PUBKEY_LOAD_WORD *
   words(pubKeyMaxBytes) + 16 * (len(sig) + 164)` gas, computed without the
   `GAS` opcode. A revert or a return other than a 32-byte word equal to `1`
   is an invalid signature.
5. **Rotation:** `rotateCipherToKeyId(bytes32 newKeyId, uint64 deadline,
   bytes recoveryPubKey, bytes recoverySig)` is authorized by the `TIER_2_ANCHOR`
   recovery key over
   `SHA256("IOTEX_BUNKERNET_ROTATE_KEYID_V1" || uint64_be(block.chainid) ||
   bytes20(address(this)) || uint64_be(recoveryNonce) || newKeyId ||
   uint64_be(deadline))`, consuming the isolated **`recoveryNonce`** before
   verification. It enforces the exact same `newKeyId` existence, `(flags &
   (FLAG_OTS | FLAG_BOUNDED_LEAF)) == 0`, `block.chainid != 4691`
   (`TIER_2_ACTIVE` / `TIER_2_ANCHOR`), and `TIER_2_ANCHOR` recovery-key
   invariants as `initializeWithKeyId`, sets `activeSchemeId` to `newKeyId`'s
   bound scheme and `activeKeyId = newKeyId`, clears `activePubKey`, and emits
   `CipherRotatedToKeyId(recoveryNonceUsed, oldSchemeId, newSchemeId, newKeyId)`.
   Inline `rotateCipher` clears `activeKeyId`, switching modes atomically.
6. **Stateful / OTS prohibition:** Because PubKey-ID cache entries are immutable
   and non-revocable, schemes with `FLAG_OTS` or `FLAG_BOUNDED_LEAF` set in
   `SchemeRecord.flags` MUST NOT use `registerPubKey`, `verifyByKeyId`, or
   keyId-reference mode (any attempt MUST revert); stateful and OTS schemes MUST
   use inline account mode with §3.4(3) single-use burn, atomic inline key
   rotation, or `leafWatermark` enforcement.

### 4. Permissionless Cryptographic Bounty Vaults (`BountyVaultRegistry`)

#### 4.1 Challenge Modes and Domain-Separated Transcripts

`BountyVaultRegistry` supports five deterministic cryptanalytic games (`0x01` and `0x03` are creator-parameterized `VAULT_LOCAL` challenges excluded from §5.4 promotion integrals; `0x02`, `0x04`, and `0x05` are non-creator-keyed challenges eligible for §5.4 exposure accounting):

1. **`MODE_SIG_EUF_CMA (0x01)` — Creator-Keyed Signature Forgery (`VAULT_LOCAL`):**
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
2. **`MODE_HASH_COLLISION (0x02)` — Collision Finding (`SCHEME_WIDE`):**
   * `proofPayload = abi.encode(bytes m1, bytes m2)` with `1 <= m1.length,
     m2.length <= 4096` and `keccak256(m1) != keccak256(m2)`.
   * Wins if and only if `hash(schemeId, m1) == hash(schemeId, m2)`.
3. **`MODE_HASH_SECOND_PREIMAGE (0x03)` — Legacy Creator-Seeded Second-Preimage Finding (`VAULT_LOCAL`):**
   * At creation, the challenger supplies `seedInput` (`1 <= seedInput.length <=
     4096`); the contract computes and stores `targetHash = hash(schemeId,
     seedInput)` on-chain (proving a preimage actually exists!).
   * `proofPayload = m2` (`1 <= m2.length <= 4096`, `keccak256(m2) !=
     keccak256(seedInput)`) wins if and only if `hash(schemeId, m2) ==
     targetHash`.
4. **`MODE_CANONICAL_PREIMAGE (0x04)` — Canonical Preimage Finding (`SCHEME_WIDE`, §5.4):**
   * Uses the scheme's finalized, non-replaceable `canonicalSeed` materialized in
     `CipherRegistry` (§5.4), storing `targetHash = hash(schemeId, canonicalSeed)`.
   * `proofPayload = m2` (`1 <= m2.length <= 4096`, `keccak256(m2) !=
     keccak256(canonicalSeed)`) wins if and only if `hash(schemeId, m2) ==
     targetHash`.
5. **`MODE_SIG_CANARY_BACKED (0x05)` — Delegate Canary-Backed Signature Forgery (Promotion-Eligible):**
   * Does NOT accept a creator-chosen public key; instead, backs the scheme's
     live current-epoch registered delegate canary keys in `CipherRegistry` (§5.4).
   * `proofPayload = abi.encode(uint64 cohortEpoch, uint64 delegateId, bytes sigStar)`
     in canonical Solidity ABI encoding. Let `(canaryPubKey, cohortSetHash)` be
     the registered active canary entry for `(schemeId, cohortEpoch, delegateId)`
     in `CipherRegistry`, with `cohortEpoch == currentEpoch` (expired past-epoch
     canary cohorts MUST be rejected). The canonical target digest is:
     ```text
     canaryVaultDigest(claimant) = SHA256(
         "IoTeX-BunkerNet-CanaryVault-v1" ||
         uint64_be(evmChainId)            ||
         bytes20(BOUNTY_VAULT_ADDR)       ||
         uint16_be(schemeId)              ||
         bytes32(pinnedCodeHash)          ||
         uint8(MODE_SIG_CANARY_BACKED)    ||
         uint64_be(vaultId)               ||
         uint64_be(cohortEpoch)           ||
         bytes32(cohortSetHash)           ||
         uint64_be(delegateId)            ||
         bytes20(claimant)
     )
     ```
   * Wins if and only if `cohortEpoch == currentEpoch`, `(schemeId, cohortEpoch,
     delegateId)` is a registered current-epoch delegate canary key, and
     `verify(schemeId, canaryPubKey, canaryVaultDigest(claimant), sigStar) == 1`.
     A valid break settles the vault's escrow and atomically marks that
     `(cohortEpoch, delegateId)` canary broken in `CipherRegistry` (contributing
     once toward §5.4's current-epoch canary break count).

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
the raw input frame. This pass MUST enforce the single-transaction EVM
execution-data bound (`<= 49,152` bytes = 48 KiB total calldata including the
4-byte selector), 32-byte word alignment, monotonic non-overlapping dynamic head
offsets, zero-padded unused high bytes on narrow static types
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
for HASH_SECOND_PREIMAGE, use seedInput and store its hash as targetHash; for
CANONICAL_PREIMAGE, read the scheme's materialized `canonicalSeed` from
`CipherRegistry` (§5.4, requiring no caller-supplied `seedInput` or separate
creator reservation) and store its hash as `targetHash`. Seed input is 1..4096
bytes; the collision self-test input can be 4128 bytes. Hash the chosen input
twice successfully and require equal results, then require a successful,
different result after flipping bit 0 of its first byte. For
`MODE_SIG_CANARY_BACKED (0x05)`, `createCanaryBackedVault` requires
`kind == SIGNATURE`, at least `CANARY_READINESS` (`17`) unbroken registered
delegate canary keys in the current active epoch cohort in `CipherRegistry`
(each of which already passed §4.2 anchored `SelfTest-A/B-v3` at canary
registration), and stores empty `challengePubKey`. Pin codeHash and all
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
   prune expired unresolved commits (where `uncongestedElapsed > MAX_REVEAL_BLOCKS`,
   defined below), scanning at most 16 live slot records.
   Let k be the resulting live count; require k<16, one live commit per address,
   and exact bond `CLAIM_BOND*(1+k)^2`. Store `bondPaid`, `bondRemaining = bondPaid`,
   `lastFailedRevealBlock = 0`, `commitBlock = block.number`,
   `commitCongestedBaseline = schemeCongestedBlocks[schemeId]` (the per-scheme
   cumulative monotonic congested-block counter of §3.2(5) prior to block epilogue),
   and a monotonically increasing uint64 commit ID with checked overflow. No
   historical list scan is permitted in consensus execution. There is still paid
   capacity denial: 16 identities can occupy every slot until their deadlines. No
   finite bonded queue guarantees admission against an adversary willing to
   replenish it.
   ```text
   commitHash = keccak256(
       "IoTeX-BunkerNet-Commit-v3" || uint64_be(evmChainId)
       || bytes20(BOUNTY_VAULT_ADDR) || uint16_be(schemeId) || uint8(mode)
       || uint64_be(vaultId) || bytes20(msg.sender) || bytes32(salt)
       || keccak256(proofPayload))
   ```
2. Let `effectivePause = min(schemeCongestedBlocks[schemeId] - commitCongestedBaseline, MAX_REVEAL_BLOCKS)`
   and `uncongestedElapsed = (block.number - commitBlock) - effectivePause`
   count only uncongested blocks for `schemeId` since `commitBlock`, with the
   per-commit congestion pause strictly capped at `MAX_REVEAL_BLOCKS` (`1,440`
   blocks), yielding an absolute hard reveal deadline of **`commitBlock + 2 *
   MAX_REVEAL_BLOCKS` (`commitBlock + 2,880` blocks)** regardless of subsequent
   congestion. `revealBreak` draws from the dedicated per-block
   `RESERVED_BREAK_SANDBOX_GAS` lane first (and is **non-includable** in a
   block—not reverted or charged gas—if that block's break-eligible sandbox pool
   cannot reserve `maxVerifyGas`, subject to §3.2(5)'s proposer deferral cap; if
   that block's break-eligible budget finishes below `MAX_VERIFY_GAS_*`,
   `schemeCongestedBlocks[schemeId]` increments at block epilogue only for
   schemes that executed break-evidence invocations in that block).
   `revealBreak` requires ACTIVE, an unresolved commit owned by `msg.sender`, an
   exact matching commitment, minimum anti-front-running delay
   `block.number >= commitBlock + MIN_COMMIT_BLOCKS` (`24`), cooldown expiry
   `lastFailedRevealBlock == 0 || block.number >= lastFailedRevealBlock +
   FAILED_REVEAL_COOLDOWN` (`12` blocks), and inclusive uncongested reveal window
   **`uncongestedElapsed <= MAX_REVEAL_BLOCKS` (`1,440` uncongested blocks; hard
   wall `block.number <= commitBlock + 2,880`)**. Any failure of these
   pre-verifier checks reverts immediately **before** invoking `0x67000C` or
   debiting sandbox gas. A pre-expiry commit remains revealable after lock
   expiry. Any mature valid commit may win; an earlier unrevealed commitment
   MUST NOT block another valid reveal. This removes FIFO head-of-line denial,
   but is transaction-order settlement, not proof of first discovery.
   **Rate-limiting failed reveals (anti-free-reserved-lane spam):** Once a
   `revealBreak` call passes all pre-verifier and `commitHash` checks and
   invokes the pinned verifier, if the verifier returns `valid == false` or
   traps, `BountyVaultRegistry` MUST execute a **non-reverting failed-reveal
   penalty** (so state persists and consumed sandbox gas stays debited from the
   block sandbox budget): slash `slashAmount = min(commit.bondRemaining,
   floor(commit.bondPaid / 10))` (`10%` of the commit's original bond) from
   `commit.bondRemaining` directly to `CONSTITUTIONAL_BURN_SINK` (`U -> C`), set
   `commit.lastFailedRevealBlock = block.number` (enforcing
   `FAILED_REVEAL_COOLDOWN = 12` blocks before another attempt on that
   `commitId`), retire/resolve the commit slot immediately if `bondRemaining ==
   0`, and emit `RevealFailed(vaultId, commitId, msg.sender, slashAmount,
   block.number + FAILED_REVEAL_COOLDOWN)`. Furthermore, any sandbox gas
   consumed by a call that reverts for any other reason (e.g., outer call revert
   or gas exhaustion) MUST still stay debited from the block sandbox budget
   (§3.2(5)). All arithmetic and verifier checks MUST complete before winner
   settlement; external transfers use pull credits after effects, with reentrancy
   protection.
3. On success, atomically mark BROKEN, record winner and brokenBlock, apply
   scheme-level effects strictly according to §5.4 evidence scope (for
   `VAULT_LOCAL` modes `MODE_SIG_EUF_CMA` and legacy `MODE_HASH_SECOND_PREIMAGE`,
   settle ONLY that vault and stop its own future exposure accrual without
   setting `schemeBroken`, invalidating other vaults' exposure, or cancelling a
   pending `proposePromotion`; for `MODE_SIG_CANARY_BACKED`, settle that vault
   and record the targeted current-epoch `(cohortEpoch, delegateId)` canary as
   broken in `CipherRegistry`, escalating to `schemeBroken = true` and automatic
   quarantine if and only if distinct eligible current-epoch broken canaries
   reach `CANARY_QUARANTINE_THRESHOLD = 17`; for `SCHEME_WIDE` hash modes
   `MODE_HASH_COLLISION` and `MODE_CANONICAL_PREIMAGE`, immediately set
   `schemeBroken = true` and trigger automatic quarantine), refund the winning
   `bondRemaining`, and resolve every other slot (at most 15). Refund unexpired
   losing bonds (`uncongestedElapsed <= MAX_REVEAL_BLOCKS`, returning each slot's
   `bondRemaining`) in full; for expired losing bonds (`uncongestedElapsed >
   MAX_REVEAL_BLOCKS`), credit `sweeper = floor(bondRemaining / 10)` (10%) to
   the transaction caller, `bountyShare = floor((bondRemaining * 4) / 10)` (40%)
   into `bountyBalance`, and burn the remaining `bondRemaining - sweeper -
   bountyShare` (50%) irrecoverably to `CONSTITUTIONAL_BURN_SINK`
   (`0x000000000000000000000000000000000000dEaD`), preventing vault creators from recycling
   self-slashed queue-saturation bonds while preserving exact `D = B + E + U + P_bond + A_bond + C + P`
   accounting. Then move the entire `bountyBalance` to `winnerEscrow` and clear `bountyBalance`. Principal,
   top-ups, and forfeiture proceeds MUST NOT be released before lockUntilBlock,
   regardless of winner identity. Creator-controlled addresses are indistinguishable
   from independent claimants; banning only the creator address is insufficient.
   `releaseAward` credits the stored winner exactly once at or after lockUntilBlock.
   This intentional payout delay preserves the lock even for a known-key self-claim.
4. Anyone may prune or sweep once `block.number > commitBlock + MIN_COMMIT_BLOCKS`
   AND **`uncongestedElapsed > MAX_REVEAL_BLOCKS`** (which is unconditionally
   satisfied once `block.number > commitBlock + 2 * MAX_REVEAL_BLOCKS =
   commitBlock + 2,880`). At `uncongestedElapsed == 1,440` reveal is still valid
   and sweeping MUST revert. Resolve each slot once; credit `sweeper =
   floor(bondRemaining / 10)` (10%) to the sweeper, `bountyShare =
   floor((bondRemaining * 4) / 10)` (40%) to `bountyBalance`, and the remaining
   `bondRemaining - sweeper - bountyShare` (50%) to `CONSTITUTIONAL_BURN_SINK`
   (`0x000000000000000000000000000000000000dEaD`) as an irrecoverable anti-Sybil burn.
   Expiry alone does not write state. `commitBreak` and `withdrawExpiredVault`
   MUST perform this bounded cleanup themselves before inspecting the live count.
   A BROKEN vault has no unresolved slots, so no later sweep can strand funds there.
5. Creator withdrawal requires ACTIVE, `block.number >= lockUntilBlock`, and no
   live commits after cleanup. Mark WITHDRAWN and clear the balance before crediting
   the creator. Because each commit's congestion pause is capped at
   `MAX_REVEAL_BLOCKS`, a last possible commit at `lockUntilBlock - 1` expires
   unconditionally no later than **`lockUntilBlock + 2 * MAX_REVEAL_BLOCKS`
   (`lockUntilBlock + 2,880` blocks)**—even under sustained worst-case
   congestion—guaranteeing that `withdrawExpiredVault` can NEVER be wedged
   indefinitely. Top-ups require ACTIVE, pre-expiry height, positive value, and
   checked accounting; they inherit the original lock and create no extra survival clock.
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

`survivedBountyBlocks(vaultId)` counts per-vault half-open exposure clipped at
lock, break, withdrawal and quarantine. However, **ONLY `SCHEME_WIDE`-mode
vaults (`MODE_HASH_COLLISION = 0x02`, `MODE_CANONICAL_PREIMAGE = 0x04`) and
delegate canary-backed vaults (`MODE_SIG_CANARY_BACKED = 0x05`, accruing
strictly during blocks where the scheme holds `>= CANARY_READINESS = 17`
unbroken current-epoch delegate canary keys)** count toward
`schemeSurvivedBountyBlocks(schemeId)` and §5.4 promotion `IOTX`-day integrals.
Creator-keyed and creator-seeded `VAULT_LOCAL` modes (`MODE_SIG_EUF_CMA = 0x01`,
`MODE_HASH_SECOND_PREIMAGE = 0x03`) NEVER contribute to promotion survival
unions or promotion `IOTX`-day integrals. Qualification uses §5.4 deterministic
creation predicates, without a discretionary approval attestation.

**Vault-local isolation (anti-self-break griefing):** Creator-keyed and
creator-seeded `VAULT_LOCAL` modes (`MODE_SIG_EUF_CMA (0x01)`, legacy
`MODE_HASH_SECOND_PREIMAGE (0x03)`) allow any third party to open a vault for
someone else's registered scheme using the attacker's own freshly generated
keypair (or planted weak seed) and immediately self-break it. Consequently, a
`VAULT_LOCAL` break MUST settle ONLY that vault's escrow (marking that vault
`BROKEN` and halting that vault's own local telemetry) and **MUST NOT**
set `schemeHistoricalBreak` / `schemeBroken`, invalidate other vaults' qualified
exposure, quarantine the scheme, or cancel a pending `proposePromotion`. ONLY
`SCHEME_WIDE` breaks (`MODE_HASH_COLLISION (0x02)`, `MODE_CANONICAL_PREIMAGE
(0x04)`, `17` distinct current-epoch delegate canary breaks, or `>= 8` distinct
current-epoch delegate canary breaks combined with the same-epoch `17`-signer
`attestQuarantine` quorum on non-anchor schemes) set `schemeBroken`, permanently
disqualify promotion, cancel pending promotions, and trigger automatic
quarantine (§5.4). Historical telemetry remains visible.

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
        SIG_EUF_CMA,          // 0x01 (VAULT_LOCAL; excluded from promotion integrals)
        HASH_COLLISION,       // 0x02 (SCHEME_WIDE)
        HASH_SECOND_PREIMAGE, // 0x03 (VAULT_LOCAL; excluded from promotion integrals)
        CANONICAL_PREIMAGE,   // 0x04 (SCHEME_WIDE)
        SIG_CANARY_BACKED     // 0x05 (Canary-backed; promotion-eligible SIGNATURE exposure)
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
    event RevealFailed(uint64 indexed vaultId, uint64 indexed commitId, address indexed claimant, uint256 slashedAmount, uint64 nextAllowedBlock);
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

    /// @notice Enforce the same reservation, finality, and 256-block anchor rules as §4.2 (or materialized canonicalSeed for CANONICAL_PREIMAGE).
    /// @dev HASH_COLLISION checks use blockhash(anchorBlock) || seedInput;
    /// HASH_SECOND_PREIMAGE checks and targetHash retain seedInput; CANONICAL_PREIMAGE uses CipherRegistry canonicalSeed.
    function createHashVault(
        uint16        schemeId,
        ChallengeMode mode,
        uint64        lockUntilBlock,
        uint64        anchorBlock,
        bytes         calldata seedInput,
        string        calldata corpusURI
    ) external payable returns (uint64 vaultId);

    /// @notice Open a promotion-eligible SIGNATURE vault backing current-epoch delegate canary keys in CipherRegistry (§4.1 / §5.4).
    /// @dev Requires kind == SIGNATURE, >= 17 unbroken current-epoch registered delegate canaries, msg.value >= MIN_BOUNTY_STAKE, and lockUntilBlock >= block.number + MIN_LOCK_BLOCKS.
    function createCanaryBackedVault(
        uint16 schemeId,
        uint64 lockUntilBlock,
        string calldata corpusURI
    ) external payable returns (uint64 vaultId);

    function topUpBounty(uint64 vaultId) external payable;

    /// @notice Prune expired slots; require ACTIVE, pre-expiry height, and k < 16.
    /// @dev One active commit per address/vault; require CLAIM_BOND * (1 + k)^2,
    /// store the exact commit.bondPaid, and increment the active counter.
    function commitBreak(uint64 vaultId, bytes32 commitHash) external payable returns (uint64 commitId);

    /// @notice Require ACTIVE, caller-owned matching commit, cooldown expiry, and the §4.3 bounded window (hard wall 2,880 blocks).
    /// @dev On valid proof: mark BROKEN, settle all slots, refund bonds, escrow bounty until lock expires.
    /// On post-commitment verifier rejection/trap: slash 10% of bondPaid to CONSTITUTIONAL_BURN_SINK, enforce FAILED_REVEAL_COOLDOWN (12 blocks), and emit RevealFailed.
    function revealBreak(
        uint64  vaultId,
        uint64  commitId,
        bytes32 salt,
        bytes   calldata proofPayload
    ) external;

    /// @notice Sweep an unresolved commit once uncongestedElapsed > MAX_REVEAL_BLOCKS (unconditionally true past commitBlock + 2,880).
    /// @dev Resolve once; burn 50% (remainder) of commit.bondRemaining to CONSTITUTIONAL_BURN_SINK (0x...dEaD),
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
SHADOW (SIGNATURE only under ParamsV1) -- objective gates + 403,200-block unvetoed window --> COMBINER
COMBINER (SIGNATURE only under ParamsV1) -- additional 180-day exposure + unvetoed window --> ACTIVE
Non-anchor live tier -- canonical SCHEME_WIDE evidence (§5.4) --> QUARANTINED
SHADOW / COMBINER / ACTIVE (Stage B+ active SUBROOT_AND_CHECKPOINT anchor; SHADOW / COMBINER only under 0x0000) -- 17th epoch attestQuarantine (§5.3) --> QUARANTINED
TIER_2_ANCHOR -- advisory attestQuarantine (§5.3) or ParamsV1 delegate canaries (§5.4) --> REVERTS UNCONDITIONALLY (quarantined ONLY by hard fork under ParamsV1)
Last per-role ANCHOR (future ParamsVn anchor-evidence upgrades) -- valid canonical SCHEME_WIDE evidence --> CriticalAnchorBreakAlert (retains TIER_2_ANCHOR)
```

All edges obey §5.3 and §5.4. `COMBINER` requires `TIER_2_ANCHOR AND NewCipher`.
`enactGovernedScheme` is strictly restricted to `targetTier == TIER_0_SHADOW`
(`anchorRoles == 0`). `TIER_2_ANCHOR` is NEVER an optimistic promotion target,
NEVER installable via `enactGovernedScheme`, NEVER reachable by advisory
`attestQuarantine`, and excluded from delegate canaries under `ParamsV1`;
installing or quarantining a `TIER_2_ANCHOR` scheme under `ParamsV1` is
permitted **ONLY via a client hard-fork parameter upgrade (`ParamsVn` in
`genesis.go`)** until a formal constitutional anchor-admission/evidence IIP is
ratified. `HASH`-kind promotion out of `TIER_0_SHADOW` is explicitly deferred
under `ParamsV1` (§5.4).

#### 5.2 Normative Enforcement Across `IIP-64`, `IIP-65`, `IIP-66`, and `PluggableCipherAccount`

Every protocol verification path MUST consult `CipherRegistry.getScheme(schemeId).tier`
at the executing block height:

| Protocol Consumer | `TIER_0_SHADOW` | `TIER_1_COMBINER` | `TIER_2_ACTIVE` | `TIER_2_ANCHOR` | `TIER_3_QUARANTINED` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`BunkerNet` / Mainnet `BountyVault`** | Allowed | Allowed | Allowed | Allowed | New vaults rejected; existing vaults keep pinned verifier for claims and withdrawals |
| **`PluggableCipherAccount` (`§3.4` / `§3.5.5`) & `verifyByKeyId` (`§3.5.4`)** | **Rejected on Mainnet (`chainid != 4691`)** *(Allowed on `BunkerNet` `4691` with mandatory `TIER_2_ANCHOR` recovery key)* | **Rejected on Mainnet (`chainid != 4691`)** *(Allowed on `BunkerNet` `4691` with mandatory `TIER_2_ANCHOR` recovery key)* | **Allowed** *(requires mandatory non-OTS `TIER_2_ANCHOR` recovery key)* | **Allowed** *(active and/or recovery anchor; separate recovery key optional)* | **Rejected** *(active auth & `verifyByKeyId` disabled; surviving `TIER_2_ANCHOR` recovery key authorizes rotation)* |
| **`IIP-64` Single-Key `0x` Account** | Rejected | Rejected | **Allowed** | **Allowed** | **Rejected** (recovery only) |
| **`IIP-64` 2-of-2 Hybrid Bundle** | Rejected | **Allowed** *(if paired leg is `TIER_2_ANCHOR`)* | **Allowed** | **Allowed** | Quarantined leg disabled; **surviving `ANCHOR` leg authorizes rotation** |
| **`IIP-65` Staking Bunker & Vault Guard (`§13.8`)** | Rejected | **Rejected under `ParamsV1`** *(and `ParamsV2` conservative single-guard profile; requires future dual-guard fork)* | **Rejected under `ParamsV1`** *(and `ParamsV2` conservative profile)* | **Allowed** | Guard suspended; **90-day delayed recovery enabled** *(requires a valid `pk2` signature matching the pre-committed `recoveryCommit` per `IIP-65 §13.4`—never bare live `isPQOnly(owner)` or bare classical ECDSA; otherwise the bucket stays frozen)* |
| **`IIP-66` Validator Root / Consensus (`§2`)** | Rejected | **Rejected under `ParamsV1`** *(single-signature consensus layouts reject two-PQ combiners until a future bundle fork)* | **Rejected** | **Allowed** | **Rejected**; validator rotates to backup `ANCHOR` subkey |

The conservative SLH-DSA anchor floor MUST be `SLH-DSA-SHA2-192s` (NIST
Category 3), matching `IIP-64`, `IIP-65`, and `IIP-66`. Upon quarantine,
`rotateHybridBundle` (and `PluggableCipherAccount` recovery rotation) MUST be
strictly one-way: ONLY a surviving unquarantined `TIER_2_ANCHOR` key may
unilaterally rotate out a `TIER_3_QUARANTINED` companion or active key onto a
new valid key/anchor. A non-anchor (`TIER_1_COMBINER` or `TIER_2_ACTIVE`) leg
MUST NEVER unilaterally remove or replace a healthy `TIER_2_ANCHOR` leg.

* **Anchor & active-tier protection against advisory / classical quarantine:**
  * `TIER_2_ANCHOR` schemes are **unconditionally immune** to advisory
    `attestQuarantine` (§5.3 MUST revert for `TIER_2_ANCHOR`) **and** excluded
    from delegate canaries under `ParamsV1` (`registerDelegateCanaryKey` MUST
    revert for `TIER_2_ANCHOR`, §5.4). Under `ParamsV1`, a `TIER_2_ANCHOR`
    scheme may ONLY transition to `TIER_3_QUARANTINED` via a **client hard
    fork** (retaining §5.3(4)'s immutable per-role surviving `TIER_2_ANCHOR`
    floor for hard-fork upgrades and any future `ParamsVn` anchor-applicable
    `SCHEME_WIDE` cryptographic break evidence).
  * Pre-Stage-B `0x0000` (`CLASSICAL_SECP256K1_TRANSITIONAL`) authority MUST
    NEVER quarantine `TIER_2_ANCHOR` or `TIER_2_ACTIVE` schemes—neither via
    `attestQuarantine` (which MUST revert under `0x0000` for any tier other than
    `TIER_0_SHADOW` or `TIER_1_COMBINER`) nor via `0x0000`-authenticated
    delegate canaries (which MUST NOT count toward the `17`-canary or `8 + 17`
    thresholds for `TIER_2_ACTIVE`, §5.4).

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

#### 5.3 Rapid Self-Healing via Stateful `attestQuarantine`

Because seventeen `SLH-DSA-SHA2-192s` signatures (`17 * 16,224 = 275,808` bytes)
exceed IoTeX's `49,152`-byte (48 KiB) single-transaction EVM execution-data
limit, off-chain cryptanalytic advisory quarantine uses an **on-chain stateful
per-epoch attestation accumulator** `attestQuarantine(uint16 schemeId, uint64
epoch, uint8 slot, bytes calldata sig)` in `CipherRegistry` (`0x670001`), where
each active epoch delegate submits **one** signature (~16.2 KB for `0x0012`
`SLH-DSA-SHA2-192s`, or 65 B for `0x0000` pre-Stage-B EIP-191—fitting comfortably
under the 48 KiB execution-data cap) and the **17th** unique valid active-slot
attestation in the same `epoch` atomically executes the transition to
`TIER_3_QUARANTINED` (sharing the exact normative snapshot contract with
`IIP-66 §6.1`). Canonical `SCHEME_WIDE` break evidence instead follows §5.4
without a vote; an ordinary local `VaultBroken` event is not scheme-wide evidence:

1. **Nine-field `IoTeX-IIP67-Quarantine-v3` digest, stateful accumulator, and tier guards.**
   Seven action fields (`schemeId`, `codeHash`, `epoch`, `validatorSetHash`,
   `quarantineNonce`, deterministic `deadlineBlock = GetEpochLastBlockHeight(epoch)`, and
   deterministic `reasonHash = keccak256("IOTEX_IIP67_ADVISORY_QUARANTINE_EPOCH_V1")`)
   plus two deployment-domain fields (`evmChainId` and `CIPHER_REGISTRY_ADDR`)
   follow the literal ASCII tag without a NUL terminator or ABI padding:
   ```text
   D = SHA256("IoTeX-IIP67-Quarantine-v3"
       || uint64_be(evmChainId) || bytes20(CIPHER_REGISTRY_ADDR)
       || uint16_be(schemeId) || bytes32(codeHash)
       || uint64_be(epoch) || bytes32(validatorSetHash)
       || uint64_be(quarantineNonce) || uint64_be(deadlineBlock)
       || bytes32(reasonHash))
   ```
   Pinning `deadlineBlock = GetEpochLastBlockHeight(epoch)` (the exact inclusive
   final block height of `epoch` as computed by `iotex-core`'s `rolldpos`
   protocol across all sub-epoch regimes; nominally `1,440` blocks per epoch in
   steady state) and `reasonHash =
   keccak256("IOTEX_IIP67_ADVISORY_QUARANTINE_EPOCH_V1")` inside the nine-field
   `IoTeX-IIP67-Quarantine-v3` layout ensures every delegate attesting for
   `(schemeId, epoch)` signs the exact same on-chain reconstructible 32-byte
   digest `D` without off-chain parameter fragmentation. On every
   `attestQuarantine(schemeId, epoch, slot, sig)` call, `CipherRegistry` MUST:
   * require `schemeId` to be registered and not already `TIER_3_QUARANTINED`;
   * **revert unconditionally if `tier == TIER_2_ANCHOR`** (`TIER_2_ANCHOR`
     schemes are strictly immune to advisory `attestQuarantine`—and under
     `ParamsV1` are excluded from delegate canaries as well, so anchors are
     quarantined ONLY by a client hard fork under `ParamsV1`);
   * **revert unconditionally if `quarantineAuthAlgId[slot] == 0x0000`
     (`CLASSICAL_SECP256K1_TRANSITIONAL`) and `tier == TIER_2_ACTIVE` (or
     `TIER_2_ANCHOR`)**—classical transitional authority may NEVER quarantine
     `TIER_2_ANCHOR` or `TIER_2_ACTIVE` schemes (under `0x0000`,
     `attestQuarantine` is restricted strictly to `TIER_0_SHADOW` and
     `TIER_1_COMBINER`);
   * require `epoch == currentEpoch` (consequently `block.number <=
     deadlineBlock`), `slot < 24`, an active non-zero snapshot entry at `slot`
     (`operatorAddr[slot] != address(0)`), unrevoked/unquarantined live signer
     authority, and `(attestedSlotBitmap[schemeId][epoch][quarantineNonce] &
     (uint32(1) << slot)) == 0` (rejecting duplicate slot attestations and stale
     epochs);
   * verify `sig` against `slot`'s pinned snapshot key and
     `quarantineAuthAlgId[slot]` over `D`, set bit `(uint32(1) << slot)` in
     `attestedSlotBitmap[schemeId][epoch][quarantineNonce]`, increment
     `attestationCount` (`1..17`), and emit
     `QuarantineAttested(schemeId, epoch, slot, operatorAddr[slot], attestationCount)`;
   * when `attestationCount == CIRCUIT_BREAKER_QUORUM` (`17` distinct valid
     active slots out of the `17..24` active epoch block-producing delegates
     rotated from the 36 consensus delegates), atomically increment
     `quarantineNonce[schemeId]` and execute the `TIER_3_QUARANTINED` transition
     in that same transaction. New actions MUST NOT accept the v1 digest.

2. **Epoch-start snapshot and fixed 24-slot `IoTeX-IIP66-EpochValidatorSet-v1` hash.**
   Install an authenticated epoch-start identity, key, and stage snapshot before
   the epoch's first transaction. **`validatorSetHash` MUST always hash all 24
   fixed slots (`slot = 0..23`) in consensus-installed order** (never signature
   arrival order and never omitting inactive slots):
   ```text
   validatorSetHash = keccak256(
       "IoTeX-IIP66-EpochValidatorSet-v1" || uint64_be(epoch)
       || uint8(activeCount)
       || concat_{slot=0..23}(
            uint8(slot) || bytes20(operatorAddr[slot])
            || uint16_be(quarantineAuthAlgId[slot])
            || bytes32(quarantineAuthKeyHash[slot])))
   ```
   Every inactive or empty slot in `0..23` MUST be canonically encoded as
   `operatorAddr[slot] = 0^20` (`address(0)`), `quarantineAuthAlgId[slot] = 0`,
   and `quarantineAuthKeyHash[slot] = 0^32` (`bytes32(0)`, **not**
   `keccak256("")`), and MUST be rejected if referenced by `slot` in
   `attestQuarantine`, `attestVetoPromotion`, or `registerDelegateCanaryKey`.
   `activeCount` equals the exact count of non-zero active slots in `0..23` and
   MUST satisfy `17 <= activeCount <= 24` (`24` in steady state, rotated each
   epoch from the 36 consensus delegates, supporting `IIP-66 §1` degraded
   committees with fixed quorum `17`); all non-zero `operatorAddr` values MUST
   be distinct. For each active non-zero slot, `quarantineAuthKeyHash[slot] =
   keccak256(canonicalPublicKeyBytes)`, where classical public keys use 65-byte
   uncompressed SEC1 encoding and `SLH-DSA-SHA2-192s` (`0x0012`) /
   `SLH-DSA-SHAKE-192s` (`0x0022`) both use their canonical 48-byte encoding
   (and any future `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT` `TIER_2_ANCHOR` uses its
   registered canonical public-key encoding). Pre-Stage-B uses uniform `0x0000`
   across active slots, whereas Stage B+ binds each active slot to that
   delegate's `effectiveSubRoot` (`IIP-66 §2`), allowing seamless per-slot
   cutover from `0x0012` to a surviving `backupSubRoot` (e.g., `0x0022`) if
   `0x0012` is quarantined. Stage and complete key bytes MUST be authenticated
   snapshot metadata; `validatorSetHash` commits to the selected authority
   projection and MUST NOT be aliased to `nextEpochCommitteeRoot` or a mutable
   parent-state key lookup. Each `attestQuarantine`, `attestVetoPromotion`, or
   `registerDelegateCanaryKey` call MUST additionally reject currently revoked
   or quarantined signer authority at execution time; snapshot pinning is not a
   bypass. Partial `< 17` attestation bitmaps expire automatically at the epoch
   boundary even if the same identities recur in `epoch + 1`. Stage changes
   affecting this profile MUST occur at an epoch boundary.

3. **Stage B+ (`QConDualHeight`) signing (active `SUBROOT_AND_CHECKPOINT` `TIER_2_ANCHOR`, initially `0x0012` / backup `0x0022` pure FIPS 205) and pre-Stage-B transition (`0x0000` EIP-191).**
   * **Stage B+ (`QConDualHeight`) signing:** At and after `IIP-66` Stage B
     (`QConDualHeight`), every active slot in the epoch snapshot MUST bind that
     delegate's authenticated **`effectiveSubRoot`** (`IIP-66 §2`: primary
     `consensusSubRootPK` while `subRootAlgID` is an unquarantined
     `TIER_2_ANCHOR`, automatically cutting over to `backupSubRootPK` such as
     `0x0022` `SLH-DSA-SHAKE-192s` at `H_q + 1` if `0x0012` is quarantined),
     with **`quarantineAuthAlgId[slot]` accepted for ANY active, unquarantined
     `TIER_2_ANCHOR` scheme in `CipherRegistry` whose immutable `anchorRoles`
     satisfies `(anchorRoles & ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT) != 0`
     (`0x02`)** (initially `0x0012 = SLH-DSA-SHA2-192s` and backup `0x0022 =
     SLH-DSA-SHAKE-192s`; inactive slots remain `0^20 / 0 / 0^32`). This ensures
     `attestQuarantine`, `attestVetoPromotion`, and `registerDelegateCanaryKey`
     continue operating seamlessly on surviving `backupSubRoot` keys after a
     `0x0012` quarantine. Reject `0x0000` without fallback, including otherwise
     well-formed attestations created before the boundary, and reject any slot
     whose `quarantineAuthAlgId[slot]` is not currently an active
     `TIER_2_ANCHOR` with `(anchorRoles & ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT) !=
     0` at execution time. Require `17` distinct active slot attestations in the
     same epoch, each verified under that slot's pinned
     `quarantineAuthAlgId[slot]` and public key over the 32-byte `D`—for FIPS
     205 `SLH-DSA` anchors (`0x0012` and `0x0022`), using FIPS 205 **pure** mode
     with the exact **22-byte** ASCII context `IoTeX-PQ-Quarantine-v1` (outer
     FIPS context framing begins `0x00 || 0x16 || ctx`; any future non-FIPS-205
     `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT` anchor added via `ParamsVn` defines
     its exact domain-separated signing profile in that fork). Reject
     hash/prehash mode substitutions and consensus XMSS leaf signatures
     (`ANCHOR_ROLE_CONSENSUS_VOTE`-only schemes) for this backstop. Stage B+
     `attestQuarantine` may quarantine `TIER_0_SHADOW`, `TIER_1_COMBINER`, or
     `TIER_2_ACTIVE` schemes, and **MUST always revert for `TIER_2_ANCHOR`**.
   * **Pre-Stage-B (`< QConDualHeight`) transition:** Strictly before `QConDualHeight`
     (including `BunkerNet` prior to Stage B and Stage A `QConGuardHeight`), active
     slots in the snapshot MUST set `quarantineAuthAlgId = 0x0000`
     (`CLASSICAL_SECP256K1_TRANSITIONAL`, intentionally outside the `0x0001..0xFFFF`
     PQ `schemeId` range so it shares a single unified `uint16` field with
     `0x0012 = SLH-DSA-SHA2-192s` and `0x0022 = SLH-DSA-SHAKE-192s` without
     colliding with `0x0001 = ML-DSA-44`).
     **Under `0x0000`, `attestQuarantine` is strictly limited to `TIER_0_SHADOW`
     and `TIER_1_COMBINER` and MUST revert unconditionally for `TIER_2_ACTIVE`
     and `TIER_2_ANCHOR`.** For an unambiguous EIP-191 profile, signatures MUST
     authenticate `keccak256(0x19 || ASCII("Ethereum Signed Message:\n32") || D)`,
     where `\n` denotes the single byte `0x0a`. Encode signatures as
     `r(32) || s(32) || v(1)`, with `v ∈ {27, 28}`, valid nonzero scalars, and
     low `s`; recovery MUST match both the pinned public key and `operatorAddr[slot]`.
     Bare ECDSA over `D` MUST NOT be accepted as an alternative in this profile;
     verifiers MUST NOT try both. `QConDualHeight` (Stage B) removes this
     transitional authority at the epoch boundary without fallback, installing
     the new snapshot before executing any transaction at that height.

4. **Atomic execution, `quarantineEpoch`, and immutable `SchemeRecord.anchorRoles` survival floor.**
   When the 17th valid `attestQuarantine` slot attestation lands in `epoch` (or
   when §5.4 automatic `SCHEME_WIDE` quarantine executes), `CipherRegistry`
   transitions `schemeId` immediately to `TIER_3_QUARANTINED`, immutably records
   **`quarantineEpoch(schemeId) = currentEpoch`** (`>= 1`, via `iotex-core`
   `rolldpos`; `quarantineEpoch(schemeId)` MUST return `0` for every
   unregistered or non-quarantined scheme, including a last-per-role
   `TIER_2_ANCHOR` that emits `CriticalAnchorBreakAlert` without changing tier,
   as consumed by `IIP-65 §13.2`), and emits `SchemeTierChanged(schemeId,
   oldTier, TIER_3_QUARANTINED, uint64(block.number))`.
   *(If `eligibleBrokenCurrentEpochCanaries[schemeId][epoch] >=
   CANARY_QUORUM_ASSIST_THRESHOLD` (`8`) when the 17th `attestQuarantine` lands
   on a non-anchor `SIGNATURE` scheme—strictly excluding canaries registered
   under `0x0000` classical authority when `oldTier == TIER_2_ACTIVE`, §5.4—`CipherRegistry`
   additionally sets `schemeBroken = true` and settles any pending
   `PROMOTION_BOND` as a confirmed `SCHEME_WIDE` canary break under §5.4;
   otherwise pure advisory quarantine leaves `schemeBroken` unchanged and
   refunds any pending `PROMOTION_BOND` to the proposer after `windowEndBlock`.)*
   Reject repeated quarantine and all attempts to reactivate that scheme ID.

   Instead of a flat global anchor count—and **with zero `metadataURI` string
   parsing** (`metadataURI` is strictly informational and MUST NEVER be inspected
   by consensus)—`CipherRegistry` stores an **immutable `uint8 anchorRoles`
   bitmask directly in `SchemeRecord`** across the three signature anchor roles
   (matching `IIP-66 §2`):
   * `ANCHOR_ROLE_CONSENSUS_VOTE = 1 << 0` (`0x01`): ephemeral BFT consensus votes
     and headers (genesis/fork `ParamsVn` mapping: `0x0030 = XMSS-SHA2_16_192`,
     backup `0x0032 = XMSS-SHAKE256_16_192`, `anchorRoles = 0x01`).
   * `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT = 1 << 1` (`0x02`): online consensus
     sub-root, epoch finality checkpoints, P2P auth, and Stage B+ quarantine
     (`0x0012 = SLH-DSA-SHA2-192s`, backup `0x0022 = SLH-DSA-SHAKE-192s`).
   * `ANCHOR_ROLE_COLD_ROOT = 1 << 2` (`0x04`): offline cold-root custody
     (`0x0012 = SLH-DSA-SHA2-192s`, backup `0x0022 = SLH-DSA-SHAKE-192s`; thus
     `0x0012` and `0x0022` carry immutable `anchorRoles = 0x06`).

   Every non-anchor scheme (`registerArenaScheme` and `enactGovernedScheme`,
   both restricted strictly to `TIER_0_SHADOW`) has immutable `anchorRoles == 0`;
   every `TIER_2_ANCHOR` scheme installed at genesis or via hard-fork `ParamsVn`
   has immutable `anchorRoles ∈ 0x01..0x07`. Advisory `attestQuarantine` **always
   reverts** for `TIER_2_ANCHOR`, and **delegate canaries do NOT apply to
   `TIER_2_ANCHOR` under `ParamsV1`** (`registerDelegateCanaryKey` MUST revert
   for `TIER_2_ANCHOR`, §5.4). Consequently, **under `ParamsV1`, `TIER_2_ANCHOR`
   schemes are quarantined ONLY via a client hard fork** (never via advisory
   attestations or on-chain canaries). The per-role surviving `TIER_2_ANCHOR`
   floor below remains a normative invariant for hard-fork anchor retirements
   and any future `ParamsVn` protocol upgrade introducing anchor-applicable
   `SCHEME_WIDE` cryptographic break evidence: when `SCHEME_WIDE` break evidence
   targets a `TIER_2_ANCHOR` scheme `S`, `CipherRegistry` reads
   `neededRoles = S.anchorRoles` and computes `coveredRoles` as the bitwise union
   of `other.anchorRoles` across all **other** active, unbroken (`!other.Broken`),
   unquarantined (`other.tier == TIER_2_ANCHOR`) schemes registered **strictly
   prior to the current block** (`other.registeredBlock < block.number`, plus
   `IIP-66 §2`'s per-role active-committee backup readiness checks on `IIP-66`
   consensus chains). If `neededRoles & ~coveredRoles != 0`, automatic quarantine
   MUST retain `S`'s `TIER_2_ANCHOR` tier (`quarantineEpoch(S) == 0`) and emit
   `CriticalAnchorBreakAlert(schemeId)` while still recording `schemeBroken = true`
   and settling claim custody (§5.4). A scheduled, broken, quarantined, or
   same-block-registered replacement does not count, and serial execution in one
   block cannot uncover any anchor role bit across two `SCHEME_WIDE` proofs.
   Only an unquarantined `ANCHOR` may unilaterally replace a quarantined companion;
   a `COMBINER` or `ACTIVE` leg never removes an anchor. Existing bounty claims
   keep executing pinned verifier code as mathematical evidence, not authorization;
   quarantine MUST NOT disable their reveals, bond cleanup, locked awards, or
   expiry withdrawal. Stop eligible survival at quarantine. Do not promise user
   recovery solely from a nonempty global anchor set: usable backup keys and the
   recovery mechanisms of `IIP-64`/`IIP-65`/`IIP-66` are separate preconditions.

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
    // Snapshot is installed before transactions at the epoch boundary (24 fixed slots).
    ActiveDelegateSnapshot() (epoch uint64, setHash [32]byte)
    // Per-scheme monotonic congested-block counter (never global across unrelated schemes).
    SchemeCongestedBlocks(schemeId uint16) uint64
    // isBreakEvidence draws from RESERVED_BREAK_SANDBOX_GAS first; failure makes tx non-includable.
    // Gas actually consumed by a reverted call stays debited from the block sandbox budget.
    ReserveSandboxGas(limit uint64, isBreakEvidence bool) error
    RefundSandboxGas(unused uint64, isBreakEvidence bool)
}
// Execute uses ABI v1, the pinned code hash, and the exact instruction schedule.
// No optional client fast-path may change GasUsed, result, or trap behavior.
type CipherSandbox interface {
    Execute(code, frame []byte, gasLimit uint64) SandboxResult
}
```

#### 5.4 Constitutional League Rules

These rules supersede affirmative promotion approval and independent qualification-attestation approval in earlier lifecycle prose. They do not weaken Draft 3 sandbox execution, pinned-code claims, commit cleanup, finality checks, locked-until-expiry award custody, or the per-role surviving anchor floor. The constitutional constants are fixed at activation; changing them requires a versioned protocol amendment, never a per-candidate exception.

| Constant | Value / unit |
|---|---|
| `N`, `f`, `CANARY_QUARANTINE_THRESHOLD`, `CANARY_QUORUM_ASSIST_THRESHOLD` | `17..24` current-epoch active delegates (`24` nominal, inactive slots `0^20 / 0 / 0^32`), `f = 7`; **`17` distinct current-epoch broken canaries** standalone (or **`8` current-epoch broken canaries + same-epoch `17`-signer `attestQuarantine` quorum** on non-anchor `SIGNATURE` schemes; `TIER_2_ANCHOR` excluded under `ParamsV1`; `0x0000`-registered canaries excluded for `TIER_2_ACTIVE`) |
| `CANARY_READINESS` | `17` distinct current-epoch active delegates with unbroken registered canaries (canary keys expire at cohort end; non-anchor `SIGNATURE` schemes only under `ParamsV1`) |
| `MAX_ACTIVE_QV_VAULTS`, `REGISTRANT_RESERVED_QV_SLOTS` | `128` active qualified vaults per scheme; `32` reserved for original `registrant` (`96` cap for third parties) |
| `ANCHOR_ROLE_*` floor bits | Immutable `SchemeRecord.anchorRoles`: `CONSENSUS_VOTE (1<<0)`, `SUBROOT_AND_CHECKPOINT (1<<1)`, `COLD_ROOT (1<<2)` |
| `MAX_VERIFY_GAS_MAINNET`, `MAX_SANDBOX_GAS_PER_BLOCK`, `RESERVED_BREAK_SANDBOX_GAS` | `5,000,000` gas per call; `20,000,000` block cap (`4x`); `5,000,000` reserved break-reveal lane (`1x`); `MAX_SANDBOX_DEFER_ATTEMPTS_PER_BLOCK = 16` |
| `MAX_REVEAL_BLOCKS`, `FAILED_REVEAL_COOLDOWN` | `1,440` uncongested blocks per scheme (`2,880`-block hard wall); `12`-block cooldown + `10%` `bondPaid` burn per failed post-commitment reveal |
| `MAX_ARENA_REGISTRATIONS_PER_BLOCK`, `MAX_ARENA_REGISTRATIONS_PER_EPOCH` | `2` per block burst cap; `8` per epoch cap (plus permissionless idle reclamation with `50%` bond burn after `MIN_LOCK_BLOCKS`) |
| `GRADUATION_MIN_BLOCKS` | 6,220,800 blocks; 180 nominal days |
| `MIN_LOCK_BLOCKS` | 1,036,800 blocks; 30 nominal days |
| `BLOCKS_PER_DAY` | 34,560 at nominal 2.5 seconds/block |
| `EXPOSURE_CAP_RAU` | 3,000,000 times 10^18 Rau per block per scheme |
| `MIN_BOUNTY_DAYS_COMBINER` | 180,000,000 IOTX-days (Mainnet real-value economic league; `SIGNATURE` schemes only under `ParamsV1`) |
| `MIN_BOUNTY_DAYS_ACTIVE` | 540,000,000 IOTX-days cumulative (Mainnet real-value economic league; `SIGNATURE` schemes only under `ParamsV1`) |
| `OPTIMISTIC_PROMOTION_WINDOW` | 403,200 blocks; 14 nominal days |
| `PROMOTION_BOND` | 50,000 times 10^18 Rau |
| `CONSTITUTIONAL_BURN_SINK` | `0x000000000000000000000000000000000000dEaD` (irrecoverable anti-Sybil burn sink) |
| Constitutional anchor floor | `SLH-DSA-SHA2-192s`, `0x0012`, pure-hash NIST Category 3 |

**Constitutional roles and `enactGovernedScheme` confinement.** Governance sets the sandbox, thresholds, and mandatory `TIER_2_ANCHOR AND NewCipher` probation once. Permissionless transactions apply the league rules. **`enactGovernedScheme` MUST strictly require `targetTier == SchemeTier.TIER_0_SHADOW`** (reverting for `COMBINER`, `ACTIVE`, `ANCHOR`, or `QUARANTINED`) and MUST set immutable `anchorRoles = 0`. `TIER_2_ANCHOR` can NEVER be reached through arena/governed promotion and NEVER installed via `enactGovernedScheme`; **installing a `TIER_2_ANCHOR` scheme (with immutable `anchorRoles ∈ 0x01..0x07`) is permitted ONLY via a client hard-fork parameter upgrade (`ParamsVn` in `genesis.go`) until a formal constitutional anchor-admission IIP is ratified**. Neither `enactGovernedScheme` nor any administrative setter may bypass §5.4 promotion or mutate an existing identity. Retain the stateful `17`-of-`24` `attestQuarantine` accumulator of §5.3 solely as an off-chain cryptanalytic advisory circuit breaker for non-anchor schemes (unconditionally reverting for `TIER_2_ANCHOR`, and reverting for `TIER_2_ACTIVE` under `0x0000` classical transitional authority).

**Evidence scope (`VAULT_LOCAL` vs. `SCHEME_WIDE`).** Creator-keyed and creator-seeded game modes (`MODE_SIG_EUF_CMA (0x01)` and legacy `MODE_HASH_SECOND_PREIMAGE (0x03)`) are strictly **`VAULT_LOCAL`**. Treating a `VAULT_LOCAL` break as a scheme-wide disqualification or promotion-cancelling event—or counting `VAULT_LOCAL` principal toward promotion integrals—would allow trivial third-party self-break griefing or creator-selected unbreakable-key wash exposure. Therefore, `VAULT_LOCAL` vaults contribute **zero** promotion survival or `IOTX`-day integral, and a valid `revealBreak` on a `VAULT_LOCAL` vault settles **ONLY that vault's escrow**—marking that vault `BROKEN`, stopping its local telemetry, resolving its commit slots, emitting `VaultBroken`, and holding its bounty in `winnerEscrow` until `lockUntilBlock`—and **MUST NOT** set `schemeHistoricalBreak` / `schemeBroken`, invalidate other vaults' qualified exposure, quarantine the scheme, or cancel a pending `proposePromotion`.

**ONLY `SCHEME_WIDE` breaks**—`MODE_HASH_COLLISION (0x02)`, `MODE_CANONICAL_PREIMAGE (0x04)`, **`17` distinct broken current-epoch delegate canaries** (`CANARY_QUARANTINE_THRESHOLD = 17`), or **`>= 8` distinct broken current-epoch delegate canaries (`CANARY_QUORUM_ASSIST_THRESHOLD = 8`) combined with the same-epoch `17`-signer `attestQuarantine` advisory quorum on a non-anchor scheme**—set `schemeBroken = true`, permanently disqualify the scheme from promotion, cancel any pending promotion (awarding `PROMOTION_BOND` once to the triggering breaker), and trigger automatic quarantine (subject to the per-role surviving `TIER_2_ANCHOR` floor below).

`MODE_HASH_COLLISION (0x02)` is `SCHEME_WIDE`. `proveHashCollision(schemeId,m1,m2)` is available without a vault or creation self-tests, including for a degenerate registered hash, and draws from the dedicated per-block `RESERVED_BREAK_SANDBOX_GAS` lane (§3.2(5)). Require HASH kind, distinct 1..4096-byte inputs, two successful pinned RV64IM evaluations (both exiting with `a0 == 1`) and equal exact 32-byte outputs. Vault proofs retain Draft 3 canonical `abi.encode(bytes,bytes)` framing. Direct calls use the two decoded byte arrays with the same bounds. A valid witness MUST invoke the automatic quarantine transition in that transaction. Direct submission exposes the witness publicly and provides no first-discoverer ordering guarantee; when a promotion bond exists it is awarded to the executing caller. Vault commit-reveal is the protected award route.

`MODE_CANONICAL_PREIMAGE (0x04)` is `SCHEME_WIDE`. Before the anchor exists, reserve one immutable canonical target slot per scheme at height R strictly after registration; `anchorBlock = R + 24`. The reservation cannot be replaced to select a favorable target. Materialization requires the Draft 3 registration delay, nonzero canonical blockhash, age 1..256 inclusive and consensus finality. Anyone may materialize. Persist the seed once so every later canonical vault uses the same seed; the seed itself never expires. If the reserved anchor is not materialized within the lookup window, the canonical-preimage route is unavailable for that identity, but collision evidence/readiness remains available. No caller-supplied seed is accepted.

```text
canonicalSeed = SHA256("IoTeX-IIP67-CanonPreimage-v4"
    || bytes32(blockhash(anchorBlock)) || uint64_be(evmChainId)
    || bytes20(CIPHER_REGISTRY_ADDR) || uint16_be(schemeId) || bytes32(codeHash))
```

At creation, apply the successful repeated-hash and bit-flip negative sanity calls to canonicalSeed, store its target hash and pin codeHash. Resolution requires raw `m2`, length 1..4096, `m2 != canonicalSeed`, successful HASH evaluations (`a0 == 1`) of both values and equality with the stored target. On valid `revealBreak`, settle locked-until-expiry award custody and automatically quarantine in the same transaction.

**Delegate canaries (non-anchor `SIGNATURE` schemes only under `ParamsV1`; strictly current-epoch cohorts; §5.3 snapshot authentication; `17` standalone or `8 + 17-quorum` threshold).**
* **Anchor exclusion under `ParamsV1`:** Delegate canaries **do NOT apply to `TIER_2_ANCHOR` schemes under `ParamsV1`**: `registerDelegateCanaryKey` MUST revert unconditionally if `scheme.tier == TIER_2_ANCHOR` (and applies strictly to non-anchor `SIGNATURE` schemes in `TIER_0_SHADOW`, `TIER_1_COMBINER`, or `TIER_2_ACTIVE`). Under `ParamsV1`, `TIER_2_ANCHOR` schemes are quarantined **only via a client hard fork**.
* **Normative §5.3 snapshot authentication:** Each authenticated active `IIP-66` epoch delegate reserves and registers at most one dedicated canary public key per `(schemeId, cohortEpoch, delegateId)` (registration MAY be prepared for `cohortEpoch == currentEpoch` or pre-staged for `currentEpoch + 1` once the next-epoch snapshot is installed, anchored at `R + 24`). `registerDelegateCanaryKey` **MUST be authenticated using the exact §5.3 epoch-start 24-slot snapshot key (`operatorAddr[slot]`, `quarantineAuthAlgId[slot]`, `quarantineAuthKeyHash[slot]`) and signing profile**—active `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT` `TIER_2_ANCHOR` (`effectiveSubRoot`, initially `0x0012` or surviving `backupSubRoot` `0x0022`) pure FIPS 205 with context `IoTeX-PQ-Quarantine-v1` at and after `QConDualHeight`, or `0x0000` EIP-191 strictly prior to `QConDualHeight`—over the canonical domain-separated registration digest:
  ```text
  D_canaryReg = SHA256("IoTeX-IIP67-CanaryReg-v4"
      || uint64_be(evmChainId) || bytes20(CIPHER_REGISTRY_ADDR)
      || uint16_be(schemeId) || bytes32(codeHash)
      || uint64_be(cohortEpoch) || bytes32(validatorSetHash)
      || uint8(slot) || uint64_be(delegateId)
      || keccak256(canaryPubKey) || uint64_be(anchorBlock))
  ```
  Reject inactive slots (`operatorAddr[slot] == address(0)`), revoked/quarantined signer authority at execution time, or mismatched snapshot bindings; never accept mere possession of the candidate key as registration authority. Store the immutable 24-slot cohort snapshot `validatorSetHash`, authenticating `authAlgId = quarantineAuthAlgId[slot]`, `codeHash`, reserved key, anchor hash, and the two self-test digests. Reuse of a public key within or across cohorts is rejected. Check all four anchored `SelfTest-A/B-v3` calls from §4.2 with `success == true`, two positives and two independent negatives. Reject duplicate identity registrations. Dedicated canary keys MUST NOT sign any external message or claim target; their only allowed signatures are those two self-tests. A cohort has `17..24` active delegate identities (fixed 24-slot snapshot with inactive slots zeroed as `0^20 / 0 / 0^32`, §5.3(2)).
* **Prohibition of `0x0000`-authenticated canaries for `TIER_2_ACTIVE` quarantine:** Any canary registered under `authAlgId == 0x0000` (`CLASSICAL_SECP256K1_TRANSITIONAL`) **MUST NEVER count toward the `17`-canary standalone threshold (`CANARY_QUARANTINE_THRESHOLD`) or the `8 + 17` quorum-assisted threshold (`CANARY_QUORUM_ASSIST_THRESHOLD`) for quarantining a `TIER_2_ACTIVE` scheme** (even if a scheme promoted to `TIER_2_ACTIVE` mid-epoch). Only canaries authenticated by an active Stage B+ `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT` `TIER_2_ANCHOR` (`authAlgId != 0x0000`) count toward `TIER_2_ACTIVE` canary quarantine thresholds.

**Canary cohort expiry:** Normatively, **ONLY the current-epoch delegate cohort (`cohortEpoch == currentEpoch`) is active and eligible for canary break evidence or `CANARY_READINESS`**. All canary keys for `cohortEpoch` **expire automatically at the end of `cohortEpoch` (`currentEpoch > cohortEpoch`)**—historical or unstaked past-epoch canary cohorts MUST NEVER be accepted by `commitCanaryBreak`, `revealCanaryBreak`, or `MODE_SIG_CANARY_BACKED` vaults, and any untriggered sub-threshold canary break count from an expired epoch never carries over. Unresolved pre-expiry canary commitments whose `cohortEpoch` rolls over before reveal MAY reclaim their `bondRemaining` in full without slash.

`revealCanaryBreak` draws from the dedicated per-block `RESERVED_BREAK_SANDBOX_GAS` lane (§3.2(5)) and requires `cohortEpoch == currentEpoch`, a caller-bound commitment, exact key/cohort identity, a fresh target distinct from both self-test digests, cooldown expiry (`lastFailedRevealBlock == 0 || block.number >= lastFailedRevealBlock + FAILED_REVEAL_COOLDOWN`), and successful pinned `VERIFY` returning `a0 == 1`. Its target is `SHA256` of literal `IoTeX-IIP67-CanaryTarget-v4`, `uint64_be(evmChainId)`, `bytes20(CIPHER_REGISTRY_ADDR)`, `uint16_be(schemeId)`, `bytes32(codeHash)`, `uint64_be(cohortEpoch)`, `bytes32(cohortSetHash)`, `uint64_be(delegateId)`, and `bytes20(claimant)`, in that order. Its commitment is `SHA256` of literal `IoTeX-IIP67-CanaryCommit-v4`, that target, `bytes32(salt)`, `uint32_be(proofLength)`, and exact proof bytes. Enforce registered signature bounds before decoding. Require minimum delay `block.number >= commitBlock + 24`, per-scheme bounded uncongested reveal window `uncongestedElapsed = (block.number - commitBlock) - min(schemeCongestedBlocks[schemeId] - commitCongestedBaseline, MAX_REVEAL_BLOCKS) <= MAX_REVEAL_BLOCKS` (`1,440` uncongested blocks; absolute hard expiry wall `commitBlock + 2,880` blocks per §3.2(5) / §4.3), exact quadratic bonds, and at most 16 live slots per canary; forbid duplicate live claimant slots, and prune expired entries (`uncongestedElapsed > 1,440`) before admission. A post-commitment verifier rejection or trap executes the same non-reverting failed-reveal penalty as §4.3 (`10%` of `bondPaid` slashed to `CONSTITUTIONAL_BURN_SINK`, `FAILED_REVEAL_COOLDOWN = 12`-block cooldown, slot closed if `bondRemaining == 0`, consumed sandbox gas retained). Refund the winning and live losing `bondRemaining`; for expired canary slots within the cohort, credit 10% (`floor(bondRemaining / 10)`) to the sweeper and 90% (remainder) to `CONSTITUTIONAL_BURN_SINK` (`0x000000000000000000000000000000000000dEaD`) as an irrecoverable anti-Sybil burn. Termination resolves all slots. Forged or expired canaries cannot acquire new commitments.

Count each `(cohortEpoch == currentEpoch, delegateId)` at most once (whether broken directly via `revealCanaryBreak` or via a `MODE_SIG_CANARY_BACKED` vault `revealBreak`), never counting two keys for one delegate, never combining distinct epochs, and strictly excluding any canary with `authAlgId == 0x0000` when evaluating `TIER_2_ACTIVE` quarantine thresholds. **Eight unstaked or historical canary keys—or eight current-epoch canary keys alone—MUST NEVER act as a standalone kill switch on `TIER_2_ACTIVE` (or on `TIER_0_SHADOW` / `TIER_1_COMBINER`)**:
1. Fewer than `17` eligible broken current-epoch canaries without the `17`-signer advisory quorum emit individual `CanaryBroken` events and remove those broken keys from `CANARY_READINESS` (`17` unbroken active current-epoch canaries), without setting `schemeBroken` or quarantining the scheme.
2. **Standalone canary `SCHEME_WIDE` quarantine (`CANARY_QUARANTINE_THRESHOLD = 17`):** Reaching **`17` distinct eligible broken current-epoch delegate canaries** in `currentEpoch` on a non-anchor `SIGNATURE` scheme (requiring `authAlgId != 0x0000` for `TIER_2_ACTIVE`) sets `schemeBroken = true`, cancels any pending promotion (awarding `PROMOTION_BOND` once to the 17th breaker), and triggers automatic `TIER_3_QUARANTINED` immediately without requiring `attestQuarantine`.
3. **Quorum-assisted canary `SCHEME_WIDE` quarantine (`CANARY_QUORUM_ASSIST_THRESHOLD = 8` + `17`-signer `attestQuarantine` quorum):** Reaching **`>= 8` distinct eligible broken current-epoch delegate canaries** (requiring `authAlgId != 0x0000` for `TIER_2_ACTIVE`) PLUS the **same-epoch `17`-signer `attestQuarantine` advisory quorum** (§5.3, requiring Stage B+ active `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT` `TIER_2_ANCHOR` authority such as `0x0012` or surviving `backupSubRoot` `0x0022` for `TIER_2_ACTIVE`; `0x0000` is strictly barred from `TIER_2_ACTIVE` and `TIER_2_ANCHOR`, and both canaries and `attestQuarantine` are barred from `TIER_2_ANCHOR` under `ParamsV1`) sets `schemeBroken = true`, awards any pending `PROMOTION_BOND` once to the 8th eligible current-epoch canary breaker, and transitions the non-anchor scheme to `TIER_3_QUARANTINED`.

**Automatic quarantine and ordering (per-role anchor survival floor).** On `SCHEME_WIDE` break evidence, set historical `schemeBroken = true`, freeze qualified exposure, and emit evidence identity and block. Transition any nonterminal scheme to `TIER_3_QUARANTINED` in the executing transaction, recording immutable `quarantineEpoch(schemeId) = currentEpoch`, without signatures or delegate vote—subject to the **per-role surviving `TIER_2_ANCHOR` floor** of §5.3(4). Specifically, if the scheme is a `TIER_2_ANCHOR` and any anchor role bit in immutable `S.anchorRoles` (`ANCHOR_ROLE_CONSENSUS_VOTE`, `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT`, `ANCHOR_ROLE_COLD_ROOT`) would not remain covered by at least one other active, unbroken (`!other.Broken`) `TIER_2_ANCHOR` registered **strictly prior to the current block** (`other.registeredBlock < block.number`), automatic quarantine MUST retain `S`'s `TIER_2_ANCHOR` tier (`quarantineEpoch(S)` remains `0`) and emit `CriticalAnchorBreakAlert(schemeId)` without reverting valid evidence, custody settlement, or `schemeBroken = true`. The constitutional guard is not a claim that a broken anchor remains cryptographically safe. Every consumer reads the resulting tier on its next execution, including later transactions in the same block. Earlier completed transactions are not undone. Quarantine is terminal; repeat evidence cannot duplicate awards. Existing vault proofs, cleanup, escrow release and withdrawals remain executable using pinned code. Only a surviving unquarantined anchor can unilaterally rotate out a quarantined companion; a new combiner can never remove its anchor.

**Objective qualification, `SCHEME_WIDE` / canary-backed exposure filter, and slot reservation.** Replace discretionary attestation gating with deterministic qualification at creation: immutable code/ABI available, bounded successful creation checks, a nonzero content commitment to public source and ELF, correct kind, minimum principal (`>= MIN_BOUNTY_STAKE`), minimum original duration (`>= MIN_LOCK_BLOCKS`), and **promotion-eligible game mode**:
* **ONLY `SCHEME_WIDE`-mode vaults (`MODE_HASH_COLLISION = 0x02`, `MODE_CANONICAL_PREIMAGE = 0x04`) and delegate canary-backed signature vaults (`MODE_SIG_CANARY_BACKED = 0x05`) qualify for `schemeSurvivedBountyBlocks` and §5.4 promotion integrals `I_s(H)`.**
* Creator-keyed and creator-seeded `VAULT_LOCAL` vaults (`MODE_SIG_EUF_CMA = 0x01` and legacy `MODE_HASH_SECOND_PREIMAGE = 0x03`) are **strictly excluded** from promotion survival unions, `I_s(H)`, and `MAX_ACTIVE_QV_VAULTS` promotion slots; their breaks settle only their own escrow without touching `schemeBroken` or pending promotions.
* Qualification begins at creation, never retroactively when artifacts are later published. Artifact availability and reproduction are review obligations during the veto window, not established by storing a hash.

To prevent third-party qualified-vault slot exhaustion, each scheme caps live tracked promotion-qualified vaults at **`MAX_ACTIVE_QV_VAULTS = 128`**, reserving **`REGISTRANT_RESERVED_QV_SLOTS = 32`** exclusively for the scheme's original `registrant` (capping non-registrant creators at **`96`** active qualified vaults). Before enforcing capacity on creation, settled or expired vaults MUST be retired via bounded exposure checkpoint advancement (`advanceExposure`).

Let every deposit/top-up tranche `j` on a promotion-qualified vault (`mode ∈ {0x02, 0x04, 0x05}`) have amount `a_j` Rau, inclusion height `s_j`, and original vault lock `L_j`. It is eligible only if its vault was qualified at creation and `L_j - s_j >= MIN_LOCK_BLOCKS`. Let `e_j` be the earliest of `L_j`, vault break/withdrawal, scheme quarantine, or present query height, and for `SIGNATURE` schemes (`mode == MODE_SIG_CANARY_BACKED`) let `R_s(h) ∈ {0, 1}` equal `1` if and only if `schemeId` holds at least `CANARY_READINESS` (`17`) unbroken registered delegate canaries in block `h`'s current active epoch cohort (for `HASH` schemes `R_s(h) = 1`). At block `h`,

```text
A_s(h) = R_s(h) * min(EXPOSURE_CAP_RAU, sum_j a_j * 1[s_j <= h < e_j])
I_s(H) = sum_{h < H} A_s(h)                         [Rau-blocks]
schemeBountyDays(s,H) = I_s(H) / (10^18 * 34,560)   [IOTX-days]
```

Compare integer Rau-blocks to the threshold multiplied by `10^18 * 34,560`; never round each tranche or each block into days. On zero-value `BunkerNet` (`4691`), `I_s(H)` measures proving-ground unit-blocks for testing, telemetry, and external grant/bounty verification; on Mainnet (`4689`, paired with `IIP-68` `BountyGuard` native staking buckets backing `MODE_SIG_CANARY_BACKED`), `I_s(H)` measures genuine economic `IOTX`-days at risk against current-epoch delegate canary keys. Forfeited commitment bonds do not contribute qualified principal. Top-ups inherit the original lock and have no retroactive weight; a top-up with less than `MIN_LOCK_BLOCKS` remaining contributes zero. Scheme survival is the length of the union of active qualified vault intervals intersected with `{h : R_s(h) == 1}`, clipped at their terminal/lock/quarantine heights. Gaps contribute zero; overlaps count once. This is cumulative unbroken exposure, not a promise of a contiguous 180-day interval. A `SCHEME_WIDE` break invalidates eligibility even if a historical integral remains nonzero. For `ACTIVE` admission also intersect the union with `[combinerEnactmentBlock, H)` and require `6,220,800` blocks in that intersection. Counters use checked `uint256` arithmetic and authenticated chain heights; production implementations checkpoint at tranche/cohort-readiness changes and scheduled lock expiries without scanning past blocks. Maintain bounded resumable expiry processing with an authenticated cursor; no proposal may use a stale checkpoint. Transactions can permissionlessly advance the cursor in gas-bounded batches. All same-height tranche additions and removals are processed before the next positive-length interval, so intra-block transaction ordering cannot create exposure.

**Optimistic promotion (`SIGNATURE` only under `ParamsV1`; `HASH` promotion explicitly deferred).**
* **`HASH`-kind promotion deferred under `ParamsV1`:** Because all `ParamsV1` protocol consumers (`IIP-64`, `IIP-65`, `IIP-66`, `PluggableCipherAccount`, and `verifyByKeyId`) consume `CipherRegistry` tiers exclusively for `SIGNATURE` authorization—and substituting a consensus or state hash function requires consumer-specific schema and Merkle-proof versioning—**`proposePromotion`, `finalizePromotion`, and `enactOptimisticPromotion` MUST revert whenever `kind == SchemeKind.HASH` under `ParamsV1`**. Registered `HASH` schemes remain in `TIER_0_SHADOW` for `MODE_HASH_COLLISION` / `MODE_CANONICAL_PREIMAGE` bounty vaults and `proveHashCollision` break telemetry until a future `ParamsVn` consumer IIP defines tiered hash consumers.
* **`SIGNATURE` promotion rules:** `proposePromotion(schemeId, targetTier, reproBuildHash)` requires `kind == SchemeKind.SIGNATURE` and accepts exactly `TIER_0_SHADOW -> TIER_1_COMBINER` or `TIER_1_COMBINER -> TIER_2_ACTIVE`, with no existing pending proposal. Check immutable identity, `maxVerifyGas <= MAX_VERIFY_GAS_MAINNET` (`5,000,000`), no `SCHEME_WIDE` historical breaks (`!schemeBroken`), canary-backed union survival `>= 6,220,800` blocks, canary-backed integral `>= 180,000,000` IOTX-days (`COMBINER`) or `>= 540,000,000` cumulative IOTX-days (`ACTIVE`), the additional `[combinerEnactmentBlock, H)` survival interval (`>= 6,220,800` blocks) for `ACTIVE`, and at least `CANARY_READINESS` (`17`) unbroken registered canary keys in the current active epoch cohort. Reject zero `reproBuildHash`; it commits to source, reproducible build recipe, `RV64IM` ELF, ABI, and `codeHash`. Store proposer, target, `codeHash`, build hash, `proposalNonce`, `start`, and `windowEndBlock = start + 403,200`. Require exact `msg.value == PROMOTION_BOND`.

While a proposal is pending, including `[start, windowEndBlock)` and any later readiness grace period, a `SCHEME_WIDE` break cancels promotion and awards `PROMOTION_BOND` once to the accepted breaker (a `VAULT_LOCAL` break MUST NOT cancel a pending promotion or touch `PROMOTION_BOND`; breaking a single `MODE_SIG_CANARY_BACKED` vault cancels the proposal and awards `PROMOTION_BOND` only if that break reaches the `17th` broken current-epoch canary, or `>= 8` broken current-epoch canaries followed by the same-epoch `17`-signer `attestQuarantine` quorum). Vault-routed awards inherit that vault's original lock; direct canary/hash awards have no vault lock and become pull credits at the executing height. If no `SCHEME_WIDE` break or valid 17-delegate veto occurs, no affirmative vote is required.

**Stateful `attestVetoPromotion` accumulator (< 48 KiB single-signature calldata).** To respect the 48 KiB single-transaction EVM execution-data limit with `SLH-DSA-SHA2-192s` (~16.2 KB per signature), promotion vetoes use the on-chain per-epoch accumulator `attestVetoPromotion(uint16 schemeId, uint64 epoch, uint8 slot, bytes calldata sig)`. Its only permitted constitutional reason class is non-cryptographic `RV64IM` predicate selectivity (including mismatched reproducible build or selective digest-gating behavior). Each attesting active delegate signs the deterministic 32-byte digest:
```text
D_veto = SHA256("IoTeX-IIP67-PromotionVeto-v4"
    || uint64_be(evmChainId) || bytes20(CIPHER_REGISTRY_ADDR)
    || uint16_be(schemeId) || bytes32(codeHash)
    || uint64_be(epoch) || bytes32(validatorSetHash)
    || uint64_be(proposalNonce) || uint8(targetTier)
    || bytes32(reproBuildHash) || uint64_be(windowEndBlock)
    || uint64_be(min(GetEpochLastBlockHeight(epoch), windowEndBlock - 1))
    || bytes32(keccak256("IOTEX_IIP67_PREDICATE_SELECTIVITY_VETO_EPOCH_V1")))
```
authenticated under the exact §5.3 epoch-start 24-slot snapshot and signing profile (any active `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT` `TIER_2_ANCHOR` matching each slot's `effectiveSubRoot` / `quarantineAuthAlgId[slot]`—initially `0x0012` or surviving `backupSubRoot` `0x0022` in pure FIPS 205 context `IoTeX-PQ-Quarantine-v1` at and after `QConDualHeight`; `0x0000` EIP-191 strictly prior to `QConDualHeight`). `CipherRegistry` MUST require an active pending proposal on `schemeId`, `block.number < windowEndBlock`, `epoch == currentEpoch`, `slot < 24`, active non-zero unrevoked snapshot identity at `slot`, and `(vetoSlotBitmap[schemeId][proposalNonce][epoch] & (uint32(1) << slot)) == 0`; record the slot bit, increment `vetoAttestationCount`, and emit `PromotionVetoAttested(schemeId, epoch, slot, operatorAddr[slot], vetoAttestationCount)`. Duplicate slots, stale epochs/snapshots, or signatures from previous proposals revert; partial `< 17` bitmaps expire at the epoch boundary. Cryptanalytic suspicion uses advisory `attestQuarantine`; preference is not an authorized veto reason, and concrete off-chain defect report publication remains an honest-quorum obligation. On the **17th** unique valid slot attestation in the same `epoch` while `block.number < windowEndBlock`, `CipherRegistry` atomically cancels the proposal and locks 100% of `PROMOTION_BOND` to `CONSTITUTIONAL_BURN_SINK` (`0x000000000000000000000000000000000000dEaD`) until its original `windowEndBlock` (irrecoverable upon release, never rebated to signers or the proposer). Resubmission requires a new `proposalNonce` and bond; the scheme's immutable code cannot change.

At `block.number >= windowEndBlock`, anyone may call `finalizePromotion`. Recheck unbroken identity (`!schemeBroken`), `kind == SIGNATURE`, source tier, and current-epoch `CANARY_READINESS` (`>= 17` unbroken current-epoch canaries) against the current snapshot (including epoch changes); elapsed exposure cannot decrease absent a recorded disqualifying event. Promotion and refund to the stored proposer are atomic. At equality (`block.number == windowEndBlock`) `attestVetoPromotion` is closed and `finalizePromotion` is open. A readiness failure keeps the proposal pending, without resetting the window or accepting an affirmative approval; registering current-epoch cohort keys can restore readiness. After one additional `403,200`-block grace interval, anyone may call `expirePromotion`, refunding `PROMOTION_BOND` to the proposer without promoting. This avoids indefinite bond custody on permanent readiness loss. A subsequent `SCHEME_WIDE` break can still quarantine but cannot recover an already refunded proposal bond. Pure advisory `attestQuarantine` (`< 8` broken current-epoch canaries) cancels a pending proposal and refunds `PROMOTION_BOND` to the proposer no earlier than its original `windowEndBlock`; quorum-assisted canary quarantine (`>= 8` broken current-epoch canaries + `17`-signer `attestQuarantine`) awards `PROMOTION_BOND` to the 8th current-epoch canary breaker.

Finalization on the same execution chain changes the tier immediately. Distinct execution chains MUST NOT treat an unauthenticated event or file as authorization. In particular, because `BunkerNet` (`4691`) native units carry zero monetary value (§2), survival or promotion on `BunkerNet` MUST NEVER automatically enact a tier on IoTeX Mainnet (`4689`). `enactOptimisticPromotion` on Mainnet requires `kind == SIGNATURE`, consensus-verified finalized source state proving identity, code/build hashes, proposal nonce, completed window, exposure, current non-quarantine status and target—AND MUST still satisfy Mainnet's own authenticated constitutional/economic-exposure checks (backed by real Mainnet `MODE_SIG_CANARY_BACKED` `BountyVaultRegistry` / `IIP-68` `BountyGuard` collateral), local current-epoch canary readiness, per-role anchor-floor rules, and single-use receipt replay protection. Source status updates, including quarantine, require the same authenticated ordering and finality mechanism. Same-block guarantees are chain-local; no cross-network instantaneous guarantee is made. Until that verification mechanism exists, autonomous cross-network enactment MUST remain disabled. Mainnet can implement the whole league locally without that dependency. Import of an already registered arena ID is allowed only through authenticated enactment with identical immutable identity; permissionless fresh Mainnet arena registration remains forbidden, and ID collisions revert.

**Conservation and atomicity.** Across `CipherRegistry` and `BountyVaultRegistry`, let `D` be cumulative received deposits, `B` held vault bounties, `E` all unreleased award/refund/sink escrows, `U` unresolved claim bonds, `P_bond` pending promotion bonds, `A_bond` locked refundable `ARENA_REGISTRATION_BOND` deposits, `C` pull credits including credits owed to `CONSTITUTIONAL_BURN_SINK` (`0x000000000000000000000000000000000000dEaD`), and `P` completed external payments (including irrecoverable burns transferred to `CONSTITUTIONAL_BURN_SINK`). Require at every successful transition:

`D = B + E + U + P_bond + A_bond + C + P`.

Validate before effects or revert the full transaction including automatic cleanup. Use checked `uint256` values, pull transfers and reentrancy guards. Terminal vaults have `B = U = 0`. Quarantine does not seize other vaults' balances. Each award, refund, slash and payment is resolved exactly once.

| Transition | Source -> destination | Ledger transfer |
|---|---|---|
| Arena scheme registration / bond unlock / idle reclamation | `0x8000..0xFFFF` on `BunkerNet` (`<= 2`/block, `<= 8`/epoch, 24-block sender cooldown) | Register: external -> `D` and `A_bond`; after `MIN_LOCK_BLOCKS` with `>= 1` qualified vault: `A_bond` -> registrant `C` (ID retained); with zero qualified vaults (idle reclamation / surrender): ID returned to free pool, `50%` `A_bond` -> `CONSTITUTIONAL_BURN_SINK` `C`, plus `10%` caller `C` + `40%` registrant `C` (or `50%` registrant `C` on voluntary surrender) |
| Vault creation / top-up | Eligible ACTIVE vault | external -> `D` and `B`, equal amounts |
| Commit admission | Live slot | external -> `D` and `U`, exact quadratic bond |
| Failed post-commitment reveal (`revealBreak` / `revealCanaryBreak`) | Live slot (cooldown `12` blocks; slot closed if `bondRemaining == 0`) | `U` -> `min(bondRemaining, floor(bondPaid/10))` (`10%`) `CONSTITUTIONAL_BURN_SINK` `C`; consumed sandbox gas stays debited |
| Valid ordinary vault break | ACTIVE -> BROKEN; `VAULT_LOCAL` leaves `P_bond` & other vaults untouched; `SCHEME_WIDE` (or `17th` eligible current-epoch canary via `SIG_CANARY_BACKED`) triggers quarantine | `U` (`bondRemaining`) -> `C` for winner/live losers; expired `U` (`uncongestedElapsed > 1,440`; hard wall `2,880`) -> 50% (remainder) `CONSTITUTIONAL_BURN_SINK` `C` + 40% `B` + 10% (`floor(bondRemaining/10)`) caller `C`; all `B` -> `E` until original lock |
| Current-epoch canary proof (`< 17` without 17-quorum) | Unbroken current-epoch canary -> broken | Resolve slot bonds (`bondRemaining`; cohort-rollover unrevealed bonds -> committer `C`); remove key from `CANARY_READINESS`; no scheme-tier change |
| `17th` eligible current-epoch canary / `8th+` eligible canary + `17`-signer `attestQuarantine` / canonical hash proof | Non-anchor live scheme -> `QUARANTINED` (`quarantineEpoch = currentEpoch`) (or per-role anchor-floor `CriticalAnchorBreakAlert` under future `ParamsVn` anchor-evidence upgrades) | Pending `P_bond` -> breaker `E`/`C` once; `schemeBroken = true`; no other bounty confiscation |
| Expired ordinary commit (`uncongestedElapsed > 1,440`; hard wall `2,880`) | Unresolved -> resolved | `U` (`bondRemaining`) -> 10% (`floor(bondRemaining/10)`) sweeper `C` + 40% (`floor(4*bondRemaining/10)`) `B` + 50% (remainder) `CONSTITUTIONAL_BURN_SINK` `C` |
| Expired canary commit (`uncongestedElapsed > 1,440` within `cohortEpoch`; hard wall `2,880`) | Unresolved -> resolved | `U` (`bondRemaining`) -> 10% (`floor(bondRemaining/10)`) sweeper `C` + 90% (remainder) `CONSTITUTIONAL_BURN_SINK` `C` |
| Mature award / locked refund | Escrow -> released | `E` -> stored beneficiary `C` (or `CONSTITUTIONAL_BURN_SINK` `C` for veto) |
| Expired vault withdrawal | ACTIVE -> WITHDRAWN, no live slots | `B` -> creator `C` |
| Proposal (`SIGNATURE` only under `ParamsV1`) | SHADOW/COMBINER -> pending same tier | external -> `D` and `P_bond` |
| 17th `attestVetoPromotion` in epoch | Pending -> cancelled same tier | `P_bond` -> `CONSTITUTIONAL_BURN_SINK` `E` until original window end |
| 17th pure advisory `attestQuarantine` (`< 8` broken current-epoch canaries, non-anchor) | Pending -> cancelled; scheme -> `QUARANTINED` | `P_bond` -> proposer `E` until original window end |
| Finalize (`SIGNATURE` only under `ParamsV1`) | SHADOW -> COMBINER; COMBINER -> ACTIVE | `P_bond` -> proposer `C` |
| Readiness grace expiry | Pending -> cancelled same tier | `P_bond` -> proposer `C` |
| Pull payment | Credit -> paid | `C` -> `P` |
| Any rejected call (or non-includable sandbox-budget skip) | Identical pre-state | No transfer, no events or counter changes |

These transitions activate as version 4 (with Draft 5–8 refinements: `VAULT_LOCAL` non-propagation and exclusion from promotion integrals, `MODE_SIG_CANARY_BACKED` canary-backed promotion exposure, deferred `HASH` promotion under `ParamsV1`, registrant-reserved QV slots, anti-sniping deposit eligibility, 48 KiB zero-allocation ABI pre-validation, stateful `attestQuarantine` / `attestVetoPromotion` accumulators supporting any active `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT` `TIER_2_ANCHOR` `effectiveSubRoot`, fixed 24-slot `validatorSetHash`, `GetEpochLastBlockHeight(epoch)` deadline pinning, immutable `SchemeRecord.anchorRoles` per-role surviving anchor floor, `TIER_2_ANCHOR` advisory and `ParamsV1` canary immunity, §5.3 snapshot authentication for `registerDelegateCanaryKey` with `0x0000` excluded from `TIER_2_ACTIVE` quarantine thresholds, per-scheme bounded congestion pause capped at `2 * MAX_REVEAL_BLOCKS = 2,880` blocks with reverted sandbox gas retention and failed-reveal bond slashing/cooldown, proposer deferral cap, and `MAX_ARENA_REGISTRATIONS_PER_EPOCH = 8` with permissionless 50%-burn idle arena ID reclamation). Historical v1/v3 commitments retain their old validation rules and cannot be reinterpreted as v4 canary evidence. New local claims preserve existing v3 transcript encodings. New canary and canonical-preimage domains are explicitly v4. The `0x64000B` `IIP-64` dispatch address applies once `IIP-64` activates; the sandbox remains `0x67000C`.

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
  table semantics. Unprivileged `RV64IM` has an exact 63-mnemonic integer
  instruction whitelist,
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
  safely in digests and `CREATE2` salts (with `(schemeId, codeHash, pubKey)`
  under `"BUNKERNET_PUBKEY_V2"` preventing cross-network governed-ID collisions).
  Storage is backed by a flat content-addressed blob store outside the 32-byte
  EVM storage-slot trie so `200` gas/byte matches EVM `CODEDEPOSIT` I/O cost,
  `MAX_PUBKEY_BYTES = 45,056` (44 KiB) ensures single-tx `registerPubKey` fits
  comfortably inside the 48 KiB EVM execution-data limit (covering compressed
  UOV `uov-Ip-pkc` at 43,576 B), and `MAX_PUBKEY_BYTES_PER_BLOCK = 65,536` (64 KiB)
  bounds per-block zero-value `BunkerNet` state growth. Equivalence with
  `0x64000B` keeps a single verification semantics whichever way a key is supplied.

---

## Backwards Compatibility

* **Wire activation (`WIRE_COMPATIBILITY`) and stage independence:** All existing
  `IIP-64` `uint8` algorithm identifiers map numerically unchanged into
  `uint16(schemeId)` (`0x0001..0x00FF`). On `BunkerNet` (`chainid 4691`), the
  full PQAI feature set activates standalone from genesis (`Height >= 1`). On
  IoTeX Mainnet, `BunkerEvolutionHeight` (`0x67000C`, `CipherRegistry` `0x670001`,
  `BountyVaultRegistry` `0x670002`, and `PluggableCipherAccount` direct `0x670001`
  verification) requires only `IIP-60` and `IIP-61` and is **independent of
  `IIP-64` and `IIP-65`** (consuming `IIP-66 §6.1`'s active
  `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT` `effectiveSubRoot` epoch snapshot—initially
  `0x0012`, cutting over to surviving `backupSubRoot` such as `0x0022` upon
  `0x0012` quarantine—if `Height >= QConDualHeight`, or the `0x0000`
  transitional snapshot prior to `QConDualHeight`). Downstream consumer wiring activates at each consumer's own
  fork height (`IIP-64` `0x64000B` / `Type 0x05` two-byte `uint16` `schemeId`
  envelopes at `IIP64ActivationHeight`; `IIP-65 §13.8` registry checks at
  `QSBHarmonizeHeight`). Historical envelopes MUST retain historical decoding;
  clients MUST NOT reinterpret old signed bytes or claim byte compatibility.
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
* The PubKey-ID cache (§3.5) is additive. It introduces four `0x670001`
  selectors and one event backed by a flat content-addressed blob store outside
  the 32-byte EVM slot trie, and it leaves existing selectors, `0x64000B` frames,
  and inline `PluggableCipherAccount` behavior unchanged. `PluggableCipherAccount`
  isolates all account state (`execNonce`, isolated `recoveryNonce`,
  `leafWatermark`, `activeKeyId`, and key bindings) inside its dedicated
  `ERC-7201` namespaced storage root (`iotex.bunkernet.PluggableCipherAccount.v1`)
  so `EIP-7702` EOA delegations never collide at slot `0`. The cache activates
  under the same gate as `CipherRegistry`. A network that has already activated
  `CipherRegistry` without the cache MUST gate these selectors behind a new fork
  height.

### Informative Rollout Notes

*(Non-normative planning guidance; calendar targets do not alter consensus rules,
hardfork gates, or protocol prerequisites in `## Specification`.)*

Under IoTeX's phased PQAI migration planning (`100-Day End-to-End PQAI Sprint`,
targeted across `Dec 2026 – March 2027`):

* **Phase I (Days 1–30 · Dec 2026):** `IIP-65` Stage 1 (`QSBHeight`, standalone Class B `SLH-DSA-SHA2-192s` staking bucket guards) + `IIP-66` Stage A & Stage B hybrid consensus (`QConGuardHeight` / `QConDualHeight` dual `ECDSA ∧ XMSS` Roll-DPoS endorsements, hourly `SLH-DSA` epoch checkpoints, and `/iotex-pqtls/1.0.0` P2P hardening on Mainnet).
* **Phase II (Days 31–55 · Jan 2027):** `BunkerNet` Parallel Network Launch (`IIP-67`, `chainid 4691`, running continuously alongside Mainnet as a permanent zero-value adversarial proving ground) + Mainnet `CipherRegistry` (`0x670001`), `BountyVaultRegistry` (`0x670002`), and `RV64IM` sandbox (`0x67000C`) activation at `BunkerEvolutionHeight`.
* **Phase III (Days 56–80 · Feb 2027):** Bunker Mode rollout + `IIP-68` `BountyGuard` staking-bucket bounties on Mainnet, anchoring real-value `IOTX` economic resilience against live `CipherRegistry` tiers.
* **Phase IV (Days 81–100 · By March 2027):** `IIP-64` PQAI Accounts (`IIP64ActivationHeight`: `0x64000B` modular verifier, `PQKeyRegistry` `0x640001`, `Type 0x05`, `EIP-7702` key guard, relayer-sponsored gasless ZK cold-wallet rescue `registerWithProof`) + `IIP-65` Stage 2 (`QSBHarmonizeHeight`: `BucketGuardV2`, `recoveryCommit`, Class A Co-Custody Vaults, and live `CipherRegistry` harmonization) — End-to-End Mainnet Activation.
* **Post-Sprint:** `IIP-66` Stage C (`QConPureHeight`) pure-hash consensus cutover on Mainnet once committee readiness and backup-anchor (`0x0022` / `0x0032`) registration thresholds are satisfied.

Any phase whose normative prerequisites or conformance gates remain incomplete
MUST defer activation rather than weakening security invariants.

---

## Test Cases

Implementations MUST pass these normative conformance cases before activation:

1. `RV64IM` sandbox & block-budget reservation (§3.2): `DIV`/`DIVU` by zero return
   all ones; `REM`/`REMU` by zero return the dividend; signed `INT64_MIN / -1`
   yields `INT64_MIN` and remainder zero. Include positive/negative ordinary
   division, all `W` forms, and sign extension. Compare ARM64/AMD64 output,
   errors, and gas on actual engines, including native paths. Verify entry
   register `a1 == inputLength` (`32 + pubKeyLength + msgLength + auxLength`),
   and verify immediate trap on every encoding outside the 63-mnemonic whitelist—including
   `MISC-MEM` (`0x0F`: `FENCE`, `FENCE.I`, `PAUSE`), `EBREAK`, all non-`NOP`
   architectural `HINT`s (`rd == x0` on `LUI`/`AUIPC`/`OP-IMM`/`OP-IMM-32`/`OP`/`OP-32`),
   reserved shifts (`shamt[5] == 1` on `*W` shifts; invalid `instr[31:26]` on
   64-bit shifts), compressed 16-bit instructions, unaligned accesses, guard/upper-bound
   accesses, code/input writes, execution from data, and `a0 > 1` on `ECALL`.
   Verify `HASH` exit requires `a0 == 1` (`a0 == 0` is clean input rejection and
   never accepted as a hash digest). No memory is retained between invocations.
   Charge setup and attempted traps exactly, test exact gas limit and one less,
   and verify `MAX_SANDBOX_GAS_PER_BLOCK == 4 * MAX_VERIFY_GAS_*`, dedicated
   `RESERVED_BREAK_SANDBOX_GAS == 1 * MAX_VERIFY_GAS_*` admitting `revealBreak` /
   `revealCanaryBreak` / `proveHashCollision` even when ordinary calls saturate
   the `3 * MAX_VERIFY_GAS_*` general pool, non-includable block rejection (zero
   sender gas charge) when sandbox budget cannot be reserved, proposer deferral
   attempt cap (`MAX_SANDBOX_DEFER_ATTEMPTS_PER_BLOCK = 16`, max `1` skip per tx
   per block), retention of sandbox gas consumed by a **reverted** call against
   the block sandbox budget, and **per-scheme** `schemeCongestedBlocks[schemeId]`
   increment strictly for schemes that executed break-evidence invocations in a
   block whose remaining break-eligible budget finishes below `MAX_VERIFY_GAS_*`.
2. Registration & creation (§3.1–§3.3, §4.2): reject `RV64IM` `SIGNATURE`
   registration when `64 + pubKeyMaxBytes + sigMaxBytes > 12,288` (and `HASH`
   registration with nonzero key/sig bounds or nonzero `flags`). On `BunkerNet`,
   verify `registerArenaScheme` enforces `msg.value == ARENA_REGISTRATION_BOND`,
   per-address `24`-block cooldown, `<= 2` arena registrations per block (3rd
   in one block reverts), and `<= 8` arena registrations per epoch (9th in one
   epoch reverts). Verify `withdrawArenaRegistrationBond` refunds 100% and
   retains the ID permanently at `block.number >= registeredBlock +
   MIN_LOCK_BLOCKS` when `qualifiedVaultCount[schemeId] > 0`, whereas with zero
   qualified vaults (and zero active vaults/proposals/pubkeys) permissionless
   `reclaimIdleArenaScheme(schemeId)` returns `schemeId` to the arena free pool,
   burns 50% of `ARENA_REGISTRATION_BOND` to `CONSTITUTIONAL_BURN_SINK`, credits
   10% to the caller and 40% to `registrant` (and voluntary idle surrender via
   `withdrawArenaRegistrationBond` burns 50% and refunds 50%).
   Verify `enactGovernedScheme` reverts for every `targetTier != TIER_0_SHADOW`
   and sets `anchorRoles == 0`. Constant-0 and constant-1 verifiers fail creation;
   a negative-test trap fails; constant hashes fail; two hash rejections (`a0 == 0`)
   or traps cannot prove a collision. Reject empty vectors, wrong kind, inadequate
   principal/lock, malformed framing, and quarantine. Allow collision self-test
   inputs up to 4128 bytes, claim inputs only up to 4096.
3. Anchors (§4.2): age 1 and 256 pass the lookup predicate; age 0 and 257 fail.
   Registration delay 24 is inclusive. Reject zero blockhash, a different anchor
   from `R + 24`, reused reservation, or an anchor above finalized height.
   Reorganizing the canonical chain rolls back all derived state; reexecution
   uses its new hash. Test same elected proposer over repeated reservations
   without claiming unbiased entropy. For 24 independent 8-bit target trials,
   success is `1 - (255/256)^24`, not `1/256`; byte modulo 24 is biased.
4. Commit, congestion-paused reveal clock, and accounting (§4.3, §5.4): exact
   bonds for `k = 0..15` are 100 through 25,600 IOTX, totaling 149,600 IOTX.
   Reject slot 17, duplicate live owner, and wrong bond. Prune expired slots
   before admission; do not evict unexpired slots. An earlier spam commit cannot
   block a mature valid reveal. Reject incorrect sender, salt, payload, chain,
   contract, scheme, mode, or vault binding. Pre-verifier commitment/window/cooldown
   failures revert without debiting sandbox gas; a post-commitment verifier
   rejection or trap executes the non-reverting failed-reveal penalty (slashing
   `floor(bondPaid / 10)` to `CONSTITUTIONAL_BURN_SINK`, enforcing
   `FAILED_REVEAL_COOLDOWN = 12` blocks, closing the slot if `bondRemaining == 0`,
   and keeping consumed sandbox gas debited). With zero congested blocks for
   `schemeId`, reveal at `H + 24` and `H + 1440` is valid while `H + 23` and
   `H + 1441` fail; when `c` blocks after `H` increment
   `schemeCongestedBlocks[schemeId]`, reveal remains valid through `H + 1440 +
   min(c, 1440)` and sweep reverts until `uncongestedElapsed == 1441`, while
   unrelated schemes' `schemeCongestedBlocks` remain unaffected and **every
   commit expires unconditionally by `H + 2,880` (`2 * MAX_REVEAL_BLOCKS`)**
   even if `c > 1440` so `withdrawExpiredVault` can never be wedged. Sweep
   succeeds once with exact `bondRemaining` anti-Sybil split: `floor(bondRemaining/10)`
   (10%) to the sweeper, `floor(4*bondRemaining/10)` (40%) to `bountyBalance`, and
   `bondRemaining - sweeper - bountyShare` (50%) irrecoverably to
   `CONSTITUTIONAL_BURN_SINK` (`0x000000000000000000000000000000000000dEaD`);
   canary expiry within `cohortEpoch` credits `floor(bondRemaining/10)` to the sweeper
   and 90% remainder to `CONSTITUTIONAL_BURN_SINK` (while cohort-rollover
   unrevealed pre-expiry canary bonds refund cleanly to the committer); 17th
   `attestVetoPromotion` burns 100% of `PROMOTION_BOND` to
   `CONSTITUTIONAL_BURN_SINK`. Creator and creator-controlled winners receive
   only bond refunds before `lockUntilBlock`; `releaseAward` at or after
   `lockUntilBlock` succeeds once. Assert `D = B + E + U + P_bond + A_bond + C + P`.
5. Expiry, promotion exposure filter, canary expiry, and griefing isolation
   (§4.3.1, §5.4): reject commits at lock height, preserve prior commits'
   bounded uncongested reveal windows after lock (capped at `lockUntilBlock +
   2,880`), and block withdrawal for any live
   commit. Dust adds no time; union overlapping qualified intervals once; stop at
   lock, withdrawal, quarantine, or break. Verify that `VAULT_LOCAL` vaults
   (`MODE_SIG_EUF_CMA` and `MODE_HASH_SECOND_PREIMAGE`) contribute **zero**
   `schemeSurvivedBountyBlocks` or promotion `I_s(H)` integral, and that a
   third-party `VAULT_LOCAL` self-break settles only that vault without setting
   `schemeBroken` or cancelling `proposePromotion`. Verify that only
   `MODE_SIG_CANARY_BACKED` (while current-epoch unbroken canaries `>= 17`) and
   `SCHEME_WIDE` hash vaults (`MODE_HASH_COLLISION`, `MODE_CANONICAL_PREIMAGE`)
   accrue promotion exposure, and that `proposePromotion` / `finalizePromotion` /
   `enactOptimisticPromotion` revert for `kind == HASH` under `ParamsV1`. Verify
   delegate canary hardening: `registerDelegateCanaryKey` reverts unconditionally
   for `TIER_2_ANCHOR` under `ParamsV1`, MUST be authenticated under the exact
   §5.3 epoch snapshot key/profile over `D_canaryReg`, and records `authAlgId`;
   canaries registered under `0x0000` classical authority MUST NOT count toward
   the `17`-canary or `8 + 17` thresholds for `TIER_2_ACTIVE` quarantine;
   past-epoch (`cohortEpoch < currentEpoch`) canary keys are expired and
   rejected; `8..16` broken current-epoch canaries alone do NOT quarantine
   `TIER_2_ACTIVE` or set `schemeBroken`; **`17` eligible broken current-epoch
   canaries** (or **`>= 8` eligible broken current-epoch canaries + same-epoch
   `17`-signer Stage B+ `attestQuarantine` quorum**) set `schemeBroken = true`,
   award pending `PROMOTION_BOND`, and quarantine the non-anchor scheme. Verify
   `REGISTRANT_RESERVED_QV_SLOTS = 32` (`96` third-party cap out of `128`) and
   anti-sniping deposit eligibility (`depositBlock < winningCommitBlock`).
6. Stateful `attestQuarantine`, `attestVetoPromotion`, `quarantineEpoch`,
   24-slot `validatorSetHash`, and immutable `anchorRoles` (§5.2, §5.3): verify
   `validatorSetHash` always hashes all **24 fixed slots** (`slot = 0..23`) in
   consensus order with inactive slots encoded as `0^20 / 0 / 0^32` and
   `activeCount` equal to the non-zero slot count (`17 <= activeCount <= 24`),
   and that `deadlineBlock` uses `GetEpochLastBlockHeight(epoch)` across
   sub-epoch regimes. Verify Stage B+ snapshots accept any active
   `TIER_2_ANCHOR` with `(anchorRoles & ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT) != 0`
   (`0x02`) matching each slot's `effectiveSubRoot` / `quarantineAuthAlgId[slot]`
   so `attestQuarantine` and `attestVetoPromotion` continue operating seamlessly
   on surviving `backupSubRoot` (`0x0022`) keys after a `0x0012` quarantine.
   Verify single-signature `attestQuarantine` (~16.2 KB per `SLH-DSA` tx,
   `< 48 KiB`): 16 distinct valid slot attestations emit `QuarantineAttested`
   without changing tier; the 17th unique valid active-slot attestation in the
   same epoch transitions to `TIER_3_QUARANTINED` and sets immutable
   `quarantineEpoch(schemeId) == currentEpoch` (`0` prior to quarantine).
   Duplicate slot bits, inactive slots, `slot >= 24`, wrong nonce, or cross-epoch
   attestations fail (partial `< 17` bitmaps expire at epoch end). Verify
   **`attestQuarantine` and `registerDelegateCanaryKey` revert unconditionally
   for `TIER_2_ANCHOR`** under `ParamsV1` (anchors are quarantined only by hard
   fork under `ParamsV1`), and **`attestQuarantine` reverts unconditionally
   under `0x0000` classical transitional authority for both `TIER_2_ACTIVE` and
   `TIER_2_ANCHOR`**. Verify the same 17-slot per-epoch accumulator rules for
   `attestVetoPromotion` before `windowEndBlock`. Enforce the **per-role
   surviving `TIER_2_ANCHOR` floor** using immutable `SchemeRecord.anchorRoles`
   (`CONSENSUS_VOTE = 0x01`, `SUBROOT_AND_CHECKPOINT = 0x02`, `COLD_ROOT = 0x04`,
   with zero `metadataURI` parsing) for hard-fork and future `ParamsVn` anchor
   evidence transitions. Verify §5.2 consumer alignment (`IIP-65` `ACTIVE`/
   `COMBINER` and `IIP-66` `COMBINER` rejected under `ParamsV1`; `IIP-65`
   quarantined guard recovery requires a valid `pk2` signature matching
   pre-committed `recoveryCommit`, never bare live `isPQOnly(owner)` or bare
   classical ECDSA).
7. Encoding, precompile sunset, and `PluggableCipherAccount` (§3.4, §4.1): reject
   integer overflow before truncation. The EVM/native chain IDs and `uint16
   schemeId` vectors in §4.1 MUST match byte-for-byte. Verify zero-allocation
   pre-decode canonical ABI validation rejects payloads exceeding the 48 KiB
   (`49,152`-byte) single-tx execution-data limit, non-canonical offsets,
   overlapping tails, non-zero static high bytes, and non-zero trailing padding
   before hashing or VM admission; distinguish Keccak-256 from SHA3-256. The
   historical v1 EUFCMA vector for `chain=4691, vault=1,
   claimant=0x0000000000000000000000000000000000000001` remains
   `5e633711f5044793fa02dbf38555f1b72bf46a022d1cda0f9ac98f66b4dd778c`; v3 MUST
   produce a different digest and MUST NOT accept a v1 commitment. On `BunkerNet`
   (`4691`, `Height >= 1`), verify disabled pairing and polynomial-commitment
   precompiles (`0x06..0x08` BN254, `0x0a` KZG + `0x03` EIP-4844 blobs,
   `0x0b..0x11` BLS12-381) and `/iotex-pqtls/1.0.0` (`X25519MLKEM768` +
   `EXPORTER-iotex-p2p-pq-v1` initiator-first auth). For `PluggableCipherAccount`
   (§3.4), verify `ERC-7201` namespaced storage (slot `0` untouched under
   `EIP-7702`), §3.4(2) `SHA-256` digests, strict isolation of `recoveryNonce`
   from `execNonce`, rejection of `TIER_0_SHADOW` / `TIER_1_COMBINER` on
   `chainid != 4691`, mandatory non-OTS `TIER_2_ANCHOR` recovery key whenever the
   active scheme is not `TIER_2_ANCHOR`, `FLAG_OTS` single-use key burn / atomic
   rotation, `FLAG_BOUNDED_LEAF` monotonic `leafWatermark` progression, and
   `ERC-1271` returning `0xffffffff` for any scheme with `(flags & 0x03) != 0`.
8. PubKey-ID cache (§3.5): `keyId` equals
   `keccak256("BUNKERNET_PUBKEY_V2" || uint16_be(schemeId) || bytes32(codeHash) || pubKey)`
   and changes with any key byte, `schemeId`, or `codeHash` (preventing
   cross-network governed-ID collisions). Register a compressed UOV
   (`uov-Ip-pkc`, `43,576`-byte) key in a single standard transaction (`43,676` B
   calldata `< 49,152` B 48 KiB execution-data cap; `9,464,144` registry gas in
   the flat content-addressed blob store outside the 32-byte EVM slot trie). The
   required gas MUST equal `G_CALL + 20,000 + 200 * len(pubKey)`, and the stored
   bytes and metadata MUST round-trip. Re-registration by another caller returns
   the same `keyId` with no state change, no per-block byte debit, no event, and
   `G_CALL + 2,100` gas. Accept exactly `MAX_PUBKEY_BYTES` (`45,056` B = 44 KiB)
   and reject `MAX_PUBKEY_BYTES + 1` (`45,057` B), a second fresh registration in
   the same block that would exceed `MAX_PUBKEY_BYTES_PER_BLOCK` (`65,536` B =
   64 KiB), an empty key, any scheme with `FLAG_OTS` or `FLAG_BOUNDED_LEAF` set,
   an unknown, reserved (`0x0000`), `HASH`, or `QUARANTINED` scheme (and on
   `chainid != 4691`, any `SHADOW` or `COMBINER` scheme), an out-of-bounds
   length, nonzero value, and `STATICCALL`, all without writing state. For both a
   native and an `RV64IM` stateless scheme, `verifyByKeyId` returns `true` for a
   valid signature (matching `0x64000B`), returns `false` for a modified
   signature or digest, and reverts for an unknown `keyId`, a `SHADOW`/`COMBINER`
   bound scheme on `chainid != 4691`, a quarantined or stateful-flagged bound
   scheme, an out-of-bounds/empty signature, or `gasLimit == requiredGas - 1`,
   debiting the general block sandbox pool once across estimation and execution.
   For `PluggableCipherAccount` (§3.5.5), cover `createAccountWithKeyId` address
   parity with `computeAddressWithKeyId`, rejection of an unregistered or
   `FLAG_OTS`/`FLAG_BOUNDED_LEAF` `keyId`, rejection of `SHADOW`/`COMBINER`
   `keyId` on `chainid != 4691`, mandatory `TIER_2_ANCHOR` recovery key when
   `tier != TIER_2_ANCHOR`, keyId-mode execution and `ERC-1271`, isolated
   `recoveryNonce` on `rotateCipherToKeyId`, and inline `rotateCipher` clearing
   keyId mode.

---

## Security Considerations

* **Sandbox resources & reveal anti-starvation:** Instruction, initialization,
  memory, copy, invocation, and aggregate block bounds (`MAX_SANDBOX_GAS_PER_BLOCK =
  4 * MAX_VERIFY_GAS_*`) are deterministic, with a strict 63-mnemonic `RV64IM`
  opcode whitelist trapping all `FENCE`, `HINT`, and reserved-shift encodings.
  Sandbox gas consumed by a reverted call stays debited from the block sandbox
  budget. Reserving `RESERVED_BREAK_SANDBOX_GAS = MAX_VERIFY_GAS_*` per block
  exclusively for `revealBreak`, `revealCanaryBreak`, and `proveHashCollision`,
  treating unreservable sandbox calls as non-includable (bounded by
  `MAX_SANDBOX_DEFER_ATTEMPTS_PER_BLOCK = 16` skips per block build so proposers
  cannot be DoS'd with free mid-execution retries), scoping congestion pauses
  per scheme (`schemeCongestedBlocks[schemeId]`) with a strict cap of
  `MAX_REVEAL_BLOCKS` (hard wall `2 * MAX_REVEAL_BLOCKS = 2,880` blocks so
  `withdrawExpiredVault` can never be wedged), and rate-limiting failed reveals
  with a `10%` bond slash plus `FAILED_REVEAL_COOLDOWN = 12`-block cooldown
  defeat both reveal-starvation griefing and free reserved-lane spam. Gas alone
  establishes no latency guarantee; activation requires measured
  supported-hardware headroom. An optional native optimization cannot change
  consensus-visible gas.
* **Challenge integrity, arena ID exhaustion, & griefing isolation:** Known-key
  self-claims are valid evidence of a local vault's game predicate, not proof of
  cryptanalysis. Keeping `VAULT_LOCAL` breaks (`MODE_SIG_EUF_CMA`, legacy
  `MODE_HASH_SECOND_PREIMAGE`) strictly isolated to their own vault and
  excluding `VAULT_LOCAL` vaults from promotion integrals defeats both 1-tx
  third-party self-break griefing and creator-selected wash exposure, while
  `MODE_SIG_CANARY_BACKED` ties `SIGNATURE` promotion collateral directly to
  `>= 17` current-epoch delegate canary keys. `ARENA_REGISTRATION_BOND`
  (locked for `MIN_LOCK_BLOCKS`), per-sender `24`-block cooldowns, `<= 2`
  arena registrations per block, `<= 8` arena registrations per epoch, and
  permissionless reclamation of zero-qualified-vault idle arena IDs after
  `MIN_LOCK_BLOCKS` (burning 50% of `ARENA_REGISTRATION_BOND` to
  `CONSTITUTIONAL_BURN_SINK`) prevent rapid exhaustion and zero-cost squatting
  of `0x8000..0xFFFF`.
  `REGISTRANT_RESERVED_QV_SLOTS = 32` prevents third parties from exhausting
  `MAX_ACTIVE_QV_VAULTS = 128` qualified survival capacity. Anti-sniping deposit
  checks (`depositBlock < winningCommitBlock`) prevent reveal-window extraction
  on shared/co-funded vaults, and 48 KiB zero-allocation ABI pre-validation
  blocks malformed calldata before hashing or VM execution. Awards remain locked
  for all identities. Passing finite self-tests does not prove verifier
  soundness.
* **Smart account tier, recovery, `ERC-7201`, and OTS safety:** Accounts binding
  one-time (`FLAG_OTS`) or bounded-leaf (`FLAG_BOUNDED_LEAF`) schemes (`Lamport`,
  `WOTS`, small-tree `XMSS`) MUST reject `keyId` cache mode and `ERC-1271`
  static verification and enforce inline single-use key burn, atomic rotation,
  or monotonic `leafWatermark` progression (§3.4). `ERC-7201` namespaced storage
  prevents `EIP-7702` slot-`0` collisions, `recoveryNonce` isolation prevents a
  compromised active key from front-running recovery rotations, Mainnet tier
  gating rejects `SHADOW`/`COMBINER` solo auth, and mandatory non-OTS
  `TIER_2_ANCHOR` recovery keys ensure post-quarantine recoverability.
* **PubKey-ID cache:** Storing immutable key blobs in a flat content-addressed
  store outside the 32-byte EVM storage-slot trie aligns `G_PUBKEY_STORE_BYTE =
  200` gas/byte with actual disk/state I/O, while `MAX_PUBKEY_BYTES = 45,056`
  (44 KiB) guarantees single-tx reachability inside the 48 KiB EVM execution-data
  limit and `MAX_PUBKEY_BYTES_PER_BLOCK = 65,536` (64 KiB) bounds per-block
  zero-value `BunkerNet` state growth. Binding `(schemeId, codeHash, pubKey)`
  under `"BUNKERNET_PUBKEY_V2"` prevents cross-network governed-ID collisions.
  Entries cannot be revoked, so stateful/OTS schemes are excluded and key/scheme
  compromise is handled by account rotation (§3.5.5) and scheme quarantine.
* **Liveness:** Permissionless bounded cleanup prevents expired slots indefinitely
  blocking withdrawal. The paid 16-slot capacity attack remains possible until
  expiry; FIFO is not used to magnify it. Locked payouts intentionally delay honest
  winners as well as creators. Persist exact `bondPaid` and conserve every deposit.
* **Quarantine & recovery invariants:** `TIER_2_ANCHOR` schemes are strictly
  immune to advisory `attestQuarantine` and excluded from delegate canaries
  under `ParamsV1` (quarantinable only via a client hard fork under `ParamsV1`),
  and `0x0000` classical transitional authority can never quarantine
  `TIER_2_ANCHOR` or `TIER_2_ACTIVE` schemes—neither via `attestQuarantine` nor
  via `0x0000`-authenticated canaries. Stage B+ quarantine/veto/canary
  snapshots accept any active `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT`
  `TIER_2_ANCHOR` matching each slot's `effectiveSubRoot`, ensuring seamless
  continuity on `backupSubRoot` (`0x0022`) after a `0x0012` quarantine.
  Current-epoch-only delegate canary cohorts (authenticated via the exact §5.3
  snapshot key/profile, `17` standalone or `8 + 17`-signer quorum, expiring at
  cohort end), stateful per-epoch `attestQuarantine` /
  `attestVetoPromotion` accumulators pinned to `GetEpochLastBlockHeight(epoch)`,
  fixed 24-slot `validatorSetHash`, immutable `SchemeRecord.anchorRoles`
  per-role survival checks, and `quarantineEpoch` preserve cross-IIP registry
  invariants across `IIP-64`, `IIP-65`, and `IIP-66`.

## Changelog

* **Draft 8 (2026-12-11):** Final pre-activation hardening across §§1, 3–5, and
  Informative Rollout Notes: (1) update the §5.2 `IIP-65` row to require a valid
  `pk2` signature matching pre-committed `recoveryCommit` for quarantined guard
  recovery (never bare live `isPQOnly(owner)` or bare classical ECDSA; otherwise
  the bucket stays frozen); (2) bound and scope the congestion-paused reveal
  clock per scheme (`schemeCongestedBlocks[schemeId]`) with congestion pause
  strictly capped at `min(congested, MAX_REVEAL_BLOCKS)` (absolute hard wall
  `2 * MAX_REVEAL_BLOCKS = 2,880` blocks so `withdrawExpiredVault` can never be
  wedged), retain sandbox gas consumed by reverted calls against the block
  sandbox budget, rate-limit failed post-commitment reveals with a `10%`
  `bondPaid` burn to `CONSTITUTIONAL_BURN_SINK` plus `FAILED_REVEAL_COOLDOWN =
  12` blocks, and add a proposer/mempool deferral attempt cap
  (`MAX_SANDBOX_DEFER_ATTEMPTS_PER_BLOCK = 16`) for sandbox-budget-exceeding
  transactions; (3) update §5.3(3) Stage B+ snapshots to accept any active
  `TIER_2_ANCHOR` with `(anchorRoles & ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT) != 0`
  (`0x02`) matching each slot's `effectiveSubRoot` / `quarantineAuthAlgId[slot]`
  so `attestQuarantine`, `attestVetoPromotion`, and `registerDelegateCanaryKey`
  continue working seamlessly on `backupSubRoot` (`0x0022`) after a `0x0012`
  quarantine; (4) clarify in §§5.3(4) and 5.4 that delegate canaries do NOT
  apply to `TIER_2_ANCHOR` under `ParamsV1` (anchors are quarantined only by
  hard fork under `ParamsV1`), normatively require `registerDelegateCanaryKey`
  to authenticate via the exact §5.3 snapshot key/profile over `D_canaryReg`,
  and forbid `0x0000`-authenticated canaries from counting toward the `17` or
  `8 + 17` thresholds for `TIER_2_ACTIVE` quarantine; (5) add
  `MAX_ARENA_REGISTRATIONS_PER_EPOCH = 8` alongside the 2/block burst cap and
  permissionless `reclaimIdleArenaScheme(uint16)` (returning idle
  zero-qualified-vault Arena IDs after `MIN_LOCK_BLOCKS` to the free pool with
  50% of `ARENA_REGISTRATION_BOND` burned to `CONSTITUTIONAL_BURN_SINK`); and
  (6) align Informative Rollout Notes with the 4-phase sprint order + Post-Sprint
  Stage C cutover, replace `epochEndBlock(epoch)` with
  `GetEpochLastBlockHeight(epoch)`, and align the §1 Motivation `HAWK` reference
  with `IIP-64 §1.5`.

* **Draft 7 (2026-12-11):** Security and cross-IIP audit hardening across §§1,
  3–5: (1) protect `TIER_2_ANCHOR` schemes unconditionally from advisory
  quarantine (only `SCHEME_WIDE` cryptographic break evidence or a hard fork may
  quarantine an anchor) and forbid `0x0000` classical transitional authority from
  quarantining `TIER_2_ANCHOR` or `TIER_2_ACTIVE` schemes; (2) replace single-tx
  17-signature quarantine/veto arrays (> 48 KiB with `SLH-DSA-SHA2-192s`) with
  stateful per-epoch single-delegate accumulators (`attestQuarantine` and
  `attestVetoPromotion`), align `validatorSetHash` to always hash all 24 fixed
  slots (`0^20 / 0 / 0^32` for inactive slots), expose `quarantineEpoch(uint16)`
  on `CipherRegistry` for `IIP-65 §13.2`, replace `metadataURI` string parsing
  with immutable `uint8 SchemeRecord.anchorRoles`, and confine
  `enactGovernedScheme` strictly to `TIER_0_SHADOW` (with `TIER_2_ANCHOR`
  restricted to hard-fork `ParamsVn`); (3) raise `MAX_SANDBOX_GAS_PER_BLOCK` to
  `4 * MAX_VERIFY_GAS_*`, reserve a dedicated `RESERVED_BREAK_SANDBOX_GAS` lane
  for `revealBreak` / `revealCanaryBreak` / `proveHashCollision`, make
  unreservable sandbox transactions non-includable, and pause `MAX_REVEAL_BLOCKS`
  during `sandboxCongestedBlocks`; (4) specify a flat content-addressed blob
  store outside the 32-byte EVM slot trie for §3.5 `registerPubKey`, bind
  `(schemeId, codeHash, pubKey)` under `"BUNKERNET_PUBKEY_V2"`, set
  `MAX_PUBKEY_BYTES = 45,056` (44 KiB, fitting single-tx 48 KiB calldata
  including compressed UOV `uov-Ip-pkc`) and `MAX_PUBKEY_BYTES_PER_BLOCK =
  65,536`, and protect `0x8000..0xFFFF` arena IDs with `ARENA_REGISTRATION_BOND`,
  per-address 24-block cooldowns, and `<= 2` registrations/block; (5) add
  immutable `SchemeRecord.flags` (`FLAG_OTS`, `FLAG_BOUNDED_LEAF`) excluding
  stateful/OTS schemes from `keyId` cache and `ERC-1271`, add `ERC-7201`
  namespaced storage, isolated `recoveryNonce`, canonical §3.4 `SHA-256` digests,
  Mainnet tier enforcement, and mandatory `TIER_2_ANCHOR` recovery keys to
  `PluggableCipherAccount` (with a §5.2 tier-matrix row and `ParamsV1` alignment
  for `IIP-65` / `IIP-66`); (6) pin `RV64IM` `a1 = inputLength`, the exhaustive
  63-mnemonic whitelist, `HASH` `a0 == 1` exit semantics, and `<= 12,288`-byte
  registration frame bounds; (7) restrict delegate canaries strictly to
  current-epoch cohorts expiring at cohort end with `17` standalone (or `8 + 17`
  quorum) quarantine thresholds, count only `SCHEME_WIDE` and
  `MODE_SIG_CANARY_BACKED` vaults toward promotion integrals while deferring
  `HASH`-kind promotion under `ParamsV1`, and replace circular header `Requires`
  with explicit `Stage-Prerequisites`.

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
  the `iotex-core` reference engine and align with `IIP-66` Draft 4:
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
  replacements, and align §5.3 with `IIP-66 §1` degraded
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
