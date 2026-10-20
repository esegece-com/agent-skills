# TsgcPlannerSchedulerItemCreateEvent

namespace: esegece.sgcPlanner
assembly: esegece.sgcPlanner

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcPlannerSchedulerItemCreateEvent(object Sender, DateTime aStart, DateTime aFinish, string aResourceId, ref string aTitle, ref bool aAccept);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aStart` | `DateTime` |
| `aFinish` | `DateTime` |
| `aResourceId` | `string` |
| `aTitle` | `string` |
| `aAccept` | `bool` |

