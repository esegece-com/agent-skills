# TsgcPDFSignatureVerifier

unit: sgcPDF_Signatures

Add `sgcPDF_Signatures` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPDF_Signatures

Verifies the digital signatures of a PDF document: checks that each signature is cryptographically valid, whether the signed byte ranges still cover the whole file, and whether the signer certificate chains to a trusted root in the Windows certificate store.

**Events**

TsgcPDFSignatureVerifier has no events.

### Example

```pascal
procedure VerifyPDF(const AFileName: string);
var
  oVerifier: TsgcPDFSignatureVerifier;
  oCert: TsgcPDFCertificateInfo;
  i: Integer;
begin
  oVerifier := TsgcPDFSignatureVerifier.Create;
  try
    oVerifier.LoadDocument(AFileName);
    for i := 0 to oVerifier.GetSignatureCount - 1 do
    begin
      oCert := oVerifier.GetSignatureInfo(i);
      WriteLn('Signer:   ', string(oCert.SubjectName));
      WriteLn('Valid:    ', oVerifier.VerifySignature(i));
      WriteLn('Modified: ', oVerifier.IsDocumentModified(i));
      WriteLn('Trusted:  ', oVerifier.IsSignatureTrusted(i));
    end;
  finally
    oVerifier.Free;
  end;
end;
```

```cpp
void VerifyPDF(const String AFileName)
{
  TsgcPDFSignatureVerifier *oVerifier = new TsgcPDFSignatureVerifier();
  try
  {
    oVerifier->LoadDocument(AFileName);
    for (int i = 0; i < oVerifier->GetSignatureCount(); i++)
    {
      TsgcPDFCertificateInfo oCert = oVerifier->GetSignatureInfo(i);
      std::wcout << L"Signer:   " << String(oCert.SubjectName).c_str() << std::endl;
      std::wcout << L"Valid:    " << oVerifier->VerifySignature(i) << std::endl;
      std::wcout << L"Modified: " << oVerifier->IsDocumentModified(i) << std::endl;
      std::wcout << L"Trusted:  " << oVerifier->IsSignatureTrusted(i) << std::endl;
    }
  }
  __finally
  {
    delete oVerifier;
  }
}
```

## Methods

Delphi

```pascal
procedure LoadDocument(const AFileName: string);
function GetSignatureCount: Integer;
function VerifySignature(AIndex: Integer): Boolean;
function GetSignatureInfo(AIndex: Integer): TsgcPDFCertificateInfo;
function IsDocumentModified(AIndex: Integer): Boolean;
function IsSignatureTrusted(AIndex: Integer): Boolean;
function GetSignature(AIndex: Integer): TsgcPDFSignatureInfo;
```

C++Builder

```cpp
void __fastcall LoadDocument(const UnicodeString AFileName);
int __fastcall GetSignatureCount();
bool __fastcall VerifySignature(int AIndex);
TsgcPDFCertificateInfo __fastcall GetSignatureInfo(int AIndex);
bool __fastcall IsDocumentModified(int AIndex);
bool __fastcall IsSignatureTrusted(int AIndex);
TsgcPDFSignatureInfo * __fastcall GetSignature(int AIndex);
```

| Methods | Description |
| --- | --- |
| `LoadDocument` | Loads a signed PDF. |
| `GetSignatureCount` | Number of signatures. |
| `VerifySignature` | True when the signature matches the signed bytes. |
| `GetSignatureInfo` | Certificate information of the signer. |
| `IsDocumentModified` | True when the file was changed after this signature. |
| `IsSignatureTrusted` | True when the certificate chain is trusted by Windows. |

## Method details

### LoadDocument

Loads a signed PDF.

```pascal
procedure LoadDocument(const AFileName: string);
```

```cpp
void __fastcall LoadDocument(const UnicodeString AFileName);
```

### GetSignatureCount

Number of signatures.

```pascal
function GetSignatureCount: Integer;
```

```cpp
int __fastcall GetSignatureCount();
```

### VerifySignature

True when the signature matches the signed bytes.

```pascal
function VerifySignature(AIndex: Integer): Boolean;
```

```cpp
bool __fastcall VerifySignature(int AIndex);
```

### GetSignatureInfo

Certificate information of the signer.

```pascal
function GetSignatureInfo(AIndex: Integer): TsgcPDFCertificateInfo;
```

```cpp
TsgcPDFCertificateInfo __fastcall GetSignatureInfo(int AIndex);
```

### IsDocumentModified

True when the file was changed after this signature.

```pascal
function IsDocumentModified(AIndex: Integer): Boolean;
```

```cpp
bool __fastcall IsDocumentModified(int AIndex);
```

### IsSignatureTrusted

True when the certificate chain is trusted by Windows.

```pascal
function IsSignatureTrusted(AIndex: Integer): Boolean;
```

```cpp
bool __fastcall IsSignatureTrusted(int AIndex);
```

