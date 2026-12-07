# TsgcHTTP2ClientResponseFragmentEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTP2ClientResponseFragmentEvent(object Sender, TsgcHTTP2ConnectionClient Connection, TsgcHTTP2Request Request, byte[] Bytes);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `Connection` | [TsgcHTTP2ConnectionClient](TsgcHTTP2ConnectionClient.md) |
| `Request` | [TsgcHTTP2Request](TsgcHTTP2Request.md) |
| `Bytes` | `byte[]` |

