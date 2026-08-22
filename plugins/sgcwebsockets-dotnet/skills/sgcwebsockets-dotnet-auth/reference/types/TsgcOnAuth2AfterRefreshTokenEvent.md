# TsgcOnAuth2AfterRefreshTokenEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcOnAuth2AfterRefreshTokenEvent(TsgcHTTP_OAuth2_Client Sender, string Access_Token, string Token_Type, string Expires_In, string Refresh_Token, string Scope, string RawParams, bool Handled);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `TsgcHTTP_OAuth2_Client` |
| `Access_Token` | `string` |
| `Token_Type` | `string` |
| `Expires_In` | `string` |
| `Refresh_Token` | `string` |
| `Scope` | `string` |
| `RawParams` | `string` |
| `Handled` | `bool` |

