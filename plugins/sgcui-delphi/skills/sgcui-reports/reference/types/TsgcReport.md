# TsgcReport

kind: class
unit: sgcReports_Model

## Properties

| Delphi | Type |
| --- | --- |
| `Units: TsgcReportUnits` | [TsgcReportUnits](./TsgcReportUnits.md) |
| `Pages: TsgcReportPages` | [TsgcReportPages](./TsgcReportPages.md) |
| `Styles: TsgcReportStyles` | [TsgcReportStyles](./TsgcReportStyles.md) |
| `Title: string` | `string` |
| `Author: string` | `string` |
| `Subject: string` | `string` |
| `Keywords: string` | `string` |
| `Language: string` | `string` |
| `RightToLeft: Boolean` | `Boolean` |

## Methods

```pascal
procedure Assign(aSource: TPersistent);
procedure Clear;
procedure SaveToStream(aStream: TStream);
procedure LoadFromStream(aStream: TStream);
procedure SaveToFile(const aFileName: string);
procedure LoadFromFile(const aFileName: string);
function UnitsToPoints(aValue: Double): Double;
```

