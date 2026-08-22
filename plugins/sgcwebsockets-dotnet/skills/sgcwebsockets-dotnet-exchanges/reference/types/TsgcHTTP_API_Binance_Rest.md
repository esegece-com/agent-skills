# TsgcHTTP_API_Binance_Rest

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
| `string CancelAllOpenOrders(string Symbol)` | `string` |
| `string CancelOCO(string Symbol, int OrderListId, string ListClientOrderId)` | `string` |
| `string CancelOrder(string Symbol, long OrderId, string OrigClientOrderId)` | `string` |
| `string Get24hrTicker(string Symbol)` | `string` |
| `string GetAccountCommission(string Symbol)` | `string` |
| `string GetAccountInformation()` | `string` |
| `string GetAccountTradeList(string Symbol, long StartTime, long EndTime, int FromId, int Limit)` | `string` |
| `string GetAggregateTrades(string Symbol, int FromId, long StartTime, long EndTime, int Limit)` | `string` |
| `string GetAllOCO(int FromId, long StartTime, long EndTime, int Limit)` | `string` |
| `string GetAllOrders(string Symbol, long OrderId, long StartTime, long EndTime, int Limit)` | `string` |
| `string GetAveragePrice(string Symbol)` | `string` |
| `string GetBookTicker(string Symbol)` | `string` |
| `string GetExchangeInformation()` | `string` |
| `string GetHistoricalTrades(string Symbol, int Limit, int FromId)` | `string` |
| `string GetKLines(string Symbol, TsgcHTTPBinanceChartIntervals Interval, long StartTime, long EndTime, int Limit)` | `string` |
| `string GetOpenOCO()` | `string` |
| `string GetOpenOrders(string Symbol)` | `string` |
| `string GetOrderBook(string Symbol, int Limit)` | `string` |
| `string GetOrderRateLimitUsage()` | `string` |
| `string GetPriceTicker(string Symbol)` | `string` |
| `string GetRollingWindowTicker(string Symbol)` | `string` |
| `string GetServerTime()` | `string` |
| `string GetTrades(string Symbol, int Limit)` | `string` |
| `string GetTradingDayTicker(string Symbol)` | `string` |
| `string GetUIKLines(string Symbol, TsgcHTTPBinanceChartIntervals Interval, long StartTime, long EndTime, int Limit)` | `string` |
| `string GetWalletAccountAPITradingStatus()` | `string` |
| `string GetWalletAccountStatus()` | `string` |
| `string GetWalletAllCoinsInformation()` | `string` |
| `string GetWalletApiKeyPermission()` | `string` |
| `string GetWalletDailyAccountSnapshot()` | `string` |
| `string GetWalletDepositHistory()` | `string` |
| `string GetWalletSystemStatus()` | `string` |
| `string GetWalletWithdrawHistory()` | `string` |
| `string NewOCO(string Symbol, string Side, double Quantity, double Price, double StopPrice, string ListClientOrderId, string LimitClientOrderId, double LimitIcebergQty, string StopClientOrderId, double StopLimitPrice, double StopIcebergQty, string StopLimitTimeInForce, string NewOrderRespType)` | `string` |
| `string NewOrder(string Symbol, string Side, string Type, string TimeInForce, double Quantity, double QuoteOrderQty, double Price, string NewClientOrderId, double StopPrice, double IcebergQty, long TrailingDelta, string NewOrderRespType)` | `string` |
| `bool Ping()` | `bool` |
| `string PlaceLimitMakerOrder(TsgcHTTPBinanceOrderSide Side, string Symbol, double Quantity, double Price)` | `string` |
| `string PlaceLimitOrder(TsgcHTTPBinanceOrderSide Side, string Symbol, double Quantity, double LimitPrice)` | `string` |
| `string PlaceMarketOrder(TsgcHTTPBinanceOrderSide Side, string Symbol, double Quantity)` | `string` |
| `string PlaceMarketQuoteOrder(TsgcHTTPBinanceOrderSide Side, string Symbol, double QuoteOrderQty)` | `string` |
| `string PlaceStopOrder(TsgcHTTPBinanceOrderSide Side, string Symbol, double Quantity, double StopPrice, double LimitPrice)` | `string` |
| `string PlaceStopTrailingOrder(TsgcHTTPBinanceOrderSide Side, string Symbol, double Quantity, long TrailingDelta, double LimitPrice)` | `string` |
| `string PlaceTakeProfitOrder(TsgcHTTPBinanceOrderSide Side, string Symbol, double Quantity, double StopPrice, double LimitPrice)` | `string` |
| `string PlaceTakeProfitTrailingOrder(TsgcHTTPBinanceOrderSide Side, string Symbol, double Quantity, long TrailingDelta, double LimitPrice)` | `string` |
| `string QueryOCO(string Symbol, int OrderListId, string OrigClientOrderId)` | `string` |
| `string QueryOrder(string Symbol, long OrderId, string OrigClientOrderId)` | `string` |
| `string TestNewOrder(string Symbol, string Side, string Type, string TimeInForce, double Quantity, double QuoteOrderQty, double Price, string NewClientOrderId, double StopPrice, double IcebergQty, long TrailingDelta, string NewOrderRespType)` | `string` |
| `string WalletWithdraw(string Coin, string Address, double Amount)` | `string` |

