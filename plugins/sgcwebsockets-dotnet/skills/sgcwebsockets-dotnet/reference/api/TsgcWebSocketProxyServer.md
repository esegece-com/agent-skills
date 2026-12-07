# TsgcWebSocketProxyServer

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSAPIKeyManager APIKeyManager { get; set; }` | `TsgcWSAPIKeyManager` |
| `bool Active { get; set; }` | `bool` |
| `TsgcWSAuthenticationServer_Options Authentication { get; set; }` | [TsgcWSAuthenticationServer_Options](../types/TsgcWSAuthenticationServer_Options.md) |
| `TsgcWSBindings Bindings { get; set; }` | [TsgcWSBindings](../types/TsgcWSBindings.md) |
| `IsgcWSLoadBalancerClient ClientLoadBalancer { get; set; }` | [IsgcWSLoadBalancerClient](../types/IsgcWSLoadBalancerClient.md) |
| `int Count { get; }` | `int` |
| `TsgcWSExtensions Extensions { get; set; }` | [TsgcWSExtensions](../types/TsgcWSExtensions.md) |
| `TsgcWSFallBack_Options FallBack { get; set; }` | [TsgcWSFallBack_Options](../types/TsgcWSFallBack_Options.md) |
| `TsgcWSFirewall Firewall { get; set; }` | [TsgcWSFirewall](../types/TsgcWSFirewall.md) |
| `TsgcWSServerGroups Groups { get; set; }` | [TsgcWSServerGroups](../types/TsgcWSServerGroups.md) |
| `TsgcWSHTTP2Server_Options HTTP2Options { get; set; }` | [TsgcWSHTTP2Server_Options](../types/TsgcWSHTTP2Server_Options.md) |
| `TsgcWSHTTP3Server_Options HTTP3Options { get; set; }` | [TsgcWSHTTP3Server_Options](../types/TsgcWSHTTP3Server_Options.md) |
| `TsgcHTTPUploadFilesServer HTTPUploadFiles { get; set; }` | [TsgcHTTPUploadFilesServer](../types/TsgcHTTPUploadFilesServer.md) |
| `TsgcWSHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSHeartBeat_Options](../types/TsgcWSHeartBeat_Options.md) |
| `TsgcWSIOHandler_Options IOHandlerOptions { get; set; }` | [TsgcWSIOHandler_Options](../types/TsgcWSIOHandler_Options.md) |
| `TsgcWSConnectionServer this[int aIndex] { get; }` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) |
| `string LastError { get; }` | `string` |
| `TsgcWSLoadBalancerServer_Options LoadBalancer { get; set; }` | [TsgcWSLoadBalancerServer_Options](../types/TsgcWSLoadBalancerServer_Options.md) |
| `TsgcWSLogFile LogFile { get; set; }` | [TsgcWSLogFile](../types/TsgcWSLogFile.md) |
| `int MaxConnections { get; set; }` | `int` |
| `long MaxMessageSize { get; set; }` | `long` |
| `long MaxReadBufferSize { get; set; }` | `long` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcWSOptimization_Options Optimizations { get; set; }` | [TsgcWSOptimization_Options](../types/TsgcWSOptimization_Options.md) |
| `TsgcWSOptionsServer Options { get; set; }` | [TsgcWSOptionsServer](../types/TsgcWSOptionsServer.md) |
| `int Port { get; set; }` | `int` |
| `TsgcWSProxyServer_Options Proxy { get; set; }` | [TsgcWSProxyServer_Options](../types/TsgcWSProxyServer_Options.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcWSQueueServer_Options QueueOptions { get; set; }` | [TsgcWSQueueServer_Options](../types/TsgcWSQueueServer_Options.md) |
| `TsgcWSRateLimiter RateLimiter { get; set; }` | `TsgcWSRateLimiter` |
| `int ReadEmptySource { get; set; }` | `int` |
| `int ReadStartSSL { get; set; }` | `int` |
| `bool SSL { get; set; }` | `bool` |
| `TsgcWSSSL_Options SSLOptions { get; set; }` | [TsgcWSSSL_Options](../types/TsgcWSSSL_Options.md) |
| `TsgcWSSecurity_Options SecurityOptions { get; set; }` | [TsgcWSSecurity_Options](../types/TsgcWSSecurity_Options.md) |
| `TsgcWSSpecifications Specifications { get; set; }` | [TsgcWSSpecifications](../types/TsgcWSSpecifications.md) |
| `TsgcTCPKeepAlive TCPKeepAlive { get; set; }` | [TsgcTCPKeepAlive](../types/TsgcTCPKeepAlive.md) |
| `bool ThreadPool { get; set; }` | `bool` |
| `TsgcWSThreadPool_Options ThreadPoolOptions { get; set; }` | [TsgcWSThreadPool_Options](../types/TsgcWSThreadPool_Options.md) |
| `TsgcWSThrottle Throttle { get; set; }` | [TsgcWSThrottle](../types/TsgcWSThrottle.md) |
| `bool UseNagle { get; set; }` | `bool` |
| `string Version { get; }` | `string` |
| `TsgcWSWatchDogServer_Options WatchDog { get; set; }` | [TsgcWSWatchDogServer_Options](../types/TsgcWSWatchDogServer_Options.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnAuthentication` | [TsgcWSAuthenticationEvent](../types/TsgcWSAuthenticationEvent.md) |
| `OnBeforeHeartBeat` | [TsgcWSOnBeforeHeartBeatEvent](../types/TsgcWSOnBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHTTPUploadAfterSaveFile` | [TsgcWSHTTPUploadAfterSaveFileEvent](../types/TsgcWSHTTPUploadAfterSaveFileEvent.md) |
| `OnHTTPUploadBeforeCreatePostStream` | [TsgcWSHTTPBeforeCreatePostStream](../types/TsgcWSHTTPBeforeCreatePostStream.md) |
| `OnHTTPUploadBeforeSaveFile` | [TsgcWSHTTPUploadBeforeSaveFileEvent](../types/TsgcWSHTTPUploadBeforeSaveFileEvent.md) |
| `OnHTTPUploadReadInput` | [TsgcWSHTTPUploadReadInputEvent](../types/TsgcWSHTTPUploadReadInputEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnLoadBalancerConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnLoadBalancerDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnLoadBalancerError` | [TsgcWSLoadBalancerErrorEvent](../types/TsgcWSLoadBalancerErrorEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnNegotiateAuthentication` | [TsgcWSNegotiateAuthenticationEvent](../types/TsgcWSNegotiateAuthenticationEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSSLALPNSelect` | [TsgcWSOnSSLALPNSelect](../types/TsgcWSOnSSLALPNSelect.md) |
| `OnSSLAfterCreateHandler` | [TsgcWSOnSSLAfterCreateHandler](../types/TsgcWSOnSSLAfterCreateHandler.md) |
| `OnSSLGetHandler` | [TsgcWSOnSSLGetHandler](../types/TsgcWSOnSSLGetHandler.md) |
| `OnSSLVerifyPeer` | [TsgcOnSSLVerifyPeer](../types/TsgcOnSSLVerifyPeer.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |
| `OnShutdown` | `EventHandler` |
| `OnStartup` | `EventHandler` |
| `OnTCPConnect` | [TsgcWSOnTCPConnect](../types/TsgcWSOnTCPConnect.md) |
| `OnUnknownAuthentication` | [TsgcWSUnknownAuthenticationEvent](../types/TsgcWSUnknownAuthenticationEvent.md) |
| `OnUnknownProtocol` | [TsgcWSUnknownProtocolEvent](../types/TsgcWSUnknownProtocolEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool AssignedCS()` | `bool` |
| `void Broadcast(string aMessage, string aChannel, string aProtocol, string Exclude, string Include)` | `void` |
| `void Broadcast(Stream aStream, string aChannel, string aProtocol, string Exclude, string Include, int aSize, TwsStreaming aStreaming)` | `void` |
| `TsgcWSConnectionServer Connections(int aIndex)` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) |
| `TsgcWSConnectionServer ConnectionsByGUID(string aGuid)` | [TsgcWSConnectionServer](../types/TsgcWSConnectionServer.md) |
| `void DisconnectAll()` | `void` |
| `void Dispose()` | `void` |
| `void EnterCS()` | `void` |
| `void LeaveCS()` | `void` |
| `IReadOnlyList<TsgcWSConnectionServer> LockList()` | `IReadOnlyList<TsgcWSConnectionServer>` |
| `void OnServerAuthenticationEvent(TsgcWSConnection Connection, string aUser, string aPassword, ref bool aAuthenticated)` | `void` |
| `void Ping(string aText)` | `void` |
| `void QueueClear()` | `void` |
| `void ReStart()` | `void` |
| `void RegisterProtocol(TsgcWSProtocol aObject)` | `void` |
| `void RegisterProtocol(string aProtocol)` | `void` |
| `void ReloadCertificates()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void Start()` | `void` |
| `void Stop()` | `void` |
| `void UnLockList()` | `void` |
| `void UnRegisterProtocol(TsgcWSProtocol aObject)` | `void` |
| `void UnRegisterProtocol(string aProtocol)` | `void` |
| `bool WriteData(string aGuid, string aMessage)` | `bool` |
| `bool WriteData(string aGuid, Stream aStream, int aSize, TwsStreaming aStreaming)` | `bool` |

