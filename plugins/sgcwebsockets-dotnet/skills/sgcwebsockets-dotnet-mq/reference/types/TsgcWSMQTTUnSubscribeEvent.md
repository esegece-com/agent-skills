# TsgcWSMQTTUnSubscribeEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSMQTTUnSubscribeEvent(TsgcWSConnection Connection, int PacketIdentifier, TsgcWSUNSUBACKS Codes, TsgcWSMQTTUNSUBACKProperties UnsubscribeProperties);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `PacketIdentifier` | `int` |
| `Codes` | [TsgcWSUNSUBACKS](TsgcWSUNSUBACKS.md) |
| `UnsubscribeProperties` | [TsgcWSMQTTUNSUBACKProperties](TsgcWSMQTTUNSUBACKProperties.md) |

