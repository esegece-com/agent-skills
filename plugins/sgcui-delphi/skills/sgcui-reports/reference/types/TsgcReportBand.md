# TsgcReportBand

kind: class
unit: sgcReports_Model

## Properties

| Delphi | Type |
| --- | --- |
| `Name: string` | `string` |
| `BandType: TsgcReportBandType` | [TsgcReportBandType](./TsgcReportBandType.md) |
| `Height: Double` | `Double` |
| `DataSourceName: string` | `string` |
| `GroupExpression: string` | `string` |
| `KeepTogether: Boolean` | `Boolean` |
| `StartNewPage: Boolean` | `Boolean` |
| `CanGrow: Boolean` | `Boolean` |
| `CanShrink: Boolean` | `Boolean` |
| `RepeatOnEveryPage: Boolean` | `Boolean` |
| `PrintOnFirstPage: Boolean` | `Boolean` |
| `PrintOnLastPage: Boolean` | `Boolean` |
| `ChildBandName: string` | `string` |
| `VisibleExpression: string` | `string` |
| `StyleName: string` | `string` |
| `Bookmark: string` | `string` |
| `Anchor: string` | `string` |
| `DrillDown: Boolean` | `Boolean` |
| `DrillExpanded: Boolean` | `Boolean` |
| `Items: TsgcReportItems` | [TsgcReportItems](./TsgcReportItems.md) |
| `BiDiMode: TsgcReportBiDiMode` | [TsgcReportBiDiMode](./TsgcReportBiDiMode.md) |
| `BeforePrintScript: string` | `string` |
| `AfterPrintScript: string` | `string` |
| `AfterDataScript: string` | `string` |

## Methods

```pascal
procedure Assign(aSource: TPersistent);
function GetReport: TsgcReport;
function IsRightToLeft: Boolean;
```

