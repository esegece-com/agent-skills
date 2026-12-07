# TsgcHTTP_API_Coinbase_Rest

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSCircuitBreaker CircuitBreaker { get; set; }` | [TsgcWSCircuitBreaker](TsgcWSCircuitBreaker.md) |
| `TsgcHTTPCoinbase_Options CoinbaseOptions { get; set; }` | [TsgcHTTPCoinbase_Options](TsgcHTTPCoinbase_Options.md) |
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
| `string CancelOrder(string aOrderId)` | `string` |
| `string ClosePosition(string aOrderId, string aProductId, double aSize)` | `string` |
| `string CommitConvertTrade(string aTradeId, string aFromAccount, string aToAccount)` | `string` |
| `string CreateConvertQuote(string aFromAccount, string aToAccount, double aAmount)` | `string` |
| `string CreatePortfolio(string aName)` | `string` |
| `string Delete(string aURL, List<string> aHeader, string aBody)` | `string` |
| `string DeletePortfolio(string aPortfolioId)` | `string` |
| `void Dispose()` | `void` |
| `string EditOrder(string aOrderId, double aPrice, double aSize)` | `string` |
| `string EditOrderPreview(string aOrderId, double aPrice, double aSize)` | `string` |
| `string Get(string aURL, List<string> aHeaders, bool aSSE)` | `string` |
| `string GetAccount(string aAccountId)` | `string` |
| `string GetBestBidAsk(string aProductIds)` | `string` |
| `string GetConvertTrade(string aTradeId, string aFromAccount, string aToAccount)` | `string` |
| `string GetFillsByOrderId(string aOrderId)` | `string` |
| `string GetFillsByProductId(string aProductId)` | `string` |
| `string GetFillsByTradeId(string aTradeId)` | `string` |
| `string GetMarketTrades(string aProductId, int aLimit)` | `string` |
| `string GetOrder(string aOrderId)` | `string` |
| `string GetPerpetualsPortfolioSummary(string aPortfolioUuid)` | `string` |
| `string GetPerpetualsPosition(string aPortfolioUuid, string aSymbol)` | `string` |
| `string GetPortfolioBreakdown(string aPortfolioId)` | `string` |
| `string GetProduct(string aProductId)` | `string` |
| `string GetProductBook(string aProductId, int aLimit)` | `string` |
| `string GetProductCandles(string aProductId, string aStart, string aEnd, string aGranularity)` | `string` |
| `string GetTime()` | `string` |
| `string GetTransactionSummary(string aProductType, string aContractExpiryType)` | `string` |
| `string ListAccounts()` | `string` |
| `string ListOrders(string aOrderId, string aProductId, string aOrderStatus)` | `string` |
| `string ListPerpetualsPositions(string aPortfolioUuid)` | `string` |
| `string ListPortfolios()` | `string` |
| `string ListProducts(string aProductType, string aProductIds)` | `string` |
| `string MovePortfolioFunds(string aValue, string aCurrency, string aSourcePortfolio, string aTargetPortfolio)` | `string` |
| `string Patch(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string PlaceLimitOrder(TsgcHTTPCoinbaseOrderSide aSide, string aProductId, double aQuoteSize, double aBaseSize, double aLimitPrice, string aClient_oid)` | `string` |
| `string PlaceMarketOrder(TsgcHTTPCoinbaseOrderSide aSide, string aProductId, double aQuoteSize, double aBaseSize, string aClient_oid)` | `string` |
| `string PlaceNewOrder(TsgcHTTPCoinbaseOrder aOrder)` | `string` |
| `string PlaceStopOrder(TsgcHTTPCoinbaseOrderSide aSide, string aProductId, double aBaseSize, double aStopPrice, double aLimitPrice, TsgcHTTPCoinbaseOrderStopDirection aStopDirection, string aClient_oid)` | `string` |
| `string Post(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Post(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string PreviewOrder(TsgcHTTPCoinbaseOrder aOrder)` | `string` |
| `string Put(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Query(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Query(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |

