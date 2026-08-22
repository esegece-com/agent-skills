# TsgcOnAuth2AfterAuthorizeCodeEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcOnAuth2AfterAuthorizeCodeEvent(TsgcHTTP_OAuth2_Client Sender, string Code, string State, string Scope, string RawParams, bool Handled);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `TsgcHTTP_OAuth2_Client` |
| `Code` | `string` |
| `State` | `string` |
| `Scope` | `string` |
| `RawParams` | `string` |
| `Handled` | `bool` |

