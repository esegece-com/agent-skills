# TsgcHTTP_API_CryptoCom

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSCircuitBreaker CircuitBreaker { get; set; }` | [TsgcWSCircuitBreaker](TsgcWSCircuitBreaker.md) |
| `TsgcHTTPCryptoCom_Options CryptoComOptions { get; set; }` | [TsgcHTTPCryptoCom_Options](TsgcHTTPCryptoCom_Options.md) |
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
| `string CancelAllOrders(string aInstrumentName)` | `string` |
| `string CancelOrder(string aInstrumentName, string aOrderId)` | `string` |
| `string CreateOrder(string aInstrumentName, string aSide, string aType, string aPrice, string aQuantity, string aNotional)` | `string` |
| `string Delete(string aURL, List<string> aHeader, string aBody)` | `string` |
| `void Dispose()` | `void` |
| `string Get(string aURL, List<string> aHeaders, bool aSSE)` | `string` |
| `string GetAccountSummary(string aCurrency)` | `string` |
| `string GetCandlestick(string aInstrumentName, string aTimeframe)` | `string` |
| `string GetInstruments()` | `string` |
| `string GetOpenOrders(string aInstrumentName)` | `string` |
| `string GetOrderBook(string aInstrumentName, int aDepth)` | `string` |
| `string GetOrderDetail(string aOrderId)` | `string` |
| `string GetOrderHistory(string aInstrumentName, long aStartTs, long aEndTs)` | `string` |
| `string GetTicker(string aInstrumentName)` | `string` |
| `string GetTrades(string aInstrumentName, int aCount)` | `string` |
| `string Patch(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Post(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Post(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string Put(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Query(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Query(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |

