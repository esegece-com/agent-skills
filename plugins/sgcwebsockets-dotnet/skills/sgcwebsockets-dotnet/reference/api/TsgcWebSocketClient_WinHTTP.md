# TsgcWebSocketClient_WinHTTP

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcWebSocketClient_WinHTTP implements a Client VCL WebSocket Component that can connect to a WebSocket Server.

TsgcWebSocketClient_WinHTTP implements a Client VCL WebSocket Component that can connect to a WebSocket Server. It is based on the WinHTTP API and requires Windows 8 or higher. Follow the steps below to configure this component:

**1.** Drop a TsgcWebSocketClient_WinHTTP component in the form

**2.** Set Host and Port (default is 80) to connect to an available WebSocket Server. You can set URL property and Host, Port, Parameters... will be updated from URL. Example: wss://127.0.0.1:8080/ws/ will result:

```csharp
    oClient = new TsgcWebSocketClient_WinHTTP();
    oClient.Host = "127.0.0.1";
    oClient.Port = 80;
    oClient.TLS = true;
    oClient.Options.Parameters = "/ws/";
```

**3.** You can select if you want TLS (secure connection) or not, disabled by default.

**4.** The following events can be used to customize the websocket client flow:

**5.** Create a procedure and set the Active property to True.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | Opens or closes the WebSocket connection to the configured server. |
| `bool Asynchronous { get; set; }` | `bool` | Switches the WinHTTP handle between asynchronous and synchronous I/O. |
| `TsgcWSAuthenticationClient_Options Authentication { get; set; }` | [TsgcWSAuthenticationClient_Options](../types/TsgcWSAuthenticationClient_Options.md) | Configures the credentials and scheme used to authenticate the WebSocket handshake. |
| `string BoundIP { get; set; }` | `string` | |
| `int BoundPort { get; set; }` | `int` | |
| `int BoundPortMax { get; set; }` | `int` | |
| `int BoundPortMin { get; set; }` | `int` | |
| `int ConnectTimeout { get; set; }` | `int` | Maximum time in milliseconds the client waits for the TCP connection to be established. |
| `TsgcWSConnection Connection { get; }` | [TsgcWSConnection](../types/TsgcWSConnection.md) | |
| `TsgcWSExtensions Extensions { get; set; }` | [TsgcWSExtensions](../types/TsgcWSExtensions.md) | |
| `bool FreeConnectionOnDestroy { get; set; }` | `bool` | |
| `TsgcWSHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSHeartBeat_Options](../types/TsgcWSHeartBeat_Options.md) | Sends periodic WebSocket ping frames to keep the connection alive. |
| `string Host { get; set; }` | `string` | IP address or DNS name of the WebSocket server the client will connect to. |
| `string LastError { get; }` | `string` | |
| `TsgcWSLogFile LogFile { get; set; }` | [TsgcWSLogFile](../types/TsgcWSLogFile.md) | Writes the connection activity and every message sent and received to a text file. |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | Controls how WebSocket events are dispatched to the main thread. |
| `TsgcWSOptionsClient Options { get; set; }` | [TsgcWSOptionsClient](../types/TsgcWSOptionsClient.md) | Customizes handshake headers and fine-tunes client behaviour such as fragmentation and UTF-8 validation. |
| `int Port { get; set; }` | `int` | TCP port used to connect to the WebSocket server. |
| `TsgcWSProxy_Options Proxy { get; set; }` | [TsgcWSProxy_Options](../types/TsgcWSProxy_Options.md) | Routes the WinHTTP connection through an HTTP proxy server. |
| `bool QueueMessages { get; set; }` | `bool` | |
| `int ReadTimeout { get; set; }` | `int` | Maximum time in milliseconds the client waits for incoming data before raising a read timeout. |
| `int ReceiveBufferSize { get; set; }` | `int` | |
| `TsgcWSSpecifications Specifications { get; set; }` | [TsgcWSSpecifications](../types/TsgcWSSpecifications.md) | |
| `TsgcTCPKeepAlive TCPKeepAlive { get; set; }` | [TsgcTCPKeepAlive](../types/TsgcTCPKeepAlive.md) | |
| `bool TLS { get; set; }` | `bool` | Enables a secure TLS/SSL connection to the WebSocket server. |
| `TsgcTLSOptions_Winhttp TLSOptions { get; set; }` | [TsgcTLSOptions_Winhttp](../types/TsgcTLSOptions_Winhttp.md) | Configures certificates, TLS version and other secure-connection details used when TLS is enabled. |
| `string URL { set; }` | `string` | Write-only shortcut that populates Host, Port, TLS and parameters from a single WebSocket URL. |
| `string Version { get; }` | `string` | Read-only string that returns the current sgcWebSockets library version. |
| `TsgcWSWatchDogClient_Options WatchDog { get; set; }` | [TsgcWSWatchDogClient_Options](../types/TsgcWSWatchDogClient_Options.md) | Automatically reconnects to the server after an unexpected disconnection. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBeforeConnect` | [TsgcWSOnBeforeConnectEvent](../types/TsgcWSOnBeforeConnectEvent.md) | Fires before the client tries to connect to the server. |
| `OnBeforeWatchDog` | [TsgcWSOnBeforeWatchDogEvent](../types/TsgcWSOnBeforeWatchDogEvent.md) | Fires before each WatchDog reconnection attempt so the application can adjust the target server or suppress the retry. |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | Fires every time the server sends a binary message to the client. |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | Fires when a WebSocket connection to the server has been successfully established. |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | Fires when the WebSocket connection has been dropped or closed. |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | Fires every time a WebSocket protocol error occurs on the connection. |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | Fires whenever an unhandled exception is raised while processing the connection. |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | Fires for every fragment received when Options.FragmentedMessages is frgAll or frgOnlyFragmented. |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) | Fires while the handshake request is being built so custom headers can be added. |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | Fires every time the server sends a text message to the client. |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool AssignedCS()` | `bool` | |
| `bool CheckPlatform()` | `bool` | Returns whether the WinHTTP WebSocket API is available on the current operating system. |
| `bool Connect(int aTimeout)` | `bool` | Opens the WebSocket connection synchronously and blocks the caller until the handshake completes or the timeout elapses. |
| `bool Disconnect(int aTimeout)` | `bool` | Closes the WebSocket connection synchronously and blocks the caller until the disconnection completes or the timeout elapses. |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `void LeaveCS()` | `void` | |
| `void Ping()` | `void` | Sends a WebSocket ping frame to the server to keep the connection alive. |
| `void QueueClear()` | `void` | |
| `void RegisterAPI(TsgcWSAPI_client aObject)` | `void` | |
| `void RegisterProtocol(TsgcWSProtocol aObject)` | `void` | |
| `void RegisterProtocol(string aProtocol)` | `void` | |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void Start()` | `void` | Connects to the server asynchronously from a secondary thread so the calling thread is not blocked. |
| `void Stop()` | `void` | Disconnects from the server asynchronously from a secondary thread so the calling thread is not blocked. |
| `void UnRegisterAPI(TsgcWSAPI_client aObject)` | `void` | |
| `void UnRegisterProtocol(TsgcWSProtocol aObject)` | `void` | |
| `void UnRegisterProtocol(string aProtocol)` | `void` | |
| `string WriteAndWaitData(string aText, int aTimeout)` | `string` | Sends a message and blocks the caller until the server responds or the timeout elapses. |
| `Stream WriteAndWaitData(Stream aStream, int aSize, TwsStreaming aStreaming, int aTimeout)` | `Stream` | Sends a message and blocks the caller until the server responds or the timeout elapses. |
| `void WriteData(string aText, int aSize, TwsStreaming aStreaming)` | `void` | Sends a text or binary message to the WebSocket server, optionally splitting it into fragments. |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` | Sends a text or binary message to the WebSocket server, optionally splitting it into fragments. |

## Method details

### CheckPlatform

Returns whether the WinHTTP WebSocket API is available on the current operating system.

```csharp
bool CheckPlatform();
```

**Returns:** `True` when the operating system supports the WinHTTP WebSocket API and the client can be used; `False` on older platforms where it is not available. (`bool`)

**Remarks**

Internally calls the Windows API `WinHttpCheckPlatform`. The WinHTTP WebSocket upgrade functions (`WinHttpWebSocketCompleteUpgrade`, `WinHttpWebSocketSend`, `WinHttpWebSocketReceive`...) were added in Windows 8 and Windows Server 2012, so this method returns `False` on Windows 7, Windows Server 2008 R2 and earlier. Call `CheckPlatform` once at application start-up before activating the component and, if it returns `False`, fall back to the Indy-based `TsgcWebSocketClient`. The method does not open a connection and can be called safely at any time.

### Connect

Opens the WebSocket connection synchronously and blocks the caller until the handshake completes or the timeout elapses.

```csharp
bool Connect(int aTimeout);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the connection to become active. Defaults to 10000 (10 seconds). |

