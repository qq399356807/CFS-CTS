# CFS-CTS — Originality and Prior-Work Review

**Review date:** 2026-11-29  
**Review type:** preliminary public-source technical screening; not a security audit, patentability opinion, or independent code review.  
**Repository:** https://github.com/qq399356807/CFS-CTS  
**Scope:** README, v0.1.4 security model, and selected public audit/transparency-log projects.

## Executive assessment

CFS-CTS is a local audit prototype combining ordered event records, explicit causal-parent references, UTC and monotonic clock observations, an unkeyed SHA-256 hash chain, local checkpoints, and retry-idempotent batch append semantics.

The underlying building blocks are established. Hash chains, append-only transparency logs, Merkle trees, inclusion/consistency proofs, independent witnesses, and signed checkpoints are used in mature prior systems. Batch idempotency is also a familiar application-level reliability pattern.

The most defensible current contribution is the **specific lightweight combination and its explicit failure/assumption documentation**, not a new cryptographic primitive or production-grade tamper-proof logging system. This review found no basis for claiming that CFS-CTS is equivalent to, or a replacement for, mature transparency-log infrastructure.

## 1. Prior-art comparison

| Prior system | Established capability | Comparison with CFS-CTS |
|---|---|---|
| SlateGitOrg/tamperlog | SHA-256 hash-chained entries, periodic Merkle checkpoints, separate Witness, inclusion proofs, tamper tests including re-chained truncation | Directly relevant. Both address local log tampering and checkpoint trust. tamperlog explicitly demonstrates why a witness must be independently protected; CFS-CTS 0.1.4's LocalSimulatedAnchor is same-host/local and does not provide that independent trust root |
| Google Trillian | Scalable append-only transparency logs, Merkle trees, inclusion and consistency proofs, identity hashes | More mature and broader transparency-log architecture. CFS-CTS is a local standard-library prototype and currently lacks equivalent Merkle proof and remote-service capabilities |
| Sigstore Rekor | Verifiable transparency log for signed software-supply-chain metadata, API/CLI verification and public auditing | Mature applied transparency ecosystem with signed metadata and external monitoring. CFS-CTS does not currently provide equivalent signing, public log monitoring, or independently administered anchoring |
| Certificate Transparency (RFC 6962 family) | Append-only Merkle log model, signed tree heads, inclusion and consistency proofs | Foundational prior art for verifiable append-only logging; a hash chain alone does not provide the same guarantees |
| Idempotent API / batch processing patterns | Stable request identifiers and repeat-safe retries | CFS-CTS's exact-retry contract is useful engineering behavior, but idempotency as a general concept is not novel |

## 2. Capabilities and boundaries observed in v0.1.4

The reviewed security model describes:

- ordered events with explicit causal-parent references;
- UTC timestamps alongside process/boot-scoped monotonic clock observations;
- a SHA-256 hash chain and local checkpoint journal;
- stable batch IDs and request digests for exact retry idempotency;
- rejection of conflicting batch reuse and incomplete batches;
- strict event/schema validation and corruption checks;
- cooperating-process locks, final-component symlink rejection where supported, write-completion loops, and propagated fsync failures.

It also explicitly states that:

- SHA-256 is unkeyed;
- a same-privilege attacker able to rewrite both ledger and local anchor can recompute them;
- the local anchor is simulated and stored locally;
- the batch retry contract is not an atomic storage transaction;
- crash/power-loss atomicity and automatic forensic recovery are not provided;
- file locks coordinate cooperating processes only;
- parent-directory symlink traversal and filesystem-specific durability remain within the trusted-filesystem boundary.

These limitations are material and should remain visible in public documentation.

## 3. Potentially distinctive engineering contribution

The project may have practical value in combining, within a small standard-library prototype:

1. explicit causal-parent references as first-class event fields;
2. separate wall-clock and monotonic-clock observations;
3. a hash-chained event ledger and checkpoint verification;
4. exact batch retry idempotency with fail-closed handling of conflicting or incomplete batches;
5. deterministic adversarial tests and a documented threat model.

These are candidate integration and usability contributions. This review does not establish that any individual item, or the combination, is globally novel. A code-level comparison and a defined target-use case are required before stronger claims.

## 4. Main overlap and security risks

- **Hash chain:** standard and insufficient as an independent trust mechanism when an attacker can rewrite the entire ledger and recompute hashes.
- **Local anchor:** a co-located or same-privilege anchor is not an independent witness. Stronger anchoring requires a separately administered service, authenticated transport, protected keys, retention, and independent storage.
- **Merkle proofs:** Trillian, Rekor, and Certificate Transparency provide established designs for inclusion and consistency proofs. CFS-CTS currently does not implement an equivalent public verifiable-log interface.
- **Batch idempotency:** useful, but not a substitute for transactional atomicity or crash recovery. The current contract deliberately fails closed on partial batches.
- **Durability:** successful fsync calls do not by themselves establish power-loss atomicity or directory-entry durability across all filesystems.
- **Threat model:** a local prototype should not be represented as a secure logging appliance, trusted timestamp authority, production compliance system, or forensic guarantee.

## 5. Required next technical work

1. Define the target deployment and attacker model before adding features.
2. Compare event schema, causal-edge semantics, verification outputs, and failure modes against tamperlog and transparency-log designs.
3. Design an independently administered remote anchor with authenticated, replay-resistant checkpoints, key rotation, retention, and independently protected storage.
4. Specify crash consistency and recovery semantics, including partial batch and truncated-tail behavior; test with fault injection.
5. Evaluate filesystem locking, symlink and path traversal behavior, fsync, and directory durability on each supported OS/filesystem.
6. Consider Merkle inclusion and consistency proofs only if the use case requires externally verifiable append-only history; do not add complexity without a requirement.
7. Add property-based, adversarial, and power-loss/fault-injection tests, reproducible builds, SBOM review, signed releases, and independent security review before any production security claims.

## 6. Current evidence boundary

The v0.1.4 test suite demonstrates that the specified assertions passed in the tested environments. It does not prove resistance to adaptive attackers, external-anchor independence, power-loss atomicity, legal compliance, or production readiness.

The current implementation is best described as a local audit aid/prototype with explicit limitations.

## 7. Sources reviewed

- SlateGitOrg, [tamperlog](https://github.com/SlateGitOrg/tamperlog).
- Google, [Trillian repository](https://github.com/google/trillian) and [Transparent Logging design guide](https://github.com/google/trillian/blob/master/docs/TransparentLogging.md).
- Sigstore, [Rekor overview](https://docs.sigstore.dev/logging/overview/).
- IETF, [RFC 6962 — Certificate Transparency](https://www.rfc-editor.org/rfc/rfc6962).
- CFS-CTS, [Security model](https://github.com/qq399356807/CFS-CTS/blob/main/SECURITY_MODEL.md).
- CFS-CTS, [README](https://github.com/qq399356807/CFS-CTS/blob/main/README.md).

## 8. Method and limitations

This is a focused screening of selected public repositories and standards as of 2026-11-29. It is not an exhaustive repository search, cryptographic proof, penetration test, independent security audit, or legal opinion. The comparison is based on public project documentation and the CFS-CTS security model; no external project was built or tested as part of this review.

**Recommended status:** retain CFS-CTS as a clearly scoped local audit prototype; make no claim of novel cryptography or production tamper-proof guarantees. Prioritize threat-model-driven comparison and independent external anchoring only if required by the intended deployment.
