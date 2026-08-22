# TsgcHTTP_API_Kraken_Rest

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
| `string AddExport(string aDescription, string aReport, string aFormat, string aFields, string aAsset, string aStartTm, string aEndTm)` | `string` |
| `string AddOrderBatch(string aOrders, string aPair)` | `string` |
| `string AmendOrder(string aOrderId, double aVolume, double aPrice, string aNewUserRef)` | `string` |
| `string CancelAllOrders()` | `string` |
| `string CancelAllOrdersAfter(int aTimeout)` | `string` |
| `string CancelOrder(string aTxId)` | `string` |
| `string CancelOrderBatch(string aOrders)` | `string` |
| `string EditOrder(string aOrderId, double aVolume, double aPrice, string aPair, string aNewUserRef)` | `string` |
| `string ExportStatus(string aReport)` | `string` |
| `string GetAccountBalance()` | `string` |
| `string GetAssetPairs(string aPairs, string aInfo, string aLeverage, string aFees, string aMargin)` | `string` |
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
| `string GetTicker(string aPairs)` | `string` |
| `string GetTradeBalance(string aClass, string aAsset)` | `string` |
| `string GetTradeVolume(string aPair, string aFeeInfo)` | `string` |
| `string GetTrades(string aPair, string aSince)` | `string` |
| `string GetTradesHistory(string aType, bool aTrades, string aStart, string aEnd, string aOfs)` | `string` |
| `string GetWebSocketsToken()` | `string` |
| `string GetWithdrawalAddresses(string aAsset)` | `string` |
| `string GetWithdrawalInformation(string aAsset, string aKey, string aAmount)` | `string` |
| `string GetWithdrawalMethods(string aAsset)` | `string` |
| `string QueryLedgers(string aId)` | `string` |
| `string QueryOrders(string aTxId, bool aTrades, string aUserRef)` | `string` |
| `string QueryTrades(string aTxId, bool aTrades)` | `string` |
| `string RemoveExport(string aId, string aType)` | `string` |
| `string RequestWalletTransfer(string aAsset, string aFrom, string aTo, string aAmount)` | `string` |
| `string RequestWithdrawalCancelation(string aAsset, string aRefId)` | `string` |
| `string RetrieveExport(string aId)` | `string` |
| `string WithdrawFunds(string aAsset, string aKey, string aAmount, string aAddress)` | `string` |

