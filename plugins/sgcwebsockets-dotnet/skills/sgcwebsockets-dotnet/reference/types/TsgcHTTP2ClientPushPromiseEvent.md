# TsgcHTTP2ClientPushPromiseEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTP2ClientPushPromiseEvent(object Sender, TsgcHTTP2ConnectionClient Connection, TsgcHTTP2_StreamResponse StreamResponse, ref bool Cancel);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `Connection` | [TsgcHTTP2ConnectionClient](TsgcHTTP2ConnectionClient.md) |
| `StreamResponse` | [TsgcHTTP2_StreamResponse](TsgcHTTP2_StreamResponse.md) |
| `Cancel` | `bool` |

