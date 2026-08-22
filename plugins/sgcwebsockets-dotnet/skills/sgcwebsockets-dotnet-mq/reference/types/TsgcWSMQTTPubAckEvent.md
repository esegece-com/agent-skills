# TsgcWSMQTTPubAckEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSMQTTPubAckEvent(TsgcWSConnection Connection, int PacketIdentifier, int ReasonCode, string ReasonName, TsgcWSMQTTPUBACKProperties PubAckProperties);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `PacketIdentifier` | `int` |
| `ReasonCode` | `int` |
| `ReasonName` | `string` |
| `PubAckProperties` | [TsgcWSMQTTPUBACKProperties](TsgcWSMQTTPUBACKProperties.md) |

