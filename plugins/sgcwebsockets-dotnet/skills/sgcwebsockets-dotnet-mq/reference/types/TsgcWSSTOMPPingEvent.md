# TsgcWSSTOMPPingEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSSTOMPPingEvent(TsgcWSConnection Connection, TsgcSTOMPPingMode aPing, DateTime aLastIncoming, DateTime aLastOutgoing);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aPing` | [TsgcSTOMPPingMode](TsgcSTOMPPingMode.md) |
| `aLastIncoming` | `DateTime` |
| `aLastOutgoing` | `DateTime` |

