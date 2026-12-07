# TsgcWSPClient_AMQP

unit: sgcWebSocket_Protocols
Edition: Standard

Add `sgcWebSocket_Protocols` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

```pascal
    oAMQP := TsgcWSPClient_AMQP.Create(nil);
    oAMQP.AMQPOptions.Locale := 'en_US';
    oAMQP.AMQPOptions.MaxChannels := 100;
    oAMQP.AMQPOptions.MaxFrameSize := 16384;
    oAMQP.AMQPOptions.VirtualHost := '/';
    oAMQP.HeartBeat.Enabled := true;
    oAMQP.HeartBeat.Interval := 60;

    oClient := TsgcWebSocketClient.Create(nil);
    oAMQP.Client := oClient;
    oClient.Specifications.RFC6455 := false;
    oClient.Host := 'www.esegece.com';
    oClient.Port := 5672;
    oClient.Active := True;
```

```cpp
    TsgcWSPClient_AMQP *oAMQP = new TsgcWSPClient_AMQP();
    oAMQP->AMQPOptions->Locale = "en_US";
    oAMQP->AMQPOptions->MaxChannels = 100;
    oAMQP->AMQPOptions->MaxFrameSize = 16384;
    oAMQP->AMQPOptions->VirtualHost = "/";
    oAMQP->HeartBeat->Enabled = true;
    oAMQP->HeartBeat->Interval = 60;

    TsgcWebSocketClient *oClient = new TsgcWebSocketClient();
    oAMQP->Client = oClient;
    oClient->Specifications->RFC6455 = false;
    oClient->Host = "www.esegece.com";
    oClient->Port = 5672;
    oClient->Active = true;
```

### Channels

Once the AMQP client has connected, it can open the first channel.

```pascal
    oAMQP.OpenChannel('channel_name');
```

```cpp
    oAMQP->OpenChannel("channel_name");
```

### Exchanges

When a Channel is opened, the client can declare new exchanges, verify that they exist... use the method **DeclareExchange** to declare a new exchange.

```pascal
    oAMQP.DeclareExchange('channel_name', 'exchange_name');
```

```cpp
    oAMQP->DeclareExchange("channel_name", "exchange_name");
```

### Queues

When a Channel is opened, the client can declare new queues, verify that they exist... use the method DeclareQueue to declare a new Queue. The queues are not provided by default by the server (unlike the exchanges), so it's always required to declare a new queue (unless a queue has been already created by another client).

```pascal
    oAMQP.DeclareQueue('channel_name', 'queue_name');
```

```cpp
    oAMQP->DeclareQueue("channel_name", "queue_name");
```

### Binding Queues

Once the Exchanges and Queues are configured, you may need to bind queues to exchanges, this way the exchanges can know which messages will be dispatched to the queues.

AMQP Servers automatically bind the queues to "direct" exchange using the queue name as routing key. This allows you to send a message to a specific queue without the need to declare a binding (just calling PublishMessage method and passing the Exchange argument as empty value and the name of the queue in the RoutingKey argument).

```pascal
    oAMQP.BindQueue('channel_name', 'queue_name', 'exchange_name', 'routing_key');
```

```cpp
    oAMQP->BindQueue("channel_name", "queue_name", "exchange_name", "routing_key");
```

### Send Messages

Call the method **PublishMessage** to publish a new AMQP message. The method allows you to publish a **String** or **TStream** message.

```pascal
    oAMQP.PublishMessage('channel_name', 'exchange_name', 'routing_key', 'Hello from sgcWebSockets!!!');
```

```cpp
    oAMQP->PublishMessage("channel_name", "exchange_name", "routing_key", "Hello from sgcWebSockets!!!");
```

### Receive Messages

AMQP allows you to receive the messages in 2 modes:

- **Request by Client:** using the **GetMessage** method. If there aren't messages in the queue, the event **OnAMQPBasicGetEmpty** will be called.
- **Pushed by Server:** using the Consume method.

Request By Client

```pascal
    oAMQP.GetMessage('channel_name', 'queue_name');

    procedure OnAMQPGetOk(Sender: TObject; const aChannel: string;
      const aGetOk: TsgcAMQPFramePayload_Method_BasicGetOk; const aContent: TsgcAMQPMessageContent)
    begin
      DoLog('#AMQP_basic_GetOk: ' + aChannel + ' ' + IntToStr(aGetOk.MessageCount) + ' ' + aContent.Body.AsString);
    end;
```

```cpp
    oAMQP->GetMessage("channel_name", "queue_name");

    void OnAMQPGetOk(TObject *Sender, const string aChannel,
      const TsgcAMQPFramePayload_Method_BasicGetOk *aGetOk, const TsgcAMQPMessageContent *aContent)
    {
      DoLog("#AMQP_basic_GetOk: " + aChannel + " " + IntToStr(aGetOk->MessageCount) + " " + aContent->Body->AsString);
    }
```

Pushed By Server

```pascal
    oAMQP.Consume('channel_name', 'queue_name');

    procedure OnAMQPGetOk(Sender: TObject; const aChannel, aConsumerTag: string)
    begin
      DoLog('#AMQP_basic_GetOk: ' + aChannel + ' ' + IntToStr(aGetOk.MessageCount) + ' ' + aContent.Body.AsString);
    end;
```

