```
IIP: 63
Title: IoTeX Post-Quantum & Post-AI (PQAI) Security Charter
Author: Raullen Chai (@raullenchai), Xinxin Fan (@cryptoxfan)
Discussions-to: https://community.iotex.io/c/governance-proposals
Status: Draft
Type: Process
Created: 2026-12-16
Updated: 2026-12-28
Requires: None
Related: 64, 65, 66, 67
```

## Simple Summary

This proposal is IoTeX's plain-language charter for transitioning to **Post-Quantum and Post-AI (PQAI)** security. It sets the core principles, network roles, upgrade order, and approval gates that govern four technical specifications:

* **IIP-65 (Asset Shelter):** Voluntary, hash-based protection for staked IOTX—supporting both solo self-custody (one offline hash-based key) and optional expiring 2-of-2 institutional co-custody (user + custodian hash-based keys with automatic expiration back to solo self-custody)—with zero dependency on account-layer upgrades.
* **IIP-66 (PQAI Consensus):** Pure hash-based block production and validator administration across IoTeX's 36 consensus delegates (24 active block producers per epoch, 2.5-second blocks).
* **IIP-64 (PQAI Accounts):** Quantum-resistant transaction signing that lets users keep their existing `0x` addresses, followed by a gradual, governance-gated retirement of legacy signatures.
* **IIP-67 (BunkerNet):** A dedicated experimental testnet running permanently alongside Mainnet to test bold cryptographic ideas in the open—allowing experiments to succeed or fail freely while Mainnet absorbs only battle-tested, audited winners.

Voting **YES** on `IIP-63` approves this overall strategy, the **Three Laws of PQAI Cryptography**, and the dual-track plan. It does **not** bypass independent security audits, Canary Testnet rehearsal, or explicit approval gates for Mainnet hard forks and future economic proposals.

---

## Motivation

For decades, blockchains treated cryptography as permanent: pick one elliptic curve at launch and expect it to hold forever. That assumption is no longer safe to plan around for two reasons:

1. **Quantum computing risk (Post-Quantum):** Published research estimates for breaking elliptic-curve signatures have steadily fallen. Even though the exact arrival date of a cryptographically relevant quantum computer remains uncertain, upgrading a live Layer-1 blockchain—along with wallets, delegates, and custodians—takes time. IoTeX should build and test its defenses before a break occurs.
2. **AI-accelerated cryptanalysis (Post-AI):** Modern AI accelerates both software vulnerability discovery and mathematical attacks on newer cryptographic families. Even quantum-resistant algorithms based on newer algebraic structures (such as lattices) could weaken faster than traditional multi-year governance can respond.

IoTeX has drafted four detailed technical proposals (`IIP-64` through `IIP-67`) to cover assets, consensus, accounts, and experimental testing. Without a single top-level charter, voters and delegates are forced to piece together overall priorities, safety boundaries, and network roles from four separate engineering specifications. `IIP-63` provides that shared constitution in plain language.

---

## The Three Laws of PQAI Cryptography

Every current and future cryptographic change on IoTeX must satisfy three mutually reinforcing laws. No law may be relaxed in the name of another, and where extreme failure occurs, **safety takes precedence over liveness**: the network would rather pause affected operations cleanly for a coordinated upgrade than weaken its security floor.

### Law I — Make Cryptography Self-Evolving and Replaceable

> *Treat every cryptographic assumption as potentially perishable. Design the protocol, wallets, and validator tools so algorithms can be evaluated continuously, rotated cleanly, and retired without forcing users to abandon their addresses.*

* **Continuous open testing:** New cryptographic ideas are tested first on an independent experimental testnet (`BunkerNet`), where researchers and automated red-team systems can try to break them with zero risk to Mainnet funds.
* **Replaceability by design:** Shared algorithm identifiers across IoTeX protocols allow future upgrades to add or retire signing schemes cleanly while preserving existing `0x` addresses.
* **Rehearsed upgrades:** Agility that has never been practiced is not real agility. Key rotation and algorithm replacement procedures must be rehearsed on test networks before Mainnet relies on them.
* **Hardware readiness:** Because fixed-algorithm hardware security modules and secure elements cannot be patched like software, IoTeX wallet (`ioPay`), custodian, and validator signing standards should prioritize replaceable keys and clean offline-signing workflows.

