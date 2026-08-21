# TsgcHTTPGoogleCloud_FCM_Client

unit: sgcHTTP
Edition: Standard

Add `sgcHTTP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `GoogleCloudOptions: TsgcHTTP_Google_Cloud_Options` | [TsgcHTTP_Google_Cloud_Options](../types/TsgcHTTP_Google_Cloud_Options.md) | `__property TsgcHTTP_Google_Cloud_Options * GoogleCloudOptions;` |
| `LogFile: TsgcGoogleCloudLogFile` | [TsgcGoogleCloudLogFile](../types/TsgcGoogleCloudLogFile.md) | `__property TsgcGoogleCloudLogFile * LogFile;` |
| `TLSOptions: TsgcHTTPTLS_Options` | [TsgcHTTPTLS_Options](../types/TsgcHTTPTLS_Options.md) | `__property TsgcHTTPTLS_Options * TLSOptions;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |
| `StripAuthOnCrossHostRedirect: Boolean` | `Boolean` | `__property bool StripAuthOnCrossHostRedirect;` |
| `NoInsecureRedirect: Boolean` | `Boolean` | `__property bool NoInsecureRedirect;` |
| `MaxChunkSize: Integer` | `Integer` | `__property int MaxChunkSize;` |
| `RejectPublicSuffixCookies: Boolean` | `Boolean` | `__property bool RejectPublicSuffixCookies;` |
| `UseExpect100Continue: Boolean` | `Boolean` | `__property bool UseExpect100Continue;` |
| `UseChunkedTransferEncoding: Boolean` | `Boolean` | `__property bool UseChunkedTransferEncoding;` |
| `MaxResponseSize: Int64` | `Int64` | `__property long long MaxResponseSize;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnAuthToken: TsgcOnAuthToken` | [TsgcOnAuthToken](../types/TsgcOnAuthToken.md) | `__property TsgcOnAuthToken * OnAuthToken;` |
| `OnAuthTokenError: TsgcOnAuthTokenError` | [TsgcOnAuthTokenError](../types/TsgcOnAuthTokenError.md) | `__property TsgcOnAuthTokenError * OnAuthTokenError;` |

## Methods

Delphi

```pascal
procedure LoadSettingsFromFile(const aFileName: String);
procedure Clear;
function RefreshToken(const aToken: string): Boolean;
```

C++Builder

```cpp
void __fastcall LoadSettingsFromFile(const UnicodeString aFileName);
void __fastcall Clear();
bool __fastcall RefreshToken(const UnicodeString aToken);
```

