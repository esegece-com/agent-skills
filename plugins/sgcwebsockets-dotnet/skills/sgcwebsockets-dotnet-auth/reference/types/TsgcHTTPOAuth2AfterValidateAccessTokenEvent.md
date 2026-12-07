# TsgcHTTPOAuth2AfterValidateAccessTokenEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPOAuth2AfterValidateAccessTokenEvent(object Sender, TsgcWSConnection aConnection, TsgcHTTPOAuth2Request OAuth2, ref bool IsValid);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aConnection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `OAuth2` | [TsgcHTTPOAuth2Request](TsgcHTTPOAuth2Request.md) |
| `IsValid` | `bool` |

