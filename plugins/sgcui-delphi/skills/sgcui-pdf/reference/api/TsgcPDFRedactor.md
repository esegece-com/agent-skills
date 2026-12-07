# TsgcPDFRedactor

unit: sgcPDF_Redaction

Add `sgcPDF_Redaction` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**TsgcPDFRedactor** (unit sgcPDF_Redaction) performs true redaction: the text, image pixels, vector graphics and annotations inside the marked areas are removed from the file, not only covered by a black box. The redacted content cannot be selected, copied, extracted or recovered from the output.

```pascal
procedure RedactFile(const AInput, AOutput: string);
var
  oRedactor: TsgcPDFRedactor;
  vOptions: TsgcPDFRedactionOptions;
begin
  oRedactor := TsgcPDFRedactor.Create;
  try
    // every occurrence of a text, on all pages
    oRedactor.AddText('John Smith');
    // an area of page 0: left, bottom, right, top in points
    oRedactor.AddArea(0, 45, 735, 300, 752);
    oRedactor.AddArea(0, 50, 500, 250, 650);
    vOptions := oRedactor.Options;
    vOptions.OverlayText := 'REDACTED';
    vOptions.FillColorR := 0;
    vOptions.FillColorG := 0;
    vOptions.FillColorB := 0;
    vOptions.RemoveMetadata := True;
    oRedactor.Options := vOptions;
    oRedactor.Apply(AInput, AOutput);
    WriteLn('Text matches: ', oRedactor.TextMatches);
    WriteLn('Removed glyphs: ', oRedactor.RemovedGlyphs);
    WriteLn('Removed paths: ', oRedactor.RemovedPaths);
  finally
    oRedactor.Free;
  end;
end;
```

```cpp
void RedactFile(const String AInput, const String AOutput)
{
  TsgcPDFRedactor *oRedactor = new TsgcPDFRedactor();
  try
  {
    // every occurrence of a text, on all pages
    oRedactor->AddText("John Smith");
    // an area of page 0: left, bottom, right, top in points
    oRedactor->AddArea(0, 45, 735, 300, 752);
    oRedactor->AddArea(0, 50, 500, 250, 650);
    TsgcPDFRedactionOptions vOptions = oRedactor->Options;
    vOptions.OverlayText = "REDACTED";
    vOptions.FillColorR = 0;
    vOptions.FillColorG = 0;
    vOptions.FillColorB = 0;
    vOptions.RemoveMetadata = true;
    oRedactor->Options = vOptions;
    oRedactor->Apply(AInput, AOutput);
    std::wcout << L"Text matches: " << oRedactor->TextMatches << std::endl;
    std::wcout << L"Removed glyphs: " << oRedactor->RemovedGlyphs << std::endl;
    std::wcout << L"Removed paths: " << oRedactor->RemovedPaths << std::endl;
  }
  __finally
  {
    delete oRedactor;
  }
}
```

### Marking

| Method | Description |
| --- | --- |
| AddArea(APageIndex; ARect: TsgcPDFRect) | A rectangle in points, in the default user space of the page (origin at the bottom left, before the page /Rotate). |
| AddArea(APageIndex; ALeft, ABottom, ARight, ATop) | Same with coordinates. |
| AddQuad(APageIndex; AQuad: TsgcPDFRedactionQuad) | Any convex quadrilateral, for rotated text. sgcPDFRedactionQuadFromRect converts a rectangle. |
| AddText(AText; ACaseSensitive; AWholeWord; APageIndex) | Every occurrence of AText on a page, or on all pages when APageIndex is -1. Matches are searched within a text line, and runs of white space match any white space. |
| Clear | Removes every mark. |

### Applying

| Method | Description |
| --- | --- |
| Apply(ADocument: TsgcPDFDocument) | Redacts a loaded document: it is saved, redacted and reloaded from the redacted bytes. |
| Apply(AInputFile, AOutputFile) | Redacts a file. |
| ApplyToStream(AInput, AOutput), ApplyToBytes(AData) | Redacts a stream or a byte array. |

The output is always a complete new file (a full save): the original bytes, which an incremental update would keep, are never written. After Apply the statistics TextMatches, RemovedGlyphs, RedactedImages, RemovedImages, RemovedPaths and RemovedAnnotations are available, and `GetLog` returns a log of the operation.

### Options

