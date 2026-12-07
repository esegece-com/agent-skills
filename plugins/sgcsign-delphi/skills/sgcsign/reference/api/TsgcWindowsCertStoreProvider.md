# TsgcWindowsCertStoreProvider

unit: sgcSign_KeyProvider_WinCertStore

Add `sgcSign_KeyProvider_WinCertStore` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Certificate: TsgcX509Certificate (read-only)` | [TsgcX509Certificate](../types/TsgcX509Certificate.md) | `__property TsgcX509Certificate * Certificate /* read-only */;` |
| `SkippedCertificates: Integer (read-only)` | `Integer` | `__property int SkippedCertificates /* read-only */;` |
| `HashAlgorithm: TsgcHashAlgorithm` | [TsgcHashAlgorithm](../types/TsgcHashAlgorithm.md) | `__property TsgcHashAlgorithm HashAlgorithm;` |
| `StoreName: string` | `string` | `__property UnicodeString StoreName;` |
| `StoreLocation: TsgcCertStoreLocation` | [TsgcCertStoreLocation](../types/TsgcCertStoreLocation.md) | `__property TsgcCertStoreLocation StoreLocation;` |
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
function SupportsSignDigest: Boolean;
procedure SelectCertificateBySubject(const aSubjectFilter: string);
procedure SelectCertificateByThumbprint(const aThumbprint: string);
function EnumerateCertificates: TStringList;
function EnumerateCertificates(aDetails: TsgcCertificateDetails; aFilters: TsgcCertificateFilters = []): TStringList;
function EnumerateCertificateList(aFilters: TsgcCertificateFilters = []): TsgcX509CertificateList;
function GetIssuerCertificate: TBytes;
function GetIssuerCertificate(const aCertDER: TBytes): TBytes;
function GetCertificateChain: TsgcCertificateChain;
function GetCertificateChain(const aCertDER: TBytes): TsgcCertificateChain;
function SignDigest(const aDigest: TBytes; aHashAlg: TsgcHashAlgorithm): TBytes;
function SignDataWithHash(const aData: TBytes; aHashAlg: TsgcHashAlgorithm): TBytes;
```

C++Builder

```cpp
bool __fastcall SupportsSignDigest();
void __fastcall SelectCertificateBySubject(const UnicodeString aSubjectFilter);
void __fastcall SelectCertificateByThumbprint(const UnicodeString aThumbprint);
TStringList * __fastcall EnumerateCertificates();
TStringList * __fastcall EnumerateCertificates(TsgcCertificateDetails aDetails, TsgcCertificateFilters aFilters = []);
TsgcX509CertificateList * __fastcall EnumerateCertificateList(TsgcCertificateFilters aFilters = []);
System::DynamicArray<System::Byte> __fastcall GetIssuerCertificate();
System::DynamicArray<System::Byte> __fastcall GetIssuerCertificate(const System::DynamicArray<System::Byte> aCertDER);
TsgcCertificateChain __fastcall GetCertificateChain();
TsgcCertificateChain __fastcall GetCertificateChain(const System::DynamicArray<System::Byte> aCertDER);
System::DynamicArray<System::Byte> __fastcall SignDigest(const System::DynamicArray<System::Byte> aDigest, TsgcHashAlgorithm aHashAlg);
System::DynamicArray<System::Byte> __fastcall SignDataWithHash(const System::DynamicArray<System::Byte> aData, TsgcHashAlgorithm aHashAlg);
```

