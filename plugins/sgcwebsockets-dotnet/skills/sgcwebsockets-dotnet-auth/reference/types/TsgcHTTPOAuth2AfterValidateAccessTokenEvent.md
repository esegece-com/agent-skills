# TsgcHTTPOAuth2AfterValidateAccessTokenEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPOAuth2AfterValidateAccessTokenEvent(TsgcHTTP_OAuth2_Server Sender, TsgcWSConnection Connection, TsgcHTTPOAuth2Request OAuth2, bool IsValid);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `TsgcHTTP_OAuth2_Server` |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `OAuth2` | [TsgcHTTPOAuth2Request](TsgcHTTPOAuth2Request.md) |
| `IsValid` | `bool` |

