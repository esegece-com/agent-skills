# TsgcPDFSignatureVerifier

unit: sgcPDF_Signatures

Add `sgcPDF_Signatures` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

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

