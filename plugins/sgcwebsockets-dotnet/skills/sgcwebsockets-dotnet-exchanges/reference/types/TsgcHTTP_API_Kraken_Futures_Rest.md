# TsgcHTTP_API_Kraken_Futures_Rest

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
| `string BatchOrder(string aJson)` | `string` |
| `string CancelAllOrders(string aSymbol)` | `string` |
| `string CancelAllOrdersAfter(int aTimeout)` | `string` |
| `string CancelOrderByCliOrderId(string aCliOrderId)` | `string` |
| `string CancelOrderByOrderId(string aOrderId)` | `string` |
| `string EditOrderByCliOrderId(string aCliOrderId, int aSize, double aLimitPrice, double aStopPrice)` | `string` |
| `string EditOrderByOrderId(string aOrderId, int aSize, double aLimitPrice, double aStopPrice)` | `string` |
| `string GetAccountLogCSV()` | `string` |
| `string GetAccounts()` | `string` |
| `string GetFeeScheduleVolumes()` | `string` |
| `string GetFeeSchedules()` | `string` |
| `string GetFills(string aLastFillDate)` | `string` |
| `string GetHistoricalExecutions(double aSince, double aBefore, string aSort, string aContinuationToken)` | `string` |
| `string GetHistoricalOrders(double aSince, double aBefore, string aSort, string aContinuationToken)` | `string` |
| `string GetHistoricalTriggers(double aSince, double aBefore, string aSort, string aContinuationToken)` | `string` |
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
| `string SendLimitOrder(TsgcHTTPKrakenFuturesOrderSide aSide, string aSymbol, int aSize, double aLimitPrice)` | `string` |
| `string SendMarketOrder(TsgcHTTPKrakenFuturesOrderSide aSide, string aSymbol, int aSize)` | `string` |
| `string SendStopOrder(TsgcHTTPKrakenFuturesOrderSide aSide, string aSymbol, int aSize, double aStopPrice, double aLimitPrice)` | `string` |
| `string SendTakeProfit(TsgcHTTPKrakenFuturesOrderSide aSide, string aSymbol, int aSize, double aStopPrice, double aLimitPrice)` | `string` |
| `string SetLeverageSettings(string aSymbol, double aMaxLeverage)` | `string` |
| `string SetPNLCurrencyPreference(string aSymbol, string aCurrency)` | `string` |
| `string SubAccountTransfer(double aAmount, string aFromAccount, string aFromUser, string aToAccount, string aToUser, string aUnit)` | `string` |
| `string Transfer(string aFromAccount, string aToAccount, string aUnit, double aAmount)` | `string` |
| `string WalletTransfer(double aAmount, string aFromAccount, string aToAccount, string aUnit)` | `string` |
| `string WithdrawalToSpotWallet(string aCurrency, double aAmount, string aSourceWallet)` | `string` |

