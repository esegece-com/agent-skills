# TsgcWSAPI_OKX

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcWSOKX_Options OKX { get; set; }` | [TsgcWSOKX_Options](../types/TsgcWSOKX_Options.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](../types/TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnOKXConnect` | [TsgcWSOKXConnectEvent](../types/TsgcWSOKXConnectEvent.md) |
| `OnOKXError` | [TsgcWSOKXErrorEvent](../types/TsgcWSOKXErrorEvent.md) |
| `OnOKXHTTPException` | [TsgcWSOKXHTTPExceptionEvent](../types/TsgcWSOKXHTTPExceptionEvent.md) |
| `OnOKXMessageChanged` | [TsgcWSOKXMessageEvent](../types/TsgcWSOKXMessageEvent.md) |
| `OnOKXSubscribed` | [TsgcWSOKXSubscribedEvent](../types/TsgcWSOKXSubscribedEvent.md) |
| `OnOKXUnSubscribed` | [TsgcWSOKXUnSubscribedEvent](../types/TsgcWSOKXUnSubscribedEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int SubscribeAccount(string Currency)` | `int` |
| `int SubscribeAccountGreeks(string Currency)` | `int` |
| `int SubscribeAdvanceAlgo(TsgcWSOKXInstrumentTypes InstType, string Underlying, string InstId)` | `int` |
| `int SubscribeAllTrades(string InstId)` | `int` |
| `int SubscribeBalanceAndPosition()` | `int` |
| `int SubscribeBlockTickers(string InstId)` | `int` |
| `int SubscribeCandlestick(string InstId, TsgcWSOKXCandlesticks Candlestick)` | `int` |
| `int SubscribeContactGridAlgoOrders(TsgcWSOKXInstrumentTypes InstType, string InstId, string AlgoId)` | `int` |
| `int SubscribeDepositInfo()` | `int` |
| `int SubscribeEconomicCalendar()` | `int` |
| `int SubscribeEstimatedPrices(TsgcWSOKXInstrumentTypes InstType, string Underlying, string InstId)` | `int` |
| `int SubscribeFills(TsgcWSOKXInstrumentTypes InstType, string InstId)` | `int` |
| `int SubscribeFundingRate(string InstId)` | `int` |
| `int SubscribeGridPositions(string AlgoId)` | `int` |
| `int SubscribeGridSubOrders(string AlgoId)` | `int` |
| `int SubscribeIndexCandlestick(string InstId, TsgcWSOKXIndexCandlesticks Candlestick)` | `int` |
| `int SubscribeIndexTicker(string InstId)` | `int` |
| `int SubscribeInstruments(TsgcWSOKXInstrumentTypes InstType)` | `int` |
| `int SubscribeLiquidationOrders(TsgcWSOKXInstrumentTypes InstType, string Underlying)` | `int` |
| `int SubscribeMarkPrice(string InstId)` | `int` |
| `int SubscribeMarkPriceCandlestick(string InstId, TsgcWSOKXMarkPriceCandlesticks Candlestick)` | `int` |
| `int SubscribeOpenInterest(string InstId)` | `int` |
| `int SubscribeOptionSummary(string Underlying)` | `int` |
| `int SubscribeOrderBook(string InstId, TsgcWSOKXOrderBook OrderBook)` | `int` |
| `int SubscribeOrders(TsgcWSOKXInstrumentTypes InstType, string Underlying, string InstId)` | `int` |
| `int SubscribeOrdersAlgo(TsgcWSOKXInstrumentTypes InstType, string Underlying, string InstId)` | `int` |
| `int SubscribePositionRisk(TsgcWSOKXInstrumentTypes InstType, string Underlying, string InstId)` | `int` |
| `int SubscribePositions(TsgcWSOKXInstrumentTypes InstType, string Underlying, string InstId)` | `int` |
| `int SubscribePriceLimit(string InstId)` | `int` |
| `int SubscribePrivateStructureBlockTrades()` | `int` |
| `int SubscribePublicBlockTrades()` | `int` |
| `int SubscribePublicStructureBlockTrades()` | `int` |
| `int SubscribeQuotes()` | `int` |
| `int SubscribeRfqs()` | `int` |
| `int SubscribeSpotGridAlgoOrders(TsgcWSOKXInstrumentTypes InstType, string InstId, string AlgoId)` | `int` |
| `int SubscribeStatus()` | `int` |
| `int SubscribeTicker(string InstId)` | `int` |
| `int SubscribeTrades(string InstId)` | `int` |
| `int SubscribeWithdrawalInfo()` | `int` |
| `int UnSubscribeAccount(string Currency)` | `int` |
| `int UnSubscribeAccountGreeks(string Currency)` | `int` |
| `int UnSubscribeAdvanceAlgo(TsgcWSOKXInstrumentTypes InstType, string Underlying, string InstId)` | `int` |
| `int UnSubscribeAllTrades(string InstId)` | `int` |
| `int UnSubscribeBalanceAndPosition()` | `int` |
| `int UnSubscribeBlockTickers(string InstId)` | `int` |
| `int UnSubscribeCandlestick(string InstId, TsgcWSOKXCandlesticks Candlestick)` | `int` |
| `int UnSubscribeContactGridAlgoOrders(TsgcWSOKXInstrumentTypes InstType, string InstId, string AlgoId)` | `int` |
| `int UnSubscribeDepositInfo()` | `int` |
| `int UnSubscribeEconomicCalendar()` | `int` |
| `int UnSubscribeEstimatedPrices(TsgcWSOKXInstrumentTypes InstType, string Underlying, string InstId)` | `int` |
| `int UnSubscribeFills(TsgcWSOKXInstrumentTypes InstType, string InstId)` | `int` |
| `int UnSubscribeFundingRate(string InstId)` | `int` |
| `int UnSubscribeGridPositions(string AlgoId)` | `int` |
| `int UnSubscribeGridSubOrders(string AlgoId)` | `int` |
| `int UnSubscribeIndexCandlestick(string InstId, TsgcWSOKXIndexCandlesticks Candlestick)` | `int` |
| `int UnSubscribeIndexTicker(string InstId)` | `int` |
| `int UnSubscribeInstruments(TsgcWSOKXInstrumentTypes InstType)` | `int` |
| `int UnSubscribeLiquidationOrders(TsgcWSOKXInstrumentTypes InstType, string Underlying)` | `int` |
| `int UnSubscribeMarkPrice(string InstId)` | `int` |
| `int UnSubscribeMarkPriceCandlestick(string InstId, TsgcWSOKXMarkPriceCandlesticks Candlestick)` | `int` |
| `int UnSubscribeOpenInterest(string InstId)` | `int` |
| `int UnSubscribeOptionSummary(string Underlying)` | `int` |
| `int UnSubscribeOrderBook(string InstId, TsgcWSOKXOrderBook OrderBook)` | `int` |
| `int UnSubscribeOrders(TsgcWSOKXInstrumentTypes InstType, string Underlying, string InstId)` | `int` |
| `int UnSubscribeOrdersAlgo(TsgcWSOKXInstrumentTypes InstType, string Underlying, string InstId)` | `int` |
| `int UnSubscribePositionRisk(TsgcWSOKXInstrumentTypes InstType, string Underlying, string InstId)` | `int` |
| `int UnSubscribePositions(TsgcWSOKXInstrumentTypes InstType, string Underlying, string InstId)` | `int` |
| `int UnSubscribePriceLimit(string InstId)` | `int` |
| `int UnSubscribePrivateStructureBlockTrades()` | `int` |
| `int UnSubscribePublicBlockTrades()` | `int` |
| `int UnSubscribePublicStructureBlockTrades()` | `int` |
| `int UnSubscribeQuotes()` | `int` |
| `int UnSubscribeRfqs()` | `int` |
| `int UnSubscribeSpotGridAlgoOrders(TsgcWSOKXInstrumentTypes InstType, string InstId, string AlgoId)` | `int` |
| `int UnSubscribeStatus()` | `int` |
| `int UnSubscribeTicker(string InstId)` | `int` |
| `int UnSubscribeTrades(string InstId)` | `int` |
| `int UnSubscribeWithdrawalInfo()` | `int` |

