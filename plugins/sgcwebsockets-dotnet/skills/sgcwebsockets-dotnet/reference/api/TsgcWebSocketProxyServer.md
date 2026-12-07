# TsgcWebSocketProxyServer

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcWebSocketProxyServer implements a WebSocket Server Component that listens for client WebSocket connections and forwards data connections to a normal TCP/IP server.

TsgcWebSocketProxyServer implements a WebSocket Server Component that listens for client WebSocket connections and forwards data connections to a normal TCP/IP server. This is especially useful for browser connections because it allows a browser to virtually connect to any server.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWSAPIKeyManager APIKeyManager { get; set; }` | `TsgcWSAPIKeyManager` | |
| `bool Active { get; set; }` | `bool` | Starts or stops the proxy, opening the listening sockets that accept downstream WebSocket clients. |
| `TsgcWSAuthenticationServer_Options Authentication { get; set; }` | [TsgcWSAuthenticationServer_Options](../types/TsgcWSAuthenticationServer_Options.md) | Enables and configures user/password authentication for incoming WebSocket clients connecting to the proxy. |
| `TsgcWSBindings Bindings { get; set; }` | [TsgcWSBindings](../types/TsgcWSBindings.md) | Collection of IP/Port pairs the proxy listens on for incoming downstream WebSocket clients. |
| `IsgcWSLoadBalancerClient ClientLoadBalancer { get; set; }` | [IsgcWSLoadBalancerClient](../types/IsgcWSLoadBalancerClient.md) | |
| `int Count { get; }` | `int` | |
| `TsgcWSExtensions Extensions { get; set; }` | [TsgcWSExtensions](../types/TsgcWSExtensions.md) | Configures WebSocket protocol extensions such as per-message deflate compression for the downstream leg. |
| `TsgcWSFallBack_Options FallBack { get; set; }` | [TsgcWSFallBack_Options](../types/TsgcWSFallBack_Options.md) | Provides Server-Sent Events as an alternative transport for browsers that do not support native WebSockets. |
| `TsgcWSFirewall Firewall { get; set; }` | [TsgcWSFirewall](../types/TsgcWSFirewall.md) | |
| `TsgcWSServerGroups Groups { get; set; }` | [TsgcWSServerGroups](../types/TsgcWSServerGroups.md) | |
| `TsgcWSHTTP2Server_Options HTTP2Options { get; set; }` | [TsgcWSHTTP2Server_Options](../types/TsgcWSHTTP2Server_Options.md) | |
| `TsgcWSHTTP3Server_Options HTTP3Options { get; set; }` | [TsgcWSHTTP3Server_Options](../types/TsgcWSHTTP3Server_Options.md) | |
| `TsgcHTTPUploadFilesServer HTTPUploadFiles { get; set; }` | [TsgcHTTPUploadFilesServer](../types/TsgcHTTPUploadFilesServer.md) | |
| `TsgcWSHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSHeartBeat_Options](../types/TsgcWSHeartBeat_Options.md) | |
| `TsgcWSIOHandler_Options IOHandlerOptions { get; set; }` | [TsgcWSIOHandler_Options](../types/TsgcWSIOHandler_Options.md) | |
| `TsgcWSConnectionServer this[int aIndex] { get; }` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) | |
| `string LastError { get; }` | `string` | |
| `TsgcWSLoadBalancerServer_Options LoadBalancer { get; set; }` | [TsgcWSLoadBalancerServer_Options](../types/TsgcWSLoadBalancerServer_Options.md) | Configures the built-in client used to register this proxy with a Load Balancer Server instance. |
| `TsgcWSLogFile LogFile { get; set; }` | [TsgcWSLogFile](../types/TsgcWSLogFile.md) | Writes every incoming and outgoing socket message to a log file for debugging and auditing. |
| `int MaxConnections { get; set; }` | `int` | Maximum number of concurrent downstream client connections accepted by the proxy. |
| `long MaxMessageSize { get; set; }` | `long` | Maximum size in bytes of an inbound WebSocket message; protects the server from memory-exhaustion attacks. |
| `long MaxReadBufferSize { get; set; }` | `long` | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `TsgcWSOptimization_Options Optimizations { get; set; }` | [TsgcWSOptimization_Options](../types/TsgcWSOptimization_Options.md) | |
| `TsgcWSOptionsServer Options { get; set; }` | [TsgcWSOptionsServer](../types/TsgcWSOptionsServer.md) | Bundles miscellaneous proxy behaviour flags: fragment handling, timeouts, HTTP test pages and UTF-8 validation. |
| `int Port { get; set; }` | `int` | TCP port on which the proxy accepts incoming downstream WebSocket connections. |
| `TsgcWSProxyServer_Options Proxy { get; set; }` | [TsgcWSProxyServer_Options](../types/TsgcWSProxyServer_Options.md) | Identifies the upstream target — the real WebSocket/TCP server to which every accepted client is transparently forwarded. |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcWSQueueServer_Options QueueOptions { get; set; }` | [TsgcWSQueueServer_Options](../types/TsgcWSQueueServer_Options.md) | |
| `TsgcWSRateLimiter RateLimiter { get; set; }` | `TsgcWSRateLimiter` | |
| `int ReadEmptySource { get; set; }` | `int` | |
| `int ReadStartSSL { get; set; }` | `int` | |
| `bool SSL { get; set; }` | `bool` | Enables TLS/SSL on the downstream listener so that clients can connect to the proxy using `wss://` or `https://`. |
| `TsgcWSSSL_Options SSLOptions { get; set; }` | [TsgcWSSSL_Options](../types/TsgcWSSSL_Options.md) | Holds certificate paths, TLS version selection and OpenSSL tuning for the downstream TLS listener. |
| `TsgcWSSecurity_Options SecurityOptions { get; set; }` | [TsgcWSSecurity_Options](../types/TsgcWSSecurity_Options.md) | Defines handshake admission rules: allowed origins and RFC 6455 handshake validation. |
| `TsgcWSSpecifications Specifications { get; set; }` | [TsgcWSSpecifications](../types/TsgcWSSpecifications.md) | Enables or disables the WebSocket protocol specifications the proxy will accept from downstream clients. |
| `TsgcTCPKeepAlive TCPKeepAlive { get; set; }` | [TsgcTCPKeepAlive](../types/TsgcTCPKeepAlive.md) | |
| `bool ThreadPool { get; set; }` | `bool` | Enables a thread pool that recycles worker threads instead of destroying them when proxied connections close. |
| `TsgcWSThreadPool_Options ThreadPoolOptions { get; set; }` | [TsgcWSThreadPool_Options](../types/TsgcWSThreadPool_Options.md) | Configures the size and upper bound of the reusable thread pool used when ThreadPool is enabled. |
| `TsgcWSThrottle Throttle { get; set; }` | [TsgcWSThrottle](../types/TsgcWSThrottle.md) | Caps the bandwidth (bits per second) that the proxy reads from or writes to each downstream connection. |
| `bool UseNagle { get; set; }` | `bool` | |
| `string Version { get; }` | `string` | Read-only string with the sgcWebSockets library version embedded in the binary. |
| `TsgcWSWatchDogServer_Options WatchDog { get; set; }` | [TsgcWSWatchDogServer_Options](../types/TsgcWSWatchDogServer_Options.md) | |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnAuthentication` | [TsgcWSAuthenticationEvent](../types/TsgcWSAuthenticationEvent.md) | Fires when authentication is enabled so the application can check user and password and accept or reject the downstream client connection. |
| `OnBeforeHeartBeat` | [TsgcWSOnBeforeHeartBeatEvent](../types/TsgcWSOnBeforeHeartBeatEvent.md) | Fires before each HeartBeat ping so the application can implement a custom keep-alive for a downstream WebSocket client. |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | Fires every time a downstream WebSocket client sends a binary message, before the proxy forwards it upstream. |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | Fires every time a WebSocket connection is established with a downstream client and the proxy opens the upstream TCP session. |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | Fires every time a WebSocket connection with a downstream client is dropped and the upstream TCP session is closed. |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | Fires whenever a WebSocket protocol error occurs on a downstream client connection handled by the proxy. |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | Fires whenever an unhandled exception is raised while processing a downstream connection or its upstream forwarding. |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | Fires when a fragment of a message is received from a downstream client (only when Options.FragmentedMessages is frgAll or frgOnlyFragmented). |
| `OnHTTPUploadAfterSaveFile` | [TsgcWSHTTPUploadAfterSaveFileEvent](../types/TsgcWSHTTPUploadAfterSaveFileEvent.md) | |
| `OnHTTPUploadBeforeCreatePostStream` | [TsgcWSHTTPBeforeCreatePostStream](../types/TsgcWSHTTPBeforeCreatePostStream.md) | |
| `OnHTTPUploadBeforeSaveFile` | [TsgcWSHTTPUploadBeforeSaveFileEvent](../types/TsgcWSHTTPUploadBeforeSaveFileEvent.md) | |
| `OnHTTPUploadReadInput` | [TsgcWSHTTPUploadReadInputEvent](../types/TsgcWSHTTPUploadReadInputEvent.md) | |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) | Fires after the handshake with a downstream client is evaluated and before the response is sent. |
| `OnLoadBalancerConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | Fires when the proxy server connects to the Load Balancer Server. |
| `OnLoadBalancerDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | Fires when the proxy server disconnects from the Load Balancer Server. |
| `OnLoadBalancerError` | [TsgcWSLoadBalancerErrorEvent](../types/TsgcWSLoadBalancerErrorEvent.md) | Fires when an error occurs communicating with the Load Balancer Server. |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | Fires every time a downstream WebSocket client sends a text message, before the proxy forwards it upstream. |
| `OnNegotiateAuthentication` | [TsgcWSNegotiateAuthenticationEvent](../types/TsgcWSNegotiateAuthenticationEvent.md) | Fires when a Kerberos or NTLM (Negotiate) exchange completes so the application can accept or reject the authenticated principal. |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSSLALPNSelect` | [TsgcWSOnSSLALPNSelect](../types/TsgcWSOnSSLALPNSelect.md) | Fires during an ALPN-enabled handshake with a downstream client so the application can pick which protocol to negotiate. |
| `OnSSLAfterCreateHandler` | [TsgcWSOnSSLAfterCreateHandler](../types/TsgcWSOnSSLAfterCreateHandler.md) | Fires after the SSL handler has been created so its properties can be customized. |
| `OnSSLGetHandler` | [TsgcWSOnSSLGetHandler](../types/TsgcWSOnSSLGetHandler.md) | Fires before the SSL handler is created so a custom server-side handler instance can be supplied. |
| `OnSSLVerifyPeer` | [TsgcOnSSLVerifyPeer](../types/TsgcOnSSLVerifyPeer.md) | Fires when VerifyCertificate is enabled and a downstream client presents a certificate to be accepted or rejected. |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |
| `OnShutdown` | `EventHandler` | Fires after the proxy server has stopped and no more connections are accepted. |
| `OnStartup` | `EventHandler` | Fires after the proxy server has started and is ready to accept connections. |
| `OnTCPConnect` | [TsgcWSOnTCPConnect](../types/TsgcWSOnTCPConnect.md) | Fires after a downstream client connects at TCP level and before the WebSocket handshake, so the connection can be accepted or rejected. |
| `OnUnknownAuthentication` | [TsgcWSUnknownAuthenticationEvent](../types/TsgcWSUnknownAuthenticationEvent.md) | Fires when authentication is enabled and the authentication method of a downstream client is not recognized by the server. |
| `OnUnknownProtocol` | [TsgcWSUnknownProtocolEvent](../types/TsgcWSUnknownProtocolEvent.md) | Fires when the first message from a downstream client does not match a known protocol so the connection can be accepted or rejected. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool AssignedCS()` | `bool` | |
| `void Broadcast(string aMessage, string aChannel, string aProtocol, string Exclude, string Include)` | `void` | Sends the same message to all connected WebSocket clients on the proxy, optionally filtered by channel, protocol, or connection GUID list. |
| `void Broadcast(Stream aStream, string aChannel, string aProtocol, string Exclude, string Include, int aSize, TwsStreaming aStreaming)` | `void` | Sends the same message to all connected WebSocket clients on the proxy, optionally filtered by channel, protocol, or connection GUID list. |
| `TsgcWSConnectionServer Connections(int aIndex)` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) | |
| `TsgcWSConnectionServer ConnectionsByGUID(string aGuid)` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) | |
| `void DisconnectAll()` | `void` | Disconnects every active WebSocket client and its paired upstream TCP link while keeping the proxy listening for new connections. |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `void LeaveCS()` | `void` | |
| `IReadOnlyList<TsgcWSConnectionServer> LockList()` | `IReadOnlyList<TsgcWSConnectionServer>` | |
| `void OnServerAuthenticationEvent(TsgcWSConnection Connection, string aUser, string aPassword, ref bool aAuthenticated)` | `void` | |
| `void Ping(string aText)` | `void` | Sends a WebSocket ping frame to every connected client on the browser-facing side of the proxy. |
| `void QueueClear()` | `void` | |
| `void ReStart()` | `void` | Stops and then restarts the proxy server from a secondary thread, useful after changing bindings, ports, or the upstream target at runtime. |
| `void RegisterProtocol(TsgcWSProtocol aObject)` | `void` | |
| `void RegisterProtocol(string aProtocol)` | `void` | |
| `void ReloadCertificates()` | `void` | Installs a renewed TLS certificate without stopping the server; new TLS handshakes use it and open connections keep the old one until they close. |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void Start()` | `void` | Starts the proxy server from a secondary thread so the calling thread is not blocked while bindings are opened. |
| `void Stop()` | `void` | Stops the proxy server from a secondary thread so the calling thread is not blocked while connections are closed. |
| `void UnLockList()` | `void` | |
| `void UnRegisterProtocol(TsgcWSProtocol aObject)` | `void` | |
| `void UnRegisterProtocol(string aProtocol)` | `void` | |
| `bool WriteData(string aGuid, string aMessage)` | `bool` | Sends a message to a single WebSocket client on the proxy identified by its connection GUID. |
| `bool WriteData(string aGuid, Stream aStream, int aSize, TwsStreaming aStreaming)` | `bool` | Sends a message to a single WebSocket client on the proxy identified by its connection GUID. |

