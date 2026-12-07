# TsgcHTTP_API_3Commas_Rest

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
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
| `TsgcHTTPThreeCommas_Options ThreeCommas { get; set; }` | [TsgcHTTPThreeCommas_Options](TsgcHTTPThreeCommas_Options.md) |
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
| `string AddBlacklistPairs(string aPairs)` | `string` |
| `string AddFundsSmartTrade(int aId, string aOrderType, double aUnits_Amount, double aUnit_Price)` | `string` |
| `string CancelDCABot(int aBotId)` | `string` |
| `string CancelDeal(int aDealId)` | `string` |
| `string CancelSmartTrade(int aId)` | `string` |
| `string CloseAtMarketDeal(int aDealId)` | `string` |
| `string CloseByMarketSmartTrade(int aId)` | `string` |
| `string CreateDCABot(string aBot)` | `string` |
| `string CreateGridBot(string aBot)` | `string` |
| `string CreateSmartTrade(TsgcHTTPThreeCommasOrder aOrder)` | `string` |
| `string Delete(string aURL, List<string> aHeader, string aBody)` | `string` |
| `string DeleteDCABot(int aBotId)` | `string` |
| `string DeleteGridBot(int aBotId)` | `string` |
| `string DisableDCABot(int aBotId)` | `string` |
| `string DisableGridBot(int aBotId)` | `string` |
| `void Dispose()` | `void` |
| `string EditSmartTrade(int aId, TsgcHTTPThreeCommasOrder aOrder)` | `string` |
| `string EnableDCABot(int aBotId)` | `string` |
| `string EnableGridBot(int aBotId)` | `string` |
| `string ForceStartSmartTrade(int aId)` | `string` |
| `string Get(string aURL, List<string> aHeaders, bool aSSE)` | `string` |
| `string GetAccountInfo(int aAccountId)` | `string` |
| `string GetAccountLeverage(int aAccountId, string aPair)` | `string` |
| `string GetAccountTableData(int aAccountId)` | `string` |
| `string GetAccounts()` | `string` |
| `string GetAvailableStrategyList()` | `string` |
| `string GetBalances(int aAccountId)` | `string` |
| `string GetBlacklistPairs()` | `string` |
| `string GetCurrencyRates(string aMarketCode, string aPair)` | `string` |
| `string GetCurrencyRatesWithLeverageData(string aMarketCode, string aPair)` | `string` |
| `string GetDCABot(int aBotId)` | `string` |
| `string GetDCABotStats(int aBotId)` | `string` |
| `string GetDCABots(int aLimit, int aOffset, string aScope)` | `string` |
| `string GetDeal(int aDealId)` | `string` |
| `string GetDeals(int aLimit, int aOffset, string aScope, string aBotId)` | `string` |
| `string GetGridBot(int aBotId)` | `string` |
| `string GetGridBots(int aLimit, int aOffset)` | `string` |
| `string GetMarketList()` | `string` |
| `string GetMarketPairs(string aMarketCode)` | `string` |
| `string GetPing()` | `string` |
| `string GetServerTime()` | `string` |
| `string GetSmartTrade(int aId)` | `string` |
| `string GetSmartTradeHistory()` | `string` |
| `string GetSmartTradeTrades(int aId)` | `string` |
| `string Patch(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string PlaceLimitOrder(int aAccountId, TsgcHTTPThreeCommasOrderSide aOrderSide, string aPair, double aQuantity, double aPrice)` | `string` |
| `string PlaceMarketOrder(int aAccountId, TsgcHTTPThreeCommasOrderSide aOrderSide, string aPair, double aQuantity)` | `string` |
| `string Post(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Post(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string Put(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Query(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Query(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string UpdateDeal(int aDealId, string aParams)` | `string` |

