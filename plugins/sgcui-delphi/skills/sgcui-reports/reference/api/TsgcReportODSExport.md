# TsgcReportODSExport

unit: sgcReports_Export_ODS

Add `sgcReports_Export_ODS` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcReports_Export_ODS. **Edition:** every edition, Community included.

Exports prepared pages as one table of an OpenDocument spreadsheet (.ods, ODF 1.2), which LibreOffice Calc and Excel open. Descends from `TsgcReportGridExport` and uses the same grid as TsgcReportXLSXExport and TsgcReportCSVExport: one row per band instance, or per printed row of a table item, and columns merged from item positions within a tolerance. The package is a ZIP with STORED entries (mimetype first, then the content, styles, metadata and manifest), written without any external zip library.

### Cells

- A text that is a number (DetectNumbers) is a float cell: the value is stored with full precision and a point as decimal separator, and the cell shows the text of the report.
- A check box is a Boolean cell, TRUE when it is checked and FALSE when it is not, as in the XLSX export.
- Every other text is a string cell, one paragraph per line.
- Merged cells span columns and rows, and the positions they cover are covered cells. An empty cell keeps its style, and a run of empty cells is written once with a repeat count.
- Column widths and row heights are written in points. A row height is limited to 409 points, as in the XLSX export.

### Styles

Every cell gets the font family, size, bold, italic, underline, strikeout and colour of its object, the back colour as background, the frame as cell borders when its width is above 0, the horizontal and vertical alignment, and wrapping when the text has several lines. Equal styles are written once. An object without a font family uses Arial.

### Hyperlinks, anchors and right to left

A cell with an external hyperlink holds a link in its paragraph. A `#Name` link points to the cell in column A of the row where the anchor lands, as in the XLSX export; without that anchor no link is written. When the XLSX rules make the sheet right to left, the table and the paragraphs of the right to left objects are written right to left. See Hyperlinks and anchors.

### Table items

A table item gives the rows and columns of the XLSX export: the header rows once, merged cells as spanned cells, styled empty cells and numeric cells when DetectNumbers is True. Unlike the XLSX export, the cell frames are written as borders.

### Not supported

As in the XLSX export: images, shapes, lines, charts, print settings and formulas.

### Example

```pascal
oPages := sgcEngine.Prepare;
try
  oODS := TsgcReportODSExport.Create(nil);
  try
    oODS.SheetName := 'Orders';
    oODS.DetectNumbers := True; // numbers become float cells
    oODS.SaveToFile(oPages, 'orders.ods');
  finally
    oODS.Free;
  end;
finally
  oPages.Free;
end;
```

```cpp
TsgcReportPreparedPages *oPages = sgcEngine->Prepare();
try
{
  TsgcReportODSExport *oODS = new TsgcReportODSExport(NULL);
  try
  {
    oODS->SheetName = "Orders";
    oODS->DetectNumbers = true; // numbers become float cells
    oODS->SaveToFile(oPages, "orders.ods");
  }
  __finally
  {
    delete oODS;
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
| `SheetName: string` | `string` | `__property UnicodeString SheetName;` | Name of the table. The XLSX rules apply: characters not allowed in a sheet name become spaces, the name is cut to 31 characters, and an empty name writes `Sheet`. |
| `FixedDateTime: TDateTime` | `TDateTime` | `__property System::TDateTime FixedDateTime;` | The time stored in the ZIP entries and in the creation date and date of the metadata. 0 uses the current time. Set it for byte identical output. |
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

