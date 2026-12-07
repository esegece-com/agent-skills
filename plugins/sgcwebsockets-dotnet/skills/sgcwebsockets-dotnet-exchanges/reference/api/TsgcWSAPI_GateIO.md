# TsgcWSAPI_GateIO

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `TsgcWSGateIO_Options GateIO { get; set; }` | [TsgcWSGateIO_Options](../types/TsgcWSGateIO_Options.md) |
| `TsgcWSGateIOChannel GateIOChannel { get; set; }` | [TsgcWSGateIOChannel](../types/TsgcWSGateIOChannel.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcHTTP_API_GateIO REST_API { get; set; }` | [TsgcHTTP_API_GateIO](../types/TsgcHTTP_API_GateIO.md) |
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
| `OnGateIOAuthentication` | [TsgcWSGateIOAuthenticationEvent](../types/TsgcWSGateIOAuthenticationEvent.md) |
| `OnGateIOData` | [TsgcWSGateIODataEvent](../types/TsgcWSGateIODataEvent.md) |
| `OnGateIOError` | [TsgcWSGateIOErrorEvent](../types/TsgcWSGateIOErrorEvent.md) |
| `OnGateIOHTTPException` | [TsgcWSGateIOHTTPExceptionEvent](../types/TsgcWSGateIOHTTPExceptionEvent.md) |
| `OnGateIOSubscribe` | [TsgcWSGateIOSubscribeEvent](../types/TsgcWSGateIOSubscribeEvent.md) |
| `OnGateIOUnSubscribe` | [TsgcWSGateIOUnSubscribeEvent](../types/TsgcWSGateIOUnSubscribeEvent.md) |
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
| `string SubscribeBalances()` | `string` |
| `string SubscribeCandlesticks(string aSymbol, string aInterval)` | `string` |
| `string SubscribeOrderBook(string aSymbol, string aLevel, string aInterval)` | `string` |
| `string SubscribeOrders(string aSymbol)` | `string` |
| `string SubscribeTicker(string aSymbol)` | `string` |
| `string SubscribeTrades(string aSymbol)` | `string` |
| `string UnSubscribeBalances()` | `string` |
| `string UnSubscribeCandlesticks(string aSymbol, string aInterval)` | `string` |
| `string UnSubscribeOrderBook(string aSymbol, string aLevel, string aInterval)` | `string` |
| `string UnSubscribeOrders(string aSymbol)` | `string` |
| `string UnSubscribeTicker(string aSymbol)` | `string` |
| `string UnSubscribeTrades(string aSymbol)` | `string` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

