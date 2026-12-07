# TsgcWSPServer_Files

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSProtocol_Broker_Server Broker { get; set; }` | [TsgcWSProtocol_Broker_Server](../types/TsgcWSProtocol_Broker_Server.md) |
| `TsgcWSFileStreams FileReceivedStreams { get; set; }` | [TsgcWSFileStreams](../types/TsgcWSFileStreams.md) |
| `TsgcWSFileStreams FileSentStreams { get; set; }` | [TsgcWSFileStreams](../types/TsgcWSFileStreams.md) |
| `TsgcWSFilesServer_Options Files { get; set; }` | [TsgcWSFilesServer_Options](../types/TsgcWSFilesServer_Options.md) |
| `string Guid { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `string Protocol { get; }` | `string` |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcWSComponent_Server Server { get; set; }` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) |
| `TsgcQueueListChannels Subscriptions { get; set; }` | [TsgcQueueListChannels](../types/TsgcQueueListChannels.md) |
| `bool UseMatchesMask { get; set; }` | `bool` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeSubscription` | [TsgcWSBeforeSubscriptionEvent](../types/TsgcWSBeforeSubscriptionEvent.md) |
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
| `void BroadcastFile(string aFileName, int aSize, string aData, string aChannel, string Exclude, string Include, string aFileId)` | `void` |
| `void BroadcastFile(string aFileName, int aSize, string aData, TwsQoS aQoS, string aChannel, string Exclude, string Include, string aFileId)` | `void` |
| `void BroadcastFile(string aFileName, string aData, string aChannel, string Exclude, string Include, string aFileId)` | `void` |
| `void Dispose()` | `void` |
| `void EnterCS()` | `void` |
| `void LeaveCS()` | `void` |
| `void QueueClear()` | `void` |
| `void SendFile(string aGuid, string aFileName, int aSize, TwsQoS aQoS, string aData, string aFileId)` | `void` |
| `void SendFile(string aGuid, string aFileName)` | `void` |
| `void SendFile(string aGuid, string aFileName, string aData, string aFileId)` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `bool WriteData(string aGuid, string aMessage)` | `bool` |

