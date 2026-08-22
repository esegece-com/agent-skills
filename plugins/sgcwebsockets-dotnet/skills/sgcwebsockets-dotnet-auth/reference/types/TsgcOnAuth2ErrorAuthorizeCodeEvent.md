# TsgcOnAuth2ErrorAuthorizeCodeEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcOnAuth2ErrorAuthorizeCodeEvent(TsgcHTTP_OAuth2_Client Sender, string Error, string Error_Description, string Error_URI, string State, string RawParams);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `TsgcHTTP_OAuth2_Client` |
| `Error` | `string` |
| `Error_Description` | `string` |
| `Error_URI` | `string` |
| `State` | `string` |
| `RawParams` | `string` |

