# TsgcHTTPOAuth2BeforeRequestEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPOAuth2BeforeRequestEvent(object Sender, TsgcWSConnection aConnection, List<string> aHeaders, ref bool Cancel);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aConnection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aHeaders` | `List<string>` |
| `Cancel` | `bool` |

