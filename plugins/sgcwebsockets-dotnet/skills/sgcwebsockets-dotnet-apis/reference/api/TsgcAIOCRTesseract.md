# TsgcAIOCRTesseract

namespace: esegece.sgcWebSockets
assembly: esegece.sgcWebSockets
delphi unit: sgcAI

Add `using esegece.sgcWebSockets;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

Local OCR based on the Tesseract command line tool.

TsgcAIOCRTesseract recognises the text of an image with the Tesseract OCR command line tool. It is the local OCR used by TsgcAIDocumentExtractor when **OCRMode** is `domFallback` or `domAlways`, and it can also be used on its own.

### Requirements

- Tesseract must be installed on the machine, with the trained data of every language you use. The component runs the `tesseract` executable and reads its standard output; nothing is linked into your application.
- Images only: PNG, JPEG, TIFF, BMP and the other formats your Tesseract build reads. A PDF raises **EsgcAIOCR**; convert its pages to images first.
- Windows, Linux and macOS. Android and iOS are not supported. On macOS the Delphi and C++Builder component does not apply **TimeoutMs**, the call waits until Tesseract ends. The .NET component applies it on every OS.

### Example

```csharp
var ocr = new TsgcAIOCRTesseract();
ocr.Language = "eng+spa";
if (!ocr.IsAvailable())
    throw new Exception("Tesseract is not installed");
Console.WriteLine(ocr.RecognizeFile("receipt.png"));

extractor.OCR = ocr;
extractor.OCRMode = TsgcAIDocumentOCRMode.domFallback;
```

TsgcAIOCRTesseract is available in Delphi, C++Builder and .NET. In .NET the methods are `RecognizeFile(string aFileName)`, `RecognizeStream(Stream aStream, string aExtension)` and `IsAvailable()`, and the `OnOCRText` event passes the text as `ref string aText`.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string ExecutablePath { get; set; }` | `string` | Path of the Tesseract executable. The default finds it through the PATH. |
| `string ExtraArguments { get; set; }` | `string` | Extra command line arguments appended as they are, for example `--oem 1`. |
| `string Language { get; set; }` | `string` | Tesseract language codes, joined with + for several languages (for example `eng+spa`). Passed as `-l`. |
| `int PageSegMode { get; set; }` | `int` | Tesseract page segmentation mode, passed as `--psm`. 3 is fully automatic, 6 treats the image as one block of text. |
| `int TimeoutMs { get; set; }` | `int` | Maximum time for one recognition, in milliseconds. 0 waits without limit. Not applied on macOS in Delphi and C++Builder; .NET applies it on every OS. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnOCRText` | [TsgcAIOCRTextEvent](../types/TsgcAIOCRTextEvent.md) | Raised with the recognised text before it is returned, so it can be cleaned or corrected. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `bool IsAvailable()` | `bool` | Runs `tesseract --version` and returns True when it succeeds. Use it to check the installation before the first extraction. |
| `string RecognizeFile(string aFileName)` | `string` | Returns the text of the image. Raises **EsgcAIOCR** when the file does not exist, when it is a PDF, or when Tesseract ends with an error or does not end within TimeoutMs. |
| `string RecognizeStream(Stream aStream, string aExtension)` | `string` | Writes the stream to a temporary file with the given extension, recognises it and deletes the file. |

