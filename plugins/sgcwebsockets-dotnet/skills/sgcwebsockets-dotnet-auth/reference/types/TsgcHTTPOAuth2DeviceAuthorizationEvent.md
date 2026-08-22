# TsgcHTTPOAuth2DeviceAuthorizationEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPOAuth2DeviceAuthorizationEvent(TsgcHTTP_OAuth2_Server Sender, TsgcWSConnection Connection, string ClientId, string Scope, bool Authorized);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `TsgcHTTP_OAuth2_Server` |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `ClientId` | `string` |
| `Scope` | `string` |
| `Authorized` | `bool` |

