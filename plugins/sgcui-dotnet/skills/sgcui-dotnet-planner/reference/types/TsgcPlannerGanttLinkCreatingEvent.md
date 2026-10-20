# TsgcPlannerGanttLinkCreatingEvent

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcPlannerGanttLinkCreatingEvent(object Sender, TsgcPlannerItem aFrom, TsgcPlannerItem aTo, ref TsgcPlannerDependencyKind aKind, ref bool aAccept);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aFrom` | [TsgcPlannerItem](TsgcPlannerItem.md) |
| `aTo` | [TsgcPlannerItem](TsgcPlannerItem.md) |
| `aKind` | [TsgcPlannerDependencyKind](TsgcPlannerDependencyKind.md) |
| `aAccept` | `bool` |

