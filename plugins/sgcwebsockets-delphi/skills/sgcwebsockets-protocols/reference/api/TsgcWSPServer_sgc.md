# TsgcWSPServer_sgc

unit: sgcWebSocket_Protocols
Edition: Professional

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `RPCAuthentication: TsgcWSAuthentication_Methods` | [TsgcWSAuthentication_Methods](../types/TsgcWSAuthentication_Methods.md) | `__property TsgcWSAuthentication_Methods * RPCAuthentication;` | Optional allow-list of RPC methods and matching users required to execute them. |
| `Server: TsgcWSComponent_Server` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) | `__property TsgcWSComponent_Server * Server;` | WebSocket server component used as transport for the sgc subprotocol. |
| `Broker: TsgcWSProtocol_Broker_Server` | [TsgcWSProtocol_Broker_Server](../types/TsgcWSProtocol_Broker_Server.md) | `__property TsgcWSProtocol_Broker_Server * Broker;` | Optional TsgcWSPServer_Broker that lets several server-side subprotocols share a single WebSocket server instead of each subprotocol owning its own Server. |
| `QoS: TsgcWSQoS_Options` | [TsgcWSQoS_Options](../types/TsgcWSQoS_Options.md) | `__property TsgcWSQoS_Options * QoS;` | Quality of Service options (Level, Interval, Timeout) for acknowledged delivery. |
| `Guid: String` | `String` | `__property UnicodeString Guid;` | Unique identifier used to route messages to a specific server-side protocol instance. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only subprotocol version string. |
| `History: TsgcWSHistoryOptions` | [TsgcWSHistoryOptions](../types/TsgcWSHistoryOptions.md) | `__property TsgcWSHistoryOptions * History;` | Per-channel message history options (Enabled, Size, TTLSeconds) used for reconnect recovery. |
| `Subscriptions: TsgcQueueListChannels` | [TsgcQueueListChannels](../types/TsgcQueueListChannels.md) | `__property TsgcQueueListChannels * Subscriptions;` |  |
| `UseMatchesMask: Boolean` | `Boolean` | `__property bool UseMatchesMask;` | Enables mask-style matching of channel names instead of an exact string match. |
| `Protocol: string (read-only)` | `string` | `__property UnicodeString Protocol /* read-only */;` |  |
| `MsgType: TwsProtocolMessage` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | `__property TwsProtocolMessage MsgType;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` | Fires after a client completes the WebSocket handshake for this subprotocol. |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` | Fires when a client disconnects from the server. |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` | Fires when a client sends a plain text message wrapped in the sgc envelope. |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` | Fires when a client sends a binary frame to the server. |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` | Fires for each fragment of a fragmented WebSocket message received from a client. |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` | Fires when the subprotocol reports a protocol-level error string for a connection. |
| `OnBeforeSubscription: TsgcWSBeforeSubscriptionEvent` | [TsgcWSBeforeSubscriptionEvent](../types/TsgcWSBeforeSubscriptionEvent.md) | `__property TsgcWSBeforeSubscriptionEvent OnBeforeSubscription;` | Fires before a subscription is accepted; the handler can deny or authorise it. |
| `OnSubscription: TsgcWSSubscriptionEvent` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | `__property TsgcWSSubscriptionEvent OnSubscription;` | Fires after a client successfully subscribes to a channel. |
| `OnUnSubscription: TsgcWSSubscriptionEvent` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | `__property TsgcWSSubscriptionEvent OnUnSubscription;` | Fires after a client unsubscribes from a channel. |
| `OnRawMessage: TsgcWSRawMessageEvent` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) | `__property TsgcWSRawMessageEvent OnRawMessage;` | Fires before a text message is decoded, allowing the handler to consume it. |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` | Fires when an unhandled exception is raised while processing a connection. |
| `OnNotification: TsgcWSNotificationEvent` | [TsgcWSNotificationEvent](../types/TsgcWSNotificationEvent.md) | `__property TsgcWSNotificationEvent OnNotification;` | Fires when a client sends a JSON-RPC Notification (no Id, no reply expected). |
| `OnRPC: TsgcWSRPCEvent` | [TsgcWSRPCEvent](../types/TsgcWSRPCEvent.md) | `__property TsgcWSRPCEvent OnRPC;` | Fires when a client invokes a JSON-RPC method on this server. |
| `OnRPCAuthentication: TsgcWSRPCAuthenticationEvent` | [TsgcWSRPCAuthenticationEvent](../types/TsgcWSRPCAuthenticationEvent.md) | `__property TsgcWSRPCAuthenticationEvent OnRPCAuthentication;` | Fires when an RPC method is not on the allow-list, letting the handler authorise it. |
| `OnBeforePublish: TsgcWSBeforePublish` | [TsgcWSBeforePublish](../types/TsgcWSBeforePublish.md) | `__property TsgcWSBeforePublish OnBeforePublish;` | Fires before a client publication is broadcast; the handler can rewrite or deny it. |
| `OnAcknowledgment: TsgcWSAcknowledgment` | [TsgcWSAcknowledgment](../types/TsgcWSAcknowledgment.md) | `__property TsgcWSAcknowledgment OnAcknowledgment;` | Fires when a client confirms receipt of a QoS Level 1 or Level 2 message. |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
function WriteData(aGuid, aMessage: string): Boolean;
procedure Broadcast(aMessage: string; aChannel: string = ''; Exclude: String = ''; Include: String = '');
function ClearQueue(const aChannel: String): Boolean;
procedure Publish(const aMessage, aChannel: String; const aExclude: String = ''; const aInclude: String = ''; const aQueue: TwsQueue = queueLevel0);
procedure RPCResult(aID, aResult: String);
procedure RPCError(aID: String; aCode: Integer; aMessage: String; aData: String = '');
function ClusterProtocolName: string;
procedure InjectClusterMessage(const aMsg: TsgcWSClusterMessage);
procedure SetCluster(const aCluster: TObject);
procedure EnterCS;
procedure LeaveCS;
procedure BeforeDestruction;
procedure QueueClear;
```

C++Builder

```cpp
bool __fastcall WriteData(UnicodeString aGuid, UnicodeString aMessage);
void __fastcall Broadcast(UnicodeString aMessage, UnicodeString aChannel = '', UnicodeString Exclude = '', UnicodeString Include = '');
bool __fastcall ClearQueue(const UnicodeString aChannel);
void __fastcall Publish(const UnicodeString aMessage, const UnicodeString aChannel, const UnicodeString aExclude = '', const UnicodeString aInclude = '', const TwsQueue aQueue = queueLevel0);
void __fastcall RPCResult(UnicodeString aID, UnicodeString aResult);
void __fastcall RPCError(UnicodeString aID, int aCode, UnicodeString aMessage, UnicodeString aData = '');
UnicodeString __fastcall ClusterProtocolName();
void __fastcall InjectClusterMessage(TsgcWSClusterMessage * const aMsg);
void __fastcall SetCluster(TObject * const aCluster);
void __fastcall EnterCS();
void __fastcall LeaveCS();
void __fastcall BeforeDestruction();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `WriteData` | Sends a message to the connection identified by its Guid using the sgc envelope. |
| `Broadcast` | Broadcasts a text or stream payload to all connected clients, optionally filtered by channel. |
| `ClearQueue` | Discards queued retained publications pending on a channel. |
| `Publish` | Publishes a message to every client subscribed to a channel. |
| `RPCResult` | Replies to a pending RPC request with a successful result. |
| `RPCError` | Replies to a pending RPC request with a JSON-RPC error object. |

