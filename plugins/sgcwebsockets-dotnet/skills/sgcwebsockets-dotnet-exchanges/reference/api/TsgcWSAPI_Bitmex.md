# TsgcWSAPI_Bitmex

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSBitmex_Options Bitmex { get; set; }` | [TsgcWSBitmex_Options](../types/TsgcWSBitmex_Options.md) |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcHTTP_API_Bitmex_Rest REST_API { get; set; }` | [TsgcHTTP_API_Bitmex_Rest](../types/TsgcHTTP_API_Bitmex_Rest.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnAPIHTTPExceptionChanged` | [TsgcWSBitmexHTTPExceptionEvent](../types/TsgcWSBitmexHTTPExceptionEvent.md) |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](../types/TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnBitmexAuthenticated` | [TsgcWSBitmexAuthenticatedExEvent](../types/TsgcWSBitmexAuthenticatedExEvent.md) |
| `OnBitmexConnect` | [TsgcWSBitmexConnectExEvent](../types/TsgcWSBitmexConnectExEvent.md) |
| `OnBitmexError` | [TsgcWSBitmexErrorEvent](../types/TsgcWSBitmexErrorEvent.md) |
| `OnBitmexMessage` | [TsgcWSBitmexMessageExEvent](../types/TsgcWSBitmexMessageExEvent.md) |
| `OnBitmexSubscribed` | [TsgcWSBitmexSubscribedEvent](../types/TsgcWSBitmexSubscribedEvent.md) |
| `OnBitmexUnsubscribed` | [TsgcWSBitmexUnSubscribedEvent](../types/TsgcWSBitmexUnSubscribedEvent.md) |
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
| `int Authenticate()` | `int` |
| `int CancelAllAfter(int Timeout)` | `int` |
| `int Subscribe(TwsBitmexTopics Topic, string Symbol)` | `int` |
| `int Unsubscribe(TwsBitmexTopics Topic, string Symbol)` | `int` |

