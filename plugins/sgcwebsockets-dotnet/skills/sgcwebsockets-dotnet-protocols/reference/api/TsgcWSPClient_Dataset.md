# TsgcWSPClient_Dataset

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool ApplyUpdates { get; set; }` | `bool` |
| `bool AutoEscapeText { get; set; }` | `bool` |
| `bool AutoSubscribe { get; set; }` | `bool` |
| `TsgcWSProtocol_Broker_Client Broker { get; set; }` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `DataTable DataSet { get; set; }` | `DataTable` |
| `bool EncodeBase64 { get; set; }` | `bool` |
| `TsgcWSDatasetFormatSettings FormatSettings { get; set; }` | [TsgcWSDatasetFormatSettings](../types/TsgcWSDatasetFormatSettings.md) |
| `string Guid { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool NotifyUpdates { get; set; }` | `bool` |
| `string Protocol { get; }` | `string` |
| `TsgcWSQoS_Options QoS { get; set; }` | [TsgcWSQoS_Options](../types/TsgcWSQoS_Options.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `List<string> Subscriptions { get; set; }` | `List<string>` |
| `TwsDatasetUpdateMode UpdateMode { get; set; }` | [TwsDatasetUpdateMode](../types/TwsDatasetUpdateMode.md) |
| `string Version { get; }` | `string` |
| `TsgcWSMessage WSMessage { get; set; }` | [TsgcWSMessage](../types/TsgcWSMessage.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnAcknowledgment` | [TsgcWSAcknowledgment](../types/TsgcWSAcknowledgment.md) |
| `OnAfterDeleteRecord` | [TsgcWSAfterRecordEvent](../types/TsgcWSAfterRecordEvent.md) |
| `OnAfterNewRecord` | [TsgcWSAfterRecordEvent](../types/TsgcWSAfterRecordEvent.md) |
| `OnAfterSynchronize` | `EventHandler` |
| `OnAfterUpdateRecord` | [TsgcWSAfterRecordEvent](../types/TsgcWSAfterRecordEvent.md) |
| `OnBeforeDatasetUpdate` | [TsgcWSBeforeDatasetUpdateEvent](../types/TsgcWSBeforeDatasetUpdateEvent.md) |
| `OnBeforeDeleteRecord` | [TsgcWSBeforeRecordEvent](../types/TsgcWSBeforeRecordEvent.md) |
| `OnBeforeNewRecord` | [TsgcWSBeforeRecordEvent](../types/TsgcWSBeforeRecordEvent.md) |
| `OnBeforeSynchronize` | `EventHandler` |
| `OnBeforeUpdateRecord` | [TsgcWSBeforeRecordEvent](../types/TsgcWSBeforeRecordEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnEvent` | [TsgcWSCustomEvent](../types/TsgcWSCustomEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnMetaData` | [TsgcWSMetaDataEvent](../types/TsgcWSMetaDataEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnRPCError` | [TsgcWSRPCErrorEvent](../types/TsgcWSRPCErrorEvent.md) |
| `OnRPCResult` | [TsgcWSRPCResultEvent](../types/TsgcWSRPCResultEvent.md) |
| `OnRawMessage` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |
| `OnSession` | [TsgcWSSessionEvent](../types/esegece.sgcWebSockets.TsgcWSSessionEvent.md) |
| `OnSubscription` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) |
| `OnUnSubscription` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Broadcast(string aText, string aChannel, string aGuid)` | `void` |
| `void Commit(string aChannel)` | `void` |
| `void Dispose()` | `void` |
| `void EnterCS()` | `void` |
| `long GetLastOffset(string aChannel)` | `long` |
| `void GetMetaData()` | `void` |
| `string GetRPCMethodById(string aId)` | `string` |
| `string GetRPCParamsById(string aId)` | `string` |
| `void GetSession()` | `void` |
| `void LeaveCS()` | `void` |
| `void Notify(string aMethod, string aParams, string aGuid, TwsQueue aQueue)` | `void` |
| `void NotifyDelete()` | `void` |
| `void NotifyDelete(DataRow aRow)` | `void` |
| `void NotifyNew()` | `void` |
| `void NotifyNew(DataRow aRow)` | `void` |
| `void NotifyUpdate()` | `void` |
| `void NotifyUpdate(DataRow aRow)` | `void` |
| `void Publish(string aText, string aChannel, string aGuid, TwsQueue aQueue)` | `void` |
| `void QueueClear()` | `void` |
| `void RPC(string aId, string aMethod, string aParams, string aGuid, TwsQueue aQueue)` | `void` |
| `void ResetOffsets()` | `void` |
| `void RollBack(string aChannel)` | `void` |
| `void SetLastOffset(string aChannel, long aOffset)` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void StartTransaction(string aChannel)` | `void` |
| `void Subscribe(string aChannel, string aGuid)` | `void` |
| `void Subscribe(string aChannel, long aSinceOffset, string aGuid)` | `void` |
| `void Subscribe_all()` | `void` |
| `void Synchronize()` | `void` |
| `void UnSubscribe(string aChannel, string aGuid)` | `void` |
| `void UnSubscribeAll(string aGuid)` | `void` |
| `void UnSubscribe_all()` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

