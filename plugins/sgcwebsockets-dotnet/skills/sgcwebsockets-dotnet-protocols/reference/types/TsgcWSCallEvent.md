# TsgcWSCallEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSCallEvent(TsgcWSConnection Connection, string CallId, string ProcUri, string Arguments);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `CallId` | `string` |
| `ProcUri` | `string` |
| `Arguments` | `string` |

