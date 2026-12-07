# TsgcAMQPDisconnectEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcAMQPDisconnectEvent(object Sender, TsgcAMQPFramePayload_Method_ConnectionClose aClose, bool aAck);
```

| Parameter | Type |
| --- | --- |
| `Sender` | `object` |
| `aClose` | [TsgcAMQPFramePayload_Method_ConnectionClose](TsgcAMQPFramePayload_Method_ConnectionClose.md) |
| `aAck` | `bool` |

