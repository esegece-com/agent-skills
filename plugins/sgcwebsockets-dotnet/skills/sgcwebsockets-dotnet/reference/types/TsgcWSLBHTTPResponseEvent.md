# TsgcWSLBHTTPResponseEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSLBHTTPResponseEvent(object Sender, TsgcWSConnection Connection, TsgcWSHTTPRequestInfo ARequestInfo, TsgcWSHTTPResponseInfo AResponseInfo, Exception E);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `ARequestInfo` | [TsgcWSHTTPRequestInfo](TsgcWSHTTPRequestInfo.md) |
| `AResponseInfo` | [TsgcWSHTTPResponseInfo](TsgcWSHTTPResponseInfo.md) |
| `E` | `Exception` |

