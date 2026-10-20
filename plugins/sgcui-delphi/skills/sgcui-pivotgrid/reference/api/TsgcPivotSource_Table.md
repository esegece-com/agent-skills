# TsgcPivotSource_Table

unit: sgcPivotGrid_Source_Table

Add `sgcPivotGrid_Source_Table` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Engine: TsgcPivotEngine` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) | `__property TsgcPivotEngine * Engine;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Columns: TStrings` | `TStrings` | `__property TStrings * Columns;` |
| `LiveUpdates: Boolean` | `Boolean` | `__property bool LiveUpdates;` |
| `PivotGrid: TComponent` | `TComponent` | `__property TComponent * PivotGrid;` |
| `Table: TComponent` | `TComponent` | `__property TComponent * Table;` |

## Methods

Delphi

```pascal
procedure SetTable(const aTable: IsgcUITable);
function GetTable: IsgcUITable;
procedure Load;
procedure Refresh;
```

C++Builder

```cpp
void __fastcall SetTable(const _di_IsgcUITable aTable);
_di_IsgcUITable __fastcall GetTable();
void __fastcall Load();
void __fastcall Refresh();
```

