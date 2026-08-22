# TsgcOnAuth2AfterIntrospectTokenEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcOnAuth2AfterIntrospectTokenEvent(TsgcHTTP_OAuth2_Client Sender, bool Active, string Scope, string ClientId, string Username, string TokenType, string RawResponse);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `TsgcHTTP_OAuth2_Client` |
| `Active` | `bool` |
| `Scope` | `string` |
| `ClientId` | `string` |
| `Username` | `string` |
| `TokenType` | `string` |
| `RawResponse` | `string` |

