# TsgcPivotSourceView

kind: class
unit: sgcPivotGrid_Engine

## Methods

```pascal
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

