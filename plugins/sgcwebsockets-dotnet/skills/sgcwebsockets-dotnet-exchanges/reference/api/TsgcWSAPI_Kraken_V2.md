# TsgcWSAPI_Kraken_V2

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `string FormatCurrency { get; set; }` | `string` |
| `TsgcWSKrakenV2_Options Kraken { get; set; }` | [TsgcWSKrakenV2_Options](../types/TsgcWSKrakenV2_Options.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcHTTP_API_Kraken_Rest REST_API { get; set; }` | [TsgcHTTP_API_Kraken_Rest](../types/TsgcHTTP_API_Kraken_Rest.md) |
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
| `OnKrakenData` | [TsgcWSKrakenDataEvent](../types/TsgcWSKrakenDataEvent.md) |
| `OnKrakenHTTPException` | [TsgcWSKrakenHTTPExceptionEvent](../types/TsgcWSKrakenHTTPExceptionEvent.md) |
| `OnKrakenV2Connect` | [TsgcWSKrakenV2ConnectEvent](../types/TsgcWSKrakenV2ConnectEvent.md) |
| `OnKrakenV2Data` | [TsgcWSKrakenV2DataEvent](../types/TsgcWSKrakenV2DataEvent.md) |
| `OnKrakenV2Heartbeat` | [TsgcWSKrakenV2HeartbeatEvent](../types/TsgcWSKrakenV2HeartbeatEvent.md) |
| `OnKrakenV2Status` | [TsgcWSKrakenV2StatusEvent](../types/TsgcWSKrakenV2StatusEvent.md) |
| `OnKrakenV2Subscribed` | [TsgcWSKrakenV2SubscribedEvent](../types/TsgcWSKrakenV2SubscribedEvent.md) |
| `OnKrakenV2SubscriptionError` | [TsgcWSKrakenV2SubscriptionErrorEvent](../types/TsgcWSKrakenV2SubscriptionErrorEvent.md) |
| `OnKrakenV2UnSubscribed` | [TsgcWSKrakenV2UnSubscribedEvent](../types/TsgcWSKrakenV2UnSubscribedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddOrder(TsgcWSKrakenV2Order aOrder)` | `void` |
| `void AmendOrder(string aOrderId, string aOrderQty, string aLimitPrice, string aTriggerPrice, string aDisplayQty)` | `void` |
| `void BatchAdd(string aSymbol, TsgcWSKrakenV2Order[] aOrders)` | `void` |
| `void BatchCancel(string[] aOrderIds)` | `void` |
| `void CancelAll()` | `void` |
| `void CancelAllOrdersAfter(int aTimeout)` | `void` |
| `void CancelOrder(string[] aOrderIds)` | `void` |
| `void Dispose()` | `void` |
| `bool DoKeepAlive()` | `bool` |
| `void EditOrder(string aOrderId, string aSymbol, string aOrderQty, string aLimitPrice, string aTriggerPrice)` | `void` |
| `string GetSymbolV2(string aSymbol)` | `string` |
| `void Ping()` | `void` |
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void SubscribeBalances(bool aSnapshot)` | `void` |
| `void SubscribeBook(string[] aSymbols, TsgcWSKrakenDepth aDepth)` | `void` |
| `void SubscribeExecutions(bool aSnapshot)` | `void` |
| `void SubscribeInstrument()` | `void` |
| `void SubscribeLevel3(string[] aSymbols, TsgcWSKrakenDepth aDepth)` | `void` |
| `void SubscribeOHLC(string[] aSymbols, TsgcWSKrakenInterval aInterval)` | `void` |
| `void SubscribeTicker(string[] aSymbols)` | `void` |
| `void SubscribeTrade(string[] aSymbols)` | `void` |
| `void UnSubscribeBalances()` | `void` |
| `void UnSubscribeBook(string[] aSymbols, TsgcWSKrakenDepth aDepth)` | `void` |
| `void UnSubscribeExecutions()` | `void` |
| `void UnSubscribeInstrument()` | `void` |
| `void UnSubscribeLevel3(string[] aSymbols, TsgcWSKrakenDepth aDepth)` | `void` |
| `void UnSubscribeOHLC(string[] aSymbols, TsgcWSKrakenInterval aInterval)` | `void` |
| `void UnSubscribeTicker(string[] aSymbols)` | `void` |
| `void UnSubscribeTrade(string[] aSymbols)` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

