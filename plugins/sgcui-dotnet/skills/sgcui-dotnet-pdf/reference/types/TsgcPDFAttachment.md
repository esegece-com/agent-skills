# TsgcPDFAttachment

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF

## Properties

| Property | Type |
| --- | --- |
| `DateTime CreationDate { get; set; }` | `DateTime` |
| `string Description { get; set; }` | `string` |
| `string MimeType { get; set; }` | `string` |
| `DateTime ModDate { get; set; }` | `DateTime` |
| `string Name { get; }` | `string` |
| `TsgcPDFAFRelationship Relationship { get; set; }` | [TsgcPDFAFRelationship](TsgcPDFAFRelationship.md) |
| `long Size { get; }` | `long` |

## Methods

| Method | Returns |
| --- | --- |
| `byte[] CheckSum()` | `byte[]` |
| `byte[] GetBytes()` | `byte[]` |
| `void SaveToFile(string AFileName)` | `void` |
| `void SaveToStream(Stream AStream)` | `void` |
| `void SetData(byte[] AData)` | `void` |

