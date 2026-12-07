# TsgcChartTableLink

unit: sgcCharts_TableLink

Add `sgcCharts_TableLink` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_TableLink

Links a whole table that implements the `IsgcUITable` interface of sgcUICore (unit `sgcUICore_Table`) to a chart: one series per value column, and the label columns as the categories of the X axis. The table is typically the result of a pivot (a TsgcPivotEngine or a pivot grid of sgcPivotGrid) or the data of an sgcGrid grid. The link does not depend on the product that owns the table, and it is part of every edition.

Where TsgcChartDataSource_Table feeds one series from chosen columns, TsgcChartTableLink creates and maintains the series itself. When the columns of the table change, for example when a pivot gets a new column member, the link adds, removes and renames nothing by hand: it rebuilds the series to match.

### How the table is plotted

- **Label columns** are the leading columns of the table. With **LabelColumns** = -1, the default, they are the leading columns whose first non-null value is a text and, when the table implements IsgcUIChartTable and has groups, also the leading columns that belong to no group, even when their cells are empty. A LabelColumns of 0 or more wins over the detection. The category text of a row is the TableText of its label columns joined with `/`, empty trailing parts dropped, for example `Europe / Spain`.
- **Value columns** are every other column. Each one gets a series of the kind **SeriesKind**, titled with its TableColName, so the legend shows the column names.
- Row r is plotted at X = r, and a value that is null or not a number gives no point.
- The categories go to the axis named **AxisX**, or, when AxisX is empty, to the X axis of the series (the first bottom axis). That axis becomes a category axis. Its own **Categories** property, when filled, still wins.
- A pivot result has no subtotal or grand total rows, so totals are not plotted. A TsgcPivotChartTable adds the grand totals on request.

### Chart types and shaping

These members are part of the Registered editions (SGC_CHARTS_ADVANCED). The link itself and its four basic types are part of every edition.

- **tlkStackedBar100** stacks every value as its share of its category, the value axis from 0 to 100 with the label format `0"%"`. The axis gets its own settings back when the kind changes.
- **tlkPie** and **tlkDonut** build one pie series from the series **PieSeries**: one slice per category. Values that are empty, 0 or negative are skipped.
- **tlkCombo** gives every group of value columns its own kind and axis from **Groups**. The group of a column is its ChartGroupName when the table implements IsgcUIChartTable (a measure of a pivot), else the column name. A group with SecondaryAxis goes on the axis named **AxisY2** or, when it is empty, on a right axis named TableLinkY2 that the link adds and removes. By rows, Combo acts as tlkBar.
- **SeriesBy** = tlsRows makes one series per row, and the value column names become the categories.
- **TopCount** keeps the categories with the largest sum of the absolute values plotted, in table order. Totals are not ranked and are always kept.
- **DataLabels** adds one text annotation per point, the cell text or the value formatted with **DataLabelFormat**, up to 300 labels. Your own annotations are untouched. A pie shows its slice labels.
- With a table that implements IsgcUIChartTable, the grand total columns are left out of the stacked, 100%, pie and donut kinds, and the grand total rows out of pie and donut.

### Chart settings

The link implements IsgcUIChartSettings. **SaveChartSettings** writes one JSON object: kind, seriesBy, topCount, pieSeries, dataLabels, dataLabelFormat, groups, the chart title and subtitle, the legend, the axis titles, the theme and the series colours. **LoadChartSettings** applies it. A link that plots a TsgcPivotChartTable registers itself in the table, so the pivot layout saves these settings in its `charts` member. The chart designer edits them at runtime.

### Live updates

The link registers a listener on the table. A notification with a new TableVersion rebuilds the series in the main thread: at once when it is raised in the main thread, otherwise queued (TThread.Queue from Delphi 2010, TThread.Synchronize before). Console applications and services must call CheckSynchronize. A rebuild matches the existing series by title, so their colour and every other setting survive; the series of a removed column are freed and a new column gets a new series. Changing **SeriesKind** between a bar kind and a line or area kind recreates the series and keeps Color, Visible and ShowInLegend. Nothing is built at design time, and while the form loads the build waits for Loaded.

