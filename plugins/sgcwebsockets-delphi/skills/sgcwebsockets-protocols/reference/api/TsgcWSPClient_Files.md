# TsgcWSPClient_Files

unit: sgcWebSocket_Protocols
Edition: Professional

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

This is the Client Files Protocol Component.

This is the Client Files Protocol Component. You need to drop this component in the form and select a TsgcWebSocketClient Component using Client Property.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Client: TsgcWSComponent_WSClient` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | `__property TsgcWSComponent_WSClient * Client;` | WebSocket client component used as transport for the Files subprotocol. |
| `Broker: TsgcWSProtocol_Broker_Client` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | `__property TsgcWSProtocol_Broker_Client * Broker;` | Optional TsgcWSPClient_Broker that lets several subprotocols share a single WebSocket connection instead of each subprotocol owning its own Client. |
| `Files: TsgcWSFilesClient_Options` | [TsgcWSFilesClient_Options](../types/TsgcWSFilesClient_Options.md) | `__property TsgcWSFilesClient_Options * Files;` | File-transfer settings collection covering buffer size, save directory and QoS. |
| `Guid: String` | `String` | `__property UnicodeString Guid;` | Identifier used by the server to route file-protocol traffic to this client instance. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only sgcWebSockets library version string. |
| `WSMessageFile: TsgcWSMessageFile` | [TsgcWSMessageFile](../types/TsgcWSMessageFile.md) | `__property TsgcWSMessageFile * WSMessageFile;` |  |
| `FileReceivedStreams: TsgcWSFileStreams` | [TsgcWSFileStreams](../types/TsgcWSFileStreams.md) | `__property TsgcWSFileStreams * FileReceivedStreams;` |  |
| `FileSentStreams: TsgcWSFileStreams` | [TsgcWSFileStreams](../types/TsgcWSFileStreams.md) | `__property TsgcWSFileStreams * FileSentStreams;` |  |
| `Subscriptions: TStringList` | `TStringList` | `__property TStringList * Subscriptions;` |  |
| `Protocol: string (read-only)` | `string` | `__property UnicodeString Protocol /* read-only */;` |  |
| `MsgType: TwsProtocolMessage` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | `__property TwsProtocolMessage MsgType;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` | Fires after the WebSocket handshake completes and the Files subprotocol is ready to transfer files. |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` | Fires when the transport connection drops; the subprotocol stops its QoS timer and optionally clears the pending streams. |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` | Fires when a plain text message arrives inside a Files subprotocol envelope. |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` | Fires when a raw binary frame arrives through the Files subprotocol transport. |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` | Fires for every fragmented WebSocket frame passing through the Files subprotocol transport. |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` | Fires for transport-level errors reported by the underlying sgcWebSocket client. |
| `OnRawMessage: TsgcWSRawMessageEvent` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) | `__property TsgcWSRawMessageEvent OnRawMessage;` | Fires with the untouched incoming text before the subprotocol parses it; set Handled to stop default processing. |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` | Fires when an unhandled exception is raised inside the subprotocol worker or QoS timer thread. |
| `OnSubscription: TsgcWSSubscriptionEvent` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | `__property TsgcWSSubscriptionEvent OnSubscription;` | Fires when the server confirms a channel subscription requested with Subscribe. |
| `OnUnSubscription: TsgcWSSubscriptionEvent` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | `__property TsgcWSSubscriptionEvent OnUnSubscription;` | Fires when the server confirms that a channel subscription has been cancelled. |
| `OnFileReceivedAuthorization: TsgcWSFileAuthorizationEvent` | [TsgcWSFileAuthorizationEvent](../types/TsgcWSFileAuthorizationEvent.md) | `__property TsgcWSFileAuthorizationEvent OnFileReceivedAuthorization;` | Fires when a qosLevel2 file is about to be saved, letting you accept or reject it and optionally rename the destination. |
| `OnFileReceived: TsgcWSFileEvent` | [TsgcWSFileEvent](../types/TsgcWSFileEvent.md) | `__property TsgcWSFileEvent OnFileReceived;` | Fires when an incoming file has been fully received and persisted to disk. |
| `OnFileReceivedError: TsgcWSFileErrorEvent` | [TsgcWSFileErrorEvent](../types/TsgcWSFileErrorEvent.md) | `__property TsgcWSFileErrorEvent OnFileReceivedError;` | Fires when an error occurs while receiving a file. |
| `OnFileReceivedFragment: TsgcWSFileFragmentEvent` | [TsgcWSFileFragmentEvent](../types/TsgcWSFileFragmentEvent.md) | `__property TsgcWSFileFragmentEvent OnFileReceivedFragment;` | Fires every time a new fragment of an incoming file has been written to disk; ideal for progress indicators. |
| `OnFileBeforeSent: TsgcWSFileBeforeEvent` | [TsgcWSFileBeforeEvent](../types/TsgcWSFileBeforeEvent.md) | `__property TsgcWSFileBeforeEvent OnFileBeforeSent;` | Fires just before the file header leaves the client, letting you inspect or tweak the outgoing TsgcWSMessageFile. |
| `OnFileSentFragmentRequest: TsgcWSFileFragmentRequestEvent` | [TsgcWSFileFragmentRequestEvent](../types/TsgcWSFileFragmentRequestEvent.md) | `__property TsgcWSFileFragmentRequestEvent OnFileSentFragmentRequest;` | Fires each time the client is about to send a new outbound file fragment; ideal for upload progress and cancellation. |
| `OnFileSentAcknowledgment: TsgcWSFileEvent` | [TsgcWSFileEvent](../types/TsgcWSFileEvent.md) | `__property TsgcWSFileEvent OnFileSentAcknowledgment;` | Fires when the server acknowledges processing of an outbound file fragment under qosLevel1 or qosLevel2. |
| `OnFileSent: TsgcWSFileEvent` | [TsgcWSFileEvent](../types/TsgcWSFileEvent.md) | `__property TsgcWSFileEvent OnFileSent;` | Fires when the server confirms that a file has been fully received. |
| `OnFileSentError: TsgcWSFileErrorEvent` | [TsgcWSFileErrorEvent](../types/TsgcWSFileErrorEvent.md) | `__property TsgcWSFileErrorEvent OnFileSentError;` | Fires when the upload of a file fails either locally or after a rejection from the server. |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
procedure WriteData(const aText: String);
procedure Subscribe(const aChannel: String; const aGuid: String = '');
procedure UnSubscribe(const aChannel: String; const aGuid: String = '');
procedure SendFile(aFileName: String; aSize: Integer; aQoS: TwsQoS; aData: String; aFileId: String = '');
procedure SendFile(aFileName: String);
procedure SendFile(aFileName, aData: String; aFileId: String = '');
procedure WriteData(aStream: TStream; aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
procedure BeforeDestruction;
procedure EnterCS;
procedure LeaveCS;
procedure QueueClear;
```

