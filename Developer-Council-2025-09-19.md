# Developer Council — Recap (Sep 19, 2025 · 15:57 CEST)

## Consensus Upgrade — [Algorand 4.3.0](https://github.com/algorand/go-algorand/releases/tag/v4.3.0-stable)  

- **Post-quantum**:  
  - New `falcon_verify` opcode → Signature verification (usefull for post-quantum “accounts”).  
  - Block headers now include **SHA-512** hash (future VM use, PQ resiliency).  
  - Still not full PQ security: consensus/VRF remain vulnerable until future upgrades.  
  - Practical challenges: no secure hardware keygen for Falcon yet; large key sizes.  

- **AVM usability improvements**:  
  - **Access List**: unified array for all resources (accounts, assets, boxes, app-locals, holdings) → up to **32 references**.  
    - Cross-references (e.g., asset holdings) now explicit.  
  - **Foreign accounts**: Now up to **8** (from 4).  
  - **Boxes**:  
    - New apps can **create boxes at creation** (no 2-step cycle).  
    - Each box reference = **2 KB** (was 1 KB).  

- **Security & reliability**:  
  - Note: Ledger doesn’t yet support Access List/App Version fields → not enabled by default; blind signing might be required until vendor updates.

---

## Documentation — [DevPortal](https://github.com/algorandfoundation/devportal)  

- Migrating from **git submodules** to **Astro-GitHub-Loader** ([repo](https://github.com/larkiny/starlight-github-loader)):  
  - Fetches files directly from source repos (via GitHub API).  
  - Supports glob patterns, transformations, and caching (ETags).  
  - Cleaner imports, easier maintenance, and potential **docs versioning** via tags/commits.  
- Broken links now caught by **post-import validation**.  
- Deprecation of old ARCs site [https://arc.algorand.foundation/] in favor of [https://dev.algorand.co/arc-standards/]

---

## AlgoKit / [Puya Pre-Prerelease](https://github.com/algorandfoundation/puya/releases?page=1)  

- **Default AVM version = 11**.  
- **Support for AVM 13** added.  
- **Breaking changes**:  
  - **ARC-32 app spec output disabled** by default.  
  - Replaced by **ARC-56**, which is **ARC-4 compatible**.  
  - Long-term goal: fully deprecate ARC-32 (kept only for explorer/read-only use).  

---

## ARC-62 (Circulating Supply “getter”)  

- **Challenges**:  
  - Adoption friction due to discoverability, per-asset contract burden, reliance on IPFS/Indexer.  
  - Few tools directly support ARC-62 → low usage.  

- **Suggestions from council**:  
  - Provide a **registry** linking ASA → AppID for the getter.  
  - Offer **factory/one-click onboarding** so non-dev creators can easily mint or onboard existing ASAs.  
  - Add **explorer/indexer endpoints** surfacing declared getters.  

- **Follow-up Slack discussion (Sep 19–20)**:  
  - Proposal: **singleton ARC-62 App/registry** that:  
    - Mints ASAs with predefined non-circulating buckets (reserve, burned, locked, generic).  
    - Creates an easy ASA→AppID link exposing the `arc62_` getter.  
    - Onboards **existing ASAs** into the registry.  
  - Patrick: highlighted **Vestige’s Asset Manager** as an example registry UX; warned that IPFS/indexer reliance is a blocker (“backend should fetch via algod only”).  
  - Cosimo: agreed, suggested a **general ASA metadata provider singleton** (boxes + algod API, no indexer).  
  - Discussions around **ARC-82 URI scheme** (`algorand://app/12345?box=...`) as a potential standard to resolve ASA → metadata purely on-chain.  
  - Next step: Cosimo to **draft a document** for an ASA metadata registry (usable by ARC-62 and beyond).  

---

## Action Items / Follow-ups  

- **Consensus / AVM**:  
  - Gate new features until Ledger support confirmed.  
  - Update SDKs for **8-account limit** and **Access List**.  

- **AlgoKit**:  
  - Encourage ARC-56 adoption; restrict ARC-32 to legacy/explorer use.  

- **ARC-62**:  
  - Prototype **singleton registry** and onboarding flows.  
  - Draft proposal (Cosimo) for **ASA metadata provider** using boxes + algod.  
  - Explore **ARC-82 URI scheme** for on-chain discoverability.  
  - Ensure tooling and explorers can resolve ASA → getter.  

- **DevPortal**:  
  - Finish migration to Astro-GitHub-Loader.  
  - Enable **link validation**.  