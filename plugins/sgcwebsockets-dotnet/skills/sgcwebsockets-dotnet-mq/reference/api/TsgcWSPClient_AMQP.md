# TsgcWSPClient_AMQP

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

AMQP 0.

The **TsgcWSClient_AMQP** client implements the full **AMQP 0.9.1** protocol following the OASIS specification. The client supports Plain TCP and WebSocket connections, TLS (secure) connections are supported too.

### Connection

AMQP 0.9.1 protocol defines the concept of channels, which allows you to share a single socket connection with several virtual channels, the client implements an internal thread which reads the bytes received and dispatch every message to the correct channel (which already runs in its own thread), so, if you are running an AMQP connection with 5 channels, the client will run 6 threads (5 threads which handle the data of every channel and 1 thread which handles the data of the connection).

Before connecting to an AMQP server, configure the following properties of the AMQP protocol

- **AMQPOptions.Locale:** it's the message locale to use, it's a negotiated value, so can change when compared with the supported locales supported by the server. The default value is "en_US".
- **AMQPOptions.MaxChannels:** it's the maximum number of channels which can be opened, it's a negotiated value, so can change when compared with the server configuration. The default value is 65535.
- **AMQPOptions.MaxFrameSize:** it's the maximum size in bytes of the AMQP frame, it's a negotiated value, so can change when compared with the server configuration. The default value is 2147483647.
- **AMQPOptions.VirtualHost:** it's the name of the virtual host. The default value is "/".

The AMQP HeartBeat can be configured too before connecting to the server, you can enable or disable the use of heartbeats.

- **HeartBeat.Enabled:** set to true if the client supports HeartBeats.
- **HeartBeat.Interval:** the desired interval in seconds.

Once the AMQP client has been configured, attach to a TsgcWebSocketClient and now you can configure the server connection properties to connect to the AMQP Server.

Set the property value **Specifications.RFC6455** to false if using Plain TCP connection instead of WebSocket connection.

```csharp
    oAMQP = new TsgcWSPClient_AMQP();
    oAMQP.AMQPOptions.Locale = "en_US";
    oAMQP.AMQPOptions.MaxChannels = 100;
    oAMQP.AMQPOptions.MaxFrameSize = 16384;
    oAMQP.AMQPOptions.VirtualHost = "/";
    oAMQP.HeartBeat.Enabled = true;
    oAMQP.HeartBeat.Interval = 60;

    oClient = new TsgcWebSocketClient();
    oAMQP.Client = oClient;
    oClient.Specifications.RFC6455 = false;
    oClient.Host = "www.esegece.com";
    oClient.Port = 5672;
    oClient.Active = true;
```

### Channels

Once the AMQP client has connected, it can open the first channel.

```csharp
    oAMQP.OpenChannel("channel_name");
```

### Exchanges

When a Channel is opened, the client can declare new exchanges, verify that they exist... use the method **DeclareExchange** to declare a new exchange.

```csharp
    oAMQP.DeclareExchange("channel_name", "exchange_name");
```

### Queues

When a Channel is opened, the client can declare new queues, verify that they exist... use the method DeclareQueue to declare a new Queue. The queues are not provided by default by the server (unlike the exchanges), so it's always required to declare a new queue (unless a queue has been already created by another client).

```csharp
    oAMQP.DeclareQueue("channel_name", "queue_name");
```

### Binding Queues

Once the Exchanges and Queues are configured, you may need to bind queues to exchanges, this way the exchanges can know which messages will be dispatched to the queues.

AMQP Servers automatically bind the queues to "direct" exchange using the queue name as routing key. This allows you to send a message to a specific queue without the need to declare a binding (just calling PublishMessage method and passing the Exchange argument as empty value and the name of the queue in the RoutingKey argument).

```csharp
    oAMQP.BindQueue("channel_name", "queue_name", "exchange_name", "routing_key");
```

### Send Messages

Call the method **PublishMessage** to publish a new AMQP message. The method allows you to publish a **String** or **TStream** message.

```csharp
    oAMQP.PublishMessage("channel_name", "exchange_name", "routing_key", "Hello from sgcWebSockets!!!");
```

### Receive Messages

AMQP allows you to receive the messages in 2 modes:

- **Request by Client:** using the **GetMessage** method. If there aren't messages in the queue, the event **OnAMQPBasicGetEmpty** will be called.
- **Pushed by Server:** using the Consume method.

Request By Client

```csharp
    oAMQP.GetMessage("channel_name", "queue_name");

    private void OnAMQPGetOk(TObject Sender, string aChannel,
      TsgcAMQPFramePayload_Method_BasicGetOk aGetOk, TsgcAMQPMessageContent aContent)
    {
      DoLog("#AMQP_basic_GetOk: " + aChannel + " " + IntToStr(aGetOk.MessageCount) + " " + aContent.Body.AsString);
    }
```

Pushed By Server

