# TsgcHTTP_API_Bybit_Rest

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
| `string AddOrReduceMargin(string Symbol, string Margin, int PositionIdx)` | `string` |
| `string BatchAmendOrder(string Orders)` | `string` |
| `string BatchCancelOrder(string Orders)` | `string` |
| `string BatchPlaceOrder(string Orders)` | `string` |
| `string CancelAllOrders(string Symbol, string BaseCoin, string SettleCoin, string OrderFilter, string StopOrderType)` | `string` |
| `string CancelOrder(string Symbol, string OrderId, string OrderLinkId, string OrderFilter)` | `string` |
| `string CancelWithdrawal(string Id)` | `string` |
| `string ConfirmNewRiskLimit(string Symbol)` | `string` |
| `string CreateInternalTransfer(string TransferId, string Coin, double Amount, string FromAccountType, string ToAccountType)` | `string` |
| `string CreateWithdrawal(string Coin, string Chain, string Address, double Amount, string Tag, int ForceChain, string AccountType)` | `string` |
| `string GetAccountInfo()` | `string` |
| `string GetAllCoinsBalance(string AccountType, string Coin)` | `string` |
| `string GetBorrowHistory(string Currency, long StartTime, long EndTime, int Limit, string Cursor)` | `string` |
| `string GetClosedPNL(string Symbol, long StartTime, long EndTime, int Limit, string Cursor)` | `string` |
| `string GetCoinGreeks(string BaseCoin)` | `string` |
| `string GetCoinInfo(string Coin)` | `string` |
| `string GetCollateralInfo(string Currency)` | `string` |
| `string GetDeliveryPrice(string Symbol, string BaseCoin, int Limit, string Cursor)` | `string` |
| `string GetDepositAddress(string Coin, string ChainType)` | `string` |
| `string GetDepositRecords(string Coin, long StartTime, long EndTime, int Limit, string Cursor)` | `string` |
| `string GetExecution(string Symbol, string OrderId, string OrderLinkId, string BaseCoin, long StartTime, long EndTime, string ExecType, int Limit, string Cursor)` | `string` |
| `string GetFeeRate(string Symbol)` | `string` |
| `string GetFundingRateHistory(string Symbol, long Start, long End, int Limit)` | `string` |
| `string GetHistoricalVolatility(string BaseCoin, int Period, long StartTime, long EndTime)` | `string` |
| `string GetIndexPriceKLine(string Symbol, TsgcBybitKLineInterval Interval, long Start, long End, int Limit)` | `string` |
| `string GetInstrumentsInfo(string Symbol, string Status, string BaseCoin, int Limit, string Cursor)` | `string` |
| `string GetInsurance(string Coin)` | `string` |
| `string GetInternalTransferList(string TransferId, string Coin, string Status, long StartTime, long EndTime, int Limit, string Cursor)` | `string` |
| `string GetKLine(string Symbol, TsgcBybitKLineInterval Interval, long Start, long End, int Limit)` | `string` |
| `string GetLongShortRatio(string Symbol, int Period, int Limit)` | `string` |
| `string GetMarkPriceKLine(string Symbol, TsgcBybitKLineInterval Interval, long Start, long End, int Limit)` | `string` |
| `string GetOpenInterest(string Symbol, int IntervalTime, long StartTime, long EndTime, int Limit, string Cursor)` | `string` |
| `string GetOpenOrders(string Symbol, string BaseCoin, string SettleCoin, string OrderId, string OrderLinkId, int OpenOnly, string OrderFilter, int Limit, string Cursor)` | `string` |
| `string GetOrderBook(string Symbol, int Limit)` | `string` |
| `string GetOrderHistory(string Symbol, string BaseCoin, string SettleCoin, string OrderId, string OrderLinkId, string OrderFilter, string OrderStatus, long StartTime, long EndTime, int Limit, string Cursor)` | `string` |
| `string GetPositionInfo(string Symbol, string Status, string BaseCoin, string SettleCoin, int Limit, string Cursor)` | `string` |
| `string GetPremiumIndexPriceKLine(string Symbol, TsgcBybitKLineInterval Interval, long Start, long End, int Limit)` | `string` |
| `string GetPublicRecentTradingHistory(string Symbol, string BaseCoin, string OptionType, int Limit)` | `string` |
| `string GetRiskLimit(string Symbol)` | `string` |
| `string GetServerTime()` | `string` |
| `string GetTickers(string Symbol, string BaseCoin, string ExpDate)` | `string` |
| `string GetTransactionLog(string AccountType, string Category, string Currency, string BaseCoin, string Type, long StartTime, long EndTime, int Limit, string Cursor)` | `string` |
| `string GetWalletBalance(string Category, string Coin)` | `string` |
| `string GetWithdrawalRecords(string Coin, string WithdrawType, long StartTime, long EndTime, int Limit, string Cursor)` | `string` |
| `string PlaceLimitOrder(string Symbol, TsgcHTTPBybitOrderSide Side, string Qty, string Price)` | `string` |
| `string PlaceMarketOrder(string Symbol, TsgcHTTPBybitOrderSide Side, string Qty, bool ReduceOnly, string StopLoss, string TakeProfit)` | `string` |
| `string SetAutoAddMargin(string Symbol, int AutoAddMargin, int PositionIdx)` | `string` |
| `string SetDCP(int DcpTimeInMs)` | `string` |
| `string SetLeverage(string Symbol, string BuyLeverage, string SellLeverage)` | `string` |
| `string SetMarginMode(string SetMarginMode)` | `string` |
| `string SetRiskLimit(string Symbol, int RiskId, int PositionIdx)` | `string` |
| `string SetTPSLMode(string Symbol, string TPSLMode)` | `string` |
| `string SwitchCrossIsolatedMargin(string Symbol, int TradeMode, string BuyLeverage, string SellLeverage)` | `string` |
| `string SwitchPositionMode(int Mode, string Symbol, string Coin)` | `string` |

