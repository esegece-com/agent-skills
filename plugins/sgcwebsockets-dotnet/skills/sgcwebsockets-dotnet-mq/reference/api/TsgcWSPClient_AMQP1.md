# TsgcWSPClient_AMQP1

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcWebSocket_Protocols

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcWSAMQP1Client_Options AMQPOptions { get; set; }` | [TsgcWSAMQP1Client_Options](../types/TsgcWSAMQP1Client_Options.md) |
| `TsgcTCPComponent_Client Client { get; set; }` | [TsgcTCPComponent_Client](../types/TsgcTCPComponent_Client.md) |
| `string Guid { get; set; }` | `string` |
| `string ID { get; set; }` | `string` |
| `SynchronizationContext MainThreadContext { get; set; }` | `SynchronizationContext` |
| `TwsNotifyEvent NotifyEvents { get; set; }` | [TwsNotifyEvent](../types/TwsNotifyEvent.md) |
| `string Version { get; }` | `string` |

## Events

| Event | Handler |
| --- | --- |
| `OnAMQPBeforeReadFrame` | [TsgcWSAMQP1BeforeReadFrameEvent](../types/TsgcWSAMQP1BeforeReadFrameEvent.md) |
| `OnAMQPBeforeWriteFrame` | [TsgcWSAMQP1BeforeWriteFrameEvent](../types/TsgcWSAMQP1BeforeWriteFrameEvent.md) |
| `OnAMQPClose` | [TsgcWSAMQP1CloseEvent](../types/TsgcWSAMQP1CloseEvent.md) |
| `OnAMQPConnect` | [TsgcWSAMQP1ConnectEvent](../types/TsgcWSAMQP1ConnectEvent.md) |
| `OnAMQPDisconnect` | [TsgcWSAMQP1DisconnectEvent](../types/TsgcWSAMQP1DisconnectEvent.md) |
| `OnAMQPException` | [TsgcWSAMQP1ExceptionEvent](../types/TsgcWSAMQP1ExceptionEvent.md) |
| `OnAMQPLinkClose` | [TsgcWSAMQP1LinkCloseEvent](../types/TsgcWSAMQP1LinkCloseEvent.md) |
| `OnAMQPLinkOpen` | [TsgcWSAMQP1LinkOpenEvent](../types/TsgcWSAMQP1LinkOpenEvent.md) |
| `OnAMQPMessage` | [TsgcWSAMQP1MessageEvent](../types/TsgcWSAMQP1MessageEvent.md) |
| `OnAMQPMessageSent` | [TsgcWSAMQP1MessageSentEvent](../types/TsgcWSAMQP1MessageSentEvent.md) |
| `OnAMQPMessageSentAck` | [TsgcWSAMQP1MessageSentAckEvent](../types/TsgcWSAMQP1MessageSentAckEvent.md) |
| `OnAMQPSASLAuthentication` | [TsgcWSAMQP1SASLAuthenticationEvent](../types/TsgcWSAMQP1SASLAuthenticationEvent.md) |
| `OnAMQPSessionClose` | [TsgcWSAMQP1SessionCloseEvent](../types/TsgcWSAMQP1SessionCloseEvent.md) |
| `OnAMQPSessionOpen` | [TsgcWSAMQP1SessionOpenEvent](../types/TsgcWSAMQP1SessionOpenEvent.md) |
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
| `void Close()` | `void` |
| `void CloseLink(string aSession, string aName)` | `void` |
| `void CloseSession(string aName)` | `void` |
| `bool CreateAzureCbsJWT(string aName, string aNamespace, string aEntityName, string aTenant, string aApplicationId, string aSecret, int aListeningPort, int aExpiration, int aTimeout, bool aRaiseIfError)` | `bool` |
| `bool CreateAzureCbsSasToken(string aName, string aNamespace, string aEntityName, string aKeyName, string aKeyValue, int aExpiration, int aTimeout, bool aRaiseIfError)` | `bool` |
| `void CreateReceiverLink(string aSession, string aName, string aSource)` | `void` |
| `void CreateSenderLink(string aSession, string aName, string aTarget)` | `void` |
| `void CreateSession(string aName)` | `void` |
| `bool GetMessage(string aSession, string aLink, int aTimeout)` | `bool` |
| `void Ping()` | `void` |
| `void SendMessage(string aSession, string aLink, string aText, string aMessageId)` | `void` |

