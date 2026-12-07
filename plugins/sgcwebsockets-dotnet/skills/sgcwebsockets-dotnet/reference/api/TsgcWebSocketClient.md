# TsgcWebSocketClient

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcWSAuthenticationClient_Options Authentication { get; set; }` | [TsgcWSAuthenticationClient_Options](../types/TsgcWSAuthenticationClient_Options.md) |
| `string BoundIP { get; set; }` | `string` |
| `int BoundPort { get; set; }` | `int` |
| `int BoundPortMax { get; set; }` | `int` |
| `int BoundPortMin { get; set; }` | `int` |
| `int ConnectTimeout { get; set; }` | `int` |
| `TsgcWSConnection Connection { get; }` | [TsgcWSConnection](../types/TsgcWSConnection.md) |
| `bool DisableCS { get; set; }` | `bool` |
| `TsgcWSExtensions Extensions { get; set; }` | [TsgcWSExtensions](../types/TsgcWSExtensions.md) |
| `bool FreeConnectionOnDestroy { get; set; }` | `bool` |
| `TsgcWSHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSHeartBeat_Options](../types/TsgcWSHeartBeat_Options.md) |
| `string Host { get; set; }` | `string` |
| `TwsIPVersion IPVersion { get; set; }` | [TwsIPVersion](../types/TwsIPVersion.md) |
| `string LastError { get; }` | `string` |
| `int LingerState { get; set; }` | `int` |
| `TsgcWSLoadBalancerClient_Options LoadBalancer { get; set; }` | [TsgcWSLoadBalancerClient_Options](../types/TsgcWSLoadBalancerClient_Options.md) |
| `TsgcWSLogFile LogFile { get; set; }` | [TsgcWSLogFile](../types/TsgcWSLogFile.md) |
| `long MaxMessageSize { get; set; }` | `long` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcWSOptionsClient Options { get; set; }` | [TsgcWSOptionsClient](../types/TsgcWSOptionsClient.md) |
| `int Port { get; set; }` | `int` |
| `string Protocol { get; }` | `string` |
| `TsgcWSProxy_Options Proxy { get; set; }` | [TsgcWSProxy_Options](../types/TsgcWSProxy_Options.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcWSQueueClient_Options QueueOptions { get; set; }` | [TsgcWSQueueClient_Options](../types/TsgcWSQueueClient_Options.md) |
| `int ReadTimeout { get; set; }` | `int` |
| `TsgcWSSpecifications Specifications { get; set; }` | [TsgcWSSpecifications](../types/TsgcWSSpecifications.md) |
| `TsgcTCPKeepAlive TCPKeepAlive { get; set; }` | [TsgcTCPKeepAlive](../types/TsgcTCPKeepAlive.md) |
| `bool TLS { get; set; }` | `bool` |
| `TsgcWSTLS_Options TLSOptions { get; set; }` | [TsgcWSTLS_Options](../types/TsgcWSTLS_Options.md) |
| `TsgcWSThrottle Throttle { get; set; }` | [TsgcWSThrottle](../types/TsgcWSThrottle.md) |
| `string URL { set; }` | `string` |
| `bool UseNagle { get; set; }` | `bool` |
| `string Version { get; }` | `string` |
| `TsgcWSWatchDogClient_Options WatchDog { get; set; }` | [TsgcWSWatchDogClient_Options](../types/TsgcWSWatchDogClient_Options.md) |
| `int WriteTimeout { get; set; }` | `int` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeConnect` | [TsgcWSOnBeforeConnectEvent](../types/TsgcWSOnBeforeConnectEvent.md) |
| `OnBeforeHeartBeat` | [TsgcWSOnBeforeHeartBeatEvent](../types/TsgcWSOnBeforeHeartBeatEvent.md) |
| `OnBeforeWatchDog` | [TsgcWSOnBeforeWatchDogEvent](../types/TsgcWSOnBeforeWatchDogEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnLoadBalancerError` | [TsgcWSLoadBalancerErrorEvent](../types/TsgcWSLoadBalancerErrorEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSChannelVerifyPeer` | [TsgcSChannelOnVerifyPeerEvent](../types/TsgcSChannelOnVerifyPeerEvent.md) |
| `OnSSLAfterCreateHandler` | [TsgcWSOnSSLAfterCreateHandler](../types/TsgcWSOnSSLAfterCreateHandler.md) |
| `OnSSLGetHandler` | [TsgcWSOnSSLGetHandler](../types/TsgcWSOnSSLGetHandler.md) |
| `OnSSLVerifyPeer` | [TsgcOnSSLVerifyPeer](../types/TsgcOnSSLVerifyPeer.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool AssignedCS()` | `bool` |
| `bool Connect(int aTimeout)` | `bool` |
| `bool Connect(out string aError, int aTimeout)` | `bool` |
| `bool Connected()` | `bool` |
| `bool Disconnect(int aTimeout)` | `bool` |
| `void Dispose()` | `void` |
| `void EnterCS()` | `void` |
| `void LeaveCS()` | `void` |
| `void Ping(string aText)` | `void` |
| `bool Ping(int aTimeout, string aText)` | `bool` |
| `void QueueClear()` | `void` |
| `void RegisterAPI(TsgcWSAPI_client aObject)` | `void` |
| `void RegisterProtocol(TsgcWSProtocol aObject)` | `void` |
| `void RegisterProtocol(string aProtocol)` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void Start()` | `void` |
| `void Stop()` | `void` |
| `void UnRegisterAPI(TsgcWSAPI_client aObject)` | `void` |
| `void UnRegisterProtocol(TsgcWSProtocol aObject)` | `void` |
| `void UnRegisterProtocol(string aProtocol)` | `void` |
| `string WriteAndWaitData(string aText, int aTimeout)` | `string` |
| `Stream WriteAndWaitData(Stream aStream, int aSize, TwsStreaming aStreaming, int aTimeout)` | `Stream` |
| `void WriteData(string aText, int aSize, TwsStreaming aStreaming)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

