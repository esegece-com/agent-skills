# TsgcWSAPI_HTX

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `TsgcWSHTX_Options HTX { get; set; }` | [TsgcWSHTX_Options](../types/TsgcWSHTX_Options.md) |
| `TsgcWSHTX_Options Huobi { get; set; }` | [TsgcWSHTX_Options](../types/TsgcWSHTX_Options.md) |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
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
| `OnHTTPException` | [TsgcWSHTXHTTPExceptionEvent](../types/TsgcWSHTXHTTPExceptionEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](../types/TsgcWSHandshakeEvent.md) |
| `OnHuobiError` | [TsgcWSHuobiErrorExEvent](../types/TsgcWSHuobiErrorExEvent.md) |
| `OnHuobiSubscribed` | [TsgcWSHuobiSubscribedExEvent](../types/TsgcWSHuobiSubscribedExEvent.md) |
| `OnHuobiUnSubscribed` | [TsgcWSHuobiUnSubscribedExEvent](../types/TsgcWSHuobiUnSubscribedExEvent.md) |
| `OnHuobiUpdate` | [TsgcWSHuobiUpdateEvent](../types/TsgcWSHuobiUpdateEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int Ping()` | `int` |
| `int SubscribeKLine(string Symbol, int Period)` | `int` |
| `int SubscribeMarketDepth(string Symbol, int Depth)` | `int` |
| `int SubscribeMarketDetail(string Symbol)` | `int` |
| `int SubscribeMarketTicker(string Symbol)` | `int` |
| `int SubscribeTradeDetail(string Symbol)` | `int` |
| `int UnSubscribeKLine(string Symbol, int Period)` | `int` |
| `int UnSubscribeMarketDepth(string Symbol, int Depth)` | `int` |
| `int UnSubscribeMarketDetail(string Symbol)` | `int` |
| `int UnSubscribeMarketTicker(string Symbol)` | `int` |
| `int UnSubscribeTradeDetail(string Symbol)` | `int` |

