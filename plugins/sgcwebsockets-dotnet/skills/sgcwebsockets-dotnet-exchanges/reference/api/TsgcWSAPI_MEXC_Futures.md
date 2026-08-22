# TsgcWSAPI_MEXC_Futures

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
| `TsgcWSMEXC_API_Options MEXCAPI { get; set; }` | [TsgcWSMEXC_API_Options](../types/TsgcWSMEXC_API_Options.md) |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcHTTP_API_MEXC_Futures_Rest REST_API { get; set; }` | [TsgcHTTP_API_MEXC_Futures_Rest](../types/TsgcHTTP_API_MEXC_Futures_Rest.md) |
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
| `OnHTTPException` | [TsgcWSMEXCHTTPExceptionEvent](../types/TsgcWSMEXCHTTPExceptionEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnMEXCError` | [TsgcWSMEXCFuturesErrorEvent](../types/TsgcWSMEXCFuturesErrorEvent.md) |
| `OnMEXCLogin` | [TsgcWSMEXCFuturesLoginEvent](../types/TsgcWSMEXCFuturesLoginEvent.md) |
| `OnMEXCMessage` | [TsgcWSMEXCFuturesMessageEvent](../types/TsgcWSMEXCFuturesMessageEvent.md) |
| `OnMEXCSubscribed` | [TsgcWSMEXCFuturesSubscribedEvent](../types/TsgcWSMEXCFuturesSubscribedEvent.md) |
| `OnMEXCUnsubscribed` | [TsgcWSMEXCFuturesUnsubscribedEvent](../types/TsgcWSMEXCFuturesUnsubscribedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int Ping()` | `int` |
| `int SubscribeDeal(string Symbol)` | `int` |
| `int SubscribeDepth(string Symbol, bool Compress)` | `int` |
| `int SubscribeDepthFull(string Symbol, int Level)` | `int` |
| `int SubscribeFairPrice(string Symbol)` | `int` |
| `int SubscribeFundingRate(string Symbol)` | `int` |
| `int SubscribeIndexPrice(string Symbol)` | `int` |
| `int SubscribeKLine(string Symbol, TsgcWSMEXCKlineInterval Interval)` | `int` |
| `int SubscribeKline(string Symbol, TsgcWSMEXCKlineInterval Interval)` | `int` |
| `int SubscribePersonalADLLevel()` | `int` |
| `int SubscribePersonalAsset()` | `int` |
| `int SubscribePersonalOrder()` | `int` |
| `int SubscribePersonalOrderDeal()` | `int` |
| `int SubscribePersonalPlanOrder()` | `int` |
| `int SubscribePersonalPosition()` | `int` |
| `int SubscribePersonalRiskLimit()` | `int` |
| `int SubscribePersonalStopOrder()` | `int` |
| `int SubscribePersonalStopPlanOrder()` | `int` |
| `int SubscribeTicker(string Symbol)` | `int` |
| `int SubscribeTickers()` | `int` |
| `int UnSubscribeDeal(string Symbol)` | `int` |
| `int UnSubscribeDepth(string Symbol, bool Compress)` | `int` |
| `int UnSubscribeDepthFull(string Symbol, int Level)` | `int` |
| `int UnSubscribeFairPrice(string Symbol)` | `int` |
| `int UnSubscribeFundingRate(string Symbol)` | `int` |
| `int UnSubscribeIndexPrice(string Symbol)` | `int` |
| `int UnSubscribeKLine(string Symbol, TsgcWSMEXCKlineInterval Interval)` | `int` |
| `int UnSubscribeKline(string Symbol, TsgcWSMEXCKlineInterval Interval)` | `int` |
| `int UnSubscribePersonalADLLevel()` | `int` |
| `int UnSubscribePersonalAsset()` | `int` |
| `int UnSubscribePersonalOrder()` | `int` |
| `int UnSubscribePersonalOrderDeal()` | `int` |
| `int UnSubscribePersonalPlanOrder()` | `int` |
| `int UnSubscribePersonalPosition()` | `int` |
| `int UnSubscribePersonalRiskLimit()` | `int` |
| `int UnSubscribePersonalStopOrder()` | `int` |
| `int UnSubscribePersonalStopPlanOrder()` | `int` |
| `int UnSubscribeTicker(string Symbol)` | `int` |
| `int UnSubscribeTickers()` | `int` |

