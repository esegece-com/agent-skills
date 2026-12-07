# TsgcAIDocumentExtractor

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

Extracts structured data from PDF documents and images with any AI provider.

TsgcAIDocumentExtractor reads PDF documents and images (invoices, receipts, identity documents or any document you describe with a JSON Schema) and returns the data they contain as a JSON document. It sends the document to an AI model through a linked TsgcAIChat, so every provider of TsgcAIChat can be used, and it checks the answer locally before returning it.

### How It Works

- The data to extract is described by Schema, or by a built in Preset: `dpInvoice`, `dpReceipt` or `dpIDCard`.
- The model is asked for a structured answer (`rfJSONSchema`) with a `data` member that follows your schema and, optionally, a `confidence` value per field.
- The data is validated against the schema. When it does not validate, the model is asked again with the list of errors (ValidationRetries).
- The result is returned as JSON and is also available in LastResult, with the validation errors and the confidence of every field.

### Supported Documents

PDF, PNG, JPEG, GIF and WEBP files. PDF input depends on the provider selected in the linked TsgcAIChat:

| **Provider** | **PDF** | **Images** |
| --- | --- | --- |
| aicpOpenAI | Yes | Yes |
| aicpAnthropic | Yes | Yes |
| aicpGemini | Yes | Yes |
| aicpDeepSeek | No | Yes |
| aicpGrok | No | Yes |
| aicpMistral | No | Yes |
| aicpOllama | No | Yes |

### Schema Rules

With OpenAI the schema is sent in strict mode: every object must declare `"additionalProperties": false`, every property must be listed in `required`, and optional values use a nullable type such as `["string","null"]`. The presets already follow these rules. The local validation checks `type`, `properties`, `required`, `items` and `enum`, recursing into nested objects and arrays.

### Local OCR

Link a TsgcAIOCRTesseract or a TsgcAIOCRWindows to OCR and set OCRMode to recognise the text of the images locally, either as a fallback when the vision request fails (`domFallback`) or always (`domAlways`), which lets a text only model extract the data. The local OCR accepts images only.

Two local OCR engines are available. TsgcAIOCRTesseract runs the Tesseract command line tool on Windows, Linux and macOS, and needs Tesseract installed. TsgcAIOCRWindows uses the OCR engine built into Windows 10 and later, so nothing has to be installed or deployed; it reads the OCR language packs installed in Windows.

### Quick Start

```pascal
oChat.Provider := aicpOpenAI;
oChat.ChatOptions.ApiKey := 'API_KEY';
oChat.ChatOptions.Model := 'gpt-6-luna';

oExtractor.AIChat := oChat;
oExtractor.Preset := dpInvoice;
vJSON := oExtractor.ExtractFile('invoice.pdf');
```

```cpp
oChat->Provider = aicpOpenAI;
oChat->ChatOptions->ApiKey = "API_KEY";
oChat->ChatOptions->Model = "gpt-6-luna";

oExtractor->AIChat = oChat;
oExtractor->Preset = dpInvoice;
String vJSON = oExtractor->ExtractFile("invoice.pdf");
```

The step by step guide Extract data from an invoice shows a complete example, with confidence checks and the OCR fallback.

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
function ExtractAttachments(const aAttachments: TsgcAIChatAttachments): string;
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

## Method details

### GetPresetSchema

Returns the JSON Schema of a built in preset.

```pascal
class function GetPresetSchema(aPreset: TsgcAIDocumentPreset): string;
```

```cpp
static UnicodeString __fastcall GetPresetSchema(TsgcAIDocumentPreset aPreset);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPreset` | `TsgcAIDocumentPreset` | The preset whose schema is returned. |

**Returns:** The JSON Schema text. (`string`)

**Remarks**

Class method. The schema is strict mode compatible, so it can be copied into Schema, adapted (for example adding a purchase_order field to the invoice) and used with Preset set to dpCustom. Returns an empty string for dpCustom.

**Example**

```pascal
oExtractor.Schema.Text := TsgcAIDocumentExtractor.GetPresetSchema(dpInvoice);
oExtractor.Preset := dpCustom;
```

### GetPresetInstructions

Returns the extraction instructions of a built in preset.

```pascal
class function GetPresetInstructions(aPreset: TsgcAIDocumentPreset): string;
```

```cpp
static UnicodeString __fastcall GetPresetInstructions(TsgcAIDocumentPreset aPreset);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aPreset` | `TsgcAIDocumentPreset` | The preset whose instructions are returned. |

