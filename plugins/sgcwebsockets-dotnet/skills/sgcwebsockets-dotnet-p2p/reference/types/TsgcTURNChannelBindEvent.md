# TsgcTURNChannelBindEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcTURNChannelBindEvent(object Sender, TsgcSocketConnection Socket, TsgcSTUN_Message Message, TsgcTURN_ResponseChannelBind ChannelBind);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `Socket` | [TsgcSocketConnection](TsgcSocketConnection.md) |
| `Message` | [TsgcSTUN_Message](TsgcSTUN_Message.md) |
| `ChannelBind` | [TsgcTURN_ResponseChannelBind](TsgcTURN_ResponseChannelBind.md) |

