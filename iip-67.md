```
IIP: 67
Title: BunkerNet — Experimental Post-Quantum & Post-AI Hub, Pluggable Cipher Sandbox, and Consensus Subnets
Author: Raullen Chai (@raullenchai)
Discussions-to: https://github.com/iotexproject/iips/pull/95
Status: Draft
Type: Standards Track
Category: Core
Created: 2026-12-04
Revised: 2026-12-24 (Draft 10)
Requires: 60, 61
Related: 63, 64, 65, 66
Deployment-Scope: Standalone experimental PQAI Hub testnet and pluggable consensus subnets (BunkerNet Hub: EVM ChainID 4691 / Native ChainID 3, Height >= 1; Subnets: EVM ChainID >= 4692). No Mainnet VM activation, no Mainnet economic promotion league, and no Mainnet runtime dependency.
```

## Simple Summary

This proposal specifies **BunkerNet**, IoTeX's permanent, zero-value **radical experimental Post-Quantum & Post-AI (PQAI) Hub testnet** (`chainId 4691` / native `3`) and its **Pluggable PQ Consensus Subnets** architecture, operating inside IoTeX's three-network model ([IIP-63](./iip-63.md)):

* **IoTeX Mainnet (`4689` / `1`)** is the conservative production Layer-1.
* **IoTeX Testnet (`4690` / `2`, Canary)** mirrors Mainnet to **canary new features and release code** before production upgrades.
* **BunkerNet (`4691` / `3`)** is a **bold, clean-slate R&D Hub & Subnet network**—not a competing Layer-1 or token launch—built for aggressive experimentation and open community participation by **cryptography researchers, protocol engineers, and red-teamers** with zero risk to Mainnet.

Specifically:
1. **What runs on `BunkerNet` Hub?** A deterministic `RV64IM` verifier sandbox (`0x67000C`), `CipherRegistry` (`0x670001`), a `PubKey-ID` cache, Hegotá-aligned cross-cipher smart accounts (`Type 0x06 FrameTx` + `0xef0101` via `BunkerNetProofVerifierAdapter` and `BunkerNetPQAccount`, plus an optional stateless `PluggableCipherAccount` profile), open cryptanalytic research bounties (`BountyVaultRegistry` `0x670002`), and a **Pluggable PQ Consensus Subnet Hub** (`LightClientRegistry` + `SubnetEscrowRouter`) alongside genesis `IIP-64`, `IIP-65` (Asset Shelter), and `IIP-66`.
2. **How do researchers test custom consensus signature schemes?** Instead of forcing all 24 Hub delegates to run conflicting experimental consensus code, researchers plug independent **PQ Consensus Subnets** into BunkerNet Hub using a 4-function SDK (`KeyGen`, `SignVote`, `AggregateQC`, `VerifyQC`) hosted in an isolated Unix-domain-socket sidecar, upload a deterministic `RV64IM` `VerifyQC` verifier to `LightClientRegistry` (`0x9001+`), earn live on-chain scorecard telemetry, expose 1-tx conflicting-header Fraud Proofs with red-team bounties, and route cross-subnet / cross-cipher transfers through Hub's zero-inflation **Escrow Firewall** (`totalOut(subnet) <= totalEscrowed(subnet)`).
3. **What does approval authorize?** Operating `BunkerNet` Hub and experimental subnets as an open R&D arena where radical designs may succeed or fail and be discarded without disrupting Mainnet or Canary Testnet.
4. **How does proven tech reach Mainnet?** **Never automatically.** Mainnet deploys no `RV64IM` VM, no `BunkerNet` precompiles (`0x670001`/`0x670002`/`0x67000C`), and no automatic economic league under this IIP. Proven technologies graduate via independent audit, Canary Testnet (`4690`) release soaking, and a Mainnet governance hard fork assigning a governed ID; `0x8000..0xFFFF` arena IDs and `0x9001+` subnet IDs are never valid or imported on Mainnet.

## Abstract

`IIP-64`, `IIP-65`, and `IIP-66` transition IoTeX accounts, Asset Shelter staking, and Roll-DPoS consensus onto NIST-standardized post-quantum primitives (`SLH-DSA`, `XMSS`, `ML-DSA`). Because AI-accelerated cryptanalysis can weaken newer algebraic schemes faster than multi-year hard-fork cycles—and because testing diverse candidate consensus signature schemes requires independent validator committees—IoTeX separates conservative Mainnet upgrades from continuous experimental testing (`IIP-63`).

`IIP-67` specifies **`BunkerNet`** (`4691` / `3`) across five components:

* **Experimental Network Profile & Mainnet Graduation Gate (§2):** Domain-separated zero-value testnet running Hegotá-aligned `IIP-64`, `IIP-65`, and `IIP-66` from genesis with pairing/KZG precompiles disabled (`BN254` `0x06..0x08`, `KZG` `0x0a` + `EIP-4844` `0x03`, `BLS12-381` `0x0b..0x11`). Distinguishes shipped `go-libp2p v0.52` hybrid PQ TLS (`X25519MLKEM768` + opt-in `DisableNoise`) from experimental `BunkerNet` P2P authentication trials, and defines non-automatic Mainnet graduation gates.
* **`RV64IM` Sandbox, `CipherRegistry`, Cross-Cipher Accounts, and `PubKey-ID` Cache (§3):** Shares `IIP-64`'s unified `uint16` namespace, runs permissionless arena modules (`0x8000..0xFFFF`, `<= 40 KiB`) in a 63-mnemonic metered sandbox (`0x67000C`), supports seamless cross-cipher transfers across `0x8000..0xFFFF` RV64IM, `0x0001..0x7FFF` NIST, and classical ECDSA accounts via Hegotá `Type 0x06 FrameTx` + `0xef0101` (`BunkerNetProofVerifierAdapter` / `BunkerNetPQAccount`) plus an optional stateless `PluggableCipherAccount` profile, and provides a flat-blob `PubKey-ID` cache (`<= 44 KiB` keys).
* **Open Cryptanalytic Research Bounties (§4):** Defines `BountyVaultRegistry` (`0x670002`) with four accurately scoped, multi-month challenge games decoupled from 1-hour epochs, anchored creation sanity checks, and top-level commit–reveal settlement.
* **`BunkerNet` Lifecycle & Quarantine (§5):** Quarantines non-anchor experimental schemes via `SCHEME_WIDE` hash breaks or stateful `17/24` `attestQuarantine` over immutable epoch-start snapshots while keeping core hash anchors strictly hard-fork-only.
* **BunkerNet Hub & Pluggable PQ Consensus Subnets (§6):** Defines a star-topology light-client and asset-routing hub (`LightClientRegistry`, `SubnetEscrowRouter`, `SubnetInboxOutbox`), a 4-function Subnet SDK + isolated Unix-domain-socket JSON-RPC sidecar (`bunkernet-cli`), live on-chain scorecard telemetry, 1-tx equivocation Fraud Proof quarantine, and a strict zero-inflation Escrow Firewall (`totalOut(subnet) <= totalEscrowed(subnet)`).

## Motivation

### 1. Separating Experimental Velocity from Mainnet Safety

Production Layer-1 infrastructure must remain conservative, audited, and predictable. At the same time, post-quantum cryptography is evolving rapidly: newer lattice, multivariate, and code-based schemes offer compelling bandwidth and performance tradeoffs, yet cannot safely enter Mainnet consensus or custody without years of open cryptanalytic scrutiny.

`BunkerNet` resolves this tension by separating **release canarying** from **frontier R&D** (`IIP-63`). Whereas **IoTeX Testnet (`4690`)** exists to canary production release code and upgrade drills safely before Mainnet (`4689`), **`BunkerNet` (`4691`)** is an open, radical R&D testnet inviting broad community participation:

* **Cryptography researchers and cipher authors** can deploy candidate `RV64IM` verifiers permissionlessly on zero-value `BunkerNet` and host verifiable on-chain cryptanalytic challenges—with zero risk to Mainnet consensus, state, or user funds.
* **Protocol engineers, wallet builders, and red-teamers** can stress-test aggressive PQAI designs, benchmark real network throughput, and verify break witnesses deterministically on-chain with commit–reveal front-running protection (against which off-chain research grants or external escrows may settle if desired).
* **IoTeX Mainnet** remains conservative and free of unproven VM complexity or automatic admission mechanisms, absorbing only audited, Canary-rehearsed winners through explicit Mainnet governance upgrades.

### 2. Bounded Claims and Honest Cryptography

On-chain bounties provide transparent, reproducible mathematical verification of break witnesses, not formal proofs of security. Passing finite creation self-tests does not certify that an arbitrary `RV64IM` verifier is benign, and surviving zero-value test bounties is an experimental telemetry metric—never a substitute for formal cryptanalysis, published reproducible source artifacts, and independent security audits.

---

## Specification

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119.

### 1. Parameters and Constants

`BunkerNet` operates on IoTeX's post-Wake **`2.5-second`** nominal block time (`1,440` blocks/epoch = 1 hour, `34,560` blocks/day, `483,840` blocks = 14 days, `1,036,800` blocks = 30 days). All consensus-critical timing rules are expressed strictly in **block heights** or **epoch numbers** (resolved via `iotex-core` `rolldpos` `GetEpochLastBlockHeight(epoch)`); implementations MUST NOT depend on host wall-clock time (`time.Now()`).

