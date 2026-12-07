# TsgcWSAPI_Bitstamp

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSBitstamp_Options Bitstamp { get; set; }` | [TsgcWSBitstamp_Options](../types/TsgcWSBitstamp_Options.md) |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcHTTP_API_Bitstamp_Rest REST_API { get; set; }` | [TsgcHTTP_API_Bitstamp_Rest](../types/TsgcHTTP_API_Bitstamp_Rest.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `TsgcWSAPIThrottle_Options Throttle { get; set; }` | [TsgcWSAPIThrottle_Options](../types/TsgcWSAPIThrottle_Options.md) |
| `string URL { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnBitstampHTTPException` | [TsgcWSBitstampHTTPExceptionEvent](../types/TsgcWSBitstampHTTPExceptionEvent.md) |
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
| `void Dispose()` | `void` |
| `bool DoKeepAlive()` | `bool` |
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void SubscribeLiveDetailOrderBook(string aCurrencyPair)` | `void` |
| `void SubscribeLiveFullOrderBook(string aCurrencyPair)` | `void` |
| `void SubscribeLiveOrderBook(string aCurrencyPair)` | `void` |
| `void SubscribeLiveOrders(string aCurrencyPair)` | `void` |
| `void SubscribeLiveTicker(string aCurrencyPair)` | `void` |
| `void SubscribeMyOrders(string aCurrencyPair)` | `void` |
| `void SubscribeMyTrades(string aCurrencyPair)` | `void` |
| `void UnSubscribeLiveDetailOrderBook(string aCurrencyPair)` | `void` |
| `void UnSubscribeLiveFullOrderBook(string aCurrencyPair)` | `void` |
| `void UnSubscribeLiveOrderBook(string aCurrencyPair)` | `void` |
| `void UnSubscribeLiveOrders(string aCurrencyPair)` | `void` |
| `void UnSubscribeLiveTicker(string aCurrencyPair)` | `void` |
| `void UnSubscribeMyOrders(string aCurrencyPair)` | `void` |
| `void UnSubscribeMyTrades(string aCurrencyPair)` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

