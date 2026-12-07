# TsgcWSServer

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSAPIKeyManager APIKeyManager { get; set; }` | `TsgcWSAPIKeyManager` |
| `bool Active { get; set; }` | `bool` |
| `TsgcWSAuthenticationServer_Options Authentication { get; set; }` | [TsgcWSAuthenticationServer_Options](TsgcWSAuthenticationServer_Options.md) |
| `TsgcWSBindings Bindings { get; set; }` | [TsgcWSBindings](TsgcWSBindings.md) |
| `IsgcWSLoadBalancerClient ClientLoadBalancer { get; set; }` | [IsgcWSLoadBalancerClient](IsgcWSLoadBalancerClient.md) |
| `int Count { get; }` | `int` |
| `TsgcWSExtensions Extensions { get; set; }` | [TsgcWSExtensions](TsgcWSExtensions.md) |
| `TsgcWSFallBack_Options FallBack { get; set; }` | [TsgcWSFallBack_Options](TsgcWSFallBack_Options.md) |
| `TsgcWSFirewall Firewall { get; set; }` | [TsgcWSFirewall](TsgcWSFirewall.md) |
| `TsgcWSServerGroups Groups { get; set; }` | [TsgcWSServerGroups](TsgcWSServerGroups.md) |
| `TsgcWSHTTP2Server_Options HTTP2Options { get; set; }` | [TsgcWSHTTP2Server_Options](TsgcWSHTTP2Server_Options.md) |
| `TsgcWSHTTP3Server_Options HTTP3Options { get; set; }` | [TsgcWSHTTP3Server_Options](TsgcWSHTTP3Server_Options.md) |
| `TsgcHTTPUploadFilesServer HTTPUploadFiles { get; set; }` | [TsgcHTTPUploadFilesServer](TsgcHTTPUploadFilesServer.md) |
| `TsgcWSHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSHeartBeat_Options](TsgcWSHeartBeat_Options.md) |
| `TsgcWSIOHandler_Options IOHandlerOptions { get; set; }` | [TsgcWSIOHandler_Options](TsgcWSIOHandler_Options.md) |
| `TsgcWSConnectionServer this[int aIndex] { get; }` | [TsgcWSConnectionServer](TsgcWSConnectionServer.md) |
| `string LastError { get; }` | `string` |
| `TsgcWSLoadBalancerServer_Options LoadBalancer { get; set; }` | [TsgcWSLoadBalancerServer_Options](TsgcWSLoadBalancerServer_Options.md) |
| `TsgcWSLogFile LogFile { get; set; }` | [TsgcWSLogFile](TsgcWSLogFile.md) |
| `int MaxConnections { get; set; }` | `int` |
| `long MaxMessageSize { get; set; }` | `long` |
| `long MaxReadBufferSize { get; set; }` | `long` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](TwsNotifyEvent.md) |
| `TsgcWSOptimization_Options Optimizations { get; set; }` | [TsgcWSOptimization_Options](TsgcWSOptimization_Options.md) |
| `TsgcWSOptionsServer Options { get; set; }` | [TsgcWSOptionsServer](TsgcWSOptionsServer.md) |
| `int Port { get; set; }` | `int` |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcWSQueueServer_Options QueueOptions { get; set; }` | [TsgcWSQueueServer_Options](TsgcWSQueueServer_Options.md) |
| `TsgcWSRateLimiter RateLimiter { get; set; }` | `TsgcWSRateLimiter` |
| `int ReadEmptySource { get; set; }` | `int` |
| `int ReadStartSSL { get; set; }` | `int` |
| `bool SSL { get; set; }` | `bool` |
| `TsgcWSSSL_Options SSLOptions { get; set; }` | [TsgcWSSSL_Options](TsgcWSSSL_Options.md) |
| `TsgcWSSecurity_Options SecurityOptions { get; set; }` | [TsgcWSSecurity_Options](TsgcWSSecurity_Options.md) |
| `TsgcWSSpecifications Specifications { get; set; }` | [TsgcWSSpecifications](TsgcWSSpecifications.md) |
| `TsgcTCPKeepAlive TCPKeepAlive { get; set; }` | [TsgcTCPKeepAlive](TsgcTCPKeepAlive.md) |
| `bool ThreadPool { get; set; }` | `bool` |
| `TsgcWSThreadPool_Options ThreadPoolOptions { get; set; }` | [TsgcWSThreadPool_Options](TsgcWSThreadPool_Options.md) |
| `TsgcWSThrottle Throttle { get; set; }` | [TsgcWSThrottle](TsgcWSThrottle.md) |
| `bool UseNagle { get; set; }` | `bool` |
| `string Version { get; }` | `string` |
| `TsgcWSWatchDogServer_Options WatchDog { get; set; }` | [TsgcWSWatchDogServer_Options](TsgcWSWatchDogServer_Options.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnAuthentication` | [TsgcWSAuthenticationEvent](TsgcWSAuthenticationEvent.md) |
| `OnBeforeHeartBeat` | [TsgcWSOnBeforeHeartBeatEvent](TsgcWSOnBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](TsgcWSFragmentedEvent.md) |
| `OnHTTPUploadAfterSaveFile` | [TsgcWSHTTPUploadAfterSaveFileEvent](TsgcWSHTTPUploadAfterSaveFileEvent.md) |
| `OnHTTPUploadBeforeCreatePostStream` | [TsgcWSHTTPBeforeCreatePostStream](TsgcWSHTTPBeforeCreatePostStream.md) |
| `OnHTTPUploadBeforeSaveFile` | [TsgcWSHTTPUploadBeforeSaveFileEvent](TsgcWSHTTPUploadBeforeSaveFileEvent.md) |
| `OnHTTPUploadReadInput` | [TsgcWSHTTPUploadReadInputEvent](TsgcWSHTTPUploadReadInputEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](TsgcWSHandshakeEvent.md) |
| `OnLoadBalancerConnect` | [TsgcWSConnectEvent](TsgcWSConnectEvent.md) |
| `OnLoadBalancerDisconnect` | [TsgcWSDisconnectEvent](TsgcWSDisconnectEvent.md) |
| `OnLoadBalancerError` | [TsgcWSLoadBalancerErrorEvent](TsgcWSLoadBalancerErrorEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](TsgcWSMessageEvent.md) |
| `OnNegotiateAuthentication` | [TsgcWSNegotiateAuthenticationEvent](TsgcWSNegotiateAuthenticationEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](TsgcWSQueueDrainedEvent.md) |
| `OnSSLALPNSelect` | [TsgcWSOnSSLALPNSelect](TsgcWSOnSSLALPNSelect.md) |
| `OnSSLAfterCreateHandler` | [TsgcWSOnSSLAfterCreateHandler](TsgcWSOnSSLAfterCreateHandler.md) |
| `OnSSLGetHandler` | [TsgcWSOnSSLGetHandler](TsgcWSOnSSLGetHandler.md) |
| `OnSSLVerifyPeer` | [TsgcOnSSLVerifyPeer](TsgcOnSSLVerifyPeer.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](TsgcWSSendBufferFullEvent.md) |
| `OnShutdown` | `EventHandler` |
| `OnStartup` | `EventHandler` |
| `OnTCPConnect` | [TsgcWSOnTCPConnect](TsgcWSOnTCPConnect.md) |
| `OnUnknownAuthentication` | [TsgcWSUnknownAuthenticationEvent](TsgcWSUnknownAuthenticationEvent.md) |
| `OnUnknownProtocol` | [TsgcWSUnknownProtocolEvent](TsgcWSUnknownProtocolEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool AssignedCS()` | `bool` |
| `void Broadcast(string aMessage, string aChannel, string aProtocol, string Exclude, string Include)` | `void` |
| `void Broadcast(Stream aStream, string aChannel, string aProtocol, string Exclude, string Include, int aSize, TwsStreaming aStreaming)` | `void` |
| `TsgcWSConnectionServer Connections(int aIndex)` | [TsgcWSConnectionServer](TsgcWSConnectionServer.md) |
| `TsgcWSConnectionServer ConnectionsByGUID(string aGuid)` | [TsgcWSConnectionServer](TsgcWSConnectionServer.md) |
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

