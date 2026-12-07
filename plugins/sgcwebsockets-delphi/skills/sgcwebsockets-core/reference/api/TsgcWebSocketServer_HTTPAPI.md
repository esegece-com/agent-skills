# TsgcWebSocketServer_HTTPAPI

unit: sgcWebSocket
Edition: Enterprise

Add `sgcWebSocket` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Starts or stops the HTTP.sys listener, registering the configured URL with the Windows kernel driver. |
| `Host: string` | `string` | `__property UnicodeString Host;` | Hostname or IP address used to build the URL registered with the http.sys driver. |
| `Port: Integer` | `Integer` | `__property int Port;` | TCP port that, combined with `Host`, forms the URL the http.sys driver reserves for the server. |
| `Authentication: TsgcWSAuthenticationServer_Options` | [TsgcWSAuthenticationServer_Options](../types/TsgcWSAuthenticationServer_Options.md) | `__property TsgcWSAuthenticationServer_Options * Authentication;` | Enables and configures user/password authentication for incoming WebSocket and HTTP requests. |
| `HeartBeat: TsgcWSHeartBeat_Options` | [TsgcWSHeartBeat_Options](../types/TsgcWSHeartBeat_Options.md) | `__property TsgcWSHeartBeat_Options * HeartBeat;` | Sends periodic ping frames to keep idle WebSocket connections alive and detect dead peers. |
| `Extensions: TsgcWSExtensions` | [TsgcWSExtensions](../types/TsgcWSExtensions.md) | `__property TsgcWSExtensions * Extensions;` | Configures WebSocket protocol extensions such as per-message deflate compression. |
| `Options: TsgcWSOptionsServer` | [TsgcWSOptionsServer](../types/TsgcWSOptionsServer.md) | `__property TsgcWSOptionsServer * Options;` | Bundles miscellaneous server behaviour flags: fragment handling, write timeouts, HTTP test pages and UTF-8 validation. |
| `QueueOptions: TsgcWSQueueServer_Options` | [TsgcWSQueueServer_Options](../types/TsgcWSQueueServer_Options.md) | `__property TsgcWSQueueServer_Options * QueueOptions;` | Serialises outbound messages through an internal per-connection queue to prevent contention between threads. |
| `SecurityOptions: TsgcWSSecurity_Options` | [TsgcWSSecurity_Options](../types/TsgcWSSecurity_Options.md) | `__property TsgcWSSecurity_Options * SecurityOptions;` | Defines handshake admission rules: allowed origins and RFC 6455 handshake validation. |
| `Specifications: TsgcWSSpecifications` | [TsgcWSSpecifications](../types/TsgcWSSpecifications.md) | `__property TsgcWSSpecifications * Specifications;` | Enables or disables the WebSocket protocol specifications the server will accept. |
| `LogFile: TsgcWSLogFile` | [TsgcWSLogFile](../types/TsgcWSLogFile.md) | `__property TsgcWSLogFile * LogFile;` | Writes every incoming and outgoing socket message to a log file for debugging and auditing. |
| `SSL: Boolean` | `Boolean` | `__property bool SSL;` | Enables TLS/SSL on the http.sys listener so that clients can connect using `wss://` or `https://`. |
| `SSLOptions: TsgcWSSSL_Options_HTTPAPI` | [TsgcWSSSL_Options_HTTPAPI](../types/TsgcWSSSL_Options_HTTPAPI.md) | `__property TsgcWSSSL_Options_HTTPAPI * SSLOptions;` | Identifies the Windows Certificate Store entry that http.sys binds to the listener when SSL is enabled. |
| `WatchDog: TsgcWSWatchDogServer_Options` | [TsgcWSWatchDogServer_Options](../types/TsgcWSWatchDogServer_Options.md) | `__property TsgcWSWatchDogServer_Options * WatchDog;` | Automatically restarts the server after an unexpected shutdown or listener failure. |
| `Timeouts: TsgcWSTimeouts_HTTPAPI` | [TsgcWSTimeouts_HTTPAPI](../types/TsgcWSTimeouts_HTTPAPI.md) | `__property TsgcWSTimeouts_HTTPAPI * Timeouts;` | Overrides the default http.sys request, entity-body, keep-alive and send-rate timeouts. |
| `Asynchronous: Boolean` | `Boolean` | `__property bool Asynchronous;` | Enables fire-and-forget sends: the caller returns immediately and completion is signalled through the `OnAsynchronous` event. |
| `BindingOptions: TsgcWSBindings_Options_HTTPAPI` | [TsgcWSBindings_Options_HTTPAPI](../types/TsgcWSBindings_Options_HTTPAPI.md) | `__property TsgcWSBindings_Options_HTTPAPI * BindingOptions;` | Fine-tunes how URL reservations and SSL certificates are registered with the http.sys driver at start-up. |
| `MaxConnections: Integer` | `Integer` | `__property int MaxConnections;` | Maximum number of concurrent client connections accepted by the http.sys listener (zero means unlimited). |
| `MaxBandwidth: Integer` | `Integer` | `__property int MaxBandwidth;` | Maximum allowed bandwidth in bytes per second across all connections (zero means unlimited). |
| `ThreadPoolSize: Integer` | `Integer` | `__property int ThreadPoolSize;` | Number of worker threads serving the http.sys request queue through IOCP. |
| `ReadBufferSize: Integer` | `Integer` | `__property int ReadBufferSize;` | Size in bytes of the receive buffer allocated per pending overlapped read against the http.sys request queue. |
| `FineTune: TsgcServerHTTPAPI_FineTune` | [TsgcServerHTTPAPI_FineTune](../types/TsgcServerHTTPAPI_FineTune.md) | `__property TsgcServerHTTPAPI_FineTune * FineTune;` | Low-level kernel-mode knobs that shape how http.sys queues, dispatches and completes requests. |
| `HTTPUploadFiles: TsgcHTTPUploadFilesServer` | [TsgcHTTPUploadFilesServer](../types/TsgcHTTPUploadFilesServer.md) | `__property TsgcHTTPUploadFilesServer * HTTPUploadFiles;` | Controls how files uploaded through HTTP POST are buffered (memory or file stream) and saved to disk. |
| `Firewall: TsgcWSFirewall` | [TsgcWSFirewall](../types/TsgcWSFirewall.md) | `__property TsgcWSFirewall * Firewall;` | Assigns a firewall component that filters incoming connections by IP, region or custom rules. |
| `RateLimiter: TsgcWSRateLimiter` | [TsgcWSRateLimiter](../types/TsgcWSRateLimiter.md) | `__property TsgcWSRateLimiter * RateLimiter;` | Assigns a rate-limiter component that caps request and message rates per client or per IP. |
| `APIKeyManager: TsgcWSAPIKeyManager` | [TsgcWSAPIKeyManager](../types/TsgcWSAPIKeyManager.md) | `__property TsgcWSAPIKeyManager * APIKeyManager;` | Optional API-key manager component used to validate incoming API keys before accepting a connection. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string with the sgcWebSockets library version embedded in the binary. |
| `Groups: TsgcWSServerGroups` | [TsgcWSServerGroups](../types/TsgcWSServerGroups.md) | `__property TsgcWSServerGroups * Groups;` |  |
| `WriteTimeoutInterval: Integer` | `Integer` | `__property int WriteTimeoutInterval;` |  |
| `HTTPCompression: TsgcHTTPCompression_Options` | [TsgcHTTPCompression_Options](../types/TsgcHTTPCompression_Options.md) | `__property TsgcHTTPCompression_Options * HTTPCompression;` |  |
| `Bindings: TsgcWSBindings` | [TsgcWSBindings](../types/TsgcWSBindings.md) | `__property TsgcWSBindings * Bindings;` |  |
| `ConnectionsByGUID[const Guid: String]: TsgcWSConnectionServer_Base (read-only)` | [TsgcWSConnectionServer_Base](../types/TsgcWSConnectionServer_Base.md) | `__property TsgcWSConnectionServer_Base * ConnectionsByGUID[const Guid: String] /* read-only */;` |  |
| `Connections[Index: Integer]: TsgcWSConnectionServer_Base (read-only)` | [TsgcWSConnectionServer_Base](../types/TsgcWSConnectionServer_Base.md) | `__property TsgcWSConnectionServer_Base * Connections[Index: Integer] /* read-only */;` |  |
| `Count: Integer (read-only)` | `Integer` | `__property int Count /* read-only */;` |  |
| `MaxMessageSize: Int64` | `Int64` | `__property long long MaxMessageSize;` | Maximum size in bytes of an inbound WebSocket message; protects the server from memory-exhaustion attacks. |
| `FallBack: TsgcWSFallBack_Options` | [TsgcWSFallBack_Options](../types/TsgcWSFallBack_Options.md) | `__property TsgcWSFallBack_Options * FallBack;` |  |
| `Optimizations: TsgcWSOptimization_Options` | [TsgcWSOptimization_Options](../types/TsgcWSOptimization_Options.md) | `__property TsgcWSOptimization_Options * Optimizations;` |  |
| `TCPKeepAlive: TsgcTCPKeepAlive` | [TsgcTCPKeepAlive](../types/TsgcTCPKeepAlive.md) | `__property TsgcTCPKeepAlive * TCPKeepAlive;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnStartup: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnStartup;` | Fires after the HTTP API server has started and is ready to accept connections. |
| `OnShutdown: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnShutdown;` | Fires after the HTTP API server has stopped and no more requests are accepted. |
| `OnBeforeBinding: TsgcWSHTTPAPIBeforeBinding` | [TsgcWSHTTPAPIBeforeBinding](../types/TsgcWSHTTPAPIBeforeBinding.md) | `__property TsgcWSHTTPAPIBeforeBinding OnBeforeBinding;` | Fires before the server binds to the configured URL, so the list of bindings can be inspected or customized. |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` | Fires every time a WebSocket connection is established with a client. |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` | Fires every time a client sends a text message and it is received by the server. |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` | Fires every time a client sends a binary message and it is received by the server. |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` | Fires when a fragment of a message is received (only when Options.FragmentedMessages is frgAll or frgOnlyFragmented). |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` | Fires every time a WebSocket connection with a client is dropped. |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` | Fires whenever a WebSocket protocol error occurs, such as a mal-formed handshake. |
| `OnHandshake: TsgcWSHandshakeEvent` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) | `__property TsgcWSHandshakeEvent OnHandshake;` | Fires after the handshake is evaluated on the server side and before the response is sent. |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` | Fires whenever an unhandled exception is raised while processing a client connection. |
| `OnAuthentication: TsgcWSAuthenticationEvent` | [TsgcWSAuthenticationEvent](../types/TsgcWSAuthenticationEvent.md) | `__property TsgcWSAuthenticationEvent OnAuthentication;` | Fires when authentication is enabled so the application can check user and password and accept or reject the connection. |
| `OnNegotiateAuthentication: TsgcWSNegotiateAuthenticationEvent` | [TsgcWSNegotiateAuthenticationEvent](../types/TsgcWSNegotiateAuthenticationEvent.md) | `__property TsgcWSNegotiateAuthenticationEvent OnNegotiateAuthentication;` | Fires when a Kerberos or NTLM (Negotiate) exchange completes so the application can accept or reject the authenticated principal. |
| `OnUnknownProtocol: TsgcWSUnknownProtocolEvent` | [TsgcWSUnknownProtocolEvent](../types/TsgcWSUnknownProtocolEvent.md) | `__property TsgcWSUnknownProtocolEvent OnUnknownProtocol;` | Not currently supported by the HTTP API server; declared for API compatibility with TsgcWebSocketServer. |
| `OnAsynchronous: TsgcWSHTTPAPIAsynchronousEvent` | [TsgcWSHTTPAPIAsynchronousEvent](../types/TsgcWSHTTPAPIAsynchronousEvent.md) | `__property TsgcWSHTTPAPIAsynchronousEvent OnAsynchronous;` | Fires when an asynchronous send operation initiated by the HTTP API server has completed. |
| `OnBeforeHeartBeat: TsgcWSOnBeforeHeartBeatEvent` | [TsgcWSOnBeforeHeartBeatEvent](../types/TsgcWSOnBeforeHeartBeatEvent.md) | `__property TsgcWSOnBeforeHeartBeatEvent OnBeforeHeartBeat;` | Fires before each HeartBeat ping so the application can implement a custom keep-alive. |
| `OnBeforeForwardHTTP: TsgcWSHTTPAPIBeforeForwardHTTP` | [TsgcWSHTTPAPIBeforeForwardHTTP](../types/TsgcWSHTTPAPIBeforeForwardHTTP.md) | `__property TsgcWSHTTPAPIBeforeForwardHTTP OnBeforeForwardHTTP;` | Fires before an HTTP request is dispatched so it can be forwarded (reverse-proxied) to another HTTP server. |
| `OnAfterForwardHTTP: TsgcWSHTTPAPIAfterForwardHTTP` | [TsgcWSHTTPAPIAfterForwardHTTP](../types/TsgcWSHTTPAPIAfterForwardHTTP.md) | `__property TsgcWSHTTPAPIAfterForwardHTTP OnAfterForwardHTTP;` | Fires after an HTTP request has been forwarded so the application can inspect the result or an error returned by the upstream server. |
| `OnHTTPRequest: TsgcWSHTTPAPIRequestEvent` | [TsgcWSHTTPAPIRequestEvent](../types/TsgcWSHTTPAPIRequestEvent.md) | `__property TsgcWSHTTPAPIRequestEvent OnHTTPRequest;` | Fires when the server receives an HTTP request so the application can build the response. |
| `OnTCPConnect: TsgcWSHTTPAPITCPConnect` | [TsgcWSHTTPAPITCPConnect](../types/TsgcWSHTTPAPITCPConnect.md) | `__property TsgcWSHTTPAPITCPConnect OnTCPConnect;` | Fires after a client connects at TCP level and before the WebSocket handshake, so the connection can be accepted or rejected. |
| `OnHTTPUploadBeforeSaveFile: TsgcWSHTTPUploadBeforeSaveFileEvent` | [TsgcWSHTTPUploadBeforeSaveFileEvent](../types/TsgcWSHTTPUploadBeforeSaveFileEvent.md) | `__property TsgcWSHTTPUploadBeforeSaveFileEvent OnHTTPUploadBeforeSaveFile;` | Fires before a file extracted from a multipart/form-data upload is saved to disk so the name and path can be customized. |
| `OnHTTPUploadAfterSaveFile: TsgcWSHTTPUploadAfterSaveFileEvent` | [TsgcWSHTTPUploadAfterSaveFileEvent](../types/TsgcWSHTTPUploadAfterSaveFileEvent.md) | `__property TsgcWSHTTPUploadAfterSaveFileEvent OnHTTPUploadAfterSaveFile;` | Fires after a file extracted from a multipart/form-data upload has been saved to disk. |
| `OnHTTPUploadReadInput: TsgcWSHTTPUploadReadInputEvent` | [TsgcWSHTTPUploadReadInputEvent](../types/TsgcWSHTTPUploadReadInputEvent.md) | `__property TsgcWSHTTPUploadReadInputEvent OnHTTPUploadReadInput;` | Fires when the multipart/form-data decoder reads a non-file input field so its value can be captured. |
| `OnHTTPUploadBeforeCreatePostStream: TsgcWSHTTPBeforeCreatePostStream` | [TsgcWSHTTPBeforeCreatePostStream](../types/TsgcWSHTTPBeforeCreatePostStream.md) | `__property TsgcWSHTTPBeforeCreatePostStream OnHTTPUploadBeforeCreatePostStream;` | Fires after the request headers have been read and before the POST stream is created so the upload can be accepted or rejected. |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
function ShareList: TList;
procedure UnShareList;
function LockList:;
procedure UnLockList;
procedure ReloadCertificates;
procedure DisconnectAll;
procedure OnServerAuthenticationEvent(Connection: TsgcWSConnection; aUser, aPassword: String; var Authenticated: Boolean);
procedure Start;
procedure Stop;
procedure ReStart;
procedure Broadcast(const aMessage: string; const aChannel: string = ''; const aProtocol: string = ''; const Exclude: String = ''; const Include: String = '');
function WriteData(const aGUID, aMessage: string): Boolean;
procedure Ping;
procedure SetNotifyEvents(const Value: TwsNotifyEvent);
procedure RegisterProtocol(aObject: TsgcWSProtocol);
procedure UnRegisterProtocol(aObject: TsgcWSProtocol);
procedure EnterCS;
procedure LeaveCS;
function AssignedCS: Boolean;
procedure BeforeDestruction;
procedure QueueClear;
```

