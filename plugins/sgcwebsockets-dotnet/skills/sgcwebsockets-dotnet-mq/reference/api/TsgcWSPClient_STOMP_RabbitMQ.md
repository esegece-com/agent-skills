# TsgcWSPClient_STOMP_RabbitMQ

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSSTOMPRabbitMQAuthentication_Options Authentication { get; set; }` | [TsgcWSSTOMPRabbitMQAuthentication_Options](../types/TsgcWSSTOMPRabbitMQAuthentication_Options.md) |
| `TsgcWSSTOMPRabbitMQBroker_Options BrokerOptions { get; set; }` | [TsgcWSSTOMPRabbitMQBroker_Options](../types/TsgcWSSTOMPRabbitMQBroker_Options.md) |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `string Guid { get; set; }` | `string` |
| `TsgcWSSTOMPRabbitMQHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSSTOMPRabbitMQHeartBeat_Options](../types/TsgcWSSTOMPRabbitMQHeartBeat_Options.md) |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcWSSTOMPRabbitMQClient_Options Options { get; set; }` | [TsgcWSSTOMPRabbitMQClient_Options](../types/TsgcWSSTOMPRabbitMQClient_Options.md) |
| `TsgcWSSTOMPRabbitMQQueue_Options Queue { get; set; }` | [TsgcWSSTOMPRabbitMQQueue_Options](../types/TsgcWSSTOMPRabbitMQQueue_Options.md) |
| `string Version { get; }` | `string` |
| `TsgcWSSTOMPRabbitMQVersions_Options Versions { get; set; }` | [TsgcWSSTOMPRabbitMQVersions_Options](../types/TsgcWSSTOMPRabbitMQVersions_Options.md) |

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
| `void PublishExchange(string aName, string aRoutingKey, string aText, string aContentType)` | `void` |
| `void PublishQueue(string aQueue, string aText, string aContentType)` | `void` |
| `void PublishQueueOutside(string aQueue, string aText, string aContentType)` | `void` |
| `void PublishTemporaryQueue(string aQueue, string aReplyTo, string aText, string aContentType)` | `void` |
| `void PublishTopic(string aTopic, string aText, string aContentType)` | `void` |
| `void SubscribeEx(string aDestination, bool aDurable, bool aAutoDelete, bool aExclusive, int aACK)` | `void` |
| `void SubscribeExchange(string aName, string aPattern, bool aDurable, bool aAutoDelete, bool aExclusive, int aACK)` | `void` |
| `void SubscribeQueue(string aQueue, bool aDurable, bool aAutoDelete, bool aExclusive, int aACK)` | `void` |
| `void SubscribeQueueOutside(string aQueue, bool aDurable, bool aAutoDelete, bool aExclusive, int aACK)` | `void` |
| `void SubscribeTemporaryQueue(string aQueue, string aReplyTo, bool aDurable, bool aAutoDelete, bool aExclusive, int aACK)` | `void` |
| `void SubscribeTopic(string aTopic, bool aDurable, bool aAutoDelete, bool aExclusive, int aACK)` | `void` |
| `void UnSubscribeEx(string aDestination)` | `void` |
| `void UnSubscribeExchange(string aName, string aPattern)` | `void` |
| `void UnSubscribeQueue(string aQueue)` | `void` |
| `void UnSubscribeQueueOutside(string aQueue)` | `void` |
| `void UnSubscribeTemporaryQueue(string aQueue)` | `void` |
| `void UnSubscribeTopic(string aTopic)` | `void` |

