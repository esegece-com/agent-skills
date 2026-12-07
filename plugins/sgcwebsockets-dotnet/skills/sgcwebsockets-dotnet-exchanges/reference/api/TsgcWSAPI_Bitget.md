# TsgcWSAPI_Bitget

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSBitget_Options Bitget { get; set; }` | [TsgcWSBitget_Options](../types/TsgcWSBitget_Options.md) |
| `TsgcWSBitgetChannel BitgetChannel { get; set; }` | [TsgcWSBitgetChannel](../types/TsgcWSBitgetChannel.md) |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcHTTP_API_Bitget REST_API { get; set; }` | [TsgcHTTP_API_Bitget](../types/TsgcHTTP_API_Bitget.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `TsgcWSAPIThrottle_Options Throttle { get; set; }` | [TsgcWSAPIThrottle_Options](../types/TsgcWSAPIThrottle_Options.md) |
| `string URL { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnBitgetAuthentication` | [TsgcWSBitgetAuthenticationEvent](../types/TsgcWSBitgetAuthenticationEvent.md) |
| `OnBitgetData` | [TsgcWSBitgetDataEvent](../types/TsgcWSBitgetDataEvent.md) |
| `OnBitgetError` | [TsgcWSBitgetErrorEvent](../types/TsgcWSBitgetErrorEvent.md) |
| `OnBitgetHTTPException` | [TsgcWSBitgetHTTPExceptionEvent](../types/TsgcWSBitgetHTTPExceptionEvent.md) |
| `OnBitgetSubscribe` | [TsgcWSBitgetSubscribeEvent](../types/TsgcWSBitgetSubscribeEvent.md) |
| `OnBitgetUnSubscribe` | [TsgcWSBitgetUnSubscribeEvent](../types/TsgcWSBitgetUnSubscribeEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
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
| `string SubscribeAccount(string aCoin)` | `string` |
| `string SubscribeCandle(string aInstId, string aChannel, string aInstType)` | `string` |
| `string SubscribeOrderBook(string aInstId, string aChannel, string aInstType)` | `string` |
| `string SubscribeOrders(string aInstId, string aInstType)` | `string` |
| `string SubscribePositions(string aInstId, string aInstType)` | `string` |
| `string SubscribeTicker(string aInstId, string aInstType)` | `string` |
| `string SubscribeTrade(string aInstId, string aInstType)` | `string` |
| `string UnSubscribeAccount(string aCoin)` | `string` |
| `string UnSubscribeCandle(string aInstId, string aChannel, string aInstType)` | `string` |
| `string UnSubscribeOrderBook(string aInstId, string aChannel, string aInstType)` | `string` |
| `string UnSubscribeOrders(string aInstId, string aInstType)` | `string` |
| `string UnSubscribePositions(string aInstId, string aInstType)` | `string` |
| `string UnSubscribeTicker(string aInstId, string aInstType)` | `string` |
| `string UnSubscribeTrade(string aInstId, string aInstType)` | `string` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

