# TsgcHTTPOAuth2BeforeRequestEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPOAuth2BeforeRequestEvent(TsgcHTTP_OAuth2_Server Sender, TsgcWSConnection Connection, string Headers, bool Cancel);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `TsgcHTTP_OAuth2_Server` |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `Headers` | `string` |
| `Cancel` | `bool` |

