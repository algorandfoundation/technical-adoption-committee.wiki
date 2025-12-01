# 🧠 Developer Council — Summary (2025-11-28)

## 1. ARC-60 — Updates & Extensions
- This proposed fixes (extendability + typo) and optional extensions (JWT / OAuth-style scopes).
- We highlighted **low adoption** of ARC-60 today and warned against updating standards without **wallet/dApp commitments**.
- Quantum-secure (Falcon) auth is considered **out of scope** for now.
- **Outcome:** Keep ARC-60 as-is for now. MG may split PR into “fixes only” + “extensions.” Adoption commitment is required before moving forward.

## 2. ARC-90 — Unified URI Scheme
- Consolidates URI schemes and introduces a **network selector**/Arc Fragments:
  - Empty field ⇒ **mainnet** (backward compatible).
  - Labels/genesis only for non-mainnet.
- New **compliance fragment** (`#arcX+Y+Z`):
  - **Exception:** ARC-3 must remain exactly `#arc3` for compatibility.
- **Outcome:** ARC-90 will move forward after the updates network rules + ARC-3 exception.

## 3. ARC Process & Governance
- Agreement that ARCs must start with a **clear problem statement**.
- No standard should advance without **explicit adoption intent** from wallets/dApps.
- Foundation should coordinate, but **ecosystem** must own standards.
