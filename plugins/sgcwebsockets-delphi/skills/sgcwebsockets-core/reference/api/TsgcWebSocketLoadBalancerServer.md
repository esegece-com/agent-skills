# TsgcWebSocketLoadBalancerServer

unit: sgcWebSocket
Edition: Professional

Add `sgcWebSocket` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Starts or stops the load balancer, opening the listening sockets that accept downstream clients and backend `TsgcWebSocketServer` registrations. |
| `Port: Integer` | `Integer` | `__property int Port;` | TCP port on which the load balancer accepts incoming WebSocket/HTTP clients and backend server registrations. |
| `Bindings: TIdSocketHandles` | [TIdSocketHandles](../types/TIdSocketHandles.md) | `__property TIdSocketHandles * Bindings;` | Collection of IP/Port pairs the load balancer listens on for downstream clients and backend registrations. |
| `MaxConnections: Integer` | `Integer` | `__property int MaxConnections;` | Maximum number of concurrent TCP connections (downstream clients plus registered backends) accepted by the load balancer. |
| `SSL: Boolean` | `Boolean` | `__property bool SSL;` | Enables TLS/SSL on the load balancer so that clients can connect using `wss://` or `https://`. |
| `SSLOptions: TsgcWSSSL_Options` | `TsgcWSSSL_Options` | `__property TsgcWSSSL_Options * SSLOptions;` | Holds certificate paths, TLS version selection and OpenSSL tuning for the load balancer's TLS listener. |
| `ThreadPool: Boolean` | `Boolean` | `__property bool ThreadPool;` | Enables a thread pool that recycles worker threads instead of destroying them when connections close. |
| `ThreadPoolOptions: TsgcWSThreadPool_Options` | [TsgcWSThreadPool_Options](../types/TsgcWSThreadPool_Options.md) | `__property TsgcWSThreadPool_Options * ThreadPoolOptions;` | Configures the size and upper bound of the reusable thread pool used when ThreadPool is enabled. |
| `Extensions: TsgcWSExtensions` | [TsgcWSExtensions](../types/TsgcWSExtensions.md) | `__property TsgcWSExtensions * Extensions;` | Configures WebSocket protocol extensions such as per-message deflate compression on the load balancer front-end. |
| `Options: TsgcWSOptionsServer` | [TsgcWSOptionsServer](../types/TsgcWSOptionsServer.md) | `__property TsgcWSOptionsServer * Options;` | Miscellaneous behaviour flags for the load balancer: fragment handling, timeouts, HTTP test pages and UTF-8 validation. |
| `SecurityOptions: TsgcWSSecurity_Options` | [TsgcWSSecurity_Options](../types/TsgcWSSecurity_Options.md) | `__property TsgcWSSecurity_Options * SecurityOptions;` | Defines handshake admission rules: allowed origins and RFC 6455 handshake validation. |
| `Specifications: TsgcWSSpecifications` | [TsgcWSSpecifications](../types/TsgcWSSpecifications.md) | `__property TsgcWSSpecifications * Specifications;` | Enables or disables the WebSocket protocol specifications the load balancer will accept from downstream clients. |
| `LogFile: TsgcWSLogFile` | [TsgcWSLogFile](../types/TsgcWSLogFile.md) | `__property TsgcWSLogFile * LogFile;` | Writes every socket message handled by the load balancer to a log file for debugging and auditing. |
| `Throttle: TsgcWSThrottle` | [TsgcWSThrottle](../types/TsgcWSThrottle.md) | `__property TsgcWSThrottle * Throttle;` | Caps the bandwidth (bits per second) that the load balancer reads from or writes to each connection. |
| `FallBack: TsgcWSFallBack_Options` | [TsgcWSFallBack_Options](../types/TsgcWSFallBack_Options.md) | `__property TsgcWSFallBack_Options * FallBack;` | Provides alternative transports on the load balancer for browsers that do not support native WebSockets. |
| `LoadBalancer: TsgcWSLoadBalancer_Options` | [TsgcWSLoadBalancer_Options](../types/TsgcWSLoadBalancer_Options.md) | `__property TsgcWSLoadBalancer_Options * LoadBalancer;` | Configures how the load balancer distributes downstream connections across registered backends and which protocols are balanced. |
| `HTTP2Options: TsgcWSHTTP2Server_Options` | [TsgcWSHTTP2Server_Options](../types/TsgcWSHTTP2Server_Options.md) | `__property TsgcWSHTTP2Server_Options * HTTP2Options;` | Enables and tunes HTTP/2 on the load balancer's TLS listener used to serve HTTPS requests from downstream clients. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string with the sgcWebSockets library version embedded in the binary. |
| `ServerList: TsgcThreadListServerList` | [TsgcThreadListServerList](../types/TsgcThreadListServerList.md) | `__property TsgcThreadListServerList * ServerList;` |  |
| `MessageReadText: TsgcWSLoadBalancerMessage` | [TsgcWSLoadBalancerMessage](../types/TsgcWSLoadBalancerMessage.md) | `__property TsgcWSLoadBalancerMessage * MessageReadText;` |  |
| `MessageWriteText: TsgcWSLoadBalancerMessage` | [TsgcWSLoadBalancerMessage](../types/TsgcWSLoadBalancerMessage.md) | `__property TsgcWSLoadBalancerMessage * MessageWriteText;` |  |
| `MessageReadBinary: TsgcWSLoadBalancerBinary` | [TsgcWSLoadBalancerBinary](../types/TsgcWSLoadBalancerBinary.md) | `__property TsgcWSLoadBalancerBinary * MessageReadBinary;` |  |
| `MessageWriteBinary: TsgcWSLoadBalancerBinary` | [TsgcWSLoadBalancerBinary](../types/TsgcWSLoadBalancerBinary.md) | `__property TsgcWSLoadBalancerBinary * MessageWriteBinary;` |  |
| `Groups: TsgcWSServerGroups` | [TsgcWSServerGroups](../types/TsgcWSServerGroups.md) | `__property TsgcWSServerGroups * Groups;` |  |
| `ClientLoadBalancer: IsgcWSLoadBalancerClient` | [IsgcWSLoadBalancerClient](../types/IsgcWSLoadBalancerClient.md) | `__property _di_IsgcWSLoadBalancerClient ClientLoadBalancer;` |  |
| `AutoStartSession: Boolean` | `Boolean` | `__property bool AutoStartSession;` |  |
| `Charset: string` | `string` | `__property UnicodeString Charset;` |  |
| `HTTPCompression: TsgcHTTPCompression_Options` | [TsgcHTTPCompression_Options](../types/TsgcHTTPCompression_Options.md) | `__property TsgcHTTPCompression_Options * HTTPCompression;` |  |
| `DocumentRoot: String` | `String` | `__property UnicodeString DocumentRoot;` |  |
| `KeepAlive: Boolean` | `Boolean` | `__property bool KeepAlive;` |  |
| `MaxRequestBodySize: Int64` | `Int64` | `__property long long MaxRequestBodySize;` | Maximum size in bytes of an inbound HTTP request body; protects the server from memory-exhaustion attacks. |
| `ParseParams: Boolean` | `Boolean` | `__property bool ParseParams;` |  |
| `SessionClass: TsgcIdHTTPSessionClass` | [TsgcIdHTTPSessionClass](../types/TsgcIdHTTPSessionClass.md) | `__property TsgcIdHTTPSessionClass SessionClass;` |  |
| `SessionList: TIdHTTPCustomSessionList` | [TIdHTTPCustomSessionList](../types/TIdHTTPCustomSessionList.md) | `__property TIdHTTPCustomSessionList * SessionList;` |  |
| `SessionState: Boolean` | `Boolean` | `__property bool SessionState;` |  |
| `SessionTimeOut: Integer` | `Integer` | `__property int SessionTimeOut;` |  |
| `StrictRequestParsing: Boolean` | `Boolean` | `__property bool StrictRequestParsing;` | Rejects ambiguous HTTP requests used in request-smuggling attacks and applies stricter chunked-encoding validation. |
| `QueueOptions: TsgcWSQueueServer_Options` | [TsgcWSQueueServer_Options](../types/TsgcWSQueueServer_Options.md) | `__property TsgcWSQueueServer_Options * QueueOptions;` |  |
| `UseNagle: Boolean` | `Boolean` | `__property bool UseNagle;` |  |
| `MaxReadBufferSize: Int64` | `Int64` | `__property long long MaxReadBufferSize;` |  |
| `MaxMessageSize: Int64` | `Int64` | `__property long long MaxMessageSize;` | Maximum size in bytes of an inbound WebSocket message; protects the server from memory-exhaustion attacks. |
| `ReadEmptySource: Integer` | `Integer` | `__property int ReadEmptySource;` |  |
| `ReadStartSSL: Integer` | `Integer` | `__property int ReadStartSSL;` |  |
| `HTTPUploadFiles: TsgcHTTPUploadFilesServer` | [TsgcHTTPUploadFilesServer](../types/TsgcHTTPUploadFilesServer.md) | `__property TsgcHTTPUploadFilesServer * HTTPUploadFiles;` |  |
| `IOHandlerOptions: TsgcWSIOHandler_Options` | [TsgcWSIOHandler_Options](../types/TsgcWSIOHandler_Options.md) | `__property TsgcWSIOHandler_Options * IOHandlerOptions;` |  |
| `ActiveIOHandlerType: TwsIOHandler (read-only)` | [TwsIOHandler](../types/TwsIOHandler.md) | `__property TwsIOHandler ActiveIOHandlerType /* read-only */;` |  |
| `Authentication: TsgcWSAuthenticationServer_Options` | [TsgcWSAuthenticationServer_Options](../types/TsgcWSAuthenticationServer_Options.md) | `__property TsgcWSAuthenticationServer_Options * Authentication;` |  |
| `Firewall: TsgcWSFirewall` | [TsgcWSFirewall](../types/TsgcWSFirewall.md) | `__property TsgcWSFirewall * Firewall;` |  |
| `RateLimiter: TsgcWSRateLimiter` | [TsgcWSRateLimiter](../types/TsgcWSRateLimiter.md) | `__property TsgcWSRateLimiter * RateLimiter;` |  |
| `APIKeyManager: TsgcWSAPIKeyManager` | [TsgcWSAPIKeyManager](../types/TsgcWSAPIKeyManager.md) | `__property TsgcWSAPIKeyManager * APIKeyManager;` |  |
| `ConnectionsByGUID[const Guid: String]: TsgcWSConnectionServer (read-only)` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) | `__property TsgcWSConnectionServer * ConnectionsByGUID[const Guid: String] /* read-only */;` |  |
| `Connections[Index: Integer]: TsgcWSConnectionServer (read-only)` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) | `__property TsgcWSConnectionServer * Connections[Index: Integer] /* read-only */;` |  |
| `Count: Integer (read-only)` | `Integer` | `__property int Count /* read-only */;` |  |
| `Optimizations: TsgcWSOptimization_Options` | [TsgcWSOptimization_Options](../types/TsgcWSOptimization_Options.md) | `__property TsgcWSOptimization_Options * Optimizations;` |  |
| `WatchDog: TsgcWSWatchDogServer_Options` | [TsgcWSWatchDogServer_Options](../types/TsgcWSWatchDogServer_Options.md) | `__property TsgcWSWatchDogServer_Options * WatchDog;` |  |
| `HeartBeat: TsgcWSHeartBeat_Options` | [TsgcWSHeartBeat_Options](../types/TsgcWSHeartBeat_Options.md) | `__property TsgcWSHeartBeat_Options * HeartBeat;` |  |
| `TCPKeepAlive: TsgcTCPKeepAlive` | [TsgcTCPKeepAlive](../types/TsgcTCPKeepAlive.md) | `__property TsgcTCPKeepAlive * TCPKeepAlive;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` | Fires when a WebSocket connection (client or backend server) is established with the load balancer. |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` | Fires when the load balancer receives a text WebSocket frame on one of its own sessions. |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` | Fires when the load balancer itself receives a binary WebSocket frame on one of its downstream sessions. |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` | Fires when the load balancer receives a fragmented WebSocket frame on one of its own sessions. |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` | Fires when any WebSocket connection accepted by the load balancer is closed. |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` | Fires when the load balancer detects an error on one of its accepted connections. |
| `OnHandshake: TsgcWSHandshakeEvent` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) | `__property TsgcWSHandshakeEvent OnHandshake;` | Fires after the load balancer validates an incoming WebSocket handshake and before the HTTP response is returned. |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` | Fires when an unhandled Delphi exception is caught by the load balancer while processing a connection. |
| `OnSSLGetHandler: TsgcWSOnSSLGetHandler` | [TsgcWSOnSSLGetHandler](../types/TsgcWSOnSSLGetHandler.md) | `__property TsgcWSOnSSLGetHandler OnSSLGetHandler;` | Fires before the SSL handler is created so a custom server-side handler instance can be supplied to the load balancer. |
| `OnSSLAfterCreateHandler: TsgcWSOnSSLAfterCreateHandler` | [TsgcWSOnSSLAfterCreateHandler](../types/TsgcWSOnSSLAfterCreateHandler.md) | `__property TsgcWSOnSSLAfterCreateHandler OnSSLAfterCreateHandler;` | Fires after the load balancer creates the SSL handler so its properties can be customized before the TLS handshake. |
| `OnRawMessage: TsgcWSRawMessageEvent` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) | `__property TsgcWSRawMessageEvent OnRawMessage;` | Fires when any WebSocket text frame arrives, before higher-level protocols or the forwarder process it. |
| `OnClientConnect: TsgcWSLBClientConnectionEvent` | [TsgcWSLBClientConnectionEvent](../types/TsgcWSLBClientConnectionEvent.md) | `__property TsgcWSLBClientConnectionEvent OnClientConnect;` | Fires when a downstream client finishes the WebSocket handshake against the load balancer and is paired with a backend server. |
| `OnClientDisconnect: TsgcWSLBClientConnectionEvent` | [TsgcWSLBClientConnectionEvent](../types/TsgcWSLBClientConnectionEvent.md) | `__property TsgcWSLBClientConnectionEvent OnClientDisconnect;` | Fires when a downstream client session is dropped from the load balancer, either because the client left or because the backend terminated. |
| `OnClientMessage: TsgcWSLBServerMessageEvent` | [TsgcWSLBServerMessageEvent](../types/TsgcWSLBServerMessageEvent.md) | `__property TsgcWSLBServerMessageEvent OnClientMessage;` | Fires when a text frame is received from a downstream client before it is forwarded to the selected backend server. |
| `OnClientBinary: TsgcWSLBServerBinaryEvent` | [TsgcWSLBServerBinaryEvent](../types/TsgcWSLBServerBinaryEvent.md) | `__property TsgcWSLBServerBinaryEvent OnClientBinary;` | Fires when a binary frame is received from a downstream client before it is forwarded to the selected backend server. |
| `OnClientFragmented: TsgcWSLBServerBinaryEvent` | [TsgcWSLBServerBinaryEvent](../types/TsgcWSLBServerBinaryEvent.md) | `__property TsgcWSLBServerBinaryEvent OnClientFragmented;` | Fires when a fragmented binary frame is received from a downstream client before it is forwarded to the backend server. |
| `OnServerConnect: TsgcWSLBServerConnectEvent` | [TsgcWSLBServerConnectEvent](../types/TsgcWSLBServerConnectEvent.md) | `__property TsgcWSLBServerConnectEvent OnServerConnect;` | Fires when a backend WebSocket server connects to the load balancer to register itself. |
| `OnServerDisconnect: TsgcWSLBServerDisconnectEvent` | [TsgcWSLBServerDisconnectEvent](../types/TsgcWSLBServerDisconnectEvent.md) | `__property TsgcWSLBServerDisconnectEvent OnServerDisconnect;` | Fires when a backend server disconnects from the load balancer. |
| `OnServerReady: TsgcWSLBServerReadyEvent` | [TsgcWSLBServerReadyEvent](../types/TsgcWSLBServerReadyEvent.md) | `__property TsgcWSLBServerReadyEvent OnServerReady;` | Fires when a backend server has finished registering with the load balancer and is ready to accept traffic. |
| `OnBeforeSendServerBinding: TsgcWSLBBeforeSendServerHostEvent` | [TsgcWSLBBeforeSendServerHostEvent](../types/TsgcWSLBBeforeSendServerHostEvent.md) | `__property TsgcWSLBBeforeSendServerHostEvent OnBeforeSendServerBinding;` | Fires before the load balancer sends a backend server binding (host, port, protocol) to a newly accepted downstream client. |
| `OnLoadBalancerHTTPRequest: TsgcWSLBHTTPRequestEvent` | [TsgcWSLBHTTPRequestEvent](../types/TsgcWSLBHTTPRequestEvent.md) | `__property TsgcWSLBHTTPRequestEvent OnLoadBalancerHTTPRequest;` | Fires for each incoming HTTP request received by the load balancer before it is forwarded to the selected backend server. |
| `OnLoadBalancerHTTPResponse: TsgcWSLBHTTPResponseEvent` | [TsgcWSLBHTTPResponseEvent](../types/TsgcWSLBHTTPResponseEvent.md) | `__property TsgcWSLBHTTPResponseEvent OnLoadBalancerHTTPResponse;` | Fires after the load balancer receives the HTTP response from the backend and before it is returned to the downstream client. |
| `OnLoadBalancerConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnLoadBalancerConnect;` |  |
| `OnLoadBalancerDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnLoadBalancerDisconnect;` |  |
| `OnLoadBalancerError: TsgcWSLoadBalancerErrorEvent` | [TsgcWSLoadBalancerErrorEvent](../types/TsgcWSLoadBalancerErrorEvent.md) | `__property TsgcWSLoadBalancerErrorEvent OnLoadBalancerError;` |  |
| `OnBeforeCommand: TsgcWSOnBeforeCommand` | [TsgcWSOnBeforeCommand](../types/TsgcWSOnBeforeCommand.md) | `__property TsgcWSOnBeforeCommand OnBeforeCommand;` |  |
| `OnCommandGet: TIdHTTPCommandEvent` | [TIdHTTPCommandEvent](../types/TIdHTTPCommandEvent.md) | `__property TIdHTTPCommandEvent OnCommandGet;` |  |
| `OnCommandOther: TIdHTTPCommandEvent` | [TIdHTTPCommandEvent](../types/TIdHTTPCommandEvent.md) | `__property TIdHTTPCommandEvent OnCommandOther;` |  |
| `OnCreateSession: TIdHTTPCreateSession (read-only)` | [TIdHTTPCreateSession](../types/TIdHTTPCreateSession.md) | `__property TIdHTTPCreateSession OnCreateSession /* read-only */;` |  |
| `OnInvalidSession: TIdHTTPInvalidSessionEvent` | [TIdHTTPInvalidSessionEvent](../types/TIdHTTPInvalidSessionEvent.md) | `__property TIdHTTPInvalidSessionEvent OnInvalidSession;` |  |
| `OnSessionEnd: TIdHTTPSessionEndEvent (read-only)` | [TIdHTTPSessionEndEvent](../types/TIdHTTPSessionEndEvent.md) | `__property TIdHTTPSessionEndEvent OnSessionEnd /* read-only */;` |  |
| `OnSessionStart: TIdHTTPSessionStartEvent (read-only)` | [TIdHTTPSessionStartEvent](../types/TIdHTTPSessionStartEvent.md) | `__property TIdHTTPSessionStartEvent OnSessionStart /* read-only */;` |  |
| `OnBeforeForwardHTTP: TsgcWSOnBeforeForwardHTTP` | [TsgcWSOnBeforeForwardHTTP](../types/TsgcWSOnBeforeForwardHTTP.md) | `__property TsgcWSOnBeforeForwardHTTP OnBeforeForwardHTTP;` |  |
| `OnAfterForwardHTTP: TsgcWSOnAfterForwardHTTP` | [TsgcWSOnAfterForwardHTTP](../types/TsgcWSOnAfterForwardHTTP.md) | `__property TsgcWSOnAfterForwardHTTP OnAfterForwardHTTP;` |  |
| `OnHTTP2BeforeAsyncRequest: TsgcWSOnBeforeHttp2AsyncRequest` | [TsgcWSOnBeforeHttp2AsyncRequest](../types/TsgcWSOnBeforeHttp2AsyncRequest.md) | `__property TsgcWSOnBeforeHttp2AsyncRequest OnHTTP2BeforeAsyncRequest;` |  |
| `OnTCPConnect: TsgcWSOnTCPConnect` | [TsgcWSOnTCPConnect](../types/TsgcWSOnTCPConnect.md) | `__property TsgcWSOnTCPConnect OnTCPConnect;` |  |
| `OnMaxConnectionsExceeded: TsgcWSOnMaxConnectionsExceeded` | [TsgcWSOnMaxConnectionsExceeded](../types/TsgcWSOnMaxConnectionsExceeded.md) | `__property TsgcWSOnMaxConnectionsExceeded OnMaxConnectionsExceeded;` |  |
| `OnSSLVerifyPeer: TsgcOnSSLVerifyPeer` | [TsgcOnSSLVerifyPeer](../types/TsgcOnSSLVerifyPeer.md) | `__property TsgcOnSSLVerifyPeer OnSSLVerifyPeer;` |  |
| `OnSSLALPNSelect: TsgcWSOnSSLALPNSelect` | [TsgcWSOnSSLALPNSelect](../types/TsgcWSOnSSLALPNSelect.md) | `__property TsgcWSOnSSLALPNSelect OnSSLALPNSelect;` |  |
| `OnNegotiateAuthentication: TsgcWSNegotiateAuthenticationEvent` | [TsgcWSNegotiateAuthenticationEvent](../types/TsgcWSNegotiateAuthenticationEvent.md) | `__property TsgcWSNegotiateAuthenticationEvent OnNegotiateAuthentication;` |  |
| `OnBeforeHeartBeat: TsgcWSOnBeforeHeartBeatEvent` | [TsgcWSOnBeforeHeartBeatEvent](../types/TsgcWSOnBeforeHeartBeatEvent.md) | `__property TsgcWSOnBeforeHeartBeatEvent OnBeforeHeartBeat;` |  |
| `OnStartup: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnStartup;` |  |
| `OnShutdown: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnShutdown;` |  |
| `OnAuthentication: TsgcWSAuthenticationEvent` | [TsgcWSAuthenticationEvent](../types/TsgcWSAuthenticationEvent.md) | `__property TsgcWSAuthenticationEvent OnAuthentication;` |  |
| `OnUnknownAuthentication: TsgcWSUnknownAuthenticationEvent` | [TsgcWSUnknownAuthenticationEvent](../types/TsgcWSUnknownAuthenticationEvent.md) | `__property TsgcWSUnknownAuthenticationEvent OnUnknownAuthentication;` |  |
| `OnHTTPUploadBeforeSaveFile: TsgcWSHTTPUploadBeforeSaveFileEvent` | [TsgcWSHTTPUploadBeforeSaveFileEvent](../types/TsgcWSHTTPUploadBeforeSaveFileEvent.md) | `__property TsgcWSHTTPUploadBeforeSaveFileEvent OnHTTPUploadBeforeSaveFile;` |  |
| `OnHTTPUploadAfterSaveFile: TsgcWSHTTPUploadAfterSaveFileEvent` | [TsgcWSHTTPUploadAfterSaveFileEvent](../types/TsgcWSHTTPUploadAfterSaveFileEvent.md) | `__property TsgcWSHTTPUploadAfterSaveFileEvent OnHTTPUploadAfterSaveFile;` |  |
| `OnHTTPUploadBeforeCreatePostStream: TsgcWSHTTPBeforeCreatePostStream` | [TsgcWSHTTPBeforeCreatePostStream](../types/TsgcWSHTTPBeforeCreatePostStream.md) | `__property TsgcWSHTTPBeforeCreatePostStream OnHTTPUploadBeforeCreatePostStream;` |  |
| `OnHTTPUploadReadInput: TsgcWSHTTPUploadReadInputEvent` | [TsgcWSHTTPUploadReadInputEvent](../types/TsgcWSHTTPUploadReadInputEvent.md) | `__property TsgcWSHTTPUploadReadInputEvent OnHTTPUploadReadInput;` |  |
| `OnUnknownProtocol: TsgcWSUnknownProtocolEvent` | [TsgcWSUnknownProtocolEvent](../types/TsgcWSUnknownProtocolEvent.md) | `__property TsgcWSUnknownProtocolEvent OnUnknownProtocol;` |  |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
procedure PushPromiseAddPreLoadLinks(const aPathMatch: String; const aLinks: TStrings);
procedure PushPromiseRemovePreLoadLinks(const aPathMatch: String);
function LockList: TList <;
procedure UnLockList;
procedure ReloadCertificates;
function IsTLS(const AContext: TIdContext): Boolean;
procedure OnServerAuthenticationEvent(Connection: TsgcWSConnection; aUser, aPassword: String; var Authenticated: Boolean);
procedure Start;
procedure Stop;
procedure ReStart;
procedure DisconnectAll;
procedure AddBeforeStopHandler(const aHandler: TNotifyEvent);
procedure RemoveBeforeStopHandler(const aHandler: TNotifyEvent);
procedure Broadcast(const aMessage: string; const aChannel: string = ''; const aProtocol: string = ''; const Exclude: String = ''; const Include: String = '');
procedure Broadcast(aStream: TStream; const aChannel: string = ''; const aProtocol: string = ''; const Exclude: String = ''; const Include: String = ''; const aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
function WriteData(const aGuid, aMessage: string): Boolean;
function WriteData(const aGuid: String; aStream: TStream; aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone): Boolean;
procedure Ping(const aText: string = '');
procedure SetNotifyEvents(const Value: TwsNotifyEvent);
procedure RegisterProtocol(aObject: TsgcWSProtocol);
procedure RegisterProtocol(aProtocol: String);
procedure UnRegisterProtocol(aObject: TsgcWSProtocol);
procedure UnRegisterProtocol(aProtocol: String);
procedure EnterCS;
procedure LeaveCS;
function AssignedCS: Boolean;
procedure BeforeDestruction;
procedure QueueClear;
```

C++Builder

```cpp
void __fastcall PushPromiseAddPreLoadLinks(const UnicodeString aPathMatch, TStrings * const aLinks);
void __fastcall PushPromiseRemovePreLoadLinks(const UnicodeString aPathMatch);
TList < * __fastcall LockList();
void __fastcall UnLockList();
void __fastcall ReloadCertificates();
bool __fastcall IsTLS(TIdContext * const AContext);
void __fastcall OnServerAuthenticationEvent(TsgcWSConnection * Connection, UnicodeString aUser, UnicodeString aPassword, bool &Authenticated);
void __fastcall Start();
void __fastcall Stop();
void __fastcall ReStart();
void __fastcall DisconnectAll();
void __fastcall AddBeforeStopHandler(const TNotifyEvent aHandler);
void __fastcall RemoveBeforeStopHandler(const TNotifyEvent aHandler);
void __fastcall Broadcast(const UnicodeString aMessage, const UnicodeString aChannel = '', const UnicodeString aProtocol = '', const UnicodeString Exclude = '', const UnicodeString Include = '');
void __fastcall Broadcast(TStream * aStream, const UnicodeString aChannel = '', const UnicodeString aProtocol = '', const UnicodeString Exclude = '', const UnicodeString Include = '', const int aSize = 0, const TwsStreaming aStreaming = stmNone);
bool __fastcall WriteData(const UnicodeString aGuid, const UnicodeString aMessage);
bool __fastcall WriteData(const UnicodeString aGuid, TStream * aStream, int aSize = 0, const TwsStreaming aStreaming = stmNone);
void __fastcall Ping(const UnicodeString aText = '');
void __fastcall SetNotifyEvents(const TwsNotifyEvent Value);
void __fastcall RegisterProtocol(TsgcWSProtocol * aObject);
void __fastcall RegisterProtocol(UnicodeString aProtocol);
void __fastcall UnRegisterProtocol(TsgcWSProtocol * aObject);
void __fastcall UnRegisterProtocol(UnicodeString aProtocol);
void __fastcall EnterCS();
void __fastcall LeaveCS();
bool __fastcall AssignedCS();
void __fastcall BeforeDestruction();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `PushPromiseAddPreLoadLinks` | Registers an HTTP/2 Server Push rule that preloads a set of related resources whenever a matching request path is served by the load balancer. |
| `PushPromiseRemovePreLoadLinks` | Removes the HTTP/2 Server Push rule previously registered on the load balancer for the given request path. |
| `Start` | Starts the load balancer from a secondary thread so the calling thread is not blocked while bindings are opened. |
| `Stop` | Stops the load balancer from a secondary thread so the calling thread is not blocked while connections are closed. |
| `ReStart` | Stops and then restarts the load balancer from a secondary thread, useful after changing bindings or ports at runtime. |
| `DisconnectAll` | Disconnects every active client connection and every registered backup server while keeping the load balancer listening for new connections. |
| `Broadcast` | Fans a WebSocket message out across every backup server in the cluster, optionally filtered by channel, protocol, or connection GUID list. |
| `WriteData` | Sends a WebSocket message to a single client identified by its connection GUID, routing the frame through the backup server that owns the session. |
| `Ping` | Sends a WebSocket ping frame to every client connected through the load balancer. |

## Method details

### PushPromiseAddPreLoadLinks

Registers an HTTP/2 Server Push rule that preloads a set of related resources whenever a matching request path is served by the load balancer.

```pascal
procedure PushPromiseAddPreLoadLinks(const aPathMatch: String; const aLinks: TStrings);
```

```cpp
void __fastcall PushPromiseAddPreLoadLinks(const UnicodeString aPathMatch, TStrings * const aLinks);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPathMatch` | `const String` | Request path that triggers the push, for example `/index.html`. When a client requests this resource over HTTP/2 the load balancer also pushes the links registered for it. |
| `aLinks` | `const TStrings` | List of resource paths (one per line) that will be pushed alongside the matched request, such as stylesheets, scripts or images referenced by the primary document. |

**Remarks**

PushPromiseAddPreLoadLinks appends a new entry to the internal HTTP/2 push-promise table shared by the load balancer with its backup HTTP servers. Whenever an HTTP/2 client requests the path given by `aPathMatch`, the node that serves the request emits a PUSH_PROMISE frame for every link in `aLinks` before the main response so the client can populate its cache without issuing extra round-trips; see HTTP/2 Server Push for the full workflow. The link list is copied, so the caller is free to free the supplied `TStrings` after the call. Push promise is only honoured on HTTP/2 connections negotiated via ALPN; HTTP/1.1 clients receive the main response without the promised resources. Call PushPromiseRemovePreLoadLinks to drop the rule.

**Example**

```pascal
oServer := TsgcWebSocketLoadBalancerServer.Create(nil);
oLinks := TStringList.Create;
try
  oLinks.Add('/styles.css');
  oServer.PushPromiseAddPreLoadLinks('/index.html', oLinks);
finally
  oLinks.Free;
end;
```

```cpp
TsgcWebSocketLoadBalancerServer *oServer = new TsgcWebSocketLoadBalancerServer(this);
TStringList *oLinks = new TStringList();
try
{
  oLinks->Add("/styles.css");
  oServer->PushPromiseAddPreLoadLinks("/index.html", oLinks);
}
__finally
{
  oLinks->Free();
}
```

### PushPromiseRemovePreLoadLinks

Removes the HTTP/2 Server Push rule previously registered on the load balancer for the given request path.

```pascal
procedure PushPromiseRemovePreLoadLinks(const aPathMatch: String);
```

```cpp
void __fastcall PushPromiseRemovePreLoadLinks(const UnicodeString aPathMatch);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPathMatch` | `const String` | Request path whose push-promise rule should be removed, using the same value originally passed to PushPromiseAddPreLoadLinks (for example `/index.html`). |

**Remarks**

PushPromiseRemovePreLoadLinks locates the entry stored for `aPathMatch` in the load balancer's internal push-promise table and deletes it, so subsequent HTTP/2 requests for that path are served without any PUSH_PROMISE frames. The lookup is an exact match against the value originally supplied to PushPromiseAddPreLoadLinks; calls for paths that were never registered (or have already been removed) are silently ignored. See HTTP/2 Server Push for a full overview of the push-promise workflow.

**Example**

```pascal
oServer.PushPromiseRemovePreLoadLinks('/index.html');
```

```cpp
oServer->PushPromiseRemovePreLoadLinks("/index.html");
```

### Start

Starts the load balancer from a secondary thread so the calling thread is not blocked while bindings are opened.

```pascal
procedure Start;
```

```cpp
void __fastcall Start();
```

**Remarks**

Start spawns an internal worker thread that sets Active := True, so the caller (typically the main UI thread) returns immediately instead of freezing while the load balancer binds to its configured ports. The server is not guaranteed to be listening when Start returns; subscribe to OnStartup to be notified once the load balancer is accepting connections. Set Port and any Bindings before calling Start so that backup servers can register with the load balancer. Use the Active property directly if you prefer a synchronous start that runs on the calling thread.

**Example**

```pascal
oServer := TsgcWebSocketLoadBalancerServer.Create(nil);
oServer.Port := 80;
oServer.Start();
```

```cpp
oServer = new TsgcWebSocketLoadBalancerServer();
oServer->Port = 80;
oServer->Start();
```

### Stop

Stops the load balancer from a secondary thread so the calling thread is not blocked while connections are closed.

```pascal
procedure Stop;
```

```cpp
void __fastcall Stop();
```

**Remarks**

Stop spawns an internal worker thread that sets Active := False, so the caller returns immediately instead of blocking while every active client and every backup-server link is torn down. The load balancer closes its listening sockets and calls DisconnectAll internally to drop open connections; registered backup servers detect the disconnection and, when configured with AutoRestart, will reconnect once the load balancer is started again. Subscribe to OnShutdown to be notified once the load balancer has fully stopped and no further connections are accepted. Use the Active property directly if you prefer a synchronous shutdown that runs on the calling thread.

**Example**

```pascal
oServer.Stop();
```

```cpp
oServer->Stop();
```

### ReStart

Stops and then restarts the load balancer from a secondary thread, useful after changing bindings or ports at runtime.

```pascal
procedure ReStart;
```

```cpp
void __fastcall ReStart();
```

**Remarks**

ReStart chains a Stop followed by a Start inside an internal worker thread, so the caller is not blocked while connections are closed and bindings reopened. It is the recommended way to apply configuration changes that require the load balancer to re-bind its sockets at runtime, for example when reconfiguring the listener port or the LoadBalancer algorithm. The OnShutdown event fires once the old listener stops, and OnStartup fires again once the new listener is accepting connections; backup servers configured with AutoRestart will reconnect automatically. When changing Port or Bindings, call `Bindings.Clear` after stopping so the old bindings are not reused.

**Example**

```pascal
oServer.Port := 8080;
oServer.ReStart();
```

```cpp
oServer->Port = 8080;
oServer->ReStart();
```

### DisconnectAll

Disconnects every active client connection and every registered backup server while keeping the load balancer listening for new connections.

```pascal
procedure DisconnectAll;
```

```cpp
void __fastcall DisconnectAll();
```

**Remarks**

DisconnectAll walks the internal connection list under a lock and calls `DisconnectPeer` on each active client and each backup-server link, dropping the sockets at the TCP level without sending a WebSocket Close frame. The load balancer keeps listening for new incoming connections; this method does not stop or unbind the listener. OnDisconnect fires once for each connection that is closed, including backup servers that were registered against the load balancer. The method is invoked automatically when the load balancer stops, but you can call it at any time to forcibly clear the session table (for example after a configuration change or when draining the cluster before a restart).

**Example**

```pascal
oServer.DisconnectAll;
```

```cpp
oServer->DisconnectAll();
```

### Broadcast

Fans a WebSocket message out across every backup server in the cluster, optionally filtered by channel, protocol, or connection GUID list.

```pascal
procedure Broadcast(const aMessage: string; const aChannel: string = ''; const aProtocol: string = ''; const Exclude: String = ''; const Include: String = '');
procedure Broadcast(aStream: TStream; const aChannel: string = ''; const aProtocol: string = ''; const Exclude: String = ''; const Include: String = ''; const aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
```

```cpp
void __fastcall Broadcast(const UnicodeString aMessage, const UnicodeString aChannel = '', const UnicodeString aProtocol = '', const UnicodeString Exclude = '', const UnicodeString Include = '');
void __fastcall Broadcast(TStream * aStream, const UnicodeString aChannel = '', const UnicodeString aProtocol = '', const UnicodeString Exclude = '', const UnicodeString Include = '', const int aSize = 0, const TwsStreaming aStreaming = stmNone);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aMessage` | `const string` | Text payload delivered to each matching client as a WebSocket text frame. |
| `aChannel` | `const string` | When non-empty, the message is sent only to clients subscribed to the given channel. |
| `aProtocol` | `const string` | When non-empty, the message is sent only to clients using the given WebSocket sub-protocol. |
| `Exclude` | `const String` | Comma-separated list of connection GUIDs that must be skipped by this broadcast. |
| `Include` | `const String` | Comma-separated list of connection GUIDs restricting the broadcast to that subset; ignored when empty. |
| `aStream` | `TStream` | Source stream whose contents are delivered to each matching client as a WebSocket binary frame. The caller remains the owner of the stream. |
| `aSize` | `const Integer` | Optional fragment size in bytes; when greater than zero each client receives the stream split into fragments of this size. Use 0 (the default) to send the whole stream as a single frame. |
| `aStreaming` | `const TwsStreaming` | Streaming mode for fragmented transmission (`stmNone`, `stmStart`, `stmContinue`, `stmFinish`). Defaults to `stmNone`, which sends a complete standalone message. |

**Remarks**

This overload sends a text frame through the load balancer so that every registered backup server re-delivers it to its own locally connected WebSocket clients. Filters are combined with AND semantics: a connection receives the message only when it satisfies every non-empty filter, and is never reached when its GUID appears in `Exclude`. Pure HTTP/HTTP2 requests are ignored because Broadcast only targets clients that completed the WebSocket handshake. The load balancer forwards the payload to each backup node in turn; per-connection write errors are reported through OnException without aborting the broadcast. The call runs on the caller's thread and returns once the frames are handed to each link towards the backup servers.

This overload broadcasts the stream contents as a binary frame through the load balancer, which forwards the payload to every registered backup server so they can re-deliver it to their local WebSocket clients. The stream is read from its current position; the load balancer does not take ownership, so the caller must keep the stream alive until Broadcast returns. The channel, protocol, Include and Exclude filters are evaluated on each backup node as it dispatches the frame to its own connections. Use `aSize` together with `aStreaming` to stream very large payloads as multiple WebSocket fragments instead of one oversized frame.

**Example**

```pascal
oServer.Broadcast('Hello From Server');
```

```cpp
oServer->Broadcast("Hello From Server");
```

```pascal
oStream := TMemoryStream.Create;
try
  oStream.LoadFromFile('payload.bin');
  oServer.Broadcast(oStream);
finally
  oStream.Free;
end;
```

```cpp
TMemoryStream *oStream = new TMemoryStream();
try
{
  oStream->LoadFromFile("payload.bin");
  oServer->Broadcast(oStream);
}
__finally
{
  oStream->Free();
}
```

### WriteData

Sends a WebSocket message to a single client identified by its connection GUID, routing the frame through the backup server that owns the session.

```pascal
function WriteData(const aGuid, aMessage: string): Boolean;
function WriteData(const aGuid: String; aStream: TStream; aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone): Boolean;
```

```cpp
bool __fastcall WriteData(const UnicodeString aGuid, const UnicodeString aMessage);
bool __fastcall WriteData(const UnicodeString aGuid, TStream * aStream, int aSize = 0, const TwsStreaming aStreaming = stmNone);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aGuid` | `const string` | Identifier of the target connection as assigned by the backup server when the client handshake completed. |
| `aMessage` | `const string` | Text payload to deliver to that client as a WebSocket text frame. |
| `aStream` | `TStream` | Source stream whose contents are sent to the client as a WebSocket binary frame. The caller remains the owner of the stream. |
| `aSize` | `Integer` | Optional fragment size in bytes; when greater than zero the stream is split into multiple fragments of this size. Use 0 (the default) to send the whole stream as a single frame. |
| `aStreaming` | `const TwsStreaming` | Streaming mode for fragmented transmission (`stmNone`, `stmStart`, `stmContinue`, `stmFinish`). Defaults to `stmNone`, which sends a complete standalone message. |

**Returns:** `True` when a connection with the given GUID was located on a registered backup server and the frame was forwarded to its socket; `False` when no matching active connection exists anywhere in the cluster. (`Boolean`)

**Remarks**

This overload asks the load balancer to locate the backup server that owns the WebSocket connection whose GUID matches `aGuid` and forwards the text message to that single client. The GUID is the value exposed by `TsgcWSConnection.Guid`, typically captured in OnConnect and stored by the application. Only upgraded WebSocket sessions are eligible; GUIDs belonging to pure HTTP requests are rejected and `False` is returned. When QueueOptions.Text is set to a value other than `qmNone` the frame is queued and dispatched from the connection thread rather than the caller's thread (not supported when `IOHandlerOptions.IOHandlerType = iohIOCP`). Use Broadcast to reach every active client across the cluster in one call.

This overload targets a single WebSocket client with a binary payload read from the supplied stream, routing the bytes through the load balancer to the backup server that owns the session. The stream is consumed from its current position and the load balancer does not take ownership, so the caller must keep it alive until WriteData returns (or, when queuing, until the send is complete). When QueueOptions.Binary is set to a value other than `qmNone` the frame is queued and dispatched from the connection thread rather than the caller's thread (not supported when `IOHandlerOptions.IOHandlerType = iohIOCP`). Use `aSize` together with `aStreaming` when sending very large payloads that should be fragmented across multiple WebSocket frames.

**Example**

```pascal
oServer.WriteData('guid', 'My First sgcWebSockets Message!.');
```

```cpp
oServer->WriteData("guid", "My First sgcWebSockets Message!.");
```

```pascal
oStream := TMemoryStream.Create;
try
  oStream.LoadFromFile('payload.bin');
  oServer.WriteData('guid', oStream);
finally
  oStream.Free;
end;
```

```cpp
TMemoryStream *oStream = new TMemoryStream();
try
{
  oStream->LoadFromFile("payload.bin");
  oServer->WriteData("guid", oStream);
}
__finally
{
  oStream->Free();
}
```

### Ping

Sends a WebSocket ping frame to every client connected through the load balancer.

```pascal
procedure Ping(const aText: string = '');
```

```cpp
void __fastcall Ping(const UnicodeString aText = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `const string` | Optional payload to carry inside the ping frame; pass an empty string to send a ping with no payload. |

**Remarks**

Ping iterates the active connection list and sends a WebSocket ping frame to each client attached to the load balancer, returning once the frames are handed to the underlying sockets. The call is forwarded to every registered backup server so that pings reach clients hosted on remote nodes as well. It is a convenient way to keep idle connections alive or to probe liveness manually in addition to the automatic HeartBeat mechanism. When the HeartBeat timeout is configured, the server closes any connection that does not answer within the window; without a timeout the call is fire-and-forget and any pong replies are delivered asynchronously through the standard connection events. Exceptions raised while writing are routed to OnException.

**Example**

```pascal
oServer.Ping('keepalive');
```

```cpp
oServer->Ping("keepalive");
```

