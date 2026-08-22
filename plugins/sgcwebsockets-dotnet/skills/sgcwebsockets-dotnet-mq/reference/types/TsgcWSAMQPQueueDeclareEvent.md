# TsgcWSAMQPQueueDeclareEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSAMQPQueueDeclareEvent(TsgcWSProtocol_AMQP_Client Sender, string Channel, string Queue, int MessageCount, int ConsumerCount);
```

| Parameter | Type |
| --- | --- |
| `Sender` | [TsgcWSProtocol_AMQP_Client](TsgcWSProtocol_AMQP_Client.md) |
| `Channel` | `string` |
| `Queue` | `string` |
| `MessageCount` | `int` |
| `ConsumerCount` | `int` |

