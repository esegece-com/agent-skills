# TsgcHTTP_API_Coinbase_Rest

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
| `string CancelOrder(string aOrderId)` | `string` |
| `string ClosePosition(string aOrderId, string aProductId, double aSize)` | `string` |
| `string CommitConvertTrade(string aTradeId, string aFromAccount, string aToAccount)` | `string` |
| `string CreateConvertQuote(string aFromAccount, string aToAccount, double aAmount)` | `string` |
| `string CreatePortfolio(string aName)` | `string` |
| `string DeletePortfolio(string aPortfolioId)` | `string` |
| `string EditOrder(string aOrderId, double aPrice, double aSize)` | `string` |
| `string EditOrderPreview(string aOrderId, double aPrice, double aSize)` | `string` |
| `string GetAccount(string aAccountId)` | `string` |
| `string GetBestBidAsk(string aProductIds)` | `string` |
| `string GetConvertTrade(string aTradeId, string aFromAccount, string aToAccount)` | `string` |
| `string GetFillsByOrderId(string aOrderId)` | `string` |
| `string GetFillsByProductId(string aProductId)` | `string` |
| `string GetFillsByTradeId(string aTradeId)` | `string` |
| `string GetMarketTrades(string aProductId, int aLimit)` | `string` |
| `string GetOrder(string aOrderId)` | `string` |
| `string GetPerpetualsPortfolioSummary(string aPortfolioUuid)` | `string` |
| `string GetPerpetualsPosition(string aPortfolioUuid, string aSymbol)` | `string` |
| `string GetPortfolioBreakdown(string aPortfolioId)` | `string` |
| `string GetProduct(string aProductId)` | `string` |
| `string GetProductBook(string aProductId, int aLimit)` | `string` |
| `string GetProductCandles(string aProductId, string aStart, string aEnd, string aGranularity)` | `string` |
| `string GetPublicProduct(string aProductId)` | `string` |
| `string GetPublicProductBook(string aProductId, int aLimit)` | `string` |
| `string GetPublicProductCandles(string aProductId, DateTime aStart, DateTime aEnd, TsgcHTTPCoinbaseGranularity aGranularity)` | `string` |
| `string GetPublicProducts()` | `string` |
| `string GetTime()` | `string` |
| `string GetTrades(string aProductId, int aLimit)` | `string` |
| `string GetTransactionSummary(string aProductType, string aContractExpiryType)` | `string` |
| `string ListAccounts()` | `string` |
| `string ListOrders(string aOrderId, string aProductId, string aOrderStatus)` | `string` |
| `string ListPerpetualsPositions(string aPortfolioUuid)` | `string` |
| `string ListPortfolios()` | `string` |
| `string ListProducts(string aProductType, string aProductIds)` | `string` |
| `string MovePortfolioFunds(string aValue, string aCurrency, string aSourcePortfolio, string aTargetPortfolio)` | `string` |
| `string PlaceLimitOrder(TsgcHTTPCoinbaseOrderSide aSide, string aProductId, double aQuoteSize, double aBaseSize, double aLimitPrice, string aClient_oid)` | `string` |
| `string PlaceMarketOrder(TsgcHTTPCoinbaseOrderSide aSide, string aProductId, double aQuoteSize, double aBaseSize, string aClient_oid)` | `string` |
| `string PlaceStopOrder(TsgcHTTPCoinbaseOrderSide aSide, string aProductId, double aBaseSize, double aStopPrice, double aLimitPrice, TsgcHTTPCoinbaseOrderStopDirection aStopDirection, string aClient_oid)` | `string` |

