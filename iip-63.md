```
IIP: 63
Title: IoTeX Post-Quantum & Post-AI (PQAI) Cryptographic Charter and Migration Meta-Proposal
Author: Raullen Chai (@raullenchai), Xinxin Fan (@cryptoxfan)
Discussions-to: https://community.iotex.io/c/governance-proposals
Status: Draft
Type: Process
Created: 2026-12-16
Requires: None
Related: 64, 65, 66, 67
```

## Simple Summary

`IIP-63` is the **umbrella governance charter and meta-proposal** for IoTeX's transition to a Post-Quantum and Post-AI (**PQAI**) Layer-1 blockchain.

Rather than asking token holders and delegates to evaluate four multi-hundred-page technical specifications in isolation, `IIP-63` establishes:

1. **The Three Laws of PQAI Cryptography** — binding engineering invariants that every current and future cryptographic change on IoTeX must obey.
2. **The Four-Pillar Architecture** — a unified map showing how `IIP-66` (Consensus & P2P), `IIP-65` (Assets & Staking), `IIP-64` (Accounts & Wallets), and `IIP-67` (BunkerNet & Forkless Cipher Evolution) fit together without duplicating authority.
3. **The Three-Network R&D Model** — clearly distinguishing **IoTeX Mainnet** (production), **IoTeX Testnet** (production-mirror Canary), and **BunkerNet** (a brand-new, disruptive experimental PQAI Testnet where radical ideas can succeed or fail freely, and only proven technologies are absorbed into Mainnet).
4. **Staged Rollout & Governance Scope** — separating zero-fork operational hardening (shipping immediately) from independently audited, independently activated Mainnet hard forks, and defining exactly what a community vote on `IIP-63` ratifies.

---

## Motivation

For the past forty years, deployed cryptography was treated like concrete: pick an elliptic curve once through a multi-year standards process and leave it untouched for decades. That operating model has broken on two fronts at once:

1. **Quantum threat compression (Post-Quantum):** Resource estimates for breaking 256-bit elliptic-curve discrete logarithms (`secp256k1`, `BLS12-381`, `BN254`) have dropped by more than an order of magnitude, putting exposed public keys and long-lived staking/validator identities at structural risk.
2. **AI-accelerated cryptanalysis and software exploitation (Post-AI):** Frontier AI compresses both vulnerability discovery and cryptanalytic iteration from decades to days. Newly standardized algebraic primitives (such as structured lattices) carry non-trivial black-swan risk even when believed quantum-resistant.

IoTeX has already produced four deep technical specifications (`IIP-64`, `IIP-65`, `IIP-66`, `IIP-67`) addressing accounts, staked assets, Roll-DPoS consensus, and continuous cipher evolution. However, four standalone specifications create three governance problems:

* **Fragmented mandate:** Token holders and delegates lack a single top-level proposal to ratify the overall PQAI direction and design philosophy.
* **Unclear invariants:** Without an overarching charter, future proposals could silently reintroduce single-family algebraic dependencies or hard-coded non-upgradable primitives.
* **Coupling anxiety:** Voters need assurance that approving the strategic blueprint does not force four complex protocol upgrades into a single risky, all-or-nothing hard fork.

`IIP-63` resolves all three by serving as the constitutional Meta-IIP above `IIP-64` through `IIP-67`.

---

## The Three Laws of PQAI Cryptography

Every cryptographic primitive, protocol transition, and governance upgrade on IoTeX MUST satisfy the following three mutually reinforcing laws—ordered from IoTeX's defining Post-AI paradigm (**Self-Evolving Cryptography**) to its unshakeable mathematical bedrock (**Wide Security Margins**) and its layered runtime shield (**Defense in Depth**). No single law may be violated in the name of another: evolution under Law I MUST preserve Law II's surviving anchor floor, and layered schemes under Law III MUST never silently degrade an `AND` policy into an `OR` policy.

### Law I — Self-Evolving Cryptography (Cryptographic Agility & Self-Healing)

> *In the Post-AI era, every cryptographic assumption MUST be treated as perishable by default; the protocol MUST be able to prove, adopt, rotate, and quarantine algorithms continuously—turning cryptographic upgrades into routine lifecycle events rather than emergency hard forks.*

