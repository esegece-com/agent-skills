# TsgcWSSTOMPPingEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSSTOMPPingEvent(TsgcWSConnection Connection, int PingMode, double LastIncoming, double LastOutgoing);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `PingMode` | `int` |
| `LastIncoming` | `double` |
| `LastOutgoing` | `double` |

