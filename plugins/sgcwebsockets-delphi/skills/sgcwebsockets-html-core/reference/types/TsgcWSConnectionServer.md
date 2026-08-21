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
| `HandShake: TsgcWSHandShakeServer (read-only)` | `TsgcWSHandShakeServer` |
| `Authentication: TsgcWSConnectionAuthentication` | `TsgcWSConnectionAuthentication` |
| `IOHandlerType: TwsIOHandler` | `TwsIOHandler` |
| `ReadTimeOut: Integer` | `Integer` |
| `MaxMessageSize: Int64` | `Int64` |
| `MaxControlFramesPerSecond: Integer` | `Integer` |
| `HeadersRequest: TIdHeaderList (read-only)` | `TIdHeaderList` |
| `Forward_HTTP: TsgcWSServerForwardHTTP (read-only)` | `TsgcWSServerForwardHTTP` |

## Events

| Delphi | Type |
| --- | --- |
| `OnAuthentication: TsgcWSAuthenticationEvent` | `TsgcWSAuthenticationEvent` |
| `OnSSECustomizeHeaders: TsgcWSSSECustomizeHeadersEvent` | `TsgcWSSSECustomizeHeadersEvent` |

## Methods

```pascal
procedure SetAuthenticationCloseCode(const aCloseCode: Integer);
procedure SendResponseHTTP(const aContent, aContentType: String);
procedure DisconnectPeer(aCallOnDisconnectIfClosed : Boolean = False);
procedure Disconnect;
procedure Close;
```

