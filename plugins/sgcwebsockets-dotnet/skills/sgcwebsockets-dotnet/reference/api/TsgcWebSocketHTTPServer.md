# TsgcWebSocketHTTPServer

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcWSAuthenticationServer_Options Authentication { get; set; }` | [TsgcWSAuthenticationServer_Options](../types/TsgcWSAuthenticationServer_Options.md) |
| `bool AutoStartSession { get; set; }` | `bool` |
| `string Bindings { get; set; }` | `string` |
| `string Charset { get; set; }` | `string` |
| `string DocumentRoot { get; set; }` | `string` |
| `TsgcWSExtensions Extensions { get; set; }` | [TsgcWSExtensions](../types/TsgcWSExtensions.md) |
| `TsgcWSFallBack_Options FallBack { get; set; }` | [TsgcWSFallBack_Options](../types/TsgcWSFallBack_Options.md) |
| `TsgcWSFirewall_Options Firewall { get; set; }` | [TsgcWSFirewall_Options](../types/TsgcWSFirewall_Options.md) |
| `TsgcWSServerGroups Groups { get; }` | [TsgcWSServerGroups](../types/TsgcWSServerGroups.md) |
| `TsgcWSHTTP2Server_Options HTTP2Options { get; set; }` | [TsgcWSHTTP2Server_Options](../types/TsgcWSHTTP2Server_Options.md) |
| `TsgcWSHTTPUploadFiles HTTPUploadFiles { get; set; }` | [TsgcWSHTTPUploadFiles](../types/TsgcWSHTTPUploadFiles.md) |
| `TsgcWSHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSHeartBeat_Options](../types/TsgcWSHeartBeat_Options.md) |
| `string ID { get; set; }` | `string` |
| `TsgcWSIOHandler_Options IOHandlerOptions { get; set; }` | [TsgcWSIOHandler_Options](../types/TsgcWSIOHandler_Options.md) |
| `bool KeepAlive { get; set; }` | `bool` |
| `TsgcWSLoadBalancerServer_Options LoadBalancer { get; set; }` | [TsgcWSLoadBalancerServer_Options](../types/TsgcWSLoadBalancerServer_Options.md) |
| `TsgcTCPLogFile_Options LogFile { get; set; }` | [TsgcTCPLogFile_Options](../types/TsgcTCPLogFile_Options.md) |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `int MaxConnections { get; set; }` | `int` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcWSOptionsServer Options { get; set; }` | [TsgcWSOptionsServer](../types/TsgcWSOptionsServer.md) |
| `int Port { get; set; }` | `int` |
| `TsgcWSQueueOptions QueueOptions { get; set; }` | [TsgcWSQueueOptions](../types/TsgcWSQueueOptions.md) |
| `bool SSL { get; set; }` | `bool` |
| `TsgcTCPSSL_Options SSLOptions { get; set; }` | [TsgcTCPSSL_Options](../types/TsgcTCPSSL_Options.md) |
| `TsgcWSSecurity_Options SecurityOptions { get; set; }` | [TsgcWSSecurity_Options](../types/TsgcWSSecurity_Options.md) |
| `bool SessionState { get; set; }` | `bool` |
| `int SessionTimeOut { get; set; }` | `int` |
| `TsgcWSSpecifications Specifications { get; set; }` | [TsgcWSSpecifications](../types/TsgcWSSpecifications.md) |
| `TsgcTCPKeepAlive_Options TCPKeepAlive { get; set; }` | [TsgcTCPKeepAlive_Options](../types/TsgcTCPKeepAlive_Options.md) |
| `TsgcTCPThrottle Throttle { get; set; }` | [TsgcTCPThrottle](../types/TsgcTCPThrottle.md) |
| `string Version { get; }` | `string` |
| `TsgcTCPWatchDogServer_Options WatchDog { get; set; }` | [TsgcTCPWatchDogServer_Options](../types/TsgcTCPWatchDogServer_Options.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnAfterForwardHTTP` | [TsgcHTTPAfterForwardHTTPEvent](../types/TsgcHTTPAfterForwardHTTPEvent.md) |
| `OnAuthentication` | [TsgcWSAuthenticationEvent](../types/TsgcWSAuthenticationEvent.md) |
| `OnBeforeForwardHTTP` | [TsgcHTTPBeforeForwardHTTPEvent](../types/TsgcHTTPBeforeForwardHTTPEvent.md) |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnCommandGet` | [TsgcHTTPCommandGetEvent](../types/TsgcHTTPCommandGetEvent.md) |
| `OnCommandOther` | [TsgcHTTPCommandGetEvent](../types/TsgcHTTPCommandGetEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](../types/TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHTTPUploadAfterSaveFile` | [TsgcHTTPUploadAfterSaveFileEvent](../types/TsgcHTTPUploadAfterSaveFileEvent.md) |
| `OnHTTPUploadBeforeSaveFile` | [TsgcHTTPUploadBeforeSaveFileEvent](../types/TsgcHTTPUploadBeforeSaveFileEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnLoadBalancerConnect` | [TsgcWSLoadBalancerConnectEvent](../types/TsgcWSLoadBalancerConnectEvent.md) |
| `OnLoadBalancerDisconnect` | [TsgcWSLoadBalancerDisconnectEvent](../types/TsgcWSLoadBalancerDisconnectEvent.md) |
| `OnLoadBalancerError` | [TsgcWSLoadBalancerErrorEvent](../types/TsgcWSLoadBalancerErrorEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnSSLALPNSelect` | [TsgcWSSSLALPNSelectEvent](../types/TsgcWSSSLALPNSelectEvent.md) |
| `OnSessionEnd` | [TsgcHTTPSessionEndEvent](../types/TsgcHTTPSessionEndEvent.md) |
| `OnSessionStart` | [TsgcHTTPSessionStartEvent](../types/TsgcHTTPSessionStartEvent.md) |
| `OnShutdown` | [TsgcWSShutdownEvent](../types/TsgcWSShutdownEvent.md) |
| `OnStartup` | [TsgcWSStartupEvent](../types/TsgcWSStartupEvent.md) |
| `OnTCPConnect` | [TsgcWSTCPConnectEvent](../types/TsgcWSTCPConnectEvent.md) |
| `OnUnknownAuthentication` | [TsgcWSUnknownAuthenticationEvent](../types/TsgcWSUnknownAuthenticationEvent.md) |
| `OnUnknownProtocol` | [TsgcWSUnknownProtocolEvent](../types/TsgcWSUnknownProtocolEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Broadcast(string Message, string Channel, string Protocol, string Exclude, string Include)` | `void` |
| `void Close(string Guid, int CloseCode)` | `void` |
| `int Count()` | `int` |
| `void Disconnect(string Guid, int CloseCode)` | `void` |
| `int Ping(string aText)` | `int` |
| `void ProcessPostStream()` | `void` |
| `void ReStart()` | `void` |
| `void RegisterAPI(TsgcWSAPI API)` | `void` |
| `void RegisterProtocol(string Protocol)` | `void` |
| `void Start()` | `void` |
| `void Stop()` | `void` |
| `void UnRegisterAPI(TsgcWSAPI API)` | `void` |
| `void UnRegisterProtocol(string Protocol)` | `void` |
| `void WriteData(string Guid, string Message)` | `void` |

