# TsgcHTTP_API_Binance_Futures_Rest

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
| `string AutoCancelAllOpenOrders(string Symbol, int CountdownTime)` | `string` |
| `string CancelAllOpenOrders(string Symbol)` | `string` |
| `string CancelOrder(string Symbol, long OrderId, string OrigClientOrderId)` | `string` |
| `string ChangeInitialLeverage(string Symbol, int Leverage)` | `string` |
| `string ChangeMarginType(string Symbol, string MarginType)` | `string` |
| `string ChangePositionMode(bool DualPosition)` | `string` |
| `string Get24hrTicker(string Symbol)` | `string` |
| `string GetAccountBalance()` | `string` |
| `string GetAccountInformation()` | `string` |
| `string GetAccountTradeList(string Symbol, long StartTime, long EndTime, int FromId, int Limit)` | `string` |
| `string GetAggregateTrades(string Symbol, int FromId, long StartTime, long EndTime, int Limit)` | `string` |
| `string GetAllOrders(string Symbol, long OrderId, long StartTime, long EndTime, int Limit)` | `string` |
| `string GetBookTicker(string Symbol)` | `string` |
| `string GetContinuousKLines(string Pair, string ContractType, TsgcHTTPBinanceChartIntervals Interval, long StartTime, long EndTime, int Limit)` | `string` |
| `string GetCurrentPositionMode()` | `string` |
| `string GetExchangeInformation()` | `string` |
| `string GetFundingRateHistory(string Symbol, long StartTime, long EndTime, int Limit)` | `string` |
| `string GetGlobalAccountRatio(string Symbol, TsgcHTTPBinanceFutOpenInterestPeriods Period, int Limit, long StartTime, long EndTime)` | `string` |
| `string GetHistoricalTrades(string Symbol, int Limit, int FromId)` | `string` |
| `string GetIncomeHistory(string Symbol, string IncomeType, long StartTime, long EndTime, int Limit)` | `string` |
| `string GetKLines(string Symbol, TsgcHTTPBinanceChartIntervals Interval, long StartTime, long EndTime, int Limit)` | `string` |
| `string GetMarkPrice(string Symbol)` | `string` |
| `string GetNotionalLeverageBracket(string Symbol)` | `string` |
| `string GetOpenInterest(string Symbol)` | `string` |
| `string GetOpenInterestStatistics(string Symbol, TsgcHTTPBinanceFutOpenInterestPeriods Period, int Limit, long StartTime, long EndTime)` | `string` |
| `string GetOpenOrders(string Symbol)` | `string` |
| `string GetOrderBook(string Symbol, int Limit)` | `string` |
| `string GetPositionInformation(string Symbol)` | `string` |
| `string GetPositionMarginChangeHistory(string Symbol, int Type, long StartTime, long EndTime, int Limit)` | `string` |
| `string GetPremiumIndexKLines(string Symbol, TsgcHTTPBinanceChartIntervals Interval, long StartTime, long EndTime, int Limit)` | `string` |
| `string GetPriceTicker(string Symbol)` | `string` |
| `string GetServerTime()` | `string` |
| `string GetTakerVolume(string Symbol, TsgcHTTPBinanceFutOpenInterestPeriods Period, int Limit, long StartTime, long EndTime)` | `string` |
| `string GetTopTraderAccountRatio(string Symbol, TsgcHTTPBinanceFutOpenInterestPeriods Period, int Limit, long StartTime, long EndTime)` | `string` |
| `string GetTopTraderPositionRatio(string Symbol, TsgcHTTPBinanceFutOpenInterestPeriods Period, int Limit, long StartTime, long EndTime)` | `string` |
| `string GetTrades(string Symbol, int Limit)` | `string` |
| `string ModifyIsolatedPositionMargin(string Symbol, double Amount, int Type, string PositionSide)` | `string` |
| `string NewOrder(string Symbol, string Side, string PositionSide, string Type, string TimeInForce, double Quantity, string ReduceOnly, double Price, string NewClientOrderId, double StopPrice, string ClosePosition, double ActivationPrice, double CallbackRate, string WorkingType, string NewOrderRespType)` | `string` |
| `bool Ping()` | `bool` |
| `string PlaceLimitOrder(TsgcHTTPBinanceOrderSide Side, string Symbol, double Quantity, double LimitPrice)` | `string` |
| `string PlaceMarketOrder(TsgcHTTPBinanceOrderSide Side, string Symbol, double Quantity)` | `string` |
| `string PlaceStopOrder(TsgcHTTPBinanceOrderSide Side, string Symbol, double Quantity, double StopPrice, double LimitPrice)` | `string` |
| `string PlaceTrailingStopOrder(TsgcHTTPBinanceOrderSide Side, string Symbol, double Quantity, double ActivationPrice, double CallbackRate)` | `string` |
| `string QueryCurrentOpenOrder(string Symbol, long OrderId, string OrigClientOrderId)` | `string` |
| `string QueryOrder(string Symbol, long OrderId, string OrigClientOrderId)` | `string` |

