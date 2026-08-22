# TsgcWSMQTTPubRecEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSMQTTPubRecEvent(TsgcWSConnection Connection, int PacketIdentifier, int ReasonCode, string ReasonName, TsgcWSMQTTPUBRECProperties PubRecProperties);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `PacketIdentifier` | `int` |
| `ReasonCode` | `int` |
| `ReasonName` | `string` |
| `PubRecProperties` | [TsgcWSMQTTPUBRECProperties](TsgcWSMQTTPUBRECProperties.md) |

