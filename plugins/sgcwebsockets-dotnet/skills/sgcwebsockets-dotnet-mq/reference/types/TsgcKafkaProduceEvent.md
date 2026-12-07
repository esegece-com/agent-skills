# TsgcKafkaProduceEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcKafkaProduceEvent(object sender, string aTopic, int aPartition, long aOffset, short aErrorCode);
```

| Parameter | Type |
| --- | --- |
| `sender` | `object` |
| `aTopic` | `string` |
| `aPartition` | `int` |
| `aOffset` | `long` |
| `aErrorCode` | `short` |

