# TsgcWSConnection

kind: class
unit: sgcWebSocket_Classes

## Overview

TsgcWSConnection is a wrapper for client WebSocket connections. You can access this object in Server or Client Events.

**Methods**

**WriteData:** sends a message to the client.

**WriteSSEEvent:** writes one server-sent event to a connection whose Transport is trpSSE: an "event:" line with the event name (omitted when empty), an "id:" line with the id (omitted when empty), one "data:" line per line of the data, and the blank line that ends the event. CR and LF are removed from the event name and the id. The whole event is written under the critical section of the connection, so it never interleaves with another write, and it is queued as one item when a text queue is configured. It does nothing on any other transport.

**WriteSSEComment:** writes a comment line (": text") and the blank line to a trpSSE connection. Browsers ignore a comment, so it is the way to keep an idle stream alive through a proxy. Comments are never queued.

**Close:** sends a close message to other peer. A "CloseCode" can be specified optionally. By default, the value sent is NORMAL close code. If you send a negative close code, the reason for closing will not be sent.

**Disconnect:** close client connection from the server side. A "CloseCode" can be specified optionally.

**Ping:** sends a ping to the client.

**AddTCPEndOfFrame:** if connection is plain TCP, allows you to set which byte/s define the end of message. Message is buffered till is received completely.

**Subscribed:** returns if the connection is subscribed to a custom channel.

**Subscribe:** subscribe this connection to a channel. Later you can Broadcast a message from server component to all connections subscribed to this channel.

**UnSubscribe:** unsubscribe this connection from a channel.

**Properties**

**Protocol:** returns sub-protocol used on this connection.

**IP:** returns Peer IP Address.

**Port:** returns Peer Port.

**LocalIP:** returns Host IP Address.

**LocalPort:** returns Host Port.

**URL:** returns URL requested by the client.

**Guid:** returns connection ID.

**HeadersRequest:** returns a list of Headers received on Request.

**HeadersResponse:** returns a list of Headers sent as Response.

**RecBytes:** number of bytes received.

**SendBytes:** number of bytes sent.

**PendingCount:** number of messages still queued for this connection, added across the three priority levels of QueueOptions. Returns 0 when nothing is queued, and reading it allocates nothing. Use it to run a credit window on top of the OnQueueDrained event, or to detect a consumer that is falling behind. This property is read-only, and it is available on the managed .NET connection with the same meaning.

**Transport:** returns the transport type of connection:

**trpRFC6455:** a normal WebSocket connection.

**trpHixie76:** a WebSocket connection using draft WebSocket spec.

**trpSSE:** a Server-Sent Events connection.

**trpTCP:** plain TCP connection.

**TCPEndOfFrameScanBuffer:** allows defining which method use to find end of message (if using trpTCP as transport).

**eofScanNone:** every time a new packet arrives, the OnBinary event is called.

**eofScanLatestBytes:** if latest bytes are equal to bytes added with AddTCPEndOfFrame method, OnBinary message is called, otherwise this packet is buffered

**eofScanAllBytes:** searches in the entire packet for bytes equal to bytes added with the AddTCPEndOfFrame method. If found, the OnBinary event is called, otherwise this packet is buffered

**Data:** user session data object, here you can pass an object and access this every time you need, for example: you can pass a connection to a database, user session properties...

## Properties

