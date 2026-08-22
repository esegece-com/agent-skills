# TsgcWSAMQPDisconnectEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSAMQPDisconnectEvent(TsgcWSProtocol_AMQP_Client Sender, int ReplyCode, string CloseInfo, bool Ack);
```

| Parameter | Type |
| --- | --- |
| `Sender` | [TsgcWSProtocol_AMQP_Client](TsgcWSProtocol_AMQP_Client.md) |
| `ReplyCode` | `int` |
| `CloseInfo` | `string` |
| `Ack` | `bool` |

