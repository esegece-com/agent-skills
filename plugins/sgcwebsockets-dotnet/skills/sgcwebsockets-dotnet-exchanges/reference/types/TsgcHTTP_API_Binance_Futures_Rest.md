# TsgcHTTP_API_Binance_Futures_Rest

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcHTTPBinance_Options BinanceOptions { get; set; }` | [TsgcHTTPBinance_Options](TsgcHTTPBinance_Options.md) |
| `TsgcWSCircuitBreaker CircuitBreaker { get; set; }` | [TsgcWSCircuitBreaker](TsgcWSCircuitBreaker.md) |
| `TsgcHTTPBinanceFuturesContracts FuturesContracts { get; set; }` | [TsgcHTTPBinanceFuturesContracts](TsgcHTTPBinanceFuturesContracts.md) |
| `int MaxChunkSize { get; set; }` | `int` |
| `long MaxResponseSize { get; set; }` | `long` |
| `bool NoInsecureRedirect { get; set; }` | `bool` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](TwsNotifyEvent.md) |
| `TsgcHTTPRateLimit_Options RateLimit { get; set; }` | [TsgcHTTPRateLimit_Options](TsgcHTTPRateLimit_Options.md) |
| `int ReadTimeout { get; set; }` | `int` |
| `bool RejectPublicSuffixCookies { get; set; }` | `bool` |
| `TsgcIdHTTPRetry_Options RetryOptions { get; set; }` | [TsgcIdHTTPRetry_Options](TsgcIdHTTPRetry_Options.md) |
| `long ServerTimeOffset { get; }` | `long` |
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
| `string AutoCancelAllOpenOrders(string aSymbol, int aCountdownTime)` | `string` |
| `string CancelAllOpenOrders(string aSymbol)` | `string` |
| `string CancelBatchOrders(string aSymbol, string aOrderIdList, string aOrigClientOrderIdList)` | `string` |
| `string CancelOrder(string aSymbol, long aOrderId, string aOrigClientOrderId)` | `string` |
| `string ChangeInitialLeverage(string aSymbol, int aLeverage)` | `string` |
| `string ChangeMarginType(string aSymbol, string aMarginType)` | `string` |
| `string ChangeMultiAssetsMode(bool aMultiAssetsMargin)` | `string` |
| `string ChangePositionMode(bool aDualPosition)` | `string` |
| `string CloseListenKey()` | `string` |
| `string CountdownCancelAll(string aSymbol, int aCountdownTime)` | `string` |
| `string CreateListenKey()` | `string` |
| `string Delete(string aURL, List<string> aHeader, string aBody)` | `string` |
| `void Dispose()` | `void` |
| `string Get(string aURL, List<string> aHeaders, bool aSSE)` | `string` |
| `string Get24hrTicker(string aSymbol)` | `string` |
| `string GetADLQuantile(string aSymbol)` | `string` |
| `string GetAccountBalance()` | `string` |
| `string GetAccountBalanceV3()` | `string` |
| `string GetAccountConfig()` | `string` |
| `string GetAccountInformation()` | `string` |
| `string GetAccountInformationV3()` | `string` |
| `string GetAccountTradeList(string aSymbol, long aStartTime, long aEndTime, long aFromId, int aLimit)` | `string` |
| `string GetAggregateTrades(string aSymbol, long aFromId, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetAllOrders(string aSymbol, long aOrderId, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetApiTradingStatus(string aSymbol)` | `string` |
| `string GetAssetIndex(string aSymbol)` | `string` |
| `string GetBasis(string aPair, string aContractType, TsgcHTTPBinanceFutOpenInterestPeriods aPeriod, int aLimit, long aStartTime, long aEndTime)` | `string` |
| `string GetBookTicker(string aSymbol)` | `string` |
| `string GetCommissionRate(string aSymbol)` | `string` |
| `string GetConstituents(string aSymbol)` | `string` |
| `string GetContinuousKLines(string aPair, string aContractType, TsgcHTTPBinanceChartIntervals aInterval, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetCurrentPositionMode()` | `string` |
| `string GetDeliveryPrice(string aPair)` | `string` |
| `string GetExchangeInformation()` | `string` |
| `string GetFeeBurn()` | `string` |
| `string GetForceOrders(string aSymbol, string aAutoCloseType, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetFundingInfo()` | `string` |
| `string GetFundingRateHistory(string aSymbol, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetGlobalAccountRatio(string aSymbol, TsgcHTTPBinanceFutOpenInterestPeriods aPeriod, int aLimit, long aStartTime, long aEndTime)` | `string` |
| `string GetHistoricalTrades(string aSymbol, int aLimit, long aFromId)` | `string` |
| `string GetIncomeHistory(string aSymbol, string aIncomeType, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetIndexInfo(string aSymbol)` | `string` |
| `string GetIndexPriceKLines(string aPair, TsgcHTTPBinanceChartIntervals aInterval, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetKLines(string aSymbol, TsgcHTTPBinanceChartIntervals aInterval, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetMarkPrice(string aSymbol)` | `string` |
| `string GetMarkPriceKLines(string aSymbol, TsgcHTTPBinanceChartIntervals aInterval, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetMultiAssetsMode()` | `string` |
| `string GetNotionalLeverageBracket(string aSymbol)` | `string` |
| `string GetOpenInterest(string aSymbol)` | `string` |
| `string GetOpenInterestStatistics(string aSymbol, TsgcHTTPBinanceFutOpenInterestPeriods aPeriod, int aLimit, long aStartTime, long aEndTime)` | `string` |
| `string GetOpenOrders(string aSymbol)` | `string` |
| `string GetOrderAmendment(string aSymbol, long aOrderId, string aOrigClientOrderId, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetOrderBook(string aSymbol, int aLimit)` | `string` |
| `string GetOrderRateLimit()` | `string` |
| `string GetPositionInformation(string aSymbol)` | `string` |
| `string GetPositionInformationV3(string aSymbol)` | `string` |
| `string GetPositionMarginChangeHistory(string aSymbol, int aType, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetPremiumIndexKLines(string aSymbol, TsgcHTTPBinanceChartIntervals aInterval, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetPriceTicker(string aSymbol)` | `string` |
| `string GetPriceTickerV2(string aSymbol)` | `string` |
| `string GetPriceTickers(string aSymbols)` | `string` |
| `string GetServerTime()` | `string` |
| `string GetSymbolConfig(string aSymbol)` | `string` |
| `string GetTakerVolume(string aSymbol, TsgcHTTPBinanceFutOpenInterestPeriods aPeriod, int aLimit, long aStartTime, long aEndTime)` | `string` |
| `string GetTopTraderAccountRatio(string aSymbol, TsgcHTTPBinanceFutOpenInterestPeriods aPeriod, int aLimit, long aStartTime, long aEndTime)` | `string` |
| `string GetTopTraderPositionRatio(string aSymbol, TsgcHTTPBinanceFutOpenInterestPeriods aPeriod, int aLimit, long aStartTime, long aEndTime)` | `string` |
| `string GetTrades(string aSymbol, int aLimit)` | `string` |
| `string KeepAliveListenKey()` | `string` |
| `string ModifyBatchOrders(string aBatchOrders)` | `string` |
| `string ModifyIsolatedPositionMargin(string aSymbol, double aAmount, int aType, string aPositionSide)` | `string` |
| `string ModifyOrder(string aSymbol, long aOrderId, string aOrigClientOrderId, string aSide, double aQuantity, double aPrice, string aPriceMatch)` | `string` |
| `string NewBatchOrders(string aBatchOrders)` | `string` |
| `string NewOrder(string aSymbol, string aSide, string aPositionSide, string aType, string aTimeInForce, double aQuantity, string aReduceOnly, double aPrice, string aNewClientOrderId, double aStopPrice, string aClosePosition, double aActivationPrice, double aCallbackRate, string aWorkingType, string aNewOrderRespType, string aPriceMatch, string aSelfTradePreventionMode, long aGoodTillDate, string aPriceProtect)` | `string` |
| `string Patch(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `bool Ping()` | `bool` |
| `string PlaceLimitOrder(TsgcHTTPBinanceOrderSide aSide, string aSymbol, double aQuantity, double aLimitPrice)` | `string` |
| `string PlaceMarketOrder(TsgcHTTPBinanceOrderSide aSide, string aSymbol, double aQuantity)` | `string` |
| `string PlaceStopOrder(TsgcHTTPBinanceOrderSide aSide, string aSymbol, double aQuantity, double aStopPrice, double aLimitPrice)` | `string` |
| `string PlaceTrailingStopOrder(TsgcHTTPBinanceOrderSide aSide, string aSymbol, double aQuantity, double aActivationPrice, double aCallbackRate)` | `string` |
| `string Post(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Post(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string Put(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Query(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Query(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string QueryCurrentOpenOrder(string aSymbol, long aOrderId, string aOrigClientOrderId)` | `string` |
| `string QueryOrder(string aSymbol, long aOrderId, string aOrigClientOrderId)` | `string` |
| `string SetFeeBurn(bool aFeeBurn)` | `string` |
| `long SyncServerTime()` | `long` |
| `string TestNewOrder(string aSymbol, string aSide, string aPositionSide, string aType, string aTimeInForce, double aQuantity, string aReduceOnly, double aPrice, string aNewClientOrderId, double aStopPrice, string aClosePosition, double aActivationPrice, double aCallbackRate, string aWorkingType, string aNewOrderRespType)` | `string` |

