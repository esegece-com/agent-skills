# TsgcWebSocketClient_WinHTTP

unit: sgcWebSocket
Edition: Standard

Add `sgcWebSocket` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

TsgcWebSocketClient_WinHTTP implements a Client VCL WebSocket Component that can connect to a WebSocket Server.

TsgcWebSocketClient_WinHTTP implements a Client VCL WebSocket Component that can connect to a WebSocket Server. It is based on the WinHTTP API and requires Windows 8 or higher. Follow the steps below to configure this component:

**1.** Drop a TsgcWebSocketClient_WinHTTP component in the form

**2.** Set Host and Port (default is 80) to connect to an available WebSocket Server. You can set URL property and Host, Port, Parameters... will be updated from URL. Example: wss://127.0.0.1:8080/ws/ will result:

```pascal
    oClient := TsgcWebSocketClient_WinHTTP.Create(nil);
    oClient.Host := '127.0.0.1';
    oClient.Port := 80;
    oClient.TLS := True;
    oClient.Options.Parameters := '/ws/';
```

```cpp
    oClient = new TsgcWebSocketClient_WinHTTP();
    oClient->Host = "127.0.0.1";
    oClient->Port = 80;
    oClient->TLS = true;
    oClient->Options->Parameters = "/ws/";
```

**3.** You can select if you want TLS (secure connection) or not, disabled by default.

**4.** The following events can be used to customize the websocket client flow:

