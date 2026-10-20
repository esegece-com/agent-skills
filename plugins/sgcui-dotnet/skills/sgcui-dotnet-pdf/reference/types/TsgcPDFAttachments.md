# TsgcPDFAttachments

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `bool FacturX { get; }` | `bool` |
| `string FacturXFileName { get; }` | `string` |
| `TsgcPDFFacturXProfile FacturXProfile { get; }` | [TsgcPDFFacturXProfile](TsgcPDFFacturXProfile.md) |
| `TsgcPDFAttachment this[int AIndex] { get; }` | [TsgcPDFAttachment](TsgcPDFAttachment.md) |
| `TNotifyEvent OnPDFA3Required { get; set; }` | [TNotifyEvent](TNotifyEvent.md) |
| `bool PDFACompliantFiles { get; set; }` | `bool` |
| `TsgcPDFALevel PDFALevel { get; set; }` | [TsgcPDFALevel](TsgcPDFALevel.md) |
| `bool ShowAttachmentsPanel { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcPDFAttachment AddFacturX(byte[] AXML, TsgcPDFFacturXProfile AProfile, string AFileName, string AVersion)` | [TsgcPDFAttachment](TsgcPDFAttachment.md) |
| `TsgcPDFAttachment AddFromBytes(string AName, byte[] AData, string AMimeType, string ADescription, TsgcPDFAFRelationship ARelationship)` | [TsgcPDFAttachment](TsgcPDFAttachment.md) |
| `TsgcPDFAttachment AddFromFile(string AFileName, string AMimeType, string ADescription, TsgcPDFAFRelationship ARelationship)` | [TsgcPDFAttachment](TsgcPDFAttachment.md) |
| `TsgcPDFAttachment AddFromStream(string AName, Stream AStream, string AMimeType, string ADescription, TsgcPDFAFRelationship ARelationship)` | [TsgcPDFAttachment](TsgcPDFAttachment.md) |
| `void CheckPDFALevel(TsgcPDFALevel ALevel)` | `void` |
| `void Clear()` | `void` |
| `void Delete(int AIndex)` | `void` |
| `string GetXMPExtension()` | `string` |
| `int IndexOf(string AName)` | `int` |
| `void LoadFromParser(TsgcPDFParser AParser, TsgcPDFDictionary ACatalog)` | `void` |
| `void WriteToWriter(TsgcPDFWriter AWriter, TsgcPDFDictionary ACatalog)` | `void` |

