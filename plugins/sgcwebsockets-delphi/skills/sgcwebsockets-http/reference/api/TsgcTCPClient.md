# TsgcTCPClient

unit: sgcTCP_Client_WS
Edition: Standard

Add `sgcTCP_Client_WS` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

TsgcTCPClient is a TCP client component that allows connecting to plain TCP servers.

TsgcTCPClient is a TCP client component that allows connecting to plain TCP servers. It provides support for TLS/SSL connections, proxy servers, heartbeat monitoring, automatic reconnection (WatchDog), and TCP keep-alive.

**1.** Drop a **TsgcTCPClient** component onto the form.

**2.** Set **Host** and **Port** (default is 80) to connect to an available TCP Server.

**3.** Set **TLS** to True if you require a secure connection (default is False).

**4.** Optionally configure **Proxy** if connecting through a proxy server.

**5.** Handle events: **OnConnect**, **OnDisconnect**, **OnMessage**, **OnBinary**, **OnError**, **OnException**.

**6.** Set **Active** to True to open the connection.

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
| `Start` | Connects to the server asynchronously from a secondary thread so the calling thread is not blocked. |
| `Stop` | Disconnects from the server asynchronously from a secondary thread so the calling thread is not blocked. |
| `Connect` | Opens the TCP connection synchronously and blocks the caller until the socket is connected or the timeout elapses. |
| `Disconnect` | Closes the TCP connection synchronously and blocks the caller until the socket is closed or the timeout elapses. |
| `Connected` | Queries the underlying socket to determine whether the client is currently connected to the server. |
| `WriteData` | Sends a text or binary message to the TCP server over the raw socket. |
| `WriteAndWaitData` | Sends a message and blocks the caller until the server responds with a matching reply or the timeout elapses. |

## Method details

### Start

Connects to the server asynchronously from a secondary thread so the calling thread is not blocked.

```pascal
procedure Start;
```

```cpp
void __fastcall Start();
```

**Remarks**

Start spawns an internal worker thread that sets Active := True, so the caller (typically the main UI thread) returns immediately instead of freezing while the TCP handshake runs. Because the TCP client does not perform a WebSocket upgrade, no HTTP exchange takes place; only the raw socket (and the TLS negotiation, when enabled) is established in the background. The connection is not ready when Start returns; you must wait for the OnConnect event before sending data. The call is ignored when the component is being destroyed. Use Connect if you prefer a blocking call that reports success via its return value.

**Example**

```pascal
oClient := TsgcTCPClient.Create(nil);
oClient.Host := '127.0.0.1';
oClient.Port := 5000;
oClient.Start;
```

```cpp
oClient = new TsgcTCPClient();
oClient->Host = "127.0.0.1";
oClient->Port = 5000;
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

**Example**

```pascal
oClient.Stop;
```

```cpp
oClient->Stop();
```

### Connect

Opens the TCP connection synchronously and blocks the caller until the socket is connected or the timeout elapses.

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
| `aTimeout` | `const Integer` | Maximum time in milliseconds to wait for the connection to become active. Defaults to 10000 (10 seconds). |

**Returns:** `True` when the TCP socket has been established within the timeout; `False` otherwise. (`Boolean`)

**Remarks**

Connect is the blocking counterpart to setting Active := True. It sets Active internally and then waits on an internal event until the TCP handshake completes or the timeout expires. Unlike the WebSocket client there is no HTTP upgrade step, so the method returns as soon as the raw socket (and the TLS negotiation, when enabled) is established. If the client is already connected, the method returns `True` immediately. When the function returns `True` it is safe to call WriteData straight away, without waiting for OnConnect. Use Start instead if you need a non-blocking call that connects from a secondary thread.

**Example**

```pascal
oClient := TsgcTCPClient.Create(nil);
oClient.Host := '127.0.0.1';
oClient.Port := 5000;
if oClient.Connect(5000) then
  oClient.WriteData('Hello Server')
else
  ShowMessage('Connection failed');
```

```cpp
oClient = new TsgcTCPClient();
oClient->Host = "127.0.0.1";
oClient->Port = 5000;
if (oClient->Connect(5000) == true)
  oClient->WriteData("Hello Server");
else
  ShowMessage("Connection failed");