### Law II — Keep Conservative Margins for Consensus and Custody

> *Anchor the network's highest-value layers—validator consensus and sheltered stake—on the most conservative cryptographic assumptions available, with wide security margins.*

* **Pure hash-based foundation:** Consensus signing, validator control keys, and staked asset shelters anchor on NIST-standardized, hash-based cryptography (`SLH-DSA` at NIST Category 3 and stateful `XMSS`). Hash-based security relies only on standard properties of cryptographic hash functions rather than newer algebraic assumptions.
* **No pairing-based consensus:** IoTeX Mainnet permanently rejects pairing-based (`BLS`) consensus aggregation—superseding the unactivated consensus portion of `IIP-52`—and will retire quantum-vulnerable pairing precompiles from execution.
* **Hard-fork control over core anchors:** Core hash-based anchor algorithms are never admitted or disabled automatically. Installing or retiring a core anchor requires an explicit, audited Mainnet hard fork. If a catastrophic break ever hits a surviving hash anchor, affected operations fail closed rather than silently falling back to weaker cryptography.

### Law III — Require Independent Layers When Adding New Assumptions

> *Whenever IoTeX adopts faster or more compact cryptographic families beyond pure hashes—such as lattice signatures for everyday accounts or hybrid peer connections—sensitive authorizations must layer independent protections so a single-family breakthrough is not fatal.*

* **Hybrid peer transport:** Node-to-node connections follow industry-standard post-quantum TLS (`X25519` combined with `ML-KEM`) with explicit controls to disable weaker legacy fallback handshakes.
* **Dual-family locks for privileged roles:** Where lattice-based signatures are used for speed or bandwidth, designated high-value roles require **both** a lattice-based signature and a hash-based signature to verify. A failure or partial check on one side must never silently relax an "AND" requirement into an "OR" requirement.
* **Zero-trust legacy boundary:** Once a staking bucket, validator root, or account activates post-quantum-only protection, the old elliptic-curve key alone can no longer move principal, redirect votes, or overwrite post-quantum registration. (Unupgraded accounts continue using legacy signatures during initial rollout until they opt in or later governance-approved legacy restrictions activate.)

### Compliance Questions for Future Proposals

Every future technical IIP that changes signatures, hashes, commitments, or transport security must answer three questions explicitly:

1. **Replaceability (Law I):** How is the algorithm identified, how is it evaluated before Mainnet adoption, and how do users, wallets, and delegates rotate away from it?
2. **Conservative floor (Law II):** What mathematical assumption does it add, and how does it avoid weakening the pure-hash security of consensus and sheltered stake?
3. **Failure containment (Law III):** If that assumption weakens tomorrow, what independent protection or fail-closed boundary stops catastrophic loss, and who is authorized to execute recovery?

---

## Two-Track Architecture: Mainnet Path + Parallel Sidecar

IoTeX separates **conservative Mainnet delivery** from **continuous experimental research** into two clear tracks:

1. **The Mainnet Linear Path** moves step by step from lowest-risk operational hardening to full post-quantum operation. Every Mainnet protocol change is conservative, audited, and rehearsed on Canary Testnet before activation.
2. **The BunkerNet Parallel Sidecar** runs continuously alongside Mainnet as a separate experimental chain. Bold ideas—such as sandboxed pluggable verifiers and public cryptanalytic bounty challenges—are tested freely there. Ideas that fail are discarded with zero Mainnet impact; ideas that prove resilient graduate via Canary Testnet rehearsal, independent audit, and a Mainnet governance upgrade.

