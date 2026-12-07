# TsgcWebSocketClient

unit: sgcWebSocket
Edition: Standard

Add `sgcWebSocket` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

Client WebSocket component — connects to any RFC 6455 WebSocket server and sends/receives text and binary messages.

TsgcWebSocketClient implements Client WebSocket Component and can connect to a WebSocket Server. Follow the steps below to configure this component:

**1.** Drop a **TsgcWebSocketClient** component onto the form.

**2.** Set **Host** and **Port** (default is 80) to connect to an available WebSocket Server. You can set **URL** property and Host, Port, Parameters... will be updated from URL. **Example:** wss://127.0.0.1:8080/ws/ will result in:

```pascal
oClient := TsgcWebSocketClient.Create(nil);
oClient.Host := '127.0.0.1';
oClient.Port := 80;
oClient.TLS := True;
oClient.Options.Parameters := '/ws/';
```

```cpp
oClient = new TsgcWebSocketClient();
oClient->Host = "127.0.0.1";
oClient->Port = 80;
oClient->TLS = true;
oClient->Options->Parameters = "/ws/";
```

**3.** You can select if you require **TLS** (secure connection) or not, by default, it is not activated.

**4.** You can connect through an HTTP Proxy Server, you need to define proxy properties:

**Host:** proxy server hostname.

**Port:** proxy server port number.

**Username:** username for authentication, leave blank for anonymous.

**Password:** password for authentication, leave blank for anonymous.

**5.** If the server supports **compression**, you can enable compression to compress messages that are sent.

**6.** Set **Specifications** allowed, by default, all specifications are enabled.

**RFC6455:** is standard and recommended WebSocket specification.

**Hixie76:** always is false

**7.** Set `Active := True` to start a new WebSocket connection.

