# TsgcHTTPOAuth2DeviceCodeVerificationEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPOAuth2DeviceCodeVerificationEvent(TsgcHTTP_OAuth2_Server Sender, TsgcWSConnection Connection, string UserCode, bool Authenticated);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `TsgcHTTP_OAuth2_Server` |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `UserCode` | `string` |
| `Authenticated` | `bool` |

