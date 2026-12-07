# TsgcWSConnectionServer

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `string ALPNProtocol { get; }` | `string` |
| `bool Active { get; }` | `bool` |
| `TsgcWSConnectionAuthentication Authentication { get; set; }` | [TsgcWSConnectionAuthentication](TsgcWSConnectionAuthentication.md) |
| `bool CanFree { get; }` | `bool` |
| `bool CleanDisconnect { get; set; }` | `bool` |
| `int CloseCode { get; set; }` | `int` |
| `string CloseReason { get; set; }` | `string` |
| `DateTime CreatedAt { get; set; }` | `DateTime` |
| `object Data { get; set; }` | `object` |
| `bool Disconnected { get; set; }` | `bool` |
| `bool Enabled { get; }` | `bool` |
| `bool EnforceWebSocketVersion { get; set; }` | `bool` |
| `TsgcWSExtensions Extensions { get; set; }` | [TsgcWSExtensions](TsgcWSExtensions.md) |
| `DateTime FirstPing { get; set; }` | `DateTime` |
| `TwsFragmentedMessages FragmentedMessages { get; set; }` | [TwsFragmentedMessages](TwsFragmentedMessages.md) |
| `string Guid { get; }` | `string` |
| `TsgcWSHandShakeServer HandShake { get; }` | [TsgcWSHandShakeServer](TsgcWSHandShakeServer.md) |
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
| `string ServerOriginsAllowed { get; set; }` | `string` |
| `bool ServerSSL { get; set; }` | `bool` |
| `TwsSpecification Specification { get; set; }` | [TwsSpecification](TwsSpecification.md) |
| `List<string> Subscriptions { get; set; }` | `List<string>` |
| `TtcpEOFScanBuffer TCPEndOfFrameScanBuffer { get; set; }` | [TtcpEOFScanBuffer](TtcpEOFScanBuffer.md) |
| `TwsTransport Transport { get; set; }` | [TwsTransport](TwsTransport.md) |
| `string URL { get; }` | `string` |
| `bool ValidateUTF8 { get; set; }` | `bool` |
| `bool ValidateWebSocketKey { get; set; }` | `bool` |

## Events

| Event | Handler |
| --- | --- |
| `OnAuthentication` | [TsgcWSAuthenticationEvent](TsgcWSAuthenticationEvent.md) |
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
| `void SendResponseHTTP(string aContent, string aContentType)` | `void` |
| `void SetAuthenticationCloseCode(int aCloseCode)` | `void` |
| `void SetResolvedIP(string aIP)` | `void` |
| `bool Subscribed(string aChannel)` | `bool` |
| `string WriteAndWaitData(string aText, int aTimeOut)` | `string` |
| `Stream WriteAndWaitData(Stream aStream, int aSize, TwsStreaming aStreaming, int aTimeOut)` | `Stream` |
| `void WriteData(string aText, int aSize, TwsStreaming aStreaming)` | `void` |
| `void WriteData(Stream aStream, int aSize, TwsStreaming aStreaming)` | `void` |
| `void WriteSSEComment(string aText)` | `void` |
| `void WriteSSEEvent(string aEvent, string aData, string aID)` | `void` |