**Returns:** `True` when the client is connected and the WebSocket handshake completed within the timeout; `False` otherwise. (`bool`)

**Remarks**

`Connect` is the blocking counterpart to setting Active := `True`. It sets `Active` internally and then waits on an internal event until the WinHTTP request has been upgraded to a WebSocket session or the timeout expires. If the client is already connected, the method returns `True` immediately. When the function returns `True` it is safe to call WriteData straight away, without waiting for OnConnect. Use Start instead if you need a non-blocking call that connects from a secondary thread.

### Disconnect

Closes the WebSocket connection synchronously and blocks the caller until the disconnection completes or the timeout elapses.

```csharp
bool Disconnect(int aTimeout);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the connection to be closed. Defaults to 10000 (10 seconds). |

**Returns:** `True` when the client has been fully disconnected within the timeout; `False` if the timeout expired first. (`bool`)

**Remarks**

`Disconnect` is the blocking counterpart to setting Active := `False`. It clears `Active` and then waits on an internal event until the WinHTTP handles have been released or the timeout fires. If the client is already disconnected, the method returns `True` immediately. When Options.CleanDisconnect is enabled, a WebSocket close frame is sent through `WinHttpWebSocketClose` before the session is torn down. Use Stop instead when you need a non-blocking disconnect from a secondary thread.

### Ping

Sends a WebSocket ping frame to the server to keep the connection alive.

```csharp
void Ping();
```

**Remarks**

Sends an empty WebSocket ping frame through the WinHTTP WebSocket API and returns immediately without waiting for the matching pong. The method is a no-op when the client is not connected, and any exception raised by the underlying API is forwarded to OnError. The WinHTTP-based `Ping` does not accept a payload or a timeout; use the automatic keep-alive provided by HeartBeat for scheduled pings and WatchDog for automatic recovery when pongs stop arriving.

### Start

Connects to the server asynchronously from a secondary thread so the calling thread is not blocked.

```csharp
void Start();
```

**Remarks**

`Start` spawns an internal worker thread that sets Active := `True`, so the caller (typically the main UI thread) returns immediately instead of freezing while the TCP, TLS and WebSocket upgrade handshakes run. The connection is not ready when `Start` returns; you must wait for the OnConnect event before sending data. The call is ignored when the component is being destroyed. Use Connect if you prefer a blocking call that reports success via its return value.

### Stop

Disconnects from the server asynchronously from a secondary thread so the calling thread is not blocked.

```csharp
void Stop();
```

**Remarks**

`Stop` spawns an internal worker thread that sets Active := `False`, so the caller returns immediately rather than waiting for the WinHTTP handles to be released. The connection is not guaranteed to be closed when `Stop` returns; you must wait for the OnDisconnect event. The call is ignored when the component is being destroyed. Use Disconnect when you need a blocking call that waits for the disconnect to complete.

### WriteAndWaitData

Sends a message and blocks the caller until the server responds or the timeout elapses.

```csharp
string WriteAndWaitData(string aText, int aTimeout);
Stream WriteAndWaitData(Stream aStream, int aSize, TwsStreaming aStreaming, int aTimeout);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | The text payload to send to the server as a WebSocket text frame. |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the server reply. Defaults to 10000 (10 seconds). |
| `aStream` | `Stream` | Source stream whose contents will be sent as a WebSocket binary frame. The caller remains the owner of the stream. |
| `aSize` | `int` | Optional fragment size in bytes; when greater than zero the outgoing stream is split into multiple fragments of this size. Use 0 (the default) to send the whole stream as a single frame. |
| `aStreaming` | `TwsStreaming` | Streaming mode for fragmented transmission (`stmNone`, `stmStart`, `stmContinue`, `stmFinish`). Defaults to `stmNone`, which sends a complete standalone message. |

