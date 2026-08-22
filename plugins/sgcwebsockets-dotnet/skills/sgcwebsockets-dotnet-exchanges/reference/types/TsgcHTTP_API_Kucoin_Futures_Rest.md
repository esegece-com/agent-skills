# TsgcHTTP_API_Kucoin_Futures_Rest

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
| `string ActiveOrderValueCalculation(string aSymbol)` | `string` |
| `string AddMarginManually(string aSymbol, double aMargin, string aBizNo)` | `string` |
| `string AdjustRiskLimitLevel(string aSymbol, int aLevel)` | `string` |
| `string AutoDepositMargin(string aSymbol, bool aEnabled)` | `string` |
| `string CancelOrder(string aOrderId)` | `string` |
| `string GetAccountOverview(string aCurrency)` | `string` |
| `string GetCurrentFundingRate(string aSymbol)` | `string` |
| `string GetCurrentMarkPrice(string aSymbol)` | `string` |
| `string GetFills(string aOrderId, string aSymbol, TsgcHTTPKucoinOrderSide aSide, TsgcHTTPKucoinOrderType aOrderType, long aStartAt, long aEndAt)` | `string` |
| `string GetFullOrderBook(string aSymbol)` | `string` |
| `string GetFundingHistory(string aSymbol)` | `string` |
| `string GetIndexList(string aSymbol, long aStartAt, long aEndAt, bool aReverse, long aOffset, bool aForward, int aMaxCount)` | `string` |
| `string GetInterestRateList(string aSymbol, long aStartAt, long aEndAt, bool aReverse, long aOffset, bool aForward, int aMaxCount)` | `string` |
| `string GetKLine(string aSymbol, int aGranularity, long aFrom, long aTo)` | `string` |
| `string GetLevel2PullingMessages(string aSymbol, long aStartAt, long aEndAt)` | `string` |
| `string GetListOrdersCompleted24hr()` | `string` |
| `string GetMarginMode(string aSymbol)` | `string` |
| `string GetMaxOpenSize(string aSymbol, double aPrice, int aLeverage)` | `string` |
| `string GetOpenContractList()` | `string` |
| `string GetOrder(string aOrderId)` | `string` |
| `string GetOrderByClientOid(string aClientOid)` | `string` |
| `string GetOrderInfoContract(string aSymbol)` | `string` |
| `string GetOrderList()` | `string` |
| `string GetPartOrderBook100(string aSymbol)` | `string` |
| `string GetPartOrderBook20(string aSymbol)` | `string` |
| `string GetPositionDetails(string aSymbol)` | `string` |
| `string GetPositionList()` | `string` |
| `string GetPremiumIndex(string aSymbol, long aStartAt, long aEndAt, bool aReverse, long aOffset, bool aForward, int aMaxCount)` | `string` |
| `string GetRecentFills()` | `string` |
| `string GetServerTime()` | `string` |
| `string GetServiceStatus()` | `string` |
| `string GetTicker(string aSymbol)` | `string` |
| `string GetTradeHistory(string aSymbol)` | `string` |
| `string GetTransactionHistory(long aStartAt, long aEndAt, string aType, long aOffset, int aMaxCount, string aCurrency, bool aForward)` | `string` |
| `string GetUntriggeredStopOrderList(string aSymbol)` | `string` |
| `string LimitOrderMassCancellation(string aSymbol)` | `string` |
| `string ObtainFuturesRiskLimitLevel(string aSymbol)` | `string` |
| `string PlaceLimitOrder(TsgcHTTPKucoinOrderSide aSide, string aSymbol, int aSize, double aPrice, string aLeverage, string aClientOid)` | `string` |
| `string PlaceMarketOrder(TsgcHTTPKucoinOrderSide aSide, string aSymbol, int aSize, string aLeverage, string aClientOid)` | `string` |
| `string StopOrderMassCancellation(string aSymbol)` | `string` |
| `string SwitchMarginMode(string aSymbol, string aMarginMode)` | `string` |

