# TsgcHTTPRESTServer

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP_REST_Server

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWSAPIKeyManager APIKeyManager { get; set; }` | `TsgcWSAPIKeyManager` | |
| `bool Active { get; set; }` | `bool` | |
| `TsgcWSAuthenticationServer_Options Authentication { get; set; }` | [TsgcWSAuthenticationServer_Options](../types/TsgcWSAuthenticationServer_Options.md) | |
| `bool AutoStartSession { get; set; }` | `bool` | |
| `TsgcWSBindings Bindings { get; set; }` | [TsgcWSBindings](../types/TsgcWSBindings.md) | |
| `TsgcHTTPServerCORS_Options CORSOptions { get; }` | [TsgcHTTPServerCORS_Options](../types/TsgcHTTPServerCORS_Options.md) | Cross-Origin Resource Sharing policy of the server, disabled by default; when enabled it also answers the OPTIONS preflight. |
| `string Charset { get; set; }` | `string` | |
| `IsgcWSLoadBalancerClient ClientLoadBalancer { get; set; }` | [IsgcWSLoadBalancerClient](../types/IsgcWSLoadBalancerClient.md) | |
| `int Count { get; }` | `int` | |
| `string DocumentRoot { get; set; }` | `string` | |
| `TsgcWSExtensions Extensions { get; set; }` | [TsgcWSExtensions](../types/TsgcWSExtensions.md) | |
| `TsgcWSFallBack_Options FallBack { get; set; }` | [TsgcWSFallBack_Options](../types/TsgcWSFallBack_Options.md) | |
| `TsgcWSFirewall Firewall { get; set; }` | [TsgcWSFirewall](../types/TsgcWSFirewall.md) | |
| `TsgcWSServerGroups Groups { get; set; }` | [TsgcWSServerGroups](../types/TsgcWSServerGroups.md) | |
| `TsgcWSHTTP2Server_Options HTTP2Options { get; set; }` | [TsgcWSHTTP2Server_Options](../types/TsgcWSHTTP2Server_Options.md) | |
| `TsgcWSHTTP3Server_Options HTTP3Options { get; set; }` | [TsgcWSHTTP3Server_Options](../types/TsgcWSHTTP3Server_Options.md) | |
| `TsgcHTTPCompression_Options HTTPCompression { get; set; }` | [TsgcHTTPCompression_Options](../types/TsgcHTTPCompression_Options.md) | |
| `TsgcHTTPUploadFilesServer HTTPUploadFiles { get; set; }` | [TsgcHTTPUploadFilesServer](../types/TsgcHTTPUploadFilesServer.md) | |
| `TsgcWSHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSHeartBeat_Options](../types/TsgcWSHeartBeat_Options.md) | |
| `TsgcWSIOHandler_Options IOHandlerOptions { get; set; }` | [TsgcWSIOHandler_Options](../types/TsgcWSIOHandler_Options.md) | |
| `TsgcWSConnectionServer this[int aIndex] { get; }` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) | |
| `bool KeepAlive { get; set; }` | `bool` | |
| `string LastError { get; }` | `string` | |
| `TsgcWSLoadBalancerServer_Options LoadBalancer { get; set; }` | [TsgcWSLoadBalancerServer_Options](../types/TsgcWSLoadBalancerServer_Options.md) | |
| `TsgcWSLogFile LogFile { get; set; }` | [TsgcWSLogFile](../types/TsgcWSLogFile.md) | |
| `int MaxConnections { get; set; }` | `int` | |
| `long MaxMessageSize { get; set; }` | `long` | |
| `long MaxReadBufferSize { get; set; }` | `long` | |
| `long MaxRequestBodySize { get; set; }` | `long` | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `TsgcWSOptimization_Options Optimizations { get; set; }` | [TsgcWSOptimization_Options](../types/TsgcWSOptimization_Options.md) | |
| `TsgcWSOptionsServer Options { get; set; }` | [TsgcWSOptionsServer](../types/TsgcWSOptionsServer.md) | |
| `bool ParseParams { get; set; }` | `bool` | |
| `int Port { get; set; }` | `int` | |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcWSQueueServer_Options QueueOptions { get; set; }` | [TsgcWSQueueServer_Options](../types/TsgcWSQueueServer_Options.md) | |
| `TsgcWSRateLimiter RateLimiter { get; set; }` | `TsgcWSRateLimiter` | |
| `int ReadEmptySource { get; set; }` | `int` | |
| `int ReadStartSSL { get; set; }` | `int` | |
| `bool SSL { get; set; }` | `bool` | |
| `TsgcWSSSL_Options SSLOptions { get; set; }` | [TsgcWSSSL_Options](../types/TsgcWSSSL_Options.md) | |
| `TsgcWSSecurity_Options SecurityOptions { get; set; }` | [TsgcWSSecurity_Options](../types/TsgcWSSecurity_Options.md) | |
| `TsgcHTTPServerStats ServerStats { get; set; }` | `TsgcHTTPServerStats` | Optional statistics component that publishes the /metrics and /health endpoints behind the server authentication gate. |
| `Type SessionClass { get; set; }` | `Type` | |
| `string SessionIDCookieName { get; set; }` | `string` | |
| `TsgcWSHTTPSessionList SessionList { get; set; }` | [TsgcWSHTTPSessionList](../types/TsgcWSHTTPSessionList.md) | |
| `bool SessionState { get; set; }` | `bool` | |
| `int SessionTimeOut { get; set; }` | `int` | |
| `TsgcWSSpecifications Specifications { get; set; }` | [TsgcWSSpecifications](../types/TsgcWSSpecifications.md) | |
| `bool StrictRequestParsing { get; set; }` | `bool` | |
| `TsgcTCPKeepAlive TCPKeepAlive { get; set; }` | [TsgcTCPKeepAlive](../types/TsgcTCPKeepAlive.md) | |
| `TsgcHTTPServer_Tenancy Tenancy { get; set; }` | `TsgcHTTPServer_Tenancy` | Optional multi-tenancy component that resolves the tenant of every request from the host, the path, a header or a JWT claim. |
| `string Tenant { get; }` | `string` | Read-only tenant resolved for the request the calling thread is serving; empty when no tenant was resolved. |
| `bool ThreadPool { get; set; }` | `bool` | |
| `TsgcWSThreadPool_Options ThreadPoolOptions { get; set; }` | [TsgcWSThreadPool_Options](../types/TsgcWSThreadPool_Options.md) | |
| `TsgcWSThrottle Throttle { get; set; }` | [TsgcWSThrottle](../types/TsgcWSThrottle.md) | |
| `bool UseNagle { get; set; }` | `bool` | |
| `string Version { get; }` | `string` | |
| `TsgcWSWatchDogServer_Options WatchDog { get; set; }` | [TsgcWSWatchDogServer_Options](../types/TsgcWSWatchDogServer_Options.md) | |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnAfterForwardHTTP` | [TsgcWSOnAfterForwardHTTP](../types/TsgcWSOnAfterForwardHTTP.md) | |
| `OnAuthentication` | [TsgcWSAuthenticationEvent](../types/TsgcWSAuthenticationEvent.md) | |
| `OnBeforeCommand` | [TsgcWSOnBeforeCommand](../types/TsgcWSOnBeforeCommand.md) | |
| `OnBeforeForwardHTTP` | [TsgcWSOnBeforeForwardHTTP](../types/TsgcWSOnBeforeForwardHTTP.md) | |
| `OnBeforeHeartBeat` | [TsgcWSOnBeforeHeartBeatEvent](../types/TsgcWSOnBeforeHeartBeatEvent.md) | |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnCommandGet` | [TsgcWSHTTPCommandEvent](../types/TsgcWSHTTPCommandEvent.md) | |
| `OnCommandOther` | [TsgcWSHTTPCommandEvent](../types/TsgcWSHTTPCommandEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | |
| `OnCreateSession` | [TsgcWSHTTPCreateSessionEvent](../types/TsgcWSHTTPCreateSessionEvent.md) | |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnHTTP2BeforeAsyncRequest` | [TsgcWSOnBeforeHttp2AsyncRequest](../types/TsgcWSOnBeforeHttp2AsyncRequest.md) | |
| `OnHTTPUploadAfterSaveFile` | [TsgcWSHTTPUploadAfterSaveFileEvent](../types/TsgcWSHTTPUploadAfterSaveFileEvent.md) | |
| `OnHTTPUploadBeforeCreatePostStream` | [TsgcWSHTTPBeforeCreatePostStream](../types/TsgcWSHTTPBeforeCreatePostStream.md) | |
| `OnHTTPUploadBeforeSaveFile` | [TsgcWSHTTPUploadBeforeSaveFileEvent](../types/TsgcWSHTTPUploadBeforeSaveFileEvent.md) | |
| `OnHTTPUploadReadInput` | [TsgcWSHTTPUploadReadInputEvent](../types/TsgcWSHTTPUploadReadInputEvent.md) | |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) | |
| `OnInvalidSession` | [TsgcWSHTTPInvalidSessionEvent](../types/TsgcWSHTTPInvalidSessionEvent.md) | |
| `OnLoadBalancerConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | |
| `OnLoadBalancerDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | |
| `OnLoadBalancerError` | [TsgcWSLoadBalancerErrorEvent](../types/TsgcWSLoadBalancerErrorEvent.md) | |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnNegotiateAuthentication` | [TsgcWSNegotiateAuthenticationEvent](../types/TsgcWSNegotiateAuthenticationEvent.md) | |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSSLALPNSelect` | [TsgcWSOnSSLALPNSelect](../types/TsgcWSOnSSLALPNSelect.md) | |
| `OnSSLAfterCreateHandler` | [TsgcWSOnSSLAfterCreateHandler](../types/TsgcWSOnSSLAfterCreateHandler.md) | |
| `OnSSLGetHandler` | [TsgcWSOnSSLGetHandler](../types/TsgcWSOnSSLGetHandler.md) | |
| `OnSSLVerifyPeer` | [TsgcOnSSLVerifyPeer](../types/TsgcOnSSLVerifyPeer.md) | |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |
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
| `void Broadcast(string aMessage, string aChannel, string aProtocol, string Exclude, string Include)` | `void` | |
| `void Broadcast(Stream aStream, string aChannel, string aProtocol, string Exclude, string Include, int aSize, TwsStreaming aStreaming)` | `void` | |
| `TsgcWSConnectionServer Connections(int aIndex)` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) | |
| `TsgcWSConnectionServer ConnectionsByGUID(string aGuid)` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) | |
| `void DisconnectAll()` | `void` | |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `void LeaveCS()` | `void` | |
| `IReadOnlyList<TsgcWSConnectionServer> LockList()` | `IReadOnlyList<TsgcWSConnectionServer>` | |
| `void OnServerAuthenticationEvent(TsgcWSConnection Connection, string aUser, string aPassword, ref bool aAuthenticated)` | `void` | |
| `void Ping(string aText)` | `void` | |
| `bool ProcessPostStream()` | `bool` | |
| `void PushPromiseAddPreLoadLinks(string aPathMatch, List<string> aLinks)` | `void` | |
| `void PushPromiseRemovePreLoadLinks(string aPathMatch)` | `void` | |
| `void QueueClear()` | `void` | |
| `void ReStart()` | `void` | |
| `void RegisterProtocol(TsgcWSProtocol aObject)` | `void` | |
| `void RegisterProtocol(string aProtocol)` | `void` | |
| `void ReloadCertificates()` | `void` | |
| `void SetCORSOptions(TsgcHTTPServerCORS_Options aValue)` | `void` | |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void Start()` | `void` | |
| `void Stop()` | `void` | |
| `void UnLockList()` | `void` | |
| `void UnRegisterProtocol(TsgcWSProtocol aObject)` | `void` | |
| `void UnRegisterProtocol(string aProtocol)` | `void` | |
| `bool WriteData(string aGuid, string aMessage)` | `bool` | |
| `bool WriteData(string aGuid, Stream aStream, int aSize, TwsStreaming aStreaming)` | `bool` | |

