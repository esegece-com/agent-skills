# TsgcWSProtocol_Kafka_Client

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](TsgcTCPComponent_Client.md) |
| `string Guid { get; set; }` | `string` |
| `string ID { get; set; }` | `string` |
| `TsgcWSKafkaClient_Options KafkaOptions { get; set; }` | [TsgcWSKafkaClient_Options](TsgcWSKafkaClient_Options.md) |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](TwsNotifyEvent.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](TsgcWSHandshakeEvent.md) |
| `OnKafkaConnect` | [TsgcWSKafkaConnectEvent](TsgcWSKafkaConnectEvent.md) |
| `OnKafkaDisconnect` | [TsgcWSKafkaDisconnectEvent](TsgcWSKafkaDisconnectEvent.md) |
| `OnKafkaError` | [TsgcWSKafkaErrorEvent](TsgcWSKafkaErrorEvent.md) |
| `OnKafkaMessage` | [TsgcWSKafkaMessageEvent](TsgcWSKafkaMessageEvent.md) |
| `OnKafkaProduce` | [TsgcWSKafkaProduceEvent](TsgcWSKafkaProduceEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](TsgcWSMessageEvent.md) |
| `OnRawMessage` | [TsgcWSP_OnRawMessage](TsgcWSP_OnRawMessage.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void CommitSync()` | `void` |
| `void Connect()` | `void` |
| `void CreateTopic(string Name, int Partitions, int Replication)` | `void` |
| `void DeleteTopic(string Name)` | `void` |
| `void Disconnect()` | `void` |
| `long GetCommittedOffset(string Topic, int Partition)` | `long` |
| `long GetEarliestOffset(string Topic, int Partition)` | `long` |
| `long GetLatestOffset(string Topic, int Partition)` | `long` |
| `void Poll(int TimeoutMs)` | `void` |
| `void Produce(string Topic, string Value)` | `void` |
| `void ProduceBytes(string Topic, byte[] Bytes)` | `void` |
| `void Subscribe(string[] Topics)` | `void` |
| `void UnSubscribe()` | `void` |

