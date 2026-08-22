# TsgcHTTPOAuth2AfterRevokeTokenEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPOAuth2AfterRevokeTokenEvent(TsgcHTTP_OAuth2_Server Sender, TsgcWSConnection Connection, string Token, string TokenTypeHint, bool Revoked);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `TsgcHTTP_OAuth2_Server` |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `Token` | `string` |
| `TokenTypeHint` | `string` |
| `Revoked` | `bool` |

