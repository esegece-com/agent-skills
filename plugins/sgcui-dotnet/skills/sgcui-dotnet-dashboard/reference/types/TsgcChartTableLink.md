# TsgcChartTableLink

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts

## Properties

| Property | Type |
| --- | --- |
| `bool Active { get; set; }` | `bool` |
| `string AxisX { get; set; }` | `string` |
| `string AxisY2 { get; set; }` | `string` |
| `TsgcChartStrings Categories { get; }` | `TsgcChartStrings` |
| `TsgcChart Chart { get; set; }` | [TsgcChart](TsgcChart.md) |
| `string DataLabelFormat { get; set; }` | `string` |
| `bool DataLabels { get; set; }` | `bool` |
| `TsgcChartTableLinkGroups Groups { get; set; }` | `TsgcChartTableLinkGroups` |
| `int LabelColumns { get; set; }` | `int` |
| `TsgcChartTableLinkSeriesEvent OnSeriesCreated { get; set; }` | `TsgcChartTableLinkSeriesEvent` |
| `int PieSeries { get; set; }` | `int` |
| `TsgcChartTableLinkSeriesBy SeriesBy { get; set; }` | `TsgcChartTableLinkSeriesBy` |
| `int SeriesCount { get; }` | `int` |
| `TsgcChartTableLinkKind SeriesKind { get; set; }` | [TsgcChartTableLinkKind](TsgcChartTableLinkKind.md) |
| `object Table { get; set; }` | `object` |
| `int TopCount { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `bool DataCategories(TsgcChartAxis aAxis, TsgcChartStrings aList)` | `bool` |
| `void Dispose()` | `void` |
| `IsgcUITable GetTable()` | [IsgcUITable](IsgcUITable.md) |
| `void LoadChartSettings(TsgcUIJSONNode aNode)` | `void` |
| `void Rebuild()` | `void` |
| `void SaveChartSettings(TsgcUIJSONWriter aWriter)` | `void` |
| `TsgcChartSeries Series(int Index)` | `TsgcChartSeries` |
| `void SetTable(IsgcUITable aTable)` | `void` |

