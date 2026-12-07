# TsgcHTTP_API_Kraken_Futures_Rest

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSCircuitBreaker CircuitBreaker { get; set; }` | [TsgcWSCircuitBreaker](TsgcWSCircuitBreaker.md) |
| `string FormatExtended { get; set; }` | `string` |
| `TsgcHTTPKrakenFutures_Options KrakenOptions { get; set; }` | [TsgcHTTPKrakenFutures_Options](TsgcHTTPKrakenFutures_Options.md) |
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
| `string BatchOrder(string aJson)` | `string` |
| `string CancelAllOrders(string aSymbol)` | `string` |
| `string CancelAllOrdersAfter(int aTimeout)` | `string` |
| `string CancelOrderByCliOrderId(string aCliOrderId)` | `string` |
| `string CancelOrderByOrderId(string aOrderId)` | `string` |
| `string Delete(string aURL, List<string> aHeader, string aBody)` | `string` |
| `void Dispose()` | `void` |
| `string EditOrderByCliOrderId(string aCliOrderId, int aSize, double aLimitPrice, double aStopPrice)` | `string` |
| `string EditOrderByOrderId(string aOrderId, int aSize, double aLimitPrice, double aStopPrice)` | `string` |
| `string Get(string aURL, List<string> aHeaders, bool aSSE)` | `string` |
| `string GetAccountLogCSV()` | `string` |
| `string GetAccounts()` | `string` |
| `string GetFeeScheduleVolumes()` | `string` |
| `string GetFeeSchedules()` | `string` |
| `string GetFills(string aLastFillDate)` | `string` |
| `string GetHistoricalExecutions(DateTime aSince, DateTime aBefore, string aSort, string aContinuationToken)` | `string` |
| `string GetHistoricalOrders(DateTime aSince, DateTime aBefore, string aSort, string aContinuationToken)` | `string` |
| `string GetHistoricalTriggers(DateTime aSince, DateTime aBefore, string aSort, string aContinuationToken)` | `string` |
| `string GetHistory(string aSymbol, string aLastTime)` | `string` |
| `string GetInstruments()` | `string` |
| `string GetLeverageSettings(string aSymbol)` | `string` |
| `string GetNotifications()` | `string` |
| `string GetOpenOrders()` | `string` |
| `string GetOpenPositions()` | `string` |
| `string GetOrderBook(string aSymbol)` | `string` |
| `string GetOrderStatus(string aOrderIds)` | `string` |
| `string GetPNLCurrencyPreferences()` | `string` |
| `string GetTickers()` | `string` |
| `string Patch(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Post(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Post(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string Put(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Query(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Query(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string SendLimitOrder(TsgcHTTPKrakenFuturesOrderSide aSide, string aSymbol, int aSize, double aLimitPrice)` | `string` |
| `string SendMarketOrder(TsgcHTTPKrakenFuturesOrderSide aSide, string aSymbol, int aSize)` | `string` |
| `string SendOrder(TsgcHTTPKrakenFuturesOrder aOrder)` | `string` |
| `string SendStopOrder(TsgcHTTPKrakenFuturesOrderSide aSide, string aSymbol, int aSize, double aStopPrice, double aLimitPrice)` | `string` |
| `string SendTakeProfit(TsgcHTTPKrakenFuturesOrderSide aSide, string aSymbol, int aSize, double aStopPrice, double aLimitPrice)` | `string` |
| `string SetLeverageSettings(string aSymbol, double aMaxLeverage)` | `string` |
| `string SetPNLCurrencyPreference(string aSymbol, string aCurrency)` | `string` |
| `string SubAccountTransfer(double aAmount, string aFromAccount, string aFromUser, string aToAccount, string aToUser, string aUnit)` | `string` |
| `string Transfer(string aFromAccount, string aToAccount, string aUnit, double aAmount)` | `string` |
| `string WalletTransfer(double aAmount, string aFromAccount, string aToAccount, string aUnit)` | `string` |
| `string WithdrawalToSpotWallet(string aCurrency, double aAmount, string aSourceWallet)` | `string` |

