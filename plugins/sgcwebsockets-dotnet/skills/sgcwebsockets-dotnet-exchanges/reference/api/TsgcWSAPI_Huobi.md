# TsgcWSAPI_Huobi

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `TsgcWSHuobi_Options Huobi { get; set; }` | [TsgcWSHuobi_Options](../types/TsgcWSHuobi_Options.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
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
| `OnHuobiError` | [TsgcWSHuobiErrorEvent](../types/TsgcWSHuobiErrorEvent.md) |
| `OnHuobiSubscribed` | [TsgcWSHuobiSubscribedEvent](../types/TsgcWSHuobiSubscribedEvent.md) |
| `OnHuobiUnSubscribed` | [TsgcWSHuobiUnSubscribedEvent](../types/TsgcWSHuobiUnSubscribedEvent.md) |
| `OnHuobiUpdate` | [TsgcWSHuobiUpdateEvent](../types/TsgcWSHuobiUpdateEvent.md) |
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
| `void SubscribeAccountChange(int aMode)` | `void` |
| `void SubscribeBBO(string aSymbol, string aId)` | `void` |
| `void SubscribeKLine(string aSymbol, TsgcWSHuobiPeriods aPeriod, string aId)` | `void` |
| `void SubscribeMarketByPrice(string aSymbol, TsgcWSHuobiLevels aLevel, string aId)` | `void` |
| `void SubscribeMarketDepth(string aSymbol, TsgcWSHuobiDepths aDepth, string aId)` | `void` |
| `void SubscribeMarketDetail(string aSymbol, string aId)` | `void` |
| `void SubscribeMarketTicker(string aSymbol, string aId)` | `void` |
| `void SubscribeOrderUpdates(string aSymbol)` | `void` |
| `void SubscribeTradeClearing(string aSymbol, int aMode)` | `void` |
| `void SubscribeTradeDetail(string aSymbol, string aId)` | `void` |
| `void UnSubscribeAccountChange(int aMode)` | `void` |
| `void UnSubscribeBBO(string aSymbol, string aId)` | `void` |
| `void UnSubscribeKLine(string aSymbol, TsgcWSHuobiPeriods aPeriod, string aId)` | `void` |
| `void UnSubscribeMarketByPrice(string aSymbol, TsgcWSHuobiLevels aLevel, string aId)` | `void` |
| `void UnSubscribeMarketDepth(string aSymbol, TsgcWSHuobiDepths aDepth, string aId)` | `void` |
| `void UnSubscribeMarketDetail(string aSymbol, string aId)` | `void` |
| `void UnSubscribeMarketTicker(string aSymbol, string aId)` | `void` |
| `void UnSubscribeOrderUpdates(string aSymbol)` | `void` |
| `void UnSubscribeTradeClearing(string aSymbol, int aMode)` | `void` |
| `void UnSubscribeTradeDetail(string aSymbol, string aId)` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

