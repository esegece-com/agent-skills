# TsgcWSAMQPBasicDeliverEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSAMQPBasicDeliverEvent(TsgcWSProtocol_AMQP_Client Sender, string Channel, string DeliverInfo, string Message);
```

| Parameter | Type |
| --- | --- |
| `Sender` | [TsgcWSProtocol_AMQP_Client](TsgcWSProtocol_AMQP_Client.md) |
| `Channel` | `string` |
| `DeliverInfo` | `string` |
| `Message` | `string` |

