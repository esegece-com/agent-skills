# TsgcTSAClient

unit: sgcSign_TSA

Add `sgcSign_TSA` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `URL: string` | `string` | `__property UnicodeString URL;` |
| `HashAlgorithm: TsgcHashAlgorithm` | [TsgcHashAlgorithm](../types/TsgcHashAlgorithm.md) | `__property TsgcHashAlgorithm HashAlgorithm;` |
| `Username: string` | `string` | `__property UnicodeString Username;` |
| `Password: string` | `string` | `__property UnicodeString Password;` |
| `Timeout: Integer` | `Integer` | `__property int Timeout;` |
| `IncludeCertificates: Boolean` | `Boolean` | `__property bool IncludeCertificates;` |
| `PolicyOID: string` | `string` | `__property UnicodeString PolicyOID;` |
| `NonceEnabled: Boolean` | `Boolean` | `__property bool NonceEnabled;` |
| `RequestFormat: TsgcTSARequestFormat` | [TsgcTSARequestFormat](../types/TsgcTSARequestFormat.md) | `__property TsgcTSARequestFormat RequestFormat;` |
| `SignOptions: TsgcTSASignOptions` | [TsgcTSASignOptions](../types/TsgcTSASignOptions.md) | `__property TsgcTSASignOptions * SignOptions;` |
| `KeyProvider: IsgcKeyProvider` | [IsgcKeyProvider](../types/IsgcKeyProvider.md) | `__property _di_IsgcKeyProvider KeyProvider;` |
| `HTTPOptions: TsgcSignHTTPOptions` | [TsgcSignHTTPOptions](../types/TsgcSignHTTPOptions.md) | `__property TsgcSignHTTPOptions * HTTPOptions;` |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnBeforeSendRequest: TsgcTSARequestEvent` | [TsgcTSARequestEvent](../types/TsgcTSARequestEvent.md) | `__property TsgcTSARequestEvent OnBeforeSendRequest;` |
| `OnAfterReceiveResponse: TsgcTSAResponseEvent` | [TsgcTSAResponseEvent](../types/TsgcTSAResponseEvent.md) | `__property TsgcTSAResponseEvent OnAfterReceiveResponse;` |
| `OnHTTPRequest: TsgcSignHTTPRequestEvent` | [TsgcSignHTTPRequestEvent](../types/TsgcSignHTTPRequestEvent.md) | `__property TsgcSignHTTPRequestEvent OnHTTPRequest;` |

## Methods

Delphi

```pascal
function GetTimestampToken(const aHash: TBytes; aAlgorithm: TsgcHashAlgorithm): TBytes;
function GetTimestampTokenBase64(const aHash: TBytes; aAlgorithm: TsgcHashAlgorithm): string;
function VerifyToken(const aToken, aHash: TBytes; aAlgorithm: TsgcHashAlgorithm; out aGenTime: TDateTime; out aSignerCertificate: TBytes; out aMessage: string): Boolean;
```

C++Builder

```cpp
System::DynamicArray<System::Byte> __fastcall GetTimestampToken(const System::DynamicArray<System::Byte> aHash, TsgcHashAlgorithm aAlgorithm);
UnicodeString __fastcall GetTimestampTokenBase64(const System::DynamicArray<System::Byte> aHash, TsgcHashAlgorithm aAlgorithm);
bool __fastcall VerifyToken(const System::DynamicArray<System::Byte> aToken, const System::DynamicArray<System::Byte> aHash, TsgcHashAlgorithm aAlgorithm, System::TDateTime &aGenTime, System::DynamicArray<System::Byte> &aSignerCertificate, UnicodeString &aMessage);
```

