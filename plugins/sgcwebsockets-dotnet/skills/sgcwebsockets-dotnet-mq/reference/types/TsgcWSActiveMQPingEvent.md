# TsgcWSActiveMQPingEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSActiveMQPingEvent(TsgcWSConnection Connection, TsgcSTOMPPingMode aPingMode, DateTime aLastIncoming, DateTime aLastOutgoing);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aPingMode` | [TsgcSTOMPPingMode](TsgcSTOMPPingMode.md) |
| `aLastIncoming` | `DateTime` |
| `aLastOutgoing` | `DateTime` |

