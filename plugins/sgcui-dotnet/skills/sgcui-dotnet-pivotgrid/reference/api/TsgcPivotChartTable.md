# TsgcPivotChartTable

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid
host: none (model, shared by every host)
delphi: TsgcPivotChartTable (unit sgcPivotGrid_ChartTable)

Add `using esegece.sgcPivotGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPivotGrid_ChartTable

**TsgcPivotChartTable** is the pivot as a chart table, the source of a pivot chart. It implements IsgcUITable and IsgcUIChartTable of sgcUICore, so a TsgcChartTableLink of sgcCharts plots it without sgcPivotGrid and sgcCharts using each other: PivotGrid, then TsgcPivotChartTable, then TsgcChartTableLink, then the chart view. It is an advanced feature, not part of the Community edition.

### Content

- The rows and columns of the pivot result (Engine.ResultTable), with the same text and values: one label column per row level, then one value column per column leaf and measure, named <column path> | <measure caption>. See Charts interop.
- With **RowTotals**, the grand total row last. Its first label column holds the GrandTotalCaption of the engine.
- With **ColumnTotals**, one grand total column per measure, named <GrandTotalCaption> | <measure caption>.
- A total that the engine does not calculate (RowGrandTotals or ColumnGrandTotals False) is left out, and so is the total of an axis without fields, whose only row or column already is the grand total.
- Subtotals are never added: a collapsed member already holds its subtotal.
- Groups: one per measure, named by the measure caption. The link uses them for the series type and the axis of each measure in a combo chart, and leaves the total rows and columns out of the chart types that cannot show them.

### Interfaces

| Interface | Members |
| --- | --- |
| IsgcUITable | TableRowCount, TableColCount, TableColName, TableValue, TableText, TableLock, TableUnlock, TableVersion, TableAddListener, TableRemoveListener. |
| IsgcUIChartTable | ChartColGroup(aCol), the group of a value column or -1 for a label column. ChartGroupCount and ChartGroupName(aGroup). ChartRowIsTotal(aRow) and ChartColIsTotal(aCol), True only for the grand totals added by this table. Get/SetChartRowTotals and Get/SetChartColumnTotals, the same as RowTotals and ColumnTotals. SetChartSettings(aSettings) registers the link, nil unregisters it. |

### Notes

- TableLock and TableUnlock take the lock of the pivot result, so a read between them sees one snapshot.
- Every change of the pivot result is forwarded to the listeners with the chart table as Sender. TableVersion also moves when RowTotals, ColumnTotals or the binding change, so the chart rebuilds.
- The table registers itself in the engine (ChartTables), and the layout saves one entry per registered table in its `charts` member: the **Name** of the table, its totals and the settings of its link. Give the table a name to match the entry when the layout is loaded.
- A layout loaded before a link is bound is kept by the table, and the first link that registers loads its chart settings.
- Bind it on the main thread.

### .NET

TsgcPivotChartTable has the same name in the esegece.sgcPivotGrid namespace. It is not a component: it implements IDisposable, **PivotGrid** is an `object` property (a pivot grid of WinForms, WPF or Avalonia) and **Name** is a plain property used by the layout. Dispose it with the form.

### Example

```csharp
using esegece.sgcCharts;
using esegece.sgcPivotGrid;

static TsgcChartTableLink LinkChartTable(TsgcWinFormsPivotGrid aPivot, TsgcWinFormsChart aView)
{
    TsgcPivotChartTable oTable = new TsgcPivotChartTable();
    oTable.Name = "ChartTable";
    oTable.RowTotals = true;
    oTable.ColumnTotals = true;
    oTable.PivotGrid = aPivot;

    aView.Chart = new TsgcChart();
    TsgcChartTableLink oLink = new TsgcChartTableLink();
    oLink.SeriesKind = TsgcChartTableLinkKind.tlkBar;
    oLink.Chart = aView.Chart;
    oLink.Table = oTable;
    return oLink; // dispose the link and the table with the form
}
```

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `IsgcUIChartSettings ChartSettings { get; }` | [IsgcUIChartSettings](../types/IsgcUIChartSettings.md) | Public, read only. The registered chart settings provider, the link that plots the table, or nil. |
| `bool ColumnTotals { get; set; }` | `bool` | Adds one grand total column per measure. Default False. |
| `TsgcPivotEngine Engine { get; set; }` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) | Public. The bound engine. Setting it binds an engine in code, without a grid, and clears PivotGrid. |
| `string Name { get; set; }` | `string` | |
| `object PivotGrid { get; set; }` | `object` | The pivot grid whose engine is plotted, a TsgcVCLPivotGrid or a TsgcFMXPivotGrid. Unbound automatically when it is freed. |
| `bool RowTotals { get; set; }` | `bool` | Adds the grand total row. Default False. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `int ChartColGroup(int aCol)` | `int` | |
| `bool ChartColIsTotal(int aCol)` | `bool` | |
| `int ChartGroupCount()` | `int` | |
| `string ChartGroupName(int aGroup)` | `string` | |
| `bool ChartRowIsTotal(int aRow)` | `bool` | |
| `void Dispose()` | `void` | |
| `bool GetChartColumnTotals()` | `bool` | |
| `bool GetChartRowTotals()` | `bool` | |
| `void SetChartColumnTotals(bool aValue)` | `void` | |
| `void SetChartRowTotals(bool aValue)` | `void` | |
| `void SetChartSettings(IsgcUIChartSettings aSettings)` | `void` | |
| `void TableAddListener(TsgcUINotifyEvent aListener)` | `void` | |
| `int TableColCount()` | `int` | |
| `string TableColName(int aCol)` | `string` | |
| `void TableLock()` | `void` | |
| `void TableRemoveListener(TsgcUINotifyEvent aListener)` | `void` | |
| `int TableRowCount()` | `int` | |
| `string TableText(int aRow, int aCol)` | `string` | |
| `void TableUnlock()` | `void` | |
| `object TableValue(int aRow, int aCol)` | `object` | |
| `uint TableVersion()` | `uint` | |

