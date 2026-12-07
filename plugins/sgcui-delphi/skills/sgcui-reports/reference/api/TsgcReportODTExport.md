# TsgcReportODTExport

unit: sgcReports_Export_ODT

Add `sgcReports_Export_ODT` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcReports_Export_ODT. **Edition:** Registered only (`SGC_REPORTS_ADVANCED`), see Editions.

Exports the prepared pages as an OpenDocument text document (.odt, ODF 1.2), the format of LibreOffice Writer, which Word opens too. Descends from `TsgcReportGridExport`, like TsgcReportDOCXExport, so the grid properties (ExcludePageBands, IncludeBandTypes, PageFrom, PageTo, ColumnTolerance) apply to the flow mode. The package is a ZIP with STORED entries (mimetype first, then the content, styles, metadata, pictures and manifest), written without any external zip library.

### Modes

| Mode | Description |
| --- | --- |
| omFixed (default) | Keeps the layout. Every prepared page is one anchor paragraph, and every object of the page is a frame or a shape anchored to that paragraph and positioned relative to the page at its Left and Top, so Word and LibreOffice show it where the report puts it. The first page and every page whose size changes start a master page with that size, zero margins and the landscape orientation when the page is wider than high. |
| omFlow | Writes the layout grid of the band instances as editable tables, on pages of the first page size with 36 point margins. The rows of the bands become tables with thin grid borders, and each table item is a table of its own, see Tables below. The document reflows, but it does not keep the page geometry. |

### What omFixed writes

| Object | In the document |
| --- | --- |
| Text | A text frame of the box with the padding, frame, back colour and vertical alignment of the object, holding one paragraph. The lines are kept as the report wrapped them, joined with line breaks. The paragraph has the alignment, the line height and the right to left direction of the object, the text the font family, size, bold, italic, underline, strikeout and colour. A rotated text keeps its rotation. The opacity of text is not written. |
| Rich text | One text frame with one paragraph per line, every run with its own style, back colour and hyperlink. |
| Lines and shapes | Lines, rectangles, rounded rectangles and ellipses as drawing shapes, with their stroke, fill and opacity. |
| Images | PNG and JPEG pictures are embedded with their own bytes, and a picture used twice is stored once. Stretch, KeepAspectRatio, the crop and the opacity of the picture are kept. GIF and BMP pictures are converted to PNG, and SVG pictures are rendered as PNG at their drawn size. |
| Barcodes and custom items | PNG pictures rendered at `RasterDPI`. |
| Check boxes | The Wingdings symbol of the DOCX export, centred in the box, with the back colour and frame of the item. |
| Watermarks | Written first on their page, behind the page content. |

Fonts are referenced by family name and are not embedded; an object without a font family uses Arial. A picture that cannot be embedded or rendered is skipped and a message is added to `Warnings`.

### Tables

A table item is written as a real table in both modes:

- **omFixed**: each part of a table on a page is a table inside a frame at the position of that part (Word shows a text box holding the table). The column widths and the exact row heights come from the layout, and the leading header rows of each part are marked as header rows.
- **omFlow**: every table item is a table of its own, between the tables of the other band rows. Its header rows lead the table and repeat on every page.
- Merged cells span columns and rows. The cell frame becomes the cell borders, the back colour the cell background, and a cell Hyperlink a link around the cell text.
- A right to left table is written right to left.
- A paragraph of 1 point separates two tables, so they never join.

### Hyperlinks and anchors

Item hyperlinks are links on text, rich text runs and table cells. Pictures and shapes with an external hyperlink are wrapped in a drawing link: LibreOffice follows it, Word does not import links on the pictures and shapes of an ODT document. A `#Name` link points to the bookmark of the anchor, on text only. Anchors become bookmarks in the first text paragraph at or below the anchor, else in the anchor paragraph of the page, with the names of the DOCX export (letters, digits and _, a repeated name gets _2, _3). The report outline (Bookmarks) is not written, as in the DOCX export. See Hyperlinks and anchors.

### Not supported

Embedded fonts, the opacity of text, PDF/UA tags, e-invoice attachments and form fields.

