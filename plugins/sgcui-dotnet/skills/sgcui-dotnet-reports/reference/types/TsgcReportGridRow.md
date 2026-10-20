# TsgcReportGridRow

namespace: esegece.sgcReports
assembly: esegece.sgcReports

## Properties

| Property | Type |
| --- | --- |
| `int BandInstance { get; set; }` | `int` |
| `string BandName { get; set; }` | `string` |
| `TsgcReportBandType BandType { get; set; }` | [TsgcReportBandType](TsgcReportBandType.md) |
| `int Count { get; }` | `int` |
| `double Height { get; set; }` | `double` |
| `TsgcReportGridCell this[int aIndex] { get; }` | `TsgcReportGridCell` |

## Methods

| Method | Returns |
| --- | --- |
| `TsgcReportGridCell AddCell()` | `TsgcReportGridCell` |
| `TsgcReportGridCell CellAt(int aCol)` | `TsgcReportGridCell` |
| `TsgcReportGridCell Cells(int aIndex)` | `TsgcReportGridCell` |