* **Why Law I comes first:** A static one-time migration solves yesterday's threat. As frontier AI accelerates cryptanalysis from decades to days, true Post-AI resilience requires **self-evolving, self-healing cryptography**—cryptographic agility elevated from a paper promise to a live on-chain immune system.
* **Protocol consequence:**
  * **Unified scheme namespace:** All PQ protocols share a single `uint16` `schemeId` registry and versioned wire envelopes so new algorithms integrate cleanly across accounts, staking, and consensus without breaking `0x` user addresses.
  * **Forkless cipher evolution & rapid self-healing:** `IIP-67` introduces sandboxed deterministic `RV64IM` verifier modules (`CipherRegistry`) with a four-tier lifecycle (`SHADOW → COMBINER_ONLY → ACTIVE → QUARANTINED`). Compromised non-anchor schemes are isolated via evidence-automatic or 17-of-24 PQ delegate quorum circuit breakers without waiting for an emergency client binary fork.
  * **Continuous adversarial proving (`BunkerNet`):** Candidate ciphers are battle-tested in the open through permissionless cryptographic bounty vaults against global researchers and autonomous AI red-team agents before graduating to Mainnet production tiers.
  * **Exercised agility (`IIP-64 §4.11`):** *Agility that has never been exercised is not agility.* Non-critical algorithm rotation and re-parameterization triggers MUST be dry-run on testnet before Mainnet PQ-only enforcement.
  * **Hardware & HSM readiness (second-order constraint):** Because fixed-algorithm hardware security modules and secure elements cannot be patched like software, IoTeX wallet (`ioPay`), validator signer, and custody standards MUST prioritize upgradeable signing architectures, deterministic PQ key derivation (`QSB-KDF-v1`), and clean offline-signing interfaces (`iotex-pq-sign`) rather than locking keys into single-algorithm hardware silos.

### Law II — Wide Security Margins (Pure-Hash Anchor Floor)

> *Self-evolution requires an unshakeable bedrock: highest-value protocol layers MUST anchor on the most conservative cryptographic assumptions and wide security margins, never betting chain liveness or principal custody on young algebraic assumptions.*

* **Protocol consequence:** Roll-DPoS consensus control planes, epoch checkpoints, and cold staking principal bunkers anchor on **pure one-way hash cryptography**—specifically NIST FIPS 205 `SLH-DSA` (Category 3 / 192-bit security floor where specified) and stateful hash-based `XMSS` (with reserved `SHAKE-256` kernel backups `0x0022` / `0x0032` for hash-kernel agility)—whose security reduces solely to standard hash properties rather than structured lattice or pairing assumptions.
* **Non-negotiable floor:** `TIER_2_ANCHOR` schemes are strictly immune to advisory `attestQuarantine`, and per-role anchor floors prevent halting the network by quarantining the last active anchor (`IIP-67 §5.3`).
* **Prohibition:** IoTeX Mainnet MUST NOT introduce pairing-based (`BLS12-381`) consensus signatures and MUST sunset quantum-vulnerable pairing/KZG dependencies (`IIP-52` consensus aggregation is permanently superseded by `IIP-66`).

### Law III — Defense in Depth (No Single-Family Point of Failure)

> *Whenever the protocol adopts faster or more compact algebraic primitives beyond Law II's pure-hash anchors, high-value identities, transport handshakes, and privileged authorizations MUST layer independent cryptographic families so that breaking any single assumption cannot compromise the system.*

* **Protocol consequence:**
  * **Transport layer:** P2P transport uses hybrid classical + post-quantum key exchange (`X25519MLKEM768` over TLS 1.3) with explicit anti-downgrade controls (`DisableNoise`).
  * **High-value accounts & privileged contracts:** Where lattice-based signatures (`ML-DSA`) are used for speed or bandwidth, high-value admin roles, upgrade authorities, and migration boundaries enforce **cross-family dual locks** (`ML-DSA ∧ SLH-DSA`) so a breakthrough against lattices alone cannot forge authorization. Partial verification or disabling one component MUST NOT silently turn an `AND` policy into an `OR` policy (`IIP-64 §4.11.2`).
  * **Zero-trust legacy boundary:** Staked principal bunkers (`IIP-65`) and guarded validator roots (`IIP-66`) treat legacy `secp256k1` keys as eventually compromised and reject legacy-only control transitions once guarded.

### Normative Compliance Checklist for Future IIPs

Any future `Standards Track` IIP touching signatures, hashes, commitments, randomness, zero-knowledge proofs, or P2P transport MUST include a **Three-Laws Compliance** section explicitly documenting:

