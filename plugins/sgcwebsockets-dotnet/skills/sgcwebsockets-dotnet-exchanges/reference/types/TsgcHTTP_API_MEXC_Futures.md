# TsgcHTTP_API_MEXC_Futures

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSCircuitBreaker CircuitBreaker { get; set; }` | [TsgcWSCircuitBreaker](TsgcWSCircuitBreaker.md) |
| `TsgcHTTPMEXCFutures_Options MEXCOptions { get; set; }` | [TsgcHTTPMEXCFutures_Options](TsgcHTTPMEXCFutures_Options.md) |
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
| `string CancelAllOrders(string aSymbol)` | `string` |
| `string CancelAllStopOrders(string aSymbol)` | `string` |
| `string CancelAllTriggerOrders(string aSymbol)` | `string` |
| `string CancelOrder(string aSymbol, string aOrderId, string aClientOrderId)` | `string` |
| `string CancelStopOrder(string aOrderId)` | `string` |
| `string CancelTriggerOrder(string aOrderId)` | `string` |
| `string ChangeMargin(string aSymbol, double aAmount, string aType)` | `string` |
| `string ChangePositionMode(int aPositionMode)` | `string` |
| `string Delete(string aURL, List<string> aHeader, string aBody)` | `string` |
| `void Dispose()` | `void` |
| `string Get(string aURL, List<string> aHeaders, bool aSSE)` | `string` |
| `string GetAccountAssets()` | `string` |
| `string GetAllTickers()` | `string` |
| `string GetContracts()` | `string` |
| `string GetDeals(string aSymbol, int aLimit)` | `string` |
| `string GetDepth(string aSymbol, int aLimit)` | `string` |
| `string GetFairPrice(string aSymbol)` | `string` |
| `string GetFairPriceKline(string aSymbol, string aInterval, long aStart, long aEnd)` | `string` |
| `string GetFundingHistory(string aSymbol, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetFundingRate(string aSymbol)` | `string` |
| `string GetFundingRateHistory(string aSymbol, int aPageNum, int aPageSize)` | `string` |
| `string GetIndexPrice(string aSymbol)` | `string` |
| `string GetIndexPriceKline(string aSymbol, string aInterval, long aStart, long aEnd)` | `string` |
| `string GetKlines(string aSymbol, string aInterval, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetOpenOrders(string aSymbol)` | `string` |
| `string GetOpenPositions()` | `string` |
| `string GetOrderDealDetails(string aOrderId)` | `string` |
| `string GetOrderDetail(string aOrderId)` | `string` |
| `string GetOrderHistory(string aSymbol, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetPing()` | `string` |
| `string GetPositionList()` | `string` |
| `string GetPositionMode()` | `string` |
| `string GetServerTime()` | `string` |
| `string GetStopOrders(string aSymbol, int aPageNum, int aPageSize)` | `string` |
| `string GetTriggerOrders(string aSymbol, int aPageNum, int aPageSize)` | `string` |
| `string Patch(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string PlaceBatchOrder(string aOrders)` | `string` |
| `string PlaceOrder(string aSymbol, string aSide, string aType, int aOpenType, double aQuantity, double aPrice, string aExternalOid, string aExtraParams)` | `string` |
| `string PlaceTriggerOrder(string aSymbol, string aSide, string aPositionSide, string aType, double aQuantity, double aTriggerPrice, double aExecutePrice, string aTriggerType)` | `string` |
| `string Post(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Post(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string Put(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Query(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Query(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string SetPositionLeverage(string aSymbol, int aLeverage, long aPositionId, int aOpenType, int aPositionType)` | `string` |

