# TsgcPivotSource_DataSet

unit: sgcPivotGrid_Source_DataSet

Add `sgcPivotGrid_Source_DataSet` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPivotGrid_Source_DataSet

**TsgcPivotSource_DataSet** is a non visual component that copies a TDataSet into a pivot engine through a TDataLink, and reloads it when the data changes. See Quick Start DataSet.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Engine: TsgcPivotEngine` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) | `__property TsgcPivotEngine * Engine;` | Public. The engine the source writes to: an engine assigned in code, else the engine of PivotGrid. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Loads the data now and keeps it up to date. Default False. |
| `Columns: TStrings` | `TStrings` | `__property TStrings * Columns;` | The columns to load. Empty loads every column. |
| `DataSet: TDataSet` | `TDataSet` | `__property TDataSet * DataSet;` | The dataset to load. |
| `LiveUpdates: Boolean` | `Boolean` | `__property bool LiveUpdates;` | Reloads when the data changes while Active. Default True. |
| `PivotGrid: TComponent` | `TComponent` | `__property TComponent * PivotGrid;` | The pivot grid whose engine receives the data. |
| `UseDisplayLabels: Boolean` | `Boolean` | `__property bool UseDisplayLabels;` | When True, the caption of each column is TField.DisplayLabel when it differs from FieldName. A change reloads an active source. Default True. The engine ColumnCaptions win over these captions. |
| `Throttle: Integer` | `Integer` | `__property int Throttle;` | Milliseconds, 0 by default (every change reloads). The first change reloads at once; the changes within the next Throttle ms are coalesced into one reload when the window closes. Delphi 2010 and later. See Performance. |

## Methods

Delphi

```pascal
class function FieldTypeToDataType(aFieldType: TFieldType): TsgcPivotDataType;
procedure Load;
procedure Refresh;
```

C++Builder

```cpp
static TsgcPivotDataType __fastcall FieldTypeToDataType(TFieldType aFieldType);
void __fastcall Load();
void __fastcall Refresh();
```

| Methods | Description |
| --- | --- |
| `FieldTypeToDataType` | Class function. The column type of a DB field type. |
| `Load` | Loads the dataset now, Active or not. |
| `Refresh` | Reloads when Active. |

## Method details

### FieldTypeToDataType

Class function. The column type of a DB field type.

```pascal
class function FieldTypeToDataType(aFieldType: TFieldType): TsgcPivotDataType;
```

```cpp
static TsgcPivotDataType __fastcall FieldTypeToDataType(TFieldType aFieldType);
```

**Returns:** TsgcPivotDataType

### Load

Loads the dataset now, Active or not.

```pascal
procedure Load;
```

```cpp
void __fastcall Load();
```

### Refresh

Reloads when Active.

```pascal
procedure Refresh;
```

```cpp
void __fastcall Refresh();
```

