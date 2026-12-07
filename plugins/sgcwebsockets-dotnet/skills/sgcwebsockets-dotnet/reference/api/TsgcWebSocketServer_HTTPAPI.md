# TsgcWebSocketServer_HTTPAPI

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

The HTTP Server API enables applications to communicate over HTTP without using Microsoft Internet Information Server (IIS).

The HTTP Server API enables applications to communicate over HTTP without using Microsoft Internet Information Server (IIS). Applications can register to receive HTTP requests for particular URLs, receive WebSocket requests, and send WebSocket responses. The HTTP Server API includes SSL support so that applications can exchange data over secure HTTP connections without IIS. It is also designed to work with I/O completion ports.

The server supports the following protocols:

- WebSockets (Requires Windows 8 or later)
- HTTP 1.1
- HTTP/2 (Requires Windows 2016+ or Windows 10+).

By default, this component requires that your application run as Administrator mode, for URL registration. **If the URL has already been registered using an external tool like netsh, you can run without Admin rights, disable the property BindingOptions.ConfigureSSLCertificate to allow starting the application without admin rights.**

Set FastMM4/FastMM5 as the first unit of your project.

Follow the steps below to configure this component:

**1.** Drop a TsgcWebSocketServer_HTTPAPI component in the form

**2.** Define the listening address and port:

```csharp
    Server.Host = "127.0.0.1";
    Server.Port = 80;
```

**3.** Set Specifications allowed, by default, all specifications are allowed.

**RFC6455:** is standard and recommended WebSocket specification.

**Hixie76:** it's a draft and it's only recommended to establish Hixie76 connections if you want to provide support to old browsers like Safari 4.2

**5.** Create a procedure and set property Active = true

### URL Reservation

The HTTP.SYS server uses URL reservation to assign which URL endpoints will be used by the HTTP.SYS server.

Basic URL Reservation

This is the most easy simple mode to configure the Server, basically you only set the Host and Port that the HTTP.SYS server will handle.

Example: if your server runs on the IP 127.0.0.1 and Port 80, just set the following properties

```csharp
    Server.Host = "127.0.0.1";
    Server.Port = 80;
```

If the server runs in more than one IP and you want bind to multiple IPS, use the **NewBinding** Method. First clear the Host and Bindings property and then use the NewBinding method to define all Server Bindings.

```csharp
    Server.Host = "";
    Server.Bindings.Clear;
    Server.Bindings.NewBinding("127.0.0.1", 80, '');
    Server.Bindings.NewBinding("80.50.55.11", 80, '');
```

If the server requires SSL connections, do the following to define the Host and Port which will be used to handle SSL connections.

```csharp
    Server.Host := '127.0.0.1";
    Server.Port := 443;
    Server.SSL := true;
    Server.SSLOptions.Hash := "CERTIFICATE_HASH";
```

If the server requires SSL connections with multiple IP Addresses, first clear the Host and Bindings property and the register the new Bindings.

```csharp
    Server.Host = "";
    Server.Bindings.Clear;
    Server.Bindings.NewBinding("127.0.0.1", 443, '', true, "CERTIFICATE_HASH1");
    Server.Bindings.NewBinding("80.50.55.11", 443, '', true, "CERTIFICATE_HASH2");
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWSAPIKeyManager APIKeyManager { get; set; }` | `TsgcWSAPIKeyManager` | Optional API-key manager component used to validate incoming API keys before accepting a connection. |
| `bool Active { get; set; }` | `bool` | Starts or stops the HTTP.sys listener, registering the configured URL with the Windows kernel driver. |
| `bool Asynchronous { get; set; }` | `bool` | Enables fire-and-forget sends: the caller returns immediately and completion is signalled through the `OnAsynchronous` event. |
| `TsgcWSAuthenticationServer_Options Authentication { get; set; }` | [TsgcWSAuthenticationServer_Options](../types/TsgcWSAuthenticationServer_Options.md) | Enables and configures user/password authentication for incoming WebSocket and HTTP requests. |
| `TsgcWSBindings_Options_HTTPAPI BindingOptions { get; set; }` | [TsgcWSBindings_Options_HTTPAPI](../types/TsgcWSBindings_Options_HTTPAPI.md) | Fine-tunes how URL reservations and SSL certificates are registered with the http.sys driver at start-up. |
| `List<string> Bindings { get; set; }` | `List<string>` | |
| `string Charset { get; set; }` | `string` | |
| `int Count { get; }` | `int` | |
| `string DocumentRoot { get; set; }` | `string` | |
| `TsgcWSExtensions Extensions { get; set; }` | [TsgcWSExtensions](../types/TsgcWSExtensions.md) | Configures WebSocket protocol extensions such as per-message deflate compression. |
| `TsgcServerHTTPAPI_FineTune FineTune { get; set; }` | [TsgcServerHTTPAPI_FineTune](../types/TsgcServerHTTPAPI_FineTune.md) | Low-level kernel-mode knobs that shape how http.sys queues, dispatches and completes requests. |
| `TsgcWSFirewall Firewall { get; set; }` | [TsgcWSFirewall](../types/TsgcWSFirewall.md) | Assigns a firewall component that filters incoming connections by IP, region or custom rules. |
| `TsgcWSServerGroups Groups { get; set; }` | [TsgcWSServerGroups](../types/TsgcWSServerGroups.md) | |
| `TsgcHTTPCompression_Options HTTPCompression { get; set; }` | [TsgcHTTPCompression_Options](../types/TsgcHTTPCompression_Options.md) | |
| `TsgcHTTPUploadFilesServer HTTPUploadFiles { get; set; }` | [TsgcHTTPUploadFilesServer](../types/TsgcHTTPUploadFilesServer.md) | Controls how files uploaded through HTTP POST are buffered (memory or file stream) and saved to disk. |
| `TsgcWSHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSHeartBeat_Options](../types/TsgcWSHeartBeat_Options.md) | Sends periodic ping frames to keep idle WebSocket connections alive and detect dead peers. |
| `string Host { get; set; }` | `string` | Hostname or IP address used to build the URL registered with the http.sys driver. |
| `TsgcWSConnectionServer this[int aIndex] { get; }` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) | |
| `string LastError { get; }` | `string` | |
| `TsgcWSLogFile LogFile { get; set; }` | [TsgcWSLogFile](../types/TsgcWSLogFile.md) | Writes every incoming and outgoing socket message to a log file for debugging and auditing. |
| `int MaxBandwidth { get; set; }` | `int` | Maximum allowed bandwidth in bytes per second across all connections (zero means unlimited). |
| `int MaxConnections { get; set; }` | `int` | Maximum number of concurrent client connections accepted by the http.sys listener (zero means unlimited). |
| `long MaxMessageSize { get; set; }` | `long` | Maximum size in bytes of an inbound WebSocket message; protects the server from memory-exhaustion attacks. |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `TsgcWSOptimization_Options Optimizations { get; set; }` | [TsgcWSOptimization_Options](../types/TsgcWSOptimization_Options.md) | |
| `TsgcWSOptionsServer Options { get; set; }` | [TsgcWSOptionsServer](../types/TsgcWSOptionsServer.md) | Bundles miscellaneous server behaviour flags: fragment handling, write timeouts, HTTP test pages and UTF-8 validation. |
| `int Port { get; set; }` | `int` | TCP port that, combined with `Host`, forms the URL the http.sys driver reserves for the server. |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcWSQueueServer_Options QueueOptions { get; set; }` | [TsgcWSQueueServer_Options](../types/TsgcWSQueueServer_Options.md) | Serialises outbound messages through an internal per-connection queue to prevent contention between threads. |
| `TsgcWSRateLimiter RateLimiter { get; set; }` | `TsgcWSRateLimiter` | Assigns a rate-limiter component that caps request and message rates per client or per IP. |
| `int ReadBufferSize { get; set; }` | `int` | Size in bytes of the receive buffer allocated per pending overlapped read against the http.sys request queue. |
| `bool SSL { get; set; }` | `bool` | Enables TLS/SSL on the http.sys listener so that clients can connect using `wss://` or `https://`. |
| `TsgcWSSSL_Options_HTTPAPI SSLOptions { get; set; }` | [TsgcWSSSL_Options_HTTPAPI](../types/TsgcWSSSL_Options_HTTPAPI.md) | Identifies the Windows Certificate Store entry that http.sys binds to the listener when SSL is enabled. |
| `TsgcWSSecurity_Options SecurityOptions { get; set; }` | [TsgcWSSecurity_Options](../types/TsgcWSSecurity_Options.md) | Defines handshake admission rules: allowed origins and RFC 6455 handshake validation. |
| `TsgcWSSpecifications Specifications { get; set; }` | [TsgcWSSpecifications](../types/TsgcWSSpecifications.md) | Enables or disables the WebSocket protocol specifications the server will accept. |
| `TsgcTCPKeepAlive TCPKeepAlive { get; set; }` | [TsgcTCPKeepAlive](../types/TsgcTCPKeepAlive.md) | |
| `int ThreadPoolSize { get; set; }` | `int` | Number of worker threads serving the http.sys request queue through IOCP. |
| `TsgcWSTimeouts_HTTPAPI Timeouts { get; set; }` | [TsgcWSTimeouts_HTTPAPI](../types/TsgcWSTimeouts_HTTPAPI.md) | Overrides the default http.sys request, entity-body, keep-alive and send-rate timeouts. |
| `string Version { get; }` | `string` | Read-only string with the sgcWebSockets library version embedded in the binary. |
| `TsgcWSWatchDogServer_Options WatchDog { get; set; }` | [TsgcWSWatchDogServer_Options](../types/TsgcWSWatchDogServer_Options.md) | Automatically restarts the server after an unexpected shutdown or listener failure. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnAfterForwardHTTP` | [TsgcWSHTTPAPIAfterForwardHTTP](../types/TsgcWSHTTPAPIAfterForwardHTTP.md) | Fires after an HTTP request has been forwarded so the application can inspect the result or an error returned by the upstream server. |
| `OnAuthentication` | [TsgcWSAuthenticationEvent](../types/TsgcWSAuthenticationEvent.md) | Fires when authentication is enabled so the application can check user and password and accept or reject the connection. |
| `OnBeforeForwardHTTP` | [TsgcWSHTTPAPIBeforeForwardHTTP](../types/TsgcWSHTTPAPIBeforeForwardHTTP.md) | Fires before an HTTP request is dispatched so it can be forwarded (reverse-proxied) to another HTTP server. |
| `OnBeforeHeartBeat` | [TsgcWSOnBeforeHeartBeatEvent](../types/TsgcWSOnBeforeHeartBeatEvent.md) | Fires before each HeartBeat ping so the application can implement a custom keep-alive. |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | Fires every time a client sends a binary message and it is received by the server. |
| `OnCommandGet` | [TsgcWSHTTPCommandEvent](../types/TsgcWSHTTPCommandEvent.md) | |
| `OnCommandOther` | [TsgcWSHTTPCommandEvent](../types/TsgcWSHTTPCommandEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | Fires every time a WebSocket connection is established with a client. |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | Fires every time a WebSocket connection with a client is dropped. |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | Fires whenever a WebSocket protocol error occurs, such as a mal-formed handshake. |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | Fires whenever an unhandled exception is raised while processing a client connection. |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | Fires when a fragment of a message is received (only when Options.FragmentedMessages is frgAll or frgOnlyFragmented). |
| `OnHTTPUploadAfterSaveFile` | [TsgcWSHTTPUploadAfterSaveFileEvent](../types/TsgcWSHTTPUploadAfterSaveFileEvent.md) | Fires after a file extracted from a multipart/form-data upload has been saved to disk. |
| `OnHTTPUploadBeforeCreatePostStream` | [TsgcWSHTTPBeforeCreatePostStream](../types/TsgcWSHTTPBeforeCreatePostStream.md) | Fires after the request headers have been read and before the POST stream is created so the upload can be accepted or rejected. |
| `OnHTTPUploadBeforeSaveFile` | [TsgcWSHTTPUploadBeforeSaveFileEvent](../types/TsgcWSHTTPUploadBeforeSaveFileEvent.md) | Fires before a file extracted from a multipart/form-data upload is saved to disk so the name and path can be customized. |
| `OnHTTPUploadReadInput` | [TsgcWSHTTPUploadReadInputEvent](../types/TsgcWSHTTPUploadReadInputEvent.md) | Fires when the multipart/form-data decoder reads a non-file input field so its value can be captured. |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) | Fires after the handshake is evaluated on the server side and before the response is sent. |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | Fires every time a client sends a text message and it is received by the server. |
| `OnNegotiateAuthentication` | [TsgcWSNegotiateAuthenticationEvent](../types/TsgcWSNegotiateAuthenticationEvent.md) | Fires when a Kerberos or NTLM (Negotiate) exchange completes so the application can accept or reject the authenticated principal. |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |
| `OnShutdown` | `EventHandler` | Fires after the HTTP API server has stopped and no more requests are accepted. |
| `OnStartup` | `EventHandler` | Fires after the HTTP API server has started and is ready to accept connections. |
| `OnTCPConnect` | [TsgcWSHTTPAPITCPConnect](../types/TsgcWSHTTPAPITCPConnect.md) | Fires after a client connects at TCP level and before the WebSocket handshake, so the connection can be accepted or rejected. |
| `OnUnknownProtocol` | [TsgcWSUnknownProtocolEvent](../types/TsgcWSUnknownProtocolEvent.md) | Not currently supported by the HTTP API server; declared for API compatibility with TsgcWebSocketServer. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool AssignedCS()` | `bool` | |
| `void Broadcast(string aMessage, string aChannel, string aProtocol, string Exclude, string Include)` | `void` | Sends the same message to all connected clients, optionally filtered by channel, protocol, or connection GUID list. |
| `void Broadcast(Stream aStream, string aChannel, string aProtocol, string Exclude, string Include, int aSize, TwsStreaming aStreaming)` | `void` | Sends the same message to all connected clients, optionally filtered by channel, protocol, or connection GUID list. |
| `TsgcWSConnectionServer Connections(int aIndex)` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) | |
| `TsgcWSConnectionServer ConnectionsByGUID(string aGuid)` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) | |
| `void DisconnectAll()` | `void` | Disconnects every active WebSocket connection while keeping the HTTP.sys server listening for new connections. |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `void LeaveCS()` | `void` | |
| `IReadOnlyList<TsgcWSConnection> LockList()` | `IReadOnlyList<TsgcWSConnection>` | |
| `void Ping(string aText)` | `void` | Sends a WebSocket ping frame to every connected client. |
| `void QueueClear()` | `void` | |
| `void ReStart()` | `void` | Stops and then restarts the HTTP.sys server from a secondary thread, useful after changing bindings, ports or SSL certificates at runtime. |
| `void RegisterProtocol(TsgcWSProtocol aObject)` | `void` | |
| `void RegisterProtocol(string aProtocol)` | `void` | |
| `void ReloadCertificates()` | `void` | Rebinds the renewed TLS certificate of the HTTP.sys SSL bindings without stopping the server; established connections are not affected. |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void Start()` | `void` | Starts the HTTP.sys server from a secondary thread so the calling thread is not blocked while URL groups and bindings are registered. |
| `void Stop()` | `void` | Stops the HTTP.sys server from a secondary thread so the calling thread is not blocked while connections are closed and the request queue is released. |
| `void UnLockList()` | `void` | |
| `void UnRegisterProtocol(TsgcWSProtocol aObject)` | `void` | |
| `void UnRegisterProtocol(string aProtocol)` | `void` | |
| `bool WriteData(string aGuid, string aMessage)` | `bool` | Sends a message to a single client identified by its connection GUID. |
| `bool WriteData(string aGuid, Stream aStream, int aSize, TwsStreaming aStreaming)` | `bool` | Sends a message to a single client identified by its connection GUID. |

## Method details

### Broadcast

Sends the same message to all connected clients, optionally filtered by channel, protocol, or connection GUID list.

```csharp
void Broadcast(string aMessage, string aChannel, string aProtocol, string Exclude, string Include);
void Broadcast(Stream aStream, string aChannel, string aProtocol, string Exclude, string Include, int aSize, TwsStreaming aStreaming);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `string` | Text payload delivered to each matching client as a WebSocket text frame. |
| `aChannel` | `string` | When non-empty, the message is sent only to clients subscribed to the given channel. |
| `aProtocol` | `string` | When non-empty, the message is sent only to clients using the given WebSocket sub-protocol. |
| `Exclude` | `string` | Comma-separated list of connection GUIDs that must be skipped by this broadcast. |
| `Include` | `string` | Comma-separated list of connection GUIDs restricting the broadcast to that subset; ignored when empty. |
| `aStream` | `Stream` | Source stream whose contents are delivered to each matching client as a WebSocket binary frame. The caller remains the owner of the stream. |
| `aSize` | `int` | Optional fragment size in bytes; when greater than zero each client receives the stream split into fragments of this size. Use 0 (the default) to send the whole stream as a single frame. |
| `aStreaming` | `TwsStreaming` | Streaming mode for fragmented transmission (`stmNone`, `stmStart`, `stmContinue`, `stmFinish`). Defaults to `stmNone`, which sends a complete standalone message. |

