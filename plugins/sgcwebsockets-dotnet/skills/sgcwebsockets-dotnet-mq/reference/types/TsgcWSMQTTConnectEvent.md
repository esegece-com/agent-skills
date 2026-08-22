# TsgcWSMQTTConnectEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSMQTTConnectEvent(TsgcWSConnection Connection, bool Session, int ReasonCode, string ReasonName, TsgcWSMQTTCONNACKProperties ConnectProperties);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `Session` | `bool` |
| `ReasonCode` | `int` |
| `ReasonName` | `string` |
| `ConnectProperties` | [TsgcWSMQTTCONNACKProperties](TsgcWSMQTTCONNACKProperties.md) |