C++Builder: **7.** Set `Active = true` to start a new WebSocket connection.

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
function Ping(aTimeout: Integer; const aText: String = ''): Boolean;
procedure ReadRawFileLog(const aFilename: string);
procedure Start;
procedure Stop;
function Connect(const aTimeout: Integer = 10000): Boolean;
function Connect(out AError: string; const aTimeout: Integer = 10000): Boolean;
function Disconnect(const aTimeout: Integer = 10000): Boolean;
function Connected: Boolean;
function ConnectTask(const aTimeout: Integer = 10000): IsgcTask;
procedure WriteData(const aText: String; const aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
procedure WriteData(const aStream: TStream; const aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
function WriteAndWaitData(const aText: String; const aTimeout: Integer = 10000): string;
function WriteAndWaitData(const aStream: TStream; const aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone; const aTimeout: Integer = 10000): TStream;
procedure RegisterProtocol(aObject: TsgcWSProtocol);
procedure RegisterProtocol(aProtocol: String);
procedure UnRegisterProtocol(aObject: TsgcWSProtocol);
procedure UnRegisterProtocol(aProtocol: String);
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
bool __fastcall Ping(int aTimeout, const UnicodeString aText = '');
void __fastcall ReadRawFileLog(const UnicodeString aFilename);
void __fastcall Start();
void __fastcall Stop();
bool __fastcall Connect(const int aTimeout = 10000);
bool __fastcall Connect(UnicodeString &AError, const int aTimeout = 10000);
bool __fastcall Disconnect(const int aTimeout = 10000);
bool __fastcall Connected();
_di_IsgcTask __fastcall ConnectTask(const int aTimeout = 10000);
void __fastcall WriteData(const UnicodeString aText, const int aSize = 0, const TwsStreaming aStreaming = stmNone);
void __fastcall WriteData(TStream * const aStream, const int aSize = 0, const TwsStreaming aStreaming = stmNone);
UnicodeString __fastcall WriteAndWaitData(const UnicodeString aText, const int aTimeout = 10000);
TStream * __fastcall WriteAndWaitData(TStream * const aStream, const int aSize = 0, const TwsStreaming aStreaming = stmNone, const int aTimeout = 10000);
void __fastcall RegisterProtocol(TsgcWSProtocol * aObject);
void __fastcall RegisterProtocol(UnicodeString aProtocol);
void __fastcall UnRegisterProtocol(TsgcWSProtocol * aObject);
void __fastcall UnRegisterProtocol(UnicodeString aProtocol);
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

## Method details

### Ping

Sends a WebSocket ping frame to the server and returns immediately without waiting for the pong response.

```pascal
procedure Ping(const aText: String = '');
function Ping(aTimeout: Integer; const aText: String = ''): Boolean;
```

```cpp
void __fastcall Ping(const UnicodeString aText = '');
bool __fastcall Ping(int aTimeout, const UnicodeString aText = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `const String` | Optional payload to carry inside the ping frame; pass an empty string to send a ping with no payload. |
| `aTimeout` | `Integer` | Maximum time in milliseconds to wait for the pong reply before giving up. |

**Returns:** `True` if the server replied with a matching pong inside the timeout window; `False` otherwise. When `False` is returned the client may choose to close the connection because the peer is considered unreachable. (`Boolean`)

**Remarks**

This overload fires the ping and returns straight away, without blocking the caller or waiting for the matching pong. When the client has no connection, nothing is sent and the failure is reported through OnError with `Connection = nil` and the error `Data not sent, the client is not connected or its handshake has not completed.` The event fires on the calling thread before Ping returns, and no exception is raised to the caller. Set Options.RaiseDisconnectExceptions to `False` to skip this report. A ping sent before the WebSocket handshake has completed is not reported as an error, because the HeartBeat pings through this method too. Any pong received from the server is delivered asynchronously through the standard connection events. Internally exceptions are trapped and routed to OnError. Use the timeout overload of the other overload when you need confirmation that the peer is still reachable.

This overload blocks the calling thread until either the pong arrives or the timeout elapses, so it is useful for interactive liveness checks. The method returns `False` immediately when the client has no connection, and reports it through OnError with `Connection = nil`, as described for the other overload. Exceptions raised by the underlying socket are caught and forwarded to OnError. For a fire-and-forget ping that does not block, use the parameterless the other overload overload instead.

**Example**

```pascal
oClient.Ping('keepalive');
```

```cpp
oClient->Ping("keepalive");
```

```pascal
if not oClient.Ping(5000, 'healthcheck') then
  oClient.Disconnect;
```

```cpp
if (oClient->Ping(5000, "healthcheck") == false)
  oClient->Disconnect();
```

### Start

Connects to the server asynchronously from a secondary thread so the calling thread is not blocked.

```pascal
procedure Start;
```

```cpp
void __fastcall Start();
```

**Remarks**

Start spawns an internal worker thread that sets Active := True, so the caller (typically the main UI thread) returns immediately instead of freezing while the TCP handshake and WebSocket upgrade run. The connection is not ready when Start returns; you must wait for the OnConnect event before sending data. The call is ignored when the component is being destroyed. Use Connect if you prefer a blocking call that reports success via its return value.

Start and Stop can be called in any order and before Free: the last call wins. Start followed at once by Stop ends disconnected, and Stop followed by Start ends connected. When the client is destroyed, it waits for a pending Start or Stop, so a connect in progress can hold Free up to the connect timeout.

A connect that fails from Start is reported through the OnException event (not OnError or OnDisconnect), and the WatchDog then retries if it is enabled.

Do not free the client from one of its own event handlers that runs in the Start thread, for example OnConnect or OnException with NotifyEvents set to neNoSync, because this is not supported. Free it from another thread or after the event returns, for example with TThread.Queue.

**Example**

```pascal
oClient := TsgcWebSocketClient.Create(nil);
oClient.Host := '127.0.0.1';
oClient.Port := 80;
oClient.Start;
```

```cpp
oClient = new TsgcWebSocketClient();
oClient->Host = "127.0.0.1";
oClient->Port = 80;
oClient->Start();
```

### Stop

Disconnects from the server asynchronously from a secondary thread so the calling thread is not blocked.

```pascal
procedure Stop;
```

```cpp
void __fastcall Stop();
```

**Remarks**

Stop spawns an internal worker thread that sets Active := False, so the caller returns immediately rather than waiting for the socket tear-down. The connection is not guaranteed to be closed when Stop returns; you must wait for the OnDisconnect event. The call is ignored when the component is being destroyed. Use Disconnect when you need a blocking call that waits for the disconnect to complete.

Start and Stop can be called in any order and before Free: the last call wins. Start followed at once by Stop ends disconnected, and Stop followed by Start ends connected. When the client is destroyed, it waits for a pending Start or Stop, so a connect in progress can hold Free up to the connect timeout.

Do not free the client from one of its own event handlers that runs in the Start thread, for example OnConnect or OnException with NotifyEvents set to neNoSync, because this is not supported. Free it from another thread or after the event returns, for example with TThread.Queue.

**Example**

```pascal
oClient.Stop;
```

```cpp
oClient->Stop();
```

### Connect

Opens the WebSocket connection synchronously and blocks the caller until the handshake completes or the timeout elapses.

```pascal
function Connect(const aTimeout: Integer = 10000): Boolean;
function Connect(out AError: string; const aTimeout: Integer = 10000): Boolean;
```

```cpp
bool __fastcall Connect(const int aTimeout = 10000);
bool __fastcall Connect(UnicodeString &AError, const int aTimeout = 10000);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `AError` | `out string` | Returns the description of the connection error when the method fails, or an empty string on success. The same text is available afterwards in LastError. |
| `aTimeout` | `const Integer` | Maximum time in milliseconds to wait for the connection to become active. Defaults to 10000 (10 seconds). |

**Returns:** `True` when the client is connected and the WebSocket handshake completed within the timeout; `False` otherwise. (`Boolean`)

**Remarks**

Connect is the blocking counterpart to setting Active := True. It sets Active internally and then waits on an internal event until the connection is established or the timeout expires. If the client is already connected, the method returns `True` immediately. When the function returns `True` it is safe to call WriteData straight away, without waiting for OnConnect. Use Start instead if you need a non-blocking call that connects from a secondary thread, or ConnectTask for a future-style non-blocking connect (Delphi 2010+).

The overload with an `out AError` parameter behaves identically but additionally returns the reason of a failed attempt, so no event handler is needed to know why the connection did not succeed. LastError is cleared before each attempt and holds the same text afterwards.

**Example**

```pascal
oClient := TsgcWebSocketClient.Create(nil);
oClient.Host := '127.0.0.1';
oClient.Port := 80;
if oClient.Connect(5000) then
  oClient.WriteData('Hello from client')
else
  ShowMessage('Connection failed');
```

```cpp
oClient = new TsgcWebSocketClient();
oClient->Host = "127.0.0.1";
oClient->Port = 80;
if (oClient->Connect(5000) == true)
  oClient->WriteData("Hello from client");
else
  ShowMessage("Connection failed");
```

### Disconnect

Closes the WebSocket connection synchronously and blocks the caller until the disconnection completes or the timeout elapses.

```pascal
function Disconnect(const aTimeout: Integer = 10000): Boolean;
```

```cpp
bool __fastcall Disconnect(const int aTimeout = 10000);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTimeout` | `const Integer` | Maximum time in milliseconds to wait for the connection to be closed. Defaults to 10000 (10 seconds). |

**Returns:** `True` when the client has been fully disconnected within the timeout; `False` if the timeout expired first. (`Boolean`)

**Remarks**

Disconnect is the blocking counterpart to setting Active := False. It clears Active and then waits on an internal event until the disconnect handshake finishes or the timeout fires. If the client is already disconnected, the method returns `True` immediately. When Options.CleanDisconnect is enabled, a WebSocket close frame is sent to the server before the socket is torn down. Use Stop instead when you need a non-blocking disconnect from a secondary thread.

**Example**

```pascal
if oClient.Disconnect(10000) then
  ShowMessage('Disconnected')
else
  ShowMessage('Not Disconnected');
```

```cpp
if (oClient->Disconnect(10000) == true)
  ShowMessage("Disconnected");
else
  ShowMessage("Not Disconnected");
```

### Connected

Queries the underlying socket to determine whether the client is currently connected to the server.

```pascal
function Connected: Boolean;
```

```cpp
bool __fastcall Connected();
```

**Returns:** `True` if the underlying TCP client reports an active connection; `False` otherwise. (`Boolean`)

**Remarks**

Connected delegates to the internal Indy TCP client's `Connected` method, which performs a low-level socket probe to detect the peer status. Because that probe can block the calling thread and increase CPU usage, Connected should be used sparingly. For most situations prefer the Active property, which is a cheap flag and safe to call from any thread. Connected may raise an exception if the TCP client has not been initialized yet.

**Example**

```pascal
if oClient.Connected then
  ShowMessage('The socket is still connected');
```

```cpp
if (oClient->Connected())
  ShowMessage("The socket is still connected");
```

### ConnectTask

Opens the WebSocket connection in a background task and returns an IsgcTask handle that can be awaited, chained or cancelled.

```pascal
function ConnectTask(const aTimeout: Integer = 10000): IsgcTask;
```

```cpp
_di_IsgcTask __fastcall ConnectTask(const int aTimeout = 10000);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTimeout` | `const Integer` | Maximum time in milliseconds to wait for the connection to become active. Defaults to 10000 (10 seconds). |

**Returns:** An `IsgcTask` handle for the pending connection attempt. Call `Await` to block until it finishes, `ThenProc` to run a continuation on success, `OnError` to handle failures, and `Cancel` to abort. `IsCompleted`, `IsCancelled` and `State` report progress.

**Remarks**

ConnectTask is the future-style counterpart of Connect: it runs the blocking connect on a background thread and returns immediately, so the calling thread is never blocked. If the connection cannot be established within `aTimeout`, the task fails with `EsgcAsyncException` and the `OnError` continuation runs. Calling `Cancel` on the returned task disconnects the client, so a connection attempt still in progress is aborted instead of running to completion. Requires Delphi 2010 or later (and C++Builder 2010 or later); it is not available in the .NET edition.

**Example**

```pascal
oClient := TsgcWebSocketClient.Create(nil);
oClient.URL := 'wss://www.esegece.com:2053';
oClient.ConnectTask(5000)
  .ThenProc(procedure
    begin
      oClient.WriteData('Hello from client');
    end)
  .OnError(procedure(E: Exception)
    begin
      ShowMessage('Connection failed: ' + E.Message);
    end);
```

### WriteData

Sends a text message to the WebSocket server, optionally splitting it into fragments of a given size.

```pascal
procedure WriteData(const aText: String; const aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
procedure WriteData(const aStream: TStream; const aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
```

```cpp
void __fastcall WriteData(const UnicodeString aText, const int aSize = 0, const TwsStreaming aStreaming = stmNone);
void __fastcall WriteData(TStream * const aStream, const int aSize = 0, const TwsStreaming aStreaming = stmNone);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `const String` | The text payload to send to the server as a WebSocket text frame. |
| `aSize` | `const Integer` | Optional fragment size in bytes; when greater than zero the message is split into multiple fragments of this size. Use 0 (the default) to send the whole message as a single frame. |
| `aStreaming` | `const TwsStreaming` | Streaming mode for fragmented transmission (`stmNone`, `stmStart`, `stmContinue`, `stmFinish`). Defaults to `stmNone`, which sends a complete standalone message. |
| `aStream` | `const TStream` | Source stream whose contents will be sent as a WebSocket binary frame. The caller remains the owner of the stream. |

**Remarks**

WriteData transmits the string as a WebSocket text frame on the active connection. By default the call runs on the calling thread and returns once the bytes are handed to the socket. When QueueOptions.Text is set to a value other than `qmNone`, the message is queued and actually sent from the connection's own thread, which prevents locks when several threads write concurrently. Any socket exception is forwarded to OnError. Use the stream overload when sending large payloads or binary data.

When the client is not connected, or its WebSocket handshake has not completed yet, nothing is sent and the failure is reported through OnError with `Connection = nil` and the error `Data not sent, the client is not connected or its handshake has not completed.` (resourcestring `S_ERROR_CLIENT_NOT_CONNECTED`). The event fires on the calling thread before WriteData returns, and LastError holds the same text. No exception is raised to the caller and the client is not disconnected. Set Options.RaiseDisconnectExceptions to `False` to skip this report and drop the message silently, as earlier versions did. When a write fails because its connection was lost and the client has already reconnected, the failure is also reported with `Connection = nil`, so the new connection stays open.

WriteData reads the supplied stream from its current position and transmits the contents as a WebSocket binary frame. The call runs on the calling thread by default; when QueueOptions.Binary is set to a value other than `qmNone`, the message is queued and actually dispatched from the connection thread. Socket exceptions are captured and forwarded to OnError. When the client is not connected, or its handshake has not completed yet, nothing is sent and the failure is reported through OnError with `Connection = nil`, as described for the text overload. Free the stream only after the call returns (or, when queuing, after the send is complete).

**Example**

```pascal
oClient.WriteData('My First sgcWebSockets Message!.');
```

```cpp
oClient->WriteData("My First sgcWebSockets Message!.");
```

```pascal
oStream := TMemoryStream.Create;
try
  oStream.LoadFromFile('payload.bin');
  oClient.WriteData(oStream);
finally
  oStream.Free;
end;
```

```cpp
TMemoryStream *oStream = new TMemoryStream();
oStream->LoadFromFile("payload.bin");
oClient->WriteData(oStream);
delete oStream;
```

### WriteAndWaitData

Sends a text message and blocks the caller until the server responds with a text message or the timeout elapses.

```pascal
function WriteAndWaitData(const aText: String; const aTimeout: Integer = 10000): string;
function WriteAndWaitData(const aStream: TStream; const aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone; const aTimeout: Integer = 10000): TStream;
```

```cpp
UnicodeString __fastcall WriteAndWaitData(const UnicodeString aText, const int aTimeout = 10000);
TStream * __fastcall WriteAndWaitData(TStream * const aStream, const int aSize = 0, const TwsStreaming aStreaming = stmNone, const int aTimeout = 10000);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `const String` | The text payload to send to the server as a WebSocket text frame. |
| `aTimeout` | `const Integer` | Maximum time in milliseconds to wait for the server reply. Defaults to 10000 (10 seconds). |
| `aStream` | `const TStream` | Source stream whose contents will be sent as a WebSocket binary frame. The caller remains the owner of the stream. |
| `aSize` | `const Integer` | Optional fragment size in bytes; when greater than zero the outgoing stream is split into multiple fragments of this size. Use 0 (the default) to send the whole stream as a single frame. |
| `aStreaming` | `const TwsStreaming` | Streaming mode for fragmented transmission (`stmNone`, `stmStart`, `stmContinue`, `stmFinish`). Defaults to `stmNone`, which sends a complete standalone message. |

**Returns:** The text message received from the server, or an empty string when the timeout expired, no connection was available, or an error occurred. (`string`)

**Remarks**

WriteAndWaitData is a convenience helper for request/response style exchanges over a WebSocket. It sends the text frame and then blocks the calling thread on an internal event until the next text message arrives from the server or the timeout fires. Because it blocks, it should not be called from the main UI thread unless a short timeout is used. An empty string is returned when the server does not reply in time; exceptions at the socket level are trapped and forwarded to OnError. Use the stream overload when you need to send and receive binary payloads.

When the client is not connected, or its WebSocket handshake has not completed yet, WriteAndWaitData sends nothing and returns an empty string immediately instead of waiting for the timeout. The failure is reported through OnError with `Connection = nil` and the error `Data not sent, the client is not connected or its handshake has not completed.` (resourcestring `S_ERROR_CLIENT_NOT_CONNECTED`). The event fires on the calling thread before the method returns, and LastError holds the same text. No exception is raised to the caller and the client is not disconnected. Set Options.RaiseDisconnectExceptions to `False` to skip this report. When a write fails because its connection was lost and the client has already reconnected, the failure is also reported with `Connection = nil`, so the new connection stays open.

This overload is the binary counterpart to the text the other overload. It writes the supplied stream as a binary frame and then blocks the calling thread on an internal event until the next binary message arrives from the server or the timeout fires. Because it blocks, avoid calling it from the main UI thread with a long timeout. The return value is `nil` when the server does not reply in time; exceptions are trapped and forwarded to OnError. When the client is not connected, or its handshake has not completed yet, the method returns `nil` immediately without waiting for the timeout and reports the failure through OnError with `Connection = nil`, as described for the text overload. Free both the source stream (after the call) and the returned stream when you are done with them.

**Example**

```pascal
vReply := oClient.WriteAndWaitData('ping', 5000);
if vReply <> '' then
  ShowMessage(vReply);
```

```cpp
UnicodeString vReply = oClient->WriteAndWaitData("ping", 5000);
if (vReply != "")
  ShowMessage(vReply);
```

```pascal
oRequest := TMemoryStream.Create;
try
  oRequest.LoadFromFile('request.bin');
  oReply := oClient.WriteAndWaitData(oRequest, 0, stmNone, 5000);
  try
    if Assigned(oReply) then
      oReply.SaveToFile('reply.bin');
  finally
    oReply.Free;
  end;
finally
  oRequest.Free;
end;
```

```cpp
TMemoryStream *oRequest = new TMemoryStream();
oRequest->LoadFromFile("request.bin");
TStream *oReply = oClient->WriteAndWaitData(oRequest, 0, stmNone, 5000);
if (oReply != NULL)
{
  ((TMemoryStream *)oReply)->SaveToFile("reply.bin");
  delete oReply;
}
delete oRequest;
```