**Remarks**

This overload sends a text frame to every active WebSocket connection that matches the supplied filters. Filters are combined with AND semantics: a connection receives the message only when it satisfies every non-empty filter, and is never reached when its GUID appears in `Exclude`. When Asynchronous is enabled the call returns before each HTTP.sys write completes and the OnAsynchronous event reports completion; when disabled the call runs on the caller's thread and returns once the frames are queued for each socket. Per-connection write errors are reported through OnException without aborting the broadcast.

This overload broadcasts the stream contents as a binary frame to every connection that passes the channel, protocol, Include and Exclude filters. The stream is read from its current position; the server does not take ownership, so the caller must keep the stream alive until Broadcast returns (or, when Asynchronous is enabled, until the OnAsynchronous event reports completion). Use `aSize` together with `aStreaming` to stream very large payloads as multiple WebSocket fragments instead of one oversized frame, which is especially useful on HTTP.sys where the kernel buffers the outbound data.

**Example**

```csharp
oServer.Broadcast("Hello From Server");
```

```csharp
TMemoryStream oStream = new TMemoryStream();
try {
  oStream.LoadFromFile("payload.bin");
  oServer.Broadcast(oStream);
} finally {
  oStream.Free();
}
```

### DisconnectAll

Disconnects every active WebSocket connection while keeping the HTTP.sys server listening for new connections.

