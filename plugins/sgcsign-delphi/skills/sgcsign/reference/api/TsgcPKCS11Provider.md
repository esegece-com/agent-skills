# TsgcPKCS11Provider

unit: sgcSign_KeyProvider_PKCS11

Add `sgcSign_KeyProvider_PKCS11` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Certificate: TsgcX509Certificate (read-only)` | [TsgcX509Certificate](../types/TsgcX509Certificate.md) | `__property TsgcX509Certificate * Certificate /* read-only */;` |
| `IsInitialized: Boolean (read-only)` | `Boolean` | `__property bool IsInitialized /* read-only */;` |
| `IsLoggedIn: Boolean (read-only)` | `Boolean` | `__property bool IsLoggedIn /* read-only */;` |
| `LibraryPath: string` | `string` | `__property UnicodeString LibraryPath;` |
| `SlotIndex: Integer` | `Integer` | `__property int SlotIndex;` |
| `PIN: string` | `string` | `__property UnicodeString PIN;` |
| `CertificateLabel: string` | `string` | `__property UnicodeString CertificateLabel;` |
| `ProviderType: TsgcKeyProviderType (read-only)` | [TsgcKeyProviderType](../types/TsgcKeyProviderType.md) | `__property TsgcKeyProviderType * ProviderType /* read-only */;` |
| `IssuerLookup: TsgcIssuerLookupSet` | `TsgcIssuerLookupSet` | `__property TsgcIssuerLookupSet * IssuerLookup;` |
| `IssuerFiles: TStrings` | `TStrings` | `__property TStrings * IssuerFiles;` |
| `HTTPOptions: TsgcSignHTTPOptions` | [TsgcSignHTTPOptions](../types/TsgcSignHTTPOptions.md) | `__property TsgcSignHTTPOptions * HTTPOptions;` |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnProgress: TsgcPKCS11ProgressEvent` | [TsgcPKCS11ProgressEvent](../types/TsgcPKCS11ProgressEvent.md) | `__property TsgcPKCS11ProgressEvent OnProgress;` |
| `OnHTTPRequest: TsgcSignHTTPRequestEvent` | [TsgcSignHTTPRequestEvent](../types/TsgcSignHTTPRequestEvent.md) | `__property TsgcSignHTTPRequestEvent OnHTTPRequest;` |

## Methods

Delphi

```pascal
procedure Connect;
procedure Disconnect;
function EnumerateSlots: TStringList;
function TokenSlotCount: Integer;
function EnumerateCertificates: TStringList;
function EnumerateCertificateList (aFilters: sgcSign_Types.TsgcCertificateFilters = []) : TsgcX509CertificateList;
function EnumerateCertificateListAllSlots (aFilters: sgcSign_Types.TsgcCertificateFilters = []) : TsgcX509CertificateList;
procedure SelectCertificateByThumbprint(const aThumbprint: string);
function GetIssuerCertificate: TBytes;
function GetCertificateChain: TsgcCertificateChain;
```

C++Builder

```cpp
void __fastcall Connect();
void __fastcall Disconnect();
TStringList * __fastcall EnumerateSlots();
int __fastcall TokenSlotCount();
TStringList * __fastcall EnumerateCertificates();
TsgcX509CertificateList * __fastcall EnumerateCertificateList(sgcSign_Types.TsgcCertificateFilters aFilters = []);
TsgcX509CertificateList * __fastcall EnumerateCertificateListAllSlots(sgcSign_Types.TsgcCertificateFilters aFilters = []);
void __fastcall SelectCertificateByThumbprint(const UnicodeString aThumbprint);
System::DynamicArray<System::Byte> __fastcall GetIssuerCertificate();
TsgcCertificateChain * __fastcall GetCertificateChain();
```

