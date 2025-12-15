# 🧠 Developer Council — Summary (2025-12-12)

## 1. Post-Quantum Accounts — Seed Entropy, BIP-39, and “48-byte” Requirement
- Main discussion: Falcon key generation expects a **48-byte seed**, while **BIP-39 24 words** yields **256 bits of entropy** (after checksum), creating a mismatch.
- Options considered for wallets:
  - Keep **24 words** (status quo / previously agreed “good enough” for now).
  - Move to a **custom 36-word** scheme (or **two 18-word** phrases) to reach the 48-byte input, acknowledging this becomes **non-standard/custom**.
- **Action:** Funk to follow up with Cosimo offline to clarify the recommended approach and feasibility of 24 words vs extended word counts.

## 2. Falcon Libraries — “Single Source of Truth” + JS/TS Implementations
- MG shared two JS/TS packages: a minimal Falcon wrapper + an Algorand-focused SDK layer (account creation / converting accounts to Falcon-protected).
- MG noted the packages are now **TypeScript** (converted after earlier feedback) and aim to stay aligned with the **Go CLI/reference implementation** (including libsodium-based entropy handling).
- Michael emphasized the need for **one trusted reference implementation** the community can rely on, with compliant ports in other languages.

## 3. LiquidAuth / Passkeys + WebRTC — Current State and Open Questions
- Michael shared an update on integrating **passkeys** into a post-quantum wallet prototype and started reviewing the LiquidAuth repo (WebRTC flow: dApp sends unsigned txn → wallet signs → returns signed txn).
- Key concerns raised:
  - **Session persistence** (one reason it wasn’t shipped as a full product).
  - **Scaling and operational behavior** (peer connections, connection lifetime, reconnection strategy).
- **Action:** Likely follow-up with Bruno / original contributors; Stéphane suggested reaching out to **Michael Ferr** and possibly others who previously worked on it.

## 4. ARC-90 — URI Scheme Consolidation (ARC-3 Fragment Exception)
- Stéphane shared a final update: ARC-90 adds a special compliance exception:
  - If using **ARC-3**, the URI fragment must remain exactly **`#arc3`** for compatibility.
  - Other multi-fragment combinations may exist, but ARC-3 stays strict.
- ARC-90 also replaces/deprecates several earlier URI-related ARCs (as noted in the meeting).
- **Outcome:** Stéphane intends to merge soon (target end of week / early next week); requested feedback via Slack.

## 5. TEAL Template Detail — `gtxn` vs `txn` for LogicSig Attachment
- Discussion on the PQ LogicSig template: using `gtxn 0` can be limiting if the signed txn isn’t always first in a group.
- Suggestion: use `txn` so the template references the attached transaction regardless of group position (better composability, e.g., DEX groups).
- **Outcome:** MG agreed to update the template accordingly.

## 6. 2026 Direction — Working Groups, Funding, and Ecosystem Sustainability
- Michael proposed forming community working groups (similar spirit to xGov-funded efforts) to improve sustainability and optics in 2026.
- Stéphane supported the concept and suggested using governance channels to incentivize broader ecosystem contributions (dev, sustainability, marketing, etc.).
- Cosimo clarified:
  - xGov is for public goods, not VC-style funding.
  - Business ideas should seek VC capital (though Algorand-specific VC participation is currently limited).
- **Outcome:** Broad agreement on exploring working groups, with recognition that funding structures and ecosystem capital are separate challenges.
