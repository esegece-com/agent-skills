# TsgcHTTP_API_Kucoin_Futures_Rest

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSCircuitBreaker CircuitBreaker { get; set; }` | [TsgcWSCircuitBreaker](TsgcWSCircuitBreaker.md) |
| `TsgcHTTPKucoin_Options KucoinOptions { get; set; }` | [TsgcHTTPKucoin_Options](TsgcHTTPKucoin_Options.md) |
| `int MaxChunkSize { get; set; }` | `int` |
| `long MaxResponseSize { get; set; }` | `long` |
| `bool NoInsecureRedirect { get; set; }` | `bool` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](TwsNotifyEvent.md) |
| `TsgcHTTPRateLimit_Options RateLimit { get; set; }` | [TsgcHTTPRateLimit_Options](TsgcHTTPRateLimit_Options.md) |
| `int ReadTimeout { get; set; }` | `int` |
| `bool RejectPublicSuffixCookies { get; set; }` | `bool` |
| `TsgcIdHTTPRetry_Options RetryOptions { get; set; }` | [TsgcIdHTTPRetry_Options](TsgcIdHTTPRetry_Options.md) |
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
| `string ActiveOrderValueCalculation(string aSymbol)` | `string` |
| `string AddMarginManually(string aSymbol, double aMargin, string aBizNo)` | `string` |
| `string AdjustRiskLimitLevel(string aSymbol, int aLevel)` | `string` |
| `string AutoDepositMargin(string aSymbol, bool aEnabled)` | `string` |
| `string CancelOrder(string aOrderId)` | `string` |
| `string Delete(string aURL, List<string> aHeader, string aBody)` | `string` |
| `void Dispose()` | `void` |
| `string Get(string aURL, List<string> aHeaders, bool aSSE)` | `string` |
| `string GetAccountOverview(string aCurrency)` | `string` |
| `string GetCurrentFundingRate(string aSymbol)` | `string` |
| `string GetCurrentMarkPrice(string aSymbol)` | `string` |
| `string GetFills(string aOrderId, string aSymbol, TsgcHTTPKucoinOrderSide aSide, TsgcHTTPKucoinOrderType aOrderType, long aStartAt, long aEndAt)` | `string` |
| `string GetFullOrderBook(string aSymbol)` | `string` |
| `string GetFundingHistory(string aSymbol)` | `string` |
| `string GetIndexList(string aSymbol, long aStartAt, long aEndAt, bool aReverse, long aOffset, bool aForward, int aMaxCount)` | `string` |
| `string GetInterestRateList(string aSymbol, long aStartAt, long aEndAt, bool aReverse, long aOffset, bool aForward, int aMaxCount)` | `string` |
| `string GetKLine(string aSymbol, int aGranularity, long aFrom, long aTo)` | `string` |
| `string GetLevel2PullingMessages(string aSymbol, long aStartAt, long aEndAt)` | `string` |
| `string GetListOrdersCompleted24hr()` | `string` |
| `string GetMarginMode(string aSymbol)` | `string` |
| `string GetMaxOpenSize(string aSymbol, double aPrice, int aLeverage)` | `string` |
| `string GetOpenContractList()` | `string` |
| `string GetOrder(string aOrderId)` | `string` |
| `string GetOrderByClientOid(string aClientOid)` | `string` |
| `string GetOrderInfoContract(string aSymbol)` | `string` |
| `string GetOrderList()` | `string` |
| `string GetPartOrderBook100(string aSymbol)` | `string` |
| `string GetPartOrderBook20(string aSymbol)` | `string` |
| `string GetPositionDetails(string aSymbol)` | `string` |
| `string GetPositionList()` | `string` |
| `string GetPremiumIndex(string aSymbol, long aStartAt, long aEndAt, bool aReverse, long aOffset, bool aForward, int aMaxCount)` | `string` |
| `string GetRecentFills()` | `string` |
| `string GetServerTime()` | `string` |
| `string GetServiceStatus()` | `string` |
| `string GetTicker(string aSymbol)` | `string` |
| `string GetTradeHistory(string aSymbol)` | `string` |
| `string GetTransactionHistory(long aStartAt, long aEndAt, string aType, long aOffset, int aMaxCount, string aCurrency, bool aForward)` | `string` |
| `string GetUntriggeredStopOrderList(string aSymbol)` | `string` |
| `string LimitOrderMassCancellation(string aSymbol)` | `string` |
| `string ObtainFuturesRiskLimitLevel(string aSymbol)` | `string` |
| `string Patch(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string PlaceLimitOrder(TsgcHTTPKucoinOrderSide aSide, string aSymbol, int aSize, double aPrice, string aLeverage, string aClientOid)` | `string` |
| `string PlaceMarketOrder(TsgcHTTPKucoinOrderSide aSide, string aSymbol, int aSize, string aLeverage, string aClientOid)` | `string` |
| `string PlaceOrder(TsgcHTTPKucoinFuturesOrder aOrder)` | `string` |
| `string Post(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Post(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string Put(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Query(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Query(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string StopOrderMassCancellation(string aSymbol)` | `string` |
| `string SwitchMarginMode(string aSymbol, string aMarginMode)` | `string` |

