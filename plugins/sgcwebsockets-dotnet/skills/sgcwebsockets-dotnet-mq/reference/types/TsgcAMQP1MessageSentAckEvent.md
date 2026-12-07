# TsgcAMQP1MessageSentAckEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcAMQP1MessageSentAckEvent(object Sender, TsgcAMQP1Session aSession, TsgcAMQP1SenderLink aLink, string aMessageId, TsgcAMQP1FrameDeliveryStates aDeliveryState, TsgcAMQP1FrameDisposition aDisposition);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aSession` | [TsgcAMQP1Session](TsgcAMQP1Session.md) |
| `aLink` | [TsgcAMQP1SenderLink](TsgcAMQP1SenderLink.md) |
| `aMessageId` | `string` |
| `aDeliveryState` | [TsgcAMQP1FrameDeliveryStates](TsgcAMQP1FrameDeliveryStates.md) |
| `aDisposition` | [TsgcAMQP1FrameDisposition](TsgcAMQP1FrameDisposition.md) |

