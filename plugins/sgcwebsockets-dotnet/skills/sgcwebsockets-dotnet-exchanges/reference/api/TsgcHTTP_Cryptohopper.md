# TsgcHTTP_Cryptohopper

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcLibs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSCircuitBreaker CircuitBreaker { get; set; }` | [TsgcWSCircuitBreaker](../types/TsgcWSCircuitBreaker.md) |
| `TsgcHTTPCryptohopper_Options CryptohopperOptions { get; set; }` | [TsgcHTTPCryptohopper_Options](../types/TsgcHTTPCryptohopper_Options.md) |
| `int MaxChunkSize { get; set; }` | `int` |
| `long MaxResponseSize { get; set; }` | `long` |
| `bool NoInsecureRedirect { get; set; }` | `bool` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcHTTPRateLimit_Options RateLimit { get; set; }` | [TsgcHTTPRateLimit_Options](../types/TsgcHTTPRateLimit_Options.md) |
| `int ReadTimeout { get; set; }` | `int` |
| `bool RejectPublicSuffixCookies { get; set; }` | `bool` |
| `TsgcIdHTTPRetry_Options RetryOptions { get; set; }` | [TsgcIdHTTPRetry_Options](../types/TsgcIdHTTPRetry_Options.md) |
| `bool StripAuthOnCrossHostRedirect { get; set; }` | `bool` |
| `TsgcHTTPTLS_Options TLSOptions { get; set; }` | [TsgcHTTPTLS_Options](../types/TsgcHTTPTLS_Options.md) |
| `bool UseChunkedTransferEncoding { get; set; }` | `bool` |
| `bool UseExpect100Continue { get; set; }` | `bool` |

## Events

| Event | Handler |
| --- | --- |
| `OnHTTPAPIException` | [TsgcHTTPAPIExceptionEvent](../types/TsgcHTTPAPIExceptionEvent.md) |
| `OnHTTPAPISSE` | [TsgcHTTPAPISSEEvent](../types/TsgcHTTPAPISSEEvent.md) |
| `OnWebhook` | [TsgcCryptohopperWebhookEvent](../types/TsgcCryptohopperWebhookEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Abort()` | `void` |
| `string CancelOrder(string aId, string aOrderId)` | `string` |
| `string CreateHopper(string aBody)` | `string` |
| `string CreateNewOrder(string aId, TsgcHTTPCTHOrder aOrder)` | `string` |
| `string CreateWebhook(string aURL, string aMessageTypes)` | `string` |
| `string Delete(string aURL, List<string> aHeader, string aBody)` | `string` |
| `string DeleteAllOrders(string aId)` | `string` |
| `string DeleteHopper(string aId)` | `string` |
| `string DeleteOrder(string aId, string aOrderId)` | `string` |
| `string DeleteWebhook(string aURL)` | `string` |
| `void Dispose()` | `void` |
| `string Get(string aURL, List<string> aHeaders, bool aSSE)` | `string` |
| `string GetAllTickers(string aExchange)` | `string` |
| `string GetExchange()` | `string` |
| `string GetHopper(string aId)` | `string` |
| `bool GetHopper(string aId, ref TsgcHTTPCTHopper aHopper)` | `bool` |
| `string GetHoppers()` | `string` |
| `string GetMarketTicker(string aExchange, string aPair)` | `string` |
| `string GetOpenOrder(string aId, string aOrderId)` | `string` |
| `string GetOpenOrders(string aId)` | `string` |
| `string GetOrderBook(string aExchange, string aPair, string aDepth)` | `string` |
| `string GetPosition(string aId)` | `string` |
| `string GetSignalStats(string aSignalId, string aExchange)` | `string` |
| `string GetTradeHistory(string aId)` | `string` |
| `string GetTradeHistoryById(string aId, string aTradeId)` | `string` |
| `string Patch(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string PlaceLimitOrder(string aId, TsgcHTTPCTHOrderSide aOrderSide, string aCoin, double aAmount, double aPrice)` | `string` |
| `string PlaceMarketOrder(string aId, TsgcHTTPCTHOrderSide aOrderSide, string aCoin, double aAmount)` | `string` |
| `string Post(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Post(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string Put(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Query(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Query(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string SendSignal(TsgcHTTPCTHSignal aSignal)` | `string` |
| `string SendTestSignal(TsgcHTTPCTHSignal aSignal)` | `string` |
| `void StartWebhook()` | `void` |
| `void StopWebhook()` | `void` |
| `string UpdateHopper(string aId, string aBody)` | `string` |
| `string UpdateHopper(string aId, TsgcHTTPCTHopper aHopper)` | `string` |

