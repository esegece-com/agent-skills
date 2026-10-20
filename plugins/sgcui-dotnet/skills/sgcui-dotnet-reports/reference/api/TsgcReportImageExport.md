# TsgcReportImageExport

namespace: esegece.sgcReports
assembly: esegece.sgcReports
host: none (model, shared by every host)
delphi: TsgcReportImageExport (unit sgcReports_Export_Image)

Add `using esegece.sgcReports;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint BackgroundColor { get; set; }` | `uint` |
| `int DPI { get; set; }` | `int` |
| `TsgcReportFontManager FontManager { get; set; }` | [TsgcReportFontManager](../types/TsgcReportFontManager.md) |
| `Component Owner { get; }` | `Component` |
| `int PageFrom { get; set; }` | `int` |
| `int PageTo { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void ClearCache()` | `void` |
| `int PageCount(TsgcReportPreparedPages aPages)` | `int` |
| `void SaveToFiles(TsgcReportPreparedPages aPages, string aFileNamePattern)` | `void` |
| `void SaveToStream(TsgcReportPreparedPages aPages, int aPageIndex, Stream aStream)` | `void` |

