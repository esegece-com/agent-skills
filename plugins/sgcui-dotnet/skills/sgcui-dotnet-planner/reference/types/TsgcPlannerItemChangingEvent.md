# TsgcPlannerItemChangingEvent

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcPlannerItemChangingEvent(object Sender, TsgcPlannerItem aItem, TsgcPlannerItemFields aFields, ref bool aAccept);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aItem` | [TsgcPlannerItem](TsgcPlannerItem.md) |
| `aFields` | [TsgcPlannerItemFields](TsgcPlannerItemFields.md) |
| `aAccept` | `bool` |

