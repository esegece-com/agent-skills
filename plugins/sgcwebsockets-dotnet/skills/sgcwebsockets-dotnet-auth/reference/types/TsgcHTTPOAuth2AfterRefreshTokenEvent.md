# TsgcHTTPOAuth2AfterRefreshTokenEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPOAuth2AfterRefreshTokenEvent(object Sender, TsgcWSConnection aConnection, TsgcHTTPOAuth2Request OAuth2, TsgcHTTPOAuth2ProviderResponse aResponse);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aConnection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `OAuth2` | [TsgcHTTPOAuth2Request](TsgcHTTPOAuth2Request.md) |
| `aResponse` | [TsgcHTTPOAuth2ProviderResponse](TsgcHTTPOAuth2ProviderResponse.md) |

