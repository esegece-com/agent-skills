# TsgcPDFTextOutliner

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF
host: none (model, shared by every host)
delphi: TsgcPDFTextOutliner (unit sgcPDF_TextOutlines)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `int ConvertedGlyphs { get; }` | `int` |
| `int RemovedFonts { get; }` | `int` |
| `int RemovedGlyphs { get; }` | `int` |
| `int SkippedGlyphs { get; }` | `int` |
| `int SubstitutedGlyphs { get; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Apply(TsgcPDFDocument ADocument)` | `void` |
| `void Apply(string AInputFile, string AOutputFile)` | `void` |
| `byte[] ApplyToBytes(byte[] AData)` | `byte[]` |
| `void ApplyToStream(Stream AInput, Stream AOutput)` | `void` |
| `TsgcStringList GetLog()` | [TsgcStringList](../types/TsgcStringList.md) |

