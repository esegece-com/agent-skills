# TsgcWebSocketClient

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

Client WebSocket component — connects to any RFC 6455 WebSocket server and sends/receives text and binary messages.

TsgcWebSocketClient implements Client WebSocket Component and can connect to a WebSocket Server. Follow the steps below to configure this component:

**1.** Create a **TsgcWebSocketClient** instance in code (`new TsgcWebSocketClient()`).

**2.** Set **Host** and **Port** (default is 80) to connect to an available WebSocket Server. You can set **URL** property and Host, Port, Parameters... will be updated from URL. **Example:** wss://127.0.0.1:8080/ws/ will result in:

```csharp
oClient = new TsgcWebSocketClient();
oClient.Host = "127.0.0.1";
oClient.Port = 80;
oClient.TLS = true;
oClient.Options.Parameters = "/ws/";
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

**7.** Set `Active = true` (or call `Connect()`) to start a new WebSocket connection.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | Opens or closes the WebSocket connection to the configured server. |
| `TsgcWSAuthenticationClient_Options Authentication { get; set; }` | [TsgcWSAuthenticationClient_Options](../types/TsgcWSAuthenticationClient_Options.md) | Configures the credentials and scheme used to authenticate the WebSocket handshake. |
| `string BoundIP { get; set; }` | `string` | |
| `int BoundPort { get; set; }` | `int` | |
| `int BoundPortMax { get; set; }` | `int` | |
| `int BoundPortMin { get; set; }` | `int` | |
| `int ConnectTimeout { get; set; }` | `int` | Maximum time in milliseconds the client waits for the TCP connection to be established. |
| `TsgcWSConnection Connection { get; }` | [TsgcWSConnection](../types/TsgcWSConnection.md) | |
| `bool DisableCS { get; set; }` | `bool` | |
| `TsgcWSExtensions Extensions { get; set; }` | [TsgcWSExtensions](../types/TsgcWSExtensions.md) | Enables WebSocket protocol extensions such as per-message deflate compression. |
| `bool FreeConnectionOnDestroy { get; set; }` | `bool` | |
| `TsgcWSHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSHeartBeat_Options](../types/TsgcWSHeartBeat_Options.md) | Sends periodic WebSocket ping frames to keep the connection alive. |
| `string Host { get; set; }` | `string` | IP address or DNS name of the WebSocket server the client will connect to. |
| `TwsIPVersion IPVersion { get; set; }` | [TwsIPVersion](../types/TwsIPVersion.md) | Selects the IP protocol version (IPv4 or IPv6) used for the TCP connection. |
| `string LastError { get; }` | `string` | Read-only string with the description of the most recent error raised by the client. |
| `int LingerState { get; set; }` | `int` | |
| `TsgcWSLoadBalancerClient_Options LoadBalancer { get; set; }` | [TsgcWSLoadBalancerClient_Options](../types/TsgcWSLoadBalancerClient_Options.md) | Connects to a sgcWebSockets Load Balancer server or to a manually defined pool of WebSocket servers. |
| `TsgcWSLogFile LogFile { get; set; }` | [TsgcWSLogFile](../types/TsgcWSLogFile.md) | Persists inbound and outbound socket traffic to a file, useful for debugging the wire protocol. |
| `long MaxMessageSize { get; set; }` | `long` | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | Controls how WebSocket events are dispatched to the main thread. |
| `TsgcWSOptionsClient Options { get; set; }` | [TsgcWSOptionsClient](../types/TsgcWSOptionsClient.md) | Customizes handshake headers and fine-tunes client behaviour such as fragmentation and UTF-8 validation. |
| `int Port { get; set; }` | `int` | TCP port used to connect to the WebSocket server. |
| `string Protocol { get; }` | `string` | |
| `TsgcWSProxy_Options Proxy { get; set; }` | [TsgcWSProxy_Options](../types/TsgcWSProxy_Options.md) | Routes the WebSocket connection through an HTTP or SOCKS proxy server. |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcWSQueueClient_Options QueueOptions { get; set; }` | [TsgcWSQueueClient_Options](../types/TsgcWSQueueClient_Options.md) | Queues outgoing Text, Binary and Ping messages so they are serialised on the connection thread. |
| `int ReadTimeout { get; set; }` | `int` | Maximum time in milliseconds the client waits for incoming data before raising a read timeout. |
| `TsgcWSSpecifications Specifications { get; set; }` | [TsgcWSSpecifications](../types/TsgcWSSpecifications.md) | Selects which WebSocket wire specifications the client is allowed to negotiate. |
| `TsgcTCPKeepAlive TCPKeepAlive { get; set; }` | [TsgcTCPKeepAlive](../types/TsgcTCPKeepAlive.md) | |
| `bool TLS { get; set; }` | `bool` | Enables a secure TLS/SSL connection to the WebSocket server. |
| `TsgcWSTLS_Options TLSOptions { get; set; }` | [TsgcWSTLS_Options](../types/TsgcWSTLS_Options.md) | Configures certificates, TLS version, ALPN, IOHandler and other secure-connection details used when TLS is enabled. |
| `TsgcWSThrottle Throttle { get; set; }` | [TsgcWSThrottle](../types/TsgcWSThrottle.md) | Limits the number of bits per second sent or received by the client socket. |
| `string URL { set; }` | `string` | Write-only shortcut that populates Host, Port, TLS and parameters from a single WebSocket URL. |
| `bool UseNagle { get; set; }` | `bool` | |
| `string Version { get; }` | `string` | Read-only string that returns the current sgcWebSockets library version. |
| `TsgcWSWatchDogClient_Options WatchDog { get; set; }` | [TsgcWSWatchDogClient_Options](../types/TsgcWSWatchDogClient_Options.md) | Automatically reconnects to the server after an unexpected disconnection. |
| `int WriteTimeout { get; set; }` | `int` | Maximum duration in milliseconds for sending data to the other peer. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBeforeConnect` | [TsgcWSOnBeforeConnectEvent](../types/TsgcWSOnBeforeConnectEvent.md) | Fires before the client tries to connect to the server. |
| `OnBeforeHeartBeat` | [TsgcWSOnBeforeHeartBeatEvent](../types/TsgcWSOnBeforeHeartBeatEvent.md) | Fires before each HeartBeat ping so the application can send a custom keep-alive message. |
| `OnBeforeWatchDog` | [TsgcWSOnBeforeWatchDogEvent](../types/TsgcWSOnBeforeWatchDogEvent.md) | Fires before each WatchDog reconnection attempt so the application can adjust the target server or suppress the retry. |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | Fires every time the server sends a binary message to the client. |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | Fires when a WebSocket connection to the server has been successfully established. |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | Fires when the WebSocket connection has been dropped or closed. |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | Fires every time a WebSocket protocol error occurs on the connection. |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | Fires whenever an unhandled exception is raised while processing the connection. |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | Fires for every fragment received when Options.FragmentedMessages is frgAll or frgOnlyFragmented. |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) | Fires when the client HTTP handshake is being built so custom headers can be added. |
| `OnLoadBalancerError` | [TsgcWSLoadBalancerErrorEvent](../types/TsgcWSLoadBalancerErrorEvent.md) | Fires when LoadBalancer is enabled and an error occurs while communicating with the Load Balancer Server. |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | Fires every time the server sends a text message to the client. |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | Fires when the outbound message queue goes from holding messages to being empty. |
| `OnSChannelVerifyPeer` | [TsgcSChannelOnVerifyPeerEvent](../types/TsgcSChannelOnVerifyPeerEvent.md) | Fires when SChannel is the TLS IOHandler so the application can verify the server certificate. |
| `OnSSLAfterCreateHandler` | [TsgcWSOnSSLAfterCreateHandler](../types/TsgcWSOnSSLAfterCreateHandler.md) | Fires after the SSL handler has been created so its properties can be customized. |
| `OnSSLGetHandler` | [TsgcWSOnSSLGetHandler](../types/TsgcWSOnSSLGetHandler.md) | Fires before the SSL handler is created so a custom handler instance can be supplied. |
| `OnSSLVerifyPeer` | [TsgcOnSSLVerifyPeer](../types/TsgcOnSSLVerifyPeer.md) | Fires when VerifyCertificate is enabled so the application can accept or reject the server certificate. |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | Fires when the outbound message queue has reached QueueOptions.MaxQueueSize, before the overflow policy is applied. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool AssignedCS()` | `bool` | |
| `bool Connect(int aTimeout)` | `bool` | Opens the WebSocket connection synchronously and blocks the caller until the handshake completes or the timeout elapses. |
| `bool Connect(out string aError, int aTimeout)` | `bool` | Opens the WebSocket connection synchronously and blocks the caller until the handshake completes or the timeout elapses. |
| `bool Connected()` | `bool` | Queries the underlying socket to determine whether the client is currently connected to the server. |
| `bool Disconnect(int aTimeout)` | `bool` | Closes the WebSocket connection synchronously and blocks the caller until the disconnection completes or the timeout elapses. |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `void LeaveCS()` | `void` | |
| `void Ping(string aText)` | `void` | Sends a WebSocket ping frame to the server and returns immediately without waiting for the pong response. |
| `bool Ping(int aTimeout, string aText)` | `bool` | Sends a WebSocket ping frame to the server and returns immediately without waiting for the pong response. |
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
| `string WriteAndWaitData(string aText, int aTimeout)` | `string` | Sends a text message and blocks the caller until the server responds with a text message or the timeout elapses. |
| `Stream WriteAndWaitData(Stream aStream, int aSize, TwsStreaming aStreaming, int aTimeout)` | `Stream` | Sends a text message and blocks the caller until the server responds with a text message or the timeout elapses. |
| `void WriteData(string aText, int aSize, TwsStreaming aStreaming)` | `void` | Sends a text message to the WebSocket server, optionally splitting it into fragments of a given size. |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` | Sends a text message to the WebSocket server, optionally splitting it into fragments of a given size. |

