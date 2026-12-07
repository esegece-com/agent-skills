# TsgcWSMQTTBeforeConnectEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSMQTTBeforeConnectEvent(TsgcWSConnection Connection, ref bool aCleanSession, ref string aClientIdentifier);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aCleanSession` | `bool` |
| `aClientIdentifier` | `string` |

