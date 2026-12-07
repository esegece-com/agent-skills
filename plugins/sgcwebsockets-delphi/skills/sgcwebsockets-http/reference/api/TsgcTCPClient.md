# TsgcTCPClient

unit: sgcTCP_Client_WS
Edition: Standard

Add `sgcTCP_Client_WS` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Host: String` | `String` | `__property UnicodeString Host;` | IP address or DNS name of the TCP server the client will connect to. |
| `Port: Integer` | `Integer` | `__property int Port;` | TCP port used to connect to the remote server. |
| `URL: String` | `String` | `__property UnicodeString URL;` |  |
| `TLS: Boolean` | `Boolean` | `__property bool TLS;` | Enables a secure TLS/SSL connection to the TCP server. |
| `TLSOptions: TsgcWSTLS_Options` | [TsgcWSTLS_Options](../types/TsgcWSTLS_Options.md) | `__property TsgcWSTLS_Options * TLSOptions;` | Configures certificates, TLS version, ALPN, IOHandler and other secure-connection details used when TLS is enabled. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Opens or closes the raw TCP connection to the configured server. |
| `ConnectTimeout: Integer` | `Integer` | `__property int ConnectTimeout;` | Maximum time in milliseconds the client waits for the TCP connection to be established. |
| `ReadTimeout: Integer` | `Integer` | `__property int ReadTimeout;` | Maximum time in milliseconds the client waits for incoming data before raising a read timeout. |
| `WriteTimeout: Integer` | `Integer` | `__property int WriteTimeout;` | Maximum duration in milliseconds for sending data to the other peer. |
| `IPVersion: TIdIPVersion` | [TIdIPVersion](../types/TIdIPVersion.md) | `__property TIdIPVersion IPVersion;` | Selects the IP protocol version (IPv4 or IPv6) used for the TCP connection. |
| `UseNagle: Boolean` | `Boolean` | `__property bool UseNagle;` | Enables or disables Nagle's algorithm (`TCP_NODELAY`) on the client socket. |
| `BoundIP: string` | `string` | `__property UnicodeString BoundIP;` | Local IP address the client socket is bound to before connecting. |
| `BoundPort: TIdPort` | `TIdPort` | `__property TIdPort BoundPort;` | Local TCP port the client socket is bound to before connecting. |
| `BoundPortMin: TIdPort` | `TIdPort` | `__property TIdPort BoundPortMin;` | Lower bound of the local port range when binding the outbound connection to a range of ports. |
| `BoundPortMax: TIdPort` | `TIdPort` | `__property TIdPort BoundPortMax;` | Upper bound of the local port range when binding the outbound connection to a range of ports. |
| `LingerState: Integer` | `Integer` | `__property int LingerState;` | Configures the `SO_LINGER` socket option used when the client closes the connection. |
| `HeartBeat: TsgcWSHeartBeat_Options` | [TsgcWSHeartBeat_Options](../types/TsgcWSHeartBeat_Options.md) | `__property TsgcWSHeartBeat_Options * HeartBeat;` | Triggers a periodic application-level heartbeat to keep the connection alive and detect stalls. |
| `WatchDog: TsgcWSWatchDogClient_Options` | [TsgcWSWatchDogClient_Options](../types/TsgcWSWatchDogClient_Options.md) | `__property TsgcWSWatchDogClient_Options * WatchDog;` | Automatically reconnects to the server after an unexpected disconnection. |
| `Proxy: TsgcWSProxy_Options` | [TsgcWSProxy_Options](../types/TsgcWSProxy_Options.md) | `__property TsgcWSProxy_Options * Proxy;` | Routes the TCP connection through an HTTP or SOCKS proxy server. |
| `LogFile: TsgcWSLogFile` | [TsgcWSLogFile](../types/TsgcWSLogFile.md) | `__property TsgcWSLogFile * LogFile;` | Persists inbound and outbound socket traffic to a file, useful for debugging the wire protocol. |
| `Throttle: TsgcWSThrottle` | [TsgcWSThrottle](../types/TsgcWSThrottle.md) | `__property TsgcWSThrottle * Throttle;` | Limits the number of bits per second sent or received by the client socket. |
| `TCPKeepAlive: TsgcTCPKeepAlive` | [TsgcTCPKeepAlive](../types/TsgcTCPKeepAlive.md) | `__property TsgcTCPKeepAlive * TCPKeepAlive;` | Enables OS-level TCP keep-alive probes on the client socket. |
| `QueueOptions: TsgcWSQueueClient_Options` | [TsgcWSQueueClient_Options](../types/TsgcWSQueueClient_Options.md) | `__property TsgcWSQueueClient_Options * QueueOptions;` | Queues outgoing text, binary and ping messages so they are serialised on the connection thread. |
| `NotifyEvents: TwsNotifyEvent` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | `__property TwsNotifyEvent NotifyEvents;` | Controls how connection events are dispatched to the main thread. |
| `DisableCS: Boolean` | `Boolean` | `__property bool DisableCS;` |  |
| `Connection: TsgcWSConnection (read-only)` | [TsgcWSConnection](../types/TsgcWSConnection.md) | `__property TsgcWSConnection * Connection /* read-only */;` |  |
| `Protocol: String (read-only)` | `String` | `__property UnicodeString Protocol /* read-only */;` |  |
| `Options: TsgcWSOptionsClient` | [TsgcWSOptionsClient](../types/TsgcWSOptionsClient.md) | `__property TsgcWSOptionsClient * Options;` |  |
| `MaxMessageSize: Int64` | `Int64` | `__property long long MaxMessageSize;` |  |
| `FreeConnectionOnDestroy: Boolean` | `Boolean` | `__property bool FreeConnectionOnDestroy;` |  |
| `Specifications: TsgcWSSpecifications` | [TsgcWSSpecifications](../types/TsgcWSSpecifications.md) | `__property TsgcWSSpecifications * Specifications;` |  |
| `Extensions: TsgcWSExtensions` | [TsgcWSExtensions](../types/TsgcWSExtensions.md) | `__property TsgcWSExtensions * Extensions;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` | Fires when the TCP connection to the server has been successfully established. |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` | Fires when the TCP connection has been dropped or closed. |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` | Fires when raw bytes received from the TCP server can be surfaced as text. |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` | Fires when raw bytes have been received from the TCP server. |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` | Fires every time a non-fatal error is reported on the TCP connection. |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` | Fires whenever an unhandled exception is raised while processing the TCP connection. |
| `OnSSLGetHandler: TsgcWSOnSSLGetHandler` | [TsgcWSOnSSLGetHandler](../types/TsgcWSOnSSLGetHandler.md) | `__property TsgcWSOnSSLGetHandler OnSSLGetHandler;` | Fires before the SSL handler is created so a custom handler instance can be supplied. |
| `OnSSLAfterCreateHandler: TsgcWSOnSSLAfterCreateHandler` | [TsgcWSOnSSLAfterCreateHandler](../types/TsgcWSOnSSLAfterCreateHandler.md) | `__property TsgcWSOnSSLAfterCreateHandler OnSSLAfterCreateHandler;` | Fires after the SSL handler has been created so its properties can be customized. |
| `OnSSLVerifyPeer: TsgcOnSSLVerifyPeer` | [TsgcOnSSLVerifyPeer](../types/TsgcOnSSLVerifyPeer.md) | `__property TsgcOnSSLVerifyPeer OnSSLVerifyPeer;` | Fires when VerifyCertificate is enabled so the application can accept or reject the server certificate. |
| `OnSChannelVerifyPeer: TsgcSChannelOnVerifyPeerEvent` | [TsgcSChannelOnVerifyPeerEvent](../types/TsgcSChannelOnVerifyPeerEvent.md) | `__property TsgcSChannelOnVerifyPeerEvent OnSChannelVerifyPeer;` | Fires when SChannel is the TLS IOHandler so the application can verify the server certificate. |
| `OnBeforeHeartBeat: TsgcWSOnBeforeHeartBeatEvent` | [TsgcWSOnBeforeHeartBeatEvent](../types/TsgcWSOnBeforeHeartBeatEvent.md) | `__property TsgcWSOnBeforeHeartBeatEvent OnBeforeHeartBeat;` | Fires before each HeartBeat tick so the application can send a custom keep-alive payload. |
| `OnBeforeWatchDog: TsgcWSOnBeforeWatchDogEvent` | [TsgcWSOnBeforeWatchDogEvent](../types/TsgcWSOnBeforeWatchDogEvent.md) | `__property TsgcWSOnBeforeWatchDogEvent OnBeforeWatchDog;` | Fires before each WatchDog reconnection attempt so the application can adjust the target server or suppress the retry. |
| `OnAndroidTLSVerifyPeer: TsgcAndroidTLSOnVerifyPeerEvent` | [TsgcAndroidTLSOnVerifyPeerEvent](../types/TsgcAndroidTLSOnVerifyPeerEvent.md) | `__property TsgcAndroidTLSOnVerifyPeerEvent OnAndroidTLSVerifyPeer;` |  |
| `OnAppleTLSVerifyPeer: TsgcAppleTLSOnVerifyPeerEvent` | [TsgcAppleTLSOnVerifyPeerEvent](../types/TsgcAppleTLSOnVerifyPeerEvent.md) | `__property TsgcAppleTLSOnVerifyPeerEvent OnAppleTLSVerifyPeer;` |  |
| `OnHandshake: TsgcWSHandshakeEvent` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) | `__property TsgcWSHandshakeEvent OnHandshake;` |  |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` |  |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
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
| `Start` | Connects to the server asynchronously from a secondary thread so the calling thread is not blocked. |
| `Stop` | Disconnects from the server asynchronously from a secondary thread so the calling thread is not blocked. |
| `Connect` | Opens the TCP connection synchronously and blocks the caller until the socket is connected or the timeout elapses. |
| `Disconnect` | Closes the TCP connection synchronously and blocks the caller until the socket is closed or the timeout elapses. |
| `Connected` | Queries the underlying socket to determine whether the client is currently connected to the server. |
| `WriteData` | Sends a text or binary message to the TCP server over the raw socket. |
| `WriteAndWaitData` | Sends a message and blocks the caller until the server responds with a matching reply or the timeout elapses. |

