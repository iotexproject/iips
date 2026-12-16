
```
IIP: 64
Title: Post-Quantum Cryptographic Migration for IoTeX
Author: Xinxin Fan (@cryptoxfan)
Discussions-to: https://community.iotex.io/c/governance-proposals
Status: Draft
Type: Standards Track
Category: Core
Created: 2026-05-14
Updated: 2026-12-04 (Rev 12)
Requires: 65, 66, 67
Replaces: N/A
```

> **Editor's revision note (Rev 12, 2026-12-04).** Narrows the account migration scope, relocates PQ verification to the IIP-specific address namespace, widens scheme identifiers and wire framing, aligns dual-lock authorization and quarantine recovery with IIP-67 Draft 2, and aligns the rollout schedule to the 100-Day End-to-End PQAI Sprint (Dec 2026 – March 2027) (§19).

## Abstract

This IoTeX Improvement Proposal (IIP) specifies a comprehensive, phased migration of the IoTeX blockchain from quantum-vulnerable elliptic-curve cryptography (secp256k1/ECDSA) to NIST-standardized post-quantum cryptographic (PQC) algorithms. The proposal draws on published research and migration frameworks from Ethereum, Bitcoin (BIP-361 and Chaincode Labs), Sui, the Quantum Resistant Ledger (QRL), Google Quantum AI, the Coinbase Independent Advisory Board, Meta, and Paradigm, synthesizing their findings into a specification tailored to IoTeX's Roll-DPoS consensus, 5-second block time, 36 consensus delegates (rotating 24 active block producers per epoch), EVM compatibility, and long-lived hardware/application-credential ecosystem.

End-to-end PQAI infrastructure deployment proceeds across the **100-Day End-to-End PQAI Sprint (Dec 2026 – March 2027)** followed by staged legacy ECDSA sunset (§6.1), introducing: a PQ signature verification precompile; an EIP-2718-compatible PQ-authenticated transaction type; a PQ Key Registry; consensus-layer dual-signing with PQ checkpoint attestations; zkSTARK-based migration proofs for hidden-key accounts; a hash-hidden ("bunker") address strategy for accounts whose public keys are not yet exposed; the iPACT address-control timestamp scheme for pre-committed rescue; a five-level IoTeX PQC Maturity Model with on-chain metrics (§7); protocol guardrails that prevent new quantum-vulnerable deployments (§8); a quantum-milestone-triggered acceleration mechanism mapped to observable milestones (§9); and a cryptographic-agility framework with an explicit re-parameterization trigger (§4.11).

The consensus layer is specified **hash-based-first** (§4.7), reflecting the guidance that the highest-value, most-exposed signatures should avoid structured assumptions, and the acceleration mechanism (§9) is triggered by classical/AI cryptanalysis as well as by quantum-hardware milestones. IIP-52’s deployed BLS key registration is distinguished from block-signature aggregation, which was never enabled on mainnet and is superseded by IIP-66 (§3.12).
The migration specifies **100% pure-hash two-tier consensus (IIP-66)** alongside **mandatory cross-family lattice + hash (2-of-2) hybrids for high-value smart-contract admin keys** (§4.1.4). The latter combine independent assumptions so a single-family break cannot compromise those hybrid-required keys. A **pre-staged recovery mode** (§6.4) ensures crisis-response planning begins before a break.

Upon completion, all IoTeX transactions, consensus attestations, and long-lived hardware, secure-element, and application-credential identities will be secured exclusively by post-quantum cryptographic algorithms, achieving the highest maturity level (PQ-Enabled) before the projected arrival of cryptographically-relevant quantum computers (CRQCs).

## 1. Motivation

### 1.1 The Quantum Threat to the IoTeX Blockchain

Account security on the IoTeX blockchain relies on the intractability of the Elliptic Curve Discrete Logarithm Problem (ECDLP). Every Externally Owned Account (EOA) is associated with a private/public key pair generated on the secp256k1 curve, from which the IoTeX address is derived via public key hashing. Transaction authorization utilizes ECDSA signatures over secp256k1. While this establishes the same cryptographic foundation used by Bitcoin and Ethereum, it remains inherently vulnerable to quantum attacks.

