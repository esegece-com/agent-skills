# TsgcPivotChartTable

unit: sgcPivotGrid_ChartTable

Add `sgcPivotGrid_ChartTable` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPivotGrid_ChartTable

**TsgcPivotChartTable** is the pivot as a chart table, the source of a pivot chart. It implements IsgcUITable and IsgcUIChartTable of sgcUICore, so a TsgcChartTableLink of sgcCharts plots it without sgcPivotGrid and sgcCharts using each other: PivotGrid, then TsgcPivotChartTable, then TsgcChartTableLink, then the chart view. It is an advanced feature, not part of the Community edition.

### Content

- The rows and columns of the pivot result (Engine.ResultTable), with the same text and values: one label column per row level, then one value column per column leaf and measure, named *<column path> | <measure caption>*. See Charts interop.
- With **RowTotals**, the grand total row last. Its first label column holds the GrandTotalCaption of the engine.
- With **ColumnTotals**, one grand total column per measure, named *<GrandTotalCaption> | <measure caption>*.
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

### Example

```pascal
uses
  Classes,
  sgcPivotGrid_VCL, sgcPivotGrid_ChartTable, sgcCharts_Chart,
  sgcCharts_TableLink, sgcCharts_VCL;

procedure LinkChartTable(aOwner: TComponent; aPivot: TsgcVCLPivotGrid;
  aView: TsgcVCLChart);
var
  oTable: TsgcPivotChartTable;
  oLink: TsgcChartTableLink;
begin
  oTable := TsgcPivotChartTable.Create(aOwner);
  oTable.Name := 'ChartTable';
  oTable.RowTotals := True;
  oTable.ColumnTotals := True;
  oTable.PivotGrid := aPivot;

  aView.Chart := TsgcChart.Create(aOwner);
  oLink := TsgcChartTableLink.Create(aOwner);
  oLink.SeriesKind := tlkBar;
  oLink.Chart := aView.Chart;
  oLink.Table := oTable;
end;
```

```cpp
#include "sgcPivotGrid_VCL.hpp"
#include "sgcPivotGrid_ChartTable.hpp"
#include "sgcCharts_Chart.hpp"
#include "sgcCharts_TableLink.hpp"
#include "sgcCharts_VCL.hpp"

void LinkChartTable(TComponent *Owner, TsgcVCLPivotGrid *Pivot, TsgcVCLChart *View)
{
  TsgcPivotChartTable *Table = new TsgcPivotChartTable(Owner);
  Table->Name = "ChartTable";
  Table->RowTotals = true;
  Table->PivotGrid = Pivot;

  View->Chart = new TsgcChart(Owner);
  TsgcChartTableLink *Link = new TsgcChartTableLink(Owner);
  Link->SeriesKind = tlkBar;
  Link->Chart = View->Chart;
  Link->Table = Table;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Engine: TsgcPivotEngine` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) | `__property TsgcPivotEngine * Engine;` | Public. The bound engine. Setting it binds an engine in code, without a grid, and clears PivotGrid. |
| `ChartSettings: IsgcUIChartSettings (read-only)` | [IsgcUIChartSettings](../types/IsgcUIChartSettings.md) | `__property _di_IsgcUIChartSettings ChartSettings /* read-only */;` | Public, read only. The registered chart settings provider, the link that plots the table, or nil. |
| `PivotGrid: TComponent` | `TComponent` | `__property TComponent * PivotGrid;` | The pivot grid whose engine is plotted, a TsgcVCLPivotGrid or a TsgcFMXPivotGrid. Unbound automatically when it is freed. |
| `RowTotals: Boolean` | `Boolean` | `__property bool RowTotals;` | Adds the grand total row. Default False. |
| `ColumnTotals: Boolean` | `Boolean` | `__property bool ColumnTotals;` | Adds one grand total column per measure. Default False. |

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

