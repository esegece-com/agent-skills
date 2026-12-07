# TsgcReportTextExport

unit: sgcReports_Export_Text

Add `sgcReports_Export_Text` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcReports_Export_Text. **Edition:** every edition, Community included.

Exports the prepared pages as plain text on a character grid, for line printers, logs, e-mail bodies and text comparisons. Unlike TsgcReportCSVExport it does not build a grid of band rows: every text line is placed at the column and row of its position on the page, so the text looks like the printed page. `TComponent` based.

### The character grid

- **Columns**: a text column is `Left / CharWidth`, rounded. When `Columns` is above 0, CharWidth is the page width divided by Columns, so every page is that many characters wide.
- **Rows**: the text lines whose baselines are closer than half a `LineHeight` share a row. The first row of a page is the baseline of its first line divided by LineHeight; every next row is at least one row below the previous one, by the distance between the baselines divided by LineHeight. This keeps the vertical spacing of the page without the irregular gaps a fixed row grid gives.
- **Alignment**: a left aligned text starts at its column, a right aligned text ends at the column of the right edge of its box, and a centred text is centred between the columns of its box. A justified text is left aligned (right aligned in right to left). A text that would overlap or touch the text before it in the row starts one blank after it, and a text is never truncated.
- **Right to left**: a row whose texts are all right to left is mirrored. Its columns are counted from the right edge of the page and the texts are written in reading order, each in logical order, so a viewer that applies the bidirectional algorithm shows the row as on the page.

### What is written

- Text items give their lines, and rich text items the runs of each line joined.
- A check box is `[x]` when it is checked and `[ ]` when it is not.
- A barcode gives its value, only when BarcodeShowText is True.
- Images, shapes, lines, custom items and watermarks write nothing. A rotated text is written horizontally, and control characters inside a text become blanks.
- Every character takes one column; East Asian wide characters are not counted twice.
- Trailing blanks of a row and trailing empty rows of a page are removed; leading and inner empty rows are kept.
- With FormFeed a form feed character (#12) starts every page after the first; without it one empty line separates the pages. Every line ends with LineBreak, the last one too.
- The text is UTF-8, with a byte order mark when WriteBOM is True.

### Example

```pascal
oPages := sgcEngine.Prepare;
try
  oText := TsgcReportTextExport.Create(nil);
  try
    oText.Columns := 96;    // 96 characters across the page width
    oText.LineHeight := 12; // one text row every 12 points
    oText.FormFeed := True; // #12 starts every page after the first
    oText.SaveToFile(oPages, 'orders.txt');
    WriteLn(oText.GetText(oPages));
  finally
    oText.Free;
  end;
finally
  oPages.Free;
end;
```

```cpp
TsgcReportPreparedPages *oPages = sgcEngine->Prepare();
try
{
  TsgcReportTextExport *oText = new TsgcReportTextExport(NULL);
  try
  {
    oText->Columns = 96;    // 96 characters across the page width
    oText->LineHeight = 12; // one text row every 12 points
    oText->FormFeed = true; // #12 starts every page after the first
    oText->SaveToFile(oPages, "orders.txt");
    String vText = oText->GetText(oPages);
  }
  __finally
  {
    delete oText;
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
| `CharWidth: Double` | `Double` | `__property double CharWidth;` | Points per column (12 characters per inch). Used when Columns is 0. |
| `LineHeight: Double` | `Double` | `__property double LineHeight;` | Points per row (6 lines per inch). |
| `Columns: Integer` | `Integer` | `__property int Columns;` | Above 0: the number of columns across the page width, which sets CharWidth per page. |
| `PageFrom: Integer` | `Integer` | `__property int PageFrom;` | 1-based page range; 0 means all pages. |
| `PageTo: Integer` | `Integer` | `__property int PageTo;` | 1-based page range; 0 means all pages. |
| `FormFeed: Boolean` | `Boolean` | `__property bool FormFeed;` | Separates the pages with a form feed character instead of an empty line. |
| `LineBreak: string` | `string` | `__property UnicodeString LineBreak;` | The end of every line. |
| `WriteBOM: Boolean` | `Boolean` | `__property bool WriteBOM;` | Writes a UTF-8 byte order mark at the start of the stream or file. |

## Methods

Delphi

```pascal
function GetText(aPages: TsgcReportPreparedPages): string;
procedure SaveToStream(aPages: TsgcReportPreparedPages; aStream: TStream);
procedure SaveToFile(aPages: TsgcReportPreparedPages; const aFileName: string);
```

C++Builder

```cpp
UnicodeString __fastcall GetText(TsgcReportPreparedPages * aPages);
void __fastcall SaveToStream(TsgcReportPreparedPages * aPages, TStream * aStream);
void __fastcall SaveToFile(TsgcReportPreparedPages * aPages, const UnicodeString aFileName);
```

| Methods | Description |
| --- | --- |
| `GetText` | Builds the text in memory. No pages give an empty string. |
| `SaveToStream` | Writes the text to a stream as UTF-8. |
| `SaveToFile` | Writes the text to a file. |

## Method details

### GetText

Builds the text in memory. No pages give an empty string.

```pascal
function GetText(aPages: TsgcReportPreparedPages): string;
```

```cpp
UnicodeString __fastcall GetText(TsgcReportPreparedPages * aPages);
```

**Returns:** string

### SaveToStream

Writes the text to a stream as UTF-8.

```pascal
procedure SaveToStream(aPages: TsgcReportPreparedPages; aStream: TStream);
```

```cpp
void __fastcall SaveToStream(TsgcReportPreparedPages * aPages, TStream * aStream);
```

### SaveToFile

Writes the text to a file.

```pascal
procedure SaveToFile(aPages: TsgcReportPreparedPages; const aFileName: string);
```

```cpp
void __fastcall SaveToFile(TsgcReportPreparedPages * aPages, const UnicodeString aFileName);
```