```cpp
    oAMQP->Consume("channel_name", "queue_name");

    void OnAMQPGetOk(TObject *Sender, const string aChannel,
      const TsgcAMQPFramePayload_Method_BasicGetOk *aGetOk, const TsgcAMQPMessageContent *aContent)
    {
      DoLog("#AMQP_basic_GetOk: " + aChannel + " " + IntToStr(aGetOk->MessageCount) + " " + aContent->Body->AsString);
    }
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `AMQPOptions: TsgcWSAMQP_Options` | [TsgcWSAMQP_Options](../types/TsgcWSAMQP_Options.md) | `__property TsgcWSAMQP_Options * AMQPOptions;` | Negotiated AMQP 0-9-1 connection-tune parameters sent to the broker in Connection.StartOk / Connection.TuneOk. |
| `HeartBeat: TsgcWSAMQPHeartBeat_Options` | [TsgcWSAMQPHeartBeat_Options](../types/TsgcWSAMQPHeartBeat_Options.md) | `__property TsgcWSAMQPHeartBeat_Options * HeartBeat;` | Sends AMQP heartbeat frames periodically to keep the connection alive and to detect silent broker drops. |
| `Client: TsgcWSComponent_WSClient` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) | `__property TsgcWSComponent_WSClient * Client;` | References the TsgcWebSocketClient that carries AMQP 0-9-1 frames when connecting over WebSockets. |
| `Broker: TsgcWSProtocol_Broker_Client` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) | `__property TsgcWSProtocol_Broker_Client * Broker;` | Optional TsgcWSPClient_Broker that lets several subprotocols share a single WebSocket connection instead of each subprotocol owning its own Client. |
| `Guid: String` | `String` | `__property UnicodeString Guid;` | Unique identifier that binds this subprotocol instance to its WebSocket or broker connection. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string with the sgcWebSockets build version of the AMQP subprotocol component. |
| `Channels: TsgcAMQPChannelThreads (read-only)` | [TsgcAMQPChannelThreads](../types/TsgcAMQPChannelThreads.md) | `__property TsgcAMQPChannelThreads * Channels /* read-only */;` |  |
| `Authentication: TsgcWSAMQPAuthentication_Options` | [TsgcWSAMQPAuthentication_Options](../types/TsgcWSAMQPAuthentication_Options.md) | `__property TsgcWSAMQPAuthentication_Options * Authentication;` |  |
| `Protocol: string (read-only)` | `string` | `__property UnicodeString Protocol /* read-only */;` |  |
| `MsgType: TwsProtocolMessage` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) | `__property TwsProtocolMessage MsgType;` |  |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |  |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnAMQPConnect: TsgcAMQPConnectEvent` | [TsgcAMQPConnectEvent](../types/TsgcAMQPConnectEvent.md) | `__property TsgcAMQPConnectEvent OnAMQPConnect;` | Fires after the AMQP connection handshake completes successfully (connection.open-ok). |
| `OnAMQPAuthentication: TsgcAMQPAuthenticationEvent` | [TsgcAMQPAuthenticationEvent](../types/TsgcAMQPAuthenticationEvent.md) | `__property TsgcAMQPAuthenticationEvent OnAMQPAuthentication;` | Lets the application choose the SASL mechanism and supply the credentials during the AMQP login. |
| `OnAMQPChallenge: TsgcAMQPChallengeEvent` | [TsgcAMQPChallengeEvent](../types/TsgcAMQPChallengeEvent.md) | `__property TsgcAMQPChallengeEvent OnAMQPChallenge;` | Fires when the broker sends a SASL challenge that the client must answer. |
| `OnAMQPHeartBeat: TsgcAMQPHeartBeatEvent` | [TsgcAMQPHeartBeatEvent](../types/TsgcAMQPHeartBeatEvent.md) | `__property TsgcAMQPHeartBeatEvent OnAMQPHeartBeat;` | Fires every time a heartbeat frame is exchanged with the server. |
| `OnAMQPChannelOpen: TsgcAMQPChannelOpenEvent` | [TsgcAMQPChannelOpenEvent](../types/TsgcAMQPChannelOpenEvent.md) | `__property TsgcAMQPChannelOpenEvent OnAMQPChannelOpen;` | Fires when the server confirms that a channel has been opened (channel.open-ok). |
| `OnAMQPChannelClose: TsgcAMQPChannelCloseEvent` | [TsgcAMQPChannelCloseEvent](../types/TsgcAMQPChannelCloseEvent.md) | `__property TsgcAMQPChannelCloseEvent OnAMQPChannelClose;` | Fires when a channel is closed by either peer (channel.close). |
| `OnAMQPChannelFlow: TsgcAMQPChannelFlowEvent` | [TsgcAMQPChannelFlowEvent](../types/TsgcAMQPChannelFlowEvent.md) | `__property TsgcAMQPChannelFlowEvent OnAMQPChannelFlow;` | Fires when the peer asks to pause or resume content traffic on a channel (channel.flow). |
| `OnAMQPExchangeDeclare: TsgcAMQPExchangeDeclareEvent` | [TsgcAMQPExchangeDeclareEvent](../types/TsgcAMQPExchangeDeclareEvent.md) | `__property TsgcAMQPExchangeDeclareEvent OnAMQPExchangeDeclare;` | Fires when the server confirms that an exchange has been declared (exchange.declare-ok). |
| `OnAMQPExchangeDelete: TsgcAMQPExchangeDeleteEvent` | [TsgcAMQPExchangeDeleteEvent](../types/TsgcAMQPExchangeDeleteEvent.md) | `__property TsgcAMQPExchangeDeleteEvent OnAMQPExchangeDelete;` | Fires when the server confirms that an exchange has been deleted (exchange.delete-ok). |
| `OnAMQPQueueDeclare: TsgcAMQPQueueDeclareEvent` | [TsgcAMQPQueueDeclareEvent](../types/TsgcAMQPQueueDeclareEvent.md) | `__property TsgcAMQPQueueDeclareEvent OnAMQPQueueDeclare;` | Fires when the server confirms that a queue has been declared (queue.declare-ok). |
| `OnAMQPQueueBind: TsgcAMQPQueueBindEvent` | [TsgcAMQPQueueBindEvent](../types/TsgcAMQPQueueBindEvent.md) | `__property TsgcAMQPQueueBindEvent OnAMQPQueueBind;` | Fires when the server confirms that a queue has been bound to an exchange (queue.bind-ok). |
| `OnAMQPQueueUnBind: TsgcAMQPQueueUnBindEvent` | [TsgcAMQPQueueUnBindEvent](../types/TsgcAMQPQueueUnBindEvent.md) | `__property TsgcAMQPQueueUnBindEvent OnAMQPQueueUnBind;` | Fires when the server confirms that a queue has been unbound from an exchange (queue.unbind-ok). |
| `OnAMQPQueuePurge: TsgcAMQPQueuePurgeEvent` | [TsgcAMQPQueuePurgeEvent](../types/TsgcAMQPQueuePurgeEvent.md) | `__property TsgcAMQPQueuePurgeEvent OnAMQPQueuePurge;` | Fires when the server confirms that a queue has been purged (queue.purge-ok). |
| `OnAMQPQueueDelete: TsgcAMQPQueueDeleteEvent` | [TsgcAMQPQueueDeleteEvent](../types/TsgcAMQPQueueDeleteEvent.md) | `__property TsgcAMQPQueueDeleteEvent OnAMQPQueueDelete;` | Fires when the server confirms that a queue has been deleted (queue.delete-ok). |
| `OnAMQPBasicQoS: TsgcAMQPBasicQoSEvent` | [TsgcAMQPBasicQoSEvent](../types/TsgcAMQPBasicQoSEvent.md) | `__property TsgcAMQPBasicQoSEvent OnAMQPBasicQoS;` | Fires when the server confirms that a QoS prefetch setting has been applied (basic.qos-ok). |
| `OnAMQPBasicConsume: TsgcAMQPBasicConsumeEvent` | [TsgcAMQPBasicConsumeEvent](../types/TsgcAMQPBasicConsumeEvent.md) | `__property TsgcAMQPBasicConsumeEvent OnAMQPBasicConsume;` | Fires when the server confirms that a consumer has been registered (basic.consume-ok). |
| `OnAMQPBasicCancelConsume: TsgcAMQPBasicCancelConsumeEvent` | [TsgcAMQPBasicCancelConsumeEvent](../types/TsgcAMQPBasicCancelConsumeEvent.md) | `__property TsgcAMQPBasicCancelConsumeEvent OnAMQPBasicCancelConsume;` | Fires when the server confirms that a consumer has been cancelled (basic.cancel-ok). |
| `OnAMQPBasicReturn: TsgcAMQPBasicReturnEvent` | [TsgcAMQPBasicReturnEvent](../types/TsgcAMQPBasicReturnEvent.md) | `__property TsgcAMQPBasicReturnEvent OnAMQPBasicReturn;` | Fires when a published message is returned by the broker because it could not be routed (basic.return). |
| `OnAMQPBasicDeliver: TsgcAMQPBasicDeliverEvent` | [TsgcAMQPBasicDeliverEvent](../types/TsgcAMQPBasicDeliverEvent.md) | `__property TsgcAMQPBasicDeliverEvent OnAMQPBasicDeliver;` | Fires when the broker pushes a message to an active consumer (basic.deliver). |
| `OnAMQPBasicGetOk: TsgcAMQPBasicGetOkEvent` | [TsgcAMQPBasicGetOkEvent](../types/TsgcAMQPBasicGetOkEvent.md) | `__property TsgcAMQPBasicGetOkEvent OnAMQPBasicGetOk;` | Fires when a synchronous basic.get call returns a message (basic.get-ok). |
| `OnAMQPBasicGetEmpty: TsgcAMQPBasicGetEmptyEvent` | [TsgcAMQPBasicGetEmptyEvent](../types/TsgcAMQPBasicGetEmptyEvent.md) | `__property TsgcAMQPBasicGetEmptyEvent OnAMQPBasicGetEmpty;` | Fires when a synchronous basic.get finds the queue empty (basic.get-empty). |
| `OnAMQPBasicRecoverOk: TsgcAMQPBasicRecoverOkEvent` | [TsgcAMQPBasicRecoverOkEvent](../types/TsgcAMQPBasicRecoverOkEvent.md) | `__property TsgcAMQPBasicRecoverOkEvent OnAMQPBasicRecoverOk;` | Fires when the server confirms that unacknowledged messages have been redelivered (basic.recover-ok). |
| `OnAMQPTransactionOk: TsgcAMQPTransactionOkEvent` | [TsgcAMQPTransactionOkEvent](../types/TsgcAMQPTransactionOkEvent.md) | `__property TsgcAMQPTransactionOkEvent OnAMQPTransactionOk;` | Fires when the server acknowledges a transaction method: tx.select-ok, tx.commit-ok or tx.rollback-ok. |
| `OnAMQPDisconnect: TsgcAMQPDisconnectEvent` | [TsgcAMQPDisconnectEvent](../types/TsgcAMQPDisconnectEvent.md) | `__property TsgcAMQPDisconnectEvent OnAMQPDisconnect;` | Fires when the server or the client closes the AMQP connection (connection.close). |
| `OnAMQPException: TsgcAMQPExceptionEvent` | [TsgcAMQPExceptionEvent](../types/TsgcAMQPExceptionEvent.md) | `__property TsgcAMQPExceptionEvent OnAMQPException;` | Fires when an unhandled exception is raised inside the AMQP protocol or reader thread. |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` |  |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` |  |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` |  |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` |  |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` |  |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` |  |
| `OnException: TsgcExceptionEvent` | [TsgcExceptionEvent](../types/TsgcExceptionEvent.md) | `__property TsgcExceptionEvent OnException;` |  |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |  |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |  |

## Methods

Delphi

