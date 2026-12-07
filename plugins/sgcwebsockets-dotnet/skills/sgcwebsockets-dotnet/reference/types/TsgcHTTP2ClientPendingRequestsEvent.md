# TsgcHTTP2ClientPendingRequestsEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTP2ClientPendingRequestsEvent(object Sender, TsgcHTTP2ConnectionClient Connection, ref bool aReconnect, ref bool aClear);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `Connection` | [TsgcHTTP2ConnectionClient](TsgcHTTP2ConnectionClient.md) |
| `aReconnect` | `bool` |
| `aClear` | `bool` |