## Method details

### Broadcast

Sends the same message to all connected WebSocket clients on the proxy, optionally filtered by channel, protocol, or connection GUID list.

```csharp
void Broadcast(string aMessage, string aChannel, string aProtocol, string Exclude, string Include);
void Broadcast(Stream aStream, string aChannel, string aProtocol, string Exclude, string Include, int aSize, TwsStreaming aStreaming);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `string` | Text payload delivered to each matching WebSocket client as a text frame. |
| `aChannel` | `string` | When non-empty, the message is sent only to clients subscribed to the given channel. |
| `aProtocol` | `string` | When non-empty, the message is sent only to clients using the given WebSocket sub-protocol. |
| `Exclude` | `string` | Comma-separated list of connection GUIDs that must be skipped by this broadcast. |
| `Include` | `string` | Comma-separated list of connection GUIDs restricting the broadcast to that subset; ignored when empty. |
| `aStream` | `Stream` | Source stream whose contents are delivered to each matching WebSocket client as a binary frame. The caller remains the owner of the stream. |
| `aSize` | `int` | Optional fragment size in bytes; when greater than zero each client receives the stream split into fragments of this size. Use 0 (the default) to send the whole stream as a single frame. |
| `aStreaming` | `TwsStreaming` | Streaming mode for fragmented transmission (`stmNone`, `stmStart`, `stmContinue`, `stmFinish`). Defaults to `stmNone`, which sends a complete standalone message. |

**Remarks**

This overload sends a text frame to every active WebSocket connection that matches the supplied filters. Filters are combined with AND semantics: a connection receives the message only when it satisfies every non-empty filter, and is never reached when its GUID appears in `Exclude`. The frames are written to the browser-facing side of each tunnel; the paired upstream TCP link is not touched, so data intended for the backend must instead be pushed through the per-connection forwarding path. When LoadBalancer is enabled the call is forwarded across the cluster so remote nodes also deliver the message to their local clients. The call runs on the caller's thread and returns once the frames are handed to each socket; per-connection write errors are reported through OnException without aborting the broadcast.

This overload broadcasts the stream contents as a binary frame to every WebSocket connection that passes the channel, protocol, Include and Exclude filters. The stream is read from its current position; the server does not take ownership, so the caller must keep the stream alive until Broadcast returns. The binary payload is delivered only on the browser-facing side of each tunnel; the upstream TCP clients feeding the Proxy backend are not written to by this call. When LoadBalancer is enabled the binary payload is forwarded to other nodes so they can re-deliver it to their local clients. Use `aSize` together with `aStreaming` to stream very large payloads as multiple WebSocket fragments instead of one oversized frame.

### DisconnectAll

Disconnects every active WebSocket client and its paired upstream TCP link while keeping the proxy listening for new connections.

```csharp
void DisconnectAll();
```

**Remarks**

DisconnectAll walks the internal connection list under a lock and calls `DisconnectPeer` on each active WebSocket client, dropping the sockets at the TCP level without sending a WebSocket Close frame. The outbound TCP client that was forwarding data to the upstream Proxy target is torn down alongside the browser-facing side, so no half-open tunnels remain. The server keeps listening for new incoming connections; this method does not stop or unbind the server. OnDisconnect fires once for each client that is closed. The method is invoked automatically when the proxy stops, but you can call it at any time to forcibly clear the session table (for example after a configuration change or when draining a pool for restart).

**Example**

```csharp
oServer.DisconnectAll();
```

### Ping

Sends a WebSocket ping frame to every connected client on the browser-facing side of the proxy.

```csharp
void Ping(string aText);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | Optional payload to carry inside the ping frame; pass an empty string to send a ping with no payload. |

