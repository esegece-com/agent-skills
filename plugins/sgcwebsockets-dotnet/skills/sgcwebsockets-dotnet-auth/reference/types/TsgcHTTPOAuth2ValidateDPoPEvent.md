# TsgcHTTPOAuth2ValidateDPoPEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPOAuth2ValidateDPoPEvent(object Sender, TsgcWSConnection aConnection, string DPoPProof, string AccessToken, ref bool IsValid);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aConnection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `DPoPProof` | `string` |
| `AccessToken` | `string` |
| `IsValid` | `bool` |

