# TsgcHTTP_API_MEXC_Futures_Rest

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
| `string CancelAllOrders(string aSymbol)` | `string` |
| `string CancelAllStopOrders(string aSymbol)` | `string` |
| `string CancelAllTriggerOrders(string aSymbol)` | `string` |
| `string CancelOrder(string aSymbol, string aOrderId, string aClientOrderId)` | `string` |
| `string CancelStopOrder(string aOrderId)` | `string` |
| `string CancelTriggerOrder(string aOrderId)` | `string` |
| `string ChangeMargin(string aSymbol, double aAmount, string aType)` | `string` |
| `string ChangePositionMode(int aPositionMode)` | `string` |
| `string GetAccountAssets()` | `string` |
| `string GetAllTickers()` | `string` |
| `string GetContracts()` | `string` |
| `string GetDeals(string aSymbol, int aLimit)` | `string` |
| `string GetDepth(string aSymbol, int aLimit)` | `string` |
| `string GetFairPrice(string aSymbol)` | `string` |
| `string GetFairPriceKline(string aSymbol, string aInterval, long aStart, long aEnd)` | `string` |
| `string GetFundingHistory(string aSymbol, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetFundingRate(string aSymbol)` | `string` |
| `string GetFundingRateHistory(string aSymbol, int aPageNum, int aPageSize)` | `string` |
| `string GetIndexPrice(string aSymbol)` | `string` |
| `string GetIndexPriceKline(string aSymbol, string aInterval, long aStart, long aEnd)` | `string` |
| `string GetKlines(string aSymbol, string aInterval, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetOpenOrders(string aSymbol)` | `string` |
| `string GetOpenPositions()` | `string` |
| `string GetOrderDealDetails(string aOrderId)` | `string` |
| `string GetOrderDetail(string aOrderId)` | `string` |
| `string GetOrderHistory(string aSymbol, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetPing()` | `string` |
| `string GetPositionList()` | `string` |
| `string GetPositionMode()` | `string` |
| `string GetServerTime()` | `string` |
| `string GetStopOrders(string aSymbol, int aPageNum, int aPageSize)` | `string` |
| `string GetTriggerOrders(string aSymbol, int aPageNum, int aPageSize)` | `string` |
| `string PlaceBatchOrder(string aOrders)` | `string` |
| `string PlaceOrder(string aSymbol, string aSide, string aPositionSide, string aType, double aQuantity, double aPrice, string aClientOrderId, string aExtraParams)` | `string` |
| `string PlaceTriggerOrder(string aSymbol, string aSide, string aPositionSide, string aType, double aQuantity, double aTriggerPrice, double aExecutePrice, string aTriggerType)` | `string` |
| `string SetPositionLeverage(string aSymbol, int aLeverage, string aMarginMode)` | `string` |

