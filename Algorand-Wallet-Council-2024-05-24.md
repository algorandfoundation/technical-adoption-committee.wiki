# Meeting Notes

## Agenda
- ARC-60 Wallet Structured Data Signing API https://github.com/algorandfoundation/ARCs/pull/284

## Discussion
### ARC-60
Updates on the development of a test suite against ARC-60. https://github.com/deanstef/ARCs/pull/8
Importance of defining schemas and scopes for signing operations. https://github.com/deanstef/ARCs/pull/9
Discussion on the necessity of having a clear framework for signing structured data.

Scope and Use Cases:
- Need for ARC-60 to support signing various types of payloads, such as FIDO and passkeys.
- Agreement on supporting "Challenge" and "MX Random" scopes as initial use cases.
- Debate on whether to include additional scopes like LogicSig and ARCS31 (equivalent to sign with Ethereum) based on concrete use cases.

Future Extensions and Community Input:

- Potential need for future extensions to include different sets of keys and account abstractions.
- Encouragement for the community to provide input on additional use cases and schemas that need support.

Compatibility and Adoption:
- Highlighting the need for a clear message to wallet providers about supporting ARCs.
- A compatibility matrix is important to ensure wallets implement the necessary standards for Algorand.
- Proposal to revamp the compatibility matrix to list wallets and provide a minimum standard for compliance clearly. (eg https://www.cardano-caniuse.io/)

Tasks To Do:
- Continue refining the test suite for ARC-60. @ehanoc
- Implement feedback from the meeting and work on simplifying the scope of ARCS60.
- Work on emphasizing the three main questions for schemas: parsing, validating, and serializing. @k13n

Community Members:
- Provide concrete use cases and input on necessary scopes and schemas.
- Add test cases and implementations for proposed use cases to the ARCS60 framework.

All Participants:
- Promote the adoption of ARC-60 within their respective applications and products.
- Engage with other wallet providers to ensure broad support and compliance with the new standards.

### ARC Process
Implementation and Testing:
- It is important to have concrete implementations and real-world use cases to validate the ARCS.
- Discussion on potential guardrails to ensure the security and simplicity of the signing process.
- Proposal to make the ARCS process strict by requiring concrete use cases and actual implementations before acceptance.

