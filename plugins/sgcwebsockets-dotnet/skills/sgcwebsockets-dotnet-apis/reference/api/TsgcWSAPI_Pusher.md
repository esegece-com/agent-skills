# TsgcWSAPI_Pusher

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_APIs

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `string LastError { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcWSPusher_Options Pusher { get; set; }` | [TsgcWSPusher_Options](../types/TsgcWSPusher_Options.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `bool RawMessages { get; set; }` | `bool` |
| `string SocketId { get; }` | `string` |
| `TsgcWSAPIThrottle_Options Throttle { get; set; }` | [TsgcWSAPIThrottle_Options](../types/TsgcWSAPIThrottle_Options.md) |
| `string URL { get; }` | `string` |
| `string Version { get; }` | `string` |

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
| `OnPusherAuthentication` | [TsgcWSPusherAuthenticationEvent](../types/TsgcWSPusherAuthenticationEvent.md) |
| `OnPusherCacheMiss` | [TsgcWSPusherCacheMissEvent](../types/TsgcWSPusherCacheMissEvent.md) |
| `OnPusherConnect` | [TsgcWSPusherConnectEvent](../types/TsgcWSPusherConnectEvent.md) |
| `OnPusherError` | [TsgcWSPusherErrorEvent](../types/TsgcWSPusherErrorEvent.md) |
| `OnPusherEvent` | [TsgcWSPusherEventEvent](../types/TsgcWSPusherEventEvent.md) |
| `OnPusherMemberAdded` | [TsgcWSPusherMemberEvent](../types/TsgcWSPusherMemberEvent.md) |
| `OnPusherMemberRemoved` | [TsgcWSPusherMemberEvent](../types/TsgcWSPusherMemberEvent.md) |
| `OnPusherSubscribe` | [TsgcWSPusherSubscribeEvent](../types/TsgcWSPusherSubscribeEvent.md) |
| `OnPusherSubscriptionCount` | [TsgcWSPusherSubscriptionCountEvent](../types/TsgcWSPusherSubscriptionCountEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `bool DoKeepAlive()` | `bool` |
| `string GetChannel(string aChannel, string aInfo)` | `string` |
| `string GetChannels(string aFilterByPrefix, string aInfo)` | `string` |
| `string GetUsers(string aChannel)` | `string` |
| `void Ping(string aData)` | `void` |
| `void Publish(string aEvent, string aChannel, TsgcWSPusherChannels aChannelType, string aData)` | `void` |
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void Subscribe(string aChannel, TsgcWSPusherChannels aChannelType, string aData)` | `void` |
| `string TerminateUserConnections(string aUserId)` | `string` |
| `string TriggerBatchEvents(string aBatch)` | `string` |
| `string TriggerEvent(string aEventName, string aChannel, string aData, string aSocketId, string aInfo)` | `string` |
| `void UnSubscribe(string aChannel, TsgcWSPusherChannels aChannelType)` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

