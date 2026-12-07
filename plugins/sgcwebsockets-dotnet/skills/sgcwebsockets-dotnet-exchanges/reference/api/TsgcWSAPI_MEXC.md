# TsgcWSAPI_MEXC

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
| `string ListenKey { get; }` | `string` |
| `TsgcWSMEXC_API_Options MEXCAPI { get; set; }` | [TsgcWSMEXC_API_Options](../types/TsgcWSMEXC_API_Options.md) |
| `TsgcWSMEXC_UserDataStreams_Options MEXCUserDataStreams { get; set; }` | [TsgcWSMEXC_UserDataStreams_Options](../types/TsgcWSMEXC_UserDataStreams_Options.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcHTTP_API_MEXC_Spot REST_API { get; set; }` | [TsgcHTTP_API_MEXC_Spot](../types/TsgcHTTP_API_MEXC_Spot.md) |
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
| `OnMEXCException` | [TsgcWSMEXCExceptionEvent](../types/TsgcWSMEXCExceptionEvent.md) |
| `OnMEXCMarketStream` | [TsgcWSMEXCMarketStreamEvent](../types/TsgcWSMEXCMarketStreamEvent.md) |
| `OnMEXCResponse` | [TsgcWSMEXCResponseEvent](../types/TsgcWSMEXCResponseEvent.md) |
| `OnMEXCUserDataStream` | [TsgcWSMEXCUserDataStreamEvent](../types/TsgcWSMEXCUserDataStreamEvent.md) |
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
| `void SubscribeAccountDeals()` | `void` |
| `void SubscribeAccountOrders()` | `void` |
| `void SubscribeAccountUpdate()` | `void` |
| `void SubscribeBookDepth(string aSymbol, int aInterval)` | `void` |
| `void SubscribeBookTicker(string aSymbol, int aInterval)` | `void` |
| `void SubscribeBookTickerBatch(string aSymbol)` | `void` |
| `void SubscribeDiffDepth(string aSymbol, int aInterval)` | `void` |
| `void SubscribeKline(string aSymbol, TsgcWSMEXCKlineInterval aInterval)` | `void` |
| `void SubscribeMiniTicker(string aSymbol, string aUTC)` | `void` |
| `void SubscribeMiniTickers(string aUTC)` | `void` |
| `void SubscribeTrade(string aSymbol, int aInterval)` | `void` |
| `void UnSubscribeAccountDeals()` | `void` |
| `void UnSubscribeAccountOrders()` | `void` |
| `void UnSubscribeAccountUpdate()` | `void` |
| `void UnSubscribeBookDepth(string aSymbol, int aInterval)` | `void` |
| `void UnSubscribeBookTicker(string aSymbol, int aInterval)` | `void` |
| `void UnSubscribeBookTickerBatch(string aSymbol)` | `void` |
| `void UnSubscribeDiffDepth(string aSymbol, int aInterval)` | `void` |
| `void UnSubscribeKline(string aSymbol, TsgcWSMEXCKlineInterval aInterval)` | `void` |
| `void UnSubscribeMiniTicker(string aSymbol, string aUTC)` | `void` |
| `void UnSubscribeMiniTickers(string aUTC)` | `void` |
| `void UnSubscribeTrade(string aSymbol, int aInterval)` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