## Method details

### Connect

Opens the WebSocket connection synchronously and blocks the caller until the handshake completes or the timeout elapses.

```csharp
bool Connect(int aTimeout);
bool Connect(out string aError, int aTimeout);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aError` | `out string` | Returns the description of the connection error when the method fails, or an empty string on success. The same text is available afterwards in LastError. |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the connection to become active. Defaults to 10000 (10 seconds). |

**Returns:** `True` when the client is connected and the WebSocket handshake completed within the timeout; `False` otherwise. (`bool`)

**Remarks**

Connect is the blocking counterpart to setting Active := True. It sets Active internally and then waits on an internal event until the connection is established or the timeout expires. If the client is already connected, the method returns `True` immediately. When the function returns `True` it is safe to call WriteData straight away, without waiting for OnConnect. Use Start instead if you need a non-blocking call that connects from a secondary thread, or ConnectTask for a future-style non-blocking connect (Delphi 2010+).

The overload with an `out AError` parameter behaves identically but additionally returns the reason of a failed attempt, so no event handler is needed to know why the connection did not succeed. LastError is cleared before each attempt and holds the same text afterwards.

**Example**

```csharp
oClient = new TsgcWebSocketClient();
oClient.Host = "127.0.0.1";
oClient.Port = 80;
if (oClient.Connect(5000) == true)
  oClient.WriteData("Hello from client");
else
  ShowMessage("Connection failed");
```

