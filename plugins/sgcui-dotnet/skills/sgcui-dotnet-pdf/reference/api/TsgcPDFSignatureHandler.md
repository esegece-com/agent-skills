# TsgcPDFSignatureHandler

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF
host: none (model, shared by every host)
delphi: TsgcPDFSignatureHandler (unit sgcPDF_Signatures)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcPDFSignatureAppearance Appearance { get; set; }` | [TsgcPDFSignatureAppearance](../types/TsgcPDFSignatureAppearance.md) |
| `TsgcPDFCertificateInfo CertInfo { get; }` | [TsgcPDFCertificateInfo](../types/TsgcPDFCertificateInfo.md) |
| `string ContactInfo { get; set; }` | `string` |
| `TsgcPDFSignatureHashAlgorithm HashAlgorithm { get; set; }` | [TsgcPDFSignatureHashAlgorithm](../types/TsgcPDFSignatureHashAlgorithm.md) |
| `string Location { get; set; }` | `string` |
| `string Name { get; set; }` | `string` |
| `TsgcPDFExternalSignEvent OnExternalSign { get; set; }` | [TsgcPDFExternalSignEvent](../types/TsgcPDFExternalSignEvent.md) |
| `TsgcPDFTimestampEvent OnTimestamp { get; set; }` | [TsgcPDFTimestampEvent](../types/TsgcPDFTimestampEvent.md) |
| `int PlaceholderSize { get; set; }` | `int` |
| `string Reason { get; set; }` | `string` |
| `string SignerName { get; set; }` | `string` |
| `TsgcPDFSignatureSubFilter SubFilter { get; set; }` | [TsgcPDFSignatureSubFilter](../types/TsgcPDFSignatureSubFilter.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void AddDSSCRL(byte[] AData)` | `void` |
| `void AddDSSCertificate(byte[] AData)` | `void` |
| `void AddDSSDocument(string AInputFile, string AOutputFile)` | `void` |
| `void AddDSSOCSPResponse(byte[] AData)` | `void` |
| `void AddDSSStream(Stream AInputStream, Stream AOutputStream)` | `void` |
| `void ClearDSS()` | `void` |
| `TsgcPDFCertificateInfo GetCertificateInfo()` | [TsgcPDFCertificateInfo](../types/TsgcPDFCertificateInfo.md) |
| `TsgcStringList ListCertificates()` | [TsgcStringList](../types/TsgcStringList.md) |
| `void LoadCertificateFromPFX(string AFileName, string APassword)` | `void` |
| `void LoadCertificateFromStore(string ASubjectName)` | `void` |
| `void LoadCertificateFromThumbprint(string AThumbprint)` | `void` |
| `void SetField(string AName, int APageIndex, double ALeft, double ABottom, double ARight, double ATop)` | `void` |
| `void SetInvisible()` | `void` |
| `void SignDocument(string AInputFile, string AOutputFile)` | `void` |
| `void SignDocumentStream(Stream AInputStream, Stream AOutputStream)` | `void` |
| `void TimestampDocument(string AInputFile, string AOutputFile)` | `void` |
| `void TimestampDocumentStream(Stream AInputStream, Stream AOutputStream)` | `void` |

