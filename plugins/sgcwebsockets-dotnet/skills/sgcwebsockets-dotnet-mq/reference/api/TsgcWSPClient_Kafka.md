# TsgcWSPClient_Kafka

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `string Guid { get; set; }` | `string` |
| `string ID { get; set; }` | `string` |
| `TsgcWSKafkaClient_Options KafkaOptions { get; set; }` | [TsgcWSKafkaClient_Options](../types/TsgcWSKafkaClient_Options.md) |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](../types/TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnKafkaConnect` | [TsgcWSKafkaConnectEvent](../types/TsgcWSKafkaConnectEvent.md) |
| `OnKafkaDisconnect` | [TsgcWSKafkaDisconnectEvent](../types/TsgcWSKafkaDisconnectEvent.md) |
| `OnKafkaError` | [TsgcWSKafkaErrorEvent](../types/TsgcWSKafkaErrorEvent.md) |
| `OnKafkaMessage` | [TsgcWSKafkaMessageEvent](../types/TsgcWSKafkaMessageEvent.md) |
| `OnKafkaProduce` | [TsgcWSKafkaProduceEvent](../types/TsgcWSKafkaProduceEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnRawMessage` | [TsgcWSP_OnRawMessage](../types/TsgcWSP_OnRawMessage.md) |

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

