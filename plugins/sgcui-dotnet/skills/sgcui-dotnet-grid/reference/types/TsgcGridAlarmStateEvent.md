# TsgcGridAlarmStateEvent

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcGridAlarmStateEvent(object Sender, TsgcGridAlarm aAlarm, TsgcGridAlarmState aOldState, TsgcGridAlarmState aNewState);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aAlarm` | [TsgcGridAlarm](TsgcGridAlarm.md) |
| `aOldState` | [TsgcGridAlarmState](TsgcGridAlarmState.md) |
| `aNewState` | [TsgcGridAlarmState](TsgcGridAlarmState.md) |

