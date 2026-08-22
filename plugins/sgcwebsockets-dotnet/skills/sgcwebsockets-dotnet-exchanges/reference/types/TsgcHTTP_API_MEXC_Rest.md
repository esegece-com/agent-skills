# TsgcHTTP_API_MEXC_Rest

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
| `string BatchOrders(string aOrders)` | `string` |
| `string CancelAllOrders(string aSymbol)` | `string` |
| `string CancelOrder(string aSymbol, string aOrderId, string aClientOrderId)` | `string` |
| `string CancelWithdraw(string aId)` | `string` |
| `string CreateInternalTransfer(string aCoin, double aAmount, string aFromAccountType, string aToAccountType)` | `string` |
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
| `bool Ping()` | `bool` |
| `string TestNewOrder(string aSymbol, string aSide, string aType, string aTimeInForce, double aQuantity, double aQuoteOrderQty, double aPrice, string aClientOrderId, double aStopPrice, double aIcebergQty, string aExtraParams)` | `string` |
| `string Withdraw(string aCoin, string aAddress, double aAmount, string aNetwork, string aAddressTag, string aWithdrawOrderId, string aExtraParams)` | `string` |

