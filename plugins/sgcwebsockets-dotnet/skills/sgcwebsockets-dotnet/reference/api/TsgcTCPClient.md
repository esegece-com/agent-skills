# TsgcTCPClient

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcTCP_Client_WS

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

| Property | Type | Description |
| --- | --- | --- |
| `bool Active { get; set; }` | `bool` | Opens or closes the raw TCP connection to the configured server. |
| `TsgcWSAuthenticationClient_Options Authentication { get; set; }` | [TsgcWSAuthenticationClient_Options](../types/TsgcWSAuthenticationClient_Options.md) | |
| `string BoundIP { get; set; }` | `string` | Local IP address the client socket is bound to before connecting. |
| `int BoundPort { get; set; }` | `int` | Local TCP port the client socket is bound to before connecting. |
| `int BoundPortMax { get; set; }` | `int` | Upper bound of the local port range when binding the outbound connection to a range of ports. |
| `int BoundPortMin { get; set; }` | `int` | Lower bound of the local port range when binding the outbound connection to a range of ports. |
| `int ConnectTimeout { get; set; }` | `int` | Maximum time in milliseconds the client waits for the TCP connection to be established. |
| `TsgcWSConnection Connection { get; }` | [TsgcWSConnection](../types/TsgcWSConnection.md) | |
| `bool DisableCS { get; set; }` | `bool` | |
| `TsgcWSExtensions Extensions { get; set; }` | [TsgcWSExtensions](../types/TsgcWSExtensions.md) | |
| `bool FreeConnectionOnDestroy { get; set; }` | `bool` | |
| `TsgcWSHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSHeartBeat_Options](../types/TsgcWSHeartBeat_Options.md) | Triggers a periodic application-level heartbeat to keep the connection alive and detect stalls. |
| `string Host { get; set; }` | `string` | IP address or DNS name of the TCP server the client will connect to. |
| `TwsIPVersion IPVersion { get; set; }` | [TwsIPVersion](../types/TwsIPVersion.md) | Selects the IP protocol version (IPv4 or IPv6) used for the TCP connection. |
| `string LastError { get; }` | `string` | |
| `int LingerState { get; set; }` | `int` | Configures the `SO_LINGER` socket option used when the client closes the connection. |
| `TsgcWSLoadBalancerClient_Options LoadBalancer { get; set; }` | [TsgcWSLoadBalancerClient_Options](../types/TsgcWSLoadBalancerClient_Options.md) | |
| `TsgcWSLogFile LogFile { get; set; }` | [TsgcWSLogFile](../types/TsgcWSLogFile.md) | Persists inbound and outbound socket traffic to a file, useful for debugging the wire protocol. |
| `long MaxMessageSize { get; set; }` | `long` | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | Controls how connection events are dispatched to the main thread. |
| `TsgcWSOptionsClient Options { get; set; }` | [TsgcWSOptionsClient](../types/TsgcWSOptionsClient.md) | |
| `int Port { get; set; }` | `int` | TCP port used to connect to the remote server. |
| `string Protocol { get; }` | `string` | |
| `TsgcWSProxy_Options Proxy { get; set; }` | [TsgcWSProxy_Options](../types/TsgcWSProxy_Options.md) | Routes the TCP connection through an HTTP or SOCKS proxy server. |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcWSQueueClient_Options QueueOptions { get; set; }` | [TsgcWSQueueClient_Options](../types/TsgcWSQueueClient_Options.md) | Queues outgoing text, binary and ping messages so they are serialised on the connection thread. |
| `int ReadTimeout { get; set; }` | `int` | Maximum time in milliseconds the client waits for incoming data before raising a read timeout. |
| `TsgcWSSpecifications Specifications { get; set; }` | [TsgcWSSpecifications](../types/TsgcWSSpecifications.md) | |
| `TsgcTCPKeepAlive TCPKeepAlive { get; set; }` | [TsgcTCPKeepAlive](../types/TsgcTCPKeepAlive.md) | Enables OS-level TCP keep-alive probes on the client socket. |
| `bool TLS { get; set; }` | `bool` | Enables a secure TLS/SSL connection to the TCP server. |
| `TsgcWSTLS_Options TLSOptions { get; set; }` | [TsgcWSTLS_Options](../types/TsgcWSTLS_Options.md) | Configures certificates, TLS version, ALPN, IOHandler and other secure-connection details used when TLS is enabled. |
| `TsgcWSThrottle Throttle { get; set; }` | [TsgcWSThrottle](../types/TsgcWSThrottle.md) | Limits the number of bits per second sent or received by the client socket. |
| `string URL { set; }` | `string` | |
| `bool UseNagle { get; set; }` | `bool` | Enables or disables Nagle's algorithm (`TCP_NODELAY`) on the client socket. |
| `string Version { get; }` | `string` | |
| `TsgcWSWatchDogClient_Options WatchDog { get; set; }` | [TsgcWSWatchDogClient_Options](../types/TsgcWSWatchDogClient_Options.md) | Automatically reconnects to the server after an unexpected disconnection. |
| `int WriteTimeout { get; set; }` | `int` | Maximum duration in milliseconds for sending data to the other peer. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBeforeConnect` | [TsgcWSOnBeforeConnectEvent](../types/TsgcWSOnBeforeConnectEvent.md) | |
| `OnBeforeHeartBeat` | [TsgcWSOnBeforeHeartBeatEvent](../types/TsgcWSOnBeforeHeartBeatEvent.md) | Fires before each HeartBeat tick so the application can send a custom keep-alive payload. |
| `OnBeforeWatchDog` | [TsgcWSOnBeforeWatchDogEvent](../types/TsgcWSOnBeforeWatchDogEvent.md) | Fires before each WatchDog reconnection attempt so the application can adjust the target server or suppress the retry. |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | Fires when raw bytes have been received from the TCP server. |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | Fires when the TCP connection to the server has been successfully established. |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | Fires when the TCP connection has been dropped or closed. |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | Fires every time a non-fatal error is reported on the TCP connection. |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | Fires whenever an unhandled exception is raised while processing the TCP connection. |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) | |
| `OnLoadBalancerError` | [TsgcWSLoadBalancerErrorEvent](../types/TsgcWSLoadBalancerErrorEvent.md) | |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | Fires when raw bytes received from the TCP server can be surfaced as text. |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSChannelVerifyPeer` | [TsgcSChannelOnVerifyPeerEvent](../types/TsgcSChannelOnVerifyPeerEvent.md) | Fires when SChannel is the TLS IOHandler so the application can verify the server certificate. |
| `OnSSLAfterCreateHandler` | [TsgcWSOnSSLAfterCreateHandler](../types/TsgcWSOnSSLAfterCreateHandler.md) | Fires after the SSL handler has been created so its properties can be customized. |
| `OnSSLGetHandler` | [TsgcWSOnSSLGetHandler](../types/TsgcWSOnSSLGetHandler.md) | Fires before the SSL handler is created so a custom handler instance can be supplied. |
| `OnSSLVerifyPeer` | [TsgcOnSSLVerifyPeer](../types/TsgcOnSSLVerifyPeer.md) | Fires when VerifyCertificate is enabled so the application can accept or reject the server certificate. |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool AssignedCS()` | `bool` | |
| `bool Connect(int aTimeout)` | `bool` | Opens the TCP connection synchronously and blocks the caller until the socket is connected or the timeout elapses. |
| `bool Connect(out string aError, int aTimeout)` | `bool` | Opens the TCP connection synchronously and blocks the caller until the socket is connected or the timeout elapses. |
| `bool Connected()` | `bool` | Queries the underlying socket to determine whether the client is currently connected to the server. |
| `bool Disconnect(int aTimeout)` | `bool` | Closes the TCP connection synchronously and blocks the caller until the socket is closed or the timeout elapses. |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `void LeaveCS()` | `void` | |
| `void Ping(string aText)` | `void` | |
| `bool Ping(int aTimeout, string aText)` | `bool` | |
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
| `string WriteAndWaitData(string aText, int aTimeout)` | `string` | Sends a message and blocks the caller until the server responds with a matching reply or the timeout elapses. |
| `Stream WriteAndWaitData(Stream aStream, int aSize, TwsStreaming aStreaming, int aTimeout)` | `Stream` | Sends a message and blocks the caller until the server responds with a matching reply or the timeout elapses. |
| `void WriteData(string aText, int aSize, TwsStreaming aStreaming)` | `void` | Sends a text or binary message to the TCP server over the raw socket. |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` | Sends a text or binary message to the TCP server over the raw socket. |

