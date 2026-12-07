# TsgcReportTextExport

namespace: esegece.sgcReports
assembly: esegece.sgcReports
host: none (model, shared by every host)
delphi: TsgcReportTextExport (unit sgcReports_Export_Text)

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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

```csharp
TsgcReportPreparedPages oPages = sgcEngine.Prepare();
using (var oText = new TsgcReportTextExport())
{
  oText.Columns = 96;    // 96 characters across the page width
  oText.LineHeight = 12; // one text row every 12 points
  oText.FormFeed = true; // a form feed starts every page after the first
  oText.SaveToFile(oPages, "orders.txt");
  Console.WriteLine(oText.GetText(oPages));
}
```

In .NET the class is TsgcReportTextExport (namespace esegece.sgcReports), part of every edition. LineBreak is `"\r\n"` by default and the errors are raised as EsgcReportTextExport.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `double CharWidth { get; set; }` | `double` | Points per column (12 characters per inch). Used when Columns is 0. |
| `int Columns { get; set; }` | `int` | Above 0: the number of columns across the page width, which sets CharWidth per page. |
| `bool FormFeed { get; set; }` | `bool` | Separates the pages with a form feed character instead of an empty line. |
| `string LineBreak { get; set; }` | `string` | The end of every line. |
| `double LineHeight { get; set; }` | `double` | Points per row (6 lines per inch). |
| `Component Owner { get; }` | `Component` | |
| `int PageFrom { get; set; }` | `int` | 1-based page range; 0 means all pages. |
| `int PageTo { get; set; }` | `int` | 1-based page range; 0 means all pages. |
| `bool WriteBOM { get; set; }` | `bool` | Writes a UTF-8 byte order mark at the start of the stream or file. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `string GetText(TsgcReportPreparedPages aPages)` | `string` | Builds the text in memory. No pages give an empty string. |
| `void SaveToFile(TsgcReportPreparedPages aPages, string aFileName)` | `void` | Writes the text to a file. |
| `void SaveToStream(TsgcReportPreparedPages aPages, Stream aStream)` | `void` | Writes the text to a stream as UTF-8. |

