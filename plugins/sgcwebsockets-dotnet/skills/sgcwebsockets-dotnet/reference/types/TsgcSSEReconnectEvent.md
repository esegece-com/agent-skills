# TsgcSSEReconnectEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcSSEReconnectEvent(object Sender, int aAttempt, ref int aDelay, ref bool aCancel);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aAttempt` | `int` |
| `aDelay` | `int` |
| `aCancel` | `bool` |

