# TsgcReportRTFExport

namespace: esegece.sgcReports
assembly: esegece.sgcReports
host: none (model, shared by every host)
delphi: TsgcReportRTFExport (unit sgcReports_Export_RTF)

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

```csharp
TsgcReportPreparedPages oPages = sgcEngine.Prepare();
using (var oRTF = new TsgcReportRTFExport())
{
  oRTF.Title = "Orders";
  oRTF.Author = "eSeGeCe";
  oRTF.Mode = TsgcReportRTFMode.rmFixed; // frames, shapes and pictures at their place
  oRTF.SaveToFile(oPages, "orders.rtf");
  oRTF.Mode = TsgcReportRTFMode.rmFlow;  // the layout grid as tables
  string vRTF = oRTF.GetRTF(oPages); // the document as a string
  Console.WriteLine(vRTF.Length + " characters, " + oRTF.Warnings.Count + " warnings");
}
```

In .NET the class is TsgcReportRTFExport (namespace esegece.sgcReports) with the enumeration TsgcReportRTFMode. FixedDateTime is a `DateTime`, where `default(DateTime)` uses the current time, and Warnings is a TsgcStringList. The class is compiled with `SGC_REPORTS_ADVANCED`, so a build with `-p:SgcCommunity=true` leaves it out.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `string Author { get; set; }` | `string` | Document information. Empty values are not written. |
| `double ColumnTolerance { get; set; }` | `double` | |
| `char DecimalSeparator { get; set; }` | `char` | |
| `bool DetectNumbers { get; set; }` | `bool` | |
| `bool ExcludePageBands { get; set; }` | `bool` | |
| `DateTime FixedDateTime { get; set; }` | `DateTime` | The creation and revision time of the document information. 0 uses the current time. Set it for byte identical output. |
| `HashSet<TsgcReportBandType> IncludeBandTypes { get; set; }` | `HashSet<TsgcReportBandType>` | |
| `string Keywords { get; set; }` | `string` | Document information. Empty values are not written. |
| `TsgcReportRTFMode Mode { get; set; }` | [TsgcReportRTFMode](../types/TsgcReportRTFMode.md) | rmFixed or rmFlow, see above. |
| `Component Owner { get; }` | `Component` | |
| `int PageFrom { get; set; }` | `int` | |
| `int PageTo { get; set; }` | `int` | |
| `int RasterDPI { get; set; }` | `int` | Pixels per inch of the pictures of barcodes, custom items, SVG pictures and converted GIF and BMP pictures, kept between 36 and 1200. |
| `string Subject { get; set; }` | `string` | Document information. Empty values are not written. |
| `char ThousandSeparator { get; set; }` | `char` | |
| `string Title { get; set; }` | `string` | Document information. Empty values are not written. |
| `TsgcStringList Warnings { get; }` | [TsgcStringList](../types/TsgcStringList.md) | Public, read-only. Messages of the last export, for example `object "Title": rotated text is written horizontally` or pictures that cannot be embedded. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcReportGrid BuildGrid(TsgcReportPreparedPages aPages)` | [TsgcReportGrid](../types/TsgcReportGrid.md) | |
| `string GetRTF(TsgcReportPreparedPages aPages)` | `string` | Returns the document as a string and clears Warnings first. |
| `bool ParseNumber(string aText, out double aValue)` | `bool` | |
| `void SaveToFile(TsgcReportPreparedPages aPages, string aFileName)` | `void` | Inherited from TsgcReportGridExport. Writes the document to a file. |
| `void SaveToStream(TsgcReportPreparedPages aPages, Stream aStream)` | `void` | Writes the document to a stream, one byte per character. |