| Field of TsgcPDFRedactionOptions | Description |
| --- | --- |
| FillColorR, FillColorG, FillColorB | Colour (0 to 1) of the rectangles painted over the areas. Default black. |
| OverlayText, OverlayFontSize | Text drawn centred in every area (Helvetica), 0 fits the area. |
| RemoveAnnotationsInArea | Removes annotations whose rectangle intersects an area, including links and form field widgets with their fields. Default True. |
| RemoveMetadata | Removes the /Info dictionary and the XMP metadata. |
| RemoveAttachments | Removes embedded files and file attachment annotations. |
| RemoveJavaScript | Removes JavaScript, /OpenAction, additional actions and the JavaScript, Launch, SubmitForm and ImportData actions. |

### Encrypted Documents

Open the document with its password and call `Apply(ADocument)`. The content is redacted decrypted and the document keeps its encryption settings, so the next SaveToFile or SaveToStream writes it encrypted again. SaveIncremental raises after a redaction. The file, stream and bytes overloads reject encrypted input, since they take no password.

```pascal
procedure RedactEncrypted(const AFileName, APassword, AOutput: string);
var
  oPDF: TsgcPDFDocument;
  oRedactor: TsgcPDFRedactor;
begin
  oPDF := TsgcPDFDocument.Create;
  oRedactor := TsgcPDFRedactor.Create;
  try
    oPDF.SetPassword(AnsiString(APassword));
    oPDF.LoadFromFile(AFileName);
    oRedactor.AddText('Salary', False, True);
    oRedactor.Apply(oPDF);
    // full save: written encrypted again with the same settings
    oPDF.SaveToFile(AOutput);
  finally
    oRedactor.Free;
    oPDF.Free;
  end;
end;
```

```cpp
void RedactEncrypted(const String AFileName, const String APassword, const String AOutput)
{
  TsgcPDFDocument *oPDF = new TsgcPDFDocument();
  TsgcPDFRedactor *oRedactor = new TsgcPDFRedactor();
  try
  {
    oPDF->SetPassword(AnsiString(APassword));
    oPDF->LoadFromFile(AFileName);
    oRedactor->AddText("Salary", false, true);
    oRedactor->Apply(oPDF);
    // full save: written encrypted again with the same settings
    oPDF->SaveToFile(AOutput);
  }
  __finally
  {
    delete oRedactor;
    delete oPDF;
  }
}
```

### How Content Is Removed

- **Text**: every glyph whose box intersects an area is removed from the content stream; the remaining glyphs keep their positions.
- **Images**: images that sgcPDF can decode, with 1 to 8 bits per component, are rewritten with the redacted pixels painted in the fill colour (RedactedImages). Images that cannot be decoded, for example with an unsupported filter, too large or with 16 bits per component, are removed completely (RemovedImages).
- **Vector graphics**: a subpath that lies completely inside an area is removed (RemovedPaths). Subpaths that only cross an area stay, under the fill rectangle. Clipping paths are not changed.
- **Form XObjects** are redacted recursively. A form XObject nested too deeply or with an unsupported filter is removed as a whole.
- A page whose content stream uses an unsupported filter raises EsgcPDFRedactionError instead of being left unredacted.

In the sample, pypdf finds no trace of the redacted words in the output, neither in the extracted text nor in any content stream, and the file has a single revision.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `AreaCount: Integer (read-only)` | `Integer` | `__property int AreaCount /* read-only */;` |
| `Options: TsgcPDFRedactionOptions` | [TsgcPDFRedactionOptions](../types/TsgcPDFRedactionOptions.md) | `__property TsgcPDFRedactionOptions Options;` |
| `RemovedGlyphs: Integer (read-only)` | `Integer` | `__property int RemovedGlyphs /* read-only */;` |
| `RedactedImages: Integer (read-only)` | `Integer` | `__property int RedactedImages /* read-only */;` |
| `RemovedImages: Integer (read-only)` | `Integer` | `__property int RemovedImages /* read-only */;` |
| `RemovedPaths: Integer (read-only)` | `Integer` | `__property int RemovedPaths /* read-only */;` |
| `RemovedAnnotations: Integer (read-only)` | `Integer` | `__property int RemovedAnnotations /* read-only */;` |
| `TextMatches: Integer (read-only)` | `Integer` | `__property int TextMatches /* read-only */;` |

## Methods

Delphi

