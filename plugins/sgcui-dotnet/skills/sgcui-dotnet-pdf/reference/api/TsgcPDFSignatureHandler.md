# TsgcPDFSignatureHandler

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF
host: none (model, shared by every host)
delphi: TsgcPDFSignatureHandler (unit sgcPDF_Signatures)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPDF_Signatures

Signs PDF documents with an X.509 certificate and its private key. The signature is a detached PKCS#7 (CMS) signature (/SubFilter /adbe.pkcs7.detached) created through the Windows CryptoAPI, and it is added as an incremental update so the original bytes stay unchanged.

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

### Example

```csharp
static void SignPDF(string AInput, string AOutput)
{
  using (TsgcPDFSignatureHandler oSigner = new TsgcPDFSignatureHandler())
  {
    oSigner.LoadCertificateFromPFX("signer.pfx", "test123");
    Console.WriteLine("Signing as " + oSigner.GetCertificateInfo().SubjectName);
    oSigner.Reason = "Document approval";
    oSigner.Location = "Barcelona";
    oSigner.HashAlgorithm = TsgcPDFSignatureHashAlgorithm.shaSHA256;
    // visible signature field on page 1: Left, Bottom, Right, Top
    oSigner.SetField("Signature1", 0, 50, 50, 250, 100);
    oSigner.SignDocument(AInput, AOutput);
  }
}
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcPDFSignatureAppearance Appearance { get; set; }` | [TsgcPDFSignatureAppearance](../types/TsgcPDFSignatureAppearance.md) | Visible signature appearance: ShowName, ShowDate, ShowReason, ShowLocation, Text, FontName, FontSize, ImageData (a PNG or JPEG image) and InkContent (vector ink). See Signature Appearance with a Handwritten Signature. |
| `TsgcPDFCertificateInfo CertInfo { get; }` | [TsgcPDFCertificateInfo](../types/TsgcPDFCertificateInfo.md) | Information of the loaded certificate. |
| `string ContactInfo { get; set; }` | `string` | Contact information. |
| `TsgcPDFSignatureHashAlgorithm HashAlgorithm { get; set; }` | [TsgcPDFSignatureHashAlgorithm](../types/TsgcPDFSignatureHashAlgorithm.md) | shaSHA1, shaSHA256 (default), shaSHA384 or shaSHA512. |
| `string Location { get; set; }` | `string` | Place of signing. |
| `string Name { get; set; }` | `string` | |
| `TsgcPDFExternalSignEvent OnExternalSign { get; set; }` | [TsgcPDFExternalSignEvent](../types/TsgcPDFExternalSignEvent.md) | |
| `TsgcPDFTimestampEvent OnTimestamp { get; set; }` | [TsgcPDFTimestampEvent](../types/TsgcPDFTimestampEvent.md) | |
| `int PlaceholderSize { get; set; }` | `int` | |
| `string Reason { get; set; }` | `string` | Reason for signing. |
| `string SignerName { get; set; }` | `string` | Name of the signer written in the signature. Same as Name. |
| `TsgcPDFSignatureSubFilter SubFilter { get; set; }` | [TsgcPDFSignatureSubFilter](../types/TsgcPDFSignatureSubFilter.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddDSSCRL(byte[] AData)` | `void` | |
| `void AddDSSCertificate(byte[] AData)` | `void` | |
| `void AddDSSDocument(string AInputFile, string AOutputFile)` | `void` | |
| `void AddDSSOCSPResponse(byte[] AData)` | `void` | |
| `void AddDSSStream(Stream AInputStream, Stream AOutputStream)` | `void` | |
| `void ClearDSS()` | `void` | |
| `TsgcPDFCertificateInfo GetCertificateInfo()` | [TsgcPDFCertificateInfo](../types/TsgcPDFCertificateInfo.md) | SubjectName, IssuerName, SerialNumber, NotBefore, NotAfter and Thumbprint of the loaded certificate. |
| `TsgcStringList ListCertificates()` | [TsgcStringList](../types/TsgcStringList.md) | Certificates of the store. The caller frees the list. |
| `void LoadCertificateFromPFX(string AFileName, string APassword)` | `void` | Loads a certificate and private key from a PFX (PKCS#12) file. |
| `void LoadCertificateFromStore(string ASubjectName)` | `void` | Finds a certificate by subject name in the current user MY store. |
| `void LoadCertificateFromThumbprint(string AThumbprint)` | `void` | Finds a certificate by SHA-1 thumbprint. |
| `void SetField(string AName, int APageIndex, double ALeft, double ABottom, double ARight, double ATop)` | `void` | Visible signature field on a page. |
| `void SetInvisible()` | `void` | Invisible signature. |
| `void SignDocument(string AInputFile, string AOutputFile)` | `void` | Signs a file. |
| `void SignDocumentStream(Stream AInputStream, Stream AOutputStream)` | `void` | Signs a stream. |
| `void TimestampDocument(string AInputFile, string AOutputFile)` | `void` | |
| `void TimestampDocumentStream(Stream AInputStream, Stream AOutputStream)` | `void` | |

