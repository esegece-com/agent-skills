# TsgcPDFSignatureVerifier

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF
host: none (model, shared by every host)
delphi: TsgcPDFSignatureVerifier (unit sgcPDF_Signatures)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Methods

| Method | Returns |
| --- | --- |
| `TsgcPDFSignatureInfo GetSignature(int AIndex)` | [TsgcPDFSignatureInfo](../types/TsgcPDFSignatureInfo.md) |
| `int GetSignatureCount()` | `int` |
| `TsgcPDFCertificateInfo GetSignatureInfo(int AIndex)` | [TsgcPDFCertificateInfo](../types/TsgcPDFCertificateInfo.md) |
| `bool IsDocumentModified(int AIndex)` | `bool` |
| `bool IsSignatureTrusted(int AIndex)` | `bool` |
| `void LoadDocument(string AFileName)` | `void` |
| `bool VerifySignature(int AIndex)` | `bool` |

