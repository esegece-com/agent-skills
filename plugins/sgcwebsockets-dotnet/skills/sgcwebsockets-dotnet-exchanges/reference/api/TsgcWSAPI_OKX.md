# TsgcWSAPI_OKX

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcWSOKX_Options OKX { get; set; }` | [TsgcWSOKX_Options](../types/TsgcWSOKX_Options.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `bool RawMessages { get; set; }` | `bool` |
| `TsgcWSAPIThrottle_Options Throttle { get; set; }` | [TsgcWSAPIThrottle_Options](../types/TsgcWSAPIThrottle_Options.md) |
| `string URL { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnOKXConnect` | [TsgcWSOKXConnectEvent](../types/TsgcWSOKXConnectEvent.md) |
| `OnOKXError` | [TsgcWSOKXErrorEvent](../types/TsgcWSOKXErrorEvent.md) |
| `OnOKXMessage` | [TsgcWSOKXMessageEvent](../types/TsgcWSOKXMessageEvent.md) |
| `OnOKXSubscribed` | [TsgcWSOKXSubscribedEvent](../types/TsgcWSOKXSubscribedEvent.md) |
| `OnOKXUnsubscribed` | [TsgcWSOKXUnsubscribedEvent](../types/TsgcWSOKXUnsubscribedEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `string AmendOrder(string aInstId, string aOrdId, string aClOrdId, double aNewSize, double aNewPrice, bool aCxlOnFail)` | `string` |
| `string AmendOrder(string aInstId, string aOrdId, string aClOrdId, string aNewSize, string aNewPrice, bool aCxlOnFail)` | `string` |
| `string BatchAmendOrders(string aOrders)` | `string` |
| `string BatchCancelOrders(string aOrders)` | `string` |
| `string BatchPlaceOrders(string aOrders)` | `string` |
| `void BeginBatch()` | `void` |
| `string CancelOrder(string aInstId, string aOrdId, string aClOrdId)` | `string` |
| `void Dispose()` | `void` |
| `bool DoKeepAlive()` | `bool` |
| `void EndBatch()` | `void` |
| `string MassCancelOrders(string aInstType, string aInstFamily)` | `string` |
| `void Ping()` | `void` |
| `string PlaceLimitOrder(TsgcWSOKXOrderSide aSide, string aInstId, double aSize, double aPrice, TsgcWSOKXTradeMode aTdMode)` | `string` |
| `string PlaceLimitOrder(TsgcWSOKXOrderSide aSide, string aInstId, string aSize, string aPrice, TsgcWSOKXTradeMode aTdMode)` | `string` |
| `string PlaceMarketOrder(TsgcWSOKXOrderSide aSide, string aInstId, double aSize, TsgcWSOKXTradeMode aTdMode)` | `string` |
| `string PlaceMarketOrder(TsgcWSOKXOrderSide aSide, string aInstId, string aSize, TsgcWSOKXTradeMode aTdMode)` | `string` |
| `string PlaceOrder(TsgcWSOKX_Order aOrder)` | `string` |
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void SubscribeADLWarning(TsgcWSOKXInstrumentTypes aInstType, string aUnderlying, string aInstId)` | `void` |
| `void SubscribeAccount(string aCurrency)` | `void` |
| `void SubscribeAccountGreeks(string aCurrency)` | `void` |
| `void SubscribeAdvanceAlgo(TsgcWSOKXInstrumentTypes aInstType, string aUnderlying, string aInstId)` | `void` |
| `void SubscribeAllTrades(string aInstId)` | `void` |
| `void SubscribeBalanceAndPosition()` | `void` |
| `void SubscribeBlockTickers(string aInstId)` | `void` |
| `void SubscribeCallAuctionDetails(string aInstId)` | `void` |
| `void SubscribeCandlestick(string aInstId, TsgcWSOKXCandlesticks aCandlestick)` | `void` |
| `void SubscribeChannels(string[] aChannels, string aInstId)` | `void` |
| `void SubscribeContactGridAlgoOrders(TsgcWSOKXInstrumentTypes aInstType, string aInstId, string aAlgoId)` | `void` |
| `void SubscribeDepositInfo()` | `void` |
| `void SubscribeEconomicCalendar()` | `void` |
| `void SubscribeEstimatedPrices(TsgcWSOKXInstrumentTypes aInstType, string aUnderlying, string aInstId)` | `void` |
| `void SubscribeFills(TsgcWSOKXInstrumentTypes aInstType, string aInstId)` | `void` |
| `void SubscribeFundingRate(string aInstId)` | `void` |
| `void SubscribeGridPositions(string aAlgoId)` | `void` |
| `void SubscribeGridSubOrders(string aAlgoId)` | `void` |
| `void SubscribeIndexCandlestick(string aInstId, TsgcWSOKXIndexCandlesticks aIndexCandlestick)` | `void` |
| `void SubscribeIndexTicker(string aInstId)` | `void` |
| `void SubscribeInstruments(TsgcWSOKXInstrumentTypes aInstType)` | `void` |
| `void SubscribeLiquidationOrders(TsgcWSOKXInstrumentTypes aInstType, string aUnderlying)` | `void` |
| `void SubscribeMarkPrice(string aInstId)` | `void` |
| `void SubscribeMarkPriceCandlestick(string aInstId, TsgcWSOKXMarkPriceCandlesticks aMarkPriceCandlestick)` | `void` |
| `void SubscribeOpenInterest(string aInstId)` | `void` |
| `void SubscribeOptionSummary(string aUnderlying)` | `void` |
| `void SubscribeOptionTrades(string aInstId, string aInstFamily)` | `void` |
| `void SubscribeOrderBook(string aInstId, TsgcWSOKXOrderBook aOrderBook)` | `void` |
| `void SubscribeOrders(TsgcWSOKXInstrumentTypes aInstType, string aUnderlying, string aInstId)` | `void` |
| `void SubscribeOrdersAlgo(TsgcWSOKXInstrumentTypes aInstType, string aUnderlying, string aInstId)` | `void` |
| `void SubscribePositionRisk(TsgcWSOKXInstrumentTypes aInstType, string aUnderlying, string aInstId)` | `void` |
| `void SubscribePositions(TsgcWSOKXInstrumentTypes aInstType, string aUnderlying, string aInstId)` | `void` |
| `void SubscribePriceLimit(string aInstId)` | `void` |
| `void SubscribePrivateStructureBlockTrades()` | `void` |
| `void SubscribePublicBlockTrades()` | `void` |
| `void SubscribePublicStructureBlockTrades()` | `void` |
| `void SubscribeQuotes()` | `void` |
| `void SubscribeRfqs()` | `void` |
| `void SubscribeSpotGridAlgoOrders(TsgcWSOKXInstrumentTypes aInstType, string aInstId, string aAlgoId)` | `void` |
| `void SubscribeStatus()` | `void` |
| `void SubscribeTicker(string aInstId)` | `void` |
| `void SubscribeTrades(string aInstId)` | `void` |
| `void SubscribeWithdrawalInfo()` | `void` |
| `void UnSubscribeADLWarning(TsgcWSOKXInstrumentTypes aInstType, string aUnderlying, string aInstId)` | `void` |
| `void UnSubscribeAccount(string aCurrency)` | `void` |
| `void UnSubscribeAccountGreeks(string aCurrency)` | `void` |
| `void UnSubscribeAdvanceAlgo(TsgcWSOKXInstrumentTypes aInstType, string aUnderlying, string aInstId)` | `void` |
| `void UnSubscribeAllTrades(string aInstId)` | `void` |
| `void UnSubscribeBalanceAndPosition()` | `void` |
| `void UnSubscribeBlockTickers(string aInstId)` | `void` |
| `void UnSubscribeCallAuctionDetails(string aInstId)` | `void` |
| `void UnSubscribeCandlestick(string aInstId, TsgcWSOKXCandlesticks aCandlestick)` | `void` |
| `void UnSubscribeChannels(string[] aChannels, string aInstId)` | `void` |
| `void UnSubscribeContactGridAlgoOrders(TsgcWSOKXInstrumentTypes aInstType, string aInstId, string aAlgoId)` | `void` |
| `void UnSubscribeDepositInfo()` | `void` |
| `void UnSubscribeEconomicCalendar()` | `void` |
| `void UnSubscribeEstimatedPrices(TsgcWSOKXInstrumentTypes aInstType, string aUnderlying, string aInstId)` | `void` |
| `void UnSubscribeFills(TsgcWSOKXInstrumentTypes aInstType, string aInstId)` | `void` |
| `void UnSubscribeFundingRate(string aInstId)` | `void` |
| `void UnSubscribeGridPositions(string aAlgoId)` | `void` |
| `void UnSubscribeGridSubOrders(string aAlgoId)` | `void` |
| `void UnSubscribeIndexCandlestick(string aInstId, TsgcWSOKXIndexCandlesticks aIndexCandlestick)` | `void` |
| `void UnSubscribeIndexTicker(string aInstId)` | `void` |
| `void UnSubscribeInstruments(TsgcWSOKXInstrumentTypes aInstType)` | `void` |
| `void UnSubscribeLiquidationOrders(TsgcWSOKXInstrumentTypes aInstType, string aUnderlying)` | `void` |
| `void UnSubscribeMarkPrice(string aInstId)` | `void` |
| `void UnSubscribeMarkPriceCandlestick(string aInstId, TsgcWSOKXMarkPriceCandlesticks aMarkPriceCandlestick)` | `void` |
| `void UnSubscribeOpenInterest(string aInstId)` | `void` |
| `void UnSubscribeOptionSummary(string aUnderlying)` | `void` |
| `void UnSubscribeOptionTrades(string aInstId, string aInstFamily)` | `void` |
| `void UnSubscribeOrderBook(string aInstId, TsgcWSOKXOrderBook aOrderBook)` | `void` |
| `void UnSubscribeOrders(TsgcWSOKXInstrumentTypes aInstType, string aUnderlying, string aInstId)` | `void` |
| `void UnSubscribeOrdersAlgo(TsgcWSOKXInstrumentTypes aInstType, string aUnderlying, string aInstId)` | `void` |
| `void UnSubscribePositionRisk(TsgcWSOKXInstrumentTypes aInstType, string aUnderlying, string aInstId)` | `void` |
| `void UnSubscribePositions(TsgcWSOKXInstrumentTypes aInstType, string aUnderlying, string aInstId)` | `void` |
| `void UnSubscribePriceLimit(string aInstId)` | `void` |
| `void UnSubscribePrivateStructureBlockTrades()` | `void` |
| `void UnSubscribePublicBlockTrades()` | `void` |
| `void UnSubscribePublicStructureBlockTrades()` | `void` |
| `void UnSubscribeQuotes()` | `void` |
| `void UnSubscribeRfqs()` | `void` |
| `void UnSubscribeSpotGridAlgoOrders(TsgcWSOKXInstrumentTypes aInstType, string aInstId, string aAlgoId)` | `void` |
| `void UnSubscribeStatus()` | `void` |
| `void UnSubscribeTicker(string aInstId)` | `void` |
| `void UnSubscribeTrades(string aInstId)` | `void` |
| `void UnSubscribeWithdrawalInfo()` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

