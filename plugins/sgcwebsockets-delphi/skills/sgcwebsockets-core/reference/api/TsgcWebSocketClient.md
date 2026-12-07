# TsgcWebSocketClient

unit: sgcWebSocket
Edition: Standard

Add `sgcWebSocket` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Opens or closes the WebSocket connection to the configured server. |
| `Host: String` | `String` | `__property UnicodeString Host;` | IP address or DNS name of the WebSocket server the client will connect to. |
| `Port: Integer` | `Integer` | `__property int Port;` | TCP port used to connect to the WebSocket server. |
| `URL: String` | `String` | `__property UnicodeString URL;` | Write-only shortcut that populates Host, Port, TLS and parameters from a single WebSocket URL. |
| `ConnectTimeout: Integer` | `Integer` | `__property int ConnectTimeout;` | Maximum time in milliseconds the client waits for the TCP connection to be established. |
| `ReadTimeout: Integer` | `Integer` | `__property int ReadTimeout;` | Maximum time in milliseconds the client waits for incoming data before raising a read timeout. |
| `WriteTimeout: Integer` | `Integer` | `__property int WriteTimeout;` | Maximum duration in milliseconds for sending data to the other peer. |
| `TLS: Boolean` | `Boolean` | `__property bool TLS;` | Enables a secure TLS/SSL connection to the WebSocket server. |
| `Proxy: TsgcWSProxy_Options` | [TsgcWSProxy_Options](../types/TsgcWSProxy_Options.md) | `__property TsgcWSProxy_Options * Proxy;` | Routes the WebSocket connection through an HTTP or SOCKS proxy server. |
| `HeartBeat: TsgcWSHeartBeat_Options` | [TsgcWSHeartBeat_Options](../types/TsgcWSHeartBeat_Options.md) | `__property TsgcWSHeartBeat_Options * HeartBeat;` | Sends periodic WebSocket ping frames to keep the connection alive. |
| `IPVersion: TIdIPVersion` | [TIdIPVersion](../types/TIdIPVersion.md) | `__property TIdIPVersion IPVersion;` | Selects the IP protocol version (IPv4 or IPv6) used for the TCP connection. |
| `Authentication: TsgcWSAuthenticationClient_Options` | [TsgcWSAuthenticationClient_Options](../types/TsgcWSAuthenticationClient_Options.md) | `__property TsgcWSAuthenticationClient_Options * Authentication;` | Configures the credentials and scheme used to authenticate the WebSocket handshake. |
| `Extensions: TsgcWSExtensions` | [TsgcWSExtensions](../types/TsgcWSExtensions.md) | `__property TsgcWSExtensions * Extensions;` | Enables WebSocket protocol extensions such as per-message deflate compression. |
| `Options: TsgcWSOptionsClient` | [TsgcWSOptionsClient](../types/TsgcWSOptionsClient.md) | `__property TsgcWSOptionsClient * Options;` | Customizes handshake headers and fine-tunes client behaviour such as fragmentation and UTF-8 validation. |
| `Specifications: TsgcWSSpecifications` | [TsgcWSSpecifications](../types/TsgcWSSpecifications.md) | `__property TsgcWSSpecifications * Specifications;` | Selects which WebSocket wire specifications the client is allowed to negotiate. |
| `NotifyEvents: TwsNotifyEvent` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | `__property TwsNotifyEvent NotifyEvents;` | Controls how WebSocket events are dispatched to the main thread. |
| `LogFile: TsgcWSLogFile` | [TsgcWSLogFile](../types/TsgcWSLogFile.md) | `__property TsgcWSLogFile * LogFile;` | Persists inbound and outbound socket traffic to a file, useful for debugging the wire protocol. |
| `QueueOptions: TsgcWSQueueClient_Options` | [TsgcWSQueueClient_Options](../types/TsgcWSQueueClient_Options.md) | `__property TsgcWSQueueClient_Options * QueueOptions;` | Queues outgoing Text, Binary and Ping messages so they are serialised on the connection thread. |
| `WatchDog: TsgcWSWatchDogClient_Options` | [TsgcWSWatchDogClient_Options](../types/TsgcWSWatchDogClient_Options.md) | `__property TsgcWSWatchDogClient_Options * WatchDog;` | Automatically reconnects to the server after an unexpected disconnection. |
| `Throttle: TsgcWSThrottle` | [TsgcWSThrottle](../types/TsgcWSThrottle.md) | `__property TsgcWSThrottle * Throttle;` | Limits the number of bits per second sent or received by the client socket. |
| `LoadBalancer: TsgcWSLoadBalancerClient_Options` | [TsgcWSLoadBalancerClient_Options](../types/TsgcWSLoadBalancerClient_Options.md) | `__property TsgcWSLoadBalancerClient_Options * LoadBalancer;` | Connects to a sgcWebSockets Load Balancer server or to a manually defined pool of WebSocket servers. |
| `TLSOptions: TsgcWSTLS_Options` | [TsgcWSTLS_Options](../types/TsgcWSTLS_Options.md) | `__property TsgcWSTLS_Options * TLSOptions;` | Configures certificates, TLS version, ALPN, IOHandler and other secure-connection details used when TLS is enabled. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string that returns the current sgcWebSockets library version. |
| `DisableCS: Boolean` | `Boolean` | `__property bool DisableCS;` |  |
| `Connection: TsgcWSConnection (read-only)` | [TsgcWSConnection](../types/TsgcWSConnection.md) | `__property TsgcWSConnection * Connection /* read-only */;` |  |
| `BoundPortMin: TIdPort` | `TIdPort` | `__property TIdPort BoundPortMin;` |  |
| `BoundPortMax: TIdPort` | `TIdPort` | `__property TIdPort BoundPortMax;` |  |
| `Protocol: String (read-only)` | `String` | `__property UnicodeString Protocol /* read-only */;` |  |
| `LingerState: Integer` | `Integer` | `__property int LingerState;` |  |
| `MaxMessageSize: Int64` | `Int64` | `__property long long MaxMessageSize;` |  |
| `UseNagle: Boolean` | `Boolean` | `__property bool UseNagle;` |  |
| `BoundIP: string` | `string` | `__property UnicodeString BoundIP;` |  |
| `BoundPort: TIdPort` | `TIdPort` | `__property TIdPort BoundPort;` |  |
| `FreeConnectionOnDestroy: Boolean` | `Boolean` | `__property bool FreeConnectionOnDestroy;` |  |
| `TCPKeepAlive: TsgcTCPKeepAlive` | [TsgcTCPKeepAlive](../types/TsgcTCPKeepAlive.md) | `__property TsgcTCPKeepAlive * TCPKeepAlive;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` | Read-only string with the description of the most recent error raised by the client. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` | Fires when a WebSocket connection to the server has been successfully established. |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` | Fires every time the server sends a text message to the client. |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` | Fires every time the server sends a binary message to the client. |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` | Fires for every fragment received when Options.FragmentedMessages is frgAll or frgOnlyFragmented. |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` | Fires when the WebSocket connection has been dropped or closed. |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` | Fires every time a WebSocket protocol error occurs on the connection. |
| `OnHandshake: TsgcWSHandshakeEvent` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) | `__property TsgcWSHandshakeEvent OnHandshake;` | Fires when the client HTTP handshake is being built so custom headers can be added. |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` | Fires whenever an unhandled exception is raised while processing the connection. |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` | Fires when the outbound message queue has reached QueueOptions.MaxQueueSize, before the overflow policy is applied. |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` | Fires when the outbound message queue goes from holding messages to being empty. |
| `OnSSLGetHandler: TsgcWSOnSSLGetHandler` | [TsgcWSOnSSLGetHandler](../types/TsgcWSOnSSLGetHandler.md) | `__property TsgcWSOnSSLGetHandler OnSSLGetHandler;` | Fires before the SSL handler is created so a custom handler instance can be supplied. |
| `OnSSLAfterCreateHandler: TsgcWSOnSSLAfterCreateHandler` | [TsgcWSOnSSLAfterCreateHandler](../types/TsgcWSOnSSLAfterCreateHandler.md) | `__property TsgcWSOnSSLAfterCreateHandler OnSSLAfterCreateHandler;` | Fires after the SSL handler has been created so its properties can be customized. |
| `OnSSLVerifyPeer: TsgcOnSSLVerifyPeer` | [TsgcOnSSLVerifyPeer](../types/TsgcOnSSLVerifyPeer.md) | `__property TsgcOnSSLVerifyPeer OnSSLVerifyPeer;` | Fires when VerifyCertificate is enabled so the application can accept or reject the server certificate. |
| `OnLoadBalancerError: TsgcWSLoadBalancerErrorEvent` | [TsgcWSLoadBalancerErrorEvent](../types/TsgcWSLoadBalancerErrorEvent.md) | `__property TsgcWSLoadBalancerErrorEvent OnLoadBalancerError;` | Fires when LoadBalancer is enabled and an error occurs while communicating with the Load Balancer Server. |
| `OnBeforeHeartBeat: TsgcWSOnBeforeHeartBeatEvent` | [TsgcWSOnBeforeHeartBeatEvent](../types/TsgcWSOnBeforeHeartBeatEvent.md) | `__property TsgcWSOnBeforeHeartBeatEvent OnBeforeHeartBeat;` | Fires before each HeartBeat ping so the application can send a custom keep-alive message. |
| `OnBeforeWatchDog: TsgcWSOnBeforeWatchDogEvent` | [TsgcWSOnBeforeWatchDogEvent](../types/TsgcWSOnBeforeWatchDogEvent.md) | `__property TsgcWSOnBeforeWatchDogEvent OnBeforeWatchDog;` | Fires before each WatchDog reconnection attempt so the application can adjust the target server or suppress the retry. |
| `OnBeforeConnect: TsgcWSOnBeforeConnectEvent` | [TsgcWSOnBeforeConnectEvent](../types/TsgcWSOnBeforeConnectEvent.md) | `__property TsgcWSOnBeforeConnectEvent OnBeforeConnect;` | Fires before the client tries to connect to the server. |
| `OnSChannelVerifyPeer: TsgcSChannelOnVerifyPeerEvent` | [TsgcSChannelOnVerifyPeerEvent](../types/TsgcSChannelOnVerifyPeerEvent.md) | `__property TsgcSChannelOnVerifyPeerEvent OnSChannelVerifyPeer;` | Fires when SChannel is the TLS IOHandler so the application can verify the server certificate. |
| `OnAndroidTLSVerifyPeer: TsgcAndroidTLSOnVerifyPeerEvent` | [TsgcAndroidTLSOnVerifyPeerEvent](../types/TsgcAndroidTLSOnVerifyPeerEvent.md) | `__property TsgcAndroidTLSOnVerifyPeerEvent OnAndroidTLSVerifyPeer;` |  |
| `OnAppleTLSVerifyPeer: TsgcAppleTLSOnVerifyPeerEvent` | [TsgcAppleTLSOnVerifyPeerEvent](../types/TsgcAppleTLSOnVerifyPeerEvent.md) | `__property TsgcAppleTLSOnVerifyPeerEvent OnAppleTLSVerifyPeer;` |  |

## Methods

Delphi

```pascal
procedure Ping(const aText: String = '');
procedure ReadRawFileLog(const aFilename: string);
procedure Start;
procedure Stop;
function Connect(const aTimeout: Integer = 10000): Boolean;
function Disconnect(const aTimeout: Integer = 10000): Boolean;
function Connected: Boolean;
function ConnectTask(const aTimeout: Integer = 10000): IsgcTask;
procedure WriteData(const aText: String; const aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
function WriteAndWaitData(const aText: String; const aTimeout: Integer = 10000): string;
procedure RegisterProtocol(aObject: TsgcWSProtocol);
procedure UnRegisterProtocol(aObject: TsgcWSProtocol);
procedure RegisterAPI(aObject: TsgcWSAPI);
procedure UnRegisterAPI(aObject: TsgcWSAPI);
procedure EnterCS;
procedure LeaveCS;
function AssignedCS: Boolean;
procedure BeforeDestruction;
procedure QueueClear;
```

C++Builder

```cpp
void __fastcall Ping(const UnicodeString aText = '');
void __fastcall ReadRawFileLog(const UnicodeString aFilename);
void __fastcall Start();
void __fastcall Stop();
bool __fastcall Connect(const int aTimeout = 10000);
bool __fastcall Disconnect(const int aTimeout = 10000);
bool __fastcall Connected();
_di_IsgcTask __fastcall ConnectTask(const int aTimeout = 10000);
void __fastcall WriteData(const UnicodeString aText, const int aSize = 0, const TwsStreaming aStreaming = stmNone);
UnicodeString __fastcall WriteAndWaitData(const UnicodeString aText, const int aTimeout = 10000);
void __fastcall RegisterProtocol(TsgcWSProtocol * aObject);
void __fastcall UnRegisterProtocol(TsgcWSProtocol * aObject);
void __fastcall RegisterAPI(TsgcWSAPI * aObject);
void __fastcall UnRegisterAPI(TsgcWSAPI * aObject);
void __fastcall EnterCS();
void __fastcall LeaveCS();
bool __fastcall AssignedCS();
void __fastcall BeforeDestruction();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `Ping` | Sends a WebSocket ping frame to the server and returns immediately without waiting for the pong response. |
| `Start` | Connects to the server asynchronously from a secondary thread so the calling thread is not blocked. |
| `Stop` | Disconnects from the server asynchronously from a secondary thread so the calling thread is not blocked. |
| `Connect` | Opens the WebSocket connection synchronously and blocks the caller until the handshake completes or the timeout elapses. |
| `Disconnect` | Closes the WebSocket connection synchronously and blocks the caller until the disconnection completes or the timeout elapses. |
| `Connected` | Queries the underlying socket to determine whether the client is currently connected to the server. |
| `ConnectTask` | Opens the WebSocket connection in a background task and returns an IsgcTask handle that can be awaited, chained or cancelled. |
| `WriteData` | Sends a text message to the WebSocket server, optionally splitting it into fragments of a given size. |
| `WriteAndWaitData` | Sends a text message and blocks the caller until the server responds with a text message or the timeout elapses. |

