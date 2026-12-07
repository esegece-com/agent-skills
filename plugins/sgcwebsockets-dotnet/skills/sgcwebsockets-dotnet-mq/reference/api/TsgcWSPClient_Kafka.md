# TsgcWSPClient_Kafka

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

Apache Kafka client.

The **TsgcWSPClient_Kafka** client implements the **Apache Kafka** protocol, talking to the broker directly over the native Kafka binary protocol on a plain TCP connection. It can produce and consume records, manage consumer groups, administer topics and query offsets, with no REST proxy or external library.

### Connection

The Kafka client is a protocol component that runs on top of a TsgcWebSocketClient. Because Kafka is not a WebSocket protocol, set **Specifications.RFC6455** to false so the client connects as a plain TCP socket. Then assign the client to the Kafka component and set the broker **Host** and **Port** (default 9092).

The behaviour of the producer and the consumer is configured through the **KafkaOptions** property:

- **KafkaOptions.ClientId:** identifies your application to the broker.
- **KafkaOptions.Producer.Acks:** required acknowledgements, kafkaAcksNone, kafkaAcksLeader or kafkaAcksAll.
- **KafkaOptions.Producer.TimeoutMs:** how long the broker waits for the required acknowledgements.
- **KafkaOptions.Consumer.GroupId:** the consumer group name. Leave it empty to consume without a group.
- **KafkaOptions.Consumer.OffsetReset:** kafkaOffsetEarliest or kafkaOffsetLatest, where a brand-new group starts reading.

```csharp
    oKafka = new TsgcWSPClient_Kafka();
    oKafka.KafkaOptions.ClientId = "my-net-app";
    oKafka.OnKafkaConnect = OnKafkaConnect;
    oKafka.OnKafkaMessage = OnKafkaMessage;
    oKafka.OnKafkaProduce = OnKafkaProduce;

    oClient = new TsgcWebSocketClient();
    oKafka.Client = oClient;
    oClient.Specifications.RFC6455 = false;
    oClient.Host = "127.0.0.1";
    oClient.Port = 9092;
    oClient.Active = true;
```

### Produce Messages

Call the method **Produce** to publish a record. The result of every publish is reported through the **OnKafkaProduce** event, including the offset the record was stored at.

```csharp
    oKafka.KafkaOptions.Producer.Acks = TsgcKafkaAcks.kafkaAcksLeader;
    oKafka.Produce("my-topic", "Hello Kafka", "key-1");
```

### Consume Messages

Set a **GroupId** and an **OffsetReset**, subscribe to one or more topics and call **Poll** to fetch the records that are available. Poll returns a TsgcKafkaMessages list and also raises the OnKafkaMessage event for each record. Call Poll repeatedly (for example from a timer) to receive continuously.

