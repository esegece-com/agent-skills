# TsgcHTTPGateway

unit: sgcHTTP_Gateway
Edition: Enterprise

Add `sgcHTTP_Gateway` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Handlers: TsgcHTTPGatewayHandlers` | [TsgcHTTPGatewayHandlers](../types/TsgcHTTPGatewayHandlers.md) | `__property TsgcHTTPGatewayHandlers * Handlers;` | Collection of handlers. Each handler maps a path pattern to a FastCGI or SCGI backend. |
| `ServerSoftware: string` | `string` | `__property UnicodeString ServerSoftware;` | Value sent to the backends in the SERVER_SOFTWARE variable. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string exposing the sgcWebSockets library version. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnBeforeRequest: TsgcHTTPGatewayBeforeRequestEvent` | [TsgcHTTPGatewayBeforeRequestEvent](../types/TsgcHTTPGatewayBeforeRequestEvent.md) | `__property TsgcHTTPGatewayBeforeRequestEvent OnBeforeRequest;` | Fires before a request is sent to the backend, so the CGI environment can be changed for that request. |
| `OnError: TsgcHTTPGatewayErrorEvent` | [TsgcHTTPGatewayErrorEvent](../types/TsgcHTTPGatewayErrorEvent.md) | `__property TsgcHTTPGatewayErrorEvent OnError;` | Fires when the gateway answers a request with an error of its own: 403, 502, 503 or 504. |
| `OnStdErr: TsgcHTTPGatewayStdErrEvent` | [TsgcHTTPGatewayStdErrEvent](../types/TsgcHTTPGatewayStdErrEvent.md) | `__property TsgcHTTPGatewayStdErrEvent OnStdErr;` | Fires when a FastCGI backend writes to its error stream, for example PHP errors and warnings. |

## Methods

Delphi

```pascal
function Process(ARequestInfo: TIdHTTPRequestInfo; AResponseInfo: TIdHTTPResponseInfo): Boolean;
```

C++Builder

```cpp
bool __fastcall Process(TIdHTTPRequestInfo * ARequestInfo, TIdHTTPResponseInfo * AResponseInfo);
```

| Methods | Description |
| --- | --- |
| `Process` | Forwards an HTTP request to the backend of the first matching handler and fills the response. Returns False when no handler matches. |

