# TsgcAIDocumentExtractionResult

kind: class
unit: sgcAI_DocumentExtractor

## Properties

| Delphi | Type |
| --- | --- |
| `Data: string` | `string` |
| `RawResponse: string` | `string` |
| `Valid: Boolean` | `Boolean` |
| `ValidationErrors: TStringList (read-only)` | `TStringList` |
| `Confidence: Double` | `Double` |
| `FieldConfidences: TStringList (read-only)` | `TStringList` |
| `UsedOCR: Boolean` | `Boolean` |
| `OCRText: string` | `string` |

## Methods

```pascal
procedure Clear;
function FieldConfidence(const aPath: string): Double;
```