```csharp
    oKafka.KafkaOptions.Consumer.GroupId = "my-group";
    oKafka.KafkaOptions.Consumer.OffsetReset = TsgcKafkaOffsetReset.kafkaOffsetEarliest;
    oKafka.Subscribe(new string[] { "my-topic" });

    TsgcKafkaMessages oMessages = oKafka.Poll(1000);
    try {
      for (int i = 0; i < oMessages.Count; i++)
        DoLog(oMessages[i].GetValueString());
    } finally {
      oMessages.Free();
    }
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWSProtocol_Broker_Client Broker { get; set; }` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | The TsgcWebSocketClient used as the transport. |
| `string Guid { get; set; }` | `string` | |
| `TsgcKafka_Options KafkaOptions { get; set; }` | [TsgcKafka_Options](../types/TsgcKafka_Options.md) | Producer and consumer configuration. |
| `string LastError { get; }` | `string` | |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `string Protocol { get; }` | `string` | |
| `bool QueueMessages { get; set; }` | `bool` | |
| `string Version { get; }` | `string` | The component version (read-only). |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnKafkaConnect` | [TsgcKafkaConnectEvent](../types/TsgcKafkaConnectEvent.md) | Fires after the client connects to the broker. |
| `OnKafkaDisconnect` | [TsgcKafkaDisconnectEvent](../types/TsgcWSProtocol_Kafka_Client_Base.TsgcKafkaDisconnectEvent.md) | Fires when the connection to the broker is closed. |
| `OnKafkaError` | [TsgcKafkaErrorEvent](../types/TsgcKafkaErrorEvent.md) | Fires when the broker returns an error. |
| `OnKafkaMessage` | [TsgcKafkaMessageEvent](../types/TsgcKafkaMessageEvent.md) | Fires for each record returned while consuming. |
| `OnKafkaProduce` | [TsgcKafkaProduceEvent](../types/TsgcKafkaProduceEvent.md) | Fires after a record is produced. |
| `OnKafkaRebalance` | [TsgcKafkaRebalanceEvent](../types/TsgcKafkaRebalanceEvent.md) | Fires when the consumer group is (re)assigned. |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void CommitOffset(string aTopic, int aPartition, long aOffset)` | `void` | Commits a specific offset for a topic/partition in the consumer group. |
| `void CommitSync()` | `void` | Synchronously commits the current consumed offsets for the consumer group. |
| `void CreateTopic(string aTopicName, int aNumPartitions, int aReplicationFactor)` | `void` | Creates a topic on the Kafka cluster. |
| `void DeleteTopic(string aTopicName)` | `void` | Deletes a topic from the Kafka cluster. |
| `TsgcKafkaDescribeGroupsResponse DescribeGroups(string[] aGroupIds)` | [TsgcKafkaDescribeGroupsResponse](../types/TsgcKafkaDescribeGroupsResponse.md) | Returns detailed information about the given consumer groups. |
| `void Dispose()` | `void` | |
| `void DoKafkaConnectEvent()` | `void` | |
| `void DoKafkaDisconnectEvent(int aCode)` | `void` | |
| `void DoKafkaErrorEvent(int aErrorCode, string aErrorMessage)` | `void` | |
| `void DoKafkaMessageEvent(TsgcKafkaMessage aMessage)` | `void` | |
| `void DoKafkaProduceEvent(string aTopic, int aPartition, long aOffset, short aErrorCode)` | `void` | |
| `void DoKafkaRebalanceEvent(string aGroupId, string aMemberId, int aGenerationId)` | `void` | |
| `void EnterCS()` | `void` | |
| `TsgcKafkaMessages FetchMessages(string aTopic, int aPartition, long aOffset, int aMaxBytes)` | [TsgcKafkaMessages](../types/TsgcKafkaMessages.md) | Reads records from a topic/partition starting at an offset, without a consumer group. |
| `TsgcKafkaApiVersionsResponse GetApiVersions()` | [TsgcKafkaApiVersionsResponse](../types/TsgcKafkaApiVersionsResponse.md) | Returns the API versions supported by the broker. |
| `long GetCommittedOffset(string aTopic, int aPartition)` | `long` | Returns the last committed offset for the current consumer group on a topic/partition, or -1 if none. |
| `long GetEarliestOffset(string aTopic, int aPartition)` | `long` | Returns the earliest (oldest) available offset of a topic/partition. |
| `long GetLatestOffset(string aTopic, int aPartition)` | `long` | Returns the latest (next) offset of a topic/partition (the high watermark). |
| `TsgcKafkaMetadataResponse GetMetadata(string[] aTopics)` | [TsgcKafkaMetadataResponse](../types/TsgcKafkaMetadataResponse.md) | Requests cluster and topic metadata (brokers, partitions, leaders). |
| `void LeaveCS()` | `void` | |
| `TsgcKafkaListGroupsResponse ListGroups()` | [TsgcKafkaListGroupsResponse](../types/TsgcKafkaListGroupsResponse.md) | Lists the consumer groups known to the broker. |
| `TsgcKafkaMessages Poll(int aTimeoutMs)` | [TsgcKafkaMessages](../types/TsgcKafkaMessages.md) | Fetches available records, waiting up to a timeout. |
| `void Produce(string aTopic, string aValue, string aKey, int aPartition)` | `void` | Publishes a string record to a topic. |
| `void ProduceBytes(string aTopic, byte[] aValue, byte[] aKey, int aPartition)` | `void` | Publishes a binary (TBytes) record to a topic. |
| `TsgcKafkaProduceResponse ProduceMessages(string aTopic, int aPartition, TsgcKafkaMessages aMessages)` | [TsgcKafkaProduceResponse](../types/TsgcKafkaProduceResponse.md) | Publishes a batch of records to a partition. |
| `void QueueClear()` | `void` | |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void Subscribe(string[] aTopics)` | `void` | Subscribes to one or more topics. |
| `void Unsubscribe()` | `void` | Leaves the group and stops consuming the subscribed topics. |
| `void WriteData(string aText)` | `void` | |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` | |

