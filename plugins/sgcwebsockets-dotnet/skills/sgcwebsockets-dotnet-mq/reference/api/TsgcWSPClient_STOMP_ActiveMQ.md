# TsgcWSPClient_STOMP_ActiveMQ

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSSTOMPActiveMQ_Options ActiveMQOptions { get; set; }` | [TsgcWSSTOMPActiveMQ_Options](../types/TsgcWSSTOMPActiveMQ_Options.md) |
| `TsgcWSSTOMPActiveMQAuthentication_Options Authentication { get; set; }` | [TsgcWSSTOMPActiveMQAuthentication_Options](../types/TsgcWSSTOMPActiveMQAuthentication_Options.md) |
| `TsgcWSSTOMPActiveMQBroker_Options BrokerOptions { get; set; }` | [TsgcWSSTOMPActiveMQBroker_Options](../types/TsgcWSSTOMPActiveMQBroker_Options.md) |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `string Guid { get; set; }` | `string` |
| `TsgcWSSTOMPActiveMQHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSSTOMPActiveMQHeartBeat_Options](../types/TsgcWSSTOMPActiveMQHeartBeat_Options.md) |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcWSSTOMPActiveMQClient_Options Options { get; set; }` | [TsgcWSSTOMPActiveMQClient_Options](../types/TsgcWSSTOMPActiveMQClient_Options.md) |
| `TsgcWSSTOMPActiveMQQueue_Options Queue { get; set; }` | [TsgcWSSTOMPActiveMQQueue_Options](../types/TsgcWSSTOMPActiveMQQueue_Options.md) |
| `string Version { get; }` | `string` |
| `TsgcWSSTOMPActiveMQVersions_Options Versions { get; set; }` | [TsgcWSSTOMPActiveMQVersions_Options](../types/TsgcWSSTOMPActiveMQVersions_Options.md) |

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
| `void Connect()` | `void` |
| `void Disconnect()` | `void` |
| `void NACK(string aId, string aTransaction)` | `void` |
| `void Ping()` | `void` |
| `void PublishEx(string aDestination, string aText, string aContentType)` | `void` |
| `void PublishQueue(string aQueue, string aText, string aContentType)` | `void` |
| `void PublishTopic(string aTopic, string aText, string aContentType)` | `void` |
| `void SubscribeEx(string aDestination, bool aDurable, bool aExclusive, int aACK)` | `void` |
| `void SubscribeQueue(string aQueue, bool aDurable, bool aExclusive, int aACK)` | `void` |
| `void SubscribeTopic(string aTopic, bool aDurable, bool aExclusive, int aACK)` | `void` |
| `void UnSubscribeEx(string aDestination)` | `void` |
| `void UnSubscribeQueue(string aQueue)` | `void` |
| `void UnSubscribeTopic(string aTopic)` | `void` |

