# TsgcWebSocketHTTPServer

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

AResponseInfo.

TsgcWebSocketHTTPServer implements Server WebSocket Component and can handle multiple threaded client connections as TsgcWebSocketServer, and allows you to serve HTML pages using a built-in HTTP Server, sharing the same port for WebSocket connections and HTTP requests.

Follow the steps below to configure this component:

**1.** Drop a TsgcWebSocketHTTPServer component in the form

**2.** Set Port (default is 80). If you are behind a firewall probably you will need to configure it.

**3.** Set Specifications allowed, by default, all specifications are allowed.

**RFC6455:** is standard and recommended WebSocket specification.

**Hixie76:** it's a draft and it's only recommended to establish Hixie76 connections if you want to provide support to old browsers like Safari 4.2

AResponseInfo.ContentText := '<HTML><HEADER>TEST</HEAD><BODY>Hello!</BODY></HTML>';

**OnHTTPUploadBeforeCreatePostStream:** this event is called after the headers have been read and before the post stream is created.

* In some cases, you may get a high consume of cpu due to unsolicited connections, in these cases, just return an error 500 if it's a HTTP request or close connection for Unknown Protocol requests.

**5.** Create a procedure and set property Active = true.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWSAPIKeyManager APIKeyManager { get; set; }` | `TsgcWSAPIKeyManager` | Optional API-key manager component used to validate incoming API keys before accepting a connection. |
| `bool Active { get; set; }` | `bool` | Starts or stops the HTTP/WebSocket server, opening the listening sockets on the configured bindings. |
| `TsgcWSAuthenticationServer_Options Authentication { get; set; }` | [TsgcWSAuthenticationServer_Options](../types/TsgcWSAuthenticationServer_Options.md) | Enables and configures user/password authentication for incoming WebSocket and HTTP connections. |
| `bool AutoStartSession { get; set; }` | `bool` | Creates a new HTTP session automatically for every incoming request when session state is enabled. |
| `TsgcWSBindings Bindings { get; set; }` | [TsgcWSBindings](../types/TsgcWSBindings.md) | Collection of IP/Port pairs the server listens on; use it to bind several endpoints simultaneously. |
| `string Charset { get; set; }` | `string` | |
| `IsgcWSLoadBalancerClient ClientLoadBalancer { get; set; }` | [IsgcWSLoadBalancerClient](../types/IsgcWSLoadBalancerClient.md) | |
| `int Count { get; }` | `int` | |
| `string DocumentRoot { get; set; }` | `string` | Directory served by the built-in HTTP server for static files (HTML, JavaScript, CSS, images, etc.). |
| `TsgcWSExtensions Extensions { get; set; }` | [TsgcWSExtensions](../types/TsgcWSExtensions.md) | Configures WebSocket protocol extensions such as per-message deflate compression. |
| `TsgcWSFallBack_Options FallBack { get; set; }` | [TsgcWSFallBack_Options](../types/TsgcWSFallBack_Options.md) | Provides alternative transports for browsers that do not support native WebSockets. |
| `TsgcWSFirewall Firewall { get; set; }` | [TsgcWSFirewall](../types/TsgcWSFirewall.md) | Assigns a firewall component that filters incoming connections by IP, region or custom rules. |
| `TsgcWSServerGroups Groups { get; set; }` | [TsgcWSServerGroups](../types/TsgcWSServerGroups.md) | |
| `TsgcWSHTTP2Server_Options HTTP2Options { get; set; }` | [TsgcWSHTTP2Server_Options](../types/TsgcWSHTTP2Server_Options.md) | Enables and tunes the HTTP/2 protocol handler used to serve HTTPS requests. |
| `TsgcWSHTTP3Server_Options HTTP3Options { get; set; }` | [TsgcWSHTTP3Server_Options](../types/TsgcWSHTTP3Server_Options.md) | Enables the HTTP/3 (QUIC) listener that serves HTTP requests alongside HTTP/1.1 and HTTP/2, over UDP. |
| `TsgcHTTPCompression_Options HTTPCompression { get; set; }` | [TsgcHTTPCompression_Options](../types/TsgcHTTPCompression_Options.md) | Compresses HTTP/1.1 responses with gzip or deflate when the client advertises support, for both DocumentRoot static files and dynamic OnCommandGet responses. |
| `TsgcHTTPUploadFilesServer HTTPUploadFiles { get; set; }` | [TsgcHTTPUploadFilesServer](../types/TsgcHTTPUploadFilesServer.md) | Controls how files uploaded through HTTP POST are buffered (memory or file stream) and saved to disk. |
| `TsgcWSHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSHeartBeat_Options](../types/TsgcWSHeartBeat_Options.md) | Sends periodic ping frames to keep idle client connections alive and detect dead peers. |
| `TsgcWSIOHandler_Options IOHandlerOptions { get; set; }` | [TsgcWSIOHandler_Options](../types/TsgcWSIOHandler_Options.md) | Selects the I/O strategy used to service connections: thread-per-connection, IOCP or EPOLL. |
| `TsgcWSConnectionServer this[int aIndex] { get; }` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) | |
| `bool KeepAlive { get; set; }` | `bool` | Keeps the HTTP connection open after a response has been sent so that subsequent requests can reuse it. |
| `string LastError { get; }` | `string` | |
| `TsgcWSLoadBalancerServer_Options LoadBalancer { get; set; }` | [TsgcWSLoadBalancerServer_Options](../types/TsgcWSLoadBalancerServer_Options.md) | Configures the built-in client used to register this server with a Load Balancer Server instance. |
| `TsgcWSLogFile LogFile { get; set; }` | [TsgcWSLogFile](../types/TsgcWSLogFile.md) | Writes every incoming and outgoing socket message to a log file for debugging and auditing. |
| `int MaxConnections { get; set; }` | `int` | Maximum number of concurrent client connections accepted by the server. |
| `long MaxMessageSize { get; set; }` | `long` | Maximum size in bytes of an inbound WebSocket message; protects the server from memory-exhaustion attacks. |
| `long MaxReadBufferSize { get; set; }` | `long` | |
| `long MaxRequestBodySize { get; set; }` | `long` | Maximum size in bytes of an inbound HTTP request body; protects the server from memory-exhaustion attacks. |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | Controls how threaded WebSocket events are synchronized with the main VCL thread. |
| `TsgcWSOptimization_Options Optimizations { get; set; }` | [TsgcWSOptimization_Options](../types/TsgcWSOptimization_Options.md) | |
| `TsgcWSOptionsServer Options { get; set; }` | [TsgcWSOptionsServer](../types/TsgcWSOptionsServer.md) | Bundles miscellaneous server behaviour flags: fragment handling, timeouts, HTTP test pages and UTF-8 validation. |
| `bool ParseParams { get; set; }` | `bool` | |
| `int Port { get; set; }` | `int` | TCP port on which the server accepts incoming HTTP and WebSocket connections. |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcWSQueueServer_Options QueueOptions { get; set; }` | [TsgcWSQueueServer_Options](../types/TsgcWSQueueServer_Options.md) | Serialises outbound messages through an internal per-connection queue to prevent contention between threads. |
| `TsgcWSRateLimiter RateLimiter { get; set; }` | `TsgcWSRateLimiter` | Assigns a rate-limiter component that caps request and message rates per client or per IP. |
| `int ReadEmptySource { get; set; }` | `int` | |
| `int ReadStartSSL { get; set; }` | `int` | |
| `bool SSL { get; set; }` | `bool` | Enables TLS/SSL on the server so that clients can connect using `wss://` or `https://`. |
| `TsgcWSSSL_Options SSLOptions { get; set; }` | [TsgcWSSSL_Options](../types/TsgcWSSSL_Options.md) | Holds certificate paths, TLS version selection and OpenSSL tuning for the TLS listener. |
| `TsgcWSSecurity_Options SecurityOptions { get; set; }` | [TsgcWSSecurity_Options](../types/TsgcWSSecurity_Options.md) | Defines handshake admission rules: allowed origins, RFC 6455 handshake validation, and HSTS response headers. |
| `Type SessionClass { get; set; }` | `Type` | Class used by the server to create new HTTP sessions; set it to your own TIdHTTPSession descendant to store custom data in every session. |
| `string SessionIDCookieName { get; set; }` | `string` | |
| `TsgcWSHTTPSessionList SessionList { get; set; }` | [TsgcWSHTTPSessionList](../types/TsgcWSHTTPSessionList.md) | List holding the active HTTP sessions; read it to manage sessions by code, or assign your own list to control where sessions are stored. |
| `bool SessionState { get; set; }` | `bool` | Enables cookie-based HTTP session tracking on top of the stateless HTTP protocol. |
| `int SessionTimeOut { get; set; }` | `int` | Idle timeout, in milliseconds, after which an HTTP session is considered expired and eligible for removal. |
| `TsgcWSSpecifications Specifications { get; set; }` | [TsgcWSSpecifications](../types/TsgcWSSpecifications.md) | Enables or disables the WebSocket protocol specifications the server will accept. |
| `bool StrictRequestParsing { get; set; }` | `bool` | Rejects ambiguous HTTP requests used in request-smuggling attacks and applies stricter chunked-encoding validation. |
| `TsgcTCPKeepAlive TCPKeepAlive { get; set; }` | [TsgcTCPKeepAlive](../types/TsgcTCPKeepAlive.md) | |
| `bool ThreadPool { get; set; }` | `bool` | Enables a thread pool that recycles worker threads instead of destroying them when connections close. |
| `TsgcWSThreadPool_Options ThreadPoolOptions { get; set; }` | [TsgcWSThreadPool_Options](../types/TsgcWSThreadPool_Options.md) | Configures the size and upper bound of the reusable thread pool used when ThreadPool is enabled. |
| `TsgcWSThrottle Throttle { get; set; }` | [TsgcWSThrottle](../types/TsgcWSThrottle.md) | Caps the bandwidth (bits per second) that the server reads from or writes to each connection. |
| `bool UseNagle { get; set; }` | `bool` | |
| `string Version { get; }` | `string` | Read-only string with the sgcWebSockets library version embedded in the binary. |
| `TsgcWSWatchDogServer_Options WatchDog { get; set; }` | [TsgcWSWatchDogServer_Options](../types/TsgcWSWatchDogServer_Options.md) | Automatically restarts the server after an unexpected shutdown or listener failure. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnAfterForwardHTTP` | [TsgcWSOnAfterForwardHTTP](../types/TsgcWSOnAfterForwardHTTP.md) | Fires after an HTTP request has been forwarded so the application can inspect the result or an error returned by the upstream server. |
| `OnAuthentication` | [TsgcWSAuthenticationEvent](../types/TsgcWSAuthenticationEvent.md) | Fires when authentication is enabled so the application can check user and password and accept or reject the connection. |
| `OnBeforeCommand` | [TsgcWSOnBeforeCommand](../types/TsgcWSOnBeforeCommand.md) | Fires before OnCommandGet or OnCommandOther so the request can be screened, authorized, or short-circuited with a 401 response. |
| `OnBeforeForwardHTTP` | [TsgcWSOnBeforeForwardHTTP](../types/TsgcWSOnBeforeForwardHTTP.md) | Fires before an HTTP request is dispatched so it can be forwarded (reverse-proxied) to another HTTP server. |
| `OnBeforeHeartBeat` | [TsgcWSOnBeforeHeartBeatEvent](../types/TsgcWSOnBeforeHeartBeatEvent.md) | Fires before each HeartBeat ping so the application can implement a custom keep-alive. |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | Fires every time a client sends a binary message and it is received by the server. |
| `OnCommandGet` | [TsgcWSHTTPCommandEvent](../types/TsgcWSHTTPCommandEvent.md) | Fires when the HTTP server receives a GET, POST, or HEAD request so the application can build the response. |
| `OnCommandOther` | [TsgcWSHTTPCommandEvent](../types/TsgcWSHTTPCommandEvent.md) | Fires when the HTTP server receives a method other than GET, POST or HEAD (PUT, DELETE, OPTIONS, PATCH...). |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | Fires every time a WebSocket connection is established with a client. |
| `OnCreateSession` | [TsgcWSHTTPCreateSessionEvent](../types/TsgcWSHTTPCreateSessionEvent.md) | Fires when the HTTP server needs to create a new session so the application can supply a custom TIdHTTPSession instance. |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | Fires every time a WebSocket connection with a client is dropped. |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | Fires whenever a WebSocket protocol error occurs, such as a mal-formed handshake. |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | Fires whenever an unhandled exception is raised while processing a client connection. |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | Fires when a fragment of a message is received (only when Options.FragmentedMessages is frgAll or frgOnlyFragmented). |
| `OnHTTP2BeforeAsyncRequest` | [TsgcWSOnBeforeHttp2AsyncRequest](../types/TsgcWSOnBeforeHttp2AsyncRequest.md) | Fires before an HTTP/2 request is queued so the application can choose whether it runs in the pool of threads or in the connection thread. |
| `OnHTTPUploadAfterSaveFile` | [TsgcWSHTTPUploadAfterSaveFileEvent](../types/TsgcWSHTTPUploadAfterSaveFileEvent.md) | Fires after a file extracted from a multipart/form-data upload has been saved to disk. |
| `OnHTTPUploadBeforeCreatePostStream` | [TsgcWSHTTPBeforeCreatePostStream](../types/TsgcWSHTTPBeforeCreatePostStream.md) | Fires after the request headers have been read and before the POST stream is created so the upload can be accepted or rejected. |
| `OnHTTPUploadBeforeSaveFile` | [TsgcWSHTTPUploadBeforeSaveFileEvent](../types/TsgcWSHTTPUploadBeforeSaveFileEvent.md) | Fires before a file extracted from a multipart/form-data upload is saved to disk so the name and path can be customized. |
| `OnHTTPUploadReadInput` | [TsgcWSHTTPUploadReadInputEvent](../types/TsgcWSHTTPUploadReadInputEvent.md) | Fires when the multipart/form-data decoder reads a non-file input field so its value can be captured. |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) | Fires after the handshake is evaluated on the server side and before the response is sent. |
| `OnInvalidSession` | [TsgcWSHTTPInvalidSessionEvent](../types/TsgcWSHTTPInvalidSessionEvent.md) | Fires when an HTTP request presents an unknown or expired session ID so the application can decide how to react. |
| `OnLoadBalancerConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | Fires when the server connects to the Load Balancer Server. |
| `OnLoadBalancerDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | Fires when the server disconnects from the Load Balancer Server. |
| `OnLoadBalancerError` | [TsgcWSLoadBalancerErrorEvent](../types/TsgcWSLoadBalancerErrorEvent.md) | Fires when an error occurs communicating with the Load Balancer Server. |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | Fires every time a client sends a text message and it is received by the server. |
| `OnNegotiateAuthentication` | [TsgcWSNegotiateAuthenticationEvent](../types/TsgcWSNegotiateAuthenticationEvent.md) | Fires when a Kerberos or NTLM (Negotiate) exchange completes so the application can accept or reject the authenticated principal. |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | Fires when the outbound queue of a WebSocket connection goes from holding messages to being empty. |
| `OnSSLALPNSelect` | [TsgcWSOnSSLALPNSelect](../types/TsgcWSOnSSLALPNSelect.md) | Fires during an ALPN-enabled handshake so the application can pick which protocol to negotiate. |
| `OnSSLAfterCreateHandler` | [TsgcWSOnSSLAfterCreateHandler](../types/TsgcWSOnSSLAfterCreateHandler.md) | Fires after the SSL handler has been created so its properties can be customized. |
| `OnSSLGetHandler` | [TsgcWSOnSSLGetHandler](../types/TsgcWSOnSSLGetHandler.md) | Fires before the SSL handler is created so a custom server-side handler instance can be supplied. |
| `OnSSLVerifyPeer` | [TsgcOnSSLVerifyPeer](../types/TsgcOnSSLVerifyPeer.md) | Fires when VerifyCertificate is enabled and the client presents a certificate to be accepted or rejected. |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | Fires when the outbound queue of a WebSocket connection has reached QueueOptions.MaxQueueSize, before the overflow policy is applied. |
| `OnSessionEnd` | [TsgcWSHTTPSessionEvent](../types/TsgcWSHTTPSessionEvent.md) | Fires when an HTTP session is closed, either explicitly or after SessionTimeout expires. |
| `OnSessionStart` | [TsgcWSHTTPSessionEvent](../types/TsgcWSHTTPSessionEvent.md) | Fires when an HTTP session is started and added to the SessionList. |
| `OnShutdown` | `EventHandler` | Fires after the server has stopped and no more connections are accepted. |
| `OnStartup` | `EventHandler` | Fires after the server has started and is ready to accept connections. |
| `OnTCPConnect` | [TsgcWSOnTCPConnect](../types/TsgcWSOnTCPConnect.md) | Fires after a client connects at TCP level and before the WebSocket handshake, so the connection can be accepted or rejected. |
| `OnUnknownAuthentication` | [TsgcWSUnknownAuthenticationEvent](../types/TsgcWSUnknownAuthenticationEvent.md) | Fires when authentication is enabled and the authentication method is not recognized by the server. |
| `OnUnknownProtocol` | [TsgcWSUnknownProtocolEvent](../types/TsgcWSUnknownProtocolEvent.md) | Fires when the first message does not match a known protocol so the connection can be accepted or rejected. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool AssignedCS()` | `bool` | |
| `void Broadcast(string aMessage, string aChannel, string aProtocol, string Exclude, string Include)` | `void` | Sends the same WebSocket message to all connected clients, optionally filtered by channel, protocol, or connection GUID list. |
| `void Broadcast(Stream aStream, string aChannel, string aProtocol, string Exclude, string Include, int aSize, TwsStreaming aStreaming)` | `void` | Sends the same WebSocket message to all connected clients, optionally filtered by channel, protocol, or connection GUID list. |
| `TsgcWSConnectionServer Connections(int aIndex)` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) | |
| `TsgcWSConnectionServer ConnectionsByGUID(string aGuid)` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) | |
| `void DisconnectAll()` | `void` | Disconnects every active client connection while keeping the server listening for new connections. |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `void LeaveCS()` | `void` | |
| `IReadOnlyList<TsgcWSConnectionServer> LockList()` | `IReadOnlyList<TsgcWSConnectionServer>` | |
| `void OnServerAuthenticationEvent(TsgcWSConnection Connection, string aUser, string aPassword, ref bool aAuthenticated)` | `void` | |
| `void Ping(string aText)` | `void` | Sends a WebSocket ping frame to every connected WebSocket client. |
| `bool ProcessPostStream()` | `bool` | |
| `void PushPromiseAddPreLoadLinks(string aPathMatch, List<string> aLinks)` | `void` | Registers an HTTP/2 Server Push rule that preloads a set of related resources whenever a matching request path is served. |
| `void PushPromiseRemovePreLoadLinks(string aPathMatch)` | `void` | Removes the HTTP/2 Server Push rule previously registered for the given request path. |
| `void QueueClear()` | `void` | |
| `void ReStart()` | `void` | Stops and then restarts the server from a secondary thread, useful after changing bindings or ports at runtime. |
| `void RegisterProtocol(TsgcWSProtocol aObject)` | `void` | |
| `void RegisterProtocol(string aProtocol)` | `void` | |
| `void ReloadCertificates()` | `void` | Installs a renewed TLS certificate without stopping the server; new TLS handshakes use it and open connections keep the old one until they close. |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void Start()` | `void` | Starts the HTTP server from a secondary thread so the calling thread is not blocked while bindings are opened. |
| `void Stop()` | `void` | Stops the HTTP server from a secondary thread so the calling thread is not blocked while connections are closed. |
| `void UnLockList()` | `void` | |
| `void UnRegisterProtocol(TsgcWSProtocol aObject)` | `void` | |
| `void UnRegisterProtocol(string aProtocol)` | `void` | |
| `bool WriteData(string aGuid, string aMessage)` | `bool` | Sends a WebSocket message to a single client identified by its connection GUID. |
| `bool WriteData(string aGuid, Stream aStream, int aSize, TwsStreaming aStreaming)` | `bool` | Sends a WebSocket message to a single client identified by its connection GUID. |

## Method details

### Broadcast

Sends the same WebSocket message to all connected clients, optionally filtered by channel, protocol, or connection GUID list.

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

This overload sends a text frame to every active WebSocket connection hosted by the HTTP server that matches the supplied filters. Filters are combined with AND semantics: a connection receives the message only when it satisfies every non-empty filter, and is never reached when its GUID appears in `Exclude`. Pure HTTP/HTTP2 requests are ignored because Broadcast only targets clients that completed the WebSocket handshake. When LoadBalancer is enabled the call is forwarded across the cluster so remote nodes also deliver the message to their local clients. The call runs on the caller's thread and returns once the frames are handed to each socket; per-connection write errors are reported through OnException without aborting the broadcast.

This overload broadcasts the stream contents as a binary frame to every WebSocket connection hosted by the HTTP server that passes the channel, protocol, Include and Exclude filters. The stream is read from its current position; the server does not take ownership, so the caller must keep the stream alive until Broadcast returns. When LoadBalancer is enabled the binary payload is forwarded to other nodes so they can re-deliver it to their local clients. Use `aSize` together with `aStreaming` to stream very large payloads as multiple WebSocket fragments instead of one oversized frame.

**Example**

```csharp
oServer.Broadcast("Hello From Server");
```

```csharp
using (var oStream = new MemoryStream())
{
  oStream.LoadFromFile("payload.bin");
  oServer.Broadcast(oStream);
}
```

### DisconnectAll

Disconnects every active client connection while keeping the server listening for new connections.

```csharp
void DisconnectAll();
```

**Remarks**

DisconnectAll walks the internal connection list under a lock and calls `DisconnectPeer` on each active client, dropping the sockets at the TCP level without sending a WebSocket Close frame. Both upgraded WebSocket sessions and plain HTTP/HTTP2 keep-alive connections are closed. The server keeps listening for new incoming connections; this method does not stop or unbind the server. OnDisconnect fires once for each WebSocket client that is closed. The method is invoked automatically when the server stops, but you can call it at any time to forcibly clear the session table (for example after a configuration change or when draining a pool for restart).

**Example**

```csharp
oServer.DisconnectAll();
```

### Ping

Sends a WebSocket ping frame to every connected WebSocket client.

```csharp
void Ping(string aText);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | Optional payload to carry inside the ping frame; pass an empty string to send a ping with no payload. |