### Connected

Queries the underlying socket to determine whether the client is currently connected to the server.

```csharp
bool Connected();
```

**Returns:** `True` if the underlying TCP client reports an active connection; `False` otherwise. (`bool`)

**Remarks**

Connected delegates to the internal Indy TCP client's `Connected` method, which performs a low-level socket probe to detect the peer status. Because that probe can block the calling thread and increase CPU usage, Connected should be used sparingly. For most situations prefer the Active property, which is a cheap flag and safe to call from any thread. Connected may raise an exception if the TCP client has not been initialized yet.

**Example**

```csharp
if (oClient.Connected())
  ShowMessage("The socket is still connected");
```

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

Disconnect is the blocking counterpart to setting Active := False. It clears Active and then waits on an internal event until the disconnect handshake finishes or the timeout fires. If the client is already disconnected, the method returns `True` immediately. When Options.CleanDisconnect is enabled, a WebSocket close frame is sent to the server before the socket is torn down. Use Stop instead when you need a non-blocking disconnect from a secondary thread.

**Example**

```csharp
if (oClient.Disconnect(10000) == true)
  ShowMessage("Disconnected");
else
  ShowMessage("Not Disconnected");
```

### Ping

Sends a WebSocket ping frame to the server and returns immediately without waiting for the pong response.

