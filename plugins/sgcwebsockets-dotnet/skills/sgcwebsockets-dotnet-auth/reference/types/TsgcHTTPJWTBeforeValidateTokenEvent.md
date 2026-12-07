# TsgcHTTPJWTBeforeValidateTokenEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPJWTBeforeValidateTokenEvent(object Sender, TsgcWSConnection aConnection, string aToken, ref bool Cancel);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aConnection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aToken` | `string` |
| `Cancel` | `bool` |

