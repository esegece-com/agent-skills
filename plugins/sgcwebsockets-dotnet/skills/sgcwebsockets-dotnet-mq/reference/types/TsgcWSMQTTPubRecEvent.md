# TsgcWSMQTTPubRecEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSMQTTPubRecEvent(TsgcWSConnection Connection, int aPacketIdentifier, int ReasonCode, string ReasonName, TsgcWSMQTTPUBRECProperties PubRecProperties);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aPacketIdentifier` | `int` |
| `ReasonCode` | `int` |
| `ReasonName` | `string` |
| `PubRecProperties` | [TsgcWSMQTTPUBRECProperties](TsgcWSMQTTPUBRECProperties.md) |