```pascal
procedure AddArea(APageIndex: Integer; const ARect: TsgcPDFRect);
procedure AddArea(APageIndex: Integer; ALeft, ABottom, ARight, ATop: Double);
procedure AddQuad(APageIndex: Integer; const AQuad: TsgcPDFRedactionQuad);
procedure AddText(const AText: TsgcPDFWideString; ACaseSensitive: Boolean = False; AWholeWord: Boolean = False; APageIndex: Integer = -1);
procedure Clear;
procedure Apply(ADocument: TsgcPDFDocument);
procedure Apply(const AInputFile, AOutputFile: string);
procedure ApplyToStream(AInput, AOutput: TStream);
function ApplyToBytes(const AData: TBytes): TBytes;
function GetLog: TStringList;
```

C++Builder

```cpp
void __fastcall AddArea(int APageIndex, const TsgcPDFRect &ARect);
void __fastcall AddArea(int APageIndex, double ALeft, double ABottom, double ARight, double ATop);
void __fastcall AddQuad(int APageIndex, const TsgcPDFRedactionQuad &AQuad);
void __fastcall AddText(const TsgcPDFWideString AText, bool ACaseSensitive = False, bool AWholeWord = False, int APageIndex = -1);
void __fastcall Clear();
void __fastcall Apply(TsgcPDFDocument * ADocument);
void __fastcall Apply(const UnicodeString AInputFile, const UnicodeString AOutputFile);
void __fastcall ApplyToStream(TStream * AInput, TStream * AOutput);
System::DynamicArray<System::Byte> __fastcall ApplyToBytes(const System::DynamicArray<System::Byte> AData);
TStringList * __fastcall GetLog();
```

| Methods | Description |
| --- | --- |
| `AddArea` | A rectangle in points, in the default user space of the page (origin at the bottom left, before the page /Rotate). |
| `AddQuad` | Any convex quadrilateral, for rotated text. sgcPDFRedactionQuadFromRect converts a rectangle. |
| `AddText` | Every occurrence of AText on a page, or on all pages when APageIndex is -1. Matches are searched within a text line, and runs of white space match any white space. |
| `Clear` | Removes every mark. |
| `Apply` | Redacts a loaded document: it is saved, redacted and reloaded from the redacted bytes. |
| `ApplyToStream` | Redacts a stream or a byte array. |
| `ApplyToBytes` | Redacts a stream or a byte array. |

## Method details

### AddArea

A rectangle in points, in the default user space of the page (origin at the bottom left, before the page /Rotate).

```pascal
procedure AddArea(APageIndex: Integer; const ARect: TsgcPDFRect);
procedure AddArea(APageIndex: Integer; ALeft, ABottom, ARight, ATop: Double);
```

```cpp
void __fastcall AddArea(int APageIndex, const TsgcPDFRect &ARect);
void __fastcall AddArea(int APageIndex, double ALeft, double ABottom, double ARight, double ATop);
```

### AddQuad

Any convex quadrilateral, for rotated text. sgcPDFRedactionQuadFromRect converts a rectangle.

```pascal
procedure AddQuad(APageIndex: Integer; const AQuad: TsgcPDFRedactionQuad);
```

```cpp
void __fastcall AddQuad(int APageIndex, const TsgcPDFRedactionQuad &AQuad);
```

### AddText

Every occurrence of AText on a page, or on all pages when APageIndex is -1. Matches are searched within a text line, and runs of white space match any white space.

```pascal
procedure AddText(const AText: TsgcPDFWideString; ACaseSensitive: Boolean = False; AWholeWord: Boolean = False; APageIndex: Integer = -1);
```

```cpp
void __fastcall AddText(const TsgcPDFWideString AText, bool ACaseSensitive = False, bool AWholeWord = False, int APageIndex = -1);
```

### Clear

Removes every mark.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

### Apply

Redacts a loaded document: it is saved, redacted and reloaded from the redacted bytes.

```pascal
procedure Apply(ADocument: TsgcPDFDocument);
procedure Apply(const AInputFile, AOutputFile: string);
```

```cpp
void __fastcall Apply(TsgcPDFDocument * ADocument);
void __fastcall Apply(const UnicodeString AInputFile, const UnicodeString AOutputFile);
```

### ApplyToStream

Redacts a stream or a byte array.

```pascal
procedure ApplyToStream(AInput, AOutput: TStream);
```

```cpp
void __fastcall ApplyToStream(TStream * AInput, TStream * AOutput);
```

### ApplyToBytes

Redacts a stream or a byte array.

```pascal
function ApplyToBytes(const AData: TBytes): TBytes;
```

```cpp
System::DynamicArray<System::Byte> __fastcall ApplyToBytes(const System::DynamicArray<System::Byte> AData);
```