```text
MAINNET LINEAR PATH (Conservative, Audited, Rehearsed on Canary Testnet)
========================================================================

  [1. Base Hardening]  ──▶  [2. Opt-in PQ Readiness]               ──▶  [3. Legacy ECDSA Sunset]
      (No Fork)               (Independent Mainnet Hard Forks)            (IIP-64 Stages 2–3)
  Standard PQ P2P,          • PQAI Accounts (IIP-64 Stage 1):           Governance-gated stop
  mempool blob guard          same-0x IoTeXPQAccount & Type 0x06        to new EIP-7702
  & offline PQ CLI          • Asset Shelter (IIP-65): opt-in            delegations, then
                              SLH-DSA staking guards                    staged retirement of
                            • PQAI Consensus (IIP-66): staged           legacy ECDSA txs
                              pure-hash Roll-DPoS (36 / 24, 2.5s)
                                             ▲
                                             │
                             Proven & audited algorithms
                             absorbed via Mainnet upgrade
                                             │
PARALLEL SIDECAR LOOP (Continuous Experimental Research — Zero Mainnet Risk)
========================================================================
                                             │
  ┌─────────────────────────  BunkerNet (IIP-67)  ────────────────────────┘
  │  Independent experimental testnet (zero monetary value)
  │  Trial radical verifiers & public research bounties -> keep winners, discard the rest
  └─────────────────────────  Runs continuously alongside Mainnet
```

### The Four Pillars Under `IIP-63`

Each technical proposal has one focused owner and clear boundaries:

| Proposal | Pillar | What It Protects or Enables | Key Dependencies |
| :--- | :--- | :--- | :--- |
| **[IIP-65](./iip-65.md)** | **Asset Shelter** | Lets holders and delegates voluntarily lock staked IOTX behind an offline hash-based guard key—or an optional expiring 2-of-2 user-plus-custodian hash-based lock that reverts to solo self-custody after expiry—while continuing to vote and earn rewards. | Standalone on Mainnet (builds on `IIP-59` and `IIP-61`; no runtime dependency on `IIP-64` or `IIP-67`). |
| **[IIP-66](./iip-66.md)** | **PQAI Consensus** | Moves validator administration and block/vote signing across IoTeX's 36 delegates (24 active per epoch, 2.5-second blocks) to pure hash-based cryptography, with staged transition and emergency election protection. | Pure-hash cutover requires 24 ready active seats and at least 67% sheltered voting weight across the top-36 delegates (counting opted-in `IIP-65` buckets and candidate-protected self-stake under `IIP-66`). |
| **[IIP-64](./iip-64.md)** | **PQAI Accounts** | Lets everyday users and contracts upgrade to post-quantum signing while keeping their existing `0x` addresses, retires legacy account delegations safely, defines the shared verification interface, and maps gradual legacy retirement. | Uses unified algorithm identifiers; independent of experimental `BunkerNet` execution. |
| **[IIP-67](./iip-67.md)** | **BunkerNet** | Specifies IoTeX's independent experimental PQAI testnet for testing pluggable verifier sandboxes and open cryptanalytic research bounties, plus the graduation gate for Mainnet adoption. | Runs independently on its own chain; Mainnet does not depend on `BunkerNet` to operate. |

### Clarifying Scope and Prior Votes

* **IIP-65 continuity:** IoTeX governance previously approved the standalone staking shelter proposal (`Proposal #65`, originally titled *Bunker Mode*, passed November 2026). `IIP-63` adopts the clearer name **Asset Shelter** to distinguish Mainnet staking protection from the `BunkerNet` experimental testnet. `IIP-65` preserves the voted solo staking shelter as its default and adds a lightweight, opt-in expiring 2-of-2 hash-based co-signer option (with zero dependency on `IIP-64`); any future non-staking or ERC-20 token vaults are outside `IIP-65` and will be proposed separately.
* **IIP-64 focus:** With architectural governance now residing in `IIP-63` and consensus rules in `IIP-66`, `IIP-64` focuses strictly on account authentication, wallet/ecosystem upgrades, and legacy signature retirement. Specialized late-stage recovery mechanisms for untouched legacy cold wallets are deferred to separate future proposals if ever needed.
* **Staking-backed bounty exclusion:** Any separate staking-backed bounty proposal is explicitly outside the scope of `IIP-63` and requires its own independent governance decision if pursued later.

---

## Network Topology: Three Networks, Three Jobs

To test aggressive ideas rapidly without putting production funds or ecosystem integrations at risk, IoTeX maintains three distinct networks:

