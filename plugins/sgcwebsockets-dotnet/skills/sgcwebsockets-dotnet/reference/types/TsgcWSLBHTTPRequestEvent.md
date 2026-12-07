# TsgcWSLBHTTPRequestEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSLBHTTPRequestEvent(object Sender, TsgcWSConnection Connection, TsgcWSHTTPRequestInfo ARequestInfo, TsgcWSServerForwardHTTP aForward);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `ARequestInfo` | [TsgcWSHTTPRequestInfo](TsgcWSHTTPRequestInfo.md) |
| `aForward` | [TsgcWSServerForwardHTTP](TsgcWSServerForwardHTTP.md) |