**Remarks**

Ping iterates the active connection list and sends a WebSocket ping frame to each upgraded client, returning once the frames are handed to the underlying sockets. Plain HTTP/HTTP2 connections are skipped because the WebSocket ping opcode only applies after a successful handshake. It is a convenient way to keep idle connections alive or to probe liveness manually in addition to the automatic HeartBeat mechanism. When the HeartBeat timeout is configured, the server closes any connection that does not answer within the window; without a timeout the call is fire-and-forget and any pong replies are delivered asynchronously through the standard connection events. Exceptions raised while writing are routed to OnException.

**Example**

```csharp
oServer.Ping("keepalive");
```

### PushPromiseAddPreLoadLinks

Registers an HTTP/2 Server Push rule that preloads a set of related resources whenever a matching request path is served.

```csharp
void PushPromiseAddPreLoadLinks(string aPathMatch, List<string> aLinks);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPathMatch` | `string` | Request path that triggers the push, for example `/index.html`. When a client requests this resource over HTTP/2 the server also pushes the links registered for it. |
| `aLinks` | `List<string>` | List of resource paths (one per line) that will be pushed alongside the matched request, such as stylesheets, scripts or images referenced by the primary document. |

**Remarks**

PushPromiseAddPreLoadLinks appends a new entry to the internal HTTP/2 push-promise table. Whenever an HTTP/2 client requests the path given by `aPathMatch`, the server emits a PUSH_PROMISE frame for every link in `aLinks` before the main response so the client can populate its cache without issuing extra round-trips; see HTTP/2 Server Push for the full workflow. The link list is copied, so the caller is free to free the supplied `TStrings` after the call. Push promise is only honoured on HTTP/2 connections negotiated via ALPN; HTTP/1.1 clients receive the main response without the promised resources. Call PushPromiseRemovePreLoadLinks to drop the rule.

