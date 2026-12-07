# TsgcWSConnectionServer

kind: class
unit: sgcServer_Indy_Base

## Properties

| Delphi | Type |
| --- | --- |
| `ServerOriginsAllowed: String` | `String` |
| `ServerSSL: Boolean` | `Boolean` |
| `EnforceWebSocketVersion: Boolean` | `Boolean` |
| `ValidateWebSocketKey: Boolean` | `Boolean` |
| `TLS: Boolean (read-only)` | `Boolean` |
| `HandShake: TsgcWSHandShakeServer (read-only)` | [TsgcWSHandShakeServer](./TsgcWSHandShakeServer.md) |
| `Authentication: TsgcWSConnectionAuthentication` | [TsgcWSConnectionAuthentication](./TsgcWSConnectionAuthentication.md) |
| `IOHandlerType: TwsIOHandler` | [TwsIOHandler](./TwsIOHandler.md) |
| `ReadTimeOut: Integer` | `Integer` |
| `MaxMessageSize: Int64` | `Int64` |
| `MaxControlFramesPerSecond: Integer` | `Integer` |
| `HeadersRequest: TIdHeaderList (read-only)` | [TIdHeaderList](./TIdHeaderList.md) |
| `Forward_HTTP: TsgcWSServerForwardHTTP (read-only)` | [TsgcWSServerForwardHTTP](./TsgcWSServerForwardHTTP.md) |
| `HTTP2StreamIdentifierRequest: Integer` | `Integer` |
| `Software: string` | `string` |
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
| `OnAuthentication: TsgcWSAuthenticationEvent` | [TsgcWSAuthenticationEvent](./TsgcWSAuthenticationEvent.md) |
| `OnSSECustomizeHeaders: TsgcWSSSECustomizeHeadersEvent` | [TsgcWSSSECustomizeHeadersEvent](./TsgcWSSSECustomizeHeadersEvent.md) |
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
procedure SetAuthenticationCloseCode(const aCloseCode: Integer);
procedure SendResponseHTTP(const aContent, aContentType: String);
procedure DisconnectPeer(aCallOnDisconnectIfClosed: Boolean = False);
procedure Disconnect;
procedure Disconnect(const aCloseCode: Integer);
procedure Close;
procedure Close(const aCloseCode: Integer);
procedure WriteSSEEvent(const aEvent, AData: string; const aID: string = '');
procedure WriteSSEComment(const AText: string);
procedure DoSubscribe(const aChannels: String);
procedure DoUnSubscribe(const aChannels: String);
function Subscribed(const aChannel: String): Boolean;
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

