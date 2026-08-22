# TsgcWSAMQPBasicGetOkEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSAMQPBasicGetOkEvent(TsgcWSProtocol_AMQP_Client Sender, string Channel, int MessageCount, int DeliveryTag, string Message);
```

| Parameter | Type |
| --- | --- |
| `Sender` | [TsgcWSProtocol_AMQP_Client](TsgcWSProtocol_AMQP_Client.md) |
| `Channel` | `string` |
| `MessageCount` | `int` |
| `DeliveryTag` | `int` |
| `Message` | `string` |