**Returns:** The text message received from the server, or an empty string when the timeout expired, no connection was available, or an error occurred. A newly allocated stream containing the binary message received from the server, or `nil` when the timeout expired, no connection was available, or an error occurred. The caller is responsible for freeing the returned stream. (`string`, `Stream`)

**Remarks**

Convenience helper for request/response style exchanges over a WebSocket. It sends the text frame and then blocks the calling thread on an internal event until the next text message arrives from the server or the timeout fires. Because it blocks, it should not be called from the main UI thread unless a short timeout is used. An empty string is returned when the client is not connected or the server does not reply in time; exceptions raised by the WinHTTP API are trapped and forwarded to OnError. Use the stream overload when you need to send and receive binary payloads.

The binary counterpart to the text overload WriteAndWaitData(aText). It writes the supplied stream as a binary frame and then blocks the calling thread on an internal event until the next binary message arrives from the server or the timeout fires. Because it blocks, avoid calling it from the main UI thread with a long timeout. The return value is `nil` when the client is not connected or the server does not reply in time; exceptions are trapped and forwarded to OnError. Free both the source stream (after the call) and the returned stream when you are done with them.

### WriteData

Sends a text or binary message to the WebSocket server, optionally splitting it into fragments.

```csharp
void WriteData(string aText, int aSize, TwsStreaming aStreaming);
void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | The text payload to send to the server as a WebSocket text frame. |
| `aSize` | `int` | Optional fragment size in bytes; when greater than zero the message is split into multiple fragments of this size. Use 0 (the default) to send the whole message as a single frame. |
| `aStreaming` | `TwsStreaming` | Streaming mode for fragmented transmission (`stmNone`, `stmStart`, `stmContinue`, `stmFinish`). Defaults to `stmNone`, which sends a complete standalone message. |
| `aStream` | `Stream` | Source stream whose contents will be sent as a WebSocket binary frame. The caller remains the owner of the stream. |

**Remarks**

Transmits the string as a WebSocket text frame through `WinHttpWebSocketSend` on the active connection. The call runs on the calling thread and returns once the bytes have been handed to WinHTTP. When Asynchronous is `True` the send is enqueued and completes on a WinHTTP callback thread, which prevents the caller from blocking while the bytes are sent. The method is a no-op when the client is not connected, and any exception is forwarded to OnError. Use the stream overload when sending large payloads or binary data.

Reads the supplied stream from its current position and transmits the contents as a WebSocket binary frame through `WinHttpWebSocketSend`. The call runs on the calling thread and returns once the bytes have been handed to WinHTTP; when Asynchronous is `True` the send completes on a WinHTTP callback thread. The method is a no-op when the client is not connected, and any exception is forwarded to OnError. Free the stream only after the call returns (or, in asynchronous mode, after the send is complete).

