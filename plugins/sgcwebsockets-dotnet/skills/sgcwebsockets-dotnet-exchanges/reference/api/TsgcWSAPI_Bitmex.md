# TsgcWSAPI_Bitmex

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSBitmex_Options Bitmex { get; set; }` | [TsgcWSBitmex_Options](../types/TsgcWSBitmex_Options.md) |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcHTTP_API_Bitmex_Rest REST_API { get; set; }` | [TsgcHTTP_API_Bitmex_Rest](../types/TsgcHTTP_API_Bitmex_Rest.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `TsgcWSAPIThrottle_Options Throttle { get; set; }` | [TsgcWSAPIThrottle_Options](../types/TsgcWSAPIThrottle_Options.md) |
| `string URL { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnBitmexAuthenticated` | [TsgcWSBitmexAuthenticatedEvent](../types/TsgcWSBitmexAuthenticatedEvent.md) |
| `OnBitmexConnect` | [TsgcWSBitmexConnectEvent](../types/TsgcWSBitmexConnectEvent.md) |
| `OnBitmexError` | [TsgcWSBitmexErrorEvent](../types/TsgcWSBitmexErrorEvent.md) |
| `OnBitmexHTTPException` | [TsgcWSBitmexHTTPExceptionEvent](../types/TsgcWSBitmexHTTPExceptionEvent.md) |
| `OnBitmexMessage` | [TsgcWSBitmexMessageEvent](../types/TsgcWSBitmexMessageEvent.md) |
| `OnBitmexSubscribed` | [TsgcWSBitmexSubscribedEvent](../types/TsgcWSBitmexSubscribedEvent.md) |
| `OnBitmexUnsubscribed` | [TsgcWSBitmexUnsubscribedEvent](../types/TsgcWSBitmexUnsubscribedEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Authenticate()` | `void` |
| `void CancelAllAfter(int aTimeout)` | `void` |
| `void Dispose()` | `void` |
| `bool DoKeepAlive()` | `bool` |
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void Subscribe(TwsBitmexTopics aTopic, string aSymbol)` | `void` |
| `void Unsubscribe(TwsBitmexTopics aTopic, string aSymbol)` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

