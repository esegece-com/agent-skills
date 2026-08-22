# TsgcWSAPI_Kucoin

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
| `TsgcWSKucoin_Options Kucoin { get; set; }` | [TsgcWSKucoin_Options](../types/TsgcWSKucoin_Options.md) |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcHTTP_API_Kucoin_Rest REST_API { get; set; }` | [TsgcHTTP_API_Kucoin_Rest](../types/TsgcHTTP_API_Kucoin_Rest.md) |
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
| `OnKucoinHTTPException` | [TsgcWSKucoinHTTPExceptionEvent](../types/TsgcWSKucoinHTTPExceptionEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int SubscribeAccountBalance()` | `int` |
| `int SubscribeAllSymbolsTicker()` | `int` |
| `int SubscribeCrossMarginPosition()` | `int` |
| `int SubscribeIndexPrice(string Symbol)` | `int` |
| `int SubscribeIsolatedMarginPosition(string Symbol)` | `int` |
| `int SubscribeKlines(string Symbol, TsgcWSKucoinKlines Klines)` | `int` |
| `int SubscribeLevel1(string Symbol)` | `int` |
| `int SubscribeLevel2MarketData(string Symbol)` | `int` |
| `int SubscribeLevel2_50BestAskBid(string Symbol)` | `int` |
| `int SubscribeLevel2_5BestAskBid(string Symbol)` | `int` |
| `int SubscribeMarginTradeOrders(string Currency)` | `int` |
| `int SubscribeMarkPrice(string Symbol)` | `int` |
| `int SubscribeMarketSnapshot(string Market)` | `int` |
| `int SubscribeMatchExecutionData(string Symbol)` | `int` |
| `int SubscribeOrderBookChanged(string Symbol)` | `int` |
| `int SubscribePositionStatus()` | `int` |
| `int SubscribeStopOrder()` | `int` |
| `int SubscribeSymbolSnapshot(string Symbol)` | `int` |
| `int SubscribeSymbolTicker(string Symbol)` | `int` |
| `int SubscribeTradeOrders()` | `int` |
| `int SubscribeTradeOrdersV2()` | `int` |
| `int UnSubscribeAccountBalance()` | `int` |
| `int UnSubscribeAllSymbolsTicker()` | `int` |
| `int UnSubscribeCrossMarginPosition()` | `int` |
| `int UnSubscribeIndexPrice(string Symbol)` | `int` |
| `int UnSubscribeIsolatedMarginPosition(string Symbol)` | `int` |
| `int UnSubscribeKlines(string Symbol, TsgcWSKucoinKlines Klines)` | `int` |
| `int UnSubscribeLevel1(string Symbol)` | `int` |
| `int UnSubscribeLevel2MarketData(string Symbol)` | `int` |
| `int UnSubscribeLevel2_50BestAskBid(string Symbol)` | `int` |
| `int UnSubscribeLevel2_5BestAskBid(string Symbol)` | `int` |
| `int UnSubscribeMarginTradeOrders(string Currency)` | `int` |
| `int UnSubscribeMarkPrice(string Symbol)` | `int` |
| `int UnSubscribeMarketSnapshot(string Market)` | `int` |
| `int UnSubscribeMatchExecutionData(string Symbol)` | `int` |
| `int UnSubscribeOrderBookChanged(string Symbol)` | `int` |
| `int UnSubscribePositionStatus()` | `int` |
| `int UnSubscribeStopOrder()` | `int` |
| `int UnSubscribeSymbolSnapshot(string Symbol)` | `int` |
| `int UnSubscribeSymbolTicker(string Symbol)` | `int` |
| `int UnSubscribeTradeOrders()` | `int` |
| `int UnSubscribeTradeOrdersV2()` | `int` |

