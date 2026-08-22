# TsgcTCPComponent

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string ID { get; set; }` | `string` |
| `TsgcTCPLogFile_Options LogFile { get; set; }` | [TsgcTCPLogFile_Options](TsgcTCPLogFile_Options.md) |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](TwsNotifyEvent.md) |
| `TsgcTCPKeepAlive_Options TCPKeepAlive { get; set; }` | [TsgcTCPKeepAlive_Options](TsgcTCPKeepAlive_Options.md) |
| `TsgcTCPThrottle Throttle { get; set; }` | [TsgcTCPThrottle](TsgcTCPThrottle.md) |
| `string Version { get; }` | `string` |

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

## Methods

| Method | Returns |
| --- | --- |
| `void RegisterAPI(TsgcWSAPI API)` | `void` |
| `void RegisterProtocol(TsgcWSProtocol Protocol)` | `void` |
| `void UnRegisterAPI(TsgcWSAPI API)` | `void` |
| `void UnRegisterProtocol(TsgcWSProtocol Protocol)` | `void` |

