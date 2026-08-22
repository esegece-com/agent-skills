# TsgcWSAPI_Kraken_Futures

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
| `TsgcWSKrakenFutures_Options Kraken { get; set; }` | [TsgcWSKrakenFutures_Options](../types/TsgcWSKrakenFutures_Options.md) |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcHTTP_API_Kraken_Futures_Rest REST_API { get; set; }` | [TsgcHTTP_API_Kraken_Futures_Rest](../types/TsgcHTTP_API_Kraken_Futures_Rest.md) |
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
| `OnKrakenData` | [TsgcWSKrakenDataEvent](../types/TsgcWSKrakenDataEvent.md) |
| `OnKrakenFuturesConnect` | [TsgcWSKrakenFuturesConnectEvent](../types/TsgcWSKrakenFuturesConnectEvent.md) |
| `OnKrakenFuturesError` | [TsgcWSKrakenFuturesErrorEvent](../types/TsgcWSKrakenFuturesErrorEvent.md) |
| `OnKrakenFuturesSubscribed` | [TsgcWSKrakenFuturesSubscribedEvent](../types/TsgcWSKrakenFuturesSubscribedEvent.md) |
| `OnKrakenFuturesUnSubscribed` | [TsgcWSKrakenFuturesUnSubscribedEvent](../types/TsgcWSKrakenFuturesUnSubscribedEvent.md) |
| `OnKrakenHTTPException` | [TsgcWSKrakenHTTPExceptionEvent](../types/TsgcWSKrakenHTTPExceptionEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int Ping()` | `int` |
| `int SubscribeAccountBalanceAndMargins()` | `int` |
| `int SubscribeAccountLog()` | `int` |
| `int SubscribeBook(string ProductIds)` | `int` |
| `int SubscribeFills()` | `int` |
| `int SubscribeHeartBeat()` | `int` |
| `int SubscribeHeartbeat()` | `int` |
| `int SubscribeNotifications()` | `int` |
| `int SubscribeOpenOrders()` | `int` |
| `int SubscribeOpenOrdersVerbose()` | `int` |
| `int SubscribeOpenPositions()` | `int` |
| `int SubscribeTicker(string ProductIds)` | `int` |
| `int SubscribeTickerLite(string ProductIds)` | `int` |
| `int SubscribeTrade(string ProductIds)` | `int` |
| `int UnSubscribeAccountBalanceAndMargins()` | `int` |
| `int UnSubscribeAccountLog()` | `int` |
| `int UnSubscribeBook(string ProductIds)` | `int` |
| `int UnSubscribeFills()` | `int` |
| `int UnSubscribeHeartBeat()` | `int` |
| `int UnSubscribeHeartbeat()` | `int` |
| `int UnSubscribeNotifications()` | `int` |
| `int UnSubscribeOpenOrders()` | `int` |
| `int UnSubscribeOpenOrdersVerbose()` | `int` |
| `int UnSubscribeOpenPositions()` | `int` |
| `int UnSubscribeTicker(string ProductIds)` | `int` |
| `int UnSubscribeTickerLite(string ProductIds)` | `int` |
| `int UnSubscribeTrade(string ProductIds)` | `int` |

