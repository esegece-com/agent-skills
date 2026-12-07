# TsgcWSMQTTPublishExEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSMQTTPublishExEvent(TsgcWSConnection Connection, string aTopic, TsgcWSMQTTPublishData aData, TsgcWSMQTTPublishProperties PublishProperties, TsgcWSMQTTMessage aMessage);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aTopic` | `string` |
| `aData` | [TsgcWSMQTTPublishData](TsgcWSMQTTPublishData.md) |
| `PublishProperties` | [TsgcWSMQTTPublishProperties](TsgcWSMQTTPublishProperties.md) |
| `aMessage` | [TsgcWSMQTTMessage](TsgcWSMQTTMessage.md) |