**Remarks**

Ping iterates the active WebSocket connection list and sends a WebSocket ping frame to each client, returning once the frames are handed to the underlying sockets. The ping only targets the WebSocket side of each tunnel, since the paired upstream TCP connection is a raw byte stream that does not carry WebSocket control frames. It is a convenient way to keep idle browser connections alive or to probe liveness manually. Any pong replies are delivered asynchronously through the standard connection events and exceptions raised while writing are routed to OnException.

**Example**

```csharp
oServer.Ping("keepalive");
```

### ReStart

Stops and then restarts the proxy server from a secondary thread, useful after changing bindings, ports, or the upstream target at runtime.

```csharp
void ReStart();
```

**Remarks**

ReStart chains a Stop followed by a Start inside an internal worker thread, so the caller is not blocked while existing WebSocket connections and their paired upstream TCP links are closed and bindings reopened. It is the recommended way to apply configuration changes that require the proxy to re-bind its sockets at runtime, such as changing the listening Port, adjusting Bindings, or redirecting traffic to a different Proxy backend. The OnShutdown event fires once the old listener stops, and OnStartup fires again once the new listener is accepting connections. When changing Port or Bindings, call `Bindings.Clear` after stopping so the old bindings are not reused.

**Example**

```csharp
oServer.Port = 8080;
oServer.ReStart();
```

