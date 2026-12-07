# TsgcWSPServer_Files

unit: sgcWebSocket_Protocols
Edition: Professional

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

This is the Server Files Protocol Component.

This is the Server Files Protocol Component. You need to drop this component in the form and select a TsgcWebSocketServer Component using Server Property.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Server: TsgcWSComponent_Server` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) | `__property TsgcWSComponent_Server * Server;` | WebSocket server component hosting this Files subprotocol. |
| `Broker: TsgcWSProtocol_Broker_Server` | [TsgcWSProtocol_Broker_Server](../types/TsgcWSProtocol_Broker_Server.md) | `__property TsgcWSProtocol_Broker_Server * Broker;` | Optional TsgcWSPServer_Broker that lets several server-side subprotocols share a single WebSocket server instead of each subprotocol owning its own Server. |
| `Files: TsgcWSFilesServer_Options` | [TsgcWSFilesServer_Options](../types/TsgcWSFilesServer_Options.md) | `__property TsgcWSFilesServer_Options * Files;` | File transfer options: buffer size, save directory, QoS and disconnect clean-up flags. |
| `Guid: String` | `String` | `__property UnicodeString Guid;` | Unique identifier used to namespace channels handled by this subprotocol instance. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only component version string. |
| `FileReceivedStreams: TsgcWSFileStreams` | [TsgcWSFileStreams](../types/TsgcWSFileStreams.md) | `__property TsgcWSFileStreams * FileReceivedStreams;` |  |
| `FileSentStreams: TsgcWSFileStreams` | [TsgcWSFileStreams](../types/TsgcWSFileStreams.md) | `__property TsgcWSFileStreams * FileSentStreams;` |  |
| `Subscriptions: TsgcQueueListChannels` | [TsgcQueueListChannels](../types/TsgcQueueListChannels.md) | `__property TsgcQueueListChannels * Subscriptions;` |  |
| `UseMatchesMask: Boolean` | `Boolean` | `__property bool UseMatchesMask;` |  |
| `Protocol: string (read-only)` | `string` | `__property UnicodeString Protocol /* read-only */;` |  |
| `MsgType: TwsProtocolMessage` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | `__property TwsProtocolMessage MsgType;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` | Fired when a client successfully connects to the server. |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` | Fired when a client disconnects from the server. |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` | Fired when a plain text message is received from a client over the Files subprotocol. |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` | Fired when a raw binary frame is received from a client. |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` | Fired when a fragmented WebSocket frame is received from a client. |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` | Fired when a protocol-level error is reported for a connection. |
| `OnRawMessage: TsgcWSRawMessageEvent` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) | `__property TsgcWSRawMessageEvent OnRawMessage;` | Fired before the subprotocol parses a text message, allowing custom handling. |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` | Fired when an unhandled exception is raised while processing a connection. |
| `OnBeforeSubscription: TsgcWSBeforeSubscriptionEvent` | [TsgcWSBeforeSubscriptionEvent](../types/TsgcWSBeforeSubscriptionEvent.md) | `__property TsgcWSBeforeSubscriptionEvent OnBeforeSubscription;` | Fired before a client is subscribed to a channel, allowing the server to accept or reject the subscription. |
| `OnSubscription: TsgcWSSubscriptionEvent` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | `__property TsgcWSSubscriptionEvent OnSubscription;` | Fired after a client has been successfully subscribed to a channel. |
| `OnUnSubscription: TsgcWSSubscriptionEvent` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | `__property TsgcWSSubscriptionEvent OnUnSubscription;` | Fired after a client has been unsubscribed from a channel. |
| `OnFileReceivedAuthorization: TsgcWSFileAuthorizationEvent` | [TsgcWSFileAuthorizationEvent](../types/TsgcWSFileAuthorizationEvent.md) | `__property TsgcWSFileAuthorizationEvent OnFileReceivedAuthorization;` | Fired before an incoming file is accepted, allowing authorization and rename of the destination file. |
| `OnFileReceived: TsgcWSFileEvent` | [TsgcWSFileEvent](../types/TsgcWSFileEvent.md) | `__property TsgcWSFileEvent OnFileReceived;` | Fired when a file has been successfully received from a client. |
| `OnFileReceivedError: TsgcWSFileErrorEvent` | [TsgcWSFileErrorEvent](../types/TsgcWSFileErrorEvent.md) | `__property TsgcWSFileErrorEvent OnFileReceivedError;` | Fired when an error occurs while receiving a file from a client. |
| `OnFileReceivedFragment: TsgcWSFileFragmentEvent` | [TsgcWSFileFragmentEvent](../types/TsgcWSFileFragmentEvent.md) | `__property TsgcWSFileFragmentEvent OnFileReceivedFragment;` | Fired when a fragment of a file is received; useful to report progress and allow cancellation. |
| `OnFileBeforeSent: TsgcWSFileBeforeEvent` | [TsgcWSFileBeforeEvent](../types/TsgcWSFileBeforeEvent.md) | `__property TsgcWSFileBeforeEvent OnFileBeforeSent;` | Fired before a file is sent, allowing inspection and customization of the outgoing file metadata. |
| `OnFileSentFragmentRequest: TsgcWSFileFragmentRequestEvent` | [TsgcWSFileFragmentRequestEvent](../types/TsgcWSFileFragmentRequestEvent.md) | `__property TsgcWSFileFragmentRequestEvent OnFileSentFragmentRequest;` | Fired when the receiver requests the next fragment under QoS Level 2; allows cancelling the transfer. |
| `OnFileSentAcknowledgment: TsgcWSFileEvent` | [TsgcWSFileEvent](../types/TsgcWSFileEvent.md) | `__property TsgcWSFileEvent OnFileSentAcknowledgment;` | Fired when the receiver acknowledges a sent fragment under QoS Level 1 or 2. |
| `OnFileSent: TsgcWSFileEvent` | [TsgcWSFileEvent](../types/TsgcWSFileEvent.md) | `__property TsgcWSFileEvent OnFileSent;` | Fired when a file has been successfully delivered to the client. |
| `OnFileSentError: TsgcWSFileErrorEvent` | [TsgcWSFileErrorEvent](../types/TsgcWSFileErrorEvent.md) | `__property TsgcWSFileErrorEvent OnFileSentError;` | Fired when an error occurs while sending a file to a client. |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
function WriteData(aGuid, aMessage: string): Boolean;
procedure SendFile(aGuid, aFileName: string; aSize: Integer; aQoS: TwsQoS; aData: String; aFileId: String = '');
procedure SendFile(aGuid, aFileName: string);
procedure SendFile(aGuid, aFileName, aData: string; aFileId: String = '');
procedure BroadcastFile(aFileName: string; aSize: Integer; aData: string; aChannel: string = ''; Exclude: String = ''; Include: String = ''; aFileId: String = '');
procedure BroadcastFile(aFileName: string; aSize: Integer; aData: string; aQoS: TwsQoS; aChannel: string = ''; Exclude: String = ''; Include: String = ''; aFileId: String = '');
procedure BroadcastFile(aFileName: string; aData: string = ''; aChannel: string = ''; Exclude: String = ''; Include: String = ''; aFileId: String = '');
procedure EnterCS;
procedure LeaveCS;
procedure BeforeDestruction;
procedure QueueClear;
```

