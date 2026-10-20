# TsgcReportGridRow

kind: class
unit: sgcReports_Export_CSV

## Properties

| Delphi | Type |
| --- | --- |
| `Height: Double` | `Double` |
| `BandType: TsgcReportBandType` | `TsgcReportBandType` |
| `BandName: string` | `string` |
| `BandInstance: Integer` | `Integer` |
| `Count: Integer (read-only)` | `Integer` |
| `Cells[aIndex: Integer]: TsgcReportGridCell (read-only)` | `TsgcReportGridCell` |

## Methods

```pascal
function AddCell: TsgcReportGridCell;
function CellAt(aCol: Integer): TsgcReportGridCell;
```

