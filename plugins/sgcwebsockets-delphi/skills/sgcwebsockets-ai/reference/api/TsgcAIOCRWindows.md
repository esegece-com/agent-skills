# TsgcAIOCRWindows

unit: sgcAI
Edition: Enterprise

Add `sgcAI` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

Local OCR based on the OCR engine built into Windows.

TsgcAIOCRWindows recognises the text of an image with the OCR engine included in Windows 10 and later (Windows.Media.Ocr). Nothing has to be installed or deployed with your application: the component uses the OCR language packs already installed in Windows. It can be linked to TsgcAIDocumentExtractor as the local OCR used when **OCRMode** is `domFallback` or `domAlways`, in place of TsgcAIOCRTesseract, and it can also be used on its own.

### Requirements

- Windows 10 or later. On older Windows versions **IsAvailable** returns False and **RecognizeFile** raises **EsgcAIOCR**. On other operating systems the component raises **EsgcAIOCR**.
- The OCR language pack of every language you use. Windows installs it with the language (Settings, Time and language, Language and region), or it can be added on its own, for example with `Add-WindowsCapability -Online -Name "Language.OCR~~~en-US~0.0.1.0"` from an elevated PowerShell. **GetAvailableLanguages** lists the languages installed.
- Images only: PNG, JPEG, BMP, GIF and TIFF. A PDF or any other file type raises **EsgcAIOCR**; convert the PDF pages to images first.

**Properties**

| **Property** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| Language | string |  | BCP-47 language tag, for example `en-US` or `es-ES`. Empty uses the languages of the user profile. Tesseract codes such as `eng` or `eng+spa` are rejected with **EsgcAIOCR**, and so is a language whose OCR pack is not installed. |
| TimeoutMs | Integer | 60000 | Maximum time to decode the image and recognise the text, in milliseconds. 0 waits without limit. |

**Methods**

| **Method** | **Description** |
| --- | --- |
| `function RecognizeFile(const aFileName: string): string;` | Returns the text of the image, one line of text per recognised line. Raises **EsgcAIOCR** when the file does not exist, when it is not a supported image, when the language is not valid or not installed, or when the recognition does not end within TimeoutMs. |
| `function RecognizeStream(const aStream: TStream; const aExtension: string): string;` | Writes the stream to a temporary file with the given extension, recognises it and deletes the file. |
| `function IsAvailable: Boolean;` | Returns True when the Windows OCR engine can be created on this machine, which needs Windows 10 or later and at least one OCR language installed. Use it to check the machine before the first extraction. |
| `procedure GetAvailableLanguages(const aList: TStrings);` | Fills the list with the BCP-47 tags of the OCR languages installed in Windows. |

**Events**

| **Event** | **Description** |
| --- | --- |
| `OnOCRText(Sender: TObject; const aFileName: string; var aText: string)` | Raised with the recognised text before it is returned, so it can be cleaned or corrected. |

### Example

```pascal
oOCR := TsgcAIOCRWindows.Create(nil);
oOCR.Language := 'en-US';
if not oOCR.IsAvailable then
  raise Exception.Create('Windows OCR is not available');
oLanguages := TStringList.Create;
Try
  oOCR.GetAvailableLanguages(oLanguages);
  ShowMessage(oLanguages.Text);
Finally
  oLanguages.Free;
End;
ShowMessage(oOCR.RecognizeFile('receipt.png'));

oExtractor.OCR := oOCR;
oExtractor.OCRMode := domFallback;
```

```cpp
TsgcAIOCRWindows *oOCR = new TsgcAIOCRWindows(NULL);
oOCR->Language = "en-US";
if (!oOCR->IsAvailable())
  throw Exception("Windows OCR is not available");
TStringList *oLanguages = new TStringList();
try
{
  oOCR->GetAvailableLanguages(oLanguages);
  ShowMessage(oLanguages->Text);
}
__finally
{
  delete oLanguages;
}
ShowMessage(oOCR->RecognizeFile("receipt.png"));

oExtractor->OCR = oOCR;
oExtractor->OCRMode = domFallback;
```

TsgcAIOCRWindows is available in Delphi, C++Builder and .NET. In .NET the methods are `RecognizeFile(string aFileName)`, `RecognizeStream(Stream aStream, string aExtension)`, `IsAvailable()` and `GetAvailableLanguages(IList<string> aList)`, and the `OnOCRText` event passes the text as `ref string aText`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |
| `TimeoutMs: Integer` | `Integer` | `__property int TimeoutMs;` |
| `Language: string` | `string` | `__property UnicodeString Language;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnOCRText: TsgcAIOCRTextEvent` | [TsgcAIOCRTextEvent](../types/TsgcAIOCRTextEvent.md) | `__property TsgcAIOCRTextEvent OnOCRText;` |

## Methods

Delphi

```pascal
function RecognizeFile(const aFileName: string): string;
function IsAvailable: Boolean;
procedure GetAvailableLanguages(const aList: TStrings);
function RecognizeStream(const aStream: TStream; const aExtension: string): string;
```

C++Builder

```cpp
UnicodeString __fastcall RecognizeFile(const UnicodeString aFileName);
bool __fastcall IsAvailable();
void __fastcall GetAvailableLanguages(TStrings * const aList);
UnicodeString __fastcall RecognizeStream(TStream * const aStream, const UnicodeString aExtension);
```

