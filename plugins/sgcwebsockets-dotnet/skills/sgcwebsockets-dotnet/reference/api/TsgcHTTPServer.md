# TsgcHTTPServer

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP_Server

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

Plain HTTP server component — the same engine as TsgcWebSocketHTTPServer, without WebSocket support, for publishing HTTP-only services such as an MCP server.

TsgcHTTPServer is a plain HTTP server component: it shares the same underlying engine as TsgcWebSocketHTTPServer (document root, sessions, keep-alive, HTTP compression, HTTP/2, HTTP/3, TLS, authentication, thread pool, IOCP/EPOLL engines, file uploads, firewall, rate limiter...) but it never upgrades a connection to the WebSocket protocol. There is no handshake, no frames, and none of the WebSocket-only members (Extensions, Specifications, HeartBeat, QueueOptions, OnMessage/OnBinary/OnFragmented/OnHandshake, LoadBalancer/OnLoadBalancer*, Groups) are published on it.

Use TsgcHTTPServer when your application only needs to publish an HTTP endpoint and you do not want to link any WebSocket code at all, for example to host an MCP (Model Context Protocol) server, a REST/JSON API, or a plain file/document server. If you also need WebSocket support on the same port, use TsgcWebSocketHTTPServer instead.

Follow the steps below to configure this component:

**1.** Drop a TsgcHTTPServer component in the form

**2.** Set Port (default is 80). If you are behind a firewall probably you will need to configure it.

**3.** Handle OnCommandGet / OnCommandOther to answer requests, or set DocumentRoot to serve static files automatically.

AResponseInfo.ContentText := '<HTML><HEADER>TEST</HEAD><BODY>Hello!</BODY></HTML>';

**OnHTTPUploadBeforeCreatePostStream:** this event is called after the headers have been read and before the post stream is created.

* In some cases, you may get a high consume of cpu due to unsolicited connections, in these cases, just return an error 500 or close the connection from OnUnknownProtocol.

