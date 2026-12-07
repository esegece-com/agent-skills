# TsgcWSMQTTUnSubscribeEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSMQTTUnSubscribeEvent(TsgcWSConnection Connection, int aPacketIdentifier, TsgcWSUNSUBACKS aCodes, TsgcWSMQTTUNSUBACKProperties UnsubscribeProperties);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aPacketIdentifier` | `int` |
| `aCodes` | [TsgcWSUNSUBACKS](TsgcWSUNSUBACKS.md) |
| `UnsubscribeProperties` | [TsgcWSMQTTUNSUBACKProperties](TsgcWSMQTTUNSUBACKProperties.md) |