## Method details

### Connect

Opens the TCP connection synchronously and blocks the caller until the socket is connected or the timeout elapses.

```csharp
bool Connect(int aTimeout);
bool Connect(out string aError, int aTimeout);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the connection to become active. Defaults to 10000 (10 seconds). |

**Returns:** `True` when the TCP socket has been established within the timeout; `False` otherwise. (`bool`)

**Remarks**

Connect is the blocking counterpart to setting Active := True. It sets Active internally and then waits on an internal event until the TCP handshake completes or the timeout expires. Unlike the WebSocket client there is no HTTP upgrade step, so the method returns as soon as the raw socket (and the TLS negotiation, when enabled) is established. If the client is already connected, the method returns `True` immediately. When the function returns `True` it is safe to call WriteData straight away, without waiting for OnConnect. Use Start instead if you need a non-blocking call that connects from a secondary thread.

**Example**

```csharp
oClient = new TsgcTCPClient();
oClient.Host = "127.0.0.1";
oClient.Port = 5000;
if (oClient.Connect(5000) == true)
  oClient.WriteData("Hello Server");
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

Closes the TCP connection synchronously and blocks the caller until the socket is closed or the timeout elapses.

```csharp
bool Disconnect(int aTimeout);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the connection to be closed. Defaults to 10000 (10 seconds). |

**Returns:** `True` when the client has been fully disconnected within the timeout; `False` if the timeout expired first. (`bool`)

**Remarks**

Disconnect is the blocking counterpart to setting Active := False. It clears Active and then waits on an internal event until the socket is torn down or the timeout fires. If the client is already disconnected, the method returns `True` immediately. Because the TCP client does not exchange a protocol-level close frame, the socket is simply shut down at the transport level. Use Stop instead when you need a non-blocking disconnect from a secondary thread.

**Example**

```csharp
if (oClient.Disconnect(10000) == true)
  ShowMessage("Disconnected");
