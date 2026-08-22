# TsgcWSPClient_Lightstreamer

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `string AdapterSet { get; set; }` | `string` |
| `string ClientId { get; set; }` | `string` |
| `bool Connected { get; }` | `bool` |
| `TsgcLightstreamerHeartBeat HeartBeat { get; set; }` | [TsgcLightstreamerHeartBeat](../types/TsgcLightstreamerHeartBeat.md) |
| `string Host { get; set; }` | `string` |
| `string LIB_ID { get; }` | `string` |
| `TsgcLightstreamerOptions Options { get; set; }` | [TsgcLightstreamerOptions](../types/TsgcLightstreamerOptions.md) |
| `string Password { get; set; }` | `string` |
| `string Path { get; set; }` | `string` |
| `TsgcLightstreamerSession Session { get; }` | [TsgcLightstreamerSession](../types/TsgcLightstreamerSession.md) |
| `TsgcLightstreamerSubscriptions Subscriptions { get; }` | [TsgcLightstreamerSubscriptions](../types/TsgcLightstreamerSubscriptions.md) |
| `string User { get; set; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnLightstreamerClearSnapshot` | [TsgcLightstreamerItemEvent](../types/TsgcLightstreamerItemEvent.md) |
| `OnLightstreamerConnect` | [TsgcLightstreamerConnectEvent](../types/TsgcLightstreamerConnectEvent.md) |
| `OnLightstreamerDisconnect` | [TsgcLightstreamerDisconnectEvent](../types/TsgcLightstreamerDisconnectEvent.md) |
| `OnLightstreamerEnd` | [TsgcLightstreamerDisconnectEvent](../types/TsgcLightstreamerDisconnectEvent.md) |
| `OnLightstreamerEndOfSnapshot` | [TsgcLightstreamerItemEvent](../types/TsgcLightstreamerItemEvent.md) |
| `OnLightstreamerException` | [TsgcLightstreamerExceptionEvent](../types/TsgcLightstreamerExceptionEvent.md) |
| `OnLightstreamerLoop` | [TsgcLightstreamerLoopEvent](../types/TsgcLightstreamerLoopEvent.md) |
| `OnLightstreamerMessage` | [TsgcLightstreamerMessageEvent](../types/TsgcLightstreamerMessageEvent.md) |
| `OnLightstreamerOverflow` | [TsgcLightstreamerOverflowEvent](../types/TsgcLightstreamerOverflowEvent.md) |
| `OnLightstreamerSnapshot` | [TsgcLightstreamerUpdateEvent](../types/TsgcLightstreamerUpdateEvent.md) |
| `OnLightstreamerSubscribe` | [TsgcLightstreamerSubscribeEvent](../types/TsgcLightstreamerSubscribeEvent.md) |
| `OnLightstreamerUnsubscribe` | [TsgcLightstreamerUnsubscribeEvent](../types/TsgcLightstreamerUnsubscribeEvent.md) |
| `OnLightstreamerUpdate` | [TsgcLightstreamerUpdateEvent](../types/TsgcLightstreamerUpdateEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Clear()` | `void` |
| `void Connect(string aUrl)` | `void` |
| `TsgcLightstreamerSession CreateSession(TsgcLightstreamerMethodOptions_SessionOpen aOptions)` | [TsgcLightstreamerSession](../types/TsgcLightstreamerSession.md) |
| `void DestroySession()` | `void` |
| `void Disconnect()` | `void` |
| `void Dispose()` | `void` |
| `void Ping()` | `void` |
| `bool SendMessage(string aSequence, string aPayload)` | `bool` |
| `TsgcLightstreamerSubscription Subscribe(string aName, string aGroup, string aSchema, TsgcLightstreamerMode aMode, TsgcLightstreamerMethodOptions_Subscribe aOptions)` | [TsgcLightstreamerSubscription](../types/TsgcLightstreamerSubscription.md) |
| `bool Unsubscribe(string aName)` | `bool` |

