# TsgcWSAPI_Huobi

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `TsgcWSHuobi_Options Huobi { get; set; }` | [TsgcWSHuobi_Options](../types/TsgcWSHuobi_Options.md) |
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
| `int SubscribeAccountChange(int Mode)` | `int` |
| `int SubscribeBBO(string Symbol, string aId)` | `int` |
| `int SubscribeKLine(string Symbol, TsgcWSHuobiPeriods Period, string aId)` | `int` |
| `int SubscribeMarketByPrice(string Symbol, TsgcWSHuobiLevels Level, string aId)` | `int` |
| `int SubscribeMarketDepth(string Symbol, TsgcWSHuobiDepths Depth, string aId)` | `int` |
| `int SubscribeMarketDetail(string Symbol, string aId)` | `int` |
| `int SubscribeMarketTicker(string Symbol, string aId)` | `int` |
| `int SubscribeOrderUpdates(string Symbol)` | `int` |
| `int SubscribeTradeClearing(string Symbol, int Mode)` | `int` |
| `int SubscribeTradeDetail(string Symbol, string aId)` | `int` |
| `int UnSubscribeBBO(string Symbol, string aId)` | `int` |
| `int UnSubscribeKLine(string Symbol, TsgcWSHuobiPeriods Period, string aId)` | `int` |
| `int UnSubscribeMarketByPrice(string Symbol, TsgcWSHuobiLevels Level, string aId)` | `int` |
| `int UnSubscribeMarketDepth(string Symbol, TsgcWSHuobiDepths Depth, string aId)` | `int` |
| `int UnSubscribeMarketDetail(string Symbol, string aId)` | `int` |
| `int UnSubscribeMarketTicker(string Symbol, string aId)` | `int` |
| `int UnSubscribeTradeDetail(string Symbol, string aId)` | `int` |

