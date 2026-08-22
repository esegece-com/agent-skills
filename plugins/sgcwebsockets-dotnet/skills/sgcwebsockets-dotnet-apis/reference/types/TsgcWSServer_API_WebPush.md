# TsgcWSServer_API_WebPush

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](TwsNotifyEvent.md) |
| `bool RawMessages { get; set; }` | `bool` |
| `TsgcTCPComponent_Server Server { get; set; }` | [TsgcTCPComponent_Server](TsgcTCPComponent_Server.md) |
| `string Version { get; }` | `string` |
| `TsgcWSServerAPIWebPush_Options WebPush { get; set; }` | [TsgcWSServerAPIWebPush_Options](TsgcWSServerAPIWebPush_Options.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](TsgcWSHandshakeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](TsgcWSMessageEvent.md) |
| `OnWebPushException` | [TsgcWSServerAPIWebPushExceptionEvent](TsgcWSServerAPIWebPushExceptionEvent.md) |
| `OnWebPushSubscription` | [TsgcWSServerAPIWebPushSubscriptionEvent](TsgcWSServerAPIWebPushSubscriptionEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void BroadcastNotification(string Message)` | `void` |
| `void SendNotification(string Endpoint, string PublicKey, string AuthSecret, string Message)` | `void` |

