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
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcHTTP_API_Bitget_Rest REST_API { get; set; }` | [TsgcHTTP_API_Bitget_Rest](../types/TsgcHTTP_API_Bitget_Rest.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnBitgetAuthentication` | [TsgcWSBitgetAuthenticationEvent](../types/TsgcWSBitgetAuthenticationEvent.md) |
| `OnBitgetData` | [TsgcWSBitgetDataEvent](../types/TsgcWSBitgetDataEvent.md) |
| `OnBitgetError` | [TsgcWSBitgetErrorEvent](../types/TsgcWSBitgetErrorEvent.md) |
| `OnBitgetSubscribe` | [TsgcWSBitgetSubscribeEvent](../types/TsgcWSBitgetSubscribeEvent.md) |
| `OnBitgetUnSubscribe` | [TsgcWSBitgetUnSubscribeEvent](../types/TsgcWSBitgetUnSubscribeEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](../types/TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnHTTPException` | [TsgcWSBitgetHTTPExceptionEvent](../types/TsgcWSBitgetHTTPExceptionEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int Ping()` | `int` |
| `int SubscribeAccount(string Coin)` | `int` |
| `int SubscribeCandle(string InstId, string Channel, string InstType)` | `int` |
| `int SubscribeOrderBook(string InstId, string Channel, string InstType)` | `int` |
| `int SubscribeOrders(string InstId, string InstType)` | `int` |
| `int SubscribePositions(string InstId, string InstType)` | `int` |
| `int SubscribeTicker(string InstId, string InstType)` | `int` |
| `int SubscribeTrade(string InstId, string InstType)` | `int` |
| `int UnSubscribeAccount(string Coin)` | `int` |
| `int UnSubscribeCandle(string InstId, string Channel, string InstType)` | `int` |
| `int UnSubscribeOrderBook(string InstId, string Channel, string InstType)` | `int` |
| `int UnSubscribeOrders(string InstId, string InstType)` | `int` |
| `int UnSubscribePositions(string InstId, string InstType)` | `int` |
| `int UnSubscribeTicker(string InstId, string InstType)` | `int` |
| `int UnSubscribeTrade(string InstId, string InstType)` | `int` |