C++Builder

```cpp
bool __fastcall WriteData(UnicodeString aGuid, UnicodeString aMessage);
void __fastcall SendFile(UnicodeString aGuid, UnicodeString aFileName, int aSize, TwsQoS aQoS, UnicodeString aData, UnicodeString aFileId = '');
void __fastcall SendFile(UnicodeString aGuid, UnicodeString aFileName);
void __fastcall SendFile(UnicodeString aGuid, UnicodeString aFileName, UnicodeString aData, UnicodeString aFileId = '');
void __fastcall BroadcastFile(UnicodeString aFileName, int aSize, UnicodeString aData, UnicodeString aChannel = '', UnicodeString Exclude = '', UnicodeString Include = '', UnicodeString aFileId = '');
void __fastcall BroadcastFile(UnicodeString aFileName, int aSize, UnicodeString aData, TwsQoS aQoS, UnicodeString aChannel = '', UnicodeString Exclude = '', UnicodeString Include = '', UnicodeString aFileId = '');
void __fastcall BroadcastFile(UnicodeString aFileName, UnicodeString aData = '', UnicodeString aChannel = '', UnicodeString Exclude = '', UnicodeString Include = '', UnicodeString aFileId = '');
void __fastcall EnterCS();
void __fastcall LeaveCS();
void __fastcall BeforeDestruction();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `WriteData` | Sends a plain text message to a connected client wrapped in the Files subprotocol envelope. |
| `SendFile` | Sends a file to a single connected client identified by its connection guid. |
| `BroadcastFile` | Broadcasts a file to every connected client, optionally filtered by channel, include and exclude lists. |

## Method details

### WriteData

Sends a plain text message to a connected client wrapped in the Files subprotocol envelope.

```pascal
function WriteData(aGuid, aMessage: string): Boolean;
```

```cpp
bool __fastcall WriteData(UnicodeString aGuid, UnicodeString aMessage);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGuid` | `string` | Guid of the target client connection. |
| `aMessage` | `string` | Text payload to deliver to the client. |

**Returns:** `True` when the message was queued for the connection; `False` when the target connection was not found. (`Boolean`)

**Remarks**

The text is wrapped in the Files subprotocol message envelope (method `message`) so it is surfaced to the client's `OnMessage` event rather than to the underlying `TsgcWebSocketServer`. Use this to send control or application-level notifications while a file transfer is in flight.

**Example**

```pascal
oFiles.WriteData(aConnection.Guid, 'transfer paused');
```

### SendFile

Sends a file to a single connected client identified by its connection guid.

```pascal
procedure SendFile(aGuid, aFileName: string; aSize: Integer; aQoS: TwsQoS; aData: String; aFileId: String = '');
procedure SendFile(aGuid, aFileName: string);
procedure SendFile(aGuid, aFileName, aData: string; aFileId: String = '');
```

```cpp
void __fastcall SendFile(UnicodeString aGuid, UnicodeString aFileName, int aSize, TwsQoS aQoS, UnicodeString aData, UnicodeString aFileId = '');
void __fastcall SendFile(UnicodeString aGuid, UnicodeString aFileName);
void __fastcall SendFile(UnicodeString aGuid, UnicodeString aFileName, UnicodeString aData, UnicodeString aFileId = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGuid` | `string` | Guid of the target client connection. |
| `aFileName` | `string` | Full path to the file that will be sent. |
| `aSize` | `Integer` | Size in bytes of every packet the file is chunked into. |
| `aQoS` | `TwsQoS` | Quality of service: `qosLevel0` (fire-and-forget), `qosLevel1` (acknowledged) or `qosLevel2` (acknowledged + fragment-requested). |
| `aData` | `String` | Optional user data travelling with the file header; forwarded to the receiver in the message metadata. |
| `aFileId` | `String` | Optional file identifier; auto-generated when left empty. |

**Remarks**

Full overload with explicit buffer size and QoS. For `qosLevel0` / `qosLevel1` the server streams the file to the client; for `qosLevel2` the server waits for the receiver to request fragments so interrupted transfers can be resumed.

Convenience overload that uses `Files.BufferSize` and `Files.QoS.Level` as defaults and sends the file with no accompanying user data.

**Example**

```pascal
oFiles.SendFile(aConnection.Guid, 'C:\Docs\report.pdf', 32768, qosLevel2, 'invoice', '');
```

```pascal
oFiles.SendFile(aConnection.Guid, 'C:\Docs\report.pdf');
```

### BroadcastFile

Broadcasts a file to every connected client, optionally filtered by channel, include and exclude lists.

```pascal
procedure BroadcastFile(aFileName: string; aSize: Integer; aData: string; aChannel: string = ''; Exclude: String = ''; Include: String = ''; aFileId: String = '');
procedure BroadcastFile(aFileName: string; aSize: Integer; aData: string; aQoS: TwsQoS; aChannel: string = ''; Exclude: String = ''; Include: String = ''; aFileId: String = '');
procedure BroadcastFile(aFileName: string; aData: string = ''; aChannel: string = ''; Exclude: String = ''; Include: String = ''; aFileId: String = '');
```

```cpp
void __fastcall BroadcastFile(UnicodeString aFileName, int aSize, UnicodeString aData, UnicodeString aChannel = '', UnicodeString Exclude = '', UnicodeString Include = '', UnicodeString aFileId = '');
void __fastcall BroadcastFile(UnicodeString aFileName, int aSize, UnicodeString aData, TwsQoS aQoS, UnicodeString aChannel = '', UnicodeString Exclude = '', UnicodeString Include = '', UnicodeString aFileId = '');
void __fastcall BroadcastFile(UnicodeString aFileName, UnicodeString aData = '', UnicodeString aChannel = '', UnicodeString Exclude = '', UnicodeString Include = '', UnicodeString aFileId = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `string` | Full path to the file that will be broadcast. |
| `aSize` | `Integer` | Size in bytes of every packet the file is chunked into. |
| `aData` | `string` | Optional user data travelling with the file header; forwarded to every receiver. |
| `aChannel` | `string` | When non-empty, restricts delivery to clients subscribed to this channel. |
| `Exclude` | `String` | Comma-separated list of connection guids that must not receive the file. |
| `Include` | `String` | Comma-separated list of connection guids that are the only ones to receive the file. |
| `aFileId` | `String` | Optional file identifier; auto-generated when left empty. |
| `aQoS` | `TwsQoS` | Quality of service: `qosLevel0`, `qosLevel1` or `qosLevel2`. |

**Remarks**

Uses `Files.QoS.Level` as the effective QoS. Pass an empty `aChannel` to broadcast to every connected client.

Full overload with explicit QoS. For `qosLevel2` the file is delivered per-client using the QoS Level 2 flow so each receiver can individually resume the transfer.

**Example**

```pascal
oFiles.BroadcastFile('C:\Docs\update.zip', 32768, 'release-2026-04', 'news');
```

```pascal
oFiles.BroadcastFile('C:\Docs\update.zip', 32768, 'release-2026-04', qosLevel2, 'news');
```

