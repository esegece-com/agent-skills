# TsgcPDFSignatureHandler

unit: sgcPDF_Signatures

Add `sgcPDF_Signatures` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Name: TsgcPDFWideString` | `TsgcPDFWideString` | `__property TsgcPDFWideString Name;` |
| `Appearance: TsgcPDFSignatureAppearance` | [TsgcPDFSignatureAppearance](../types/TsgcPDFSignatureAppearance.md) | `__property TsgcPDFSignatureAppearance Appearance;` |
| `CertInfo: TsgcPDFCertificateInfo (read-only)` | [TsgcPDFCertificateInfo](../types/TsgcPDFCertificateInfo.md) | `__property TsgcPDFCertificateInfo CertInfo /* read-only */;` |
| `SignerName: TsgcPDFWideString` | `TsgcPDFWideString` | `__property TsgcPDFWideString SignerName;` |
| `Reason: TsgcPDFWideString` | `TsgcPDFWideString` | `__property TsgcPDFWideString Reason;` |
| `Location: TsgcPDFWideString` | `TsgcPDFWideString` | `__property TsgcPDFWideString Location;` |
| `ContactInfo: TsgcPDFAnsiString` | `TsgcPDFAnsiString` | `__property TsgcPDFAnsiString ContactInfo;` |
| `HashAlgorithm: TsgcPDFSignatureHashAlgorithm` | [TsgcPDFSignatureHashAlgorithm](../types/TsgcPDFSignatureHashAlgorithm.md) | `__property TsgcPDFSignatureHashAlgorithm HashAlgorithm;` |
| `SubFilter: TsgcPDFSignatureSubFilter` | [TsgcPDFSignatureSubFilter](../types/TsgcPDFSignatureSubFilter.md) | `__property TsgcPDFSignatureSubFilter SubFilter;` |
| `PlaceholderSize: Integer` | `Integer` | `__property int PlaceholderSize;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnExternalSign: TsgcPDFExternalSignEvent` | [TsgcPDFExternalSignEvent](../types/TsgcPDFExternalSignEvent.md) | `__property TsgcPDFExternalSignEvent OnExternalSign;` |
| `OnTimestamp: TsgcPDFTimestampEvent` | [TsgcPDFTimestampEvent](../types/TsgcPDFTimestampEvent.md) | `__property TsgcPDFTimestampEvent OnTimestamp;` |

## Methods

Delphi

```pascal
procedure LoadCertificateFromStore(const ASubjectName: TsgcPDFWideString);
procedure LoadCertificateFromPFX(const AFileName: string; const APassword: TsgcPDFAnsiString);
procedure LoadCertificateFromThumbprint(const AThumbprint : TsgcPDFAnsiString);
function GetCertificateInfo: TsgcPDFCertificateInfo;
function ListCertificates: TStringList;
procedure SignDocument(const AInputFile, AOutputFile: string);
procedure SignDocumentStream(AInputStream, AOutputStream: TStream);
procedure TimestampDocument(const AInputFile, AOutputFile: string);
procedure TimestampDocumentStream(AInputStream, AOutputStream: TStream);
procedure AddDSSCertificate(const AData: TBytes);
procedure AddDSSOCSPResponse(const AData: TBytes);
procedure AddDSSCRL(const AData: TBytes);
procedure ClearDSS;
procedure AddDSSDocument(const AInputFile, AOutputFile: string);
procedure AddDSSStream(AInputStream, AOutputStream: TStream);
procedure SetField(const AName: TsgcPDFAnsiString; APageIndex: Integer; ALeft, ABottom, ARight, ATop: Double);
procedure SetInvisible;
```

C++Builder

```cpp
void __fastcall LoadCertificateFromStore(const TsgcPDFWideString ASubjectName);
void __fastcall LoadCertificateFromPFX(const UnicodeString AFileName, const TsgcPDFAnsiString APassword);
void __fastcall LoadCertificateFromThumbprint(const TsgcPDFAnsiString AThumbprint);
TsgcPDFCertificateInfo __fastcall GetCertificateInfo();
TStringList * __fastcall ListCertificates();
void __fastcall SignDocument(const UnicodeString AInputFile, const UnicodeString AOutputFile);
void __fastcall SignDocumentStream(TStream * AInputStream, TStream * AOutputStream);
void __fastcall TimestampDocument(const UnicodeString AInputFile, const UnicodeString AOutputFile);
void __fastcall TimestampDocumentStream(TStream * AInputStream, TStream * AOutputStream);
void __fastcall AddDSSCertificate(const System::DynamicArray<System::Byte> AData);
void __fastcall AddDSSOCSPResponse(const System::DynamicArray<System::Byte> AData);
void __fastcall AddDSSCRL(const System::DynamicArray<System::Byte> AData);
void __fastcall ClearDSS();
void __fastcall AddDSSDocument(const UnicodeString AInputFile, const UnicodeString AOutputFile);
void __fastcall AddDSSStream(TStream * AInputStream, TStream * AOutputStream);
void __fastcall SetField(const TsgcPDFAnsiString AName, int APageIndex, double ALeft, double ABottom, double ARight, double ATop);
void __fastcall SetInvisible();
```

