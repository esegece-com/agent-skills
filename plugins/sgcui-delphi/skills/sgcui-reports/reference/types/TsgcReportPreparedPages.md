# TsgcReportPreparedPages

kind: class
unit: sgcReports_Layout

## Properties

| Delphi | Type |
| --- | --- |
| `Revision: Integer (read-only)` | `Integer` |
| `Count: Integer (read-only)` | `Integer` |
| `Pages[aIndex: Integer]: TsgcReportPreparedPage (read-only)` | [TsgcReportPreparedPage](./TsgcReportPreparedPage.md) |

## Methods

```pascal
function Add(aWidth, aHeight: Double): TsgcReportPreparedPage;
procedure Clear;
function DumpToText: string;
```