**Returns:** The instructions text. (`string`)

**Remarks**

Class method. Returns the instructions a preset adds to the prompt, so a custom schema built from GetPresetSchema can keep them through Instructions. Returns an empty string for dpCustom.

**Example**

```pascal
oExtractor.Instructions.Text := TsgcAIDocumentExtractor.GetPresetInstructions(dpInvoice);
```

### ExtractFile

Extracts the data of one PDF or image file and returns it as JSON.

```pascal
function ExtractFile(const aFileName: string): string;
```

```cpp
UnicodeString __fastcall ExtractFile(const UnicodeString aFileName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `const string` | Full path of the PDF or image file. |

**Returns:** The extracted data as a JSON document, the same text as LastResult.Data. (`string`)

**Remarks**

The file is read and sent as an attachment of the user message. The media type comes from the extension: `.pdf`, `.png`, `.jpg`, `.jpeg`, `.gif` and `.webp` are accepted, any other extension raises **EsgcAIChat**. PDF files are accepted by OpenAI, Anthropic and Gemini; DeepSeek, Grok, Mistral and Ollama accept images only.

After the answer is read it is validated, retried when needed (ValidationRetries), the confidences are parsed, OnLowConfidence is raised for the weak fields and OnExtracted is raised with the result.

Raises **EsgcAIDocumentExtractor** when AIChat is not assigned, when the schema is empty or invalid, when there is nothing to extract, when OCRMode needs an OCR that is not assigned, and when the data does not validate and RaiseOnInvalid is True. Transport and provider errors of the chat propagate to the caller as they are, they do not reach OnChatError.

**Example**

```pascal
oExtractor.Preset := dpInvoice;
vJSON := oExtractor.ExtractFile('C:\invoices\invoice.pdf');
```

```cpp
oExtractor->Preset = dpInvoice;
String vJSON = oExtractor->ExtractFile("C:\\invoices\\invoice.pdf");
```

### ExtractFiles

Extracts the data of several files that make up one document.

```pascal
function ExtractFiles(const aFileNames: TStrings): string;
```

```cpp
UnicodeString __fastcall ExtractFiles(TStrings * const aFileNames);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileNames` | `const TStrings` | Full paths of the files, one per line, in page order. |

**Returns:** The extracted data as a JSON document, the same text as LastResult.Data. (`string`)

**Remarks**

Every file is attached, in order, to one single request, so the model sees them as the pages of one document and returns one data object. Use it for an invoice scanned as one image per page. Empty lines are skipped, and a list without any file raises **EsgcAIDocumentExtractor**.

Raises **EsgcAIDocumentExtractor** when AIChat is not assigned, when the schema is empty or invalid, when there is nothing to extract, when OCRMode needs an OCR that is not assigned, and when the data does not validate and RaiseOnInvalid is True. Transport and provider errors of the chat propagate to the caller as they are, they do not reach OnChatError.

**Example**

```pascal
oFiles := TStringList.Create;
Try
  oFiles.Add('page1.png');
  oFiles.Add('page2.png');
  vJSON := oExtractor.ExtractFiles(oFiles);
Finally
  oFiles.Free;
End;
```

### ExtractAttachments

Extracts the data of documents already loaded as TsgcAIChatAttachments.

```pascal
function ExtractAttachments(const aAttachments: TsgcAIChatAttachments): string;
```

```cpp
UnicodeString __fastcall ExtractAttachments(TsgcAIChatAttachments * const aAttachments);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aAttachments` | `const TsgcAIChatAttachments` | The documents to extract, sent in order in one request. |

**Returns:** The extracted data as a JSON document, the same text as LastResult.Data. (`string`)

**Remarks**

Use it when the document is already in memory, for example received from a database or an upload, as base64 plus its media type. The list stays owned by the caller. See TsgcAIChat Documents and PDF for the attachments class. With the local OCR, the attachments are decoded to temporary files before they are recognised.

Raises **EsgcAIDocumentExtractor** when AIChat is not assigned, when the schema is empty or invalid, when there is nothing to extract, when OCRMode needs an OCR that is not assigned, and when the data does not validate and RaiseOnInvalid is True. Transport and provider errors of the chat propagate to the caller as they are, they do not reach OnChatError.

**Example**

```pascal
oAttachments := TsgcAIChatAttachments.Create;
Try
  oAttachments.Add(vBase64, 'application/pdf', 'invoice.pdf');
  vJSON := oExtractor.ExtractAttachments(oAttachments);
Finally
  oAttachments.Free;
End;
```

