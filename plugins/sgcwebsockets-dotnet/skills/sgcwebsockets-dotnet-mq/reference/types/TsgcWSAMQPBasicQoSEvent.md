# TsgcWSAMQPBasicQoSEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSAMQPBasicQoSEvent(TsgcWSProtocol_AMQP_Client Sender, string Channel, int PrefetchSize, int PrefetchCount, bool Global);
```

| Parameter | Type |
| --- | --- |
| `Sender` | [TsgcWSProtocol_AMQP_Client](TsgcWSProtocol_AMQP_Client.md) |
| `Channel` | `string` |
| `PrefetchSize` | `int` |
| `PrefetchCount` | `int` |
| `Global` | `bool` |

