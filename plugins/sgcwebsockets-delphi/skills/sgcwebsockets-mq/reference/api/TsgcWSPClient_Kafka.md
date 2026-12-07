# TsgcWSPClient_Kafka

unit: sgcWebSocket_Protocols
Edition: Standard

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

```pascal
    oKafka := TsgcWSPClient_Kafka.Create(nil);
    oKafka.KafkaOptions.ClientId := 'my-delphi-app';
    oKafka.OnKafkaConnect := OnKafkaConnect;
    oKafka.OnKafkaMessage := OnKafkaMessage;
    oKafka.OnKafkaProduce := OnKafkaProduce;

    oClient := TsgcWebSocketClient.Create(nil);
    oKafka.Client := oClient;
    oClient.Specifications.RFC6455 := false;
    oClient.Host := '127.0.0.1';
    oClient.Port := 9092;
    oClient.Active := True;
```

```cpp
    TsgcWSPClient_Kafka *oKafka = new TsgcWSPClient_Kafka();
    oKafka->KafkaOptions->ClientId = "my-cbuilder-app";
    oKafka->OnKafkaConnect = OnKafkaConnect;
    oKafka->OnKafkaMessage = OnKafkaMessage;
    oKafka->OnKafkaProduce = OnKafkaProduce;

    TsgcWebSocketClient *oClient = new TsgcWebSocketClient();
    oKafka->Client = oClient;
    oClient->Specifications->RFC6455 = false;
    oClient->Host = "127.0.0.1";
    oClient->Port = 9092;
    oClient->Active = true;
```

### Produce Messages

Call the method **Produce** to publish a record. The result of every publish is reported through the **OnKafkaProduce** event, including the offset the record was stored at.

```pascal
    oKafka.KafkaOptions.Producer.Acks := kafkaAcksLeader;
    oKafka.Produce('my-topic', 'Hello Kafka', 'key-1');
```

```cpp
    oKafka->KafkaOptions->Producer->Acks = kafkaAcksLeader;
    oKafka->Produce("my-topic", "Hello Kafka", "key-1");
```

### Consume Messages

Set a **GroupId** and an **OffsetReset**, subscribe to one or more topics and call **Poll** to fetch the records that are available. Poll returns a TsgcKafkaMessages list and also raises the OnKafkaMessage event for each record. Call Poll repeatedly (for example from a timer) to receive continuously.

```pascal
    oKafka.KafkaOptions.Consumer.GroupId := 'my-group';
    oKafka.KafkaOptions.Consumer.OffsetReset := kafkaOffsetEarliest;
    oKafka.Subscribe(['my-topic']);

    oMessages := oKafka.Poll(1000);
    try
      for I := 0 to oMessages.Count - 1 do
        DoLog(oMessages[I].GetValueString);
    finally
      oMessages.Free;
    end;
```

