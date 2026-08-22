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
| `int BoundPortMax { get; set; }` | `int` |
| `int BoundPortMin { get; set; }` | `int` |
| `int ConnectTimeout { get; set; }` | `int` |
| `TsgcWSExtensions Extensions { get; set; }` | [TsgcWSExtensions](../types/TsgcWSExtensions.md) |
| `TsgcWSHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSHeartBeat_Options](../types/TsgcWSHeartBeat_Options.md) |
| `string Host { get; set; }` | `string` |
| `string ID { get; set; }` | `string` |
| `TIdIPVersion IPVersion { get; set; }` | [TIdIPVersion](../types/TIdIPVersion.md) |
| `int LingerState { get; set; }` | `int` |
| `TsgcWSLoadBalancerClient_Options LoadBalancer { get; set; }` | [TsgcWSLoadBalancerClient_Options](../types/TsgcWSLoadBalancerClient_Options.md) |
| `TsgcTCPLogFile_Options LogFile { get; set; }` | [TsgcTCPLogFile_Options](../types/TsgcTCPLogFile_Options.md) |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcWSOptionsClient Options { get; set; }` | [TsgcWSOptionsClient](../types/TsgcWSOptionsClient.md) |
| `int Port { get; set; }` | `int` |
| `TsgcTCPProxy_Options Proxy { get; set; }` | [TsgcTCPProxy_Options](../types/TsgcTCPProxy_Options.md) |
| `TsgcWSQueueOptions QueueOptions { get; set; }` | [TsgcWSQueueOptions](../types/TsgcWSQueueOptions.md) |
| `int ReadTimeOut { get; set; }` | `int` |
| `TsgcWSSpecifications Specifications { get; set; }` | [TsgcWSSpecifications](../types/TsgcWSSpecifications.md) |
| `TsgcTCPKeepAlive_Options TCPKeepAlive { get; set; }` | [TsgcTCPKeepAlive_Options](../types/TsgcTCPKeepAlive_Options.md) |
| `bool TLS { get; set; }` | `bool` |
| `TsgcTCPTLS_Options TLSOptions { get; set; }` | [TsgcTCPTLS_Options](../types/TsgcTCPTLS_Options.md) |
| `TsgcTCPThrottle Throttle { get; set; }` | [TsgcTCPThrottle](../types/TsgcTCPThrottle.md) |
| `string URL { get; set; }` | `string` |
| `string Version { get; }` | `string` |
| `TsgcTCPWatchDogClient_Options WatchDog { get; set; }` | [TsgcTCPWatchDogClient_Options](../types/TsgcTCPWatchDogClient_Options.md) |
| `int WriteTimeOut { get; set; }` | `int` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeConnect` | [TsgcWSBeforeConnectEvent](../types/TsgcWSBeforeConnectEvent.md) |
| `OnBeforeDisconnect` | [TsgcWSBeforeDisconnectEvent](../types/TsgcWSBeforeDisconnectEvent.md) |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBeforeWatchDog` | [TsgcWSBeforeWatchDogEvent](../types/TsgcWSBeforeWatchDogEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](../types/TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnLoadBalancerError` | [TsgcWSLoadBalancerErrorEvent](../types/TsgcWSLoadBalancerErrorEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnRedirect` | [TsgcWSRedirectEvent](../types/TsgcWSRedirectEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddTCPEndOfFrame(byte aByte)` | `void` |
| `void ClearTCPEndOfFrame()` | `void` |
| `void Connect(int aTimeout)` | `void` |
| `void Disconnect(int aTimeout)` | `void` |
| `void Ping(string aMessage)` | `void` |
| `void RegisterAPI(TsgcWSAPI API)` | `void` |
| `void RegisterProtocol(string Protocol)` | `void` |
| `void Start()` | `void` |
| `void Stop()` | `void` |
| `void UnRegisterAPI(TsgcWSAPI API)` | `void` |
| `void UnRegisterProtocol(string Protocol)` | `void` |
| `void WriteData(string Text)` | `void` |

