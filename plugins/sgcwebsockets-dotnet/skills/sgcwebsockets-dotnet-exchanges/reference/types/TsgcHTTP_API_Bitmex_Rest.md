# TsgcHTTP_API_Bitmex_Rest

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcHTTPBitmex_Options BitmexOptions { get; set; }` | [TsgcHTTPBitmex_Options](TsgcHTTPBitmex_Options.md) |
| `TsgcWSCircuitBreaker CircuitBreaker { get; set; }` | [TsgcWSCircuitBreaker](TsgcWSCircuitBreaker.md) |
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
| `string AmendOrder(TsgcHTTPBitmexAmendOrder aOrder)` | `string` |
| `string CancelAllOrders(string aSymbol, string aFilter, string aText)` | `string` |
| `string CancelAllOrdersAfter(int aTimeout)` | `string` |
| `string CancelOrder(string aOrderId, string aClOrderId, string aText)` | `string` |
| `string ClosePosition(string aSymbol, double aPrice)` | `string` |
| `string Delete(string aURL, List<string> aHeader, string aBody)` | `string` |
| `void Dispose()` | `void` |
| `string Get(string aURL, List<string> aHeaders, bool aSSE)` | `string` |
| `string GetExecutions(string aSymbol, string aFilter, string aColumns, int aCount, long aStart, bool aReverse, long aStartTime, long aEndTime)` | `string` |
| `string GetExecutionsTradeHistory(string aSymbol, string aFilter, string aColumns, int aCount, long aStart, bool aReverse, long aStartTime, long aEndTime)` | `string` |
| `string GetFunding(string aSymbol, string aFilter, string aColumns, int aCount, long aStart, bool aReverse, long aStartTime, long aEndTime)` | `string` |
| `string GetInstrumentCompositeIndex(string aSymbol, string aFilter, string aColumns, int aCount, long aStart, bool aReverse, long aStartTime, long aEndTime)` | `string` |
| `string GetInstrumentIndices()` | `string` |
| `string GetInstruments(string aSymbol, string aFilter, string aColumns, int aCount, long aStart, bool aReverse, long aStartTime, long aEndTime)` | `string` |
| `string GetInstrumentsActive()` | `string` |
| `string GetInsurance(string aFilter, string aColumns, int aCount, long aStart, bool aReverse)` | `string` |
| `string GetLiquidation(string aSymbol, string aFilter, string aColumns, int aCount, long aStart, bool aReverse, long aStartTime, long aEndTime)` | `string` |
| `string GetOrderBook(string aSymbol, int aDepth)` | `string` |
| `string GetOrders(string aSymbol, string aFilter, string aColumns, int aCount, long aStart, bool aReverse, long aStartTime, long aEndTime)` | `string` |
| `string GetPosition(string aColumns, int aCount)` | `string` |
| `string GetQuoteBucketed(string aBinSize, string aSymbol, string aFilter, string aColumns, int aCount, long aStart, bool aReverse, long aStartTime, long aEndTime, bool aPartial)` | `string` |
| `string GetQuotes(string aSymbol, string aFilter, string aColumns, int aCount, long aStart, bool aReverse, long aStartTime, long aEndTime)` | `string` |
| `string GetSettlement(string aSymbol, string aFilter, string aColumns, int aCount, long aStart, bool aReverse, long aStartTime, long aEndTime)` | `string` |
| `string GetStats()` | `string` |
| `string GetStatsHistory()` | `string` |
| `string GetStatsHistoryUSD()` | `string` |
| `string GetTradeBucketed(string aBinSize, string aSymbol, string aFilter, string aColumns, int aCount, long aStart, bool aReverse, long aStartTime, long aEndTime, bool aPartial)` | `string` |
| `string GetTrades(string aSymbol, string aFilter, string aColumns, int aCount, long aStart, bool aReverse, long aStartTime, long aEndTime)` | `string` |
| `string GetUserMargin(string aCurrency)` | `string` |
| `string GetUserWallet(string aCurrency)` | `string` |
| `string GetUserWalletHistory(string aCurrency, int aCount, long aStart, string aTargetAccountId, bool aReverse)` | `string` |
| `string GetUserWalletSummary(string aCurrency)` | `string` |
| `string Patch(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string PlaceLimitOrder(TsgcHTTPBitmexOrderSide aSide, string aSymbol, double aQuantity, double aPrice, bool aHidden)` | `string` |
| `string PlaceMarketOrder(TsgcHTTPBitmexOrderSide aSide, string aSymbol, double aQuantity)` | `string` |
| `string PlaceOrder(TsgcHTTPBitmexOrder aOrder)` | `string` |
| `string PlaceStopLimitOrder(TsgcHTTPBitmexOrderSide aSide, string aSymbol, double aQuantity, double aStopPrice, double aLimitPrice)` | `string` |
| `string PlaceStopOrder(TsgcHTTPBitmexOrderSide aSide, string aSymbol, double aQuantity, double aStopPrice)` | `string` |
| `string Post(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Post(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string Put(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Query(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Query(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string SetPositionIsolate(string aSymbol, bool aEnabled)` | `string` |
| `string SetPositionLeverage(string aSymbol, double aLeverage)` | `string` |
| `string SetPositionRiskLimit(string aSymbol, double aRiskLimit)` | `string` |
| `string SetPositionTransferMargin(string aSymbol, double aAmount)` | `string` |

