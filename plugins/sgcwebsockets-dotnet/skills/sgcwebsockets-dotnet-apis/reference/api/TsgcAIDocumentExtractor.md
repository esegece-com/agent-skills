# TsgcAIDocumentExtractor

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

```csharp
chat.Provider = TsgcAIChatProvider.aicpOpenAI;
chat.ChatOptions.ApiKey = "API_KEY";
chat.ChatOptions.Model = "gpt-6-luna";

extractor.AIChat = chat;
extractor.Preset = TsgcAIDocumentPreset.dpInvoice;
string json = extractor.ExtractFile("invoice.pdf");
```

The step by step guide Extract data from an invoice shows a complete example, with confidence checks and the OCR fallback.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcAI_Chat AIChat { get; set; }` | [TsgcAI_Chat](../types/TsgcAI_Chat.md) | The TsgcAIChat component that sends the documents to the AI provider. |
| `bool IncludeConfidence { get; set; }` | `bool` | Asks the model for a confidence value per extracted field. |
| `List<string> Instructions { get; set; }` | `List<string>` | Additional extraction instructions appended to the prompt. |
| `TsgcAIDocumentExtractionResult LastResult { get; }` | [TsgcAIDocumentExtractionResult](../types/TsgcAIDocumentExtractionResult.md) | Result of the last extraction: data, validation errors, confidences and OCR text. |
| `double MinConfidence { get; set; }` | `double` | Threshold under which OnLowConfidence is raised for a field. |
| `TsgcAIOCR_Base OCR { get; set; }` | [TsgcAIOCR_Base](../types/TsgcAIOCR_Base.md) | Local OCR component used by OCRMode. |
| `TsgcAIDocumentOCRMode OCRMode { get; set; }` | [TsgcAIDocumentOCRMode](../types/TsgcAIDocumentOCRMode.md) | When the local OCR is used instead of sending the attachments to the model. |
| `TsgcAIDocumentPreset Preset { get; set; }` | [TsgcAIDocumentPreset](../types/TsgcAIDocumentPreset.md) | Selects a built in schema (invoice, receipt, identity document) instead of Schema. |
| `bool RaiseOnInvalid { get; set; }` | `bool` | Raises EsgcAIDocumentExtractor when the data still does not validate after the retries. |
| `List<string> Schema { get; set; }` | `List<string>` | JSON Schema of the data to extract, used when Preset is dpCustom. |
| `string SchemaName { get; set; }` | `string` | Name sent to the provider together with the schema. |
| `int ValidationRetries { get; set; }` | `int` | Number of times the model is asked again when the data does not validate. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnExtracted` | [TsgcAIDocumentExtractedEvent](../types/TsgcAIDocumentExtractedEvent.md) | Fired after every successful extraction. |
| `OnLowConfidence` | [TsgcAIDocumentLowConfidenceEvent](../types/TsgcAIDocumentLowConfidenceEvent.md) | Fired once per field whose confidence is lower than MinConfidence. |
| `OnOCRFallback` | [TsgcAIDocumentOCRFallbackEvent](../types/TsgcAIDocumentOCRFallbackEvent.md) | Fired when the vision request fails and the extraction falls back to the local OCR. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `string ExtractAttachments(TsgcAIChatAttachments aAttachments)` | `string` | Extracts the data of documents already loaded as TsgcAIChatAttachments. |
| `string ExtractFile(string aFileName)` | `string` | Extracts the data of one PDF or image file and returns it as JSON. |
| `string ExtractFiles(IEnumerable<string> aFileNames)` | `string` | Extracts the data of several files that make up one document. |

## Method details

### ExtractAttachments

Extracts the data of documents already loaded as TsgcAIChatAttachments.

```csharp
string ExtractAttachments(TsgcAIChatAttachments aAttachments);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aAttachments` | `TsgcAIChatAttachments` | The documents to extract, sent in order in one request. |

**Returns:** The extracted data as a JSON document, the same text as LastResult.Data. (`string`)

**Remarks**

Use it when the document is already in memory, for example received from a database or an upload, as base64 plus its media type. The list stays owned by the caller. See TsgcAIChat Documents and PDF for the attachments class. With the local OCR, the attachments are decoded to temporary files before they are recognised.

Raises **EsgcAIDocumentExtractor** when AIChat is not assigned, when the schema is empty or invalid, when there is nothing to extract, when OCRMode needs an OCR that is not assigned, and when the data does not validate and RaiseOnInvalid is True. Transport and provider errors of the chat propagate to the caller as they are, they do not reach OnChatError.

**Example**

```csharp
var attachments = new TsgcAIChatAttachments();
attachments.Add(base64, "application/pdf", "invoice.pdf");
string json = extractor.ExtractAttachments(attachments);
```

### ExtractFile

Extracts the data of one PDF or image file and returns it as JSON.

```csharp
string ExtractFile(string aFileName);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileName` | `string` | Full path of the PDF or image file. |

**Returns:** The extracted data as a JSON document, the same text as LastResult.Data. (`string`)

**Remarks**

The file is read and sent as an attachment of the user message. The media type comes from the extension: `.pdf`, `.png`, `.jpg`, `.jpeg`, `.gif` and `.webp` are accepted, any other extension raises **EsgcAIChat**. PDF files are accepted by OpenAI, Anthropic and Gemini; DeepSeek, Grok, Mistral and Ollama accept images only.

After the answer is read it is validated, retried when needed (ValidationRetries), the confidences are parsed, OnLowConfidence is raised for the weak fields and OnExtracted is raised with the result.

Raises **EsgcAIDocumentExtractor** when AIChat is not assigned, when the schema is empty or invalid, when there is nothing to extract, when OCRMode needs an OCR that is not assigned, and when the data does not validate and RaiseOnInvalid is True. Transport and provider errors of the chat propagate to the caller as they are, they do not reach OnChatError.

**Example**

```csharp
extractor.Preset = TsgcAIDocumentPreset.dpInvoice;
string json = extractor.ExtractFile(@"C:\invoices\invoice.pdf");
```

### ExtractFiles

Extracts the data of several files that make up one document.

```csharp
string ExtractFiles(IEnumerable<string> aFileNames);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `aFileNames` | `IEnumerable<string>` | Full paths of the files, one per line, in page order. |

**Returns:** The extracted data as a JSON document, the same text as LastResult.Data. (`string`)

**Remarks**

Every file is attached, in order, to one single request, so the model sees them as the pages of one document and returns one data object. Use it for an invoice scanned as one image per page. Empty lines are skipped, and a list without any file raises **EsgcAIDocumentExtractor**.

Raises **EsgcAIDocumentExtractor** when AIChat is not assigned, when the schema is empty or invalid, when there is nothing to extract, when OCRMode needs an OCR that is not assigned, and when the data does not validate and RaiseOnInvalid is True. Transport and provider errors of the chat propagate to the caller as they are, they do not reach OnChatError.

**Example**

```csharp
string json = extractor.ExtractFiles(new[] { "page1.png", "page2.png" });
```

