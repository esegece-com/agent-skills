# TsgcWSAPIServer_WebPush

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Server_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcWSComponent_Server Server { get; set; }` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) |
| `TsgcWebPushSubscriptions Subscriptions { get; set; }` | [TsgcWebPushSubscriptions](../types/TsgcWebPushSubscriptions.md) |
| `TsgcWSWebPush_Options WebPush { get; set; }` | [TsgcWSWebPush_Options](../types/TsgcWSWebPush_Options.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |
| `OnWebPushSendNotificationException` | [TsgcWSWebPushSendNotificationException](../types/TsgcWSWebPushSendNotificationException.md) |
| `OnWebPushSubscription` | [TsgcWSWebPushSubscription](../types/TsgcWSWebPushSubscription.md) |
| `OnWebPushUnsubscription` | [TsgcWSWebPushUnsubscription](../types/TsgcWSWebPushUnsubscription.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void BroadcastNotification(TsgcWebPushMessage aMessage)` | `void` |
| `void BroadcastNotification(string aMessage)` | `void` |
| `void Dispose()` | `void` |
| `bool DoHTTPRequestAPI(TsgcHTTPRequest aRequest, TsgcHTTPResponse aResponse)` | `bool` |
| `void QueueClear()` | `void` |
| `void SendNotification(TsgcHTTP_API_WebPush_PushSubscription aSubscription, TsgcWebPushMessage aMessage)` | `void` |
| `void SendNotification(TsgcHTTP_API_WebPush_PushSubscription aSubscription, string aMessage)` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |

