# TsgcWebSocketHTTPServer

unit: sgcWebSocket
Edition: Professional

Add `sgcWebSocket` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Starts or stops the HTTP/WebSocket server, opening the listening sockets on the configured bindings. |
| `Port: Integer` | `Integer` | `__property int Port;` | TCP port on which the server accepts incoming HTTP and WebSocket connections. |
| `LoadBalancer: TsgcWSLoadBalancerServer_Options` | [TsgcWSLoadBalancerServer_Options](../types/TsgcWSLoadBalancerServer_Options.md) | `__property TsgcWSLoadBalancerServer_Options * LoadBalancer;` | Configures the built-in client used to register this server with a Load Balancer Server instance. |
| `Authentication: TsgcWSAuthenticationServer_Options` | [TsgcWSAuthenticationServer_Options](../types/TsgcWSAuthenticationServer_Options.md) | `__property TsgcWSAuthenticationServer_Options * Authentication;` | Enables and configures user/password authentication for incoming WebSocket and HTTP connections. |
| `AutoStartSession: Boolean` | `Boolean` | `__property bool AutoStartSession;` | Creates a new HTTP session automatically for every incoming request when session state is enabled. |
| `Bindings: TIdSocketHandles` | [TIdSocketHandles](../types/TIdSocketHandles.md) | `__property TIdSocketHandles * Bindings;` | Collection of IP/Port pairs the server listens on; use it to bind several endpoints simultaneously. |
| `HTTPCompression: TsgcHTTPCompression_Options` | [TsgcHTTPCompression_Options](../types/TsgcHTTPCompression_Options.md) | `__property TsgcHTTPCompression_Options * HTTPCompression;` | Compresses HTTP/1.1 responses with gzip or deflate when the client advertises support, for both DocumentRoot static files and dynamic OnCommandGet responses. |
| `DocumentRoot: String` | `String` | `__property UnicodeString DocumentRoot;` | Directory served by the built-in HTTP server for static files (HTML, JavaScript, CSS, images, etc.). |
| `HeartBeat: TsgcWSHeartBeat_Options` | [TsgcWSHeartBeat_Options](../types/TsgcWSHeartBeat_Options.md) | `__property TsgcWSHeartBeat_Options * HeartBeat;` | Sends periodic ping frames to keep idle client connections alive and detect dead peers. |
| `KeepAlive: Boolean` | `Boolean` | `__property bool KeepAlive;` | Keeps the HTTP connection open after a response has been sent so that subsequent requests can reuse it. |
| `MaxConnections: Integer` | `Integer` | `__property int MaxConnections;` | Maximum number of concurrent client connections accepted by the server. |
| `SessionState: Boolean` | `Boolean` | `__property bool SessionState;` | Enables cookie-based HTTP session tracking on top of the stateless HTTP protocol. |
| `SessionTimeOut: Integer` | `Integer` | `__property int SessionTimeOut;` | Idle timeout, in milliseconds, after which an HTTP session is considered expired and eligible for removal. |
| `SSL: Boolean` | `Boolean` | `__property bool SSL;` | Enables TLS/SSL on the server so that clients can connect using `wss://` or `https://`. |
| `SSLOptions: TsgcWSSSL_Options` | `TsgcWSSSL_Options` | `__property TsgcWSSSL_Options * SSLOptions;` | Holds certificate paths, TLS version selection and OpenSSL tuning for the TLS listener. |
| `ThreadPool: Boolean` | `Boolean` | `__property bool ThreadPool;` | Enables a thread pool that recycles worker threads instead of destroying them when connections close. |
| `ThreadPoolOptions: TsgcWSThreadPool_Options` | [TsgcWSThreadPool_Options](../types/TsgcWSThreadPool_Options.md) | `__property TsgcWSThreadPool_Options * ThreadPoolOptions;` | Configures the size and upper bound of the reusable thread pool used when ThreadPool is enabled. |
| `Extensions: TsgcWSExtensions` | [TsgcWSExtensions](../types/TsgcWSExtensions.md) | `__property TsgcWSExtensions * Extensions;` | Configures WebSocket protocol extensions such as per-message deflate compression. |
| `FallBack: TsgcWSFallBack_Options` | [TsgcWSFallBack_Options](../types/TsgcWSFallBack_Options.md) | `__property TsgcWSFallBack_Options * FallBack;` | Provides alternative transports for browsers that do not support native WebSockets. |
| `Options: TsgcWSOptionsServer` | [TsgcWSOptionsServer](../types/TsgcWSOptionsServer.md) | `__property TsgcWSOptionsServer * Options;` | Bundles miscellaneous server behaviour flags: fragment handling, timeouts, HTTP test pages and UTF-8 validation. |
| `QueueOptions: TsgcWSQueueServer_Options` | [TsgcWSQueueServer_Options](../types/TsgcWSQueueServer_Options.md) | `__property TsgcWSQueueServer_Options * QueueOptions;` | Serialises outbound messages through an internal per-connection queue to prevent contention between threads. |
| `SecurityOptions: TsgcWSSecurity_Options` | [TsgcWSSecurity_Options](../types/TsgcWSSecurity_Options.md) | `__property TsgcWSSecurity_Options * SecurityOptions;` | Defines handshake admission rules: allowed origins, RFC 6455 handshake validation, and HSTS response headers. |
| `Specifications: TsgcWSSpecifications` | [TsgcWSSpecifications](../types/TsgcWSSpecifications.md) | `__property TsgcWSSpecifications * Specifications;` | Enables or disables the WebSocket protocol specifications the server will accept. |
| `NotifyEvents: TwsNotifyEvent` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | `__property TwsNotifyEvent NotifyEvents;` | Controls how threaded WebSocket events are synchronized with the main VCL thread. |
| `LogFile: TsgcWSLogFile` | [TsgcWSLogFile](../types/TsgcWSLogFile.md) | `__property TsgcWSLogFile * LogFile;` | Writes every incoming and outgoing socket message to a log file for debugging and auditing. |
| `Throttle: TsgcWSThrottle` | [TsgcWSThrottle](../types/TsgcWSThrottle.md) | `__property TsgcWSThrottle * Throttle;` | Caps the bandwidth (bits per second) that the server reads from or writes to each connection. |
| `WatchDog: TsgcWSWatchDogServer_Options` | [TsgcWSWatchDogServer_Options](../types/TsgcWSWatchDogServer_Options.md) | `__property TsgcWSWatchDogServer_Options * WatchDog;` | Automatically restarts the server after an unexpected shutdown or listener failure. |
| `IOHandlerOptions: TsgcWSIOHandler_Options` | [TsgcWSIOHandler_Options](../types/TsgcWSIOHandler_Options.md) | `__property TsgcWSIOHandler_Options * IOHandlerOptions;` | Selects the I/O strategy used to service connections: thread-per-connection, IOCP or EPOLL. |
| `HTTP2Options: TsgcWSHTTP2Server_Options` | [TsgcWSHTTP2Server_Options](../types/TsgcWSHTTP2Server_Options.md) | `__property TsgcWSHTTP2Server_Options * HTTP2Options;` | Enables and tunes the HTTP/2 protocol handler used to serve HTTPS requests. |
| `HTTP3Options: TsgcWSHTTP3Server_Options` | [TsgcWSHTTP3Server_Options](../types/TsgcWSHTTP3Server_Options.md) | `__property TsgcWSHTTP3Server_Options * HTTP3Options;` | Enables the HTTP/3 (QUIC) listener that serves HTTP requests alongside HTTP/1.1 and HTTP/2, over UDP. |
| `HTTPUploadFiles: TsgcHTTPUploadFilesServer` | [TsgcHTTPUploadFilesServer](../types/TsgcHTTPUploadFilesServer.md) | `__property TsgcHTTPUploadFilesServer * HTTPUploadFiles;` | Controls how files uploaded through HTTP POST are buffered (memory or file stream) and saved to disk. |
| `Firewall: TsgcWSFirewall` | [TsgcWSFirewall](../types/TsgcWSFirewall.md) | `__property TsgcWSFirewall * Firewall;` | Assigns a firewall component that filters incoming connections by IP, region or custom rules. |
| `RateLimiter: TsgcWSRateLimiter` | [TsgcWSRateLimiter](../types/TsgcWSRateLimiter.md) | `__property TsgcWSRateLimiter * RateLimiter;` | Assigns a rate-limiter component that caps request and message rates per client or per IP. |
| `APIKeyManager: TsgcWSAPIKeyManager` | [TsgcWSAPIKeyManager](../types/TsgcWSAPIKeyManager.md) | `__property TsgcWSAPIKeyManager * APIKeyManager;` | Optional API-key manager component used to validate incoming API keys before accepting a connection. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string with the sgcWebSockets library version embedded in the binary. |
| `Groups: TsgcWSServerGroups` | [TsgcWSServerGroups](../types/TsgcWSServerGroups.md) | `__property TsgcWSServerGroups * Groups;` |  |
| `ClientLoadBalancer: IsgcWSLoadBalancerClient` | [IsgcWSLoadBalancerClient](../types/IsgcWSLoadBalancerClient.md) | `__property _di_IsgcWSLoadBalancerClient ClientLoadBalancer;` |  |
| `Charset: string` | `string` | `__property UnicodeString Charset;` |  |
| `MaxRequestBodySize: Int64` | `Int64` | `__property long long MaxRequestBodySize;` | Maximum size in bytes of an inbound HTTP request body; protects the server from memory-exhaustion attacks. |
| `ParseParams: Boolean` | `Boolean` | `__property bool ParseParams;` |  |
| `SessionClass: TsgcIdHTTPSessionClass` | [TsgcIdHTTPSessionClass](../types/TsgcIdHTTPSessionClass.md) | `__property TsgcIdHTTPSessionClass SessionClass;` | Class used by the server to create new HTTP sessions; set it to your own TIdHTTPSession descendant to store custom data in every session. |
| `SessionList: TIdHTTPCustomSessionList` | [TIdHTTPCustomSessionList](../types/TIdHTTPCustomSessionList.md) | `__property TIdHTTPCustomSessionList * SessionList;` | List holding the active HTTP sessions; read it to manage sessions by code, or assign your own list to control where sessions are stored. |
| `StrictRequestParsing: Boolean` | `Boolean` | `__property bool StrictRequestParsing;` | Rejects ambiguous HTTP requests used in request-smuggling attacks and applies stricter chunked-encoding validation. |
| `UseNagle: Boolean` | `Boolean` | `__property bool UseNagle;` |  |
| `MaxReadBufferSize: Int64` | `Int64` | `__property long long MaxReadBufferSize;` |  |
| `MaxMessageSize: Int64` | `Int64` | `__property long long MaxMessageSize;` | Maximum size in bytes of an inbound WebSocket message; protects the server from memory-exhaustion attacks. |
| `ReadEmptySource: Integer` | `Integer` | `__property int ReadEmptySource;` |  |
| `ReadStartSSL: Integer` | `Integer` | `__property int ReadStartSSL;` |  |
| `ActiveIOHandlerType: TwsIOHandler (read-only)` | [TwsIOHandler](../types/TwsIOHandler.md) | `__property TwsIOHandler ActiveIOHandlerType /* read-only */;` |  |
| `ConnectionsByGUID[const Guid: String]: TsgcWSConnectionServer (read-only)` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) | `__property TsgcWSConnectionServer * ConnectionsByGUID[const Guid: String] /* read-only */;` |  |
| `Connections[Index: Integer]: TsgcWSConnectionServer (read-only)` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) | `__property TsgcWSConnectionServer * Connections[Index: Integer] /* read-only */;` |  |
| `Count: Integer (read-only)` | `Integer` | `__property int Count /* read-only */;` |  |
| `Optimizations: TsgcWSOptimization_Options` | [TsgcWSOptimization_Options](../types/TsgcWSOptimization_Options.md) | `__property TsgcWSOptimization_Options * Optimizations;` |  |
| `TCPKeepAlive: TsgcTCPKeepAlive` | [TsgcTCPKeepAlive](../types/TsgcTCPKeepAlive.md) | `__property TsgcTCPKeepAlive * TCPKeepAlive;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnStartup: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnStartup;` | Fires after the server has started and is ready to accept connections. |
| `OnShutdown: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnShutdown;` | Fires after the server has stopped and no more connections are accepted. |
| `OnTCPConnect: TsgcWSOnTCPConnect` | [TsgcWSOnTCPConnect](../types/TsgcWSOnTCPConnect.md) | `__property TsgcWSOnTCPConnect OnTCPConnect;` | Fires after a client connects at TCP level and before the WebSocket handshake, so the connection can be accepted or rejected. |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` | Fires every time a WebSocket connection is established with a client. |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` | Fires every time a client sends a text message and it is received by the server. |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` | Fires every time a client sends a binary message and it is received by the server. |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` | Fires when a fragment of a message is received (only when Options.FragmentedMessages is frgAll or frgOnlyFragmented). |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` | Fires every time a WebSocket connection with a client is dropped. |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` | Fires whenever a WebSocket protocol error occurs, such as a mal-formed handshake. |
| `OnHandshake: TsgcWSHandshakeEvent` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) | `__property TsgcWSHandshakeEvent OnHandshake;` | Fires after the handshake is evaluated on the server side and before the response is sent. |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` | Fires whenever an unhandled exception is raised while processing a client connection. |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` | Fires when the outbound queue of a WebSocket connection has reached QueueOptions.MaxQueueSize, before the overflow policy is applied. |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` | Fires when the outbound queue of a WebSocket connection goes from holding messages to being empty. |
| `OnSSLGetHandler: TsgcWSOnSSLGetHandler` | [TsgcWSOnSSLGetHandler](../types/TsgcWSOnSSLGetHandler.md) | `__property TsgcWSOnSSLGetHandler OnSSLGetHandler;` | Fires before the SSL handler is created so a custom server-side handler instance can be supplied. |
| `OnSSLAfterCreateHandler: TsgcWSOnSSLAfterCreateHandler` | [TsgcWSOnSSLAfterCreateHandler](../types/TsgcWSOnSSLAfterCreateHandler.md) | `__property TsgcWSOnSSLAfterCreateHandler OnSSLAfterCreateHandler;` | Fires after the SSL handler has been created so its properties can be customized. |
| `OnSSLALPNSelect: TsgcWSOnSSLALPNSelect` | [TsgcWSOnSSLALPNSelect](../types/TsgcWSOnSSLALPNSelect.md) | `__property TsgcWSOnSSLALPNSelect OnSSLALPNSelect;` | Fires during an ALPN-enabled handshake so the application can pick which protocol to negotiate. |
| `OnSSLVerifyPeer: TsgcOnSSLVerifyPeer` | [TsgcOnSSLVerifyPeer](../types/TsgcOnSSLVerifyPeer.md) | `__property TsgcOnSSLVerifyPeer OnSSLVerifyPeer;` | Fires when VerifyCertificate is enabled and the client presents a certificate to be accepted or rejected. |
| `OnUnknownProtocol: TsgcWSUnknownProtocolEvent` | [TsgcWSUnknownProtocolEvent](../types/TsgcWSUnknownProtocolEvent.md) | `__property TsgcWSUnknownProtocolEvent OnUnknownProtocol;` | Fires when the first message does not match a known protocol so the connection can be accepted or rejected. |
| `OnBeforeHeartBeat: TsgcWSOnBeforeHeartBeatEvent` | [TsgcWSOnBeforeHeartBeatEvent](../types/TsgcWSOnBeforeHeartBeatEvent.md) | `__property TsgcWSOnBeforeHeartBeatEvent OnBeforeHeartBeat;` | Fires before each HeartBeat ping so the application can implement a custom keep-alive. |
| `OnBeforeForwardHTTP: TsgcWSOnBeforeForwardHTTP` | [TsgcWSOnBeforeForwardHTTP](../types/TsgcWSOnBeforeForwardHTTP.md) | `__property TsgcWSOnBeforeForwardHTTP OnBeforeForwardHTTP;` | Fires before an HTTP request is dispatched so it can be forwarded (reverse-proxied) to another HTTP server. |
| `OnAfterForwardHTTP: TsgcWSOnAfterForwardHTTP` | [TsgcWSOnAfterForwardHTTP](../types/TsgcWSOnAfterForwardHTTP.md) | `__property TsgcWSOnAfterForwardHTTP OnAfterForwardHTTP;` | Fires after an HTTP request has been forwarded so the application can inspect the result or an error returned by the upstream server. |
| `OnBeforeCommand: TsgcWSOnBeforeCommand` | [TsgcWSOnBeforeCommand](../types/TsgcWSOnBeforeCommand.md) | `__property TsgcWSOnBeforeCommand OnBeforeCommand;` | Fires before OnCommandGet or OnCommandOther so the request can be screened, authorized, or short-circuited with a 401 response. |
| `OnCommandGet: TIdHTTPCommandEvent` | [TIdHTTPCommandEvent](../types/TIdHTTPCommandEvent.md) | `__property TIdHTTPCommandEvent OnCommandGet;` | Fires when the HTTP server receives a GET, POST, or HEAD request so the application can build the response. |
| `OnCommandOther: TIdHTTPCommandEvent` | [TIdHTTPCommandEvent](../types/TIdHTTPCommandEvent.md) | `__property TIdHTTPCommandEvent OnCommandOther;` | Fires when the HTTP server receives a method other than GET, POST or HEAD (PUT, DELETE, OPTIONS, PATCH...). |
| `OnCreateSession: TIdHTTPCreateSession (read-only)` | [TIdHTTPCreateSession](../types/TIdHTTPCreateSession.md) | `__property TIdHTTPCreateSession OnCreateSession /* read-only */;` | Fires when the HTTP server needs to create a new session so the application can supply a custom TIdHTTPSession instance. |
| `OnInvalidSession: TIdHTTPInvalidSessionEvent` | [TIdHTTPInvalidSessionEvent](../types/TIdHTTPInvalidSessionEvent.md) | `__property TIdHTTPInvalidSessionEvent OnInvalidSession;` | Fires when an HTTP request presents an unknown or expired session ID so the application can decide how to react. |
| `OnSessionStart: TIdHTTPSessionStartEvent (read-only)` | [TIdHTTPSessionStartEvent](../types/TIdHTTPSessionStartEvent.md) | `__property TIdHTTPSessionStartEvent OnSessionStart /* read-only */;` | Fires when an HTTP session is started and added to the SessionList. |
| `OnSessionEnd: TIdHTTPSessionEndEvent (read-only)` | [TIdHTTPSessionEndEvent](../types/TIdHTTPSessionEndEvent.md) | `__property TIdHTTPSessionEndEvent OnSessionEnd /* read-only */;` | Fires when an HTTP session is closed, either explicitly or after SessionTimeout expires. |
| `OnLoadBalancerConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnLoadBalancerConnect;` | Fires when the server connects to the Load Balancer Server. |
| `OnLoadBalancerDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnLoadBalancerDisconnect;` | Fires when the server disconnects from the Load Balancer Server. |
| `OnLoadBalancerError: TsgcWSLoadBalancerErrorEvent` | [TsgcWSLoadBalancerErrorEvent](../types/TsgcWSLoadBalancerErrorEvent.md) | `__property TsgcWSLoadBalancerErrorEvent OnLoadBalancerError;` | Fires when an error occurs communicating with the Load Balancer Server. |
| `OnAuthentication: TsgcWSAuthenticationEvent` | [TsgcWSAuthenticationEvent](../types/TsgcWSAuthenticationEvent.md) | `__property TsgcWSAuthenticationEvent OnAuthentication;` | Fires when authentication is enabled so the application can check user and password and accept or reject the connection. |
| `OnUnknownAuthentication: TsgcWSUnknownAuthenticationEvent` | [TsgcWSUnknownAuthenticationEvent](../types/TsgcWSUnknownAuthenticationEvent.md) | `__property TsgcWSUnknownAuthenticationEvent OnUnknownAuthentication;` | Fires when authentication is enabled and the authentication method is not recognized by the server. |
| `OnNegotiateAuthentication: TsgcWSNegotiateAuthenticationEvent` | [TsgcWSNegotiateAuthenticationEvent](../types/TsgcWSNegotiateAuthenticationEvent.md) | `__property TsgcWSNegotiateAuthenticationEvent OnNegotiateAuthentication;` | Fires when a Kerberos or NTLM (Negotiate) exchange completes so the application can accept or reject the authenticated principal. |
| `OnHTTPUploadBeforeSaveFile: TsgcWSHTTPUploadBeforeSaveFileEvent` | [TsgcWSHTTPUploadBeforeSaveFileEvent](../types/TsgcWSHTTPUploadBeforeSaveFileEvent.md) | `__property TsgcWSHTTPUploadBeforeSaveFileEvent OnHTTPUploadBeforeSaveFile;` | Fires before a file extracted from a multipart/form-data upload is saved to disk so the name and path can be customized. |
| `OnHTTPUploadAfterSaveFile: TsgcWSHTTPUploadAfterSaveFileEvent` | [TsgcWSHTTPUploadAfterSaveFileEvent](../types/TsgcWSHTTPUploadAfterSaveFileEvent.md) | `__property TsgcWSHTTPUploadAfterSaveFileEvent OnHTTPUploadAfterSaveFile;` | Fires after a file extracted from a multipart/form-data upload has been saved to disk. |
| `OnHTTPUploadReadInput: TsgcWSHTTPUploadReadInputEvent` | [TsgcWSHTTPUploadReadInputEvent](../types/TsgcWSHTTPUploadReadInputEvent.md) | `__property TsgcWSHTTPUploadReadInputEvent OnHTTPUploadReadInput;` | Fires when the multipart/form-data decoder reads a non-file input field so its value can be captured. |
| `OnHTTPUploadBeforeCreatePostStream: TsgcWSHTTPBeforeCreatePostStream` | [TsgcWSHTTPBeforeCreatePostStream](../types/TsgcWSHTTPBeforeCreatePostStream.md) | `__property TsgcWSHTTPBeforeCreatePostStream OnHTTPUploadBeforeCreatePostStream;` | Fires after the request headers have been read and before the POST stream is created so the upload can be accepted or rejected. |
| `OnHTTP2BeforeAsyncRequest: TsgcWSOnBeforeHttp2AsyncRequest` | [TsgcWSOnBeforeHttp2AsyncRequest](../types/TsgcWSOnBeforeHttp2AsyncRequest.md) | `__property TsgcWSOnBeforeHttp2AsyncRequest OnHTTP2BeforeAsyncRequest;` | Fires before an HTTP/2 request is queued so the application can choose whether it runs in the pool of threads or in the connection thread. |
| `OnMaxConnectionsExceeded: TsgcWSOnMaxConnectionsExceeded` | [TsgcWSOnMaxConnectionsExceeded](../types/TsgcWSOnMaxConnectionsExceeded.md) | `__property TsgcWSOnMaxConnectionsExceeded OnMaxConnectionsExceeded;` |  |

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
| `PushPromiseAddPreLoadLinks` | Registers an HTTP/2 Server Push rule that preloads a set of related resources whenever a matching request path is served. |
| `PushPromiseRemovePreLoadLinks` | Removes the HTTP/2 Server Push rule previously registered for the given request path. |
| `ReloadCertificates` | Installs a renewed TLS certificate without stopping the server; new TLS handshakes use it and open connections keep the old one until they close. |
| `Start` | Starts the HTTP server from a secondary thread so the calling thread is not blocked while bindings are opened. |
| `Stop` | Stops the HTTP server from a secondary thread so the calling thread is not blocked while connections are closed. |
| `ReStart` | Stops and then restarts the server from a secondary thread, useful after changing bindings or ports at runtime. |
| `DisconnectAll` | Disconnects every active client connection while keeping the server listening for new connections. |
| `Broadcast` | Sends the same WebSocket message to all connected clients, optionally filtered by channel, protocol, or connection GUID list. |
| `WriteData` | Sends a WebSocket message to a single client identified by its connection GUID. |
| `Ping` | Sends a WebSocket ping frame to every connected WebSocket client. |

## Method details

### PushPromiseAddPreLoadLinks

Registers an HTTP/2 Server Push rule that preloads a set of related resources whenever a matching request path is served.

```pascal
procedure PushPromiseAddPreLoadLinks(const aPathMatch: String; const aLinks: TStrings);
```

```cpp
void __fastcall PushPromiseAddPreLoadLinks(const UnicodeString aPathMatch, TStrings * const aLinks);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPathMatch` | `const String` | Request path that triggers the push, for example `/index.html`. When a client requests this resource over HTTP/2 the server also pushes the links registered for it. |
| `aLinks` | `const TStrings` | List of resource paths (one per line) that will be pushed alongside the matched request, such as stylesheets, scripts or images referenced by the primary document. |

**Remarks**

PushPromiseAddPreLoadLinks appends a new entry to the internal HTTP/2 push-promise table. Whenever an HTTP/2 client requests the path given by `aPathMatch`, the server emits a PUSH_PROMISE frame for every link in `aLinks` before the main response so the client can populate its cache without issuing extra round-trips; see HTTP/2 Server Push for the full workflow. The link list is copied, so the caller is free to free the supplied `TStrings` after the call. Push promise is only honoured on HTTP/2 connections negotiated via ALPN; HTTP/1.1 clients receive the main response without the promised resources. Call PushPromiseRemovePreLoadLinks to drop the rule.

**Example**

```pascal
oServer := TsgcWebSocketHTTPServer.Create(nil);
oLinks := TStringList.Create;
try
  oLinks.Add('/styles.css');
  oServer.PushPromiseAddPreLoadLinks('/index.html', oLinks);
