# TsgcHTTPJWTBeforeValidateTokenEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPJWTBeforeValidateTokenEvent(TsgcHTTP_JWT_Server Sender, TsgcWSConnection Connection, string Token, bool Cancel);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `TsgcHTTP_JWT_Server` |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `Token` | `string` |
| `Cancel` | `bool` |

