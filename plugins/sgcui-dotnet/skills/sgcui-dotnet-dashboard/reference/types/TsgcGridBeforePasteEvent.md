# TsgcGridBeforePasteEvent

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcGridBeforePasteEvent(object Sender, TsgcGridCellRange aRange, ref string aText, ref bool aAllow);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aRange` | [TsgcGridCellRange](TsgcGridCellRange.md) |
| `aText` | `string` |
| `aAllow` | `bool` |

