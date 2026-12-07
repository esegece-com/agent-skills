# TsgcSignatureVerifier

unit: sgcSign_Verifier

Add `sgcSign_Verifier` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `CheckCertificateValidity: Boolean` | `Boolean` | `__property bool CheckCertificateValidity;` |
| `StrictCanonicalization: Boolean` | `Boolean` | `__property bool StrictCanonicalization;` |
| `CheckCertificateRevocation: Boolean` | `Boolean` | `__property bool CheckCertificateRevocation;` |
| `UseEmbeddedRevocationInfo: Boolean` | `Boolean` | `__property bool UseEmbeddedRevocationInfo;` |
| `OCSPClient: IsgcOCSPClient` | [IsgcOCSPClient](../types/IsgcOCSPClient.md) | `__property _di_IsgcOCSPClient OCSPClient;` |
| `TrustedCertificates: TStrings` | `TStrings` | `__property TStrings * TrustedCertificates;` |
| `TrustedCertificateStore: string` | `string` | `__property UnicodeString TrustedCertificateStore;` |
| `RequireTrustedChain: Boolean` | `Boolean` | `__property bool RequireTrustedChain;` |
| `CheckKeyUsage: Boolean` | `Boolean` | `__property bool CheckKeyUsage;` |
| `RequireSigningCertificate: Boolean` | `Boolean` | `__property bool RequireSigningCertificate;` |
| `RequireCompleteRevocationCheck: Boolean` | `Boolean` | `__property bool RequireCompleteRevocationCheck;` |
| `Version: string (read-only)` | `string` | `__property UnicodeString Version /* read-only */;` |

## Methods

Delphi

```pascal
function Verify(const aSignedXML: string): TsgcVerificationStatus;
function Verify(const aSignedXML: WideString): TsgcVerificationStatus;
function VerifyLTV(const aSignedXML: string): TsgcVerificationStatus;
function GetVerificationDetails: string;
function GetDetailCount: Integer;
function GetDetail(aIndex: Integer): TsgcVerificationDetail;
function GetValidationReportXML: string;
class function VerifyCertificateSignature(const aCert, aIssuer: TsgcX509Certificate): Boolean;
class function VerifyDERSignature(const aSignedBytes, aSignature: TBytes; const aSigAlgOID: string; aSigner: TsgcX509Certificate): Boolean;
class function VerifyDERSignature(const aSignedBytes, aSignature: TBytes; const aSigAlgOID: string; const aSigAlgParams: TBytes; aSigner: TsgcX509Certificate): Boolean;
procedure AddTrustedCertificate(const aCertDER: TBytes);
procedure ClearTrustedCertificates;
function ValidateCertificateChain(const aLeafDER: TBytes; const aExtraCertificates: TsgcCertificateChain; aValidationTime: TDateTime; out aStatus: TsgcCertificateChainStatus; out aMessage: string; out aChain: TsgcCertificateChain): Boolean;
function GetTrustedCertificateCount: Integer;
```

C++Builder

```cpp
TsgcVerificationStatus __fastcall Verify(const UnicodeString aSignedXML);
TsgcVerificationStatus __fastcall Verify(const WideString aSignedXML);
TsgcVerificationStatus __fastcall VerifyLTV(const UnicodeString aSignedXML);
UnicodeString __fastcall GetVerificationDetails();
int __fastcall GetDetailCount();
TsgcVerificationDetail __fastcall GetDetail(int aIndex);
UnicodeString __fastcall GetValidationReportXML();
static bool __fastcall VerifyCertificateSignature(TsgcX509Certificate * const aCert, TsgcX509Certificate * const aIssuer);
static bool __fastcall VerifyDERSignature(const System::DynamicArray<System::Byte> aSignedBytes, const System::DynamicArray<System::Byte> aSignature, const UnicodeString aSigAlgOID, TsgcX509Certificate * aSigner);
static bool __fastcall VerifyDERSignature(const System::DynamicArray<System::Byte> aSignedBytes, const System::DynamicArray<System::Byte> aSignature, const UnicodeString aSigAlgOID, const System::DynamicArray<System::Byte> aSigAlgParams, TsgcX509Certificate * aSigner);
void __fastcall AddTrustedCertificate(const System::DynamicArray<System::Byte> aCertDER);
void __fastcall ClearTrustedCertificates();
bool __fastcall ValidateCertificateChain(const System::DynamicArray<System::Byte> aLeafDER, const TsgcCertificateChain aExtraCertificates, System::TDateTime aValidationTime, TsgcCertificateChainStatus &aStatus, UnicodeString &aMessage, TsgcCertificateChain &aChain);
int __fastcall GetTrustedCertificateCount();
```

