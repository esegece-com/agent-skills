# TsgcTCPComponent_Client

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `int BoundPortMax { get; set; }` | `int` |
| `int BoundPortMin { get; set; }` | `int` |
| `int ConnectTimeout { get; set; }` | `int` |
| `string Host { get; set; }` | `string` |
| `string ID { get; set; }` | `string` |
| `TIdIPVersion IPVersion { get; set; }` | [TIdIPVersion](TIdIPVersion.md) |
| `int LingerState { get; set; }` | `int` |
| `TsgcTCPLogFile_Options LogFile { get; set; }` | [TsgcTCPLogFile_Options](TsgcTCPLogFile_Options.md) |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](TwsNotifyEvent.md) |
| `int Port { get; set; }` | `int` |
| `TsgcTCPProxy_Options Proxy { get; set; }` | [TsgcTCPProxy_Options](TsgcTCPProxy_Options.md) |
| `int ReadTimeOut { get; set; }` | `int` |
| `TsgcTCPKeepAlive_Options TCPKeepAlive { get; set; }` | [TsgcTCPKeepAlive_Options](TsgcTCPKeepAlive_Options.md) |
| `bool TLS { get; set; }` | `bool` |
| `TsgcTCPTLS_Options TLSOptions { get; set; }` | [TsgcTCPTLS_Options](TsgcTCPTLS_Options.md) |
| `TsgcTCPThrottle Throttle { get; set; }` | [TsgcTCPThrottle](TsgcTCPThrottle.md) |
| `string URL { get; set; }` | `string` |
| `string Version { get; }` | `string` |
| `TsgcTCPWatchDogClient_Options WatchDog { get; set; }` | [TsgcTCPWatchDogClient_Options](TsgcTCPWatchDogClient_Options.md) |
| `int WriteTimeOut { get; set; }` | `int` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeConnect` | [TsgcWSBeforeConnectEvent](TsgcWSBeforeConnectEvent.md) |
| `OnBeforeDisconnect` | [TsgcWSBeforeDisconnectEvent](TsgcWSBeforeDisconnectEvent.md) |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](TsgcWSBeforeHeartBeatEvent.md) |
| `OnBeforeWatchDog` | [TsgcWSBeforeWatchDogEvent](TsgcWSBeforeWatchDogEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](TsgcWSHandshakeEvent.md) |
| `OnLoadBalancerError` | [TsgcWSLoadBalancerErrorEvent](TsgcWSLoadBalancerErrorEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](TsgcWSMessageEvent.md) |
| `OnRedirect` | [TsgcWSRedirectEvent](TsgcWSRedirectEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddTCPEndOfFrame(byte aByte)` | `void` |
| `void ClearTCPEndOfFrame()` | `void` |
| `void Connect(int aTimeout)` | `void` |
| `void Disconnect(int aTimeout)` | `void` |
| `void Ping(string aMessage)` | `void` |
| `void RegisterAPI(TsgcWSAPI API)` | `void` |
| `void RegisterProtocol(TsgcWSProtocol Protocol)` | `void` |
| `void Start()` | `void` |
| `void Stop()` | `void` |
| `void UnRegisterAPI(TsgcWSAPI API)` | `void` |
| `void UnRegisterProtocol(TsgcWSProtocol Protocol)` | `void` |

