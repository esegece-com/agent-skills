# TsgcPivotBeforeFieldMoveEvent

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcPivotBeforeFieldMoveEvent(object Sender, string aFieldName, TsgcPivotArea aFrom, TsgcPivotArea aTo, ref bool aAllow);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aFieldName` | `string` |
| `aFrom` | [TsgcPivotArea](TsgcPivotArea.md) |
| `aTo` | [TsgcPivotArea](TsgcPivotArea.md) |
| `aAllow` | `bool` |