```

### Disconnect

Closes the TCP connection synchronously and blocks the caller until the socket is closed or the timeout elapses.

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

Disconnect is the blocking counterpart to setting Active := False. It clears Active and then waits on an internal event until the socket is torn down or the timeout fires. If the client is already disconnected, the method returns `True` immediately. Because the TCP client does not exchange a protocol-level close frame, the socket is simply shut down at the transport level. Use Stop instead when you need a non-blocking disconnect from a secondary thread.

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

### WriteData

Sends a text or binary message to the TCP server over the raw socket.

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
| `aText` | `const String` | The text payload to send to the server. The bytes are written straight to the TCP socket without any framing header. |
| `aSize` | `const Integer` | Optional fragment size in bytes; when greater than zero the payload is split into multiple chunks of this size. Use 0 (the default) to send the whole payload in a single write. |
| `aStreaming` | `const TwsStreaming` | Streaming mode for fragmented transmission (`stmNone`, `stmStart`, `stmContinue`, `stmFinish`). Defaults to `stmNone`, which sends the payload as a single standalone write. |
| `aStream` | `const TStream` | Source stream whose contents will be written to the socket as raw bytes. The caller remains the owner of the stream. |

**Remarks**

WriteData transmits the string as raw bytes on the active TCP connection. Unlike the WebSocket client there is no text frame header; the peer receives exactly the bytes you send, so both ends must agree on a separator or length prefix. By default the call runs on the calling thread and returns once the bytes are handed to the socket. When QueueOptions.Text is set to a value other than `qmNone`, the message is queued and actually sent from the connection's own thread, which prevents locks when several threads write concurrently. Any socket exception is forwarded to OnError. Use the stream overload when sending large payloads or binary data.

When the client is not connected, nothing is sent and the failure is reported through OnError with `Connection = nil` and the error `Data not sent, the client is not connected or its handshake has not completed.` (resourcestring `S_ERROR_CLIENT_NOT_CONNECTED`). The event fires on the calling thread before WriteData returns, and `LastError` holds the same text. No exception is raised to the caller and the client is not disconnected. Set `Options.RaiseDisconnectExceptions` to `False` in code to skip this report and drop the message silently, as earlier versions did. When a write fails because its connection was lost and the client has already reconnected, the failure is also reported with `Connection = nil`, so the new connection stays open.

WriteData reads the supplied stream from its current position and transmits the contents as raw bytes on the TCP socket. Because the TCP client does not wrap data in WebSocket frames, the peer must know how to delimit the incoming bytes (typically via a length prefix or an application-level separator). The call runs on the calling thread by default; when QueueOptions.Binary is set to a value other than `qmNone`, the message is queued and actually dispatched from the connection thread. Socket exceptions are captured and forwarded to OnError. When the client is not connected, nothing is sent and the failure is reported through OnError with `Connection = nil`, as described for the text overload. Free the stream only after the call returns (or, when queuing, after the send is complete).

**Example**

```pascal
oClient.WriteData('Hello Server');
```

```cpp
oClient->WriteData("Hello Server");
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

Sends a message and blocks the caller until the server responds with a matching reply or the timeout elapses.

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
| `aText` | `const String` | The text payload to send to the server. The bytes are written straight to the TCP socket without any framing header. |
| `aTimeout` | `const Integer` | Maximum time in milliseconds to wait for the server reply. Defaults to 10000 (10 seconds). |
| `aStream` | `const TStream` | Source stream whose contents will be written to the socket as raw bytes. The caller remains the owner of the stream. |
| `aSize` | `const Integer` | Optional fragment size in bytes; when greater than zero the outgoing stream is split into multiple chunks of this size. Use 0 (the default) to send the whole stream in a single write. |
| `aStreaming` | `const TwsStreaming` | Streaming mode for fragmented transmission (`stmNone`, `stmStart`, `stmContinue`, `stmFinish`). Defaults to `stmNone`, which sends the stream as a single standalone write. |

**Returns:** The text message received from the server, or an empty string when the timeout expired, no connection was available, or an error occurred. (`string`)

**Remarks**

WriteAndWaitData is a convenience helper for request/response style exchanges over a plain TCP socket. It writes the string as raw bytes and then blocks the calling thread on an internal event until the next inbound text payload arrives or the timeout fires. Because the TCP client does not frame messages, the peer must return a self-delimited reply that the component can surface through OnMessage. Because the call blocks, it should not be invoked from the main UI thread unless a short timeout is used. An empty string is returned when the server does not reply in time; exceptions at the socket level are trapped and forwarded to OnError. Use the stream overload when you need to send and receive binary payloads.

When the client is not connected, WriteAndWaitData sends nothing and returns an empty string immediately instead of waiting for the timeout. The failure is reported through OnError with `Connection = nil` and the error `Data not sent, the client is not connected or its handshake has not completed.` (resourcestring `S_ERROR_CLIENT_NOT_CONNECTED`). The event fires on the calling thread before the method returns, and `LastError` holds the same text. No exception is raised to the caller and the client is not disconnected. Set `Options.RaiseDisconnectExceptions` to `False` in code to skip this report.

This overload is the binary counterpart to the text overload. It writes the supplied stream as raw bytes on the TCP socket and then blocks the calling thread on an internal event until the next inbound binary payload arrives via OnBinary or the timeout fires. Because the TCP client does not wrap data in frames, the peer must send a self-delimited reply that the component can deliver as a discrete message. Because the call blocks, avoid invoking it from the main UI thread with a long timeout. The return value is `nil` when the server does not reply in time; exceptions are trapped and forwarded to OnError. When the client is not connected, the method returns `nil` immediately without waiting for the timeout and reports the failure through OnError with `Connection = nil`, as described for the text overload. Free both the source stream (after the call) and the returned stream when you are done with them.

**Example**

```pascal
vReply := oClient.WriteAndWaitData('REQUEST', 5000);
if vReply <> '' then
  ShowMessage(vReply);
```

```cpp
UnicodeString vReply = oClient->WriteAndWaitData("REQUEST", 5000);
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

