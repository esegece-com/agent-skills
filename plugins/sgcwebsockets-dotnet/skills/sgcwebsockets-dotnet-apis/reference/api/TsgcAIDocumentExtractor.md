# TsgcAIDocumentExtractor

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcAI_Chat AIChat { get; set; }` | [TsgcAI_Chat](../types/TsgcAI_Chat.md) |
| `bool IncludeConfidence { get; set; }` | `bool` |
| `List<string> Instructions { get; set; }` | `List<string>` |
| `TsgcAIDocumentExtractionResult LastResult { get; }` | [TsgcAIDocumentExtractionResult](../types/TsgcAIDocumentExtractionResult.md) |
| `double MinConfidence { get; set; }` | `double` |
| `TsgcAIOCR_Base OCR { get; set; }` | [TsgcAIOCR_Base](../types/TsgcAIOCR_Base.md) |
| `TsgcAIDocumentOCRMode OCRMode { get; set; }` | [TsgcAIDocumentOCRMode](../types/TsgcAIDocumentOCRMode.md) |
| `TsgcAIDocumentPreset Preset { get; set; }` | [TsgcAIDocumentPreset](../types/TsgcAIDocumentPreset.md) |
| `bool RaiseOnInvalid { get; set; }` | `bool` |
| `List<string> Schema { get; set; }` | `List<string>` |
| `string SchemaName { get; set; }` | `string` |
| `int ValidationRetries { get; set; }` | `int` |

## Events

| Event | Handler |
| --- | --- |
| `OnExtracted` | [TsgcAIDocumentExtractedEvent](../types/TsgcAIDocumentExtractedEvent.md) |
| `OnLowConfidence` | [TsgcAIDocumentLowConfidenceEvent](../types/TsgcAIDocumentLowConfidenceEvent.md) |
| `OnOCRFallback` | [TsgcAIDocumentOCRFallbackEvent](../types/TsgcAIDocumentOCRFallbackEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `string ExtractAttachments(TsgcAIChatAttachments aAttachments)` | `string` |
| `string ExtractFile(string aFileName)` | `string` |
| `string ExtractFiles(IEnumerable<string> aFileNames)` | `string` |

