# TsgcHTTP_API_ThreeCommas_Rest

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
| `string AddBlacklistPairs(string aPairs)` | `string` |
| `string AddFundsSmartTrade(int aId, string aOrderType, double aUnits_Amount, double aUnit_Price)` | `string` |
| `string CancelDCABot(int aBotId)` | `string` |
| `string CancelDeal(int aDealId)` | `string` |
| `string CancelSmartTrade(int aId)` | `string` |
| `string CloseAtMarketDeal(int aDealId)` | `string` |
| `string CloseByMarketSmartTrade(int aId)` | `string` |
| `string CreateDCABot(string aBot)` | `string` |
| `string CreateGridBot(string aBot)` | `string` |
| `string DeleteDCABot(int aBotId)` | `string` |
| `string DeleteGridBot(int aBotId)` | `string` |
| `string DisableDCABot(int aBotId)` | `string` |
| `string DisableGridBot(int aBotId)` | `string` |
| `string EnableDCABot(int aBotId)` | `string` |
| `string EnableGridBot(int aBotId)` | `string` |
| `string ForceStartSmartTrade(int aId)` | `string` |
| `string GetAccountInfo(int aAccountId)` | `string` |
| `string GetAccountLeverage(int aAccountId, string aPair)` | `string` |
| `string GetAccountTableData(int aAccountId)` | `string` |
| `string GetAccounts()` | `string` |
| `string GetAvailableStrategyList()` | `string` |
| `string GetBalances(int aAccountId)` | `string` |
| `string GetBlacklistPairs()` | `string` |
| `string GetCurrencyRates(string aMarketCode, string aPair)` | `string` |
| `string GetCurrencyRatesWithLeverageData(string aMarketCode, string aPair)` | `string` |
| `string GetDCABot(int aBotId)` | `string` |
| `string GetDCABotStats(int aBotId)` | `string` |
| `string GetDCABots(int aLimit, int aOffset, string aScope)` | `string` |
| `string GetDeal(int aDealId)` | `string` |
| `string GetDeals(int aLimit, int aOffset, string aScope, string aBotId)` | `string` |
| `string GetGridBot(int aBotId)` | `string` |
| `string GetGridBots(int aLimit, int aOffset)` | `string` |
| `string GetMarketList()` | `string` |
| `string GetMarketPairs(string aMarketCode)` | `string` |
| `string GetPing()` | `string` |
| `string GetServerTime()` | `string` |
| `string GetSmartTrade(int aId)` | `string` |
| `string GetSmartTradeHistory()` | `string` |
| `string GetSmartTradeTrades(int aId)` | `string` |
| `string PlaceLimitOrder(int aAccountId, TsgcHTTPThreeCommasOrderSide aOrderSide, string aPair, double aQuantity, double aPrice)` | `string` |
| `string PlaceMarketOrder(int aAccountId, TsgcHTTPThreeCommasOrderSide aOrderSide, string aPair, double aQuantity)` | `string` |
| `string UpdateDeal(int aDealId, string aParams)` | `string` |

