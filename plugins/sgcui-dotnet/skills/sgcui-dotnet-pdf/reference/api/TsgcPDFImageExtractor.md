# TsgcPDFImageExtractor

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF
host: none (model, shared by every host)
delphi: TsgcPDFImageExtractor (unit sgcPDF_ImageExtract)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `int Count { get; }` | `int` |
| `TsgcPDFDocument Document { get; set; }` | `TsgcPDFDocument` |
| `TsgcStringList Errors { get; }` | [TsgcStringList](../types/TsgcStringList.md) |
| `string FileNamePattern { get; set; }` | `string` |
| `bool IncludeAlpha { get; set; }` | `bool` |
| `bool IncludeAnnotations { get; set; }` | `bool` |
| `bool IncludeInline { get; set; }` | `bool` |
| `bool IncludeUnused { get; set; }` | `bool` |
| `TsgcPDFImageItem this[int AIndex] { get; }` | [TsgcPDFImageItem](../types/TsgcPDFImageItem.md) |
| `int MaxFormDepth { get; set; }` | `int` |
| `TsgcPDFParser Parser { get; set; }` | [TsgcPDFParser](../types/TsgcPDFParser.md) |
| `bool UniqueOnly { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `bool CanSaveAsJPEG(int AIndex)` | `bool` |
| `void Clear()` | `void` |
| `int ExtractAll(string AFolder, TsgcPDFImageExtractFormat AFormat)` | `int` |
| `byte[] GetBMPBytes(int AIndex)` | `byte[]` |
| `byte[] GetJPEGBytes(int AIndex)` | `byte[]` |
| `byte[] GetPNGBytes(int AIndex)` | `byte[]` |
| `byte[] GetPixels(int AIndex, out int AWidth, out int AHeight, out int AChannels)` | `byte[]` |
| `byte[] GetRawBytes(int AIndex)` | `byte[]` |
| `TsgcPDFImageItem Items(int AIndex)` | [TsgcPDFImageItem](../types/TsgcPDFImageItem.md) |
| `int PageCount()` | `int` |
| `void SaveAsBMP(int AIndex, string AFileName)` | `void` |
| `void SaveAsJPEG(int AIndex, string AFileName)` | `void` |
| `void SaveAsPNG(int AIndex, string AFileName)` | `void` |
| `void SaveToFile(int AIndex, string AFileName)` | `void` |
| `void SaveToStream(int AIndex, Stream AStream, TsgcPDFImageExtractFormat AFormat)` | `void` |
| `void Scan()` | `void` |
| `void ScanPage(int APageIndex)` | `void` |

