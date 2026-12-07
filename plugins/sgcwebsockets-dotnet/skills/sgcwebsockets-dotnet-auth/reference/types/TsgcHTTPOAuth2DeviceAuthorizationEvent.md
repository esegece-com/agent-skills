# TsgcHTTPOAuth2DeviceAuthorizationEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPOAuth2DeviceAuthorizationEvent(object Sender, TsgcWSConnection aConnection, string ClientId, string Scope, ref bool Authorized);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aConnection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `ClientId` | `string` |
| `Scope` | `string` |
| `Authorized` | `bool` |

