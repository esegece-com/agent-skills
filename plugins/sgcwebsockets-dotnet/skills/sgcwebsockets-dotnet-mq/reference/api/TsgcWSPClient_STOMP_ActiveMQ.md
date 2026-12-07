# TsgcWSPClient_STOMP_ActiveMQ

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSActiveMQSTOMP_Options ActiveMQ_Options { get; set; }` | [TsgcWSActiveMQSTOMP_Options](../types/TsgcWSActiveMQSTOMP_Options.md) |
| `TsgcWSSTOMPAuthentication_Options Authentication { get; set; }` | [TsgcWSSTOMPAuthentication_Options](../types/TsgcWSSTOMPAuthentication_Options.md) |
| `TsgcWSProtocol_Broker_Client Broker { get; set; }` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) |
| `TsgcWSBrokerSTOMP_Options Broker_Options { get; set; }` | [TsgcWSBrokerSTOMP_Options](../types/TsgcWSBrokerSTOMP_Options.md) |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `List<string> ConnectHeaders { get; set; }` | `List<string>` |
| `string Guid { get; set; }` | `string` |
| `TsgcWSSTOMPHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSSTOMPHeartBeat_Options](../types/TsgcWSSTOMPHeartBeat_Options.md) |
| `string LastError { get; }` | `string` |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) |
| `string NegotiatedVersion { get; }` | `string` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `TsgcWSSTOMP_Options Options { get; set; }` | [TsgcWSSTOMP_Options](../types/TsgcWSSTOMP_Options.md) |
| `string Protocol { get; }` | `string` |
| `TsgcWSActiveMQSTOMP_Queue_Options Queue { get; set; }` | [TsgcWSActiveMQSTOMP_Queue_Options](../types/TsgcWSActiveMQSTOMP_Queue_Options.md) |
| `bool QueueMessages { get; set; }` | `bool` |
| `string Version { get; }` | `string` |
| `TsgcWSSTOMPVersion_Options Versions { get; set; }` | [TsgcWSSTOMPVersion_Options](../types/TsgcWSSTOMPVersion_Options.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnActiveMQConnected` | [TsgcWSActiveMQSTOMPConnectedEvent](../types/TsgcWSActiveMQSTOMPConnectedEvent.md) |
| `OnActiveMQDisconnected` | [TsgcWSActiveMQDisconnectedEvent](../types/TsgcWSActiveMQDisconnectedEvent.md) |
| `OnActiveMQError` | [TsgcWSActiveMQSTOMPErrorEvent](../types/TsgcWSActiveMQSTOMPErrorEvent.md) |
| `OnActiveMQMessage` | [TsgcWSActiveMQSTOMPMessageEvent](../types/TsgcWSActiveMQSTOMPMessageEvent.md) |
| `OnActiveMQPing` | [TsgcWSActiveMQPingEvent](../types/TsgcWSActiveMQPingEvent.md) |
| `OnActiveMQReceipt` | [TsgcWSActiveMQSTOMPReceiptEvent](../types/TsgcWSActiveMQSTOMPReceiptEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) |
| `OnSTOMPConnected` | [TsgcWSSTOMPConnectedEvent](../types/TsgcWSSTOMPConnectedEvent.md) |
| `OnSTOMPDisconnected` | [TsgcWSSTOMPDisconnectedEvent](../types/TsgcWSSTOMPDisconnectedEvent.md) |
| `OnSTOMPError` | [TsgcWSSTOMPErrorEvent](../types/TsgcWSSTOMPErrorEvent.md) |
| `OnSTOMPMessage` | [TsgcWSSTOMPMessageEvent](../types/TsgcWSSTOMPMessageEvent.md) |
| `OnSTOMPPing` | [TsgcWSSTOMPPingEvent](../types/TsgcWSSTOMPPingEvent.md) |
| `OnSTOMPReceipt` | [TsgcWSSTOMPReceiptEvent](../types/TsgcWSSTOMPReceiptEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void ACK(string aId, string aTransaction)` | `void` |
| `void ACKEx(string aId, string aSubscription, string aTransaction)` | `void` |
| `void AbortTransaction(string aTransaction)` | `void` |
| `void BeginTransaction(string aTransaction)` | `void` |
| `void CommitTransaction(string aTransaction)` | `void` |
| `void Disconnect(bool aGraceful)` | `void` |
| `void Dispose()` | `void` |
| `void EnterCS()` | `void` |
| `TsgcWSBrokerSTOMPSubscriptionItem GetSubscriptionById(string aId)` | [TsgcWSBrokerSTOMPSubscriptionItem](../types/TsgcWSBrokerSTOMPSubscriptionItem.md) |
| `TsgcWSBrokerSTOMPSubscriptionItem GetSubscriptionByName(string aName)` | [TsgcWSBrokerSTOMPSubscriptionItem](../types/TsgcWSBrokerSTOMPSubscriptionItem.md) |
| `void LeaveCS()` | `void` |
| `void NACK(string aId, string aTransaction)` | `void` |
| `void NACKEx(string aId, string aSubscription, string aTransaction)` | `void` |
| `void PublishEx(string aDestination, string aText, string aContentType, string aTransaction, TsgcWSActiveMQSTOMP_Message_Options aOptions)` | `void` |
| `void PublishQueue(string aQueue, string aText, string aContentType, string aTransaction, TsgcWSActiveMQSTOMP_Message_Options aOptions)` | `void` |
| `void PublishTopic(string aTopic, string aText, string aContentType, string aTransaction, TsgcWSActiveMQSTOMP_Message_Options aOptions)` | `void` |
| `void QueueClear()` | `void` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void SubscribeEx(string aDestination, bool aDurable, bool aExclusive, TsgcSTOMPACK aACK, TsgcWSActiveMQSTOMP_Queue_Options aOptions)` | `void` |
| `void SubscribeQueue(string aQueue, bool aDurable, bool aExclusive, TsgcSTOMPACK aACK, TsgcWSActiveMQSTOMP_Queue_Options aOptions)` | `void` |
| `void SubscribeTopic(string aTopic, bool aDurable, bool aExclusive, TsgcSTOMPACK aACK, TsgcWSActiveMQSTOMP_Queue_Options aOptions)` | `void` |
| `void UnSubscribeEx(string aDestination)` | `void` |
| `void UnSubscribeQueue(string aQueue)` | `void` |
| `void UnSubscribeTopic(string aTopic)` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

