# TsgcAMQP1MessagenEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcAMQP1MessagenEvent(object Sender, TsgcAMQP1Session aSession, TsgcAMQP1ReceiverLink aLink, TsgcAMQP1Message aMessage, ref TsgcAMQP1MessageDeliveryState DeliveryState);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aSession` | [TsgcAMQP1Session](TsgcAMQP1Session.md) |
| `aLink` | [TsgcAMQP1ReceiverLink](TsgcAMQP1ReceiverLink.md) |
| `aMessage` | [TsgcAMQP1Message](TsgcAMQP1Message.md) |
| `DeliveryState` | [TsgcAMQP1MessageDeliveryState](TsgcAMQP1MessageDeliveryState.md) |