### Lifetime

A **Table** component and the **Chart** are unbound automatically when they are freed; when the Chart goes, the series stay alive without a chart. A table bound with **SetTable** must be unbound with `SetTable(nil)` before it is freed. Before Delphi 2010, do not free the link while another thread changes the table.

### Example

```pascal
uses
  Classes, Forms,
  sgcPivotGrid_VCL, sgcCharts_Chart, sgcCharts_TableLink, sgcCharts_VCL;

type
  TForm1 = class(TForm)
    PivotGrid1: TsgcVCLPivotGrid;
    ChartView1: TsgcVCLChart;
  private
    FLink: TsgcChartTableLink;
    procedure DoSeriesCreated(Sender: TObject; aSeries: TsgcChartSeries);
  public
    procedure LinkChart;
  end;

procedure TForm1.DoSeriesCreated(Sender: TObject; aSeries: TsgcChartSeries);
begin
  aSeries.ShowInLegend := True;
end;

procedure TForm1.LinkChart;
begin
  ChartView1.Chart := TsgcChart.Create(Self);
  FLink := TsgcChartTableLink.Create(Self);
  FLink.OnSeriesCreated := DoSeriesCreated;
  FLink.SeriesKind := tlkStackedBar;
  FLink.Chart := ChartView1.Chart;
  // one stacked bar per row of the pivot, one series per column member
  FLink.Table := PivotGrid1;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `SeriesCount: Integer (read-only)` | `Integer` | `__property int SeriesCount /* read-only */;` | Public, read only. The series created by the link, owned by it. |
| `Series[Index: Integer]: TsgcChartSeries (read-only)` | [TsgcChartSeries](../types/TsgcChartSeries.md) | `__property TsgcChartSeries * Series[Index: Integer] /* read-only */;` | Public, read only. The series created by the link, owned by it. |
| `Categories: TStrings (read-only)` | `TStrings` | `__property TStrings * Categories /* read-only */;` | Public, read only. The category texts of the last build. |
| `Chart: TsgcChart` | [TsgcChart](../types/TsgcChart.md) | `__property TsgcChart * Chart;` | The chart that receives the series. |
| `Table: TComponent` | `TComponent` | `__property TComponent * Table;` | A component that implements `IsgcUITable`, such as a pivot grid or an sgcGrid grid. Assigning a component that does not implement it raises an exception. |
| `Active: Boolean` | `Boolean` | `__property bool Active;` | True by default. False removes the listener and frees the series. |
| `SeriesKind: TsgcChartTableLinkKind` | [TsgcChartTableLinkKind](../types/TsgcChartTableLinkKind.md) | `__property TsgcChartTableLinkKind SeriesKind;` | tlkBar (grouped bars, the default), tlkStackedBar, tlkLine or tlkArea. Registered editions add tlkStackedBar100, tlkPie, tlkDonut and tlkCombo. |
| `LabelColumns: Integer` | `Integer` | `__property int LabelColumns;` | The number of leading label columns, -1 (the default) detects them. A value of 0 or more always wins. |
| `AxisX: string` | `string` | `__property UnicodeString AxisX;` | Name of the axis that receives the categories, empty for the X axis of the series. |
| `SeriesBy: TsgcChartTableLinkSeriesBy` | [TsgcChartTableLinkSeriesBy](../types/TsgcChartTableLinkSeriesBy.md) | `__property TsgcChartTableLinkSeriesBy SeriesBy;` | tlsColumns (the default), one series per value column, or tlsRows, one series per row. Registered editions. |
| `TopCount: Integer` | `Integer` | `__property int TopCount;` | Keeps this many categories, 0 (the default) keeps all. Registered editions. |
| `PieSeries: Integer` | `Integer` | `__property int PieSeries;` | The series a pie or donut plots, 0 by default. Registered editions. |
| `DataLabels: Boolean` | `Boolean` | `__property bool DataLabels;` | Shows the value of every point. Default False. Registered editions. |
| `DataLabelFormat: string` | `string` | `__property UnicodeString DataLabelFormat;` | FormatFloat format of the data labels, empty for the cell text. Registered editions. |
| `Groups: TsgcChartTableLinkGroups` | [TsgcChartTableLinkGroups](../types/TsgcChartTableLinkGroups.md) | `__property TsgcChartTableLinkGroups * Groups;` | The kind (tlkBar, tlkStackedBar, tlkLine or tlkArea) and SecondaryAxis of each group of a combo chart, found by Name, case-insensitively. Registered editions. |
| `AxisY2: string` | `string` | `__property UnicodeString AxisY2;` | Name of the axis of the secondary series, empty for an axis the link adds. Registered editions. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnSeriesCreated: TsgcChartTableLinkSeriesEvent` | [TsgcChartTableLinkSeriesEvent](../types/TsgcChartTableLinkSeriesEvent.md) | `__property TsgcChartTableLinkSeriesEvent OnSeriesCreated;` | (Sender, aSeries): raised for each new series, the place to set its colour, marker or line width. Series that survive a rebuild are not raised again. |

