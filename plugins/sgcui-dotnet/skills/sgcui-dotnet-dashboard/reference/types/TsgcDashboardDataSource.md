# TsgcDashboardDataSource

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard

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

### .NET

**TsgcDashboardDataSource** in the esegece.sgcDashboard assembly is a plain class: **Table** takes an IsgcUITable, **Columns** is an IList<string>, **AppendRow** takes params object[] and **LoadFrom**(DataTable) replaces LoadFromDataSet, and **DataSet** is a DataTable that **Live** and **Throttle** follow. On WinForms a layout stores the name of the form field that holds the data source; on WPF and Avalonia add it to the **DataSources** dictionary of the dashboard, see .NET Differences.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcDashboardStrings Columns { get; }` | [TsgcDashboardStrings](TsgcDashboardStrings.md) | The column names of the own rows. |
| `DataTable DataSet { get; set; }` | `DataTable` | The dataset that Live follows. Set to nil when the dataset is freed. |
| `TsgcDashboardFilter Filter { get; }` | [TsgcDashboardFilter](TsgcDashboardFilter.md) | Read only. The cross-filter conditions. Registered edition, see Cross-filtering. |
| `bool Live { get; set; }` | `bool` | False by default. True follows DataSet through a TDataLink: the rows are reloaded when the dataset opens and after every posted change, and cleared when it closes. See Following a Dataset. |
| `IsgcUITable Table { get; set; }` | [IsgcUITable](IsgcUITable.md) | A component that implements IsgcUITable, for example a sgcGrid grid. nil uses the own rows. |
| `int Throttle { get; set; }` | `int` | 0 by default, a reload per change. The milliseconds that group the reloads: the first change reloads at once, the changes that follow in the window give one reload when it closes. Delphi 2010 and later. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AppendRow(object[] aValues)` | `void` | Adds a row with one value per column. Any thread. |
| `void BeginUpdate()` | `void` | Groups changes, the tiles refresh once at EndUpdate. |
| `void Clear()` | `void` | Removes the own rows. Columns are kept. |
| `void EndUpdate()` | `void` | Groups changes, the tiles refresh once at EndUpdate. |
| `void LoadFrom(DataTable aTable)` | `void` | |
| `void TableAddListener(TsgcUINotifyEvent aListener)` | `void` | IsgcUITable, with the unfiltered rows. TableVersion moves when the rows or the filter change. |
| `int TableColCount()` | `int` | IsgcUITable, with the unfiltered rows. TableVersion moves when the rows or the filter change. |
| `string TableColName(int aCol)` | `string` | IsgcUITable, with the unfiltered rows. TableVersion moves when the rows or the filter change. |
| `void TableLock()` | `void` | |
| `void TableRemoveListener(TsgcUINotifyEvent aListener)` | `void` | IsgcUITable, with the unfiltered rows. TableVersion moves when the rows or the filter change. |
| `int TableRowCount()` | `int` | IsgcUITable, with the unfiltered rows. TableVersion moves when the rows or the filter change. |
| `string TableText(int aRow, int aCol)` | `string` | IsgcUITable, with the unfiltered rows. TableVersion moves when the rows or the filter change. |
| `void TableUnlock()` | `void` | |
| `object TableValue(int aRow, int aCol)` | `object` | IsgcUITable, with the unfiltered rows. TableVersion moves when the rows or the filter change. |
| `uint TableVersion()` | `uint` | IsgcUITable, with the unfiltered rows. TableVersion moves when the rows or the filter change. |

