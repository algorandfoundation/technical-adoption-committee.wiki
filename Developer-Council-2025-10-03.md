# Notes for This Meeting

## ASA Metadata Registry [ARC-89 PR](https://github.com/algorandfoundation/ARCs/pull/356/files)

ARC-89 proposes a singleton on-chain metadata registry that allows ASA creators to store and retrieve metadata directly on Algorand, via a single AlgoD API call, without relying on the indexer or IPFS.

*Key Concepts: *
- Based on ARC-82 (URI scheme) to reference on-chain entities.
- Each ASA has a dedicated box within a singleton registry app.

1. Data Encoding Format
Consensus: JSON remains recommended but not enforced.

2. Network Identification
Idea: Add genesis hash to the URI scheme to ensure domain separation between networks.

3. On-Chain Getter Debate
Outcome: no final agreement due to the AVM limitation; to be discussed later.

4. Scope
- Relies on ARC-3/ARC-16 (reuses its JSON schema)
- Replaces ARC-69 (deprecated metadata storage on txn note)
- Complements ARC-62 (circulating supply)
- Should be user over ARC-19 for small off-chain metadata.

*Agreements: *
- [x] ARC-89 will deprecate ARC-69.
- [x] JSON (ARC-3 schema) is recommended, not required.
- [x] Immutability handled via bitmask header, independent of ASA manager privileges.

*To-be-resolved: *
- Future of the on-chain getter method
- Treatment of the 1 KB return limit
- Network identification approach (genesis hash)

## [Arbitrary data signing ARC-60 Update](https://github.com/algorandfoundation/ARCs/pull/357) 

*Key Points: *
The current ARC-60 implementation prevented adding new scopes due to strict field requirements.


*M G’s proposal:*
- Fixes this shortcoming so that new scopes can be introduced.
- Adds two new standard scopes:
1. OAuth (OAUTH)
2. JWT (JSON Web Token)
- Ensures both comply with existing ARC-60 logic.

These are backward-compatible changes, but they require ledger firmware support to validate the new scopes.

Cons: This could delay deployment, as ledger updates take time.
Pros: It is necessary to align Algorand with mainstream authentication systems.
