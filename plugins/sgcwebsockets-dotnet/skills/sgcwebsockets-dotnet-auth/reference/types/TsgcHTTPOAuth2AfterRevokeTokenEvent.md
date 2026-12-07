# TsgcHTTPOAuth2AfterRevokeTokenEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPOAuth2AfterRevokeTokenEvent(object Sender, TsgcWSConnection aConnection, string Token, string TokenTypeHint, ref bool Revoked);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aConnection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `Token` | `string` |
| `TokenTypeHint` | `string` |
| `Revoked` | `bool` |

