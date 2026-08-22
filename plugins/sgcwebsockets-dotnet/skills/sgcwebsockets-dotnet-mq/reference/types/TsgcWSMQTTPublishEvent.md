# TsgcWSMQTTPublishEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSMQTTPublishEvent(TsgcWSConnection Connection, string Topic, string Text, TsgcWSMQTTPublishProperties PublishProperties);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `Topic` | `string` |
| `Text` | `string` |
| `PublishProperties` | [TsgcWSMQTTPublishProperties](TsgcWSMQTTPublishProperties.md) |

