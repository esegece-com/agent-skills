# TsgcPDFRedactor

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF
host: none (model, shared by every host)
delphi: TsgcPDFRedactor (unit sgcPDF_Redaction)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `int AreaCount { get; }` | `int` |
| `TsgcPDFRedactionOptions Options { get; set; }` | [TsgcPDFRedactionOptions](../types/TsgcPDFRedactionOptions.md) |
| `int RedactedImages { get; }` | `int` |
| `int RemovedAnnotations { get; }` | `int` |
| `int RemovedGlyphs { get; }` | `int` |
| `int RemovedImages { get; }` | `int` |
| `int RemovedPaths { get; }` | `int` |
| `int TextMatches { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void AddArea(int APageIndex, TsgcPDFRect ARect)` | `void` |
| `void AddArea(int APageIndex, double ALeft, double ABottom, double ARight, double ATop)` | `void` |
| `void AddQuad(int APageIndex, TsgcPDFRedactionQuad AQuad)` | `void` |
| `void AddText(string AText, bool ACaseSensitive, bool AWholeWord, int APageIndex)` | `void` |
| `void Apply(TsgcPDFDocument ADocument)` | `void` |
| `void Apply(string AInputFile, string AOutputFile)` | `void` |
| `byte[] ApplyToBytes(byte[] AData)` | `byte[]` |
| `void ApplyToStream(Stream AInput, Stream AOutput)` | `void` |
| `void Clear()` | `void` |
| `TsgcStringList GetLog()` | [TsgcStringList](../types/TsgcStringList.md) |

