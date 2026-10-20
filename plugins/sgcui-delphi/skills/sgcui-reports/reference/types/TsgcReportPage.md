# TsgcReportPage

kind: class
unit: sgcReports_Model

## Properties

| Delphi | Type |
| --- | --- |
| `Name: string` | `string` |
| `PaperSize: TsgcReportPaperSize` | [TsgcReportPaperSize](./TsgcReportPaperSize.md) |
| `Orientation: TsgcReportOrientation` | [TsgcReportOrientation](./TsgcReportOrientation.md) |
| `Width: Double` | `Double` |
| `Height: Double` | `Double` |
| `Margins: TsgcReportMargins` | [TsgcReportMargins](./TsgcReportMargins.md) |
| `Columns: Integer` | `Integer` |
| `ColumnSpacing: Double` | `Double` |
| `Bands: TsgcReportBands` | [TsgcReportBands](./TsgcReportBands.md) |
| `Watermark: TsgcReportWatermark` | [TsgcReportWatermark](./TsgcReportWatermark.md) |

## Methods

```pascal
procedure Assign(aSource: TPersistent);
procedure GetPageSizeInPoints(out aWidth, aHeight: Double);
```

