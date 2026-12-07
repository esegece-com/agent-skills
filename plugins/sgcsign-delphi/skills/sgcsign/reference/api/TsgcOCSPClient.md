# TsgcOCSPClient

unit: sgcSign_OCSP

Add `sgcSign_OCSP` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Timeout: Integer` | `Integer` | `__property int Timeout;` |
| `NonceEnabled: Boolean` | `Boolean` | `__property bool NonceEnabled;` |
| `HTTPOptions: TsgcSignHTTPOptions` | [TsgcSignHTTPOptions](../types/TsgcSignHTTPOptions.md) | `__property TsgcSignHTTPOptions * HTTPOptions;` |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnHTTPRequest: TsgcSignHTTPRequestEvent` | [TsgcSignHTTPRequestEvent](../types/TsgcSignHTTPRequestEvent.md) | `__property TsgcSignHTTPRequestEvent OnHTTPRequest;` |

## Methods

Delphi

```pascal
function CheckCertificateAuto(const aCertData, aIssuerData: TBytes) : TsgcVerificationStatus;
function CheckCertificateURL(const aCertData, aIssuerData: TBytes; const aOCSPURL: string): TsgcVerificationStatus;
function GetRawOCSPResponse(const aCertData, aIssuerData: TBytes; const aOCSPURL: string): TBytes;
function BuildCertID(const aCertData, aIssuerData: TBytes; aHashAlgorithm: TsgcHashAlgorithm = haSHA1): TBytes;
function HashIssuerName(const aIssuerData: TBytes; aHashAlgorithm: TsgcHashAlgorithm = haSHA1): TBytes;
function HashIssuerKey(const aIssuerData: TBytes; aHashAlgorithm: TsgcHashAlgorithm = haSHA1): TBytes;
```

C++Builder

```cpp
TsgcVerificationStatus __fastcall CheckCertificateAuto(const System::DynamicArray<System::Byte> aCertData, const System::DynamicArray<System::Byte> aIssuerData);
TsgcVerificationStatus __fastcall CheckCertificateURL(const System::DynamicArray<System::Byte> aCertData, const System::DynamicArray<System::Byte> aIssuerData, const UnicodeString aOCSPURL);
System::DynamicArray<System::Byte> __fastcall GetRawOCSPResponse(const System::DynamicArray<System::Byte> aCertData, const System::DynamicArray<System::Byte> aIssuerData, const UnicodeString aOCSPURL);
System::DynamicArray<System::Byte> __fastcall BuildCertID(const System::DynamicArray<System::Byte> aCertData, const System::DynamicArray<System::Byte> aIssuerData, TsgcHashAlgorithm aHashAlgorithm = haSHA1);
System::DynamicArray<System::Byte> __fastcall HashIssuerName(const System::DynamicArray<System::Byte> aIssuerData, TsgcHashAlgorithm aHashAlgorithm = haSHA1);
System::DynamicArray<System::Byte> __fastcall HashIssuerKey(const System::DynamicArray<System::Byte> aIssuerData, TsgcHashAlgorithm aHashAlgorithm = haSHA1);
```

