# TsgcWSPClient_Dataset

unit: sgcWebSocket_Protocols
Edition: Professional

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Client: TsgcWSComponent_WSClient` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | `__property TsgcWSComponent_WSClient * Client;` | WebSocket client component used as transport for the Dataset subprotocol. |
| `DataSet: TDataSet` | `TDataSet` | `__property TDataSet * DataSet;` | TDataSet instance that the component keeps in sync with the server. |
| `Broker: TsgcWSProtocol_Broker_Client` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | `__property TsgcWSProtocol_Broker_Client * Broker;` | Optional TsgcWSPClient_Broker that lets several subprotocols share a single WebSocket connection instead of each subprotocol owning its own Client. |
| `AutoEscapeText: Boolean` | `Boolean` | `__property bool AutoEscapeText;` | Automatically escape/unescape reserved characters inside string field values. |
| `EncodeBase64: Boolean` | `Boolean` | `__property bool EncodeBase64;` | Encode string field values in Base64 before sending them over the wire. |
| `AutoSubscribe: Boolean` | `Boolean` | `__property bool AutoSubscribe;` | Subscribe automatically to the internal Dataset channels after connecting. |
| `NotifyUpdates: Boolean` | `Boolean` | `__property bool NotifyUpdates;` | Send a message to the server each time the local Dataset changes. |
| `ApplyUpdates: Boolean` | `Boolean` | `__property bool ApplyUpdates;` | Apply Dataset changes received from the server to the local Dataset. |
| `UpdateMode: TwsDatasetUpdateMode` | [TwsDatasetUpdateMode](../types/TwsDatasetUpdateMode.md) | `__property TwsDatasetUpdateMode UpdateMode;` | Selects which fields are sent on update: all, changed, or full refresh. |
| `QoS: TsgcWSQoS_Options` | [TsgcWSQoS_Options](../types/TsgcWSQoS_Options.md) | `__property TsgcWSQoS_Options * QoS;` | Quality of Service options (Level, Interval, Timeout) for acknowledged delivery. |
| `FormatSettings: TsgcWSDatasetFormatSettings` | [TsgcWSDatasetFormatSettings](../types/TsgcWSDatasetFormatSettings.md) | `__property TsgcWSDatasetFormatSettings * FormatSettings;` | Shared format settings used to serialize numeric and date/time fields. |
| `Guid: String` | `String` | `__property UnicodeString Guid;` | Unique identifier used to route messages to a specific protocol instance. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only subprotocol version string. |
| `WSMessage: TsgcWSMessage` | [TsgcWSMessage](../types/TsgcWSMessage.md) | `__property TsgcWSMessage * WSMessage;` |  |
| `Subscriptions: TStringList` | `TStringList` | `__property TStringList * Subscriptions;` |  |
| `Protocol: string (read-only)` | `string` | `__property UnicodeString Protocol /* read-only */;` |  |
| `MsgType: TwsProtocolMessage` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | `__property TwsProtocolMessage MsgType;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` | Fires after the WebSocket handshake completes and the Dataset subprotocol is initialized. |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` | Fires when the connection is closed, reporting the close code. |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` | Fires when a plain text message arrives on the sgc channel. |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` | Fires when a binary frame arrives; payload is delivered as a TMemoryStream. |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` | Fires for fragmented WebSocket frames, exposing OpCode and continuation flag. |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` | Fires when the server or transport reports an error string. |
| `OnSubscription: TsgcWSSubscriptionEvent` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | `__property TsgcWSSubscriptionEvent OnSubscription;` | Fires when the client has been subscribed to a channel. |
| `OnUnSubscription: TsgcWSSubscriptionEvent` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | `__property TsgcWSSubscriptionEvent OnUnSubscription;` | Fires when the client has been unsubscribed from a channel. |
| `OnRawMessage: TsgcWSRawMessageEvent` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) | `__property TsgcWSRawMessageEvent OnRawMessage;` | Fires before the component parses a message; set Handled to True to suppress default processing. |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` | Fires when an unhandled exception occurs on the connection. |
| `OnBeforeNewRecord: TsgcWSBeforeRecordEvent` | [TsgcWSBeforeRecordEvent](../types/TsgcWSBeforeRecordEvent.md) | `__property TsgcWSBeforeRecordEvent OnBeforeNewRecord;` | Fires before a new record received from the server is inserted in the local Dataset. |
| `OnBeforeUpdateRecord: TsgcWSBeforeRecordEvent` | [TsgcWSBeforeRecordEvent](../types/TsgcWSBeforeRecordEvent.md) | `__property TsgcWSBeforeRecordEvent OnBeforeUpdateRecord;` | Fires before an update received from the server is applied to the local Dataset. |
| `OnBeforeDeleteRecord: TsgcWSBeforeRecordEvent` | [TsgcWSBeforeRecordEvent](../types/TsgcWSBeforeRecordEvent.md) | `__property TsgcWSBeforeRecordEvent OnBeforeDeleteRecord;` | Fires before a delete received from the server is applied to the local Dataset. |
| `OnAfterNewRecord: TsgcWSAfterRecordEvent` | [TsgcWSAfterRecordEvent](../types/TsgcWSAfterRecordEvent.md) | `__property TsgcWSAfterRecordEvent OnAfterNewRecord;` | Fires after a new record received from the server has been inserted in the local Dataset. |
| `OnAfterUpdateRecord: TsgcWSAfterRecordEvent` | [TsgcWSAfterRecordEvent](../types/TsgcWSAfterRecordEvent.md) | `__property TsgcWSAfterRecordEvent OnAfterUpdateRecord;` | Fires after an update received from the server has been applied to the local Dataset. |
| `OnAfterDeleteRecord: TsgcWSAfterRecordEvent` | [TsgcWSAfterRecordEvent](../types/TsgcWSAfterRecordEvent.md) | `__property TsgcWSAfterRecordEvent OnAfterDeleteRecord;` | Fires after a delete received from the server has been applied to the local Dataset. |
| `OnBeforeDatasetUpdate: TsgcWSBeforeDatasetUpdateEvent` | [TsgcWSBeforeDatasetUpdateEvent](../types/TsgcWSBeforeDatasetUpdateEvent.md) | `__property TsgcWSBeforeDatasetUpdateEvent OnBeforeDatasetUpdate;` | Fires before any Dataset message from the server is applied locally; set Handled to skip it. |
| `OnBeforeSynchronize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeSynchronize;` | Fires when the server announces the start of a Synchronize batch. |
| `OnAfterSynchronize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterSynchronize;` | Fires when the server signals that the Synchronize batch has ended. |
| `OnMetaData: TsgcWSMetaDataEvent` | [TsgcWSMetaDataEvent](../types/TsgcWSMetaDataEvent.md) | `__property TsgcWSMetaDataEvent OnMetaData;` | Fires when the server answers a GetMetaData request with the Dataset field definitions. |
| `OnRPCResult: TsgcWSRPCResultEvent` | [TsgcWSRPCResultEvent](../types/TsgcWSRPCResultEvent.md) | `__property TsgcWSRPCResultEvent OnRPCResult;` | Fires when the server returns a successful RPC response. |
| `OnRPCError: TsgcWSRPCErrorEvent` | [TsgcWSRPCErrorEvent](../types/TsgcWSRPCErrorEvent.md) | `__property TsgcWSRPCErrorEvent OnRPCError;` | Fires when the server returns an error response to an RPC request. |
| `OnEvent: TsgcWSCustomEvent` | [TsgcWSCustomEvent](../types/TsgcWSCustomEvent.md) | `__property TsgcWSCustomEvent OnEvent;` | Fires when a message is received on a subscribed channel. |
| `OnAcknowledgment: TsgcWSAcknowledgment` | [TsgcWSAcknowledgment](../types/TsgcWSAcknowledgment.md) | `__property TsgcWSAcknowledgment OnAcknowledgment;` | Fires when the server acknowledges receipt of a QoS 1 or 2 message. |
| `OnSession: TsgcWSSessionEvent` | [TsgcWSSessionEvent](../types/TsgcWSSessionEvent.md) | `__property TsgcWSSessionEvent OnSession;` | Fires after a successful connection or GetSession request with the assigned session Guid. |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
procedure Subscribe_all;
procedure UnSubscribe_all;
procedure Synchronize;
procedure GetMetaData;
procedure WriteData(const aText: String);
procedure Subscribe(const aChannel: String; const aGuid: String = '');
procedure UnSubscribe(const aChannel: String; const aGuid: String = '');
procedure UnSubscribeAll(const aGuid: String = '');
procedure Broadcast(const aText: String; const aChannel: String = ''; const aGuid: String = '');
procedure RPC(const aId, aMethod: string; const aParams: string = ''; const aGuid: String = ''; const aQueue: TwsQueue = queueLevel0);
procedure Notify(const aMethod: string; const aParams: string = ''; const aGuid: String = ''; const aQueue: TwsQueue = queueLevel0);
procedure Publish(const aText, aChannel: String; const aGuid: String = ''; const aQueue: TwsQueue = queueLevel0);
procedure GetSession;
procedure StartTransaction(const aChannel: string = '');
procedure Commit(const aChannel: string = '');
procedure RollBack(const aChannel: string = '');
function GetRPCMethodById(const aId: String): string;
function GetRPCParamsById(const aId: String): string;
function GetLastOffset(const aChannel: String): Int64;
procedure SetLastOffset(const aChannel: String; aOffset: Int64);
procedure ResetOffsets;
procedure BeforeDestruction;
procedure EnterCS;
procedure LeaveCS;
procedure QueueClear;
```

