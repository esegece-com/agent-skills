# TsgcHTTPJWTBeforeValidateSignatureEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPJWTBeforeValidateSignatureEvent(TsgcHTTP_JWT_Server Sender, TsgcWSConnection Connection, string Header, string Payload, string Secret);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `TsgcHTTP_JWT_Server` |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `Header` | `string` |
| `Payload` | `string` |
| `Secret` | `string` |

