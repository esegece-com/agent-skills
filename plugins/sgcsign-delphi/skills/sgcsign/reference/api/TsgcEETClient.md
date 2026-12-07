# TsgcEETClient

unit: sgcSign_EET_Client

Add `sgcSign_EET_Client` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `LastRequestXML: string (read-only)` | `string` | `__property UnicodeString LastRequestXML /* read-only */;` |
| `LastResponseXML: string (read-only)` | `string` | `__property UnicodeString LastResponseXML /* read-only */;` |
| `LastStatusCode: Integer (read-only)` | `Integer` | `__property int LastStatusCode /* read-only */;` |
| `LastTransactionId: string (read-only)` | `string` | `__property UnicodeString LastTransactionId /* read-only */;` |
| `LastMessageUUID: string (read-only)` | `string` | `__property UnicodeString LastMessageUUID /* read-only */;` |
| `LastVerificationDetails: string (read-only)` | `string` | `__property UnicodeString LastVerificationDetails /* read-only */;` |
| `LastResponse: TsgcEETResponse (read-only)` | [TsgcEETResponse](../types/TsgcEETResponse.md) | `__property TsgcEETResponse LastResponse /* read-only */;` |
| `KeyProvider: IsgcKeyProvider` | [IsgcKeyProvider](../types/IsgcKeyProvider.md) | `__property _di_IsgcKeyProvider KeyProvider;` |
| `Environment: TsgcEETEnvironment` | [TsgcEETEnvironment](../types/TsgcEETEnvironment.md) | `__property TsgcEETEnvironment Environment;` |
| `URL: string` | `string` | `__property UnicodeString URL;` |
| `VerificationMode: Boolean` | `Boolean` | `__property bool VerificationMode;` |
| `HTTPOptions: TsgcSignHTTPOptions` | [TsgcSignHTTPOptions](../types/TsgcSignHTTPOptions.md) | `__property TsgcSignHTTPOptions * HTTPOptions;` |
| `Timeout: Integer` | `Integer` | `__property int Timeout;` |
| `VerifyResponseSignature: Boolean` | `Boolean` | `__property bool VerifyResponseSignature;` |
| `TrustedCertificates: TStrings` | `TStrings` | `__property TStrings * TrustedCertificates;` |
| `RequireTrustedChain: Boolean` | `Boolean` | `__property bool RequireTrustedChain;` |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnBeforeSend: TsgcEETBeforeSendEvent` | [TsgcEETBeforeSendEvent](../types/TsgcEETBeforeSendEvent.md) | `__property TsgcEETBeforeSendEvent OnBeforeSend;` |
| `OnAfterReceive: TsgcEETAfterReceiveEvent` | [TsgcEETAfterReceiveEvent](../types/TsgcEETAfterReceiveEvent.md) | `__property TsgcEETAfterReceiveEvent OnAfterReceive;` |
| `OnWarning: TsgcEETCodeEvent` | [TsgcEETCodeEvent](../types/TsgcEETCodeEvent.md) | `__property TsgcEETCodeEvent OnWarning;` |
| `OnError: TsgcEETCodeEvent` | [TsgcEETCodeEvent](../types/TsgcEETCodeEvent.md) | `__property TsgcEETCodeEvent OnError;` |
| `OnHTTPRequest: TsgcSignHTTPRequestEvent` | [TsgcSignHTTPRequestEvent](../types/TsgcSignHTTPRequestEvent.md) | `__property TsgcSignHTTPRequestEvent OnHTTPRequest;` |

## Methods

Delphi

```pascal
function BuildMessage(const aSale: TsgcEETSale): string;
function Send(const aSale: TsgcEETSale): TsgcEETResponse;
function SendRaw(const aEnvelopeXML: string): TsgcEETResponse;
function Resend(const aSale: TsgcEETSale): TsgcEETResponse;
```

C++Builder

```cpp
UnicodeString __fastcall BuildMessage(const TsgcEETSale &aSale);
TsgcEETResponse __fastcall Send(const TsgcEETSale &aSale);
TsgcEETResponse __fastcall SendRaw(const UnicodeString aEnvelopeXML);
TsgcEETResponse __fastcall Resend(const TsgcEETSale &aSale);
```