**Example**

```csharp
TsgcWebSocketHTTPServer oServer = new TsgcWebSocketHTTPServer(this);
oServer.PushPromiseAddPreLoadLinks("/index.html", "/styles.css");
```

### PushPromiseRemovePreLoadLinks

Removes the HTTP/2 Server Push rule previously registered for the given request path.

```csharp
void PushPromiseRemovePreLoadLinks(string aPathMatch);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPathMatch` | `string` | Request path whose push-promise rule should be removed, using the same value originally passed to PushPromiseAddPreLoadLinks (for example `/index.html`). |

**Remarks**

PushPromiseRemovePreLoadLinks locates the entry stored for `aPathMatch` in the internal push-promise table and deletes it, so subsequent HTTP/2 requests for that path are served without any PUSH_PROMISE frames. The lookup is an exact match against the value originally supplied to PushPromiseAddPreLoadLinks; calls for paths that were never registered (or have already been removed) are silently ignored. See HTTP/2 Server Push for a full overview of the push-promise workflow.

**Example**

```csharp
oServer.PushPromiseRemovePreLoadLinks("/index.html");
```

### ReStart

Stops and then restarts the server from a secondary thread, useful after changing bindings or ports at runtime.

```csharp
void ReStart();
```

**Remarks**

ReStart chains a Stop followed by a Start inside an internal worker thread, so the caller is not blocked while connections are closed and bindings reopened. It is the recommended way to apply configuration changes that require the server to re-bind its HTTP, HTTPS or HTTP/2 sockets at runtime. The OnShutdown event fires once the old listener stops, and OnStartup fires again once the new listener is accepting connections. When changing Port or Bindings, call `Bindings.Clear` after stopping so the old bindings are not reused.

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

