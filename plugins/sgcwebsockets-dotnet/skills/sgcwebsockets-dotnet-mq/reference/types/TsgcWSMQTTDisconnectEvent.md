# TsgcWSMQTTDisconnectEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSMQTTDisconnectEvent(TsgcWSConnection Connection, int ReasonCode, string ReasonName, TsgcWSMQTTDISCONNECTProperties DisconnectProperties);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `ReasonCode` | `int` |
| `ReasonName` | `string` |
| `DisconnectProperties` | [TsgcWSMQTTDISCONNECTProperties](TsgcWSMQTTDISCONNECTProperties.md) |

