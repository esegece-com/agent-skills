# TsgcTURNBeforeAllocateEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcTURNBeforeAllocateEvent(object Sender, TsgcSocketConnection Socket, string IP, int Port, bool Reject);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `Socket` | [TsgcSocketConnection](TsgcSocketConnection.md) |
| `IP` | `string` |
| `Port` | `int` |
| `Reject` | `bool` |

