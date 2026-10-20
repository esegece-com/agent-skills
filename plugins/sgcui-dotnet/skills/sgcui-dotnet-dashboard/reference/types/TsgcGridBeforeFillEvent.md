# TsgcGridBeforeFillEvent

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcGridBeforeFillEvent(object Sender, TsgcGridCellRange aSource, TsgcGridCellRange aTarget, ref bool aAllow);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aSource` | [TsgcGridCellRange](TsgcGridCellRange.md) |
| `aTarget` | [TsgcGridCellRange](TsgcGridCellRange.md) |
| `aAllow` | `bool` |

