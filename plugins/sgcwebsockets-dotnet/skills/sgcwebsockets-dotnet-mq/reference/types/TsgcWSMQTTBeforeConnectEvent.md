# TsgcWSMQTTBeforeConnectEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSMQTTBeforeConnectEvent(TsgcWSConnection Connection, bool CleanSession, string ClientIdentifier);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `CleanSession` | `bool` |
| `ClientIdentifier` | `string` |