## Method details

### CommitOffset

Commits a specific offset for a topic/partition in the consumer group.

```csharp
void CommitOffset(string aTopic, int aPartition, long aOffset);
```

**Remarks**

Commits an explicit offset for a single topic and partition in the current consumer group. Use this method when you manage offsets manually and want full control over the position from which the group resumes, rather than committing the last consumed offsets with CommitSync. The committed value is the offset of the next record to read.

### CommitSync

Synchronously commits the current consumed offsets for the consumer group.

```csharp
void CommitSync();
```

**Remarks**

Commits the offsets of the records consumed so far for the current consumer group and blocks until the broker acknowledges the commit. After a successful commit, a restarted consumer in the same group resumes from these offsets. Call this method after processing a batch of records when you want at-least-once delivery. To commit a single specific offset, use CommitOffset instead.

### CreateTopic

Creates a topic on the Kafka cluster.

```csharp
void CreateTopic(string aTopicName, int aNumPartitions, int aReplicationFactor);
```

**Remarks**

Sends a CreateTopics request to the broker. The replication factor must not exceed the number of available brokers in the cluster.

### DeleteTopic

Deletes a topic from the Kafka cluster.

```csharp
void DeleteTopic(string aTopicName);
```

**Remarks**

Sends a DeleteTopics request to the broker. Topic deletion must be enabled on the broker (delete.topic.enable) for this operation to take effect.

### DescribeGroups

Returns detailed information about the given consumer groups.

```csharp
TsgcKafkaDescribeGroupsResponse DescribeGroups(string[] aGroupIds);
```

**Remarks**

Returns a TsgcKafkaDescribeGroupsResponse with detailed information about each requested consumer group, including its state, protocol, members and partition assignments. Use ListGroups first to discover the available group identifiers.

### FetchMessages

Reads records from a topic/partition starting at an offset, without a consumer group.

```csharp
TsgcKafkaMessages FetchMessages(string aTopic, int aPartition, long aOffset, int aMaxBytes);
```

**Remarks**

Reads records directly from a topic and partition starting at the given offset, without joining a consumer group and without affecting any committed offsets. This is useful for one-off reads or for replaying a known range of records. The records are returned as a TsgcKafkaMessages list; the caller owns the returned object and must free it.

### GetApiVersions

Returns the API versions supported by the broker.

```csharp
TsgcKafkaApiVersionsResponse GetApiVersions();
```

**Remarks**

Returns a TsgcKafkaApiVersionsResponse listing the API keys and the minimum and maximum versions of each protocol request supported by the broker. The client uses this information to negotiate a compatible protocol version for subsequent requests.

### GetCommittedOffset

Returns the last committed offset for the current consumer group on a topic/partition, or -1 if none.

```csharp
long GetCommittedOffset(string aTopic, int aPartition);
```

**Remarks**

Returns the last offset committed by the current consumer group for the given topic/partition. If the consumer group has never committed an offset for that topic/partition, the method returns -1.

