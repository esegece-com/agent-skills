# TsgcDashboardDataSource

kind: class
unit: sgcDashboard_Data

## Properties

| Delphi | Type |
| --- | --- |
| `Filter: TsgcDashboardFilter (read-only)` | [TsgcDashboardFilter](./TsgcDashboardFilter.md) |
| `Table: TComponent` | `TComponent` |
| `Columns: TStrings` | `TStrings` |
| `DataSet: TDataSet` | `TDataSet` |
| `Live: Boolean` | `Boolean` |
| `Throttle: Integer` | `Integer` |

## Methods

```pascal
procedure SetTable(const aTable: IsgcUITable);
function GetTable: IsgcUITable;
procedure AppendRow(const aValues: array of Variant);
procedure Clear;
procedure BeginUpdate;
procedure EndUpdate;
procedure LoadFromDataSet(aDataSet: TDataSet);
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

