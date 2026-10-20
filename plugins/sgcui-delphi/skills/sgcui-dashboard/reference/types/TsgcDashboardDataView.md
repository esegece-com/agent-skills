# TsgcDashboardDataView

kind: class
unit: sgcDashboard_Data

## Properties

| Delphi | Type |
| --- | --- |
| `Source: TsgcDashboardDataSource` | [TsgcDashboardDataSource](./TsgcDashboardDataSource.md) |
| `Tile: TComponent` | `TComponent` |
| `GroupBy: string` | `string` |
| `ValueColumns: TStrings` | `TStrings` |
| `Aggregate: TsgcDashboardAggregate` | [TsgcDashboardAggregate](./TsgcDashboardAggregate.md) |
| `IgnoreFilter: Boolean` | `Boolean` |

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

