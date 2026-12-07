# TsgcWSAPI_Binance_Futures

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSBinance_Options Binance { get; set; }` | [TsgcWSBinance_Options](../types/TsgcWSBinance_Options.md) |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `TsgcWSBinanceFuturesContracts FuturesContracts { get; set; }` | [TsgcWSBinanceFuturesContracts](../types/TsgcWSBinanceFuturesContracts.md) |
| `string LastError { get; }` | `string` |
| `string ListenKey { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcHTTP_API_Binance_Futures_Rest REST_API { get; set; }` | [TsgcHTTP_API_Binance_Futures_Rest](../types/TsgcHTTP_API_Binance_Futures_Rest.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `TsgcWSAPIThrottle_Options Throttle { get; set; }` | [TsgcWSAPIThrottle_Options](../types/TsgcWSAPIThrottle_Options.md) |
| `string URL { get; }` | `string` |
| `int UserStreamSubscriptionId { get; }` | `int` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinanceHTTPException` | [TsgcWSBinanceHTTPExceptionEvent](../types/TsgcWSBinanceHTTPExceptionEvent.md) |
| `OnBinanceUserStreamSubscribed` | [TsgcWSBinanceUserStreamSubscribedEvent](../types/TsgcWSBinanceUserStreamSubscribedEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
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
| `void Dispose()` | `void` |
| `bool DoKeepAlive()` | `bool` |
| `void QueueClear()` | `void` |
| `void RefreshListenKey()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `int SubscribeAggregateTrades(string aSymbol)` | `int` |
| `int SubscribeAllAssetIndex()` | `int` |
| `int SubscribeAllBookTickers()` | `int` |
| `int SubscribeAllMarketLiquidationOrders()` | `int` |
| `int SubscribeAllMarketTickers()` | `int` |
| `int SubscribeAllMiniTickers()` | `int` |
| `int SubscribeAssetIndex(string aSymbol)` | `int` |
| `int SubscribeBookTicker(string aSymbol)` | `int` |
| `int SubscribeCompositeIndex(string aSymbol)` | `int` |
| `int SubscribeContinuousKLine(string aPair, string aContractType, TsgcWSBinanceChartIntervals aInterval)` | `int` |
| `int SubscribeContractInfo()` | `int` |
| `int SubscribeDiffDepth(string aSymbol, string aUpdateSpeed)` | `int` |
| `int SubscribeIndexPrice(string aPair, string aUpdateSpeed)` | `int` |
| `int SubscribeIndexPriceKLine(string aPair, TsgcWSBinanceChartIntervals aInterval)` | `int` |
| `int SubscribeKLine(string aSymbol, TsgcWSBinanceChartIntervals aInterval)` | `int` |
| `int SubscribeLiquidationOrders(string aSymbol)` | `int` |
| `int SubscribeMarkPrice(string aSymbol, string aUpdateSpeed)` | `int` |
| `int SubscribeMarkPriceAllMarket(string aSymbol, string aUpdateSpeed)` | `int` |
| `int SubscribeMarkPriceKLine(string aSymbol, TsgcWSBinanceChartIntervals aInterval)` | `int` |
| `int SubscribeMiniTicker(string aSymbol)` | `int` |
| `int SubscribePartialBookDepth(string aSymbol, TsgcWSBinanceDepthLevels aDepth, string aUpdateSpeed)` | `int` |
| `int SubscribeStreams(IEnumerable<string> aStreams)` | `int` |
| `int SubscribeTicker(string aSymbol)` | `int` |
| `int UnSubscribeAggregateTrades(string aSymbol)` | `int` |
| `int UnSubscribeAllAssetIndex()` | `int` |
| `int UnSubscribeAllBookTickers()` | `int` |
| `int UnSubscribeAllMarketLiquidationOrders()` | `int` |
| `int UnSubscribeAllMarketTickers()` | `int` |
| `int UnSubscribeAllMiniTickers()` | `int` |
| `int UnSubscribeAssetIndex(string aSymbol)` | `int` |
| `int UnSubscribeBookTicker(string aSymbol)` | `int` |
| `int UnSubscribeCompositeIndex(string aSymbol)` | `int` |
| `int UnSubscribeContinuousKLine(string aPair, string aContractType, TsgcWSBinanceChartIntervals aInterval)` | `int` |
| `int UnSubscribeContractInfo()` | `int` |
| `int UnSubscribeDiffDepth(string aSymbol, string aUpdateSpeed)` | `int` |
| `int UnSubscribeIndexPrice(string aPair, string aUpdateSpeed)` | `int` |
| `int UnSubscribeIndexPriceKLine(string aPair, TsgcWSBinanceChartIntervals aInterval)` | `int` |
| `int UnSubscribeKLine(string aSymbol, TsgcWSBinanceChartIntervals aInterval)` | `int` |
| `int UnSubscribeLiquidationOrders(string aSymbol)` | `int` |
| `int UnSubscribeMarkPrice(string aSymbol, string aUpdateSpeed)` | `int` |
| `int UnSubscribeMarkPriceAllMarket(string aSymbol, string aUpdateSpeed)` | `int` |
| `int UnSubscribeMarkPriceKLine(string aSymbol, TsgcWSBinanceChartIntervals aInterval)` | `int` |
| `int UnSubscribeMiniTicker(string aSymbol)` | `int` |
| `int UnSubscribePartialBookDepth(string aSymbol, TsgcWSBinanceDepthLevels aDepth, string aUpdateSpeed)` | `int` |
| `int UnSubscribeTicker(string aSymbol)` | `int` |
| `int UnsubscribeStreams(IEnumerable<string> aStreams)` | `int` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

