# TsgcWSMQTTSubscribeEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSMQTTSubscribeEvent(TsgcWSConnection Connection, int PacketIdentifier, TsgcWSSUBACKS Codes, TsgcWSMQTTSUBACKProperties SubscribeProperties);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `PacketIdentifier` | `int` |
| `Codes` | [TsgcWSSUBACKS](TsgcWSSUBACKS.md) |
| `SubscribeProperties` | [TsgcWSMQTTSUBACKProperties](TsgcWSMQTTSUBACKProperties.md) |

