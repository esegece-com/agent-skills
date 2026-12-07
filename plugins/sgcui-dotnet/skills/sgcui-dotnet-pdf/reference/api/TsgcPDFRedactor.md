# TsgcPDFRedactor

namespace: esegece.sgcPDF
assembly: esegece.sgcPDF
host: none (model, shared by every host)
delphi: TsgcPDFRedactor (unit sgcPDF_Redaction)

Add `using esegece.sgcPDF;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**TsgcPDFRedactor** (unit sgcPDF_Redaction) performs true redaction: the text, image pixels, vector graphics and annotations inside the marked areas are removed from the file, not only covered by a black box. The redacted content cannot be selected, copied, extracted or recovered from the output.

```csharp
static void RedactFile(string AInput, string AOutput)
{
  using (TsgcPDFRedactor oRedactor = new TsgcPDFRedactor())
  {
    // every occurrence of a text, on all pages
    oRedactor.AddText("John Smith");
    // an area of page 0: left, bottom, right, top in points
    oRedactor.AddArea(0, 45, 735, 300, 752);
    oRedactor.AddArea(0, 50, 500, 250, 650);
    TsgcPDFRedactionOptions vOptions = oRedactor.Options;
    vOptions.OverlayText = "REDACTED";
    vOptions.FillColorR = 0;
    vOptions.FillColorG = 0;
    vOptions.FillColorB = 0;
    vOptions.RemoveMetadata = true;
    oRedactor.Options = vOptions;
    oRedactor.Apply(AInput, AOutput);
    Console.WriteLine("Text matches: " + oRedactor.TextMatches);
    Console.WriteLine("Removed glyphs: " + oRedactor.RemovedGlyphs);
    Console.WriteLine("Removed paths: " + oRedactor.RemovedPaths);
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

```csharp
static void RedactEncrypted(string AFileName, string APassword, string AOutput)
{
  using (TsgcPDFDocument oPDF = new TsgcPDFDocument())
  using (TsgcPDFRedactor oRedactor = new TsgcPDFRedactor())
  {
    oPDF.SetPassword(APassword);
    oPDF.LoadFromFile(AFileName);
    oRedactor.AddText("Salary", false, true);
    oRedactor.Apply(oPDF);
    // full save: written encrypted again with the same settings
    oPDF.SaveToFile(AOutput);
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

| Property | Type | Description |
| --- | --- | --- |
| `int AreaCount { get; }` | `int` | |
| `TsgcPDFRedactionOptions Options { get; set; }` | [TsgcPDFRedactionOptions](../types/TsgcPDFRedactionOptions.md) | |
| `int RedactedImages { get; }` | `int` | |
| `int RemovedAnnotations { get; }` | `int` | |
| `int RemovedGlyphs { get; }` | `int` | |
| `int RemovedImages { get; }` | `int` | |
| `int RemovedPaths { get; }` | `int` | |
| `int TextMatches { get; }` | `int` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddArea(int APageIndex, TsgcPDFRect ARect)` | `void` | A rectangle in points, in the default user space of the page (origin at the bottom left, before the page /Rotate). |
| `void AddArea(int APageIndex, double ALeft, double ABottom, double ARight, double ATop)` | `void` | A rectangle in points, in the default user space of the page (origin at the bottom left, before the page /Rotate). |
| `void AddQuad(int APageIndex, TsgcPDFRedactionQuad AQuad)` | `void` | Any convex quadrilateral, for rotated text. sgcPDFRedactionQuadFromRect converts a rectangle. |
| `void AddText(string AText, bool ACaseSensitive, bool AWholeWord, int APageIndex)` | `void` | Every occurrence of AText on a page, or on all pages when APageIndex is -1. Matches are searched within a text line, and runs of white space match any white space. |
| `void Apply(TsgcPDFDocument ADocument)` | `void` | Redacts a loaded document: it is saved, redacted and reloaded from the redacted bytes. |
| `void Apply(string AInputFile, string AOutputFile)` | `void` | Redacts a loaded document: it is saved, redacted and reloaded from the redacted bytes. |
| `byte[] ApplyToBytes(byte[] AData)` | `byte[]` | Redacts a stream or a byte array. |
| `void ApplyToStream(Stream AInput, Stream AOutput)` | `void` | Redacts a stream or a byte array. |
| `void Clear()` | `void` | Removes every mark. |
| `TsgcStringList GetLog()` | [TsgcStringList](../types/TsgcStringList.md) | |

