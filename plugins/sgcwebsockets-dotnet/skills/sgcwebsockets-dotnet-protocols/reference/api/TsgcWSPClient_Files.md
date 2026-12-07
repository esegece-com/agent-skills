# TsgcWSPClient_Files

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
| `TsgcWSFileStreams FileReceivedStreams { get; set; }` | [TsgcWSFileStreams](../types/TsgcWSFileStreams.md) |
| `TsgcWSFileStreams FileSentStreams { get; set; }` | [TsgcWSFileStreams](../types/TsgcWSFileStreams.md) |
| `TsgcWSFilesClient_Options Files { get; set; }` | [TsgcWSFilesClient_Options](../types/TsgcWSFilesClient_Options.md) |
| `string Guid { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `string Protocol { get; }` | `string` |
| `bool QueueMessages { get; set; }` | `bool` |
| `List<string> Subscriptions { get; set; }` | `List<string>` |
| `string Version { get; }` | `string` |
| `TsgcWSMessageFile WSMessageFile { get; set; }` | [TsgcWSMessageFile](../types/TsgcWSMessageFile.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFileBeforeSent` | [TsgcWSFileBeforeEvent](../types/TsgcWSFileBeforeEvent.md) |
| `OnFileReceived` | [TsgcWSFileEvent](../types/TsgcWSFileEvent.md) |
| `OnFileReceivedAuthorization` | [TsgcWSFileAuthorizationEvent](../types/TsgcWSFileAuthorizationEvent.md) |
| `OnFileReceivedError` | [TsgcWSFileErrorEvent](../types/TsgcWSFileErrorEvent.md) |
| `OnFileReceivedFragment` | [TsgcWSFileFragmentEvent](../types/TsgcWSFileFragmentEvent.md) |
| `OnFileSent` | [TsgcWSFileEvent](../types/TsgcWSFileEvent.md) |
| `OnFileSentAcknowledgment` | [TsgcWSFileEvent](../types/TsgcWSFileEvent.md) |
| `OnFileSentError` | [TsgcWSFileErrorEvent](../types/TsgcWSFileErrorEvent.md) |
| `OnFileSentFragmentRequest` | [TsgcWSFileFragmentRequestEvent](../types/TsgcWSFileFragmentRequestEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnRawMessage` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |
| `OnSubscription` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) |
| `OnUnSubscription` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `void EnterCS()` | `void` |
| `void LeaveCS()` | `void` |
| `void QueueClear()` | `void` |
| `void SendFile(string aFileName, int aSize, TwsQoS aQoS, string aData, string aFileId)` | `void` |
| `void SendFile(string aFileName)` | `void` |
| `void SendFile(string aFileName, string aData, string aFileId)` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void Subscribe(string aChannel, string aGuid)` | `void` |
| `void UnSubscribe(string aChannel, string aGuid)` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

