# TsgcPivotSource_DataSet

unit: sgcPivotGrid_Source_DataSet

Add `sgcPivotGrid_Source_DataSet` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Engine: TsgcPivotEngine` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) | `__property TsgcPivotEngine * Engine;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `Columns: TStrings` | `TStrings` | `__property TStrings * Columns;` |
| `DataSet: TDataSet` | `TDataSet` | `__property TDataSet * DataSet;` |
| `LiveUpdates: Boolean` | `Boolean` | `__property bool LiveUpdates;` |
| `PivotGrid: TComponent` | `TComponent` | `__property TComponent * PivotGrid;` |

## Methods

Delphi

```pascal
class function FieldTypeToDataType(aFieldType: TFieldType) : TsgcPivotDataType;
procedure Load;
procedure Refresh;
```

C++Builder

```cpp
static TsgcPivotDataType __fastcall FieldTypeToDataType(TFieldType aFieldType);
void __fastcall Load();
void __fastcall Refresh();
```

