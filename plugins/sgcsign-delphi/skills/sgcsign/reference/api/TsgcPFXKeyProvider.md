# TsgcPFXKeyProvider

unit: sgcSign_KeyProvider_PFX

Add `sgcSign_KeyProvider_PFX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Certificate: TsgcX509Certificate (read-only)` | [TsgcX509Certificate](../types/TsgcX509Certificate.md) | `__property TsgcX509Certificate * Certificate /* read-only */;` |
| `FileName: string` | `string` | `__property UnicodeString FileName;` |
| `Password: string` | `string` | `__property UnicodeString Password;` |
| `HashAlgorithm: TsgcHashAlgorithm` | [TsgcHashAlgorithm](../types/TsgcHashAlgorithm.md) | `__property TsgcHashAlgorithm * HashAlgorithm;` |
| `ProviderType: TsgcKeyProviderType (read-only)` | [TsgcKeyProviderType](../types/TsgcKeyProviderType.md) | `__property TsgcKeyProviderType * ProviderType /* read-only */;` |
| `IssuerLookup: TsgcIssuerLookupSet` | `TsgcIssuerLookupSet` | `__property TsgcIssuerLookupSet * IssuerLookup;` |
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
procedure LoadFromBytes(const aPFXData: TBytes; const aPassword: string);
procedure SaveToP12(const aFileName: string; const aPassword: string);
function SaveToP12Bytes(const aPassword: string): TBytes;
function EnumerateCertificateList (aFilters: sgcSign_Types.TsgcCertificateFilters = []) : TsgcX509CertificateList;
procedure SelectCertificateByThumbprint(const aThumbprint: string);
function GetIssuerCertificate: TBytes;
function GetCertificateChain: TsgcCertificateChain;
```

C++Builder

```cpp
void __fastcall LoadFromFile();
void __fastcall LoadFromBytes(const System::DynamicArray<System::Byte> aPFXData, const UnicodeString aPassword);
void __fastcall SaveToP12(const UnicodeString aFileName, const UnicodeString aPassword);
System::DynamicArray<System::Byte> __fastcall SaveToP12Bytes(const UnicodeString aPassword);
TsgcX509CertificateList * __fastcall EnumerateCertificateList(sgcSign_Types.TsgcCertificateFilters aFilters = []);
void __fastcall SelectCertificateByThumbprint(const UnicodeString aThumbprint);
System::DynamicArray<System::Byte> __fastcall GetIssuerCertificate();
TsgcCertificateChain * __fastcall GetCertificateChain();
```

