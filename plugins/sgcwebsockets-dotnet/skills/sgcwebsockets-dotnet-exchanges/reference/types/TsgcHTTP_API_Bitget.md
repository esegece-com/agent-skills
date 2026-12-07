# TsgcHTTP_API_Bitget

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcHTTPBitget_Options BitgetOptions { get; set; }` | [TsgcHTTPBitget_Options](TsgcHTTPBitget_Options.md) |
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
| `string CancelOrder(string aSymbol, string aOrderId, string aProductType)` | `string` |
| `string Delete(string aURL, List<string> aHeader, string aBody)` | `string` |
| `void Dispose()` | `void` |
| `string Get(string aURL, List<string> aHeaders, bool aSSE)` | `string` |
| `string GetAccountAssets(string aProductType, string aCoin)` | `string` |
| `string GetAccountInfo()` | `string` |
| `string GetCandles(string aSymbol, string aGranularity, string aProductType, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetOpenOrders(string aSymbol, string aProductType)` | `string` |
| `string GetOrderBook(string aSymbol, string aProductType, string aLimit)` | `string` |
| `string GetOrderDetail(string aSymbol, string aOrderId, string aProductType)` | `string` |
| `string GetOrderHistory(string aSymbol, string aProductType, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetRecentTrades(string aSymbol, string aProductType, int aLimit)` | `string` |
| `string GetServerTime()` | `string` |
| `string GetTickers(string aProductType, string aSymbol)` | `string` |
| `string Patch(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string PlaceOrder(string aSymbol, string aSide, string aOrderType, string aForce, string aSize, string aProductType, string aPrice, string aClientOid)` | `string` |
| `string Post(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Post(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string Put(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Query(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Query(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |

