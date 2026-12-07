# TsgcWSPServer_E2EE

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

The E2EE server protocol component routes encrypted direct and group messages between clients while keeping payloads opaque.

The E2EE server protocol component routes encrypted direct and group messages between clients while keeping payloads opaque. Drop it on a form, assign a TsgcWebSocketHTTPServer (or other server component) to the **Server** property, and configure the E2EE options. The implementation lives in the unit **sgcWebSocket_Protocol_E2EE_Server**.

### Configuration

To use the component:

- Set **Server** to a configured **TsgcWebSocketHTTPServer** instance.
- Configure acknowledgment handling in **E2EE_Options.Ack**.
- Choose how new public keys are handled with **E2EE_Options.PublicKeys.ReceiveNewPublicKey**.
- Set **Server.Active := True** to begin listening.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWSProtocol_Broker_Server Broker { get; set; }` | [TsgcWSProtocol_Broker_Server](../types/TsgcWSProtocol_Broker_Server.md) | Optional TsgcWSPServer_Broker that lets several server-side subprotocols share a single WebSocket server instead of each subprotocol owning its own Server. |
| `TsgcE2EE_Server_Options E2EE_Options { get; set; }` | [TsgcE2EE_Server_Options](../types/TsgcE2EE_Server_Options.md) | Options that control server-side E2EE behavior: acknowledgments and public key handling. |
| `string Guid { get; set; }` | `string` | Unique identifier assigned to this subprotocol instance. |
| `string LastError { get; }` | `string` | |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `string Protocol { get; }` | `string` | |
| `bool QueueMessages { get; set; }` | `bool` | |
| `TsgcWSComponent_Server Server { get; set; }` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) | WebSocket server component that hosts the E2EE subprotocol. |
| `TsgcQueueListChannels Subscriptions { get; set; }` | [TsgcQueueListChannels](../types/TsgcQueueListChannels.md) | |
| `bool UseMatchesMask { get; set; }` | `bool` | |
| `string Version { get; }` | `string` | Read-only string with the sgcWebSockets version used for diagnostics and logging. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnBeforeSubscription` | [TsgcWSBeforeSubscriptionEvent](../types/TsgcWSBeforeSubscriptionEvent.md) | |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | Fired when a client WebSocket connection is established on the E2EE subprotocol. |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | Fired when a client WebSocket connection is closed. |
| `OnE2EEMessageIn` | [TsgcWSE2EEOnServerMessageIn](../types/TsgcWSE2EEOnServerMessageIn.md) | Fired when an encrypted E2EE packet is received from a client, before it is routed. |
| `OnE2EEMessageOut` | [TsgcWSE2EEOnServerMessageOut](../types/TsgcWSE2EEOnServerMessageOut.md) | Fired just before an encrypted E2EE packet is relayed to a destination client. |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | Fired when a protocol-level error is reported for a connection. |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | Fired when an unhandled Delphi exception is raised while processing a connection. |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | Fired when a text WebSocket message is received on this subprotocol channel. |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnRawMessage` | [TsgcWSRawMessageEvent](../types/TsgcWSRawMessageEvent.md) | Fired with the raw WebSocket frame payload before subprotocol parsing. |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |
| `OnSubscription` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | |
| `OnUnSubscription` | [TsgcWSSubscriptionEvent](../types/TsgcWSSubscriptionEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Dispose()` | `void` | |
| `void EnterCS()` | `void` | |
| `void LeaveCS()` | `void` | |
| `void QueueClear()` | `void` | |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |

