# TsgcHTTPJWTBeforeValidateSignatureEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPJWTBeforeValidateSignatureEvent(object Sender, TsgcWSConnection aConnection, string aHeader, string aPayload, ref string Secret);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aConnection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aHeader` | `string` |
| `aPayload` | `string` |
| `Secret` | `string` |

