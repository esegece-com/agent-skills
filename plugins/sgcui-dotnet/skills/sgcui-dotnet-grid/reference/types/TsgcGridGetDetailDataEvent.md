# TsgcGridGetDetailDataEvent

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcGridGetDetailDataEvent(object Sender, int aRow, string aMasterKey, TsgcGridData aData, ref bool aHandled);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aRow` | `int` |
| `aMasterKey` | `string` |
| `aData` | [TsgcGridData](TsgcGridData.md) |
| `aHandled` | `bool` |