```csharp
void Ping(string aText);
bool Ping(int aTimeout, string aText);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | Optional payload to carry inside the ping frame; pass an empty string to send a ping with no payload. |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the pong reply before giving up. |

**Returns:** `True` if the server replied with a matching pong inside the timeout window; `False` otherwise. When `False` is returned the client may choose to close the connection because the peer is considered unreachable. (`bool`)

**Remarks**

This overload fires the ping and returns straight away, without blocking the caller or waiting for the matching pong. When the client has no connection, nothing is sent and the failure is reported through OnError with `Connection = nil` and the error `Data not sent, the client is not connected or its handshake has not completed.` The event fires on the calling thread before Ping returns, and no exception is raised to the caller. Set Options.RaiseDisconnectExceptions to `False` to skip this report. A ping sent before the WebSocket handshake has completed is not reported as an error, because the HeartBeat pings through this method too. Any pong received from the server is delivered asynchronously through the standard connection events. Internally exceptions are trapped and routed to OnError. Use the timeout overload of the other overload when you need confirmation that the peer is still reachable.

This overload blocks the calling thread until either the pong arrives or the timeout elapses, so it is useful for interactive liveness checks. The method returns `False` immediately when the client has no connection, and reports it through OnError with `Connection = nil`, as described for the other overload. Exceptions raised by the underlying socket are caught and forwarded to OnError. For a fire-and-forget ping that does not block, use the parameterless the other overload overload instead.

**Example**

```csharp
oClient.Ping("keepalive");
```

```csharp
if (oClient.Ping(5000, "healthcheck") == false)
  oClient.Disconnect();
```

### Start

Connects to the server asynchronously from a secondary thread so the calling thread is not blocked.

```csharp
void Start();
```

**Remarks**

Start spawns an internal worker thread that sets Active := True, so the caller (typically the main UI thread) returns immediately instead of freezing while the TCP handshake and WebSocket upgrade run. The connection is not ready when Start returns; you must wait for the OnConnect event before sending data. The call is ignored when the component is being destroyed. Use Connect if you prefer a blocking call that reports success via its return value.

Start and Stop can be called in any order and before Free: the last call wins. Start followed at once by Stop ends disconnected, and Stop followed by Start ends connected. When the client is destroyed, it waits for a pending Start or Stop, so a connect in progress can hold Free up to the connect timeout.

A connect that fails from Start is reported through the OnException event (not OnError or OnDisconnect), and the WatchDog then retries if it is enabled.

Do not free the client from one of its own event handlers that runs in the Start thread, for example OnConnect or OnException with NotifyEvents set to neNoSync, because this is not supported. Free it from another thread or after the event returns, for example with TThread.Queue.

**Example**

```csharp
oClient = new TsgcWebSocketClient();
oClient.Host = "127.0.0.1";
oClient.Port = 80;
oClient.Start();
```

### Stop

Disconnects from the server asynchronously from a secondary thread so the calling thread is not blocked.

```csharp
void Stop();
```

**Remarks**

Stop spawns an internal worker thread that sets Active := False, so the caller returns immediately rather than waiting for the socket tear-down. The connection is not guaranteed to be closed when Stop returns; you must wait for the OnDisconnect event. The call is ignored when the component is being destroyed. Use Disconnect when you need a blocking call that waits for the disconnect to complete.

Start and Stop can be called in any order and before Free: the last call wins. Start followed at once by Stop ends disconnected, and Stop followed by Start ends connected. When the client is destroyed, it waits for a pending Start or Stop, so a connect in progress can hold Free up to the connect timeout.

Do not free the client from one of its own event handlers that runs in the Start thread, for example OnConnect or OnException with NotifyEvents set to neNoSync, because this is not supported. Free it from another thread or after the event returns, for example with TThread.Queue.

**Example**

```csharp
oClient.Stop();
```

### WriteAndWaitData

Sends a text message and blocks the caller until the server responds with a text message or the timeout elapses.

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

WriteAndWaitData is a convenience helper for request/response style exchanges over a WebSocket. It sends the text frame and then blocks the calling thread on an internal event until the next text message arrives from the server or the timeout fires. Because it blocks, it should not be called from the main UI thread unless a short timeout is used. An empty string is returned when the server does not reply in time; exceptions at the socket level are trapped and forwarded to OnError. Use the stream overload when you need to send and receive binary payloads.

When the client is not connected, or its WebSocket handshake has not completed yet, WriteAndWaitData sends nothing and returns an empty string immediately instead of waiting for the timeout. The failure is reported through OnError with `Connection = nil` and the error `Data not sent, the client is not connected or its handshake has not completed.` (resourcestring `S_ERROR_CLIENT_NOT_CONNECTED`). The event fires on the calling thread before the method returns, and LastError holds the same text. No exception is raised to the caller and the client is not disconnected. Set Options.RaiseDisconnectExceptions to `False` to skip this report. When a write fails because its connection was lost and the client has already reconnected, the failure is also reported with `Connection = nil`, so the new connection stays open.

This overload is the binary counterpart to the text the other overload. It writes the supplied stream as a binary frame and then blocks the calling thread on an internal event until the next binary message arrives from the server or the timeout fires. Because it blocks, avoid calling it from the main UI thread with a long timeout. The return value is `nil` when the server does not reply in time; exceptions are trapped and forwarded to OnError. When the client is not connected, or its handshake has not completed yet, the method returns `nil` immediately without waiting for the timeout and reports the failure through OnError with `Connection = nil`, as described for the text overload. Free both the source stream (after the call) and the returned stream when you are done with them.

**Example**

```csharp
string vReply = oClient.WriteAndWaitData("ping", 5000);
if (vReply != "")
  ShowMessage(vReply);
