# TsgcChartTableLink

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts
host: none (model, shared by every host)
delphi: TsgcChartTableLink (unit sgcCharts_TableLink)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `string AxisX { get; set; }` | `string` |
| `string AxisY2 { get; set; }` | `string` |
| `TsgcChartStrings Categories { get; }` | [TsgcChartStrings](../types/TsgcChartStrings.md) |
| `TsgcChart Chart { get; set; }` | `TsgcChart` |
| `string DataLabelFormat { get; set; }` | `string` |
| `bool DataLabels { get; set; }` | `bool` |
| `TsgcChartTableLinkGroups Groups { get; set; }` | [TsgcChartTableLinkGroups](../types/TsgcChartTableLinkGroups.md) |
| `int LabelColumns { get; set; }` | `int` |
| `TsgcChartTableLinkSeriesEvent OnSeriesCreated { get; set; }` | [TsgcChartTableLinkSeriesEvent](../types/TsgcChartTableLinkSeriesEvent.md) |
| `int PieSeries { get; set; }` | `int` |
| `TsgcChartTableLinkSeriesBy SeriesBy { get; set; }` | [TsgcChartTableLinkSeriesBy](../types/TsgcChartTableLinkSeriesBy.md) |
| `int SeriesCount { get; }` | `int` |
| `TsgcChartTableLinkKind SeriesKind { get; set; }` | [TsgcChartTableLinkKind](../types/TsgcChartTableLinkKind.md) |
| `object Table { get; set; }` | `object` |
| `int TopCount { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `bool DataCategories(TsgcChartAxis aAxis, TsgcChartStrings aList)` | `bool` |
| `void Dispose()` | `void` |
| `IsgcUITable GetTable()` | [IsgcUITable](../types/IsgcUITable.md) |
| `void LoadChartSettings(TsgcUIJSONNode aNode)` | `void` |
| `void Rebuild()` | `void` |
| `void SaveChartSettings(TsgcUIJSONWriter aWriter)` | `void` |
| `TsgcChartSeries Series(int Index)` | [TsgcChartSeries](../types/TsgcChartSeries.md) |
| `void SetTable(IsgcUITable aTable)` | `void` |

