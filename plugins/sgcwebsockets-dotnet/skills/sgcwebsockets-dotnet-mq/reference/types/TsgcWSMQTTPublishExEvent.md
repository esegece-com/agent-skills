# TsgcWSMQTTPublishExEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSMQTTPublishExEvent(TsgcWSConnection Connection, string Topic, string Text, byte[] Bytes, TsgcWSMQTTPublishProperties PublishProperties);
```

| Parameter | Type |
| --- | --- |
| `Connection` | [TsgcWSConnection](TsgcWSConnection.md) |
| `Topic` | `string` |
| `Text` | `string` |
| `Bytes` | `byte[]` |
| `PublishProperties` | [TsgcWSMQTTPublishProperties](TsgcWSMQTTPublishProperties.md) |

