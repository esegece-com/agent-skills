# TsgcHTTPOAuth2DeviceCodeVerificationEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPOAuth2DeviceCodeVerificationEvent(object Sender, TsgcWSConnection aConnection, string UserCode, ref bool Authenticated);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aConnection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `UserCode` | `string` |
| `Authenticated` | `bool` |

