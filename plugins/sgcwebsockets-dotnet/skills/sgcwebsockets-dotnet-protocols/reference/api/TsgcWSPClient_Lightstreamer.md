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
| `TsgcWSProtocol_Broker_Client Broker { get; set; }` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `string ClientId { get; set; }` | `string` |
| `string Guid { get; set; }` | `string` |
| `TsgcLightstreamerHeartBeat HeartBeat { get; set; }` | [TsgcLightstreamerHeartBeat](../types/TsgcLightstreamerHeartBeat.md) |
| `string LastError { get; }` | `string` |
| `TsgcLightstreamerOptions LightstreamerOptions { get; set; }` | [TsgcLightstreamerOptions](../types/TsgcLightstreamerOptions.md) |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `string Password { get; set; }` | `string` |
| `string Protocol { get; }` | `string` |
| `bool QueueMessages { get; set; }` | `bool` |
| `string User { get; set; }` | `string` |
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
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcLightstreamerSession CreateSession(TsgcLightstreamerMethodOptions_SessionOpen aOptions)` | [TsgcLightstreamerSession](../types/TsgcLightstreamerSession.md) |
| `void DestroySession()` | `void` |
| `void Dispose()` | `void` |
| `bool DoKeepAlive()` | `bool` |
| `void EnterCS()` | `void` |
| `void LeaveCS()` | `void` |
| `void Ping()` | `void` |
| `void QueueClear()` | `void` |
| `bool SendMessage(string aSequence, string aPayload)` | `bool` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `TsgcLightstreamerSubscription Subscribe(string aName, string aGroup, string aSchema, TsgcLightstreamerMode aMode, TsgcLightstreamerMethodOptions_Subscribe aOptions)` | [TsgcLightstreamerSubscription](../types/TsgcLightstreamerSubscription.md) |
| `bool Unsubscribe(string aName)` | `bool` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

