# TsgcGridSummaryCache

kind: class
unit: sgcGrid_Summary

## Properties

| Delphi | Type |
| --- | --- |
| `Data: TsgcGridData (read-only)` | `TsgcGridData` |

## Methods

```pascal
procedure Invalidate;
function Update(aData: TsgcGridData): Boolean;
function Update(aData: TsgcGridData; aScope: TsgcGridSummaryScope; aSelection: TsgcGridSelection): Boolean;
function Value(aCol: Integer): Variant;
function Text(aCol: Integer): string;
```

