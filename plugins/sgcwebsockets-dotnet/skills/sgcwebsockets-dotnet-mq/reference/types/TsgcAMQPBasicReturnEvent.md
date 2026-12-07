# TsgcAMQPBasicReturnEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcAMQPBasicReturnEvent(object Sender, string aChannel, TsgcAMQPFramePayload_Method_BasicReturn aReturn, TsgcAMQPMessageContent aContent);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aChannel` | `string` |
| `aReturn` | [TsgcAMQPFramePayload_Method_BasicReturn](TsgcAMQPFramePayload_Method_BasicReturn.md) |
| `aContent` | [TsgcAMQPMessageContent](TsgcAMQPMessageContent.md) |

