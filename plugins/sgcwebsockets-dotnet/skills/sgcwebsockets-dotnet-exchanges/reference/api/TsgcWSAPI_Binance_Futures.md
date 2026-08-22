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
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `TsgcWSBinanceFuturesContracts FuturesContracts { get; set; }` | [TsgcWSBinanceFuturesContracts](../types/TsgcWSBinanceFuturesContracts.md) |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcHTTP_API_Binance_Futures_Rest REST_API { get; set; }` | [TsgcHTTP_API_Binance_Futures_Rest](../types/TsgcHTTP_API_Binance_Futures_Rest.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinanceHTTPException` | [TsgcWSBinanceHTTPExceptionEvent](../types/TsgcWSBinanceHTTPExceptionEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](../types/TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int SubscribeAggregateTrades(string Symbol)` | `int` |
| `int SubscribeAllAssetIndex()` | `int` |
| `int SubscribeAllBookTickers()` | `int` |
| `int SubscribeAllMarketLiquidationOrders(string Symbol)` | `int` |
| `int SubscribeAllMarketTickers()` | `int` |
| `int SubscribeAllMiniTickers()` | `int` |
| `int SubscribeAssetIndex(string Symbol)` | `int` |
| `int SubscribeBookTicker(string Symbol)` | `int` |
| `int SubscribeCompositeIndex(string Symbol)` | `int` |
| `int SubscribeContinuousKLine(string Pair, string ContractType, int Interval)` | `int` |
| `int SubscribeContractInfo()` | `int` |
| `int SubscribeDiffDepth(string Symbol)` | `int` |
| `int SubscribeIndexPrice(string Pair, string UpdateSpeed)` | `int` |
| `int SubscribeIndexPriceKLine(string Pair, int Interval)` | `int` |
| `int SubscribeKLine(string Symbol, TsgcWSBinanceChartIntervals Interval)` | `int` |
| `int SubscribeLiquidationOrders(string Symbol)` | `int` |
| `int SubscribeMarkPrice(string Symbol, string UpdateSpeed)` | `int` |
| `int SubscribeMarkPriceAllMarket(string Symbol, string UpdateSpeed)` | `int` |
| `int SubscribeMarkPriceKLine(string Symbol, int Interval)` | `int` |
| `int SubscribeMiniTicker(string Symbol)` | `int` |
| `int SubscribePartialBookDepth(string Symbol, TsgcWSBinanceDepthLevels Depth, string UpdateSpeed)` | `int` |
| `int SubscribeTicker(string Symbol)` | `int` |
| `int UnSubscribeAggregateTrades(string Symbol)` | `int` |
| `int UnSubscribeAllAssetIndex()` | `int` |
| `int UnSubscribeAllBookTickers()` | `int` |
| `int UnSubscribeAllMarketLiquidationOrders(string Symbol)` | `int` |
| `int UnSubscribeAllMarketTickers()` | `int` |
| `int UnSubscribeAllMiniTickers(string Symbol)` | `int` |
| `int UnSubscribeAssetIndex(string Symbol)` | `int` |
| `int UnSubscribeCompositeIndex(string Symbol)` | `int` |
| `int UnSubscribeContinuousKLine(string Pair, string ContractType, int Interval)` | `int` |
| `int UnSubscribeContractInfo()` | `int` |
| `int UnSubscribeDiffDepth(string Symbol)` | `int` |
| `int UnSubscribeIndexPrice(string Pair)` | `int` |
| `int UnSubscribeIndexPriceKLine(string Pair, int Interval)` | `int` |
| `int UnSubscribeKLine(string Symbol, TsgcWSBinanceChartIntervals Interval)` | `int` |
| `int UnSubscribeLiquidationOrders(string Symbol)` | `int` |
| `int UnSubscribeMarkPrice(string Symbol)` | `int` |
| `int UnSubscribeMarkPriceAllMarket(string Symbol)` | `int` |
| `int UnSubscribeMarkPriceKLine(string Symbol, int Interval)` | `int` |
| `int UnSubscribeMiniTicker(string Symbol)` | `int` |
| `int UnSubscribePartialBookDepth(string Symbol, TsgcWSBinanceDepthLevels Depth)` | `int` |
| `int UnSubscribeTicker(string Symbol)` | `int` |
| `int UnSubscribeeBookTicker(string Symbol)` | `int` |

