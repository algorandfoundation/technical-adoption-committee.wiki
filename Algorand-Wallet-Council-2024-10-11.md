# Meeting Notes

## Actions & Discussions

### [ARC-58: Plug-in Based Abstraction](https://github.com/algorandfoundation/ARCs/pull/269)
To proceed with merging this ARC, the following items are required:
- A reference implementation.
- A clearer understanding of the dApps' wallet responsibilities.

### URI Scheme Extension
- [ABI Calls](https://github.com/algorandfoundation/ARCs/pull/310)
- [Key Registration](https://github.com/algorandfoundation/ARCs/pull/314)
> Both ARCs have not received any objections or complaints.

### ARC Extensions
Regarding ARC extensions, we plan to adopt an approach similar to [RFC 2223](https://www.rfc-editor.org/rfc/rfc2223#section-12) by linking ARCs together using the following terms:
- **superseded-by** (only if Status is Deprecated): `To be used to refer to the newer ARC(s) that replace the older ARC.`
- **deprecates**: `To be used to refer to an earlier ARC that is replaced by this ARC.`
- **extended-by**: `To be used to refer to the newer ARC(s) that add functionality to the existing, still active ARC.`
- **extends**: `To be used as a reference from a new ARC that cannot be used independently.`

## Additional Ideas
Consider adding a warning within the wallet’s UI under the Security Section of an ARC (e.g., Rekey, LogicSig) if necessary.