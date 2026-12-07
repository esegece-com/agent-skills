# TsgcWSActiveMQSTOMPMessageEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSActiveMQSTOMPMessageEvent(TsgcWSConnection Connection, string MessageText, TsgcWSActiveMQSTOMPHeadersMessage Headers, TsgcWSBrokerSTOMPSubscriptionItem Subscription);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `MessageText` | `string` |
| `Headers` | [TsgcWSActiveMQSTOMPHeadersMessage](TsgcWSActiveMQSTOMPHeadersMessage.md) |
| `Subscription` | [TsgcWSBrokerSTOMPSubscriptionItem](TsgcWSBrokerSTOMPSubscriptionItem.md) |

