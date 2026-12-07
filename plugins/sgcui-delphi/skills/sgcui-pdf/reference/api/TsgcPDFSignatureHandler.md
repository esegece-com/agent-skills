# TsgcPDFSignatureHandler

unit: sgcPDF_Signatures

Add `sgcPDF_Signatures` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPDF_Signatures

Signs PDF documents with an X.509 certificate and its private key. The signature is a detached PKCS#7 (CMS) signature (*/SubFilter /adbe.pkcs7.detached*) created through the Windows CryptoAPI, and it is added as an incremental update so the original bytes stay unchanged.

### Certificate

| Method | Description |
| --- | --- |
| LoadCertificateFromPFX(const AFileName: string; const APassword: AnsiString) | Loads a certificate and private key from a PFX (PKCS#12) file. |
| LoadCertificateFromStore(const ASubjectName: WideString) | Finds a certificate by subject name in the current user MY store. |
| LoadCertificateFromThumbprint(const AThumbprint: AnsiString) | Finds a certificate by SHA-1 thumbprint. |
| ListCertificates: TStringList | Certificates of the store. The caller frees the list. |
| GetCertificateInfo: TsgcPDFCertificateInfo | SubjectName, IssuerName, SerialNumber, NotBefore, NotAfter and Thumbprint of the loaded certificate. |

### Signing

| Method | Description |
| --- | --- |
| SetField(const AName: AnsiString; APageIndex: Integer; ALeft, ABottom, ARight, ATop: Double) | Visible signature field on a page. |
| SetInvisible | Invisible signature. |
| SignDocument(const AInputFile, AOutputFile: string) | Signs a file. |
| SignDocumentStream(AInputStream, AOutputStream: TStream) | Signs a stream. |

**Events**

TsgcPDFSignatureHandler has no events.

### Example

```pascal
procedure SignPDF(const AInput, AOutput: string);
var
  oSigner: TsgcPDFSignatureHandler;
begin
  oSigner := TsgcPDFSignatureHandler.Create;
  try
    oSigner.LoadCertificateFromPFX('signer.pfx', 'test123');
    WriteLn('Signing as ', string(oSigner.GetCertificateInfo.SubjectName));
    oSigner.Reason := 'Document approval';
    oSigner.Location := 'Barcelona';
    oSigner.HashAlgorithm := shaSHA256;
    // visible signature field on page 1: Left, Bottom, Right, Top
    oSigner.SetField('Signature1', 0, 50, 50, 250, 100);
    oSigner.SignDocument(AInput, AOutput);
  finally
    oSigner.Free;
  end;
end;
```

```cpp
void SignPDF(const String AInput, const String AOutput)
{
  TsgcPDFSignatureHandler *oSigner = new TsgcPDFSignatureHandler();
  try
  {
    oSigner->LoadCertificateFromPFX("signer.pfx", "test123");
    std::wcout << L"Signing as " << String(oSigner->GetCertificateInfo().SubjectName).c_str() << std::endl;
    oSigner->Reason = "Document approval";
    oSigner->Location = "Barcelona";
    oSigner->HashAlgorithm = shaSHA256;
    // visible signature field on page 1: Left, Bottom, Right, Top
    oSigner->SetField("Signature1", 0, 50, 50, 250, 100);
    oSigner->SignDocument(AInput, AOutput);
  }
  __finally
  {
    delete oSigner;
  }
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Name: TsgcPDFWideString` | `TsgcPDFWideString` | `__property TsgcPDFWideString Name;` |  |
| `Appearance: TsgcPDFSignatureAppearance` | [TsgcPDFSignatureAppearance](../types/TsgcPDFSignatureAppearance.md) | `__property TsgcPDFSignatureAppearance Appearance;` | Visible signature appearance: ShowName, ShowDate, ShowReason, ShowLocation, Text, FontName, FontSize, ImageData (a PNG or JPEG image) and InkContent (vector ink). See Signature Appearance with a Handwritten Signature. |
| `CertInfo: TsgcPDFCertificateInfo (read-only)` | [TsgcPDFCertificateInfo](../types/TsgcPDFCertificateInfo.md) | `__property TsgcPDFCertificateInfo CertInfo /* read-only */;` | Information of the loaded certificate. |
| `SignerName: TsgcPDFWideString` | `TsgcPDFWideString` | `__property TsgcPDFWideString SignerName;` | Name of the signer written in the signature. Same as Name. |
| `Reason: TsgcPDFWideString` | `TsgcPDFWideString` | `__property TsgcPDFWideString Reason;` | Reason for signing. |
| `Location: TsgcPDFWideString` | `TsgcPDFWideString` | `__property TsgcPDFWideString Location;` | Place of signing. |
| `ContactInfo: TsgcPDFAnsiString` | `TsgcPDFAnsiString` | `__property TsgcPDFAnsiString ContactInfo;` | Contact information. |
| `HashAlgorithm: TsgcPDFSignatureHashAlgorithm` | [TsgcPDFSignatureHashAlgorithm](../types/TsgcPDFSignatureHashAlgorithm.md) | `__property TsgcPDFSignatureHashAlgorithm HashAlgorithm;` | shaSHA1, shaSHA256 (default), shaSHA384 or shaSHA512. |
| `SubFilter: TsgcPDFSignatureSubFilter` | [TsgcPDFSignatureSubFilter](../types/TsgcPDFSignatureSubFilter.md) | `__property TsgcPDFSignatureSubFilter SubFilter;` |  |
| `PlaceholderSize: Integer` | `Integer` | `__property int PlaceholderSize;` |  |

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

| Methods | Description |
| --- | --- |
| `LoadCertificateFromStore` | Finds a certificate by subject name in the current user MY store. |
| `LoadCertificateFromPFX` | Loads a certificate and private key from a PFX (PKCS#12) file. |
| `LoadCertificateFromThumbprint` | Finds a certificate by SHA-1 thumbprint. |
| `GetCertificateInfo` | SubjectName, IssuerName, SerialNumber, NotBefore, NotAfter and Thumbprint of the loaded certificate. |
| `ListCertificates` | Certificates of the store. The caller frees the list. |
| `SignDocument` | Signs a file. |
| `SignDocumentStream` | Signs a stream. |
| `SetField` | Visible signature field on a page. |
| `SetInvisible` | Invisible signature. |

## Method details

### LoadCertificateFromStore

Finds a certificate by subject name in the current user MY store.

```pascal
procedure LoadCertificateFromStore(const ASubjectName: TsgcPDFWideString);
```

```cpp
void __fastcall LoadCertificateFromStore(const TsgcPDFWideString ASubjectName);
```

### LoadCertificateFromPFX

Loads a certificate and private key from a PFX (PKCS#12) file.

```pascal
procedure LoadCertificateFromPFX(const AFileName: string; const APassword: TsgcPDFAnsiString);
```

```cpp
void __fastcall LoadCertificateFromPFX(const UnicodeString AFileName, const TsgcPDFAnsiString APassword);
```

### LoadCertificateFromThumbprint

Finds a certificate by SHA-1 thumbprint.

```pascal
procedure LoadCertificateFromThumbprint(const AThumbprint: TsgcPDFAnsiString);
```

```cpp
void __fastcall LoadCertificateFromThumbprint(const TsgcPDFAnsiString AThumbprint);
```

### GetCertificateInfo

SubjectName, IssuerName, SerialNumber, NotBefore, NotAfter and Thumbprint of the loaded certificate.

```pascal
function GetCertificateInfo: TsgcPDFCertificateInfo;
```

```cpp
TsgcPDFCertificateInfo __fastcall GetCertificateInfo();
```

### ListCertificates

Certificates of the store. The caller frees the list.

```pascal
function ListCertificates: TStringList;
```

```cpp
TStringList * __fastcall ListCertificates();
```

### SignDocument

Signs a file.

```pascal
procedure SignDocument(const AInputFile, AOutputFile: string);
```

```cpp
void __fastcall SignDocument(const UnicodeString AInputFile, const UnicodeString AOutputFile);
```

### SignDocumentStream

Signs a stream.

```pascal
procedure SignDocumentStream(AInputStream, AOutputStream: TStream);
```

```cpp
void __fastcall SignDocumentStream(TStream * AInputStream, TStream * AOutputStream);
```

### SetField

Visible signature field on a page.

```pascal
procedure SetField(const AName: TsgcPDFAnsiString; APageIndex: Integer; ALeft, ABottom, ARight, ATop: Double);
```

```cpp
void __fastcall SetField(const TsgcPDFAnsiString AName, int APageIndex, double ALeft, double ABottom, double ARight, double ATop);
```

### SetInvisible

Invisible signature.

```pascal
procedure SetInvisible;
```

```cpp
void __fastcall SetInvisible();
```

