# TsgcPEMKeyProvider

unit: sgcSign_KeyProvider_PEM

Add `sgcSign_KeyProvider_PEM` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Certificate: TsgcX509Certificate (read-only)` | [TsgcX509Certificate](../types/TsgcX509Certificate.md) | `__property TsgcX509Certificate * Certificate /* read-only */;` |
| `CertificateLoaded: Boolean (read-only)` | `Boolean` | `__property bool CertificateLoaded /* read-only */;` |
| `HashAlgorithm: TsgcHashAlgorithm` | [TsgcHashAlgorithm](../types/TsgcHashAlgorithm.md) | `__property TsgcHashAlgorithm HashAlgorithm;` |
| `CertificateFile: string` | `string` | `__property UnicodeString CertificateFile;` |
| `PrivateKeyFile: string` | `string` | `__property UnicodeString PrivateKeyFile;` |
| `PrivateKeyPassword: string` | `string` | `__property UnicodeString PrivateKeyPassword;` |
| `IsLoaded: Boolean (read-only)` | `Boolean` | `__property bool IsLoaded /* read-only */;` |
| `HasSignHashAlgorithm: Boolean (read-only)` | `Boolean` | `__property bool HasSignHashAlgorithm /* read-only */;` |
| `SignHashAlgorithm: TsgcHashAlgorithm` | [TsgcHashAlgorithm](../types/TsgcHashAlgorithm.md) | `__property TsgcHashAlgorithm SignHashAlgorithm;` |
| `ProviderType: TsgcKeyProviderType (read-only)` | [TsgcKeyProviderType](../types/TsgcKeyProviderType.md) | `__property TsgcKeyProviderType ProviderType /* read-only */;` |
| `IssuerLookup: TsgcIssuerLookupSet` | `TsgcIssuerLookupSet` | `__property TsgcIssuerLookupSet IssuerLookup;` |
| `IssuerFiles: TStrings` | `TStrings` | `__property TStrings * IssuerFiles;` |
| `HTTPOptions: TsgcSignHTTPOptions` | [TsgcSignHTTPOptions](../types/TsgcSignHTTPOptions.md) | `__property TsgcSignHTTPOptions * HTTPOptions;` |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnHTTPRequest: TsgcSignHTTPRequestEvent` | [TsgcSignHTTPRequestEvent](../types/TsgcSignHTTPRequestEvent.md) | `__property TsgcSignHTTPRequestEvent OnHTTPRequest;` |

## Methods

Delphi

```pascal
procedure LoadFromFile;
procedure LoadFromFile(const aCertFile, aKeyFile: string; const aKeyPassword: string = '');
procedure LoadCertificateOnly;
procedure LoadCertificateOnly(const aCertFile: string);
function SignDataPSS(const aData: TBytes): TBytes;
function SupportsSignDigest: Boolean;
procedure SaveToP12(const aFileName: string; const aPassword: string);
function SaveToP12Bytes(const aPassword: string): TBytes;
function GetIssuerCertificate: TBytes;
function GetIssuerCertificate(const aCertDER: TBytes): TBytes;
function GetCertificateChain: TsgcCertificateChain;
function GetCertificateChain(const aCertDER: TBytes): TsgcCertificateChain;
function SignDigest(const aDigest: TBytes; aHashAlg: TsgcHashAlgorithm): TBytes;
function SignDataWithHash(const aData: TBytes; aHashAlg: TsgcHashAlgorithm): TBytes;
```

C++Builder

```cpp
void __fastcall LoadFromFile();
void __fastcall LoadFromFile(const UnicodeString aCertFile, const UnicodeString aKeyFile, const UnicodeString aKeyPassword = '');
void __fastcall LoadCertificateOnly();
void __fastcall LoadCertificateOnly(const UnicodeString aCertFile);
System::DynamicArray<System::Byte> __fastcall SignDataPSS(const System::DynamicArray<System::Byte> aData);
bool __fastcall SupportsSignDigest();
void __fastcall SaveToP12(const UnicodeString aFileName, const UnicodeString aPassword);
System::DynamicArray<System::Byte> __fastcall SaveToP12Bytes(const UnicodeString aPassword);
System::DynamicArray<System::Byte> __fastcall GetIssuerCertificate();
System::DynamicArray<System::Byte> __fastcall GetIssuerCertificate(const System::DynamicArray<System::Byte> aCertDER);
TsgcCertificateChain __fastcall GetCertificateChain();
TsgcCertificateChain __fastcall GetCertificateChain(const System::DynamicArray<System::Byte> aCertDER);
System::DynamicArray<System::Byte> __fastcall SignDigest(const System::DynamicArray<System::Byte> aDigest, TsgcHashAlgorithm aHashAlg);
System::DynamicArray<System::Byte> __fastcall SignDataWithHash(const System::DynamicArray<System::Byte> aData, TsgcHashAlgorithm aHashAlg);
```

