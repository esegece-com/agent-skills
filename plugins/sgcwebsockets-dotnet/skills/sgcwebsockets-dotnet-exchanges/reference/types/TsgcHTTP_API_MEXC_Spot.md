# TsgcHTTP_API_MEXC_Spot

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSCircuitBreaker CircuitBreaker { get; set; }` | [TsgcWSCircuitBreaker](TsgcWSCircuitBreaker.md) |
| `TsgcHTTPMEXC_Options MEXCOptions { get; set; }` | [TsgcHTTPMEXC_Options](TsgcHTTPMEXC_Options.md) |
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
| `string BatchOrders(string aOrders)` | `string` |
| `string CancelAllOrders(string aSymbol)` | `string` |
| `string CancelOrder(string aSymbol, string aOrderId, string aClientOrderId)` | `string` |
| `string CancelWithdraw(string aId)` | `string` |
| `string CreateInternalTransfer(string aCoin, double aAmount, string aFromAccountType, string aToAccountType)` | `string` |
| `string Delete(string aURL, List<string> aHeader, string aBody)` | `string` |
| `void Dispose()` | `void` |
| `string Get(string aURL, List<string> aHeaders, bool aSSE)` | `string` |
| `string Get24hrTicker(string aSymbol)` | `string` |
| `string GetAccountInformation()` | `string` |
| `string GetAggregateTrades(string aSymbol, int aLimit, long aFromId, long aStartTime, long aEndTime)` | `string` |
| `string GetAllOrders(string aSymbol, int aLimit, long aStartTime, long aEndTime)` | `string` |
| `string GetAveragePrice(string aSymbol)` | `string` |
| `string GetBookTicker(string aSymbol)` | `string` |
| `string GetCapitalConfig()` | `string` |
| `string GetDefaultSymbols()` | `string` |
| `string GetDepositAddress(string aCoin, string aNetwork)` | `string` |
| `string GetDepositHistory(string aCoin, int aStatus, long aStartTime, long aEndTime, int aOffset, int aLimit)` | `string` |
| `string GetExchangeInformation()` | `string` |
| `string GetKlines(string aSymbol, string aInterval, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetMyTrades(string aSymbol, int aLimit, long aFromId, long aStartTime, long aEndTime)` | `string` |
| `string GetOpenOrders(string aSymbol)` | `string` |
| `string GetOrder(string aSymbol, string aOrderId, string aClientOrderId)` | `string` |
| `string GetOrderBook(string aSymbol, int aLimit)` | `string` |
| `string GetPriceTicker(string aSymbol)` | `string` |
| `string GetServerTime()` | `string` |
| `string GetSubAccounts(string aSubAccount, string aIsFreeze, int aPage, int aLimit)` | `string` |
| `string GetTradeFee(string aSymbol)` | `string` |
| `string GetTrades(string aSymbol, int aLimit)` | `string` |
| `string GetTransferHistory(string aCoin, long aStartTime, long aEndTime, int aPage, int aLimit)` | `string` |
| `string GetWithdrawHistory(string aCoin, int aStatus, long aStartTime, long aEndTime, int aOffset, int aLimit)` | `string` |
| `string NewOrder(string aSymbol, string aSide, string aType, string aTimeInForce, double aQuantity, double aQuoteOrderQty, double aPrice, string aClientOrderId, double aStopPrice, double aIcebergQty, string aExtraParams)` | `string` |
| `string Patch(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `bool Ping()` | `bool` |
| `string Post(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Post(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string Put(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Query(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Query(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string TestNewOrder(string aSymbol, string aSide, string aType, string aTimeInForce, double aQuantity, double aQuoteOrderQty, double aPrice, string aClientOrderId, double aStopPrice, double aIcebergQty, string aExtraParams)` | `string` |
| `string Withdraw(string aCoin, string aAddress, double aAmount, string aNetwork, string aAddressTag, string aWithdrawOrderId, string aExtraParams)` | `string` |