finally
  oLinks.Free;
end;
```

```cpp
TsgcWebSocketHTTPServer *oServer = new TsgcWebSocketHTTPServer(this);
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

Removes the HTTP/2 Server Push rule previously registered for the given request path.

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

PushPromiseRemovePreLoadLinks locates the entry stored for `aPathMatch` in the internal push-promise table and deletes it, so subsequent HTTP/2 requests for that path are served without any PUSH_PROMISE frames. The lookup is an exact match against the value originally supplied to PushPromiseAddPreLoadLinks; calls for paths that were never registered (or have already been removed) are silently ignored. See HTTP/2 Server Push for a full overview of the push-promise workflow.

**Example**

```pascal
oServer.PushPromiseRemovePreLoadLinks('/index.html');
```

```cpp
oServer->PushPromiseRemovePreLoadLinks("/index.html");
```

### ReloadCertificates

Installs a renewed TLS certificate without stopping the server; new TLS handshakes use it and open connections keep the old one until they close.

```pascal
procedure ReloadCertificates;
```

```cpp
void __fastcall ReloadCertificates();
```

**Remarks**

Call ReloadCertificates after a certificate renewal (for example an ACME or Let's Encrypt renewal) to install the new certificate without a restart. New TLS handshakes use the new certificate, and connections that are already open keep working with the old one until they close. Overwrite the certificate and key files in place, or assign new values to SSLOptions.CertFile, KeyFile, RootCertFile and Password, and then call ReloadCertificates. It can be called from any thread while the server is active. If the server is not active, or SSL is disabled, the call does nothing. The new certificate and private key are loaded and checked before anything changes (the key must match the certificate). If the check fails an exception is raised and the server keeps serving the previous certificate. Only the certificate is reloaded: the other SSLOptions (cipher list, TLS versions and so on) and the changes made in OnSSLAfterCreateHandler keep their running values, so changing those still needs a restart. The supported TLS back ends are OpenSSL (thread per connection, IOCP on Windows and EPOLL on Linux), SChannel and the sgc native TLS (thread and IOCP/EPOLL). A custom TLS provider plugged into the IOCP/EPOLL engines reloads through its DoCreateTLSContext. With stock Indy (not the sgc Indy fork) the classic OpenSSL handler cannot reload, and ReloadCertificates raises a "not supported" exception. With the native TLS, TLS session tickets issued before the reload are not resumed after it, so clients simply do a full handshake. See Secure Connections.

**Example**

```pascal
procedure TForm1.RenewCertificate;
begin
  try
    oServer.SSLOptions.CertFile := 'C:\certs\renewed\fullchain.pem';
    oServer.SSLOptions.KeyFile := 'C:\certs\renewed\privkey.pem';
    oServer.ReloadCertificates;
  except
    on E: Exception do
      ShowMessage('Certificate reload failed: ' + E.Message);
  end;
end;
```

```cpp
void __fastcall TForm1::RenewCertificate()
{
  try
  {
    oServer->SSLOptions->CertFile = "C:\\certs\\renewed\\fullchain.pem";
    oServer->SSLOptions->KeyFile = "C:\\certs\\renewed\\privkey.pem";
    oServer->ReloadCertificates();
  }
  catch (Exception &E)
  {
    ShowMessage("Certificate reload failed: " + E.Message);
  }
}
```

### Start

Starts the HTTP server from a secondary thread so the calling thread is not blocked while bindings are opened.

```pascal
procedure Start;
```

```cpp
void __fastcall Start();
```

**Remarks**

Start spawns an internal worker thread that sets Active := True, so the caller (typically the main UI thread) returns immediately instead of freezing while the server binds to its configured ports and initialises TLS/ALPN for HTTP/2. The server is not guaranteed to be listening when Start returns; subscribe to OnStartup to be notified once the server is accepting connections. Set Port, any Bindings, and the TLS / HTTP2 options before calling Start. Use the Active property directly if you prefer a synchronous start that runs on the calling thread.

**Example**

```pascal
oServer := TsgcWebSocketHTTPServer.Create(nil);
oServer.Port := 80;
oServer.Start();
```

```cpp
oServer = new TsgcWebSocketHTTPServer(this);
oServer->Port = 80;
oServer->Start();
```

### Stop

Stops the HTTP server from a secondary thread so the calling thread is not blocked while connections are closed.

```pascal
procedure Stop;
```

```cpp
void __fastcall Stop();
```

**Remarks**

Stop spawns an internal worker thread that sets Active := False, so the caller returns immediately instead of blocking while every active connection is torn down. The server closes its listening sockets and calls DisconnectAll internally to drop both WebSocket and HTTP keep-alive connections. Subscribe to OnShutdown to be notified once the server has fully stopped and no further connections are accepted. Use the Active property directly if you prefer a synchronous shutdown that runs on the calling thread.

**Example**

```pascal
oServer.Stop();
```

```cpp
oServer->Stop();
```

### ReStart

Stops and then restarts the server from a secondary thread, useful after changing bindings or ports at runtime.

```pascal
procedure ReStart;
```

```cpp
void __fastcall ReStart();
```

**Remarks**

ReStart chains a Stop followed by a Start inside an internal worker thread, so the caller is not blocked while connections are closed and bindings reopened. It is the recommended way to apply configuration changes that require the server to re-bind its HTTP, HTTPS or HTTP/2 sockets at runtime. The OnShutdown event fires once the old listener stops, and OnStartup fires again once the new listener is accepting connections. When changing Port or Bindings, call `Bindings.Clear` after stopping so the old bindings are not reused.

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

Disconnects every active client connection while keeping the server listening for new connections.

```pascal
procedure DisconnectAll;
```

```cpp
void __fastcall DisconnectAll();
```

**Remarks**

DisconnectAll walks the internal connection list under a lock and calls `DisconnectPeer` on each active client, dropping the sockets at the TCP level without sending a WebSocket Close frame. Both upgraded WebSocket sessions and plain HTTP/HTTP2 keep-alive connections are closed. The server keeps listening for new incoming connections; this method does not stop or unbind the server. OnDisconnect fires once for each WebSocket client that is closed. The method is invoked automatically when the server stops, but you can call it at any time to forcibly clear the session table (for example after a configuration change or when draining a pool for restart).

**Example**

```pascal
oServer.DisconnectAll;
```

```cpp
oServer->DisconnectAll();
```

### Broadcast

Sends the same WebSocket message to all connected clients, optionally filtered by channel, protocol, or connection GUID list.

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

This overload sends a text frame to every active WebSocket connection hosted by the HTTP server that matches the supplied filters. Filters are combined with AND semantics: a connection receives the message only when it satisfies every non-empty filter, and is never reached when its GUID appears in `Exclude`. Pure HTTP/HTTP2 requests are ignored because Broadcast only targets clients that completed the WebSocket handshake. When LoadBalancer is enabled the call is forwarded across the cluster so remote nodes also deliver the message to their local clients. The call runs on the caller's thread and returns once the frames are handed to each socket; per-connection write errors are reported through OnException without aborting the broadcast.

This overload broadcasts the stream contents as a binary frame to every WebSocket connection hosted by the HTTP server that passes the channel, protocol, Include and Exclude filters. The stream is read from its current position; the server does not take ownership, so the caller must keep the stream alive until Broadcast returns. When LoadBalancer is enabled the binary payload is forwarded to other nodes so they can re-deliver it to their local clients. Use `aSize` together with `aStreaming` to stream very large payloads as multiple WebSocket fragments instead of one oversized frame.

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

Sends a WebSocket message to a single client identified by its connection GUID.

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
| `aGuid` | `const string` | Identifier of the target connection as assigned by the server when the client handshake completed. |
| `aMessage` | `const string` | Text payload to deliver to that client as a WebSocket text frame. |
| `aStream` | `TStream` | Source stream whose contents are sent to the client as a WebSocket binary frame. The caller remains the owner of the stream. |
| `aSize` | `Integer` | Optional fragment size in bytes; when greater than zero the stream is split into multiple fragments of this size. Use 0 (the default) to send the whole stream as a single frame. |
| `aStreaming` | `const TwsStreaming` | Streaming mode for fragmented transmission (`stmNone`, `stmStart`, `stmContinue`, `stmFinish`). Defaults to `stmNone`, which sends a complete standalone message. |

**Returns:** `True` when a connection with the given GUID was located and the frame was handed to its socket; `False` when no matching active connection exists. (`Boolean`)

**Remarks**

This overload looks up the WebSocket connection whose GUID matches `aGuid` and sends the text message to that single client. The GUID is the value exposed by `TsgcWSConnection.Guid`, typically captured in OnConnect and stored by the application. Only upgraded WebSocket sessions are eligible; GUIDs belonging to pure HTTP requests are rejected and `False` is returned. When QueueOptions.Text is set to a value other than `qmNone` the frame is queued and dispatched from the connection thread rather than the caller's thread (not supported when `IOHandlerOptions.IOHandlerType = iohIOCP`). Use Broadcast to reach every active client in one call.

This overload targets a single WebSocket client with a binary payload read from the supplied stream. The stream is consumed from its current position and the server does not take ownership, so the caller must keep it alive until WriteData returns (or, when queuing, until the send is complete). When QueueOptions.Binary is set to a value other than `qmNone` the frame is queued and dispatched from the connection thread rather than the caller's thread (not supported when `IOHandlerOptions.IOHandlerType = iohIOCP`). Use `aSize` together with `aStreaming` when sending very large payloads that should be fragmented across multiple WebSocket frames.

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

Sends a WebSocket ping frame to every connected WebSocket client.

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

Ping iterates the active connection list and sends a WebSocket ping frame to each upgraded client, returning once the frames are handed to the underlying sockets. Plain HTTP/HTTP2 connections are skipped because the WebSocket ping opcode only applies after a successful handshake. It is a convenient way to keep idle connections alive or to probe liveness manually in addition to the automatic HeartBeat mechanism. When the HeartBeat timeout is configured, the server closes any connection that does not answer within the window; without a timeout the call is fire-and-forget and any pong replies are delivered asynchronously through the standard connection events. Exceptions raised while writing are routed to OnException.

**Example**

```pascal
oServer.Ping('keepalive');
```

```cpp
oServer->Ping("keepalive");
```