```pascal
procedure Close(aReplyCode: Word; const aReplyText: string; aFailClassId: TsgcAMQPClass = amqpClassNone; aFailMethodId: TsgcAMQPMethod = amqpMethodNone);
function CloseEx(aReplyCode: Word; const aReplyText: string; aFailClassId: TsgcAMQPClass = amqpClassNone; aFailMethodId: TsgcAMQPMethod = amqpMethodNone): Boolean;
procedure Close;
procedure OpenChannel(const aChannel: string);
function OpenChannelEx(const aChannel: string; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT): Boolean;
procedure CloseChannel(const aChannel: string; aReplyCode: Word = 0; const aReplyText: string = ''; aFailClassId: TsgcAMQPClass = amqpClassNone; aFailMethodId: TsgcAMQPMethod = amqpMethodNone);
function CloseChannelEx(const aChannel: string; aReplyCode: Word = 0; const aReplyText: string = ''; aFailClassId: TsgcAMQPClass = amqpClassNone; aFailMethodId: TsgcAMQPMethod = amqpMethodNone; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT): Boolean;
procedure EnableChannel(const aChannel: string);
function EnableChannelEx(const aChannel: string; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT): Boolean;
procedure DisableChannel(const aChannel: string);
function DisableChannelEx(const aChannel: string; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT): Boolean;
procedure DeclareExchange(const aChannel, aExchange: string; const aExchangeType: string = 'direct'; aPassive: Boolean = false; aDurable: Boolean = false; aAutoDelete: Boolean = false; aInternal: Boolean = false; aNoWait: Boolean = false; const aArguments: string = '');
function DeclareExchangeEx(const aChannel, aExchange: string; const aExchangeType: string = 'direct'; aPassive: Boolean = false; aDurable: Boolean = false; aAutoDelete: Boolean = false; aInternal: Boolean = false; aNoWait: Boolean = false; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT; const aArguments: string = ''): Boolean;
procedure DeleteExchange(const aChannel, aExchange: string; aIfUnused: Boolean = false; aNoWait: Boolean = false);
function DeleteExchangeEx(const aChannel, aExchange: string; aIfUnused: Boolean = false; aNoWait: Boolean = false; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT): Boolean;
procedure DeclareQueue(const aChannel, aQueue: string; aPassive: Boolean = false; aDurable: Boolean = false; aExclusive: Boolean = false; aAutoDelete: Boolean = false; aNoWait: Boolean = false; const aArguments: string = '');
function DeclareQueueEx(const aChannel, aQueue: string; aPassive: Boolean = false; aDurable: Boolean = false; aExclusive: Boolean = false; aAutoDelete: Boolean = false; aNoWait: Boolean = false; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT; const aArguments: string = ''): Boolean;
procedure BindQueue(const aChannel, aQueue, aExchange, aRoutingKey: string; aNoWait: Boolean = false; const aArguments: string = '');
function BindQueueEx(const aChannel, aQueue, aExchange, aRoutingKey: string; aNoWait: Boolean = false; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT; const aArguments: string = ''): Boolean;
procedure UnBindQueue(const aChannel, aQueue, aExchange, aRoutingKey: string; const aArguments: string = '');
function UnBindQueueEx(const aChannel, aQueue, aExchange, aRoutingKey: string; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT; const aArguments: string = ''): Boolean;
procedure PurgeQueue(const aChannel, aQueue: string; aNoWait: Boolean = false);
function PurgeQueueEx(const aChannel, aQueue: string; aNoWait: Boolean = false; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT): Boolean;
procedure DeleteQueue(const aChannel, aQueue: string; aIfUnused: Boolean = false; aIfEmpty: Boolean = false; aNoWait: Boolean = false);
function DeleteQueueEx(const aChannel, aQueue: string; aIfUnused: Boolean = false; aIfEmpty: Boolean = false; aNoWait: Boolean = false; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT): Boolean;
procedure SetQoS(const aChannel: string; aPrefetchSize: Cardinal = 0; aPrefetchCount: Word = 0; aGlobal: Boolean = false);
function SetQoSEx(const aChannel: string; aPrefetchSize: Cardinal = 0; aPrefetchCount: Word = 0; aGlobal: Boolean = false; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT): Boolean;
procedure Consume(const aChannel, aQueue: string; const aConsumerTag: string = ''; aNoLocal: Boolean = false; aNoAck: Boolean = false; aExclusive: Boolean = false; aNoWait: Boolean = false; const aArguments: string = '');
function ConsumeEx(const aChannel, aQueue: string; const aConsumerTag: string = ''; aNoLocal: Boolean = false; aNoAck: Boolean = false; aExclusive: Boolean = false; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT; const aArguments: string = ''): Boolean;
procedure CancelConsume(const aChannel, aConsumerTag: string; aNoWait: Boolean = false);
function CancelConsumeEx(const aChannel, aConsumerTag: string; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT): Boolean;
procedure PublishMessage(const aChannel, aExchange, aRoutingKey, aMessage: string; aMandatory: Boolean = false; aImmediate: Boolean = false);
procedure PublishMessage(const aChannel, aExchange, aRoutingKey: string; aMessage: TStream; aMandatory: Boolean = false; aImmediate: Boolean = false);
procedure PublishMessage(const aChannel, aExchange, aRoutingKey: string; const aHeader: TsgcAMQPBasicProperties; const aMessage: string; aMandatory: Boolean = false; aImmediate: Boolean = false);
procedure PublishMessage(const aChannel, aExchange, aRoutingKey: string; const aHeader: TsgcAMQPBasicProperties; const aMessage: TStream; aMandatory: Boolean = false; aImmediate: Boolean = false);
procedure GetMessage(const aChannel, aQueue: string; aNoAck: Boolean = false);
function GetMessageEx(const aChannel, aQueue: string; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT): Boolean;
procedure AckMessage(const aChannel: string; aDeliveryTag: UInt64; aMultiple: Boolean = false);
procedure RejectMessage(const aChannel: string; aDeliveryTag: UInt64; aRequeue: Boolean = false);
procedure RecoverAsync(const aChannel: string; aRequeue: Boolean = false);
procedure Recover(const aChannel: string; aRequeue: Boolean = false);
function RecoverEx(const aChannel: string; aRequeue: Boolean = false; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT): Boolean;
procedure SelectTransaction(const aChannel: string);
function SelectTransactionEx(const aChannel: string; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT): Boolean;
procedure CommitTransaction(const aChannel: string);
function CommitTransactionEx(const aChannel: string; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT): Boolean;
procedure RollbackTransaction(const aChannel: string);
function RollbackTransactionEx(const aChannel: string; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT): Boolean;
procedure WriteData(const aText: String);
procedure WriteData(aStream: TStream; aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
procedure BeforeDestruction;
procedure EnterCS;
procedure LeaveCS;
procedure QueueClear;
```

C++Builder

```cpp
void __fastcall Close(unsigned short aReplyCode, const UnicodeString aReplyText, TsgcAMQPClass aFailClassId = amqpClassNone, TsgcAMQPMethod aFailMethodId = amqpMethodNone);
bool __fastcall CloseEx(unsigned short aReplyCode, const UnicodeString aReplyText, TsgcAMQPClass aFailClassId = amqpClassNone, TsgcAMQPMethod aFailMethodId = amqpMethodNone);
void __fastcall Close();
void __fastcall OpenChannel(const UnicodeString aChannel);
bool __fastcall OpenChannelEx(const UnicodeString aChannel, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT);
void __fastcall CloseChannel(const UnicodeString aChannel, unsigned short aReplyCode = 0, const UnicodeString aReplyText = '', TsgcAMQPClass aFailClassId = amqpClassNone, TsgcAMQPMethod aFailMethodId = amqpMethodNone);
bool __fastcall CloseChannelEx(const UnicodeString aChannel, unsigned short aReplyCode = 0, const UnicodeString aReplyText = '', TsgcAMQPClass aFailClassId = amqpClassNone, TsgcAMQPMethod aFailMethodId = amqpMethodNone, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT);
void __fastcall EnableChannel(const UnicodeString aChannel);
bool __fastcall EnableChannelEx(const UnicodeString aChannel, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT);
void __fastcall DisableChannel(const UnicodeString aChannel);
bool __fastcall DisableChannelEx(const UnicodeString aChannel, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT);
void __fastcall DeclareExchange(const UnicodeString aChannel, const UnicodeString aExchange, const UnicodeString aExchangeType = 'direct', bool aPassive = false, bool aDurable = false, bool aAutoDelete = false, bool aInternal = false, bool aNoWait = false, const UnicodeString aArguments = '');
bool __fastcall DeclareExchangeEx(const UnicodeString aChannel, const UnicodeString aExchange, const UnicodeString aExchangeType = 'direct', bool aPassive = false, bool aDurable = false, bool aAutoDelete = false, bool aInternal = false, bool aNoWait = false, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT, const UnicodeString aArguments = '');
void __fastcall DeleteExchange(const UnicodeString aChannel, const UnicodeString aExchange, bool aIfUnused = false, bool aNoWait = false);
bool __fastcall DeleteExchangeEx(const UnicodeString aChannel, const UnicodeString aExchange, bool aIfUnused = false, bool aNoWait = false, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT);
void __fastcall DeclareQueue(const UnicodeString aChannel, const UnicodeString aQueue, bool aPassive = false, bool aDurable = false, bool aExclusive = false, bool aAutoDelete = false, bool aNoWait = false, const UnicodeString aArguments = '');
bool __fastcall DeclareQueueEx(const UnicodeString aChannel, const UnicodeString aQueue, bool aPassive = false, bool aDurable = false, bool aExclusive = false, bool aAutoDelete = false, bool aNoWait = false, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT, const UnicodeString aArguments = '');
void __fastcall BindQueue(const UnicodeString aChannel, const UnicodeString aQueue, const UnicodeString aExchange, const UnicodeString aRoutingKey, bool aNoWait = false, const UnicodeString aArguments = '');
bool __fastcall BindQueueEx(const UnicodeString aChannel, const UnicodeString aQueue, const UnicodeString aExchange, const UnicodeString aRoutingKey, bool aNoWait = false, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT, const UnicodeString aArguments = '');
void __fastcall UnBindQueue(const UnicodeString aChannel, const UnicodeString aQueue, const UnicodeString aExchange, const UnicodeString aRoutingKey, const UnicodeString aArguments = '');
bool __fastcall UnBindQueueEx(const UnicodeString aChannel, const UnicodeString aQueue, const UnicodeString aExchange, const UnicodeString aRoutingKey, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT, const UnicodeString aArguments = '');
void __fastcall PurgeQueue(const UnicodeString aChannel, const UnicodeString aQueue, bool aNoWait = false);
bool __fastcall PurgeQueueEx(const UnicodeString aChannel, const UnicodeString aQueue, bool aNoWait = false, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT);
void __fastcall DeleteQueue(const UnicodeString aChannel, const UnicodeString aQueue, bool aIfUnused = false, bool aIfEmpty = false, bool aNoWait = false);
bool __fastcall DeleteQueueEx(const UnicodeString aChannel, const UnicodeString aQueue, bool aIfUnused = false, bool aIfEmpty = false, bool aNoWait = false, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT);
void __fastcall SetQoS(const UnicodeString aChannel, unsigned int aPrefetchSize = 0, unsigned short aPrefetchCount = 0, bool aGlobal = false);
bool __fastcall SetQoSEx(const UnicodeString aChannel, unsigned int aPrefetchSize = 0, unsigned short aPrefetchCount = 0, bool aGlobal = false, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT);
void __fastcall Consume(const UnicodeString aChannel, const UnicodeString aQueue, const UnicodeString aConsumerTag = '', bool aNoLocal = false, bool aNoAck = false, bool aExclusive = false, bool aNoWait = false, const UnicodeString aArguments = '');
bool __fastcall ConsumeEx(const UnicodeString aChannel, const UnicodeString aQueue, const UnicodeString aConsumerTag = '', bool aNoLocal = false, bool aNoAck = false, bool aExclusive = false, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT, const UnicodeString aArguments = '');
void __fastcall CancelConsume(const UnicodeString aChannel, const UnicodeString aConsumerTag, bool aNoWait = false);
bool __fastcall CancelConsumeEx(const UnicodeString aChannel, const UnicodeString aConsumerTag, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT);
void __fastcall PublishMessage(const UnicodeString aChannel, const UnicodeString aExchange, const UnicodeString aRoutingKey, const UnicodeString aMessage, bool aMandatory = false, bool aImmediate = false);
void __fastcall PublishMessage(const UnicodeString aChannel, const UnicodeString aExchange, const UnicodeString aRoutingKey, TStream * aMessage, bool aMandatory = false, bool aImmediate = false);
void __fastcall PublishMessage(const UnicodeString aChannel, const UnicodeString aExchange, const UnicodeString aRoutingKey, TsgcAMQPBasicProperties * const aHeader, const UnicodeString aMessage, bool aMandatory = false, bool aImmediate = false);
void __fastcall PublishMessage(const UnicodeString aChannel, const UnicodeString aExchange, const UnicodeString aRoutingKey, TsgcAMQPBasicProperties * const aHeader, TStream * const aMessage, bool aMandatory = false, bool aImmediate = false);
void __fastcall GetMessage(const UnicodeString aChannel, const UnicodeString aQueue, bool aNoAck = false);
bool __fastcall GetMessageEx(const UnicodeString aChannel, const UnicodeString aQueue, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT);
void __fastcall AckMessage(const UnicodeString aChannel, unsigned long long aDeliveryTag, bool aMultiple = false);
void __fastcall RejectMessage(const UnicodeString aChannel, unsigned long long aDeliveryTag, bool aRequeue = false);
void __fastcall RecoverAsync(const UnicodeString aChannel, bool aRequeue = false);
void __fastcall Recover(const UnicodeString aChannel, bool aRequeue = false);
bool __fastcall RecoverEx(const UnicodeString aChannel, bool aRequeue = false, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT);
void __fastcall SelectTransaction(const UnicodeString aChannel);
bool __fastcall SelectTransactionEx(const UnicodeString aChannel, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT);
void __fastcall CommitTransaction(const UnicodeString aChannel);
bool __fastcall CommitTransactionEx(const UnicodeString aChannel, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT);
void __fastcall RollbackTransaction(const UnicodeString aChannel);
bool __fastcall RollbackTransactionEx(const UnicodeString aChannel, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT);
void __fastcall WriteData(const UnicodeString aText);
void __fastcall WriteData(TStream * aStream, int aSize = 0, const TwsStreaming aStreaming = stmNone);
void __fastcall BeforeDestruction();
void __fastcall EnterCS();
void __fastcall LeaveCS();
void __fastcall QueueClear();
```

