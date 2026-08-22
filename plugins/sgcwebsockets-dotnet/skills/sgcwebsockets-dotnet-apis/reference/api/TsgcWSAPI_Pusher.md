# TsgcWSAPI_Pusher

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
| `TsgcWSPusher_Options Pusher { get; set; }` | [TsgcWSPusher_Options](../types/TsgcWSPusher_Options.md) |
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
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnPusherAuthentication` | [TsgcWSPusherAuthenticationEvent](../types/TsgcWSPusherAuthenticationEvent.md) |
| `OnPusherCacheMiss` | [TsgcWSPusherCacheMissEvent](../types/TsgcWSPusherCacheMissEvent.md) |
| `OnPusherConnect` | [TsgcWSPusherConnectEvent](../types/TsgcWSPusherConnectEvent.md) |
| `OnPusherDisconnect` | [TsgcWSPusherDisconnectEvent](../types/TsgcWSPusherDisconnectEvent.md) |
| `OnPusherError` | [TsgcWSPusherErrorEvent](../types/TsgcWSPusherErrorEvent.md) |
| `OnPusherEvent` | [TsgcWSPusherEventEvent](../types/TsgcWSPusherEventEvent.md) |
| `OnPusherHTTPException` | [TsgcWSPusherHTTPExceptionEvent](../types/TsgcWSPusherHTTPExceptionEvent.md) |
| `OnPusherMemberAdded` | [TsgcWSPusherMemberAddedEvent](../types/TsgcWSPusherMemberAddedEvent.md) |
| `OnPusherMemberRemoved` | [TsgcWSPusherMemberRemovedEvent](../types/TsgcWSPusherMemberRemovedEvent.md) |
| `OnPusherSubscribe` | [TsgcWSPusherSubscribeEvent](../types/TsgcWSPusherSubscribeEvent.md) |
| `OnPusherSubscribed` | [TsgcWSPusherSubscribedEvent](../types/TsgcWSPusherSubscribedEvent.md) |
| `OnPusherSubscriptionCount` | [TsgcWSPusherSubscriptionCountEvent](../types/TsgcWSPusherSubscriptionCountEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `string GetChannel(string Channel, string Info)` | `string` |
| `string GetChannels(string FilterByPrefix, string Info)` | `string` |
| `string GetUsers(string Channel)` | `string` |
| `int Ping(string Data)` | `int` |
| `int Publish(string Event, string Channel, TsgcWSPusherChannels ChannelType, string Data)` | `int` |
| `int Subscribe(string Channel, TsgcWSPusherChannels ChannelType, string Data)` | `int` |
| `string TerminateUserConnections(string UserId)` | `string` |
| `string TriggerBatchEvents(string Batch)` | `string` |
| `string TriggerEvent(string EventName, string Channel, string Data, string SocketId, string Info)` | `string` |
| `int UnSubscribe(string Channel, TsgcWSPusherChannels ChannelType)` | `int` |

