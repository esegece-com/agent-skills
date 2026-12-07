# TsgcHTTP3RequestEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTP3RequestEvent(object Sender, TsgcQUICServerConnection aConnection, TsgcHTTP3Request aRequest, TsgcHTTP3Response aResponse);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aConnection` | [TsgcQUICServerConnection](TsgcQUICServerConnection.md) |
| `aRequest` | [TsgcHTTP3Request](TsgcHTTP3Request.md) |
| `aResponse` | [TsgcHTTP3Response](TsgcHTTP3Response.md) |

