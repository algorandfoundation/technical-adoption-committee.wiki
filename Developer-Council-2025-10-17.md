# 🧠 Developer Council Meeting Summary — 2025-10-17

---

## 1. [ARC-90 – URI Scheme Merge & Network Selection](https://github.com/algorandfoundation/ARCs/pull/358)

**Goal:** Unify URI handling (ARC-26 + ARC-19 + others) and define how networks should be represented.

**Discussion Highlights**
- **Genesis Hash vs Network Label**
  - Preferred: **simple, human-readable labels** (`mainnet`, `testnet`, `betanet`) over hashes.  
  - The **genesis hash** enables on-chain verification, but the use case remains weak.  
  - **Consensus trend:**  
    - ✅ Use **labels** — mandatory for non-mainnet, optional for mainnet (for backward compatibility).  
    - ❌ Include **genesis hash** only if a strong on-chain use case appears later.
- **Use Cases Discussed**
  - Air-gapped wallets could benefit from embedded genesis info.  
  - Wallets should map network labels **dynamically**, not with hard-coded enums.  
  - LocalNet/private networks could use a `"custom"` label (no enforced check, as in DID method).

**Action Item:**  
Document both options (hash vs label) in the PR and gather concrete on-chain verification examples.

---

## 2. [ARC-89 – ASA Metadata Registry Update](https://github.com/algorandfoundation/ARCs/pull/358)

**Presenter:** Cosimo Bassi  

**Key Updates**
- Now supports both **AlgoD** and **AVM** use (on-chain metadata retrieval).  
- Added **pagination API** (`get_metadata`, `get_metadata_pagination`) for large metadata (> 4 KB).  
- Defined **header/body structure**, **flags**, and **last-modified round** fields.  
- Added **short-metadata flag** (≤ 4 KB = stack-friendly) for client optimization.  
- Introduced **immutability flag** and **metadata hashing** rules.  
- Decided not to persist timestamps — keep only in emitted events.  
- Considering storing a **pre-computed metadata hash** in the header for efficiency.

**Compatibility**
- Migration possible for any ASA with metadata ≤ 32 KB.  
- *Patrick* emphasized compatibility should be generic (not limited to ARC-69/19).  
- *Cosimo* will unify and clarify the backward-compatibility paragraph.

**Next Step:**  
Cosimo to begin the **reference implementation** and continue iteration through PR feedback.

---

## 3. [ARC-60 – Wallet Arbitrary Signing API Update](https://github.com/algorandfoundation/ARCs/pull/357)

- Discussion postponed to next meeting.  
- The author should be present before the review.

---

## 4. Other Topics (Deferred)

- **Deprecation:** ARC-4 Reference Type.  
- **ARC-65:** Potential under-specification and improvements to revisit.  
- **Cross-chain Identifier:** CAIP reference (`id` field like `mainnet-v1.0`) mentioned as a model.

---

## ✅ Summary

> The council focused on finalizing URI standardization (favoring readable network labels over genesis hashes) and reviewing major upgrades to the ARC-89 metadata registry (pagination, immutability, on-chain compatibility).  
> Compatibility rules and next steps for implementation were clarified, while ARC-60 and deprecation topics were postponed to the next session.