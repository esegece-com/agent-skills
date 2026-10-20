# TsgcPlannerKanbanCardMovingEvent

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcPlannerKanbanCardMovingEvent(object Sender, TsgcPlannerItem aItem, string aToStatus, string aToLane, ref bool aAccept);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aItem` | [TsgcPlannerItem](TsgcPlannerItem.md) |
| `aToStatus` | `string` |
| `aToLane` | `string` |
| `aAccept` | `bool` |

