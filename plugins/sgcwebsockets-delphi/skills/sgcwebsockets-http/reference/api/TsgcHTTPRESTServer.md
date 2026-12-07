# TsgcHTTPRESTServer

unit: sgcHTTP_REST_Server
Edition: Professional

Add `sgcHTTP_REST_Server` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

HTTP server component with CORS, the /metrics and /health endpoints and multi-tenancy — TsgcHTTPServer plus the extras a REST service usually needs.

TsgcHTTPRESTServer is a TsgcHTTPServer with three extras: CORS, the /metrics and /health endpoints, and multi-tenancy. It descends directly from TsgcHTTPServer, so it inherits the whole HTTP server (Port, Bindings, Active, DocumentRoot, SSL, SSLOptions, Authentication, KeepAlive, HTTPCompression, sessions, HTTP/2, HTTP/3, thread pool, IOCP/EPOLL engines, firewall, rate limiter, OnCommandGet, OnCommandOther, OnBeforeCommand...) and adds exactly four properties on top of it. You find it in the **SGC REST** page of the component palette.

TsgcHTTPServer stays a plain HTTP server and everything extra lives here. That split is deliberate: an application that only publishes an HTTP endpoint keeps the smaller component, and an application that publishes a REST API gets the extras without having to write them again. Because CORS, the statistics endpoints and multi-tenancy are additions and not changes, code written for TsgcHTTPServer keeps working unchanged when the component is swapped.

Each extra is opt in and costs nothing until it is configured. CORS is disabled by default, **ServerStats** and **Tenancy** are unassigned by default, and the tenant resolution returns immediately when no component is attached or its Resolution is trNone, so an unused Tenancy costs a single pointer test per request. A server that started sending Access-Control-Allow-Origin: * after an upgrade would be a security regression, which is why none of the three is ever on unless you turn it on.

Follow the steps below to configure this component:

**1.** Drop a TsgcHTTPRESTServer component in the form

**2.** Set Port (default is 80). If you are behind a firewall probably you will need to configure it.

**3.** Handle OnCommandGet / OnCommandOther to answer requests, or set DocumentRoot to serve static files automatically.

AResponseInfo.ContentType := 'application/json'; AResponseInfo.ContentText := '{"status":"ok"}';

**CORSOptions:** set Enabled = true to answer cross-origin browser calls. The OPTIONS preflight is answered by the server with a 204 plus the CORS headers, so you never write an OPTIONS branch of your own. The headers are added once per request and only when the request was not already answered by an API (the OpenAPI engine adds its own), so they are never emitted twice.

**ServerStats:** assign a TsgcHTTPServerStats component to publish /metrics and /health. Both endpoints are served after the Authentication gate, so they inherit whatever authentication the server enforces and are never public unless the server is.

**Tenancy:** assign a TsgcHTTPServer_Tenancy component to resolve the tenant of every request from the host name, the path, a header or a JWT claim. Read the resolved value from the **Tenant** property inside OnBeforeCommand, OnCommandGet and OnCommandOther.