| Methods | Description |
| --- | --- |
| `Close` | Closes the AMQP connection. Overloaded: clean close with no arguments, or explicit close passing reply-code/text/class/method. |
| `CloseEx` | Closes the AMQP connection synchronously and returns True when the broker acknowledged the close. |
| `OpenChannel` | Opens a new AMQP channel with the specified name (channel.open). |
| `OpenChannelEx` | Opens a new AMQP channel synchronously, waiting for channel.open-ok. |
| `CloseChannel` | Closes an AMQP channel (channel.close). |
| `CloseChannelEx` | Closes an AMQP channel synchronously and returns True when the broker acknowledged the close. |
| `EnableChannel` | Resumes message flow on a previously-paused channel (channel.flow active=true). |
| `EnableChannelEx` | Resumes message flow on a channel synchronously and returns True on broker confirmation. |
| `DisableChannel` | Pauses message flow on a channel (channel.flow active=false). |
| `DisableChannelEx` | Pauses message flow on a channel synchronously and returns True on broker confirmation. |
| `DeclareExchange` | Declares an exchange on the broker (exchange.declare). |
| `DeclareExchangeEx` | Declares an exchange synchronously, waiting for exchange.declare-ok. |
| `DeleteExchange` | Deletes an exchange (exchange.delete). |
| `DeleteExchangeEx` | Deletes an exchange synchronously and returns True on exchange.delete-ok. |
| `DeclareQueue` | Declares a queue on the broker (queue.declare). |
| `DeclareQueueEx` | Declares a queue synchronously, waiting for queue.declare-ok. |
| `BindQueue` | Binds a queue to an exchange using a routing key (queue.bind). |
| `BindQueueEx` | Binds a queue to an exchange and waits for the broker confirmation, returning success as a Boolean. |
| `UnBindQueue` | Removes a binding between a queue and an exchange (queue.unbind). |
| `UnBindQueueEx` | Removes a binding synchronously and returns True on queue.unbind-ok. |
| `PurgeQueue` | Removes all pending messages from a queue (queue.purge). |
| `PurgeQueueEx` | Purges a queue synchronously and returns True on queue.purge-ok. |
| `DeleteQueue` | Deletes a queue (queue.delete). |
| `DeleteQueueEx` | Deletes a queue synchronously and returns True on queue.delete-ok. |
| `Consume` | Registers a consumer on a queue (basic.consume). |
| `ConsumeEx` | Registers a consumer synchronously and returns True on basic.consume-ok. |
| `CancelConsume` | Cancels a registered consumer (basic.cancel). |
| `CancelConsumeEx` | Cancels a consumer synchronously and returns True on basic.cancel-ok. |
| `PublishMessage` | Publishes a message to an exchange (basic.publish). Overloaded for string or stream bodies. |
| `AckMessage` | Acknowledges receipt of one or more delivered messages (basic.ack). |
| `RejectMessage` | Rejects a delivered message (basic.reject), optionally returning it to the queue. |
| `RecoverAsync` | Asynchronous redeliver-all request (basic.recover-async), no broker confirmation. |
| `Recover` | Asks the broker to redeliver all un-ACKed messages on the channel (basic.recover with synchronous reply). |
| `RecoverEx` | Synchronous redeliver-all request that returns True when the broker confirms the recover. |
| `SelectTransaction` | Starts a transaction on the channel (tx.select). |
| `SelectTransactionEx` | Starts a transaction synchronously and returns True on tx.select-ok. |
| `CommitTransaction` | Commits the current transaction on a channel (tx.commit). |
| `CommitTransactionEx` | Commits the transaction synchronously and returns True on tx.commit-ok. |
| `RollbackTransaction` | Rolls back the current transaction on a channel (tx.rollback). |
| `RollbackTransactionEx` | Rolls back the transaction synchronously and returns True on tx.rollback-ok. |
| `WriteData` | Low-level method that writes raw data straight onto the underlying WebSocket transport. Overloaded for string or stream input. |

## Method details

### Close

Closes the AMQP connection. Overloaded: clean close with no arguments, or explicit close passing reply-code/text/class/method.

```pascal
procedure Close(aReplyCode: Word; const aReplyText: string; aFailClassId: TsgcAMQPClass = amqpClassNone; aFailMethodId: TsgcAMQPMethod = amqpMethodNone);
procedure Close;
```

```cpp
void __fastcall Close(unsigned short aReplyCode, const UnicodeString aReplyText, TsgcAMQPClass aFailClassId = amqpClassNone, TsgcAMQPMethod aFailMethodId = amqpMethodNone);
void __fastcall Close();
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aReplyCode` | `Word` | AMQP reply-code returned to the broker (use 200 for a clean close). |
| `aReplyText` | `const string` | Human-readable reply-text returned to the broker. |
| `aFailClassId` | `TsgcAMQPClass` | AMQP class-id of the offending method when closing after an error (`amqpClassNone` for a normal close). |
| `aFailMethodId` | `TsgcAMQPMethod` | AMQP method-id of the offending method when closing after an error (`amqpMethodNone` for a normal close). |

**Remarks**

Sends connection.close to the broker with the supplied reply code, reply text and optional offending class/method identifiers. Use this variant when the client has to report an error back to the broker.

Parameterless overload that performs a clean shutdown (reply-code 200, reply-text "OK"). This is the usual way of terminating an AMQP session.

**Example**

```pascal
sgcWSPClient_AMQP1.Close(320, 'connection forced', amqpClassNone, amqpMethodNone);
```

```pascal
sgcWSPClient_AMQP1.Close;
```

### CloseEx

Closes the AMQP connection synchronously and returns True when the broker acknowledged the close.

```pascal
function CloseEx(aReplyCode: Word; const aReplyText: string; aFailClassId: TsgcAMQPClass = amqpClassNone; aFailMethodId: TsgcAMQPMethod = amqpMethodNone): Boolean;
```

```cpp
bool __fastcall CloseEx(unsigned short aReplyCode, const UnicodeString aReplyText, TsgcAMQPClass aFailClassId = amqpClassNone, TsgcAMQPMethod aFailMethodId = amqpMethodNone);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aReplyCode` | `Word` | AMQP reply-code returned to the broker (use 200 for a clean close). |
| `aReplyText` | `const string` | Human-readable reply-text returned to the broker. |
| `aFailClassId` | `TsgcAMQPClass` | AMQP class-id of the offending method when closing after an error (`amqpClassNone` for a normal close). |
| `aFailMethodId` | `TsgcAMQPMethod` | AMQP method-id of the offending method when closing after an error (`amqpMethodNone` for a normal close). |

**Returns:** True when the broker acknowledged the close, False on timeout or error. (`Boolean`)

**Remarks**

Extended variant of Close that waits for connection.close-ok before returning. Use when the calling code needs to be certain the close handshake completed before tearing down resources.

**Example**

```pascal
if sgcWSPClient_AMQP1.CloseEx(200, 'OK') then
  // connection cleanly closed
```

### OpenChannel

Opens a new AMQP channel with the specified name (channel.open).

```pascal
procedure OpenChannel(const aChannel: string);
```

