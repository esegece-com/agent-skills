# TsgcWSPClient_AMQP

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSAMQPClient_Options AMQPOptions { get; set; }` | [TsgcWSAMQPClient_Options](../types/TsgcWSAMQPClient_Options.md) |
| `TsgcWSAMQPAuthentication_Options Authentication { get; set; }` | [TsgcWSAMQPAuthentication_Options](../types/TsgcWSAMQPAuthentication_Options.md) |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `string Guid { get; set; }` | `string` |
| `TsgcWSAMQPHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSAMQPHeartBeat_Options](../types/TsgcWSAMQPHeartBeat_Options.md) |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnAMQPAuthentication` | [TsgcWSAMQPAuthenticationEvent](../types/TsgcWSAMQPAuthenticationEvent.md) |
| `OnAMQPBasicCancelConsume` | [TsgcWSAMQPBasicCancelConsumeEvent](../types/TsgcWSAMQPBasicCancelConsumeEvent.md) |
| `OnAMQPBasicConsume` | [TsgcWSAMQPBasicConsumeEvent](../types/TsgcWSAMQPBasicConsumeEvent.md) |
| `OnAMQPBasicDeliver` | [TsgcWSAMQPBasicDeliverEvent](../types/TsgcWSAMQPBasicDeliverEvent.md) |
| `OnAMQPBasicGetEmpty` | [TsgcWSAMQPBasicGetEmptyEvent](../types/TsgcWSAMQPBasicGetEmptyEvent.md) |
| `OnAMQPBasicGetOk` | [TsgcWSAMQPBasicGetOkEvent](../types/TsgcWSAMQPBasicGetOkEvent.md) |
| `OnAMQPBasicQoS` | [TsgcWSAMQPBasicQoSEvent](../types/TsgcWSAMQPBasicQoSEvent.md) |
| `OnAMQPBasicRecoverOk` | [TsgcWSAMQPBasicRecoverOkEvent](../types/TsgcWSAMQPBasicRecoverOkEvent.md) |
| `OnAMQPBasicReturn` | [TsgcWSAMQPBasicReturnEvent](../types/TsgcWSAMQPBasicReturnEvent.md) |
| `OnAMQPChallenge` | [TsgcWSAMQPChallengeEvent](../types/TsgcWSAMQPChallengeEvent.md) |
| `OnAMQPChannelClose` | [TsgcWSAMQPChannelCloseEvent](../types/TsgcWSAMQPChannelCloseEvent.md) |
| `OnAMQPChannelFlow` | [TsgcWSAMQPChannelFlowEvent](../types/TsgcWSAMQPChannelFlowEvent.md) |
| `OnAMQPChannelOpen` | [TsgcWSAMQPChannelOpenEvent](../types/TsgcWSAMQPChannelOpenEvent.md) |
| `OnAMQPConnect` | [TsgcWSAMQPConnectEvent](../types/TsgcWSAMQPConnectEvent.md) |
| `OnAMQPDisconnect` | [TsgcWSAMQPDisconnectEvent](../types/TsgcWSAMQPDisconnectEvent.md) |
| `OnAMQPException` | [TsgcWSAMQPExceptionEvent](../types/TsgcWSAMQPExceptionEvent.md) |
| `OnAMQPExchangeDeclare` | [TsgcWSAMQPExchangeDeclareEvent](../types/TsgcWSAMQPExchangeDeclareEvent.md) |
| `OnAMQPExchangeDelete` | [TsgcWSAMQPExchangeDeleteEvent](../types/TsgcWSAMQPExchangeDeleteEvent.md) |
| `OnAMQPHeartBeat` | [TsgcWSAMQPHeartBeatEvent](../types/TsgcWSAMQPHeartBeatEvent.md) |
| `OnAMQPQueueBind` | [TsgcWSAMQPQueueBindEvent](../types/TsgcWSAMQPQueueBindEvent.md) |
| `OnAMQPQueueDeclare` | [TsgcWSAMQPQueueDeclareEvent](../types/TsgcWSAMQPQueueDeclareEvent.md) |
| `OnAMQPQueueDelete` | [TsgcWSAMQPQueueDeleteEvent](../types/TsgcWSAMQPQueueDeleteEvent.md) |
| `OnAMQPQueuePurge` | [TsgcWSAMQPQueuePurgeEvent](../types/TsgcWSAMQPQueuePurgeEvent.md) |
| `OnAMQPQueueUnBind` | [TsgcWSAMQPQueueUnBindEvent](../types/TsgcWSAMQPQueueUnBindEvent.md) |
| `OnAMQPTransactionOk` | [TsgcWSAMQPTransactionOkEvent](../types/TsgcWSAMQPTransactionOkEvent.md) |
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

