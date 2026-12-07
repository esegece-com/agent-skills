# TsgcWSConnection

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Overview

TsgcWSConnection is a wrapper for client WebSocket connections. You can access this object in Server or Client Events.

#### Methods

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

#### Properties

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

| Property | Type |
| --- | --- |
| `string ALPNProtocol { get; }` | `string` |
| `bool Active { get; }` | `bool` |
| `bool CanFree { get; }` | `bool` |
| `bool CleanDisconnect { get; set; }` | `bool` |
| `int CloseCode { get; set; }` | `int` |
| `string CloseReason { get; set; }` | `string` |
| `DateTime CreatedAt { get; set; }` | `DateTime` |
| `object Data { get; set; }` | `object` |
| `bool Disconnected { get; set; }` | `bool` |
| `bool Enabled { get; }` | `bool` |
| `TsgcWSExtensions Extensions { get; set; }` | [TsgcWSExtensions](TsgcWSExtensions.md) |
| `DateTime FirstPing { get; set; }` | `DateTime` |
| `TwsFragmentedMessages FragmentedMessages { get; set; }` | [TwsFragmentedMessages](TwsFragmentedMessages.md) |
| `string Guid { get; }` | `string` |
| `List<string> HeadersRequest { get; }` | `List<string>` |
| `List<string> HeadersResponse { get; }` | `List<string>` |
| `string IP { get; }` | `string` |
| `TwsIPVersion IPVersion { get; }` | [TwsIPVersion](TwsIPVersion.md) |
| `DateTime LastMsgRcv { get; set; }` | `DateTime` |
| `DateTime LastPing { get; set; }` | `DateTime` |
| `DateTime LastPong { get; set; }` | `DateTime` |
| `string LastSubscription { get; set; }` | `string` |
| `string LastUnSubscription { get; set; }` | `string` |
| `string LocalIP { get; }` | `string` |
| `int LocalPort { get; }` | `int` |
| `bool Masked { get; set; }` | `bool` |
| `MemoryStream MsgBinaryReceived { get; set; }` | `MemoryStream` |
| `string MsgError { get; set; }` | `string` |
| `string MsgException { get; set; }` | `string` |
| `string MsgReceived { get; set; }` | `string` |
| `string PeerIP { get; }` | `string` |
| `int PendingCount { get; }` | `int` |
| `int Port { get; }` | `int` |
| `string Protocol { get; set; }` | `string` |
| `TsgcWSQueueOptions QueueOptions { get; set; }` | [TsgcWSQueueOptions](TsgcWSQueueOptions.md) |
| `bool RaiseDisconnectExceptions { get; set; }` | `bool` |
| `Exception RawException { get; set; }` | `Exception` |
| `long RecBytes { get; set; }` | `long` |
| `long SendBytes { get; set; }` | `long` |
| `TwsSpecification Specification { get; set; }` | [TwsSpecification](TwsSpecification.md) |
| `List<string> Subscriptions { get; set; }` | `List<string>` |
| `TtcpEOFScanBuffer TCPEndOfFrameScanBuffer { get; set; }` | [TtcpEOFScanBuffer](TtcpEOFScanBuffer.md) |
| `TwsTransport Transport { get; set; }` | [TwsTransport](TwsTransport.md) |
| `string URL { get; }` | `string` |
| `bool ValidateUTF8 { get; set; }` | `bool` |

## Events

| Event | Handler |
| --- | --- |
| `OnBinary` | [TsgcWSBinaryEvent](TsgcWSBinaryEvent.md) |
| `OnFragmented` | [TsgcWSFragmentedEvent](TsgcWSFragmentedEvent.md) |
| `OnHandshake` | [TsgcWSHandshakeEvent](TsgcWSHandshakeEvent.md) |
| `OnMessage` | [TsgcWSMessageEvent](TsgcWSMessageEvent.md) |
| `OnQueueDrained` | [TsgcWSQueueDrainedEvent](TsgcWSQueueDrainedEvent.md) |
| `OnSSECustomizeHeaders` | [TsgcWSSSECustomizeHeadersEvent](TsgcWSSSECustomizeHeadersEvent.md) |
| `OnSendBufferFull` | [TsgcWSSendBufferFullEvent](TsgcWSSendBufferFullEvent.md) |
| `OnSubscription` | [TsgcWSSubscriptionEvent](TsgcWSSubscriptionEvent.md) |
| `OnUnSubscription` | [TsgcWSSubscriptionEvent](TsgcWSSubscriptionEvent.md) |
| `OnUpdate` | [TsgcWSUpdateEvent](TsgcWSUpdateEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddTCPEndOfFrame(byte aByte)` | `void` |
| `void ClearTCPEndOfFrame()` | `void` |
| `void Close()` | `void` |
| `void Close(int aCloseCode)` | `void` |
| `void Disconnect()` | `void` |
| `void Disconnect(int aCloseCode)` | `void` |
| `void DoSubscribe(string aChannels)` | `void` |
| `void DoUnSubscribe(string aChannels)` | `void` |
| `void Ping(string aText)` | `void` |
| `bool Ping(string aText, int aTimeOut)` | `bool` |
| `void SetResolvedIP(string aIP)` | `void` |
| `bool Subscribed(string aChannel)` | `bool` |
| `string WriteAndWaitData(string aText, int aTimeOut)` | `string` |
| `Stream WriteAndWaitData(Stream aStream, int aSize, TwsStreaming aStreaming, int aTimeOut)` | `Stream` |
| `void WriteData(string aText, int aSize, TwsStreaming aStreaming)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |
| `void WriteSSEComment(string aText)` | `void` |
| `void WriteSSEEvent(string aEvent, string aData, string aID)` | `void` |

