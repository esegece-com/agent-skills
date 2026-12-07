# TsgcAIDocumentExtractionResult

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets

## Properties

| Property | Type |
| --- | --- |
| `double Confidence { get; set; }` | `double` |
| `string Data { get; set; }` | `string` |
| `List<string> FieldConfidences { get; }` | `List<string>` |
| `string OCRText { get; set; }` | `string` |
| `string RawResponse { get; set; }` | `string` |
| `bool UsedOCR { get; set; }` | `bool` |
| `bool Valid { get; set; }` | `bool` |
| `List<string> ValidationErrors { get; }` | `List<string>` |

## Methods

| Method | Returns |
| --- | --- |
| `void Clear()` | `void` |
| `double FieldConfidence(string aPath)` | `double` |

