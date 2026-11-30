```
IIP: TBD (number to be assigned)
Title: Quantum-Safe Co-Custody Vaults
Author: Raullen Chai (@raullenchai)
Discussions-to: https://github.com/iotexproject/iips/pull/92
Status: Draft
Type: Standards Track
Category: Core
Created: 2026-11-20
Requires: 64, 65
```

## Simple Summary

A native, non-staking vault whose funds move only with two signatures: the
owner's ECDSA key and a hash-based SLH-DSA guard key. Either key alone cannot
move funds at once. The owner alone can still leave, but only after a public
90-day wait that the guard cannot cancel or extend.

This text was first written as "Class A" in Draft 5 of IIP-65
([iips#92](https://github.com/iotexproject/iips/pull/92)). It was moved into a
separate draft because a vault is not a staking bucket and has a different
threat model (see Open issues).

## Abstract

This IIP adds zero-yield, zero-voting-power native vaults with owner-sovereign
authority (**`Owner > Guard`**), designed for foundations, DAO treasuries,
institutional holders, and independent post-quantum security custodians (as
well as non-staking individual vaults). Co-signed (`Owner` ECDSA tx sender +
`Guard` SLH-DSA) withdrawals execute immediately (T+0) for an explicit `amount`
directly to `recipient`. Unilateral `Owner` exit (`VaultInitiateExit`) enforces
a mandatory **T+90-day** public on-chain cooldown (`3,110,400` blocks at
2.5 s/block) that `Guard` cannot cancel or extend, and permanently closes the
vault upon `VaultFinalizeExit`. `Guard` alone cannot move funds or change
ownership.

### Relationship to IIP-65

This IIP reuses the following parts of IIP-65 unchanged, and defines nothing
that changes them:

* the accepted algorithm set and FIPS 205 interface rules (IIP-65 §2);
* the chain-instance domain `qsbDomain` and the transcript encoding rules:
  big-endian fixed-width integers, `bytes(x) = uint32_be(len(x)) || x`, one
  FIPS 205 context string per message type (IIP-65 §7);
* the recent-block anchor and deadline rules, including `MAX_DEADLINE_WINDOW`
  (IIP-65 §6, §9.1, §9.2);
* the gas model `G_BASE + G_BYTE·size + k·G_VERIFY` and its parameter values
  (IIP-65 §8);
* the failure classification and snapshot semantics (IIP-65 §9.3) and the
  mempool policy (IIP-65 §9.6);
* the wallet key derivation `QSB-KDF-v1` (IIP-65 §12).

A vault is not a native staking bucket. IIP-65 guarded buckets and vaults are
separate objects with separate state, and there is no conversion between them.

## Motivation

**Institutional co-custody without PoS distortion.** Foundations, DAO
treasuries, venture funds, and large holders often manage assets across many
wallets and require protocol-level co-custody with an independent post-quantum
security custodian or co-signer—without consolidating funds into a single
contract, without surrendering ultimate ownership to a third party that could
deadlock funds, and without creating PoS yield-arbitrage paths. Separating a
zero-yield, zero-voting **vault** (`Owner > Guard`, T+0 co-signed exit,
mandatory T+90-day unilateral cooldown) from the IIP-65 staking bucket
(`Guard > Owner`, PoS-bound) covers both personal sovereign self-custody and
institutional co-custody on one shared SLH-DSA verification primitive.

On a vault, losing the `Owner` key freezes the vault until a co-signed
operation or recovery policy applies.

## Specification

The key words MUST, MUST NOT, SHOULD, and MAY are to be interpreted as in RFC 2119.

### 1. Vaults compared with IIP-65 guarded buckets

| Property | Vault (this IIP) | IIP-65 guarded bucket |
|---|---|---|
| Primary use case | Institutional co-custody (foundations, treasuries, VCs, security custodians) and non-staking individual vaults | Self-custody post-quantum staking protection |
| Staking yield & voting power | None (0 rewards, 0 vote weight; excluded from `totalStaked`) | Native PoS rewards, IIP-59 compounding, delegate voting |
| Ultimate authority | **`Owner > Guard`** | **`Guard > Owner`** (unconditional when `unbindDelay = 0`; subject to Guard liveness when `unbindDelay > 0`) |
| Co-signed exit (`Owner` + `Guard`) | **T+0 immediate** (`VaultWithdraw`) for explicit `amount` directly to `recipient` | No emergency exit; native staking maturity and withdrawal wait always apply |
| Unilateral `Owner` exit / unbind | Mandatory **T+90-day** public cooldown (`VaultInitiateExit`, `UNBIND_DELAY_BLOCKS = 3,110,400`); `Guard` MUST NOT cancel or extend | Optional recovery window (IIP-65 §5.1): `unbindDelay = 0` (permanent lock, default) or `UNBIND_DELAY_BLOCKS`; the guard MAY cancel while `blockHeight < expiresAt` |
| Unilateral `Guard` authority | `VaultRevokeSignatures` only; MUST NOT withdraw, transfer, or modify owner | Full `GuardedBucketOp` authority (IIP-65 §6), including cancelling an unbind request, and independent post-quantum recovery |
| Conversion | **Forbidden** | **Forbidden** |

**Non-convertibility invariant.** The protocol provides no transition path from
an IIP-65 bucket to a vault or from a vault to an IIP-65 bucket. Moving funds
from a staking bucket to a vault requires completing the full native unstake
and withdrawal waiting period first, so a vault provides no bypass path for PoS
maturity or withdrawal cooldowns.

### 2. State layout, storage namespace, and nonce isolation

This IIP adds dedicated native vault namespaces `_vaultBucket = 10` (for
`VaultBucket`), `_vaultGuard = 11` (for the vault guard record
`BucketGuardV2`, avoiding key collision with IIP-65's `_bucketGuard = 9`), and
`_vaultMeta = 12` (for the monotonic `uint64 totalVaultCount` starting at `0`):

```protobuf
message BucketGuardV2 {
  uint32 algID          = 1;  // 0x12 (SLH-DSA-SHA2-192s)
  bytes  publicKey      = 2;  // 48 bytes; empty iff cleared/tombstone
  uint32 bucketClass    = 3;  // 1 = CLASS_A_VAULT, 2 = CLASS_B_STAKING
  uint64 generation     = 4;  // incremented on every key/owner change (bind, rotate, transfer, clear, close)
  uint64 guardNonce     = 5;  // incremented ONLY by guard-authorized ops & VaultRevokeSignatures
  uint64 nextRequestId  = 6;  // starts at 1; monotonically incremented on every exit/unbind initiation
  uint64 boundHeight    = 7;
  uint64 unbindDelay    = 8;  // immutable after bind: Class A = UNBIND_DELAY_BLOCKS; Class B = 0 or UNBIND_DELAY_BLOCKS
  uint64 cancelCooldown = 9;  // Class B only: earliest blockHeight for next GuardUnbindInitiate after a Cancel
  PendingUnbind pending = 10; // absent unless an exit/unbind request is active
}

message PendingUnbind {
  uint64 requestId   = 1;     // assigned from nextRequestId (which increments to requestId + 1)
  uint64 startHeight = 2;
  uint64 expiresAt   = 3;     // startHeight + stored unbindDelay
}

message VaultBucket {
  uint64 vaultIndex = 1;      // assigned from totalVaultCount (starts at 0); never reused
  bytes  owner      = 2;      // 20-byte ECDSA address
  bytes  amount     = 3;      // canonical minimal big-endian unsigned integer in Rau (no leading 0x00; empty iff 0)
}
```

`BucketGuardV2` was written for both classes of the earlier Draft 5 text.
IIP-65 keeps its own `BucketGuard` record (IIP-65 §4), so in this IIP the
record is used only under `_vaultGuard`, `bucketClass` is always 1, and
`cancelCooldown` is unused (see Open issues).

* **Vault storage and accounting:** Vault records use key
  `_vaultBucket || uint64_be(vaultIndex)`, and their `BucketGuardV2` records use
  key `_vaultGuard || uint64_be(vaultIndex)`. Vault balances are held in a
  dedicated native protocol pool address `vaultPool = hash160("vaultPool")`
  (derived identically to the native protocol addresses of IIP-65 §6 and added
  to the forbidden `recipient`/`newOwner` protocol address list). `vaultPool`
  is excluded from `totalStaked`, delegate voting power, and PoS reward
  distribution, while remaining part of circulating supply accounting.
* **Owner authentication:** Owner-only and co-signed vault actions are
  authenticated by the outer ECDSA transaction sender (`msg.sender == owner`)
  and its account nonce. Vault state has no owner counter.
* **`guardNonce` isolation:** Owner-only actions (`VaultAddDeposit`,
  `VaultInitiateExit`, `VaultCancelExit`) MUST NOT increment `guardNonce`.
  `VaultWithdraw` signs an explicit `amount`, so deposits cannot alter the
  authorized payout.
* **`nextRequestId`:** `nextRequestId` starts at `1` and increments
  monotonically on every `VaultInitiateExit`, never resetting while the vault
  exists.

### 3. Vault state machine and operations

Vaults enforce the following normative state transitions (note:
`UNBIND_DELAY_BLOCKS = 3,110,400` corresponds to 90 days at the current 2.5 s
block interval; this duration is a block-count constant and scales if governance
changes the block interval):

| State | Permitted Actions | Forbidden Actions |
|---|---|---|
| `Active` | `VaultAddDeposit` (owner-only), `VaultWithdraw` (co-signed), `VaultRotateOwner` (co-signed), `VaultRotateGuard` (co-signed), `VaultRevokeSignatures` (guard-only), `VaultInitiateExit` (owner-only) | `VaultCancelExit`, `VaultFinalizeExit`, any unilateral Guard withdrawal/transfer |
| `Unbinding` | `VaultWithdraw` (co-signed; preserves `expiresAt` if partial, closes vault if full), `VaultRevokeSignatures` (guard-only), `VaultCancelExit` (owner-only), `VaultFinalizeExit` (permissionless at `blockHeight >= expiresAt`) | `VaultAddDeposit`, `VaultInitiateExit`, `VaultRotateOwner`, `VaultRotateGuard`, Guard cancel/extend |
| `Closed` | None (vault deleted; `BucketGuardV2` tombstone retained so `vaultIndex` and counters are never reused) | All actions (`ErrVaultClosed`) |

```mermaid
stateDiagram-v2
    direction LR
    state "Active (Owner + Guard)" as Active
    state "Unbinding (requestId, expiresAt)" as Unbinding
    state "Closed (Deleted + Tombstone)" as Closed

    [*] --> Active: VaultCreate (Owner ECDSA + Guard PoP)
    Active --> Active: VaultAddDeposit / Co-signed Partial VaultWithdraw / VaultRotateOwner / VaultRotateGuard / Guard VaultRevokeSignatures
    Active --> Closed: Co-signed Full VaultWithdraw (to recipient)
    Active --> Unbinding: Owner VaultInitiateExit (T+90d)
    Unbinding --> Active: Owner VaultCancelExit (next exit waits full 90d)
    Unbinding --> Unbinding: Co-signed Partial VaultWithdraw (preserves expiresAt) / Guard VaultRevokeSignatures
    Unbinding --> Closed: Co-signed Full VaultWithdraw (to recipient)
    Unbinding --> Closed: VaultFinalizeExit (blockHeight >= expiresAt, credits Owner)
    Closed --> [*]
```

Normative rules:

1. **Creation, minimum balance, and race-free Proof of Possession (PoP).**
   `VaultCreate` MUST carry an initial deposit `>= MIN_VAULT_BALANCE` (set in
   `ParamsV2` to prevent dust-vault state spam) and a `Guard` SLH-DSA
   `acceptSig` (PoP) over `VAULT_ACCEPT`. To avoid offline signing races against
   global `totalVaultCount`, `VaultCreate`'s `VAULT_ACCEPT` binds to
   `vaultIndex = 0`, `owner`, and `ownerTxNonce` (the exact ECDSA account nonce
   of the `VaultCreate` transaction, which is single-use per owner and known
   offline), with `generation = 1`, `unbindDelay = UNBIND_DELAY_BLOCKS`,
   `algID`, `publicKey`, and `callHash = 0^64`.
2. **Co-signed operations (submitted by `owner` as outer ECDSA sender, carrying
   a valid `Guard` SLH-DSA signature over `VAULT_CALL`):**
   * `VaultWithdraw(amount, recipient)` (`op = 1`): transfers an explicit
     `amount` (`> 0` and `<= balance`) atomically to `recipient` (MUST NOT be
     zero address, `vaultPool`, or any native protocol address listed in
     IIP-65 §6) with zero protocol waiting period. If
     `0 < balance - amount < MIN_VAULT_BALANCE`, the action MUST fail with
     `ErrBelowMinBalance`. If `balance - amount == 0`, the vault transitions to
     `Closed` (deleting `VaultBucket` and writing a tombstone). Partial
     withdrawal during `Unbinding` MUST NOT clear `PendingUnbind` or alter
     `expiresAt`.
   * `VaultRotateOwner(newOwner)` (`op = 2`): permitted ONLY in `Active`;
     atomically updates `owner` (MUST differ from current `owner`, non-zero, not
     a native protocol address, and MUST NOT be a deployed contract account
     `IsContract()` since contracts cannot submit native ECDSA outer
     transactions) and increments `generation` and `guardNonce`.
   * `VaultRotateGuard(newGuard)` (`op = 3`): permitted ONLY in `Active`;
     installs a new SLH-DSA key with its own `VAULT_ACCEPT` PoP (using the
     actual `vaultIndex`, `ownerTxNonce = 0`, and `callHash = SHA-512(VAULT_CALL)`),
     incrementing `generation` and `guardNonce`.
3. **Unilateral `Owner` actions:**
   * `VaultAddDeposit`: caller MUST be `owner`; permitted ONLY in `Active`.
     **MUST fail with `ErrVaultUnbinding` in `Unbinding`** so fresh deposits
     cannot inherit an already-elapsed cooldown window.
   * `VaultInitiateExit`: transitions `Active -> Unbinding` with
     `requestId = nextRequestId`, `nextRequestId += 1`, and
     `expiresAt = blockHeight + stored unbindDelay`. Fails with
     `ErrAlreadyUnbinding` if already `Unbinding`.
   * `VaultCancelExit`: valid iff `Unbinding` AND `blockHeight < expiresAt`
     (fails with `ErrUnbindElapsed` at `blockHeight >= expiresAt`). Clears
     `pending`, returning to `Active`; any subsequent `VaultInitiateExit`
     receives a new `requestId` and waits a full `stored unbindDelay`.
   * `VaultFinalizeExit`: callable by any account once `blockHeight >= expiresAt`
     (before that it fails with `ErrUnbindNotElapsed`).
     Credits the entire remaining balance **only to the recorded `owner`** and
     **permanently closes and deletes the `VaultBucket`** while retaining a
     `BucketGuardV2` tombstone (`algID = 0`, `publicKey = empty`,
     `generation += 1`, `pending = nil`, `guardNonce` and `nextRequestId`
     preserved).
4. **Unilateral `Guard` actions:**
   * `VaultRevokeSignatures` (`op = 4`): `Guard` MAY unilaterally increment
     `guardNonce` (submitted by any gas sponsor) to invalidate outstanding
     unexecuted pre-signed ops. MUST NOT move funds, alter `owner`, or modify
     `expiresAt`.
   * All other unilateral `Guard` actions MUST fail with `ErrUnauthorizedOperator`.

### 4. Transcript domain separation

Vaults use dedicated FIPS 205 contexts distinct from those of IIP-65 (§7),
preventing any cross-object signature replay:

| Message | Signed by (SLH-DSA) | `ctx` (ASCII) |
|---|---|---|
| `VAULT_CALL` | vault `Guard` key | `IoTeX-PQ-Vault-Call-v1` (22 bytes) |
| `VAULT_ACCEPT` | incoming vault `Guard` key | `IoTeX-PQ-Vault-Accept-v1` (24 bytes) |

Using the canonical big-endian encoding rules of IIP-65 §7 (where `(N)` always
denotes exact byte width, `uint256` is fixed 32-byte big-endian, and `bytes(x)`
is `uint32_be(len(x)) || x`; `bucketClass` is `uint32` with value `1`):

```
VAULT_CALL   = qsbDomain(32) || uint32 bucketClass || uint64 vaultIndex
             || owner(20) || guardKeyID(32) || uint64 generation
             || uint64 guardNonce || uint64 deadline
             || uint64 anchorHeight || anchorHash(32) || uint32 op
             || uint256 amount || bytes(recipient) || bytes(newOwner)
             || uint8 hasNewGuard || [uint32 algID || bytes(publicKey)]   // iff hasNewGuard == 0x01
             || bytes(sponsor)

VAULT_ACCEPT = qsbDomain(32) || uint32 bucketClass || uint64 vaultIndex
             || uint64 ownerTxNonce || uint64 newGeneration || resultingOwner(20)
             || uint64 unbindDelay || uint32 algID || bytes(publicKey)
             || callHash(64)
```

* **`VAULT_CALL` `op` values and field rules:** `1 = VAULT_WITHDRAW`,
  `2 = VAULT_ROTATE_OWNER`, `3 = VAULT_ROTATE_GUARD`,
  `4 = VAULT_REVOKE_SIGNATURES`. Unused op-specific fields MUST be empty/zero
  (rejected in stateless validation, matching IIP-65 §9.1); `hasNewGuard` MUST
  be `0x00` or `0x01` (and `0x01` only for `op = 3`). `deadline`,
  `anchorHeight`, and `anchorHash` enforce the exact normative checks of IIP-65
  §6 and §9.2. For co-signed ops (`op = 1, 2, 3`), `sponsor` MUST be empty or
  equal `owner` (since the outer sender MUST be `owner`); for guard-only
  `op = 4`, `sponsor` follows IIP-65 §6's arbitrary-sponsor / bearer rules.
* **`VAULT_ACCEPT.callHash`:** `0^64` (64 zero bytes) for `VaultCreate` (with
  `vaultIndex = 0` and `ownerTxNonce` = outer tx nonce); `SHA-512(VAULT_CALL)`
  for `VaultRotateGuard` (with actual `vaultIndex` and `ownerTxNonce = 0`).

### 5. Per-operation state write set (normative)

| Operation | `owner` | `publicKey` | `generation` | `guardNonce` | `nextRequestId` | `pending` |
|---|---|---|---|---|---|---|
| `VaultCreate` | set | set | `1` | `0` | `1` | `nil` |
| `VaultAddDeposit` | — | — | — | — | — | — (only allowed when `nil`) |
| `VaultWithdraw` (partial) | — | — | — | `+1` | — | unchanged |
| `VaultWithdraw` (full) | deleted | `empty` | `+1` | `+1` | — | `nil` |
| `VaultRotateOwner` | `newOwner` | — | `+1` | `+1` | — | `nil` |
| `VaultRotateGuard` | — | `newKey` | `+1` | `+1` | — | `nil` |
| `VaultRevokeSignatures` | — | — | — | `+1` | — | unchanged |
| `VaultInitiateExit` | — | — | — | — | `+1` | set |
| `VaultCancelExit` | — | — | — | — | — | `nil` |
| `VaultFinalizeExit` | deleted | `empty` | `+1` | — | — | `nil` |

### 6. Receipt statuses and parameters

New receipt statuses (numbers to be allocated in `iotex-proto` after those of
IIP-65, which uses 216–226): `ErrClassMismatch`, `ErrVaultUnbinding`,
`ErrVaultClosed`, `ErrBelowMinBalance`. `ErrAlreadyUnbinding`,
`ErrUnbindNotElapsed`, and `ErrUnbindElapsed` are those of IIP-65 §9.5. Native
actions do not revert; a failing action is included with a failed receipt
status (IIP-65 §9.3). Default parameters (`UNBIND_DELAY_BLOCKS = 3,110,400`,
`MIN_VAULT_BALANCE = 100 IOTX` = `10^20` Rau), `QSBSizeV2` entries, protobuf
oneof IDs, ABI selectors, and test vectors MUST be finalized in `ParamsV2` and
`assets/iip-qsb/vectors/` before this IIP leaves Draft.

* **Mempool pre-verification and `eth_estimateGas` preflight (non-consensus):**
  The mempool admission policy of IIP-65 §9.6 extends to all vault actions:
  nodes SHOULD execute cheap state/counter/anchor checks followed by SLH-DSA
  verification before admitting or gossiping 16–32 KB actions. Similarly, Web3
  `eth_estimateGas` SHOULD run the same read-only preflight check and return an
  explicit RPC error for deterministically failing vault calls rather than
  returning intrinsic gas. Web3 clients MUST check `receipt.status == 1` for
  success (native failures surface as non-zero IoTeX `ReceiptStatus` codes).

## Adversarial model summary

At the protocol layer, the chain observes only two cryptographic principals —
`Owner (ECDSA)` and `Guard (SLH-DSA)` — across four failure/adversary states:

1. **Compromised or adversarial `Owner`:** unilateral exit is bounded by a
   mandatory T+90-day public cooldown during which legitimate `Owner` + `Guard`
   may co-sign an immediate sweep to a safe `recipient`.
2. **Adversarial `Guard`:** `Guard` cannot move funds, alter `owner`, or
   extend/cancel the T+90-day cooldown (`Owner > Guard`).
3. **Unavailable / lost `Guard`:** `Owner` recovers full control after 90 days,
   eliminating permanent deadlock.
4. **Lost / deprecated `Owner` (CRQC availability):** losing the `Owner` key
   permanently freezes the vault (by design, preventing unilateral external
   custodian seizure).

## Security Considerations

* **Security scope.** Because a vault permits unilateral ECDSA exit after
  `UNBIND_DELAY_BLOCKS` (90 days), it provides **SLH-DSA co-authorization plus
  a 90-day public time-delay defense** (during which legitimate `Owner` +
  `Guard` may co-sign an immediate sweep to a safe `recipient`, noting that if
  the ECDSA key itself is compromised an attacker may still race on the outer
  ECDSA account nonce), not permanent immunity to an ECDSA key compromise.
  Users requiring unconditional post-quantum protection against an ECDSA break
  MUST use an IIP-65 guarded bucket with `unbindDelay = 0`.
* **Explorer and UI disclosure.** Block explorers and wallets MUST NOT label a
  vault as permanently locked; they SHOULD clearly display its co-custody
  status, whether a `PendingUnbind` is active, and its exact `expiresAt` block
  height.
* **Guard delegation.** Because an IIP-65 guarded bucket grants
  `Guard > Owner`, delegating its guard key to an untrusted third party grants
  that party unilateral control over the bucket. Third-party co-custody MUST
  use vaults.

## Test Cases

* Non-convertibility: every path attempting to convert an IIP-65 bucket into a
  vault or a vault into an IIP-65 bucket fails.
* Nonce isolation: owner-only deposits and `VaultInitiateExit` MUST NOT
  increment `guardNonce`.
* Vault lifecycle: `VaultAddDeposit`, `VaultRotateOwner`, and
  `VaultRotateGuard` fail in `Unbinding`; partial co-signed `VaultWithdraw`
  during `Unbinding` preserves `expiresAt` and enforces `MIN_VAULT_BALANCE`;
  full withdrawal or `VaultFinalizeExit` (`blockHeight >= expiresAt`)
  permanently closes the vault with a tombstone; `VaultFinalizeExit` credits
  only the recorded `owner`; unilateral Guard transfer/withdrawal/cancel
  fails; `VaultRevokeSignatures` increments `guardNonce` without altering
  `expiresAt`.
* Domain separation: a `VAULT_CALL` / `VAULT_ACCEPT` signature MUST fail on an
  IIP-65 bucket, and an IIP-65 `CALL` / `ACCEPT` signature MUST fail on a
  vault.

## Open issues

These were raised in the review of iips#92 and must be settled before this IIP
can be implemented.

1. **Threat model.** A vault does not protect against the threat IIP-65 is
   written for, an ECDSA break. Every co-signed op needs the owner as the outer
   ECDSA sender, and `VaultInitiateExit` / `VaultCancelExit` are owner-only. The
   guard cannot veto an exit. Whoever holds the owner key, a quantum attacker
   included, receives the funds 90 days after `VaultInitiateExit`. During those
   90 days the legitimate side can co-sign a sweep, but the attacker can race
   it on the owner's account nonce and keep cancelling and re-initiating exits,
   and the sweep has to go to an ECDSA `recipient`, which is breakable too. A
   vault is a 2-of-2 (ECDSA + SLH-DSA) co-custody account with a time lock. The
   Abstract and Security Considerations should state this threat model
   directly.
2. **Undefined formats.** The action messages for `VaultCreate`,
   `VaultAddDeposit`, `VaultInitiateExit` / `VaultCancelExit` /
   `VaultFinalizeExit`, and the `VAULT_CALL` envelope; the `ActionCore` oneof
   numbers; the receipt status numbers; `QSBSizeV2`; gas; the Web3 ABI; the
   `ParamsV2` values; and the test vectors are all deferred. The storage tags
   10–12 must also be checked against the tags already used in the staking
   namespace.
3. **Events, queries, and wallet recovery.** There is no event and no query API
   for vaults (IIP-65 §11 has no vault equivalent), and no `guardKeyID` event
   from which a wallet could find its vaults after restoring from a seed (IIP-65
   §12.4).
4. **`VaultCreate` proof of possession.** `vaultIndex = 0` is a real index,
   because `totalVaultCount` starts at 0. A create's `VAULT_ACCEPT` and a
   `VaultRotateGuard` `VAULT_ACCEPT` on vault 0 are told apart only by
   `callHash = 0^64` and `ownerTxNonce`. This works but is fragile. A distinct
   purpose field (or a separate context string for the create PoP), or
   starting vault indices at 1 and reserving 0, would be clearer.
5. **`VaultRotateOwner` contract check.** The `IsContract()` check is
   best-effort: a counterfactual CREATE2 address has no code at rotation time
   and can become a contract later, leaving a vault whose owner cannot submit
   native actions.
6. **`VaultRevokeSignatures`.** Its value appears limited. A leaked `VAULT_CALL`
   is harmless while the owner key is safe, because co-signed ops need the owner
   as the outer sender. An attacker with both the owner key and a signed op
   submits it at once, and the guard would have to win a race with another
   16 KB action. A compromised guard key cannot act alone; the remedy is
   `VaultRotateGuard`. Every signature already expires within
   `MAX_DEADLINE_WINDOW` of its anchor. The remaining case is an owner key that
   leaked before the attacker obtained the signed op, and a co-signed sweep,
   which also advances `guardNonce`, is the better response there. Suggested:
   drop the op and require wallets to use short deadlines (a few hundred
   blocks) for co-signed ops; or keep it and state in a Rationale the case it
   covers.
7. **Why native.** The IIP should explain why vaults are a native protocol
   object rather than a contract wallet that verifies hash-based signatures,
   or part of the post-quantum account work of IIP-64.
8. **Redundant `bucketClass`.** The key prefix (`_vaultGuard`) and the context
   strings already identify a vault, so `bucketClass` in `BucketGuardV2`,
   `VAULT_CALL`, and `VAULT_ACCEPT` repeats information. Either drop it, or
   define what a mismatching value does. `ErrClassMismatch` is listed, but no
   rule uses it.
9. **Counter asymmetry on the two closing paths.** A full `VaultWithdraw`
   advances `guardNonce` and `VaultFinalizeExit` does not. Either is defensible
   (the nonce counts guard-authorized operations, and `generation` advances on
   both), but the rule should be stated. IIP-65 uses that rule: its nonce
   advances only on guard-authorized operations.
10. **Record shape.** `BucketGuardV2` carries fields that only applied to the
    IIP-65 bucket of the earlier draft (`cancelCooldown`, `bucketClass = 2`).
    A vault-specific record (for example `VaultGuard`) without them would be
    simpler.

## Copyright

Copyright and related rights waived via
[CC0](https://creativecommons.org/publicdomain/zero/1.0/).
