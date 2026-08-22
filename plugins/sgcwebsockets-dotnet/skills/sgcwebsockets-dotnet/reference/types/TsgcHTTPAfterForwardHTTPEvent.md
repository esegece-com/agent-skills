# TsgcHTTPAfterForwardHTTPEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcHTTPAfterForwardHTTPEvent(TsgcWSConnection Connection, TsgcWSHTTPRequestInfo aRequestInfo, TsgcWSHTTPResponseInfo aResponseInfo, string Exception);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aRequestInfo` | [TsgcWSHTTPRequestInfo](TsgcWSHTTPRequestInfo.md) |
| `aResponseInfo` | [TsgcWSHTTPResponseInfo](TsgcWSHTTPResponseInfo&.md) |
| `Exception` | `string` |