Starts the HTTP server from a secondary thread so the calling thread is not blocked while bindings are opened.

```csharp
void Start();
```

**Remarks**

Start spawns an internal worker thread that sets Active := True, so the caller (typically the main UI thread) returns immediately instead of freezing while the server binds to its configured ports and initialises TLS/ALPN for HTTP/2. The server is not guaranteed to be listening when Start returns; subscribe to OnStartup to be notified once the server is accepting connections. Set Port, any Bindings, and the TLS / HTTP2 options before calling Start. Use the Active property directly if you prefer a synchronous start that runs on the calling thread.

**Example**

```csharp
oServer = new TsgcWebSocketHTTPServer(this);
oServer.Port = 80;
oServer.Start();
```

### Stop

Stops the HTTP server from a secondary thread so the calling thread is not blocked while connections are closed.

```csharp
void Stop();
```

**Remarks**

Stop spawns an internal worker thread that sets Active := False, so the caller returns immediately instead of blocking while every active connection is torn down. The server closes its listening sockets and calls DisconnectAll internally to drop both WebSocket and HTTP keep-alive connections. Subscribe to OnShutdown to be notified once the server has fully stopped and no further connections are accepted. Use the Active property directly if you prefer a synchronous shutdown that runs on the calling thread.

**Example**

