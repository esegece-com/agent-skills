# TsgcPlannerCalDAVConflictEvent

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcPlannerCalDAVConflictEvent(object Sender, TsgcPlannerItem aItem, string aICalendar, ref TsgcPlannerCalDAVResolution aResolution);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aItem` | [TsgcPlannerItem](TsgcPlannerItem.md) |
| `aICalendar` | `string` |
| `aResolution` | [TsgcPlannerCalDAVResolution](TsgcPlannerCalDAVResolution.md) |

