# TsgcHTTP_API_Binance_Rest

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcHTTPBinance_Options BinanceOptions { get; set; }` | [TsgcHTTPBinance_Options](TsgcHTTPBinance_Options.md) |
| `TsgcWSCircuitBreaker CircuitBreaker { get; set; }` | [TsgcWSCircuitBreaker](TsgcWSCircuitBreaker.md) |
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
| `string AcceptConvertQuote(string aQuoteId)` | `string` |
| `string CancelAllOpenOrders(string aSymbol)` | `string` |
| `string CancelConvertLimitOrder(long aOrderId)` | `string` |
| `string CancelOCO(string aSymbol, long aOrderListId, string aListClientOrderId, string aNewClientOrderId)` | `string` |
| `string CancelOrder(string aSymbol, long aOrderId, string aOrigClientOrderId, string aCancelRestrictions)` | `string` |
| `string CancelReplaceOrder(string aSymbol, string aSide, string aType, string aCancelReplaceMode, string aTimeInForce, double aQuantity, double aQuoteOrderQty, double aPrice, string aCancelNewClientOrderId, string aCancelOrigClientOrderId, long aCancelOrderId, string aNewClientOrderId, double aStopPrice, long aTrailingDelta, double aIcebergQty, string aNewOrderRespType, string aSelfTradePreventionMode, string aCancelRestrictions, long aStrategyId, int aStrategyType)` | `string` |
| `string Delete(string aURL, List<string> aHeader, string aBody)` | `string` |
| `void Dispose()` | `void` |
| `string Get(string aURL, List<string> aHeaders, bool aSSE)` | `string` |
| `string Get24hrTicker(string aSymbol)` | `string` |
| `string GetAccountCommission(string aSymbol)` | `string` |
| `string GetAccountInformation(bool aOmitZeroBalances)` | `string` |
| `string GetAccountTradeList(string aSymbol, long aStartTime, long aEndTime, long aFromId, int aLimit)` | `string` |
| `string GetAggregateTrades(string aSymbol, long aFromId, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetAllConvertPairs(string aFromAsset, string aToAsset)` | `string` |
| `string GetAllOCO(long aFromId, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetAllOrders(string aSymbol, long aOrderId, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetAllocations(string aSymbol, long aStartTime, long aEndTime, long aFromAllocationId, int aLimit, long aOrderId)` | `string` |
| `string GetAveragePrice(string aSymbol)` | `string` |
| `string GetBookTicker(string aSymbol)` | `string` |
| `string GetConvertAssetInfo()` | `string` |
| `string GetConvertLimitOpenOrders()` | `string` |
| `string GetConvertOrderStatus(string aOrderId, string aQuoteId)` | `string` |
| `string GetConvertTradeHistory(DateTime aStartTime, DateTime aEndTime, int aLimit)` | `string` |
| `string GetExchangeInformation()` | `string` |
| `string GetHistoricalTrades(string aSymbol, int aLimit, long aFromId)` | `string` |
| `string GetKLines(string aSymbol, TsgcHTTPBinanceChartIntervals aInterval, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetOpenOCO()` | `string` |
| `string GetOpenOrders(string aSymbol)` | `string` |
| `string GetOrderBook(string aSymbol, int aLimit)` | `string` |
| `string GetOrderRateLimitUsage()` | `string` |
| `string GetPreventedMatches(string aSymbol, long aPreventedMatchId, long aOrderId, long aFromPreventedMatchId, int aLimit)` | `string` |
| `string GetPriceTicker(string aSymbol)` | `string` |
| `string GetPriceTickers(string aSymbols)` | `string` |
| `string GetRollingWindowTicker(string aSymbol, string aSymbols, string aWindowSize)` | `string` |
| `string GetServerTime()` | `string` |
| `string GetTrades(string aSymbol, int aLimit)` | `string` |
| `string GetTradingDayTicker(string aSymbol, string aSymbols, string aType)` | `string` |
| `string GetUIKLines(string aSymbol, TsgcHTTPBinanceChartIntervals aInterval, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetWalletAccountAPITradingStatus()` | `string` |
| `string GetWalletAccountStatus()` | `string` |
| `string GetWalletAllCoinsInformation()` | `string` |
| `string GetWalletApiKeyPermission()` | `string` |
| `string GetWalletAssetDetail(string aAsset)` | `string` |
| `string GetWalletAssetDividendRecord(string aAsset, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetWalletAssetsConvertedBNB()` | `string` |
| `string GetWalletDailyAccountSnapshot(string aType, long aStartTime, long aEndTime, int aLimit)` | `string` |
| `string GetWalletDepositAddress(string aCoin, string aNetwork)` | `string` |
| `string GetWalletDepositHistory(string aCoin, int aStatus, long aStartTime, long aEndTime, int aOffset, int aLimit)` | `string` |
| `string GetWalletDustLog(long aStartTime, long aEndTime)` | `string` |
| `string GetWalletFundingWallet(string aAsset, bool aNeetBTCValuation)` | `string` |
| `string GetWalletQueryUserUniversalTransferHistory(string aType, long aStartTime, long aEndTime, int aCurrent, int aSize, string aFromSymbol, string aToSymbol)` | `string` |
| `string GetWalletSystemStatus()` | `string` |
| `string GetWalletTradeFee(string aSymbol)` | `string` |
| `string GetWalletUserAsset(string aAsset, bool aNeetBTCValuation)` | `string` |
| `string GetWalletWithdrawHistory(string aCoin, string aOrderId, int aStatus, long aStartTime, long aEndTime, int aOffset, int aLimit)` | `string` |
| `string NewOCO(string aSymbol, string aSide, double aQuantity, double aPrice, double aStopPrice, string aListClientOrderId, string aLimitClientOrderId, double aLimitIcebergQty, string aStopClientOrderId, double aStopLimitPrice, double aStopIcebergQty, string aStopLimitTimeInForce, string aNewOrderRespType)` | `string` |
| `string NewOrder(string aSymbol, string aSide, string aType, string aTimeInForce, double aQuantity, double aQuoteOrderQty, double aPrice, string aNewClientOrderId, double aStopPrice, double aIcebergQty, long aTrailingDelta, string aNewOrderRespType, string aSelfTradePreventionMode, long aStrategyId, int aStrategyType)` | `string` |
| `string NewOrderListOCO(string aSymbol, string aSide, double aQuantity, string aAboveType, string aBelowType, string aAboveClientOrderId, double aAboveIcebergQty, double aAbovePrice, double aAboveStopPrice, long aAboveTrailingDelta, string aAboveTimeInForce, string aBelowClientOrderId, double aBelowIcebergQty, double aBelowPrice, double aBelowStopPrice, long aBelowTrailingDelta, string aBelowTimeInForce, string aListClientOrderId, string aNewOrderRespType, string aSelfTradePreventionMode)` | `string` |
| `string NewOrderListOTO(string aSymbol, string aWorkingType, string aWorkingSide, double aWorkingQuantity, double aWorkingPrice, string aPendingType, string aPendingSide, double aPendingQuantity, string aWorkingClientOrderId, string aWorkingTimeInForce, double aWorkingIcebergQty, string aPendingClientOrderId, double aPendingPrice, double aPendingStopPrice, long aPendingTrailingDelta, string aPendingTimeInForce, double aPendingIcebergQty, string aListClientOrderId, string aNewOrderRespType, string aSelfTradePreventionMode)` | `string` |
| `string NewOrderListOTOCO(string aSymbol, string aWorkingType, string aWorkingSide, double aWorkingQuantity, double aWorkingPrice, string aPendingSide, string aPendingAboveType, string aPendingBelowType, double aPendingQuantity, string aWorkingClientOrderId, string aWorkingTimeInForce, double aWorkingIcebergQty, string aPendingAboveClientOrderId, double aPendingAbovePrice, double aPendingAboveStopPrice, long aPendingAboveTrailingDelta, string aPendingAboveTimeInForce, double aPendingAboveIcebergQty, string aPendingBelowClientOrderId, double aPendingBelowPrice, double aPendingBelowStopPrice, long aPendingBelowTrailingDelta, string aPendingBelowTimeInForce, double aPendingBelowIcebergQty, string aListClientOrderId, string aNewOrderRespType, string aSelfTradePreventionMode)` | `string` |
| `string NewSOROrder(string aSymbol, string aSide, string aType, double aQuantity, string aTimeInForce, double aPrice, string aNewClientOrderId, string aNewOrderRespType, double aIcebergQty, string aSelfTradePreventionMode, long aStrategyId, int aStrategyType)` | `string` |
| `string Patch(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `bool Ping()` | `bool` |
| `string PlaceConvertLimitOrder(string aBaseAsset, string aQuoteAsset, TsgcHTTPBinanceOrderSide aSide, double aLimitPrice, double aBaseAmount, double aQuoteAmount, TsgcHTTPBinanceConvertOrderExpiredType aExpiredType, string aWalletType)` | `string` |
| `string PlaceLimitMakerOrder(TsgcHTTPBinanceOrderSide aSide, string aSymbol, double aQuantity, double aPrice)` | `string` |
| `string PlaceLimitOrder(TsgcHTTPBinanceOrderSide aSide, string aSymbol, double aQuantity, double aLimitPrice)` | `string` |
| `string PlaceMarketOrder(TsgcHTTPBinanceOrderSide aSide, string aSymbol, double aQuantity)` | `string` |
| `string PlaceMarketQuoteOrder(TsgcHTTPBinanceOrderSide aSide, string aSymbol, double aQuoteOrderQty)` | `string` |
| `string PlaceStopOrder(TsgcHTTPBinanceOrderSide aSide, string aSymbol, double aQuantity, double aStopPrice, double aLimitPrice)` | `string` |
| `string PlaceStopTrailingOrder(TsgcHTTPBinanceOrderSide aSide, string aSymbol, double aQuantity, long aTrailingDelta, double aLimitPrice)` | `string` |
| `string PlaceTakeProfitOrder(TsgcHTTPBinanceOrderSide aSide, string aSymbol, double aQuantity, double aStopPrice, double aLimitPrice)` | `string` |
| `string PlaceTakeProfitTrailingOrder(TsgcHTTPBinanceOrderSide aSide, string aSymbol, double aQuantity, long aTrailingDelta, double aLimitPrice)` | `string` |
| `string Post(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Post(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string Put(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Query(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Query(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string QueryOCO(string aSymbol, long aOrderListId, string aOrigClientOrderId)` | `string` |
| `string QueryOrder(string aSymbol, long aOrderId, string aOrigClientOrderId)` | `string` |
| `string SendConvertQuoteRequest(string aFromAsset, string aToAsset, double aFromAmount, double aToAmount, string aWalletType, string aValidTime)` | `string` |
| `string SetWalletDisableFastWithdrawSwitch()` | `string` |
| `string SetWalletEnableFastWithdrawSwitch()` | `string` |
| `long SyncServerTime()` | `long` |
| `string TestNewOrder(string aSymbol, string aSide, string aType, string aTimeInForce, double aQuantity, double aQuoteOrderQty, double aPrice, string aNewClientOrderId, double aStopPrice, double aIcebergQty, long aTrailingDelta, string aNewOrderRespType, string aSelfTradePreventionMode, long aStrategyId, int aStrategyType)` | `string` |
| `string TestSOROrder(string aSymbol, string aSide, string aType, double aQuantity, string aTimeInForce, double aPrice, string aNewClientOrderId, string aNewOrderRespType, double aIcebergQty, string aSelfTradePreventionMode, long aStrategyId, int aStrategyType)` | `string` |
| `string WalletDustTransfer(string aAsset)` | `string` |
| `string WalletUserUniversalTransfer(string aType, string aAsset, double aAmount, string aFromSymbol, string aToSymbol)` | `string` |
| `string WalletWithdraw(string aCoin, string aAddress, double aAmount, string aOrderId, string aNetworkd, string aAddressTag, bool aTransactionFeeFlag, string aName, int aWalletType)` | `string` |

