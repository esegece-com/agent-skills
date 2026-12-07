# TsgcReportRTFExport

unit: sgcReports_Export_RTF

Add `sgcReports_Export_RTF` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcReports_Export_RTF. **Edition:** Registered only (`SGC_REPORTS_ADVANCED`), see Editions.

Exports the prepared pages as a Rich Text Format document (.rtf, RTF 1.9), which Word, WordPad, LibreOffice and most older word processors open. Descends from `TsgcReportGridExport`, like TsgcReportDOCXExport, so the grid properties (ExcludePageBands, IncludeBandTypes, PageFrom, PageTo, ColumnTolerance) apply to the flow mode. The document is pure ASCII: every character above 127 is written as a Unicode escape, so Arabic, Asian text and emoji survive any code page.

### Modes

| Mode | Description |
| --- | --- |
| rmFixed (default) | Keeps the layout. Text is written as frame paragraphs positioned relative to the page with the exact height of the box, lines and shapes as drawing shapes, and pictures inside positioned frames. A new section with zero margins starts when the page size changes, and a page break separates the pages of the same size. |
| rmFlow | Writes the layout grid of the band instances as Word tables, on pages of the first page size with 36 point margins. The rows of the bands get thin grid borders, and each table item is a table of its own, see Tables below. The document reflows, but it does not keep the page geometry. |

### What rmFixed writes

| Object | In the document |
| --- | --- |
| Text | A frame paragraph at the box with the alignment, exact line spacing and right to left direction of the object. The lines are kept as the report wrapped them, joined with line breaks, with the font family, size, bold, italic, underline, strikeout and colour; the back colour of a run is its shading. The back colour and the frame of the box are shapes behind the text, so the whole box keeps its look. A rotated text is written horizontally and a warning is added. |
| Rich text | One paragraph per line, every run with its own style, back colour and hyperlink. |
| Lines and shapes | Lines, rectangles, rounded rectangles and ellipses as drawing shapes behind the text, with their fill, line colour, line width and opacity. |
| Images | PNG and JPEG pictures are embedded with their own bytes, with their size and crop. GIF and BMP pictures are converted to PNG, and SVG pictures are rendered as PNG at their drawn size. The opacity of a picture is not written, because RTF has no picture transparency. |
| Barcodes and custom items | PNG pictures rendered at `RasterDPI`. A custom item whose renderer gives a PNG uses that picture. |
| Check boxes | The Wingdings symbol of the DOCX export, centred in the box. |
| Watermarks | A text watermark is a text box shape that keeps its rotation; its colour is blended with white by its opacity. An image watermark is a picture shape. Both go behind the text as in the DOCX export. |

Fonts are referenced by family name and are not embedded; an object without a font family uses Arial. A picture that cannot be embedded or rendered is skipped and a message is added to `Warnings`.

### Tables

A table item is written as a real table in both modes:

- **rmFixed**: the rows of each part of a table on a page are positioned relative to the page at the top left corner of that part, with exact row heights. The leading header rows of each part are marked as header rows.
- **rmFlow**: every table item is a table of its own, between the tables of the other band rows. Its header rows lead the table and are marked as header rows, so Word repeats them on every page.
- A cell that spans columns is one wide cell, the form Word writes itself; a cell that spans rows is a vertical merge. The cell frame becomes the cell borders, the back colour the cell shading, the padding the cell margins and VAlign the vertical alignment.
- A right to left table is marked as a right to left table.
- A paragraph of 1 point follows every table, so two tables never join.

### Hyperlinks and anchors

Item hyperlinks are HYPERLINK fields around the text of text items, rich text runs, table cells and pictures. Shapes have no links in RTF. A `#Name` link points to the bookmark of the anchor. Anchors become bookmarks, placed as in the DOCX export. Bookmark names keep only letters, digits and _, start with a letter and have at most 40 characters; a repeated name gets _2, _3, and the links are renamed the same way. See Hyperlinks and anchors.

### Not supported

Embedded fonts, the opacity of pictures, links on shapes, rotated text other than watermarks (written horizontally), PDF/UA tags, e-invoice attachments and form fields.

### Example

```pascal
oPages := sgcEngine.Prepare;
try
  oRTF := TsgcReportRTFExport.Create(nil);
  try
    oRTF.Title := 'Orders';
    oRTF.Author := 'eSeGeCe';
    oRTF.Mode := rmFixed; // frames, shapes and pictures at their place
    oRTF.SaveToFile(oPages, 'orders.rtf');
    oRTF.Mode := rmFlow;  // the layout grid as tables
    vRTF := oRTF.GetRTF(oPages); // the document as a string
    WriteLn(Length(vRTF), ' characters, ', oRTF.Warnings.Count, ' warnings');
  finally
    oRTF.Free;
  end;
finally
  oPages.Free;
end;
```

