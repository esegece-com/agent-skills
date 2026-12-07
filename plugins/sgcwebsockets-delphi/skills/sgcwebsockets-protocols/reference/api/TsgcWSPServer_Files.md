# TsgcWSPServer_Files

unit: sgcWebSocket_Protocols
Edition: Professional

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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
procedure BroadcastFile(aFileName: string; aSize: Integer; aData: string; aChannel: string = ''; Exclude: String = ''; Include: String = ''; aFileId: String = '');
procedure EnterCS;
procedure LeaveCS;
procedure BeforeDestruction;
procedure QueueClear;
```

C++Builder

```cpp
bool __fastcall WriteData(UnicodeString aGuid, UnicodeString aMessage);
void __fastcall SendFile(UnicodeString aGuid, UnicodeString aFileName, int aSize, TwsQoS aQoS, UnicodeString aData, UnicodeString aFileId = '');
void __fastcall BroadcastFile(UnicodeString aFileName, int aSize, UnicodeString aData, UnicodeString aChannel = '', UnicodeString Exclude = '', UnicodeString Include = '', UnicodeString aFileId = '');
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

