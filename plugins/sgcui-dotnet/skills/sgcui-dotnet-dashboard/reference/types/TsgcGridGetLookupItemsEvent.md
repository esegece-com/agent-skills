# TsgcGridGetLookupItemsEvent

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcGridGetLookupItemsEvent(object Sender, int aRow, int aCol, string aFilter, IList<string> aItems, ref bool aFiltered);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aRow` | `int` |
| `aCol` | `int` |
| `aFilter` | `string` |
| `aItems` | `IList<string>` |
| `aFiltered` | `bool` |

