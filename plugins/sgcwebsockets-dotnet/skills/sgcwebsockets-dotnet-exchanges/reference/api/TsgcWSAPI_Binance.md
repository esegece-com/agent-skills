# TsgcWSAPI_Binance

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `TsgcWSBinance_Options Binance { get; set; }` | [TsgcWSBinance_Options](../types/TsgcWSBinance_Options.md) |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcHTTP_API_Binance_Rest REST_API { get; set; }` | [TsgcHTTP_API_Binance_Rest](../types/TsgcHTTP_API_Binance_Rest.md) |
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
| `int SubscribeAllBookTickers()` | `int` |
| `int SubscribeAllMarketTickers()` | `int` |
| `int SubscribeAllMiniTickers()` | `int` |
| `int SubscribeBookTicker(string Symbol)` | `int` |
| `int SubscribeDiffDepth(string Symbol)` | `int` |
| `int SubscribeKLine(string Symbol, TsgcWSBinanceChartIntervals Interval)` | `int` |
| `int SubscribeKline(string Symbol, string Interval)` | `int` |
| `int SubscribeMiniTicker(string Symbol)` | `int` |
| `int SubscribePartialBookDepth(string Symbol, TsgcWSBinanceDepthLevels Depth, string UpdateSpeed)` | `int` |
| `int SubscribeTicker(string Symbol)` | `int` |
| `int SubscribeTrades(string Symbol)` | `int` |
| `int UnSubscribeAggregateTrades(string Symbol)` | `int` |
| `int UnSubscribeAllBookTickers()` | `int` |
| `int UnSubscribeAllMarketTickers()` | `int` |
| `int UnSubscribeAllMiniTickers(string Symbol)` | `int` |
| `int UnSubscribeDiffDepth(string Symbol)` | `int` |
| `int UnSubscribeKLine(string Symbol, TsgcWSBinanceChartIntervals Interval)` | `int` |
| `int UnSubscribeKline(string Symbol, string Interval)` | `int` |
| `int UnSubscribeMiniTicker(string Symbol)` | `int` |
| `int UnSubscribePartialBookDepth(string Symbol, TsgcWSBinanceDepthLevels Depth)` | `int` |
| `int UnSubscribeTicker(string Symbol)` | `int` |
| `int UnSubscribeTrades(string Symbol)` | `int` |
| `int UnSubscribeeBookTicker(string Symbol)` | `int` |

