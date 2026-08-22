# TsgcWSAPI_Bitstamp

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSBitstamp_Options Bitstamp { get; set; }` | [TsgcWSBitstamp_Options](../types/TsgcWSBitstamp_Options.md) |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcHTTP_API_Bitstamp_Rest REST_API { get; set; }` | [TsgcHTTP_API_Bitstamp_Rest](../types/TsgcHTTP_API_Bitstamp_Rest.md) |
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
| `OnHTTPException` | [TsgcWSBitstampHTTPExceptionEvent](../types/TsgcWSBitstampHTTPExceptionEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int SubscribeLiveDetailOrderBook(string CurrencyPair)` | `int` |
| `int SubscribeLiveFullOrderBook(string CurrencyPair)` | `int` |
| `int SubscribeLiveOrderBook(string CurrencyPair)` | `int` |
| `int SubscribeLiveOrders(string CurrencyPair)` | `int` |
| `int SubscribeLiveTicker(string CurrencyPair)` | `int` |
| `int SubscribeMyOrders(string CurrencyPair)` | `int` |
| `int SubscribeMyTrades(string CurrencyPair)` | `int` |
| `int UnSubscribeLiveDetailOrderBook(string CurrencyPair)` | `int` |
| `int UnSubscribeLiveFullOrderBook(string CurrencyPair)` | `int` |
| `int UnSubscribeLiveOrderBook(string CurrencyPair)` | `int` |
| `int UnSubscribeLiveOrders(string CurrencyPair)` | `int` |
| `int UnSubscribeLiveTicker(string CurrencyPair)` | `int` |
| `int UnSubscribeMyOrders(string CurrencyPair)` | `int` |
| `int UnSubscribeMyTrades(string CurrencyPair)` | `int` |

