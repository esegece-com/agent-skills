# TsgcHTTP_API_Deribit

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSCircuitBreaker CircuitBreaker { get; set; }` | [TsgcWSCircuitBreaker](TsgcWSCircuitBreaker.md) |
| `TsgcHTTPDeribit_Options DeribitOptions { get; set; }` | [TsgcHTTPDeribit_Options](TsgcHTTPDeribit_Options.md) |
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
| `string Authenticate()` | `string` |
| `string Buy(string aInstrumentName, double aAmount, string aOrderType, double aPrice)` | `string` |
| `string CancelAllByInstrument(string aInstrumentName)` | `string` |
| `string CancelAllOrders()` | `string` |
| `string CancelOrder(string aOrderId)` | `string` |
| `string Delete(string aURL, List<string> aHeader, string aBody)` | `string` |
| `void Dispose()` | `void` |
| `string EditOrder(string aOrderId, double aAmount, double aPrice)` | `string` |
| `string Get(string aURL, List<string> aHeaders, bool aSSE)` | `string` |
| `string GetAccountSummary(string aCurrency, bool aExtended)` | `string` |
| `string GetBookSummaryByCurrency(string aCurrency, string aKind)` | `string` |
| `string GetBookSummaryByInstrument(string aInstrumentName)` | `string` |
| `string GetCurrencies()` | `string` |
| `string GetDeposits(string aCurrency, int aCount, int aOffset)` | `string` |
| `string GetFundingRateHistory(string aInstrumentName, long aStartTimestamp, long aEndTimestamp)` | `string` |
| `string GetFundingRateValue(string aInstrumentName, long aStartTimestamp, long aEndTimestamp)` | `string` |
| `string GetIndexPrice(string aIndexName)` | `string` |
| `string GetInstruments(string aCurrency, string aKind)` | `string` |
| `string GetOpenOrders(string aCurrency, string aKind)` | `string` |
| `string GetOrderBook(string aInstrumentName, int aDepth)` | `string` |
| `string GetOrderHistory(string aCurrency, string aKind, int aCount, int aOffset)` | `string` |
| `string GetOrderState(string aOrderId)` | `string` |
| `string GetPositions(string aCurrency, string aKind)` | `string` |
| `string GetSubAccounts(bool aWithPortfolio)` | `string` |
| `string GetTicker(string aInstrumentName)` | `string` |
| `string GetTrades(string aInstrumentName, int aCount)` | `string` |
| `string GetTransactionLog(string aCurrency, long aStartTimestamp, long aEndTimestamp, int aCount)` | `string` |
| `string GetTransfers(string aCurrency, int aCount, int aOffset)` | `string` |
| `string GetWithdrawals(string aCurrency, int aCount, int aOffset)` | `string` |
| `string Patch(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Post(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Post(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string Put(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Query(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Query(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string Sell(string aInstrumentName, double aAmount, string aOrderType, double aPrice)` | `string` |

