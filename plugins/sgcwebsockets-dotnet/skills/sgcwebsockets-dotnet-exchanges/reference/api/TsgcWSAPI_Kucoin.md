# TsgcWSAPI_Kucoin

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `TsgcWSKucoin_Options Kucoin { get; set; }` | [TsgcWSKucoin_Options](../types/TsgcWSKucoin_Options.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcHTTP_API_Kucoin_Rest REST_API { get; set; }` | [TsgcHTTP_API_Kucoin_Rest](../types/TsgcHTTP_API_Kucoin_Rest.md) |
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
| `OnKucoinHTTPException` | [TsgcWSKucoinHTTPExceptionEvent](../types/TsgcWSKucoinHTTPExceptionEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `bool DoKeepAlive()` | `bool` |
| `void Ping()` | `void` |
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `int SubscribeAccountBalance(bool aAck)` | `int` |
| `int SubscribeAllSymbolsTicker(bool aAck)` | `int` |
| `int SubscribeCrossMarginPosition(bool aAck)` | `int` |
| `int SubscribeIndexPrice(string aSymbol, bool aAck)` | `int` |
| `int SubscribeIsolatedMarginPosition(string aSymbol, bool aAck)` | `int` |
| `int SubscribeKlines(string aSymbol, TsgcWSKucoinKlines aKlines, bool aAck)` | `int` |
| `int SubscribeLevel1(string aSymbol, bool aAck)` | `int` |
| `int SubscribeLevel2MarketData(string aSymbol, bool aAck)` | `int` |
| `int SubscribeLevel2_50BestAskBid(string aSymbol, bool aAck)` | `int` |
| `int SubscribeLevel2_5BestAskBid(string aSymbol, bool aAck)` | `int` |
| `int SubscribeMarginTradeOrders(string aCurrency, bool aAck)` | `int` |
| `int SubscribeMarkPrice(string aSymbol, bool aAck)` | `int` |
| `int SubscribeMarketSnapshot(string aMarket, bool aAck)` | `int` |
| `int SubscribeMatchExecutionData(string aSymbol, bool aAck)` | `int` |
| `int SubscribeOrderBookChanged(string aSymbol, bool aAck)` | `int` |
| `int SubscribePositionStatus(bool aAck)` | `int` |
| `int SubscribeStopOrder(bool aAck)` | `int` |
| `int SubscribeSymbolSnapshot(string aSymbol, bool aAck)` | `int` |
| `int SubscribeSymbolTicker(string aSymbol, bool aAck)` | `int` |
| `int SubscribeTradeOrders(bool aAck)` | `int` |
| `int SubscribeTradeOrdersV2(bool aAck)` | `int` |
| `int UnSubscribeAccountBalance(bool aAck)` | `int` |
| `int UnSubscribeAllSymbolsTicker(bool aAck)` | `int` |
| `int UnSubscribeCrossMarginPosition(bool aAck)` | `int` |
| `int UnSubscribeIndexPrice(string aSymbol, bool aAck)` | `int` |
| `int UnSubscribeIsolatedMarginPosition(string aSymbol, bool aAck)` | `int` |
| `int UnSubscribeKlines(string aSymbol, TsgcWSKucoinKlines aKlines, bool aAck)` | `int` |
| `int UnSubscribeLevel1(string aSymbol, bool aAck)` | `int` |
| `int UnSubscribeLevel2MarketData(string aSymbol, bool aAck)` | `int` |
| `int UnSubscribeLevel2_50BestAskBid(string aSymbol, bool aAck)` | `int` |
| `int UnSubscribeLevel2_5BestAskBid(string aSymbol, bool aAck)` | `int` |
| `int UnSubscribeMarginTradeOrders(string aCurrency, bool aAck)` | `int` |
| `int UnSubscribeMarkPrice(string aSymbol, bool aAck)` | `int` |
| `int UnSubscribeMarketSnapshot(string aMarket, bool aAck)` | `int` |
| `int UnSubscribeMatchExecutionData(string aSymbol, bool aAck)` | `int` |
| `int UnSubscribeOrderBookChanged(string aSymbol, bool aAck)` | `int` |
| `int UnSubscribePositionStatus(bool aAck)` | `int` |
| `int UnSubscribeStopOrder(bool aAck)` | `int` |
| `int UnSubscribeSymbolSnapshot(string aSymbol, bool aAck)` | `int` |
| `int UnSubscribeSymbolTicker(string aSymbol, bool aAck)` | `int` |
| `int UnSubscribeTradeOrders(bool aAck)` | `int` |
| `int UnSubscribeTradeOrdersV2(bool aAck)` | `int` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

