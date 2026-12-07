# TsgcReport

kind: class
unit: sgcReports_Model

## Properties

| Delphi | Type |
| --- | --- |
| `InheritedBase: TsgcReport (read-only)` | [TsgcReport](./TsgcReport.md) |
| `InheritedBaseKey: string (read-only)` | `string` |
| `InheritsFrom: string` | `string` |
| `Units: TsgcReportUnits` | [TsgcReportUnits](./TsgcReportUnits.md) |
| `Pages: TsgcReportPages` | [TsgcReportPages](./TsgcReportPages.md) |
| `Styles: TsgcReportStyles` | [TsgcReportStyles](./TsgcReportStyles.md) |
| `Title: string` | `string` |
| `Author: string` | `string` |
| `Subject: string` | `string` |
| `Keywords: string` | `string` |
| `Language: string` | `string` |
| `RightToLeft: Boolean` | `Boolean` |
| `Script: TStrings` | `TStrings` |
| `StartScript: string` | `string` |
| `FinishScript: string` | `string` |
| `Parameters: TsgcReportParameters` | [TsgcReportParameters](./TsgcReportParameters.md) |

## Methods

```pascal
procedure Assign(aSource: TPersistent);
procedure Clear;
procedure SaveToStream(aStream: TStream);
procedure LoadFromStream(aStream: TStream);
procedure SaveToFile(const aFileName: string);
procedure LoadFromFile(const aFileName: string);
function UnitsToPoints(aValue: Double): Double;
procedure SetInheritedBase(aBase: TsgcReport; const aKey: string);
function ExtractInheritedBase: TsgcReport;
function FindInherited(aObject: TPersistent): TPersistent;
function IsInherited(aObject: TPersistent): Boolean;
```

