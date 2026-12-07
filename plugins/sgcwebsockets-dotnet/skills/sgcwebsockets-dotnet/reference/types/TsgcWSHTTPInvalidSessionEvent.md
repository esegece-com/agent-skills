# TsgcWSHTTPInvalidSessionEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSHTTPInvalidSessionEvent(TsgcWSConnection Connection, TsgcWSHTTPRequestInfo ARequestInfo, TsgcWSHTTPResponseInfo AResponseInfo, ref bool ContinueProcessing, string InvalidSessionID);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `ARequestInfo` | [TsgcWSHTTPRequestInfo](TsgcWSHTTPRequestInfo.md) |
| `AResponseInfo` | [TsgcWSHTTPResponseInfo](TsgcWSHTTPResponseInfo.md) |
| `ContinueProcessing` | `bool` |
| `InvalidSessionID` | `string` |