```csharp
oServer.Stop();
```

### WriteData

Sends a WebSocket message to a single client identified by its connection GUID.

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

**Returns:** `True` when a connection with the given GUID was located and the frame was handed to its socket; `False` when no matching active connection exists. `True` when a connection with the given GUID was located and the stream was handed to its socket; `False` when no matching active connection exists. (`bool`)

**Remarks**

This overload looks up the WebSocket connection whose GUID matches `aGuid` and sends the text message to that single client. The GUID is the value exposed by `TsgcWSConnection.Guid`, typically captured in OnConnect and stored by the application. Only upgraded WebSocket sessions are eligible; GUIDs belonging to pure HTTP requests are rejected and `False` is returned. When QueueOptions.Text is set to a value other than `qmNone` the frame is queued and dispatched from the connection thread rather than the caller's thread (not supported when `IOHandlerOptions.IOHandlerType = iohIOCP`). Use Broadcast to reach every active client in one call.

This overload targets a single WebSocket client with a binary payload read from the supplied stream. The stream is consumed from its current position and the server does not take ownership, so the caller must keep it alive until WriteData returns (or, when queuing, until the send is complete). When QueueOptions.Binary is set to a value other than `qmNone` the frame is queued and dispatched from the connection thread rather than the caller's thread (not supported when `IOHandlerOptions.IOHandlerType = iohIOCP`). Use `aSize` together with `aStreaming` when sending very large payloads that should be fragmented across multiple WebSocket frames.

**Example**

```csharp
oServer.WriteData("guid", "My First sgcWebSockets Message!.");
```

```csharp
using (var oStream = new MemoryStream())
{
  oStream.LoadFromFile("payload.bin");
  oServer.WriteData("guid", oStream);
}
```

