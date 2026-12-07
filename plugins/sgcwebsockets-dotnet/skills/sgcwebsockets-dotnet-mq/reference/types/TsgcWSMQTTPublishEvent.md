# TsgcWSMQTTPublishEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSMQTTPublishEvent(TsgcWSConnection Connection, string aTopic, string aText, TsgcWSMQTTPublishProperties PublishProperties);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `aTopic` | `string` |
| `aText` | `string` |
| `PublishProperties` | [TsgcWSMQTTPublishProperties](TsgcWSMQTTPublishProperties.md) |