1. **Law I check (Self-Evolving Agility):** How the primitive is identified (`schemeId`), how it is proven adversarially before activation, how it can be rotated or quarantined under `CipherRegistry` / feature gates, and how active users, delegates, and hardware signers migrate without emergency forks.
2. **Law II check (Wide Security Margins):** What mathematical assumptions are introduced, what security margin is targeted, and proof that no consensus or custody pure-hash anchor floor is weakened.
3. **Law III check (Defense in Depth):** What happens if the newly introduced algebraic assumption fails tomorrow—confirming that an independent cryptographic family or hybrid `AND` lock prevents catastrophic loss without silent downgrade.

---

## The Four-Pillar Architecture

`IIP-63` organizes IoTeX's PQAI stack into four modular pillars. Each pillar has a narrow, non-overlapping scope while sharing common cryptographic registries, domain separation, and receipt semantics:

| Pillar | Specification | Primary Scope | Laws Enforced | Current Status |
| :--- | :--- | :--- | :--- | :--- |
| **Pillar 1: Consensus & P2P** | **[IIP-66](https://github.com/iotexproject/iips/pull/94)** | Pure-hash Roll-DPoS across 36 consensus delegates (rotating 24 active block producers per epoch, 5-second block time): cold `SLH-DSA` candidate root, `SLH-DSA` consensus sub-root, `XMSS` block/vote signing, incremental-SMT checkpoints, `EmergencyElectionFreeze`, and PQ-hardened P2P transport. | Law II, III, I | Draft (PR #94); P2P transport hardening merged |
| **Pillar 2: Assets & Staking** | **[IIP-65](./iip-65.md)** | **Staking Bunker Mode**: native staking buckets locked behind offline `SLH-DSA` guard keys so staked `IOTX` continues voting and earning rewards while remaining immune to `secp256k1` compromise, plus harmonized multi-asset co-custody vaults. | Law II, III | Draft 3 **Passed** governance (#65, Nov 2026); Draft 6 harmonization in review ([PR #92](https://github.com/iotexproject/iips/pull/92)) |
| **Pillar 3: Accounts & Wallets** | **[IIP-64](https://github.com/iotexproject/iips/pull/72)** | Same-`0x` post-quantum account upgrades (`Type 0x05` transactions, PQ Key Registry, `PubKey-ID` registration), zkSTARK hidden-key rescue, `iPACT` address-control pre-commitments, wallet (`ioPay`) & exchange migration, and staged legacy `secp256k1` sunset. | Law I, III | Draft Rev 12 (PR #72); scoped to Accounts & Ecosystem |
| **Pillar 4: BunkerNet & Evolution** | **[IIP-67](https://github.com/iotexproject/iips/pull/95)** | **BunkerNet**—IoTeX's radical experimental PQAI Testnet (`chainId 4691`), distinct from the production-mirror Canary Testnet (`4690`)—plus permissionless cryptographic bounty vaults (`BountyVaultRegistry`), deterministic `RV64IM` pluggable verifiers (`CipherRegistry`), and on-chain scheme quarantine circuit breakers whose proven designs graduate into Mainnet. | Law I (with Law II anchor floor) | Draft 8 (PR #95) |

```mermaid
flowchart TB
    C["<b>IIP-63 · PQAI Charter (Process / Meta)</b><br/>Law I: Self-Evolving Cryptography · Law II: Wide Security Margins · Law III: Defense in Depth"]

    P1["<b>IIP-66 · PQAI Consensus</b><br/>Pure-hash Roll-DPoS (SLH-DSA + XMSS)<br/>36 delegates / 24 active · PQ P2P"]
    P2["<b>IIP-65 · PQAI Assets</b><br/>Staking Bunker Mode (SLH-DSA)<br/>Co-Custody Vaults"]
    P3["<b>IIP-64 · PQAI Accounts</b><br/>Same-0x PQ Upgrade · Type 0x05<br/>zkSTARK Rescue · ECDSA Sunset"]
    P4["<b>IIP-67 · BunkerNet (Experimental Testnet)</b><br/>Radical PQAI R&D · RV64IM Verifiers<br/>Proven Tech Absorbed into Mainnet"]

    C --> P1
    C --> P2
    C --> P3
    C --> P4

    P4 -. "Proven Ciphers & Quarantine Snapshots" .-> P1
    P4 -. "Scheme Lifecycle & Harmonization" .-> P2
    P4 -. "Proven Pluggable Verifiers (RV64IM)" .-> P3
    P2 -. "Safe Exit Target for Bunkered Stake" .-> P3
```

---

## Network Topology: Mainnet, Canary Testnet, and BunkerNet

To innovate aggressively on post-quantum and post-AI security **without ever jeopardizing Mainnet stability**, IoTeX operates a deliberate **three-network architecture**:

| Network | Chain ID (Native / EVM) | Role | Design Posture | Relationship to Mainnet |
| :--- | :--- | :--- | :--- | :--- |
| **IoTeX Mainnet** | `1` / `4689` | Production Layer-1 | Conservative, audited, zero unnecessary disruption | Absorbs **only** battle-tested, audited technologies proven upstream |
| **IoTeX Testnet (Canary)** | `2` / `4690` | Production-Mirror Canary Testnet | Tightly tracks Mainnet for release-candidate soaking, delegate upgrade drills, and ecosystem/exchange parity | Final staging gate before every Mainnet release or hard fork |
| **BunkerNet (Experimental PQAI Testnet)** | `3` / `4691` | Disruptive / Radical R&D Testnet | Unconstrained by Mainnet backward compatibility or Canary stability; tests bold, frontier PQAI designs in the open | **Not a separate L1 or token launch.** Experiments may succeed **or fail and be discarded**; only validated winners graduate to Canary Testnet and are absorbed into Mainnet |

Why two distinct testnets are necessary:

* **IoTeX Testnet (`4690`) is a Canary, not a laboratory.** Delegates, exchanges, wallets, and dApp teams depend on Testnet behaving like Mainnet so they can rehearse production upgrades (`v2.5.x`, hard-fork transitions, state replay) without surprise breakage.
* **BunkerNet (`4691`) is an unconstrained PQAI laboratory.** Radical ideas—such as disabling all pairing/KZG precompiles from genesis, running full pure-hash consensus at scale, testing untrusted `RV64IM` signature modules, and running live AI red-team bounty challenges—require a clean-slate experimental testnet where breaking changes and resets are acceptable.
* **Absorption, not fragmentation:** Anything deployed on `BunkerNet` is an experiment first. Mechanisms that underperform or reveal flaws are iterated or dropped cleanly on `BunkerNet`; mechanisms that prove resilient under real adversarial and performance load are hardened, staged on Canary Testnet (`4690`), externally audited, and absorbed into IoTeX Mainnet (`4689`).

### Clarifying the Role of `IIP-64` and `IIP-65`

* **`IIP-64` scope clarification:** Earlier revisions of `IIP-64` acted simultaneously as an umbrella migration document and an account-layer specification. Upon ratification of `IIP-63`, architectural governance and cross-pillar principles reside in `IIP-63`, allowing `IIP-64` to remain cleanly focused on account authentication, wallet/exchange migration, and legacy ECDSA sunset.
* **`IIP-65` continuity:** `IIP-65` (Draft 3) has already been approved by IoTeX governance (`Proposal #65`, Passed Nov 28, 2026). `IIP-63` reaffirms that mandate and authorizes the Stage 1 standalone rollout of Staking Bunker Mode without blocking on `IIP-64` or `IIP-67`, followed by optional Stage 2 harmonization once `CipherRegistry` and PQ accounts are live.

---

## Staged Rollout & Fork Activation Policy

A core safety principle of `IIP-63` is **decoupled delivery**: no single pillar may hold the rest of the network hostage, and no unaudited hard fork may be bundled by stealth.

| Phase | Delivery Class | Included Workstreams | Mainnet Activation Gate |
| :--- | :--- | :--- | :--- |
| **Phase 0: Immediate Hardening** | **No Fork** (Client / CLI / Mempool) | • `go-p2p` + `go-libp2p v0.52` & Go 1.26 `X25519MLKEM768` TLS 1.3 transport<br>• `DisableNoise` anti-downgrade switch (`iotex-core#5104`)<br>• `DisableBlobTx` mempool admission guard (`iotex-core#5105`)<br>• Offline FIPS 205 `SLH-DSA` signing utility (`iotex-core#5106`) | Standard client release & Canary Testnet (`4690`) soak (already merged / shipping in `v2.5.x`) |
| **Phase 1: Experimental PQAI Testnet** | **Experimental Testnet** (`BunkerNet`, `chainId 4691`) | • Disruptive, clean-slate PQAI Testnet running radical `IIP-64/65/66/67` designs unconstrained by Mainnet compatibility<br>• Open cryptographic bounty trials & multi-region 24-node performance/stress benchmarks<br>• Wallet (`ioPay`), delegate signer, and explorer R&D—experiments may succeed or be discarded | Zero Mainnet or Canary Testnet impact; only proven designs graduate upstream |
| **Phase 2: Asset Shelter** | **Mainnet Hard Fork** (`QSBHeight`) | • `IIP-65` Stage 1: Staking Bunker Mode (`SLH-DSA` guard binding & offline exit)<br>• Standalone, zero runtime dependency on `IIP-64` or `IIP-67` | Independent security audit + Canary Testnet (`4690`) replay + client release sign-off |
| **Phase 3: Consensus & Evolution** | **Mainnet Hard Forks** (`QConGuardHeight` → `QConDualHeight` → `QConPureHeight`, `BunkerEvolutionHeight`) | • `IIP-66`: Candidate root guard → dual-signed Roll-DPoS & SMT checkpoints → pure-hash consensus<br>• `IIP-67`: Absorption of proven `CipherRegistry` (`RV64IM`) & rapid scheme quarantine into Mainnet | Proven on `BunkerNet` + independent security audit + 24-node multi-region latency verification + Canary Testnet soak + ≥67% guarded delegate readiness for pure-hash cutover |
| **Phase 4: Accounts & ECDSA Sunset** | **Mainnet Hard Forks** (`IIP64ActivationHeight`, staged sunset heights) | • `IIP-64`: Same-`0x` PQ accounts (`Type 0x05`), PQ Key Registry, `iPACT` / zkSTARK rescue<br>• `IIP-65` Stage 2 harmonization<br>• Milestone-gated legacy `secp256k1` sunset | Proven on `BunkerNet` + independent security audit + Canary Testnet soak + wallet/exchange readiness + observable maturity metrics (`IIP-64 §7/§9`) |

Every Mainnet hard-fork height MUST be gated through `blockchain/genesis/genesis.go` and `FeatureCtx`, with deterministic pre-fork and post-fork test coverage and backward-compatible historical replay.

---

## Governance Scope (What a Vote on `IIP-63` Approves)

To eliminate ambiguity for delegates and token holders voting on IoTeX Hub Governance:

### A `YES` vote on `IIP-63` ratifies:
1. **The Three Laws of PQAI Cryptography** as binding review criteria for all future IoTeX cryptographic proposals.
2. **The Four-Pillar PQAI Architecture** (`IIP-64`, `IIP-65`, `IIP-66`, `IIP-67`) as the official Mainnet post-quantum roadmap, confirming that IoTeX will pursue pure-hash consensus (`IIP-66`) instead of `BLS12-381` consensus aggregation (`IIP-52` Part 2).
3. **Authorization for Core Contributors and Delegates** to execute Phase 0 (non-fork hardening), launch and operate the **`BunkerNet` experimental PQAI Testnet** (Phase 1) alongside the existing Canary Testnet (`4690`), and prepare audited Mainnet upgrade releases (Phases 2–4) absorbing only technologies that prove themselves in open testing.

### A `YES` vote on `IIP-63` does NOT:
1. **Commit Mainnet to unproven `BunkerNet` experiments.** `BunkerNet` is an experimental testnet where radical ideas may succeed or be discarded; only validated, audited components graduate to Canary Testnet (`4690`) and Mainnet (`4689`).
2. **Bypass security audits or Canary Testnet verification.** Every Mainnet hard fork (Phases 2–4) remains contingent on published third-party cryptographic/protocol audits, deterministic replay verification, and Canary Testnet soak.
3. **Pre-commit fixed Mainnet block heights.** Exact activation heights are set per client release only after readiness gates are met and announced to delegates with sufficient upgrade lead time.
4. **Approve a new token or unratified economic changes.** `BunkerNet` is a zero-value experimental testnet, not a separate Layer-1 or token launch. Any future proposal introducing new Mainnet economic mechanics outside the scope of `IIP-64/65/66/67` MUST pass its own dedicated governance vote.

---

## Security Considerations

* **Governance capture via unmigrated ECDSA keys:** Until a supermajority of voting power is guarded by post-quantum keys, an early classical/quantum break of `secp256k1` could threaten delegate elections or governance voting. `IIP-63` mitigates this by prioritizing Phase 2 (`IIP-65` Staking Bunker Mode) and `IIP-66` Stage A (`QConGuardHeight` + `EmergencyElectionFreeze`) ahead of full account migration.
* **Algorithm monoculture risk:** Law II and Law III explicitly forbid relying solely on any single structured-lattice family across the stack, while Law I ensures that if any deployed scheme weakens, `CipherRegistry` quarantine can disable it without breaking chain liveness.
* **Operational complexity during transitions:** Splitting delivery into Phases 0–4 keeps each Mainnet fork bounded, auditable, and reversible prior to activation height.

---

## Changelog

* **2026-12-16:** Initial Draft created as the PQAI Cryptographic Charter and Meta-Proposal (`IIP-63`) unifying `IIP-64`, `IIP-65`, `IIP-66`, and `IIP-67`.