## Methods

Delphi

```pascal
procedure SetTable(const aTable: IsgcUITable);
function GetTable: IsgcUITable;
procedure Rebuild;
function DataCategories(aAxis: TsgcChartAxis; aList: TStrings): Boolean;
procedure SaveChartSettings(aWriter: TsgcUIJSONWriter);
procedure LoadChartSettings(aNode: TsgcUIJSONNode);
```

C++Builder

```cpp
void __fastcall SetTable(const _di_IsgcUITable aTable);
_di_IsgcUITable __fastcall GetTable();
void __fastcall Rebuild();
bool __fastcall DataCategories(TsgcChartAxis * aAxis, TStrings * aList);
void __fastcall SaveChartSettings(TsgcUIJSONWriter * aWriter);
void __fastcall LoadChartSettings(TsgcUIJSONNode * aNode);
```

| Methods | Description |
| --- | --- |
| `SetTable` | Binds any object that implements `IsgcUITable`, for example a TsgcPivotEngine without a grid or the **Data** model of an sgcGrid grid. nil unbinds. |
| `GetTable` | Returns the bound table, nil when none is bound. |
| `Rebuild` | Rebuilds the series now, even when TableVersion did not change. |
| `SaveChartSettings` | Writes or applies the link and chart settings as one JSON object (IsgcUIChartSettings). Registered editions. |
| `LoadChartSettings` | Writes or applies the link and chart settings as one JSON object (IsgcUIChartSettings). Registered editions. |

## Method details

### SetTable

Binds any object that implements `IsgcUITable`, for example a TsgcPivotEngine without a grid or the **Data** model of an sgcGrid grid. nil unbinds.

```pascal
procedure SetTable(const aTable: IsgcUITable);
```

```cpp
void __fastcall SetTable(const _di_IsgcUITable aTable);
```

### GetTable

Returns the bound table, nil when none is bound.

```pascal
function GetTable: IsgcUITable;
```

```cpp
_di_IsgcUITable __fastcall GetTable();
```

### Rebuild

Rebuilds the series now, even when TableVersion did not change.

```pascal
procedure Rebuild;
```

```cpp
void __fastcall Rebuild();
```

### SaveChartSettings

Writes or applies the link and chart settings as one JSON object (IsgcUIChartSettings). Registered editions.

```pascal
procedure SaveChartSettings(aWriter: TsgcUIJSONWriter);
```

```cpp
void __fastcall SaveChartSettings(TsgcUIJSONWriter * aWriter);
```

### LoadChartSettings

Writes or applies the link and chart settings as one JSON object (IsgcUIChartSettings). Registered editions.

```pascal
procedure LoadChartSettings(aNode: TsgcUIJSONNode);
```

```cpp
void __fastcall LoadChartSettings(TsgcUIJSONNode * aNode);
```