### ReloadCertificates

Installs a renewed TLS certificate without stopping the server; new TLS handshakes use it and open connections keep the old one until they close.

```csharp
void ReloadCertificates();
```

**Remarks**

Call ReloadCertificates after a certificate renewal (for example an ACME or Let's Encrypt renewal) to install the new certificate without a restart. New TLS handshakes use the new certificate, and connections that are already open keep working with the old one until they close. Overwrite the certificate and key files in place, or assign new values to SSLOptions.CertFile, KeyFile, RootCertFile and Password, and then call ReloadCertificates. It can be called from any thread while the server is active. If the server is not active, or SSL is disabled, the call does nothing. The new certificate and private key are loaded and checked before anything changes (the key must match the certificate). If the check fails an exception is raised and the server keeps serving the previous certificate. Only the certificate is reloaded: the other SSLOptions (cipher list, TLS versions and so on) and the changes made in OnSSLAfterCreateHandler keep their running values, so changing those still needs a restart. The supported TLS back ends are OpenSSL (thread per connection, IOCP on Windows and EPOLL on Linux), SChannel and the sgc native TLS (thread and IOCP/EPOLL). A custom TLS provider plugged into the IOCP/EPOLL engines reloads through its DoCreateTLSContext. With stock Indy (not the sgc Indy fork) the classic OpenSSL handler cannot reload, and ReloadCertificates raises a "not supported" exception. With the native TLS, TLS session tickets issued before the reload are not resumed after it, so clients simply do a full handshake. See Secure Connections.

**Example**

```csharp
void RenewCertificate()
{
  try
  {
    oServer.SSLOptions.CertFile = @"C:\certs\renewed\fullchain.pem";
    oServer.SSLOptions.KeyFile = @"C:\certs\renewed\privkey.pem";
    oServer.ReloadCertificates();
  }
  catch (Exception E)
  {
    Console.WriteLine("Certificate reload failed: " + E.Message);
  }
}
```

### Start

Starts the proxy server from a secondary thread so the calling thread is not blocked while bindings are opened.

```csharp
void Start();
```

**Remarks**

Start spawns an internal worker thread that sets Active := True, so the caller (typically the main UI thread) returns immediately instead of freezing while the server binds to its configured ports. The proxy is not guaranteed to be listening when Start returns; subscribe to OnStartup to be notified once the server is accepting WebSocket connections. Set Port, any Bindings, and the upstream Proxy target host and port before calling Start so each accepted client can be forwarded to the backend TCP server. Use the Active property directly if you prefer a synchronous start that runs on the calling thread.

**Example**

```csharp
oServer = new TsgcWebSocketProxyServer();
oServer.Port = 80;
oServer.Proxy.Host = "127.0.0.1";
oServer.Proxy.Port = 8080;
oServer.Start();
```

### Stop

Stops the proxy server from a secondary thread so the calling thread is not blocked while connections are closed.

```csharp
void Stop();
```

**Remarks**

Stop spawns an internal worker thread that sets Active := False, so the caller returns immediately instead of blocking while every active WebSocket connection and its paired upstream TCP link are torn down. The server closes its listening sockets and calls DisconnectAll internally to drop open connections, which also disposes of the outbound TCP clients that were forwarding data to the backend. Subscribe to OnShutdown to be notified once the server has fully stopped and no further connections are accepted. Use the Active property directly if you prefer a synchronous shutdown that runs on the calling thread.

**Example**

```csharp
oServer.Stop();
```

### WriteData

Sends a message to a single WebSocket client on the proxy identified by its connection GUID.

```csharp
bool WriteData(string aGuid, string aMessage);
bool WriteData(string aGuid, Stream aStream, int aSize, TwsStreaming aStreaming);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGuid` | `string` | Identifier of the target connection as assigned by the proxy when the client handshake completed. |
| `aMessage` | `string` | Text payload to deliver to that client as a WebSocket text frame. |
| `aStream` | `Stream` | Source stream whose contents are sent to the client as a WebSocket binary frame. The caller remains the owner of the stream. |
| `aSize` | `int` | Optional fragment size in bytes; when greater than zero the stream is split into multiple fragments of this size. Use 0 (the default) to send the whole stream as a single frame. |
| `aStreaming` | `TwsStreaming` | Streaming mode for fragmented transmission (`stmNone`, `stmStart`, `stmContinue`, `stmFinish`). Defaults to `stmNone`, which sends a complete standalone message. |

**Returns:** `True` when a connection with the given GUID was located and the frame was handed to its socket; `False` when no matching active connection exists. `True` when a connection with the given GUID was located and the stream was handed to its socket; `False` when no matching active connection exists. (`bool`)

**Remarks**

This overload looks up the WebSocket connection whose GUID matches `aGuid` and sends the text message to that single client on the browser-facing side of the tunnel. The GUID is the value exposed by `TsgcWSConnection.Guid`, typically captured in OnConnect and stored by the application. The paired upstream TCP link is not written to by this call; use it to push data from the proxy to the browser client without routing the bytes through the backend TCP server. Use Broadcast to reach every active WebSocket client in one call.

This overload targets a single WebSocket client on the browser-facing side of the proxy with a binary payload read from the supplied stream. The stream is consumed from its current position and the server does not take ownership, so the caller must keep it alive until WriteData returns. The upstream TCP connection associated with this GUID is not written to here; the bytes are delivered only to the WebSocket peer. Use `aSize` together with `aStreaming` when sending very large payloads that should be fragmented across multiple WebSocket frames.