```csharp
void DisconnectAll();
```

**Remarks**

DisconnectAll walks the internal connection list under a shared lock and closes each active WebSocket context, dropping the underlying HTTP.sys request without sending a WebSocket Close frame. The server keeps listening for new incoming connections; this method does not stop or unbind the server. OnDisconnect fires once for each client that is closed. The method is invoked automatically when the server stops, but you can call it at any time to forcibly clear the session table (for example after a configuration change or when draining the pool before a ReStart).

**Example**

```csharp
oServer.DisconnectAll();
```

### Ping

Sends a WebSocket ping frame to every connected client.

```csharp
void Ping(string aText);
```

**Remarks**

Ping iterates the active connection list and sends an empty WebSocket ping frame to each client, returning once the frames are handed to the underlying HTTP.sys sockets. It is a convenient way to keep idle connections alive or to probe liveness manually in addition to the automatic HeartBeat mechanism. When the HeartBeat timeout is configured, the server closes any connection that does not answer within the window; without a timeout the call is fire-and-forget and any pong replies are delivered asynchronously through the standard connection events. Exceptions raised while writing are routed to OnException.

**Example**

```csharp
oServer.Ping();
```

### ReStart

Stops and then restarts the HTTP.sys server from a secondary thread, useful after changing bindings, ports or SSL certificates at runtime.

