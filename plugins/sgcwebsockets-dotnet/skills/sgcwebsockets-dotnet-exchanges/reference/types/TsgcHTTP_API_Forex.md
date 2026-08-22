# TsgcHTTP_API_Forex

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcHTTPForex_Options Options { get; }` | [TsgcHTTPForex_Options](TsgcHTTPForex_Options.md) |
| `TsgcHTTPForex_SessionInfo SessionInfo { get; }` | [TsgcHTTPForex_SessionInfo](TsgcHTTPForex_SessionInfo.md) |
| `string SessionToken { get; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `string CancelOrder(long aOrderId, long aTradingAccountId, long aMarketId)` | `string` |
| `string FullSearchWithTags(string aQuery, int aMaxResults)` | `string` |
| `string GetClientAndTradingAccount()` | `string` |
| `string GetMarketInformation(long aMarketId)` | `string` |
| `string GetOrder(long aOrderId)` | `string` |
| `string GetPriceBars(long aMarketId, string aInterval, int aSpan, int aPriceBars)` | `string` |
| `string GetPriceTicks(long aMarketId, int aPriceTicks)` | `string` |
| `string GetServiceStatus()` | `string` |
| `string ListActiveStopLimitOrders(long aTradingAccountId)` | `string` |
| `string ListCfdMarkets(string aSearchByMarketName, int aMaxResults)` | `string` |
| `string ListOpenPositions(long aTradingAccountId)` | `string` |
| `string ListStopLimitOrderHistory(long aTradingAccountId, int aMaxResults)` | `string` |
| `string ListTradeHistory(long aTradingAccountId, int aMaxResults)` | `string` |
| `bool LogOff()` | `bool` |
| `string LogOn(string aUserName, string aPassword, string aAppKey)` | `string` |
| `string NewStopLimitOrder(long aMarketId, long aTradingAccountId, TsgcForexDirection aDirection, double aQuantity, double aTriggerPrice, TsgcForexApplicability aApplicability)` | `string` |
| `string NewTradeOrder(long aMarketId, long aTradingAccountId, string aDirection, double aQuantity, double aBidPrice, double aOfferPrice, string aAuditId)` | `string` |
| `string Ping()` | `string` |
| `string SimulateTrade(long aMarketId, long aTradingAccountId, string aDirection, double aQuantity, double aBidPrice, double aOfferPrice, string aAuditId)` | `string` |
| `string UpdateStopLimitOrder(TsgcHTTPForexStopLimitOrder aOrder)` | `string` |
| `string UpdateTradeOrder(TsgcHTTPForexTradeOrder aOrder)` | `string` |

