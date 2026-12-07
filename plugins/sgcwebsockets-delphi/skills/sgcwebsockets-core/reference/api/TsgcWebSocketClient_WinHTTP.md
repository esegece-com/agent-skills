# TsgcWebSocketClient_WinHTTP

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
| `HeartBeat: TsgcWSHeartBeat_Options` | [TsgcWSHeartBeat_Options](../types/TsgcWSHeartBeat_Options.md) | `__property TsgcWSHeartBeat_Options * HeartBeat;` | Sends periodic WebSocket ping frames to keep the connection alive. |
| `TLS: Boolean` | `Boolean` | `__property bool TLS;` | Enables a secure TLS/SSL connection to the WebSocket server. |
| `TLSOptions: TsgcTLSOptions_Winhttp` | [TsgcTLSOptions_Winhttp](../types/TsgcTLSOptions_Winhttp.md) | `__property TsgcTLSOptions_Winhttp * TLSOptions;` | Configures certificates, TLS version and other secure-connection details used when TLS is enabled. |
| `Authentication: TsgcWSAuthenticationClient_Options` | [TsgcWSAuthenticationClient_Options](../types/TsgcWSAuthenticationClient_Options.md) | `__property TsgcWSAuthenticationClient_Options * Authentication;` | Configures the credentials and scheme used to authenticate the WebSocket handshake. |
| `Asynchronous: Boolean` | `Boolean` | `__property bool Asynchronous;` | Switches the WinHTTP handle between asynchronous and synchronous I/O. |
| `Proxy: TsgcWSProxy_Options` | [TsgcWSProxy_Options](../types/TsgcWSProxy_Options.md) | `__property TsgcWSProxy_Options * Proxy;` | Routes the WinHTTP connection through an HTTP proxy server. |
| `Options: TsgcWSOptionsClient` | [TsgcWSOptionsClient](../types/TsgcWSOptionsClient.md) | `__property TsgcWSOptionsClient * Options;` | Customizes handshake headers and fine-tunes client behaviour such as fragmentation and UTF-8 validation. |
| `NotifyEvents: TwsNotifyEvent` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | `__property TwsNotifyEvent NotifyEvents;` | Controls how WebSocket events are dispatched to the main thread. |
| `LogFile: TsgcWSLogFile` | [TsgcWSLogFile](../types/TsgcWSLogFile.md) | `__property TsgcWSLogFile * LogFile;` | Writes the connection activity and every message sent and received to a text file. |
| `WatchDog: TsgcWSWatchDogClient_Options` | [TsgcWSWatchDogClient_Options](../types/TsgcWSWatchDogClient_Options.md) | `__property TsgcWSWatchDogClient_Options * WatchDog;` | Automatically reconnects to the server after an unexpected disconnection. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string that returns the current sgcWebSockets library version. |
| `ReceiveBufferSize: Integer` | `Integer` | `__property int ReceiveBufferSize;` |  |
| `BoundIP: string` | `string` | `__property UnicodeString BoundIP;` |  |
| `BoundPort: TIdPort` | `TIdPort` | `__property TIdPort BoundPort;` |  |
| `BoundPortMax: TIdPort` | `TIdPort` | `__property TIdPort BoundPortMax;` |  |
| `BoundPortMin: TIdPort` | `TIdPort` | `__property TIdPort BoundPortMin;` |  |
| `FreeConnectionOnDestroy: Boolean` | `Boolean` | `__property bool FreeConnectionOnDestroy;` |  |
| `Specifications: TsgcWSSpecifications` | [TsgcWSSpecifications](../types/TsgcWSSpecifications.md) | `__property TsgcWSSpecifications * Specifications;` |  |
| `TCPKeepAlive: TsgcTCPKeepAlive` | [TsgcTCPKeepAlive](../types/TsgcTCPKeepAlive.md) | `__property TsgcTCPKeepAlive * TCPKeepAlive;` |  |
| `Extensions: TsgcWSExtensions` | [TsgcWSExtensions](../types/TsgcWSExtensions.md) | `__property TsgcWSExtensions * Extensions;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` | Fires when a WebSocket connection to the server has been successfully established. |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` | Fires every time the server sends a text message to the client. |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` | Fires every time the server sends a binary message to the client. |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` | Fires for every fragment received when Options.FragmentedMessages is frgAll or frgOnlyFragmented. |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` | Fires when the WebSocket connection has been dropped or closed. |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` | Fires every time a WebSocket protocol error occurs on the connection. |
| `OnHandshake: TsgcWSHandshakeEvent` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) | `__property TsgcWSHandshakeEvent OnHandshake;` | Fires while the handshake request is being built so custom headers can be added. |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` | Fires whenever an unhandled exception is raised while processing the connection. |
| `OnBeforeHeartBeat: TsgcWSOnBeforeHeartBeatEvent` | [TsgcWSOnBeforeHeartBeatEvent](../types/TsgcWSOnBeforeHeartBeatEvent.md) | `__property TsgcWSOnBeforeHeartBeatEvent OnBeforeHeartBeat;` | Fires on every HeartBeat interval so the application can send its own keep-alive message. |
| `OnBeforeWatchDog: TsgcWSOnBeforeWatchDogEvent` | [TsgcWSOnBeforeWatchDogEvent](../types/TsgcWSOnBeforeWatchDogEvent.md) | `__property TsgcWSOnBeforeWatchDogEvent OnBeforeWatchDog;` | Fires before each WatchDog reconnection attempt so the application can adjust the target server or suppress the retry. |
| `OnBeforeConnect: TsgcWSOnBeforeConnectEvent` | [TsgcWSOnBeforeConnectEvent](../types/TsgcWSOnBeforeConnectEvent.md) | `__property TsgcWSOnBeforeConnectEvent OnBeforeConnect;` | Fires before the client tries to connect to the server. |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
procedure WriteData(const aText: String; const aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
function WriteAndWaitData(const aText: String; const aTimeout: Integer = 10000): string;
procedure Start;
procedure Stop;
function Connect(const aTimeout: Integer = 10000): Boolean;
function Disconnect(const aTimeout: Integer = 10000): Boolean;
procedure Ping;
function CheckPlatform: Boolean;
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
void __fastcall WriteData(const UnicodeString aText, const int aSize = 0, const TwsStreaming aStreaming = stmNone);
UnicodeString __fastcall WriteAndWaitData(const UnicodeString aText, const int aTimeout = 10000);
void __fastcall Start();
void __fastcall Stop();
bool __fastcall Connect(const int aTimeout = 10000);
bool __fastcall Disconnect(const int aTimeout = 10000);
void __fastcall Ping();
bool __fastcall CheckPlatform();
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
| `WriteData` | Sends a text or binary message to the WebSocket server, optionally splitting it into fragments. |
| `WriteAndWaitData` | Sends a message and blocks the caller until the server responds or the timeout elapses. |
| `Start` | Connects to the server asynchronously from a secondary thread so the calling thread is not blocked. |
| `Stop` | Disconnects from the server asynchronously from a secondary thread so the calling thread is not blocked. |
| `Connect` | Opens the WebSocket connection synchronously and blocks the caller until the handshake completes or the timeout elapses. |
| `Disconnect` | Closes the WebSocket connection synchronously and blocks the caller until the disconnection completes or the timeout elapses. |
| `Ping` | Sends a WebSocket ping frame to the server to keep the connection alive. |
| `CheckPlatform` | Returns whether the WinHTTP WebSocket API is available on the current operating system. |