**5.** Create a procedure and set the Active property to True.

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
procedure WriteData(const aStream: TStream; const aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
function WriteAndWaitData(const aText: String; const aTimeout: Integer = 10000): string;
function WriteAndWaitData(const aStream: TStream; const aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone; const aTimeout: Integer = 10000): TStream;
procedure Start;
procedure Stop;
function Connect(const aTimeout: Integer = 10000): Boolean;
function Disconnect(const aTimeout: Integer = 10000): Boolean;
procedure Ping;
function CheckPlatform: Boolean;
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
void __fastcall WriteData(const UnicodeString aText, const int aSize = 0, const TwsStreaming aStreaming = stmNone);
void __fastcall WriteData(TStream * const aStream, const int aSize = 0, const TwsStreaming aStreaming = stmNone);
UnicodeString __fastcall WriteAndWaitData(const UnicodeString aText, const int aTimeout = 10000);
TStream * __fastcall WriteAndWaitData(TStream * const aStream, const int aSize = 0, const TwsStreaming aStreaming = stmNone, const int aTimeout = 10000);
void __fastcall Start();
void __fastcall Stop();
bool __fastcall Connect(const int aTimeout = 10000);
bool __fastcall Disconnect(const int aTimeout = 10000);
void __fastcall Ping();
bool __fastcall CheckPlatform();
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
| `WriteData` | Sends a text or binary message to the WebSocket server, optionally splitting it into fragments. |
| `WriteAndWaitData` | Sends a message and blocks the caller until the server responds or the timeout elapses. |
| `Start` | Connects to the server asynchronously from a secondary thread so the calling thread is not blocked. |
| `Stop` | Disconnects from the server asynchronously from a secondary thread so the calling thread is not blocked. |
| `Connect` | Opens the WebSocket connection synchronously and blocks the caller until the handshake completes or the timeout elapses. |
| `Disconnect` | Closes the WebSocket connection synchronously and blocks the caller until the disconnection completes or the timeout elapses. |
| `Ping` | Sends a WebSocket ping frame to the server to keep the connection alive. |
| `CheckPlatform` | Returns whether the WinHTTP WebSocket API is available on the current operating system. |

## Method details

### WriteData

Sends a text or binary message to the WebSocket server, optionally splitting it into fragments.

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

Transmits the string as a WebSocket text frame through `WinHttpWebSocketSend` on the active connection. The call runs on the calling thread and returns once the bytes have been handed to WinHTTP. When Asynchronous is `True` the send is enqueued and completes on a WinHTTP callback thread, which prevents the caller from blocking while the bytes are sent. The method is a no-op when the client is not connected, and any exception is forwarded to OnError. Use the stream overload when sending large payloads or binary data.

Reads the supplied stream from its current position and transmits the contents as a WebSocket binary frame through `WinHttpWebSocketSend`. The call runs on the calling thread and returns once the bytes have been handed to WinHTTP; when Asynchronous is `True` the send completes on a WinHTTP callback thread. The method is a no-op when the client is not connected, and any exception is forwarded to OnError. Free the stream only after the call returns (or, in asynchronous mode, after the send is complete).

**Example**

```pascal
oClient.WriteData('My First sgcWebSockets Message!.');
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

### WriteAndWaitData

Sends a message and blocks the caller until the server responds or the timeout elapses.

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

Convenience helper for request/response style exchanges over a WebSocket. It sends the text frame and then blocks the calling thread on an internal event until the next text message arrives from the server or the timeout fires. Because it blocks, it should not be called from the main UI thread unless a short timeout is used. An empty string is returned when the client is not connected or the server does not reply in time; exceptions raised by the WinHTTP API are trapped and forwarded to OnError. Use the stream overload when you need to send and receive binary payloads.

The binary counterpart to the text overload WriteAndWaitData(aText). It writes the supplied stream as a binary frame and then blocks the calling thread on an internal event until the next binary message arrives from the server or the timeout fires. Because it blocks, avoid calling it from the main UI thread with a long timeout. The return value is `nil` when the client is not connected or the server does not reply in time; exceptions are trapped and forwarded to OnError. Free both the source stream (after the call) and the returned stream when you are done with them.

**Example**

```pascal
vReply := oClient.WriteAndWaitData('ping', 5000);
if vReply <> '' then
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

### Start

Connects to the server asynchronously from a secondary thread so the calling thread is not blocked.

```pascal
procedure Start;
```

```cpp
void __fastcall Start();
```

**Remarks**

`Start` spawns an internal worker thread that sets Active := `True`, so the caller (typically the main UI thread) returns immediately instead of freezing while the TCP, TLS and WebSocket upgrade handshakes run. The connection is not ready when `Start` returns; you must wait for the OnConnect event before sending data. The call is ignored when the component is being destroyed. Use Connect if you prefer a blocking call that reports success via its return value.

**Example**

```pascal
oClient := TsgcWebSocketClient_WinHTTP.Create(nil);
oClient.Host := '127.0.0.1';
oClient.Port := 80;
oClient.Start;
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

`Stop` spawns an internal worker thread that sets Active := `False`, so the caller returns immediately rather than waiting for the WinHTTP handles to be released. The connection is not guaranteed to be closed when `Stop` returns; you must wait for the OnDisconnect event. The call is ignored when the component is being destroyed. Use Disconnect when you need a blocking call that waits for the disconnect to complete.

**Example**

```pascal
oClient.Stop;
```

### Connect

Opens the WebSocket connection synchronously and blocks the caller until the handshake completes or the timeout elapses.

```pascal
function Connect(const aTimeout: Integer = 10000): Boolean;
```

```cpp
bool __fastcall Connect(const int aTimeout = 10000);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTimeout` | `const Integer` | Maximum time in milliseconds to wait for the connection to become active. Defaults to 10000 (10 seconds). |

**Returns:** `True` when the client is connected and the WebSocket handshake completed within the timeout; `False` otherwise. (`Boolean`)

**Remarks**

`Connect` is the blocking counterpart to setting Active := `True`. It sets `Active` internally and then waits on an internal event until the WinHTTP request has been upgraded to a WebSocket session or the timeout expires. If the client is already connected, the method returns `True` immediately. When the function returns `True` it is safe to call WriteData straight away, without waiting for OnConnect. Use Start instead if you need a non-blocking call that connects from a secondary thread.

**Example**

```pascal
oClient := TsgcWebSocketClient_WinHTTP.Create(nil);
oClient.Host := '127.0.0.1';
oClient.Port := 80;
if oClient.Connect(5000) then
  oClient.WriteData('Hello from client')
else
  ShowMessage('Connection failed');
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

`Disconnect` is the blocking counterpart to setting Active := `False`. It clears `Active` and then waits on an internal event until the WinHTTP handles have been released or the timeout fires. If the client is already disconnected, the method returns `True` immediately. When Options.CleanDisconnect is enabled, a WebSocket close frame is sent through `WinHttpWebSocketClose` before the session is torn down. Use Stop instead when you need a non-blocking disconnect from a secondary thread.

**Example**

```pascal
if oClient.Disconnect(10000) then
  ShowMessage('Disconnected')
else
  ShowMessage('Not Disconnected');
```

### Ping

Sends a WebSocket ping frame to the server to keep the connection alive.

```pascal
procedure Ping;
```

```cpp
void __fastcall Ping();
```

**Remarks**

Sends an empty WebSocket ping frame through the WinHTTP WebSocket API and returns immediately without waiting for the matching pong. The method is a no-op when the client is not connected, and any exception raised by the underlying API is forwarded to OnError. The WinHTTP-based `Ping` does not accept a payload or a timeout; use the automatic keep-alive provided by HeartBeat for scheduled pings and WatchDog for automatic recovery when pongs stop arriving.

**Example**

```pascal
oClient.Ping;
```

### CheckPlatform

Returns whether the WinHTTP WebSocket API is available on the current operating system.

```pascal
function CheckPlatform: Boolean;
```

```cpp
bool __fastcall CheckPlatform();
```

**Returns:** `True` when the operating system supports the WinHTTP WebSocket API and the client can be used; `False` on older platforms where it is not available. (`Boolean`)

**Remarks**

Internally calls the Windows API `WinHttpCheckPlatform`. The WinHTTP WebSocket upgrade functions (`WinHttpWebSocketCompleteUpgrade`, `WinHttpWebSocketSend`, `WinHttpWebSocketReceive`...) were added in Windows 8 and Windows Server 2012, so this method returns `False` on Windows 7, Windows Server 2008 R2 and earlier. Call `CheckPlatform` once at application start-up before activating the component and, if it returns `False`, fall back to the Indy-based `TsgcWebSocketClient`. The method does not open a connection and can be called safely at any time.

**Example**

```pascal
oClient := TsgcWebSocketClient_WinHTTP.Create(nil);
if oClient.CheckPlatform then
begin
  oClient.URL := 'wss://www.esegece.com:2053';
  oClient.Active := true;
end
else
  ShowMessage('WinHTTP WebSocket API is not available on this platform.');
```