C++Builder

```cpp
TList * __fastcall ShareList();
void __fastcall UnShareList();
void __fastcall LockList();
void __fastcall UnLockList();
void __fastcall ReloadCertificates();
void __fastcall DisconnectAll();
void __fastcall OnServerAuthenticationEvent(TsgcWSConnection * Connection, UnicodeString aUser, UnicodeString aPassword, bool &Authenticated);
void __fastcall Start();
void __fastcall Stop();
void __fastcall ReStart();
void __fastcall Broadcast(const UnicodeString aMessage, const UnicodeString aChannel = '', const UnicodeString aProtocol = '', const UnicodeString Exclude = '', const UnicodeString Include = '');
bool __fastcall WriteData(const UnicodeString aGUID, const UnicodeString aMessage);
void __fastcall Ping();
void __fastcall SetNotifyEvents(const TwsNotifyEvent Value);
void __fastcall RegisterProtocol(TsgcWSProtocol * aObject);
void __fastcall UnRegisterProtocol(TsgcWSProtocol * aObject);
void __fastcall EnterCS();
void __fastcall LeaveCS();
bool __fastcall AssignedCS();
void __fastcall BeforeDestruction();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `ShareList` | Acquires a shared (read-only) lock on the internal connection list and returns it for concurrent enumeration. |
| `UnShareList` | Releases the shared (read-only) lock previously acquired by ShareList. |
| `ReloadCertificates` | Rebinds the renewed TLS certificate of the HTTP.sys SSL bindings without stopping the server; established connections are not affected. |
| `DisconnectAll` | Disconnects every active WebSocket connection while keeping the HTTP.sys server listening for new connections. |
| `Start` | Starts the HTTP.sys server from a secondary thread so the calling thread is not blocked while URL groups and bindings are registered. |
| `Stop` | Stops the HTTP.sys server from a secondary thread so the calling thread is not blocked while connections are closed and the request queue is released. |
| `ReStart` | Stops and then restarts the HTTP.sys server from a secondary thread, useful after changing bindings, ports or SSL certificates at runtime. |
| `Broadcast` | Sends the same message to all connected clients, optionally filtered by channel, protocol, or connection GUID list. |
| `WriteData` | Sends a message to a single client identified by its connection GUID. |
| `Ping` | Sends a WebSocket ping frame to every connected client. |

