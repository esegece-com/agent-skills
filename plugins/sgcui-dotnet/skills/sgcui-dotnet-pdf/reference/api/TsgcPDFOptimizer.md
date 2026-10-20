# TsgcPDFOptimizer

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF
host: none (model, shared by every host)
delphi: TsgcPDFOptimizer (unit sgcPDF_Optimize)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcPDFOptimizeOptions Options { get; set; }` | [TsgcPDFOptimizeOptions](../types/TsgcPDFOptimizeOptions.md) |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcStringList GetLog()` | [TsgcStringList](../types/TsgcStringList.md) |
| `long GetSizeReduction()` | `long` |
| `void Optimize(string AInputFile, string AOutputFile)` | `void` |
| `void OptimizeStream(Stream AInputStream, Stream AOutputStream)` | `void` |

