# TsgcHTTPOAuth2AfterIntrospectTokenEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPOAuth2AfterIntrospectTokenEvent(object Sender, TsgcWSConnection aConnection, TsgcHTTPOAuth2Request OAuth2, string Token, ref bool IsActive);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aConnection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `OAuth2` | [TsgcHTTPOAuth2Request](TsgcHTTPOAuth2Request.md) |
| `Token` | `string` |
| `IsActive` | `bool` |

