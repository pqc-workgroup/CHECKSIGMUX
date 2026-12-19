# CHECKSIGMUX

CHECKSIGMUX is a proposal to let each public key in a Bitcoin script specify its own signature scheme. A wallet could combine keys from different schemes in a single multisig policy and count each key independently.

> [!WARNING]
> **Draft proposal.** Do not send funds to outputs that rely on these rules. Current Taproot consensus rules do not enforce scripts with leaf version `0xc2`.

## How it works

CHECKSIGMUX proposes a new Tapscript leaf version, `0xc2`. Each public key in the script carries a one-byte prefix that selects its verification algorithm.

```text
<scheme flag> || <public key data>
```

The existing `OP_CHECKSIG`, `OP_CHECKSIGVERIFY`, and `OP_CHECKSIGADD` opcodes read that prefix when checking a signature. Embedding the prefixed key in the script fixes the choice of algorithm before anyone signs.

## Mixed-scheme multisig

This repository currently proposes a flag only for BIP 340 Schnorr on secp256k1. The following pseudocode shows what would be possible if P-521 and SHRINCS were also defined and all three schemes were activated.

### 2-of-3

Any two of three signers can spend. Each placeholder represents a complete public key, including its scheme flag.

```text
<secp256k1_key> OP_CHECKSIG
<P521_key>      OP_CHECKSIGADD
<SHRINCS_key>   OP_CHECKSIGADD
OP_2 OP_NUMEQUAL
```

Suppose the secp256k1 and SHRINCS signers participate. The initial stack holds the signature slots in reverse key order, shown here from bottom to top.

```text
<SHRINCS_signature> <empty> <secp256k1_signature>
```

The first check sets the count to one. The empty byte string for P-521 leaves it unchanged. The SHRINCS signature brings the count to two. An invalid nonempty signature would fail the script.

### 3-of-5

With one secp256k1 key, two P-521 keys, and two SHRINCS keys, the same pattern covers all ten possible trios in one script.

```text
<secp256k1_key> OP_CHECKSIG
<P521_key_1>    OP_CHECKSIGADD
<P521_key_2>    OP_CHECKSIGADD
<SHRINCS_key_1> OP_CHECKSIGADD
<SHRINCS_key_2> OP_CHECKSIGADD
OP_3 OP_NUMEQUAL
```

**The threshold counts keys.** The secp256k1 signer and both P-521 signers can spend together. A policy that requires at least one SHRINCS signature must enforce that condition separately.

## What appears on-chain

CHECKSIGMUX introduces no new output type or address format. A Taproot output hides the script until a script-path spend reveals the selected leaf. Spending through the 3-of-5 leaf above would reveal all five keys and their scheme flags. Other leaves remain hidden. Taproot's separate key path is unchanged.

## Specifications

| Draft | Scope |
| --- | --- |
| [Tapscript leaf version `0xc2`](./leaf-version-0xc2.mediawiki) | Key encoding, signature checks, resource limits, and requirements for new schemes |
| [BIP 340 Schnorr](./schnorr-bip340.mediawiki) | Proposed flag `0x02` for Schnorr signatures on secp256k1 |

Each new scheme needs a separate proposal defining its flag, verification rules, cost, and activation. Under the draft rules, a nonempty signature passes a check against a reserved flag without cryptographic verification. Wallets must use only activated flags.

## Background

- [BIP 340 — Schnorr Signatures for secp256k1](https://bips.dev/340/)
- [BIP 341 — Taproot](https://bips.dev/341/)
- [BIP 342 — Validation of Taproot Scripts](https://bips.dev/342/)