**4.** Create a procedure and set property Active = true.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWSAPIKeyManager APIKeyManager { get; set; }` | `TsgcWSAPIKeyManager` | Optional API-key manager component used to validate incoming API keys before accepting a connection. |
| `bool Active { get; set; }` | `bool` | Starts or stops the HTTP server, opening the listening sockets on the configured bindings. |
| `TsgcWSAuthenticationServer_Options Authentication { get; set; }` | [TsgcWSAuthenticationServer_Options](../types/TsgcWSAuthenticationServer_Options.md) | Enables and configures user/password authentication for incoming HTTP connections. |
| `bool AutoStartSession { get; set; }` | `bool` | Creates a new HTTP session automatically for every incoming request when session state is enabled. |
| `TsgcWSBindings Bindings { get; set; }` | [TsgcWSBindings](../types/TsgcWSBindings.md) | Collection of IP/Port pairs the server listens on; use it to bind several endpoints simultaneously. |
| `string Charset { get; set; }` | `string` | Charset applied to the Content-Type header of responses served automatically from DocumentRoot. |
| `IsgcWSLoadBalancerClient ClientLoadBalancer { get; set; }` | [IsgcWSLoadBalancerClient](../types/IsgcWSLoadBalancerClient.md) | |
| `int Count { get; }` | `int` | |
| `string DocumentRoot { get; set; }` | `string` | Directory served by the HTTP server for static files (HTML, JavaScript, CSS, images, etc.). |
| `TsgcWSExtensions Extensions { get; set; }` | [TsgcWSExtensions](../types/TsgcWSExtensions.md) | |
| `TsgcWSFallBack_Options FallBack { get; set; }` | [TsgcWSFallBack_Options](../types/TsgcWSFallBack_Options.md) | Inherited from the shared server engine; has no effect on this component because it never performs a WebSocket upgrade (see Remarks). |
| `TsgcWSFirewall Firewall { get; set; }` | [TsgcWSFirewall](../types/TsgcWSFirewall.md) | Assigns a firewall component that filters incoming connections by IP, region or custom rules. |
| `TsgcWSServerGroups Groups { get; set; }` | [TsgcWSServerGroups](../types/TsgcWSServerGroups.md) | |
| `TsgcWSHTTP2Server_Options HTTP2Options { get; set; }` | [TsgcWSHTTP2Server_Options](../types/TsgcWSHTTP2Server_Options.md) | Enables and tunes the HTTP/2 protocol handler used to serve HTTPS requests. |
| `TsgcWSHTTP3Server_Options HTTP3Options { get; set; }` | [TsgcWSHTTP3Server_Options](../types/TsgcWSHTTP3Server_Options.md) | Enables the HTTP/3 (QUIC) listener that serves HTTP requests alongside HTTP/1.1 and HTTP/2, over UDP. |
| `TsgcHTTPCompression_Options HTTPCompression { get; set; }` | [TsgcHTTPCompression_Options](../types/TsgcHTTPCompression_Options.md) | Compresses HTTP/1.1 responses with gzip or deflate when the client advertises support, for both DocumentRoot static files and dynamic OnCommandGet responses. |
| `TsgcHTTPUploadFilesServer HTTPUploadFiles { get; set; }` | [TsgcHTTPUploadFilesServer](../types/TsgcHTTPUploadFilesServer.md) | Controls how files uploaded through HTTP POST are buffered (memory or file stream) and saved to disk. |
| `TsgcWSHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSHeartBeat_Options](../types/TsgcWSHeartBeat_Options.md) | |
| `TsgcWSIOHandler_Options IOHandlerOptions { get; set; }` | [TsgcWSIOHandler_Options](../types/TsgcWSIOHandler_Options.md) | Selects the I/O strategy used to service connections: thread-per-connection, IOCP or EPOLL. |
| `TsgcWSConnectionServer this[int aIndex] { get; }` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) | |
| `bool KeepAlive { get; set; }` | `bool` | Keeps the HTTP connection open after a response has been sent so that subsequent requests can reuse it. |
| `string LastError { get; }` | `string` | |
| `TsgcWSLoadBalancerServer_Options LoadBalancer { get; set; }` | [TsgcWSLoadBalancerServer_Options](../types/TsgcWSLoadBalancerServer_Options.md) | |
| `TsgcWSLogFile LogFile { get; set; }` | [TsgcWSLogFile](../types/TsgcWSLogFile.md) | Writes every incoming and outgoing HTTP request and response to a log file for debugging and auditing. |
| `int MaxConnections { get; set; }` | `int` | Maximum number of concurrent client connections accepted by the server. |
| `long MaxMessageSize { get; set; }` | `long` | |
| `long MaxReadBufferSize { get; set; }` | `long` | |
| `long MaxRequestBodySize { get; set; }` | `long` | Maximum size in bytes of an inbound HTTP request body; protects the server from memory-exhaustion attacks. |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | Controls how threaded server events are synchronized with the main VCL thread. |
| `TsgcWSOptimization_Options Optimizations { get; set; }` | [TsgcWSOptimization_Options](../types/TsgcWSOptimization_Options.md) | |
| `TsgcWSOptionsServer Options { get; set; }` | [TsgcWSOptionsServer](../types/TsgcWSOptionsServer.md) | Bundles miscellaneous server behaviour flags: timeouts, built-in test pages and the HTTP Server header. |
| `bool ParseParams { get; set; }` | `bool` | Parses the query string and form-urlencoded body of every request into ARequestInfo.Params. |
| `int Port { get; set; }` | `int` | TCP port on which the server accepts incoming HTTP connections. |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcWSQueueServer_Options QueueOptions { get; set; }` | [TsgcWSQueueServer_Options](../types/TsgcWSQueueServer_Options.md) | |
| `TsgcWSRateLimiter RateLimiter { get; set; }` | `TsgcWSRateLimiter` | Assigns a rate-limiter component that caps request rates per client or per IP. |
| `int ReadEmptySource { get; set; }` | `int` | |
| `int ReadStartSSL { get; set; }` | `int` | |
| `bool SSL { get; set; }` | `bool` | Enables TLS/SSL on the server so that clients can connect using `https://`. |
| `TsgcWSSSL_Options SSLOptions { get; set; }` | [TsgcWSSSL_Options](../types/TsgcWSSSL_Options.md) | Holds certificate paths, TLS version selection and OpenSSL tuning for the TLS listener. |
| `TsgcWSSecurity_Options SecurityOptions { get; set; }` | [TsgcWSSecurity_Options](../types/TsgcWSSecurity_Options.md) | Handshake admission rules inherited from the shared server engine; the handshake checks only apply to the WebSocket upgrade path and never trigger on this component, but HSTS_Options does apply here (see Remarks). |
| `Type SessionClass { get; set; }` | `Type` | Class used by the server to create new HTTP sessions; set it to your own TIdHTTPSession descendant to store custom data in every session. |
| `string SessionIDCookieName { get; set; }` | `string` | |
| `TsgcWSHTTPSessionList SessionList { get; set; }` | [TsgcWSHTTPSessionList](../types/TsgcWSHTTPSessionList.md) | List holding the active HTTP sessions; read it to manage sessions by code, or assign your own list to control where sessions are stored. |
| `bool SessionState { get; set; }` | `bool` | Enables cookie-based HTTP session tracking on top of the stateless HTTP protocol. |
| `int SessionTimeOut { get; set; }` | `int` | Idle timeout, in milliseconds, after which an HTTP session is considered expired and eligible for removal. |
| `TsgcWSSpecifications Specifications { get; set; }` | [TsgcWSSpecifications](../types/TsgcWSSpecifications.md) | |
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
| `OnBeforeHeartBeat` | [TsgcWSOnBeforeHeartBeatEvent](../types/TsgcWSOnBeforeHeartBeatEvent.md) | |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnCommandGet` | [TsgcWSHTTPCommandEvent](../types/TsgcWSHTTPCommandEvent.md) | Fires when the HTTP server receives a GET, POST, or HEAD request so the application can build the response. |
| `OnCommandOther` | [TsgcWSHTTPCommandEvent](../types/TsgcWSHTTPCommandEvent.md) | Fires when the HTTP server receives a method other than GET, POST or HEAD (PUT, DELETE, OPTIONS, PATCH...). |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | Fires every time a client connection is established. |
| `OnCreateSession` | [TsgcWSHTTPCreateSessionEvent](../types/TsgcWSHTTPCreateSessionEvent.md) | Fires when the HTTP server needs to create a new session so the application can supply a custom TIdHTTPSession instance. |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | Fires every time a client connection is dropped. |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | Fires whenever a protocol-level error occurs while processing a client connection, such as a mal-formed HTTP request. |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | Fires whenever an unhandled exception is raised while processing a client connection. |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnHTTP2BeforeAsyncRequest` | [TsgcWSOnBeforeHttp2AsyncRequest](../types/TsgcWSOnBeforeHttp2AsyncRequest.md) | Fires before an HTTP/2 request is queued so the application can choose whether it runs in the pool of threads or in the connection thread. |
| `OnHTTPUploadAfterSaveFile` | [TsgcWSHTTPUploadAfterSaveFileEvent](../types/TsgcWSHTTPUploadAfterSaveFileEvent.md) | Fires after a file extracted from a multipart/form-data upload has been saved to disk. |
| `OnHTTPUploadBeforeCreatePostStream` | [TsgcWSHTTPBeforeCreatePostStream](../types/TsgcWSHTTPBeforeCreatePostStream.md) | Fires after the request headers have been read and before the POST stream is created so the upload can be accepted or rejected. |
| `OnHTTPUploadBeforeSaveFile` | [TsgcWSHTTPUploadBeforeSaveFileEvent](../types/TsgcWSHTTPUploadBeforeSaveFileEvent.md) | Fires before a file extracted from a multipart/form-data upload is saved to disk so the name and path can be customized. |
| `OnHTTPUploadReadInput` | [TsgcWSHTTPUploadReadInputEvent](../types/TsgcWSHTTPUploadReadInputEvent.md) | Fires when the multipart/form-data decoder reads a non-file input field so its value can be captured. |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) | |
| `OnInvalidSession` | [TsgcWSHTTPInvalidSessionEvent](../types/TsgcWSHTTPInvalidSessionEvent.md) | Fires when an HTTP request presents an unknown or expired session ID so the application can decide how to react. |
| `OnLoadBalancerConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | |
| `OnLoadBalancerDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | |
| `OnLoadBalancerError` | [TsgcWSLoadBalancerErrorEvent](../types/TsgcWSLoadBalancerErrorEvent.md) | |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnNegotiateAuthentication` | [TsgcWSNegotiateAuthenticationEvent](../types/TsgcWSNegotiateAuthenticationEvent.md) | |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSSLALPNSelect` | [TsgcWSOnSSLALPNSelect](../types/TsgcWSOnSSLALPNSelect.md) | Fires during an ALPN-enabled handshake so the application can pick which protocol to negotiate. |
| `OnSSLAfterCreateHandler` | [TsgcWSOnSSLAfterCreateHandler](../types/TsgcWSOnSSLAfterCreateHandler.md) | Fires after the SSL handler has been created so its properties can be customized. |
| `OnSSLGetHandler` | [TsgcWSOnSSLGetHandler](../types/TsgcWSOnSSLGetHandler.md) | Fires before the SSL handler is created so a custom server-side handler instance can be supplied. |
| `OnSSLVerifyPeer` | [TsgcOnSSLVerifyPeer](../types/TsgcOnSSLVerifyPeer.md) | Fires when VerifyCertificate is enabled and the client presents a certificate to be accepted or rejected. |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | Fires when the outbound queue of a client connection has reached its configured limit, before the overflow policy is applied. Inherited from the shared server engine; see Remarks. |
| `OnSessionEnd` | [TsgcWSHTTPSessionEvent](../types/TsgcWSHTTPSessionEvent.md) | Fires when an HTTP session is closed, either explicitly or after SessionTimeout expires. |
| `OnSessionStart` | [TsgcWSHTTPSessionEvent](../types/TsgcWSHTTPSessionEvent.md) | Fires when an HTTP session is started and added to the SessionList. |
| `OnShutdown` | `EventHandler` | Fires after the server has stopped and no more connections are accepted. |
| `OnStartup` | `EventHandler` | Fires after the server has started and is ready to accept connections. |
| `OnTCPConnect` | [TsgcWSOnTCPConnect](../types/TsgcWSOnTCPConnect.md) | Fires after a client connects at TCP level and before the HTTP request is parsed, so the connection can be accepted or rejected. |
| `OnUnknownAuthentication` | [TsgcWSUnknownAuthenticationEvent](../types/TsgcWSUnknownAuthenticationEvent.md) | Fires when authentication is enabled and the authentication method is not recognized by the server. |
| `OnUnknownProtocol` | [TsgcWSUnknownProtocolEvent](../types/TsgcWSUnknownProtocolEvent.md) | Fires when the first bytes received do not look like a valid HTTP request so the connection can be accepted or rejected. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool AssignedCS()` | `bool` | |
| `void Broadcast(string aMessage, string aChannel, string aProtocol, string Exclude, string Include)` | `void` | |
| `void Broadcast(Stream aStream, string aChannel, string aProtocol, string Exclude, string Include, int aSize, TwsStreaming aStreaming)` | `void` | |
| `TsgcWSConnectionServer Connections(int aIndex)` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) | |
| `TsgcWSConnectionServer ConnectionsByGUID(string aGuid)` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) | |
| `void DisconnectAll()` | `void` | Disconnects every active client connection while keeping the server listening for new connections. |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `void LeaveCS()` | `void` | |
| `IReadOnlyList<TsgcWSConnectionServer> LockList()` | `IReadOnlyList<TsgcWSConnectionServer>` | |
| `void OnServerAuthenticationEvent(TsgcWSConnection Connection, string aUser, string aPassword, ref bool aAuthenticated)` | `void` | |
| `void Ping(string aText)` | `void` | |
| `bool ProcessPostStream()` | `bool` | |
| `void PushPromiseAddPreLoadLinks(string aPathMatch, List<string> aLinks)` | `void` | Registers an HTTP/2 Server Push rule that preloads a set of related resources whenever a matching request path is served. |
| `void PushPromiseRemovePreLoadLinks(string aPathMatch)` | `void` | Removes the HTTP/2 Server Push rule previously registered for the given request path. |
| `void QueueClear()` | `void` | |
| `void ReStart()` | `void` | Stops and then restarts the server from a secondary thread, useful after changing bindings or ports at runtime. |
| `void RegisterProtocol(TsgcWSProtocol aObject)` | `void` | |
| `void RegisterProtocol(string aProtocol)` | `void` | |
| `void ReloadCertificates()` | `void` | |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void Start()` | `void` | Starts the HTTP server from a secondary thread so the calling thread is not blocked while bindings are opened. |
| `void Stop()` | `void` | Stops the HTTP server from a secondary thread so the calling thread is not blocked while connections are closed. |
| `void UnLockList()` | `void` | |
| `void UnRegisterProtocol(TsgcWSProtocol aObject)` | `void` | |
| `void UnRegisterProtocol(string aProtocol)` | `void` | |
| `bool WriteData(string aGuid, string aMessage)` | `bool` | |
| `bool WriteData(string aGuid, Stream aStream, int aSize, TwsStreaming aStreaming)` | `bool` | |

