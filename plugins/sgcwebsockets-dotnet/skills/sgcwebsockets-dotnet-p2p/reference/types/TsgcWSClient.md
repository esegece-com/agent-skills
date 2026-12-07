# TsgcWSClient

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcWSAuthenticationClient_Options Authentication { get; set; }` | `TsgcWSAuthenticationClient_Options` |
| `string BoundIP { get; set; }` | `string` |
| `int BoundPort { get; set; }` | `int` |
| `int BoundPortMax { get; set; }` | `int` |
| `int BoundPortMin { get; set; }` | `int` |
| `int ConnectTimeout { get; set; }` | `int` |
| `TsgcWSConnection Connection { get; }` | [TsgcWSConnection](TsgcWSConnection.md) |
| `bool DisableCS { get; set; }` | `bool` |
| `TsgcWSExtensions Extensions { get; set; }` | [TsgcWSExtensions](TsgcWSExtensions.md) |
| `bool FreeConnectionOnDestroy { get; set; }` | `bool` |
| `TsgcWSHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSHeartBeat_Options](TsgcWSHeartBeat_Options.md) |
| `string Host { get; set; }` | `string` |
| `TwsIPVersion IPVersion { get; set; }` | [TwsIPVersion](TwsIPVersion.md) |
| `string LastError { get; }` | `string` |
| `int LingerState { get; set; }` | `int` |
| `TsgcWSLoadBalancerClient_Options LoadBalancer { get; set; }` | `TsgcWSLoadBalancerClient_Options` |
| `TsgcWSLogFile LogFile { get; set; }` | [TsgcWSLogFile](TsgcWSLogFile.md) |
| `long MaxMessageSize { get; set; }` | `long` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](TwsNotifyEvent.md) |
| `TsgcWSOptionsClient Options { get; set; }` | `TsgcWSOptionsClient` |
| `int Port { get; set; }` | `int` |
| `string Protocol { get; }` | `string` |
| `TsgcWSProxy_Options Proxy { get; set; }` | `TsgcWSProxy_Options` |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcWSQueueClient_Options QueueOptions { get; set; }` | `TsgcWSQueueClient_Options` |
| `int ReadTimeout { get; set; }` | `int` |
| `TsgcWSSpecifications Specifications { get; set; }` | [TsgcWSSpecifications](TsgcWSSpecifications.md) |
| `TsgcTCPKeepAlive TCPKeepAlive { get; set; }` | [TsgcTCPKeepAlive](TsgcTCPKeepAlive.md) |
| `bool TLS { get; set; }` | `bool` |
| `TsgcWSTLS_Options TLSOptions { get; set; }` | `TsgcWSTLS_Options` |
| `TsgcWSThrottle Throttle { get; set; }` | `TsgcWSThrottle` |
| `string URL { set; }` | `string` |
| `bool UseNagle { get; set; }` | `bool` |
| `string Version { get; }` | `string` |
| `TsgcWSWatchDogClient_Options WatchDog { get; set; }` | `TsgcWSWatchDogClient_Options` |
| `int WriteTimeout { get; set; }` | `int` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeConnect` | `TsgcWSOnBeforeConnectEvent` |
| `OnBeforeHeartBeat` | `TsgcWSOnBeforeHeartBeatEvent` |
| `OnBeforeWatchDog` | `TsgcWSOnBeforeWatchDogEvent` |
| `OnBinary` | [TsgcWSBinaryEvent](TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](TsgcWSHandshakeEvent.md) |
| `OnLoadBalancerError` | `TsgcWSLoadBalancerErrorEvent` |
| `OnMessage` | [TsgcWSMessageEvent](TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](TsgcWSQueueDrainedEvent.md) |
| `OnSChannelVerifyPeer` | `TsgcSChannelOnVerifyPeerEvent` |
| `OnSSLAfterCreateHandler` | `TsgcWSOnSSLAfterCreateHandler` |
| `OnSSLGetHandler` | `TsgcWSOnSSLGetHandler` |
| `OnSSLVerifyPeer` | `TsgcOnSSLVerifyPeer` |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](TsgcWSSendBufferFullEvent.md) |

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

