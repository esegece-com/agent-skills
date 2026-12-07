# TsgcWSAPI_Kraken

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
| `TsgcWSKraken_Options Kraken { get; set; }` | [TsgcWSKraken_Options](../types/TsgcWSKraken_Options.md) |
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
| `OnKrakenConnect` | [TsgcWSKrakenConnectEvent](../types/TsgcWSKrakenConnectEvent.md) |
| `OnKrakenData` | [TsgcWSKrakenDataEvent](../types/TsgcWSKrakenDataEvent.md) |
| `OnKrakenHTTPException` | [TsgcWSKrakenHTTPExceptionEvent](../types/TsgcWSKrakenHTTPExceptionEvent.md) |
| `OnKrakenSubscribed` | [TsgcWSKrakenSubscribedEvent](../types/TsgcWSKrakenSubscribedEvent.md) |
| `OnKrakenSubscriptionError` | [TsgcWSKrakenSubscriptionError](../types/TsgcWSKrakenSubscriptionError.md) |
| `OnKrakenSystemStatus` | [TsgcWSKrakenSystemStatusEvent](../types/TsgcWSKrakenSystemStatusEvent.md) |
| `OnKrakenUnSubscribed` | [TsgcWSKrakenUnSubscribedEvent](../types/TsgcWSKrakenUnSubscribedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddOrder(TsgcWSKrakenOrder aOrder, int aReqId)` | `void` |
| `void CancelOrder(string aOrderId, int aReqId)` | `void` |
| `void Dispose()` | `void` |
| `bool DoKeepAlive()` | `bool` |
| `void Ping()` | `void` |
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void SubscribeAll(string[] aPairs, int aReqId)` | `void` |
| `void SubscribeBook(string[] aPairs, TsgcWSKrakenDepth aDepth, int aReqId)` | `void` |
| `void SubscribeOHLC(string[] aPairs, TsgcWSKrakenInterval aInterval, int aReqId)` | `void` |
| `void SubscribeOpenOrders(int aReqId)` | `void` |
| `void SubscribeOwnTrades(int aReqId)` | `void` |
| `void SubscribeSpread(string[] aPairs, int aReqId)` | `void` |
| `void SubscribeTicker(string[] aPairs, int aReqId)` | `void` |
| `void SubscribeTrade(string[] aPairs, int aReqId)` | `void` |
| `void UnSubscribe(long aChannelId)` | `void` |
| `void UnSubscribeAll(string[] aPairs, int aReqId)` | `void` |
| `void UnSubscribeBook(string[] aPairs, TsgcWSKrakenDepth aDepth, int aReqId)` | `void` |
| `void UnSubscribeOHLC(string[] aPairs, TsgcWSKrakenInterval aInterval, int aReqId)` | `void` |
| `void UnSubscribeOpenOrders(int aReqId)` | `void` |
| `void UnSubscribeOwnTrades(int aReqId)` | `void` |
| `void UnSubscribeSpread(string[] aPairs, int aReqId)` | `void` |
| `void UnSubscribeTicker(string[] aPairs, int aReqId)` | `void` |
| `void UnSubscribeTrade(string[] aPairs, int aReqId)` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