```csharp
    oAMQP.Consume("channel_name", "queue_name");

    private void OnAMQPGetOk(TObject Sender, string aChannel,
      TsgcAMQPFramePayload_Method_BasicGetOk aGetOk, TsgcAMQPMessageContent aContent)
    {
      DoLog("#AMQP_basic_GetOk: " + aChannel + " " + IntToStr(aGetOk.MessageCount) + " " + aContent.Body.AsString);
    }
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcWSAMQP_Options AMQPOptions { get; set; }` | [TsgcWSAMQP_Options](../types/TsgcWSAMQP_Options.md) | Negotiated AMQP 0-9-1 connection-tune parameters sent to the broker in Connection.StartOk / Connection.TuneOk. |
| `TsgcWSAMQPAuthentication_Options Authentication { get; set; }` | [TsgcWSAMQPAuthentication_Options](../types/TsgcWSAMQPAuthentication_Options.md) | |
| `TsgcWSProtocol_Broker_Client Broker { get; set; }` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | Optional TsgcWSPClient_Broker that lets several subprotocols share a single WebSocket connection instead of each subprotocol owning its own Client. |
| `TsgcAMQPChannelThreads Channels { get; }` | [TsgcAMQPChannelThreads](../types/TsgcAMQPChannelThreads.md) | |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | References the TsgcWebSocketClient that carries AMQP 0-9-1 frames when connecting over WebSockets. |
| `string Guid { get; set; }` | `string` | Unique identifier that binds this subprotocol instance to its WebSocket or broker connection. |
| `TsgcWSAMQPHeartBeat_Options HeartBeat { get; set; }` | [TsgcWSAMQPHeartBeat_Options](../types/TsgcWSAMQPHeartBeat_Options.md) | Sends AMQP heartbeat frames periodically to keep the connection alive and to detect silent broker drops. |
| `string LastError { get; }` | `string` | |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) | |
| `string Protocol { get; }` | `string` | |
| `bool QueueMessages { get; set; }` | `bool` | |
| `string Version { get; }` | `string` | Read-only string with the sgcWebSockets build version of the AMQP subprotocol component. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnAMQPAuthentication` | [TsgcAMQPAuthenticationEvent](../types/TsgcAMQPAuthenticationEvent.md) | Lets the application choose the SASL mechanism and supply the credentials during the AMQP login. |
| `OnAMQPBasicCancelConsume` | [TsgcAMQPBasicCancelConsumeEvent](../types/TsgcAMQPBasicCancelConsumeEvent.md) | Fires when the server confirms that a consumer has been cancelled (basic.cancel-ok). |
| `OnAMQPBasicConsume` | [TsgcAMQPBasicConsumeEvent](../types/TsgcAMQPBasicConsumeEvent.md) | Fires when the server confirms that a consumer has been registered (basic.consume-ok). |
| `OnAMQPBasicDeliver` | [TsgcAMQPBasicDeliverEvent](../types/TsgcAMQPBasicDeliverEvent.md) | Fires when the broker pushes a message to an active consumer (basic.deliver). |
| `OnAMQPBasicGetEmpty` | [TsgcAMQPBasicGetEmptyEvent](../types/TsgcAMQPBasicGetEmptyEvent.md) | Fires when a synchronous basic.get finds the queue empty (basic.get-empty). |
| `OnAMQPBasicGetOk` | [TsgcAMQPBasicGetOkEvent](../types/TsgcAMQPBasicGetOkEvent.md) | Fires when a synchronous basic.get call returns a message (basic.get-ok). |
| `OnAMQPBasicQoS` | [TsgcAMQPBasicQoSEvent](../types/TsgcAMQPBasicQoSEvent.md) | Fires when the server confirms that a QoS prefetch setting has been applied (basic.qos-ok). |
| `OnAMQPBasicRecoverOk` | [TsgcAMQPBasicRecoverOkEvent](../types/TsgcAMQPBasicRecoverOkEvent.md) | Fires when the server confirms that unacknowledged messages have been redelivered (basic.recover-ok). |
| `OnAMQPBasicReturn` | [TsgcAMQPBasicReturnEvent](../types/TsgcAMQPBasicReturnEvent.md) | Fires when a published message is returned by the broker because it could not be routed (basic.return). |
| `OnAMQPChallenge` | [TsgcAMQPChallengeEvent](../types/TsgcAMQPChallengeEvent.md) | Fires when the broker sends a SASL challenge that the client must answer. |
| `OnAMQPChannelClose` | [TsgcAMQPChannelCloseEvent](../types/TsgcAMQPChannelCloseEvent.md) | Fires when a channel is closed by either peer (channel.close). |
| `OnAMQPChannelFlow` | [TsgcAMQPChannelFlowEvent](../types/TsgcAMQPChannelFlowEvent.md) | Fires when the peer asks to pause or resume content traffic on a channel (channel.flow). |
| `OnAMQPChannelOpen` | [TsgcAMQPChannelOpenEvent](../types/TsgcAMQPChannelOpenEvent.md) | Fires when the server confirms that a channel has been opened (channel.open-ok). |
| `OnAMQPConnect` | [TsgcAMQPConnectEvent](../types/TsgcAMQPConnectEvent.md) | Fires after the AMQP connection handshake completes successfully (connection.open-ok). |
| `OnAMQPDisconnect` | [TsgcAMQPDisconnectEvent](../types/TsgcAMQPDisconnectEvent.md) | Fires when the server or the client closes the AMQP connection (connection.close). |
| `OnAMQPException` | [TsgcAMQPExceptionEvent](../types/TsgcAMQPExceptionEvent.md) | Fires when an unhandled exception is raised inside the AMQP protocol or reader thread. |
| `OnAMQPExchangeDeclare` | [TsgcAMQPExchangeDeclareEvent](../types/TsgcAMQPExchangeDeclareEvent.md) | Fires when the server confirms that an exchange has been declared (exchange.declare-ok). |
| `OnAMQPExchangeDelete` | [TsgcAMQPExchangeDeleteEvent](../types/TsgcAMQPExchangeDeleteEvent.md) | Fires when the server confirms that an exchange has been deleted (exchange.delete-ok). |
| `OnAMQPHeartBeat` | [TsgcAMQPHeartBeatEvent](../types/TsgcAMQPHeartBeatEvent.md) | Fires every time a heartbeat frame is exchanged with the server. |
| `OnAMQPQueueBind` | [TsgcAMQPQueueBindEvent](../types/TsgcAMQPQueueBindEvent.md) | Fires when the server confirms that a queue has been bound to an exchange (queue.bind-ok). |
| `OnAMQPQueueDeclare` | [TsgcAMQPQueueDeclareEvent](../types/TsgcAMQPQueueDeclareEvent.md) | Fires when the server confirms that a queue has been declared (queue.declare-ok). |
| `OnAMQPQueueDelete` | [TsgcAMQPQueueDeleteEvent](../types/TsgcAMQPQueueDeleteEvent.md) | Fires when the server confirms that a queue has been deleted (queue.delete-ok). |
| `OnAMQPQueuePurge` | [TsgcAMQPQueuePurgeEvent](../types/TsgcAMQPQueuePurgeEvent.md) | Fires when the server confirms that a queue has been purged (queue.purge-ok). |
| `OnAMQPQueueUnBind` | [TsgcAMQPQueueUnBindEvent](../types/TsgcAMQPQueueUnBindEvent.md) | Fires when the server confirms that a queue has been unbound from an exchange (queue.unbind-ok). |
| `OnAMQPTransactionOk` | [TsgcAMQPTransactionOkEvent](../types/TsgcAMQPTransactionOkEvent.md) | Fires when the server acknowledges a transaction method: tx.select-ok, tx.commit-ok or tx.rollback-ok. |
| `OnBinary` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | |
| `OnConnect` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | |
| `OnDisconnect` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | |
| `OnError` | [TsgcWSErrorEvent](../types/esegece.sgcWebSockets.TsgcWSErrorEvent.md) | |
| `OnException` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | |
| `OnFragmented` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | |
| `OnMessage` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AckMessage(string aChannel, long aDeliveryTag, bool aMultiple)` | `void` | Acknowledges receipt of one or more delivered messages (basic.ack). |
| `void BindQueue(string aChannel, string aQueue, string aExchange, string aRoutingKey, bool aNoWait, string aArguments)` | `void` | Binds a queue to an exchange using a routing key (queue.bind). |
| `bool BindQueueEx(string aChannel, string aQueue, string aExchange, string aRoutingKey, bool aNoWait, int aTimeout, string aArguments)` | `bool` | Binds a queue to an exchange and waits for the broker confirmation, returning success as a Boolean. |
| `void CancelConsume(string aChannel, string aConsumerTag, bool aNoWait)` | `void` | Cancels a registered consumer (basic.cancel). |
| `bool CancelConsumeEx(string aChannel, string aConsumerTag, int aTimeout)` | `bool` | Cancels a consumer synchronously and returns True on basic.cancel-ok. |
| `void Close(int aReplyCode, string aReplyText, TsgcAMQPClass aFailClassId, TsgcAMQPMethod aFailMethodId)` | `void` | Closes the AMQP connection. Overloaded: clean close with no arguments, or explicit close passing reply-code/text/class/method. |
| `void Close()` | `void` | Closes the AMQP connection. Overloaded: clean close with no arguments, or explicit close passing reply-code/text/class/method. |
| `void CloseChannel(string aChannel, int aReplyCode, string aReplyText, TsgcAMQPClass aFailClassId, TsgcAMQPMethod aFailMethodId)` | `void` | Closes an AMQP channel (channel.close). |
| `bool CloseChannelEx(string aChannel, int aReplyCode, string aReplyText, TsgcAMQPClass aFailClassId, TsgcAMQPMethod aFailMethodId, int aTimeout)` | `bool` | Closes an AMQP channel synchronously and returns True when the broker acknowledged the close. |
| `bool CloseEx(int aReplyCode, string aReplyText, TsgcAMQPClass aFailClassId, TsgcAMQPMethod aFailMethodId)` | `bool` | Closes the AMQP connection synchronously and returns True when the broker acknowledged the close. |
| `void CommitTransaction(string aChannel)` | `void` | Commits the current transaction on a channel (tx.commit). |
| `bool CommitTransactionEx(string aChannel, int aTimeout)` | `bool` | Commits the transaction synchronously and returns True on tx.commit-ok. |
| `void Consume(string aChannel, string aQueue, string aConsumerTag, bool aNoLocal, bool aNoAck, bool aExclusive, bool aNoWait, string aArguments)` | `void` | Registers a consumer on a queue (basic.consume). |
| `bool ConsumeEx(string aChannel, string aQueue, string aConsumerTag, bool aNoLocal, bool aNoAck, bool aExclusive, int aTimeout, string aArguments)` | `bool` | Registers a consumer synchronously and returns True on basic.consume-ok. |
| `void DeclareExchange(string aChannel, string aExchange, string aExchangeType, bool aPassive, bool aDurable, bool aAutoDelete, bool aInternal, bool aNoWait, string aArguments)` | `void` | Declares an exchange on the broker (exchange.declare). |
| `bool DeclareExchangeEx(string aChannel, string aExchange, string aExchangeType, bool aPassive, bool aDurable, bool aAutoDelete, bool aInternal, bool aNoWait, int aTimeout, string aArguments)` | `bool` | Declares an exchange synchronously, waiting for exchange.declare-ok. |
| `void DeclareQueue(string aChannel, string aQueue, bool aPassive, bool aDurable, bool aExclusive, bool aAutoDelete, bool aNoWait, string aArguments)` | `void` | Declares a queue on the broker (queue.declare). |
| `bool DeclareQueueEx(string aChannel, string aQueue, bool aPassive, bool aDurable, bool aExclusive, bool aAutoDelete, bool aNoWait, int aTimeout, string aArguments)` | `bool` | Declares a queue synchronously, waiting for queue.declare-ok. |
| `void DeleteExchange(string aChannel, string aExchange, bool aIfUnused, bool aNoWait)` | `void` | Deletes an exchange (exchange.delete). |
| `bool DeleteExchangeEx(string aChannel, string aExchange, bool aIfUnused, bool aNoWait, int aTimeout)` | `bool` | Deletes an exchange synchronously and returns True on exchange.delete-ok. |
| `void DeleteQueue(string aChannel, string aQueue, bool aIfUnused, bool aIfEmpty, bool aNoWait)` | `void` | Deletes a queue (queue.delete). |
| `bool DeleteQueueEx(string aChannel, string aQueue, bool aIfUnused, bool aIfEmpty, bool aNoWait, int aTimeout)` | `bool` | Deletes a queue synchronously and returns True on queue.delete-ok. |
| `void DisableChannel(string aChannel)` | `void` | Pauses message flow on a channel (channel.flow active=false). |
| `bool DisableChannelEx(string aChannel, int aTimeout)` | `bool` | Pauses message flow on a channel synchronously and returns True on broker confirmation. |
| `void Dispose()` | `void` | |
| `void EnableChannel(string aChannel)` | `void` | Resumes message flow on a previously-paused channel (channel.flow active=true). |
| `bool EnableChannelEx(string aChannel, int aTimeout)` | `bool` | Resumes message flow on a channel synchronously and returns True on broker confirmation. |
| `void EnterCS()` | `void` | |
| `void GetMessage(string aChannel, string aQueue, bool aNoAck)` | `void` | |
| `bool GetMessageEx(string aChannel, string aQueue, int aTimeout)` | `bool` | |
| `void LeaveCS()` | `void` | |
| `void OpenChannel(string aChannel)` | `void` | Opens a new AMQP channel with the specified name (channel.open). |
| `bool OpenChannelEx(string aChannel, int aTimeout)` | `bool` | Opens a new AMQP channel synchronously, waiting for channel.open-ok. |
| `void PublishMessage(string aChannel, string aExchange, string aRoutingKey, string aMessage, bool aMandatory, bool aImmediate)` | `void` | Publishes a message to an exchange (basic.publish). Overloaded for string or stream bodies. |
| `void PublishMessage(string aChannel, string aExchange, string aRoutingKey, Stream aMessage, bool aMandatory, bool aImmediate)` | `void` | Publishes a message to an exchange (basic.publish). Overloaded for string or stream bodies. |
| `void PublishMessage(string aChannel, string aExchange, string aRoutingKey, TsgcAMQPBasicProperties aHeader, string aMessage, bool aMandatory, bool aImmediate)` | `void` | Publishes a message to an exchange (basic.publish). Overloaded for string or stream bodies. |
| `void PublishMessage(string aChannel, string aExchange, string aRoutingKey, TsgcAMQPBasicProperties aHeader, Stream aMessage, bool aMandatory, bool aImmediate)` | `void` | Publishes a message to an exchange (basic.publish). Overloaded for string or stream bodies. |
| `void PurgeQueue(string aChannel, string aQueue, bool aNoWait)` | `void` | Removes all pending messages from a queue (queue.purge). |
| `bool PurgeQueueEx(string aChannel, string aQueue, bool aNoWait, int aTimeout)` | `bool` | Purges a queue synchronously and returns True on queue.purge-ok. |
| `void QueueClear()` | `void` | |
| `void Recover(string aChannel, bool aRequeue)` | `void` | Asks the broker to redeliver all un-ACKed messages on the channel (basic.recover with synchronous reply). |
| `void RecoverAsync(string aChannel, bool aRequeue)` | `void` | Asynchronous redeliver-all request (basic.recover-async), no broker confirmation. |
| `bool RecoverEx(string aChannel, bool aRequeue, int aTimeout)` | `bool` | Synchronous redeliver-all request that returns True when the broker confirms the recover. |
| `void RejectMessage(string aChannel, long aDeliveryTag, bool aRequeue)` | `void` | Rejects a delivered message (basic.reject), optionally returning it to the queue. |
| `void RollbackTransaction(string aChannel)` | `void` | Rolls back the current transaction on a channel (tx.rollback). |
| `bool RollbackTransactionEx(string aChannel, int aTimeout)` | `bool` | Rolls back the transaction synchronously and returns True on tx.rollback-ok. |
| `void SelectTransaction(string aChannel)` | `void` | Starts a transaction on the channel (tx.select). |
| `bool SelectTransactionEx(string aChannel, int aTimeout)` | `bool` | Starts a transaction synchronously and returns True on tx.select-ok. |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` | |
| `void SetQoS(string aChannel, int aPrefetchSize, int aPrefetchCount, bool aGlobal)` | `void` | |
| `bool SetQoSEx(string aChannel, int aPrefetchSize, int aPrefetchCount, bool aGlobal, int aTimeout)` | `bool` | |
| `void UnBindQueue(string aChannel, string aQueue, string aExchange, string aRoutingKey, string aArguments)` | `void` | Removes a binding between a queue and an exchange (queue.unbind). |
| `bool UnBindQueueEx(string aChannel, string aQueue, string aExchange, string aRoutingKey, int aTimeout, string aArguments)` | `bool` | Removes a binding synchronously and returns True on queue.unbind-ok. |
| `void WriteData(string aText)` | `void` | Low-level method that writes raw data straight onto the underlying WebSocket transport. Overloaded for string or stream input. |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` | Low-level method that writes raw data straight onto the underlying WebSocket transport. Overloaded for string or stream input. |

