# TsgcHTTPOAuth2AfterIntrospectTokenEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPOAuth2AfterIntrospectTokenEvent(TsgcHTTP_OAuth2_Server Sender, TsgcWSConnection Connection, TsgcHTTPOAuth2Request OAuth2, string Token, bool IsActive);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `TsgcHTTP_OAuth2_Server` |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `OAuth2` | [TsgcHTTPOAuth2Request](TsgcHTTPOAuth2Request.md) |
| `Token` | `string` |
| `IsActive` | `bool` |

