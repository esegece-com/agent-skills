# TsgcHTTPServer

unit: sgcHTTP_Server
Edition: Standard

Add `sgcHTTP_Server` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Starts or stops the HTTP server, opening the listening sockets on the configured bindings. |
| `Port: Integer` | `Integer` | `__property int Port;` | TCP port on which the server accepts incoming HTTP connections. |
| `Authentication: TsgcWSAuthenticationServer_Options` | [TsgcWSAuthenticationServer_Options](../types/TsgcWSAuthenticationServer_Options.md) | `__property TsgcWSAuthenticationServer_Options * Authentication;` | Enables and configures user/password authentication for incoming HTTP connections. |
| `AutoStartSession: Boolean` | `Boolean` | `__property bool AutoStartSession;` | Creates a new HTTP session automatically for every incoming request when session state is enabled. |
| `Bindings: TIdSocketHandles` | [TIdSocketHandles](../types/TIdSocketHandles.md) | `__property TIdSocketHandles * Bindings;` | Collection of IP/Port pairs the server listens on; use it to bind several endpoints simultaneously. |
| `Charset: string` | `string` | `__property UnicodeString Charset;` | Charset applied to the Content-Type header of responses served automatically from DocumentRoot. |
| `DocumentRoot: String` | `String` | `__property UnicodeString DocumentRoot;` | Directory served by the HTTP server for static files (HTML, JavaScript, CSS, images, etc.). |
| `HTTPCompression: TsgcHTTPCompression_Options` | [TsgcHTTPCompression_Options](../types/TsgcHTTPCompression_Options.md) | `__property TsgcHTTPCompression_Options * HTTPCompression;` | Compresses HTTP/1.1 responses with gzip or deflate when the client advertises support, for both DocumentRoot static files and dynamic OnCommandGet responses. |
| `KeepAlive: Boolean` | `Boolean` | `__property bool KeepAlive;` | Keeps the HTTP connection open after a response has been sent so that subsequent requests can reuse it. |
| `MaxConnections: Integer` | `Integer` | `__property int MaxConnections;` | Maximum number of concurrent client connections accepted by the server. |
| `MaxRequestBodySize: Int64` | `Int64` | `__property long long MaxRequestBodySize;` | Maximum size in bytes of an inbound HTTP request body; protects the server from memory-exhaustion attacks. |
| `ParseParams: Boolean` | `Boolean` | `__property bool ParseParams;` | Parses the query string and form-urlencoded body of every request into ARequestInfo.Params. |
| `SessionState: Boolean` | `Boolean` | `__property bool SessionState;` | Enables cookie-based HTTP session tracking on top of the stateless HTTP protocol. |
| `SessionTimeOut: Integer` | `Integer` | `__property int SessionTimeOut;` | Idle timeout, in milliseconds, after which an HTTP session is considered expired and eligible for removal. |
| `StrictRequestParsing: Boolean` | `Boolean` | `__property bool StrictRequestParsing;` | Rejects ambiguous HTTP requests used in request-smuggling attacks and applies stricter chunked-encoding validation. |
| `SSL: Boolean` | `Boolean` | `__property bool SSL;` | Enables TLS/SSL on the server so that clients can connect using `https://`. |
| `SSLOptions: TsgcWSSSL_Options` | `TsgcWSSSL_Options` | `__property TsgcWSSSL_Options * SSLOptions;` | Holds certificate paths, TLS version selection and OpenSSL tuning for the TLS listener. |
| `ThreadPool: Boolean` | `Boolean` | `__property bool ThreadPool;` | Enables a thread pool that recycles worker threads instead of destroying them when connections close. |
| `ThreadPoolOptions: TsgcWSThreadPool_Options` | [TsgcWSThreadPool_Options](../types/TsgcWSThreadPool_Options.md) | `__property TsgcWSThreadPool_Options * ThreadPoolOptions;` | Configures the size and upper bound of the reusable thread pool used when ThreadPool is enabled. |
| `FallBack: TsgcWSFallBack_Options` | [TsgcWSFallBack_Options](../types/TsgcWSFallBack_Options.md) | `__property TsgcWSFallBack_Options * FallBack;` | Inherited from the shared server engine; has no effect on this component because it never performs a WebSocket upgrade (see Remarks). |
| `Options: TsgcWSOptionsServer` | [TsgcWSOptionsServer](../types/TsgcWSOptionsServer.md) | `__property TsgcWSOptionsServer * Options;` | Bundles miscellaneous server behaviour flags: timeouts, built-in test pages and the HTTP Server header. |
| `SecurityOptions: TsgcWSSecurity_Options` | [TsgcWSSecurity_Options](../types/TsgcWSSecurity_Options.md) | `__property TsgcWSSecurity_Options * SecurityOptions;` | Handshake admission rules inherited from the shared server engine; the handshake checks only apply to the WebSocket upgrade path and never trigger on this component, but HSTS_Options does apply here (see Remarks). |
| `NotifyEvents: TwsNotifyEvent` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | `__property TwsNotifyEvent NotifyEvents;` | Controls how threaded server events are synchronized with the main VCL thread. |
| `LogFile: TsgcWSLogFile` | [TsgcWSLogFile](../types/TsgcWSLogFile.md) | `__property TsgcWSLogFile * LogFile;` | Writes every incoming and outgoing HTTP request and response to a log file for debugging and auditing. |
| `Throttle: TsgcWSThrottle` | [TsgcWSThrottle](../types/TsgcWSThrottle.md) | `__property TsgcWSThrottle * Throttle;` | Caps the bandwidth (bits per second) that the server reads from or writes to each connection. |
| `WatchDog: TsgcWSWatchDogServer_Options` | [TsgcWSWatchDogServer_Options](../types/TsgcWSWatchDogServer_Options.md) | `__property TsgcWSWatchDogServer_Options * WatchDog;` | Automatically restarts the server after an unexpected shutdown or listener failure. |
| `IOHandlerOptions: TsgcWSIOHandler_Options` | [TsgcWSIOHandler_Options](../types/TsgcWSIOHandler_Options.md) | `__property TsgcWSIOHandler_Options * IOHandlerOptions;` | Selects the I/O strategy used to service connections: thread-per-connection, IOCP or EPOLL. |
| `HTTP2Options: TsgcWSHTTP2Server_Options` | [TsgcWSHTTP2Server_Options](../types/TsgcWSHTTP2Server_Options.md) | `__property TsgcWSHTTP2Server_Options * HTTP2Options;` | Enables and tunes the HTTP/2 protocol handler used to serve HTTPS requests. |
| `HTTP3Options: TsgcWSHTTP3Server_Options` | [TsgcWSHTTP3Server_Options](../types/TsgcWSHTTP3Server_Options.md) | `__property TsgcWSHTTP3Server_Options * HTTP3Options;` | Enables the HTTP/3 (QUIC) listener that serves HTTP requests alongside HTTP/1.1 and HTTP/2, over UDP. |
| `HTTPUploadFiles: TsgcHTTPUploadFilesServer` | [TsgcHTTPUploadFilesServer](../types/TsgcHTTPUploadFilesServer.md) | `__property TsgcHTTPUploadFilesServer * HTTPUploadFiles;` | Controls how files uploaded through HTTP POST are buffered (memory or file stream) and saved to disk. |
| `Firewall: TsgcWSFirewall` | [TsgcWSFirewall](../types/TsgcWSFirewall.md) | `__property TsgcWSFirewall * Firewall;` | Assigns a firewall component that filters incoming connections by IP, region or custom rules. |
| `RateLimiter: TsgcWSRateLimiter` | [TsgcWSRateLimiter](../types/TsgcWSRateLimiter.md) | `__property TsgcWSRateLimiter * RateLimiter;` | Assigns a rate-limiter component that caps request rates per client or per IP. |
| `APIKeyManager: TsgcWSAPIKeyManager` | [TsgcWSAPIKeyManager](../types/TsgcWSAPIKeyManager.md) | `__property TsgcWSAPIKeyManager * APIKeyManager;` | Optional API-key manager component used to validate incoming API keys before accepting a connection. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string with the sgcWebSockets library version embedded in the binary. |
| `SessionClass: TsgcIdHTTPSessionClass` | [TsgcIdHTTPSessionClass](../types/TsgcIdHTTPSessionClass.md) | `__property TsgcIdHTTPSessionClass SessionClass;` | Class used by the server to create new HTTP sessions; set it to your own TIdHTTPSession descendant to store custom data in every session. |
| `SessionList: TIdHTTPCustomSessionList` | [TIdHTTPCustomSessionList](../types/TIdHTTPCustomSessionList.md) | `__property TIdHTTPCustomSessionList * SessionList;` | List holding the active HTTP sessions; read it to manage sessions by code, or assign your own list to control where sessions are stored. |
| `QueueOptions: TsgcWSQueueServer_Options` | [TsgcWSQueueServer_Options](../types/TsgcWSQueueServer_Options.md) | `__property TsgcWSQueueServer_Options * QueueOptions;` |  |
| `UseNagle: Boolean` | `Boolean` | `__property bool UseNagle;` |  |
| `MaxReadBufferSize: Int64` | `Int64` | `__property long long MaxReadBufferSize;` |  |
| `MaxMessageSize: Int64` | `Int64` | `__property long long MaxMessageSize;` |  |
| `ReadEmptySource: Integer` | `Integer` | `__property int ReadEmptySource;` |  |
| `ReadStartSSL: Integer` | `Integer` | `__property int ReadStartSSL;` |  |
| `ActiveIOHandlerType: TwsIOHandler (read-only)` | [TwsIOHandler](../types/TwsIOHandler.md) | `__property TwsIOHandler ActiveIOHandlerType /* read-only */;` |  |
| `ConnectionsByGUID[const Guid: String]: TsgcWSConnectionServer (read-only)` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) | `__property TsgcWSConnectionServer * ConnectionsByGUID[const Guid: String] /* read-only */;` |  |
| `Connections[Index: Integer]: TsgcWSConnectionServer (read-only)` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) | `__property TsgcWSConnectionServer * Connections[Index: Integer] /* read-only */;` |  |
| `Count: Integer (read-only)` | `Integer` | `__property int Count /* read-only */;` |  |
| `Optimizations: TsgcWSOptimization_Options` | [TsgcWSOptimization_Options](../types/TsgcWSOptimization_Options.md) | `__property TsgcWSOptimization_Options * Optimizations;` |  |
| `Specifications: TsgcWSSpecifications` | [TsgcWSSpecifications](../types/TsgcWSSpecifications.md) | `__property TsgcWSSpecifications * Specifications;` |  |
| `HeartBeat: TsgcWSHeartBeat_Options` | [TsgcWSHeartBeat_Options](../types/TsgcWSHeartBeat_Options.md) | `__property TsgcWSHeartBeat_Options * HeartBeat;` |  |
| `TCPKeepAlive: TsgcTCPKeepAlive` | [TsgcTCPKeepAlive](../types/TsgcTCPKeepAlive.md) | `__property TsgcTCPKeepAlive * TCPKeepAlive;` |  |
| `Extensions: TsgcWSExtensions` | [TsgcWSExtensions](../types/TsgcWSExtensions.md) | `__property TsgcWSExtensions * Extensions;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnStartup: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnStartup;` | Fires after the server has started and is ready to accept connections. |
| `OnShutdown: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnShutdown;` | Fires after the server has stopped and no more connections are accepted. |
| `OnTCPConnect: TsgcWSOnTCPConnect` | [TsgcWSOnTCPConnect](../types/TsgcWSOnTCPConnect.md) | `__property TsgcWSOnTCPConnect OnTCPConnect;` | Fires after a client connects at TCP level and before the HTTP request is parsed, so the connection can be accepted or rejected. |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` | Fires every time a client connection is established. |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` | Fires every time a client connection is dropped. |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` | Fires whenever a protocol-level error occurs while processing a client connection, such as a mal-formed HTTP request. |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` | Fires whenever an unhandled exception is raised while processing a client connection. |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` | Fires when the outbound queue of a client connection has reached its configured limit, before the overflow policy is applied. Inherited from the shared server engine; see Remarks. |
| `OnSSLGetHandler: TsgcWSOnSSLGetHandler` | [TsgcWSOnSSLGetHandler](../types/TsgcWSOnSSLGetHandler.md) | `__property TsgcWSOnSSLGetHandler OnSSLGetHandler;` | Fires before the SSL handler is created so a custom server-side handler instance can be supplied. |
| `OnSSLAfterCreateHandler: TsgcWSOnSSLAfterCreateHandler` | [TsgcWSOnSSLAfterCreateHandler](../types/TsgcWSOnSSLAfterCreateHandler.md) | `__property TsgcWSOnSSLAfterCreateHandler OnSSLAfterCreateHandler;` | Fires after the SSL handler has been created so its properties can be customized. |
| `OnSSLALPNSelect: TsgcWSOnSSLALPNSelect` | [TsgcWSOnSSLALPNSelect](../types/TsgcWSOnSSLALPNSelect.md) | `__property TsgcWSOnSSLALPNSelect OnSSLALPNSelect;` | Fires during an ALPN-enabled handshake so the application can pick which protocol to negotiate. |
| `OnSSLVerifyPeer: TsgcOnSSLVerifyPeer` | [TsgcOnSSLVerifyPeer](../types/TsgcOnSSLVerifyPeer.md) | `__property TsgcOnSSLVerifyPeer OnSSLVerifyPeer;` | Fires when VerifyCertificate is enabled and the client presents a certificate to be accepted or rejected. |
| `OnUnknownProtocol: TsgcWSUnknownProtocolEvent` | [TsgcWSUnknownProtocolEvent](../types/TsgcWSUnknownProtocolEvent.md) | `__property TsgcWSUnknownProtocolEvent OnUnknownProtocol;` | Fires when the first bytes received do not look like a valid HTTP request so the connection can be accepted or rejected. |
| `OnBeforeForwardHTTP: TsgcWSOnBeforeForwardHTTP` | [TsgcWSOnBeforeForwardHTTP](../types/TsgcWSOnBeforeForwardHTTP.md) | `__property TsgcWSOnBeforeForwardHTTP OnBeforeForwardHTTP;` | Fires before an HTTP request is dispatched so it can be forwarded (reverse-proxied) to another HTTP server. |
| `OnAfterForwardHTTP: TsgcWSOnAfterForwardHTTP` | [TsgcWSOnAfterForwardHTTP](../types/TsgcWSOnAfterForwardHTTP.md) | `__property TsgcWSOnAfterForwardHTTP OnAfterForwardHTTP;` | Fires after an HTTP request has been forwarded so the application can inspect the result or an error returned by the upstream server. |
| `OnBeforeCommand: TsgcWSOnBeforeCommand` | [TsgcWSOnBeforeCommand](../types/TsgcWSOnBeforeCommand.md) | `__property TsgcWSOnBeforeCommand OnBeforeCommand;` | Fires before OnCommandGet or OnCommandOther so the request can be screened, authorized, or short-circuited with a 401 response. |
| `OnCommandGet: TIdHTTPCommandEvent` | [TIdHTTPCommandEvent](../types/TIdHTTPCommandEvent.md) | `__property TIdHTTPCommandEvent OnCommandGet;` | Fires when the HTTP server receives a GET, POST, or HEAD request so the application can build the response. |
| `OnCommandOther: TIdHTTPCommandEvent` | [TIdHTTPCommandEvent](../types/TIdHTTPCommandEvent.md) | `__property TIdHTTPCommandEvent OnCommandOther;` | Fires when the HTTP server receives a method other than GET, POST or HEAD (PUT, DELETE, OPTIONS, PATCH...). |
| `OnCreateSession: TIdHTTPCreateSession (read-only)` | [TIdHTTPCreateSession](../types/TIdHTTPCreateSession.md) | `__property TIdHTTPCreateSession OnCreateSession /* read-only */;` | Fires when the HTTP server needs to create a new session so the application can supply a custom TIdHTTPSession instance. |
| `OnInvalidSession: TIdHTTPInvalidSessionEvent` | [TIdHTTPInvalidSessionEvent](../types/TIdHTTPInvalidSessionEvent.md) | `__property TIdHTTPInvalidSessionEvent OnInvalidSession;` | Fires when an HTTP request presents an unknown or expired session ID so the application can decide how to react. |
| `OnSessionStart: TIdHTTPSessionStartEvent (read-only)` | [TIdHTTPSessionStartEvent](../types/TIdHTTPSessionStartEvent.md) | `__property TIdHTTPSessionStartEvent OnSessionStart /* read-only */;` | Fires when an HTTP session is started and added to the SessionList. |
| `OnSessionEnd: TIdHTTPSessionEndEvent (read-only)` | [TIdHTTPSessionEndEvent](../types/TIdHTTPSessionEndEvent.md) | `__property TIdHTTPSessionEndEvent OnSessionEnd /* read-only */;` | Fires when an HTTP session is closed, either explicitly or after SessionTimeout expires. |
| `OnAuthentication: TsgcWSAuthenticationEvent` | [TsgcWSAuthenticationEvent](../types/TsgcWSAuthenticationEvent.md) | `__property TsgcWSAuthenticationEvent OnAuthentication;` | Fires when authentication is enabled so the application can check user and password and accept or reject the connection. |
| `OnUnknownAuthentication: TsgcWSUnknownAuthenticationEvent` | [TsgcWSUnknownAuthenticationEvent](../types/TsgcWSUnknownAuthenticationEvent.md) | `__property TsgcWSUnknownAuthenticationEvent OnUnknownAuthentication;` | Fires when authentication is enabled and the authentication method is not recognized by the server. |
| `OnNegotiateAuthentication: TsgcWSNegotiateAuthenticationEvent` | [TsgcWSNegotiateAuthenticationEvent](../types/TsgcWSNegotiateAuthenticationEvent.md) | `__property TsgcWSNegotiateAuthenticationEvent OnNegotiateAuthentication;` |  |
| `OnHTTPUploadBeforeSaveFile: TsgcWSHTTPUploadBeforeSaveFileEvent` | [TsgcWSHTTPUploadBeforeSaveFileEvent](../types/TsgcWSHTTPUploadBeforeSaveFileEvent.md) | `__property TsgcWSHTTPUploadBeforeSaveFileEvent OnHTTPUploadBeforeSaveFile;` | Fires before a file extracted from a multipart/form-data upload is saved to disk so the name and path can be customized. |
| `OnHTTPUploadAfterSaveFile: TsgcWSHTTPUploadAfterSaveFileEvent` | [TsgcWSHTTPUploadAfterSaveFileEvent](../types/TsgcWSHTTPUploadAfterSaveFileEvent.md) | `__property TsgcWSHTTPUploadAfterSaveFileEvent OnHTTPUploadAfterSaveFile;` | Fires after a file extracted from a multipart/form-data upload has been saved to disk. |
| `OnHTTPUploadReadInput: TsgcWSHTTPUploadReadInputEvent` | [TsgcWSHTTPUploadReadInputEvent](../types/TsgcWSHTTPUploadReadInputEvent.md) | `__property TsgcWSHTTPUploadReadInputEvent OnHTTPUploadReadInput;` | Fires when the multipart/form-data decoder reads a non-file input field so its value can be captured. |
| `OnHTTPUploadBeforeCreatePostStream: TsgcWSHTTPBeforeCreatePostStream` | [TsgcWSHTTPBeforeCreatePostStream](../types/TsgcWSHTTPBeforeCreatePostStream.md) | `__property TsgcWSHTTPBeforeCreatePostStream OnHTTPUploadBeforeCreatePostStream;` | Fires after the request headers have been read and before the POST stream is created so the upload can be accepted or rejected. |
| `OnHTTP2BeforeAsyncRequest: TsgcWSOnBeforeHttp2AsyncRequest` | [TsgcWSOnBeforeHttp2AsyncRequest](../types/TsgcWSOnBeforeHttp2AsyncRequest.md) | `__property TsgcWSOnBeforeHttp2AsyncRequest OnHTTP2BeforeAsyncRequest;` | Fires before an HTTP/2 request is queued so the application can choose whether it runs in the pool of threads or in the connection thread. |
| `OnMaxConnectionsExceeded: TsgcWSOnMaxConnectionsExceeded` | [TsgcWSOnMaxConnectionsExceeded](../types/TsgcWSOnMaxConnectionsExceeded.md) | `__property TsgcWSOnMaxConnectionsExceeded OnMaxConnectionsExceeded;` |  |
| `OnBeforeHeartBeat: TsgcWSOnBeforeHeartBeatEvent` | [TsgcWSOnBeforeHeartBeatEvent](../types/TsgcWSOnBeforeHeartBeatEvent.md) | `__property TsgcWSOnBeforeHeartBeatEvent OnBeforeHeartBeat;` |  |
| `OnHandshake: TsgcWSHandshakeEvent` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) | `__property TsgcWSHandshakeEvent OnHandshake;` |  |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` |  |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` |  |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` |  |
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
| `PushPromiseAddPreLoadLinks` | Registers an HTTP/2 Server Push rule that preloads a set of related resources whenever a matching request path is served. |
| `PushPromiseRemovePreLoadLinks` | Removes the HTTP/2 Server Push rule previously registered for the given request path. |
| `Start` | Starts the HTTP server from a secondary thread so the calling thread is not blocked while bindings are opened. |
| `Stop` | Stops the HTTP server from a secondary thread so the calling thread is not blocked while connections are closed. |
| `ReStart` | Stops and then restarts the server from a secondary thread, useful after changing bindings or ports at runtime. |
| `DisconnectAll` | Disconnects every active client connection while keeping the server listening for new connections. |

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
oServer := TsgcHTTPServer.Create(nil);
oLinks := TStringList.Create;
try
  oLinks.Add('/styles.css');
  oServer.PushPromiseAddPreLoadLinks('/index.html', oLinks);
finally
  oLinks.Free;
end;
```

```cpp
TsgcHTTPServer *oServer = new TsgcHTTPServer(this);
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
oServer := TsgcHTTPServer.Create(nil);
oServer.Port := 80;
oServer.Start();
```

```cpp
oServer = new TsgcHTTPServer(this);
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

Stop spawns an internal worker thread that sets Active := False, so the caller returns immediately instead of blocking while every active connection is torn down. The server closes its listening sockets and calls DisconnectAll internally to drop every open HTTP connection, including keep-alive ones. Subscribe to OnShutdown to be notified once the server has fully stopped and no further connections are accepted. Use the Active property directly if you prefer a synchronous shutdown that runs on the calling thread.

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

DisconnectAll walks the internal connection list under a lock and calls `DisconnectPeer` on each active client, dropping the sockets at the TCP level. Both short-lived and HTTP/HTTP2 keep-alive connections are closed. The server keeps listening for new incoming connections; this method does not stop or unbind the server. OnDisconnect fires once for each client that is closed. The method is invoked automatically when the server stops, but you can call it at any time to forcibly clear the session table (for example after a configuration change or when draining a pool for restart).

**Example**

```pascal
oServer.DisconnectAll;
```

```cpp
oServer->DisconnectAll();
```

