# TsgcHTTP_API_Bitstamp_Rest

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcHTTPBitstamp_Options BitstampOptions { get; set; }` | [TsgcHTTPBitstamp_Options](TsgcHTTPBitstamp_Options.md) |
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
| `string BuyInstantOrder(string aCurrencyPair, string aAmount, string aClientId)` | `string` |
| `string BuyLimitOrder(string aCurrencyPair, string aAmount, string aPrice, string aClientId)` | `string` |
| `string BuyMarketOrder(string aCurrencyPair, string aAmount, string aClientId)` | `string` |
| `string CancelAllOrders()` | `string` |
| `string CancelAllOrdersForCurrencyPair(string aCurrencyPair)` | `string` |
| `string CancelBankOrCryptoWithdrawal(string aId)` | `string` |
| `string CancelOrder(string aOrderId)` | `string` |
| `string CryptoWithdrawal(string aCurrency, string aAddress, string aAmount, string aDestinationTag, string aMemoId)` | `string` |
| `string Delete(string aURL, List<string> aHeader, string aBody)` | `string` |
| `void Dispose()` | `void` |
| `string EarnSubscribe(string aCurrency, string aAmount)` | `string` |
| `string EarnUnsubscribe(string aCurrency, string aAmount)` | `string` |
| `string FiatWithdrawalStatus(string aId)` | `string` |
| `string Get(string aURL, List<string> aHeaders, bool aSSE)` | `string` |
| `string GetAccountBalanceForCurrency(string aCurrency)` | `string` |
| `string GetAccountBalances()` | `string` |
| `string GetAllCurrencyPairsTickers()` | `string` |
| `string GetAllOpenOrders()` | `string` |
| `string GetCryptoDepositAddress(string aCurrency)` | `string` |
| `string GetCurrencies()` | `string` |
| `string GetCurrencyPairTicker(string aCurrencyPair)` | `string` |
| `string GetEURUSDConversionRate()` | `string` |
| `string GetEarnSubscriptions()` | `string` |
| `string GetEarnTransactions()` | `string` |
| `string GetHourlyTicker(string aCurrencyPair)` | `string` |
| `string GetMarkets()` | `string` |
| `string GetOLHCData(string aCurrencyPair, TsgcHTTPBitstampOLHC aStep, int aLimit, int aStart, int aEnd, bool aExcludeCurrentCandle)` | `string` |
| `string GetOpenOrders(string aCurrencyPair)` | `string` |
| `string GetOrderBook(string aCurrencyPair, int aGroup)` | `string` |
| `string GetOrderStatus(string aId, string aClientId, bool aOmitTransactions)` | `string` |
| `string GetTradingFees()` | `string` |
| `string GetTradingFeesForCurrencyPair(string aCurrencyPair)` | `string` |
| `string GetTradingPairs()` | `string` |
| `string GetTradingPairsInfo()` | `string` |
| `string GetTransactions(string aCurrencyPair, string aTime)` | `string` |
| `string GetTravelRuleVASPs()` | `string` |
| `string GetUserTransactions(int aLimit, int aOffset, string aSort)` | `string` |
| `string GetUserTransactionsForCurrencyPair(string aCurrencyPair, int aLimit, int aOffset, string aSort)` | `string` |
| `string GetWebSocketsToken()` | `string` |
| `string GetWithdrawalFees()` | `string` |
| `string OpenBankWithdrawal(TsgcHTTPBitstampWithdrawal aWithdrawal)` | `string` |
| `string Patch(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Post(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Post(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string Put(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Query(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Query(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string RippleIOUWithdrawal(string aAddress, string aAmount)` | `string` |
| `string SellInstantOrder(string aCurrencyPair, string aAmount, string aClientId)` | `string` |
| `string SellLimitOrder(string aCurrencyPair, string aAmount, string aPrice, string aClientId)` | `string` |
| `string SellMarketOrder(string aCurrencyPair, string aAmount, string aClientId)` | `string` |
| `string TransferFromMain(string aCurrency, string aAmount, string aSubAccountId)` | `string` |
| `string TransferToMain(string aCurrency, string aAmount, string aSubAccountId)` | `string` |
| `string WithdrawalRequests(string aId, int aLimit, int aOffset, int aTimeDelta)` | `string` |

