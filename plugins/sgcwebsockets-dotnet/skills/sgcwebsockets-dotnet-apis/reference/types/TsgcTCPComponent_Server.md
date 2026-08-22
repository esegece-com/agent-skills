# TsgcTCPComponent_Server

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `string Bindings { get; set; }` | `string` |
| `string ID { get; set; }` | `string` |
| `TsgcTCPLogFile_Options LogFile { get; set; }` | [TsgcTCPLogFile_Options](TsgcTCPLogFile_Options.md) |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `int MaxConnections { get; set; }` | `int` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](TwsNotifyEvent.md) |
| `int Port { get; set; }` | `int` |
| `bool SSL { get; set; }` | `bool` |
| `TsgcTCPSSL_Options SSLOptions { get; set; }` | [TsgcTCPSSL_Options](TsgcTCPSSL_Options.md) |
| `TsgcTCPKeepAlive_Options TCPKeepAlive { get; set; }` | [TsgcTCPKeepAlive_Options](TsgcTCPKeepAlive_Options.md) |
| `TsgcTCPThrottle Throttle { get; set; }` | [TsgcTCPThrottle](TsgcTCPThrottle.md) |
| `string Version { get; }` | `string` |
| `TsgcTCPWatchDogServer_Options WatchDog { get; set; }` | [TsgcTCPWatchDogServer_Options](TsgcTCPWatchDogServer_Options.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](TsgcWSHandshakeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](TsgcWSMessageEvent.md) |
| `OnSSLALPNSelect` | [TsgcWSSSLALPNSelectEvent](TsgcWSSSLALPNSelectEvent.md) |
| `OnShutdown` | [TsgcWSShutdownEvent](TsgcWSShutdownEvent.md) |
| `OnStartup` | [TsgcWSStartupEvent](TsgcWSStartupEvent.md) |
| `OnTCPConnect` | [TsgcWSTCPConnectEvent](TsgcWSTCPConnectEvent.md) |
| `OnUnknownProtocol` | [TsgcWSUnknownProtocolEvent](TsgcWSUnknownProtocolEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Broadcast(string Message, string Channel, string Protocol, string Exclude, string Include)` | `void` |
| `void Close(string Guid, int CloseCode)` | `void` |
| `void Disconnect(string Guid, int CloseCode)` | `void` |
| `void ReStart()` | `void` |
| `void RegisterAPI(TsgcWSAPI API)` | `void` |
| `void RegisterProtocol(TsgcWSProtocol Protocol)` | `void` |
| `void Start()` | `void` |
| `void Stop()` | `void` |
| `void UnRegisterAPI(TsgcWSAPI API)` | `void` |
| `void UnRegisterProtocol(TsgcWSProtocol Protocol)` | `void` |
| `void WriteData(string Guid, string Message)` | `void` |

