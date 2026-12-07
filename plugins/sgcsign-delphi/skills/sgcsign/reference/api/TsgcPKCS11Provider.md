# TsgcPKCS11Provider

unit: sgcSign_KeyProvider_PKCS11

Add `sgcSign_KeyProvider_PKCS11` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Certificate: TsgcX509Certificate (read-only)` | [TsgcX509Certificate](../types/TsgcX509Certificate.md) | `__property TsgcX509Certificate * Certificate /* read-only */;` |
| `IsInitialized: Boolean (read-only)` | `Boolean` | `__property bool IsInitialized /* read-only */;` |
| `IsLoggedIn: Boolean (read-only)` | `Boolean` | `__property bool IsLoggedIn /* read-only */;` |
| `FailedPinAttempts: Integer (read-only)` | `Integer` | `__property int FailedPinAttempts /* read-only */;` |
| `PinGuardTripped: Boolean (read-only)` | `Boolean` | `__property bool PinGuardTripped /* read-only */;` |
| `LibraryPath: string` | `string` | `__property UnicodeString LibraryPath;` |
| `SlotIndex: Integer` | `Integer` | `__property int SlotIndex;` |
| `PIN: string` | `string` | `__property UnicodeString PIN;` |
| `MaxPinAttempts: Integer` | `Integer` | `__property int MaxPinAttempts;` |
| `AllowFinalPinTry: Boolean` | `Boolean` | `__property bool AllowFinalPinTry;` |
| `CertificateLabel: string` | `string` | `__property UnicodeString CertificateLabel;` |
| `HashAlgorithm: TsgcHashAlgorithm` | [TsgcHashAlgorithm](../types/TsgcHashAlgorithm.md) | `__property TsgcHashAlgorithm HashAlgorithm;` |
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
function EnumerateCertificates(aDetails: sgcSign_Types.TsgcCertificateDetails; aFilters: sgcSign_Types.TsgcCertificateFilters = []): TStringList;
function EnumerateCertificateList (aFilters: sgcSign_Types.TsgcCertificateFilters = []): TsgcX509CertificateList;
function EnumerateCertificateList(aSlotIndex: Integer; aFilters: sgcSign_Types.TsgcCertificateFilters = []; aLogin: Boolean = False): TsgcX509CertificateList;
function EnumerateCertificateListAllSlots (aFilters: sgcSign_Types.TsgcCertificateFilters = []): TsgcX509CertificateList;
procedure SelectCertificateByThumbprint(const aThumbprint: string);
function SupportsSignDigest: Boolean;
procedure ResetPinGuard;
function GetIssuerCertificate: TBytes;
function GetIssuerCertificate(const aCertDER: TBytes): TBytes;
function GetCertificateChain: TsgcCertificateChain;
function GetCertificateChain(const aCertDER: TBytes): TsgcCertificateChain;
function SignDigest(const aDigest: TBytes; aHashAlg: TsgcHashAlgorithm): TBytes;
function SignDataWithHash(const aData: TBytes; aHashAlg: TsgcHashAlgorithm): TBytes;
```

C++Builder

```cpp
void __fastcall Connect();
void __fastcall Disconnect();
TStringList * __fastcall EnumerateSlots();
int __fastcall TokenSlotCount();
TStringList * __fastcall EnumerateCertificates();
TStringList * __fastcall EnumerateCertificates(sgcSign_Types.TsgcCertificateDetails aDetails, sgcSign_Types.TsgcCertificateFilters aFilters = []);
TsgcX509CertificateList * __fastcall EnumerateCertificateList(sgcSign_Types.TsgcCertificateFilters aFilters = []);
TsgcX509CertificateList * __fastcall EnumerateCertificateList(int aSlotIndex, sgcSign_Types.TsgcCertificateFilters aFilters = [], bool aLogin = False);
TsgcX509CertificateList * __fastcall EnumerateCertificateListAllSlots(sgcSign_Types.TsgcCertificateFilters aFilters = []);
void __fastcall SelectCertificateByThumbprint(const UnicodeString aThumbprint);
bool __fastcall SupportsSignDigest();
void __fastcall ResetPinGuard();
System::DynamicArray<System::Byte> __fastcall GetIssuerCertificate();
System::DynamicArray<System::Byte> __fastcall GetIssuerCertificate(const System::DynamicArray<System::Byte> aCertDER);
TsgcCertificateChain __fastcall GetCertificateChain();
TsgcCertificateChain __fastcall GetCertificateChain(const System::DynamicArray<System::Byte> aCertDER);
System::DynamicArray<System::Byte> __fastcall SignDigest(const System::DynamicArray<System::Byte> aDigest, TsgcHashAlgorithm aHashAlg);
System::DynamicArray<System::Byte> __fastcall SignDataWithHash(const System::DynamicArray<System::Byte> aData, TsgcHashAlgorithm aHashAlg);
```