**4.** Create a procedure and set property Active = true.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Tenant: string (read-only)` | `string` | `__property UnicodeString Tenant /* read-only */;` | Read-only tenant resolved for the request the calling thread is serving; empty when no tenant was resolved. |
| `CORSOptions: TsgcHTTPServerCORS_Options` | [TsgcHTTPServerCORS_Options](../types/TsgcHTTPServerCORS_Options.md) | `__property TsgcHTTPServerCORS_Options * CORSOptions;` | Cross-Origin Resource Sharing policy of the server, disabled by default; when enabled it also answers the OPTIONS preflight. |
| `ServerStats: TsgcHTTPServerStats` | [TsgcHTTPServerStats](../types/TsgcHTTPServerStats.md) | `__property TsgcHTTPServerStats * ServerStats;` | Optional statistics component that publishes the /metrics and /health endpoints behind the server authentication gate. |
| `Tenancy: TsgcHTTPServer_Tenancy` | [TsgcHTTPServer_Tenancy](../types/TsgcHTTPServer_Tenancy.md) | `__property TsgcHTTPServer_Tenancy * Tenancy;` | Optional multi-tenancy component that resolves the tenant of every request from the host, the path, a header or a JWT claim. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |  |
| `Port: Integer` | `Integer` | `__property int Port;` |  |
| `Authentication: TsgcWSAuthenticationServer_Options` | [TsgcWSAuthenticationServer_Options](../types/TsgcWSAuthenticationServer_Options.md) | `__property TsgcWSAuthenticationServer_Options * Authentication;` |  |
| `AutoStartSession: Boolean` | `Boolean` | `__property bool AutoStartSession;` |  |
| `Bindings: TIdSocketHandles` | [TIdSocketHandles](../types/TIdSocketHandles.md) | `__property TIdSocketHandles * Bindings;` |  |
| `Charset: string` | `string` | `__property UnicodeString Charset;` |  |
| `DocumentRoot: String` | `String` | `__property UnicodeString DocumentRoot;` |  |
| `HTTPCompression: TsgcHTTPCompression_Options` | [TsgcHTTPCompression_Options](../types/TsgcHTTPCompression_Options.md) | `__property TsgcHTTPCompression_Options * HTTPCompression;` |  |
| `KeepAlive: Boolean` | `Boolean` | `__property bool KeepAlive;` |  |
| `MaxConnections: Integer` | `Integer` | `__property int MaxConnections;` |  |
| `MaxRequestBodySize: Int64` | `Int64` | `__property long long MaxRequestBodySize;` |  |
| `ParseParams: Boolean` | `Boolean` | `__property bool ParseParams;` |  |
| `SessionState: Boolean` | `Boolean` | `__property bool SessionState;` |  |
| `SessionTimeOut: Integer` | `Integer` | `__property int SessionTimeOut;` |  |
| `StrictRequestParsing: Boolean` | `Boolean` | `__property bool StrictRequestParsing;` |  |
| `SSL: Boolean` | `Boolean` | `__property bool SSL;` |  |
| `SSLOptions: TsgcWSSSL_Options` | `TsgcWSSSL_Options` | `__property TsgcWSSSL_Options * SSLOptions;` |  |
| `ThreadPool: Boolean` | `Boolean` | `__property bool ThreadPool;` |  |
| `ThreadPoolOptions: TsgcWSThreadPool_Options` | [TsgcWSThreadPool_Options](../types/TsgcWSThreadPool_Options.md) | `__property TsgcWSThreadPool_Options * ThreadPoolOptions;` |  |
| `FallBack: TsgcWSFallBack_Options` | [TsgcWSFallBack_Options](../types/TsgcWSFallBack_Options.md) | `__property TsgcWSFallBack_Options * FallBack;` |  |
| `Options: TsgcWSOptionsServer` | [TsgcWSOptionsServer](../types/TsgcWSOptionsServer.md) | `__property TsgcWSOptionsServer * Options;` |  |
| `SecurityOptions: TsgcWSSecurity_Options` | [TsgcWSSecurity_Options](../types/TsgcWSSecurity_Options.md) | `__property TsgcWSSecurity_Options * SecurityOptions;` |  |
| `NotifyEvents: TwsNotifyEvent` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | `__property TwsNotifyEvent NotifyEvents;` |  |
| `LogFile: TsgcWSLogFile` | [TsgcWSLogFile](../types/TsgcWSLogFile.md) | `__property TsgcWSLogFile * LogFile;` |  |
| `Throttle: TsgcWSThrottle` | [TsgcWSThrottle](../types/TsgcWSThrottle.md) | `__property TsgcWSThrottle * Throttle;` |  |
| `WatchDog: TsgcWSWatchDogServer_Options` | [TsgcWSWatchDogServer_Options](../types/TsgcWSWatchDogServer_Options.md) | `__property TsgcWSWatchDogServer_Options * WatchDog;` |  |
| `IOHandlerOptions: TsgcWSIOHandler_Options` | [TsgcWSIOHandler_Options](../types/TsgcWSIOHandler_Options.md) | `__property TsgcWSIOHandler_Options * IOHandlerOptions;` |  |
| `HTTP2Options: TsgcWSHTTP2Server_Options` | [TsgcWSHTTP2Server_Options](../types/TsgcWSHTTP2Server_Options.md) | `__property TsgcWSHTTP2Server_Options * HTTP2Options;` |  |
| `HTTP3Options: TsgcWSHTTP3Server_Options` | [TsgcWSHTTP3Server_Options](../types/TsgcWSHTTP3Server_Options.md) | `__property TsgcWSHTTP3Server_Options * HTTP3Options;` |  |
| `HTTPUploadFiles: TsgcHTTPUploadFilesServer` | [TsgcHTTPUploadFilesServer](../types/TsgcHTTPUploadFilesServer.md) | `__property TsgcHTTPUploadFilesServer * HTTPUploadFiles;` |  |
| `Firewall: TsgcWSFirewall` | [TsgcWSFirewall](../types/TsgcWSFirewall.md) | `__property TsgcWSFirewall * Firewall;` |  |
| `RateLimiter: TsgcWSRateLimiter` | [TsgcWSRateLimiter](../types/TsgcWSRateLimiter.md) | `__property TsgcWSRateLimiter * RateLimiter;` |  |
| `APIKeyManager: TsgcWSAPIKeyManager` | [TsgcWSAPIKeyManager](../types/TsgcWSAPIKeyManager.md) | `__property TsgcWSAPIKeyManager * APIKeyManager;` |  |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |  |
| `SessionClass: TsgcIdHTTPSessionClass` | [TsgcIdHTTPSessionClass](../types/TsgcIdHTTPSessionClass.md) | `__property TsgcIdHTTPSessionClass SessionClass;` |  |
| `SessionList: TIdHTTPCustomSessionList` | [TIdHTTPCustomSessionList](../types/TIdHTTPCustomSessionList.md) | `__property TIdHTTPCustomSessionList * SessionList;` |  |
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

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnStartup: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnStartup;` |
| `OnShutdown: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnShutdown;` |
| `OnTCPConnect: TsgcWSOnTCPConnect` | [TsgcWSOnTCPConnect](../types/TsgcWSOnTCPConnect.md) | `__property TsgcWSOnTCPConnect OnTCPConnect;` |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |
| `OnSSLGetHandler: TsgcWSOnSSLGetHandler` | [TsgcWSOnSSLGetHandler](../types/TsgcWSOnSSLGetHandler.md) | `__property TsgcWSOnSSLGetHandler OnSSLGetHandler;` |
| `OnSSLAfterCreateHandler: TsgcWSOnSSLAfterCreateHandler` | [TsgcWSOnSSLAfterCreateHandler](../types/TsgcWSOnSSLAfterCreateHandler.md) | `__property TsgcWSOnSSLAfterCreateHandler OnSSLAfterCreateHandler;` |
| `OnSSLALPNSelect: TsgcWSOnSSLALPNSelect` | [TsgcWSOnSSLALPNSelect](../types/TsgcWSOnSSLALPNSelect.md) | `__property TsgcWSOnSSLALPNSelect OnSSLALPNSelect;` |
| `OnSSLVerifyPeer: TsgcOnSSLVerifyPeer` | [TsgcOnSSLVerifyPeer](../types/TsgcOnSSLVerifyPeer.md) | `__property TsgcOnSSLVerifyPeer OnSSLVerifyPeer;` |
| `OnUnknownProtocol: TsgcWSUnknownProtocolEvent` | [TsgcWSUnknownProtocolEvent](../types/TsgcWSUnknownProtocolEvent.md) | `__property TsgcWSUnknownProtocolEvent OnUnknownProtocol;` |
| `OnBeforeForwardHTTP: TsgcWSOnBeforeForwardHTTP` | [TsgcWSOnBeforeForwardHTTP](../types/TsgcWSOnBeforeForwardHTTP.md) | `__property TsgcWSOnBeforeForwardHTTP OnBeforeForwardHTTP;` |
| `OnAfterForwardHTTP: TsgcWSOnAfterForwardHTTP` | [TsgcWSOnAfterForwardHTTP](../types/TsgcWSOnAfterForwardHTTP.md) | `__property TsgcWSOnAfterForwardHTTP OnAfterForwardHTTP;` |
| `OnBeforeCommand: TsgcWSOnBeforeCommand` | [TsgcWSOnBeforeCommand](../types/TsgcWSOnBeforeCommand.md) | `__property TsgcWSOnBeforeCommand OnBeforeCommand;` |
| `OnCommandGet: TIdHTTPCommandEvent` | [TIdHTTPCommandEvent](../types/TIdHTTPCommandEvent.md) | `__property TIdHTTPCommandEvent OnCommandGet;` |
| `OnCommandOther: TIdHTTPCommandEvent` | [TIdHTTPCommandEvent](../types/TIdHTTPCommandEvent.md) | `__property TIdHTTPCommandEvent OnCommandOther;` |
| `OnCreateSession: TIdHTTPCreateSession (read-only)` | [TIdHTTPCreateSession](../types/TIdHTTPCreateSession.md) | `__property TIdHTTPCreateSession OnCreateSession /* read-only */;` |
| `OnInvalidSession: TIdHTTPInvalidSessionEvent` | [TIdHTTPInvalidSessionEvent](../types/TIdHTTPInvalidSessionEvent.md) | `__property TIdHTTPInvalidSessionEvent OnInvalidSession;` |
| `OnSessionStart: TIdHTTPSessionStartEvent (read-only)` | [TIdHTTPSessionStartEvent](../types/TIdHTTPSessionStartEvent.md) | `__property TIdHTTPSessionStartEvent OnSessionStart /* read-only */;` |
| `OnSessionEnd: TIdHTTPSessionEndEvent (read-only)` | [TIdHTTPSessionEndEvent](../types/TIdHTTPSessionEndEvent.md) | `__property TIdHTTPSessionEndEvent OnSessionEnd /* read-only */;` |
| `OnAuthentication: TsgcWSAuthenticationEvent` | [TsgcWSAuthenticationEvent](../types/TsgcWSAuthenticationEvent.md) | `__property TsgcWSAuthenticationEvent OnAuthentication;` |
| `OnUnknownAuthentication: TsgcWSUnknownAuthenticationEvent` | [TsgcWSUnknownAuthenticationEvent](../types/TsgcWSUnknownAuthenticationEvent.md) | `__property TsgcWSUnknownAuthenticationEvent OnUnknownAuthentication;` |
| `OnNegotiateAuthentication: TsgcWSNegotiateAuthenticationEvent` | [TsgcWSNegotiateAuthenticationEvent](../types/TsgcWSNegotiateAuthenticationEvent.md) | `__property TsgcWSNegotiateAuthenticationEvent OnNegotiateAuthentication;` |
| `OnHTTPUploadBeforeSaveFile: TsgcWSHTTPUploadBeforeSaveFileEvent` | [TsgcWSHTTPUploadBeforeSaveFileEvent](../types/TsgcWSHTTPUploadBeforeSaveFileEvent.md) | `__property TsgcWSHTTPUploadBeforeSaveFileEvent OnHTTPUploadBeforeSaveFile;` |
| `OnHTTPUploadAfterSaveFile: TsgcWSHTTPUploadAfterSaveFileEvent` | [TsgcWSHTTPUploadAfterSaveFileEvent](../types/TsgcWSHTTPUploadAfterSaveFileEvent.md) | `__property TsgcWSHTTPUploadAfterSaveFileEvent OnHTTPUploadAfterSaveFile;` |
| `OnHTTPUploadReadInput: TsgcWSHTTPUploadReadInputEvent` | [TsgcWSHTTPUploadReadInputEvent](../types/TsgcWSHTTPUploadReadInputEvent.md) | `__property TsgcWSHTTPUploadReadInputEvent OnHTTPUploadReadInput;` |
| `OnHTTPUploadBeforeCreatePostStream: TsgcWSHTTPBeforeCreatePostStream` | [TsgcWSHTTPBeforeCreatePostStream](../types/TsgcWSHTTPBeforeCreatePostStream.md) | `__property TsgcWSHTTPBeforeCreatePostStream OnHTTPUploadBeforeCreatePostStream;` |
| `OnHTTP2BeforeAsyncRequest: TsgcWSOnBeforeHttp2AsyncRequest` | [TsgcWSOnBeforeHttp2AsyncRequest](../types/TsgcWSOnBeforeHttp2AsyncRequest.md) | `__property TsgcWSOnBeforeHttp2AsyncRequest OnHTTP2BeforeAsyncRequest;` |
| `OnMaxConnectionsExceeded: TsgcWSOnMaxConnectionsExceeded` | [TsgcWSOnMaxConnectionsExceeded](../types/TsgcWSOnMaxConnectionsExceeded.md) | `__property TsgcWSOnMaxConnectionsExceeded OnMaxConnectionsExceeded;` |
| `OnBeforeHeartBeat: TsgcWSOnBeforeHeartBeatEvent` | [TsgcWSOnBeforeHeartBeatEvent](../types/TsgcWSOnBeforeHeartBeatEvent.md) | `__property TsgcWSOnBeforeHeartBeatEvent OnBeforeHeartBeat;` |
| `OnHandshake: TsgcWSHandshakeEvent` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) | `__property TsgcWSHandshakeEvent OnHandshake;` |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |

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

