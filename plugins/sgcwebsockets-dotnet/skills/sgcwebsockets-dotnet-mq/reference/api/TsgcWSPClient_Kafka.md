# TsgcWSPClient_Kafka

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSProtocol_Broker_Client Broker { get; set; }` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `string Guid { get; set; }` | `string` |
| `TsgcKafka_Options KafkaOptions { get; set; }` | [TsgcKafka_Options](../types/TsgcKafka_Options.md) |
| `string LastError { get; }` | `string` |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `string Protocol { get; }` | `string` |
| `bool QueueMessages { get; set; }` | `bool` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnKafkaConnect` | [TsgcKafkaConnectEvent](../types/TsgcKafkaConnectEvent.md) |
| `OnKafkaDisconnect` | [TsgcKafkaDisconnectEvent](../types/TsgcWSProtocol_Kafka_Client_Base.TsgcKafkaDisconnectEvent.md) |
| `OnKafkaError` | [TsgcKafkaErrorEvent](../types/TsgcKafkaErrorEvent.md) |
| `OnKafkaMessage` | [TsgcKafkaMessageEvent](../types/TsgcKafkaMessageEvent.md) |
| `OnKafkaProduce` | [TsgcKafkaProduceEvent](../types/TsgcKafkaProduceEvent.md) |
| `OnKafkaRebalance` | [TsgcKafkaRebalanceEvent](../types/TsgcKafkaRebalanceEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void CommitOffset(string aTopic, int aPartition, long aOffset)` | `void` |
| `void CommitSync()` | `void` |
| `void CreateTopic(string aTopicName, int aNumPartitions, int aReplicationFactor)` | `void` |
| `void DeleteTopic(string aTopicName)` | `void` |
| `TsgcKafkaDescribeGroupsResponse DescribeGroups(string[] aGroupIds)` | [TsgcKafkaDescribeGroupsResponse](../types/TsgcKafkaDescribeGroupsResponse.md) |
| `void Dispose()` | `void` |
| `void DoKafkaConnectEvent()` | `void` |
| `void DoKafkaDisconnectEvent(int aCode)` | `void` |
| `void DoKafkaErrorEvent(int aErrorCode, string aErrorMessage)` | `void` |
| `void DoKafkaMessageEvent(TsgcKafkaMessage aMessage)` | `void` |
| `void DoKafkaProduceEvent(string aTopic, int aPartition, long aOffset, short aErrorCode)` | `void` |
| `void DoKafkaRebalanceEvent(string aGroupId, string aMemberId, int aGenerationId)` | `void` |
| `void EnterCS()` | `void` |
| `TsgcKafkaMessages FetchMessages(string aTopic, int aPartition, long aOffset, int aMaxBytes)` | [TsgcKafkaMessages](../types/TsgcKafkaMessages.md) |
| `TsgcKafkaApiVersionsResponse GetApiVersions()` | [TsgcKafkaApiVersionsResponse](../types/TsgcKafkaApiVersionsResponse.md) |
| `long GetCommittedOffset(string aTopic, int aPartition)` | `long` |
| `long GetEarliestOffset(string aTopic, int aPartition)` | `long` |
| `long GetLatestOffset(string aTopic, int aPartition)` | `long` |
| `TsgcKafkaMetadataResponse GetMetadata(string[] aTopics)` | [TsgcKafkaMetadataResponse](../types/TsgcKafkaMetadataResponse.md) |
| `void LeaveCS()` | `void` |
| `TsgcKafkaListGroupsResponse ListGroups()` | [TsgcKafkaListGroupsResponse](../types/TsgcKafkaListGroupsResponse.md) |
| `TsgcKafkaMessages Poll(int aTimeoutMs)` | [TsgcKafkaMessages](../types/TsgcKafkaMessages.md) |
| `void Produce(string aTopic, string aValue, string aKey, int aPartition)` | `void` |
| `void ProduceBytes(string aTopic, byte[] aValue, byte[] aKey, int aPartition)` | `void` |
| `TsgcKafkaProduceResponse ProduceMessages(string aTopic, int aPartition, TsgcKafkaMessages aMessages)` | [TsgcKafkaProduceResponse](../types/TsgcKafkaProduceResponse.md) |
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void Subscribe(string[] aTopics)` | `void` |
| `void Unsubscribe()` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