[Google Quantum AI's whitepaper](https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf) published in March 2026 demonstrates that the resource estimates for breaking ECDLP on the secp256k1 curve have decreased by approximately 20× compared to prior literature. The paper presents two optimized Shor-based circuits. One circuit requires fewer than 1,200 logical qubits and 90 million Toffoli gates; another requires fewer than 1,450 logical qubits and 70 million Toffoli gates. These circuits could be executed on a superconducting CRQC with fewer than 500,000 physical qubits and complete within minutes. This places the threat horizon within the plausible engineering trajectory of the next 10–15 years.

> *These forward-looking resource estimates are treated in this IIP as an assumption (§1.5), not as an established result. The specification is designed so that its security does not depend on the estimates being exactly correct.*

### 1.2 Classification of IoTeX Quantum Vulnerabilities

Following the taxonomy from [Google Quantum AI's whitepaper](https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf) and the [Chaincode Labs' Bitcoin report](https://chaincode.com/bitcoin-post-quantum.pdf), we identify IoTeX's attack surfaces in order of severity:

* **At-Rest Attacks:** These attacks target accounts whose public keys are already exposed on-chain (i.e., any EOA that has ever signed a transaction). Since IoTeX addresses are derived from a Keccak-256 hash of the public key and the public key is recoverable from any signed transaction, the set of exposed accounts grows monotonically with network activity. A quantum adversary with a slow-clock CRQC (days of compute) can drain any such account.

* **On-Spend Attacks:** These attacks target transactions in the mempool. Although IoTeX's 5-second block time is significantly shorter than Bitcoin's 10 minutes, it is still vulnerable to fast-clock CRQCs capable of solving ECDLP in minutes, particularly if the attacker has precomputed the "primed" state that can halve the attack time to ~9 minutes per Google's estimates. Moreover, delegate collusion or adversarial delegate replacement could extend the effective attack window.

* **On-Setup Attacks:** These attacks target fixed public parameters with secret trapdoors. While IoTeX's native staking and Roll-DPoS protocols use no trusted setup, syncing Ethereum Cancun in the Vanuatu upgrade inherited `EIP-4844` blob transactions (`BlobTxType = 0x03`) and the `0x0a` KZG point-evaluation precompile over `BLS12-381` (`crypto/kzg4844`). A CRQC recovering the KZG setup secret $\tau$ breaks KZG binding soundness and allows forged blob proofs. Because IoTeX operates as a monolithic L1 with no production rollup blob-DA dependency, `BlobTxType` (`0x03`) and precompile `0x0a` MUST be deprecated via hard-fork gate ([`iotex-core#5089`](https://github.com/iotexproject/iotex-core/issues/5089)), and any future zero-knowledge verifiers MUST use transparent hash-based systems (FRI/BaseFold STARKs over `SHA-256`/`Keccak`) with zero pairing wrappers.

* **Consensus-Layer Attacks:** These attacks target the 36 Roll-DPoS consensus delegates (rotating 24 active block producers per epoch). If a CRQC can derive delegate signing keys, it can produce valid block proposals, attestations, and governance votes, enabling chain reorganizations or protocol manipulation.


* **Long-Lived Hardware & Application-Credential Attacks:** These attacks target long-lived hardware modules, HSMs, secure elements, and autonomous application/agent credentials as well as their data provenance proofs. Embedded hardware and secure-element keys may remain operational for 10–20 years, well into the CRQC era. Key compromise enables data falsification, unauthorized identity impersonation, and fraudulent automated payments.

### 1.3 Why Act Now?

[NIST](https://nvlpubs.nist.gov/nistpubs/ir/2024/NIST.IR.8547.ipd.pdf) mandates the deprecation of quantum-vulnerable algorithms by 2030 and their disallowance by 2035. [Google](https://blog.google/innovation-and-ai/technology/safety-security/cryptography-migration-timeline/) has announced a 2029 target for complete internal PQC migration and [Meta](https://engineering.fb.com/2026/04/16/security/post-quantum-cryptography-migration-at-meta-framework-lessons-and-takeaways/) has begun deploying PQ-TLS internally and published a detailed migration framework. The [Coinbase Independent Advisory Board](https://assets.ctfassets.net/sygt3q11s4a9/6EjYavuGdtJDYCqaJrASj9/9f464a8bf26f44bd6c85710fe7e4a29f/Quantum_Computing_and_Blockchain_v10.3_15April2026.pdf) urges all blockchain ecosystems to begin migration now, warning that "wallets that never upgrade may leave assets exposed." [Ethereum](https://pq.ethereum.org/) targets L1 PQ upgrades by approximately 2029 and [Bitcoin's BIP-361](https://github.com/bitcoin/bips/blob/master/bip-0361.mediawiki) proposes a two-phase soft-fork migration. IoTeX must act in concert with this industry-wide transition.

The case for acting now is **asymmetric cost and lead time**, not an assertion that a break is imminent. Wiring a PQ verifier, a key registry, and a dual-signed consensus into a live chain is a multi-year engineering and governance effort; starting it early is cheap relative to being late. A rushed, improvised migration after a break would be far more damaging (see §1.5).

### 1.4 Conventions and Normative Language

The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this document are to be interpreted as described in RFC 2119.

This IIP uses two timeline labels defined in §2.2:

* **T-governance** — the point at which the protocol disables legacy ECDSA *by policy*, while ECDSA is still cryptographically sound.
* **T-break** — the point at which a CRQC (or a classical break) permits derivation of secp256k1 private keys from exposed public keys.

Mechanisms are labeled with respect to which timeline they remain valid in. Unless stated otherwise, a requirement applies to mainnet after the referenced phase activates. This IIP is a **Standards Track / Core** proposal; it does not itself create a token or funding mechanism, and any subsidy referenced in §13 MUST be separately authorized by governance.

### 1.5 Threat-Model Assumptions (and What This IIP Does Not Claim)

This IIP is a risk-management action, and it deliberately separates **assumptions** from **findings**:

* It does **not** claim that ECDLP has been broken, that a classical break of elliptic curves is imminent, or that lattice problems are known to be weak. There is, as of this writing, no public evidence of a break in the underlying hardness assumptions.
* It **does** assume that (a) a cryptographically-relevant quantum computer is plausible within the 2035+ horizon per the Coinbase Independent Advisory Board, and (b) AI-accelerated mathematical discovery could eventually degrade the concrete security of *structured* assumptions — including both elliptic curves and lattices — faster than linear extrapolation suggests. These are assumptions about risk, adopted because the cost of being wrong in the "too late" direction is catastrophic and one-directional.

The current public debate (Drake's "bunker mode" call for maximal acceleration and hash-only cryptography; Buterin's argument that lattices — not hashes — are the newly exposed assumption and that parameter sizes should be treated with extra paranoia; Lindell's rebuttal that there is no evidence of a break and that such claims constitute FUD) does **not** change this IIP's specifications, but it directly informed two design decisions that are stated normatively elsewhere:

1. **Hash-hidden addresses (§2.6)** are supported as a first-class, zero-cryptography-risk defensive posture, independent of any protocol change.
2. **The hash-based fallback is elevated to a co-primary, not a last resort (§4.1, §4.11):** SLH-DSA is offered as an equal-status option wherever signature size is tolerable, so that a deployer who wishes to avoid lattice assumptions entirely can do so without waiting for a protocol change. See §4.13 (Rationale).

A break of elliptic-curve or lattice hardness need not come from a quantum computer at all: it could arrive as a classical algorithmic result (a faster-than-Pollard-ρ ECDLP algorithm, or a large downward revision of lattice core-SVP estimates) with no hardware precursor to observe. This IIP therefore defines **non-quantum triggers** in §9.2 alongside the quantum-hardware milestones, and treats them as equally actionable.

A second, faster-moving version of this debate concerns **AI-accelerated classical cryptanalysis** — the possibility that a mathematical breakthrough (not a quantum computer) allows ordinary computers to compute discrete logarithms. This would present no hardware precursor and could arrive as a paper, not an announcement (the "mathocalypse"). Lindell's counter-argument is material and is recorded here for balance: elliptic-curve cryptography has seen no meaningful algorithmic progress in 30 years (the best known attack on a 256-bit curve remains generic ~2^128 work), whereas factoring, hash cryptanalysis, and lattice algorithms *have* seen progress (Lindell cites cryptanalytic advances on the lattice signature candidate HAWK). This IIP does not adjudicate the debate. It adopts the one response on which both sides agree: **combine independent assumptions for high-value admin keys (hybrid-robust signatures, §4.1.4), so that a break of either signature family alone does not compromise those keys.** IIP-66 consensus instead minimizes assumptions with its pure-hash two-tier profile.

## 2. Threat Model and Risk Assessment

### 2.1 Adversary Model

This IIP considers the following three classes of quantum adversary, ordered by increasing capability.

* **Class 1: Harvest-Now-Decrypt-Later (HNDL).** A classical adversary records all on-chain public keys and transaction data today, intending to extract private keys once a CRQC becomes available. This is the most immediate threat because it requires no quantum hardware today.

* **Class 2: Offline CRQC.** An adversary with access to a CRQC but without real-time capability. This adversary can break any exposed secp256k1 public key given hours to days of quantum computation. All at-rest keys with prior on-chain exposure are vulnerable.

* **Class 3: Real-Time CRQC.** An adversary with a CRQC capable of solving ECDLP-256 within the network's block confirmation window (5 seconds for IoTeX). Such an adversary can intercept transactions in the mempool, extract the signing key from the revealed public key, and broadcast a competing transaction before the original one is finalized. This is the most severe threat and the one that requires the network to have fully completed migration.

### 2.2 Two Timelines: T-governance and T-break

Migration mechanisms must be evaluated against two distinct events. Conflating them is a common and dangerous error, because several widely proposed "rescue" mechanisms are forged by a CRQC that already knows the exposed private key.

| Event | Definition | What is true at this point |
| --- | --- | --- |
| **T-governance** | The protocol disables legacy ECDSA by policy. A CRQC may or may not exist. | Exposed keys are still secret to everyone but their owner, **in principle**. A mechanism that requires knowledge of the private key *can* still distinguish owner from attacker. |
| **T-break** | A CRQC (or a classical algorithmic break) allows derivation of `sk` from any exposed public key. | For an **already-exposed** key, the attacker knows `sk`. Any predicate the owner can satisfy *from `sk` alone* is equally satisfiable by the attacker. |

**Normative consequence.** A rescue or registration mechanism MUST be labeled **T-governance-only** or **T-break-sound**, and the network MUST NOT rely on a T-governance-only mechanism to recover funds after T-break. Specifically:

* Mechanisms that prove ownership using an **ECDSA signature** (or otherwise using an exposed `sk`) are **T-governance-only** and MUST be labeled as such wherever they appear.
* Mechanisms that prove ownership using a secret **not derivable from the exposed public key** — an off-chain salt/commitment (iPACT, §4.10), or a mnemonic/seed preimage that is not invertible to `sk` (§4.9) — are **T-break-sound** for the accounts that committed in advance.

### 2.3 IoTeX-Specific Risk Matrix

The IoTeX components vulnerable to quantum computers are summarized below. "Likelihood (15 years)" is the probability that the component's protective assumption is *concretely* weakened enough to matter within the horizon, under the assumptions of §1.5.

| **Component** | **Vulnerability** | **Attack Type** | **Likelihood (15 Years)** | **Impact** | **Risk** |
| --- | --- | --- | --- | --- | --- |
| **EOA keys (secp256k1, exposed)** | ECDLP via Shor's | At-rest / On-spend | High | High | **High** |
| **EOA keys (secp256k1, unexposed)** | Preimage of Keccak-256 | Grover's (preimage) | Low | High | Low |
| **Delegate signing keys** | ECDLP via Shor's | At-rest | High | High | **High** |
| **Smart contract admin keys** | ECDLP via Shor's | At-rest | High | High | **High** |
| **Long-lived hardware & application-credential keys** | ECDLP via Shor's | At-rest | High | High | **High** |
| **Keccak-256 addresses** | Grover's (preimage) | Brute-force | Low | High | Low |
| **SHA-256 (Merkle trees)** | Grover's (collision, BHT) | Collision | Medium | Medium | Medium |
| **EIP-4844 KZG (`0x03` / `0x0a`)** | `BLS12-381` discrete-log trapdoor $\tau$ | On-setup soundness break | High | Medium | **Medium–High** *(sunset via `iotex-core#5089`)* |
| **TLS/P2P networking** | ECDH (`X25519`) & EC `PeerID` | Harvest-now / Eclipse MITM | Medium | Medium | Medium |
| **Lattice-based primitives (proposed)** | Unknown structure exploitation | AI-accelerated cryptanalysis | Medium | High | **Medium–High** |

The final row is new in this revision and is intentional: per §1.5, lattice-based post-quantum primitives are treated as carrying a *concrete-security* risk (not a break) that must be managed through parameter sizing and agility, which is why §4.1 sets a Category-3 floor and §4.11 defines a re-parameterization trigger.

The delegate-signing-key row above is mitigated by the hash-based-first consensus design of §4.7: once consensus migrates (end of Phase 2), the delegate keys are protected by hash-only assumptions and the lattice row no longer applies to them.

### 2.4 Quantitative Exposure Analysis

IoTeX addresses that have initiated at least one transaction have an on-chain-recoverable public key. Based on IoTeX mainnet state, the majority of active accounts fall into this category. The proportion of value secured by exposed public keys represents the primary risk surface. Accounts that have never transacted (receive-only) retain hash-hiding protection, analogous to Bitcoin's P2PKH. However, as noted in the [Kiraz–Kardas framework](https://eprint.iacr.org/2026/352.pdf), this protection is reduced (not eliminated) in the quantum setting. Specifically, Grover's algorithm reduces the effective preimage security of Keccak-256 from 256 bits to approximately 128 bits, which remains substantial but warrants proactive migration rather than reliance on hash security alone.

> **Action item (normative deliverable, not normative rule):** the pre-migration baseline MUST include a published on-chain census quantifying (a) the share of value held in exposed-key accounts, (b) the share held in never-transacted accounts, (c) the distribution by balance bucket, and (d) the share held in contracts whose admin/owner keys are EOA-exposed. This census is the denominator for every migration-progress metric in §7.

### 2.5 What Is Not Threatened

Hash functions (e.g., Keccak-256, SHA-256) used in address derivation, Merkle trees, and block hashing provide modest quantum resistance via Grover's algorithm (which halves the effective security bits of symmetric primitives, yielding ~2^128 preimage work for a 256-bit digest) and BHT-style collision algorithms. These algorithms do not require immediate replacement, but outputs SHOULD be sized so that preimage resistance is at least 256-bit (→ ≥512-bit digest) and collision resistance at least 256-bit (→ ≥384-bit digest, since BHT gives ~2^(n/3)). IoTeX's existing Keccak-256 usage meets the *preimage* requirement but provides only ~2^85 collision resistance; this is acceptable for current uses but is the reason §4.11 permits raising hash output sizes and round counts, *before* changing byte widths, if concern grows.

### 2.6 Hash-Hidden Address ("Bunker") Strategy

A separate, protocol-independent defensive layer exists and this IIP adopts it explicitly. An account whose secp256k1 public key has **never been published on-chain** is protected against at-rest attacks by the ~2^128 preimage resistance of Keccak-256 (§2.5). This protection requires no new cryptography and no protocol change.

The IIP therefore specifies the following operational guidance and one **hard warning about the migration path itself**:

* **Bunker posture.** Holders SHOULD keep the bulk of long-term balances in addresses that have never signed a transaction. When such an address must sign, its holder SHOULD, in the same or subsequent transaction, move the remaining balance to a fresh never-signed address (optionally derived from the same seed).
* **Do not de-anonymize on registration.** The dual-signature registration path of §4.5 publishes an ECDSA public key and therefore **destroys** hash-hiding. Accounts whose public key is not already exposed MUST use the zkSTARK registration path (`registerWithProof`) described in §4.5 and §4.9, not the dual-signature path.
* **Rotation.** Load-bearing signers (oracles, security councils) SHOULD rotate keys off-chain where possible and, where on-chain signing is unavoidable, minimize the number of signatures a single long-lived key ever produces.

This section exists because a migration path that moves a currently-safe account onto a signature scheme using a dual-signed registration would *reduce* that account's security during the transition. The warning is normative: **a migration MUST NOT silently convert a hash-hidden account into an exposed one.**

## 3. Comparative Analysis of Existing Proposals

### 3.1 Ethereum Foundation PQ Roadmap

The Ethereum Foundation's Post-Quantum team defines a [multi-layer, multi-fork migration](https://pq.ethereum.org/):

* **Execution Layer:** evolve through three stages — PQ signature precompiles (Fork J\*), PQ transactions (longer-term), and PQ signature aggregation (Fork M\*). The strategy relies on account abstraction ([ERC-4337](https://eips.ethereum.org/EIPS/eip-4337) / [EIP-8141](https://eips.ethereum.org/EIPS/eip-8141)) as the central upgrade mechanism, allowing smart contract accounts to define custom PQ verification logic without protocol changes. Signature candidates under evaluation include Falcon (FN-DSA/FIPS 206), [ML-DSA](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf) (FIPS 204), and [SLH-DSA](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf) (FIPS 205).
* **Consensus Layer:** PQ key registry (Fork I\*), PQ attestations with real-time CL proofs using leanXMSS and leanVM (Fork L\*), and full PQ consensus (longer-term). This replaces BLS with hash-based signatures (i.e., [leanXMSS](https://github.com/leanEthereum/leanSig)) and uses SNARK-based aggregation via a minimal zkVM ([leanMultisig](https://github.com/leanEthereum/leanMultisig)) to restore aggregation properties lost by abandoning BLS.
* **Data Layer:** leanVM (Fork L\*) and PQ blobs (Fork M\*). PQ-safe data availability is an emerging research area.

Ethereum L1 protocol upgrades could be completed by 2029, with full execution-layer migration extending years beyond. **Relevant to IoTeX:** the EF roadmap has moved decisively toward *hash-based* signing (leanXMSS/WOTS) rather than lattice signing for its lean path. This IIP does not mandate that choice, but per §4.1 it elevates SLH-DSA to co-primary status so an IoTeX deployer can adopt a hash-only posture without a protocol change.

### 3.2 Google Quantum AI Whitepaper

The [Google whitepaper](https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf) introduces a critical architectural distinction between "fast-clock" CRQCs (superconducting, photonic, silicon — minutes for ECDLP) and "slow-clock" CRQCs (neutral atom, ion trap — days for ECDLP). Key findings: (1) updated resource estimates (fewer than 500K physical qubits) represent a ~20× reduction over prior work; (2) a zero-knowledge proof methodology for responsible disclosure; (3) identification of five distinct Ethereum vulnerability categories (Account, Admin, Code, Consensus, Data Availability); (4) a "digital salvage" policy framework for dormant assets.

The paper recommends two contingency scenarios: (1) **Fast-clock first** — on-spend and at-rest attacks arrive simultaneously; and (2) **Slow-clock first** — at-rest attacks precede on-spend by years. This IIP's phase plan (§6) and milestone triggers (§9) are designed to remain safe under either ordering.

### 3.3 ZKP-Augmented Ethereum Transaction Migration (pQCee/IoTeX)

Researchers from [IoTeX](https://www.iotex.io/) and [pQCee](https://www.pqcee.com/) propose [two migration paths](https://link.springer.com/chapter/10.1007/978-3-031-77095-1_1) for Ethereum-compatible chains:

* **Proposal 1 (Layer-1 Hard Fork):** a new transaction type augments legacy transactions with a `proofUri` parameter linking to an off-chain quantum-safe zero-knowledge proof (zkSTARK or MPCitH). The proof demonstrates that the sender knows a secret (e.g., a mnemonic phrase) that deterministically generates the transaction's signing address. Validators verify both the ECDSA signature and the PQ ZKP.
* **Proposal 2 (Layer-2 zk-Rollups):** off-chain rollup nodes aggregate individual zkSTARK proofs into a single recursive proof via a tree-based aggregation process, submitting the batch with a final compressed proof via blob transactions ([EIP-4844](https://eips.ethereum.org/EIPS/eip-4844)).
* **Initial benchmarks on Azure F32s v2:** individual proof generation ~304 s with ~42 GB memory for SP1; proof size ~5.3 MB at 100-bit security. With recursive aggregation of 10 proofs via SP1, per-proof size drops to ~177 KB and per-proof time to ~80 s.

### 3.4 Dual Mode Signatures for EdDSA Chains (Mysten Labs/Sui)

[This work](https://eprint.iacr.org/2025/1368) formalizes the "Dual Mode Signature" (DMS) security model and demonstrates a structural advantage of EdDSA-based chains (Sui, Solana, Near). EdDSA's deterministic seed-based key derivation (RFC 8032) allows the seed to serve as a witness in a PQ-NIZK proof, enabling post-quantum authentication without address changes or asset transfers, even for accounts with already-exposed public keys.

The core protocol: the EdDSA seed (sk₂) is a private witness in a STARK proof that (1) `pk = HashToScalar(SHA-512(seed)[:32]) · G`, and (2) `hx = Hash(msg, seed, rx)`. This "one-time proof certification" binds a PQ public key to the legacy address, after which all subsequent signatures use standard PQ verification. Benchmarks (MacBook Pro M4): 6.2 s proof generation, 2.3 s verification, 5.4 MB proof size using the Ligetron zkVM.

The authors show that ECDSA-based chains (Bitcoin, Ethereum) lack this structural property because ECDSA keys are not sampled with deterministic seed structure. BIP-32 hardened derivation is a partial workaround but introduces domain-separation issues and does not achieve quantum safety without modifying BIP-32 itself. **Relevant to IoTeX:** because IoTeX is secp256k1/ECDSA, the seed-based DMS route is not available; the mnemonic-preimage circuit of §4.9 is the analogous (but weaker) construction and is labeled accordingly.

### 3.5 zkSTARK-Based Bitcoin/Ethereum Address Migration

[Kiraz and Kardas](https://eprint.iacr.org/2026/352) present an end-to-end migration framework with dual paths based on key exposure status:

* **Scenario A (Revealed Public Keys):** a hybrid dual-signature migration that combines ECDSA attestation of the PQ key with ML-DSA counter-attestation, followed by a one-way transition to PQ-only authorization.
* **Scenario B (Hidden Public Keys):** zkSTARK-based migration proofs that bind legacy addresses to PQ keys without revealing the legacy EC public key on-chain. The STARK circuit verifies (1) address derivation (`RIPEMD-160(SHA-256(Q)) = h160` for Bitcoin; `Keccak-256(Q[1:65])[12:32] = aeth` for Ethereum) and (2) ECDSA ownership proof.

Both are implementable via two new on-chain primitives: `OP_CHECKQUANTUMSIG` and `OP_CHECKSTARKPROOF`.

> **T-break caveat (this revision, per §2.2).** Kiraz–Kardas Scenario A is **T-governance-only**. Its ownership predicate ("an ECDSA signature by the exposed key") is satisfiable by any CRQC that knows the exposed `sk`. This IIP therefore adopts Scenario A exclusively for the pre-break migration window and adopts Scenario B plus iPACT (§4.10) as the T-break-sound paths.

### 3.6 BIP-361 — Post-Quantum Migration and Legacy Signature Sunset (Bitcoin)

[BIP-361](https://github.com/bitcoin/bips/blob/master/bip-0361.mediawiki) introduces a pre-announced sunset of ECDSA/Schnorr signatures in two phases:

* **Phase A (160,000 blocks ≈ 3 years after activation):** disallows sending funds to quantum-vulnerable address types, forcing adoption of PQ address types.
* **Phase B (2 years after Phase A):** restricts ECDSA/Schnorr spends by encumbering them with a quantum-safe rescue protocol (e.g., proving knowledge of parent XPriv via zkSTARK for BIP-32 HD wallets).

The proposal estimates that over 34% of Bitcoin's supply has exposed public keys.

### 3.7 Chaincode Labs — Bitcoin Post-Quantum Report

The [Chaincode report](https://chaincode.com/bitcoin-post-quantum.pdf) proposes a dual-track strategy: short-term contingency measures (~2 years) deployable as emergency response, and a long-term comprehensive path (~7 years). Key elements include Lamport signatures via `OP_CAT`, quantum-secure Taproot scripts, pay-to-quantum-resistant-hash (P2QRH), and commit-delay-reveal migration mechanisms. The report estimates ~6.26 million BTC (~US$650 billion) as vulnerable and frames the "burn vs. steal" dilemma for dormant assets.

### 3.8 Paradigm — Provable Address-Control Timestamps (PACTs)

[Paradigm](https://www.paradigm.xyz/2026/05/pacts-protecting-your-bitcoin-from-a-quantum-sunset) proposed Provable Address-Control Timestamps (PACTs), a privacy-preserving rescue mechanism for dormant Bitcoin holders. PACTs allow holders to secretly timestamp their knowledge of private keys using Bitcoin itself (via OpenTimestamps and `OP_RETURN` outputs) before CRQCs arrive. A future sunset fork could accept STARK proofs of these timestamps as an alternative spending path, enabling dormant holders to prove ownership without publicly moving coins. The protocol exploits the temporal asymmetry between current private-key knowledge and future quantum key derivation, creating unforgeable evidence that a quantum attacker fundamentally cannot produce. **This is the only mechanism in this survey that is T-break-sound for already-exposed keys** (it requires an off-chain secret, the salt, that a CRQC cannot derive from the public key). This mechanism is adapted for IoTeX as iPACT (§4.10).

### 3.9 Quantum Resistant Ledger (QRL)

[QRL](https://www.theqrl.org/) is a production blockchain that launched (2018) with NIST-approved post-quantum signature [XMSS](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-208.pdf), a stateful hash-based scheme. It is now migrating to [SLH-DSA](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf) (FIPS 205, stateless) to eliminate XMSS state-management complexity. [Project Zond](https://qrl-zond.com/) introduces Proof-of-Stake consensus with EVM compatibility. QRL is the existence proof that post-quantum blockchain operation is practical, with several years of uninterrupted PQ-secured operation.

### 3.10 Coinbase Independent Advisory Board

The [position paper](https://assets.ctfassets.net/sygt3q11s4a9/6EjYavuGdtJDYCqaJrASj9/9f464a8bf26f44bd6c85710fe7e4a29f/Quantum_Computing_and_Blockchain_v10.3_15April2026.pdf) from the Coinbase Independent Advisory Board provides the most authoritative current threat assessment. The board concludes that large-scale fault-tolerant quantum computers are "not imminent but could arrive by 2035+." They define four quantum milestones: (1) fault-tolerant two-qubit gates; (2) fault-tolerant Shor's factoring; (3) indefinitely stable logical qubits; and (4) verifiable quantum-simulation advantage. The paper rates PQC signature schemes by confidence and size: ML-DSA-44 (1,312-byte pubkey, 2,420-byte sig), FN-DSA-512 (897-byte pubkey, 666-byte sig, 3× signing cost), SLH-DSA-128s (32-byte pubkey, 7,856-byte sig, 14,000× signing), and SLH-DSA-128f (32-byte pubkey, 17,088-byte sig, 720× signing). Confidence is highest for hash-based SLH-DSA; aggregation remains research-intensive.

For consensus, the paper recommends periodic PQ checkpoints: a super-majority of delegates signs block metadata (`block_hash`, `state_root`, `tx_root`, etc.) with ML-DSA-65 signatures (~3,309 bytes each), providing PQ integrity without full execution-layer migration. IoTeX's Roll-DPoS architecture—36 consensus delegates rotating 24 active block producers per epoch—can adopt full PQ signing per block, eliminating the need for aggregation optimizations. The paper also urges early governance decisions on dormant wallets and recommends public decisions on freeze, burn, or other policies before they become market-impacting. **This IIP adopts the four milestones as the trigger basis for §9.**

### 3.11 Meta

Meta's [engineering blog](https://engineering.fb.com/2026/04/16/security/post-quantum-cryptography-migration-at-meta-framework-lessons-and-takeaways/) outlines a six-step PQC migration strategy: (1) prioritize high-risk applications (offline-attack vectors first); (2) build a cryptographic inventory through automated discovery and developer reporting; (3) address external dependencies (NIST standards, hardware vendor support, production implementations); (4) select algorithms (ML-KEM, ML-DSA, HQC); (5) implement guardrails to block new quantum-vulnerable keys and APIs; and (6) integrate PQC components via replacement or hybrid schemes. Meta introduces PQC Migration Levels — PQ-Unaware, PQ-Aware, PQ-Ready, PQ-Hardened, and PQ-Enabled. This framework is the organizational maturity model adopted (and concretized for IoTeX) in §7.

### 3.12 Key Insights for IoTeX

* Ethereum's account-abstraction approach is directly applicable to IoTeX given EVM compatibility. IoTeX's Roll-DPoS consensus with 36 consensus delegates (rotating 24 active block producers per epoch) is simpler than Ethereum's PoS, dramatically simplifying consensus-layer PQ migration.
* IoTeX's 5-second block time makes on-spend attacks more challenging but not impossible (an attacker could collude with or replace delegates). Long-lived hardware modules, secure elements, and autonomous application/agent credentials amplify at-rest risk because their keys persist for years. Google's dual-scenario planning framework directly informs the phased migration.
* IoTeX uses secp256k1/ECDSA, not EdDSA, so the seed-based DMS approach is not directly applicable. The mnemonic-based approach (proving knowledge of a BIP-39 mnemonic) remains viable for HD wallets following the IoTeX/pQCee construction. For non-mnemonic accounts (e.g., HSM-based institutional custody), the Kiraz–Kardas dual-path framework is more appropriate — subject to the T-break caveat in §3.5.
* The dual-path approach of Kiraz and Kardas is directly applicable: IoTeX accounts that have transacted (revealed keys) follow Scenario A; accounts that have only received (hidden keys) follow Scenario B. The Ethereum-specific STARK circuit design can be adopted with minimal modification for IoTeX's Keccak-256 address derivation.
* The "private incentive" model in BIP-361 (a clear deadline to motivate migration) is applicable to IoTeX but must be calibrated to IoTeX's governance model (36 consensus delegates rotating 24 active block producers per epoch, plus community voting) and long-lived hardware/application-credential lifecycles.
* **New in this revision:** the EF's hash-based lean path, Drake's hash-only argument, and Buterin's lattice-parameter warning all point the same way — treat the hash-based option as co-primary, and treat lattice parameter sizes as provisional and revisable. This is reflected in §4.1, §4.11, §4.13, and §4.7.
* **BLS is a dead end for PQ purposes.** On `iotex-core` mainnet (Zanzibar), IIP-52 shipped candidate `BLSPubKey` registration and proof-of-possession (`EnforceBLSPoP`) in staking state. Active `BLS12-381` block-signature aggregation (`iotex-core#4843/#4851`) was never enabled on mainnet; that proposed classical-era compression path is directly superseded by IIP-66 (§4.7). BLS is pairing-based and quantum-vulnerable.

### 3.13 Comparative Summary

| **Dimension** | **Ethereum (EF)** | **Bitcoin (BIP-361)** | **IoTeX & pQCee** | **Sui** | **Kiraz-Kardas** | **QRL** | **This IIP** |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Signature Scheme** | leanXMSS/WOTS (lean) + Falcon/ML-DSA/SLH-DSA (evaluating) | ML-DSA (proposed) | Scheme-agnostic (ZKP-based) | EdDSA DMS + PQ-NIZK | ML-DSA + zkSTARK | XMSS → SLH-DSA | ML-DSA-65 (users); hash-based-first consensus; zkSTARK migration |
| **Security Level Target** | Not stated | Not stated | Not stated | Not stated | Not stated | Level 1–5 (per param) | **≥ Category 3 for long-lived keys** |
| **Migration Model** | Account abstraction (opt-in) | Flag-day sunset (forced) | New tx type + off-chain proof | Seed-based DMS (opt-in) | Dual-path (revealed/hidden) | Hard fork (PQ-native) | Phased hybrid (incentivized) + bunker track |
| **Consensus Layer** | leanXMSS + SNARK aggregation | N/A (PoW unchanged) | Not addressed | Not addressed | Not addressed | XMSS/SLH-DSA native | Pure-hash two-tier (`SLH-DSA-192s` + volatile `XMSS-SHA2_16_192`, IIP-66); direct verification baseline |
| **Backward Compatibility** | High (AA-based) | Moderate (soft fork) | High (new tx type) | High (same address) | High (one-way transition) | Low (new chain) | High (phased, incentivized) |
| **Aggregation** | SNARK-based (leanVM) | N/A | Recursive zkSTARK | One-time proof | Not addressed | N/A | Recursive zkSTARK + precompile |
| **ZK Proof System** | General-purpose | zkSTARK (proposed) | SP1/RISC0 zkVM | Ligetron zkVM | SP1 zkVM (STARK-native) | N/A | SP1 zkVM (STARK-native) |
| **Hardware & App Credentials** | Not addressed | Not addressed | Partially (IoTeX context) | Not addressed | Not addressed | Not addressed | Fully addressed |
| **T-break Rescue** | Not addressed | Rescue unclear | Not addressed | Not addressed | Scenario B only | N/A | iPACT + Scenario B (explicitly labeled) |
| **Timeline** | L1 by 2029 & full migration 2032+ | ~5 years post-activation | Not specified | Not specified | Not specified | Already deployed | 100-Day PQAI Sprint (Dec 2026–Mar 2027) + staged ECDSA sunset |

## 4. Specification

### 4.1 Post-Quantum Signature Algorithms

#### 4.1.1 Security Target

This IIP adopts an explicit, normative security target, rather than selecting parameter sets ad hoc:

* **Long-lived keys** (consensus/delegate keys, smart-contract admin keys, long-lived hardware/secure-element and application-credential identities) MUST achieve **NIST Security Category 3** or higher.
* **User-transaction keys** MUST achieve **Category 3** by default. A Category-2 construction MAY be used only for explicitly bounded, low-value, or compatibility contexts, and MUST be identified as Category 2 in all wallet and RPC metadata.
* Because Grover's algorithm reduces the effective key-search security of a Category-1 assumption to a level comparable to ~2^64 quantum work (§2.5), a Category-1 construction MUST NOT be described as delivering 128-bit post-quantum security, and MUST NOT be used for long-lived keys.

This floor is set deliberately above the minimum available, because (a) the horizon is a decade-plus, (b) lattice parameter sizes are provisionally revisable (§4.11), and (c) signature-size headroom is cheaper than a second migration.

#### 4.1.2 Supported Algorithms

* **ML-DSA (FIPS 204, Module-Lattice):** the **primary lattice-based** PQ signature scheme, used for user transactions and admin keys (the consensus role is specified separately in §4.7, where a hash-based scheme is primary).
  * **ML-DSA-65 (Category 3)** — the default for user transactions. Public key 1,952 B; signature 3,309 B.
* **ML-DSA-87 (Category 5)** — REQUIRED as the **lattice half of 2-of-2 high-value admin hybrids** (§4.1.4); consensus uses the pure-hash IIP-66 profile (§4.7). Public key 2,592 B; signature 4,627 B.
  * **ML-DSA-44 (Category 2)** — MAY be used only for bounded/low-value contexts or explicit compatibility, and MUST be labeled Category 2. Public key 1,312 B; signature 2,420 B.
* **SLH-DSA (FIPS 205, Stateless Hash-Based):** the **co-primary**, hash-only scheme. SLH-DSA relies solely on hash-function security and is offered as an equal-status option, not a fallback, so deployers may avoid lattice assumptions entirely.
  * **SLH-DSA-SHA2-192s (Category 3)** — REQUIRED option for long-lived hardware/secure-element and application-credential identities and RECOMMENDED where signature size is tolerable. Public key 48 B; signature 16,224 B.
  * **SLH-DSA-SHA2-256s (Category 5)** — OPTIONAL for the most conservative long-horizon identities. Public key 64 B; signature 29,792 B.
  * **SLH-DSA-SHA2-128s (Category 1)** — permitted only for short-lived or size-constrained contexts; MUST be labeled Category 1.
* **SP 800-230 *Additional SLH-DSA Parameter Sets for Limited-Signature Use Cases* (reserved):** NIST SP 800-230 specifies six additional SLH-DSA parameter sets (security levels 1, 3, and 5) with smaller signatures, at the cost of a **hard limit of 2^24 signatures per signing key**. NIST states these sets are **not approved for general-purpose use** and requires the signer to guarantee the cap is never exceeded. Accordingly they MAY be used only where the ≤2^24-per-key bound is **enforceably capped** and the key is **not used programmatically** (a bot or contract agent can exceed 2^24 within a key's lifetime). They fit **low-count** roles: device identity/certificate signing and, in principle, individual (non-programmatic) user accounts. Algorithm identifiers `0x16`–`0x1B` are **reserved** for these sets; they MUST NOT be activated until the standard is final and the parameters are verified, and activation is a §4.11 re-parameterization event.

> **Correction from Revision 1.** SLH-DSA-128s was described as "the most conservative security assumption." That was a category error: for a conservative posture the correct choice is a *larger* parameter set (192s/256s), not the smallest. Category 1 is now explicitly excluded from long-lived keys.

**Excluded or reserved algorithms:**

* **FN-DSA / FALCON (FIPS 206 draft):** **NOT active in this IIP.** It requires complex floating-point arithmetic and Gaussian sampling, which is unsuitable for constrained hardware and secure elements. The identifier `0x80` is **reserved** to prevent future collision; it MUST NOT be accepted by the precompile until a future IIP activates it.
* **SQIsign:** compact signatures but immature and computationally expensive; not supported.
* **Unnoised / Lattice Isomorphism (`LIP`) schemes (`HAWK`, `BLIP`, `BLS26`) and algebraic prime-field hashes (`Poseidon`, `Poseidon2`, `Rescue`):** **STRICTLY PROHIBITED** for custody, account, and consensus keys. Unnoised rotation lattices suffer severe classical subfield and quantum coset/period attacks, and low-degree $\mathbb{F}_p$ algebraic hashes reintroduce Gröbner-basis and AI-algebraic attack surfaces into otherwise unstructured hash constructions. Hash-based schemes in this IIP, IIP-65, and IIP-66 MUST instantiate exclusively over standard bit-mixing/sponge hashes (`SHA-256`, `SHA-512`, `SHAKE-256` / `Keccak`).
* **XMSS / leanXMSS (stateful / epoch-scoped hash-based):** stateful if persisted across restarts, but **IIP-66** eliminates persistent-state rollback risk for the **consensus** role by restricting `XMSS-SHA2_16_192` (`0x30`) to short-lived, volatile-only (`mlock`ed RAM) epoch subtrees certified by cold `SLH-DSA-SHA2-192s` (`0x12`) candidate roots (§4.7). It is supported for consensus (and bounded firmware-fenced device telemetry in §4.8), and is **permanently prohibited** for general user wallets.

#### 4.1.3 Canonical Algorithm-Identifier Table

This table is the **single source of truth** for algorithm identifiers and sizes. Any other section of this document (including inline comments in §4.3) MUST agree with it; in case of conflict, this table governs.

All `algorithm_id`, `pq_algorithm_id`, and lattice/hash identifier aliases in this IIP denote the same `uint16 schemeId`; their numeric values are unchanged by zero-extension. The IIP-67 Draft 2 namespace is:

| Range | Authority and dispatch |
| --- | --- |
| `0x0000` | Invalid / unset secondary slot only |
| `0x0001 .. 0x00FF` | Core Protocol IIP; native fast-path identifiers from the table below |
| `0x0100 .. 0x7FFF` | On-chain governance; registered RV64IM modules |
| `0x8000 .. 0xFFFF` | Permissionless BunkerNet arena only; registration MUST be rejected on Mainnet |

Numeric compatibility does not imply wire compatibility: fixed transcripts and packed precompile inputs encode identifiers as exactly `uint16_be(schemeId)` (2-byte big-endian); Solidity ABI encodes `uint16` in a zero-padded 32-byte word and rejects nonzero high bits. Type `0x05` uses two-byte byte strings for scheme fields, not RLP integers (§4.4). No SSZ envelope is defined here. IIP-65 native `uint32 algID` fields and IIP-66 native records retain their own widths: adapters MUST range-check before mapping their unchanged numeric IDs, never truncate. Their `qsbDomain` / `qconDomain`, FIPS contexts and `uint32_be(nativeChainId)` remain unchanged. EVM transcripts use `uint64_be(evmChainId)` (4689/4690/4691); these IDs are distinct from native IDs (1/2/3).

| **Algorithm** | **Identifier (uint16)** | **NIST Category** | **Public key (B)** | **Signature (B)** | **OID** | **Status** |
| --- | --- | --- | --- | --- | --- | --- |
| ML-DSA-44 | 0x0001 | 2 | 1,312 | 2,420 | 2.16.840.1.101.3.4.3.17 | Active (bounded/low-value only) |
| ML-DSA-65 | 0x0002 | 3 | 1,952 | 3,309 | 2.16.840.1.101.3.4.3.18 | Active (default user hot key) |
| ML-DSA-87 | 0x0003 | 5 | 2,592 | 4,627 | 2.16.840.1.101.3.4.3.19 | Active (admin; required half of admin hybrid) |
| SLH-DSA-SHA2-128s | 0x0010 | 1 | 32 | 7,856 | 2.16.840.1.101.3.4.3.20 | Active (short-lived only) |
| SLH-DSA-SHA2-128f | 0x0011 | 1 | 32 | 17,088 | 2.16.840.1.101.3.4.3.21 | Active (short-lived only) |
| SLH-DSA-SHA2-192s | 0x0012 | 3 | 48 | 16,224 | 2.16.840.1.101.3.4.3.22 | Active (IIP-65 bucket/vault guard; IIP-66 consensus root & checkpoints; device identity) |
| SLH-DSA-SHA2-192f | 0x0013 | 3 | 48 | 35,664 | 2.16.840.1.101.3.4.3.23 | Active (device telemetry) |
| SLH-DSA-SHA2-256s | 0x0014 | 5 | 64 | 29,792 | 2.16.840.1.101.3.4.3.24 | Active (optional, max) |
| SLH-DSA-SHA2-256f | 0x0015 | 5 | 64 | 49,856 | 2.16.840.1.101.3.4.3.25 | Active (optional, max) |
| FN-DSA-512 | 0x0080 | (pending FIPS 206) | 897 | 666 | (pending) | **Reserved — not active** |
| SLH-DSA limited-use (SP 800-230) | 0x0016–0x001B | 1/3/5 | (per set) | (smaller; per set) | (pending SP 800-230 final) | **Reserved — not active** |
| SLH-DSA-SHAKE-{128s, 128f, 192s, 192f, 256s, 256f} (FIPS 205) | 0x0020–0x0025 (in listed order) | 1/3/5 | Per set; 0x0022: 48 | Per set; 0x0022: 16,224 | 2.16.840.1.101.3.4.3.26–31; 0x0022: 2.16.840.1.101.3.4.3.28 | **Reserved — not active**; SHAKE-256 (Keccak/sponge) backup to SHA-2 (0x0010–0x0015); distinct from SP 800-230 (0x0016–0x001B) |
| XMSS-SHA2_16_192 (consensus) | 0x0030 | 3 | 52 | 1,636 | 0x0000000E (SP 800-208) | **Active for Roll-DPoS consensus only (IIP-66)** |
| XMSS / leanXMSS (additional consensus sets) | 0x0031–0x003F | 3/5 | (per params) | (~1.6–2.7 KiB) | (SP 800-208 / RFC 8391) | **Reserved for consensus agility (IIP-66)**; `0x0032` reserves the SHAKE-256 XMSS backup |

> ML-DSA-65 signature size is **3,309 bytes** (FIPS 204 Table 2), correcting the "3,293 bytes" figure used in Revision 1.

#### 4.1.4 Multi-Assumption (Hybrid-Robust) and Pure-Hash Core Policy

This IIP distinguishes two hybrids alongside pure-hash core constructions:

* **Classical+PQ hybrid (transitional).** A signature requiring *both* a secp256k1 ECDSA signature and one PQ signature (Type `0x05`, Phase 2, §4.4). This protects against a break of *either ECDSA or that single PQ scheme*, but not against a break of both.
* **Cross-family PQ hybrid (hybrid-robust).** A signature requiring **two PQ signatures from different assumption families** — e.g., ML-DSA (lattice) **and** SLH-DSA (hash). This is robust to a break of either family, including the AI-era scenario in which a *lattice* scheme falls while hash-based schemes stand.
* **Pure-hash core (`SHA-2` / `Keccak` only, IIP-65 & IIP-66).** Because unstructured hash functions (`SHA-256` / `SHA-512` / `Keccak`) are already an irreducible assumption of block hashing and state roots on every blockchain, a pure-hash construction (`SLH-DSA-SHA2-192s` and volatile epoch-scoped `XMSS-SHA2_16_192`) achieves maximal assumption minimality without incurring per-block lattice signature bloat.

As an explicit IoTeX defense-in-depth policy:

* **Consensus/delegate keys — Pure-Hash Two-Tier (IIP-66, RECOMMENDED) or Cross-Family Hybrid.** Roll-DPoS consensus SHOULD deploy the **IIP-66** pure-hash two-tier architecture (`SLH-DSA-SHA2-192s` cold candidate root + volatile-only `XMSS-SHA2_16_192` BFT endorsements + stateless `SLH-DSA` epoch finality checkpoints, §4.7), which relies solely on `SHA-2` and keeps block endorsements to `29–41 KB/block`. Alternatively, any non-IIP-66 consensus deployment MUST satisfy a 2-of-2 lattice AND hash hybrid (`ML-DSA-87` + `SLH-DSA-192s`/`XMSS`).
* **Smart-contract admin keys — MUST** be hybrid-robust wherever they control high-value contracts; a single-assumption admin key MUST NOT be used for such contracts.
* **User-transaction keys — MAY** remain single-scheme (ML-DSA-65) where a hybrid's size cost is prohibitive, but SHOULD migrate to a hybrid for large balances.
* The classical+PQ hybrid (§4.4) is a **floor**, not a substitute for cross-family hybrid-robustness on high-value keys.

Hybrid-robust signatures concatenate signatures and therefore cost size and gas; this MUST be budgeted (§13) and is treated as a deliberate, bounded expense on the small set of high-value keys.

### 4.2 Domain Separation and Signing Preimages

Every PQ signature in this IIP is computed over an explicitly defined, domain-separated preimage. ML-DSA is invoked with a FIPS 204 *context string* (`ctx`) that binds the purpose of the signature; independent of `ctx`, the signed message binds the chain and the object being authorized. Concretely:

* **Transaction signing (Type `0x05`).** Let

  ```
  DOMAIN_TX  = "IoTeX-PQ-Tx-v1"
  unsigned   = rlp([chain_id, nonce, max_priority_fee_per_gas, max_fee_per_gas,
                    gas_limit, to, value, data, access_list,
                    pq_algorithm_id, pq_public_key,
                    secondary_scheme_id, secondary_public_key])
  pq_signing_hash = Keccak256( bytes(DOMAIN_TX) || unsigned )
  ```

  The PQ signature MUST verify over `pq_signing_hash` with `ctx = DOMAIN_TX`. Because `chain_id` is inside `unsigned`, a signature is not replayable on another chain; because `DOMAIN_TX` prefixes the digest, it is not replayable as a registry or consensus signature.
* **Registry registration.** With `registry_address` the deployed PQ Key Registry address and `registration_nonce` a per-address monotonically increasing counter,

  ```
  DOMAIN_REG = "IoTeX-PQ-Register-v1"
  registration_hash = Keccak256( bytes(DOMAIN_REG) || uint64_be(evmChainId) ||
                                 registry_address || sender_address || uint16_be(algorithm_id) ||
                                 keccak256(pq_public_key) || uint64_be(registration_nonce) )
  ```

  Both the PQ signature(s) and (where applicable) the ECDSA signature MUST verify over `registration_hash`. `registration_nonce` provides replay protection across the two registration paths.
* **Smart-contract/checkpoint consensus consumers of `0x64000B` only.** Native Roll-DPoS consensus signing transcripts MUST follow **IIP-66 §7**, including `qconDomain`, `IoTeX-PQ-Cand-*`, `IoTeX-PQ-Subtree-Cert-v1`, `IoTeX-PQ-Epoch-Final-v1`, and `IoTeX-PQ-Peer-Cert-v1`; they MUST NOT use `DOMAIN_CONS` below. IIP-65 native bucket operations separately follow `qsbDomain` and `IoTeX-PQ-Bucket-*`. For a smart-contract/checkpoint consumer of `0x64000B`,

  ```
  DOMAIN_CONS = "IoTeX-PQ-Consensus-v1"
  consensus_digest = Keccak256( bytes(DOMAIN_CONS) || uint64_be(evmChainId) ||
                                uint64_be(height) || block_hash || state_root ||
                                tx_root || uint64_be(epoch) || validator_set_root )
  ```

* **Generic precompile use (dapps).** The precompile (§4.3) performs **no implicit domain separation**: callers MUST pass a message whose *first* bytes are a caller-chosen domain tag, and the precompile MUST reject a message shorter than the tag plus a chain-id field. The protocol's own uses above are the reference patterns.

All multi-byte integers in this section are big-endian unless stated otherwise. All `rlp` encodings follow the standard Ethereum RLP rules.

### 4.3 PQ Signature Verification Precompile

A precompiled contract is deployed at address `0x000000000000000000000000000000000064000B` (shorthand `0x64000B`). It exposes generic PQ signature verification:

The former `0x0B` was relocated to `0x64000B` to avoid colliding with EIP-2537 BLS12_G1ADD (`0x0b`) live in iotex-core v2.5.2 (IIP-60).

```
// Input (all integers big-endian; slices are half-open):
//   [0:1]                 version      (1 byte, MUST be 0x01)
//   [1:3]                 schemeId     (2 bytes; see §4.1.3)
//   [3:5]                 pk_len       (2 bytes)
//   [5:5+P]               public_key   (P = pk_len)
//   [5+P:7+P]             msg_len      (2 bytes)
//   [7+P:7+P+M]           message      (M = msg_len)
//   [7+P+M:9+P+M]         sig_len      (2 bytes)
//   [9+P+M:9+P+M+S]       signature    (S = sig_len)
//   Total length MUST equal 9 + P + M + S; reject truncation/trailing bytes.
//
// Output: a 32-byte word, 0x...01 if the signature is valid, 0x...00 otherwise.
//
// Error handling: malformed framing, an unknown/!active algorithm_id, a pk_len or
// sig_len inconsistent with the declared algorithm, or a msg_len of zero MUST cause
// a REVERT (not a 0x00 result). A well-formed input with a failing signature returns 0x00.
```

The input is length-prefixed so it is unambiguously parseable for any algorithm (including the variable-size SLH-DSA `s`/`f` variants). The precompile MUST reject `0x0080` (reserved FN-DSA), other unactivated core reservations, and unknown IDs. Core IDs use native fast-paths; governed IDs (and registered arena IDs on BunkerNet only) dispatch through IIP-67 `CipherRegistry` (`0x670001`, full address `0x0000000000000000000000000000000000670001`) to its deterministic `RV64IM` sandbox (`0x67000C`, full address `0x000000000000000000000000000000000067000C`), or a pinned native fast-path with the same registered `codeHash`. Sandbox traps and gas exhaustion fail closed. Registered key/signature bounds, the framing's 65,535-byte limits and IIP-67 execution gas caps all apply; oversize modules' inputs require a separately versioned interface. Arena IDs are unavailable on Mainnet.

Verification success alone is not account authorization: each consumer MUST consult `CipherRegistry.getScheme(schemeId).tier` at execution height and enforce §4.11.1. Raw verification MAY serve non-authorizing telemetry for registered shadow schemes; it MUST NOT grant spending authority. The precompile MUST reject quarantined schemes for new verification calls. Governed dispatch gas follows IIP-67 metering, not the provisional native table below.

**Domain separation.** As specified in §4.2, the precompile itself does not add a domain tag; the protocol-level callers bind `DOMAIN_TX` / `DOMAIN_REG` / `DOMAIN_CONS` and `chain_id` inside `message`, and dapp callers MUST follow the pattern in §4.2.

**Provisional gas schedule.** Verification gas is benchmarked against `ecrecover` (3,000 gas). The following values are **provisional defaults** and are final unless changed by a future IIP; they MUST be revisited once client benchmarks are published (see §16, Test Vectors, and §18, Open Questions).

| Algorithm | Relative verify cost vs `ecrecover` | Provisional gas |
| --- | --- | --- |
| ML-DSA-44 (0x01) | ~0.9× | 2,700 |
| ML-DSA-65 (0x02) | ~1.5× | 4,500 |
| ML-DSA-87 (0x03) | ~2.0× | 6,000 |
| SLH-DSA-SHA2-128s (0x10) | ~37× | 111,000 |
| SLH-DSA-SHA2-192s (0x12) | ~85× | 255,000 |
| SLH-DSA-SHA2-256s (0x14) | ~140× | 420,000 |

> **Correction from Revision 1.** The same operation was described as both "0.5× (faster)" and "0.9× the cost of ECDSA." Only the 0.9× figure is retained, since it is the one from which the gas schedule is derived. A single benchmark methodology (hardware, library version, batch size) MUST be cited when the final numbers are published.

### 4.4 PQ-Authenticated Transaction (Type `0x05`)

Following [EIP-2718](https://eips.ethereum.org/EIPS/eip-2718) (Typed Transaction Envelope), a new transaction type `0x05` is introduced:

```
0x05 || rlp([chain_id, nonce, max_priority_fee_per_gas, max_fee_per_gas,
             gas_limit, to, value, data, access_list,
             pq_algorithm_id, pq_public_key, secondary_scheme_id, secondary_public_key,
             pq_signature, secondary_signature,
             legacy_v, legacy_r, legacy_s])
```

* During Phase 2 (Hybrid Mode), both `pq_signature` and the legacy ECDSA signature (`legacy_v, legacy_r, legacy_s`) MUST be present and valid.
* During Phase 4 (PQ-Only Mode), the legacy fields MUST be zero-filled and are ignored for sender recovery.

**Rev 12 canonical envelope.** `chain_id` is the EVM chain ID, encoded as an exactly 8-byte big-endian RLP byte string; each scheme field is an exactly 2-byte big-endian RLP byte string. Thus `0x0002` encodes as `82 00 02`, `0x0012` as `82 00 12`, and the unset secondary ID as `82 00 00`. Other integer fields retain canonical Ethereum RLP integer encoding; legacy zero fields use the empty-string encoding. RLP positions are list indices, not fixed byte offsets: indices 0..8 are the base fields, 9/10 the primary scheme/key, 11/12 the secondary scheme/key, 13/14 the primary/secondary signatures, and 15..17 the legacy signature. The signed unsigned list contains indices 0..12; BOTH PQ signatures bind that identical list under `DOMAIN_TX`. The legacy signature authenticates the same unsigned fields under the typed-transaction signing rule. Single-key accounts MUST use an unset secondary ID and empty secondary key/signature; bundles MUST populate both slots, match the complete registry bundle and verify both signatures. Reject absent, extra, noncanonical or incorrectly sized fields and any bundle-to-single-key downgrade. These draft wire/ABI changes require a coordinated activation height and regenerated signing vectors; historical replay uses the rules at the historical height, never a heuristic parser fallback.

**Validation** proceeds as follows:

1. Compute `pq_signing_hash` per §4.2 and verify `pq_signature` over it with the precompile (§4.3), using `pq_algorithm_id` and `pq_public_key`.
2. Resolve the primary `(pq_algorithm_id, pq_public_key)` in the PQ Key Registry (§4.5), require an `active` entry, check both slots against that entry, and enforce the execution-height tier policy (§4.11.1); verify the secondary signature for every bundle.
3. **Sender resolution.**
   * **Hybrid mode (Phase 2):** recover the sender from the legacy ECDSA signature via `ecrecover`; the recovered address MUST equal the registry entry's bound address.
   * **PQ-only mode (Phase 4):** the legacy fields are zero-filled and no `ecrecover` is performed. The sender is defined as `registry[(pq_algorithm_id, pq_public_key)].bound_address`. The registry MUST enforce that a `pq_public_key` binds to **exactly one** address (§4.5, binding invariant), so sender resolution is unambiguous.
4. If all checks pass, the transaction is valid. If the registry shows the sender has an active PQ key and the transaction is any legacy ECDSA envelope type (`0x00`/`0x01`/`0x02`/`0x03`/`0x04`, or native legacy staking/execution envelopes), validation fails per the Phase 3 rule (§6).
5. **Mandatory `EIP-7702` (`SetCodeTxType = 0x04`, IIP-60 Pectra) authorization guard.** In `EIP-7702`, a third-party sponsor can submit a `0x04` transaction carrying inner `authorization_list` tuples signed by another EOA's `secp256k1` key. During state transition, `iotex-core` MUST check `PQKeyRegistry` for every recovered `authority` address in `authorization_list`: if `authority` has an active registered PQ key (or `PQ-Only` enabled), that authorization tuple MUST be rejected/skipped immediately without mutating `authority`'s code or nonce. Without this check, an attacker recovering a migrated account's retired ECDSA key could delegate malicious contract code onto the `PQ-Only` account. At Phase 4 (and under Emergency Track §6.2), ECDSA-signed `0x04` authorization tuples are disabled network-wide.
6. **Post-break sponsor transport for `IIP-65` bunkers, vaults, and `IIP-66` candidate ops.** Fulfilling the transport reservation in `IIP-65`, `iotex-core` MUST accept Type `0x05` (both Hybrid Mode and Phase 4 / Emergency PQ-Only Mode) as a valid outer sponsor envelope carrying `IIP-65` `GuardedBucketOp`, Co-Custody Vault actions (`iips#93`), and `IIP-66` `GuardedCandidateOp` payloads, ensuring guarded staking buckets and vaults remain operable after legacy ECDSA envelopes are disabled.

> **Binding invariant (normative).** The registry MUST NOT allow the same `(algorithm_id, pq_public_key)` to be bound to more than one IoTeX address, and MUST NOT allow an address to have more than one active PQ key or hybrid bundle. Violating this invariant enables address-confusion and replay-style attacks.

> **Hybrid key bundles (Revision 10).** A hybrid-robust key (§4.1.4) is a *pair* of keys from different families. For the key classes where a hybrid is REQUIRED (high-value admin, and any separately proposed non-IIP-66 hybrid role), the registry MUST store a **bundle** — `(lattice_algorithm_id, lattice_pk, hash_algorithm_id, hash_pk)` — bound to a single address, and MUST require **both** components to verify for ordinary operations. The binding invariant above applies to the bundle as a whole and to each component: no two addresses may share a bundle or component, and a bundle’s components MUST NOT independently authorize ordinary operations; only §4.11.2 permits unilateral quarantine rotation.

### 4.5 PQ Key Registry

A non-upgradeable singleton system contract, deployed at protocol-designated address **`0x0000000000000000000000000000000000640001` (`0x640001`)**, maintains the mapping between IoTeX addresses and their registered PQ public keys.

```solidity
contract PQKeyRegistry {
    struct PQKey {
        uint16   schemeId;
        bytes   publicKey;
        uint16   secondarySchemeId; // zero for single-scheme user keys
        bytes   secondaryPublicKey;   // empty for single-scheme user keys
        uint64  registeredBlock;
        uint64  registrationNonce;
        bool    active;
    }

    mapping(address => PQKey) public registry;
    // Invariant: each canonical key/bundle hash binds to exactly one address.
    // Index both components as well as the complete bundle; reject cross-address reuse.
    mapping(bytes32 => address) public keyOwner;

    event KeyRegistered(address indexed addr, uint16 schemeId, bytes32 keyHash, uint64 nonce);
    event KeyRotated(address indexed addr, uint16 schemeId, bytes32 keyHash, uint64 nonce);
    event PQOnlyActivated(address indexed addr, uint64 blockNumber);

    // Path 1 (T-governance-only): dual-signature registration for
    // accounts whose ECDSA public key is ALREADY exposed. For unexposed accounts
    // this path MUST NOT be used (it de-anonymizes the account; see §2.6, §4.6).
    // Supports permissionless relayer/sponsor submission (`msg.sender` may be any
    // gas-paying relayer when `addr` is authenticated by `ecdsaSignature` + `pqSignature`).
    function registerDualSignature(
        address addr,
        uint16   schemeId,
        bytes calldata pqPublicKey,
        bytes calldata pqSignature,     // over registration_hash (§4.2)
        bytes calldata ecdsaSignature   // over registration_hash (§4.2)
    ) external;

    // Path 2 (T-break-sound; RECOMMENDED default for unexposed accounts):
    // zkSTARK proof binding the address to the PQ key without revealing the EC key.
    // MUST accept permissionless relayer/sponsor submission (`msg.sender` pays gas)
    // so an unexposed cold wallet never has to send a legacy ECDSA transaction or
    // hold native IOTX gas prior to upgrading.
    function registerWithProof(
        address addr,
        uint16   schemeId,
        bytes calldata pqPublicKey,
        bytes calldata starkProof,      // per §4.9 (binds addr, registrationNonce, chain_id, registry, pqPublicKey)
        bytes32 addressHash             // Keccak-256 address binding (public input)
    ) external;

    // Path 3: native-PQ registration for entities that never had secp256k1 keys
    // (e.g., newly provisioned hardware modules, secure elements, or autonomous agent credentials, §4.8). The bound address is derived
    // from the PQ key per the derivation rule below.
    function registerNativePQ(
        uint16   schemeId,
        bytes calldata pqPublicKey,
        bytes calldata ecdsaAttestation  // OPTIONAL: a manufacturer/attester signature; see §4.8
    ) external;

    // Ordinary high-value hybrid: primary = lattice, secondary = hash.
    // IIP-67 account bundles may pair a combiner with an anchor; BOTH proofs
    // of possession bind the complete bundle and registration transcript.
    // ownerAuthorization MUST establish the account's current authority.
    function registerHybridBundle(
        uint16 schemeId, bytes calldata publicKey,
        uint16 secondarySchemeId, bytes calldata secondaryPublicKey,
        bytes calldata primarySignature, bytes calldata secondarySignature,
        bytes calldata ownerAuthorization
    ) external;

    // Atomic rotation: both current signatures normally; §4.11.2 permits only
    // the surviving anchor signature when its companion is quarantined.
    // Both successor proofs of possession are always required.
    function rotateHybridBundle(
        address addr,
        uint64 deadlineBlock,
        uint16 newSchemeId, bytes calldata newPublicKey,
        uint16 newSecondarySchemeId, bytes calldata newSecondaryPublicKey,
        bytes calldata currentPrimarySignature, bytes calldata currentSecondarySignature,
        bytes calldata newPrimarySignature, bytes calldata newSecondarySignature
    ) external;

    // Activation of PQ-only mode for a single account. Caller MUST be the account
    // itself (msg.sender == addr) or an authorized recovery delegate. Reverts if the
    // account has no active registered PQ key. Irreversible for the account, but the
    // contract exposes no permissionless, network-wide flip.
    function activatePQOnly() external;

    // Relayer-sponsored PQ-only activation: any gas-paying sponsor MAY submit on
    // behalf of `addr` with a domain-separated signature from `addr`'s active
    // registered PQ key (binding chain_id, registry, addr, registrationNonce, deadline).
    // Increments `registrationNonce` to prevent replay.
    function activatePQOnlyWithSignature(
        address addr,
        uint64  deadline,
        bytes calldata pqSignature
    ) external;

    // Single-scheme rotation only; MUST reject hybrid-required accounts.
    // Requires a valid signature by the CURRENT registered PQ key.
    function rotateKey(uint16 newSchemeId, bytes calldata newPqPublicKey,
                       bytes calldata rotationSignature) external;
}
```

**Native-PQ address derivation (Path 3).** For entities with no prior secp256k1 account, the bound IoTeX address is defined as:

```
native_addr = keccak256( bytes("IoTeX-PQ-Addr-v1") || uint64_be(evmChainId) || uint16_be(algorithm_id) ||
                         keccak256(pq_public_key) )[12:32]
```

This derivation is domain-separated from secp256k1 address derivation, so a native-PQ address can never collide with (or be confused for) a legacy account, and no ECDSA key ever exists for it. `registerNativePQ` MUST reject a `pq_public_key` already bound to another address.

**Notes.**

* **Bundle storage and verification.** Single-scheme user keys MUST set `secondarySchemeId = 0` and `secondaryPublicKey` empty. Hybrid-required roles MUST populate both slots with the approved lattice/hash pair (apart from the recovery-restricted successor described in §4.11.2); registration and ordinary authorization MUST verify BOTH components; only §4.11.2 permits unilateral quarantine rotation. `registerHybridBundle` MUST authenticate the existing account authority (or an approved binding/recovery proof), prove possession of both new keys, and enforce the binding invariant. Its domain-separated registration transcript extends §4.2 to bind both algorithm identifiers and public-key hashes, the role/policy, chain, registry, address, and nonce with unambiguous encoding. `rotateHybridBundle` MUST atomically apply §4.11.2, binding the complete current and successor bundles and effective boundary and verifying both current signatures (except the narrowly defined §4.11.2 quarantine case) and both successor proofs of possession. Single-key entry points MUST NOT downgrade a required bundle. The Rev 12 wire rules are normative; implementation conformance vectors and custody evidence remain activation gates under §6.5.

* The `registration_nonce` in `registration_hash` (§4.2) MUST be the current `registrationNonce` for the address and MUST be incremented on every successful registration/rotation, preventing replay of a registration signature.
* `activatePQOnly` MUST be access-controlled as written (self or recovery delegate) and MUST NOT be callable permissionlessly. An irreversible, permissionless state flip would be a protocol-level hazard.
* The dual-signature path (`registerDualSignature`) follows Kiraz–Kardas Scenario A and is **T-governance-only** (§2.2). The zkSTARK path (`registerWithProof`) follows Scenario B and is the **RECOMMENDED default** for any account whose public key is not already on-chain.
* **Sponsored / relayer-paid gasless registration (new in Revision 11).** `registerWithProof`, `registerDualSignature`, and `activatePQOnlyWithSignature` MUST NOT require `msg.sender == addr`. Allowing any third-party relayer or paymaster to pay gas is **required for unexposed cold wallets**: if a hash-hidden account had to submit `registerWithProof` itself, its outer legacy transaction would publish its `secp256k1` public key on-chain and defeat Path 2's privacy. Every sponsored call MUST authenticate `addr` cryptographically (via STARK proof or domain-separated signatures binding `chain_id`, `address(this)`, `addr`, `registrationNonce`, and `deadline` where applicable) and increment `registrationNonce` atomically on success.
* **De-anonymization warning (normative).** `registerDualSignature` publishes a recoverable ECDSA public key. Using it for a hash-hidden account converts a bunker-protected account into an at-rest-exposed one. Wallets MUST warn and MUST default to `registerWithProof` for unexposed accounts.

### 4.6 Hash-Hidden Account Migration Path

The defensive posture for currently-safe accounts is specified in §2.6. Normatively:

* An account whose secp256k1 public key is not already published on-chain SHOULD register via `registerWithProof` (§4.5, Path 2), which reveals neither the EC public key nor the address's linkage in a way that enables at-rest ECDLP recovery.
* Wallets, exchanges, and the SDK MUST NOT use the dual-signature path by default for such accounts.
* Migration tooling SHOULD surface, per account, whether its public key is already exposed (a "key-exposure status" indicator) and SHOULD recommend the bunker posture of §2.6 for exposed and unexposed accounts alike.

### 4.7 Consensus Layer: Delegate PQ Key Migration

IoTeX's Roll-DPoS consensus with 36 consensus delegates (rotating 24 active block producers per epoch) simplifies consensus PQ migration compared to Ethereum's ~1 million validators — and, unlike user wallets, it is the one place where a **hash-based scheme is both feasible and preferable**.

> **Concrete Roll-DPoS Consensus Specification (IIP-66).** **IIP-66** (*Pure-Hash Post-Quantum Roll-DPoS Consensus and Validator Control Plane*) instantiates this section concretely for IoTeX's Roll-DPoS engine (36 consensus delegates rotating 24 active block producers per epoch) using a **100% pure-hash two-tier design**: each candidate binds a cold `SLH-DSA-SHA2-192s` (`0x12`) root via `BindCandidateGuard` (also locking `operatorAddress`, `rewardAddress`, self-stake buckets, and `IIP-59` reward routing), certifies volatile-only (`mlock`ed RAM, discard-on-restart) `XMSS-SHA2_16_192` (`0x30`, `1,636 B` signature) subtrees for 5-second BFT `PROPOSAL`/`LOCK`/`COMMIT` endorsements (`29.0–41.0 KB/block`, `~46 GB/year` pruned), and co-signs hourly stateless `SLH-DSA-SHA2-192s` Epoch Finality Checkpoints (`~3.4 GB/year`). Deploying IIP-66 satisfies all consensus migration requirements of this IIP without introducing lattice assumptions or multi-terabyte annual signature growth; the unaggregated single-tier figures below remain for comparative sizing.

**Signing frequency and the stateful-signature hazard (must be engineered, not assumed).** A common assumption — "signed once per epoch, like Ethereum's lean design" — does **not** hold for IoTeX. At a 5-second block time an active block producer may sign on the order of 17,280 times per day (≈ 6.3 million per year, or ~4.2 million per year amortized across the 36 consensus delegates rotating 24 active block producers per epoch). This has two consequences:

* **Stateless (SLH-DSA):** no state hazard, but each signature is 16,224 B at SLH-DSA-SHA2-192s (§4.1.3). This makes per-block bandwidth the binding constraint (see below), and motivates aggregation.
* **Stateful (XMSS / leanXMSS):** naive persistent signing at this frequency would require multi-year hypertrees, HSM monotonic counters, and rollback-safe disaster recovery; reuse of a one-time index can enable forgery. **IIP-66 instead mandates volatile-only (`mlock`ed RAM, discard-on-restart) `XMSS-SHA2_16_192` subtrees (`h=16`, `65,536` leaves)**. Cold `SLH-DSA-SHA2-192s` (`0x12`) candidate guards, represented by `CandidateGuardRecord` keyed by immutable `candidateID`, bind `consensusSubRootPK` and certify the hot subtrees. Signers MUST prevent in-process index reuse, rotate before exhaustion, and discard rather than restore hot signing state after restart. Hourly stateless `SLH-DSA` Epoch Finality Checkpoints provide durable finality evidence under IIP-66.

**Scheme selection — IIP-66 primary consensus track.** Roll-DPoS uses the pure-hash two-tier profile above, with no lattice signatures. The 2-of-2 lattice AND hash policy in §4.1.4 applies only if a non-IIP-66 consensus profile is separately proposed and approved; it is not an automatic fallback from IIP-66.

* **Phase 1 — `QConGuardHeight`.** Activate IIP-66 candidate guards and the authenticated `consensusSubRootPK`/subtree-certification control plane.
* **Phase 2 — dual enforcement from `QConDualHeight` (Stage B rollout targeted in Phase 1, §6.1).** Require both legacy ECDSA and IIP-66 PQ consensus authentication; clients MUST verify both under IIP-66’s dual-stage rules.
* **Consensus PQ-only transition — `QConPureHeight` (end of Phase 2 target, §6.1).** Enforce IIP-66 pure-hash proposals, endorsements, and finality checkpoints; ECDSA-only delegates are excluded. The ordered governance-approved gates are `QConGuardHeight` → `QConDualHeight` → `QConPureHeight`. Account-level `activatePQOnly` (§4.5) and execution-layer PQ-only transactions (§4.4) have separate schedules.

**Bandwidth and storage sizing (revised).**

```
Scheme                    per-block (24 active)      per-day        per-year
ML-DSA-87                 111,048 B  (108 KiB)       1.92 GB/day    ~700 GB/yr
SLH-DSA-SHA2-192s         389,376 B  (380 KiB)       6.73 GB/day    ~2.46 TB/yr
XMSS/leanXMSS (~2.5 KiB, ESTIMATE)  ~60,000 B (est.)  (~59 KiB)  ~1.04 GB/day  ~378 GB/yr
Hybrid (ML-DSA-87 + SLH-DSA-192s) 500,424 B (488.7 KiB) 8.647 GB/day 3.156 TB/yr
IIP-66: XMSS-SHA2_16_192 + Hourly SLH-DSA Checkpoint
                          29.0–41.0 KB/block         ~260 GB/yr unpruned; ~46 GB/yr pruned
```

The IIP-66 row reports its protocol sizing and retention model; the single-tier rows assume 24 active-producer signatures per block (out of 36 consensus delegates) and are not identical traffic models. Direct verification of the applicable IIP-66 signatures, certificates, and checkpoints is the baseline acceptance rule; both components are required only for hybrid profiles. Signature aggregation MAY be enabled only under §4.7.1. PQ migration MUST NOT depend on an unreviewed aggregation design. An unaggregated deployment still requires measured evidence that block propagation, verification, storage, and consensus timing remain within approved limits; otherwise the affected activation MUST be deferred or its resource parameters explicitly revised.

> **Illustrative hybrid cost, corrected in Revision 8.** ML-DSA-87 (4,627 B) + SLH-DSA-192s (16,224 B) = 20,851 signature bytes per signer. Assuming exactly 24 active-producer signature pairs per block and a 5-second block interval: 500,424 B/block, 8,647,326,720 B/day, and 3,156,274,252,800 B per 365-day year. This is approximately 28.5% more signature bytes than SLH-DSA-192s alone, not a doubling. These are scenario calculations, not measured protocol traffic: they exclude keys, framing, additional consensus messages, retransmission, and failed rounds. Actual signer counts, block interval, and messages per round MUST be pinned to the target release in §6.5 before activation.

> **Native verification is necessary but not sufficient.** Consensus aggregation MUST NOT use a pairing-based proof wrapper as its authorization boundary. Native STARK verification removes that wrapper dependency, but does not by itself establish quantum soundness, circuit correctness, or implementation security. The additional requirements in §4.7.1 apply independently of the migration-contract verifier choices in §4.9.

**BLS / IIP-52 transition.** IIP-52 shipped candidate `BLSPubKey` registration and proof-of-possession (`EnforceBLSPoP`) in mainnet Zanzibar staking state. Active `BLS12-381` block-signature aggregation (`iotex-core#4843/#4851`) was never enabled on mainnet. IIP-66 directly supersedes that unactivated aggregation path with pure-hash consensus; this migration does not depend on an intervening BLS aggregation deployment.

### 4.7.1 Aggregation Assurance and Activation Gates

**Security boundary.** A proof that replaces direct signature checks becomes part of authorization. A proof-system, circuit, or verifier failure can bypass the applicable signature policy without breaking its signature algorithms, including both components of a hybrid bundle. An aggregate MUST prove the same acceptance predicate as direct verification, not merely possession of a signature-shaped object.

Before activation, the aggregation deployment specification MUST publish:

1. **Pinned construction:** proof-system and verifier versions, source commit and build hashes, verification-key or program/circuit identifiers, transcript/hash choices, fields, recursion layers, query counts, claimed classical and quantum security targets, and the analysis supporting those targets. A native STARK label is not a security proof.
2. **Complete statement binding:** chain and protocol version, message/domain digest, block height and consensus round/step, committee epoch and authenticated committee root, ordered signer identities or a canonical bitmap, signature algorithms and bundle/policy versions, and the threshold/weight rule. For hybrid-required roles, both lattice and hash signatures MUST verify for every counted signer; for IIP-66 consensus, the complete native signature, certificate, and checkpoint predicate MUST hold; duplicates, unauthorized signers, stale committees and cross-context replays MUST be rejected.
3. **Assurance evidence:** independent cryptographic and implementation reviews, arithmetic/circuit and serialization conformance tests, differential comparison against direct verification, malformed-proof and false-statement tests, fuzzing, and deterministic cross-platform verifier results. Published review findings MUST be resolved or explicitly block activation.
4. **Resource envelope:** hardware/software and workload definitions; proof and original-signature sizes; peak memory; prover throughput and tail latency; worst-case invalid-proof verification; block propagation, consensus-round, and synchronization effects; and adversarial per-block limits. Protocol limits MUST be numeric, reproducible, and approved before activation; no unbenchmarked gas estimate is an activation constant.
5. **Availability and failure procedure:** identify who can produce proofs, redundant prover operation, timeout behavior, and retention/availability of the underlying signatures and committee evidence for an explicitly specified interval. Missing or invalid proofs MUST NOT cause fail-open authorization. If an unaggregated mode is enabled, it MUST verify all original signatures and certificates required by the applicable profile within separately specified byte/work limits. If no valid mode is available, the operation MUST be rejected or the affected service safely halted under pre-authorized rules.
6. **Suspected-unsoundness response:** provide an independently authenticated way to disable new aggregate-based authorizations. The disabling authority MUST NOT depend solely on the suspect proof verifier. Treatment of already finalized history MUST be a separate, explicit governance decision; disabling a verifier MUST NOT silently rewrite historical validity.

Aggregation MAY activate only after the deployment passes §5.4 where custody is implicated, the relevant §6.5 dependency entries are ready, and governance approves exact activation parameters. Consensus-node aggregation and on-chain migration verification are separate deployments and MUST be assessed separately. A prototype or a benchmark on another chain does not satisfy this gate.

### 4.8 Hardware, Secure-Element & Application Credential Migration

A specialized migration path for long-lived hardware modules, HSMs, secure elements, and autonomous application/agent credentials:

* **Hardware & Credential PQ Key Provisioning.** New hardware modules, HSMs, secure elements, and autonomous application/agent credentials SHOULD be provisioned with PQ key pairs at manufacture or initialization. The scheme MUST be chosen by **signing role**, not by a single deployment-wide default:
  * **Identity/certificate signing** (low-count — a hardware identity, secure-element root, or credential certificate is signed rarely, well under the 2^24-per-key cap): the **SP 800-230 limited-use sets** (§4.1.2) when final, otherwise **SLH-DSA-SHA2-192s (Category 3, hash-only)**.
  * **Data & operational signing** (high-count — telemetry, attestations, autonomous agent or automated authorizations, potentially exceeding 2^24 over a credential's life): **SLH-DSA-SHA2-192f** (2^64 capacity, faster than the `s` variant) or a **stateful WOTS/XMSS** scheme with hardware-enforced state discipline where the firmware or HSM can guarantee it. The **SP 800-230 limited-use sets MUST NOT be used here**, because high-frequency signing would exhaust their 2^24-per-key limit.
  Native-PQ hardware and application credentials MUST be registered via `registerNativePQ` (§4.5, Path 3); they have no secp256k1 key and MUST NOT be required to produce an ECDSA signature to bootstrap.
* **Legacy Hardware & Credential Migration.** Existing hardware modules, secure elements, and autonomous credentials with secp256k1 keys register PQ keys via a TEE-assisted proving service. The legacy key authenticates to the TEE, the TEE generates a PQ key pair and a zkSTARK migration proof, and the proof is submitted to the PQ Key Registry on behalf of the credential. Because the legacy key is used here, this path is **T-governance-only** (§2.2); deployed modules and credentials SHOULD complete migration and iPACT commitment (§4.10) as early as practical.
* **Lightweight Verification.** Resource-constrained hardware modules or secure elements that cannot perform PQ signature verification locally MAY delegate verification to trusted gateway or off-chain compute verifier nodes holding PQ-verified certificates.

**Application-layer credential carve-out (new in this revision).** The precompile (`0x64000B`) and the PQ Key Registry are **general-purpose primitives**. A downstream protocol MAY consume them for **application-layer credential issuance, verification, and renewal independently of account-level enforcement timing**. Specifically, an application-layer or hardware-backed credential layer (hardware-bound attestations, verified-hardware proofs, autonomous agent identities, presence/challenge-response credentials) MAY be PQ-deployable on the Phase 1 timeline without waiting for Phase 2 hybrid enforcement on user accounts. This IIP imposes no account-level dependency on such application-layer use; the registry's `registerNativePQ` path exists precisely to give such credentials a first-class, non-ECDSA anchor.

### 4.9 zkSTARK Proof System for Migration

BN254 pairings are neither quantum- nor AI-resistant, and BN254 offers only ~100-bit classical security as well, further unsuited to long-term use.

Two deployment options are therefore specified, and the verifier choice MUST be stated explicitly rather than implied:

* **Option 1 — Native STARK verification (`ZKStarkColdVerifier`, T-break-sound).** The on-chain verifier called by `PQKeyRegistry.registerWithProof` (`0x640001`) is a dedicated **FRI/STARK verification system contract (`ZKStarkColdVerifier`)** pinned at **`0x0000000000000000000000000000000000640002` (`0x640002`)** that checks the transparent hash-based STARK proof directly, with no pairing-based wrapping. This is the only fully post-quantum option. Its gas cost is higher than the ~200,000–500,000 figure assumed in Revision 2 and MUST be re-benchmarked (§13.3).
* **Option 2 — Wrapped verification (T-governance-only).** If the SP1 Solidity (Groth16/BN254) verifier is used for the interim, the migration-proof path MUST be labeled **T-governance-only** (§2.2) and MUST be replaced by Option 1 before T-break. Until that replacement ships, the IIP MUST NOT claim the migration path is "quantum-safe end to end."

**Path A — Address-binding circuit (T-governance-only).** Adapted from Kiraz–Kardas §6.2:

```
Public inputs:  IoTeX address a_iotex (20 bytes), PQ public key pk_pq
Private inputs: Uncompressed secp256k1 public key Q_u (65 bytes), ECDSA signature σ
Constraints:
  1. Address binding: Keccak-256(Q_u[1:65])[12:32] == a_iotex
  2. Ownership proof: ECDSA.Verify(Q_u, Keccak-256(a_iotex || pk_pq), σ) == 1
```

> **T-break caveat (normative).** Constraint 2 is satisfiable by anyone who knows the exposed private key. After T-break, a CRQC can forge σ and bind its own `pk_pq` to the address. This circuit MUST be labeled **T-governance-only** and MUST NOT be relied upon to recover funds after T-break.

**Path B — Mnemonic/seed-preimage circuit (T-break-sound *only if the witness is a true preimage*).** For wallets using BIP-39/BIP-32 HD derivation:

```
Public inputs:  IoTeX address a_iotex, PQ public key pk_pq
Private inputs: ρ = the mnemonic-derived entropy/pre-image (NOT sk)
Constraints:
  1. sk = KDF(ρ)             (e.g., PBKDF2/BIP-32 derivation from ρ)
  2. sk · G = Q              (secp256k1 point multiplication)
  3. Keccak-256(Q_uncompressed[1:65])[12:32] == a_iotex
```

> **Security-critical:** the witness MUST be `ρ`, the value from which `sk` is *derived*, and MUST NOT be `sk` itself. If `sk` is the witness, the circuit is T-governance-only (a CRQC derives `sk` and satisfies it). Implementers MUST verify that the derivation is not invertible in the circuit and MUST NOT accept any structure in which `sk` alone suffices. It is RECOMMENDED that this circuit be restricted to derivation schemes (e.g., hardened BIP-32) whose preimage remains hidden after `sk` is known, and this SHOULD be documented per wallet type.

Multiple migration proofs MAY be aggregated via tree-based recursive STARK aggregation, reducing on-chain verification cost. A batch of N proofs aggregates into a single proof of approximately constant size (~1.8 MB for SP1 compressed). On IoTeX, the verifier is either the native FRI/STARK verification precompile (Option 1) or the wrapped SP1 Solidity verifier (Option 2), per the corrected analysis above; the chosen verifier, and its T-break soundness, MUST be recorded in the deployment specification. Verification gas for Option 1 is to be re-benchmarked and is expected to exceed the ~200,000–500,000 figure carried from Revision 2 (§13.3); Option 2's gas is the wrapping-based figure but is not T-break-sound.

### 4.10 iPACT: IoTeX Provable Address-Control Timestamps

Adapted from [Paradigm's PACTs proposal](https://www.paradigm.xyz/2026/05/pacts-protecting-your-bitcoin-from-a-quantum-sunset), iPACTs allow holders of quantum-vulnerable IoTeX addresses to silently and cheaply prove, **before** CRQCs arrive, that they control their private keys. Unlike the T-governance-only paths of §4.9, an iPACT is **T-break-sound**: a CRQC that later derives `sk` cannot reconstruct the holder's off-chain `salt`, and cannot backdate a commitment.

> **Timing is the entire value.** An iPACT is worth exactly as much as its timestamp predates T-break. This revision therefore moves iPACT generation into **Phase 0** (§6.1) and requires the cutoff to be set as early as participation allows.

#### 4.10.1 Commitment Generation

The holder generates:

```
salt          = random(32 bytes)
msg           = Encode("iPACT/v1", "iotex-mainnet", ioAddr, salt)
control_proof = ECDSA.sign(secp256k1_privkey, keccak256(msg))
commitment    = keccak256("iPACT/v1 commitment" || salt || keccak256(control_proof))
```

`ioAddr` is the IoTeX address (20 bytes, derived from `keccak256(secp256k1_pubkey)[12:32]`), and `Encode` is a canonical ABI-encoding function. The holder stores the salt, the ECDSA control proof, and the timestamp proof in a secure location. This requires no on-chain transaction when using Method A and reveals nothing about the control proof, salt, public key, address, or which coins the holder owns.

#### 4.10.2 Timestamping Methods

* **Method A: OpenTimestamps via Bitcoin.** The commitment hash is submitted to the OpenTimestamps calendar server, which aggregates it into a Merkle tree and embeds the root in a Bitcoin `OP_RETURN` output. Strongest timestamp guarantee; the holder retains the `.ots` proof file; no IoTeX transaction required.
* **Method B: IoTeX On-Chain Commitment.** The commitment hash is submitted to a `PACTRegistry` contract on IoTeX, storing `mapping(bytes32 => uint64)` from commitment to block number. IoTeX-native timestamping; requires one transaction (~41,000 gas); reveals nothing (the commitment is opaque).
* **Method C: Ethereum On-Chain Commitment.** The commitment hash is submitted to an Ethereum contract, providing an independent timestamp anchored to Ethereum's security.

Holders SHOULD use multiple methods for redundancy. The rescue protocol accepts any method whose timestamp predates the governance-defined cutoff.

```solidity
contract PACTRegistry {
    mapping(bytes32 => uint64) public commitments;
    event CommitmentRegistered(bytes32 indexed commitment, uint64 blockNumber);
    function register(bytes32 commitment) external {
        require(commitments[commitment] == 0, "Already registered");
        commitments[commitment] = uint64(block.number);
        emit CommitmentRegistered(commitment, uint64(block.number));
    }
    function getTimestamp(bytes32 commitment) external view returns (uint64) { return commitments[commitment]; }
}
```

#### 4.10.3 Cutoff Date

The governance-defined cutoff is the timestamp before which an iPACT MUST have been created to be accepted. It MUST be set conservatively early — before any credible evidence that a CRQC could derive secp256k1 keys — and is a Phase 0/Phase 2 governance decision. The recommended default is the earliest block at which commitments can be reliably timestamped (i.e., Phase 0 activation), **not** Phase 2 activation as in Revision 1.

#### 4.10.4 iPACT Rescue Protocol

Upon activation of the legacy sunset (Phase 3), a `PACTRescue` contract is deployed alongside the `PQRescue` contract. To rescue funds, the claimant submits a STARK proof of the statement:

> "I know values `salt`, `control_proof`, and `secp256k1_privkey` such that: (1) `pk = secp256k1.pubkey(secp256k1_privkey)`; (2) `ioAddr = keccak256(pk)[12:32]`; (3) `ioAddr == claimed_address`; (4) `msg = Encode("iPACT/v1", "iotex-mainnet", ioAddr, salt)`; (5) `ECDSA.verify(pk, keccak256(msg), control_proof) == true`; (6) `commitment = keccak256("iPACT/v1 commitment" || salt || keccak256(control_proof))`; (7) `commitment` was timestamped before `cutoff_date`; and (8) `pq_destination` is the post-quantum address to which rescued funds are sent."

Public inputs: `(claimed_address, commitment, timestamp_proof_root, cutoff_block, pq_destination, pq_algorithm_id)`. Private inputs: `(secp256k1_privkey, pk, salt, control_proof)`. The STARK proof is post-quantum secure. On success, `PACTRescue` transfers the balance to `pq_destination`, which MUST have a registered PQ key. The rescue transaction is bound to the commitment and MUST be single-use (see §4.10.6).

#### 4.10.5 iPACT-Hardware Extension

For hardware modules, HSMs, secure elements, and hardware-backed application credentials, an extended format is defined:

```
msg = Encode("iPACT-HW/v1", "iotex-mainnet", hardwareAddr, hardwareProfile, salt)
```

where `hardwareProfile` is a standardized identifier (e.g., `"hsm-module"`, `"secure-element"`). Hardware manufacturers and custody operators SHOULD generate iPACTs for all deployed modules during provisioning and MAY refresh them during firmware updates, storing salts and proof files in secure enclaves or operator/manufacturer KMS.

#### 4.10.6 Refresh, Replay, and Renewal Semantics (new in this revision)

To make the iPACT-Hardware extension buildable by downstream protocols, the following semantics are normative:

* **Refreshable, not one-time.** A hardware module, credential operator, or holder MAY publish multiple iPACT commitments over its lifetime (e.g., on each firmware update or re-attestation). Each commitment incorporates a distinct `salt` and a `nonce`.
* **Earliest-valid rule.** The rescue predicate accepts the **earliest** commitment whose timestamp is strictly before the cutoff, and rejects any commitment at or after the cutoff. Refreshing after the cutoff produces a commitment that cannot be used for rescue (it is evidence of continuity, not entitlement).
* **Single-use and monotonic binding.** Each commitment is single-use: once redeemed, it MUST be marked consumed on-chain and MUST NOT authorize a second transfer. Commitment preimages MUST be domain-separated by an increasing `nonce` so that publishing a refresh cannot be linked to, or substitute for, an earlier entitlement.
* **Interaction with hardware re-attestation.** Where a hardware module periodically re-attests (verified-hardware-proof renewal), the renewal is independent of the iPACT cadence: the iPACT proves *control of the legacy key at time T*, while hardware re-attestation proves *the hardware module is genuine at time T'*. The two MAY share a provisioning channel but MUST NOT share a preimage; renewal MUST NOT invalidate an earlier, pre-cutoff iPACT.
* **Hardware refresh MUST be derivable from the secure element or HSM** and MUST NOT require the legacy private key to leave the hardware boundary.

### 4.11 Cryptographic Agility and Re-parameterization

Cryptographic agility is a first-class design principle. The precompile supports multiple algorithm identifiers and the PQ Key Registry supports rotation. If an algorithm is weakened — as happened with isogeny-based SIKE in 2022, and as Buterin warns could happen to lattices — accounts can rotate to another active algorithm without protocol changes.

Agility is given teeth by an explicit **re-parameterization procedure**:

* **Trigger.** A re-parameterization IIP MUST be opened if any of the following holds: (a) published cryptanalysis reduces the concrete core-SVP (or equivalent) cost of the deployed parameter set by more than a governance threshold (proposed: 32 bits); (b) NIST issues a revised or superseding specification; (c) a classical algorithm materially faster than Pollard-ρ for ECDLP appears (a §9.2 non-quantum trigger); or (d) a structural break of a deployed *assumption family* (not merely a parameter set) becomes credible. The **response deadline is graded, not fixed at 90 days** (corrected in Revision 3): for (a)/(b) the deadline is 90 days; for a structural/assumption-family event (c)/(d) the deadline is **7 days** to convene the Cryptographic Review Committee (§14) and **30 days** to the emergency track (§6.2). A 90-day response is too slow for a structural event.
* **Owner.** The 36 consensus delegates (rotating 24 active block producers per epoch) MAY propose, but re-parameterization for a *deployed* algorithm REQUIRES a community governance vote (§14); the **Cryptographic Review Committee (§14)** MUST publish an impact assessment first.
* **Dry-run.** The network MUST exercise at least one non-critical algorithm-identifier rotation on testnet before mainnet PQ-only mode activates. Agility that has never been exercised is not agility.
* **Substitution policy (revised in Revision 3).** The correct response depends on the *kind* of progress:
  * **Gradual weakening** of a parameter set (a few bits of margin lost): increase parameters first, then migrate to SLH-DSA. This is the sequence Revision 2 specified, and it remains correct for incremental progress.
  * **Structural break:** parameter inflation MUST NOT be presumed sufficient. The affected component MUST enter the lifecycle in §4.11.1. Hybrid-required roles MUST preserve the AND rule and follow §4.11.2; replacing lattice AND hash by hash-only is not an authorized automatic fallback.
  * **Hash functions:** changes to a standardized hash, round count, or output width require a separately identified, analyzed profile and explicit activation; clients MUST NOT locally modify standardized primitives as an emergency workaround.

#### 4.11.1 Algorithm Retirement State Machine

**IIP-67 tier enforcement (normative).** All account paths query `CipherRegistry.getScheme(schemeId).tier` at execution height, including native Type `0x05` validation, registry enrollment/rotation, sponsored activation, recovery, and contract account verification. `UNREGISTERED` and `TIER_0_SHADOW` cannot authorize accounts. `TIER_1_COMBINER` is valid only inside a 2-of-2 AND bundle paired with `TIER_2_ANCHOR`. `TIER_2_ACTIVE` and `TIER_2_ANCHOR` may authorize single-key accounts subject to role restrictions. `TIER_3_QUARANTINED` cannot authorize ordinary operations or new enrollment. Lifecycle graduation is `TIER_0_SHADOW` → `TIER_1_COMBINER` → `TIER_2_ACTIVE` / `TIER_2_ANCHOR` under IIP-67 governance; emergency quarantine requires 17 distinct active block-producing delegates out of the 24 active epoch producers (from the 36 consensus delegates). No local status flag overrides these tiers. The conservative SLH-DSA anchor floor MUST be `SLH-DSA-SHA2-192s` (NIST Category 3); `0x0012` is its canonical identifier. A Category-1 SLH-DSA key MUST NOT qualify as an anchor.

The retirement states below are additional role/verifier restrictions, not alternative `CipherRegistry` tier values. Both policies MUST permit an operation; quarantine recovery is limited to §4.11.2 and cannot bypass an independently disabled recovery authority.

**Scope and registry.** Lifecycle state MUST be recorded against an unambiguous scheme/parameter-set identifier and, where needed, a role, policy profile, verifier version, or chain. A disabled proof verifier is not necessarily a broken signature algorithm. Each lifecycle entry MUST include its policy version, effective height, decision authority, evidence reference, successor/recovery policy, and applicable notice period.

| State | New registration and policy enrollment | Existing authorizations |
| --- | --- | --- |
| **ACTIVE** | Permitted under the current profile | Verified under the current profile |
| **REGISTRATION_CLOSED** | New enrollments using the affected component prohibited; migration to an approved successor permitted | Remain valid unless separately restricted |
| **RETIRING** | Same restrictions as REGISTRATION_CLOSED | Accepted only before the announced disabling boundary, subject to any explicit role restrictions |
| **DISABLED** | Prohibited | New operations relying on the affected component rejected at and after the boundary |
| **RECOVERY_RESTRICTED** | No ordinary enrollment using the disabled component | Only a specifically pre-authorized recovery predicate is accepted; ordinary spending/attestation is not reinstated |

The normal path is ACTIVE → REGISTRATION_CLOSED → RETIRING → DISABLED; a pre-authorized emergency MAY skip notice states. RECOVERY_RESTRICTED is available only when a separately defined recovery predicate exists. DISABLED is terminal for an identifier; reintroduction requires a new explicit policy/identifier and review, not rollback of a status flag. Every change MUST be authenticated, versioned, and auditable. A precompile retained for historical or non-authorizing use MUST NOT override a disabled authorization policy.

**Time semantics.** Validity of a new operation is evaluated at its inclusion/execution height, not its mempool-arrival time. Nodes MUST revalidate pending transactions at the boundary. A commitment created before retirement does not grandfather an ordinary signature unless the published recovery policy explicitly says so. Historical blocks continue to be checked under their historical rules; a current disablement MUST NOT retroactively invalidate finalized history.

#### 4.11.2 Mandatory AND Bundles, Rotation, and Recovery

**Scope and normal operation.** This subsection’s AND-bundle rotation and recovery rules apply to high-value admin roles and any separately approved non-IIP-66 hybrid role. Those authorizations MUST satisfy lattice AND hash under §4.1.4. IIP-66 consensus instead achieves assumption minimality through pure SHA-2 (`SLH-DSA-SHA2-192s` + volatile `XMSS-SHA2_16_192`), with reserved SHAKE-256 kernel agility (`0x22`, `0x32`); its candidate/root rotation and recovery follow IIP-66, not a lattice requirement. Reserved identifiers require explicit activation before use. Registering an alternative key does not create an OR spending path. Partial verification, a missing signature, or disabling one component MUST NOT silently turn AND into OR or single-component authorization.

**Rotation.** Ordinary replacement of either component MUST authenticate the exact successor bundle and policy using the current complete AND policy, prove possession of both successor keys, and bind the role, chain/contract, current and successor bundle hashes, monotonic policy version/nonce, and effective boundary. Updates MUST be atomic; duplicate, stale, or cross-context updates MUST fail. A compromised component alone MUST NOT rebind ownership.

**Quarantine rotation (normative; IIP-67 Draft 2 §5.2–5.3).** When exactly one registered companion is `TIER_3_QUARANTINED`, ONLY the surviving unquarantined `TIER_2_ANCHOR` leg may unilaterally authorize one-way `rotateHybridBundle` replacement of that companion. A `TIER_1_COMBINER` or `TIER_2_ACTIVE` leg MUST NEVER unilaterally remove or replace a `TIER_2_ANCHOR`, even when that anchor is quarantined; a quarantined or non-anchor signer MUST NEVER authorize this exception. The surviving anchor's scheme and public key MUST remain unchanged. This permits rotation only, never spending, PQ-only activation, arbitrary calls, or an AND-to-OR conversion.

**Atomic recovery predicate.** Recheck both current tiers at execution height. The surviving anchor signs a dedicated `IoTeX-PQ-Rotate-v1` transcript binding `uint64_be(evmChainId)`, registry address (20 bytes), account (20 bytes), current and successor bundle hashes (32 bytes each), `uint64_be(registrationNonce)`, and `uint64_be(deadlineBlock)`; require the current nonce and inclusion height no later than the deadline. Bundle hashes are Keccak256 of `uint16_be(primaryId) || keccak256(primaryKey) || uint16_be(secondaryId) || keccak256(secondaryKey)`. Both successor keys prove possession over the same transcript, including the retained anchor. The replacement MUST be a valid registered signature scheme allowed by the successor policy, never shadow, unregistered or quarantined; a combiner requires the retained anchor. Ordinary high-value operation retains §4.1.4's cross-family policy; an anchor/anchor recovery bundle may be installed under IIP-67 but MUST remain restricted to recovery until that role policy is satisfied. The account and deadline are explicit `rotateHybridBundle` arguments; the nonce and immutable role policy are read from registry state. A healthy sponsor account may carry this call in Type `0x05`; the quarantined account MUST NOT use a weakened outer transaction predicate. Normal rotations use the same transcript and preserve the role policy, with the atomic execution height as the effective boundary. The quarantined current signature MUST be empty and MUST NOT count as authorization. Reuse, replay, changes to the retained anchor, missing successor proofs or unauthorized role changes MUST revert without state mutation. Atomically update both slots and ownership indexes and increment the nonce; an arbitrary gas sponsor acquires no authority.

**Failure default and recovery authority.** Outside this exact quarantine predicate, ordinary rotation requires both current signatures and both successor proofs. Unavailability alone does not trigger unilateral recovery. If neither leg is a surviving permitted anchor, including when both are quarantined, operations halt unless a separately enrolled and unaffected recovery authority satisfies the complete role policy. A standing backup does not provide ordinary single-component authorization. Loss of one family cannot silently relax the cross-family policy for ordinary high-value operations.

**Recovery availability.** Enrollment does not guarantee recovery: the deployment MUST specify what happens when recovery credentials are lost or also affected. No valid surviving authority means no automated ownership reassignment. Disputed or unrecoverable accounts remain subject to separately settled governance policy, not ad hoc operator discretion.

#### 4.11.3 Retirement Authority and Emergency Coordination

The CRC supplies evidence and advice; it does not itself change acceptance rules. Each deployment MUST identify the existing governance authority, exact approval threshold, notice/timelock rules, emergency scope and expiry, and the credentials securing decisions. A decision MUST NOT rely solely on an algorithm or aggregate verifier identified as compromised. If no unaffected authenticated authority is available, affected operations halt under the pre-specified rule; a new coordinated protocol decision is required to resume.

Procedural response deadlines in §4.11 and §9 are readiness obligations, not guaranteed protection windows. A covert break may precede detection. Emergency preparation MAY begin immediately; enactment still requires an authenticated action under the published policy. Emergency powers MUST NOT automatically reactivate disabled identifiers or weaken mandatory AND authorization.


### 4.12 Multisig and Account Abstraction

Contract accounts (Gnosis-Safe-style multisigs, ERC-4337 accounts) hold a substantial share of value and are **not** automatically covered by EOA-key migration. This IIP therefore specifies:

* **Protocol PQ module.** A reference, protocol-endorsed PQ verifier module (`PQVerifierLib.sol`) and a multisig/AA migration contract SHOULD be provided as public goods (§17), letting existing contract accounts add a PQ spending path without redeployment where possible, or via a defined migration transaction where not.
* **Off-chain confirmations.** Multisig confirmations SHOULD be collected off-chain (signed messages, not on-chain confirmation transactions) wherever the wallet exposes that option, so signer public keys are not published on-chain. This is a direct hedge: if ECDSA degrades faster than expected, an off-chain multisig "degrades gracefully" instead of exposing every signer key.
* **Deadline.** Contract accounts SHOULD be migrated before Phase 3, and a registry of un-migrated, high-value contract accounts SHOULD be published to prioritize outreach.

### 4.13 Rationale

* **Why ML-DSA-65 (not -44) as the user default?** Because the horizon is a decade-plus and lattices carry a *concrete-security* risk (§2.3) that is best managed with headroom; Category 2 is retained only for bounded/low-value contexts. The cost is ~1 KiB more per transaction — far cheaper than a second migration.
* **Why mandate lattice AND hash for high-value admin roles?** IoTeX chooses protection against a single signature-component forgery before detection, accepting added resource and custody costs. Shared dependencies and implementation failures remain relevant (§12.8). Ordinary user accounts MAY use a single supported scheme; they are not a fallback authorization path for hybrid-required roles.
* **Why is SLH-DSA co-primary rather than a fallback?** Per §1.5 and §3.1, a deployer may reasonably prefer *no structured assumptions*. Making SLH-DSA an equal-status option lets that deployer act without waiting for a protocol change.
* **Why not FN-DSA/Falcon?** Floating-point Gaussian sampling and side-channel sensitivity make it a poor fit for constrained hardware/secure elements and for constant-time client code; it is reserved for a future IIP.
* **Why not an EdDSA-style seed migration?** IoTeX is secp256k1/ECDSA; the deterministic-seed property that makes Sui's DMS work is absent (§3.4). The mnemonic-preimage circuit (§4.9, Path B) is the closest analogue and is explicitly bounded.
* **Why is there a separate bunker track?** Because it is the only defensive measure that is (a) free, (b) protocol-independent, and (c) effective specifically for the largest, most-exposed holders, who are also the ones the ecosystem cannot afford to lose. Round-efficiency of a migration is measured in *value protected per unit of change*, and the bunker track dominates on that metric.

## 5. Technology Stack

### 5.1 Cryptographic Libraries

Consensus-critical Go verification in `iotex-core` (`pkg/pqcrypto`, IIP-65 `#5059` and IIP-66) MUST prefer audited, deterministic, pure-Go (CGO-free) implementations, conformance-tested against NIST ACVP vectors where applicable and the pinned XMSS profile’s vectors. This avoids C memory-safety bugs and cross-platform CGO nondeterminism in consensus. `liboqs`, Rust, and C bindings MAY be used in off-chain SDKs, wallets, or cross-checking fuzz harnesses; they are not the consensus verification baseline.

| **Component** | **Library** | **Justification** |
| --- | --- | --- |
| ML-DSA | Audited, deterministic, pure-Go verifier (`pkg/pqcrypto`) | CGO-free consensus verification; NIST ACVP conformance |
| SLH-DSA | Audited, deterministic, pure-Go verifier (`pkg/pqcrypto`) | CGO-free consensus verification; NIST ACVP conformance |
| XMSS (consensus) | Audited, deterministic, pure-Go implementation | NIST SP 800-208 (`XMSS-SHA2_16_192`, OID `0x0000000E`), volatile `mlock` RAM-only per IIP-66 |
| zkSTARK prover | SP1 (Succinct) | STARK-native prover; Rust, WASM-compatible |
| zkSTARK verifier (on-chain), Option 1 | Native FRI/STARK verification precompile | T-break-sound (no pairing wrapping); higher gas, to be re-benchmarked (§4.9) |
| zkSTARK verifier (on-chain), Option 2 | SP1 Solidity verifier (Groth16/PLONK over BN254) | Interim only; T-governance-only (§4.9); NOT post-quantum |
| Hash functions | SHA-256, SHA-512, Keccak-256 | Existing IoTeX hashes; sized per §2.5 |
| Formal verification | Lean4 / Coq | Following EF's formal-verification approach |

All client-side ML-DSA and SLH-DSA code MUST use constant-time, masked implementations, and MUST support the FIPS 204 *hedged* (randomized) signing mode (see §12.3).

### 5.2 Client Modifications

* **Transaction pool:** accept and propagate Type `0x05`; validate both PQ and legacy signatures, and enforce the §12.5 mempool policy, before admission.
* **Block validation:** enforce IIP-66’s `QConGuardHeight` → `QConDualHeight` → `QConPureHeight` rules (§4.7); require both ECDSA and PQ authentication at the dual gate and pure-hash consensus at the pure gate.
* **State management:** integrate PQ Key Registry lookups (including the §4.5 binding invariant) into the transaction-validation pipeline.
* **P2P networking:** upgrade `go-libp2p` / `go-p2p` peer connections to Go 1.26 standard-library `TLS 1.3` / `QUIC` hybrid key exchange (`X25519MLKEM768`, phasing out `X25519`-only `Noise`), paired on the validator/sentry mesh (36 consensus delegates rotating 24 active block producers per epoch) with `IIP-66` `SLH-DSA`-signed 24-hour `PEER_CERT` identity certificates and optional rotating 256-bit symmetric PSKs. Note: transport encryption protects against harvest-now-decrypt-later and Eclipse/MITM attacks; it is complementary to, not a substitute for, PQ transaction and consensus signatures.
* **RPC endpoints:** expose methods for PQ key registration, migration-proof submission, key lookup, and key-exposure status (§4.6).

### 5.3 Wallet and SDK Modifications

* **iotex-antenna (JS/TS SDK):** ML-DSA/SLH-DSA key generation, signing, verification; Type `0x05` construction; SP1 WASM prover for client-side migration proofs; key-exposure status surfaced by default.
* **ioPay (mobile wallet):** PQ key generation and secure-enclave storage; TEE-based proving service for migration proofs; MUST default to `registerWithProof` for unexposed accounts (§4.5).
* **Hardware wallet integration:** add ML-DSA support. In the interim, use a hybrid approach where the hardware wallet signs the ECDSA component and a software companion generates the PQ signature — with an explicit warning that this hybrid provides no on-device PQ protection for the PQ half.

### 5.4 Custody and Signer Readiness Gates

**Scope.** Mandatory lattice AND hash custody applies to high-value admin roles and any approved non-IIP-66 hybrid role. IIP-66 consensus uses the pure-SHA-2 two-tier profile with reserved SHAKE-256 (`0x22`, `0x32`) agility, as scoped in §4.11.2.

**Separate concepts.** A lattice AND hash bundle combines cryptographic assumptions. A multisig threshold counts distinct authorizers. MPC/threshold signing distributes the generation of an individual signature. None implies either of the others. For a t-of-n hybrid committee, every counted authorizer MUST satisfy both components of its authenticated bundle unless a separately reviewed construction proves the same policy. Choosing t lattice signers and unrelated t hash signers is not automatically equivalent.

Before a role is mandated to migrate, the responsible deployment owner MUST publish a readiness matrix for all components of its applicable profile, including:

* **Pinned implementations and hardware:** exact HSM/secure-element/firmware or protected-software versions, supported parameters, key generation/import/export constraints, attestations, vendor dependencies and relevant assurance scope. Hardware support MUST NOT be inferred from an algorithm name or roadmap. Any software substitution MUST have an explicitly accepted custody risk assessment.
* **Key ceremonies and authorization:** entropy and hedged-signing policy, component separation, operator access controls, threshold membership and reconfiguration, proof of possession, message/bundle binding, logs, and a compromise/rotation runbook. A purported MPC protocol MUST identify its own security model, corruption threshold, setup, abort and concurrency behavior, and independent review; mature MPC support MUST NOT be assumed for every PQ scheme.
* **Measured service readiness:** signing/verification latency and tail behavior, peak memory, throughput for ordinary and mass-migration workloads, and unavailable-provider behavior. Results MUST use the intended device/server and key-protection configuration, not an unrelated reference benchmark.
* **Persistent stateful-signer controls (outside IIP-66):** durable one-time-index allocation before signature release; atomic update/fencing against concurrent signers; crash, retry and ambiguous-write handling; non-rollbackable backups and restore; partition, failover and disaster-recovery tests; exhaustion tracking and advance rotation. A chain scan alone cannot reconstruct signing state because unpublished signatures may have consumed indices.
* **IIP-66 volatile-signer controls:** hot XMSS seeds and indices MUST remain in `mlock`ed RAM only, with no persistence or restoration; prevent concurrent index reuse, rotate before exhaustion, and discard on restart. Readiness tests MUST cover restart, crash, failover, fresh certified subtree creation, and hourly stateless SLH-DSA checkpoints.
* **Stateless operating mode (outside IIP-66):** every persistent stateful deployment MUST also support an audited stateless-only configuration. Fallback activation and its keys MUST be pre-bound and exercised under §4.11.2. If state is uncertain, the stateful signer MUST stop; operators MUST NOT guess an index or restore old state and resume. For hybrid-required roles, replacing the hash component with a stateless alternative MUST retain the lattice AND requirement. IIP-66 follows its own volatile-subtree renewal and stateless checkpoint rules.
* **Recovery exercise:** test lost/unavailable keys, corrupted or stale backups, signer unavailability, committee changes, and provider outage. Demonstrate complete-bundle rotation for hybrid roles, IIP-66 candidate/root rotation for consensus, and policy replay rejection on testnet before the corresponding mainnet role activates.

**Acceptance.** Consensus requires readiness of the required active committee and its authenticated replacement procedure. Admin-role readiness covers every upgrade, mint, release, emergency and recovery authority in the declared scope; an ECDSA-only bypass prevents a complete PQ-readiness claim. Gaps MUST have owners and blocking status in §6.5. Missing custody capability blocks only the dependent rollout, not independent PQ engineering work. No gate is deemed satisfied merely because this IIP is published.

## 6. Migration Roadmap

### 6.1 100-Day End-to-End PQAI Sprint (`Dec 2026 – March 2027`) & Five-Phase Account Sunset

End-to-end PQAI protocol infrastructure activates across a coordinated **100-Day End-to-End PQAI Sprint (`Dec 2026 – March 2027`)**:

| **Sprint Phase** | **Window** | **Scope & Mainnet / Network Deliverables** |
| --- | --- | --- |
| **Phase I** | Days 1–30 (Dec 2026) | **IIP-66 Pure-Hash Consensus & P2P Hardening (Mainnet):** Deprecate `EIP-4844` Blob Txs (`0x03`) and `0x0a` KZG ([`iotex-core#5089`](https://github.com/iotexproject/iotex-core/issues/5089)); enforce Go 1.26 `X25519MLKEM768` on `go-libp2p` TLS 1.3/QUIC; activate `QConGuardHeight` (Stage A) and `QConDualHeight` (Stage B dual `ECDSA ∧ XMSS` Roll-DPoS endorsements + `SLH-DSA` epoch checkpoints), progressing to `QConPureHeight` (Stage C) upon committee readiness. |
| **Phase II** | Days 31–55 (Jan 2027) | **IIP-67 `BunkerNet` Experimental PQAI Testnet Launch:** Launch `BunkerNet` (`ChainID = 3`, `EVM ChainID = 4691`)—a brand-new, disruptive **experimental PQAI Testnet** deliberately separate from IoTeX's production-mirror **Canary Testnet** (`4690`)—running radical PQAI designs (`CipherRegistry` `0x670001`, deterministic `RV64IM` sandbox `0x67000C`, permissionless `BountyVaultRegistry`) unconstrained by Mainnet compatibility. Experiments on `BunkerNet` may succeed or fail and be discarded; only validated, audited technologies graduate via Canary Testnet (`4690`) to be absorbed into Mainnet (`4689`) per `IIP-63`. |
| **Phase III** | Days 56–80 (Feb 2027) | **IIP-65 & IIP-68 PQAI Assets & `BountyGuard` Buckets (Mainnet):** Activate the stateless PQ verification precompile `0x64000B` on Mainnet alongside pure-hash `SLH-DSA-SHA2-192s` (`0x0012`) `IIP-65` Bunker Mode staking buckets, Co-Custody Vaults (`PQAssetVault` `0x650001`, `iips#92`/`#93`), and `IIP-68` canonical Mainnet `BountyGuard` staking-bucket bounties. |
| **Phase IV** | Days 81–100 (By March 2027) | **IIP-64 PQAI Accounts — End-to-End Mainnet Activation:** Building on `0x64000B` (active from Phase III), complete end-to-end account activation with `PQKeyRegistry` (`0x640001`), `ZKStarkColdVerifier` (`0x640002`) for relayer-sponsored gasless ZK cold-wallet rescue (`registerWithProof`), `Type 0x05` transactions (including `IIP-65`/`IIP-66`/`IIP-68` sponsor transport), `EIP-7702` (`0x04`) authorization key guard (§4.4), and `iPACT` commitment generation (§4.10). |

Following **Phase IV** Mainnet activation in March 2027, user-account migration and legacy ECDSA retirement proceed across the five lifecycle modes referenced throughout this specification:

| **Phase** | **Time Period** | **Objective** | **Key Deliverables** |
| --- | --- | --- | --- |
| **Phase 0: Foundation** | Dec 2026 – Feb 2027 (Sprint Phases I–III) | Ship pure-hash consensus, `BunkerNet`, pure-hash bunkers, `0x64000B`, & prune unused ECC bloat | Complete **IIP-66** Pure-Hash Consensus & P2P Hardening (Dec 2026), **IIP-67** `BunkerNet` launch (Jan 2027), and **IIP-65** / **IIP-68** PQAI Assets & `BountyGuard` Buckets with stateless `0x64000B` activation (Feb 2027); deprecate `0x03`/`0x0a` KZG; **publish the §2.4 exposure census** |
| **Phase 1: Core Execution & Account Activation** | By March 2027 (Sprint Phase IV) | End-to-end Mainnet activation of PQAI Accounts, `0x640001`/`0x640002`, `Type 0x05`, `EIP-7702` guard, & gasless ZK rescue | Hard fork completing end-to-end account activation atop Phase III's `0x64000B`: `PQKeyRegistry` (`0x640001`), `ZKStarkColdVerifier` (`0x640002`), `Type 0x05` (including `IIP-65`/`IIP-66`/`IIP-68` sponsor support), §4.4 **`EIP-7702` (`0x04`) key guard**, relayer-sponsored gasless ZK cold-wallet rescue (`registerWithProof`), and `iPACT` commitments (§4.10) |
| **Phase 2: Hybrid Enforcement** | Post-March 2027 – 2029 | Make PQ the primary authentication mechanism while retaining compatibility | Default new accounts in official wallets to PQ-capable; enforce `Type 0x05` for PQ-registered accounts; complete `QConPureHeight` (if not already active from Sprint Phase I); evaluate aggregation under §4.7.1 independently of baseline PQ activation; expand hardware, secure-element, and application-credential migration; publish full security audit |
| **Phase 3: Legacy Sunset** | 2029 – 2031 | Restrict and eventually eliminate classical ECDSA | Soft fork: legacy types accepted only from senders without a registered PQ key; grace period with automated migration, exchange partnerships, and device OTA; `iPACT` and `registerWithProof` ZK rescue remain open; **governance vote** on unmigrated accounts (preserve / time-locked freeze / burn) per §14 |
| **Phase 4: PQ-Native** | Post-Sunset (2031+) | Complete the transition to PQ-only operation | Hard fork: legacy ECDSA transactions no longer processed; rescue paths remain for late migrants with valid pre-cutoff iPACTs; retain pure-hash consensus (`ecrecover` follows the §11 deprecation schedule); evaluate STARK aggregation for execution-layer verification and emerging PQ algorithms via §4.11; publish final migration report |

### 6.2 Emergency Track

The emergency track activates on either a quantum trigger (credible evidence of a CRQC capable of at-rest attacks) or a **non-quantum trigger** (a classical/algorithmic break of secp256k1 or of a deployed PQ assumption — see §9.2), before Phase 3 completion:

* **Immediate (within 48 hours):** issue an ecosystem advisory; activate PQ-only processing for all PQ-registered accounts; coordinate emergency key rotation with exchanges and custodians. The same 48-hour clock applies to a **non-quantum** trigger, which will typically present as anomalous authorizations from known-exposed accounts rather than as a hardware announcement (§9.2, C4).
* **Short-term (within 2 weeks):** emergency hard fork requiring PQ authentication for high-value transactions (> 10,000 IOTX); a *gated* hold on accounts with exposed keys that have not registered a PQ key — **the hold MUST be released only by a PQ-sound proof or a pre-cutoff iPACT** (a hold releasable by an ECDSA registration signature is forgeable post-break; see §14); deploy a commit-delay-reveal protocol for legacy transactions.
* **Medium-term (within 3 months):** accelerate Phase 4; implement the BIP-361-style rescue for all accounts with provable ownership; **explicitly announce that exposed keys are, from this point, unrecoverable by cryptographic means** and that only pre-committed iPACTs survive.

### 6.3 Dependency Order

Dependencies are tracked per capability and role under §6.5. Before a role activates, its authorization, custody and resource gates MUST pass; proof-mediated operations additionally require the applicable verifier assurance. Baseline direct PQ verification MAY activate independently of optional aggregation or unresolved dormant-fund policy. Legacy sunset requires approved recovery/eligibility and failure policy for affected accounts. A deployment MUST NOT claim a gate has passed without published evidence.

### 6.4 Pre-Staged Recovery Mode (proposed)

> **Status: proposed recovery-mode design, not activation authority.** Subsection §6.4 records design options. The already normative AND policy and the lifecycle/assurance constraints in §4.11 and §5.4 apply to any implementation; this section does not silently approve a switch or relaxation of authentication.

The emergency track (§6.2) assumes a decision can be taken and a fork shipped when a break occurs. If a classical/AI break arrives with no warning (§9.2), that may be too slow. The proposed mechanism pre-stages the response:

* **6.4.1 Pre-staged backup credentials (proposed).** User accounts MAY pre-enroll a hash-based backup under an explicit profile. For high-value admin roles (and any approved non-IIP-66 hybrid role), a hash-only backup MUST NOT bypass the AND policy of §4.1.4; pre-enrolled recovery MUST comply with §4.11.2. IIP-66 consensus follows its pure-SHA-2 candidate-guard recovery rules, with SHAKE-256 (`0x22`, `0x32`) reserved for explicitly activated kernel agility. Binding, enrollment time, allowed actions and key availability MUST be tested. A backup is distinct from an iPACT historical-control commitment.
* **6.4.2 The crisis switch (proposed).** Any pre-staged switch MUST obey the lifecycle, decision-authentication and activation-boundary requirements of §4.11.1–4.11.3. Disabling an unsafe authorization path does not authorize reactivation of a disabled algorithm or conversion of a mandatory AND bundle to OR. Emergency-control expiry cannot restore a cryptographically disabled path; resumption needs an approved successor policy.
* **6.4.3 Straggler recovery.** For accounts that did not pre-stage a backup key: (a) mnemonic/seed holders can prove it via the §4.9 Path B circuit; (b) never-signed ("bunker") accounts can recover via the address-binding circuit. A **holding-scaled proof-of-work timer** (difficulty growing over time) has been proposed to let owners outrace an attacker; **this IIP flags it as contested** — after a *public* break the attacker can also compute the key, so the contest reduces to a PoW race whose only owner edge is timing, and scaling difficulty *by holdings* makes large accounts *harder* to rescue, which is backwards from the goal of protecting the largest holders. It SHOULD NOT be adopted without further analysis.
* **6.4.4 Crisis cadence.** The proposer argues that in a crisis "speed beats decentralization." This IIP records the tradeoff but bounds it: any relaxation of governance norms MUST be (a) pre-specified, (b) time-limited, and (c) subject to post-hoc review (§10), so that crisis powers do not become permanent.

**Adopted vs. open.** This IIP adopts the *principle* of a pre-agreed, pre-staged recovery plan. It leaves the switch's activation rule, the straggler mechanics, and the governance cadence to §14 as open questions (§18 items 11–12).

### 6.5 Migration-Latency and Dependency Inventory

**Purpose and measure.** Phase 0 MUST establish a versioned inventory of authentication, proof verification, key exchange, key storage and recovery dependencies. The migration lead maintains it with the responsible component owners. It MUST be updated before every activation and after material vendor, contract, committee or incident changes. Security-sensitive details MAY be redacted publicly, but readiness evidence and blocking conditions MUST remain reviewable.

Each entry MUST include: component/role; chain and contract/address where applicable; deployed code/firmware and verifier versions; scheme/parameters and bundle/policy identifiers; key-exposure status; controlling/upgrade/recovery authority; HSM, wallet, MPC and vendor dependencies; deployment mechanism; affected assets/operations; successor and rollback constraints; and an accountable owner.

**Latency fields MUST be measured or explicitly unknown:** notice/decision time, client/vendor lead time, rollout time, chain-finality delay, and the time until the old path is no longer accepted everywhere in scope. Entries MUST distinguish measured drill results from planning targets and confidence/assumptions. A status of unknown is not zero latency. The exposure interval starts when an attacker can exploit the weakness, potentially before detection; no public-response SLA bounds covert exposure.

| Component class | Dependency/latency that MUST be recorded | Activation evidence |
| --- | --- | --- |
| Active user accounts and contract wallets | Wallet/hardware/custody support, registry enrollment, complete-policy rotation, actual disabling of old paths | Signing and recovery tests; migration census with defined denominator |
| Consensus and aggregate verification | Client releases, committee replacement, round/message frequency, decision/finality rules, prover/verifier and resource limits | §4.7.1 and §5.4 evidence; coordinated testnet activation and retirement drill |
| Dormant/hidden/exposed legacy accounts | Owner participation, pre-break commitments, usable secret asymmetry, PQ-sound verifier and claim costs | Explicit rescue eligibility and failure cases; no assumption of universal recoverability |
| Transport and stored confidential data | Peers/vendors, classical+PQ key-establishment profile, retention and recorded ciphertext exposure | Negotiation/interoperability tests; explicit statement that later upgrades cannot protect past recorded ciphertext |


**Activation discipline.** PQ verifier/registry development, wallet integration and custody work SHOULD proceed independently of unresolved dormant-asset policy. A sunset or restrictive asset-policy activation MUST wait until its eligibility, notice, failure and recovery consequences are approved. Neither optional aggregation nor an unfinished rescue mechanism is a blanket prerequisite for all PQ infrastructure. Before each affected role activates, its complete authorization encoding, registration/rotation semantics, numeric resource limits, custody gates and retirement boundary MUST be fixed and tested. This includes implementing and testing the Rev 12 single-key and hybrid-bundle encoding and dispatch rules (§4.3–4.5); interface declarations and prose do not implement those rules.

**Evidence package.** Governance MUST publish the inventory version, gate results, remaining blockers and approved activation heights. Baseline PQ activation and aggregation activation are separate decisions. Any role lacking a safe path MUST remain inactive or paused as specified; caps and operational promises MUST NOT substitute for an unmet cryptographic gate.

## 7. IoTeX PQC Maturity Model

This IIP defines five maturity levels for IoTeX ecosystem participants (clients, wallets, dapps, devices, custodians), concretizing Meta's framework (§3.11). A participant's level is determined by **on-chain-observable** metrics so that progress is verifiable, not self-reported.

| **Level** | **Name** | **Definition** | **On-chain metric** |
| --- | --- | --- | --- |
| **0** | PQ-Unaware | Uses only secp256k1/ECDSA; no PQ capability. | `pq_registered = false`; no Type `0x05` history. |
| **1** | PQ-Aware | Can verify PQ signatures; publishes a key-exposure status; supports reading Type `0x05`. | Registry lookup supported; exposure status RPC called. |
| **2** | PQ-Ready | Has generated a PQ key and can register; supports constructing Type `0x05`. | Has registered a PQ key (`registry[addr].active = true`). |
| **3** | PQ-Hardened | Actively signs Type `0x05` for new activity; contract accounts expose a PQ verifier path. | ≥ 90% of last-N outbound transactions are Type `0x05`; PQ verifier path present in contract account. |
| **4** | PQ-Enabled | Fully PQ-authenticated; no reliance on ECDSA for authentication. | All authentication is PQ; legacy types rejected for this account; for delegates, PQ-only attestations. |

**Aggregate metrics** (published per epoch, for the network): share of value in PQ-Hardened+ accounts; share of transaction *count* that is Type `0x05`; delegate PQ-readiness (target: 36/36 consensus delegates, covering all 24 active block producers per epoch, by Phase 1); hardware/credential PQ-readiness; contract-account PQ-readiness; and the §2.4 exposure census over time. These metrics are the scoreboard for the phase deadlines in §6.

## 8. Guardrails

To prevent new quantum-vulnerable deployments as the network migrates:

* **New key creation (Phase 0+):** official wallets MUST generate a PQ key alongside any new secp256k1 key and MUST surface the exposure status of any imported key.
* **New contract accounts (Phase 1+):** a protocol-checked advisory (and, by Phase 3, a hard rule for protocol-endorsed templates) SHOULD flag any contract whose access control is ECDSA-only (`ecrecover`, `ecrecover`-based multisig), and the reference module (§4.12) SHOULD be the default template.
* **Blocked after Phase 3:** the protocol MUST reject a legacy-type transaction from an account with a registered PQ key (already stated in §6). After Phase 4, the protocol MUST reject all legacy-type transactions.
* **New hardware modules & application credentials (Phase 0+):** the IoTeX PQ Hardware & Credential Identity Standard MUST require PQ-native provisioning (§4.8); a hardware module or credential issuer provisioned after a published date without a PQ identity is out of compliance.
* **Deployment checklist:** new smart contracts that manage value SHOULD use a published "PQ-ready" checklist, and tooling SHOULD warn on `ecrecover` usage.

## 9. Trigger Framework: Quantum and Non-Quantum Acceleration

Acceleration is triggered by **observation**, and observation now has two independent axes: quantum-hardware milestones (§9.1) and non-quantum (classical or AI-accelerated) cryptanalysis (§9.2). Either axis can trigger the §6.2 emergency track.

### 9.1 Quantum-hardware milestones

The following table maps the Coinbase Independent Advisory Board's milestones M1–M4 (§3.10; M0 is the steady state) to pre-specified actions.

| **Observable milestone** | **Trigger condition** | **Pre-specified IoTeX action** |
| --- | --- | --- |
| **M0: No CRQC** | Steady state | Execute the §6.1 phase plan. |
| **M1: Fault-tolerant two-qubit gates** | Independently confirmed | Complete Phase 0; begin Phase 1 engineering; publish the exposure census. |
| **M2: Fault-tolerant Shor's factoring (of a small integer)** | Independently confirmed | Jump to Phase 1 precompile deployment; mandate delegate PQ registration; activate the commit-delay-reveal option for high-value legacy transactions. |
| **M3: Indefinitely stable logical qubits / plausible ECDLP** | Credible expert consensus | Enter the §6.2 emergency track; require PQ authentication for high-value transactions; open the §4.10 iPACT rescue paths and the §4.9 Path B preimage proof. |
| **M4: Verifiable quantum-simulation advantage** | Independently confirmed | Assume imminent T-break; accelerate Phase 4; publish the §14 governance decision on unmigrated accounts. |

### 9.2 Non-quantum (classical / AI-accelerated) triggers

A break of elliptic-curve or lattice assumptions could arrive **without any quantum hardware** — from a mathematical result (possibly AI-assisted) — and therefore **without any observable hardware precursor**. The following triggers are defined and are equally actionable with §9.1. Assessment is by the Cryptographic Review Committee (§14), with a published, dated report within 7 days of a credible claim.

| **Trigger** | **Signal** | **Pre-specified IoTeX action** |
| --- | --- | --- |
| **C1: Faster ECDLP algorithm** | A published algorithm for secp256k1 or generic ECDLP that is sub-exponential or materially faster than Pollard-ρ (e.g. a large asymptotic improvement, or a GNFS-style advance) | Convene the CRC within 7 days; enter the §6.2 emergency track on confirmed advantage; accelerate delegate key migration to hash-based first. |
| **C2: Sudden ECDLP record jump** | A large, out-of-trend jump in solved ECDLP bit-size on standard or challenge curves | Treat as an early C1 signal; begin a 30-day emergency preparation; re-benchmark the network's exposure. |
| **C3: Lattice parameter downgrade** | A large downward revision of ML-DSA core-SVP cost estimates, or a practical attack on a normalized ML-DSA parameter set | Trigger the §4.11 structural-break path: migrate **high-value keys** to hash-based signatures directly (no parameter inflation); reassess user-key posture. |
| **C4: Anomalous authorization from exposed accounts** | Unexplained authorizations or drains from accounts whose keys are known-exposed and whose owners report no activity | Immediately assume a partial break; enter the §6.2 emergency track (48-hour clock) even absent any published result. |

C4 exists because, for a purely classical break, the **first observable evidence may be an attack, not an announcement**. After T-break there is no separate "hardware" signal to wait for.

The governance body (§14) authorizes acceptance-rule changes under §4.11.3. C1/C3/C4 can immediately start investigation, operator coordination and preparation; they do not authorize unauthenticated status changes, automatic AND-to-OR transitions, or bypass of published emergency controls.

## 10. Emergency Track Governance

Emergency powers (§6.2) are the most contentious part of any PQ migration. This IIP requires that they be:

* **narrowly scoped** — limited to the specific actions in §6.2, and only on a credible §9.1 (M3/M4) or §9.2 (C1/C3/C4) trigger;
* **time-limited** — any emergency hold MUST expire automatically after a fixed window unless renewed by a governance vote;
* **subject to post-hoc review** — a public report on the use of emergency powers MUST be published within 30 days of their deactivation;
* **structurally controlled** — executed by a guardian multisig whose composition, threshold, and rotation are published, with individual signer keys PQ-migrated first.

## 11. Backward Compatibility

* **EVM Compatibility & `EIP-7951` (`0x100` `P256VERIFY`) Boundary:** the PQ precompile (`0x64000B`) extends the precompile set without modifying existing opcodes; existing contracts continue to function, and `ecrecover` is retained only per the deprecation schedule below. If `0x0000000000000000000000000000000000000100` (`EIP-7951` `secp256r1` `P256VERIFY`, Fusaka/Osaka) is enabled for upstream EVM and legacy WebAuthn bytecode parity, it is strictly a **classical EVM compatibility precompile**—it MUST NOT be registered as a PQ `schemeId` in `CipherRegistry` (`0x670001`), grants zero authority over `PQ_ONLY` accounts or `IIP-65` guards, and remains subject to classical-key sunset policies.
* **Transaction Format:** Type `0x05` is additive under EIP-2718; existing types remain valid through Phase 3 (§6).
* **Address Format:** no address changes are required for existing accounts; PQ keys are bound to existing addresses via the registry. Native-PQ accounts use a domain-separated address derivation (§4.5) that cannot collide with legacy addresses.
* **Smart Contract Compatibility:** existing contracts do not require redeployment, but contracts performing on-chain signature verification SHOULD adopt the PQ verifier path (§4.12). A migration library (`PQVerifierLib.sol`) is provided.
* **Delegate Compatibility:** ECDSA-only consensus authentication is accepted only before `QConDualHeight`; the dual gate requires both classical and IIP-66 PQ authentication, and `QConPureHeight` activates pure-hash consensus (§4.7).
* **`ecrecover` deprecation (new in this revision).** Retaining `ecrecover` "permanently" is a permanent forgery surface, not a compatibility guarantee. The protocol MUST: (a) publish a deprecation schedule with target deactivation no later than Phase 4 + 2 years; (b) introduce a gas disincentive for `ecrecover`-dependent value paths in Phase 3; and (c) publish a registry of known `ecrecover`-dependent contracts so users can be warned. "Retained for compatibility" MUST NOT be presented as a mitigation.

## 12. Security Considerations

### 12.1 Cryptographic Agility

See §4.11. Agility is coupled to an explicit re-parameterization trigger, owner, and dry-run requirement.

### 12.2 Rescue Soundness Across Timelines (new in this revision)

The single most important security consideration in this IIP is that **"rescue" means different things before and after a break** (§2.2). The following table is normative for how each mechanism MUST be labeled and relied upon:

| **Mechanism** | **Effective before T-governance?** | **Effective after T-break?** | **Requires prior holder action?** | **Label** |
| --- | --- | --- | --- | --- |
| ECDSA dual-signature registration (§4.5 Path 1) | Yes | No (forgeable by CRQC) | No | T-governance-only |
| Kiraz–Kardas Scenario A address binding (§4.9 Path A) | Yes | No (forgeable by CRQC) | No | T-governance-only |
| Wrapped proof verification (Groth16/PLONK over BN254, §4.9 Option 2) | Yes | No (not post-quantum) | No | T-governance-only |
| Pre-staged hash-based backup key (§6.4.1), registered via a PQ-sound path | Yes | Yes | Yes — must pre-register | T-break-sound |
| Mnemonic/seed-preimage proof (§4.9 Path B), witness = ρ | Yes | Yes, if ρ is not derivable from sk | No (but needs the mnemonic) | T-break-sound (conditional) |
| Mnemonic/seed-preimage proof (§4.9 Path B), witness = sk | Yes | No | No | T-governance-only |
| iPACT commitment (§4.10) | Yes | Yes | **Yes — must commit before cutoff** | T-break-sound |

The network MUST NOT advertise any T-governance-only mechanism as a post-break rescue. Post-break, an exposed key is recoverable only through a pre-committed iPACT (or the conditional Path B), which is why §4.10.3 sets the cutoff early.

### 12.3 Side-Channel and Signing-Mode Security

NIST PQC algorithms are susceptible to side-channel attacks (power/EM analysis, fault injection), as documented in the [Baseri et al. STRIDE analysis](https://arxiv.org/pdf/2501.11798). The IoTeX client MUST use constant-time, masked ML-DSA/SLH-DSA implementations consistent with §5.1, and hardware wallets MUST include side-channel protections. In addition:

* **Verify-Before-Release (mandatory).** Every SLH-DSA, XMSS, and ML-DSA signer MUST verify each generated signature in memory against the reconstructed message/transcript and intended public key before releasing it. On mismatch, the signer MUST zeroize the generated signature and sensitive temporary signing material and abort without releasing the signature, preventing WOTS+/lattice fault-injection key leakage. An XMSS index consumed by a failed signing attempt MUST NOT be reused. This rule applies to all signing roles, including IIP-65 and IIP-66.
* Implementations MUST support and SHOULD use FIPS 204 **hedged (randomized)** signing; deterministic signing has a documented fault-attack exposure.
* During the hybrid window, the legacy ECDSA half MUST use RFC-6979 deterministic nonces (or equivalent); the hybrid is only as strong as its classical half until Phase 4.

### 12.4 Migration Proof Security

zkSTARK proofs rely on the soundness of the STARK system and the quantum preimage resistance of the underlying hashes. STARKs use no trusted setup and rely only on collision-resistant hash functions, making the *proof system* plausibly post-quantum secure.

**However, the on-chain verifier determines the actual security (corrected in Revision 3).** Confirming the proof on-chain with SP1's Solidity verifier introduces a **Groth16/PLONK wrapping over the BN254 pairing curve**, which is not post-quantum. Consequently the migration path is post-quantum **only** if verified with a native FRI/STARK verifier (§4.9, Option 1); if the wrapped verifier is used (Option 2), the path MUST be labeled T-governance-only, because after T-break a BN254-wrapped proof could be forged. As stated in §4.9, the security of Path B also depends **entirely** on the witness being a true preimage rather than `sk`.

### 12.5 Mempool Privacy and Denial-of-Service

During the transition, Type `0x05` transactions that include an ECDSA signature reveal the public key in the mempool. Two mitigations are required:

* **Commit-delay-reveal** for high-value transactions: the sender commits to a hash, waits N blocks, then reveals — preventing on-spend attacks even for unmigrated accounts.
* **Mempool policy (new in this revision):** because Type `0x05` transactions are ~60–250× larger than legacy transactions (§13), nodes MUST enforce bounded PQ public-key sizes (rejecting any not matching a declared active algorithm), per-peer rate limits on PQ transactions, and an admission-time PQ-verification cost budget. Without these, PQ rollout becomes a bandwidth and CPU amplification vector. The precompile's per-algorithm gas (§4.3) also bounds the worst-case verification cost a caller can impose.

### 12.6 Quantum-Safe Consensus Integrity

IIP-66 consensus PQ-only mode (`QConPureHeight`, end-of-Phase-2 target per §6.1) remains required to remove residual dependence on the classical half, but — because the rule requires *both* signatures, not *either* — the hybrid window never weakens the per-attestation requirement below the stronger of the two halves.

### 12.7 Constrained Hardware & Secure-Element Security

Constrained hardware modules and secure elements often have limited compute and long operational lifetimes. SLH-DSA-SHA2-192s is RECOMMENDED for modules that can tolerate its 16,224-byte signature (hash-only security); ML-DSA-65 is the alternative where size is critical. For extremely constrained secure elements, the gateway-mediated verification model (§4.8) applies. Because hardware and secure-element keys are long-lived, modules SHOULD also publish an iPACT-Hardware commitment (§4.10.5) at provisioning time.

### 12.8 Multi-Assumption Robustness (new in this revision)

For ordinary operations with fixed authenticated key bundles, an identical domain-separated message, and correctly enforced AND verification, forging one signature component alone is insufficient to authorize an operation. The mandatory lattice AND hash profile for high-value admin and any approved non-IIP-66 hybrid role (§4.1.4) diversifies signature assumptions; it does not establish statistical independence or protect against every shared hash failure, key-registration flaw, custody compromise, malicious upgrade, or unsound aggregate proof. No numerical probability of simultaneous failure is asserted. Proof-mediated authorization MUST satisfy §4.7.1; all lifecycle changes MUST satisfy §4.11.1–4.11.3.

## 13. Performance Analysis and Gas Economics

### 13.1 Transaction Size Impact

| **Transaction Type** | **Current (ECDSA)** | **Type 0x05 (ML-DSA-65 + ECDSA)** | **Type 0x05 (ML-DSA-87 + ECDSA)** | **Type 0x05 (SLH-DSA-192s + ECDSA)** |
| --- | --- | --- | --- | --- |
| Signature size | ~65 B | ~3,374 B (3,309 + 65) | ~4,692 B (4,627 + 65) | ~16,289 B (16,224 + 65) |
| Public key size | 0 (recovered) | ~1,952 B | ~2,592 B | ~48 B |
| Total overhead | ~65 B | ~5,326 B | ~7,284 B | ~16,337 B |
| Increase factor | 1× | ~82× | ~112× | ~251× |

> **Correction from Revision 1.** Revision 1 tabulated ML-DSA-44 (57–58×). Under the §4.1 Category-3 floor the overhead is ~82× for the default user scheme. This is the primary cost of raising the floor and MUST be budgeted.

### 13.2 Block Size and Throughput Impact

At IoTeX's current parameters, transaction-size growth reduces transactions per block substantially if block-size limits are unchanged. Mitigations: increase the block-size limit appropriately; separate signature witness weight; and evaluate hash-based STARK signature aggregation in later phases (under §4.7.1 gates; pairing-based `EIP-4844` KZG blobs MUST NOT be used and are deprecated per [`iotex-core#5089`](https://github.com/iotexproject/iotex-core/issues/5089)). Consensus-attestation bandwidth and storage are reduced to `29–41 KB/block` (`~46 GB/yr` pruned) under the **IIP-66** two-tier pure-hash design (§4.7).

### 13.3 Gas Cost Comparison

| **Operation** | **Current Gas** | **PQ Gas (Phase 1–2)** | **PQ Gas (Phase 4)** |
| --- | --- | --- | --- |
| Simple transfer (ECDSA) | ~21,000 | N/A | Deprecated |
| Simple transfer (ML-DSA-65) | N/A | ~25,500 (21,000 + 4,500) | ~25,500 |
| Simple transfer (ML-DSA-87) | N/A | ~27,000 (21,000 + 6,000) | ~27,000 |
| Simple transfer (SLH-DSA-192s) | N/A | ~276,000 (21,000 + 255,000) | ~276,000 |
| PQ Key Registration | N/A | ~100,000 (one-time) | N/A |
| zkSTARK Migration Proof (wrapped verifier, Option 2) | N/A | ~300,000–500,000 (one-time) | N/A |
| Native FRI/STARK Verification (Option 1) | N/A | to be re-benchmarked; expected higher | N/A |

### 13.4 Migration Incentives

* **Gas subsidy (Phase 1, 12 months):** PQ key registration and the first Type `0x05` transaction receive a gas discount, funded from a migration subsidy pool that MUST be separately authorized by governance (§14). The funding source and cap MUST be stated in the authorization proposal.
* **Priority inclusion:** Type `0x05` transactions receive priority ordering in the block (above same-fee legacy transactions) during Phases 1–2.
* **Delegate rewards:** delegates completing PQ migration before the Phase 2 deadline receive a bonus reward multiplier for 6 months, subject to the same authorization.

## 14. Governance of Contentious Powers

Several decisions in this IIP are genuinely contentious and MUST be made explicitly and publicly, before they become market-impacting:

* **Dormant/unmigrated accounts (preserve / time-locked freeze / burn):** the community MUST decide via a governance vote, with the options, thresholds, and consequences published well in advance (target: before Phase 3). This IIP does not presume the outcome.
* **Voting mechanism and thresholds:** phase activations, the iPACT cutoff, the re-parameterization threshold (§4.11), and any emergency action MUST specify (a) who may propose, (b) the approval threshold (e.g., delegate super-majority plus community signal), and (c) the minimum notice period.
* **Emergency powers:** governed per §10.
* **T-break disclosure (normative):** the network MUST publicly state that, after T-break, accounts with already-exposed public keys and no pre-committed iPACT are **not recoverable** by cryptographic means, and MUST NOT imply otherwise in any advisory or UI.
* **Cryptographic Review Committee (CRC).** A standing committee (distinct from the 36 consensus delegates) is established to (a) assess trigger events (§9) and publish dated reports, (b) publish the impact assessment required by §4.11, and (c) recommend emergency actions to the governance body. Its membership, independence, conflict-of-interest rules, and publication obligations MUST be defined in the governance authorization. The CRC advises; it does not hold funds or keys.

## 15. Activation and Parameters

| **Parameter** | **Proposed value** | **Set by** |
| --- | --- | --- |
| Precompile address | `0x000000000000000000000000000000000064000B` | This IIP |
| Precompile version byte | `0x01` | This IIP |
| Domain tags | §4.11.2: `IoTeX-PQ-Rotate-v1`; §4.2: `IoTeX-PQ-Tx-v1`, `IoTeX-PQ-Register-v1`, `IoTeX-PQ-Consensus-v1` (smart-contract/checkpoint consumers of `0x64000B` only), `IoTeX-PQ-Addr-v1`; IIP-65: `qsbDomain`, `IoTeX-PQ-Bucket-*`; IIP-66 §7: `qconDomain`, `IoTeX-PQ-Cand-*`, `IoTeX-PQ-Subtree-Cert-v1`, `IoTeX-PQ-Epoch-Final-v1`, `IoTeX-PQ-Peer-Cert-v1` | This IIP / IIP-65 / IIP-66 |
| Pre-staged backup-key mapping | `address → backup_pq_key` (§6.4) | Governance |
| Native-PQ address derivation | `keccak256("IoTeX-PQ-Addr-v1" || uint64_be(evmChainId) || uint16_be(algorithm_id) || keccak256(pk))[12:32]` | This IIP |
| PQ Key Registry address | `0x0000000000000000000000000000000000640001` (`0x640001`, non-upgradeable system contract; §4.5) | This IIP |
| `ZKStarkColdVerifier` address | `0x0000000000000000000000000000000000640002` (`0x640002`, transparent hash-based STARK verifier called by `registerWithProof`; §4.9 Option 1) | This IIP |
| `EIP-7951` (`0x100` `P256VERIFY`) boundary | Classical EVM / legacy WebAuthn bytecode compatibility precompile only; MUST NOT register in `CipherRegistry` (`0x670001`) or authorize `PQ_ONLY` / `IIP-65` paths (§11) | This IIP |
| Delegate PQ scheme | **IIP-66 Pure-Hash Two-Tier:** `SLH-DSA-SHA2-192s` (`0x12`) + volatile `XMSS-SHA2_16_192` (`0x30`) (§4.7, §4.1.4) | This IIP |
| Hybrid key bundle | `(lattice_id, lattice_pk, hash_id, hash_pk)` bound to one address; both MUST verify for ordinary operations; §4.11.2 governs quarantine rotation (§4.5) | This IIP |
| iPACT cutoff block | *(to be specified; set as early as possible)* | Governance (§4.10.3) |
| Re-parameterization risk threshold | 32 bits (proposed) | Governance (§4.11) |
| Phase activation heights | *(per phase, by fork)* | Governance (§14) |

The Rev 12 execution gate MUST initialize IIP-67 `CipherRegistry` tier records and enable its governed sandbox dispatch together with the widened account wire format; a missing registry or unknown tier MUST fail closed. Native ID values remain unchanged, but precompile framing, Solidity selectors and signed transcripts require coordinated client/wallet upgrades. Historical native IIP-65/IIP-66 encodings are not rewritten by this gate.

Activation of each phase REQUIRES a passed governance vote (§14) and, for Phase 1, the Phase 0 dependencies (§6.3). Fork activation heights are intentionally left to governance; this IIP fixes the *rules*, not the *clock*.

## 16. Test Vectors

This section defines the test-vector format. Concrete vectors MUST be generated by the reference implementation (§17) and published in the `iotextestv` test-vector repository before Phase 1 activation; they are normative for conformance.

Rev 12 vectors MUST cover `0x64000B` dispatch, exact 2-byte scheme fields (including `0x0100` and `0x8000` range boundaries), ABI high-bit rejection, every packed boundary in §4.3, both Type `0x05` slots, execution-height tier changes, quarantine rotation by the retained anchor, and rejection of non-anchor, quarantined-anchor, both-quarantined, replayed, expired and spending-disguised-as-rotation attempts.

Each vector is a JSON object:

```json
{
  "name": "<descriptive id>",
  "algorithm": "ML-DSA-65 | ML-DSA-87 | SLH-DSA-SHA2-192s | ...",
  "schemeId": "0x0002",
  "ctx": "IoTeX-PQ-Tx-v1",
  "public_key": "<hex, from reference impl>",
  "message_or_preimage_fields": { "...": "..." },
  "signature": "<hex, from reference impl>",
  "expected": "valid",
  "vector_source": "reference implementation, version X"
}
```

The normative vector suite MUST include:

* **Active `0x64000B` precompile verification:** positive and negative vectors for ML-DSA-65, ML-DSA-87, and SLH-DSA-SHA2-192s, including malformed lengths/encodings, invalid signatures, wrong keys/messages/domains, and rejection of inactive/reserved identifiers.
* **Type `0x05` envelopes:** valid hybrid and PQ-only transactions, invalid or missing required signatures, wrong chain/nonce/key binding, and invalid legacy fields for the selected mode.
* **EIP-7702 `0x04` authorization guard:** a sponsored authorization targeting a `PQ-Only` account MUST be rejected/skipped without changing that authority’s code or nonce (§4.4).
* **`PQKeyRegistry` registration and rotation:** valid and invalid single-scheme and 2-of-2 bundle operations, both proofs of possession, full-bundle transcript binding, atomic rotation, binding-invariant violations, replay, and rejection of missing/invalid components or single-key downgrade attempts.
* **IIP-66 consensus:** valid and invalid candidate/subtree certificates, volatile XMSS endorsements, hourly SLH-DSA checkpoints, activation-boundary cases, and index exhaustion/restart behavior under the native IIP-66 transcripts.
* **SP 800-230, if ever activated:** a valid limited-use signature before the cap and one that MUST be rejected once the cap is reached; until activation, reserved identifiers MUST be rejected.


**Revision 8 conformance additions.** Tests MUST cover every allowed/disallowed lifecycle transition; registration closure; inclusion immediately before/at/after disabling height; mempool revalidation; historical validation; policy replay and atomic rotation; missing/invalid AND components; unauthorized recovery; loss of recovery credentials; and stateful-signing crash/restore/fencing failures. Aggregate statements MUST be differentially checked against direct verification with wrong epochs, duplicate signers, wrong bundles, insufficient thresholds, missing components and unavailable evidence. Every deployed signer/verifier configuration MUST have cross-platform or target-hardware results and a published resource envelope. These are test requirements, not claims that vectors or implementations already exist.

## 17. Reference Implementation

To be developed as open-source public goods (repository links MUST be added here before Phase 1):

* **`iotex-core` modifications:** PQ precompile, Type `0x05` processing, dual-signed consensus.
* **`iotex-pq-registry`:** PQ Key Registry, including the zkSTARK verifier integration and the §4.5 binding invariant.
* **`iotex-pq-sdk`:** TypeScript/Go SDK extensions for key management, Type `0x05` construction, and proof generation.
* **`iotex-pq-prover`:** Rust/SP1 circuits for address binding (§4.9 Path A) and mnemonic-preimage migration (§4.9 Path B).
* **`iotex-pq-tee-service`:** TEE proving service for mobile and constrained-hardware migration.
* **`iotex-pq-hardware-sdk`:** Hardware, secure-element, and application-credential identity SDK with ML-DSA/SLH-DSA support and the §4.10.6 iPACT-Hardware refresh semantics.
* **`PQVerifierLib.sol`:** migration library for contract accounts (§4.12).
* **`iotex-stark-verifier`:** native FRI/STARK verification precompile (Option 1, §4.9) and the wrapped SP1 Solidity verifier (Option 2).
* **`iotex-pq-consensus`:** pure-hash consensus signing module with volatile RAM-only XMSS + SLH-DSA per IIP-66 (§4.7).

## 18. Open Questions

1. **Consensus hash scheme — Resolved in Revision 9/10 via IIP-66:** cold SLH-DSA-SHA2-192s roots, volatile XMSS-SHA2_16_192 hot BFT signing, and hourly stateless SLH-DSA checkpoints (§4.7).
2. **Security-level floor:** is Category 3 the right floor, or should consensus/admin use Category 5 exclusively and user keys stay Category 2 for size? (§4.1.1)
3. **iPACT cutoff timing:** what is the earliest block at which commitments can be reliably timestamped on both Bitcoin (OpenTimestamps) and IoTeX? (§4.10.3)
4. **Post-break rescue at scale:** if T-break arrives before mass iPACT commitment, what (if anything) should happen to un-migrated exposed accounts? (§14)
5. **Aggregation recall:** at what delegate-set size does STARK aggregation (leanMultisig-style) become necessary? (§4.7)
6. **Contract-account coverage:** is a protocol-enforced PQ path for multisigs/AA acceptable, or does it violate account-owner autonomy? (§4.12)
7. **Gas schedule finalization:** which benchmark methodology and hardware define the §4.3 constants?
8. **Native STARK verifier:** what is the real gas cost and engineering path for a FRI/STARK verification precompile (Option 1), and does it land before T-break? (§4.9, §13.3)
9. **BLS/IIP-52 interaction — Resolved in Revision 10:** mainnet deployed key registration/PoP only; IIP-66 directly supersedes the unactivated BLS block-aggregation path (§3.12, §4.7).
10. **SP 800-230 activation:** which of the limited-use sets to activate, and for which (device data-signing) roles? (§4.1.2)
11. **Crisis-switch activation rule:** what super-majority and timelock should gate the §6.4 crisis switch, and how is it kept reversible rather than becoming a standing governance weapon?
12. **Straggler recovery mechanics:** is the holding-scaled PoW timer (§6.4.3) sound, given that a public break lets the attacker compute keys too, and that difficulty-scaling-by-holdings inverts the protection?
13. **Hybrid implementation profile:** the role scope and Rev 12 encoding/dispatch rules are specified; custody support, conformance evidence and measured resource budgets remain activation gates (§4.7.1, §5.4).

14. **Activation blockers:** implementation conformance to the hybrid encoding/ABI, authenticated retirement controls, numeric work/byte limits and role custody evidence MUST be established under §6.5; open questions do not waive these gates.

## 19. Changelog

### Revision 12 (2026-12-04)

* Reduced scope to account, consensus, custody, and hardware/application-credential authentication; reconciled section numbering and historical references.
* Relocated PQ verification to `0x64000B` and aligned native/governed dispatch with IIP-67.
* Standardized `uint16 schemeId`, explicit packed offsets, ABI widths and Type `0x05` bundle framing while preserving native IIP-65/IIP-66 domains.
* Enforced execution-height cipher tiers, the Category 3 SLH-DSA anchor floor, and strictly one-way anchor-authorized quarantine rotation; retained ordinary dual-lock enforcement.
* Aligned §6.1 rollout timeline with the 100-Day End-to-End PQAI Sprint (`Dec 2026 – March 2027`: Phase I `IIP-66`, Phase II `IIP-67` `BunkerNet`, Phase III `IIP-65` & `IIP-68` + stateless `0x64000B`, Phase IV `IIP-64` `PQKeyRegistry` `0x640001`, `ZKStarkColdVerifier` `0x640002`, `Type 0x05`, & `EIP-7702` guard).
* Pinned deterministic system contract addresses (`0x640001` `PQKeyRegistry`, `0x640002` `ZKStarkColdVerifier`) and clarified the Fusaka/Osaka `EIP-7951` (`0x100` `P256VERIFY`) classical EVM-compatibility boundary (§11, §15).

Earlier revision summaries are historical; Rev 12 normative rules supersede conflicting summaries.


### Revision 11 (2026-12-04)

64. **Added relayer-sponsored gasless PQ registration & PQ-only activation (§4.5):** updated `PQKeyRegistry` (`registerWithProof`, `registerDualSignature`, and new `activatePQOnlyWithSignature`) so any gas-paying relayer or paymaster can submit PQ upgrade transactions on behalf of an account—preventing unexposed cold wallets from having to fund gas or broadcast a legacy ECDSA transaction that would reveal their public key on-chain.

### Revision 10 (2026-12-03)

59. **Reconciled consensus policy throughout:** made IIP-66 pure-hash two-tier consensus consistent across the Abstract, comparison, §4.7 activation/bandwidth/aggregation, custody/recovery, parameters, reference implementation, and open questions. Scoped lattice AND hash requirements to high-value admin and separately approved non-IIP-66 hybrid roles; replaced persistent consensus XMSS/HSM requirements with volatile-only subtree controls.
60. **Corrected IIP-52 mainnet status (§3.12, §4.7):** Zanzibar shipped `BLSPubKey` registration and `EnforceBLSPoP`; block-signature aggregation was never enabled and is directly superseded by IIP-66.
61. **Completed algorithm, registry, and domain alignment (§4.1–4.5, §15):** reserved `0x20–0x25` for FIPS 205 SHAKE variants without colliding with SP 800-230; added secondary-key slots and authenticated 2-of-2 registration/rotation interfaces; deferred native transcripts to IIP-65/IIP-66.
62. **Hardened implementation requirements (§5.1, §12.3):** specified audited deterministic CGO-free pure-Go consensus verification and mandatory Verify-Before-Release for SLH-DSA, XMSS, and ML-DSA.
63. **Restored §16’s truncated normative test-vector list:** covered precompile verification, transaction modes, EIP-7702 rejection, registry bundles/rotation, IIP-66, limited-use caps, and transaction non-replay. Earlier changelog entries remain historical and are superseded where inconsistent with Revision 10.

### Revision 9 (2026-12-03)

56. **Closed `EIP-7702` (`SetCodeTxType = 0x04`) bypass (§4.4):** expanded legacy outer transaction rejection to `0x00..0x04` and mandated state-transition rejection of `EIP-7702` `authorization_list` tuples whose recovered `authority` has an active PQ key in `PQKeyRegistry`.
57. **Corrected `EIP-4844` KZG exposure & deprecated `0x03`/`0x0a` (§1.2, §2.3, §6.1, §13.2):** replaced the inaccurate "no trusted setup" statement, removed the quantum-vulnerable EIP-4844 blob-DA suggestion in §13.2, and aligned with [`iotex-core#5089`](https://github.com/iotexproject/iotex-core/issues/5089).
58. **Aligned with IIP-65 & IIP-66 (§4.1.2–4.1.4, §4.4, §4.7, §5.2, §6.1):** added Type `0x05` post-break sponsor-envelope support for `IIP-65` bunkers/vaults and `IIP-66` candidate ops; allocated `0x30` (`XMSS-SHA2_16_192`, SP 800-208 `OID = 0x0000000E`) and cross-referenced IIP-66 pure-hash Roll-DPoS consensus (`29–41 KB/block`); explicitly prohibited unnoised `LIP` lattices and algebraic hashes (`Poseidon`/`Poseidon2`) on long-lived roots; updated §5.2 P2P to Go 1.26 `go-libp2p` `X25519MLKEM768` + `PEER_CERT`; and restored the broken Phase 1 Markdown table row in §6.1.

### Revision 8 (2026-10-21)

50. Added §6.5 migration-latency/dependency inventory with accountable owners, measured versus unknown latency, activation evidence and separate technical versus dormant-policy tracks.
51. Added §4.11.1–4.11.3 retirement states, inclusion-height and historical semantics, atomic authenticated bundle rotation, replay protection, fail-closed recovery and independently authenticated emergency coordination. Mandatory lattice AND hash remains unchanged; no automatic OR or single-component fallback.
52. Added §4.7.1 aggregation assurance: exact construction and full hybrid statement, independent review, numeric adversarial limits, prover/evidence availability and independently authenticated disablement. Removed mandatory aggregation as a blanket migration prerequisite and the unsupported “PQ-sound by construction” claim.
53. Added §5.4 custody gates distinguishing hybrids, multisig and MPC, with pinned HSM/software support, component-specific custody assurance, stateful-signing durability/fencing, stateless operating mode and recovery drills.
54. Reconciled roadmap, recovery-mode proposal, settled hybrid scope and trigger authority with the new gates; expanded conformance tests. Corrected the ML-DSA-87 + SLH-DSA-192s illustrative bandwidth calculation and removed the erroneous doubling claim.
55. These additions are normative readiness requirements, not a claim of completed implementation or exhaustive remediation of earlier draft sections. Prior changelog entries describe historical revisions and may be superseded by current normative text.

### Revision 7 (2026-10-09)

Promotes the cross-family (lattice + hash) hybrid to a normative MUST for high-value keys.

46. **§4.1.4:** cross-family hybrid is now a **MUST** for consensus/delegate keys, high-value smart-contract admin keys (user keys MAY remain single-scheme).
47. **§4.5:** the PQ Key Registry MUST store a two-key **bundle** for hybrid-required addresses, with the binding invariant applied to the bundle and both components required to verify.
48. **§4.7:** consensus scheme is now a required lattice+hash pair (ML-DSA-87 + SLH-DSA-192s/XMSS); added the hybrid bandwidth row and the cost note; §4.1.2 ML-DSA-87 reframed as the required lattice half.
49. Propagated to §6.1 (delegate registration), §12.8, §15 (parameters), and the Abstract.

### Revision 6 (2026-10-09)

Integrates the current cryptography/AI debate (Haseeb Qureshi's "Cryptographic Recovery Mode"; Lindell's hybrid-robust recommendation).

42. **New §4.1.4 — Multi-Assumption (Hybrid-Robust) Signatures.** Distinguishes the classical+PQ transitional hybrid from the cross-family PQ hybrid (lattice + hash), and requires hybrid-robust constructions for high-value keys (consensus, admin).
43. **New §6.4 — Pre-Staged Recovery Mode (proposed).** Records the proposed hash-based backup key, the pre-deployed crisis switch (with mandatory super-majority + timelock safeguards), straggler recovery, and crisis cadence; flags the holding-scaled PoW timer as contested.
44. **New §12.8 — Multi-Assumption Robustness**; added the backup-key row to §12.2 and the mapping parameter to §15.
45. Updated §1.5 (the "mathocalypse"/AI-cryptanalysis framing and Lindell's counter-argument) and §18 (crisis-switch, straggler, and hybrid-scope open questions).

### Revision 4 (2026-10-08)

Hardening pass following an expert review and fact-check of Revision 3.

**Correctness and consistency**
30. **Inverted the §4.8 SP 800-230 mapping.** SP 800-230's limited-use sets (<=2^24 signatures per key; "not approved for general-purpose use") are now assigned to the **low-count identity/certificate** role, not to high-frequency data signing. High-count data signing now uses SLH-DSA-192f or a stateful WOTS/XMSS scheme.
31. **Added the SP 800-230 caveat** (§4.1.2): enforceably capped, non-programmatic use only; corrected the name to "Limited-Signature Use Cases".
32. **Reconciled the consensus "PQ-only" phase label** to the §6.1 timeline (transition at the end of Phase 2) in §4.7 and §12.6, and disambiguated the three senses of "PQ-only" (consensus / account / transaction).
33. **Widened the §10 emergency scope** to include the §9.2 non-quantum triggers (C1/C3/C4).
34. **Added the wrapped-verifier row to the §12.2 rescue-soundness table.**
35. **Clarified that the consensus aggregation proof is verified with a native STARK verifier** (PQ-sound), distinct from the §4.9 on-chain contract verifier.
36. **Labeled the §4.7 leanXMSS bandwidth row an estimate** and scoped §4.1.2's ML-DSA "primary" to lattice/user/admin.

**Editorial**
37. Fixed the stray quote in §4.9; added the BN254 ~100-bit classical-security note; renamed the §9.1 header (M1–M4); corrected §4.7 to "~1 million validators"; added the §2.3 delegate-key mitigation note; extended the §16 test-vector coverage (stateful XMSS, SP 800-230 cap).

### Revision 3 (2026-10-08)

Incorporates the external technical review of Revision 2.

**Consensus and threat model**
20. **Consensus is now hash-based-first** (§4.7): SLH-DSA-192s or a stateful XMSS/leanXMSS construction is the primary delegate scheme; ML-DSA-87 is demoted to fallback. Added the per-block signing-frequency analysis (updated to IoTeX's 5-second block time) and the stateful-signature state-reuse hazard, with mandatory HSM state management and disaster-recovery controls.
21. **Added non-quantum triggers** (new §9.2, C1–C4) for classical/AI-accelerated cryptanalysis, and made the §6.2 emergency track activate on either axis. Graded the §4.11 response deadline (90 days for gradual; 7/30 days for structural events).
22. **Revised the §4.11 substitution policy:** for high-value keys (consensus, admin), a structural break triggers a direct assumption-family replacement to hash-based signatures rather than parameter inflation; parameter-first remains for gradual weakening and for user keys.

**Correctness**
23. **Corrected the on-chain proof-verification claim** (§4.9, §5.1, §12.4): SP1's Solidity verifier wraps the STARK in a Groth16/PLONK proof over BN254, which is not post-quantum. Specified two verifier options — native FRI/STARK (T-break-sound, higher gas) and wrapped (T-governance-only) — and required the choice to be stated and the gas to be re-benchmarked.
24. **Added the SP 800-230 limited-use SLH-DSA parameter sets** as reserved identifiers (`0x16`–`0x1B`) for user accounts and low-frequency device certificates (§4.1.2), and split §4.8 device signing into identity/certificate signing versus high-frequency data signing.
25. **Fixed the §12.6 contradiction:** with a both-signatures-required hybrid rule, an attacker must compromise both keys; removed the erroneous "forge the ECDSA half alone" claim.
26. **Added the BLS/IIP-52 transition statement** (§3.12, §4.7): BLS aggregation is a classical-era compression optimization, not an end-state.

**Editorial and governance**
27. Fixed the dangling cross-references: obsolete rescue reference → §4.10/§4.9; "cryptographic review committee (§7)" → Cryptographic Review Committee (§14); "§13 mempool policy" → §12.5.
28. Defined the **Cryptographic Review Committee** in §14 and wired §4.11 and §9 to it.

### Revision 2 (2026-10-08)

**Blocking corrections**
1. Reconciled the algorithm-identifier mismatch: §4.3's inline comment now matches the canonical §4.1.3 table (`0x10`/`0x11` for SLH-DSA).
2. Added §4.2 defining every PQ signing preimage, with domain separation and chain binding.
3. Defined sender resolution in PQ-only mode and added the §4.5 **binding invariant**.
4. Fixed the native-PQ bootstrapping gap: added `registerNativePQ` (§4.5) and a native-PQ address derivation rule (§4.5, §4.8).
5. Corrected ML-DSA-65 size to **3,309 B** and removed the "0.5× vs 0.9×" verification contradiction.
6. Added the **T-governance vs T-break** distinction (§2.2), the rescue-soundness table (§12.2), and relabeled ECDSA-based registration/binding as T-governance-only.
7. Reconciled the Abstract with the body: added §7 (Maturity Model), §8 (Guardrails), §9 (Milestones).
8. Resolved FN-DSA: removed from active support, reserved as `0x80`.

**Design-level changes**
9. Added an explicit security target (Category 3 floor) and raised the floor from ML-DSA-44/SLH-DSA-128s to ML-DSA-65/ML-DSA-87 and SLH-DSA-192s/256s (§4.1).
10. Added the hash-hidden ("bunker") strategy (§2.6, §4.6) and made `registerWithProof` the default for unexposed accounts, with a de-anonymization warning.
11. Moved iPACT generation to Phase 0 and defined refresh/replay/renewal semantics (§4.10.3, §4.10.6).
12. Added the re-parameterization trigger, owner, and dry-run requirement (§4.11).
13. Added the mempool DoS policy (§12.5), consensus bandwidth/storage quantification (§4.7), and the `ecrecover` deprecation schedule (§11).
14. Added the multisig/AA section and off-chain confirmation guidance (§4.12).
15. Added the application-layer credential carve-out for hardware and application credentials (§4.8) and the iPACT-Hardware refinements (§4.10.6) — resolving both open questions raised in the PR review thread.

**Structural and editorial**
16. Renumbered duplicate sections 3.9/3.11; fixed the `[Google whitepaper}` link and the typos ("Likelyhood"→Likelihood, "at leas"→at least, "translation size"→transaction size, "Compatability"→Compatibility).
17. Added §1.4 (Conventions), §4.13 (Rationale), §14 (Governance), §15 (Activation), §16 (Test Vectors), §18 (Open Questions), and §6.3 (Dependency Order).
18. Added §1.5 separating threat-model **assumptions** from **findings**, in light of the public debate (Drake, Buterin, Lindell), and added the lattice concrete-security row to the §2.3 risk matrix.
19. Strengthened §12.3 (hedged signing, RFC-6979 for the classical half) and §12.6 (hybrid is only as strong as its ECDSA half until Phase 2).

## Design Inputs for Revision 8

* [Coinbase: Working Together on Bitcoin’s Post-Quantum Readiness](https://www.coinbase.com/blog/working-together-on-btc-post-quantum-readiness) — operational evaluation, custody/MPC and stateful-signing concerns; Bitcoin-specific discussion input, not an IoTeX implementation endorsement.
* [Conor: What do we actually know?](https://www.conor.computer/blog/what-do-we-actually-know) — migration latency, algorithm retirement and proof-system dependencies. Its individual cryptanalytic examples are not adopted as verified findings by this revision.
* [Yehuda Lindell: alternative lattice/hash paths with rapid shutdown](https://x.com/lindellyehuda/status/2112802284682022957) — failover discussion; this IIP retains its distinct mandatory AND policy for designated high-value roles.

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