C++Builder

```cpp
void __fastcall WriteData(const UnicodeString aText);
void __fastcall Subscribe(const UnicodeString aChannel, const UnicodeString aGuid = '');
void __fastcall UnSubscribe(const UnicodeString aChannel, const UnicodeString aGuid = '');
void __fastcall SendFile(UnicodeString aFileName, int aSize, TwsQoS aQoS, UnicodeString aData, UnicodeString aFileId = '');
void __fastcall SendFile(UnicodeString aFileName);
void __fastcall SendFile(UnicodeString aFileName, UnicodeString aData, UnicodeString aFileId = '');
void __fastcall WriteData(TStream * aStream, int aSize = 0, const TwsStreaming aStreaming = stmNone);
void __fastcall BeforeDestruction();
void __fastcall EnterCS();
void __fastcall LeaveCS();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `WriteData` | Sends a plain text message to the server over the Files subprotocol. |
| `Subscribe` | Subscribes this client to a channel so it receives file-protocol notifications published on it. |
| `UnSubscribe` | Cancels a previous Subscribe so the client no longer receives messages from the channel. |
| `SendFile` | Uploads a file to the server in fragmented chunks with configurable QoS. |

## Method details

### WriteData

Sends a plain text message to the server over the Files subprotocol.

```pascal
procedure WriteData(const aText: String);
procedure WriteData(aStream: TStream; aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
```

```cpp
void __fastcall WriteData(const UnicodeString aText);
void __fastcall WriteData(TStream * aStream, int aSize = 0, const TwsStreaming aStreaming = stmNone);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `const String` | Text payload to send inside a sgc message envelope. |

**Remarks**

Low-level send that wraps the text in a sgc message envelope (method=Message) and writes it on the underlying Client. Use SendFile for file uploads; WriteData is intended for auxiliary control messages that share the same transport.

**Example**

```pascal
oProtocol.WriteData('ping');
```

### Subscribe

Subscribes this client to a channel so it receives file-protocol notifications published on it.

```pascal
procedure Subscribe(const aChannel: String; const aGuid: String = '');
```

```cpp
void __fastcall Subscribe(const UnicodeString aChannel, const UnicodeString aGuid = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const String` | Name of the channel the client joins. |
| `aGuid` | `const String` | Optional target subprotocol Guid on the server; leave empty to use the default instance. |

**Remarks**

Issue Subscribe inside OnConnect so the server registers interest for this client. Once confirmed, OnSubscription fires and any file notification broadcast to the channel will be delivered.

**Example**

```pascal
oProtocol.Subscribe('files.incoming');
```

### UnSubscribe

Cancels a previous Subscribe so the client no longer receives messages from the channel.

```pascal
procedure UnSubscribe(const aChannel: String; const aGuid: String = '');
```

```cpp
void __fastcall UnSubscribe(const UnicodeString aChannel, const UnicodeString aGuid = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const String` | Name of the channel the client leaves. |
| `aGuid` | `const String` | Optional target subprotocol Guid on the server; leave empty to use the default instance. |

**Remarks**

Sends an unsubscribe request so the server stops forwarding messages for the specified channel. OnUnSubscription fires once the server processes the request.

**Example**

```pascal
oProtocol.UnSubscribe('files.incoming');
```

### SendFile

Uploads a file to the server in fragmented chunks with configurable QoS.

```pascal
procedure SendFile(aFileName: String; aSize: Integer; aQoS: TwsQoS; aData: String; aFileId: String = '');
procedure SendFile(aFileName: String);
procedure SendFile(aFileName, aData: String; aFileId: String = '');
```

```cpp
void __fastcall SendFile(UnicodeString aFileName, int aSize, TwsQoS aQoS, UnicodeString aData, UnicodeString aFileId = '');
void __fastcall SendFile(UnicodeString aFileName);
void __fastcall SendFile(UnicodeString aFileName, UnicodeString aData, UnicodeString aFileId = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `String` | Full path to the local file that will be uploaded. |
| `aSize` | `Integer` | Size in bytes of every fragment sent to the server. Pass 0 to send the file in a single chunk. |
| `aQoS` | `TwsQoS` | Quality of service: qosLevel0 fire-and-forget, qosLevel1 acknowledged, qosLevel2 acknowledged with fragment-request and resume support. |
| `aData` | `String` | Free-form custom payload forwarded to the server (for example a destination path, tag or auth token). |
| `aFileId` | `String` | Optional file identifier; when empty a new Guid is assigned automatically. |

**Remarks**

Full-control overload. OnFileBeforeSent fires before the header leaves, OnFileSentFragmentRequest fires per fragment and OnFileSent fires when the server confirms reception. For qosLevel2 the transfer is queued so it can resume after a reconnection.

Convenience overload that reuses the defaults declared in Files.BufferSize and Files.QoS.Level, leaving the custom data and file id empty.

**Example**

```pascal
oProtocol.SendFile('C:\photos\beach.jpg', 32768, qosLevel2, 'album=holiday');
```

```pascal
oProtocol.SendFile('C:\reports\report.pdf');
```