| Parameter | Value | Description |
| :--- | :--- | :--- |
| `BUNKERNET_EVM_CHAIN_ID` | `4691` (`0x1253`) | `BunkerNet` EVM chain ID (Mainnet = `4689`, Canary Testnet = `4690`) |
| `BUNKERNET_NATIVE_CHAIN_ID` | `3` | `BunkerNet` native `BlockchainCtx.ChainID` (Mainnet = `1`, Canary Testnet = `2`) |
| `NOMINAL_BLOCK_TIME_SEC` | `2.5` s | Nominal block interval (`1,440` blocks = 1h epoch; `34,560` = 1d; `483,840` = 14d; `1,036,800` = 30d) |
| `CIPHER_REGISTRY_ADDR` | `0x0000000000000000000000000000000000670001` | Protocol-designated `CipherRegistry` singleton address (`BunkerNet`) |
| `BOUNTY_VAULT_ADDR` | `0x0000000000000000000000000000000000670002` | Protocol-designated `BountyVaultRegistry` singleton address (`BunkerNet`) |
| `SANDBOX_PRECOMPILE_ADDR` | `0x000000000000000000000000000000000067000C` | Deterministic `RV64IM` verifier sandbox precompile (`BunkerNet`) |
| `BURN_SINK` | `0x000000000000000000000000000000000000dEaD` | Irrecoverable sink for slashed/expired test bonds and idle arena bond burns |
| `MAX_MODULE_BYTES` | `40,960` (40 KiB) | Maximum single-tx `RV64IM` module bytecode size (fits inside the `49,152`-byte EVM execution-data cap with ABI framing and `metadataURI`) |
| `MAX_SANDBOX_MEM_BYTES` | `4,194,304` (4 MiB) | Maximum zero-initialized linear memory per sandbox invocation |
| `MAX_SANDBOX_INPUT_BYTES` | `12,288` (12 KiB) | Framed input length limit for sandbox ABI v1 (`64 + pubKeyMaxBytes + sigMaxBytes <= 12,288` for `RV64IM` `SIGNATURE`) |
| `G_RV_BASE` | `2,500` gas | Base invocation overhead for `0x67000C` |
| `G_RV_INST` | `1` gas | Per attempted instruction (`2` gas for loads/stores; `8` gas for `DIV`/`REM` families) |
| `G_RV_COPY_WORD` | `1` gas / 32 bytes | Copy code + input frame, rounded up once over combined length |
| `G_RV_MEMORY_WORD` | `1` gas / 32 bytes | Prepaid 4 MiB linear memory initialization (`131,072` gas) before execution |
| `BUNKERNET_BLOCK_GAS_LIMIT` | `200,000,000` gas | `BunkerNet` genesis EVM block gas limit (independent of Mainnet's 25M Wake limit; ensures 100M 4-call vault creation & 50M 2-call collision reveals are block-reachable) |
| `MAX_TX_GAS_BUNKERNET` | `150,000,000` gas | `BunkerNet` genesis single-transaction EVM gas cap (ensures 100M 4-call vault creation & 50M 2-call collision reveals are tx-reachable) |
| `MAX_VERIFY_GAS_BUNKERNET` | `25,000,000` gas | Hard per-invocation sandbox gas cap on `BunkerNet` |
| `MAX_SANDBOX_GAS_PER_BLOCK` | `150,000,000` gas | Aggregate per-block sandbox gas cap (`6 * MAX_VERIFY_GAS_BUNKERNET`) |
| `RESERVED_BREAK_SANDBOX_GAS` | `50,000,000` gas | Dedicated per-block break-evidence lane (`2 * MAX_VERIFY_GAS_BUNKERNET`, admitting a worst-case 2-call hash collision proof; leaves `100,000,000` = `4 * MAX_VERIFY_GAS_BUNKERNET` ordinary pool for 4-call vault creation) |
| `G_SETTLE_RESERVE` | `250,000` gas | Mandatory EVM settlement gas retained by the top-level frame during `revealBreak` and `proveHashCollision` so sandbox OOG cannot trigger a top-level OOG rollback of the failed-reveal slash/cooldown (§4.3) |
| `MAX_SANDBOX_DEFER_ATTEMPTS_PER_BLOCK` | `16` | Maximum deferred sandbox-budget tx skips a block proposer attempts per block build |
| `ARENA_REGISTRATION_BOND` | `10,000` test units (`10^22` Rau) | Rate-limiting deposit locked for `MIN_LOCK_BLOCKS` on `registerArenaScheme` (§3.1) |
| `MAX_ARENA_REGISTRATIONS_PER_BLOCK` | `2` | Per-block burst cap on `registerArenaScheme` |
| `MAX_ARENA_REGISTRATIONS_PER_EPOCH` | `8` | Per-epoch cap on `registerArenaScheme` |
| `ARENA_REGISTRANT_COOLDOWN_BLOCKS` | `24` blocks (~60 s) | Per-address cooldown between `registerArenaScheme` calls |
| `ANCHOR_DELAY_BLOCKS` | `24` blocks (~60 s) | Fixed delay from challenge reservation to finalized anchor height |
| `MIN_BOUNTY_STAKE` | `10,000` test units (`10^22` Rau) | Minimum test-unit principal required to open a `BountyVault` |
| `MIN_LOCK_BLOCKS` | `1,036,800` (~30 days at 2.5 s) | Minimum vault lock and arena-registration bond duration (decoupled from 1-hour epochs) |
| `CLAIM_BOND` | `100` test units (`10^20` Rau) | Base anti-spam commit bond; `commitBreak` requires `CLAIM_BOND * (1 + k)^2` |
| `MAX_ACTIVE_COMMITS_PER_VAULT` | `16` | Maximum concurrent unrevealed commits per vault |
| `MIN_COMMIT_BLOCKS` | `24` blocks (~60 s) | Minimum commit–reveal anti-front-running delay |
| `MAX_REVEAL_BLOCKS` | `1,440` uncongested blocks (~1 h) | Maximum uncongested reveal window; congestion pause capped at `1,440`, giving hard expiry wall `2,880` blocks (~2 h) |
| `FAILED_REVEAL_COOLDOWN` | `12` blocks (~30 s) | Per-commit cooldown (with `10%` `bondPaid` burn to `BURN_SINK`) after a failed top-level reveal |
| `CIRCUIT_BREAKER_QUORUM` | `17` (`floor(2*24/3) + 1`) | Supermajority quorum across `17..24` active epoch delegates for non-anchor `attestQuarantine` |
| `ANCHOR_ROLE_CONSENSUS_VOTE` | `1 << 0` (`0x01`) | Immutable `SchemeRecord.anchorRoles` bit for consensus votes/headers (`0x0030`, `0x0032`) |
| `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT` | `1 << 1` (`0x02`) | Immutable `SchemeRecord.anchorRoles` bit for online sub-root, checkpoints, and Stage B+ quarantine (`0x0012`, `0x0022`) |
| `ANCHOR_ROLE_COLD_ROOT` | `1 << 2` (`0x04`) | Immutable `SchemeRecord.anchorRoles` bit for offline cold-root custody (`0x0012`, `0x0022`) |
| `FLAG_STATEFUL` | `1 << 0` (`0x01`) | Immutable `SchemeRecord.flags` bit marking stateful/OTS schemes (rejected by `PubKey-ID` cache and stateless `PluggableCipherAccount`) |
| `PUBKEY_DOMAIN_TAG` | `"BUNKERNET_PUBKEY_V2"` | ASCII domain separator binding `(schemeId, codeHash, pubKey)` in the `PubKey-ID` cache (§3.5) |
| `MAX_PUBKEY_BYTES` | `45,056` (44 KiB) | Maximum single-tx public key length accepted by `registerPubKey` (admits `43,576`-byte compressed UOV `uov-Ip-pkc`) |
| `MAX_PUBKEY_BYTES_PER_BLOCK` | `65,536` (64 KiB) | Maximum aggregate fresh public-key bytes stored across all `registerPubKey` calls per block |
| `G_PUBKEY_REGISTER_BASE` | `20,000` gas | Fresh-registration metadata charge |
| `G_PUBKEY_STORE_BYTE` | `200` gas / byte | Linear storage charge in the flat content-addressed blob store outside the EVM trie (§3.5.2) |
| `G_PUBKEY_LOAD_BASE` | `2,100` gas | Per-lookup metadata charge |
| `G_PUBKEY_LOAD_WORD` | `100` gas / 32 bytes | Per-word load charge for cached public-key material |
| `FIRST_SUBNET_ID` | `0x9001` (`36,865`) | First permissionless consensus subnet ID allocated by `LightClientRegistry` (§6.2) |
| `SUBNET_MAX_VERIFIER_CODE_BYTES` | `65,536` (64 KiB) | Upper bytecode storage/VM bound in `LightClientRegistry` / `0x67000C.execute` (single-tx registration on `BunkerNet` remains bounded by `MAX_MODULE_BYTES = 40,960` B to fit within the `49,152`-byte external execution-data cap; larger modules require a future chunked-upload extension) |
| `SUBNET_DEFAULT_MAX_VERIFY_GAS` | `20,000,000` gas | Default per-checkpoint `VerifyQC` sandbox gas cap in `LightClientRegistry` (registration MUST enforce `maxVerifyGas <= MAX_VERIFY_GAS_BUNKERNET = 25,000,000`) |
| `SUBNET_MAX_COMMITTEE_SIZE` | `64` | Maximum `thresholdDen` committee slots encoded in the 64-bit signer `bitmap` (§6.2) |
| `SUBNET_QC_FRAME_HEADER_BYTES` | `128` bytes | Fixed canonical header prefix before `qcBytes` in `encodeQCFrame` (`128 + len(qcBytes) <= MAX_SANDBOX_INPUT_BYTES`, giving `len(qcBytes) <= 12,160` B in Raw-Frame mode) |
| `SUBNET_MERKLE_DEPTH` | `32` | Fixed depth of incremental binary Merkle accumulators in `SubnetEscrowRouter` and `SubnetInboxOutbox` (`O(32)` hashes/packet, up to `2^32` packets) |

Protocol precompiles (`CipherRegistry`, `BountyVaultRegistry`), `PluggableCipherAccount`, and SelfTest / Commit / Quarantine transcripts MUST bind `uint64_be(evmChainId)` (`4691` on Hub, or the subnet's assigned EVM chain ID), and `EIP-8141` (`Type 0x06`) transactions MUST encode `chain_id` as the canonical RLP integer `4691`. Hegotá and Subnet Solidity contracts define explicit domain-separation encodings in §3.4.1 (`uint256_be(block.chainid)` via EVM `abi.encodePacked(block.chainid)`), §6.2 (`subnetId` + `committeeRoot`), and §6.3 (per-Hub dedicated `hubAnchorPubKey` + `hubHeaderHash`). Native `iotex-core` `IIP-65` / `IIP-66` protocol envelopes MUST bind `uint32_be(nativeChainId)` (`3`) per their respective specifications.

---

### 2. `BunkerNet` Network Profile and Mainnet Graduation Gate

#### 2.1 Three-Network Role Separation

Per [IIP-63](./iip-63.md), IoTeX maintains three distinct networks:

| Network | EVM / Native ID | Role | Relationship to `IIP-67` |
| :--- | :--- | :--- | :--- |
| **IoTeX Mainnet** | `4689` / `1` | Production Layer-1 | Does **not** deploy `0x67000C`, `CipherRegistry`, `BountyVaultRegistry`, or any automatic promotion league under `IIP-67`. |
| **IoTeX Testnet (Canary)** | `4690` / `2` | Production-mirror release rehearsal | Soaks audited Mainnet release candidates after `BunkerNet` experiments graduate. |
| **BunkerNet** | `4691` / `3` | Experimental PQAI Testnet | Full `IIP-67` deployment from genesis (`Height >= 1`); valueless test units; experiments may be discarded or reset. |

#### 2.2 `BunkerNet` Genesis Profile (`Height >= 1`)

1. **Domain Separation:** `BUNKERNET_EVM_CHAIN_ID = 4691` (`0x1253`) and `BUNKERNET_NATIVE_CHAIN_ID = 3`. The two IDs live in separate EVM and native signing domains and MUST NOT be interchanged.
2. **Active PQAI Stack from Genesis (`Height >= 1`):**
   * `IIP-66` Roll-DPoS consensus (36 consensus delegates, 24 active block producers per epoch, 2.5-second blocks, hash-based `XMSS` + `SLH-DSA` endorsements and hourly checkpoints).
   * `IIP-65` **Asset Shelter** native staking protection.
   * `IIP-64` Hegotá-Aligned PQAI Accounts *(tracking the Hegotá revision in `iotexproject/iips#98`, pinned to the Hegotá `devnet-0` `EIP-8141` / `EIP-7851` execution profile)*: **`Type 0x06 FrameTx` (`EIP-8141`, including `APPROVE`, `TXPARAM`, and `HASCLAIM`)**, **`0xef0101` self-delegation locking (`EIP-7851` `SETSELFDELEGATE`)**, and the **unified `0x64000B` `PQVerifier` precompile** using the unified `uint16` algorithm ID namespace.
     * **Mainnet/Canary pure-`PROOF` baseline (`EnableBunkerNet == false`):** `0x670001`, `0x670002`, and `0x67000C` are unmounted, `0x64000B` executes strictly stateless governed NIST FIPS 204/205 fast paths (`0x0001..0x7FFF`) conforming to `EIP-8141`'s pure `PROOF`-frame invariant, and `0x64000B` MUST reject `0x8000..0xFFFF`.
     * **`BunkerNet` experimental execution-profile extension (`EnableBunkerNet == true`):** `0x64000B` additionally routes `0x8000..0xFFFF` arena schemes through `CipherRegistry` (`0x670001`) -> `RV64IM` (`0x67000C`) to read registered module bytecode and live quarantine status (an explicit BunkerNet-only relaxation of pure `PROOF` execution, enabling `BunkerNetProofVerifierAdapter` and `BunkerNetPQAccount` in §3.4.1 without ever exposing stateful arena reads on Mainnet).
   * **Quantum-Vulnerable Pairing & Polynomial-Commitment Precompile Sunset (`Height >= 1`):** Disable `BN254` (`0x06..0x08`), `KZG` (`0x0a`) + `EIP-4844` blobs (`0x03`), and `BLS12-381` (`0x0b..0x11`) on `BunkerNet` from genesis.
   * **Dedicated `BunkerNet` EVM Gas Limits (`Height >= 1`):** `BunkerNet` configures its own genesis EVM gas limits—`BUNKERNET_BLOCK_GAS_LIMIT = 200,000,000` gas and `MAX_TX_GAS_BUNKERNET = 150,000,000` gas (independent of IoTeX Mainnet's 25M Wake block gas limit)—so worst-case `100M`-gas 4-call signature vault creation and `50M`-gas 2-call hash collision reveals are strictly transaction- and block-reachable on `BunkerNet`.
   * `IIP-67` `RV64IM` sandbox precompile (`0x67000C`), `CipherRegistry` (`0x670001`) with `0x8000..0xFFFF` arena registration enabled, `BountyVaultRegistry` (`0x670002`), and the Hub & Subnet system contracts (`LightClientRegistry`, `SubnetEscrowRouter`, `BunkerNetProofVerifierAdapter`, `BunkerNetPQAccount`, and per-subnet `SubnetInboxOutbox`, §6).
3. **P2P Transport Baseline vs. Experimental Trials (Honest Status Separation):**
   * **Shipped baseline (Mainnet, Canary, and `BunkerNet` default):** Industry-standard `go-libp2p v0.52` hybrid post-quantum TLS key exchange (`X25519MLKEM768`) over standard `/tls/1.0.0` with opt-in `DisableNoise` (`go-p2p v0.3.9+`). This protects peer transport confidentiality against harvest-now-decrypt-later attacks; **hybrid key exchange is not post-quantum peer identity authentication**, and disabling Noise does not by itself enforce an exclusively `X25519MLKEM768` policy.
   * **Experimental `BunkerNet` P2P trials (not shipped on Mainnet):** `BunkerNet` MAY run opt-in experimental post-quantum peer-identity authentication protocols (such as exporter-bound mutual PQ handshakes) in dedicated test cohorts. Such prototypes are strictly non-normative research trials until standardized in upstream `libp2p` or a separate audited transport specification.
4. **Zero-Value Experimental Posture:** Native gas and escrow units on `BunkerNet` carry **zero monetary value**. Denominated bonds and stakes enforce deterministic resource accounting, rate limiting, and conservation invariants on-chain. External research organizations MAY optionally settle off-chain grants against finalized `BunkerNet` `VaultBroken` or `SchemeTierChanged` proofs.

#### 2.3 Mainnet Graduation Gate (Never Automatic)

`BunkerNet` is an experimental laboratory. **No technology, verifier, or algorithm ID graduates from `BunkerNet` to IoTeX Mainnet automatically:**

1. **No Mainnet `RV64IM` VM or Economic Promotion League:** Approval of `IIP-67` does **not** activate `0x67000C`, `CipherRegistry`, `BountyVaultRegistry`, or any stake-weighted automatic promotion mechanism on IoTeX Mainnet (`4689`). Any future proposal to deploy an on-chain verifier sandbox or economic bounty mechanism on Mainnet MUST be submitted and ratified as a separate Mainnet IIP.
2. **Strict ID Isolation:** `BunkerNet` permissionless arena IDs (`0x8000..0xFFFF`) are **never** valid on, recognized by, or imported into IoTeX Mainnet.
3. **Mandatory Mainnet Adoption Path:** Before any cryptographic primitive evaluated on `BunkerNet` can be adopted on IoTeX Mainnet, it MUST complete all four gates:
   * **Public Reproducible Artifacts:** Open source specification, reference implementation, deterministic test vectors, and cryptanalytic evaluation report.
   * **Independent Security Audit:** Published third-party cryptographic and implementation audits.
   * **Canary Testnet (`4690`) Soak:** Full release-candidate rehearsal and deterministic replay verification on Canary Testnet.
   * **Mainnet Governance Upgrade / Hard Fork:** A standard Mainnet IIP and hard fork assigning a Mainnet governed algorithm ID (`0x0001..0x7FFF`) and activating any required native fast-path or consumer rules.

---

### 3. Deterministic `RV64IM` Cipher Sandbox, `CipherRegistry`, Smart Accounts, and `PubKey-ID` Cache

#### 3.1 Unified `uint16` `schemeId` Namespace

`CipherRegistry` (`0x670001`) uses the unified `uint16` algorithm identifier namespace shared with `IIP-64`:

| Range | Authority | `BunkerNet` Semantics | Mainnet Semantics |
| :--- | :--- | :--- | :--- |
| `0x0000` | Reserved | Unset slot in `CipherRegistry` (and `CLASSICAL_SECP256K1_TRANSITIONAL` strictly in pre-Stage-B validator snapshots, §5.3) | Reserved / unset |
| `0x0001 .. 0x00FF` | Core Protocol IIP | Built-in native fast-path schemes (`SLH-DSA`, `ML-DSA`, `XMSS`) executed via `0x64000B` | Governed by core IIPs (`IIP-64`/`65`/`66`) |
| `0x0100 .. 0x7FFF` | Governed | Governed `RV64IM` test schemes installed on `BunkerNet` into `TIER_0_SHADOW` via `enactGovernedScheme` | Assigned only via future audited Mainnet governance upgrades / hard forks |
| `0x8000 .. 0xFFFF` | Permissionless (`BunkerNet` only) | Permissionless arena schemes registered via `registerArenaScheme` into `TIER_0_SHADOW` | **Never valid and never imported on Mainnet** |

**Identifier width (`NARROW_SCHEME`).** Every logical account/registry `schemeId` MUST be `uint16`. Native `uint32 algID` containers (`IIP-65` / `IIP-66`) MUST remain four bytes and MUST be range-checked (`<= 65535`) before mapping to `uint16`, never truncated; Solidity ABI words remain 32 bytes and MUST reject nonzero high bits.

**Arena ID rate limiting, idle reclamation, and residual exhaustion disclosure (`0x8000..0xFFFF`).** On `BunkerNet`, `registerArenaScheme` enforces:
1. Exact test-unit bond `msg.value == ARENA_REGISTRATION_BOND` (`10,000` units) locked for `MIN_LOCK_BLOCKS` (`1,036,800` blocks = 30 days);
2. Per-sender cooldown of `ARENA_REGISTRANT_COOLDOWN_BLOCKS = 24` blocks;
3. Global burst caps of `MAX_ARENA_REGISTRATIONS_PER_BLOCK = 2` and `MAX_ARENA_REGISTRATIONS_PER_EPOCH = 8` (limiting worst-case saturation of 32,768 IDs to >170 days even without reclamation);
4. **Idle reclamation:** At `block.number >= registeredBlock + MIN_LOCK_BLOCKS`, `withdrawArenaRegistrationBond(schemeId)` refunds 100% and keeps `schemeId` if the scheme ever had `>= 1` created vault (`vaultCount[schemeId] > 0`). If `schemeId` remains in `TIER_0_SHADOW` with `vaultCount[schemeId] == 0`, zero active vaults, and `cachedPubKeyCount[schemeId] == 0`, anyone may call `reclaimIdleArenaScheme(schemeId)` (or the registrant may surrender via `withdrawArenaRegistrationBond`), clearing the record, returning `schemeId` to the deterministic free pool, burning 50% of `ARENA_REGISTRATION_BOND` to `BURN_SINK`, crediting 10% to a third-party caller and 40% to `registrant` (or 50% to `registrant` on voluntary surrender).

*Honest residual exhaustion model:* Because `BunkerNet` units carry zero monetary value, `ARENA_REGISTRATION_BOND` is a rate-limiting and accounting mechanism rather than an economic Sybil defense, and registering a persistent cached public key or vault prevents reclamation of that `schemeId`. Namespace caps slow exhaustion to multi-month timescales; if an experimental campaign ever exhausts arena space or accumulates obsolete state, `BunkerNet` operators may perform a scheduled testnet state reset with zero Mainnet impact.

#### 3.2 Deterministic `RV64IM` Verifier Sandbox (`0x67000C`)

Pluggable verifier modules execute inside a deterministic, instruction-metered **`RV64IM`** sandbox at precompile `0x000000000000000000000000000000000067000C`, ensuring byte-identical execution across `amd64` and `arm64` nodes without CGO or floating-point divergence:

1. **Exhaustive 63-Mnemonic `RV64IM` Whitelist:** Unprivileged 32-bit `RV64I` + `M` instructions (`instr[1:0] == 0b11`) ONLY. **Every encoding outside this whitelist MUST trap immediately**, including compressed 16-bit (`C`), floating-point (`F`/`D`/`Q`), vector (`V`), atomics (`A`), CSRs/privileged, `MISC-MEM` (`0x0F`: `FENCE`, `FENCE.TSO`, `PAUSE`, `FENCE.I`, `CBO.*`), `EBREAK`, all RISC-V `HINT`s (`rd == x0` on `LUI`, `AUIPC`, `OP-IMM`, `OP-IMM-32`, `OP`, `OP-32`, except canonical `NOP = ADDI x0, x0, 0 = 0x00000013`; `JAL`/`JALR` with `rd == x0` remain allowed), and all reserved shift encodings:
   * **Upper-immediate & Jumps (`4`):** `LUI` (`0x37`, `rd!=0`), `AUIPC` (`0x17`, `rd!=0`), `JAL` (`0x6F`), `JALR` (`0x67`, `funct3=0x0`). Control-transfer targets outside `[0x1000, 0x1000 + codeBytes)` or not 4-byte aligned (after `(rs1 + imm) & ~1` for `JALR`) trap.
   * **Branches (`6`, `0x63`):** `BEQ` (`0x0`), `BNE` (`0x1`), `BLT` (`0x4`), `BGE` (`0x5`), `BLTU` (`0x6`), `BGEU` (`0x7`). Taken misaligned or out-of-range targets trap.
   * **Loads (`7`, `0x03`):** `LB` (`0x0`), `LH` (`0x1`), `LW` (`0x2`), `LD` (`0x3`), `LBU` (`0x4`), `LHU` (`0x5`), `LWU` (`0x6`). Loads to `x0` perform full address/alignment/permission checks, charge 2 gas, and discard the result.
   * **Stores (`4`, `0x23`):** `SB` (`0x0`), `SH` (`0x1`), `SW` (`0x2`), `SD` (`0x3`).
   * **64-bit Immediate ALU (`9`, `0x13`, `rd!=0` except `NOP = 0x00000013`):** `ADDI` (`0x0`), `SLTI` (`0x2`), `SLTIU` (`0x3`), `XORI` (`0x4`), `ORI` (`0x6`), `ANDI` (`0x7`), `SLLI` (`0x1`, `instr[31:26]==0`), `SRLI` (`0x5`, `instr[31:26]==0`), `SRAI` (`0x5`, `instr[31:26]==0b010000`).
   * **32-bit Immediate ALU (`4`, `0x1B`, `rd!=0`):** `ADDIW` (`0x0`), `SLLIW` (`0x1`, `funct7=0x00`), `SRLIW` (`0x5`, `funct7=0x00`), `SRAIW` (`0x5`, `funct7=0x20`). Any `shamt[5]==1` traps.
   * **64-bit Register ALU (`18`, `0x33`, `rd!=0`):** `funct7=0x00`: `ADD` (`0x0`), `SLL` (`0x1`), `SLT` (`0x2`), `SLTU` (`0x3`), `XOR` (`0x4`), `SRL` (`0x5`), `OR` (`0x6`), `AND` (`0x7`); `funct7=0x20`: `SUB` (`0x0`), `SRA` (`0x5`); `funct7=0x01`: `MUL` (`0x0`), `MULH` (`0x1`), `MULHSU` (`0x2`), `MULHU` (`0x3`), `DIV` (`0x4`), `DIVU` (`0x5`), `REM` (`0x6`), `REMU` (`0x7`).
   * **32-bit Register ALU (`10`, `0x3B`, `rd!=0`):** `funct7=0x00`: `ADDW` (`0x0`), `SLLW` (`0x1`), `SRLW` (`0x5`); `funct7=0x20`: `SUBW` (`0x0`), `SRAW` (`0x5`); `funct7=0x01`: `MULW` (`0x0`), `DIVW` (`0x4`), `DIVUW` (`0x5`), `REMW` (`0x6`), `REMUW` (`0x7`).
   * **System (`1`, `0x73`):** Exact word `0x00000073` (`ECALL`) with runtime `a7 == 0` ONLY. All other `0x73` words or `a7 != 0` trap.
2. **Division / Overflow Determinism:** Arithmetic wraps modulo `2^64`. Signed division truncates toward zero; remainder carries the dividend's sign. `DIV`/`DIVU` by zero return `0xffffffffffffffff`; `REM`/`REMU` by zero return the dividend. `DIV(INT64_MIN, -1)` returns `INT64_MIN` and `REM(INT64_MIN, -1)` returns `0`. `W` forms apply these rules at 32 bits and sign-extend to 64 bits (including `DIVUW`/`REMUW`). Engines MUST handle edge operands before native CPU division.
3. **Hermetic Isolation & Exit Semantics:** No host state, entropy, headers, or syscalls exist. Sole valid exit is `ECALL` (`a7 == 0`, `a0 ∈ {0, 1}`; any `a0 > 1` traps):
   * **`VERIFY` (`selector == 1`):** `a0 == 1` returns `(success=true, valid=true)`; `a0 == 0` returns clean cryptographic rejection `(success=true, valid=false)`.
   * **`HASH` (`selector == 2`):** Valid hash MUST write the 32-byte digest at `[0x24000, 0x24020)` and exit with `a0 == 1` (`success=true, valid=true, output=mem[0x24000..0x24020]`). `a0 == 0` denotes clean input rejection (`success=true, valid=false`) and MUST NEVER be accepted as a digest or compare equal to another rejected call.
4. **Two Deterministic Sandbox Input Modes & Module Size Bounds:** Module bytecode is raw little-endian 32-bit `RV64IM` instructions, entry PC `0x1000`, length a positive multiple of 4. Single-transaction registration (`CipherRegistry.registerArenaScheme` and single-tx `LightClientRegistry.registerSubnet`) is bounded by **`MAX_MODULE_BYTES = 40,960` bytes (40 KiB)** so every valid upload fits comfortably within IoTeX's `49,152`-byte (48 KiB) external execution-data cap alongside ABI framing and metadata. (`0x67000C.execute` and `LightClientRegistry` storage reserve an upper bound of `SUBNET_MAX_VERIFIER_CODE_BYTES = 65,536` bytes for future multi-tx chunked upload.) Initial registers are zero except `sp = 0x400000`, `a0 = 0x21000`, `a1 = inputLength`, and `a2 = 0x24000`.
   * **Mode A — Structured Cipher ABI v1** *(used internally by `0x64000B`, `CipherRegistry`, and `BountyVaultRegistry`)*: `[0x21000, 0x21000 + inputLength)` holds four `uint64_le` header words `(selector, pubKeyLength, msgLength, auxLength)` (32 bytes) followed immediately by `pubKey || msg || aux` without padding, where `inputLength = 32 + pubKeyLength + msgLength + auxLength <= MAX_SANDBOX_INPUT_BYTES` (`12,288`). Registration MUST enforce: for `SIGNATURE`, `0 < pubKeyMinBytes <= pubKeyMaxBytes`, `0 < sigMaxBytes`, and `64 + uint64(pubKeyMaxBytes) + uint64(sigMaxBytes) <= 12,288`; for `HASH`, `pubKeyMinBytes == 0 && pubKeyMaxBytes == 0 && sigMaxBytes == 0`.
   * **Mode B — Raw-Frame Execution ABI (`0x67000C.execute`)** *(used by `LightClientRegistry` `VerifyQC` in §6.2 and direct `STATICCALL` callers)*: `execute(bytes code, bytes frame, uint64 maxGas) returns (bool success, bool valid, uint64 gasUsed, bytes32 outputHash)` copies `frame` **verbatim** (no 32-byte selector wrapper) into `[0x21000, 0x21000 + len(frame))`, sets `a1 = len(frame)`, and rejects `len(frame) > MAX_SANDBOX_INPUT_BYTES` (`12,288` bytes) or `len(code) > SUBNET_MAX_VERIFIER_CODE_BYTES` (`65,536` bytes) before VM execution. Exit semantics use `ECALL` (`a7 == 0`, `a0 ∈ {0, 1}`): `a0 == 1` returns `(true, true, gasUsed, mem[0x24000..0x24020])`, `a0 == 0` returns `(true, false, gasUsed, bytes32(0))`, and any trap/OOG returns `(false, false, gasUsed, bytes32(0))`.
   * Memory layout (zero-initialized on every call): `[0, 0x1000)` unmapped; `[0x1000, 0x21000)` read-only code region (only `[0x1000, 0x1000 + codeBytes)` executable); `[0x21000, 0x24000)` read-only input; `[0x24000, 0x400000)` read/write heap & stack. All multi-byte accesses MUST be naturally aligned; boundary crossings trap.
5. **Metering, Whole-Transaction Budgets, and Dedicated Break-Evidence Lane:**
   * Precharge `G_RV_BASE + ceil((codeBytes + inputLength)/32) + MAX_SANDBOX_MEM_BYTES/32` (`133,572 + ceil((codeBytes + inputLength)/32)` gas) before allocation or execution. Charge 1 gas per attempted instruction (2 for loads/stores, 8 for `DIV`/`REM` families) prior to execution. If a charge exceeds remaining budget, consume the remaining budget and fail. Return `(success, valid, gasUsed)`.
   * **Block sandbox budget & EVM reachability:** `MAX_SANDBOX_GAS_PER_BLOCK = 150,000,000` (`6 * MAX_VERIFY_GAS_BUNKERNET`), paired with `BunkerNet`'s dedicated genesis EVM limits (`BUNKERNET_BLOCK_GAS_LIMIT = 200,000,000`, `MAX_TX_GAS_BUNKERNET = 150,000,000`). Of the `150M` sandbox budget, **`RESERVED_BREAK_SANDBOX_GAS = 50,000,000` (`2 * MAX_VERIFY_GAS_BUNKERNET`)** is reserved exclusively for break-evidence resolution (**`BountyVaultRegistry.revealBreak`**, **`CipherRegistry.proveHashCollision`**, and **`LightClientRegistry.submitFraudProof`**), leaving **`100,000,000` (`4 * MAX_VERIFY_GAS_BUNKERNET`)** in the general pool for ordinary consumers (`0x64000B`, `verifyByKeyId`, vault creation self-tests, `LightClientRegistry.submitCheckpoint`, and direct `0x67000C.execute` calls).
     * A worst-case 4-call signature vault creation (`4 * 25,000,000 = 100,000,000`) fits strictly within both the `100M` ordinary sandbox pool and `MAX_TX_GAS_BUNKERNET` (`150M`) / `BUNKERNET_BLOCK_GAS_LIMIT` (`200M`).
     * A worst-case 2-call hash collision proof or 2-QC subnet equivocation fraud proof (`2 * 25,000,000 = 50,000,000`) fits strictly within both the `50M` reserved break lane and `MAX_TX_GAS_BUNKERNET` (`150M`) even when ordinary traffic saturates the general pool.
   * **Whole-transaction reservation & reverted gas retention:** Before invoking `0x67000C`, the calling protocol contract reserves the exact worst-case call count multiplied by `maxVerifyGas` (`4 * maxVerifyGas` for signature vault creation, `3 * maxVerifyGas` for hash vault creation, `2 * maxVerifyGas` for `MODE_HASH_COLLISION` / `proveHashCollision` / `LightClientRegistry.submitFraudProof`, `1 * maxVerifyGas` for single-verify reveals, `verifyByKeyId`, and `LightClientRegistry.submitCheckpoint`; direct `0x67000C.execute` callers reserve `min(maxGas, MAX_VERIFY_GAS_BUNKERNET)` from the ordinary pool). Break-evidence calls draw from `RESERVED_BREAK_SANDBOX_GAS` first and may spill into unused general pool up to `150M`. Only unused headroom (`reserved - totalGasUsed`) is refunded afterward; **sandbox gas actually executed (`totalGasUsed`) MUST stay debited from the block sandbox budget even if the transaction reverts or traps**.
   * **Non-includable skips, proposer cap, and bounded break-lane congestion clock:** A transaction that cannot reserve its required worst-case sandbox budget from its eligible pool is non-includable in that block (proposer skips it without charging gas; validators reject blocks exceeding `150M` total or `100M` ordinary sandbox gas). Block builders enforce `MAX_SANDBOX_DEFER_ATTEMPTS_PER_BLOCK = 16` (at most 1 skip per tx per block). Note that sandbox reservation protects the sandbox budget from ordinary-traffic starvation; block inclusion remains subject to standard EVM block gas limits and proposer scheduling. At block epilogue, if remaining break-eligible sandbox budget is strictly `< 2 * MAX_VERIFY_GAS_BUNKERNET` (`50,000,000`, unable to admit another worst-case 2-call break proof), increment the monotonic counter `uint64 breakLaneCongestedBlocks` by `1`. Each commit's congestion pause credit is capped at `MAX_REVEAL_BLOCKS` (`1,440`), guaranteeing a hard reveal expiry wall of **`2 * MAX_REVEAL_BLOCKS = 2,880` blocks (~2 hours)** so `withdrawExpiredVault` can never be wedged indefinitely.
6. **Unified Dispatch, Call-Type Guards, & Hardware Gate:** All engines MUST enforce identical `codeHash`, ABI, trap semantics, and gas schedules; optional native optimizations MUST be consensus-equivalent in gas and behavior. Stateful protocol precompiles (`0x670001` `CipherRegistry` and `0x670002` `BountyVaultRegistry`) MUST reject `DELEGATECALL` and `CALLCODE` frames immediately so caller storage and `msg.sender` semantics cannot be spoofed (`0x67000C` is stateless and `STATICCALL`-safe). Before enabling `BunkerNet` parameters, benchmarks on reference `amd64` and `arm64` validator hardware MUST confirm `MAX_SANDBOX_GAS_PER_BLOCK` executes comfortably within 1.0 s of the 2.5 s block interval (otherwise lower `MAX_VERIFY_GAS_BUNKERNET` and derived block caps proportionally in genesis config).

#### 3.3 `CipherRegistry` Interface (`0x670001`)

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
        TIER_0_SHADOW,      // Experimental BunkerNet arena & research vaults
        TIER_1_COMBINER,    // Experimental 2-of-2 AND combiner with TIER_2_ANCHOR
        TIER_2_ACTIVE,      // Standalone experimental account authorization
        TIER_2_ANCHOR,      // Conservative pure-hash anchor (hard-fork-only)
        TIER_3_QUARANTINED  // Terminal; active auth disabled, existing vault proofs keep pinned code
    }

    struct SchemeRecord {
        uint16     schemeId;
        SchemeKind kind;
        SchemeTier tier;
        uint8      anchorRoles;     // Immutable ANCHOR_ROLE_* bitmask (0x01..0x07 for TIER_2_ANCHOR; 0 otherwise)
        uint8      flags;           // Immutable bitmask: FLAG_STATEFUL (0x01) if stateful/OTS; 0 for stateless
        bytes32    codeHash;        // keccak256 of RV64IM blob (or canonical spec tag for native IDs)
        uint32     pubKeyMinBytes;
        uint32     pubKeyMaxBytes;
        uint32     sigMaxBytes;
        uint64     maxVerifyGas;
        address    registrant;
        uint64     registeredBlock;
        uint64     tierUpdatedBlock;
        string     metadataURI;     // Informational spec/source URI ONLY (never parsed by consensus)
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

    event PubKeyRegistered(
        bytes32 indexed keyId,
        uint16 indexed schemeId,
        address indexed registrant,
        uint32 pubKeyLength
    );

    event ArenaSchemeReclaimed(
        uint16 indexed schemeId,
        address indexed registrant,
        address indexed caller,
        uint256 burnedAmount
    );

    /// @notice Permissionless registration in 0x8000..0xFFFF on BunkerNet (chainid == 4691).
    /// @dev Requires msg.value == ARENA_REGISTRATION_BOND, code <= 40 KiB, per-sender 24-block cooldown,
    /// <= 2/block, <= 8/epoch, and 64 + pubKeyMaxBytes + sigMaxBytes <= 12,288 for SIGNATURE.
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

    function withdrawArenaRegistrationBond(uint16 schemeId) external;
    function reclaimIdleArenaScheme(uint16 schemeId) external;

    /// @notice Register an unused governed test ID (0x0100..0x7FFF) on BunkerNet into TIER_0_SHADOW.
    /// @dev targetTier MUST be TIER_0_SHADOW; anchorRoles fixed to 0. TIER_2_ANCHOR is hard-fork-only.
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

    /// @notice Stateful single-delegate advisory quarantine accumulator (reverts unconditionally for TIER_2_ANCHOR).
    function attestQuarantine(
        uint16 schemeId,
        uint64 epoch,
        uint8 slot,
        bytes calldata sig
    ) external;

    /// @notice Direct SCHEME_WIDE hash collision proof (top-level callDepth == 0; retains G_SETTLE_RESERVE = 250,000 gas; reserves 2 * maxVerifyGas from break lane).
    function proveHashCollision(uint16 schemeId, bytes calldata m1, bytes calldata m2) external;
    function reserveCanonicalSeed(uint16 schemeId) external returns (uint64 anchorBlock);
    function materializeCanonicalSeed(uint16 schemeId) external returns (bytes32 canonicalSeed);

    function quarantineEpoch(uint16 schemeId) external view returns (uint64);
    function finalizedBlock() external view returns (uint64);
    function breakLaneCongestedBlocks() external view returns (uint64);
    function getScheme(uint16 schemeId) external view returns (SchemeRecord memory);
    function getModuleCode(uint16 schemeId) external view returns (bytes memory);

    // On-chain PubKey-ID cache (stateless schemes, flags == 0 only, §3.5).
    function registerPubKey(uint16 schemeId, bytes calldata pubKey) external returns (bytes32 keyId);
    function getPubKey(bytes32 keyId) external view returns (uint16 schemeId, bytes memory pubKey);
    function getPubKeyInfo(bytes32 keyId)
        external
        view
        returns (uint16 schemeId, uint32 pubKeyLength, uint64 registeredBlock);
    function verifyByKeyId(bytes32 keyId, bytes32 msgHash, bytes calldata sig) external view returns (bool);
}
```

Registration MUST reject invalid `kind`, unknown flag bits (`(flags & ~FLAG_STATEFUL) != 0`, or `flags != 0` for `HASH`), empty or oversized code (`> 40,960` bytes or not 4-byte aligned), invalid bounds, and `maxVerifyGas` above `MAX_VERIFY_GAS_BUNKERNET` (`25,000,000`) or at/below setup cost. For any registered scheme, `kind`, `anchorRoles`, `flags`, `codeHash`, code, bounds, gas ceiling, and `registeredBlock` are immutable. `TIER_3_QUARANTINED` is terminal. `quarantineEpoch(schemeId)` returns `0` unless `schemeId` transitioned to `TIER_3_QUARANTINED`, in which case it returns that exact immutable consensus epoch (`>= 1`).

#### 3.4 Experimental Cross-Cipher Account Profiles (`BunkerNetPQAccount` & `PluggableCipherAccount`)

`BunkerNet` provides two complementary account profiles for experimenting with arbitrary registered signature schemes (`0x0001..0x7FFF` governed NIST schemes and `0x8000..0xFFFF` permissionless `RV64IM` arena schemes):

##### 3.4.1 Hegotá Cross-Cipher `0xef0101` Account Profile (`BunkerNetProofVerifierAdapter` + `BunkerNetPQAccount`)

To guarantee wallet-standard compatibility and seamless interoperability across completely different cryptographic schemes on BunkerNet Hub and Subnets, `BunkerNet` builds directly on the Hegotá revision of `IIP-64` (`iotexproject/iips#98`, pinned to Hegotá `devnet-0` `EIP-8141` `Type 0x06 FrameTx` + `EIP-7851` `0xef0101` self-delegation):

1. **Cipher-Agnostic `0x` Address Interoperability:** Accounts running different signature schemes—for example, Alice on an experimental `0x8000..0xFFFF` `RV64IM` cipher, Bob on native NIST `0x0002` (`ML-DSA-65`) or `0x0012` (`SLH-DSA-SHA2-192s`), and Carol on classical ECDSA—all occupy the exact same 20-byte `0x` address space. Transfers of native test-IOTX and ERC-20 tokens require zero knowledge of the counterparty's signature algorithm; each account verifies only its own outgoing `Type 0x06` authorization frames.
2. **`BunkerNetProofVerifierAdapter` (BunkerNet-Only `PROOF` Verifier):** Uses the exact same Hegotá `devnet-0` wire format as `IIP-64` (`iips#98`) `PQProofVerifierAdapter` (32-byte `claimedKey` + 32-byte resolved `EIP-8141` `sig_hash`; any future upstream `EIP-8141` claim-encoding revision will update both adapters in lockstep):
   ```text
   [0 : 32]                     claimedKey = keccak256(uint16_be(algID) || keccak256(pk))
   [32 : 64]                    msg        (32-byte digest, resolved EIP-8141 sig_hash)
   [64 : 66]                    algID      (uint16_be)
   [66 : 68]                    pkLen      (uint16_be)
   [68 : 68+pkLen]              pk
   [68+pkLen : 72+pkLen]        sigLen     (uint32_be)
   [72+pkLen : 72+pkLen+sigLen] sig
   ```
   It verifies `claimedKey`, packs a `0x64000B` version-`0x02` (`ctxLen = 0`) verification frame, and `STATICCALL`s `0x64000B`—failing closed on key mismatch, inactive/quarantined arena cipher, or invalid signature. **BunkerNet-only `PROOF` extension:** On `BunkerNet` (`EnableBunkerNet == true`), `0x64000B` allows `0x8000..0xFFFF` arena schemes to consult `CipherRegistry` (`0x670001`) for bytecode and quarantine status inside `PROOF` frames; IoTeX Mainnet Atlantic (`EnableBunkerNet == false`) NEVER deploys `BunkerNetProofVerifierAdapter`, NEVER mounts `0x8000..0xFFFF`, and keeps `PROOF`-frame `0x64000B` execution 100% pure/stateless.
3. **`BunkerNetPQAccount` Lifecycle & Normative Boundaries:** Stores `(uint16 algID, bytes32 pubKeyHash, bool initialized)` inside an `ERC-7201`-style namespaced slot (`keccak256("iotex.bunkernet.pq.account.v2.storage")`) to avoid storage collisions on delegated EOAs:
   * `initialize(algID, pubKey, popSig)` / `initializeAndLock(algID, pubKey, popSig)`: Verifies proof-of-possession over `SHA256("IoTeX-BunkerNet-Init-v2" || uint256_be(block.chainid) || bytes20(address(this)) || uint16_be(algID) || keccak256(pubKey))` via `0x64000B`. `initializeAndLock` atomically invokes `EIP-7851` `SETSELFDELEGATE(SELF)` (`0xef0101`), where `SELF` is the immutable contract address of the deployed `BunkerNetPQAccount` implementation recorded in its constructor. Per `EIP-7851`, this permanently revokes classical `secp256k1` EOA authority (disallowing Type `0x04` re-delegation), and `BunkerNetPQAccount` exposes no post-lock `SETSELFDELEGATE` re-delegation hook.
   * `validateFrame(approveScope)` (callable only by `FRAME_TX_ENTRY_POINT = 0x00000000000000000000000000000000000000AA`): Checks via `EIP-8141` `HASCLAIM(bytes32(uint256(uint160(proofAdapter))), expectedKey, txSigHash)` that a preceding `PROOF` frame verified the active key over `TXPARAM(0x08)` `sig_hash`, then calls `APPROVE(approveScope)`.
   * `rotateKey(newAlgID, newPubKey, popSig)` (`OnlySelf`): Allows an initialized account to migrate in place between any active NIST (`0x0001..0x7FFF`) and `RV64IM` arena (`0x8000..0xFFFF`) scheme without changing its `0x` address. All entrypoints enforce `pubKey.length <= uint16.max` (`65,535` bytes) prior to framing `0x64000B`.
   * `isValidSignature(digest, signature)` (`ERC-1271`): Domain-separates application digests via `SHA256("IOTEX_BUNKERNET_ERC1271_V1" || uint256_be(block.chainid) || bytes20(address(this)) || bytes32(digest))` before calling `0x64000B`, preventing cross-domain replay between `ERC-1271` dApp signatures and raw `EIP-8141` `Type 0x06` `sig_hash` authorizations.
   * **Boundary vs. `PluggableCipherAccount` (§3.4.2):** `BunkerNetPQAccount` is a lightweight agile profile intended for stateless schemes (stateful/OTS schemes SHOULD NOT be used without durable off-chain leaf state) and does not require a separate `TIER_2_ANCHOR` recovery key—rotation occurs in place while the active scheme is unquarantined. Accounts requiring a mandatory one-way `TIER_2_ANCHOR` recovery fallback or `PubKey-ID` cached-key lookups use `PluggableCipherAccount` (§3.4.2).

##### 3.4.2 Optional Stateless `CREATE2` Smart Account Profile (`PluggableCipherAccount`)

For `ERC-4337` v0.7 and `PubKey-ID` cached-key (§3.5) experiments with arbitrary stateless signature schemes (`uint16 schemeId` in `0x0001..0xFFFF`, `flags == 0`), `IIP-67` also retains a dedicated `CREATE2` smart-account profile (`PluggableCipherAccount` + `CipherAccountFactory`):

1. **Stateless-Only Initial Profile (Stateful/OTS Deferred):**
   * `PluggableCipherAccount` MUST accept **ONLY stateless `SIGNATURE` schemes (`SchemeRecord.flags == 0`)** for both active and recovery keys. Any initialization or rotation targeting a scheme with `(flags & FLAG_STATEFUL) != 0` MUST revert.
   * Stateful and one-time signature schemes (e.g., Lamport, `WOTS`, bounded-leaf `XMSS`) require durable signer reservations, lifetime non-reuse tracking, revert-safe leaf consumption across failed transactions, and dedicated recovery-key leaf state; they are explicitly deferred for long-lived smart-account custody to a separate future `BunkerNet` experiment.
2. **Dedicated `CREATE2` Contract Deployment (Un-Locked `EIP-7702` EOAs Not PQ-Secure):**
   * `PluggableCipherAccount` MUST deploy strictly as a dedicated **`CREATE2` 45-byte `EIP-1167` minimal proxy contract account** via `CipherAccountFactory`. Because a contract account has no classical EOA signing key, only its registered PQ active key and `TIER_2_ANCHOR` recovery key can authorize execution or rotation.
   * All account state is isolated inside an **`ERC-7201`** namespaced struct rooted at:
     ```text
     PLUGGABLE_ACCOUNT_STORAGE_LOCATION =
         keccak256(abi.encode(uint256(keccak256("iotex.bunkernet.PluggableCipherAccount.v1")) - 1))
         & ~bytes32(uint256(0xff))
     ```
   * **Un-locked `EIP-7702` (`0xef0100`) EOAs are NOT PQ-secure:** an un-locked EOA retains classical `secp256k1` delegation-replacement authority via Type `0x04` authorizations before account code executes. Users seeking same-`0x` PQ EOAs MUST lock via `EIP-7851` `0xef0101` (`IIP-64` or `BunkerNetPQAccount.initializeAndLock`, §3.4.1); users testing `PubKey-ID` cached-key accounts via `PluggableCipherAccount` deploy a dedicated `CREATE2` contract account.
3. **Strict Anchor Recovery Hierarchy & Nonce Isolation:**
   * `uint64 recoveryNonce` is strictly isolated from `uint64 execNonce` (and from `ERC-4337` v0.7 `EntryPoint` nonces). Active-key methods increment only `execNonce` and MUST NEVER mutate `recoveryNonce`.
   * **Mandatory `TIER_2_ANCHOR` recovery key:** Whenever the active scheme is not itself `TIER_2_ANCHOR` (e.g., `TIER_0_SHADOW`, `TIER_1_COMBINER`, or `TIER_2_ACTIVE` on `BunkerNet`), the account MUST configure a non-empty stateless `TIER_2_ANCHOR` recovery key (`recoverySchemeId != 0 && recoveryPubKeyHash != bytes32(0)`).
   * **One-way authority:** ONLY the `TIER_2_ANCHOR` recovery key may invoke `rotateCipher`, `rotateCipherToKeyId`, or `rotateRecovery` (consuming `recoveryNonce`). A non-anchor active key MUST NEVER replace or remove a `TIER_2_ANCHOR` recovery key.
   * Implements `ERC-4337` v0.7 (`EntryPoint` `0x0000000071727De22E5E9d8BAf0edAc6f37da032`), `ERC-1271` (`isValidSignature`), `ERC-165`, `ERC-721`/`ERC-1155` receivers, inline verification via `0x64000B` (`0x670001 -> 0x67000C`), and keyId-reference verification via `CipherRegistry.verifyByKeyId` (§3.5.5).
4. **Canonical Domain-Separated `SHA-256` Digests:** All tags are literal ASCII (no NUL) with unsigned big-endian fixed-width fields (`block.number <= deadline` required on deadline-bearing calls):
   * `executeWithCipher(target, value, data, deadline, sig)` (`execNonce`):
     `SHA256("IOTEX_BUNKERNET_EXEC_V2" || uint64_be(block.chainid) || bytes20(address(this)) || uint64_be(execNonce) || uint64_be(deadline) || bytes20(target) || uint256_be(value) || keccak256(data))`
   * `executeBatchWithCipher(calls, deadline, sig)` (`execNonce`):
     `SHA256("IOTEX_BUNKERNET_BATCH_V2" || uint64_be(block.chainid) || bytes20(address(this)) || uint64_be(execNonce) || uint64_be(deadline) || keccak256(abi.encode(calls)))`
   * `deployCreate2WithCipher(value, salt, initCode, deadline, sig)` (`execNonce`):
     `SHA256("IOTEX_BUNKERNET_CREATE2_V2" || uint64_be(block.chainid) || bytes20(address(this)) || uint64_be(execNonce) || uint64_be(deadline) || uint256_be(value) || bytes32(salt) || keccak256(initCode))`
   * `validateUserOp(userOp, userOpHash, missingAccountFunds)` (`EntryPoint` v0.7 only):
     `SHA256("IOTEX_BUNKERNET_USEROP_V1" || uint64_be(block.chainid) || bytes20(address(this)) || bytes20(ENTRY_POINT_V07) || bytes32(userOpHash))`
   * `isValidSignature(appHash, sig)` (`ERC-1271`):
     `SHA256("IOTEX_BUNKERNET_ERC1271_V1" || uint64_be(block.chainid) || bytes20(address(this)) || bytes32(appHash))`
   * `rotateCipher(newSchemeId, newPubKey, deadline, recoveryPubKey, recoverySig)` (`recoveryNonce`):
     `SHA256("IOTEX_BUNKERNET_ROTATE_V1" || uint64_be(block.chainid) || bytes20(address(this)) || uint64_be(recoveryNonce) || uint64_be(deadline) || uint16_be(newSchemeId) || keccak256(newPubKey))`
   * `rotateCipherToKeyId(newKeyId, deadline, recoveryPubKey, recoverySig)` (`recoveryNonce`):
     `SHA256("IOTEX_BUNKERNET_ROTATE_KEYID_V1" || uint64_be(block.chainid) || bytes20(address(this)) || uint64_be(recoveryNonce) || bytes32(newKeyId) || uint64_be(deadline))`
   * `rotateRecovery(newRecSchemeId, newRecPubKeyHash, deadline, recoveryPubKey, recoverySig)` (`recoveryNonce`):
     `SHA256("IOTEX_BUNKERNET_ROTATE_RECOVERY_V1" || uint64_be(block.chainid) || bytes20(address(this)) || uint64_be(recoveryNonce) || uint64_be(deadline) || uint16_be(newRecSchemeId) || bytes32(newRecPubKeyHash))`

#### 3.5 On-Chain `PubKey-ID` Cache

Large-key, compact-signature stateless PQ schemes (e.g., compressed UOV `uov-Ip-pkc` at `43,576`-byte public key / `128`-byte signature, or MAYO at 1.4–5.6 KB keys) benefit from registering each public key once under a deterministic 32-byte `keyId`:

##### 3.5.1 Identifier

```text
keyId = keccak256("BUNKERNET_PUBKEY_V2" || uint16_be(schemeId) || bytes32(codeHash) || pubKey)
```

Binding `(schemeId, codeHash, pubKey)` prevents collisions across schemes or across networks that assign the same `schemeId` to different verifier bytecode.

##### 3.5.2 `registerPubKey`, Flat Blob Store, and Block Cap

`registerPubKey(schemeId, pubKey)` MUST:
1. Reject nonzero value and `STATICCALL`;
2. Reject `len(pubKey) == 0` or `len(pubKey) > MAX_PUBKEY_BYTES` (`45,056` bytes = 44 KiB);
3. Require `schemeId` to be a registered `SIGNATURE` scheme with `flags == 0` (stateless only), `tier != TIER_3_QUARANTINED`, and `pubKeyMinBytes <= len(pubKey) <= pubKeyMaxBytes`;
4. If `keyId` already exists, return `keyId` idempotently with no state write, no per-block byte debit, and no event;
5. Enforce `pubKeyBytesRegisteredInBlock + len(pubKey) <= MAX_PUBKEY_BYTES_PER_BLOCK` (`65,536` bytes = 64 KiB per block);
6. Store metadata `(schemeId, codeHash, len(pubKey), block.number)` and persist `pubKey` in a **flat content-addressed blob store keyed by `keyId` outside the 32-byte EVM storage-slot trie** (matching EVM `CODEDEPOSIT` I/O at `200` gas/byte; backing with raw 32-byte trie `SSTORE` slots is non-conforming), then emit `PubKeyRegistered`.

Entries are write-once and immutable. `getPubKey(keyId)` and `getPubKeyInfo(keyId)` revert on unknown `keyId` or metadata/blob length mismatch.

##### 3.5.3 Gas Schedule and Single-Tx Reachability

Let `G_CALL = 30,000 + 16 * len(input)` for state-changing calls, `5,000 + 16 * len(input)` for view calls, and `words(n) = ceil(n / 32)`:

| Method | Required gas |
| :--- | :--- |
| `registerPubKey` (fresh `keyId`) | `G_CALL + 20,000 + 200 * len(pubKey)` |
| `registerPubKey` (existing `keyId`) | `G_CALL + 2,100` |
| `getPubKey` | `G_CALL + 2,100 + 100 * words(len)` |
| `getPubKeyInfo` | `G_CALL + 2,100` |
| `verifyByKeyId` | `G_CALL + 2,100 + 100 * words(len) + V` |

A fresh `43,576`-byte compressed UOV (`uov-Ip-pkc`) key has `43,684`-byte ABI calldata (`< 49,152`-byte 48 KiB execution-data cap) and costs `9,464,144` registry gas; a maximum `45,056`-byte key (`45,156`-byte calldata) costs `9,783,696` registry gas—both reachable in a single standard transaction. `V` is the exact verification gas for `(schemeId, pubKey, msgHash, sig)` drawn once from the general block sandbox pool (or `G_RV_BASE` if unusable).

##### 3.5.4 `verifyByKeyId` and KeyId-Reference Account Mode

`verifyByKeyId(keyId, msgHash, sig)` MUST revert if `keyId` is unknown, if the bound scheme is missing, mismatched in `codeHash`, not `SIGNATURE`, stateful (`flags != 0`), or `TIER_3_QUARANTINED`, if key/sig bounds fail (including empty `sig`), or on sandbox trap/OOG; otherwise it returns `true`/`false` matching `0x64000B` inline verification. (`RV64IM` ABI v1 schemes verify keys up to `12,224 - sigMaxBytes` bytes; keys in `12,225..45,056` bytes execute via native fast-path IDs or a future sandbox ABI v2 key window.)

`PluggableCipherAccount` supports keyId mode (`activeKeyId != bytes32(0)`, `activePubKey == ""`) via `initializeWithKeyId`, factory `createAccountWithKeyId` / `computeAddressWithKeyId` (salt domain-separated by `keccak256("IOTEX_BUNKERNET_KEYID_ACCOUNT_V1")`), and `rotateCipherToKeyId`, issuing `STATICCALL 0x670001.verifyByKeyId(activeKeyId, digest, sig)` with deterministic gas budget `maxVerifyGas + 50,000 + 2,100 + 100 * words(pubKeyMaxBytes) + 16 * (len(sig) + 164)`.

---

### 4. Open Cryptanalytic Research Bounties (`BountyVaultRegistry`, `0x670002`)

#### 4.1 Challenge Modes, Scope Isolation, and Long-Horizon Persistence

`BountyVaultRegistry` supports **four** deterministic cryptanalytic games on `BunkerNet`, accurately named to match their exact cryptographic experiment. **Delegate canary payout vaults are NOT supported**: a delegate holding a canary secret key could sign a bounty target and drain the vault without performing cryptanalysis. All vaults persist continuously across epochs until broken or until their explicit long challenge horizon (`lockUntilBlock >= block.number + MIN_LOCK_BLOCKS`, i.e., `>= 30 days` = `1,036,800` blocks, configurable to 180+ days = `6,220,800`+ blocks)—completely decoupled from 1-hour epoch boundaries.

1. **`MODE_SIG_FIXED_MSG_FORGERY (0x01)` — Fixed-Message Signature Forgery (`VAULT_LOCAL`):**
   * Challenger supplies `(schemeId, challengePubKey, oracleCorpusRoot, oracleURI)`, where `oracleCorpusRoot` optionally commits to a static published corpus of valid `(message, signature)` pairs under `challengePubKey`. (Note: this is a fixed-message forgery challenge with optional static transcripts, not an interactive adaptive EUF-CMA oracle.)
   * Canonical target digest bound to `(evmChainId, vaultId, claimant)`:
     ```text
     targetDigest(claimant) = SHA256(
         "IoTeX-BunkerNet-FixedMsgForgery-v1" ||
         uint64_be(evmChainId)                ||
         bytes20(BOUNTY_VAULT_ADDR)           ||
         uint16_be(schemeId)                  ||
         uint8(0x01)                          ||
         uint64_be(vaultId)                   ||
         bytes20(claimant)
     )
     ```
   * `proofPayload = sigStar` wins iff `verify(schemeId, challengePubKey, targetDigest(claimant), sigStar) == 1`. Because the vault creator may know the secret key (and could self-claim), this mode is strictly **`VAULT_LOCAL`**: breaking it settles ONLY that vault and MUST NOT quarantine the scheme or affect other vaults.
2. **`MODE_HASH_COLLISION (0x02)` — Hash Collision Finding (`SCHEME_WIDE`):**
   * `proofPayload = abi.encode(bytes m1, bytes m2)` (canonical Solidity ABI encoding, `1 <= m1.length, m2.length <= 4096`, `keccak256(m1) != keccak256(m2)`).
   * Wins iff both `HASH` calls succeed (`a0 == 1`) and `hash(schemeId, m1) == hash(schemeId, m2)`. Automatically quarantines non-anchor `HASH` schemes on `BunkerNet`.
3. **`MODE_HASH_SECOND_PREIMAGE (0x03)` — Creator-Seeded Second-Preimage Finding (`VAULT_LOCAL`):**
   * Creator supplies `seedInput` (`1..4096` bytes); contract computes and stores `targetHash = hash(schemeId, seedInput)`.
   * `proofPayload = m2` (`1..4096` bytes, `keccak256(m2) != keccak256(seedInput)`) wins iff `hash(schemeId, m2) == targetHash` (`a0 == 1`). Strictly **`VAULT_LOCAL`** (a creator could plant a weak seed); settles ONLY that vault.
4. **`MODE_HASH_CANONICAL_SECOND_PREIMAGE (0x04)` — Canonical-Seed Second-Preimage Finding (`SCHEME_WIDE`):**
   * Uses the scheme's finalized, blockhash-anchored `canonicalSeed` materialized once in `CipherRegistry` (`canonicalSeed = SHA256("IoTeX-IIP67-CanonSeed-v4" || bytes32(blockhash(anchorBlock)) || uint64_be(evmChainId) || bytes20(CIPHER_REGISTRY_ADDR) || uint16_be(schemeId) || bytes32(codeHash))`, anchored at `R + 24` with finality and age `1..256`). Because `canonicalSeed` is published on-chain and the claimant finds a distinct second input mapping to `hash(schemeId, canonicalSeed)`, this is a **second-preimage** challenge.
   * `proofPayload = m2` (`1..4096` bytes, `keccak256(m2) != keccak256(canonicalSeed)`) wins iff `hash(schemeId, m2) == targetHash` (`a0 == 1`). Automatically quarantines non-anchor `HASH` schemes on `BunkerNet`.

**Zero-allocation pre-decode canonical ABI validation:** Before hashing calldata, allocating heap slices, or entering `0x67000C`, external transaction calldata targeting `CipherRegistry` (`0x670001`) or `BountyVaultRegistry` (`0x670002`) MUST be validated against the `49,152`-byte external execution-data cap, 32-byte word alignment, monotonic non-overlapping offsets, zero-padded static high bytes, zero-padded dynamic tails, and exact length consumption. Collision payloads MUST match unique canonical `abi.encode(bytes,bytes)`. Internal contract-to-precompile `STATICCALL`s to `0x67000C.execute` (such as `LightClientRegistry`) validate canonical ABI framing against `code.length <= SUBNET_MAX_VERIFIER_CODE_BYTES` (`65,536`) and `frame.length <= MAX_SANDBOX_INPUT_BYTES` (`12,288`).

#### 4.2 Anchored Creation Sanity Checks

Vault creation requires correct scheme `kind`, non-quarantined tier, `msg.value >= MIN_BOUNTY_STAKE`, `lockUntilBlock >= block.number + MIN_LOCK_BLOCKS`, and a precommitted reservation `reserveChallenge(configHash)` at height `R` (`registeredBlock + 24 <= anchorBlock`, `anchorBlock == R + 24`, `1 <= block.number - anchorBlock <= 256`, nonzero `blockhash(anchorBlock)`, and `anchorBlock <= CipherRegistry.finalizedBlock()`):

```text
configHash = SHA256(
    uint16_be(schemeId) || bytes20(creator) || uint64_be(lockUntilBlock) || uint8(mode)
    || uint32_be(pubKey.length) || pubKey || uint32_be(seedInput.length) || seedInput
)
```

* **`MODE_SIG_FIXED_MSG_FORGERY` (4 sandbox calls, `<= 100M` ordinary pool):** Derive two anchored digests:
  ```text
  testDigestA = SHA256("IoTeX-IIP67-SelfTest-A-v3" || bytes32(blockhash(anchorBlock))
      || uint64_be(evmChainId) || bytes20(CIPHER_REGISTRY_ADDR)
      || uint16_be(schemeId) || keccak256(challengePubKey))
  testDigestB = SHA256("IoTeX-IIP67-SelfTest-B-v3" || bytes32(blockhash(anchorBlock))
      || uint64_be(evmChainId) || bytes20(CIPHER_REGISTRY_ADDR)
      || uint16_be(schemeId) || keccak256(challengePubKey))
  ```
  Both supplied signatures MUST return `(success=true, valid=true)`. Two independent negative calls (flipping bit 0 of `testDigestA[0]`, then flipping bit 0 of `testSigA[0]`) MUST return `(success=true, valid=false)`. Any trap or OOG rejects creation.
* **Hash modes (3 sandbox calls, `<= 75M` ordinary pool):** Use `blockhash(anchorBlock) || seedInput` (`<= 4,128` B) for `MODE_HASH_COLLISION`, `seedInput` for `MODE_HASH_SECOND_PREIMAGE`, or materialized `canonicalSeed` for `MODE_HASH_CANONICAL_SECOND_PREIMAGE`. Hash twice (`a0 == 1`, equal digests), then flip bit 0 of byte 0 and require `a0 == 1` with a distinct digest. Pin `codeHash` and verification bounds into the vault.

*Explicit limitation:* Finite creation self-tests filter trivial constant/malformed modules; they are **NOT** a proof of verifier soundness or absence of selective acceptance gates.

#### 4.3 Commit–Reveal, Top-Level Anti-Revert Enforcement, and Conservation

1. **Commit (`commitBreak`, top-level `callDepth == 0`, non-atomic-batch):** Requires **top-level call frame only (`callDepth == 0`) AND not executing inside an `EIP-8141` `AtomicBatchFlag` batch**—either a direct legacy/EIP-2930/EIP-1559 EOA transaction with `tx.to == BOUNTY_VAULT_ADDR`, or a standalone `Type 0x06 FrameTx` `SENDER` execution frame with `frame.target == BOUNTY_VAULT_ADDR` outside any atomic batch (matching `revealBreak` below)—so nested wrapper contracts or later failing frames in an atomic batch cannot roll back slash/cooldown state changes or lock commit bonds they cannot reveal. Requires `ACTIVE` and `block.number < lockUntilBlock`. First prunes expired unresolved commits (scanning at most `16` live slots). Let `k` be the live count; requires `k < 16`, at most one live commit per claimant address, and exact bond `CLAIM_BOND * (1 + k)^2`. Stores `bondPaid`, `bondRemaining = bondPaid`, `lastFailedRevealBlock = 0`, `commitBlock = block.number`, and `commitCongestedBaseline = breakLaneCongestedBlocks`:
   ```text
   commitHash = keccak256(
       "IoTeX-BunkerNet-Commit-v3" || uint64_be(evmChainId)
       || bytes20(BOUNTY_VAULT_ADDR) || uint16_be(schemeId) || uint8(mode)
       || uint64_be(vaultId) || bytes20(msg.sender) || bytes32(salt)
       || keccak256(proofPayload)
   )
   ```
2. **Reveal (`revealBreak`), Top-Level Anti-Revert Guard, and `G_SETTLE_RESERVE`:**
   * Let `effectivePause = min(breakLaneCongestedBlocks - commitCongestedBaseline, MAX_REVEAL_BLOCKS)` and `uncongestedElapsed = (block.number - commitBlock) - effectivePause`, yielding an absolute hard reveal deadline of **`commitBlock + 2,880` blocks**.
   * **Top-level & non-atomic-batch execution guard (resolving outer-call and atomic-batch revert rollback):** In standard EVM composability, an outer wrapper contract—or a subsequent failing frame inside an `EIP-8141` `AtomicBatchFlag` batch—could invoke `revealBreak`, consume reserved sandbox gas, let the inner slash execute, and then revert the outer call or batch to roll back the slash and cooldown. To close both vectors, protocol contract `0x670002` (`commitBreak`, `revealBreak`) and `0x670001` (`proveHashCollision`) MUST enforce **top-level call frame only (`callDepth == 0`) AND not executing inside an `AtomicBatchFlag` batch**: either a direct EOA transaction with `tx.to == target`, or a standalone `Type 0x06 FrameTx` `SENDER` execution frame with `frame.target == target` outside any atomic batch (`VERIFY`/`PROOF` frames MUST be rejected)—reverting immediately *before* invoking `0x67000C` or debiting sandbox gas if invoked from any nested call frame, atomic batch, or disallowed frame mode.
   * **Mandatory EVM settlement gas reserve (`G_SETTLE_RESERVE = 250,000`):** To prevent a caller from sizing transaction `gasLimit` so the top-level frame runs out of gas immediately after a failing sandbox call (rolling back the slash and cooldown via top-level OOG), **before every `0x67000C` invocation inside `revealBreak` and `proveHashCollision`**, the protocol contract MUST require `gasleft() >= G_SETTLE_RESERVE + G_RV_BASE` (reverting *before* debiting sandbox gas if unmet) and MUST forward strictly `min(maxVerifyGas, gasleft() - G_SETTLE_RESERVE)` (capped by `MAX_VERIFY_GAS_BUNKERNET`) to the sandbox. This guarantees the outer top-level frame always retains at least `250,000` gas after sandbox return, trap, or sandbox OOG to persist the 10% bond slash, 12-block cooldown, and `RevealFailed` event.
   * Pre-verifier checks (`ACTIVE`, owner match, `commitHash` match, `block.number >= commitBlock + MIN_COMMIT_BLOCKS`, cooldown `lastFailedRevealBlock == 0 || block.number >= lastFailedRevealBlock + FAILED_REVEAL_COOLDOWN`, `uncongestedElapsed <= MAX_REVEAL_BLOCKS`, and `gasleft() >= G_SETTLE_RESERVE + G_RV_BASE`) revert immediately *before* invoking `0x67000C`.
   * If the pinned verifier rejects (`valid == false`), traps, or runs out of its forwarded sandbox gas, `BountyVaultRegistry` executes a **non-reverting failed-reveal penalty** (guaranteed to persist because `callDepth == 0` and `>= G_SETTLE_RESERVE` remains): slash `min(bondRemaining, floor(bondPaid / 10))` (`10%`) to `BURN_SINK`, set `lastFailedRevealBlock = block.number` (`12`-block cooldown), close the slot if `bondRemaining == 0`, keep consumed sandbox gas debited from the block sandbox budget, and emit `RevealFailed`.
3. **Winner Settlement, Locked Awards, & Anti-Sniping:**
   * On valid reveal: mark `BROKEN`, record `winner` and `brokenBlock`. For `SCHEME_WIDE` hash modes (`0x02`, `0x04`), automatically quarantine non-anchor schemes in the same transaction; for `VAULT_LOCAL` modes (`0x01`, `0x03`), settle ONLY that vault.
   * Refund winning and unexpired losing `bondRemaining` to pull credits; for expired losing slots (`uncongestedElapsed > 1,440`), split `bondRemaining` as `10%` caller / `40%` `bountyBalance` / `50%` (remainder) `BURN_SINK`. Move all `bountyBalance` to `winnerEscrow`.
   * Awards remain locked until `lockUntilBlock` regardless of winner identity (`releaseAward` releases once at `block.number >= lockUntilBlock`).
   * For any shared/co-funded break-side pool settling on `VaultBroken`, each deposit MUST record `depositBlock` and participates only if `depositBlock < winningCommitBlock` (otherwise refunded in full).
4. **Bounded Cleanup & Expiry Withdrawal:** Anyone may call `slashExpiredCommit` once `uncongestedElapsed > MAX_REVEAL_BLOCKS` (unconditionally true past `commitBlock + 2,880`), splitting `bondRemaining` `10%` sweeper / `40%` `bountyBalance` / `50%` `BURN_SINK`. Creator withdrawal (`withdrawExpiredVault`) requires `ACTIVE`, `block.number >= lockUntilBlock`, and zero live commits after automatic pruning; every commit expires unconditionally by `lockUntilBlock + 2,880` blocks.
5. **Exact Ledger Conservation:** Across `CipherRegistry` and `BountyVaultRegistry`, let `D` be cumulative received deposits, `B` held vault bounties, `E` unreleased winner escrows, `U` unresolved commit bonds, `A_bond` locked `ARENA_REGISTRATION_BOND`s, `C` pull credits (including `BURN_SINK`), and `P` completed external payments. Every successful state transition MUST preserve:

```text
D = B + E + U + A_bond + C + P
```

| Transition | Ledger transfer |
| :--- | :--- |
| Arena register / refund / idle reclaim | Register: external -> `D`, `A_bond`; Refund (`vaultCount > 0`): `A_bond` -> registrant `C`; Idle reclaim: `A_bond` -> `50%` `BURN_SINK` `C` + `10%` caller `C` + `40%` registrant `C` (`50%`/`50%` on voluntary surrender) |
| Vault creation / top-up | external -> `D`, `B` |
| Commit admission (`callDepth == 0`) | external -> `D`, `U` (`CLAIM_BOND * (1 + k)^2`) |
| Failed top-level reveal (`callDepth == 0`, `G_SETTLE_RESERVE`) | `U` -> `min(bondRemaining, floor(bondPaid/10))` `BURN_SINK` `C`; consumed sandbox gas stays debited |
| Valid vault break | Live `U` -> `C`; expired `U` -> `10%` caller `C` + `40%` `B` + `50%` `BURN_SINK` `C`; all `B` -> `E` until `lockUntilBlock` |
| Expired commit sweep | `U` -> `10%` sweeper `C` + `40%` `B` + `50%` `BURN_SINK` `C` |
| Mature award release / vault withdrawal | Award: `E` -> winner `C`; Expired withdrawal: `B` -> creator `C` |
| Pull payment | `C` -> `P` |

#### 4.4 `BountyVaultRegistry` Interface (`0x670002`)

```solidity
// SPDX-License-Identifier: CC0-1.0
pragma solidity ^0.8.24;

interface IBountyVaultRegistry {
    enum ChallengeMode {
        NONE,
        SIG_FIXED_MSG_FORGERY,        // 0x01 (VAULT_LOCAL)
        HASH_COLLISION,               // 0x02 (SCHEME_WIDE)
        HASH_SECOND_PREIMAGE,         // 0x03 (VAULT_LOCAL)
        HASH_CANONICAL_SECOND_PREIMAGE // 0x04 (SCHEME_WIDE)
    }

    enum VaultStatus { NONE, ACTIVE, BROKEN, WITHDRAWN }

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
        uint32        activeUnrevealedCommits;
        bytes         challengePubKey;   // SIG_FIXED_MSG_FORGERY
        bytes32       oracleCorpusRoot;  // SIG_FIXED_MSG_FORGERY optional static corpus root
        bytes32       targetHash;        // HASH_*_SECOND_PREIMAGE
        bytes32       seedInputHash;     // keccak256(seedInput) or keccak256(canonicalSeed)
        string        corpusURI;
    }

    event VaultCreated(uint64 indexed vaultId, uint16 indexed schemeId, ChallengeMode mode, address indexed creator, uint256 initialBounty, uint64 lockUntilBlock);
    event BountyToppedUp(uint64 indexed vaultId, address indexed contributor, uint256 amount, uint256 newTotal);
    event BreakCommitted(uint64 indexed vaultId, uint64 indexed commitId, address indexed claimant, bytes32 commitHash);
    event RevealFailed(uint64 indexed vaultId, uint64 indexed commitId, address indexed claimant, uint256 slashedAmount, uint64 nextAllowedBlock);
    event VaultBroken(uint64 indexed vaultId, uint16 indexed schemeId, address indexed winner, uint256 payout);
    event VaultWithdrawn(uint64 indexed vaultId, address indexed creator, uint256 amount);

    function reserveChallenge(bytes32 configHash) external returns (uint64 anchorBlock);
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
    function createHashVault(
        uint16        schemeId,
        ChallengeMode mode,
        uint64        lockUntilBlock,
        uint64        anchorBlock,
        bytes         calldata seedInput,
        string        calldata corpusURI
    ) external payable returns (uint64 vaultId);
    function topUpBounty(uint64 vaultId) external payable;
    function commitBreak(uint64 vaultId, bytes32 commitHash) external payable returns (uint64 commitId);
    function revealBreak(uint64 vaultId, uint64 commitId, bytes32 salt, bytes calldata proofPayload) external;
    function slashExpiredCommit(uint64 vaultId, uint64 commitId) external;
    function withdrawExpiredVault(uint64 vaultId) external;
    function pruneExpiredCommits(uint64 vaultId) external;
    function releaseAward(uint64 vaultId) external;
    function survivedBountyBlocks(uint64 vaultId) external view returns (uint256);
}
```

---

### 5. `BunkerNet` Scheme Lifecycle and Quarantine

#### 5.1 Experimental Lifecycle Rules

On `BunkerNet`:
* **Core hash anchors (`TIER_2_ANCHOR`):** Installed at genesis or via hard fork (`0x0012 = SLH-DSA-SHA2-192s`, `0x0022 = SLH-DSA-SHAKE-192s` with `anchorRoles = 0x06`; `0x0030 = XMSS-SHA2_16_192`, `0x0032 = XMSS-SHAKE256_16_192` with `anchorRoles = 0x01`). `TIER_2_ANCHOR` schemes are **strictly hard-fork-only** for both admission and quarantine—`attestQuarantine` and runtime break triggers MUST revert/leave `TIER_2_ANCHOR` untouched. (Conservative SLH-DSA anchor floor is `SLH-DSA-SHA2-192s`, NIST Category 3.)
* **Experimental non-anchor schemes (`0x8000..0xFFFF` and `0x0100..0x7FFF`):** Register into `TIER_0_SHADOW` with `anchorRoles == 0`. Non-anchor schemes transition to terminal `TIER_3_QUARANTINED` (recording immutable `quarantineEpoch(schemeId) = currentEpoch`) either automatically on a `SCHEME_WIDE` hash break (`MODE_HASH_COLLISION`, `MODE_HASH_CANONICAL_SECOND_PREIMAGE`, or `proveHashCollision`) or via `17`-delegate `attestQuarantine` (§5.3). Existing bounty vaults keep executing pinned bytecode for reveals, cleanup, and withdrawals even after quarantine.

#### 5.2 Consumer Matrix on `BunkerNet`

| `BunkerNet` Consumer | `TIER_0_SHADOW` | `TIER_1_COMBINER` | `TIER_2_ACTIVE` | `TIER_2_ANCHOR` | `TIER_3_QUARANTINED` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`BountyVaultRegistry`** | Allowed | Allowed | Allowed | Allowed | New vaults rejected; existing vaults keep pinned verifier |
| **`PluggableCipherAccount` & `verifyByKeyId`** | Allowed *(stateless `flags==0`; requires `TIER_2_ANCHOR` recovery)* | Allowed *(requires `TIER_2_ANCHOR` recovery)* | Allowed *(requires `TIER_2_ANCHOR` recovery)* | Allowed *(recovery optional)* | **Rejected** *(recovery anchor rotates active key)* |
| **`IIP-64` / `BunkerNetPQAccount` `0xef0101` Account** | Allowed *(BunkerNet only, via `BunkerNetProofVerifierAdapter`)* | Allowed | Allowed | Allowed | **Rejected** (recovery/rotation only) |
| **`IIP-64` Mainnet Atlantic Account** | **Rejected** *(BunkerNet arena never mounted on Mainnet)* | Rejected | Allowed *(governed NIST only)* | Allowed | **Rejected** (recovery only) |
| **`IIP-65` Asset Shelter** | Rejected | Rejected | Rejected | Allowed | Guard suspended; affected shelter follows `IIP-65` fail-closed / hard-fork recovery rules |
| **`IIP-66` Consensus** | Rejected | Rejected | Rejected | Allowed | Rejected; validator rotates to backup `ANCHOR` |

Tier eligibility is intersected with each consumer's activated capability version and witness format. Consensus witnesses for height `H` read parent state `H - 1`; user and registry actions read serial execution state.

#### 5.3 Stateful `attestQuarantine` and Epoch-Boundary Snapshot Consistency

Because 17 `SLH-DSA-SHA2-192s` signatures (`~275 KB`) exceed IoTeX's 48 KiB single-tx execution-data cap, `attestQuarantine(schemeId, epoch, slot, sig)` accumulates single-delegate attestations (~16.2 KB each) per epoch over:

```text
D = SHA256("IoTeX-IIP67-Quarantine-v3"
    || uint64_be(evmChainId) || bytes20(CIPHER_REGISTRY_ADDR)
    || uint16_be(schemeId) || bytes32(codeHash)
    || uint64_be(epoch) || bytes32(validatorSetHash)
    || uint64_be(quarantineNonce) || uint64_be(GetEpochLastBlockHeight(epoch))
    || bytes32(keccak256("IOTEX_IIP67_ADVISORY_QUARANTINE_EPOCH_V1")))
```

where `validatorSetHash` commits to all **24 fixed slots** (`slot = 0..23`) of the immutable epoch-start `IoTeX-IIP66-EpochValidatorSet-v1` snapshot (inactive slots encoded as `0^20 / 0 / 0^32`, `17 <= activeCount <= 24`):

```text
validatorSetHash = keccak256(
    "IoTeX-IIP66-EpochValidatorSet-v1" || uint64_be(epoch) || uint8(activeCount)
    || concat_{slot=0..23}(
         uint8(slot) || bytes20(operatorAddr[slot])
         || uint16_be(quarantineAuthAlgId[slot])
         || bytes32(quarantineAuthKeyHash[slot])))
```

**Epoch-boundary snapshot consistency & revocation semantics (no mid-epoch substitution conflict):**
1. **Immutable per-epoch snapshot:** The epoch-start 24-slot snapshot is installed before block 1 of each epoch and is **never mutated mid-epoch**. Because core hash anchors (`0x0012`, `0x0022`) are retired ONLY via epoch-aligned hard forks (which install the new snapshot before the first tx of the fork epoch), runtime quarantine of non-anchor experimental schemes never invalidates the active epoch's anchor authentication snapshot. Normal delegate sub-root key rotations take effect in `CipherRegistry` at the **next epoch boundary**.
2. **Tier and authority guards:** `attestQuarantine` MUST revert unconditionally if `tier == TIER_2_ANCHOR` or if `quarantineAuthAlgId[slot] == 0x0000` (pre-Stage-B classical EIP-191) and `tier == TIER_2_ACTIVE`. At Stage B+, active slots verify pure FIPS 205 signatures under their pinned `ANCHOR_ROLE_SUBROOT_AND_CHECKPOINT` key with 22-byte ASCII context `IoTeX-PQ-Quarantine-v1`.
3. **Submission + finalization revocation re-check:** Each `attestQuarantine` call verifies that `slot`'s signer is not currently revoked in live state, sets bit `(1 << slot)` in `attestedSlotBitmap[schemeId][epoch][quarantineNonce]`, and emits `QuarantineAttested`. Before executing the quarantine transition when the bitmap count reaches `17`, `CipherRegistry` re-checks live non-revocation across all recorded bitmap slots (at most 24 slots): any slot revoked since its earlier submission is cleared from the bitmap and decremented from the count so a revoked delegate never contributes to finalization. Only when **17 currently unrevoked valid slots** remain in the same `epoch` does `CipherRegistry` increment `quarantineNonce` and transition `schemeId` to `TIER_3_QUARANTINED` (`quarantineEpoch = epoch`). Partial `< 17` bitmaps expire automatically at epoch end.

---

### 6. BunkerNet Hub and Pluggable PQ Consensus Subnets

#### 6.1 Architecture: Star-Topology PQ Hub & Subnets

A single shared validator set (e.g., 24 delegates) cannot simultaneously run N mutually incompatible experimental consensus signature schemes without risking liveness or consensus divergence. `BunkerNet` solves this via a **Hub-and-Subnets star topology** inspired by light-client-verified hub architectures (Polkadot Relay-Chain ring / Cosmos Hub IBC `08-wasm` star topology), tailored specifically for post-quantum cryptography R&D:

```text
+-----------------------------------+                     +-----------------------------------+
| Subnet 0x9001  [ACTIVE]           |                     | Subnet 0x9002  [ACTIVE]           |
| CompactMQ-GF256 (Sidecar SDK)     |                     | Alice WOTS-Quorum                 |
| SubnetInboxOutbox (depth-32 tree) |                     | Sender: RV64IM WOTS (Type 0x06)   |
+----------+-------------+----------+                     +----------+-------------+----------+
           |             ^                                           |             ^
  VerifyQC |             | Hub Anchor                       VerifyQC |             | Hub Anchor
 (128B+qc) |             | (SLH-DSA 0x0012                 (128B+qc) |             | (SLH-DSA 0x0012
           v             |  via 0x64000B)                   + srcSeq v             |  via 0x64000B)
      +---------------------------------------------------------------------------------+
      |                       BunkerNet Hub (EVM 4691 / Native 3)                       |
      |                    IIP-66 Roll-DPoS Anchor (SLH-DSA / XMSS)                     |
      |                                                                                 |
      |  LightClientRegistry  ---> 0x67000C RV64IM Sandbox (Mode B Raw-Frame VerifyQC)  |
      |                            50M Break Lane for 1-tx submitFraudProof             |
      |                                                                                 |
      |  SubnetEscrowRouter   ---> Escrow Firewall: totalOut(s) <= totalEscrowed(s)     |
      |                            PQ-ICM Route: 0x9002 (srcSeq) -> Hub (hubSeq) -> ... |
      |                                                                                 |
      |  Hegota Accounts      ---> Type 0x06 FrameTx / 0xef0101 / 0x64000B              |
      |                            RV64IM <-> NIST <-> ECDSA (shared 20-byte 0x space)  |
      +---------------------------------------------------------------------------------+
           ^                                                         ^             |
           |  [X] FIREWALL BLOCKED                          VerifyQC |             | Hub Anchor
      1-tx X  (checkpoints & escrow halted;                (128B+qc) |             | + PQ-ICM Claim
FraudProof |   bounty paid; zero contagion)                          |             v (hubSeq, Merkle)
+----------+------------------------+                     +----------+-------------+----------+
| Subnet 0x9004  [QUARANTINED]      |                     | Subnet 0x9003  [ACTIVE]           |
| Canary-Trunc16 (Red-Team Target)  |                     | Bob WOTS-Quorum                   |
| Conflicting headers -> Halted     |                     | Recipient: ML-DSA / ECDSA         |
+-----------------------------------+                     +-----------------------------------+
```

```mermaid
sequenceDiagram
    autonumber
    participant Alice as Alice Account<br/>(RV64IM WOTS on Subnet 0x9002)
    participant SubA as Alice Subnet<br/>(SubnetInboxOutbox)
    participant HubLC as BunkerNet Hub<br/>(LightClientRegistry + 0x67000C)
    participant HubER as BunkerNet Hub<br/>(SubnetEscrowRouter Firewall)
    participant SubB as Bob Subnet<br/>(SubnetInboxOutbox + 0x64000B)
    participant Bob as Bob Account<br/>(ML-DSA / ECDSA on Subnet 0x9003)

    Alice->>SubA: sendToSubnet(dst=0x9003, Bob, amt) [locks local test-IOTX, srcSeq]
    SubA->>HubLC: submitCheckpoint(0x9002, height, outboxRoot, qcBytes)
    Note over HubLC: Verifies Alice QC inside RV64IM 0x67000C<br/>Updates Live Scorecard & verifiedOutboxRoot
    HubLC-->>HubER: verifiedOutboxRoot[0x9002][height]
    SubA->>HubER: routeCrossSubnetTransfer(src=0x9002, dst=0x9003, srcSeq, merkleProof)
    Note over HubER: Checks processedSrcPacket == false &<br/>escrowBalance[0x9002] >= amt (Escrow Firewall)<br/>Allocates hubSeq, appends hubPacketRoot
    HubER->>SubB: updateHubCheckpoint(hubHeight, hubPacketRoot, slhDsaSig)
    Note over SubB: Verifies SINGLE Hub anchor<br/>(SLH-DSA-SHA2-192s via 0x64000B)
    SubB->>Bob: claimInbound(hubHeight, hubSeq, merkleProof) -> credits Bob directly
```

* **BunkerNet Hub (`4691` / `3`):** Runs conservative, hash-based `IIP-66` Roll-DPoS consensus (`SLH-DSA-SHA2-192s` / `XMSS` anchors). The Hub hosts `LightClientRegistry` (verifying every subnet's Quorum Certificates inside the deterministic `RV64IM` sandbox `0x67000C`), `SubnetEscrowRouter` (enforcing zero-inflation cross-subnet asset routing), and the live public scorecard.
* **Pluggable PQ Consensus Subnets (`4692`, `4693`, ...):** Independent Roll-DPoS / BFT chains operated by cryptography researchers or community teams. Each subnet runs its own validator committee and any experimental post-quantum consensus signature scheme (multivariate, lattice, hash-based, aggregate, or canary). Subnets do **not** need to know about or trust one another's cryptography: every subnet verifies **only BunkerNet Hub's single native hash-based anchor** (`SLH-DSA-SHA2-192s`, `0x0012`) via `0x64000B`.

#### 6.2 `LightClientRegistry` (Permissionless PQ Light-Client Hub, Live Scorecard, & 1-Tx Fraud Proofs)

`LightClientRegistry` is deployed on BunkerNet Hub and allows any researcher to register an experimental PQ consensus subnet permissionlessly without Hub governance or a Hub hard fork:

1. **Permissionless Registration (`registerSubnet`):**
   * Parameters: `(name, algFamily, rv64imVerifyQC, committeeRoot, thresholdNum, thresholdDen, targetBlockMs, maxVerifyGas)` with optional `msg.value` initial red-team bounty.
   * Validation: `bytes(name).length > 0`, `0 < rv64imVerifyQC.length <= MAX_MODULE_BYTES` (`40,960` bytes for single-tx registration within the `49,152`-byte external execution-data cap; contract storage/VM allows up to `SUBNET_MAX_VERIFIER_CODE_BYTES = 65,536` bytes for future chunked upload; MUST be 4-byte aligned), `committeeRoot != bytes32(0)`, `0 < thresholdNum <= thresholdDen <= 64`. If `maxVerifyGas == 0`, defaults to `SUBNET_DEFAULT_MAX_VERIFY_GAS` (`20,000,000`); MUST reject `maxVerifyGas > MAX_VERIFY_GAS_BUNKERNET` (`25,000,000`). Assigns sequential `subnetId >= FIRST_SUBNET_ID` (`0x9001`), stores `keccak256(rv64imVerifyQC)` and bytecode, and sets status `ACTIVE`.
   * Anyone may increase a subnet's red-team bounty via `addBounty(subnetId)` while the subnet is `ACTIVE`.
2. **Canonical `VerifyQC` Frame (`encodeQCFrame`, `128 + len(qcBytes)` bytes, Raw-Frame Mode B):**
   ```text
   [0..32)    committeeRoot  (bytes32)
   [32..36)   subnetId       (uint32_be)
   [36..44)   height         (uint64_be)
   [44..52)   round          (uint64_be)
   [52..84)   blockHash      (bytes32)
   [84..116)  outboxRoot     (bytes32)
   [116..124) bitmap         (uint64_be)
   [124..128) qcLen          (uint32_be)
   [128..)    qcBytes        (raw scheme-specific QC bytes)
   ```
   Standard reference `VerifyQC` binaries bind all header fields via:
   ```text
   VoteDigest = SHA256("BunkerNet-QC-v1" || frame[0..124])
   ```
   *(Cross-Hub replay hygiene: `committeeRoot` commits to the subnet's committee public keys and SHOULD bind the target Hub's `evmChainId` in multi-Hub deployments so checkpoints cannot be replayed across distinct Hubs sharing the same sequential `subnetId`.)*
   `LightClientRegistry` invokes `0x67000C.execute(rv64imVerifyQC, frame, info.maxVerifyGas)` in **Raw-Frame Mode B** (§3.2(4)) via `STATICCALL`, copying `frame` verbatim into `[0x21000..)` without a 32-byte selector wrapper. Because `0x67000C` enforces `len(frame) <= MAX_SANDBOX_INPUT_BYTES` (`12,288` bytes), `qcBytes` MUST be `<= 12,160` bytes.
3. **Checkpoint Submission, Sandbox Budget, & Live On-Chain Scorecard (`submitCheckpoint`):**
   * Requires `status == ACTIVE`, strict monotonic progression `height > finalizedHeight`, zero upper unused bits (`thresholdDen == 64 || (bitmap >> thresholdDen) == 0`), and quorum `popcount64(bitmap) >= thresholdNum`.
   * Reserves `1 * info.maxVerifyGas` from the `100M` ordinary block sandbox pool (§3.2(5)), executes `VerifyQC` inside `0x67000C`, refunds unused headroom, keeps `gasUsed` debited on revert/trap, and reverts with `InvalidQCProof` unless `success && valid`.
   * Records `finalizedHeight = height`, `verifiedBlockHash[subnetId][height] = blockHash`, `verifiedOutboxRoot[subnetId][height] = outboxRoot`, and updates live on-chain telemetry: `totalCheckpoints`, `totalQCBytes`, `minQCBytes`, `maxQCBytes`, `lastQCBytes`, `lastVerifyGas`, and `lastCheckpointTime`.
4. **Equivocation Fraud Proof (`commitFraudProof` + `revealFraudProof` & 1-Tx Emergency `submitFraudProof`), Break-Lane Reservation, & Instant Quarantine:**
   * Reserves `2 * info.maxVerifyGas` (`<= 50,000,000` gas) from `RESERVED_BREAK_SANDBOX_GAS` (§3.2(5)), guaranteeing a valid subnet equivocation proof cannot be starved by ordinary checkpoint or arena traffic.
   * **Front-run-proof bounty claim (`commitFraudProof` -> `revealFraudProof`):** To prevent mempool/MEV bots from stealing a red-teamer's bounty by copying their fraud-proof calldata, bounty claimants first call `commitFraudProof(subnetId, commitHash)` committing `keccak256(abi.encode("IOTEX_BUNKERNET_FRAUD_COMMIT_V1", subnetId, prover, height, roundA, blockHashA, outboxRootA, bitmapA, keccak256(qcA), roundB, blockHashB, outboxRootB, bitmapB, keccak256(qcB), salt))`, wait `FRAUD_COMMIT_MIN_DELAY = 2` blocks (expiring after `FRAUD_COMMIT_EXPIRY = 128` blocks), and call `revealFraudProof(...)`. Upon verifying two conflicting valid QCs (`validA && validB`) at the same `(subnetId, height > 0)` (`blockHashA != blockHashB || outboxRootA != outboxRootB`), `LightClientRegistry` follows Checks-Effects-Interactions: transitions `status` to terminal `QUARANTINED`, zeroes `bountyBalance`, emits `SubnetQuarantined`, and transfers the full bounty to `msg.sender`.
   * **1-tx emergency quarantine (`submitFraudProof`):** Any observer may still submit two conflicting valid QCs directly in 1 transaction to immediately quarantine a broken subnet without waiting for the 2-block commit delay; to eliminate MEV front-running profit, uncommitted 1-tx submissions burn `bountyBalance` to `0x000000000000000000000000000000000000dEaD` (0 payout to `msg.sender`).
   * **Registration bounds:** `registerSubnet` enforces `rv64imVerifyQC.length <= MAX_MODULE_BYTES` (`40,960` B), `rv64imVerifyQC.length % 4 == 0`, and `SetupGas(len, 128) <= maxVerifyGas <= MAX_VERIFY_GAS_BUNKERNET` (`25,000,000` gas).
   * **Quarantine & in-flight packet disposition (`bounceTransfer`):** Quarantine immediately halts all new `submitCheckpoint`, `depositToSubnet`, `routeCrossSubnetTransfer` (as `src` OR `dst`), and `withdrawToHub` calls touching `subnetId` (reverting with `SubnetQuarantinedOrInactive`). Packets that were *already* verified and committed into `currentHubPacketRoot` *prior* to quarantine remain claimable on honest destination subnets via `claimInbound` (their escrow already moved before quarantine). In-flight outbound packets from an `ACTIVE` source subnet targeting a quarantined/unregistered destination subnet can be refunded back to the original sender on `srcSubnetId` via `SubnetEscrowRouter.bounceTransfer(...)`, preventing permanent fund lockup on healthy source subnets while keeping the quarantined subnet's own pending funds frozen with zero socialized loss.

#### 6.3 `SubnetEscrowRouter` & `SubnetInboxOutbox` (Star-Topology PQ-ICM Escrow Firewall)

Cross-subnet value movement (e.g., `Alice Subnet -> Hub -> Bob Subnet`) uses two deterministic contracts connected by canonical fixed-depth (`SUBNET_MERKLE_DEPTH = 32`) incremental binary Merkle trees (`O(32)` hashes per packet, constant storage growth regardless of history size):

1. **Canonical Depth-32 Incremental Binary Merkle Accumulator & Packet Leaf Encoding:**
   * **Leaf commitment (identical on Hub & Subnets, 192-byte ABI encoding):**
     ```text
     packetLeaf(srcSubnetId, dstSubnetId, seq, sender, recipient, amount) =
         keccak256(abi.encode(srcSubnetId, dstSubnetId, seq, sender, recipient, amount))
     ```
     (`srcSubnetId == 0` denotes a Hub deposit; `dstSubnetId == 0` denotes a withdrawal back to Hub.)
   * **Independent Sequence Counters (`srcSeq` vs. `hubSeq`):** Sequence numbers are strictly 1-indexed (`seq == 0` reverts). On a source subnet (`SubnetInboxOutbox`), `nextOutboxSeq` starts at `1` and assigns `srcSeq` at leaf index `srcSeq - 1`. When Hub (`SubnetEscrowRouter`) routes a cross-subnet transfer, it verifies the source leaf containing `srcSeq` at index `srcSeq - 1`, allocates a **new Hub-local sequence `hubSeq = nextHubSeq++`** (starting at `1`), and appends the **rewritten Hub-routed leaf** `packetLeaf(srcSubnetId, dstSubnetId, hubSeq, sender, recipient, amount)` at leaf index `hubSeq - 1` into `currentHubPacketRoot`. Destination subnets verify `packetLeaf(srcSubnetId, subnetId, hubSeq, sender, recipient, amount)` at index `hubSeq - 1` against `verifiedHubPacketRoot[hubHeight]`.
   * **Internal Nodes, Empty Constants, & Verification:** Let `Z_0 = bytes32(0)` and `Z_{i+1} = keccak256(abi.encodePacked(Z_i, Z_i))` for `i = 0..31`; the empty tree root is `Z_32`. Every internal node hashes its 64-byte concatenation `keccak256(abi.encodePacked(left, right))` (distinct in length from 192-byte leaves). Inserting at `index >= 2^32` reverts with `MerkleTreeFull`. Proof verification requires `proof.length == 32` and `leafIndex < 2^32`; for level `l = 0..31`, if `((leafIndex >> l) & 1) == 0` then `cur = keccak256(abi.encodePacked(cur, proof[l]))`, else `cur = keccak256(abi.encodePacked(proof[l], cur))`; proof passes iff `cur == expectedRoot`.
2. **Hub-Side `SubnetEscrowRouter` (Zero-Inflation Escrow Firewall & Consume-Once Replay):**
   * Maintains net balance `escrowBalance[subnetId]` and consume-once replay map `processedSrcPacket[keccak256(abi.encodePacked(srcSubnetId, srcSeq))]`. Let `totalEscrowed(subnet)` denote gross inflows (`cumulativeHubDeposits(subnet) + cumulativeInboundRoutes(subnet)`) and `totalOut(subnet)` denote gross outflows (`cumulativeOutboundRoutes(subnet) + cumulativeHubWithdrawals(subnet)`), so `escrowBalance[subnet] == totalEscrowed(subnet) - totalOut(subnet)`.
   * **Hub Conservation Equation:** Across every successful transition,
     ```text
     address(router).balance == sum_{s} escrowBalance[s]
     ```
   * **Deposit (`depositToSubnet(dstSubnetId, recipient)`):** Requires `registry.isActive(dstSubnetId)` and `msg.value > 0`; increments `escrowBalance[dstSubnetId] += msg.value`, allocates `hubSeq = nextHubSeq++`, and appends `packetLeaf(0, dstSubnetId, hubSeq, msg.sender, recipient, msg.value)` to `currentHubPacketRoot`.
   * **Cross-Subnet Route (`routeCrossSubnetTransfer`):** Requires `amount > 0`, `srcSeq > 0`, `srcSubnetId != 0`, `dstSubnetId != 0`, `srcSubnetId != dstSubnetId`, both subnets `ACTIVE`, nonzero `outboxRoot = registry.verifiedOutboxRoot(srcSubnetId, srcHeight)`, valid depth-32 Merkle proof for `packetLeaf(srcSubnetId, dstSubnetId, srcSeq, sender, recipient, amount)` at `srcSeq - 1`, and **`processedSrcPacket[packetId] == false`** (reverting `PacketAlreadyProcessed` if already set). Marks `processedSrcPacket[packetId] = true`, enforces the **Escrow Firewall invariant**:
     ```text
     totalOut(subnet) <= totalEscrowed(subnet)   <==>   escrowBalance[srcSubnetId] >= amount
     ```
     (reverting `EscrowFirewallExceeded` otherwise), updates `escrowBalance[srcSubnetId] -= amount` and `escrowBalance[dstSubnetId] += amount`, allocates `hubSeq = nextHubSeq++`, and appends `packetLeaf(srcSubnetId, dstSubnetId, hubSeq, sender, recipient, amount)` to `currentHubPacketRoot`.
   * **Destination-Quarantine Bounce Recovery (`bounceTransfer`):** If `srcSubnetId` is `ACTIVE` and `dstSubnetId` is quarantined or unregistered (`!registry.isActive(dstSubnetId)`), anyone may prove an unconsumed source outbox leaf `(srcSubnetId, dstSubnetId, srcSeq, sender, recipient, amount)` against `verifiedOutboxRoot[srcSubnetId][srcHeight]`. `bounceTransfer` marks `processedSrcPacket[packetId] = true`, keeps `escrowBalance[srcSubnetId]` intact (verifying `>= amount`), allocates `hubSeq = nextHubSeq++`, and appends a return Hub leaf `packetLeaf(dstSubnetId, srcSubnetId, hubSeq, sender, sender, amount)` so `sender` reclaims their locked funds on `srcSubnetId` via `SubnetInboxOutbox.claimInbound`.
   * **Hub Withdrawal (`withdrawToHub`):** Requires `amount > 0`, `srcSeq > 0`, `registry.isActive(srcSubnetId)`, nonzero `outboxRoot`, valid depth-32 Merkle proof for `packetLeaf(srcSubnetId, 0, srcSeq, sender, recipient, amount)` at `srcSeq - 1`, and **`processedSrcPacket[packetId] == false`** (reverting `PacketAlreadyProcessed` if already set). Follows strict Checks-Effects-Interactions: sets `processedSrcPacket[packetId] = true`, enforces and debits `escrowBalance[srcSubnetId] -= amount`, emits `WithdrawnToHub`, and transfers `amount` to `recipient` (reverting `TransferFailed` and atomically rolling back all state, including `processedSrcPacket`, if the external transfer fails).
3. **Subnet-Side `SubnetInboxOutbox` (Single Hub Anchor Light Client & Local Liquidity Reserve):**
   * **Hub Anchor Provisioning, Context, & Finality:** Deployed with immutable `(subnetId, hubAnchorAlgID = 0x0012 [SLH-DSA-SHA2-192s], hubAnchorPubKey)`. In the initial BunkerNet profile, `hubAnchorPubKey` is a dedicated per-Hub `SLH-DSA-SHA2-192s` checkpoint anchor key (preventing cross-Hub replay; multi-node production-mirror deployments MAY upgrade to a `17/24` `IIP-66` epoch checkpoint aggregator verifier; rotating the Hub anchor deploys/migrates the subnet inbox contract). Relayers MUST submit checkpoints only for finalized Hub blocks (`hubHeight <= Hub.finalizedBlock()`).
   * **Outbox (`sendToSubnet(dstSubnetId, recipient)`):** Requires `msg.value > 0` and `dstSubnetId != subnetId`; locks `msg.value` inside `address(inboxOutbox).balance`, allocates `srcSeq = nextOutboxSeq++`, and appends `packetLeaf(subnetId, dstSubnetId, srcSeq, msg.sender, recipient, msg.value)` to `currentOutboxRoot`, which the subnet commits in `CheckpointHeader.outboxRoot`.
   * **Hub Anchor Verification (`updateHubCheckpoint`):** Enforces strict monotonicity `hubHeight > latestHubHeight`, computes:
     ```text
     digest = SHA256("IoTeX-BunkerNet-HubCheckpoint-v1" || uint64_be(hubHeight) || bytes32(hubHeaderHash) || bytes32(hubPacketRoot))
     ```
     and `STATICCALL`s `0x64000B` using version `0x02`, `algID = hubAnchorAlgID`, **`ctxLen = 0`** (empty FIPS 205 context; domain separation is bound inside `digest`), `pk = hubAnchorPubKey`, `msg = digest`, and `sig = hubAnchorSig`. On valid `1` return, stores `latestHubHeight = hubHeight`, `verifiedHubHeaderHash[hubHeight]`, and `verifiedHubPacketRoot[hubHeight]`.
   * **Inbound Claim & Local Liquidity Reserve (`claimInbound`):** Because experimental subnets do not grant EVM contracts arbitrary native-coin mint authority, `SubnetInboxOutbox` operates as a **prefunded local test-unit liquidity reserve** (seeded via genesis/constructor funding, operator replenishments via `receive() external payable`, and locked `sendToSubnet` transfers), maintaining:
     ```text
     address(inboxOutbox).balance == initialReserve + cumulativeReserveTopUps + cumulativeOutboundLocks - cumulativeInboundClaims >= 0
     ```
     `claimInbound` requires `amount > 0`, `hubSeq > 0`, **`claimedHubSeq[hubSeq] == false`** (reverting `AlreadyClaimed` if set), nonzero `verifiedHubPacketRoot[hubHeight]`, valid depth-32 Merkle proof for `packetLeaf(srcSubnetId, subnetId, hubSeq, sender, recipient, amount)` at `hubSeq - 1`, and `address(inboxOutbox).balance >= amount` (otherwise reverting `InsufficientLiquidity` without setting `claimedHubSeq`, allowing retry once the local test-unit reserve is topped up). Following CEI, it sets `claimedHubSeq[hubSeq] = true`, emits `InboundClaimed`, and transfers `amount` directly to `recipient` (rolling back `claimedHubSeq` on `CreditFailed`)—regardless of whether `recipient` uses an `RV64IM` arena cipher, NIST `ML-DSA`/`SLH-DSA`, or classical ECDSA.

#### 6.4 Two Participation Tracks, 4-Function Subnet SDK, Isolated Sidecar, and Reference Profiles

`BunkerNet` supports two participation tracks for consensus researchers:

* **Track A — Community Bring-Your-Own-Nodes Subnet (Permissionless):** Any researcher or lab spins up their own subnet nodes (local or cloud), implements the standard 4-function SDK, compiles `VerifyQC` to `RV64IM`, registers on Hub (`LightClientRegistry`), and runs live checkpoints and cross-subnet transfers immediately with zero scheduling bottleneck.
* **Track B — Official 24-Node Wind Tunnel Trial (Scheduled):** Track A subnets that sustain clean on-chain scorecard telemetry with zero fraud proofs may be scheduled onto IoTeX's 24-node official testbed for controlled WAN latency and throughput benchmarking prior to entering the non-automatic Canary/Mainnet graduation gate (§2.3).

**Standard 4-Function Subnet SDK (`ConsensusCryptoPlugin`) & Isolated Unix-Socket Sidecar:**
To ensure `iotex-core` subnet nodes never link untrusted third-party cryptography in-process (preventing memory corruption, panics, or host-state leaks in node binaries), experimental consensus plugins run as a separate OS process communicating with the subnet node over a line-delimited JSON-RPC Unix domain socket:

| Method | Role |
| :--- | :--- |
| `bunkernet_info` | Returns plugin metadata (`name`, `algFamily`, `thresholdNum`, `thresholdDen`, `targetBlockMs`, `maxVerifyGas`, `verifyQCBin`) |
| `bunkernet_signVote` | Signs a canonical `CheckpointHeader` for validator index `valIdx` |
| `bunkernet_aggregateQC` | Combines threshold validator votes into compact `qcBytes` |
| `bunkernet_verifyQC` | Verifies `(header, qcBytes)` via the exact `RV64IM` verifier binary |

Researchers scaffold, test locally against the exact Hub `RV64IM` engine, run the sidecar, register on Hub, and inspect the live leaderboard via `bunkernet-cli` (`init`, `test`, `sidecar`, `register`, `scorecard`).

**Public Reference Subnet Profiles (Verified on Live 3-Chain Hub + Subnets E2E):**
The reference implementation ships three public-safe `RV64IM` `VerifyQC` profiles to validate the Hub + Subnet pipeline end-to-end:

| Profile | `RV64IM` Binary | Reference `qcBytes` | Measured `RV64IM` Gas | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `CompactMQ-UOV-GF256` | `12,356` B | `2,247` B | `~4.69M` gas | Unbalanced (`V=30, O=10, M=10`) multi-key UOV over `GF(256)` with per-validator Merkle-bound `P3_i` keys (zero single-aggregator trust) |
| `XMSS-w16-Merkle-Quorum` | `13,608` B | `7,406` B | `~11.95M` gas | Conservative stateful hash-based XMSS (`2^8` one-time WOTS-`w=16` leaves per validator, 1-to-1 height-bound leaf index, zero WOTS key reuse) |
| `Canary-Trunc16-RedTeam` | `7,104` B | `32` B | `~168K` gas | Intentionally weak 16-bit truncated digest canary validating `commitFraudProof` + `revealFraudProof` quarantine & bounty payout |

---

## Rationale

* **Why a Hub-and-Subnets star topology instead of running all experimental consensus algorithms on one 24-node validator set?** Running N experimental consensus schemes on a single committee serializes R&D and risks breaking shared liveness. By keeping BunkerNet Hub on conservative hash-based `IIP-66` consensus and letting researchers attach permissionless subnets verified via `RV64IM` `VerifyQC` inside `LightClientRegistry`, multiple schemes compete concurrently with verifiable on-chain telemetry while every subnet only has to verify one Hub light client (`SLH-DSA-SHA2-192s` via `0x64000B`).
* **Why an Escrow Firewall (`totalOut(subnet) <= totalEscrowed(subnet)`) and isolated Unix-socket Sidecar?** Experimental consensus ciphers are expected to break under cryptanalysis. The Escrow Firewall caps any broken subnet's blast radius strictly to its own escrowed test balance (zero cross-subnet contagion), while hosting third-party signing/aggregation code in an isolated Unix-domain-socket sidecar keeps `iotex-core` node processes clean and crash-isolated.
* **Why adopt Hegotá (`Type 0x06 FrameTx` + `0xef0101`) for cross-cipher accounts alongside `PluggableCipherAccount`?** Aligning BunkerNet's primary account profile with `IIP-64`'s Ethereum Hegotá format lets accounts using completely different ciphers (`RV64IM` arena, NIST `ML-DSA`/`SLH-DSA`, classical ECDSA) share one `0x` address space and interoperate seamlessly with standard wallets and dApps, while keeping `PluggableCipherAccount` available for `ERC-4337` and `PubKey-ID` cached-key experiments.
* **Why a pure experimental `BunkerNet` spec without a Mainnet VM or economic league?** Keeping `RV64IM` execution, subnet light clients, and open bounties strictly on zero-value `BunkerNet` eliminates production VM attack surface, removes premature tokenomic/constitutional commitments from Mainnet governance, and aligns 100% with [IIP-63](./iip-63.md)'s Two-Track Architecture: experiment freely on `BunkerNet`, audit and soak winners on Canary Testnet, and upgrade Mainnet conservatively.
* **Why `200M` block / `150M` tx EVM gas, `150M / 100M / 50M` sandbox budgets, and `40 KiB` max module size?** Dedicated `BunkerNet` genesis EVM gas limits (`200M` block, `150M` tx, independent of Mainnet's 25M Wake limit) paired with `100M` ordinary (`4 * 25M`) and `50M` reserved (`2 * 25M`) sandbox budgets make worst-case 4-call signature vault creation and 2-call hash collision proofs strictly reachable in a single transaction and block; capping `MAX_MODULE_BYTES = 40 KiB` keeps single-tx upload within IoTeX's 48 KiB execution-data cap.
* **Why remove delegate-canary payout vaults and epoch-expiring challenges?** A single dishonest delegate could sign its own canary target to win a bounty without cryptanalysis, and 1-hour epoch expiry prevented testing ciphers against multi-hour or multi-month attacks. Multi-month vault locks (`>= 30 days`) decoupled from epochs provide honest long-horizon challenge targets.
* **Why top-level (`callDepth == 0`) commits/reveals and `G_SETTLE_RESERVE = 250,000`?** Enforcing `callDepth == 0` on `revealBreak` and `proveHashCollision` stops outer wrapper contracts from reverting failed-reveal penalties; enforcing `callDepth == 0` on `commitBreak` as well prevents contract accounts from locking bonds they can never reveal; retaining `G_SETTLE_RESERVE = 250,000` gas prevents top-level OOG after a failing sandbox call from rolling back the 10% slash and 12-block cooldown.
* **Why stateless-only `PluggableCipherAccount` and one-way anchor recovery?** Stateful/OTS schemes have subtle revert and key-reuse pitfalls requiring a dedicated design, and allowing a non-anchor active key to replace an anchor recovery key violates the one-way anchor hierarchy.

---

## Backwards Compatibility

* **Zero Mainnet impact:** `IIP-67` introduces no Mainnet hard fork, no Mainnet state changes, and no Mainnet precompiles. IoTeX Mainnet (`4689`) and Canary Testnet (`4690`) remain completely unaffected.
* **Standalone `BunkerNet` genesis (`Height >= 1`):** All `IIP-67` components activate from genesis block 1 on `BunkerNet` (`EVM 4691` / `Native 3`), sharing the unified `uint16` algorithm ID namespace with `IIP-64` and fixed 24-slot epoch snapshots with `IIP-66`.

---

## Test Cases

Implementations MUST pass these normative conformance tests on `BunkerNet` before genesis launch:

1. **`RV64IM` sandbox, genesis EVM gas limits, & block budgets (§2.2, §3.2):** Verify `BUNKERNET_BLOCK_GAS_LIMIT = 200,000,000` and `MAX_TX_GAS_BUNKERNET = 150,000,000` on `BunkerNet`; verify `DIV`/`DIVU`/`REM`/`REMU` (including zero divisor, `INT64_MIN / -1`, and all `W` sign-extension forms) across `amd64` and `arm64`; verify `a1 == inputLength`, immediate trap on every opcode outside the 63-mnemonic whitelist (`FENCE`, `EBREAK`, non-`NOP` `HINT`s, reserved shifts, compressed ops, `a0 > 1`), and `HASH` `a0 == 1` requirement (`a0 == 0` never accepted as digest). Verify `MAX_MODULE_BYTES = 40,960` passes single-tx registration (`40,964` reverts), worst-case 4-call signature vault creation (`100M`) fits in the ordinary pool and a single `BunkerNet` tx/block, worst-case 2-call hash collision proof (`50M`) fits in `RESERVED_BREAK_SANDBOX_GAS` when the `100M` ordinary pool is saturated, reverted calls retain `gasUsed` against the block sandbox budget, `MAX_SANDBOX_DEFER_ATTEMPTS_PER_BLOCK = 16`, and `breakLaneCongestedBlocks` caps pause at `1,440` (`2,880`-block hard expiry wall).
2. **Registration & idle reclamation (§3.1, §3.3):** Enforce `ARENA_REGISTRATION_BOND`, `24`-block sender cooldown, `<= 2`/block and `<= 8`/epoch caps, `64 + pubKeyMaxBytes + sigMaxBytes <= 12,288` for `SIGNATURE`, zero bounds/flags for `HASH`, and `reclaimIdleArenaScheme` after `1,036,800` blocks (30 days at 2.5 s) burning 50% to `BURN_SINK`, crediting 10% caller / 40% registrant, and returning the ID to the free pool.
3. **Stateless `PluggableCipherAccount` & `PubKey-ID` cache (§3.4, §3.5):** Verify rejection of `FLAG_STATEFUL` schemes in both `registerPubKey` and `PluggableCipherAccount`, dedicated `CREATE2` `EIP-1167` contract deployment (no `EIP-7702` PQ-secure path), `ERC-7201` slot isolation, strict `recoveryNonce` isolation, mandatory `TIER_2_ANCHOR` recovery key when active scheme is non-anchor, and absence of any non-anchor recovery-replacement path. Verify single-tx `registerPubKey` for `43,576`-byte compressed UOV (`9,464,144` registry gas) and `45,056`-byte max key (`9,783,696` gas), `64 KiB`/block cap, flat-blob storage parity, and `verifyByKeyId` equivalence with `0x64000B`.
4. **Bounties, top-level anti-revert, `G_SETTLE_RESERVE`, & conservation (§4):** Verify precommitted finalized anchors (`R + 24`, age `1..256`), 4-call signature and 3-call hash creation sanity checks, multi-epoch vault persistence across epoch boundaries without expiry, `VAULT_LOCAL` isolation (`0x01`, `0x03` never quarantine scheme), `SCHEME_WIDE` auto-quarantine (`0x02`, `0x04`), top-level `callDepth == 0` enforcement rejecting contract-wrapped `commitBreak`, `revealBreak`, and `proveHashCollision` before sandbox execution, `G_SETTLE_RESERVE = 250,000` gas pre-check and `min(maxVerifyGas, gasleft() - G_SETTLE_RESERVE)` forwarding ensuring a tight-gas failing reveal commits the `10%` slash + `12`-block cooldown without top-level OOG rollback, locked awards until `lockUntilBlock`, anti-sniping `depositBlock < winningCommitBlock`, and exact `D = B + E + U + A_bond + C + P` conservation across all transitions.
5. **Quarantine & snapshot consistency (§5):** Verify immutable 24-slot `validatorSetHash`, `attestQuarantine` unconditional revert on `TIER_2_ANCHOR` and on `TIER_2_ACTIVE` under `0x0000`, live-revocation re-check at the 17th attestation clearing any mid-epoch revoked slot before finalizing, epoch-end bitmap expiry, and `quarantineEpoch` immutability.
6. **Hub & Subnets, Escrow Firewall, Cross-Cipher Hegotá Accounts, & Mainnet Isolation (§3.2, §3.4.1, §6):** Verify `DELEGATECALL` and `CALLCODE` rejection on stateful precompiles `0x670001` and `0x670002`, `MAX_SANDBOX_INPUT_BYTES = 12,288` enforcement on `0x67000C.execute`, and strict Mainnet/Atlantic isolation (`EnableBunkerNet == false` leaves `0x670001`/`0x670002`/`0x67000C` unmounted and rejects `0x8000..0xFFFF` in `0x64000B`). Verify end-to-end `LightClientRegistry` registration (`0x9001+`), bitmap bounds (`thresholdDen <= 64`, unused high bits rejected), `RV64IM` `VerifyQC` checkpoint telemetry, 1-tx `submitFraudProof` quarantine + bounty payout on conflicting headers, `SubnetEscrowRouter` zero-inflation firewall (`EscrowFirewallExceeded` when a subnet attempts to route more than its escrowed balance, and quarantine rejection), depth-32 incremental Merkle proof verification across `SubnetEscrowRouter` and `SubnetInboxOutbox` (`SLH-DSA-SHA2-192s` Hub anchor verification via `0x64000B`), and seamless cross-cipher transfers between `0x8000..0xFFFF` `RV64IM` accounts, `0x0002` `ML-DSA-65` accounts, and classical ECDSA accounts via `BunkerNetProofVerifierAdapter` + `BunkerNetPQAccount`.

---

## Security Considerations

* **Experimental risk containment & Subnet Escrow Firewall:** `BunkerNet` carries zero monetary value and zero consensus coupling to Mainnet. Within `BunkerNet`, the star-topology Escrow Firewall (`totalOut(subnet) <= totalEscrowed(subnet)`) strictly isolates every experimental consensus subnet: even a total cryptographic break or 100% validator collusion on one subnet cannot inflate Hub supply or drain other subnets' escrowed funds, and a single valid conflicting-header `submitFraudProof` transaction immediately quarantines the broken subnet and awards its bounty.
* **Sidecar & precompile isolation:** Experimental subnet cryptography executes in an isolated Unix-domain-socket sidecar process rather than inside `iotex-core` node memory, protecting node stability from third-party crypto crashes. Stateful BunkerNet precompiles (`0x670001`, `0x670002`) reject `DELEGATECALL`/`CALLCODE` frames, and Mainnet Atlantic (`EnableBunkerNet == false`) never mounts BunkerNet precompiles or arena scheme IDs.
* **Sandbox & reveal anti-starvation:** Deterministic metering, dedicated `BunkerNet` genesis EVM limits (`200M` block / `150M` tx), the `150M / 100M / 50M` sandbox budget split, reverted gas retention, top-level `callDepth == 0` enforcement on `commitBreak` / `revealBreak` / `proveHashCollision`, `G_SETTLE_RESERVE = 250,000` settlement gas retention, failed-reveal `10%` slashes and `12`-block cooldowns, and the `2,880`-block hard reveal wall prevent ordinary-traffic starvation, trapped contract-account commits, outer-revert slash evasion, and top-level OOG slash rollback. Paid 16-slot commit queue saturation remains possible until commit expiry; block inclusion remains subject to EVM block gas and proposer behavior.
* **Challenge limitations:** Passing creation sanity tests does not rule out selectively accepting verifiers, and `MODE_SIG_FIXED_MSG_FORGERY` / `MODE_HASH_SECOND_PREIMAGE` creators may know secret keys or weak seeds (hence `VAULT_LOCAL` isolation). Formal cryptanalysis, public source artifacts, and third-party audits remain mandatory before any Mainnet adoption (§2.3).
* **Account boundaries:** Same-`0x` PQ EOAs MUST lock via `EIP-7851` `0xef0101` (`BunkerNetPQAccount.initializeAndLock` or `IIP-64`); un-locked `EIP-7702` (`0xef0100`) EOAs retain classical `secp256k1` authority and are not PQ-secure. `PluggableCipherAccount` deploys strictly as a dedicated `CREATE2` `EIP-1167` contract account for stateless schemes (`flags == 0`).
* **Anchor & transport honesty:** Core hash anchors (`TIER_2_ANCHOR`) are hard-fork-only, preventing runtime governance or mid-epoch snapshot contradictions; every subnet's `SubnetInboxOutbox` relies solely on BunkerNet Hub's conservative `SLH-DSA-SHA2-192s` (`0x0012`) anchor for inbound checkpoint verification. Shipped `go-libp2p` hybrid TLS protects key exchange only; PQ peer identity authentication remains experimental until separately standardized.

---

## Changelog

* **Draft 10 (2026-12-24):** Expanded `BunkerNet` into a **Post-Quantum Hub & Pluggable Consensus Subnets** architecture (§6) and aligned accounts with Hegotá `IIP-64`:
  * Added **§6 BunkerNet Hub & Pluggable PQ Consensus Subnets**: specified `LightClientRegistry` (`0x9001+`, deterministic `RV64IM` `VerifyQC` verification via `0x67000C.execute`, canonical `128-byte + qcBytes` frame, `thresholdDen <= 64` bitmap bounds, live on-chain scorecard telemetry, and 1-tx conflicting-header `submitFraudProof` quarantine + bounty payout), `SubnetEscrowRouter` & `SubnetInboxOutbox` (star-topology zero-inflation Escrow Firewall `totalOut(subnet) <= totalEscrowed(subnet)`, depth-32 `O(log N)` incremental binary Merkle trees, single Hub `SLH-DSA-SHA2-192s` anchor light client via `0x64000B`), Track A (community BYO-nodes) vs. Track B (24-node wind tunnel), the 4-function `ConsensusCryptoPlugin` SDK + isolated Unix-domain-socket JSON-RPC Sidecar (`bunkernet-cli`), and measured public reference telemetry (`CompactMQ-GF256`, `WOTS-w16-Merkle-Quorum`, `Canary-Trunc16-RedTeam`).
  * Aligned §2.2, §3.4, and §4.3 with Hegotá `IIP-64` (`iotexproject/iips#98`, Hegotá `devnet-0` `EIP-8141` `Type 0x06 FrameTx` + `EIP-7851` `0xef0101` + unified `0x64000B`): added §3.4.1 (`BunkerNetProofVerifierAdapter` + `BunkerNetPQAccount`) enabling seamless cross-cipher transfers across `0x8000..0xFFFF` RV64IM, `0x0001..0x7FFF` NIST, and classical ECDSA accounts while retaining `PluggableCipherAccount` (§3.4.2) for `ERC-4337` / `PubKey-ID` experiments and clarifying the BunkerNet-only `PROOF`-frame extension.
  * Hardened §1, §3.2, §4.1, §4.3, §6, Test Cases, and Security Considerations after adversarial specification review: distinguished Structured Cipher ABI v1 vs. Raw-Frame `0x67000C.execute` Mode B, integrated `LightClientRegistry.submitCheckpoint` (ordinary pool) and `submitFraudProof` (`50M` break lane) into block sandbox budgets, tightened `DELEGATECALL`/`CALLCODE` and `MAX_SANDBOX_INPUT_BYTES` guards, specified exact `srcSeq -> hubSeq` leaf rewriting, consume-once replay + CEI rollback rules, separate Hub escrow and subnet liquidity reserve equations, canonical depth-32 Merkle tree constants, in-flight quarantine disposition, and added a pure-text Ethereum-EIP-style Hub & Subnets topology schematic and cross-subnet sequence diagram in §6.1.

* **Draft 9 (2026-12-16):** Clean scope reset aligned 100% with [IIP-63](./iip-63.md) Rev 2 and security review findings: scoped `IIP-67` strictly as the standalone, zero-value `BunkerNet` experimental PQAI testnet (`4691` / `3`) with explicit non-automatic Mainnet graduation gate and dedicated genesis EVM gas limits (`BUNKERNET_BLOCK_GAS_LIMIT = 200M`, `MAX_TX_GAS_BUNKERNET = 150M`); removed the Mainnet economic promotion league, automatic promotion mechanics, and all external staking-bounty dependencies; locked 2.5-second block arithmetic (`1,440` = 1h, `34,560` = 1d, `483,840` = 14d, `1,036,800` = 30d); removed dishonest-delegate canary payout vaults and decoupled challenge horizons from 1-hour epochs; renamed challenge modes accurately (`MODE_SIG_FIXED_MSG_FORGERY`, `MODE_HASH_CANONICAL_SECOND_PREIMAGE`); raised `BunkerNet` sandbox budgets to `150M` block / `100M` ordinary / `50M` reserved break lane and capped `MAX_MODULE_BYTES` at `40 KiB` for single-tx upload; added top-level `callDepth == 0` enforcement on `commitBreak`, `revealBreak`, and `proveHashCollision` plus `G_SETTLE_RESERVE = 250,000` gas retention to prevent trapped contract commits, outer-revert slash rollback, and top-level OOG slash rollback; restricted `PluggableCipherAccount` strictly to stateless schemes (`flags == 0`) deployed as dedicated `CREATE2` `EIP-1167` contract accounts (`EIP-7702` EOAs not supported) with strict one-way anchor recovery; clarified epoch-boundary snapshot immutability, finalization revocation re-checks, and shipped vs. experimental P2P transport status; aligned terminology with *Asset Shelter (`IIP-65`)* and `IIP-64`'s unified `uint16` namespace.
* **Drafts 2–8 (2026-12-04 – 2026-12-11):** Iterative hardening of the `RV64IM` 63-mnemonic sandbox (`0x67000C`), `CipherRegistry` (`0x670001`), flat-blob `PubKey-ID` cache (`"BUNKERNET_PUBKEY_V2"`), `BountyVaultRegistry` (`0x670002`), `VAULT_LOCAL` vs. `SCHEME_WIDE` isolation, `ERC-7201` smart-account storage, and stateful `17/24` `attestQuarantine`.

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
