# TsgcHTTP_API_Bitstamp_Rest

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string ID { get; set; }` | `string` |
| `string Version { get; }` | `string` |

## Methods

| Method | Returns |
| --- | --- |
| `string BuyInstantOrder(string aCurrencyPair, string aAmount, string aClientId)` | `string` |
| `string BuyLimitOrder(string aCurrencyPair, string aAmount, string aPrice, string aClientId)` | `string` |
| `string BuyMarketOrder(string aCurrencyPair, string aAmount, string aClientId)` | `string` |
| `string CancelAllOrders()` | `string` |
| `string CancelAllOrdersForCurrencyPair(string aCurrencyPair)` | `string` |
| `string CancelBankOrCryptoWithdrawal(string aId)` | `string` |
| `string CancelOrder(string aOrderId)` | `string` |
| `string CryptoWithdrawal(string aCurrency, string aAddress, string aAmount, string aDestinationTag, string aMemoId)` | `string` |
| `string EarnSubscribe(string aCurrency, string aAmount)` | `string` |
| `string EarnUnsubscribe(string aCurrency, string aAmount)` | `string` |
| `string FiatWithdrawalStatus(string aId)` | `string` |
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
| `string RippleIOUWithdrawal(string aAddress, string aAmount)` | `string` |
| `string SellInstantOrder(string aCurrencyPair, string aAmount, string aClientId)` | `string` |
| `string SellLimitOrder(string aCurrencyPair, string aAmount, string aPrice, string aClientId)` | `string` |
| `string SellMarketOrder(string aCurrencyPair, string aAmount, string aClientId)` | `string` |
| `string TransferFromMain(string aCurrency, string aAmount, string aSubAccountId)` | `string` |
| `string TransferToMain(string aCurrency, string aAmount, string aSubAccountId)` | `string` |
| `string WithdrawalRequests(string aId, int aLimit, int aOffset, int aTimeDelta)` | `string` |

