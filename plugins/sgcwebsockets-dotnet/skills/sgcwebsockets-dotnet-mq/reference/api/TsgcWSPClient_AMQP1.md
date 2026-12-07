# TsgcWSPClient_AMQP1

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcAMQP1Options AMQPOptions { get; set; }` | [TsgcAMQP1Options](../types/TsgcAMQP1Options.md) |
| `TsgcWSProtocol_Broker_Client Broker { get; set; }` | [TsgcWSProtocol_Broker_Client](../types/TsgcWSProtocol_Broker_Client.md) |
| `TsgcWSComponent_WSClient Client { get; set; }` | [TsgcWSComponent_WSClient](../types/TsgcWSComponent_WSClient.md) |
| `TsgcAMQP1ConnectionState ConnectionState { get; }` | [TsgcAMQP1ConnectionState](../types/TsgcAMQP1ConnectionState.md) |
| `string Guid { get; set; }` | `string` |
| `string LastError { get; }` | `string` |
| `TwsProtocolMessage MsgType { get; set; }` | [TwsProtocolMessage](../types/TwsProtocolMessage.md) |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `string Protocol { get; }` | `string` |
| `bool QueueMessages { get; set; }` | `bool` |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnAMQPBeforeReadFrame` | [TsgcAMQP1BeforeReadFrameEvent](../types/TsgcAMQP1BeforeReadFrameEvent.md) |
| `OnAMQPBeforeWriteFrame` | [TsgcAMQP1BeforeWriteFrameEvent](../types/TsgcAMQP1BeforeWriteFrameEvent.md) |
| `OnAMQPClose` | [TsgcAMQP1CloseEvent](../types/TsgcAMQP1CloseEvent.md) |
| `OnAMQPConnect` | [TsgcAMQP1ConnectEvent](../types/TsgcAMQP1ConnectEvent.md) |
| `OnAMQPDisconnect` | [TsgcAMQP1DisconnectEvent](../types/TsgcAMQP1DisconnectEvent.md) |
| `OnAMQPException` | [TsgcAMQP1ExceptionEvent](../types/TsgcAMQP1ExceptionEvent.md) |
| `OnAMQPLinkClose` | [TsgcAMQP1LinkCloseEvent](../types/TsgcAMQP1LinkCloseEvent.md) |
| `OnAMQPLinkOpen` | [TsgcAMQP1LinkOpenEvent](../types/TsgcAMQP1LinkOpenEvent.md) |
| `OnAMQPMessage` | [TsgcAMQP1MessagenEvent](../types/TsgcAMQP1MessagenEvent.md) |
| `OnAMQPMessageSent` | [TsgcAMQP1MessageSentEvent](../types/TsgcAMQP1MessageSentEvent.md) |
| `OnAMQPMessageSentAck` | [TsgcAMQP1MessageSentAckEvent](../types/TsgcAMQP1MessageSentAckEvent.md) |
| `OnAMQPSASLAuthentication` | [TsgcAMQP1SASLAuthenticationEvent](../types/TsgcAMQP1SASLAuthenticationEvent.md) |
| `OnAMQPSessionClose` | [TsgcAMQP1SessionCloseEvent](../types/TsgcAMQP1SessionCloseEvent.md) |
| `OnAMQPSessionOpen` | [TsgcAMQP1SessionOpenEvent](../types/TsgcAMQP1SessionOpenEvent.md) |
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
| `void Close(TsgcAMQP1MethodOptions_Close aOptions)` | `void` |
| `bool CloseLink(string aSession, string aName, TsgcAMQP1MethodOptions_CloseLink aOptions)` | `bool` |
| `bool CloseSession(string aName, TsgcAMQP1MethodOptions_SessionClose aOptions)` | `bool` |
| `bool CreateAzureCbsJWT(string aName, string aNameSpace, string aEntityName, string aTenant, string aApplicationId, string aSecret, int aListeningPort, int aExpiration, int aTimeout, bool aRaiseIfError)` | `bool` |
| `bool CreateAzureCbsSasToken(string aName, string aNameSpace, string aEntityName, string aKeyName, string aKeyValue, int aExpiration, int aTimeout, bool aRaiseIfError)` | `bool` |
| `TsgcAMQP1SenderLink CreateCBSLink(string aName, string aSession)` | [TsgcAMQP1SenderLink](../types/TsgcAMQP1SenderLink.md) |
| `TsgcAMQP1ReceiverLink CreateReceiverLink(string aSession, string aName, string aSource, TsgcAMQP1MethodOptions_CreateReceiverLink aOptions)` | [TsgcAMQP1ReceiverLink](../types/TsgcAMQP1ReceiverLink.md) |
| `TsgcAMQP1SenderLink CreateSenderLink(string aSession, string aName, string aTarget, TsgcAMQP1MethodOptions_CreateSenderLink aOptions)` | [TsgcAMQP1SenderLink](../types/TsgcAMQP1SenderLink.md) |
| `TsgcAMQP1Session CreateSession(string aName, TsgcAMQP1MethodOptions_SessionOpen aOptions)` | [TsgcAMQP1Session](../types/TsgcAMQP1Session.md) |
| `void Dispose()` | `void` |
| `void EnterCS()` | `void` |
| `bool GetMessage(string aSession, string aLink, int aTimeout)` | `bool` |
| `void LeaveCS()` | `void` |
| `void Ping()` | `void` |
| `bool PutCBSToken(TsgcAMQP1SenderLink aLink, string aName, string aTokenType, string aToken, int aExpiration, int aTimeout)` | `bool` |
| `void QueueClear()` | `void` |
| `bool SendMessage(string aSession, string aLink, string aText, string aMessageId, TsgcAMQP1MethodOptions_SendMessage aOptions)` | `bool` |
| `bool SendMessage(string aSession, string aLink, TsgcAMQP1Message aMessage, TsgcAMQP1MethodOptions_SendMessage aOptions)` | `bool` |
| `void SetNotifyEvents(TwsNotifyEvent Value)` | `void` |
| `void WriteData(string aText)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |

