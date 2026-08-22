# TsgcWSProtocol_AMQP_Client

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSAMQPClient_Options AMQPOptions { get; set; }` | [TsgcWSAMQPClient_Options](TsgcWSAMQPClient_Options.md) |
| `TsgcWSAMQPAuthentication_Options Authentication { get; set; }` | [TsgcWSAMQPAuthentication_Options](TsgcWSAMQPAuthentication_Options.md) |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](TsgcTCPComponent_Client.md) |
| `string Guid { get; set; }` | `string` |
| `TsgcWSAMQPHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSAMQPHeartBeat_Options](TsgcWSAMQPHeartBeat_Options.md) |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](TwsNotifyEvent.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnAMQPAuthentication` | [TsgcWSAMQPAuthenticationEvent](TsgcWSAMQPAuthenticationEvent.md) |
| `OnAMQPBasicCancelConsume` | [TsgcWSAMQPBasicCancelConsumeEvent](TsgcWSAMQPBasicCancelConsumeEvent.md) |
| `OnAMQPBasicConsume` | [TsgcWSAMQPBasicConsumeEvent](TsgcWSAMQPBasicConsumeEvent.md) |
| `OnAMQPBasicDeliver` | [TsgcWSAMQPBasicDeliverEvent](TsgcWSAMQPBasicDeliverEvent.md) |
| `OnAMQPBasicGetEmpty` | [TsgcWSAMQPBasicGetEmptyEvent](TsgcWSAMQPBasicGetEmptyEvent.md) |
| `OnAMQPBasicGetOk` | [TsgcWSAMQPBasicGetOkEvent](TsgcWSAMQPBasicGetOkEvent.md) |
| `OnAMQPBasicQoS` | [TsgcWSAMQPBasicQoSEvent](TsgcWSAMQPBasicQoSEvent.md) |
| `OnAMQPBasicRecoverOk` | [TsgcWSAMQPBasicRecoverOkEvent](TsgcWSAMQPBasicRecoverOkEvent.md) |
| `OnAMQPBasicReturn` | [TsgcWSAMQPBasicReturnEvent](TsgcWSAMQPBasicReturnEvent.md) |
| `OnAMQPChallenge` | [TsgcWSAMQPChallengeEvent](TsgcWSAMQPChallengeEvent.md) |
| `OnAMQPChannelClose` | [TsgcWSAMQPChannelCloseEvent](TsgcWSAMQPChannelCloseEvent.md) |
| `OnAMQPChannelFlow` | [TsgcWSAMQPChannelFlowEvent](TsgcWSAMQPChannelFlowEvent.md) |
| `OnAMQPChannelOpen` | [TsgcWSAMQPChannelOpenEvent](TsgcWSAMQPChannelOpenEvent.md) |
| `OnAMQPConnect` | [TsgcWSAMQPConnectEvent](TsgcWSAMQPConnectEvent.md) |
| `OnAMQPDisconnect` | [TsgcWSAMQPDisconnectEvent](TsgcWSAMQPDisconnectEvent.md) |
| `OnAMQPException` | [TsgcWSAMQPExceptionEvent](TsgcWSAMQPExceptionEvent.md) |
| `OnAMQPExchangeDeclare` | [TsgcWSAMQPExchangeDeclareEvent](TsgcWSAMQPExchangeDeclareEvent.md) |
| `OnAMQPExchangeDelete` | [TsgcWSAMQPExchangeDeleteEvent](TsgcWSAMQPExchangeDeleteEvent.md) |
| `OnAMQPHeartBeat` | [TsgcWSAMQPHeartBeatEvent](TsgcWSAMQPHeartBeatEvent.md) |
| `OnAMQPQueueBind` | [TsgcWSAMQPQueueBindEvent](TsgcWSAMQPQueueBindEvent.md) |
| `OnAMQPQueueDeclare` | [TsgcWSAMQPQueueDeclareEvent](TsgcWSAMQPQueueDeclareEvent.md) |
| `OnAMQPQueueDelete` | [TsgcWSAMQPQueueDeleteEvent](TsgcWSAMQPQueueDeleteEvent.md) |
| `OnAMQPQueuePurge` | [TsgcWSAMQPQueuePurgeEvent](TsgcWSAMQPQueuePurgeEvent.md) |
| `OnAMQPQueueUnBind` | [TsgcWSAMQPQueueUnBindEvent](TsgcWSAMQPQueueUnBindEvent.md) |
| `OnAMQPTransactionOk` | [TsgcWSAMQPTransactionOkEvent](TsgcWSAMQPTransactionOkEvent.md) |
| `OnBeforeHeartBeat` | [TsgcWSBeforeHeartBeatEvent](TsgcWSBeforeHeartBeatEvent.md) |
| `OnBinary` | [TsgcWSBinaryEvent](TsgcWSBinaryEvent.md) |
| `OnConnect` | [TsgcWSConnectEvent](TsgcWSConnectEvent.md) |
| `OnDisconnect` | [TsgcWSDisconnectEvent](TsgcWSDisconnectEvent.md) |
| `OnError` | [TsgcWSErrorEvent](TsgcWSErrorEvent.md) |
| `OnException` | [TsgcWSExceptionEvent](TsgcWSExceptionEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](TsgcWSHandshakeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](TsgcWSMessageEvent.md) |
| `OnRawMessage` | [TsgcWSP_OnRawMessage](TsgcWSP_OnRawMessage.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AckMessage(string Channel, ulong DeliveryTag, bool Multiple)` | `void` |
| `void BindQueue(string Channel, string Queue, string Exchange, string RoutingKey, bool NoWait, string Arguments)` | `void` |
| `bool BindQueueEx(string Channel, string Queue, string Exchange, string RoutingKey, bool NoWait, int Timeout, string Arguments)` | `bool` |
| `void CancelConsume(string Channel, string ConsumerTag, bool NoWait)` | `void` |
| `bool CancelConsumeEx(string Channel, string ConsumerTag, int Timeout)` | `bool` |
| `void Close(ushort ReplyCode, string ReplyText, TsgcAMQPClass FailClassId, TsgcAMQPMethod FailMethodId)` | `void` |
| `void CloseChannel(string Channel, ushort ReplyCode, string ReplyText, TsgcAMQPClass FailClassId, TsgcAMQPMethod FailMethodId)` | `void` |
| `bool CloseChannelEx(string Channel, ushort ReplyCode, string ReplyText, TsgcAMQPClass FailClassId, TsgcAMQPMethod FailMethodId, int Timeout)` | `bool` |
| `bool CloseEx(ushort ReplyCode, string ReplyText, TsgcAMQPClass FailClassId, TsgcAMQPMethod FailMethodId)` | `bool` |
| `void CommitTransaction(string Channel)` | `void` |
| `bool CommitTransactionEx(string Channel, int Timeout)` | `bool` |
| `void Consume(string Channel, string Queue, string ConsumerTag, bool NoLocal, bool NoAck, bool Exclusive, bool NoWait, string Arguments)` | `void` |
| `bool ConsumeEx(string Channel, string Queue, string ConsumerTag, bool NoLocal, bool NoAck, bool Exclusive, int Timeout, string Arguments)` | `bool` |
| `void DeclareExchange(string Channel, string Exchange, string ExchangeType, bool Passive, bool Durable, bool AutoDelete, bool Internal, bool NoWait, string Arguments)` | `void` |
| `bool DeclareExchangeEx(string Channel, string Exchange, string ExchangeType, bool Passive, bool Durable, bool AutoDelete, bool Internal, bool NoWait, int Timeout, string Arguments)` | `bool` |
| `void DeclareQueue(string Channel, string Queue, bool Passive, bool Durable, bool Exclusive, bool AutoDelete, bool NoWait, string Arguments)` | `void` |
| `bool DeclareQueueEx(string Channel, string Queue, bool Passive, bool Durable, bool Exclusive, bool AutoDelete, bool NoWait, int Timeout, string Arguments)` | `bool` |
| `void DeleteExchange(string Channel, string Exchange, bool IfUnused, bool NoWait)` | `void` |
| `bool DeleteExchangeEx(string Channel, string Exchange, bool IfUnused, bool NoWait, int Timeout)` | `bool` |
| `void DeleteQueue(string Channel, string Queue, bool IfUnused, bool IfEmpty, bool NoWait)` | `void` |
| `bool DeleteQueueEx(string Channel, string Queue, bool IfUnused, bool IfEmpty, bool NoWait, int Timeout)` | `bool` |
| `void DisableChannel(string Channel)` | `void` |
| `bool DisableChannelEx(string Channel, int Timeout)` | `bool` |
| `void EnableChannel(string Channel)` | `void` |
| `bool EnableChannelEx(string Channel, int Timeout)` | `bool` |
| `void GetMessage(string Channel, string Queue, bool NoAck)` | `void` |
| `bool GetMessageEx(string Channel, string Queue, int Timeout)` | `bool` |
| `void OpenChannel(string Channel)` | `void` |
| `bool OpenChannelEx(string Channel, int Timeout)` | `bool` |
| `void PublishMessage(string Channel, string Exchange, string RoutingKey, string Message, bool Mandatory, bool Immediate)` | `void` |
| `void PurgeQueue(string Channel, string Queue, bool NoWait)` | `void` |
| `bool PurgeQueueEx(string Channel, string Queue, bool NoWait, int Timeout)` | `bool` |
| `void Recover(string Channel, bool Requeue)` | `void` |
| `void RecoverAsync(string Channel, bool Requeue)` | `void` |
| `bool RecoverEx(string Channel, bool Requeue, int Timeout)` | `bool` |
| `void RejectMessage(string Channel, ulong DeliveryTag, bool Requeue)` | `void` |
| `void RollbackTransaction(string Channel)` | `void` |
| `bool RollbackTransactionEx(string Channel, int Timeout)` | `bool` |
| `void SelectTransaction(string Channel)` | `void` |
| `bool SelectTransactionEx(string Channel, int Timeout)` | `bool` |
| `void SetQoS(string Channel, uint PrefetchSize, ushort PrefetchCount, bool Global)` | `void` |
| `bool SetQoSEx(string Channel, uint PrefetchSize, ushort PrefetchCount, bool Global, int Timeout)` | `bool` |
| `void UnBindQueue(string Channel, string Queue, string Exchange, string RoutingKey, string Arguments)` | `void` |
| `bool UnBindQueueEx(string Channel, string Queue, string Exchange, string RoutingKey, int Timeout, string Arguments)` | `bool` |

