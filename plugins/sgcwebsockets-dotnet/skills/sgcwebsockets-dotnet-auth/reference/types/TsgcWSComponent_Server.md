# TsgcWSComponent_Server

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSExtensions Extensions { get; set; }` | [TsgcWSExtensions](TsgcWSExtensions.md) |
| `TsgcWSHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSHeartBeat_Options](TsgcWSHeartBeat_Options.md) |
| `string LastError { get; }` | `string` |
| `TsgcWSLogFile LogFile { get; set; }` | [TsgcWSLogFile](TsgcWSLogFile.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](TwsNotifyEvent.md) |
| `TsgcWSOptimization_Options Optimizations { get; set; }` | [TsgcWSOptimization_Options](TsgcWSOptimization_Options.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcWSSpecifications Specifications { get; set; }` | [TsgcWSSpecifications](TsgcWSSpecifications.md) |
| `TsgcTCPKeepAlive TCPKeepAlive { get; set; }` | [TsgcTCPKeepAlive](TsgcTCPKeepAlive.md) |
| `TsgcWSWatchDogServer_Options WatchDog { get; set; }` | [TsgcWSWatchDogServer_Options](TsgcWSWatchDogServer_Options.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](TsgcWSHandshakeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](TsgcWSSendBufferFullEvent.md) |
| `OnUnknownProtocol` | [TsgcWSUnknownProtocolEvent](TsgcWSUnknownProtocolEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `bool AssignedCS()` | `bool` |
| `void Broadcast(string aMessage, string aChannel, string aProtocol, string Exclude, string Include)` | `void` |
| `void Broadcast(Stream aStream, string aChannel, string aProtocol, string Exclude, string Include, int aSize, TwsStreaming aStreaming)` | `void` |
| `void Dispose()` | `void` |
| `void EnterCS()` | `void` |
| `void LeaveCS()` | `void` |
| `IReadOnlyList<TsgcWSConnection> LockList()` | `IReadOnlyList<TsgcWSConnection>` |
| `void QueueClear()` | `void` |
| `void RegisterProtocol(TsgcWSProtocol aObject)` | `void` |
| `void RegisterProtocol(string aProtocol)` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void UnLockList()` | `void` |
| `void UnRegisterProtocol(TsgcWSProtocol aObject)` | `void` |
| `void UnRegisterProtocol(string aProtocol)` | `void` |
| `bool WriteData(string aGuid, string aMessage)` | `bool` |
| `bool WriteData(string aGuid, Stream aStream, int aSize, TwsStreaming aStreaming)` | `bool` |

