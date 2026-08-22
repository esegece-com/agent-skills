# TsgcTURNDataIndicationEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcTURNDataIndicationEvent(object Sender, TsgcSocketConnection Socket, TsgcSTUN_Message Message, TsgcTURN_ResponseDataIndication DataIndication);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `Socket` | [TsgcSocketConnection](TsgcSocketConnection.md) |
| `Message` | [TsgcSTUN_Message](TsgcSTUN_Message.md) |
| `DataIndication` | [TsgcTURN_ResponseDataIndication](TsgcTURN_ResponseDataIndication.md) |

