# TsgcPivotResultTable

kind: class
unit: sgcPivotGrid_Table

## Properties

| Delphi | Type |
| --- | --- |
| `Snapshot: TsgcPivotResult (read-only)` | `TsgcPivotResult` |

## Methods

```pascal
procedure Publish(aResult: TsgcPivotResult);
function TableRowCount: Integer;
function TableColCount: Integer;
function TableColName(aCol: Integer): string;
function TableValue(aRow, aCol: Integer): Variant;
function TableText(aRow, aCol: Integer): string;
procedure TableLock;
procedure TableUnlock;
function TableVersion: Cardinal;
procedure TableAddListener(aListener: TNotifyEvent);
procedure TableRemoveListener(aListener: TNotifyEvent);
```

