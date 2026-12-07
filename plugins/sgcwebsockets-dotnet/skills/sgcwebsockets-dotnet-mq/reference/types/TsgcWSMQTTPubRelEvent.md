# TsgcWSMQTTPubRelEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSMQTTPubRelEvent(TsgcWSConnection Connection, int aPacketIdentifier, int ReasonCode, string ReasonName, TsgcWSMQTTPUBRELProperties PubRelProperties);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aPacketIdentifier` | `int` |
| `ReasonCode` | `int` |
| `ReasonName` | `string` |
| `PubRelProperties` | [TsgcWSMQTTPUBRELProperties](TsgcWSMQTTPUBRELProperties.md) |

