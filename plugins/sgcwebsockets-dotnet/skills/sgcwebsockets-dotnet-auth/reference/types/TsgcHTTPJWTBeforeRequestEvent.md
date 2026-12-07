# TsgcHTTPJWTBeforeRequestEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPJWTBeforeRequestEvent(object Sender, TsgcWSConnection aConnection, List<string> aHeaders, ref bool Cancel);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aConnection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aHeaders` | `List<string>` |
| `Cancel` | `bool` |

