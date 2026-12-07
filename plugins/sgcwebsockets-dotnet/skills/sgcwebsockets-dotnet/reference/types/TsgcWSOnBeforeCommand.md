# TsgcWSOnBeforeCommand

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSOnBeforeCommand(TsgcWSConnection aConnection, TsgcWSHTTPRequestInfo ARequestInfo, TsgcWSHTTPResponseInfo AResponseInfo, ref TsgcHTTPCommandOptions aOptions);
```

| Parameter | Type |
| --- | --- |
| `aConnection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `ARequestInfo` | [TsgcWSHTTPRequestInfo](TsgcWSHTTPRequestInfo.md) |
| `AResponseInfo` | [TsgcWSHTTPResponseInfo](TsgcWSHTTPResponseInfo.md) |
| `aOptions` | [TsgcHTTPCommandOptions](TsgcHTTPCommandOptions.md) |

