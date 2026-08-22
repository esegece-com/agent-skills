# TsgcWSWAMPCallErrorEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSWAMPCallErrorEvent(TsgcWSConnection Connection, string CallId, string ErrorURI, string ErrorDesc, string ErrorDetails);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `CallId` | `string` |
| `ErrorURI` | `string` |
| `ErrorDesc` | `string` |
| `ErrorDetails` | `string` |

