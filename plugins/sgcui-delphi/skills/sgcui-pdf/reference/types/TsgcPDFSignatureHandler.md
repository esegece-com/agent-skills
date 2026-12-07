# TsgcPDFSignatureHandler

kind: class
unit: sgcPDF_Signatures

## Properties

| Delphi | Type |
| --- | --- |
| `Name: TsgcPDFWideString` | `TsgcPDFWideString` |
| `Appearance: TsgcPDFSignatureAppearance` | [TsgcPDFSignatureAppearance](./TsgcPDFSignatureAppearance.md) |
| `CertInfo: TsgcPDFCertificateInfo (read-only)` | [TsgcPDFCertificateInfo](./TsgcPDFCertificateInfo.md) |
| `SignerName: TsgcPDFWideString` | `TsgcPDFWideString` |
| `Reason: TsgcPDFWideString` | `TsgcPDFWideString` |
| `Location: TsgcPDFWideString` | `TsgcPDFWideString` |
| `ContactInfo: TsgcPDFAnsiString` | `TsgcPDFAnsiString` |
| `HashAlgorithm: TsgcPDFSignatureHashAlgorithm` | [TsgcPDFSignatureHashAlgorithm](./TsgcPDFSignatureHashAlgorithm.md) |
| `SubFilter: TsgcPDFSignatureSubFilter` | [TsgcPDFSignatureSubFilter](./TsgcPDFSignatureSubFilter.md) |
| `PlaceholderSize: Integer` | `Integer` |

## Events

| Delphi | Type |
| --- | --- |
| `OnExternalSign: TsgcPDFExternalSignEvent` | [TsgcPDFExternalSignEvent](./TsgcPDFExternalSignEvent.md) |
| `OnTimestamp: TsgcPDFTimestampEvent` | [TsgcPDFTimestampEvent](./TsgcPDFTimestampEvent.md) |

## Methods

```pascal
procedure LoadCertificateFromStore(const ASubjectName: TsgcPDFWideString);
procedure LoadCertificateFromPFX(const AFileName: string; const APassword: TsgcPDFAnsiString);
procedure LoadCertificateFromThumbprint(const AThumbprint: TsgcPDFAnsiString);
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

