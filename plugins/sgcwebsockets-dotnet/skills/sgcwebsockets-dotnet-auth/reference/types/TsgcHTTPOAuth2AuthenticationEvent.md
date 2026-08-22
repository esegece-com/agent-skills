# TsgcHTTPOAuth2AuthenticationEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPOAuth2AuthenticationEvent(TsgcHTTP_OAuth2_Server Sender, TsgcWSConnection Connection, TsgcHTTPOAuth2Request OAuth2, string User, string Password, bool Authenticated);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `TsgcHTTP_OAuth2_Server` |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `OAuth2` | [TsgcHTTPOAuth2Request](TsgcHTTPOAuth2Request.md) |
| `User` | `string` |
| `Password` | `string` |
| `Authenticated` | `bool` |

