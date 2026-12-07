# TsgcWSPClient_Kafka

unit: sgcWebSocket_Protocols
Edition: Standard

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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
function GetMetadata(const aTopics: array of string) : TsgcKafkaMetadataResponse;
function ListGroups: TsgcKafkaListGroupsResponse;
function DescribeGroups(const aGroupIds: array of string) : TsgcKafkaDescribeGroupsResponse;
function GetApiVersions: TsgcKafkaApiVersionsResponse;
procedure DoKafkaConnectEvent;
procedure DoKafkaDisconnectEvent(aCode: Integer);
procedure DoKafkaMessageEvent(const aMessage: TsgcKafkaMessage);
procedure DoKafkaErrorEvent(const aErrorCode: Integer; const aErrorMessage: string);
procedure DoKafkaRebalanceEvent(const aGroupId, aMemberId: string; aGenerationId: Integer);
procedure DoKafkaProduceEvent(const aTopic: string; aPartition: Integer; aOffset: Int64; aErrorCode: SmallInt);
procedure WriteData(const aText: String);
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

