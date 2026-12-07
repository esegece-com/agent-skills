# TsgcWSPClient_AMQP

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSAMQP_Options AMQPOptions { get; set; }` | [TsgcWSAMQP_Options](../types/TsgcWSAMQP_Options.md) |
| `TsgcWSAMQPAuthentication_Options Authentication { get; set; }` | [TsgcWSAMQPAuthentication_Options](../types/TsgcWSAMQPAuthentication_Options.md) |
| `TsgcWSProtocol_Broker_Client Broker { get; set; }` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) |
| `TsgcAMQPChannelThreads Channels { get; }` | [TsgcAMQPChannelThreads](../types/TsgcAMQPChannelThreads.md) |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `string Guid { get; set; }` | `string` |
| `TsgcWSAMQPHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSAMQPHeartBeat_Options](../types/TsgcWSAMQPHeartBeat_Options.md) |
| `string LastError { get; }` | `string` |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `string Protocol { get; }` | `string` |
| `bool QueueMessages { get; set; }` | `bool` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnAMQPAuthentication` | [TsgcAMQPAuthenticationEvent](../types/TsgcAMQPAuthenticationEvent.md) |
| `OnAMQPBasicCancelConsume` | [TsgcAMQPBasicCancelConsumeEvent](../types/TsgcAMQPBasicCancelConsumeEvent.md) |
| `OnAMQPBasicConsume` | [TsgcAMQPBasicConsumeEvent](../types/TsgcAMQPBasicConsumeEvent.md) |
| `OnAMQPBasicDeliver` | [TsgcAMQPBasicDeliverEvent](../types/TsgcAMQPBasicDeliverEvent.md) |
| `OnAMQPBasicGetEmpty` | [TsgcAMQPBasicGetEmptyEvent](../types/TsgcAMQPBasicGetEmptyEvent.md) |
| `OnAMQPBasicGetOk` | [TsgcAMQPBasicGetOkEvent](../types/TsgcAMQPBasicGetOkEvent.md) |
| `OnAMQPBasicQoS` | [TsgcAMQPBasicQoSEvent](../types/TsgcAMQPBasicQoSEvent.md) |
| `OnAMQPBasicRecoverOk` | [TsgcAMQPBasicRecoverOkEvent](../types/TsgcAMQPBasicRecoverOkEvent.md) |
| `OnAMQPBasicReturn` | [TsgcAMQPBasicReturnEvent](../types/TsgcAMQPBasicReturnEvent.md) |
| `OnAMQPChallenge` | [TsgcAMQPChallengeEvent](../types/TsgcAMQPChallengeEvent.md) |
| `OnAMQPChannelClose` | [TsgcAMQPChannelCloseEvent](../types/TsgcAMQPChannelCloseEvent.md) |
| `OnAMQPChannelFlow` | [TsgcAMQPChannelFlowEvent](../types/TsgcAMQPChannelFlowEvent.md) |
| `OnAMQPChannelOpen` | [TsgcAMQPChannelOpenEvent](../types/TsgcAMQPChannelOpenEvent.md) |
| `OnAMQPConnect` | [TsgcAMQPConnectEvent](../types/TsgcAMQPConnectEvent.md) |
| `OnAMQPDisconnect` | [TsgcAMQPDisconnectEvent](../types/TsgcAMQPDisconnectEvent.md) |
| `OnAMQPException` | [TsgcAMQPExceptionEvent](../types/TsgcAMQPExceptionEvent.md) |
| `OnAMQPExchangeDeclare` | [TsgcAMQPExchangeDeclareEvent](../types/TsgcAMQPExchangeDeclareEvent.md) |
| `OnAMQPExchangeDelete` | [TsgcAMQPExchangeDeleteEvent](../types/TsgcAMQPExchangeDeleteEvent.md) |
| `OnAMQPHeartBeat` | [TsgcAMQPHeartBeatEvent](../types/TsgcAMQPHeartBeatEvent.md) |
| `OnAMQPQueueBind` | [TsgcAMQPQueueBindEvent](../types/TsgcAMQPQueueBindEvent.md) |
| `OnAMQPQueueDeclare` | [TsgcAMQPQueueDeclareEvent](../types/TsgcAMQPQueueDeclareEvent.md) |
| `OnAMQPQueueDelete` | [TsgcAMQPQueueDeleteEvent](../types/TsgcAMQPQueueDeleteEvent.md) |
| `OnAMQPQueuePurge` | [TsgcAMQPQueuePurgeEvent](../types/TsgcAMQPQueuePurgeEvent.md) |
| `OnAMQPQueueUnBind` | [TsgcAMQPQueueUnBindEvent](../types/TsgcAMQPQueueUnBindEvent.md) |
| `OnAMQPTransactionOk` | [TsgcAMQPTransactionOkEvent](../types/TsgcAMQPTransactionOkEvent.md) |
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
| `void AckMessage(string aChannel, long aDeliveryTag, bool aMultiple)` | `void` |
| `void BindQueue(string aChannel, string aQueue, string aExchange, string aRoutingKey, bool aNoWait, string aArguments)` | `void` |
| `bool BindQueueEx(string aChannel, string aQueue, string aExchange, string aRoutingKey, bool aNoWait, int aTimeout, string aArguments)` | `bool` |
| `void CancelConsume(string aChannel, string aConsumerTag, bool aNoWait)` | `void` |
| `bool CancelConsumeEx(string aChannel, string aConsumerTag, int aTimeout)` | `bool` |
| `void Close(int aReplyCode, string aReplyText, TsgcAMQPClass aFailClassId, TsgcAMQPMethod aFailMethodId)` | `void` |
| `void Close()` | `void` |
| `void CloseChannel(string aChannel, int aReplyCode, string aReplyText, TsgcAMQPClass aFailClassId, TsgcAMQPMethod aFailMethodId)` | `void` |
| `bool CloseChannelEx(string aChannel, int aReplyCode, string aReplyText, TsgcAMQPClass aFailClassId, TsgcAMQPMethod aFailMethodId, int aTimeout)` | `bool` |
| `bool CloseEx(int aReplyCode, string aReplyText, TsgcAMQPClass aFailClassId, TsgcAMQPMethod aFailMethodId)` | `bool` |
| `void CommitTransaction(string aChannel)` | `void` |
| `bool CommitTransactionEx(string aChannel, int aTimeout)` | `bool` |
| `void Consume(string aChannel, string aQueue, string aConsumerTag, bool aNoLocal, bool aNoAck, bool aExclusive, bool aNoWait, string aArguments)` | `void` |
| `bool ConsumeEx(string aChannel, string aQueue, string aConsumerTag, bool aNoLocal, bool aNoAck, bool aExclusive, int aTimeout, string aArguments)` | `bool` |
| `void DeclareExchange(string aChannel, string aExchange, string aExchangeType, bool aPassive, bool aDurable, bool aAutoDelete, bool aInternal, bool aNoWait, string aArguments)` | `void` |
| `bool DeclareExchangeEx(string aChannel, string aExchange, string aExchangeType, bool aPassive, bool aDurable, bool aAutoDelete, bool aInternal, bool aNoWait, int aTimeout, string aArguments)` | `bool` |
| `void DeclareQueue(string aChannel, string aQueue, bool aPassive, bool aDurable, bool aExclusive, bool aAutoDelete, bool aNoWait, string aArguments)` | `void` |
| `bool DeclareQueueEx(string aChannel, string aQueue, bool aPassive, bool aDurable, bool aExclusive, bool aAutoDelete, bool aNoWait, int aTimeout, string aArguments)` | `bool` |
| `void DeleteExchange(string aChannel, string aExchange, bool aIfUnused, bool aNoWait)` | `void` |
| `bool DeleteExchangeEx(string aChannel, string aExchange, bool aIfUnused, bool aNoWait, int aTimeout)` | `bool` |
| `void DeleteQueue(string aChannel, string aQueue, bool aIfUnused, bool aIfEmpty, bool aNoWait)` | `void` |
| `bool DeleteQueueEx(string aChannel, string aQueue, bool aIfUnused, bool aIfEmpty, bool aNoWait, int aTimeout)` | `bool` |
| `void DisableChannel(string aChannel)` | `void` |
| `bool DisableChannelEx(string aChannel, int aTimeout)` | `bool` |
| `void Dispose()` | `void` |
| `void EnableChannel(string aChannel)` | `void` |
| `bool EnableChannelEx(string aChannel, int aTimeout)` | `bool` |
| `void EnterCS()` | `void` |
| `void GetMessage(string aChannel, string aQueue, bool aNoAck)` | `void` |
| `bool GetMessageEx(string aChannel, string aQueue, int aTimeout)` | `bool` |
| `void LeaveCS()` | `void` |
| `void OpenChannel(string aChannel)` | `void` |
| `bool OpenChannelEx(string aChannel, int aTimeout)` | `bool` |
| `void PublishMessage(string aChannel, string aExchange, string aRoutingKey, string aMessage, bool aMandatory, bool aImmediate)` | `void` |
| `void PublishMessage(string aChannel, string aExchange, string aRoutingKey, Stream aMessage, bool aMandatory, bool aImmediate)` | `void` |
| `void PublishMessage(string aChannel, string aExchange, string aRoutingKey, TsgcAMQPBasicProperties aHeader, string aMessage, bool aMandatory, bool aImmediate)` | `void` |
| `void PublishMessage(string aChannel, string aExchange, string aRoutingKey, TsgcAMQPBasicProperties aHeader, Stream aMessage, bool aMandatory, bool aImmediate)` | `void` |
| `void PurgeQueue(string aChannel, string aQueue, bool aNoWait)` | `void` |
| `bool PurgeQueueEx(string aChannel, string aQueue, bool aNoWait, int aTimeout)` | `bool` |
| `void QueueClear()` | `void` |
| `void Recover(string aChannel, bool aRequeue)` | `void` |
| `void RecoverAsync(string aChannel, bool aRequeue)` | `void` |
| `bool RecoverEx(string aChannel, bool aRequeue, int aTimeout)` | `bool` |
| `void RejectMessage(string aChannel, long aDeliveryTag, bool aRequeue)` | `void` |
| `void RollbackTransaction(string aChannel)` | `void` |
| `bool RollbackTransactionEx(string aChannel, int aTimeout)` | `bool` |
| `void SelectTransaction(string aChannel)` | `void` |
| `bool SelectTransactionEx(string aChannel, int aTimeout)` | `bool` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void SetQoS(string aChannel, int aPrefetchSize, int aPrefetchCount, bool aGlobal)` | `void` |
| `bool SetQoSEx(string aChannel, int aPrefetchSize, int aPrefetchCount, bool aGlobal, int aTimeout)` | `bool` |
| `void UnBindQueue(string aChannel, string aQueue, string aExchange, string aRoutingKey, string aArguments)` | `void` |
| `bool UnBindQueueEx(string aChannel, string aQueue, string aExchange, string aRoutingKey, int aTimeout, string aArguments)` | `bool` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

