# TsgcTURNAllocateEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcTURNAllocateEvent(object Sender, TsgcSocketConnection Socket, TsgcSTUN_Message Message, TsgcTURN_ResponseAllocation Allocation);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `Socket` | [TsgcSocketConnection](TsgcSocketConnection.md) |
| `Message` | [TsgcSTUN_Message](TsgcSTUN_Message.md) |
| `Allocation` | [TsgcTURN_ResponseAllocation](TsgcTURN_ResponseAllocation.md) |

