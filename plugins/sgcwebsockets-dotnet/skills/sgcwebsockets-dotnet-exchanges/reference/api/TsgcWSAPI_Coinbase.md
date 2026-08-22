# TsgcWSAPI_Coinbase

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `TsgcWSCoinbase_Options Coinbase { get; set; }` | [TsgcWSCoinbase_Options](../types/TsgcWSCoinbase_Options.md) |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcHTTP_API_Coinbase_Rest REST_API { get; set; }` | [TsgcHTTP_API_Coinbase_Rest](../types/TsgcHTTP_API_Coinbase_Rest.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnCoinbaseError` | [TsgcWSCoinbaseErrorEvent](../types/TsgcWSCoinbaseErrorEvent.md) |
| `OnCoinbaseHTTPException` | [TsgcWSCoinbaseHTTPExceptionEvent](../types/TsgcWSCoinbaseHTTPExceptionEvent.md) |
| `OnCoinbaseHeartbeats` | [TsgcWSCoinbaseHeartbeatsEvent](../types/TsgcWSCoinbaseHeartbeatsEvent.md) |
| `OnCoinbaseMessage` | [TsgcWSCoinbaseMessageEvent](../types/TsgcWSCoinbaseMessageEvent.md) |
| `OnCoinbaseSubscribed` | [TsgcWSCoinbaseSubscribedEvent](../types/TsgcWSCoinbaseSubscribedEvent.md) |
| `OnCoinbaseSubscriptions` | [TsgcWSCoinbaseSubscriptionsEvent](../types/TsgcWSCoinbaseSubscriptionsEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](../types/TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int SubscribeCandles(string ProductId)` | `int` |
| `int SubscribeFuturesBalanceSummary()` | `int` |
| `int SubscribeHeartBeat()` | `int` |
| `int SubscribeLevel2(string ProductId)` | `int` |
| `int SubscribeMarketTrades(string ProductId)` | `int` |
| `int SubscribeStatus(string ProductId)` | `int` |
| `int SubscribeTicker(string ProductId)` | `int` |
| `int SubscribeTickerBatch(string ProductId)` | `int` |
| `int SubscribeUser(string ProductId)` | `int` |
| `int UnSubscribeCandles(string ProductId)` | `int` |
| `int UnSubscribeFuturesBalanceSummary()` | `int` |
| `int UnSubscribeHeartBeat()` | `int` |
| `int UnSubscribeLevel2(string ProductId)` | `int` |
| `int UnSubscribeMarketTrades(string ProductId)` | `int` |
| `int UnSubscribeStatus(string ProductId)` | `int` |
| `int UnSubscribeTicker(string ProductId)` | `int` |
| `int UnSubscribeTickerBatch(string ProductId)` | `int` |
| `int UnSubscribeUser(string ProductId)` | `int` |

