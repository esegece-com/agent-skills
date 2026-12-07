# TsgcWSAPI_CexPlus

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSCexPlus_Options CexPlus { get; set; }` | [TsgcWSCexPlus_Options](../types/TsgcWSCexPlus_Options.md) |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `bool RawMessages { get; set; }` | `bool` |
| `TsgcWSAPIThrottle_Options Throttle { get; set; }` | [TsgcWSAPIThrottle_Options](../types/TsgcWSAPIThrottle_Options.md) |
| `string URL { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnCexPlusAuthenticated` | [TsgcWSCexPlusAuthenticatedEvent](../types/TsgcWSCexPlusAuthenticatedEvent.md) |
| `OnCexPlusConnect` | [TsgcWSCexPlusConnectEvent](../types/TsgcWSCexPlusConnectEvent.md) |
| `OnCexPlusDisconnect` | [TsgcWSCexPlusDisconnectEvent](../types/TsgcWSCexPlusDisconnectEvent.md) |
| `OnCexPlusDisconnecting` | [TsgcWSCexPlusDisconnectingEvent](../types/TsgcWSCexPlusDisconnectingEvent.md) |
| `OnCexPlusError` | [TsgcWSCexPlusErrorEvent](../types/TsgcWSCexPlusErrorEvent.md) |
| `OnCexPlusMessage` | [TsgcWSCexPlusMessageEvent](../types/TsgcWSCexPlusMessageEvent.md) |
| `OnCexPlusSubscribed` | [TsgcWSCexPlusSubscribedEvent](../types/TsgcWSCexPlusSubscribedEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void CancelAllOrders()` | `void` |
| `void CancelOrder(string aCancelRequestId, string aOrderId, string aClientOrderId)` | `void` |
| `void CreateAccount(string aAccountId, string aCurrency)` | `void` |
| `void Dispose()` | `void` |
| `bool DoKeepAlive()` | `bool` |
| `void FundsDepositFromWallet(string aClientTxId, string aAccountId, string aCurrency, string aAmount)` | `void` |
| `void FundsWithdrawalToWallet(string aClientTxId, string aAccountId, string aCurrency, string aAmount)` | `void` |
| `void GetAccountStatus()` | `void` |
| `void GetCandles(string aPair, TsgcWSCexPlusDataType aDataType, TsgcWSCexPlusResolution aResolution, DateTime aFrom, DateTime aTo, int aLimit)` | `void` |
| `void GetCurrenciesInfo(string aCurrency)` | `void` |
| `void GetCurrentFee(string aPair)` | `void` |
| `void GetDepositAddress(string aAccountId, string aCurrency, string aBlockChain)` | `void` |
| `void GetFeeStrategy()` | `void` |
| `void GetFundingHistory(string aAccountId, long aTxId, string aDirection, string aCurrency, DateTime aDateFrom, DateTime aDateTo, int aPageSize, int aPageNumber)` | `void` |
| `void GetOrderBook(string aPair)` | `void` |
| `void GetOrders(string aClientOrderId, long aOrderId, string aPair, string aSide)` | `void` |
| `void GetPairsInfo(string aPair)` | `void` |
| `void GetProcessingInfo(string aCurrency)` | `void` |
| `void GetServerTime()` | `void` |
| `void GetTicker(string aPair)` | `void` |
| `void GetTradeHistory(string aPair, TsgcWSCexPlusSide aSide, DateTime aFromDateISO, DateTime aToDateISO, string aFromTradeId, string aToTradeId, int aPageSize)` | `void` |
| `void GetTransactionHistory(string aAccountId, string aType, DateTime aDateFrom, DateTime aDateTo, string aSortOrder, int aPageSize, int aPageNumber)` | `void` |
| `void GetVolume()` | `void` |
| `void GetWalletBalance()` | `void` |
| `void InternalTransfer(string aFromAccountId, string aToAccountId, string aCurrency, string aAmount, string aClientTxId)` | `void` |
| `void NewLimitOrder(string aCurrency1, string aCurrency2, TsgcWSCexPlusSide aSide, string aPrice)` | `void` |
| `void NewLimitOrder(string aCurrency1, string aCurrency2, TsgcWSCexPlusSide aSide, string aPrice, string aAmountCcy1, string aAmountCcy2)` | `void` |
| `void NewMarketOrder(string aCurrency1, string aCurrency2, TsgcWSCexPlusSide aSide)` | `void` |
| `void NewMarketOrder(string aCurrency1, string aCurrency2, TsgcWSCexPlusSide aSide, string aAmountCcy1, string aAmountCcy2)` | `void` |
| `void NewOrder(TsgcWSCexPlusOrder aOrder)` | `void` |
| `void Ping()` | `void` |
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void SubscribeAccountEvents()` | `void` |
| `void SubscribeOrderBook(string aPair)` | `void` |
| `void SubscribeTrade(string aPair)` | `void` |
| `void UnSubscribeAccountEvents()` | `void` |
| `void UnSubscribeOrderBook(string aPair)` | `void` |
| `void UnSubscribeTrade(string aPair)` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