## Method details

### DisconnectAll

Disconnects every active client connection while keeping the server listening for new connections.

```csharp
void DisconnectAll();
```

**Remarks**

DisconnectAll walks the internal connection list under a lock and calls `DisconnectPeer` on each active client, dropping the sockets at the TCP level. Both short-lived and HTTP/HTTP2 keep-alive connections are closed. The server keeps listening for new incoming connections; this method does not stop or unbind the server. OnDisconnect fires once for each client that is closed. The method is invoked automatically when the server stops, but you can call it at any time to forcibly clear the session table (for example after a configuration change or when draining a pool for restart).

**Example**

```csharp
oServer.DisconnectAll();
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
TsgcHTTPServer oServer = new TsgcHTTPServer(this);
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

### Start

Starts the HTTP server from a secondary thread so the calling thread is not blocked while bindings are opened.

```csharp
void Start();
```

**Remarks**

Start spawns an internal worker thread that sets Active := True, so the caller (typically the main UI thread) returns immediately instead of freezing while the server binds to its configured ports and initialises TLS/ALPN for HTTP/2. The server is not guaranteed to be listening when Start returns; subscribe to OnStartup to be notified once the server is accepting connections. Set Port, any Bindings, and the TLS / HTTP2 options before calling Start. Use the Active property directly if you prefer a synchronous start that runs on the calling thread.

**Example**

```csharp
oServer = new TsgcHTTPServer(this);
oServer.Port = 80;
oServer.Start();
```

### Stop

Stops the HTTP server from a secondary thread so the calling thread is not blocked while connections are closed.

```csharp
void Stop();
```

**Remarks**

Stop spawns an internal worker thread that sets Active := False, so the caller returns immediately instead of blocking while every active connection is torn down. The server closes its listening sockets and calls DisconnectAll internally to drop every open HTTP connection, including keep-alive ones. Subscribe to OnShutdown to be notified once the server has fully stopped and no further connections are accepted. Use the Active property directly if you prefer a synchronous shutdown that runs on the calling thread.

**Example**

```csharp
oServer.Stop();
```