| Network | EVM / Native ID | Role | Posture | Relationship to Mainnet |
| :--- | :--- | :--- | :--- | :--- |
| **IoTeX Mainnet** | `4689` / `1` | Production Layer-1 | Conservative, audited, predictable | Absorbs only technologies proven in open testing, rehearsed on Canary Testnet, and approved for Mainnet release. |
| **IoTeX Testnet (Canary)** | `4690` / `2` | Release Rehearsal | Mirrors Mainnet closely | Final dress-rehearsal environment for client releases, hard forks, delegates, wallets, and exchanges. |
| **BunkerNet** | `4691` / `3` | Experimental PQAI Testnet | Clean-slate research chain | **Not a competing Layer-1 and not a token launch.** Uses valueless test units; experiments may succeed or fail and be discarded; Mainnet never imports `BunkerNet` experimental IDs directly. |

---

## Mainnet Delivery Order and Readiness Gates

Calendar targets (such as IoTeX's target of shipping core post-quantum readiness in early 2027) are **informative planning goals**, not binding consensus schedules. No Mainnet upgrade activates until its technical and security gates are met. After non-fork Base Hardening, the three opt-in post-quantum tracks (`IIP-64` Stage 1 Accounts, `IIP-65` Asset Shelter, and `IIP-66` Consensus) proceed independently—each activating as soon as its own readiness gates pass—followed last by the governance-gated retirement of legacy ECDSA (`IIP-64` Stages 2–3).

| Mainnet Step / Track | Upgrade Type | Capabilities Delivered | Mandatory Activation Gates |
| :--- | :--- | :--- | :--- |
| **1. Base Hardening** | **No Fork** (Client & CLI) | Industry-standard hybrid PQ TLS peer transport with optional Noise disablement; local mempool option to stop admitting quantum-exposed blob transactions (admission policy only—consensus removal comes in `IIP-64` Stage 1); offline hash-based signing tools. | Standard client release testing and Canary Testnet soak. |
| **2a. Opt-in PQAI Accounts (`IIP-64` Stage 1)** | **Mainnet Hard Fork** (`Atlantic`) | Consensus retirement of quantum-vulnerable pairing precompiles and `EIP-4844` (`Type 0x03`) blobs; shared PQ verification precompile (`PQVerifier`, `0x64000B`); Hegotá frame transaction format (`Type 0x06`, `EIP-8141`); and same-`0x` PQ smart-account standard (`IoTeXPQAccount`) that permanently retires the upgraded account's ECDSA key upon opt-in. | External security audit, Canary Testnet soak, and wallet (`ioPay`) / CLI readiness. |
| **2b. Opt-in Asset Shelter (`IIP-65`)** | **Mainnet Hard Fork** | Voluntary hash-based locking (solo 1-of-1 `SLH-DSA` or optional expiring 2-of-2 institutional co-signer) for native staking buckets. Available immediately upon activation with zero dependency on account-layer upgrades and zero forced lock on users who do not opt in. | External security audit, Canary Testnet replay, and client release sign-off. |
| **2c. PQAI Consensus (`IIP-66`)** | **Staged Mainnet Hard Forks** | Stage A: offline validator guard roots. Stage B: dual classical + hash-based block voting, hash-based checkpoints, and emergency election freeze. Stage C: pure hash-based consensus retiring legacy block/vote signatures. | External audit, multi-region 24-producer latency verification, Canary Testnet soak; Stage C additionally requires 24 ready active seats and at least 67% sheltered top-36 voting weight. |
| **3. Gradual Legacy ECDSA Sunset (`IIP-64` Stages 2–3)** | **Governance-Gated Mainnet Hard Forks** | Stage 2 stops new `EIP-7702` delegations; Stage 3 retires legacy ECDSA transactions network-wide. | Separate governance approval for each stage, plus ecosystem, wallet (`ioPay`), and exchange readiness. |

* **Parallel Sidecar (`BunkerNet`, `IIP-67`):** Launches and evolves independently on chain `4691` with zero consensus impact on Mainnet or Canary Testnet. Mainnet does **not** deploy an experimental sandbox VM or automatic economic promotion league under this charter. When a cryptographic primitive proves itself on `BunkerNet`, absorbing it into Mainnet requires independent cryptanalytic review, Canary Testnet rehearsal, and a standard Mainnet governance upgrade assigning a Mainnet algorithm identifier.
* **Historical compatibility rule:** Every Mainnet hard fork activates at an explicitly announced block height and preserves deterministic validation of all historical blocks.

---

## Governance Scope (What a Vote on `IIP-63` Approves)

### A `YES` vote on `IIP-63` approves:
1. **The Three Laws of PQAI Cryptography** as binding review criteria for future IoTeX security proposals.
2. **The Two-Track Plan and Four-Pillar Scope** (`IIP-64`, `IIP-65`, `IIP-66`, `IIP-67`), including rejecting pairing-based (`BLS`) consensus aggregation in favor of pure hash-based consensus (`IIP-66`).
3. **Authorization to Execute:** Core contributors and delegates may ship non-fork Base Hardening, operate the zero-value `BunkerNet` experimental testnet alongside Canary Testnet, and prepare audited Mainnet upgrade releases for `IIP-65`, `IIP-66`, and `IIP-64`.

### A `YES` vote on `IIP-63` does NOT:
1. **Bypass security audits or Canary rehearsal.** Every Mainnet hard fork still requires published third-party audits, deterministic replay verification, and Canary Testnet soak before activation.
2. **Commit Mainnet to unproven `BunkerNet` experiments.** Anything tried on `BunkerNet` remains experimental until separately audited and approved for Mainnet.
3. **Delegate automatic algorithm promotion or new tokenomics.** Mainnet algorithm admissions, any future on-chain sandbox VM on Mainnet, any sunset of unmigrated legacy accounts, and any new economic or bounty-collateral mechanism each require explicit future governance approval.
4. **Lock in fixed Mainnet block heights.** Exact activation heights are announced per release once readiness gates pass; an unactivated fork height may be postponed before activation if any readiness check fails.

---

## Security Considerations

* **Transition window before election freeze:** Between activation of `IIP-65` / `IIP-66` Stage A and activation of `IIP-66` Stage B, voluntary staking shelters and validator guards protect opted-in keys, while the protocol-level `EmergencyElectionFreeze` becomes available in Stage B. Early voluntary adoption by delegates and major holders reduces governance-capture exposure during this transition.
* **Conditional recovery and fail-closed halts:** Unlike everyday account schemes, core hash-based anchors cannot be silently replaced without a hard fork. Because a cryptographic break does not automatically cause forged signatures to fail verification, governance must retire a compromised core anchor via an explicit hard fork; once retired without an active replacement, affected operations halt safely rather than weakening verification—reflecting Law II's principle of safety over liveness.
* **Honest transport boundaries:** Current shipped peer hardening (`go-libp2p` hybrid TLS with optional Noise disablement) protects transport key exchange against harvest-now-decrypt-later attacks; post-quantum peer identity authentication will follow industry-standard `libp2p` specifications as they mature.

---

## Changelog

* **2026-12-28 (Rev 3):** Aligned the Mainnet rollout diagram, delivery-order table, and Law III zero-trust boundary note with `IIP-64` Rev 19: separated Stage 1 opt-in `PQAI Accounts` (`Atlantic`) from Stages 2–3 legacy ECDSA sunset so that non-fork Base Hardening comes first, the three opt-in tracks (`IIP-64` Stage 1 Accounts, `IIP-65` Asset Shelter, and `IIP-66` Consensus) activate independently as each passes its readiness gates, and governance-gated ECDSA sunset comes last.
* **2026-12-16 (Rev 2):** Rewritten in plain language; unified on 2.5-second post-Wake block time; adopted the Mainnet Linear Path + `BunkerNet` Parallel Sidecar model; renamed Mainnet staking protection to Asset Shelter (`IIP-65`); clarified hard-fork-only Mainnet absorption, Stage B election-freeze timing, Stage C cutover criteria, and explicit governance boundaries.
* **2026-12-16 (Rev 1):** Initial draft created as the PQAI Cryptographic Charter (`IIP-63`).
