# TsgcHTTPJWTAfterValidateTokenEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPJWTAfterValidateTokenEvent(TsgcHTTP_JWT_Server Sender, TsgcWSConnection Connection, string Token, string Header, string Payload, string Error, bool Valid);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `TsgcHTTP_JWT_Server` |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `Token` | `string` |
| `Header` | `string` |
| `Payload` | `string` |
| `Error` | `string` |
| `Valid` | `bool` |

