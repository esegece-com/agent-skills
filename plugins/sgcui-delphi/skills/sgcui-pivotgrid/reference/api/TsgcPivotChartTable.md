# TsgcPivotChartTable

unit: sgcPivotGrid_ChartTable

Add `sgcPivotGrid_ChartTable` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Engine: TsgcPivotEngine` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) | `__property TsgcPivotEngine * Engine;` |
| `ChartSettings: IsgcUIChartSettings (read-only)` | [IsgcUIChartSettings](../types/IsgcUIChartSettings.md) | `__property _di_IsgcUIChartSettings ChartSettings /* read-only */;` |
| `PivotGrid: TComponent` | `TComponent` | `__property TComponent * PivotGrid;` |
| `RowTotals: Boolean` | `Boolean` | `__property bool RowTotals;` |
| `ColumnTotals: Boolean` | `Boolean` | `__property bool ColumnTotals;` |

## Methods

Delphi

```pascal
procedure DoSetPendingSettings(const aJSON: string; aIndex: Integer);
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

C++Builder

```cpp
void __fastcall DoSetPendingSettings(const UnicodeString aJSON, int aIndex);
int __fastcall TableRowCount();
int __fastcall TableColCount();
UnicodeString __fastcall TableColName(int aCol);
System::Variant __fastcall TableValue(int aRow, int aCol);
UnicodeString __fastcall TableText(int aRow, int aCol);
void __fastcall TableLock();
void __fastcall TableUnlock();
unsigned int __fastcall TableVersion();
void __fastcall TableAddListener(TNotifyEvent aListener);
void __fastcall TableRemoveListener(TNotifyEvent aListener);
```

