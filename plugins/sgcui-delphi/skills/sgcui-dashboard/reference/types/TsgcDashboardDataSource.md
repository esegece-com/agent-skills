# TsgcDashboardDataSource

kind: class
unit: sgcDashboard_Data

## Overview

**Unit:** sgcDashboard_Data

**TsgcDashboardDataSource** is the table the built-in tiles of a dashboard share. It is framework neutral, a TComponent that implements IsgcUITable, and part of every edition. It keeps its own rows or forwards a bound table, see Data Sources. Create it in code or keep it on a data module; a layout stores it by its **Name** and finds it again in the Owner of the dashboard.

### TsgcDashboardFilter

| Member | Description |
| --- | --- |
| SetValue(aTile, aField, aValue) | Sets the condition aField = aValue raised by aTile. The same tile and field replaces the value, the same value again removes the condition. |
| Remove(aField) | Removes every condition of the field. |
| Clear | Removes every condition. |
| Count, Items[aIndex] | The conditions: TsgcDashboardFilterCondition with Field, Value and SourceTile. |
| Matches(aTable, aRow, aSkipTile) | True when the row passes every condition not raised by aSkipTile. |
| OnChange, OnChanging | After a change; before it, with var aAccept to refuse it. |

### Example

```pascal
uses
  Classes, SysUtils,
  sgcDashboard_Data;

procedure TfrmMain.CreateSales;
begin
  FSales := TsgcDashboardDataSource.Create(Self);
  FSales.Name := 'dsSales';
  FSales.Columns.Add('Region');
  FSales.Columns.Add('Amount');
  FSales.AppendRow(['West', 1200]);
  FSales.AppendRow(['East', 800]);
end;
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Filter: TsgcDashboardFilter (read-only)` | [TsgcDashboardFilter](./TsgcDashboardFilter.md) | Read only. The cross-filter conditions. Registered edition, see Cross-filtering. |
| `Table: TComponent` | `TComponent` | A component that implements IsgcUITable, for example a sgcGrid grid. nil uses the own rows. |
| `Columns: TStrings` | `TStrings` | The column names of the own rows. |
| `DataSet: TDataSet` | `TDataSet` | The dataset that Live follows. Set to nil when the dataset is freed. |
| `Live: Boolean` | `Boolean` | False by default. True follows DataSet through a TDataLink: the rows are reloaded when the dataset opens and after every posted change, and cleared when it closes. See Following a Dataset. |
| `Throttle: Integer` | `Integer` | 0 by default, a reload per change. The milliseconds that group the reloads: the first change reloads at once, the changes that follow in the window give one reload when it closes. Delphi 2010 and later. |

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

| Methods | Description |
| --- | --- |
| `SetTable` | Binds any IsgcUITable. nil returns to the own rows. Unbind before the table is freed. |
| `GetTable` | The bound table, nil for the own rows. |
| `AppendRow` | Adds a row with one value per column. Any thread. |
| `Clear` | Removes the own rows. Columns are kept. |
| `BeginUpdate` | Groups changes, the tiles refresh once at EndUpdate. |
| `EndUpdate` | Groups changes, the tiles refresh once at EndUpdate. |
| `LoadFromDataSet` | Copies the fields and records of a dataset into the own rows, as a snapshot. |
| `TableRowCount` | IsgcUITable, with the unfiltered rows. TableVersion moves when the rows or the filter change. |
| `TableColCount` | IsgcUITable, with the unfiltered rows. TableVersion moves when the rows or the filter change. |
| `TableColName` | IsgcUITable, with the unfiltered rows. TableVersion moves when the rows or the filter change. |
| `TableValue` | IsgcUITable, with the unfiltered rows. TableVersion moves when the rows or the filter change. |
| `TableText` | IsgcUITable, with the unfiltered rows. TableVersion moves when the rows or the filter change. |
| `TableVersion` | IsgcUITable, with the unfiltered rows. TableVersion moves when the rows or the filter change. |
| `TableAddListener` | IsgcUITable, with the unfiltered rows. TableVersion moves when the rows or the filter change. |
| `TableRemoveListener` | IsgcUITable, with the unfiltered rows. TableVersion moves when the rows or the filter change. |

## Method details

### SetTable

Binds any IsgcUITable. nil returns to the own rows. Unbind before the table is freed.

```pascal
procedure SetTable(const aTable: IsgcUITable);
```

```cpp
void __fastcall SetTable(const _di_IsgcUITable aTable);
```

### GetTable

The bound table, nil for the own rows.

```pascal
function GetTable: IsgcUITable;
```

```cpp
_di_IsgcUITable __fastcall GetTable();
```

**Returns:** IsgcUITable

### AppendRow

Adds a row with one value per column. Any thread.

```pascal
procedure AppendRow(const aValues: array of Variant);
```

```cpp
void __fastcall AppendRow(const System::Variant *aValues, const NativeInt aValues_High);
```

### Clear

Removes the own rows. Columns are kept.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

### BeginUpdate

Groups changes, the tiles refresh once at EndUpdate.

```pascal
procedure BeginUpdate;
```

```cpp
void __fastcall BeginUpdate();
```

### EndUpdate

Groups changes, the tiles refresh once at EndUpdate.

```pascal
procedure EndUpdate;
```

```cpp
void __fastcall EndUpdate();
```

### LoadFromDataSet

Copies the fields and records of a dataset into the own rows, as a snapshot.

```pascal
procedure LoadFromDataSet(aDataSet: TDataSet);
```

```cpp
void __fastcall LoadFromDataSet(TDataSet * aDataSet);
```

### TableRowCount

IsgcUITable, with the unfiltered rows. TableVersion moves when the rows or the filter change.

```pascal
function TableRowCount: Integer;
```

```cpp
int __fastcall TableRowCount();
```

### TableColCount

IsgcUITable, with the unfiltered rows. TableVersion moves when the rows or the filter change.

```pascal
function TableColCount: Integer;
```

```cpp
int __fastcall TableColCount();
```

### TableColName

IsgcUITable, with the unfiltered rows. TableVersion moves when the rows or the filter change.

```pascal
function TableColName(aCol: Integer): string;
```

```cpp
UnicodeString __fastcall TableColName(int aCol);
```

### TableValue

IsgcUITable, with the unfiltered rows. TableVersion moves when the rows or the filter change.

```pascal
function TableValue(aRow, aCol: Integer): Variant;
```

```cpp
System::Variant __fastcall TableValue(int aRow, int aCol);
```

### TableText

IsgcUITable, with the unfiltered rows. TableVersion moves when the rows or the filter change.

```pascal
function TableText(aRow, aCol: Integer): string;
```

```cpp
UnicodeString __fastcall TableText(int aRow, int aCol);
```

### TableVersion

IsgcUITable, with the unfiltered rows. TableVersion moves when the rows or the filter change.

```pascal
function TableVersion: Cardinal;
```

```cpp
unsigned int __fastcall TableVersion();
```

### TableAddListener

IsgcUITable, with the unfiltered rows. TableVersion moves when the rows or the filter change.

```pascal
procedure TableAddListener(aListener: TNotifyEvent);
```

```cpp
void __fastcall TableAddListener(TNotifyEvent aListener);
```

### TableRemoveListener

IsgcUITable, with the unfiltered rows. TableVersion moves when the rows or the filter change.

```pascal
procedure TableRemoveListener(aListener: TNotifyEvent);
```

```cpp
void __fastcall TableRemoveListener(TNotifyEvent aListener);
```

