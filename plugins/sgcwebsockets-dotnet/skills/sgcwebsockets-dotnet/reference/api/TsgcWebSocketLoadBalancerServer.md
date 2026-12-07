# TsgcWebSocketLoadBalancerServer

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

TsgcWebSocketLoadBalancerServer component.

The component **TsgcWebSocketLoadBalancerServer** allows you to load-balance **WebSocket** and **HTTP** protocols. For the WebSocket protocol, it distributes messages across a group of servers and distributes client connections using a random sequence or fewest-connections algorithm.

The Load Balancer Server inherits all methods and properties from TsgcWebSocketHTTPServer.

### Load Balancer Configuration

The Load Balancer server is a descendant of TsgcWebSocketHTTPServer, so read the documentation about the TsgcWebSocketHTTPServer to know how to configure it.

Additionally, the Load Balancer has the property LoadBalancer, which has the following properties:

- **LoadBalancing**: configure here how to distribute the connections
  - **lbRandom:** (default) every time a new client requests a connection, it will return a random server.
  - **lbConnections:** every time a new client requests a connection, it will return the server with the fewest connected clients.
- Protocols: configure which protocols are enabled
  - **WebSocket:** if true, the websocket connections will be handled by the Load Balancer Server.
  - **HTTP:** if true, the http connections will be handled by the Load Balancer Server.

### Backup Server Configuration

The Backup Servers (the servers behind the load balancer) can be a TsgcWebSocketServer, TsgcWebSocketHTTPServer or a Datasnap Server.

Those servers have a property called **LoadBalancer** where you can configure the connection between the LoadBalancer Server and the Backup Servers.

- **Enabled:** set to true if you want to use as a backup server.
- **Host:** the host where the LoadBalancer is located.
- **Port:** the listening port of the LoadBalancer.
- **Guid:** unique id that identifies this server.
- **Bindings:** the public addresses where the connections will be forwarded. Example: if the Backup WebSocket server is listening on port 8000 and the ip address is 1.1.1.1, use the following: ws://1.1.1.1:8000;
- **AutoRegisterBindings:** if enabled, the LoadBalancer Server will use the Bindings property of the backup server to configure the public bindings.
- **AutoRestart:** in seconds, if greater than zero, the load balancer client of the backup server will enable an internal watchdog that every x seconds, will check if the connection is alive, if it's closed, it will try to reconnect.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWSAPIKeyManager APIKeyManager { get; set; }` | `TsgcWSAPIKeyManager` | |
| `bool Active { get; set; }` | `bool` | Starts or stops the load balancer, opening the listening sockets that accept downstream clients and backend `TsgcWebSocketServer` registrations. |
| `TsgcWSAuthenticationServer_Options Authentication { get; set; }` | [TsgcWSAuthenticationServer_Options](../types/TsgcWSAuthenticationServer_Options.md) | |
| `bool AutoStartSession { get; set; }` | `bool` | |
| `TsgcWSBindings Bindings { get; set; }` | [TsgcWSBindings](../types/TsgcWSBindings.md) | Collection of IP/Port pairs the load balancer listens on for downstream clients and backend registrations. |
| `string Charset { get; set; }` | `string` | |
| `IsgcWSLoadBalancerClient ClientLoadBalancer { get; set; }` | [IsgcWSLoadBalancerClient](../types/IsgcWSLoadBalancerClient.md) | |
| `int Count { get; }` | `int` | |
| `string DocumentRoot { get; set; }` | `string` | |
| `TsgcWSExtensions Extensions { get; set; }` | [TsgcWSExtensions](../types/TsgcWSExtensions.md) | Configures WebSocket protocol extensions such as per-message deflate compression on the load balancer front-end. |
| `TsgcWSFallBack_Options FallBack { get; set; }` | [TsgcWSFallBack_Options](../types/TsgcWSFallBack_Options.md) | Provides alternative transports on the load balancer for browsers that do not support native WebSockets. |
| `TsgcWSFirewall Firewall { get; set; }` | [TsgcWSFirewall](../types/TsgcWSFirewall.md) | |
| `TsgcWSServerGroups Groups { get; set; }` | [TsgcWSServerGroups](../types/TsgcWSServerGroups.md) | |
| `TsgcWSHTTP2Server_Options HTTP2Options { get; set; }` | [TsgcWSHTTP2Server_Options](../types/TsgcWSHTTP2Server_Options.md) | Enables and tunes HTTP/2 on the load balancer's TLS listener used to serve HTTPS requests from downstream clients. |
| `TsgcWSHTTP3Server_Options HTTP3Options { get; set; }` | [TsgcWSHTTP3Server_Options](../types/TsgcWSHTTP3Server_Options.md) | |
| `TsgcHTTPCompression_Options HTTPCompression { get; set; }` | [TsgcHTTPCompression_Options](../types/TsgcHTTPCompression_Options.md) | |
| `TsgcHTTPUploadFilesServer HTTPUploadFiles { get; set; }` | [TsgcHTTPUploadFilesServer](../types/TsgcHTTPUploadFilesServer.md) | |
| `TsgcWSHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSHeartBeat_Options](../types/TsgcWSHeartBeat_Options.md) | |
| `TsgcWSIOHandler_Options IOHandlerOptions { get; set; }` | [TsgcWSIOHandler_Options](../types/TsgcWSIOHandler_Options.md) | |
| `TsgcWSConnectionServer this[int aIndex] { get; }` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) | |
| `bool KeepAlive { get; set; }` | `bool` | |
| `string LastError { get; }` | `string` | |
| `TsgcWSLoadBalancer_Options LoadBalancer { get; set; }` | [TsgcWSLoadBalancer_Options](../types/TsgcWSLoadBalancer_Options.md) | Configures how the load balancer distributes downstream connections across registered backends and which protocols are balanced. |
| `TsgcWSLogFile LogFile { get; set; }` | [TsgcWSLogFile](../types/TsgcWSLogFile.md) | Writes every socket message handled by the load balancer to a log file for debugging and auditing. |
| `int MaxConnections { get; set; }` | `int` | Maximum number of concurrent TCP connections (downstream clients plus registered backends) accepted by the load balancer. |
| `long MaxMessageSize { get; set; }` | `long` | Maximum size in bytes of an inbound WebSocket message; protects the server from memory-exhaustion attacks. |
| `long MaxReadBufferSize { get; set; }` | `long` | |
| `long MaxRequestBodySize { get; set; }` | `long` | Maximum size in bytes of an inbound HTTP request body; protects the server from memory-exhaustion attacks. |
| `TsgcWSLoadBalancerBinary MessageReadBinary { get; }` | [TsgcWSLoadBalancerBinary](../types/TsgcWSLoadBalancerBinary.md) | |
| `TsgcWSLoadBalancerMessage MessageReadText { get; }` | [TsgcWSLoadBalancerMessage](../types/TsgcWSLoadBalancerMessage.md) | |
| `TsgcWSLoadBalancerBinary MessageWriteBinary { get; }` | [TsgcWSLoadBalancerBinary](../types/TsgcWSLoadBalancerBinary.md) | |
| `TsgcWSLoadBalancerMessage MessageWriteText { get; }` | [TsgcWSLoadBalancerMessage](../types/TsgcWSLoadBalancerMessage.md) | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `TsgcWSOptimization_Options Optimizations { get; set; }` | [TsgcWSOptimization_Options](../types/TsgcWSOptimization_Options.md) | |
| `TsgcWSOptionsServer Options { get; set; }` | [TsgcWSOptionsServer](../types/TsgcWSOptionsServer.md) | Miscellaneous behaviour flags for the load balancer: fragment handling, timeouts, HTTP test pages and UTF-8 validation. |
| `bool ParseParams { get; set; }` | `bool` | |
| `int Port { get; set; }` | `int` | TCP port on which the load balancer accepts incoming WebSocket/HTTP clients and backend server registrations. |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcWSQueueServer_Options QueueOptions { get; set; }` | [TsgcWSQueueServer_Options](../types/TsgcWSQueueServer_Options.md) | |
| `TsgcWSRateLimiter RateLimiter { get; set; }` | `TsgcWSRateLimiter` | |
| `int ReadEmptySource { get; set; }` | `int` | |
| `int ReadStartSSL { get; set; }` | `int` | |
| `bool SSL { get; set; }` | `bool` | Enables TLS/SSL on the load balancer so that clients can connect using `wss://` or `https://`. |
| `TsgcWSSSL_Options SSLOptions { get; set; }` | [TsgcWSSSL_Options](../types/TsgcWSSSL_Options.md) | Holds certificate paths, TLS version selection and OpenSSL tuning for the load balancer's TLS listener. |
| `TsgcWSSecurity_Options SecurityOptions { get; set; }` | [TsgcWSSecurity_Options](../types/TsgcWSSecurity_Options.md) | Defines handshake admission rules: allowed origins and RFC 6455 handshake validation. |
| `TsgcThreadListServerList ServerList { get; }` | [TsgcThreadListServerList](../types/TsgcThreadListServerList.md) | |
| `Type SessionClass { get; set; }` | `Type` | |
| `string SessionIDCookieName { get; set; }` | `string` | |
| `TsgcWSHTTPSessionList SessionList { get; set; }` | [TsgcWSHTTPSessionList](../types/TsgcWSHTTPSessionList.md) | |
| `bool SessionState { get; set; }` | `bool` | |
| `int SessionTimeOut { get; set; }` | `int` | |
| `TsgcWSSpecifications Specifications { get; set; }` | [TsgcWSSpecifications](../types/TsgcWSSpecifications.md) | Enables or disables the WebSocket protocol specifications the load balancer will accept from downstream clients. |
| `bool StrictRequestParsing { get; set; }` | `bool` | Rejects ambiguous HTTP requests used in request-smuggling attacks and applies stricter chunked-encoding validation. |
| `TsgcTCPKeepAlive TCPKeepAlive { get; set; }` | [TsgcTCPKeepAlive](../types/TsgcTCPKeepAlive.md) | |
| `bool ThreadPool { get; set; }` | `bool` | Enables a thread pool that recycles worker threads instead of destroying them when connections close. |
| `TsgcWSThreadPool_Options ThreadPoolOptions { get; set; }` | [TsgcWSThreadPool_Options](../types/TsgcWSThreadPool_Options.md) | Configures the size and upper bound of the reusable thread pool used when ThreadPool is enabled. |
| `TsgcWSThrottle Throttle { get; set; }` | [TsgcWSThrottle](../types/TsgcWSThrottle.md) | Caps the bandwidth (bits per second) that the load balancer reads from or writes to each connection. |
| `bool UseNagle { get; set; }` | `bool` | |
| `string Version { get; }` | `string` | Read-only string with the sgcWebSockets library version embedded in the binary. |
| `TsgcWSWatchDogServer_Options WatchDog { get; set; }` | [TsgcWSWatchDogServer_Options](../types/TsgcWSWatchDogServer_Options.md) | |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnAfterForwardHTTP` | [TsgcWSOnAfterForwardHTTP](../types/TsgcWSOnAfterForwardHTTP.md) | |
| `OnAuthentication` | [TsgcWSAuthenticationEvent](../types/TsgcWSAuthenticationEvent.md) | |
| `OnBeforeCommand` | [TsgcWSOnBeforeCommand](../types/TsgcWSOnBeforeCommand.md) | |
| `OnBeforeForwardHTTP` | [TsgcWSOnBeforeForwardHTTP](../types/TsgcWSOnBeforeForwardHTTP.md) | |
| `OnBeforeHeartBeat` | [TsgcWSOnBeforeHeartBeatEvent](../types/TsgcWSOnBeforeHeartBeatEvent.md) | |
| `OnBeforeSendServerBinding` | [TsgcWSLBBeforeSendServerHostEvent](../types/TsgcWSLBBeforeSendServerHostEvent.md) | Fires before the load balancer sends a backend server binding (host, port, protocol) to a newly accepted downstream client. |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | Fires when the load balancer itself receives a binary WebSocket frame on one of its downstream sessions. |
| `OnClientBinary` | [TsgcWSLBServerBinaryEvent](../types/TsgcWSLBServerBinaryEvent.md) | Fires when a binary frame is received from a downstream client before it is forwarded to the selected backend server. |
| `OnClientConnect` | [TsgcWSLBClientConnectionEvent](../types/TsgcWSLBClientConnectionEvent.md) | Fires when a downstream client finishes the WebSocket handshake against the load balancer and is paired with a backend server. |
| `OnClientDisconnect` | [TsgcWSLBClientConnectionEvent](../types/TsgcWSLBClientConnectionEvent.md) | Fires when a downstream client session is dropped from the load balancer, either because the client left or because the backend terminated. |
| `OnClientFragmented` | [TsgcWSLBServerBinaryEvent](../types/TsgcWSLBServerBinaryEvent.md) | Fires when a fragmented binary frame is received from a downstream client before it is forwarded to the backend server. |
| `OnClientMessage` | [TsgcWSLBServerMessageEvent](../types/TsgcWSLBServerMessageEvent.md) | Fires when a text frame is received from a downstream client before it is forwarded to the selected backend server. |
| `OnCommandGet` | [TsgcWSHTTPCommandEvent](../types/TsgcWSHTTPCommandEvent.md) | |
| `OnCommandOther` | [TsgcWSHTTPCommandEvent](../types/TsgcWSHTTPCommandEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | Fires when a WebSocket connection (client or backend server) is established with the load balancer. |
| `OnCreateSession` | [TsgcWSHTTPCreateSessionEvent](../types/TsgcWSHTTPCreateSessionEvent.md) | |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | Fires when any WebSocket connection accepted by the load balancer is closed. |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | Fires when the load balancer detects an error on one of its accepted connections. |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | Fires when an unhandled Delphi exception is caught by the load balancer while processing a connection. |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | Fires when the load balancer receives a fragmented WebSocket frame on one of its own sessions. |
| `OnHTTP2BeforeAsyncRequest` | [TsgcWSOnBeforeHttp2AsyncRequest](../types/TsgcWSOnBeforeHttp2AsyncRequest.md) | |
| `OnHTTPUploadAfterSaveFile` | [TsgcWSHTTPUploadAfterSaveFileEvent](../types/TsgcWSHTTPUploadAfterSaveFileEvent.md) | |
| `OnHTTPUploadBeforeCreatePostStream` | [TsgcWSHTTPBeforeCreatePostStream](../types/TsgcWSHTTPBeforeCreatePostStream.md) | |
| `OnHTTPUploadBeforeSaveFile` | [TsgcWSHTTPUploadBeforeSaveFileEvent](../types/TsgcWSHTTPUploadBeforeSaveFileEvent.md) | |
| `OnHTTPUploadReadInput` | [TsgcWSHTTPUploadReadInputEvent](../types/TsgcWSHTTPUploadReadInputEvent.md) | |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) | Fires after the load balancer validates an incoming WebSocket handshake and before the HTTP response is returned. |
| `OnInvalidSession` | [TsgcWSHTTPInvalidSessionEvent](../types/TsgcWSHTTPInvalidSessionEvent.md) | |
| `OnLoadBalancerConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | |
| `OnLoadBalancerDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | |
| `OnLoadBalancerError` | [TsgcWSLoadBalancerErrorEvent](../types/TsgcWSLoadBalancerErrorEvent.md) | |
| `OnLoadBalancerHTTPRequest` | [TsgcWSLBHTTPRequestEvent](../types/TsgcWSLBHTTPRequestEvent.md) | Fires for each incoming HTTP request received by the load balancer before it is forwarded to the selected backend server. |
| `OnLoadBalancerHTTPResponse` | [TsgcWSLBHTTPResponseEvent](../types/TsgcWSLBHTTPResponseEvent.md) | Fires after the load balancer receives the HTTP response from the backend and before it is returned to the downstream client. |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | Fires when the load balancer receives a text WebSocket frame on one of its own sessions. |
| `OnNegotiateAuthentication` | [TsgcWSNegotiateAuthenticationEvent](../types/TsgcWSNegotiateAuthenticationEvent.md) | |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnRawMessage` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) | Fires when any WebSocket text frame arrives, before higher-level protocols or the forwarder process it. |
| `OnSSLALPNSelect` | [TsgcWSOnSSLALPNSelect](../types/TsgcWSOnSSLALPNSelect.md) | |
| `OnSSLAfterCreateHandler` | [TsgcWSOnSSLAfterCreateHandler](../types/TsgcWSOnSSLAfterCreateHandler.md) | Fires after the load balancer creates the SSL handler so its properties can be customized before the TLS handshake. |
| `OnSSLGetHandler` | [TsgcWSOnSSLGetHandler](../types/TsgcWSOnSSLGetHandler.md) | Fires before the SSL handler is created so a custom server-side handler instance can be supplied to the load balancer. |
| `OnSSLVerifyPeer` | [TsgcOnSSLVerifyPeer](../types/TsgcOnSSLVerifyPeer.md) | |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |
| `OnServerConnect` | [TsgcWSLBServerConnectEvent](../types/TsgcWSLBServerConnectEvent.md) | Fires when a backend WebSocket server connects to the load balancer to register itself. |
| `OnServerDisconnect` | [TsgcWSLBServerDisconnectEvent](../types/TsgcWSLBServerDisconnectEvent.md) | Fires when a backend server disconnects from the load balancer. |
| `OnServerReady` | [TsgcWSLBServerReadyEvent](../types/TsgcWSLBServerReadyEvent.md) | Fires when a backend server has finished registering with the load balancer and is ready to accept traffic. |
| `OnSessionEnd` | [TsgcWSHTTPSessionEvent](../types/TsgcWSHTTPSessionEvent.md) | |
| `OnSessionStart` | [TsgcWSHTTPSessionEvent](../types/TsgcWSHTTPSessionEvent.md) | |
| `OnShutdown` | `EventHandler` | |
| `OnStartup` | `EventHandler` | |
| `OnTCPConnect` | [TsgcWSOnTCPConnect](../types/TsgcWSOnTCPConnect.md) | |
| `OnUnknownAuthentication` | [TsgcWSUnknownAuthenticationEvent](../types/TsgcWSUnknownAuthenticationEvent.md) | |
| `OnUnknownProtocol` | [TsgcWSUnknownProtocolEvent](../types/TsgcWSUnknownProtocolEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool AssignedCS()` | `bool` | |
| `void Broadcast(string aMessage, string aChannel, string aProtocol, string Exclude, string Include)` | `void` | Fans a WebSocket message out across every backup server in the cluster, optionally filtered by channel, protocol, or connection GUID list. |
| `void Broadcast(Stream aStream, string aChannel, string aProtocol, string Exclude, string Include, int aSize, TwsStreaming aStreaming)` | `void` | Fans a WebSocket message out across every backup server in the cluster, optionally filtered by channel, protocol, or connection GUID list. |
| `TsgcWSConnectionServer Connections(int aIndex)` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) | |
| `TsgcWSConnectionServer ConnectionsByGUID(string aGuid)` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) | |
| `void DisconnectAll()` | `void` | Disconnects every active client connection and every registered backup server while keeping the load balancer listening for new connections. |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `void LeaveCS()` | `void` | |
| `IReadOnlyList<TsgcWSConnectionServer> LockList()` | `IReadOnlyList<TsgcWSConnectionServer>` | |
| `void OnServerAuthenticationEvent(TsgcWSConnection Connection, string aUser, string aPassword, ref bool aAuthenticated)` | `void` | |
| `void Ping(string aText)` | `void` | Sends a WebSocket ping frame to every client connected through the load balancer. |
| `bool ProcessPostStream()` | `bool` | |
| `void PushPromiseAddPreLoadLinks(string aPathMatch, List<string> aLinks)` | `void` | Registers an HTTP/2 Server Push rule that preloads a set of related resources whenever a matching request path is served by the load balancer. |
| `void PushPromiseRemovePreLoadLinks(string aPathMatch)` | `void` | Removes the HTTP/2 Server Push rule previously registered on the load balancer for the given request path. |
| `void QueueClear()` | `void` | |
| `void ReStart()` | `void` | Stops and then restarts the load balancer from a secondary thread, useful after changing bindings or ports at runtime. |
| `void RegisterProtocol(TsgcWSProtocol aObject)` | `void` | |
| `void RegisterProtocol(string aProtocol)` | `void` | |
| `void ReloadCertificates()` | `void` | |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void Start()` | `void` | Starts the load balancer from a secondary thread so the calling thread is not blocked while bindings are opened. |
| `void Stop()` | `void` | Stops the load balancer from a secondary thread so the calling thread is not blocked while connections are closed. |
| `void UnLockList()` | `void` | |
| `void UnRegisterProtocol(TsgcWSProtocol aObject)` | `void` | |
| `void UnRegisterProtocol(string aProtocol)` | `void` | |
| `bool WriteData(string aGuid, string aMessage)` | `bool` | Sends a WebSocket message to a single client identified by its connection GUID, routing the frame through the backup server that owns the session. |
| `bool WriteData(string aGuid, Stream aStream, int aSize, TwsStreaming aStreaming)` | `bool` | Sends a WebSocket message to a single client identified by its connection GUID, routing the frame through the backup server that owns the session. |

## Method details

### Broadcast

Fans a WebSocket message out across every backup server in the cluster, optionally filtered by channel, protocol, or connection GUID list.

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

This overload sends a text frame through the load balancer so that every registered backup server re-delivers it to its own locally connected WebSocket clients. Filters are combined with AND semantics: a connection receives the message only when it satisfies every non-empty filter, and is never reached when its GUID appears in `Exclude`. Pure HTTP/HTTP2 requests are ignored because Broadcast only targets clients that completed the WebSocket handshake. The load balancer forwards the payload to each backup node in turn; per-connection write errors are reported through OnException without aborting the broadcast. The call runs on the caller's thread and returns once the frames are handed to each link towards the backup servers.

This overload broadcasts the stream contents as a binary frame through the load balancer, which forwards the payload to every registered backup server so they can re-deliver it to their local WebSocket clients. The stream is read from its current position; the load balancer does not take ownership, so the caller must keep the stream alive until Broadcast returns. The channel, protocol, Include and Exclude filters are evaluated on each backup node as it dispatches the frame to its own connections. Use `aSize` together with `aStreaming` to stream very large payloads as multiple WebSocket fragments instead of one oversized frame.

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

Disconnects every active client connection and every registered backup server while keeping the load balancer listening for new connections.

```csharp
void DisconnectAll();
```

**Remarks**

DisconnectAll walks the internal connection list under a lock and calls `DisconnectPeer` on each active client and each backup-server link, dropping the sockets at the TCP level without sending a WebSocket Close frame. The load balancer keeps listening for new incoming connections; this method does not stop or unbind the listener. OnDisconnect fires once for each connection that is closed, including backup servers that were registered against the load balancer. The method is invoked automatically when the load balancer stops, but you can call it at any time to forcibly clear the session table (for example after a configuration change or when draining the cluster before a restart).

**Example**

```csharp
oServer.DisconnectAll();
```

### Ping

Sends a WebSocket ping frame to every client connected through the load balancer.

```csharp
void Ping(string aText);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | Optional payload to carry inside the ping frame; pass an empty string to send a ping with no payload. |

**Remarks**

Ping iterates the active connection list and sends a WebSocket ping frame to each client attached to the load balancer, returning once the frames are handed to the underlying sockets. The call is forwarded to every registered backup server so that pings reach clients hosted on remote nodes as well. It is a convenient way to keep idle connections alive or to probe liveness manually in addition to the automatic HeartBeat mechanism. When the HeartBeat timeout is configured, the server closes any connection that does not answer within the window; without a timeout the call is fire-and-forget and any pong replies are delivered asynchronously through the standard connection events. Exceptions raised while writing are routed to OnException.

**Example**

```csharp
oServer.Ping("keepalive");
```

### PushPromiseAddPreLoadLinks

Registers an HTTP/2 Server Push rule that preloads a set of related resources whenever a matching request path is served by the load balancer.

```csharp
void PushPromiseAddPreLoadLinks(string aPathMatch, List<string> aLinks);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPathMatch` | `string` | Request path that triggers the push, for example `/index.html`. When a client requests this resource over HTTP/2 the load balancer also pushes the links registered for it. |
| `aLinks` | `List<string>` | List of resource paths (one per line) that will be pushed alongside the matched request, such as stylesheets, scripts or images referenced by the primary document. |

**Remarks**

PushPromiseAddPreLoadLinks appends a new entry to the internal HTTP/2 push-promise table shared by the load balancer with its backup HTTP servers. Whenever an HTTP/2 client requests the path given by `aPathMatch`, the node that serves the request emits a PUSH_PROMISE frame for every link in `aLinks` before the main response so the client can populate its cache without issuing extra round-trips; see HTTP/2 Server Push for the full workflow. The link list is copied, so the caller is free to free the supplied `TStrings` after the call. Push promise is only honoured on HTTP/2 connections negotiated via ALPN; HTTP/1.1 clients receive the main response without the promised resources. Call PushPromiseRemovePreLoadLinks to drop the rule.

**Example**

```csharp
TsgcWebSocketLoadBalancerServer oServer = new TsgcWebSocketLoadBalancerServer(this);
oServer.PushPromiseAddPreLoadLinks("/index.html", "/styles.css");
```

### PushPromiseRemovePreLoadLinks

Removes the HTTP/2 Server Push rule previously registered on the load balancer for the given request path.

```csharp
void PushPromiseRemovePreLoadLinks(string aPathMatch);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPathMatch` | `string` | Request path whose push-promise rule should be removed, using the same value originally passed to PushPromiseAddPreLoadLinks (for example `/index.html`). |

**Remarks**

PushPromiseRemovePreLoadLinks locates the entry stored for `aPathMatch` in the load balancer's internal push-promise table and deletes it, so subsequent HTTP/2 requests for that path are served without any PUSH_PROMISE frames. The lookup is an exact match against the value originally supplied to PushPromiseAddPreLoadLinks; calls for paths that were never registered (or have already been removed) are silently ignored. See HTTP/2 Server Push for a full overview of the push-promise workflow.

**Example**

```csharp
oServer.PushPromiseRemovePreLoadLinks("/index.html");
```

### ReStart

Stops and then restarts the load balancer from a secondary thread, useful after changing bindings or ports at runtime.

```csharp
void ReStart();
```

**Remarks**

ReStart chains a Stop followed by a Start inside an internal worker thread, so the caller is not blocked while connections are closed and bindings reopened. It is the recommended way to apply configuration changes that require the load balancer to re-bind its sockets at runtime, for example when reconfiguring the listener port or the LoadBalancer algorithm. The OnShutdown event fires once the old listener stops, and OnStartup fires again once the new listener is accepting connections; backup servers configured with AutoRestart will reconnect automatically. When changing Port or Bindings, call `Bindings.Clear` after stopping so the old bindings are not reused.

**Example**

```csharp
oServer.Port = 8080;
oServer.ReStart();
```

### Start

Starts the load balancer from a secondary thread so the calling thread is not blocked while bindings are opened.

```csharp
void Start();
```

**Remarks**

Start spawns an internal worker thread that sets Active := True, so the caller (typically the main UI thread) returns immediately instead of freezing while the load balancer binds to its configured ports. The server is not guaranteed to be listening when Start returns; subscribe to OnStartup to be notified once the load balancer is accepting connections. Set Port and any Bindings before calling Start so that backup servers can register with the load balancer. Use the Active property directly if you prefer a synchronous start that runs on the calling thread.

**Example**

```csharp
oServer = new TsgcWebSocketLoadBalancerServer();
oServer.Port = 80;
oServer.Start();
```

### Stop

Stops the load balancer from a secondary thread so the calling thread is not blocked while connections are closed.

```csharp
void Stop();
```

**Remarks**

Stop spawns an internal worker thread that sets Active := False, so the caller returns immediately instead of blocking while every active client and every backup-server link is torn down. The load balancer closes its listening sockets and calls DisconnectAll internally to drop open connections; registered backup servers detect the disconnection and, when configured with AutoRestart, will reconnect once the load balancer is started again. Subscribe to OnShutdown to be notified once the load balancer has fully stopped and no further connections are accepted. Use the Active property directly if you prefer a synchronous shutdown that runs on the calling thread.

**Example**

```csharp
oServer.Stop();
```

### WriteData

Sends a WebSocket message to a single client identified by its connection GUID, routing the frame through the backup server that owns the session.

```csharp
bool WriteData(string aGuid, string aMessage);
bool WriteData(string aGuid, Stream aStream, int aSize, TwsStreaming aStreaming);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGuid` | `string` | Identifier of the target connection as assigned by the backup server when the client handshake completed. |
| `aMessage` | `string` | Text payload to deliver to that client as a WebSocket text frame. |
| `aStream` | `Stream` | Source stream whose contents are sent to the client as a WebSocket binary frame. The caller remains the owner of the stream. |
| `aSize` | `int` | Optional fragment size in bytes; when greater than zero the stream is split into multiple fragments of this size. Use 0 (the default) to send the whole stream as a single frame. |
| `aStreaming` | `TwsStreaming` | Streaming mode for fragmented transmission (`stmNone`, `stmStart`, `stmContinue`, `stmFinish`). Defaults to `stmNone`, which sends a complete standalone message. |

**Returns:** `True` when a connection with the given GUID was located on a registered backup server and the frame was forwarded to its socket; `False` when no matching active connection exists anywhere in the cluster. `True` when a connection with the given GUID was located on a registered backup server and the stream was forwarded to its socket; `False` when no matching active connection exists anywhere in the cluster. (`bool`)

**Remarks**

This overload asks the load balancer to locate the backup server that owns the WebSocket connection whose GUID matches `aGuid` and forwards the text message to that single client. The GUID is the value exposed by `TsgcWSConnection.Guid`, typically captured in OnConnect and stored by the application. Only upgraded WebSocket sessions are eligible; GUIDs belonging to pure HTTP requests are rejected and `False` is returned. When QueueOptions.Text is set to a value other than `qmNone` the frame is queued and dispatched from the connection thread rather than the caller's thread (not supported when `IOHandlerOptions.IOHandlerType = iohIOCP`). Use Broadcast to reach every active client across the cluster in one call.

This overload targets a single WebSocket client with a binary payload read from the supplied stream, routing the bytes through the load balancer to the backup server that owns the session. The stream is consumed from its current position and the load balancer does not take ownership, so the caller must keep it alive until WriteData returns (or, when queuing, until the send is complete). When QueueOptions.Binary is set to a value other than `qmNone` the frame is queued and dispatched from the connection thread rather than the caller's thread (not supported when `IOHandlerOptions.IOHandlerType = iohIOCP`). Use `aSize` together with `aStreaming` when sending very large payloads that should be fragmented across multiple WebSocket frames.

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