### Example

```pascal
oPages := sgcEngine.Prepare;
try
  oODT := TsgcReportODTExport.Create(nil);
  try
    oODT.Title := 'Orders';
    oODT.Author := 'eSeGeCe';
    oODT.FixedDateTime := EncodeDate(2026, 1, 2); // byte identical output
    oODT.Mode := omFixed; // every object at its place on the page
    oODT.SaveToFile(oPages, 'orders.odt');
    oODT.Mode := omFlow;  // editable tables that reflow
    oODT.SaveToFile(oPages, 'orders_flow.odt');
    if oODT.Warnings.Count > 0 then
      WriteLn(oODT.Warnings.Text);
  finally
    oODT.Free;
  end;
finally
  oPages.Free;
end;
```

```cpp
TsgcReportPreparedPages *oPages = sgcEngine->Prepare();
try
{
  TsgcReportODTExport *oODT = new TsgcReportODTExport(NULL);
  try
  {
    oODT->Title = "Orders";
    oODT->Author = "eSeGeCe";
    oODT->FixedDateTime = EncodeDate(2026, 1, 2); // byte identical output
    oODT->Mode = omFixed; // every object at its place on the page
    oODT->SaveToFile(oPages, "orders.odt");
    oODT->Mode = omFlow;  // editable tables that reflow
    oODT->SaveToFile(oPages, "orders_flow.odt");
  }
  __finally
  {
    delete oODT;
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
| `Warnings: TStrings (read-only)` | `TStrings` | `__property TStrings * Warnings /* read-only */;` | Public, read-only. Messages of the last export, for example pictures that cannot be embedded or custom items that cannot be rendered. |
| `Mode: TsgcReportODTMode` | [TsgcReportODTMode](../types/TsgcReportODTMode.md) | `__property TsgcReportODTMode Mode;` | omFixed or omFlow, see above. |
| `Title: string` | `string` | `__property UnicodeString Title;` | Metadata of the document. Author is the initial creator and the creator, Keywords gives one keyword per item separated by ; or a comma. Empty values are not written. |
| `Author: string` | `string` | `__property UnicodeString Author;` | Metadata of the document. Author is the initial creator and the creator, Keywords gives one keyword per item separated by ; or a comma. Empty values are not written. |
| `Subject: string` | `string` | `__property UnicodeString Subject;` | Metadata of the document. Author is the initial creator and the creator, Keywords gives one keyword per item separated by ; or a comma. Empty values are not written. |
| `Keywords: string` | `string` | `__property UnicodeString Keywords;` | Metadata of the document. Author is the initial creator and the creator, Keywords gives one keyword per item separated by ; or a comma. Empty values are not written. |
| `FixedDateTime: TDateTime` | `TDateTime` | `__property System::TDateTime FixedDateTime;` | The time stored in the ZIP entries and in the creation date and date of the metadata. 0 uses the current time. Set it for byte identical output. |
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
procedure SaveToStream(aPages: TsgcReportPreparedPages; aStream: TStream);
function BuildGrid(aPages: TsgcReportPreparedPages): TsgcReportGrid;
function ParseNumber(const aText: string; out aValue: Double): Boolean;
procedure SaveToFile(aPages: TsgcReportPreparedPages; const aFileName: string);
```

C++Builder

```cpp
void __fastcall SaveToStream(TsgcReportPreparedPages * aPages, TStream * aStream);
TsgcReportGrid * __fastcall BuildGrid(TsgcReportPreparedPages * aPages);
bool __fastcall ParseNumber(const UnicodeString aText, double &aValue);
void __fastcall SaveToFile(TsgcReportPreparedPages * aPages, const UnicodeString aFileName);
```

| Methods | Description |
| --- | --- |
| `SaveToStream` | Writes the document to a stream. An empty page list writes one empty A4 portrait page. |
| `SaveToFile` | Inherited from TsgcReportGridExport. Writes the document to a file. |

## Method details

### SaveToStream

Writes the document to a stream. An empty page list writes one empty A4 portrait page.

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

