# TsgcAIDocumentExtractor

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` | Read-only component version string. |
| `LastResult: TsgcAIDocumentExtractionResult (read-only)` | [TsgcAIDocumentExtractionResult](../types/TsgcAIDocumentExtractionResult.md) | `__property TsgcAIDocumentExtractionResult * LastResult /* read-only */;` | Result of the last extraction: data, validation errors, confidences and OCR text. |
| `AIChat: TsgcAI_Chat` | [TsgcAI_Chat](../types/TsgcAI_Chat.md) | `__property TsgcAI_Chat * AIChat;` | The TsgcAIChat component that sends the documents to the AI provider. |
| `Schema: TStringList` | `TStringList` | `__property TStringList * Schema;` | JSON Schema of the data to extract, used when Preset is dpCustom. |
| `Instructions: TStringList` | `TStringList` | `__property TStringList * Instructions;` | Additional extraction instructions appended to the prompt. |
| `SchemaName: string` | `string` | `__property UnicodeString SchemaName;` | Name sent to the provider together with the schema. |
| `IncludeConfidence: Boolean` | `Boolean` | `__property bool IncludeConfidence;` | Asks the model for a confidence value per extracted field. |
| `MinConfidence: Double` | `Double` | `__property double MinConfidence;` | Threshold under which OnLowConfidence is raised for a field. |
| `ValidationRetries: Integer` | `Integer` | `__property int ValidationRetries;` | Number of times the model is asked again when the data does not validate. |
| `RaiseOnInvalid: Boolean` | `Boolean` | `__property bool RaiseOnInvalid;` | Raises EsgcAIDocumentExtractor when the data still does not validate after the retries. |
| `Preset: TsgcAIDocumentPreset` | [TsgcAIDocumentPreset](../types/TsgcAIDocumentPreset.md) | `__property TsgcAIDocumentPreset Preset;` | Selects a built in schema (invoice, receipt, identity document) instead of Schema. |
| `OCR: TsgcAIOCR_Base` | [TsgcAIOCR_Base](../types/TsgcAIOCR_Base.md) | `__property TsgcAIOCR_Base * OCR;` | Local OCR component used by OCRMode. |
| `OCRMode: TsgcAIDocumentOCRMode` | [TsgcAIDocumentOCRMode](../types/TsgcAIDocumentOCRMode.md) | `__property TsgcAIDocumentOCRMode OCRMode;` | When the local OCR is used instead of sending the attachments to the model. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnExtracted: TsgcAIDocumentExtractedEvent` | [TsgcAIDocumentExtractedEvent](../types/TsgcAIDocumentExtractedEvent.md) | `__property TsgcAIDocumentExtractedEvent OnExtracted;` | Fired after every successful extraction. |
| `OnLowConfidence: TsgcAIDocumentLowConfidenceEvent` | [TsgcAIDocumentLowConfidenceEvent](../types/TsgcAIDocumentLowConfidenceEvent.md) | `__property TsgcAIDocumentLowConfidenceEvent OnLowConfidence;` | Fired once per field whose confidence is lower than MinConfidence. |
| `OnOCRFallback: TsgcAIDocumentOCRFallbackEvent` | [TsgcAIDocumentOCRFallbackEvent](../types/TsgcAIDocumentOCRFallbackEvent.md) | `__property TsgcAIDocumentOCRFallbackEvent OnOCRFallback;` | Fired when the vision request fails and the extraction falls back to the local OCR. |

## Methods

Delphi

```pascal
class function GetPresetSchema(aPreset: TsgcAIDocumentPreset): string;
class function GetPresetInstructions(aPreset: TsgcAIDocumentPreset): string;
function ExtractFile(const aFileName: string): string;
function ExtractFiles(const aFileNames: TStrings): string;
function ExtractAttachments(const aAttachments : TsgcAIChatAttachments): string;
```

C++Builder

```cpp
static UnicodeString __fastcall GetPresetSchema(TsgcAIDocumentPreset aPreset);
static UnicodeString __fastcall GetPresetInstructions(TsgcAIDocumentPreset aPreset);
UnicodeString __fastcall ExtractFile(const UnicodeString aFileName);
UnicodeString __fastcall ExtractFiles(TStrings * const aFileNames);
UnicodeString __fastcall ExtractAttachments(TsgcAIChatAttachments * const aAttachments);
```

| Methods | Description |
| --- | --- |
| `GetPresetSchema` | Returns the JSON Schema of a built in preset. |
| `GetPresetInstructions` | Returns the extraction instructions of a built in preset. |
| `ExtractFile` | Extracts the data of one PDF or image file and returns it as JSON. |
| `ExtractFiles` | Extracts the data of several files that make up one document. |
| `ExtractAttachments` | Extracts the data of documents already loaded as TsgcAIChatAttachments. |

