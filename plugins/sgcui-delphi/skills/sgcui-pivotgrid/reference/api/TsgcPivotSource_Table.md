# TsgcPivotSource_Table

unit: sgcPivotGrid_Source_Table

Add `sgcPivotGrid_Source_Table` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPivotGrid_Source_Table

**TsgcPivotSource_Table** copies any IsgcUITable into a pivot engine: a TsgcGridData, a TsgcVCLGrid or TsgcFMXGrid of sgcGrid, the result of another pivot, or your own class. It listens to the table and reloads it, under TableLock, when TableVersion moved. The reload runs on the thread that notifies the change.

### Example

```pascal
uses
  Classes,
  sgcUICore_Table, sgcPivotGrid_VCL, sgcPivotGrid_Source_Table;

procedure BindTable(aPivot: TsgcVCLPivotGrid; aTable: TComponent);
var
  oSource: TsgcPivotSource_Table;
begin
  // aTable is any component that implements IsgcUITable,
  // for example a TsgcVCLGrid of sgcGrid
  oSource := TsgcPivotSource_Table.Create(aPivot.Owner);
  oSource.Table := aTable;
  oSource.PivotGrid := aPivot;
  oSource.Active := True;
end;

procedure BindTableObject(aPivot: TsgcVCLPivotGrid; const aTable: IsgcUITable;
  aSource: TsgcPivotSource_Table);
begin
  // an object that is not a component binds through SetTable
  aSource.SetTable(aTable);
  aSource.PivotGrid := aPivot;
  aSource.Active := True;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Engine: TsgcPivotEngine` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) | `__property TsgcPivotEngine * Engine;` | Public. The engine the source writes to: an engine assigned in code, else the engine of PivotGrid. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | Loads the data now and keeps it up to date. Default False. |
| `Columns: TStrings` | `TStrings` | `__property TStrings * Columns;` | The columns to load. Empty loads every column. |
| `LiveUpdates: Boolean` | `Boolean` | `__property bool LiveUpdates;` | Reloads when the data changes while Active. Default True. |
| `PivotGrid: TComponent` | `TComponent` | `__property TComponent * PivotGrid;` | The pivot grid whose engine receives the data. |
| `Table: TComponent` | `TComponent` | `__property TComponent * Table;` | A component that implements IsgcUITable. |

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

| Methods | Description |
| --- | --- |
| `SetTable` | Binds any object that implements IsgcUITable. nil unbinds. |
| `GetTable` | The bound table. |
| `Load` | Loads the table now, Active or not, even when its version did not move. |
| `Refresh` | Reloads when Active. |

## Method details

### SetTable

Binds any object that implements IsgcUITable. nil unbinds.

```pascal
procedure SetTable(const aTable: IsgcUITable);
```

```cpp
void __fastcall SetTable(const _di_IsgcUITable aTable);
```

### GetTable

The bound table.

```pascal
function GetTable: IsgcUITable;
```

```cpp
_di_IsgcUITable __fastcall GetTable();
```

**Returns:** IsgcUITable

### Load

Loads the table now, Active or not, even when its version did not move.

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

