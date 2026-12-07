# TsgcWSComponent_WSClient

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `string BoundIP { get; set; }` | `string` |
| `int BoundPort { get; set; }` | `int` |
| `int BoundPortMax { get; set; }` | `int` |
| `int BoundPortMin { get; set; }` | `int` |
| `TsgcWSExtensions Extensions { get; set; }` | [TsgcWSExtensions](TsgcWSExtensions.md) |
| `bool FreeConnectionOnDestroy { get; set; }` | `bool` |
| `TsgcWSHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSHeartBeat_Options](TsgcWSHeartBeat_Options.md) |
| `string Host { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `TsgcWSLogFile LogFile { get; set; }` | [TsgcWSLogFile](TsgcWSLogFile.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](TwsNotifyEvent.md) |
| `int Port { get; set; }` | `int` |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcWSSpecifications Specifications { get; set; }` | [TsgcWSSpecifications](TsgcWSSpecifications.md) |
| `TsgcTCPKeepAlive TCPKeepAlive { get; set; }` | [TsgcTCPKeepAlive](TsgcTCPKeepAlive.md) |
| `bool TLS { get; set; }` | `bool` |
| `TsgcWSTLS_Options TLSOptions { get; set; }` | [TsgcWSTLS_Options](TsgcWSTLS_Options.md) |
| `string URL { set; }` | `string` |
| `TsgcWSWatchDogClient_Options WatchDog { get; set; }` | [TsgcWSWatchDogClient_Options](TsgcWSWatchDogClient_Options.md) |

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

## Methods

| Method | Returns |
| --- | --- |
| `bool AssignedCS()` | `bool` |
| `void Dispose()` | `void` |
| `void EnterCS()` | `void` |
| `void LeaveCS()` | `void` |
| `void QueueClear()` | `void` |
| `void RegisterAPI(TsgcWSAPI_client aObject)` | `void` |
| `void RegisterProtocol(TsgcWSProtocol aObject)` | `void` |
| `void RegisterProtocol(string aProtocol)` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void UnRegisterAPI(TsgcWSAPI_client aObject)` | `void` |
| `void UnRegisterProtocol(TsgcWSProtocol aObject)` | `void` |
| `void UnRegisterProtocol(string aProtocol)` | `void` |
| `string WriteAndWaitData(string aText, int aTimeout)` | `string` |
| `Stream WriteAndWaitData(Stream aStream, int aSize, TwsStreaming aStreaming, int aTimeout)` | `Stream` |
| `void WriteData(string aText, int aSize, TwsStreaming aStreaming)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

