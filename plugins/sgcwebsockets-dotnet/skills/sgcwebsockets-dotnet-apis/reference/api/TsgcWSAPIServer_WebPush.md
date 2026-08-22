# TsgcWSAPIServer_WebPush

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Server_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `TsgcTCPComponent_Server Server { get; set; }` | [TsgcTCPComponent_Server](../types/TsgcTCPComponent_Server.md) |
| `string Version { get; }` | `string` |
| `TsgcWSServerAPIWebPush_Options WebPush { get; set; }` | [TsgcWSServerAPIWebPush_Options](../types/TsgcWSServerAPIWebPush_Options.md) |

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
| `OnWebPushException` | [TsgcWSServerAPIWebPushExceptionEvent](../types/TsgcWSServerAPIWebPushExceptionEvent.md) |
| `OnWebPushSubscription` | [TsgcWSServerAPIWebPushSubscriptionEvent](../types/TsgcWSServerAPIWebPushSubscriptionEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void BroadcastNotification(string Message)` | `void` |
| `void SendNotification(string Endpoint, string PublicKey, string AuthSecret, string Message)` | `void` |

