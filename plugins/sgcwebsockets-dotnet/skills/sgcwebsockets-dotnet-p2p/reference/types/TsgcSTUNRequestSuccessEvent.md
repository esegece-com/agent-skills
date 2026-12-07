# TsgcSTUNRequestSuccessEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcSTUNRequestSuccessEvent(object Sender, TsgcUDPSocket aSocket, TsgcSTUN_Message aRequest, TsgcSTUN_Message aResponse, ref bool Accept);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aSocket` | [TsgcUDPSocket](TsgcUDPSocket.md) |
| `aRequest` | [TsgcSTUN_Message](TsgcSTUN_Message.md) |
| `aResponse` | [TsgcSTUN_Message](TsgcSTUN_Message.md) |
| `Accept` | `bool` |

