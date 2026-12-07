# TsgcHTTP_API_Kraken_Rest

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSCircuitBreaker CircuitBreaker { get; set; }` | [TsgcWSCircuitBreaker](TsgcWSCircuitBreaker.md) |
| `string FormatExtended { get; set; }` | `string` |
| `TsgcHTTPKraken_Options KrakenOptions { get; set; }` | [TsgcHTTPKraken_Options](TsgcHTTPKraken_Options.md) |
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
| `string AddExport(string aDescription, string aReport, string aFormat, string aFields, string aAsset, string aStartTm, string aEndTm)` | `string` |
| `string AddOrder(TsgcHTTPKrakenOrder aOrder)` | `string` |
| `string AddOrderBatch(string aOrders, string aPair)` | `string` |
| `string AmendOrder(string aOrderId, double aVolume, double aPrice, string aNewUserRef)` | `string` |
| `string CancelAllOrders()` | `string` |
| `string CancelAllOrdersAfter(int aTimeout)` | `string` |
| `string CancelOrder(string aTxId)` | `string` |
| `string CancelOrderBatch(string aOrders)` | `string` |
| `string Delete(string aURL, List<string> aHeader, string aBody)` | `string` |
| `void Dispose()` | `void` |
| `string EditOrder(string aOrderId, double aVolume, double aPrice, string aPair, string aNewUserRef)` | `string` |
| `string ExportStatus(string aReport)` | `string` |
| `string Get(string aURL, List<string> aHeaders, bool aSSE)` | `string` |
| `string GetAccountBalance()` | `string` |
| `string GetAssetPairs(string[] aPairs, string aInfo, string aLeverage, string aFees, string aMargin)` | `string` |
| `string GetAssets(string aInfo, string aClass, string aAsset)` | `string` |
| `string GetClosedOrders(bool aTrades, string aUserRef, string aStart, string aEnd, string aOfs, string aCloseTime)` | `string` |
| `string GetDepositAddresses(string aAsset, string aMethod, bool aNew, string aAmount)` | `string` |
| `string GetDepositMethods(string aAsset)` | `string` |
| `string GetExtendedBalance()` | `string` |
| `string GetLedgers(string aClass, string aAsset, string aType, string aStart, string aEnd, string aOfs)` | `string` |
| `string GetOHLC(string aPair, TsgcHTTPKrakenInterval aInterval, string aSince)` | `string` |
| `string GetOpenOrders(bool aTrades, string aUserRef)` | `string` |
| `string GetOpenPositions(string aTxId, bool aDocalcs, string aConsolidation)` | `string` |
| `string GetOrderBook(string aPair, int aCount)` | `string` |
| `string GetServerTime()` | `string` |
| `string GetSpread(string aPair, string aSince)` | `string` |
| `string GetStatusOfRecentDeposits(string aAsset, string aMethod)` | `string` |
| `string GetStatusOfRecentWithdraws(string aAsset, string aMethod)` | `string` |
| `string GetSystemStatus()` | `string` |
| `string GetTicker(string[] aPairs)` | `string` |
| `string GetTradeBalance(string aClass, string aAsset)` | `string` |
| `string GetTradeVolume(string aPair, string aFeeInfo)` | `string` |
| `string GetTrades(string aPair, string aSince)` | `string` |
| `string GetTradesHistory(string aType, bool aTrades, string aStart, string aEnd, string aOfs)` | `string` |
| `string GetWebSocketsToken()` | `string` |
| `string GetWithdrawalAddresses(string aAsset)` | `string` |
| `string GetWithdrawalInformation(string aAsset, string aKey, string aAmount)` | `string` |
| `string GetWithdrawalMethods(string aAsset)` | `string` |
| `string Patch(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Post(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Post(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string Put(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Query(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Query(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string QueryLedgers(string aId)` | `string` |
| `string QueryOrders(string aTxId, bool aTrades, string aUserRef)` | `string` |
| `string QueryTrades(string aTxId, bool aTrades)` | `string` |
| `string RemoveExport(string aId, string aType)` | `string` |
| `string RequestWalletTransfer(string aAsset, string aFrom, string aTo, string aAmount)` | `string` |
| `string RequestWithdrawalCancelation(string aAsset, string aRefId)` | `string` |
| `string RetrieveExport(string aId)` | `string` |
| `string WithdrawFunds(string aAsset, string aKey, string aAmount, string aAddress)` | `string` |

