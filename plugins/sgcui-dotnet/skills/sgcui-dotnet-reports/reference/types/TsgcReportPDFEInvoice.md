# TsgcReportPDFEInvoice

namespace: esegece.sgcReports
assembly: esegece.sgcReports

## Properties

| Property | Type |
| --- | --- |
| `string FileName { get; set; }` | `string` |
| `TsgcReportEInvoiceProfile Profile { get; set; }` | [TsgcReportEInvoiceProfile](TsgcReportEInvoiceProfile.md) |
| `string Version { get; set; }` | `string` |
| `byte[] XML { get; set; }` | `byte[]` |

## Methods

| Method | Returns |
| --- | --- |
| `void Assign(object aSource)` | `void` |
| `void Clear()` | `void` |
| `void LoadXMLFromFile(string aFileName)` | `void` |
| `void LoadXMLFromStream(Stream aStream)` | `void` |
| `void SetXML(string aXML)` | `void` |

