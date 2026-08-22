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
| `long ClientAccountId { get; set; }` | `long` |
| `TsgcWSForexCredentials Credentials { get; }` | [TsgcWSForexCredentials](../types/TsgcWSForexCredentials.md) |
| `string LIB_ID { get; }` | `string` |
| `TsgcHTTP_API_Forex REST_API { get; }` | [TsgcHTTP_API_Forex](../types/TsgcHTTP_API_Forex.md) |
| `string SessionToken { get; }` | `string` |
| `long TradingAccountId { get; set; }` | `long` |

## Events

| Event | Handler |
| --- | --- |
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

## Methods

| Method | Returns |
| --- | --- |
| `string CancelOrder(long aOrderId, long aTradingAccountId, long aMarketId)` | `string` |
| `void Connect()` | `void` |
| `void Disconnect()` | `void` |
| `void Dispose()` | `void` |
| `bool IsWatching(long aMarketId)` | `bool` |
| `string NewStopLimitOrder(TsgcHTTPForexStopLimitOrder aOrder)` | `string` |
| `string NewTradeOrder(long aMarketId, long aTradingAccountId, string aDirection, double aQuantity, double aBidPrice, double aOfferPrice, string aAuditId)` | `string` |
| `void SubscribeInfrastructure()` | `void` |
| `void UnwatchMarket(long aMarketId)` | `void` |
| `string UpdateStopLimitOrder(TsgcHTTPForexStopLimitOrder aOrder)` | `string` |
| `string UpdateTradeOrder(TsgcHTTPForexTradeOrder aOrder)` | `string` |
| `void WatchMarket(long aMarketId)` | `void` |

