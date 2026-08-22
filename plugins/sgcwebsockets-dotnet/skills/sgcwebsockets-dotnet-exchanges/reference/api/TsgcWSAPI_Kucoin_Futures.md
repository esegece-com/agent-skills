# TsgcWSAPI_Kucoin_Futures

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
| `TsgcHTTP_API_Kucoin_Futures_Rest REST_API { get; set; }` | [TsgcHTTP_API_Kucoin_Futures_Rest](../types/TsgcHTTP_API_Kucoin_Futures_Rest.md) |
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
| `int SubscribeContractMarketData(string Symbol)` | `int` |
| `int SubscribeCrossMarginLeverage()` | `int` |
| `int SubscribeExecutionData(string Symbol)` | `int` |
| `int SubscribeFundingFeeSettlement(string Symbol)` | `int` |
| `int SubscribeKlines(string Symbol, TsgcWSKucoinKlines Klines)` | `int` |
| `int SubscribeLevel2MarketData(string Symbol)` | `int` |
| `int SubscribeLevel2_50BestAskBid(string Symbol)` | `int` |
| `int SubscribeLevel2_5BestAskBid(string Symbol)` | `int` |
| `int SubscribeMarginMode()` | `int` |
| `int SubscribePositionChange(string Symbol)` | `int` |
| `int SubscribeStopOrder()` | `int` |
| `int SubscribeSymbolTicker(string Symbol)` | `int` |
| `int SubscribeSymbolTickerV2(string Symbol)` | `int` |
| `int SubscribeSystemAnnouncements(string Symbol)` | `int` |
| `int SubscribeTradeOrders()` | `int` |
| `int SubscribeTransactionStatistics(string Symbol)` | `int` |
| `int UnSubscribeAccountBalance()` | `int` |
| `int UnSubscribeContractMarketData(string Symbol)` | `int` |
| `int UnSubscribeCrossMarginLeverage()` | `int` |
| `int UnSubscribeExecutionData(string Symbol)` | `int` |
| `int UnSubscribeFundingFeeSettlement(string Symbol)` | `int` |
| `int UnSubscribeKlines(string Symbol, TsgcWSKucoinKlines Klines)` | `int` |
| `int UnSubscribeLevel2MarketData(string Symbol)` | `int` |
| `int UnSubscribeLevel2_50BestAskBid(string Symbol)` | `int` |
| `int UnSubscribeLevel2_5BestAskBid(string Symbol)` | `int` |
| `int UnSubscribeMarginMode()` | `int` |
| `int UnSubscribePositionChange(string Symbol)` | `int` |
| `int UnSubscribeStopOrder()` | `int` |
| `int UnSubscribeSymbolTicker(string Symbol)` | `int` |
| `int UnSubscribeSymbolTickerV2(string Symbol)` | `int` |
| `int UnSubscribeSystemAnnouncements(string Symbol)` | `int` |
| `int UnSubscribeTradeOrders()` | `int` |
| `int UnSubscribeTransactionStatistics(string Symbol)` | `int` |

