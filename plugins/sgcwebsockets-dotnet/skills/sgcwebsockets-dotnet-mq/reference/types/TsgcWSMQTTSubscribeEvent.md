# TsgcWSMQTTSubscribeEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSMQTTSubscribeEvent(TsgcWSConnection Connection, int aPacketIdentifier, TsgcWSSUBACKS aCodes, TsgcWSMQTTSUBACKProperties SubscribeProperties);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aPacketIdentifier` | `int` |
| `aCodes` | [TsgcWSSUBACKS](TsgcWSSUBACKS.md) |
| `SubscribeProperties` | [TsgcWSMQTTSUBACKProperties](TsgcWSMQTTSUBACKProperties.md) |

