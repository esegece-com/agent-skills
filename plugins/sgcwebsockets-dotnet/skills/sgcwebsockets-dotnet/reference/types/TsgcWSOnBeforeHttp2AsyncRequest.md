# TsgcWSOnBeforeHttp2AsyncRequest

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSOnBeforeHttp2AsyncRequest(object Sender, TsgcWSConnection Connection, TsgcWSHTTPRequestInfo ARequestInfo, ref bool Async);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `ARequestInfo` | [TsgcWSHTTPRequestInfo](TsgcWSHTTPRequestInfo.md) |
| `Async` | `bool` |

