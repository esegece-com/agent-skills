# TsgcSTUNRequestSuccessEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcSTUNRequestSuccessEvent(object Sender, TsgcSocketConnection Socket, TsgcSTUN_Message Request, TsgcSTUN_Message Response, bool Accept);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `Socket` | [TsgcSocketConnection](TsgcSocketConnection.md) |
| `Request` | [TsgcSTUN_Message](TsgcSTUN_Message.md) |
| `Response` | [TsgcSTUN_Message](TsgcSTUN_Message.md) |
| `Accept` | `bool` |

