# TsgcWSRabbitMQSTOMPMessageEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSRabbitMQSTOMPMessageEvent(TsgcWSConnection Connection, string MessageText, TsgcWSRabbitMQSTOMPHeadersMessage Headers, TsgcWSBrokerSTOMPSubscriptionItem Subscription);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `MessageText` | `string` |
| `Headers` | [TsgcWSRabbitMQSTOMPHeadersMessage](TsgcWSRabbitMQSTOMPHeadersMessage.md) |
| `Subscription` | [TsgcWSBrokerSTOMPSubscriptionItem](TsgcWSBrokerSTOMPSubscriptionItem.md) |

