# Meeting Notes

## Discussions
- [ARC-78 URI scheme Key Reg] (https://github.com/algorandfoundation/ARCs/blob/main/ARCs/arc-0078.md)
- [ARC-79 URI scheme with App NoOp calls](https://github.com/algorandfoundation/ARCs/pull/319)
- [ARC-71 Soul-bound ASA NFT](https://github.com/algorandfoundation/ARCs/pull/179)
- [ARC-65 AVM Run Time Errors](https://github.com/algorandfoundation/ARCs/pull/315)
- [ARC-62 ASA Circulating Supply](https://github.com/algorandfoundation/ARCs/blob/main/ARCs/arc-0062.md)

## Suggestion: 

Remove this part  from ARC-26's Extensions (78 & 79)
```
algorandurn     = "algorand://" algorandaddress [ "?" algorandparams ]
algorandaddress = *base32
algorandparams  = algorandparam [ "&" algorandparams ]
algorandparam   = [ amountparam / labelparam / noteparam / assetparam / otherparam ]
amountparam     = "amount=" *digit
labelparam      = "label=" *qchar
assetparam      = "asset=" *digit
noteparam       = (xnote | note)
xnote           = "xnote=" *qchar
note            = "note=" *qchar
otherparam      = char *qchar [ "=" *qchar ]
```
