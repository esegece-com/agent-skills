# TsgcWSKafkaProduceEvent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

Delegate. Assign a method with this signature to the matching event.

```csharp
delegate void TsgcWSKafkaProduceEvent(TsgcWSProtocol_Kafka_Client Sender, string Topic, int Partition, long Offset, int ErrorCode);
```

| Parameter | Type |
| --- | --- |
| `Sender` | [TsgcWSProtocol_Kafka_Client](TsgcWSProtocol_Kafka_Client.md) |
| `Topic` | `string` |
| `Partition` | `int` |
| `Offset` | `long` |
| `ErrorCode` | `int` |

