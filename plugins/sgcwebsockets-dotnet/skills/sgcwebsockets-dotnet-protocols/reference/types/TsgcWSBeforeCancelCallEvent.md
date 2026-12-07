# TsgcWSBeforeCancelCallEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSBeforeCancelCallEvent(TsgcWSConnection Connection, string CallId, ref bool Cancel);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `CallId` | `string` |
| `Cancel` | `bool` |

