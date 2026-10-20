# TsgcPlannerSmartPasteEvent

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcPlannerSmartPasteEvent(object Sender, TsgcPlannerItem aItem, IDictionary<string, string> aValues, ref bool aAccept);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aItem` | [TsgcPlannerItem](TsgcPlannerItem.md) |
| `aValues` | `IDictionary<string, string>` |
| `aAccept` | `bool` |

