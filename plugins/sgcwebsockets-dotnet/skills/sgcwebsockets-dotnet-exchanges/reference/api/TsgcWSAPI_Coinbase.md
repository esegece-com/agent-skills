# TsgcWSAPI_Coinbase

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `TsgcWSCoinbase_Options Coinbase { get; set; }` | [TsgcWSCoinbase_Options](../types/TsgcWSCoinbase_Options.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcHTTP_API_Coinbase_Rest REST_API { get; set; }` | [TsgcHTTP_API_Coinbase_Rest](../types/TsgcHTTP_API_Coinbase_Rest.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `TsgcWSAPIThrottle_Options Throttle { get; set; }` | [TsgcWSAPIThrottle_Options](../types/TsgcWSAPIThrottle_Options.md) |
| `string URL { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnCoinbaseError` | [TsgcWSCoinbaseErrorEvent](../types/TsgcWSCoinbaseErrorEvent.md) |
| `OnCoinbaseHTTPException` | [TsgcWSCoinbaseHTTPExceptionEvent](../types/TsgcWSCoinbaseHTTPExceptionEvent.md) |
| `OnCoinbaseHeartbeats` | [TsgcWSCoinbaseHeartbeatsEvent](../types/TsgcWSCoinbaseHeartbeatsEvent.md) |
| `OnCoinbaseMessage` | [TsgcWSCoinbaseMessageEvent](../types/TsgcWSCoinbaseMessageEvent.md) |
| `OnCoinbaseSubscriptions` | [TsgcWSCoinbaseSubscriptionsEvent](../types/TsgcWSCoinbaseSubscriptionsEvent.md) |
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
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void SubscribeCandles(string aProductId)` | `void` |
| `void SubscribeFuturesBalanceSummary()` | `void` |
| `void SubscribeHeartBeat()` | `void` |
| `void SubscribeLevel2(string aProductId)` | `void` |
| `void SubscribeMarketTrades(string aProductId)` | `void` |
| `void SubscribeStatus(string aProductId)` | `void` |
| `void SubscribeTicker(string aProductId)` | `void` |
| `void SubscribeTickerBatch(string aProductId)` | `void` |
| `void SubscribeUser(string aProductId)` | `void` |
| `void UnSubscribeCandles(string aProductId)` | `void` |
| `void UnSubscribeFuturesBalanceSummary()` | `void` |
| `void UnSubscribeHeartBeat()` | `void` |
| `void UnSubscribeLevel2(string aProductId)` | `void` |
| `void UnSubscribeMarketTrades(string aProductId)` | `void` |
| `void UnSubscribeStatus(string aProductId)` | `void` |
| `void UnSubscribeTicker(string aProductId)` | `void` |
| `void UnSubscribeTickerBatch(string aProductId)` | `void` |
| `void UnSubscribeUser(string aProductId)` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

