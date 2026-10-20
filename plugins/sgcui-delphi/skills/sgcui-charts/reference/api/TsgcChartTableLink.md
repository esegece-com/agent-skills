# TsgcChartTableLink

unit: sgcCharts_TableLink

Add `sgcCharts_TableLink` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `SeriesCount: Integer (read-only)` | `Integer` | `__property int SeriesCount /* read-only */;` |
| `Series[Index: Integer]: TsgcChartSeries (read-only)` | [TsgcChartSeries](../types/TsgcChartSeries.md) | `__property TsgcChartSeries * Series[Index: Integer] /* read-only */;` |
| `Categories: TStrings (read-only)` | `TStrings` | `__property TStrings * Categories /* read-only */;` |
| `Chart: TsgcChart` | [TsgcChart](../types/TsgcChart.md) | `__property TsgcChart * Chart;` |
| `Table: TComponent` | `TComponent` | `__property TComponent * Table;` |
| `Active: Boolean` | `Boolean` | `__property bool Active;` |
| `SeriesKind: TsgcChartTableLinkKind` | [TsgcChartTableLinkKind](../types/TsgcChartTableLinkKind.md) | `__property TsgcChartTableLinkKind SeriesKind;` |
| `LabelColumns: Integer` | `Integer` | `__property int LabelColumns;` |
| `AxisX: string` | `string` | `__property UnicodeString AxisX;` |
| `SeriesBy: TsgcChartTableLinkSeriesBy` | [TsgcChartTableLinkSeriesBy](../types/TsgcChartTableLinkSeriesBy.md) | `__property TsgcChartTableLinkSeriesBy SeriesBy;` |
| `TopCount: Integer` | `Integer` | `__property int TopCount;` |
| `PieSeries: Integer` | `Integer` | `__property int PieSeries;` |
| `DataLabels: Boolean` | `Boolean` | `__property bool DataLabels;` |
| `DataLabelFormat: string` | `string` | `__property UnicodeString DataLabelFormat;` |
| `Groups: TsgcChartTableLinkGroups` | [TsgcChartTableLinkGroups](../types/TsgcChartTableLinkGroups.md) | `__property TsgcChartTableLinkGroups * Groups;` |
| `AxisY2: string` | `string` | `__property UnicodeString AxisY2;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnSeriesCreated: TsgcChartTableLinkSeriesEvent` | [TsgcChartTableLinkSeriesEvent](../types/TsgcChartTableLinkSeriesEvent.md) | `__property TsgcChartTableLinkSeriesEvent OnSeriesCreated;` |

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

