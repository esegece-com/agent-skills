# TsgcWSPClient_STOMP

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSSTOMPAuthentication_Options Authentication { get; set; }` | [TsgcWSSTOMPAuthentication_Options](../types/TsgcWSSTOMPAuthentication_Options.md) |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `string Guid { get; set; }` | `string` |
| `TsgcWSSTOMPHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSSTOMPHeartBeat_Options](../types/TsgcWSSTOMPHeartBeat_Options.md) |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcWSSTOMPClient_Options Options { get; set; }` | [TsgcWSSTOMPClient_Options](../types/TsgcWSSTOMPClient_Options.md) |
| `string Version { get; }` | `string` |
| `TsgcWSSTOMPVersions_Options Versions { get; set; }` | [TsgcWSSTOMPVersions_Options](../types/TsgcWSSTOMPVersions_Options.md) |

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
| `OnRawMessage` | [TsgcWSP_OnRawMessage](../types/TsgcWSP_OnRawMessage.md) |
| `OnSTOMPConnected` | [TsgcWSSTOMPConnectedEvent](../types/TsgcWSSTOMPConnectedEvent.md) |
| `OnSTOMPDisconnected` | [TsgcWSSTOMPDisconnectedEvent](../types/TsgcWSSTOMPDisconnectedEvent.md) |
| `OnSTOMPError` | [TsgcWSSTOMPErrorEvent](../types/TsgcWSSTOMPErrorEvent.md) |
| `OnSTOMPMessage` | [TsgcWSSTOMPMessageEvent](../types/TsgcWSSTOMPMessageEvent.md) |
| `OnSTOMPPing` | [TsgcWSSTOMPPingEvent](../types/TsgcWSSTOMPPingEvent.md) |
| `OnSTOMPReceipt` | [TsgcWSSTOMPReceiptEvent](../types/TsgcWSSTOMPReceiptEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void ACK(string aId, string aTransaction)` | `void` |
| `void AbortTransaction(string aTransaction)` | `void` |
| `void BeginTransaction(string aTransaction)` | `void` |
| `void CommitTransaction(string aTransaction)` | `void` |
| `void Connect()` | `void` |
| `void Disconnect()` | `void` |
| `void NACK(string aId, string aTransaction)` | `void` |
| `void Ping()` | `void` |
| `void Send(string aDestination, string aText, string aContentType, string aTransaction)` | `void` |
| `void Subscribe(string aId, string aDestination, int aACK)` | `void` |
| `void UnSubscribe(string aId)` | `void` |