else
  ShowMessage("Not Disconnected");
```

### Start

Connects to the server asynchronously from a secondary thread so the calling thread is not blocked.

```csharp
void Start();
```

**Remarks**

Start spawns an internal worker thread that sets Active := True, so the caller (typically the main UI thread) returns immediately instead of freezing while the TCP handshake runs. Because the TCP client does not perform a WebSocket upgrade, no HTTP exchange takes place; only the raw socket (and the TLS negotiation, when enabled) is established in the background. The connection is not ready when Start returns; you must wait for the OnConnect event before sending data. The call is ignored when the component is being destroyed. Use Connect if you prefer a blocking call that reports success via its return value.

**Example**

```csharp
oClient = new TsgcTCPClient();
oClient.Host = "127.0.0.1";
oClient.Port = 5000;
oClient.Start();
```

### Stop

Disconnects from the server asynchronously from a secondary thread so the calling thread is not blocked.

```csharp
void Stop();
```

**Remarks**

Stop spawns an internal worker thread that sets Active := False, so the caller returns immediately rather than waiting for the socket tear-down. The connection is not guaranteed to be closed when Stop returns; you must wait for the OnDisconnect event. The call is ignored when the component is being destroyed. Use Disconnect when you need a blocking call that waits for the disconnect to complete.

**Example**

```csharp
oClient.Stop();
```

### WriteAndWaitData

Sends a message and blocks the caller until the server responds with a matching reply or the timeout elapses.

```csharp
string WriteAndWaitData(string aText, int aTimeout);
Stream WriteAndWaitData(Stream aStream, int aSize, TwsStreaming aStreaming, int aTimeout);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | The text payload to send to the server. The bytes are written straight to the TCP socket without any framing header. |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the server reply. Defaults to 10000 (10 seconds). |
| `aStream` | `Stream` | Source stream whose contents will be written to the socket as raw bytes. The caller remains the owner of the stream. |
| `aSize` | `int` | Optional fragment size in bytes; when greater than zero the outgoing stream is split into multiple chunks of this size. Use 0 (the default) to send the whole stream in a single write. |
| `aStreaming` | `TwsStreaming` | Streaming mode for fragmented transmission (`stmNone`, `stmStart`, `stmContinue`, `stmFinish`). Defaults to `stmNone`, which sends the stream as a single standalone write. |

**Returns:** The text message received from the server, or an empty string when the timeout expired, no connection was available, or an error occurred. A newly allocated stream containing the binary reply received from the server, or `nil` when the timeout expired, no connection was available, or an error occurred. The caller is responsible for freeing the returned stream. (`string`, `Stream`)

**Remarks**

WriteAndWaitData is a convenience helper for request/response style exchanges over a plain TCP socket. It writes the string as raw bytes and then blocks the calling thread on an internal event until the next inbound text payload arrives or the timeout fires. Because the TCP client does not frame messages, the peer must return a self-delimited reply that the component can surface through OnMessage. Because the call blocks, it should not be invoked from the main UI thread unless a short timeout is used. An empty string is returned when the server does not reply in time; exceptions at the socket level are trapped and forwarded to OnError. Use the stream overload when you need to send and receive binary payloads.

When the client is not connected, WriteAndWaitData sends nothing and returns an empty string immediately instead of waiting for the timeout. The failure is reported through OnError with `Connection = nil` and the error `Data not sent, the client is not connected or its handshake has not completed.` (resourcestring `S_ERROR_CLIENT_NOT_CONNECTED`). The event fires on the calling thread before the method returns, and `LastError` holds the same text. No exception is raised to the caller and the client is not disconnected. Set `Options.RaiseDisconnectExceptions` to `False` in code to skip this report.

This overload is the binary counterpart to the text overload. It writes the supplied stream as raw bytes on the TCP socket and then blocks the calling thread on an internal event until the next inbound binary payload arrives via OnBinary or the timeout fires. Because the TCP client does not wrap data in frames, the peer must send a self-delimited reply that the component can deliver as a discrete message. Because the call blocks, avoid invoking it from the main UI thread with a long timeout. The return value is `nil` when the server does not reply in time; exceptions are trapped and forwarded to OnError. When the client is not connected, the method returns `nil` immediately without waiting for the timeout and reports the failure through OnError with `Connection = nil`, as described for the text overload. Free both the source stream (after the call) and the returned stream when you are done with them.

**Example**

```csharp
string vReply = oClient.WriteAndWaitData("REQUEST", 5000);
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

Sends a text or binary message to the TCP server over the raw socket.

```csharp
void WriteData(string aText, int aSize, TwsStreaming aStreaming);
void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | The text payload to send to the server. The bytes are written straight to the TCP socket without any framing header. |
| `aSize` | `int` | Optional fragment size in bytes; when greater than zero the payload is split into multiple chunks of this size. Use 0 (the default) to send the whole payload in a single write. |
| `aStreaming` | `TwsStreaming` | Streaming mode for fragmented transmission (`stmNone`, `stmStart`, `stmContinue`, `stmFinish`). Defaults to `stmNone`, which sends the payload as a single standalone write. |
| `aStream` | `Stream` | Source stream whose contents will be written to the socket as raw bytes. The caller remains the owner of the stream. |

**Remarks**

WriteData transmits the string as raw bytes on the active TCP connection. Unlike the WebSocket client there is no text frame header; the peer receives exactly the bytes you send, so both ends must agree on a separator or length prefix. By default the call runs on the calling thread and returns once the bytes are handed to the socket. When QueueOptions.Text is set to a value other than `qmNone`, the message is queued and actually sent from the connection's own thread, which prevents locks when several threads write concurrently. Any socket exception is forwarded to OnError. Use the stream overload when sending large payloads or binary data.

When the client is not connected, nothing is sent and the failure is reported through OnError with `Connection = nil` and the error `Data not sent, the client is not connected or its handshake has not completed.` (resourcestring `S_ERROR_CLIENT_NOT_CONNECTED`). The event fires on the calling thread before WriteData returns, and `LastError` holds the same text. No exception is raised to the caller and the client is not disconnected. Set `Options.RaiseDisconnectExceptions` to `False` in code to skip this report and drop the message silently, as earlier versions did. When a write fails because its connection was lost and the client has already reconnected, the failure is also reported with `Connection = nil`, so the new connection stays open.

WriteData reads the supplied stream from its current position and transmits the contents as raw bytes on the TCP socket. Because the TCP client does not wrap data in WebSocket frames, the peer must know how to delimit the incoming bytes (typically via a length prefix or an application-level separator). The call runs on the calling thread by default; when QueueOptions.Binary is set to a value other than `qmNone`, the message is queued and actually dispatched from the connection thread. Socket exceptions are captured and forwarded to OnError. When the client is not connected, nothing is sent and the failure is reported through OnError with `Connection = nil`, as described for the text overload. Free the stream only after the call returns (or, when queuing, after the send is complete).

**Example**

```csharp
oClient.WriteData("Hello Server");
```

```csharp
byte[] bytes = File.ReadAllBytes("payload.bin");
oClient.WriteData(bytes);
```

