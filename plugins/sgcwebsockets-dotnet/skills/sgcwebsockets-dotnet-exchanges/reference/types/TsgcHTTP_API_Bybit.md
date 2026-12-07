# TsgcHTTP_API_Bybit

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSBybitClient BybitClient { get; set; }` | [TsgcWSBybitClient](TsgcWSBybitClient.md) |
| `TsgcHTTPBybit_Options BybitOptions { get; set; }` | [TsgcHTTPBybit_Options](TsgcHTTPBybit_Options.md) |
| `TsgcWSCircuitBreaker CircuitBreaker { get; set; }` | [TsgcWSCircuitBreaker](TsgcWSCircuitBreaker.md) |
| `int MaxChunkSize { get; set; }` | `int` |
| `long MaxResponseSize { get; set; }` | `long` |
| `bool NoInsecureRedirect { get; set; }` | `bool` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](TwsNotifyEvent.md) |
| `TsgcHTTPRateLimit_Options RateLimit { get; set; }` | [TsgcHTTPRateLimit_Options](TsgcHTTPRateLimit_Options.md) |
| `int ReadTimeout { get; set; }` | `int` |
| `bool RejectPublicSuffixCookies { get; set; }` | `bool` |
| `TsgcIdHTTPRetry_Options RetryOptions { get; set; }` | [TsgcIdHTTPRetry_Options](TsgcIdHTTPRetry_Options.md) |
| `bool StripAuthOnCrossHostRedirect { get; set; }` | `bool` |
| `TsgcHTTPTLS_Options TLSOptions { get; set; }` | [TsgcHTTPTLS_Options](TsgcHTTPTLS_Options.md) |
| `bool UseChunkedTransferEncoding { get; set; }` | `bool` |
| `bool UseExpect100Continue { get; set; }` | `bool` |

## Events

| Event | Handler |
| --- | --- |
| `OnHTTPAPIException` | [TsgcHTTPAPIExceptionEvent](TsgcHTTPAPIExceptionEvent.md) |
| `OnHTTPAPISSE` | [TsgcHTTPAPISSEEvent](TsgcHTTPAPISSEEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Abort()` | `void` |
| `string AddOrReduceMargin(string aSymbol, string aMargin, int aPositionIdx)` | `string` |
| `string AmendOrder(TsgcBybitOrder aOrder)` | `string` |
| `string BatchAmendOrder(string aOrders)` | `string` |
| `string BatchCancelOrder(string aOrders)` | `string` |
| `string BatchPlaceOrder(string aOrders)` | `string` |
| `string CancelAllOrders(string aSymbol, string aBaseCoin, string aSettleCoin, string aOrderFilter, string aStopOrderType)` | `string` |
| `string CancelOrder(string aSymbol, string aOrderId, string aOrderLinkId, string aOrderFilter)` | `string` |
| `string CancelWithdrawal(string aId)` | `string` |
| `string ConfirmNewRiskLimit(string aSymbol)` | `string` |
| `string CreateInternalTransfer(string aTransferId, string aCoin, double aAmount, string aFromAccountType, string aToAccountType)` | `string` |
| `string CreateWithdrawal(string aCoin, string aChain, string aAddress, double aAmount, string aTag, int aForceChain, string aAccountType)` | `string` |
| `string Delete(string aURL, List<string> aHeader, string aBody)` | `string` |
| `void Dispose()` | `void` |
| `string Get(string aURL, List<string> aHeaders, bool aSSE)` | `string` |
| `string GetAccountInfo()` | `string` |
| `string GetAllCoinsBalance(string aAccountType, string aCoin)` | `string` |
| `string GetBorrowHistory(string aCurrency, long aStartTime, long aEndTime, int aLimit, string aCursor)` | `string` |
| `string GetClosedPNL(string aSymbol, long aStartTime, long aEndTime, int aLimit, string aCursor)` | `string` |
| `string GetCoinGreeks(string aBaseCoin)` | `string` |
| `string GetCoinInfo(string aCoin)` | `string` |
| `string GetCollateralInfo(string aCurrency)` | `string` |
| `string GetDeliveryPrice(string aSymbol, string aBaseCoin, int aLimit, string aCursor)` | `string` |
| `string GetDepositAddress(string aCoin, string aChainType)` | `string` |
| `string GetDepositRecords(string aCoin, long aStartTime, long aEndTime, int aLimit, string aCursor)` | `string` |
| `string GetExecution(string aSymbol, string aOrderId, string aOrderLinkId, string aBaseCoin, long aStartTime, long aEndTime, string aExecType, int aLimit, string aCursor)` | `string` |
| `string GetFeeRate(string aSymbol)` | `string` |
| `string GetFundingRateHistory(string aSymbol, long aStart, long aEnd, int aLimit)` | `string` |
| `string GetHistoricalVolatility(string aBaseCoin, int aPeriod, long aStartTime, long aEndTime)` | `string` |
| `string GetIndexPriceKLine(string aSymbol, TsgcBybitKLineInterval aInterval, long aStart, long aEnd, int aLimit)` | `string` |
| `string GetInstrumentsInfo(string aSymbol, string aStatus, string aBaseCoin, int aLimit, string aCursor)` | `string` |
| `string GetInsurance(string aCoin)` | `string` |
| `string GetInternalTransferList(string aTransferId, string aCoin, string aStatus, long aStartTime, long aEndTime, int aLimit, string aCursor)` | `string` |
| `string GetKLine(string aSymbol, TsgcBybitKLineInterval aInterval, long aStart, long aEnd, int aLimit)` | `string` |
| `string GetLongShortRatio(string aSymbol, TsgcBybitKLineInterval aPeriod, int aLimit)` | `string` |
| `string GetMarkPriceKLine(string aSymbol, TsgcBybitKLineInterval aInterval, long aStart, long aEnd, int aLimit)` | `string` |
| `string GetOpenInterest(string aSymbol, TsgcBybitKLineInterval aIntervalTime, long aStartTime, long aEndTime, int aLimit, string aCursor)` | `string` |
| `string GetOpenOrders(string aSymbol, string aBaseCoin, string aSettleCoin, string aOrderId, string aOrderLinkId, int aOpenOnly, string aOrderFilter, int aLimit, string aCursor)` | `string` |
| `string GetOrderBook(string aSymbol, int aLimit)` | `string` |
| `string GetOrderHistory(string aSymbol, string aBaseCoin, string aSettleCoin, string aOrderId, string aOrderLinkId, string aOrderFilter, string aOrderStatus, long aStartTime, long aEndTime, int aLimit, string aCursor)` | `string` |
| `string GetPositionInfo(string aSymbol, string aStatus, string aBaseCoin, string aSettleCoin, int aLimit, string aCursor)` | `string` |
| `string GetPremiumIndexPriceKLine(string aSymbol, TsgcBybitKLineInterval aInterval, long aStart, long aEnd, int aLimit)` | `string` |
| `string GetPublicRecentTradingHistory(string aSymbol, string aBaseCoin, string aOptionType, int aLimit)` | `string` |
| `string GetRiskLimit(string aSymbol)` | `string` |
| `string GetServerTime()` | `string` |
| `string GetTickers(string aSymbol, string aBaseCoin, string aExpDate)` | `string` |
| `string GetTransactionLog(string aAccountType, string aCategory, string aCurrency, string aBaseCoin, string aType, long aStartTime, long aEndTime, int aLimit, string aCursor)` | `string` |
| `string GetWalletBalance(string aCategory, string aCoin)` | `string` |
| `string GetWithdrawalRecords(string aCoin, string aWithdrawType, long aStartTime, long aEndTime, int aLimit, string aCursor)` | `string` |
| `string Patch(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string PlaceLimitOrder(string aSymbol, TsgcHTTPBybitOrderSide aSide, string aQty, string aPrice)` | `string` |
| `string PlaceMarketOrder(string aSymbol, TsgcHTTPBybitOrderSide aSide, string aQty, bool aReduceOnly, string aStopLoss, string aTakeProfit)` | `string` |
| `string PlaceOrder(TsgcBybitOrder aOrder)` | `string` |
| `string Post(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Post(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string Put(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Query(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Query(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string SetAutoAddMargin(string aSymbol, int aAutoAddMargin, int aPositionIdx)` | `string` |
| `string SetDCP(int aDcpTimeInMs)` | `string` |
| `string SetLeverage(string aSymbol, string aBuyLeverage, string aSellLeverage)` | `string` |
| `string SetMarginMode(string aSetMarginMode)` | `string` |
| `string SetRiskLimit(string aSymbol, int aRiskId, int aPositionIdx)` | `string` |
| `string SetTPSLMode(string aSymbol, string aTPSLMode)` | `string` |
| `string SetTradingStop(TsgcBybitStopOrder aStop)` | `string` |
| `string SwitchCrossIsolatedMargin(string aSymbol, int aTradeMode, string aBuyLeverage, string aSellLeverage)` | `string` |
| `string SwitchPositionMode(int aMode, string aSymbol, string aCoin)` | `string` |

