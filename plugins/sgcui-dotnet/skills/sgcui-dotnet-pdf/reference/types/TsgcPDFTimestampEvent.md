# TsgcPDFTimestampEvent

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcPDFTimestampEvent(object Sender, byte[] ADigest, TsgcPDFSignatureHashAlgorithm AHashAlgorithm, ref byte[] AToken);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `ADigest` | `byte[]` |
| `AHashAlgorithm` | [TsgcPDFSignatureHashAlgorithm](TsgcPDFSignatureHashAlgorithm.md) |
| `AToken` | `byte[]` |

