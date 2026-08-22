# TsgcWSAPI_Kraken

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `string ID { get; set; }` | `string` |
| `TsgcWSKraken_Options Kraken { get; set; }` | [TsgcWSKraken_Options](../types/TsgcWSKraken_Options.md) |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcHTTP_API_Kraken_Rest REST_API { get; set; }` | [TsgcHTTP_API_Kraken_Rest](../types/TsgcHTTP_API_Kraken_Rest.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](../types/TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnKrakenConnect` | [TsgcWSKrakenConnectEvent](../types/TsgcWSKrakenConnectEvent.md) |
| `OnKrakenData` | [TsgcWSKrakenDataEvent](../types/TsgcWSKrakenDataEvent.md) |
| `OnKrakenHTTPException` | [TsgcWSKrakenHTTPExceptionEvent](../types/TsgcWSKrakenHTTPExceptionEvent.md) |
| `OnKrakenSubscribed` | [TsgcWSKrakenSubscribedEvent](../types/TsgcWSKrakenSubscribedEvent.md) |
| `OnKrakenSubscriptionError` | [TsgcWSKrakenSubscriptionErrorEvent](../types/TsgcWSKrakenSubscriptionErrorEvent.md) |
| `OnKrakenSystemStatus` | [TsgcWSKrakenSystemStatusEvent](../types/TsgcWSKrakenSystemStatusEvent.md) |
| `OnKrakenUnSubscribed` | [TsgcWSKrakenUnSubscribedEvent](../types/TsgcWSKrakenUnSubscribedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int CancelOrder(string OrderId, int ReqId)` | `int` |
| `int Ping()` | `int` |
| `int SubscribeAll(string Pairs, int ReqId)` | `int` |
| `int SubscribeBook(string Pairs, TsgcWSKrakenDepth Depth, int ReqId)` | `int` |
| `int SubscribeOHLC(string Pairs, TsgcWSKrakenInterval Interval, int ReqId)` | `int` |
| `int SubscribeOpenOrders(int ReqId)` | `int` |
| `int SubscribeOwnTrades(int ReqId)` | `int` |
| `int SubscribeSpread(string Pairs, int ReqId)` | `int` |
| `int SubscribeTicker(string Pairs, int ReqId)` | `int` |
| `int SubscribeTrade(string Pairs, int ReqId)` | `int` |
| `int UnSubscribe(long ChannelId)` | `int` |
| `int UnSubscribeAll(string Pairs, int ReqId)` | `int` |
| `int UnSubscribeBook(string Pairs, TsgcWSKrakenDepth Depth, int ReqId)` | `int` |
| `int UnSubscribeOHLC(string Pairs, TsgcWSKrakenInterval Interval, int ReqId)` | `int` |
| `int UnSubscribeOpenOrders(int ReqId)` | `int` |
| `int UnSubscribeOwnTrades(int ReqId)` | `int` |
| `int UnSubscribeSpread(string Pairs, int ReqId)` | `int` |
| `int UnSubscribeTicker(string Pairs, int ReqId)` | `int` |
| `int UnSubscribeTrade(string Pairs, int ReqId)` | `int` |