C++Builder

```cpp
void __fastcall Subscribe_all();
void __fastcall UnSubscribe_all();
void __fastcall Synchronize();
void __fastcall GetMetaData();
void __fastcall WriteData(const UnicodeString aText);
void __fastcall Subscribe(const UnicodeString aChannel, const UnicodeString aGuid = '');
void __fastcall UnSubscribe(const UnicodeString aChannel, const UnicodeString aGuid = '');
void __fastcall UnSubscribeAll(const UnicodeString aGuid = '');
void __fastcall Broadcast(const UnicodeString aText, const UnicodeString aChannel = '', const UnicodeString aGuid = '');
void __fastcall RPC(const UnicodeString aId, const UnicodeString aMethod, const UnicodeString aParams = '', const UnicodeString aGuid = '', const TwsQueue aQueue = queueLevel0);
void __fastcall Notify(const UnicodeString aMethod, const UnicodeString aParams = '', const UnicodeString aGuid = '', const TwsQueue aQueue = queueLevel0);
void __fastcall Publish(const UnicodeString aText, const UnicodeString aChannel, const UnicodeString aGuid = '', const TwsQueue aQueue = queueLevel0);
void __fastcall GetSession();
void __fastcall StartTransaction(const UnicodeString aChannel = '');
void __fastcall Commit(const UnicodeString aChannel = '');
void __fastcall RollBack(const UnicodeString aChannel = '');
UnicodeString __fastcall GetRPCMethodById(const UnicodeString aId);
UnicodeString __fastcall GetRPCParamsById(const UnicodeString aId);
long long __fastcall GetLastOffset(const UnicodeString aChannel);
void __fastcall SetLastOffset(const UnicodeString aChannel, long long aOffset);
void __fastcall ResetOffsets();
void __fastcall BeforeDestruction();
void __fastcall EnterCS();
void __fastcall LeaveCS();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `Subscribe_all` | Subscribes to the three internal Dataset channels (new, update, delete). |
| `UnSubscribe_all` | Unsubscribes from the three internal Dataset channels (new, update, delete). |
| `Synchronize` | Requests the full Dataset content from the server to refresh the local copy. |
| `WriteData` | Sends a plain text message to the server using the sgc message envelope. |
| `Subscribe` | Subscribes the client to a custom channel. |
| `UnSubscribe` | Unsubscribes the client from a custom channel. |
| `UnSubscribeAll` | Unsubscribes the client from all active channel subscriptions. |
| `Broadcast` | Broadcasts a message to all connected clients, optionally filtered by channel. |
| `RPC` | Sends a remote procedure call request and awaits a Result or Error response. |
| `Notify` | Sends a one-way notification to the server that does not expect a response. |
| `Publish` | Publishes a message to all clients subscribed to a channel. |
| `StartTransaction` | Begins a new transaction; subsequent messages are queued until Commit or RollBack. |
| `Commit` | Commits the current transaction so the server processes all queued messages. |
| `RollBack` | Rolls back the current transaction and discards all queued messages on the server. |

