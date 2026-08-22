# TsgcWSAMQPChannelFlowEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSAMQPChannelFlowEvent(TsgcWSProtocol_AMQP_Client Sender, string Channel, bool Flow, bool Ack);
```

| Parameter | Type |
| --- | --- |
| `Sender` | [TsgcWSProtocol_AMQP_Client](TsgcWSProtocol_AMQP_Client.md) |
| `Channel` | `string` |
| `Flow` | `bool` |
| `Ack` | `bool` |

