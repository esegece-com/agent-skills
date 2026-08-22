# TsgcWSAMQPChannelCloseEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSAMQPChannelCloseEvent(TsgcWSProtocol_AMQP_Client Sender, string Channel, string ChannelClose, bool Ack);
```

| Parameter | Type |
| --- | --- |
| `Sender` | [TsgcWSProtocol_AMQP_Client](TsgcWSProtocol_AMQP_Client.md) |
| `Channel` | `string` |
| `ChannelClose` | `string` |
| `Ack` | `bool` |

