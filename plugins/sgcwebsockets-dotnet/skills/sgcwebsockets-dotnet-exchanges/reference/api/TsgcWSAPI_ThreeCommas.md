# TsgcWSAPI_ThreeCommas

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
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcHTTP_API_ThreeCommas_Rest REST_API { get; set; }` | [TsgcHTTP_API_ThreeCommas_Rest](../types/TsgcHTTP_API_ThreeCommas_Rest.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `TsgcWSThreeCommas_Options ThreeCommas { get; set; }` | [TsgcWSThreeCommas_Options](../types/TsgcWSThreeCommas_Options.md) |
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
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnThreeCommasConfirmSubscription` | [TsgcWSThreeCommasSubscribedEvent](../types/TsgcWSThreeCommasSubscribedEvent.md) |
| `OnThreeCommasConnect` | [TsgcWSThreeCommasConnectEvent](../types/TsgcWSThreeCommasConnectEvent.md) |
| `OnThreeCommasHTTPException` | [TsgcWSThreeCommasHTTPExceptionEvent](../types/TsgcWSThreeCommasHTTPExceptionEvent.md) |
| `OnThreeCommasMessage` | [TsgcWSThreeCommasMessageEvent](../types/TsgcWSThreeCommasMessageEvent.md) |
| `OnThreeCommasPing` | [TsgcWSThreeCommasPingEvent](../types/TsgcWSThreeCommasPingEvent.md) |
| `OnThreeCommasRejectSubscription` | [TsgcWSThreeCommasRejectSubscriptionEvent](../types/TsgcWSThreeCommasRejectSubscriptionEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `int SubscribeDeals()` | `int` |
| `int SubscribeSmartTrades()` | `int` |

