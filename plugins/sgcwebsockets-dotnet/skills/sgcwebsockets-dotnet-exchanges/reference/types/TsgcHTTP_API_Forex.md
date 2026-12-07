# TsgcHTTP_API_Forex

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSCircuitBreaker CircuitBreaker { get; set; }` | [TsgcWSCircuitBreaker](TsgcWSCircuitBreaker.md) |
| `int MaxChunkSize { get; set; }` | `int` |
| `long MaxResponseSize { get; set; }` | `long` |
| `bool NoInsecureRedirect { get; set; }` | `bool` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](TwsNotifyEvent.md) |
| `TsgcHTTPForex_Options Options { get; set; }` | [TsgcHTTPForex_Options](TsgcHTTPForex_Options.md) |
| `TsgcHTTPRateLimit_Options RateLimit { get; set; }` | [TsgcHTTPRateLimit_Options](TsgcHTTPRateLimit_Options.md) |
| `int ReadTimeout { get; set; }` | `int` |
| `bool RejectPublicSuffixCookies { get; set; }` | `bool` |
| `TsgcIdHTTPRetry_Options RetryOptions { get; set; }` | [TsgcIdHTTPRetry_Options](TsgcIdHTTPRetry_Options.md) |
| `TsgcHTTPForex_SessionInfo SessionInfo { get; }` | [TsgcHTTPForex_SessionInfo](TsgcHTTPForex_SessionInfo.md) |
| `string SessionToken { get; }` | `string` |
| `bool StripAuthOnCrossHostRedirect { get; set; }` | `bool` |
| `TsgcHTTPTLS_Options TLSOptions { get; set; }` | [TsgcHTTPTLS_Options](TsgcHTTPTLS_Options.md) |
| `bool UseChunkedTransferEncoding { get; set; }` | `bool` |
| `bool UseExpect100Continue { get; set; }` | `bool` |

## Events

| Event | Handler |
| --- | --- |
| `OnHTTPAPIException` | [TsgcHTTPAPIExceptionEvent](TsgcHTTPAPIExceptionEvent.md) |
| `OnHTTPAPISSE` | [TsgcHTTPAPISSEEvent](TsgcHTTPAPISSEEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Abort()` | `void` |
| `string CancelOrder(long aOrderId, long aTradingAccountId, long aMarketId)` | `string` |
| `string CancelOrder(TsgcHTTPForexCancelOrder aRequest)` | `string` |
| `string Delete(string aURL, List<string> aHeader, string aBody)` | `string` |
| `void Dispose()` | `void` |
| `string FullSearchWithTags(string aQuery, int aMaxResults)` | `string` |
| `string Get(string aURL, List<string> aHeaders, bool aSSE)` | `string` |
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
| `string NewStopLimitOrder(TsgcHTTPForexStopLimitOrder aOrder)` | `string` |
| `string NewTradeOrder(long aMarketId, long aTradingAccountId, string aDirection, double aQuantity, double aBidPrice, double aOfferPrice, string aAuditId)` | `string` |
| `string NewTradeOrder(TsgcHTTPForexTradeOrder aOrder)` | `string` |
| `string Patch(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Ping()` | `string` |
| `string Post(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Post(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string Put(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Query(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Query(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string SimulateTrade(long aMarketId, long aTradingAccountId, string aDirection, double aQuantity, double aBidPrice, double aOfferPrice, string aAuditId)` | `string` |
| `string SimulateTrade(TsgcHTTPForexTradeOrder aOrder)` | `string` |
| `string UpdateStopLimitOrder(TsgcHTTPForexStopLimitOrder aOrder)` | `string` |
| `string UpdateTradeOrder(TsgcHTTPForexTradeOrder aOrder)` | `string` |

