# TsgcAMQPBasicDeliverEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcAMQPBasicDeliverEvent(object Sender, string aChannel, TsgcAMQPFramePayload_Method_BasicDeliver aDeliver, TsgcAMQPMessageContent aContent);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aChannel` | `string` |
| `aDeliver` | [TsgcAMQPFramePayload_Method_BasicDeliver](TsgcAMQPFramePayload_Method_BasicDeliver.md) |
| `aContent` | [TsgcAMQPMessageContent](TsgcAMQPMessageContent.md) |