```csharp
void ReStart();
```

**Remarks**

ReStart chains a Stop followed by a Start inside an internal worker thread, so the caller is not blocked while connections are closed and URL groups are re-registered. It is the recommended way to apply configuration changes that require the server to re-bind its URLs at runtime, such as changing Host, Port, Bindings or a certificate hash. The OnShutdown event fires once the old listener stops, and OnStartup fires again once the new listener is accepting connections. When changing bindings call `Bindings.Clear` after stopping so the old entries are not reused.

**Example**

```csharp
oServer.Port = 8080;
oServer.ReStart();
```

### ReloadCertificates

Rebinds the renewed TLS certificate of the HTTP.sys SSL bindings without stopping the server; established connections are not affected.

```csharp
void ReloadCertificates();
```

**Remarks**

Call ReloadCertificates after a certificate renewal (for example an ACME or Let's Encrypt renewal) to install the new certificate without a restart. Assign the new SSLOptions.Hash (and CertStoreName if the certificate lives in another store) and then call ReloadCertificates. It can be called from any thread while the server is active. If the server is not active, or SSL is disabled, the call does nothing. When BindingOptions.ConfigureSSLCertificate is True (the default), ReloadCertificates rebinds the certificate of each SSL binding atomically where Windows supports it. It requires the same administrator rights as starting the server with SSL. Established connections are untouched and new TLS handshakes use the new certificate. If the new certificate cannot be bound an exception is raised and the server keeps serving the previous certificate. When ConfigureSSLCertificate is False the binding is managed outside the component (netsh), so ReloadCertificates raises an exception and the binding must be updated with netsh. In .NET, the http.sys server runs on HttpListener, which cannot rebind the certificate: the binding is always managed with netsh, so while the server is active with https ReloadCertificates raises NotSupportedException and the certificate must be renewed with netsh http update sslcert. See Secure Connections.

**Example**

```csharp
void RenewCertificate()
{
  // The .NET http.sys server runs on HttpListener, which never binds the
  // certificate: http.sys uses the certificate bound to the port with netsh,
  // so renew it there, for example:
  // netsh http update sslcert ipport=0.0.0.0:443 certhash=<thumbprint> appid={...}
  // New connections use it without a restart. While the server is active
  // with https, ReloadCertificates throws NotSupportedException.
  try
  {
    oServer.ReloadCertificates();
  }
  catch (NotSupportedException E)
  {
    Console.WriteLine("Update the certificate binding with netsh: " + E.Message);
  }
}
```

### Start

Starts the HTTP.sys server from a secondary thread so the calling thread is not blocked while URL groups and bindings are registered.

```csharp
void Start();
```

**Remarks**

Start spawns an internal worker thread that sets Active := True, so the caller (typically the main UI thread) returns immediately instead of freezing while HTTP.sys opens the request queue, registers the URL group and configures each binding. The server is not guaranteed to be listening when Start returns; subscribe to OnStartup to be notified once the server is accepting connections. Set Host and Port (or populate Bindings) before calling Start. When `BindingOptions.ConfigureSSLCertificate` is True the process must run with administrator rights because the URL reservation is created on the fly; disable that option when the URL has already been reserved with `netsh` to start without elevation. Use the Active property directly if you prefer a synchronous start that runs on the calling thread.

**Example**

```csharp
oServer = new TsgcWebSocketServer_HTTPAPI();
oServer.Host = "127.0.0.1";
oServer.Port = 80;
oServer.Start();
```

### Stop

Stops the HTTP.sys server from a secondary thread so the calling thread is not blocked while connections are closed and the request queue is released.

```csharp
void Stop();
```

**Remarks**

Stop spawns an internal worker thread that sets Active := False, so the caller returns immediately instead of blocking while every active WebSocket connection is torn down. The server calls DisconnectAll internally to drop open clients, removes the registered URL group and closes the HTTP.sys request queue. Subscribe to OnShutdown to be notified once the server has fully stopped and no further requests are accepted. Use the Active property directly if you prefer a synchronous shutdown that runs on the calling thread.

**Example**

```csharp
oServer.Stop();
```

### WriteData

Sends a message to a single client identified by its connection GUID.

```csharp
bool WriteData(string aGuid, string aMessage);
bool WriteData(string aGuid, Stream aStream, int aSize, TwsStreaming aStreaming);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGuid` | `string` | Identifier of the target connection as assigned by the server when the client handshake completed. |
| `aMessage` | `string` | Text payload to deliver to that client as a WebSocket text frame. |
| `aStream` | `Stream` | Source stream whose contents are sent to the client as a WebSocket binary frame. The caller remains the owner of the stream. |
| `aSize` | `int` | Optional fragment size in bytes; when greater than zero the stream is split into multiple fragments of this size. Use 0 (the default) to send the whole stream as a single frame. |
| `aStreaming` | `TwsStreaming` | Streaming mode for fragmented transmission (`stmNone`, `stmStart`, `stmContinue`, `stmFinish`). Defaults to `stmNone`, which sends a complete standalone message. |

**Returns:** `True` when a connection with the given GUID was located and the frame was handed to its HTTP.sys socket; `False` when no matching active connection exists. `True` when a connection with the given GUID was located and the stream was handed to its HTTP.sys socket; `False` when no matching active connection exists. (`bool`)

**Remarks**

This overload looks up the connection whose GUID matches `aGUID` and sends the text message to that single client. The GUID is the value exposed by `TsgcWSConnection.Guid`, typically captured in OnConnect and stored by the application. When QueueOptions.Text is set to a value other than `qmNone` the frame is queued and dispatched from the connection thread rather than the caller's thread, which prevents locks when several threads send to the same client. When Asynchronous is enabled the method returns before HTTP.sys has finished writing the frame; completion is reported through OnAsynchronous. Use Broadcast to reach every active client in one call.

This overload targets a single client with a binary payload read from the supplied stream. The stream is consumed from its current position and the server does not take ownership, so the caller must keep it alive until WriteData returns (or, when queuing or when Asynchronous is enabled, until the send has actually completed). When QueueOptions.Binary is set to a value other than `qmNone` the frame is queued and dispatched from the connection thread rather than the caller's thread. Use `aSize` together with `aStreaming` when sending very large payloads that should be fragmented across multiple WebSocket frames rather than buffered as one oversized message in HTTP.sys.

**Example**

```csharp
oServer.WriteData("guid", "My First sgcWebSockets Message!.");
```

```csharp
TMemoryStream oStream = new TMemoryStream();
try {
  oStream.LoadFromFile("payload.bin");
  oServer.WriteData("guid", oStream);
} finally {
  oStream.Free();
}
```

