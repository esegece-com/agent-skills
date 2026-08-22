# TsgcHTTPOAuth2ValidateDPoPEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPOAuth2ValidateDPoPEvent(TsgcHTTP_OAuth2_Server Sender, TsgcWSConnection Connection, string DPoPProof, string AccessToken, bool IsValid);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `TsgcHTTP_OAuth2_Server` |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `DPoPProof` | `string` |
| `AccessToken` | `string` |
| `IsValid` | `bool` |

