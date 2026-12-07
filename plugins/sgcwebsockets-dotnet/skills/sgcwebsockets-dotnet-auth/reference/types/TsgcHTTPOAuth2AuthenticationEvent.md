# TsgcHTTPOAuth2AuthenticationEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPOAuth2AuthenticationEvent(TsgcWSConnection aConnection, TsgcHTTPOAuth2Request OAuth2, string aUser, string aPassword, ref bool Authenticated);
```

| Parameter | Type |
| --- | --- |
| `aConnection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `OAuth2` | [TsgcHTTPOAuth2Request](TsgcHTTPOAuth2Request.md) |
| `aUser` | `string` |
| `aPassword` | `string` |
| `Authenticated` | `bool` |

