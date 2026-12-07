# TsgcWSAPI_Forex

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool AutoReconnect { get; set; }` | `bool` |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `long ClientAccountId { get; set; }` | `long` |
| `TsgcWSForexCredentials Credentials { get; set; }` | [TsgcWSForexCredentials](../types/TsgcWSForexCredentials.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcHTTP_API_Forex REST_API { get; set; }` | [TsgcHTTP_API_Forex](../types/TsgcHTTP_API_Forex.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `string SessionToken { get; }` | `string` |
| `TsgcWSAPIThrottle_Options Throttle { get; set; }` | [TsgcWSAPIThrottle_Options](../types/TsgcWSAPIThrottle_Options.md) |
| `long TradingAccountId { get; set; }` | `long` |
| `string URL { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnForexAccountMargin` | [TsgcWSForexMarginEvent](../types/TsgcWSForexMarginEvent.md) |
| `OnForexConnect` | [TsgcWSForexConnectEvent](../types/TsgcWSForexConnectEvent.md) |
| `OnForexDisconnect` | [TsgcWSForexDisconnectEvent](../types/TsgcWSForexDisconnectEvent.md) |
| `OnForexException` | [TsgcWSForexExceptionEvent](../types/TsgcWSForexExceptionEvent.md) |
| `OnForexOrderUpdate` | [TsgcWSForexOrderUpdateEvent](../types/TsgcWSForexOrderUpdateEvent.md) |
| `OnForexPositionUpdate` | [TsgcWSForexPositionUpdateEvent](../types/TsgcWSForexPositionUpdateEvent.md) |
| `OnForexPriceTick` | [TsgcWSForexPriceTickEvent](../types/TsgcWSForexPriceTickEvent.md) |
| `OnForexQuote` | [TsgcWSForexQuoteEvent](../types/TsgcWSForexQuoteEvent.md) |
| `OnForexSubscribe` | [TsgcWSForexSubscribeEvent](../types/TsgcWSForexSubscribeEvent.md) |
| `OnForexUnsubscribe` | [TsgcWSForexUnsubscribeEvent](../types/TsgcWSForexUnsubscribeEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `string CancelOrder(long aOrderId, long aTradingAccountId, long aMarketId)` | `string` |
| `string CancelOrder(TsgcHTTPForexCancelOrder aRequest)` | `string` |
| `void Connect()` | `void` |
| `void Disconnect()` | `void` |
| `void Dispose()` | `void` |
| `bool DoKeepAlive()` | `bool` |
| `bool IsWatching(long aMarketId)` | `bool` |
| `string NewStopLimitOrder(TsgcHTTPForexStopLimitOrder aOrder)` | `string` |
| `string NewTradeOrder(long aMarketId, long aTradingAccountId, string aDirection, double aQuantity, double aBidPrice, double aOfferPrice, string aAuditId)` | `string` |
| `string NewTradeOrder(TsgcHTTPForexTradeOrder aOrder)` | `string` |
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void UnwatchMarket(long aMarketId)` | `void` |
| `string UpdateStopLimitOrder(TsgcHTTPForexStopLimitOrder aOrder)` | `string` |
| `string UpdateTradeOrder(TsgcHTTPForexTradeOrder aOrder)` | `string` |
| `void WatchMarket(long aMarketId)` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

