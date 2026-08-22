# TsgcTURNICMPIndicationEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcTURNICMPIndicationEvent(object Sender, TsgcSocketConnection Socket, TsgcSTUN_Message Message, TsgcTURN_ResponseICMPIndication ICMPIndication);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `Socket` | [TsgcSocketConnection](TsgcSocketConnection.md) |
| `Message` | [TsgcSTUN_Message](TsgcSTUN_Message.md) |
| `ICMPIndication` | [TsgcTURN_ResponseICMPIndication](TsgcTURN_ResponseICMPIndication.md) |

