# TsgcHTTP_JWT_Client

unit: sgcHTTP
Edition: Standard

Add `sgcHTTP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `JWTOptions: TsgcHTTP_JWT_Client_Options` | [TsgcHTTP_JWT_Client_Options](../types/TsgcHTTP_JWT_Client_Options.md) | `__property TsgcHTTP_JWT_Client_Options * JWTOptions;` | Token configuration: algorithm, signing key material, standard claims and custom header/payload entries. |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only string exposing the sgcWebSockets library version. |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnAuthToken: TsgcOnAuthToken` | [TsgcOnAuthToken](../types/TsgcOnAuthToken.md) | `__property TsgcOnAuthToken * OnAuthToken;` |
| `OnAuthTokenError: TsgcOnAuthTokenError` | [TsgcOnAuthTokenError](../types/TsgcOnAuthTokenError.md) | `__property TsgcOnAuthTokenError * OnAuthTokenError;` |

## Methods

Delphi

```pascal
procedure Start;
function Sign: string;
```

C++Builder

```cpp
void __fastcall Start();
UnicodeString __fastcall Sign();
```

| Methods | Description |
| --- | --- |
| `Start` | Signs the configured JWT and delivers it as a Bearer token to the host HTTP / WebSocket client. |
| `Sign` | Builds, signs and returns the encoded JWT (header.payload.signature) as a single compact-serialization string. |

