# TsgcWSAMQPBasicReturnEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSAMQPBasicReturnEvent(TsgcWSProtocol_AMQP_Client Sender, string Channel, int ReplyCode, string ReturnInfo, string Message);
```

| Parameter | Type |
| --- | --- |
| `Sender` | [TsgcWSProtocol_AMQP_Client](TsgcWSProtocol_AMQP_Client.md) |
| `Channel` | `string` |
| `ReplyCode` | `int` |
| `ReturnInfo` | `string` |
| `Message` | `string` |

