# TsgcChartEditorModel

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts

## Properties

| Property | Type |
| --- | --- |
| `int AxisCount { get; }` | `int` |
| `TsgcChart Chart { get; }` | `TsgcChart` |
| `bool ColumnTotals { get; set; }` | `bool` |
| `string DataLabelFormat { get; set; }` | `string` |
| `bool DataLabels { get; set; }` | `bool` |
| `int GroupCount { get; }` | `int` |
| `bool HasTotals { get; }` | `bool` |
| `TsgcChartLegendPosition LegendPosition { get; set; }` | [TsgcChartLegendPosition](TsgcChartLegendPosition.md) |
| `bool LegendVisible { get; set; }` | `bool` |
| `TsgcChartTableLink Link { get; }` | `TsgcChartTableLink` |
| `TsgcChartTableLinkKind LinkKind { get; set; }` | [TsgcChartTableLinkKind](TsgcChartTableLinkKind.md) |
| `int PieSeries { get; set; }` | `int` |
| `bool RowTotals { get; set; }` | `bool` |
| `TsgcChartTableLinkSeriesBy SeriesBy { get; set; }` | [TsgcChartTableLinkSeriesBy](TsgcChartTableLinkSeriesBy.md) |
| `int SeriesCount { get; }` | `int` |
| `string Subtitle { get; set; }` | `string` |
| `TsgcChartEditorTheme Theme { get; set; }` | [TsgcChartEditorTheme](TsgcChartEditorTheme.md) |
| `string Title { get; set; }` | `string` |
| `int TopCount { get; set; }` | `int` |

## Events

| Event | Handler |
| --- | --- |
| `OnSeriesReplaced` | [TsgcChartSeriesReplacedEvent](TsgcChartSeriesReplacedEvent.md) |

## Methods

| Method | Returns |
| --- | --- |
| `void Apply(TsgcChart aChart)` | `void` |
| `TsgcChartEditorAxis Axes(int Index)` | [TsgcChartEditorAxis](TsgcChartEditorAxis.md) |
| `void Clear()` | `void` |
| `void GetPieSeriesNames(TsgcChartTableLinkSeriesBy aSeriesBy, TsgcChartStrings aList)` | `void` |
| `TsgcChartEditorGroup Groups(int Index)` | [TsgcChartEditorGroup](TsgcChartEditorGroup.md) |
| `void Load(TsgcChart aChart)` | `void` |
| `void LoadLink(TsgcChartTableLink aLink)` | `void` |
| `TsgcChartEditorSeries Series(int Index)` | [TsgcChartEditorSeries](TsgcChartEditorSeries.md) |

