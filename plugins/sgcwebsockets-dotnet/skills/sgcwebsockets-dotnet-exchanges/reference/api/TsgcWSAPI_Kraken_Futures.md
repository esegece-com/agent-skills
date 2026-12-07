# TsgcWSAPI_Kraken_Futures

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `string FormatCurrency { get; set; }` | `string` |
| `TsgcWSKrakenFutures_Options Kraken { get; set; }` | [TsgcWSKrakenFutures_Options](../types/TsgcWSKrakenFutures_Options.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcHTTP_API_Kraken_Futures_Rest REST_API { get; set; }` | [TsgcHTTP_API_Kraken_Futures_Rest](../types/TsgcHTTP_API_Kraken_Futures_Rest.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `TsgcWSAPIThrottle_Options Throttle { get; set; }` | [TsgcWSAPIThrottle_Options](../types/TsgcWSAPIThrottle_Options.md) |
| `string URL { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnKrakenData` | [TsgcWSKrakenDataEvent](../types/TsgcWSKrakenDataEvent.md) |
| `OnKrakenFuturesConnect` | [TsgcWSKrakenFuturesConnectEvent](../types/TsgcWSKrakenFuturesConnectEvent.md) |
| `OnKrakenFuturesError` | [TsgcWSKrakenFuturesErrorEvent](../types/TsgcWSKrakenFuturesErrorEvent.md) |
| `OnKrakenFuturesSubscribed` | [TsgcWSKrakenFuturesSubscribedEvent](../types/TsgcWSKrakenFuturesSubscribedEvent.md) |
| `OnKrakenFuturesUnSubscribed` | [TsgcWSKrakenFuturesUnSubscribedEvent](../types/TsgcWSKrakenFuturesUnSubscribedEvent.md) |
| `OnKrakenHTTPException` | [TsgcWSKrakenHTTPExceptionEvent](../types/TsgcWSKrakenHTTPExceptionEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `bool DoKeepAlive()` | `bool` |
| `void Ping()` | `void` |
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void SubscribeAccountBalanceAndMargins()` | `void` |
| `void SubscribeAccountLog()` | `void` |
| `void SubscribeBook(string[] aProductIds)` | `void` |
| `void SubscribeFills()` | `void` |
| `void SubscribeHeartbeat()` | `void` |
| `void SubscribeNotifications()` | `void` |
| `void SubscribeOpenOrders()` | `void` |
| `void SubscribeOpenOrdersVerbose()` | `void` |
| `void SubscribeOpenPositions()` | `void` |
| `void SubscribeTicker(string[] aProductIds)` | `void` |
| `void SubscribeTickerLite(string[] aProductIds)` | `void` |
| `void SubscribeTrade(string[] aProductIds)` | `void` |
| `void UnSubscribeAccountBalanceAndMargins()` | `void` |
| `void UnSubscribeAccountLog()` | `void` |
| `void UnSubscribeBook(string[] aProductIds)` | `void` |
| `void UnSubscribeFills()` | `void` |
| `void UnSubscribeHeartbeat()` | `void` |
| `void UnSubscribeNotifications()` | `void` |
| `void UnSubscribeOpenOrders()` | `void` |
| `void UnSubscribeOpenOrdersVerbose()` | `void` |
| `void UnSubscribeOpenPositions()` | `void` |
| `void UnSubscribeTicker(string[] aProductIds)` | `void` |
| `void UnSubscribeTickerLite(string[] aProductIds)` | `void` |
| `void UnSubscribeTrade(string[] aProductIds)` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

