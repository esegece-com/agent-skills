# TsgcTURNMessageDiscardedEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcTURNMessageDiscardedEvent(object Sender, TsgcSocketConnection Socket, TsgcStunMessageMethod Method, TsgcSTUN_Message Message, string Reason);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `Socket` | [TsgcSocketConnection](TsgcSocketConnection.md) |
| `Method` | [TsgcStunMessageMethod](TsgcStunMessageMethod.md) |
| `Message` | [TsgcSTUN_Message](TsgcSTUN_Message.md) |
| `Reason` | `string` |

