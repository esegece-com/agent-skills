# TsgcPDFSignatureVerifier

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF
host: none (model, shared by every host)
delphi: TsgcPDFSignatureVerifier (unit sgcPDF_Signatures)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPDF_Signatures

Verifies the digital signatures of a PDF document: checks that each signature is cryptographically valid, whether the signed byte ranges still cover the whole file, and whether the signer certificate chains to a trusted root in the Windows certificate store.

### Example

```csharp
static void VerifyPDF(string AFileName)
{
  using (TsgcPDFSignatureVerifier oVerifier = new TsgcPDFSignatureVerifier())
  {
    oVerifier.LoadDocument(AFileName);
    for (int i = 0; i < oVerifier.GetSignatureCount(); i++)
    {
      TsgcPDFCertificateInfo oCert = oVerifier.GetSignatureInfo(i);
      Console.WriteLine("Signer:   " + oCert.SubjectName);
      Console.WriteLine("Valid:    " + oVerifier.VerifySignature(i));
      Console.WriteLine("Modified: " + oVerifier.IsDocumentModified(i));
      Console.WriteLine("Trusted:  " + oVerifier.IsSignatureTrusted(i));
    }
  }
}
```

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcPDFSignatureInfo GetSignature(int AIndex)` | [TsgcPDFSignatureInfo](../types/TsgcPDFSignatureInfo.md) | |
| `int GetSignatureCount()` | `int` | Number of signatures. |
| `TsgcPDFCertificateInfo GetSignatureInfo(int AIndex)` | [TsgcPDFCertificateInfo](../types/TsgcPDFCertificateInfo.md) | Certificate information of the signer. |
| `bool IsDocumentModified(int AIndex)` | `bool` | True when the file was changed after this signature. |
| `bool IsSignatureTrusted(int AIndex)` | `bool` | True when the certificate chain is trusted by Windows. |
| `void LoadDocument(string AFileName)` | `void` | Loads a signed PDF. |
| `bool VerifySignature(int AIndex)` | `bool` | True when the signature matches the signed bytes. |