```cpp
void __fastcall OpenChannel(const UnicodeString aChannel);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |

**Remarks**

A channel is a lightweight virtual connection multiplexed over the TCP/WebSocket link. All AMQP operations (declare, publish, consume…) run inside a channel. Channel names are local identifiers used by this component to refer to the underlying AMQP channel-id.

**Example**

```pascal
sgcWSPClient_AMQP1.OpenChannel('ch1');
```

### OpenChannelEx

Opens a new AMQP channel synchronously, waiting for channel.open-ok.

```pascal
function OpenChannelEx(const aChannel: string; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT): Boolean;
```

```cpp
bool __fastcall OpenChannelEx(const UnicodeString aChannel, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aTimeout` | `Integer` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |

**Returns:** True when the broker opened the channel within aTimeout, False on timeout. (`Boolean`)

**Remarks**

Extended synchronous variant of OpenChannel. Returns once the broker has confirmed the channel is open, or after aTimeout.

**Example**

```pascal
if sgcWSPClient_AMQP1.OpenChannelEx('ch1') then
  sgcWSPClient_AMQP1.DeclareQueue('ch1', 'orders');
```

### CloseChannel

Closes an AMQP channel (channel.close).

```pascal
procedure CloseChannel(const aChannel: string; aReplyCode: Word = 0; const aReplyText: string = ''; aFailClassId: TsgcAMQPClass = amqpClassNone; aFailMethodId: TsgcAMQPMethod = amqpMethodNone);
```

```cpp
void __fastcall CloseChannel(const UnicodeString aChannel, unsigned short aReplyCode = 0, const UnicodeString aReplyText = '', TsgcAMQPClass aFailClassId = amqpClassNone, TsgcAMQPMethod aFailMethodId = amqpMethodNone);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aReplyCode` | `Word` | AMQP reply-code returned to the broker (use 200 for a clean close). |
| `aReplyText` | `const string` | Human-readable reply-text returned to the broker. |
| `aFailClassId` | `TsgcAMQPClass` | AMQP class-id of the offending method when closing after an error (`amqpClassNone` for a normal close). |
| `aFailMethodId` | `TsgcAMQPMethod` | AMQP method-id of the offending method when closing after an error (`amqpMethodNone` for a normal close). |

**Remarks**

Sends channel.close to the broker with the supplied reply code/text and optional offending class/method identifiers. The channel can no longer be used after this call; open a new one if needed.

**Example**

```pascal
sgcWSPClient_AMQP1.CloseChannel('ch1');
```

### CloseChannelEx

Closes an AMQP channel synchronously and returns True when the broker acknowledged the close.

```pascal
function CloseChannelEx(const aChannel: string; aReplyCode: Word = 0; const aReplyText: string = ''; aFailClassId: TsgcAMQPClass = amqpClassNone; aFailMethodId: TsgcAMQPMethod = amqpMethodNone; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT): Boolean;
```

```cpp
bool __fastcall CloseChannelEx(const UnicodeString aChannel, unsigned short aReplyCode = 0, const UnicodeString aReplyText = '', TsgcAMQPClass aFailClassId = amqpClassNone, TsgcAMQPMethod aFailMethodId = amqpMethodNone, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aReplyCode` | `Word` | AMQP reply-code returned to the broker (use 200 for a clean close). |
| `aReplyText` | `const string` | Human-readable reply-text returned to the broker. |
| `aFailClassId` | `TsgcAMQPClass` | AMQP class-id of the offending method when closing after an error (`amqpClassNone` for a normal close). |
| `aFailMethodId` | `TsgcAMQPMethod` | AMQP method-id of the offending method when closing after an error (`amqpMethodNone` for a normal close). |
| `aTimeout` | `Integer` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |

**Returns:** True when the broker acknowledged the channel close within aTimeout, False otherwise. (`Boolean`)

**Remarks**

Extended synchronous variant of CloseChannel. Waits for channel.close-ok before returning or until aTimeout elapses.

**Example**

```pascal
sgcWSPClient_AMQP1.CloseChannelEx('ch1', 200, 'OK');
```

### EnableChannel

Resumes message flow on a previously-paused channel (channel.flow active=true).

```pascal
procedure EnableChannel(const aChannel: string);
```

```cpp
void __fastcall EnableChannel(const UnicodeString aChannel);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |

**Remarks**

Sends channel.flow to the broker with the active flag set, telling it to resume sending deliveries on this channel. Counterpart of DisableChannel.

**Example**

```pascal
sgcWSPClient_AMQP1.EnableChannel('ch1');
```

### EnableChannelEx

Resumes message flow on a channel synchronously and returns True on broker confirmation.

```pascal
function EnableChannelEx(const aChannel: string; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT): Boolean;
```

```cpp
bool __fastcall EnableChannelEx(const UnicodeString aChannel, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aTimeout` | `Integer` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |

**Returns:** True when the broker confirmed the flow change within aTimeout. (`Boolean`)

**Remarks**

Extended synchronous variant of EnableChannel. Blocks until the broker sends channel.flow-ok or until aTimeout expires.

**Example**

```pascal
sgcWSPClient_AMQP1.EnableChannelEx('ch1');
```

### DisableChannel

Pauses message flow on a channel (channel.flow active=false).

```pascal
procedure DisableChannel(const aChannel: string);
```

```cpp
void __fastcall DisableChannel(const UnicodeString aChannel);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |

**Remarks**

Sends channel.flow to the broker with the active flag cleared, asking it to stop sending new deliveries on this channel. Use EnableChannel to resume.

**Example**

```pascal
sgcWSPClient_AMQP1.DisableChannel('ch1');
```

### DisableChannelEx

Pauses message flow on a channel synchronously and returns True on broker confirmation.

```pascal
function DisableChannelEx(const aChannel: string; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT): Boolean;
```

```cpp
bool __fastcall DisableChannelEx(const UnicodeString aChannel, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aTimeout` | `Integer` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |

**Returns:** True when the broker confirmed the flow change within aTimeout. (`Boolean`)

**Remarks**

Extended synchronous variant of DisableChannel. Waits for channel.flow-ok before returning.

**Example**

```pascal
sgcWSPClient_AMQP1.DisableChannelEx('ch1');
```

### DeclareExchange

Declares an exchange on the broker (exchange.declare).

```pascal
procedure DeclareExchange(const aChannel, aExchange: string; const aExchangeType: string = 'direct'; aPassive: Boolean = false; aDurable: Boolean = false; aAutoDelete: Boolean = false; aInternal: Boolean = false; aNoWait: Boolean = false; const aArguments: string = '');
```

```cpp
void __fastcall DeclareExchange(const UnicodeString aChannel, const UnicodeString aExchange, const UnicodeString aExchangeType = 'direct', bool aPassive = false, bool aDurable = false, bool aAutoDelete = false, bool aInternal = false, bool aNoWait = false, const UnicodeString aArguments = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aExchange` | `const string` | Name of the exchange. |
| `aExchangeType` | `const string` | Exchange type: `direct`, `topic`, `fanout` or `headers`. |
| `aPassive` | `Boolean` | When True the broker checks whether the object exists and raises an error if it does not, without creating it. |
| `aDurable` | `Boolean` | When True the object survives broker restarts. |
| `aAutoDelete` | `Boolean` | When True the object is deleted once the last client stops using it. |
| `aInternal` | `Boolean` | When True the exchange is reserved for broker-internal use and cannot receive direct publishes. |
| `aNoWait` | `Boolean` | When True the client does not wait for the broker to confirm the operation. |
| `aArguments` | `const string` | Optional JSON-encoded field-table with additional arguments. |

**Remarks**

Creates the exchange if it does not exist, or validates its properties if it does. Supports all standard AMQP 0-9-1 exchange types (`direct`, `topic`, `fanout`, `headers`).

**Example**

```pascal
sgcWSPClient_AMQP1.DeclareExchange('ch1', 'ex.orders', 'topic', False, True);
```

### DeclareExchangeEx

Declares an exchange synchronously, waiting for exchange.declare-ok.

```pascal
function DeclareExchangeEx(const aChannel, aExchange: string; const aExchangeType: string = 'direct'; aPassive: Boolean = false; aDurable: Boolean = false; aAutoDelete: Boolean = false; aInternal: Boolean = false; aNoWait: Boolean = false; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT; const aArguments: string = ''): Boolean;
```

```cpp
bool __fastcall DeclareExchangeEx(const UnicodeString aChannel, const UnicodeString aExchange, const UnicodeString aExchangeType = 'direct', bool aPassive = false, bool aDurable = false, bool aAutoDelete = false, bool aInternal = false, bool aNoWait = false, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT, const UnicodeString aArguments = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aExchange` | `const string` | Name of the exchange. |
| `aExchangeType` | `const string` | Exchange type: `direct`, `topic`, `fanout` or `headers`. |
| `aPassive` | `Boolean` | When True the broker checks whether the object exists and raises an error if it does not, without creating it. |
| `aDurable` | `Boolean` | When True the object survives broker restarts. |
| `aAutoDelete` | `Boolean` | When True the object is deleted once the last client stops using it. |
| `aInternal` | `Boolean` | When True the exchange is reserved for broker-internal use and cannot receive direct publishes. |
| `aNoWait` | `Boolean` | When True the client does not wait for the broker to confirm the operation. |
| `aTimeout` | `Integer` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |
| `aArguments` | `const string` | Optional JSON-encoded field-table with additional arguments. |

**Returns:** True when the broker acknowledged the exchange declaration within aTimeout. (`Boolean`)

**Remarks**

Extended synchronous variant of DeclareExchange. Returns True once the broker has acknowledged the declaration; returns False on timeout or declaration mismatch.

**Example**

```pascal
if sgcWSPClient_AMQP1.DeclareExchangeEx('ch1', 'ex.orders', 'topic', False, True) then
  ;
```

### DeleteExchange

Deletes an exchange (exchange.delete).

```pascal
procedure DeleteExchange(const aChannel, aExchange: string; aIfUnused: Boolean = false; aNoWait: Boolean = false);
```

```cpp
void __fastcall DeleteExchange(const UnicodeString aChannel, const UnicodeString aExchange, bool aIfUnused = false, bool aNoWait = false);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aExchange` | `const string` | Name of the exchange. |
| `aIfUnused` | `Boolean` | When True the operation proceeds only if the object has no bindings/consumers. |
| `aNoWait` | `Boolean` | When True the client does not wait for the broker to confirm the operation. |

**Remarks**

Removes the named exchange from the broker. When aIfUnused is True, the delete only succeeds if the exchange has no bindings, protecting against accidental data loss.

**Example**

```pascal
sgcWSPClient_AMQP1.DeleteExchange('ch1', 'ex.orders', True);
```

### DeleteExchangeEx

Deletes an exchange synchronously and returns True on exchange.delete-ok.

```pascal
function DeleteExchangeEx(const aChannel, aExchange: string; aIfUnused: Boolean = false; aNoWait: Boolean = false; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT): Boolean;
```

```cpp
bool __fastcall DeleteExchangeEx(const UnicodeString aChannel, const UnicodeString aExchange, bool aIfUnused = false, bool aNoWait = false, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aExchange` | `const string` | Name of the exchange. |
| `aIfUnused` | `Boolean` | When True the operation proceeds only if the object has no bindings/consumers. |
| `aNoWait` | `Boolean` | When True the client does not wait for the broker to confirm the operation. |
| `aTimeout` | `Integer` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |

**Returns:** True when the broker acknowledged the delete within aTimeout. (`Boolean`)

**Remarks**

Extended synchronous variant of DeleteExchange. Blocks until the broker confirms the delete or until aTimeout expires.

**Example**

```pascal
sgcWSPClient_AMQP1.DeleteExchangeEx('ch1', 'ex.orders', True);
```

### DeclareQueue

Declares a queue on the broker (queue.declare).

```pascal
procedure DeclareQueue(const aChannel, aQueue: string; aPassive: Boolean = false; aDurable: Boolean = false; aExclusive: Boolean = false; aAutoDelete: Boolean = false; aNoWait: Boolean = false; const aArguments: string = '');
```

```cpp
void __fastcall DeclareQueue(const UnicodeString aChannel, const UnicodeString aQueue, bool aPassive = false, bool aDurable = false, bool aExclusive = false, bool aAutoDelete = false, bool aNoWait = false, const UnicodeString aArguments = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aQueue` | `const string` | Name of the queue. |
| `aPassive` | `Boolean` | When True the broker checks whether the object exists and raises an error if it does not, without creating it. |
| `aDurable` | `Boolean` | When True the object survives broker restarts. |
| `aExclusive` | `Boolean` | When True the queue is restricted to the declaring connection and deleted on disconnect. |
| `aAutoDelete` | `Boolean` | When True the object is deleted once the last client stops using it. |
| `aNoWait` | `Boolean` | When True the client does not wait for the broker to confirm the operation. |
| `aArguments` | `const string` | Optional JSON-encoded field-table with additional arguments. |

**Remarks**

Creates the queue if it does not exist, or validates its properties if it does. Combine aDurable/aExclusive/aAutoDelete to model transient, exclusive or persistent queues.

**Example**

```pascal
sgcWSPClient_AMQP1.DeclareQueue('ch1', 'orders', False, True, False, False);
```

### DeclareQueueEx

Declares a queue synchronously, waiting for queue.declare-ok.

```pascal
function DeclareQueueEx(const aChannel, aQueue: string; aPassive: Boolean = false; aDurable: Boolean = false; aExclusive: Boolean = false; aAutoDelete: Boolean = false; aNoWait: Boolean = false; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT; const aArguments: string = ''): Boolean;
```

```cpp
bool __fastcall DeclareQueueEx(const UnicodeString aChannel, const UnicodeString aQueue, bool aPassive = false, bool aDurable = false, bool aExclusive = false, bool aAutoDelete = false, bool aNoWait = false, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT, const UnicodeString aArguments = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aQueue` | `const string` | Name of the queue. |
| `aPassive` | `Boolean` | When True the broker checks whether the object exists and raises an error if it does not, without creating it. |
| `aDurable` | `Boolean` | When True the object survives broker restarts. |
| `aExclusive` | `Boolean` | When True the queue is restricted to the declaring connection and deleted on disconnect. |
| `aAutoDelete` | `Boolean` | When True the object is deleted once the last client stops using it. |
| `aNoWait` | `Boolean` | When True the client does not wait for the broker to confirm the operation. |
| `aTimeout` | `Integer` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |
| `aArguments` | `const string` | Optional JSON-encoded field-table with additional arguments. |

**Returns:** True when the broker acknowledged the declaration within aTimeout. (`Boolean`)

**Remarks**

Extended synchronous variant of DeclareQueue. The queue.declare-ok frame also carries message-count/consumer-count which is reported through OnAMQPQueueDeclare.

**Example**

```pascal
if sgcWSPClient_AMQP1.DeclareQueueEx('ch1', 'orders', False, True) then
  sgcWSPClient_AMQP1.BindQueue('ch1', 'orders', 'ex.orders', 'orders.*');
```

### BindQueue

Binds a queue to an exchange using a routing key (queue.bind).

```pascal
procedure BindQueue(const aChannel, aQueue, aExchange, aRoutingKey: string; aNoWait: Boolean = false; const aArguments: string = '');
```

```cpp
void __fastcall BindQueue(const UnicodeString aChannel, const UnicodeString aQueue, const UnicodeString aExchange, const UnicodeString aRoutingKey, bool aNoWait = false, const UnicodeString aArguments = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the bind is issued. |
| `aQueue` | `const string` | Name of the queue to bind. |
| `aExchange` | `const string` | Name of the exchange the queue will be bound to. |
| `aRoutingKey` | `const string` | Routing key pattern used to match messages published to the exchange. |
| `aNoWait` | `Boolean` | When True the client does not wait for the broker to confirm the bind. |
| `aArguments` | `const string` | Optional JSON-encoded field-table with additional binding arguments (for example headers-exchange selectors). |

**Remarks**

Fire-and-forget variant. The exchange and the queue must already exist on the broker, otherwise the channel is closed with an error. Use BindQueueEx when you need a synchronous confirmation.

**Example**

```pascal
sgcWSPClient_AMQP1.BindQueue('ch1', 'orders', 'ex.orders', 'orders.new');
```

### BindQueueEx

Binds a queue to an exchange and waits for the broker confirmation, returning success as a Boolean.

```pascal
function BindQueueEx(const aChannel, aQueue, aExchange, aRoutingKey: string; aNoWait: Boolean = false; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT; const aArguments: string = ''): Boolean;
```

```cpp
bool __fastcall BindQueueEx(const UnicodeString aChannel, const UnicodeString aQueue, const UnicodeString aExchange, const UnicodeString aRoutingKey, bool aNoWait = false, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT, const UnicodeString aArguments = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the bind is issued. |
| `aQueue` | `const string` | Name of the queue to bind. |
| `aExchange` | `const string` | Name of the exchange the queue will be bound to. |
| `aRoutingKey` | `const string` | Routing key pattern used to match messages published to the exchange. |
| `aNoWait` | `Boolean` | When True the client does not wait for the broker to confirm the bind. |
| `aTimeout` | `Integer` | Maximum time in milliseconds to wait for queue.bind-ok before returning False. |
| `aArguments` | `const string` | Optional JSON-encoded field-table with additional binding arguments. |

**Returns:** True when the broker acknowledged the bind within aTimeout, False on timeout or error. (`Boolean`)

**Remarks**

Synchronous extended variant of BindQueue. Blocks until queue.bind-ok is received from the broker or aTimeout expires. Prefer this variant when the calling code needs to react to bind failures.

**Example**

```pascal
if not sgcWSPClient_AMQP1.BindQueueEx('ch1', 'orders', 'ex.orders', 'orders.new') then
  ShowMessage('BindQueue timed out');
```

### UnBindQueue

Removes a binding between a queue and an exchange (queue.unbind).

```pascal
procedure UnBindQueue(const aChannel, aQueue, aExchange, aRoutingKey: string; const aArguments: string = '');
```

```cpp
void __fastcall UnBindQueue(const UnicodeString aChannel, const UnicodeString aQueue, const UnicodeString aExchange, const UnicodeString aRoutingKey, const UnicodeString aArguments = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aQueue` | `const string` | Name of the queue. |
| `aExchange` | `const string` | Name of the exchange. |
| `aRoutingKey` | `const string` | Routing key used to match messages published to the exchange. |
| `aArguments` | `const string` | Optional JSON-encoded field-table with additional arguments. |

**Remarks**

Undoes a previous BindQueue call for the given routing key. The queue and exchange themselves are not affected, only the binding is removed.

**Example**

```pascal
sgcWSPClient_AMQP1.UnBindQueue('ch1', 'orders', 'ex.orders', 'orders.new');
```

### UnBindQueueEx

Removes a binding synchronously and returns True on queue.unbind-ok.

```pascal
function UnBindQueueEx(const aChannel, aQueue, aExchange, aRoutingKey: string; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT; const aArguments: string = ''): Boolean;
```

```cpp
bool __fastcall UnBindQueueEx(const UnicodeString aChannel, const UnicodeString aQueue, const UnicodeString aExchange, const UnicodeString aRoutingKey, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT, const UnicodeString aArguments = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aQueue` | `const string` | Name of the queue. |
| `aExchange` | `const string` | Name of the exchange. |
| `aRoutingKey` | `const string` | Routing key used to match messages published to the exchange. |
| `aTimeout` | `Integer` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |
| `aArguments` | `const string` | Optional JSON-encoded field-table with additional arguments. |

**Returns:** True when the broker acknowledged the unbind within aTimeout. (`Boolean`)

**Remarks**

Extended synchronous variant of UnBindQueue. Waits for queue.unbind-ok or times out.

**Example**

```pascal
sgcWSPClient_AMQP1.UnBindQueueEx('ch1', 'orders', 'ex.orders', 'orders.new');
```

### PurgeQueue

Removes all pending messages from a queue (queue.purge).

```pascal
procedure PurgeQueue(const aChannel, aQueue: string; aNoWait: Boolean = false);
```

```cpp
void __fastcall PurgeQueue(const UnicodeString aChannel, const UnicodeString aQueue, bool aNoWait = false);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aQueue` | `const string` | Name of the queue. |
| `aNoWait` | `Boolean` | When True the client does not wait for the broker to confirm the operation. |

**Remarks**

Discards every ready message in the queue. Messages delivered but not yet acknowledged are not affected.

**Example**

```pascal
sgcWSPClient_AMQP1.PurgeQueue('ch1', 'orders');
```

### PurgeQueueEx

Purges a queue synchronously and returns True on queue.purge-ok.

```pascal
function PurgeQueueEx(const aChannel, aQueue: string; aNoWait: Boolean = false; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT): Boolean;
```

```cpp
bool __fastcall PurgeQueueEx(const UnicodeString aChannel, const UnicodeString aQueue, bool aNoWait = false, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aQueue` | `const string` | Name of the queue. |
| `aNoWait` | `Boolean` | When True the client does not wait for the broker to confirm the operation. |
| `aTimeout` | `Integer` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |

**Returns:** True when the broker acknowledged the purge within aTimeout. (`Boolean`)

**Remarks**

Extended synchronous variant of PurgeQueue. The OnAMQPQueuePurge event reports the number of messages removed by the broker.

**Example**

```pascal
sgcWSPClient_AMQP1.PurgeQueueEx('ch1', 'orders');
```

### DeleteQueue

Deletes a queue (queue.delete).

```pascal
procedure DeleteQueue(const aChannel, aQueue: string; aIfUnused: Boolean = false; aIfEmpty: Boolean = false; aNoWait: Boolean = false);
```

```cpp
void __fastcall DeleteQueue(const UnicodeString aChannel, const UnicodeString aQueue, bool aIfUnused = false, bool aIfEmpty = false, bool aNoWait = false);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aQueue` | `const string` | Name of the queue. |
| `aIfUnused` | `Boolean` | When True the operation proceeds only if the object has no bindings/consumers. |
| `aIfEmpty` | `Boolean` | When True the queue is deleted only if it contains no messages. |
| `aNoWait` | `Boolean` | When True the client does not wait for the broker to confirm the operation. |

**Remarks**

Removes the named queue and all pending messages. aIfUnused and aIfEmpty can be used to avoid destroying a queue that is still consumed or still has messages.

**Example**

```pascal
sgcWSPClient_AMQP1.DeleteQueue('ch1', 'orders', True, True);
```

### DeleteQueueEx

Deletes a queue synchronously and returns True on queue.delete-ok.

```pascal
function DeleteQueueEx(const aChannel, aQueue: string; aIfUnused: Boolean = false; aIfEmpty: Boolean = false; aNoWait: Boolean = false; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT): Boolean;
```

```cpp
bool __fastcall DeleteQueueEx(const UnicodeString aChannel, const UnicodeString aQueue, bool aIfUnused = false, bool aIfEmpty = false, bool aNoWait = false, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aQueue` | `const string` | Name of the queue. |
| `aIfUnused` | `Boolean` | When True the operation proceeds only if the object has no bindings/consumers. |
| `aIfEmpty` | `Boolean` | When True the queue is deleted only if it contains no messages. |
| `aNoWait` | `Boolean` | When True the client does not wait for the broker to confirm the operation. |
| `aTimeout` | `Integer` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |

**Returns:** True when the broker acknowledged the delete within aTimeout. (`Boolean`)

**Remarks**

Extended synchronous variant of DeleteQueue. Returns only after the broker has acknowledged the delete or aTimeout has elapsed.

**Example**

```pascal
sgcWSPClient_AMQP1.DeleteQueueEx('ch1', 'orders', True, True);
```

### Consume

Registers a consumer on a queue (basic.consume).

```pascal
procedure Consume(const aChannel, aQueue: string; const aConsumerTag: string = ''; aNoLocal: Boolean = false; aNoAck: Boolean = false; aExclusive: Boolean = false; aNoWait: Boolean = false; const aArguments: string = '');
```

```cpp
void __fastcall Consume(const UnicodeString aChannel, const UnicodeString aQueue, const UnicodeString aConsumerTag = '', bool aNoLocal = false, bool aNoAck = false, bool aExclusive = false, bool aNoWait = false, const UnicodeString aArguments = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aQueue` | `const string` | Name of the queue. |
| `aConsumerTag` | `const string` | Consumer identifier returned by Consume / ConsumeEx. |
| `aNoLocal` | `Boolean` | When True the broker does not deliver messages published on the same connection to this consumer. |
| `aNoAck` | `Boolean` | When True deliveries are automatically acknowledged by the broker (fire-and-forget consume). |
| `aExclusive` | `Boolean` | When True the queue is restricted to the declaring connection and deleted on disconnect. |
| `aNoWait` | `Boolean` | When True the client does not wait for the broker to confirm the operation. |
| `aArguments` | `const string` | Optional JSON-encoded field-table with additional arguments. |

**Remarks**

Starts a message flow from the named queue to the OnAMQPBasicDeliver event. When aConsumerTag is empty the broker assigns one automatically and returns it via OnAMQPBasicConsume.

**Example**

```pascal
sgcWSPClient_AMQP1.Consume('ch1', 'orders');
```

### ConsumeEx

Registers a consumer synchronously and returns True on basic.consume-ok.

```pascal
function ConsumeEx(const aChannel, aQueue: string; const aConsumerTag: string = ''; aNoLocal: Boolean = false; aNoAck: Boolean = false; aExclusive: Boolean = false; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT; const aArguments: string = ''): Boolean;
```

```cpp
bool __fastcall ConsumeEx(const UnicodeString aChannel, const UnicodeString aQueue, const UnicodeString aConsumerTag = '', bool aNoLocal = false, bool aNoAck = false, bool aExclusive = false, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT, const UnicodeString aArguments = '');
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aQueue` | `const string` | Name of the queue. |
| `aConsumerTag` | `const string` | Consumer identifier returned by Consume / ConsumeEx. |
| `aNoLocal` | `Boolean` | When True the broker does not deliver messages published on the same connection to this consumer. |
| `aNoAck` | `Boolean` | When True deliveries are automatically acknowledged by the broker (fire-and-forget consume). |
| `aExclusive` | `Boolean` | When True the queue is restricted to the declaring connection and deleted on disconnect. |
| `aTimeout` | `Integer` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |
| `aArguments` | `const string` | Optional JSON-encoded field-table with additional arguments. |

**Returns:** True when the broker confirmed the consumer registration within aTimeout. (`Boolean`)

**Remarks**

Extended synchronous variant of Consume. Waits for the broker to acknowledge the consumer before returning.

**Example**

```pascal
if sgcWSPClient_AMQP1.ConsumeEx('ch1', 'orders', 'tag-1') then
  ;
```

### CancelConsume

Cancels a registered consumer (basic.cancel).

```pascal
procedure CancelConsume(const aChannel, aConsumerTag: string; aNoWait: Boolean = false);
```

```cpp
void __fastcall CancelConsume(const UnicodeString aChannel, const UnicodeString aConsumerTag, bool aNoWait = false);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aConsumerTag` | `const string` | Consumer identifier returned by Consume / ConsumeEx. |
| `aNoWait` | `Boolean` | When True the client does not wait for the broker to confirm the operation. |

**Remarks**

Stops the broker from sending further deliveries to the given consumer tag. Messages already in flight may still be delivered until the cancel is processed.

**Example**

```pascal
sgcWSPClient_AMQP1.CancelConsume('ch1', 'tag-1');
```

### CancelConsumeEx

Cancels a consumer synchronously and returns True on basic.cancel-ok.

```pascal
function CancelConsumeEx(const aChannel, aConsumerTag: string; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT): Boolean;
```

```cpp
bool __fastcall CancelConsumeEx(const UnicodeString aChannel, const UnicodeString aConsumerTag, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aConsumerTag` | `const string` | Consumer identifier returned by Consume / ConsumeEx. |
| `aTimeout` | `Integer` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |

**Returns:** True when the broker acknowledged the cancel within aTimeout. (`Boolean`)

**Remarks**

Extended synchronous variant of CancelConsume. Blocks until the broker confirms the cancellation or until aTimeout expires.

**Example**

```pascal
sgcWSPClient_AMQP1.CancelConsumeEx('ch1', 'tag-1');
```

### PublishMessage

Publishes a message to an exchange (basic.publish). Overloaded for string or stream bodies.

```pascal
procedure PublishMessage(const aChannel, aExchange, aRoutingKey, aMessage: string; aMandatory: Boolean = false; aImmediate: Boolean = false);
procedure PublishMessage(const aChannel, aExchange, aRoutingKey: string; aMessage: TStream; aMandatory: Boolean = false; aImmediate: Boolean = false);
procedure PublishMessage(const aChannel, aExchange, aRoutingKey: string; const aHeader: TsgcAMQPBasicProperties; const aMessage: string; aMandatory: Boolean = false; aImmediate: Boolean = false);
procedure PublishMessage(const aChannel, aExchange, aRoutingKey: string; const aHeader: TsgcAMQPBasicProperties; const aMessage: TStream; aMandatory: Boolean = false; aImmediate: Boolean = false);
```

```cpp
void __fastcall PublishMessage(const UnicodeString aChannel, const UnicodeString aExchange, const UnicodeString aRoutingKey, const UnicodeString aMessage, bool aMandatory = false, bool aImmediate = false);
void __fastcall PublishMessage(const UnicodeString aChannel, const UnicodeString aExchange, const UnicodeString aRoutingKey, TStream * aMessage, bool aMandatory = false, bool aImmediate = false);
void __fastcall PublishMessage(const UnicodeString aChannel, const UnicodeString aExchange, const UnicodeString aRoutingKey, TsgcAMQPBasicProperties * const aHeader, const UnicodeString aMessage, bool aMandatory = false, bool aImmediate = false);
void __fastcall PublishMessage(const UnicodeString aChannel, const UnicodeString aExchange, const UnicodeString aRoutingKey, TsgcAMQPBasicProperties * const aHeader, TStream * const aMessage, bool aMandatory = false, bool aImmediate = false);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aExchange` | `const string` | Name of the exchange. |
| `aRoutingKey` | `const string` | Routing key used to match messages published to the exchange. |
| `aMessage` | `const string` | Message body. |
| `aMandatory` | `Boolean` | When True the broker returns unroutable messages via basic.return instead of silently dropping them. |
| `aImmediate` | `Boolean` | When True the broker returns a message that cannot be immediately delivered to a consumer. |

**Remarks**

String-body overload. Sends aMessage as the payload, using default basic-properties (content-type and delivery-mode are unset).

Stream-body overload. Sends the entire content of aMessage as the payload; useful for binary or large bodies read from a file or memory stream.

**Example**

```pascal
sgcWSPClient_AMQP1.PublishMessage('ch1', 'ex.orders', 'orders.new', '{"id":1}');
```

```pascal
vStream := TFileStream.Create('payload.bin', fmOpenRead);
try
  sgcWSPClient_AMQP1.PublishMessage('ch1', 'ex.orders', 'orders.new', vStream);
finally
  vStream.Free;
end;
```

### AckMessage

Acknowledges receipt of one or more delivered messages (basic.ack).

```pascal
procedure AckMessage(const aChannel: string; aDeliveryTag: UInt64; aMultiple: Boolean = false);
```

```cpp
void __fastcall AckMessage(const UnicodeString aChannel, unsigned long long aDeliveryTag, bool aMultiple = false);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel that delivered the message. |
| `aDeliveryTag` | `UInt64` | Server-assigned delivery tag identifying the message (received via OnAMQPBasicDeliver). |
| `aMultiple` | `Boolean` | When True, acknowledges all messages up to and including aDeliveryTag; when False, only the single message is acknowledged. |

**Remarks**

AckMessage is only required when the consumer was registered with no-ack set to False. The broker will redeliver any message for which no acknowledgement is received before the channel or connection closes.

**Example**

```pascal
procedure TForm1.sgcWSPClient_AMQP1AMQPBasicDeliver(Sender: TObject;
  const aChannel, aConsumerTag: string; aDeliveryTag: UInt64;
  aRedelivered: Boolean; const aExchange, aRoutingKey: string);
begin
  sgcWSPClient_AMQP1.AckMessage(aChannel, aDeliveryTag);
end;
```

### RejectMessage

Rejects a delivered message (basic.reject), optionally returning it to the queue.

```pascal
procedure RejectMessage(const aChannel: string; aDeliveryTag: UInt64; aRequeue: Boolean = false);
```

```cpp
void __fastcall RejectMessage(const UnicodeString aChannel, unsigned long long aDeliveryTag, bool aRequeue = false);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aDeliveryTag` | `UInt64` | Server-assigned delivery tag identifying the message (received via OnAMQPBasicDeliver). |
| `aRequeue` | `Boolean` | When True the broker puts the message/messages back on the queue; when False they are discarded or dead-lettered. |

**Remarks**

Use RejectMessage when the consumer cannot process the delivery. Rejecting with aRequeue set to False is the standard way to route a message to a dead-letter exchange configured on the queue.

**Example**

```pascal
sgcWSPClient_AMQP1.RejectMessage('ch1', vDeliveryTag, True);
```

### RecoverAsync

Asynchronous redeliver-all request (basic.recover-async), no broker confirmation.

```pascal
procedure RecoverAsync(const aChannel: string; aRequeue: Boolean = false);
```

```cpp
void __fastcall RecoverAsync(const UnicodeString aChannel, bool aRequeue = false);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aRequeue` | `Boolean` | When True the broker puts the message/messages back on the queue; when False they are discarded or dead-lettered. |

**Remarks**

Historic AMQP 0-9 fire-and-forget variant of basic.recover. Preserved for compatibility; most brokers prefer Recover / RecoverEx.

**Example**

```pascal
sgcWSPClient_AMQP1.RecoverAsync('ch1', True);
```

### Recover

Asks the broker to redeliver all un-ACKed messages on the channel (basic.recover with synchronous reply).

```pascal
procedure Recover(const aChannel: string; aRequeue: Boolean = false);
```

```cpp
void __fastcall Recover(const UnicodeString aChannel, bool aRequeue = false);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aRequeue` | `Boolean` | When True the broker puts the message/messages back on the queue; when False they are discarded or dead-lettered. |

**Remarks**

Triggers a basic.recover. When aRequeue is True the messages are returned to their original queue for redelivery to any consumer; when False they are redelivered to the same consumer. This overload waits for basic.recover-ok.

**Example**

```pascal
sgcWSPClient_AMQP1.Recover('ch1', True);
```

### RecoverEx

Synchronous redeliver-all request that returns True when the broker confirms the recover.

```pascal
function RecoverEx(const aChannel: string; aRequeue: Boolean = false; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT): Boolean;
```

```cpp
bool __fastcall RecoverEx(const UnicodeString aChannel, bool aRequeue = false, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aRequeue` | `Boolean` | When True the broker puts the message/messages back on the queue; when False they are discarded or dead-lettered. |
| `aTimeout` | `Integer` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |

**Returns:** True when the broker confirmed the recover within aTimeout. (`Boolean`)

**Remarks**

Extended synchronous variant of Recover. Blocks until basic.recover-ok is received or aTimeout expires.

**Example**

```pascal
if sgcWSPClient_AMQP1.RecoverEx('ch1', True) then
  ;
```

### SelectTransaction

Starts a transaction on the channel (tx.select).

```pascal
procedure SelectTransaction(const aChannel: string);
```

```cpp
void __fastcall SelectTransaction(const UnicodeString aChannel);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |

**Remarks**

Switches the channel to transactional mode. All publications and acknowledgements are then buffered on the broker until CommitTransaction or RollbackTransaction is issued.

**Example**

```pascal
sgcWSPClient_AMQP1.SelectTransaction('ch1');
```

### SelectTransactionEx

Starts a transaction synchronously and returns True on tx.select-ok.

```pascal
function SelectTransactionEx(const aChannel: string; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT): Boolean;
```

```cpp
bool __fastcall SelectTransactionEx(const UnicodeString aChannel, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aTimeout` | `Integer` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |

**Returns:** True when the broker confirmed the tx.select within aTimeout. (`Boolean`)

**Remarks**

Extended synchronous variant of SelectTransaction. Waits for tx.select-ok before returning.

**Example**

```pascal
sgcWSPClient_AMQP1.SelectTransactionEx('ch1');
```

### CommitTransaction

Commits the current transaction on a channel (tx.commit).

```pascal
procedure CommitTransaction(const aChannel: string);
```

```cpp
void __fastcall CommitTransaction(const UnicodeString aChannel);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |

**Remarks**

Flushes all publications and acknowledgements queued since the last SelectTransaction to the broker atomically.

**Example**

```pascal
sgcWSPClient_AMQP1.CommitTransaction('ch1');
```

### CommitTransactionEx

Commits the transaction synchronously and returns True on tx.commit-ok.

```pascal
function CommitTransactionEx(const aChannel: string; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT): Boolean;
```

```cpp
bool __fastcall CommitTransactionEx(const UnicodeString aChannel, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aTimeout` | `Integer` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |

**Returns:** True when the broker confirmed the commit within aTimeout. (`Boolean`)

**Remarks**

Extended synchronous variant of CommitTransaction. Blocks until tx.commit-ok is received from the broker or aTimeout elapses.

**Example**

```pascal
sgcWSPClient_AMQP1.CommitTransactionEx('ch1');
```

### RollbackTransaction

Rolls back the current transaction on a channel (tx.rollback).

```pascal
procedure RollbackTransaction(const aChannel: string);
```

```cpp
void __fastcall RollbackTransaction(const UnicodeString aChannel);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |

**Remarks**

Discards all publications and acknowledgements queued since the last SelectTransaction; the broker state is reverted as if they had never happened.

**Example**

```pascal
sgcWSPClient_AMQP1.RollbackTransaction('ch1');
```

### RollbackTransactionEx

Rolls back the transaction synchronously and returns True on tx.rollback-ok.

```pascal
function RollbackTransactionEx(const aChannel: string; aTimeout: Integer = CS_AMQP_DEFAULT_TIMEOUT): Boolean;
```

```cpp
bool __fastcall RollbackTransactionEx(const UnicodeString aChannel, int aTimeout = CS_AMQP_DEFAULT_TIMEOUT);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aChannel` | `const string` | Name of the open AMQP channel on which the operation is issued. |
| `aTimeout` | `Integer` | Maximum time in milliseconds to wait for the broker confirmation before returning False. |

**Returns:** True when the broker confirmed the rollback within aTimeout. (`Boolean`)

**Remarks**

Extended synchronous variant of RollbackTransaction. Waits for tx.rollback-ok before returning.

**Example**

```pascal
sgcWSPClient_AMQP1.RollbackTransactionEx('ch1');
```

### WriteData

Low-level method that writes raw data straight onto the underlying WebSocket transport. Overloaded for string or stream input.

```pascal
procedure WriteData(const aText: String);
procedure WriteData(aStream: TStream; aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
```

```cpp
void __fastcall WriteData(const UnicodeString aText);
void __fastcall WriteData(TStream * aStream, int aSize = 0, const TwsStreaming aStreaming = stmNone);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aText` | `const String` | Raw text to write directly to the underlying WebSocket transport. |
| `aStream` | `TStream` | Stream whose contents are written directly to the underlying WebSocket transport. |
| `aSize` | `Integer` | Number of bytes to read from aStream; 0 means the full stream. |
| `aStreaming` | `const TwsStreaming` | Streaming mode used to fragment large payloads into multiple WebSocket frames. |

**Remarks**

String overload. Sends aText as a single WebSocket text frame, bypassing the AMQP codec entirely. Intended for diagnostics and advanced integration scenarios.

Stream overload. Sends the bytes of aStream as one or more binary WebSocket frames according to aStreaming. Bypasses the AMQP codec — only useful for advanced low-level scenarios.

**Example**

```pascal
sgcWSPClient_AMQP1.WriteData('raw text frame');
```

```pascal
sgcWSPClient_AMQP1.WriteData(vStream, 0, stmNone);
```

