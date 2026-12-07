# TsgcWSMQTTPubCompEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSMQTTPubCompEvent(TsgcWSConnection Connection, int aPacketIdentifier, int ReasonCode, string ReasonName, TsgcWSMQTTPUBCOMPProperties PubCompProperties);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aPacketIdentifier` | `int` |
| `ReasonCode` | `int` |
| `ReasonName` | `string` |
| `PubCompProperties` | [TsgcWSMQTTPUBCOMPProperties](TsgcWSMQTTPUBCOMPProperties.md) |

