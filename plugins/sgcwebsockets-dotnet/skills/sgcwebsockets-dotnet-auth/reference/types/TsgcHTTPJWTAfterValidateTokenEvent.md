# TsgcHTTPJWTAfterValidateTokenEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPJWTAfterValidateTokenEvent(object Sender, TsgcWSConnection aConnection, string aToken, string aHeader, string aPayload, string aError, ref bool Valid);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aConnection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aToken` | `string` |
| `aHeader` | `string` |
| `aPayload` | `string` |
| `aError` | `string` |
| `Valid` | `bool` |

