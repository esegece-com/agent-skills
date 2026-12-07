# TsgcWSAPIServer_OpenAPI

unit: sgcWebSocket_Server_API_OpenAPI
Edition: Enterprise

Add `sgcWebSocket_Server_API_OpenAPI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OpenAPIOptions: TsgcOpenAPIServer_Options` | [TsgcOpenAPIServer_Options](../types/TsgcOpenAPIServer_Options.md) | `__property TsgcOpenAPIServer_Options * OpenAPIOptions;` |
| `Server: TsgcWSComponent_Server` | [TsgcWSComponent_Server](../types/TsgcWSComponent_Server.md) | `__property TsgcWSComponent_Server * Server;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |
| `Dispatcher: IsgcOpenAPIDispatcher` | [IsgcOpenAPIDispatcher](../types/IsgcOpenAPIDispatcher.md) | `__property _di_IsgcOpenAPIDispatcher Dispatcher;` |
| `RawMessages: Boolean` | `Boolean` | `__property bool RawMessages;` |
| `QueueMessages: Boolean` | `Boolean` | `__property bool QueueMessages;` |
| `LastError: string (read-only)` | `string` | `__property UnicodeString LastError /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnRequest: TsgcOpenAPIRequestEvent` | [TsgcOpenAPIRequestEvent](../types/TsgcOpenAPIRequestEvent.md) | `__property TsgcOpenAPIRequestEvent OnRequest;` |
| `OnBeforeRequest: TsgcOpenAPIBeforeRequestEvent` | [TsgcOpenAPIBeforeRequestEvent](../types/TsgcOpenAPIBeforeRequestEvent.md) | `__property TsgcOpenAPIBeforeRequestEvent OnBeforeRequest;` |
| `OnAfterRequest: TsgcOpenAPIAfterRequestEvent` | [TsgcOpenAPIAfterRequestEvent](../types/TsgcOpenAPIAfterRequestEvent.md) | `__property TsgcOpenAPIAfterRequestEvent OnAfterRequest;` |
| `OnValidationError: TsgcOpenAPIValidationErrorEvent` | [TsgcOpenAPIValidationErrorEvent](../types/TsgcOpenAPIValidationErrorEvent.md) | `__property TsgcOpenAPIValidationErrorEvent OnValidationError;` |
| `OnAuthenticate: TsgcOpenAPIAuthenticateEvent` | [TsgcOpenAPIAuthenticateEvent](../types/TsgcOpenAPIAuthenticateEvent.md) | `__property TsgcOpenAPIAuthenticateEvent OnAuthenticate;` |
| `OnException: TsgcOpenAPIExceptionEvent` | [TsgcOpenAPIExceptionEvent](../types/TsgcOpenAPIExceptionEvent.md) | `__property TsgcOpenAPIExceptionEvent OnException;` |
| `OnValidateAPIKey: TsgcOpenAPIValidateAPIKeyEvent` | [TsgcOpenAPIValidateAPIKeyEvent](../types/TsgcOpenAPIValidateAPIKeyEvent.md) | `__property TsgcOpenAPIValidateAPIKeyEvent OnValidateAPIKey;` |
| `OnValidateBasic: TsgcOpenAPIValidateBasicEvent` | [TsgcOpenAPIValidateBasicEvent](../types/TsgcOpenAPIValidateBasicEvent.md) | `__property TsgcOpenAPIValidateBasicEvent OnValidateBasic;` |
| `OnValidateBearer: TsgcOpenAPIValidateBearerEvent` | [TsgcOpenAPIValidateBearerEvent](../types/TsgcOpenAPIValidateBearerEvent.md) | `__property TsgcOpenAPIValidateBearerEvent OnValidateBearer;` |
| `OnConnect: TsgcWSConnectEvent` | [TsgcWSConnectEvent](../types/TsgcWSConnectEvent.md) | `__property TsgcWSConnectEvent OnConnect;` |
| `OnDisconnect: TsgcWSDisconnectEvent` | [TsgcWSDisconnectEvent](../types/TsgcWSDisconnectEvent.md) | `__property TsgcWSDisconnectEvent OnDisconnect;` |
| `OnMessage: TsgcWSMessageEvent` | [TsgcWSMessageEvent](../types/TsgcWSMessageEvent.md) | `__property TsgcWSMessageEvent OnMessage;` |
| `OnBinary: TsgcWSBinaryEvent` | [TsgcWSBinaryEvent](../types/TsgcWSBinaryEvent.md) | `__property TsgcWSBinaryEvent OnBinary;` |
| `OnFragmented: TsgcWSFragmentedEvent` | [TsgcWSFragmentedEvent](../types/TsgcWSFragmentedEvent.md) | `__property TsgcWSFragmentedEvent OnFragmented;` |
| `OnError: TsgcWSErrorEvent` | [TsgcWSErrorEvent](../types/TsgcWSErrorEvent.md) | `__property TsgcWSErrorEvent OnError;` |
| `OnSendBufferFull: TsgcWSSendBufferFullEvent` | [TsgcWSSendBufferFullEvent](../types/TsgcWSSendBufferFullEvent.md) | `__property TsgcWSSendBufferFullEvent OnSendBufferFull;` |
| `OnQueueDrained: TsgcWSQueueDrainedEvent` | [TsgcWSQueueDrainedEvent](../types/TsgcWSQueueDrainedEvent.md) | `__property TsgcWSQueueDrainedEvent OnQueueDrained;` |

## Methods

Delphi

```pascal
procedure LoadFromFile(const aFileName: string);
procedure LoadFromString(const aSpec: string);
procedure KeepAlive(const aConnection: TsgcWSConnection; const aMessage: string);
procedure BeforeDestruction;
procedure QueueClear;
```

C++Builder

```cpp
void __fastcall LoadFromFile(const UnicodeString aFileName);
void __fastcall LoadFromString(const UnicodeString aSpec);
void __fastcall KeepAlive(TsgcWSConnection * const aConnection, const UnicodeString aMessage);
void __fastcall BeforeDestruction();
void __fastcall QueueClear();
```

