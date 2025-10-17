Here’s the current agenda for our upcoming Algorand Developer Council meeting:

[ARC-89-PR](https://github.com/algorandfoundation/ARCs/pull/358) — ASA Metadata Registry Update 
[ARC-90-PR](https://github.com/algorandfoundation/ARCs/pull/358) — URI Scheme merge & network selection
[ARC-60-PR](https://github.com/algorandfoundation/ARCs/pull/357) — Wallet Arbitrary Signing API Update 
If we have time:

Suggestion to deprecate [ARC-4 Reference Type](https://dev.algorand.co/arc-standards/arc-0004/#reference-types) 
Considerations about a possible under-specification and improvements [ARC-65](https://github.com/algorandfoundation/ARCs/blob/main/ARCs/arc-0065.md)

could use the portion of the hash - part of the walletconnect spec
I can look up the spec - its part of 'id' for a cross-chain network identifier

https://github.com/ChainAgnostic/CAIPs/issues/54
at least use the Genesis ID then
which would be mainnet-v1.0 for eg
(Although if the mainnet version changed, would these things really be incompatible?  unlikely ?)


I prefer ID only, not hash, unless there is a strong security argument. It's nice for things to work on the local network when the hash isn't known in advance.