## Method details

### AckMessage

Acknowledges receipt of one or more delivered messages (basic.ack).

```csharp
void AckMessage(string aChannel, long aDeliveryTag, bool aMultiple);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel that delivered the message. |
| `aDeliveryTag` | `long` | Server-assigned delivery tag identifying the message (received via OnAMQPBasicDeliver). |
| `aMultiple` | `bool` | When True, acknowledges all messages up to and including aDeliveryTag; when False, only the single message is acknowledged. |

**Remarks**

AckMessage is only required when the consumer was registered with no-ack set to False. The broker will redeliver any message for which no acknowledgement is received before the channel or connection closes.

### BindQueue

Binds a queue to an exchange using a routing key (queue.bind).

```csharp
void BindQueue(string aChannel, string aQueue, string aExchange, string aRoutingKey, bool aNoWait, string aArguments);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the bind is issued. |
| `aQueue` | `string` | Name of the queue to bind. |
| `aExchange` | `string` | Name of the exchange the queue will be bound to. |
| `aRoutingKey` | `string` | Routing key pattern used to match messages published to the exchange. |
| `aNoWait` | `bool` | When True the client does not wait for the broker to confirm the bind. |
| `aArguments` | `string` | Optional JSON-encoded field-table with additional binding arguments (for example headers-exchange selectors). |