| Delphi | Type |
| --- | --- |
| `Extensions: TsgcWSExtensions` | [TsgcWSExtensions](./TsgcWSExtensions.md) |
| `QueueOptions: TsgcWSQueueOptions` | [TsgcWSQueueOptions](./TsgcWSQueueOptions.md) |
| `PendingCount: Integer (read-only)` | `Integer` |
| `CloseCode: Integer` | `Integer` |
| `MsgError: String` | `String` |
| `Specification: TwsSpecification` | [TwsSpecification](./TwsSpecification.md) |
| `CloseReason: String` | `String` |
| `Masked: Boolean` | `Boolean` |
| `Protocol: String` | `String` |
| `URL: String (read-only)` | `String` |
| `ValidateUTF8: Boolean` | `Boolean` |
| `RaiseDisconnectExceptions: Boolean` | `Boolean` |
| `FragmentedMessages: TwsFragmentedMessages` | [TwsFragmentedMessages](./TwsFragmentedMessages.md) |
| `CleanDisconnect: Boolean` | `Boolean` |
| `Subscriptions: TStringList` | `TStringList` |
| `LastSubscription: String` | `String` |
| `LastUnSubscription: String` | `String` |
| `Disconnected: Boolean` | `Boolean` |
| `LastPing: TDateTime` | `TDateTime` |
| `FirstPing: TDateTime` | `TDateTime` |
| `LastPong: TDateTime` | `TDateTime` |
| `HeadersResponse: TStringList (read-only)` | `TStringList` |
| `Enabled: Boolean (read-only)` | `Boolean` |
| `MsgReceived: String` | `String` |
| `MsgBinaryReceived: TMemoryStream` | `TMemoryStream` |
| `MsgException: String` | `String` |
| `TCPEndOfFrameScanBuffer: TtcpEOFScanBuffer` | [TtcpEOFScanBuffer](./TtcpEOFScanBuffer.md) |
| `Active: Boolean (read-only)` | `Boolean` |
| `Guid: String (read-only)` | `String` |
| `IP: String (read-only)` | `String` |
| `PeerIP: String (read-only)` | `String` |
| `LocalIP: String (read-only)` | `String` |
| `LocalPort: Integer (read-only)` | `Integer` |
| `Port: Integer (read-only)` | `Integer` |
| `IPVersion: TwsIPVersion (read-only)` | [TwsIPVersion](./TwsIPVersion.md) |
| `RecBytes: Int64` | `Int64` |
| `SendBytes: Int64` | `Int64` |
| `Transport: TwsTransport` | [TwsTransport](./TwsTransport.md) |
| `CanFree: Boolean (read-only)` | `Boolean` |
| `LastMsgRcv: TDateTime` | `TDateTime` |
| `CreatedAt: TDateTime` | `TDateTime` |
| `RawException: Exception` | `Exception` |
| `Data: TObject` | `TObject` |

## Events

| Delphi | Type |
| --- | --- |
| `OnUpdate: TsgcWSUpdateEvent` | [TsgcWSUpdateEvent](./TsgcWSUpdateEvent.md) |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](./TsgcWSMessageEvent.md) |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](./TsgcWSBinaryEvent.md) |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](./TsgcWSFragmentedEvent.md) |
| `OnSubscription: TsgcWSSubscriptionEvent` | [TsgcWSSubscriptionEvent](./TsgcWSSubscriptionEvent.md) |
| `OnUnSubscription: TsgcWSSubscriptionEvent` | [TsgcWSSubscriptionEvent](./TsgcWSSubscriptionEvent.md) |
| `OnHandshake: TsgcWSHandshakeEvent` | [TsgcWSHandshakeEvent](./TsgcWSHandshakeEvent.md) |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](./TsgcWSSendBufferFullEvent.md) |

## Methods

```pascal
procedure DoSubscribe(const aChannels: String);
procedure DoUnSubscribe(const aChannels: String);
function Subscribed(const aChannel: String): Boolean;
procedure Disconnect;
procedure Disconnect(const aCloseCode: Integer);
procedure Close;
procedure Close(const aCloseCode: Integer);
procedure Ping(const aText: string);
function Ping(const aText: string; aTimeOut: Integer): Boolean;
procedure WriteData(const aText: string; const aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
procedure WriteData(const aStream: TStream; const aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone);
function WriteAndWaitData(const aText: String; const aTimeOut: Integer = 10000): string;
function WriteAndWaitData(const aStream: TStream; const aSize: Integer = 0; const aStreaming: TwsStreaming = stmNone; const aTimeOut: Integer = 10000): TStream;
procedure AddTCPEndOfFrame(aByte: Byte);
procedure ClearTCPEndOfFrame;
procedure BeforeDestruction;
procedure SetResolvedIP(const aIP: String);
procedure Free;
```

