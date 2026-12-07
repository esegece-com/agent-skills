# TsgcWebPush_Client

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcHTTP

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `TsgcHTTP_API_WebPush_VAPID_Options VAPID { get; set; }` | [TsgcHTTP_API_WebPush_VAPID_Options](../types/TsgcHTTP_API_WebPush_VAPID_Options.md) |
| `TsgcHTTP_API_WebPush_Client_Options WebPushOptions { get; set; }` | [TsgcHTTP_API_WebPush_Client_Options](../types/TsgcHTTP_API_WebPush_Client_Options.md) |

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

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `string DoJWTSign(TsgcHTTP_API_WebPush_PushSubscription aPushSubscription)` | `string` |
| `byte[] EncryptPayload(TsgcHTTP_API_WebPush_PushSubscription aPushSubscription, string aText)` | `byte[]` |
| `void GenerateVAPIDKeys()` | `void` |
| `void QueueClear()` | `void` |
| `void SendNotification(TsgcHTTP_API_WebPush_PushSubscription aPushSubscription, string aText)` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |

