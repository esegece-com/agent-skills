# TsgcPowerShellSigner

unit: sgcSign_Authenticode

Add `sgcSign_Authenticode` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `CodePage: Integer` | `Integer` | `__property int CodePage;` |
| `KeyProvider: IsgcKeyProvider` | [IsgcKeyProvider](../types/IsgcKeyProvider.md) | `__property _di_IsgcKeyProvider KeyProvider;` |
| `TSAClient: IsgcTSAClient` | [IsgcTSAClient](../types/IsgcTSAClient.md) | `__property _di_IsgcTSAClient TSAClient;` |
| `Hash: TsgcAuthenticodeHashAlgorithm` | [TsgcAuthenticodeHashAlgorithm](../types/TsgcAuthenticodeHashAlgorithm.md) | `__property TsgcAuthenticodeHashAlgorithm Hash;` |
| `Level: TsgcAuthenticodeLevel` | [TsgcAuthenticodeLevel](../types/TsgcAuthenticodeLevel.md) | `__property TsgcAuthenticodeLevel Level;` |
| `Description: string` | `string` | `__property UnicodeString Description;` |
| `URL: string` | `string` | `__property UnicodeString URL;` |
| `AppendSignature: Boolean` | `Boolean` | `__property bool AppendSignature;` |
| `IncludeSigningTime: Boolean` | `Boolean` | `__property bool IncludeSigningTime;` |
| `PageHashes: Boolean` | `Boolean` | `__property bool PageHashes;` |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |

## Methods

Delphi

```pascal
function SignFile(const aInputPath, aOutputPath: string): Boolean;
function SignStream(aInput, aOutput: TStream): Boolean;
function SignStream(aInput, aOutput: TStream; aStyle: TsgcPowerShellBlockStyle): Boolean;
function SignBytes(const aData: TBytes): TBytes;
function SignBytes(const aData: TBytes; aStyle: TsgcPowerShellBlockStyle): TBytes;
function TimestampBytes(const aData: TBytes; aForce: Boolean; out aCount: Integer): TBytes;
function SignHash(const aHash: TBytes; aHashAlg: TsgcAuthenticodeHashAlgorithm): TBytes;
function SignHash(const aHash: TBytes; aHashAlg: TsgcAuthenticodeHashAlgorithm; const aPageHashes: TBytes): TBytes;
procedure AddCertificate(const aCertDER: TBytes);
procedure AddCertificate(aCert: TsgcX509Certificate);
procedure AddCertificateFromFile(const aFileName: string);
procedure ClearCertificates;
function MergeNestedSignature(const aOriginalPKCS7, aNewPKCS7: TBytes): TBytes;
function AddCertificatesToPKCS7(const aPKCS7: TBytes): TBytes;
function AddRFC3161Timestamp(const aPKCS7: TBytes): TBytes;
function TimestampSignature(const aPKCS7: TBytes; aForce: Boolean; out aCount: Integer): TBytes;
```

C++Builder

```cpp
bool __fastcall SignFile(const UnicodeString aInputPath, const UnicodeString aOutputPath);
bool __fastcall SignStream(TStream * aInput, TStream * aOutput);
bool __fastcall SignStream(TStream * aInput, TStream * aOutput, TsgcPowerShellBlockStyle aStyle);
System::DynamicArray<System::Byte> __fastcall SignBytes(const System::DynamicArray<System::Byte> aData);
System::DynamicArray<System::Byte> __fastcall SignBytes(const System::DynamicArray<System::Byte> aData, TsgcPowerShellBlockStyle aStyle);
System::DynamicArray<System::Byte> __fastcall TimestampBytes(const System::DynamicArray<System::Byte> aData, bool aForce, int &aCount);
System::DynamicArray<System::Byte> __fastcall SignHash(const System::DynamicArray<System::Byte> aHash, TsgcAuthenticodeHashAlgorithm aHashAlg);
System::DynamicArray<System::Byte> __fastcall SignHash(const System::DynamicArray<System::Byte> aHash, TsgcAuthenticodeHashAlgorithm aHashAlg, const System::DynamicArray<System::Byte> aPageHashes);
void __fastcall AddCertificate(const System::DynamicArray<System::Byte> aCertDER);
void __fastcall AddCertificate(TsgcX509Certificate * aCert);
void __fastcall AddCertificateFromFile(const UnicodeString aFileName);
void __fastcall ClearCertificates();
System::DynamicArray<System::Byte> __fastcall MergeNestedSignature(const System::DynamicArray<System::Byte> aOriginalPKCS7, const System::DynamicArray<System::Byte> aNewPKCS7);
System::DynamicArray<System::Byte> __fastcall AddCertificatesToPKCS7(const System::DynamicArray<System::Byte> aPKCS7);
System::DynamicArray<System::Byte> __fastcall AddRFC3161Timestamp(const System::DynamicArray<System::Byte> aPKCS7);
System::DynamicArray<System::Byte> __fastcall TimestampSignature(const System::DynamicArray<System::Byte> aPKCS7, bool aForce, int &aCount);
```

