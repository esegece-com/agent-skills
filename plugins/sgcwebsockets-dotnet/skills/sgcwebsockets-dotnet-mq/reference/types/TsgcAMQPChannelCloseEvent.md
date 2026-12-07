# TsgcAMQPChannelCloseEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcAMQPChannelCloseEvent(object Sender, string aChannel, TsgcAMQPFramePayload_Method_ChannelClose aChannelClose, bool aAck);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aChannel` | `string` |
| `aChannelClose` | [TsgcAMQPFramePayload_Method_ChannelClose](TsgcAMQPFramePayload_Method_ChannelClose.md) |
| `aAck` | `bool` |