**Remarks**

Fire-and-forget variant. The exchange and the queue must already exist on the broker, otherwise the channel is closed with an error. Use BindQueueEx when you need a synchronous confirmation.

### BindQueueEx

Binds a queue to an exchange and waits for the broker confirmation, returning success as a Boolean.

```csharp
bool BindQueueEx(string aChannel, string aQueue, string aExchange, string aRoutingKey, bool aNoWait, int aTimeout, string aArguments);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the bind is issued. |
| `aQueue` | `string` | Name of the queue to bind. |
| `aExchange` | `string` | Name of the exchange the queue will be bound to. |
| `aRoutingKey` | `string` | Routing key pattern used to match messages published to the exchange. |
| `aNoWait` | `bool` | When True the client does not wait for the broker to confirm the bind. |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for queue.bind-ok before returning False. |
| `aArguments` | `string` | Optional JSON-encoded field-table with additional binding arguments. |

**Returns:** True when the broker acknowledged the bind within aTimeout, False on timeout or error. (`bool`)

**Remarks**

Synchronous extended variant of BindQueue. Blocks until queue.bind-ok is received from the broker or aTimeout expires. Prefer this variant when the calling code needs to react to bind failures.

### CancelConsume

Cancels a registered consumer (basic.cancel).

```csharp
void CancelConsume(string aChannel, string aConsumerTag, bool aNoWait);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aConsumerTag` | `string` | Consumer identifier returned by Consume / ConsumeEx. |
| `aNoWait` | `bool` | When True the client does not wait for the broker to confirm the operation. |

**Remarks**

Stops the broker from sending further deliveries to the given consumer tag. Messages already in flight may still be delivered until the cancel is processed.

### CancelConsumeEx

Cancels a consumer synchronously and returns True on basic.cancel-ok.

```csharp
bool CancelConsumeEx(string aChannel, string aConsumerTag, int aTimeout);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aConsumerTag` | `string` | Consumer identifier returned by Consume / ConsumeEx. |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |

**Returns:** True when the broker acknowledged the cancel within aTimeout. (`bool`)

**Remarks**

Extended synchronous variant of CancelConsume. Blocks until the broker confirms the cancellation or until aTimeout expires.

### Close

Closes the AMQP connection. Overloaded: clean close with no arguments, or explicit close passing reply-code/text/class/method.

```csharp
void Close(int aReplyCode, string aReplyText, TsgcAMQPClass aFailClassId, TsgcAMQPMethod aFailMethodId);
void Close();
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aReplyCode` | `int` | AMQP reply-code returned to the broker (use 200 for a clean close). |
| `aReplyText` | `string` | Human-readable reply-text returned to the broker. |
| `aFailClassId` | `TsgcAMQPClass` | AMQP class-id of the offending method when closing after an error (`amqpClassNone` for a normal close). |
| `aFailMethodId` | `TsgcAMQPMethod` | AMQP method-id of the offending method when closing after an error (`amqpMethodNone` for a normal close). |

**Remarks**

Sends connection.close to the broker with the supplied reply code, reply text and optional offending class/method identifiers. Use this variant when the client has to report an error back to the broker.

Parameterless overload that performs a clean shutdown (reply-code 200, reply-text "OK"). This is the usual way of terminating an AMQP session.

### CloseChannel

Closes an AMQP channel (channel.close).

```csharp
void CloseChannel(string aChannel, int aReplyCode, string aReplyText, TsgcAMQPClass aFailClassId, TsgcAMQPMethod aFailMethodId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aReplyCode` | `int` | AMQP reply-code returned to the broker (use 200 for a clean close). |
| `aReplyText` | `string` | Human-readable reply-text returned to the broker. |
| `aFailClassId` | `TsgcAMQPClass` | AMQP class-id of the offending method when closing after an error (`amqpClassNone` for a normal close). |
| `aFailMethodId` | `TsgcAMQPMethod` | AMQP method-id of the offending method when closing after an error (`amqpMethodNone` for a normal close). |

**Remarks**

Sends channel.close to the broker with the supplied reply code/text and optional offending class/method identifiers. The channel can no longer be used after this call; open a new one if needed.

### CloseChannelEx

Closes an AMQP channel synchronously and returns True when the broker acknowledged the close.

```csharp
bool CloseChannelEx(string aChannel, int aReplyCode, string aReplyText, TsgcAMQPClass aFailClassId, TsgcAMQPMethod aFailMethodId, int aTimeout);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aReplyCode` | `int` | AMQP reply-code returned to the broker (use 200 for a clean close). |
| `aReplyText` | `string` | Human-readable reply-text returned to the broker. |
| `aFailClassId` | `TsgcAMQPClass` | AMQP class-id of the offending method when closing after an error (`amqpClassNone` for a normal close). |
| `aFailMethodId` | `TsgcAMQPMethod` | AMQP method-id of the offending method when closing after an error (`amqpMethodNone` for a normal close). |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |

**Returns:** True when the broker acknowledged the channel close within aTimeout, False otherwise. (`bool`)

**Remarks**

Extended synchronous variant of CloseChannel. Waits for channel.close-ok before returning or until aTimeout elapses.

### CloseEx

Closes the AMQP connection synchronously and returns True when the broker acknowledged the close.

```csharp
bool CloseEx(int aReplyCode, string aReplyText, TsgcAMQPClass aFailClassId, TsgcAMQPMethod aFailMethodId);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aReplyCode` | `int` | AMQP reply-code returned to the broker (use 200 for a clean close). |
| `aReplyText` | `string` | Human-readable reply-text returned to the broker. |
| `aFailClassId` | `TsgcAMQPClass` | AMQP class-id of the offending method when closing after an error (`amqpClassNone` for a normal close). |
| `aFailMethodId` | `TsgcAMQPMethod` | AMQP method-id of the offending method when closing after an error (`amqpMethodNone` for a normal close). |

**Returns:** True when the broker acknowledged the close, False on timeout or error. (`bool`)

**Remarks**

Extended variant of Close that waits for connection.close-ok before returning. Use when the calling code needs to be certain the close handshake completed before tearing down resources.

### CommitTransaction

Commits the current transaction on a channel (tx.commit).

```csharp
void CommitTransaction(string aChannel);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |

**Remarks**

Flushes all publications and acknowledgements queued since the last SelectTransaction to the broker atomically.

### CommitTransactionEx

Commits the transaction synchronously and returns True on tx.commit-ok.

```csharp
bool CommitTransactionEx(string aChannel, int aTimeout);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |

**Returns:** True when the broker confirmed the commit within aTimeout. (`bool`)

**Remarks**

Extended synchronous variant of CommitTransaction. Blocks until tx.commit-ok is received from the broker or aTimeout elapses.

### Consume

Registers a consumer on a queue (basic.consume).

```csharp
void Consume(string aChannel, string aQueue, string aConsumerTag, bool aNoLocal, bool aNoAck, bool aExclusive, bool aNoWait, string aArguments);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aQueue` | `string` | Name of the queue. |
| `aConsumerTag` | `string` | Consumer identifier returned by Consume / ConsumeEx. |
| `aNoLocal` | `bool` | When True the broker does not deliver messages published on the same connection to this consumer. |
| `aNoAck` | `bool` | When True deliveries are automatically acknowledged by the broker (fire-and-forget consume). |
| `aExclusive` | `bool` | When True the queue is restricted to the declaring connection and deleted on disconnect. |
| `aNoWait` | `bool` | When True the client does not wait for the broker to confirm the operation. |
| `aArguments` | `string` | Optional JSON-encoded field-table with additional arguments. |

**Remarks**

Starts a message flow from the named queue to the OnAMQPBasicDeliver event. When aConsumerTag is empty the broker assigns one automatically and returns it via OnAMQPBasicConsume.

### ConsumeEx

Registers a consumer synchronously and returns True on basic.consume-ok.

```csharp
bool ConsumeEx(string aChannel, string aQueue, string aConsumerTag, bool aNoLocal, bool aNoAck, bool aExclusive, int aTimeout, string aArguments);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aQueue` | `string` | Name of the queue. |
| `aConsumerTag` | `string` | Consumer identifier returned by Consume / ConsumeEx. |
| `aNoLocal` | `bool` | When True the broker does not deliver messages published on the same connection to this consumer. |
| `aNoAck` | `bool` | When True deliveries are automatically acknowledged by the broker (fire-and-forget consume). |
| `aExclusive` | `bool` | When True the queue is restricted to the declaring connection and deleted on disconnect. |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |
| `aArguments` | `string` | Optional JSON-encoded field-table with additional arguments. |

**Returns:** True when the broker confirmed the consumer registration within aTimeout. (`bool`)

**Remarks**

Extended synchronous variant of Consume. Waits for the broker to acknowledge the consumer before returning.

### DeclareExchange

Declares an exchange on the broker (exchange.declare).

```csharp
void DeclareExchange(string aChannel, string aExchange, string aExchangeType, bool aPassive, bool aDurable, bool aAutoDelete, bool aInternal, bool aNoWait, string aArguments);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aExchange` | `string` | Name of the exchange. |
| `aExchangeType` | `string` | Exchange type: `direct`, `topic`, `fanout` or `headers`. |
| `aPassive` | `bool` | When True the broker checks whether the object exists and raises an error if it does not, without creating it. |
| `aDurable` | `bool` | When True the object survives broker restarts. |
| `aAutoDelete` | `bool` | When True the object is deleted once the last client stops using it. |
| `aInternal` | `bool` | When True the exchange is reserved for broker-internal use and cannot receive direct publishes. |
| `aNoWait` | `bool` | When True the client does not wait for the broker to confirm the operation. |
| `aArguments` | `string` | Optional JSON-encoded field-table with additional arguments. |

**Remarks**

Creates the exchange if it does not exist, or validates its properties if it does. Supports all standard AMQP 0-9-1 exchange types (`direct`, `topic`, `fanout`, `headers`).

### DeclareExchangeEx

Declares an exchange synchronously, waiting for exchange.declare-ok.

```csharp
bool DeclareExchangeEx(string aChannel, string aExchange, string aExchangeType, bool aPassive, bool aDurable, bool aAutoDelete, bool aInternal, bool aNoWait, int aTimeout, string aArguments);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aExchange` | `string` | Name of the exchange. |
| `aExchangeType` | `string` | Exchange type: `direct`, `topic`, `fanout` or `headers`. |
| `aPassive` | `bool` | When True the broker checks whether the object exists and raises an error if it does not, without creating it. |
| `aDurable` | `bool` | When True the object survives broker restarts. |
| `aAutoDelete` | `bool` | When True the object is deleted once the last client stops using it. |
| `aInternal` | `bool` | When True the exchange is reserved for broker-internal use and cannot receive direct publishes. |
| `aNoWait` | `bool` | When True the client does not wait for the broker to confirm the operation. |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |
| `aArguments` | `string` | Optional JSON-encoded field-table with additional arguments. |

**Returns:** True when the broker acknowledged the exchange declaration within aTimeout. (`bool`)

**Remarks**

Extended synchronous variant of DeclareExchange. Returns True once the broker has acknowledged the declaration; returns False on timeout or declaration mismatch.

### DeclareQueue

Declares a queue on the broker (queue.declare).

```csharp
void DeclareQueue(string aChannel, string aQueue, bool aPassive, bool aDurable, bool aExclusive, bool aAutoDelete, bool aNoWait, string aArguments);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aQueue` | `string` | Name of the queue. |
| `aPassive` | `bool` | When True the broker checks whether the object exists and raises an error if it does not, without creating it. |
| `aDurable` | `bool` | When True the object survives broker restarts. |
| `aExclusive` | `bool` | When True the queue is restricted to the declaring connection and deleted on disconnect. |
| `aAutoDelete` | `bool` | When True the object is deleted once the last client stops using it. |
| `aNoWait` | `bool` | When True the client does not wait for the broker to confirm the operation. |
| `aArguments` | `string` | Optional JSON-encoded field-table with additional arguments. |

**Remarks**

Creates the queue if it does not exist, or validates its properties if it does. Combine aDurable/aExclusive/aAutoDelete to model transient, exclusive or persistent queues.

### DeclareQueueEx

Declares a queue synchronously, waiting for queue.declare-ok.

```csharp
bool DeclareQueueEx(string aChannel, string aQueue, bool aPassive, bool aDurable, bool aExclusive, bool aAutoDelete, bool aNoWait, int aTimeout, string aArguments);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aQueue` | `string` | Name of the queue. |
| `aPassive` | `bool` | When True the broker checks whether the object exists and raises an error if it does not, without creating it. |
| `aDurable` | `bool` | When True the object survives broker restarts. |
| `aExclusive` | `bool` | When True the queue is restricted to the declaring connection and deleted on disconnect. |
| `aAutoDelete` | `bool` | When True the object is deleted once the last client stops using it. |
| `aNoWait` | `bool` | When True the client does not wait for the broker to confirm the operation. |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |
| `aArguments` | `string` | Optional JSON-encoded field-table with additional arguments. |

**Returns:** True when the broker acknowledged the declaration within aTimeout. (`bool`)

**Remarks**

Extended synchronous variant of DeclareQueue. The queue.declare-ok frame also carries message-count/consumer-count which is reported through OnAMQPQueueDeclare.

### DeleteExchange

Deletes an exchange (exchange.delete).

```csharp
void DeleteExchange(string aChannel, string aExchange, bool aIfUnused, bool aNoWait);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aExchange` | `string` | Name of the exchange. |
| `aIfUnused` | `bool` | When True the operation proceeds only if the object has no bindings/consumers. |
| `aNoWait` | `bool` | When True the client does not wait for the broker to confirm the operation. |

**Remarks**

Removes the named exchange from the broker. When aIfUnused is True, the delete only succeeds if the exchange has no bindings, protecting against accidental data loss.

### DeleteExchangeEx

Deletes an exchange synchronously and returns True on exchange.delete-ok.

```csharp
bool DeleteExchangeEx(string aChannel, string aExchange, bool aIfUnused, bool aNoWait, int aTimeout);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aExchange` | `string` | Name of the exchange. |
| `aIfUnused` | `bool` | When True the operation proceeds only if the object has no bindings/consumers. |
| `aNoWait` | `bool` | When True the client does not wait for the broker to confirm the operation. |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |

**Returns:** True when the broker acknowledged the delete within aTimeout. (`bool`)

**Remarks**

Extended synchronous variant of DeleteExchange. Blocks until the broker confirms the delete or until aTimeout expires.

### DeleteQueue

Deletes a queue (queue.delete).

```csharp
void DeleteQueue(string aChannel, string aQueue, bool aIfUnused, bool aIfEmpty, bool aNoWait);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aQueue` | `string` | Name of the queue. |
| `aIfUnused` | `bool` | When True the operation proceeds only if the object has no bindings/consumers. |
| `aIfEmpty` | `bool` | When True the queue is deleted only if it contains no messages. |
| `aNoWait` | `bool` | When True the client does not wait for the broker to confirm the operation. |

**Remarks**

Removes the named queue and all pending messages. aIfUnused and aIfEmpty can be used to avoid destroying a queue that is still consumed or still has messages.

### DeleteQueueEx

Deletes a queue synchronously and returns True on queue.delete-ok.

```csharp
bool DeleteQueueEx(string aChannel, string aQueue, bool aIfUnused, bool aIfEmpty, bool aNoWait, int aTimeout);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aQueue` | `string` | Name of the queue. |
| `aIfUnused` | `bool` | When True the operation proceeds only if the object has no bindings/consumers. |
| `aIfEmpty` | `bool` | When True the queue is deleted only if it contains no messages. |
| `aNoWait` | `bool` | When True the client does not wait for the broker to confirm the operation. |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |

**Returns:** True when the broker acknowledged the delete within aTimeout. (`bool`)

**Remarks**

Extended synchronous variant of DeleteQueue. Returns only after the broker has acknowledged the delete or aTimeout has elapsed.

### DisableChannel

Pauses message flow on a channel (channel.flow active=false).

```csharp
void DisableChannel(string aChannel);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |

**Remarks**

Sends channel.flow to the broker with the active flag cleared, asking it to stop sending new deliveries on this channel. Use EnableChannel to resume.

### DisableChannelEx

Pauses message flow on a channel synchronously and returns True on broker confirmation.

```csharp
bool DisableChannelEx(string aChannel, int aTimeout);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |

**Returns:** True when the broker confirmed the flow change within aTimeout. (`bool`)

**Remarks**

Extended synchronous variant of DisableChannel. Waits for channel.flow-ok before returning.

### EnableChannel

Resumes message flow on a previously-paused channel (channel.flow active=true).

```csharp
void EnableChannel(string aChannel);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |

**Remarks**

Sends channel.flow to the broker with the active flag set, telling it to resume sending deliveries on this channel. Counterpart of DisableChannel.

### EnableChannelEx

Resumes message flow on a channel synchronously and returns True on broker confirmation.

```csharp
bool EnableChannelEx(string aChannel, int aTimeout);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |

**Returns:** True when the broker confirmed the flow change within aTimeout. (`bool`)

**Remarks**

Extended synchronous variant of EnableChannel. Blocks until the broker sends channel.flow-ok or until aTimeout expires.

### OpenChannel

Opens a new AMQP channel with the specified name (channel.open).

```csharp
void OpenChannel(string aChannel);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |

**Remarks**

A channel is a lightweight virtual connection multiplexed over the TCP/WebSocket link. All AMQP operations (declare, publish, consume…) run inside a channel. Channel names are local identifiers used by this component to refer to the underlying AMQP channel-id.

### OpenChannelEx

Opens a new AMQP channel synchronously, waiting for channel.open-ok.

```csharp
bool OpenChannelEx(string aChannel, int aTimeout);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |

**Returns:** True when the broker opened the channel within aTimeout, False on timeout. (`bool`)

**Remarks**

Extended synchronous variant of OpenChannel. Returns once the broker has confirmed the channel is open, or after aTimeout.

### PublishMessage

Publishes a message to an exchange (basic.publish). Overloaded for string or stream bodies.

```csharp
void PublishMessage(string aChannel, string aExchange, string aRoutingKey, string aMessage, bool aMandatory, bool aImmediate);
void PublishMessage(string aChannel, string aExchange, string aRoutingKey, Stream aMessage, bool aMandatory, bool aImmediate);
void PublishMessage(string aChannel, string aExchange, string aRoutingKey, TsgcAMQPBasicProperties aHeader, string aMessage, bool aMandatory, bool aImmediate);
void PublishMessage(string aChannel, string aExchange, string aRoutingKey, TsgcAMQPBasicProperties aHeader, Stream aMessage, bool aMandatory, bool aImmediate);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aExchange` | `string` | Name of the exchange. |
| `aRoutingKey` | `string` | Routing key used to match messages published to the exchange. |
| `aMessage` | `string` | Message body. |
| `aMandatory` | `bool` | When True the broker returns unroutable messages via basic.return instead of silently dropping them. |
| `aImmediate` | `bool` | When True the broker returns a message that cannot be immediately delivered to a consumer. |

**Remarks**

String-body overload. Sends aMessage as the payload, using default basic-properties (content-type and delivery-mode are unset).

Stream-body overload. Sends the entire content of aMessage as the payload; useful for binary or large bodies read from a file or memory stream.

### PurgeQueue

Removes all pending messages from a queue (queue.purge).

```csharp
void PurgeQueue(string aChannel, string aQueue, bool aNoWait);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aQueue` | `string` | Name of the queue. |
| `aNoWait` | `bool` | When True the client does not wait for the broker to confirm the operation. |

**Remarks**

Discards every ready message in the queue. Messages delivered but not yet acknowledged are not affected.

### PurgeQueueEx

Purges a queue synchronously and returns True on queue.purge-ok.

```csharp
bool PurgeQueueEx(string aChannel, string aQueue, bool aNoWait, int aTimeout);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aQueue` | `string` | Name of the queue. |
| `aNoWait` | `bool` | When True the client does not wait for the broker to confirm the operation. |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |

**Returns:** True when the broker acknowledged the purge within aTimeout. (`bool`)

**Remarks**

Extended synchronous variant of PurgeQueue. The OnAMQPQueuePurge event reports the number of messages removed by the broker.

### Recover

Asks the broker to redeliver all un-ACKed messages on the channel (basic.recover with synchronous reply).

```csharp
void Recover(string aChannel, bool aRequeue);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aRequeue` | `bool` | When True the broker puts the message/messages back on the queue; when False they are discarded or dead-lettered. |

**Remarks**

Triggers a basic.recover. When aRequeue is True the messages are returned to their original queue for redelivery to any consumer; when False they are redelivered to the same consumer. This overload waits for basic.recover-ok.

### RecoverAsync

Asynchronous redeliver-all request (basic.recover-async), no broker confirmation.

```csharp
void RecoverAsync(string aChannel, bool aRequeue);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aRequeue` | `bool` | When True the broker puts the message/messages back on the queue; when False they are discarded or dead-lettered. |

**Remarks**

Historic AMQP 0-9 fire-and-forget variant of basic.recover. Preserved for compatibility; most brokers prefer Recover / RecoverEx.

### RecoverEx

Synchronous redeliver-all request that returns True when the broker confirms the recover.

```csharp
bool RecoverEx(string aChannel, bool aRequeue, int aTimeout);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aRequeue` | `bool` | When True the broker puts the message/messages back on the queue; when False they are discarded or dead-lettered. |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |

**Returns:** True when the broker confirmed the recover within aTimeout. (`bool`)

**Remarks**

Extended synchronous variant of Recover. Blocks until basic.recover-ok is received or aTimeout expires.

### RejectMessage

Rejects a delivered message (basic.reject), optionally returning it to the queue.

```csharp
void RejectMessage(string aChannel, long aDeliveryTag, bool aRequeue);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aDeliveryTag` | `long` | Server-assigned delivery tag identifying the message (received via OnAMQPBasicDeliver). |
| `aRequeue` | `bool` | When True the broker puts the message/messages back on the queue; when False they are discarded or dead-lettered. |

**Remarks**

Use RejectMessage when the consumer cannot process the delivery. Rejecting with aRequeue set to False is the standard way to route a message to a dead-letter exchange configured on the queue.

### RollbackTransaction

Rolls back the current transaction on a channel (tx.rollback).

```csharp
void RollbackTransaction(string aChannel);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |

**Remarks**

Discards all publications and acknowledgements queued since the last SelectTransaction; the broker state is reverted as if they had never happened.

### RollbackTransactionEx

Rolls back the transaction synchronously and returns True on tx.rollback-ok.

```csharp
bool RollbackTransactionEx(string aChannel, int aTimeout);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |

**Returns:** True when the broker confirmed the rollback within aTimeout. (`bool`)

**Remarks**

Extended synchronous variant of RollbackTransaction. Waits for tx.rollback-ok before returning.

### SelectTransaction

Starts a transaction on the channel (tx.select).

```csharp
void SelectTransaction(string aChannel);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |

**Remarks**

Switches the channel to transactional mode. All publications and acknowledgements are then buffered on the broker until CommitTransaction or RollbackTransaction is issued.

### SelectTransactionEx

Starts a transaction synchronously and returns True on tx.select-ok.

```csharp
bool SelectTransactionEx(string aChannel, int aTimeout);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |

**Returns:** True when the broker confirmed the tx.select within aTimeout. (`bool`)

**Remarks**

Extended synchronous variant of SelectTransaction. Waits for tx.select-ok before returning.

### UnBindQueue

Removes a binding between a queue and an exchange (queue.unbind).

```csharp
void UnBindQueue(string aChannel, string aQueue, string aExchange, string aRoutingKey, string aArguments);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aQueue` | `string` | Name of the queue. |
| `aExchange` | `string` | Name of the exchange. |
| `aRoutingKey` | `string` | Routing key used to match messages published to the exchange. |
| `aArguments` | `string` | Optional JSON-encoded field-table with additional arguments. |

**Remarks**

Undoes a previous BindQueue call for the given routing key. The queue and exchange themselves are not affected, only the binding is removed.

### UnBindQueueEx

Removes a binding synchronously and returns True on queue.unbind-ok.

```csharp
bool UnBindQueueEx(string aChannel, string aQueue, string aExchange, string aRoutingKey, int aTimeout, string aArguments);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `string` | Name of the open AMQP channel on which the operation is issued. |
| `aQueue` | `string` | Name of the queue. |
| `aExchange` | `string` | Name of the exchange. |
| `aRoutingKey` | `string` | Routing key used to match messages published to the exchange. |
| `aTimeout` | `int` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |
| `aArguments` | `string` | Optional JSON-encoded field-table with additional arguments. |

**Returns:** True when the broker acknowledged the unbind within aTimeout. (`bool`)

**Remarks**

Extended synchronous variant of UnBindQueue. Waits for queue.unbind-ok or times out.

### WriteData

Low-level method that writes raw data straight onto the underlying WebSocket transport. Overloaded for string or stream input.

```csharp
void WriteData(string aText);
void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `string` | Raw text to write directly to the underlying WebSocket transport. |
| `aStream` | `Stream` | Stream whose contents are written directly to the underlying WebSocket transport. |
| `aSize` | `int` | Number of bytes to read from aStream; 0 means the full stream. |
| `aStreaming` | `TwsStreaming` | Streaming mode used to fragment large payloads into multiple WebSocket frames. |

**Remarks**

String overload. Sends aText as a single WebSocket text frame, bypassing the AMQP codec entirely. Intended for diagnostics and advanced integration scenarios.

Stream overload. Sends the bytes of aStream as one or more binary WebSocket frames according to aStreaming. Bypasses the AMQP codec — only useful for advanced low-level scenarios.

