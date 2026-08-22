# TsgcSTUNResponseErrorEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcSTUNResponseErrorEvent(object Sender, TsgcSocketConnection Socket, TsgcSTUN_Message Message, TsgcSTUN_ResponseError Error);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `Socket` | [TsgcSocketConnection](TsgcSocketConnection.md) |
| `Message` | [TsgcSTUN_Message](TsgcSTUN_Message.md) |
| `Error` | [TsgcSTUN_ResponseError](TsgcSTUN_ResponseError.md) |