```cpp
    oKafka->KafkaOptions->Consumer->GroupId = "my-group";
    oKafka->KafkaOptions->Consumer->OffsetReset = kafkaOffsetEarliest;
    String topics[1] = { "my-topic" };
    oKafka->Subscribe(topics, 0);

    TsgcKafkaMessages *oMessages = oKafka->Poll(1000);
    try {
      for (int i = 0; i < oMessages->Count; i++)
        DoLog(oMessages->Items[i]->GetValueString());
    } __finally {
      oMessages->Free();
    }
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `KafkaOptions: TsgcKafka_Options` | [TsgcKafka_Options](../types/TsgcKafka_Options.md) | `__property TsgcKafka_Options * KafkaOptions;` | Producer and consumer configuration. |
| `Client: TsgcWSComponent_WSClient` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | `__property TsgcWSComponent_WSClient * Client;` | The TsgcWebSocketClient used as the transport. |
| `Guid: String` | `String` | `__property UnicodeString Guid;` |  |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | The component version (read-only). |
| `Broker: TsgcWSProtocol_Broker_Client` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | `__property TsgcWSProtocol_Broker_Client * Broker;` |  |
| `Protocol: string (read-only)` | `string` | `__property UnicodeString Protocol /* read-only */;` |  |
| `MsgType: TwsProtocolMessage` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | `__property TwsProtocolMessage MsgType;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnKafkaConnect: TsgcKafkaConnectEvent` | [TsgcKafkaConnectEvent](../types/TsgcKafkaConnectEvent.md) | `__property TsgcKafkaConnectEvent OnKafkaConnect;` | Fires after the client connects to the broker. |
| `OnKafkaDisconnect: TsgcKafkaDisconnectEvent` | [TsgcKafkaDisconnectEvent](../types/TsgcKafkaDisconnectEvent.md) | `__property TsgcKafkaDisconnectEvent OnKafkaDisconnect;` | Fires when the connection to the broker is closed. |
| `OnKafkaMessage: TsgcKafkaMessageEvent` | [TsgcKafkaMessageEvent](../types/TsgcKafkaMessageEvent.md) | `__property TsgcKafkaMessageEvent OnKafkaMessage;` | Fires for each record returned while consuming. |
| `OnKafkaError: TsgcKafkaErrorEvent` | [TsgcKafkaErrorEvent](../types/TsgcKafkaErrorEvent.md) | `__property TsgcKafkaErrorEvent OnKafkaError;` | Fires when the broker returns an error. |
| `OnKafkaRebalance: TsgcKafkaRebalanceEvent` | [TsgcKafkaRebalanceEvent](../types/TsgcKafkaRebalanceEvent.md) | `__property TsgcKafkaRebalanceEvent OnKafkaRebalance;` | Fires when the consumer group is (re)assigned. |
| `OnKafkaProduce: TsgcKafkaProduceEvent` | [TsgcKafkaProduceEvent](../types/TsgcKafkaProduceEvent.md) | `__property TsgcKafkaProduceEvent OnKafkaProduce;` | Fires after a record is produced. |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` |  |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` |  |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` |  |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` |  |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` |  |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` |  |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` |  |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
procedure Produce(const aTopic: string; const aValue: string; const aKey: string = ''; aPartition: Integer = -1);
procedure ProduceBytes(const aTopic: string; const aValue: TBytes; const aKey: TBytes; aPartition: Integer = -1);
function ProduceMessages(const aTopic: string; aPartition: Integer; const aMessages: TsgcKafkaMessages): TsgcKafkaProduceResponse;
procedure Subscribe(const aTopics: array of string);
procedure Unsubscribe;
function Poll(aTimeoutMs: Integer = 1000): TsgcKafkaMessages;
procedure CommitSync;
procedure CommitOffset(const aTopic: string; aPartition: Integer; aOffset: Int64);
function FetchMessages(const aTopic: string; aPartition: Integer; aOffset: Int64; aMaxBytes: Integer = 0): TsgcKafkaMessages;
function GetCommittedOffset(const aTopic: string; aPartition: Integer): Int64;
function GetLatestOffset(const aTopic: string; aPartition: Integer): Int64;
function GetEarliestOffset(const aTopic: string; aPartition: Integer): Int64;
procedure CreateTopic(const aTopicName: string; aNumPartitions: Integer = 1; aReplicationFactor: Integer = 1);
procedure DeleteTopic(const aTopicName: string);
function GetMetadata(const aTopics: array of string): TsgcKafkaMetadataResponse;
function ListGroups: TsgcKafkaListGroupsResponse;
function DescribeGroups(const aGroupIds: array of string): TsgcKafkaDescribeGroupsResponse;
function GetApiVersions: TsgcKafkaApiVersionsResponse;
procedure DoKafkaConnectEvent;
procedure DoKafkaDisconnectEvent(aCode: Integer);
procedure DoKafkaMessageEvent(const aMessage: TsgcKafkaMessage);
procedure DoKafkaErrorEvent(const aErrorCode: Integer; const aErrorMessage: string);
procedure DoKafkaRebalanceEvent(const aGroupId, aMemberId: string; aGenerationId: Integer);
procedure DoKafkaProduceEvent(const aTopic: string; aPartition: Integer; aOffset: Int64; aErrorCode: SmallInt);
procedure WriteData(const aText: String);
procedure WriteData(aStream: TStream; aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
procedure BeforeDestruction;
procedure EnterCS;
procedure LeaveCS;
procedure QueueClear;
```

C++Builder

```cpp
void __fastcall Produce(const UnicodeString aTopic, const UnicodeString aValue, const UnicodeString aKey = '', int aPartition = -1);
void __fastcall ProduceBytes(const UnicodeString aTopic, const System::DynamicArray<System::Byte> aValue, const System::DynamicArray<System::Byte> aKey, int aPartition = -1);
TsgcKafkaProduceResponse __fastcall ProduceMessages(const UnicodeString aTopic, int aPartition, TsgcKafkaMessages * const aMessages);
void __fastcall Subscribe(const UnicodeString *aTopics, const NativeInt aTopics_High);
void __fastcall Unsubscribe();
TsgcKafkaMessages * __fastcall Poll(int aTimeoutMs = 1000);
void __fastcall CommitSync();
void __fastcall CommitOffset(const UnicodeString aTopic, int aPartition, long long aOffset);
TsgcKafkaMessages * __fastcall FetchMessages(const UnicodeString aTopic, int aPartition, long long aOffset, int aMaxBytes = 0);
long long __fastcall GetCommittedOffset(const UnicodeString aTopic, int aPartition);
long long __fastcall GetLatestOffset(const UnicodeString aTopic, int aPartition);
long long __fastcall GetEarliestOffset(const UnicodeString aTopic, int aPartition);
void __fastcall CreateTopic(const UnicodeString aTopicName, int aNumPartitions = 1, int aReplicationFactor = 1);
void __fastcall DeleteTopic(const UnicodeString aTopicName);
TsgcKafkaMetadataResponse * __fastcall GetMetadata(const UnicodeString *aTopics, const NativeInt aTopics_High);
TsgcKafkaListGroupsResponse __fastcall ListGroups();
TsgcKafkaDescribeGroupsResponse __fastcall DescribeGroups(const UnicodeString *aGroupIds, const NativeInt aGroupIds_High);
TsgcKafkaApiVersionsResponse __fastcall GetApiVersions();
void __fastcall DoKafkaConnectEvent();
void __fastcall DoKafkaDisconnectEvent(int aCode);
void __fastcall DoKafkaMessageEvent(TsgcKafkaMessage * const aMessage);
void __fastcall DoKafkaErrorEvent(const int aErrorCode, const UnicodeString aErrorMessage);
void __fastcall DoKafkaRebalanceEvent(const UnicodeString aGroupId, const UnicodeString aMemberId, int aGenerationId);
void __fastcall DoKafkaProduceEvent(const UnicodeString aTopic, int aPartition, long long aOffset, short aErrorCode);
void __fastcall WriteData(const UnicodeString aText);
void __fastcall WriteData(TStream * aStream, int aSize = 0, const TwsStreaming aStreaming = stmNone);
void __fastcall BeforeDestruction();
void __fastcall EnterCS();
void __fastcall LeaveCS();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `Produce` | Publishes a string record to a topic. |
| `ProduceBytes` | Publishes a binary (TBytes) record to a topic. |
| `ProduceMessages` | Publishes a batch of records to a partition. |
| `Subscribe` | Subscribes to one or more topics. |
| `Unsubscribe` | Leaves the group and stops consuming the subscribed topics. |
| `Poll` | Fetches available records, waiting up to a timeout. |
| `CommitSync` | Synchronously commits the current consumed offsets for the consumer group. |
| `CommitOffset` | Commits a specific offset for a topic/partition in the consumer group. |
| `FetchMessages` | Reads records from a topic/partition starting at an offset, without a consumer group. |
| `GetCommittedOffset` | Returns the last committed offset for the current consumer group on a topic/partition, or -1 if none. |
| `GetLatestOffset` | Returns the latest (next) offset of a topic/partition (the high watermark). |
| `GetEarliestOffset` | Returns the earliest (oldest) available offset of a topic/partition. |
| `CreateTopic` | Creates a topic on the Kafka cluster. |
| `DeleteTopic` | Deletes a topic from the Kafka cluster. |
| `GetMetadata` | Requests cluster and topic metadata (brokers, partitions, leaders). |
| `ListGroups` | Lists the consumer groups known to the broker. |
| `DescribeGroups` | Returns detailed information about the given consumer groups. |
| `GetApiVersions` | Returns the API versions supported by the broker. |

## Method details

### Produce

Publishes a string record to a topic.

```pascal
procedure Produce(const aTopic: string; const aValue: string; const aKey: string = ''; aPartition: Integer = -1);
```

```cpp
void __fastcall Produce(const UnicodeString aTopic, const UnicodeString aValue, const UnicodeString aKey = '', int aPartition = -1);
```

**Remarks**

Sends a single string record to the broker. When a key is supplied it is used to route the record to a partition; when the key is empty and the partition is -1, the record is written to the default partition. Use ProduceBytes for binary payloads or ProduceMessages to send a batch of records in one request.

**Example**

```pascal
oKafka.Produce('my-topic', 'Hello Kafka', 'key-1');
```

### ProduceBytes

Publishes a binary (TBytes) record to a topic.

```pascal
procedure ProduceBytes(const aTopic: string; const aValue: TBytes; const aKey: TBytes; aPartition: Integer = -1);
```

```cpp
void __fastcall ProduceBytes(const UnicodeString aTopic, const System::DynamicArray<System::Byte> aValue, const System::DynamicArray<System::Byte> aKey, int aPartition = -1);
```

**Remarks**

Sends a single binary record to the broker. Use this method when the value or key is not a string, for example serialized data, compressed payloads or protocol buffers. For text payloads Produce is more convenient, and ProduceMessages sends a batch of records in one request.

**Example**

```pascal
var
  vValue, vKey: TBytes;
begin
  vValue := TEncoding.UTF8.GetBytes('Hello Kafka');
  vKey := TEncoding.UTF8.GetBytes('key-1');
  oKafka.ProduceBytes('my-topic', vValue, vKey);
end;
```

### ProduceMessages

Publishes a batch of records to a partition.

```pascal
function ProduceMessages(const aTopic: string; aPartition: Integer; const aMessages: TsgcKafkaMessages): TsgcKafkaProduceResponse;
```

```cpp
TsgcKafkaProduceResponse __fastcall ProduceMessages(const UnicodeString aTopic, int aPartition, TsgcKafkaMessages * const aMessages);
```

**Remarks**

Sends several records to a single partition in one produce request, which is more efficient than calling Produce once per record. The returned TsgcKafkaProduceResponse reports the result of the batch, including the base offset assigned by the broker. Build the TsgcKafkaMessages list, populate each record value and key, then pass it to this method.

**Example**

```pascal
var
  oMessages: TsgcKafkaMessages;
  oResponse: TsgcKafkaProduceResponse;
begin
  oMessages := TsgcKafkaMessages.Create;
  try
    oMessages.Add('key-1', 'first');
    oMessages.Add('key-2', 'second');
    oResponse := oKafka.ProduceMessages('my-topic', 0, oMessages);
  finally
    oMessages.Free;
  end;
end;
```

### Subscribe

Subscribes to one or more topics.

```pascal
procedure Subscribe(const aTopics: array of string);
```

```cpp
void __fastcall Subscribe(const UnicodeString *aTopics, const NativeInt aTopics_High);
```

**Remarks**

Starts consuming the given topics. When a GroupId is configured in KafkaOptions, the client joins the consumer group and the broker assigns partitions to it. When no GroupId is set, the client assigns all partitions of the topics to itself. After subscribing, call Poll to fetch records or handle them in the OnKafkaMessage event. Use Unsubscribe to stop consuming.

**Example**

```pascal
oKafka.Subscribe(['my-topic']);
```

### Unsubscribe

Leaves the group and stops consuming the subscribed topics.

```pascal
procedure Unsubscribe;
```

```cpp
void __fastcall Unsubscribe();
```

**Remarks**

Stops consuming the topics that were passed to Subscribe. When the client is part of a consumer group, it leaves the group so the broker can rebalance the remaining partitions among the other members. After calling this method, Poll no longer returns records until you subscribe again.

**Example**

```pascal
oKafka.Unsubscribe;
```

### Poll

Fetches available records, waiting up to a timeout.

```pascal
function Poll(aTimeoutMs: Integer = 1000): TsgcKafkaMessages;
```

```cpp
TsgcKafkaMessages * __fastcall Poll(int aTimeoutMs = 1000);
```

**Remarks**

Fetches the records currently available for the subscribed topics, waiting up to aTimeoutMs milliseconds if none are ready. The records are returned as a TsgcKafkaMessages list and the OnKafkaMessage event is also raised once per record. The caller owns the returned object and must free it. Call Poll repeatedly in a loop to keep consuming.

**Example**

```pascal
var
  oMessages: TsgcKafkaMessages;
  i: Integer;
begin
  oMessages := oKafka.Poll(1000);
  try
    for i := 0 to oMessages.Count - 1 do
      ShowMessage(oMessages.GetValueString(i));
  finally
    oMessages.Free;
  end;
end;
```

### CommitSync

Synchronously commits the current consumed offsets for the consumer group.

```pascal
procedure CommitSync;
```

```cpp
void __fastcall CommitSync();
```

**Remarks**

Commits the offsets of the records consumed so far for the current consumer group and blocks until the broker acknowledges the commit. After a successful commit, a restarted consumer in the same group resumes from these offsets. Call this method after processing a batch of records when you want at-least-once delivery. To commit a single specific offset, use CommitOffset instead.

**Example**

```pascal
oKafka.CommitSync;
```

### CommitOffset

Commits a specific offset for a topic/partition in the consumer group.

```pascal
procedure CommitOffset(const aTopic: string; aPartition: Integer; aOffset: Int64);
```

```cpp
void __fastcall CommitOffset(const UnicodeString aTopic, int aPartition, long long aOffset);
```

**Remarks**

Commits an explicit offset for a single topic and partition in the current consumer group. Use this method when you manage offsets manually and want full control over the position from which the group resumes, rather than committing the last consumed offsets with CommitSync. The committed value is the offset of the next record to read.

**Example**

```pascal
oKafka.CommitOffset('my-topic', 0, 42);
```

### FetchMessages

Reads records from a topic/partition starting at an offset, without a consumer group.

```pascal
function FetchMessages(const aTopic: string; aPartition: Integer; aOffset: Int64; aMaxBytes: Integer = 0): TsgcKafkaMessages;
```

```cpp
TsgcKafkaMessages * __fastcall FetchMessages(const UnicodeString aTopic, int aPartition, long long aOffset, int aMaxBytes = 0);
```

**Remarks**

Reads records directly from a topic and partition starting at the given offset, without joining a consumer group and without affecting any committed offsets. This is useful for one-off reads or for replaying a known range of records. The records are returned as a TsgcKafkaMessages list; the caller owns the returned object and must free it.

**Example**

```pascal
var
  oMessages: TsgcKafkaMessages;
  i: Integer;
begin
  oMessages := oKafka.FetchMessages('my-topic', 0, 0);
  try
    for i := 0 to oMessages.Count - 1 do
      ShowMessage(oMessages.GetValueString(i));
  finally
    oMessages.Free;
  end;
end;
```

### GetCommittedOffset

Returns the last committed offset for the current consumer group on a topic/partition, or -1 if none.

```pascal
function GetCommittedOffset(const aTopic: string; aPartition: Integer): Int64;
```

```cpp
long long __fastcall GetCommittedOffset(const UnicodeString aTopic, int aPartition);
```

**Remarks**

Returns the last offset committed by the current consumer group for the given topic/partition. If the consumer group has never committed an offset for that topic/partition, the method returns -1.

**Example**

```pascal
vOff := oKafka.GetCommittedOffset('my-topic', 0);
if vOff = -1 then
  // no committed offset for this consumer group
```

### GetLatestOffset

Returns the latest (next) offset of a topic/partition (the high watermark).

```pascal
function GetLatestOffset(const aTopic: string; aPartition: Integer): Int64;
```

```cpp
long long __fastcall GetLatestOffset(const UnicodeString aTopic, int aPartition);
```

**Remarks**

The latest offset is the high watermark, the offset that will be assigned to the next message produced to the topic/partition. The difference between this value and the committed offset indicates the consumer lag.

**Example**

```pascal
vOff := oKafka.GetLatestOffset('my-topic', 0);
```

### GetEarliestOffset

Returns the earliest (oldest) available offset of a topic/partition.

```pascal
function GetEarliestOffset(const aTopic: string; aPartition: Integer): Int64;
```

```cpp
long long __fastcall GetEarliestOffset(const UnicodeString aTopic, int aPartition);
```

**Remarks**

The earliest offset is the oldest message offset still retained by the broker for the given topic/partition. Messages older than this offset have already been removed by the broker's retention policy.

**Example**

```pascal
vOff := oKafka.GetEarliestOffset('my-topic', 0);
```

### CreateTopic

Creates a topic on the Kafka cluster.

```pascal
procedure CreateTopic(const aTopicName: string; aNumPartitions: Integer = 1; aReplicationFactor: Integer = 1);
```

```cpp
void __fastcall CreateTopic(const UnicodeString aTopicName, int aNumPartitions = 1, int aReplicationFactor = 1);
```

**Remarks**

Sends a CreateTopics request to the broker. The replication factor must not exceed the number of available brokers in the cluster.

**Example**

```pascal
oKafka.CreateTopic('my-topic', 1, 1);
```

### DeleteTopic

Deletes a topic from the Kafka cluster.

```pascal
procedure DeleteTopic(const aTopicName: string);
```

```cpp
void __fastcall DeleteTopic(const UnicodeString aTopicName);
```

**Remarks**

Sends a DeleteTopics request to the broker. Topic deletion must be enabled on the broker (delete.topic.enable) for this operation to take effect.

**Example**

```pascal
oKafka.DeleteTopic('my-topic');
```

### GetMetadata

Requests cluster and topic metadata (brokers, partitions, leaders).

```pascal
function GetMetadata(const aTopics: array of string): TsgcKafkaMetadataResponse;
```

```cpp
TsgcKafkaMetadataResponse * __fastcall GetMetadata(const UnicodeString *aTopics, const NativeInt aTopics_High);
```

**Remarks**

Returns a TsgcKafkaMetadataResponse describing the cluster, including the list of brokers, the partitions of each topic and the partition leaders. This information is used by the client to route produce and fetch requests to the correct broker.

**Example**

```pascal
oMeta := oKafka.GetMetadata(['my-topic']);
// pass [] for all topics
oMeta := oKafka.GetMetadata([]);
```

### ListGroups

Lists the consumer groups known to the broker.

```pascal
function ListGroups: TsgcKafkaListGroupsResponse;
```

```cpp
TsgcKafkaListGroupsResponse __fastcall ListGroups();
```

**Remarks**

Returns a TsgcKafkaListGroupsResponse containing the consumer groups currently known to the broker. Use DescribeGroups to obtain detailed information about a specific group.

**Example**

```pascal
oGroups := oKafka.ListGroups;
```

### DescribeGroups

Returns detailed information about the given consumer groups.

```pascal
function DescribeGroups(const aGroupIds: array of string): TsgcKafkaDescribeGroupsResponse;
```

```cpp
TsgcKafkaDescribeGroupsResponse __fastcall DescribeGroups(const UnicodeString *aGroupIds, const NativeInt aGroupIds_High);
```

**Remarks**

Returns a TsgcKafkaDescribeGroupsResponse with detailed information about each requested consumer group, including its state, protocol, members and partition assignments. Use ListGroups first to discover the available group identifiers.

**Example**

```pascal
oGroups := oKafka.DescribeGroups(['my-consumer-group']);
```

### GetApiVersions

Returns the API versions supported by the broker.

```pascal
function GetApiVersions: TsgcKafkaApiVersionsResponse;
```

```cpp
TsgcKafkaApiVersionsResponse __fastcall GetApiVersions();
```

**Remarks**

Returns a TsgcKafkaApiVersionsResponse listing the API keys and the minimum and maximum versions of each protocol request supported by the broker. The client uses this information to negotiate a compatible protocol version for subsequent requests.

**Example**

```pascal
oVersions := oKafka.GetApiVersions;
```

