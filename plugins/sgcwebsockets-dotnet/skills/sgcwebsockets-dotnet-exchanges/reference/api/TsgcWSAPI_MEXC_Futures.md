# TsgcWSAPI_MEXC_Futures

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `string LastError { get; }` | `string` |
| `DateTime LastPong { get; }` | `DateTime` |
| `TsgcWSMEXC_API_Options MEXCAPI { get; set; }` | [TsgcWSMEXC_API_Options](../types/TsgcWSMEXC_API_Options.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcHTTP_API_MEXC_Futures REST_API { get; set; }` | [TsgcHTTP_API_MEXC_Futures](../types/TsgcHTTP_API_MEXC_Futures.md) |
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
| `OnMEXCError` | [TsgcWSMEXCFUTErrorEvent](../types/TsgcWSMEXCFUTErrorEvent.md) |
| `OnMEXCException` | [TsgcWSMEXCExceptionEvent](../types/TsgcWSMEXCExceptionEvent.md) |
| `OnMEXCLogin` | [TsgcWSMEXFUTCLoginEvent](../types/TsgcWSMEXFUTCLoginEvent.md) |
| `OnMEXCMessage` | [TsgcWSMEXCFUTMessageEvent](../types/TsgcWSMEXCFUTMessageEvent.md) |
| `OnMEXCSubscribed` | [TsgcWSMEXCFUTSubscribedEvent](../types/TsgcWSMEXCFUTSubscribedEvent.md) |
| `OnMEXCUnsubscribed` | [TsgcWSMEXCFUTUnsubscribedEvent](../types/TsgcWSMEXCFUTUnsubscribedEvent.md) |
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
| `void SubscribeDeal(string aSymbol)` | `void` |
| `void SubscribeDepth(string aSymbol, bool aCompress)` | `void` |
| `void SubscribeDepthFull(string aSymbol, int aLevel)` | `void` |
| `void SubscribeFairPrice(string aSymbol)` | `void` |
| `void SubscribeFundingRate(string aSymbol)` | `void` |
| `void SubscribeIndexPrice(string aSymbol)` | `void` |
| `void SubscribeKline(string aSymbol, TsgcWSMEXCKlineInterval aInterval)` | `void` |
| `void SubscribePersonalADLLevel()` | `void` |
| `void SubscribePersonalAsset()` | `void` |
| `void SubscribePersonalOrder()` | `void` |
| `void SubscribePersonalOrderDeal()` | `void` |
| `void SubscribePersonalPlanOrder()` | `void` |
| `void SubscribePersonalPosition()` | `void` |
| `void SubscribePersonalRiskLimit()` | `void` |
| `void SubscribePersonalStopOrder()` | `void` |
| `void SubscribePersonalStopPlanOrder()` | `void` |
| `void SubscribeTicker(string aSymbol)` | `void` |
| `void SubscribeTickers()` | `void` |
| `void UnSubscribeDeal(string aSymbol)` | `void` |
| `void UnSubscribeDepth(string aSymbol, bool aCompress)` | `void` |
| `void UnSubscribeDepthFull(string aSymbol, int aLevel)` | `void` |
| `void UnSubscribeFairPrice(string aSymbol)` | `void` |
| `void UnSubscribeFundingRate(string aSymbol)` | `void` |
| `void UnSubscribeIndexPrice(string aSymbol)` | `void` |
| `void UnSubscribeKline(string aSymbol, TsgcWSMEXCKlineInterval aInterval)` | `void` |
| `void UnSubscribePersonalADLLevel()` | `void` |
| `void UnSubscribePersonalAsset()` | `void` |
| `void UnSubscribePersonalOrder()` | `void` |
| `void UnSubscribePersonalOrderDeal()` | `void` |
| `void UnSubscribePersonalPlanOrder()` | `void` |
| `void UnSubscribePersonalPosition()` | `void` |
| `void UnSubscribePersonalRiskLimit()` | `void` |
| `void UnSubscribePersonalStopOrder()` | `void` |
| `void UnSubscribePersonalStopPlanOrder()` | `void` |
| `void UnSubscribeTicker(string aSymbol)` | `void` |
| `void UnSubscribeTickers()` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