### GetEarliestOffset

Returns the earliest (oldest) available offset of a topic/partition.

```csharp
long GetEarliestOffset(string aTopic, int aPartition);
```

**Remarks**

The earliest offset is the oldest message offset still retained by the broker for the given topic/partition. Messages older than this offset have already been removed by the broker's retention policy.

### GetLatestOffset

Returns the latest (next) offset of a topic/partition (the high watermark).

```csharp
long GetLatestOffset(string aTopic, int aPartition);
```

**Remarks**

The latest offset is the high watermark, the offset that will be assigned to the next message produced to the topic/partition. The difference between this value and the committed offset indicates the consumer lag.

### GetMetadata

Requests cluster and topic metadata (brokers, partitions, leaders).

```csharp
TsgcKafkaMetadataResponse GetMetadata(string[] aTopics);
```

**Remarks**

Returns a TsgcKafkaMetadataResponse describing the cluster, including the list of brokers, the partitions of each topic and the partition leaders. This information is used by the client to route produce and fetch requests to the correct broker.

### ListGroups

Lists the consumer groups known to the broker.

```csharp
TsgcKafkaListGroupsResponse ListGroups();
```

**Remarks**

Returns a TsgcKafkaListGroupsResponse containing the consumer groups currently known to the broker. Use DescribeGroups to obtain detailed information about a specific group.

### Poll

Fetches available records, waiting up to a timeout.

```csharp
TsgcKafkaMessages Poll(int aTimeoutMs);
```

**Remarks**

Fetches the records currently available for the subscribed topics, waiting up to aTimeoutMs milliseconds if none are ready. The records are returned as a TsgcKafkaMessages list and the OnKafkaMessage event is also raised once per record. The caller owns the returned object and must free it. Call Poll repeatedly in a loop to keep consuming.

### Produce

Publishes a string record to a topic.

```csharp
void Produce(string aTopic, string aValue, string aKey, int aPartition);
```

**Remarks**

Sends a single string record to the broker. When a key is supplied it is used to route the record to a partition; when the key is empty and the partition is -1, the record is written to the default partition. Use ProduceBytes for binary payloads or ProduceMessages to send a batch of records in one request.

### ProduceBytes

Publishes a binary (TBytes) record to a topic.

```csharp
void ProduceBytes(string aTopic, byte[] aValue, byte[] aKey, int aPartition);
```

**Remarks**

Sends a single binary record to the broker. Use this method when the value or key is not a string, for example serialized data, compressed payloads or protocol buffers. For text payloads Produce is more convenient, and ProduceMessages sends a batch of records in one request.

### ProduceMessages

Publishes a batch of records to a partition.

```csharp
TsgcKafkaProduceResponse ProduceMessages(string aTopic, int aPartition, TsgcKafkaMessages aMessages);
```

**Remarks**

Sends several records to a single partition in one produce request, which is more efficient than calling Produce once per record. The returned TsgcKafkaProduceResponse reports the result of the batch, including the base offset assigned by the broker. Build the TsgcKafkaMessages list, populate each record value and key, then pass it to this method.

### Subscribe

Subscribes to one or more topics.

```csharp
void Subscribe(string[] aTopics);
```

**Remarks**

Starts consuming the given topics. When a GroupId is configured in KafkaOptions, the client joins the consumer group and the broker assigns partitions to it. When no GroupId is set, the client assigns all partitions of the topics to itself. After subscribing, call Poll to fetch records or handle them in the OnKafkaMessage event. Use Unsubscribe to stop consuming.

### Unsubscribe

Leaves the group and stops consuming the subscribed topics.

```csharp
void Unsubscribe();
```

**Remarks**

Stops consuming the topics that were passed to Subscribe. When the client is part of a consumer group, it leaves the group so the broker can rebalance the remaining partitions among the other members. After calling this method, Poll no longer returns records until you subscribe again.

