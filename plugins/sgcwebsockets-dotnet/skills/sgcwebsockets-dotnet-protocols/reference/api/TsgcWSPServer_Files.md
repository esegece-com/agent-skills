# TsgcWSPServer_Files

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSFilesServer_Options Files { get; set; }` | [TsgcWSFilesServer_Options](../types/TsgcWSFilesServer_Options.md) |
| `string Guid { get; set; }` | `string` |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcTCPComponent_Server Server { get; set; }` | [TsgcTCPComponent_Server](../types/TsgcTCPComponent_Server.md) |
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
| `OnFileBeforeSent` | [TsgcWSPFiles_OnFileBefore](../types/TsgcWSPFiles_OnFileBefore.md) |
| `OnFileReceived` | [TsgcWSPFiles_OnFile](../types/TsgcWSPFiles_OnFile.md) |
| `OnFileReceivedAuthorization` | [TsgcWSPFiles_OnFileAuthorization](../types/TsgcWSPFiles_OnFileAuthorization.md) |
| `OnFileReceivedError` | [TsgcWSPFiles_OnFileError](../types/TsgcWSPFiles_OnFileError.md) |
| `OnFileReceivedFragment` | [TsgcWSPFiles_OnFileFragment](../types/TsgcWSPFiles_OnFileFragment.md) |
| `OnFileSent` | [TsgcWSPFiles_OnFile](../types/TsgcWSPFiles_OnFile.md) |
| `OnFileSentAcknowledgment` | [TsgcWSPFiles_OnFile](../types/TsgcWSPFiles_OnFile.md) |
| `OnFileSentError` | [TsgcWSPFiles_OnFileError](../types/TsgcWSPFiles_OnFileError.md) |
| `OnFileSentFragmentRequest` | [TsgcWSPFiles_OnFileFragmentRequest](../types/TsgcWSPFiles_OnFileFragmentRequest.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnRawMessage` | [TsgcWSP_OnRawMessage](../types/TsgcWSP_OnRawMessage.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void BroadcastFile(string aFileName, string aData, string aChannel, string aExclude, string aInclude, string aFileId)` | `void` |
| `void SendFile(string aGuid, string aFileName)` | `void` |
| `void Subscribe(string aChannel, string aGuid)` | `void` |
| `void UnSubscribe(string aChannel, string aGuid)` | `void` |
| `void WriteData(string aText)` | `void` |

