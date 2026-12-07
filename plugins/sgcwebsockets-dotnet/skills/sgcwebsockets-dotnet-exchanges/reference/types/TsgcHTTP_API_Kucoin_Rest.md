# TsgcHTTP_API_Kucoin_Rest

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSCircuitBreaker CircuitBreaker { get; set; }` | [TsgcWSCircuitBreaker](TsgcWSCircuitBreaker.md) |
| `TsgcHTTPKucoin_Options KucoinOptions { get; set; }` | [TsgcHTTPKucoin_Options](TsgcHTTPKucoin_Options.md) |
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
| `string ApplyWithdraw(string aCurrency, string aAddress, double aAmount, string aMemo, bool aIsInner, string aRemark, string aChain, string aFeeDeductType)` | `string` |
| `string CancelAllHFOrders(string aSymbol)` | `string` |
| `string CancelAllOrders(string aSymbol, TsgcHTTPKucoinTradeType aTradeType)` | `string` |
| `string CancelAllStopOrders(string aSymbol, TsgcHTTPKucoinTradeType aTradeType, string aOrderIds)` | `string` |
| `string CancelHFOrder(string aOrderId, string aSymbol)` | `string` |
| `string CancelHFOrderByClientOid(string aClientOid, string aSymbol)` | `string` |
| `string CancelOrder(string aOrderId)` | `string` |
| `string CancelOrderByClientOid(string aClientOid)` | `string` |
| `string CancelStopOrder(string aOrderId)` | `string` |
| `string CancelStopOrderByClientOid(string aClientOid, string aSymbol)` | `string` |
| `string CancelWithdraw(string aWithdrawalId)` | `string` |
| `string CreateDepositAddress(string aCurrency, string aChain)` | `string` |
| `string Delete(string aURL, List<string> aHeader, string aBody)` | `string` |
| `void Dispose()` | `void` |
| `string Get(string aURL, List<string> aHeaders, bool aSSE)` | `string` |
| `string Get24hrStats(string aSymbol)` | `string` |
| `string GetAccount(string aAccountId)` | `string` |
| `string GetAccountBalanceSubAccount(string aSubUserId)` | `string` |
| `string GetAccountLedgers(string aCurrency, string aDirection, string aBizType, long aStartAt, long aEndAt)` | `string` |
| `string GetAllSubAccounts()` | `string` |
| `string GetAllTickers()` | `string` |
| `string GetCurrencies()` | `string` |
| `string GetCurrencyDetail(string aCurrency, string aChain)` | `string` |
| `string GetDepositAddresses(string aCurrency, string aChain)` | `string` |
| `string GetDepositList(string aCurrency, string aStatus, long aStartAt, long aEndAt)` | `string` |
| `string GetFiatPrice(string aBase, string aCurrencies)` | `string` |
| `string GetFullOrderBook(string aSymbol)` | `string` |
| `string GetHFActiveOrders(string aSymbol)` | `string` |
| `string GetHFDoneOrders(string aSymbol, TsgcHTTPKucoinOrderSide aSide, TsgcHTTPKucoinOrderType aOrderType, long aStartAt, long aEndAt, long aLastId, int aLimit)` | `string` |
| `string GetHFOrder(string aOrderId, string aSymbol)` | `string` |
| `string GetHistoricalWithdrawalsList(int aCurrentPage, int aPageSize, string aCurrency, long aStartAt, long aEndAt, string aStatus)` | `string` |
| `string GetHistories(string aSymbol)` | `string` |
| `string GetKLines(string aSymbol, TsgcHTTPKucoinChartIntervals aInterval, long aStartAt, long aEndAt)` | `string` |
| `string GetListAccounts()` | `string` |
| `string GetMarketList()` | `string` |
| `string GetOrder(string aOrderId)` | `string` |
| `string GetOrderByClientOid(string aClientOid)` | `string` |
| `string GetPartOrderBook1(string aSymbol)` | `string` |
| `string GetPartOrderBook100(string aSymbol)` | `string` |
| `string GetPartOrderBook20(string aSymbol)` | `string` |
| `string GetRecentFills()` | `string` |
| `string GetRecentOrders()` | `string` |
| `string GetServerTime()` | `string` |
| `string GetServiceStatus()` | `string` |
| `string GetStopOrder(string aOrderId)` | `string` |
| `string GetStopOrderByClientOid(string aClientOid)` | `string` |
| `string GetSymbolList(string aMarket)` | `string` |
| `string GetTicker(string aSymbol)` | `string` |
| `string GetTradeFees(string aSymbols)` | `string` |
| `string GetWithdrawalsList(string aCurrency, string aStatus, long aStartAt, long aEndAt)` | `string` |
| `string GetWithdrawalsQuotas(string aCurrency, string aChain)` | `string` |
| `string InnerTransfer(string aClientOid, string aCurrency, TsgcHTTPKucoinTransferFrom aFrom, TsgcHTTPKucoinTransferTo aTo, double aAmount, string aFromTag, string aToTag)` | `string` |
| `string ListFills(string aOrderId, string aSymbol, TsgcHTTPKucoinOrderSide aSide, TsgcHTTPKucoinOrderType aOrderType, long aStartAt, long aEndAt, TsgcHTTPKucoinTradeType aTradeType)` | `string` |
| `string ListOrders(string aStatus, string aSymbol, TsgcHTTPKucoinOrderSide aSide, TsgcHTTPKucoinOrderType aOrderType, TsgcHTTPKucoinTradeType aTradeType, long aStartAt, long aEndAt)` | `string` |
| `string ListStopOrders(string aSymbol, TsgcHTTPKucoinOrderSide aSide, TsgcHTTPKucoinOrderType aOrderType, TsgcHTTPKucoinTradeType aTradeType, long aStartAt, long aEndAt, int aCurrentPage, string aOrderIds, int aPageSize)` | `string` |
| `string Patch(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string PlaceHFOrder(TsgcHTTPKucoinSpotOrder aOrder)` | `string` |
| `string PlaceLimitOrder(TsgcHTTPKucoinOrderSide aSide, string aSymbol, double aSize, double aPrice, string aClientOid)` | `string` |
| `string PlaceMarginOrder(TsgcHTTPKucoinSpotOrder aOrder)` | `string` |
| `string PlaceMarketOrder(TsgcHTTPKucoinOrderSide aSide, string aSymbol, double aSize, string aClientOid, double aFunds)` | `string` |
| `string PlaceOrder(TsgcHTTPKucoinSpotOrder aOrder)` | `string` |
| `string PlaceStopLimitOrder(TsgcHTTPKucoinOrderSide aSide, string aSymbol, double aSize, double aPrice, double aStopPrice, TsgcHTTPKucoinStopType aStop, string aClientOid)` | `string` |
| `string PlaceStopMarketOrder(TsgcHTTPKucoinOrderSide aSide, string aSymbol, double aSize, double aStopPrice, TsgcHTTPKucoinStopType aStop, double aFunds, string aClientOid)` | `string` |
| `string PlaceStopOrder(TsgcHTTPKucoinSpotOrder aOrder)` | `string` |
| `string Post(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Post(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |
| `string Put(string aURL, string aBody, List<string> aHeaders)` | `string` |
| `string Query(string aURL, string aBody, List<string> aHeaders, TsgcMultipartFormData aMultipartFormData, bool aForceHTTP1, bool aSSE, List<string> aResponseHeaders)` | `string` |
| `void Query(string aURL, string aBody, Stream aResponseStream, List<string> aHeaders)` | `void` |

