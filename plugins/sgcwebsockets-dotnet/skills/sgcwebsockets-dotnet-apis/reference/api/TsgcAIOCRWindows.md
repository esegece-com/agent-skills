# TsgcAIOCRWindows

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

Local OCR based on the OCR engine built into Windows.

TsgcAIOCRWindows recognises the text of an image with the OCR engine included in Windows 10 and later (Windows.Media.Ocr). Nothing has to be installed or deployed with your application: the component uses the OCR language packs already installed in Windows. It can be linked to TsgcAIDocumentExtractor as the local OCR used when **OCRMode** is `domFallback` or `domAlways`, in place of TsgcAIOCRTesseract, and it can also be used on its own.

### Requirements

- Windows 10 or later. On older Windows versions **IsAvailable** returns False and **RecognizeFile** raises **EsgcAIOCR**. On other operating systems the component raises **EsgcAIOCR**.
- The OCR language pack of every language you use. Windows installs it with the language (Settings, Time and language, Language and region), or it can be added on its own, for example with `Add-WindowsCapability -Online -Name "Language.OCR~~~en-US~0.0.1.0"` from an elevated PowerShell. **GetAvailableLanguages** lists the languages installed.
- Images only: PNG, JPEG, BMP, GIF and TIFF. A PDF or any other file type raises **EsgcAIOCR**; convert the PDF pages to images first.

### Example

```csharp
var ocr = new TsgcAIOCRWindows();
ocr.Language = "en-US";
if (!ocr.IsAvailable())
    throw new Exception("Windows OCR is not available");
var languages = new List<string>();
ocr.GetAvailableLanguages(languages);
Console.WriteLine(string.Join(", ", languages));
Console.WriteLine(ocr.RecognizeFile("receipt.png"));

extractor.OCR = ocr;
extractor.OCRMode = TsgcAIDocumentOCRMode.domFallback;
```

TsgcAIOCRWindows is available in Delphi, C++Builder and .NET. In .NET the methods are `RecognizeFile(string aFileName)`, `RecognizeStream(Stream aStream, string aExtension)`, `IsAvailable()` and `GetAvailableLanguages(IList<string> aList)`, and the `OnOCRText` event passes the text as `ref string aText`.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string Language { get; set; }` | `string` | BCP-47 language tag, for example `en-US` or `es-ES`. Empty uses the languages of the user profile. Tesseract codes such as `eng` or `eng+spa` are rejected with **EsgcAIOCR**, and so is a language whose OCR pack is not installed. |
| `int TimeoutMs { get; set; }` | `int` | Maximum time to decode the image and recognise the text, in milliseconds. 0 waits without limit. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnOCRText` | [TsgcAIOCRTextEvent](../types/TsgcAIOCRTextEvent.md) | Raised with the recognised text before it is returned, so it can be cleaned or corrected. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void GetAvailableLanguages(IList<string> aList)` | `void` | Fills the list with the BCP-47 tags of the OCR languages installed in Windows. |
| `bool IsAvailable()` | `bool` | Returns True when the Windows OCR engine can be created on this machine, which needs Windows 10 or later and at least one OCR language installed. Use it to check the machine before the first extraction. |
| `string RecognizeFile(string aFileName)` | `string` | Returns the text of the image, one line of text per recognised line. Raises **EsgcAIOCR** when the file does not exist, when it is not a supported image, when the language is not valid or not installed, or when the recognition does not end within TimeoutMs. |
| `string RecognizeStream(Stream aStream, string aExtension)` | `string` | Writes the stream to a temporary file with the given extension, recognises it and deletes the file. |

