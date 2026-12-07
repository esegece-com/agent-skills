# TsgcWSAPI_Deribit

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `TsgcWSDeribit_Options Deribit { get; set; }` | [TsgcWSDeribit_Options](../types/TsgcWSDeribit_Options.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcHTTP_API_Deribit REST_API { get; set; }` | [TsgcHTTP_API_Deribit](../types/TsgcHTTP_API_Deribit.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `TsgcWSAPIThrottle_Options Throttle { get; set; }` | [TsgcWSAPIThrottle_Options](../types/TsgcWSAPIThrottle_Options.md) |
| `string URL { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDeribitAuthentication` | [TsgcWSDeribitAuthenticationEvent](../types/TsgcWSDeribitAuthenticationEvent.md) |
| `OnDeribitData` | [TsgcWSDeribitDataEvent](../types/TsgcWSDeribitDataEvent.md) |
| `OnDeribitError` | [TsgcWSDeribitErrorEvent](../types/TsgcWSDeribitErrorEvent.md) |
| `OnDeribitHTTPException` | [TsgcWSDeribitHTTPExceptionEvent](../types/TsgcWSDeribitHTTPExceptionEvent.md) |
| `OnDeribitSubscribe` | [TsgcWSDeribitSubscribeEvent](../types/TsgcWSDeribitSubscribeEvent.md) |
| `OnDeribitUnSubscribe` | [TsgcWSDeribitUnSubscribeEvent](../types/TsgcWSDeribitUnSubscribeEvent.md) |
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
| `void Initialize()` | `void` |
| `void Ping()` | `void` |
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `int SubscribeAccountChanges(string aCurrency)` | `int` |
| `int SubscribeBookChange(string aInstrument, string aInterval)` | `int` |
| `int SubscribeCandle(string aInstrument, string aResolution)` | `int` |
| `int SubscribeOrderBook(string aInstrument, string aGroup, int aDepth, string aInterval)` | `int` |
| `int SubscribeOrders(string aInstrument)` | `int` |
| `int SubscribePerpetual(string aInstrument, string aInterval)` | `int` |
| `int SubscribePositions(string aCurrency, string aKind)` | `int` |
| `int SubscribeTicker(string aInstrument)` | `int` |
| `int SubscribeTrades(string aInstrument)` | `int` |
| `int SubscribeUserTrades(string aInstrument)` | `int` |
| `int UnSubscribeAccountChanges(string aCurrency)` | `int` |
| `int UnSubscribeBookChange(string aInstrument, string aInterval)` | `int` |
| `int UnSubscribeCandle(string aInstrument, string aResolution)` | `int` |
| `int UnSubscribeOrderBook(string aInstrument, string aGroup, int aDepth, string aInterval)` | `int` |
| `int UnSubscribeOrders(string aInstrument)` | `int` |
| `int UnSubscribePerpetual(string aInstrument, string aInterval)` | `int` |
| `int UnSubscribePositions(string aCurrency, string aKind)` | `int` |
| `int UnSubscribeTicker(string aInstrument)` | `int` |
| `int UnSubscribeTrades(string aInstrument)` | `int` |
| `int UnSubscribeUserTrades(string aInstrument)` | `int` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

