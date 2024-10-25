# Meeting Notes

## Discussions
- [ARC-78 URI scheme Key Reg](https://github.com/algorandfoundation/ARCs/blob/main/ARCs/arc-0078.md)
- [ARC-79 URI scheme with App NoOp calls](https://github.com/algorandfoundation/ARCs/pull/319)
- [ARC-71 Soul-bound ASA NFT](https://github.com/algorandfoundation/ARCs/pull/179)
- [ARC-65 AVM Run Time Errors](https://github.com/algorandfoundation/ARCs/pull/315)
- [ARC-62 ASA Circulating Supply](https://github.com/algorandfoundation/ARCs/blob/main/ARCs/arc-0062.md)

## Action:
- When working with an extension, we don't want to duplicate information that is part of the extended ARC.
- ARC-62 is finalized
- Fees for URI scheme might be defined based on the current chain fees and not based on a number.
- ARC-65 still needs some work to not avoid flooding the byte size of contracts
- An issue is raised to discuss the max size of applications (currently 8k) https://github.com/algorand/go-algorand/issues/6155#issue-2614560438