```

```csharp
byte[] request = File.ReadAllBytes("request.bin");
TStream oReply = oClient.WriteAndWaitData(request, 0, TwsStreaming.stmNone, 5000);
if (oReply != null)
{
  // consume oReply, then dispose it
  oReply.Free();
}
```

### WriteData

Sends a text message to the WebSocket server, optionally splitting it into fragments of a given size.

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

WriteData transmits the string as a WebSocket text frame on the active connection. By default the call runs on the calling thread and returns once the bytes are handed to the socket. When QueueOptions.Text is set to a value other than `qmNone`, the message is queued and actually sent from the connection's own thread, which prevents locks when several threads write concurrently. Any socket exception is forwarded to OnError. Use the stream overload when sending large payloads or binary data.

When the client is not connected, or its WebSocket handshake has not completed yet, nothing is sent and the failure is reported through OnError with `Connection = nil` and the error `Data not sent, the client is not connected or its handshake has not completed.` (resourcestring `S_ERROR_CLIENT_NOT_CONNECTED`). The event fires on the calling thread before WriteData returns, and LastError holds the same text. No exception is raised to the caller and the client is not disconnected. Set Options.RaiseDisconnectExceptions to `False` to skip this report and drop the message silently, as earlier versions did. When a write fails because its connection was lost and the client has already reconnected, the failure is also reported with `Connection = nil`, so the new connection stays open.

WriteData reads the supplied stream from its current position and transmits the contents as a WebSocket binary frame. The call runs on the calling thread by default; when QueueOptions.Binary is set to a value other than `qmNone`, the message is queued and actually dispatched from the connection thread. Socket exceptions are captured and forwarded to OnError. When the client is not connected, or its handshake has not completed yet, nothing is sent and the failure is reported through OnError with `Connection = nil`, as described for the text overload. Free the stream only after the call returns (or, when queuing, after the send is complete).

**Example**

```csharp
oClient.WriteData("My First sgcWebSockets Message!.");
```

```csharp
byte[] bytes = File.ReadAllBytes("payload.bin");
oClient.WriteData(bytes);
```

