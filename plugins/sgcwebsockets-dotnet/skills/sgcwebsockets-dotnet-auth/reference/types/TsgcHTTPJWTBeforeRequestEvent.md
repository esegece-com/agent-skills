# TsgcHTTPJWTBeforeRequestEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPJWTBeforeRequestEvent(TsgcHTTP_JWT_Server Sender, TsgcWSConnection Connection, string Headers, bool Cancel);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `TsgcHTTP_JWT_Server` |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `Headers` | `string` |
| `Cancel` | `bool` |