```cpp
TsgcReportPreparedPages *oPages = sgcEngine->Prepare();
try
{
  TsgcReportRTFExport *oRTF = new TsgcReportRTFExport(NULL);
  try
  {
    oRTF->Title = "Orders";
    oRTF->Author = "eSeGeCe";
    oRTF->Mode = rmFixed; // frames, shapes and pictures at their place
    oRTF->SaveToFile(oPages, "orders.rtf");
    oRTF->Mode = rmFlow;  // the layout grid as tables
    String vRTF = oRTF->GetRTF(oPages); // the document as a string
  }
  __finally
  {
    delete oRTF;
  }
}
__finally
{
  delete oPages;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Warnings: TStrings (read-only)` | `TStrings` | `__property TStrings * Warnings /* read-only */;` | Public, read-only. Messages of the last export, for example `object "Title": rotated text is written horizontally` or pictures that cannot be embedded. |
| `Mode: TsgcReportRTFMode` | [TsgcReportRTFMode](../types/TsgcReportRTFMode.md) | `__property TsgcReportRTFMode Mode;` | rmFixed or rmFlow, see above. |
| `Title: string` | `string` | `__property UnicodeString Title;` | Document information. Empty values are not written. |
| `Author: string` | `string` | `__property UnicodeString Author;` | Document information. Empty values are not written. |
| `Subject: string` | `string` | `__property UnicodeString Subject;` | Document information. Empty values are not written. |
| `Keywords: string` | `string` | `__property UnicodeString Keywords;` | Document information. Empty values are not written. |
| `FixedDateTime: TDateTime` | `TDateTime` | `__property System::TDateTime FixedDateTime;` | The creation and revision time of the document information. 0 uses the current time. Set it for byte identical output. |
| `RasterDPI: Integer` | `Integer` | `__property int RasterDPI;` | Pixels per inch of the pictures of barcodes, custom items, SVG pictures and converted GIF and BMP pictures, kept between 36 and 1200. |
| `DecimalSeparator: Char` | `Char` | `__property wchar_t DecimalSeparator;` |  |
| `ThousandSeparator: Char` | `Char` | `__property wchar_t ThousandSeparator;` |  |
| `ExcludePageBands: Boolean` | `Boolean` | `__property bool ExcludePageBands;` |  |
| `IncludeBandTypes: TsgcReportBandTypes` | `TsgcReportBandTypes` | `__property TsgcReportBandTypes IncludeBandTypes;` |  |
| `PageFrom: Integer` | `Integer` | `__property int PageFrom;` |  |
| `PageTo: Integer` | `Integer` | `__property int PageTo;` |  |
| `DetectNumbers: Boolean` | `Boolean` | `__property bool DetectNumbers;` |  |
| `ColumnTolerance: Double` | `Double` | `__property double ColumnTolerance;` |  |

## Methods

Delphi

```pascal
function GetRTF(aPages: TsgcReportPreparedPages): string;
procedure SaveToStream(aPages: TsgcReportPreparedPages; aStream: TStream);
function BuildGrid(aPages: TsgcReportPreparedPages): TsgcReportGrid;
function ParseNumber(const aText: string; out aValue: Double): Boolean;
procedure SaveToFile(aPages: TsgcReportPreparedPages; const aFileName: string);
```

C++Builder

```cpp
UnicodeString __fastcall GetRTF(TsgcReportPreparedPages * aPages);
void __fastcall SaveToStream(TsgcReportPreparedPages * aPages, TStream * aStream);
TsgcReportGrid * __fastcall BuildGrid(TsgcReportPreparedPages * aPages);
bool __fastcall ParseNumber(const UnicodeString aText, double &aValue);
void __fastcall SaveToFile(TsgcReportPreparedPages * aPages, const UnicodeString aFileName);
```

| Methods | Description |
| --- | --- |
| `GetRTF` | Returns the document as a string and clears Warnings first. |
| `SaveToStream` | Writes the document to a stream, one byte per character. |
| `SaveToFile` | Inherited from TsgcReportGridExport. Writes the document to a file. |

## Method details

### GetRTF

Returns the document as a string and clears Warnings first.

```pascal
function GetRTF(aPages: TsgcReportPreparedPages): string;
```

```cpp
UnicodeString __fastcall GetRTF(TsgcReportPreparedPages * aPages);
```

### SaveToStream

Writes the document to a stream, one byte per character.

```pascal
procedure SaveToStream(aPages: TsgcReportPreparedPages; aStream: TStream);
```

```cpp
void __fastcall SaveToStream(TsgcReportPreparedPages * aPages, TStream * aStream);
```

### SaveToFile

Inherited from TsgcReportGridExport. Writes the document to a file.

```pascal
procedure SaveToFile(aPages: TsgcReportPreparedPages; const aFileName: string);
```

```cpp
void __fastcall SaveToFile(TsgcReportPreparedPages * aPages, const UnicodeString aFileName);
```

