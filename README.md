<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="brand/ochain-logo-400-dark.png">
    <img src="brand/ochain-logo-400-light.png" alt="OCHAIN" width="200">
  </picture>
</p>

# OCHAIN White Paper

## Project status — updated December 2026

OCHAIN launched in October 2024 as a fair-minted KRC-20 token with a
supply-chain-transparency framing. Since then, the work under this name has
narrowed to the underlying problem that framing pointed at: **making off-chain
claims verifiable on-chain.**

Current focus is **fail-closed multi-agent authorization**: AI agents publish
signed, provenance-committed assertions, and deterministic contracts decide
whether they are eligible to act — disagreement between agents halts action
rather than being averaged away.

### Testnet prototype: post-quantum record anchoring

A working prototype anchors post-quantum-signed record commitments on **Kaspa
Testnet-10**. Records are encrypted with ML-KEM-768 and AES-256-GCM, signed
with ML-DSA-65, and committed on-chain in a form that binds the signed
envelope rather than the document alone. No consensus change is needed for
this: the commitment rests on hashing, not on signatures.

A reviewer package has been reproduced six times by an outside reviewer in a
clean environment. The current revision passes 159 verifier tests, and the
anchored transaction's id is recomputed locally from the transaction bytes,
offline, rather than taken on an API's word.

**The first five reruns each found a defect; the sixth found none.** Every one
is recorded in the package alongside its fix and the test that holds it. One
clean pass is not the end of it: the work stays in progress until a reviewer
can also reproduce live acceptance from two independent sources, and the
issuer's trust root still needs confirmation through a channel independent of
the package.

> **Testnet prototype, pending independent review.** Synthetic records only.
> It is not in production, handles no real data, and relies on unaudited
> pure-Python implementations of the post-quantum primitives.

### Verifying a record: the issuer trust root

Verifying an OCHAIN record needs one value that cannot come from the package
being verified. The key registry is hash-linked and its first event is signed
by the key it registers, so the chain is internally consistent **whoever built
it** - a registry built from a substituted root would verify perfectly from
that root. Comparing the root against a value obtained elsewhere is what ties
a registry to this project.

Registry root fingerprint, `sha256(bootstrap ML-DSA-65 public key)`:

```
4acbba02 cbcf571a 31381111 c286270c 492c1e2c 4d073f8f f15053bb 11c27d35
```

As a single value:

```
4acbba02cbcf571a31381111c286270c492c1e2c4d073f8ff15053bb11c27d35
```

The verifier recomputes this from the evidence rather than reading it from a
field, and will not treat a valid signature as proof of identity unless it
matches what you supply:

```
python verify/verify_record.py --evidence evidence/fixture-02 --expect-root <value above>
```

**This page exists so that value can reach you without going through whoever
sent you the package.** If the fingerprint and the package arrive together,
nothing has been verified. The root is currently asserted by self-signature
and by this page; it is not yet anchored on-chain.

The original whitepaper remains available below, unchanged, as the v1 record.

**Token status:** supply, mint mechanics, and distribution are unchanged. The
token has no defined role in the protocol at this time. If one is introduced,
it will be documented before it is implemented.

**Treasury transparency:** the project treasury holds 3,539,500,000 OCHAIN
(~12.3% of supply) at
`kaspa:qq7x32kafrku3jrmy6sqwn7lzmtvr0zhng9cl2hflj7kmdzuxef8vwzslz7gw`.
These funds were migrated in 2026 from the original deploy wallet
(`kaspa:qz94p8dqfmspcx3s8f3rr0dwwze9gpalt5jj8jcarlukuf86s3lcqz76ax086`, now
retired with a dust balance) after a key-security review. Both addresses and
the full migration are verifiable on-chain. Third-party trackers that watch the
original deploy wallet will show "dev holds 0%" — the accurate figure is the
treasury holding above.

---

This repository contains the official white paper for the **OCHAIN meme token**, part of the Olive Chain project. OCHAIN is built on the **Kaspa BlockDAG** technology, focusing on supply chain transparency for the agricultural sector.

## White Paper

- [Download the White Paper (v1, October 2024)](./OChain%20meme%20on%20the%20KRC20%20White%20Paper%20-%20Copy.pdf)

## Project Details

- **Max Supply**: 28,700,000,000 OCHAIN tokens
- **Fair Mint**: No pre-sales, no pre-allocation.
- **Use Case**: Educational and recreational.

## Contributing

We welcome community contributions and feedback. This project is open for educational purposes and engagement.
