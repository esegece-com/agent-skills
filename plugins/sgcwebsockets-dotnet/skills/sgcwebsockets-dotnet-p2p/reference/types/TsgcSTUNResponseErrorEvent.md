# TsgcSTUNResponseErrorEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcSTUNResponseErrorEvent(object Sender, TsgcUDPSocket aSocket, TsgcSTUN_Message aMessage, TsgcSTUN_ResponseError aError);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aSocket` | [TsgcUDPSocket](TsgcUDPSocket.md) |
| `aMessage` | [TsgcSTUN_Message](TsgcSTUN_Message.md) |
| `aError` | [TsgcSTUN_ResponseError](TsgcSTUN_ResponseError.md) |

