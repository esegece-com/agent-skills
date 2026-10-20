# TsgcPDFLoadProgressEvent

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcPDFLoadProgressEvent(object Sender, TsgcPDFLoadStage AStage, int APosition, int ATotal, ref bool ACancel);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `AStage` | [TsgcPDFLoadStage](TsgcPDFLoadStage.md) |
| `APosition` | `int` |
| `ATotal` | `int` |
| `ACancel` | `bool` |

