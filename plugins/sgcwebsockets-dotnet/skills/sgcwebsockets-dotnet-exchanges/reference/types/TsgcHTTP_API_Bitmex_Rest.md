# TsgcHTTP_API_Bitmex_Rest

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
| `string CancelAllOrders(string aSymbol, string aFilter, string aText)` | `string` |
| `string CancelAllOrdersAfter(int aTimeout)` | `string` |
| `string CancelOrder(string aOrderId, string aClOrderId, string aText)` | `string` |
| `string ClosePosition(string aSymbol, double aPrice)` | `string` |
| `string GetExecutions(string aSymbol, string aFilter, string aColumns, int aCount, long aStart, bool aReverse, long aStartTime, long aEndTime)` | `string` |
| `string GetExecutionsTradeHistory(string aSymbol, string aFilter, string aColumns, int aCount, long aStart, bool aReverse, long aStartTime, long aEndTime)` | `string` |
| `string GetFunding(string aSymbol, string aFilter, string aColumns, int aCount, long aStart, bool aReverse, long aStartTime, long aEndTime)` | `string` |
| `string GetInstrumentCompositeIndex(string aSymbol, string aFilter, string aColumns, int aCount, long aStart, bool aReverse, long aStartTime, long aEndTime)` | `string` |
| `string GetInstrumentIndices()` | `string` |
| `string GetInstruments(string aSymbol, string aFilter, string aColumns, int aCount, long aStart, bool aReverse, long aStartTime, long aEndTime)` | `string` |
| `string GetInstrumentsActive()` | `string` |
| `string GetInsurance(string aFilter, string aColumns, int aCount, long aStart, bool aReverse)` | `string` |
| `string GetLiquidation(string aSymbol, string aFilter, string aColumns, int aCount, long aStart, bool aReverse, long aStartTime, long aEndTime)` | `string` |
| `string GetOrderBook(string aSymbol, int aDepth)` | `string` |
| `string GetOrders(string aSymbol, string aFilter, string aColumns, int aCount, long aStart, bool aReverse, long aStartTime, long aEndTime)` | `string` |
| `string GetPosition(string aColumns, int aCount)` | `string` |
| `string GetQuoteBucketed(string aBinSize, string aSymbol, string aFilter, string aColumns, int aCount, long aStart, bool aReverse, long aStartTime, long aEndTime, bool aPartial)` | `string` |
| `string GetQuotes(string aSymbol, string aFilter, string aColumns, int aCount, long aStart, bool aReverse, long aStartTime, long aEndTime)` | `string` |
| `string GetSettlement(string aSymbol, string aFilter, string aColumns, int aCount, long aStart, bool aReverse, long aStartTime, long aEndTime)` | `string` |
| `string GetStats()` | `string` |
| `string GetStatsHistory()` | `string` |
| `string GetStatsHistoryUSD()` | `string` |
| `string GetTradeBucketed(string aBinSize, string aSymbol, string aFilter, string aColumns, int aCount, long aStart, bool aReverse, long aStartTime, long aEndTime, bool aPartial)` | `string` |
| `string GetTrades(string aSymbol, string aFilter, string aColumns, int aCount, long aStart, bool aReverse, long aStartTime, long aEndTime)` | `string` |
| `string GetUserMargin(string aCurrency)` | `string` |
| `string GetUserWallet(string aCurrency)` | `string` |
| `string GetUserWalletHistory(string aCurrency, int aCount, long aStart, string aTargetAccountId, bool aReverse)` | `string` |
| `string GetUserWalletSummary(string aCurrency)` | `string` |
| `string PlaceLimitOrder(TsgcHTTPBitmexOrderSide aSide, string aSymbol, double aQuantity, double aPrice, bool aHidden)` | `string` |
| `string PlaceMarketOrder(TsgcHTTPBitmexOrderSide aSide, string aSymbol, double aQuantity)` | `string` |
| `string PlaceStopLimitOrder(TsgcHTTPBitmexOrderSide aSide, string aSymbol, double aQuantity, double aStopPrice, double aLimitPrice)` | `string` |
| `string PlaceStopOrder(TsgcHTTPBitmexOrderSide aSide, string aSymbol, double aQuantity, double aStopPrice)` | `string` |
| `string SetPositionIsolate(string aSymbol, bool aEnabled)` | `string` |
| `string SetPositionLeverage(string aSymbol, double aLeverage)` | `string` |
| `string SetPositionRiskLimit(string aSymbol, double aRiskLimit)` | `string` |
| `string SetPositionTransferMargin(string aSymbol, double aAmount)` | `string` |

