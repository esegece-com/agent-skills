# TsgcHTMLComponent_Chart

kind: class
unit: sgcHTML_Component_Chart

## Properties

| Delphi | Type |
| --- | --- |
| `ChartType: TsgcHTMLChartType` | [TsgcHTMLChartType](./TsgcHTMLChartType.md) |
| `Labels: string` | `string` |
| `Datasets: TsgcHTMLChartDatasets` | [TsgcHTMLChartDatasets](./TsgcHTMLChartDatasets.md) |
| `ChartID: string` | `string` |
| `CSSWidth: string` | `string` |
| `CSSHeight: string` | `string` |
| `Title: string` | `string` |
| `ShowLegend: Boolean` | `Boolean` |
| `Responsive: Boolean` | `Boolean` |
| `CustomOptions: string` | `string` |
| `Stacked: Boolean` | `Boolean` |
| `PointRadius: Integer` | `Integer` |
| `Axes: TsgcHTMLChartAxes` | [TsgcHTMLChartAxes](./TsgcHTMLChartAxes.md) |
| `ShowDataLabels: Boolean` | `Boolean` |
| `DataLabelFormat: string` | `string` |
| `TooltipFormat: string` | `string` |
| `Theme: TsgcHTMLChartTheme` | [TsgcHTMLChartTheme](./TsgcHTMLChartTheme.md) |
| `ShowExportPNG: Boolean` | `Boolean` |
| `ExportPNGText: string` | `string` |
| `ExportFileName: string` | `string` |
| `ClickURL: string` | `string` |
| `ClickTarget: string` | `string` |
| `ClickSwap: string` | `string` |
| `LiveMaxPoints: Integer` | `Integer` |
| `WaterfallTotalText: string` | `string` |
| `ShowWaterfallTotal: Boolean` | `Boolean` |
| `BulletRanges: string` | `string` |
| `BulletMax: string` | `string` |
| `RadialMax: string` | `string` |
| `HTML: string (read-only)` | `string` |
| `ColumnWidthSet: Boolean (read-only)` | `Boolean` |
| `PageBuilder: TsgcHTMLPageBuilder` | [TsgcHTMLPageBuilder](./TsgcHTMLPageBuilder.md) |
| `Section: string` | `string` |
| `SectionTitle: string` | `string` |
| `SectionOrder: Integer` | `Integer` |
| `ColumnWidth: TsgcHTMLColWidth` | [TsgcHTMLColWidth](./TsgcHTMLColWidth.md) |
| `RowGroup: Integer` | `Integer` |
| `ComponentVisible: Boolean` | `Boolean` |
| `DataSource: TDataSource` | `TDataSource` |
| `DataAutoRefresh: Boolean` | `Boolean` |
| `HTMXEngine: TComponent` | `TComponent` |
| `ElementID: string` | `string` |
| `CSSClass: string` | `string` |
| `Style: string` | `string` |
| `Attributes: string` | `string` |
| `Slot: string` | `string` |
| `AriaLabel: string` | `string` |
| `AriaRole: string` | `string` |
| `AriaDescribedBy: string` | `string` |
| `Left` |  |
| `Top` |  |
| `Width` |  |
| `Height` |  |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |
| `Hint: string` | `string` |
| `ShowHint: Boolean` | `Boolean` |
| `PopupMenu` |  |
| `Version: String (read-only)` | `String` |

## Events

| Delphi | Type |
| --- | --- |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure AddLabel(const aLabel: string);
procedure AddDataset(const aLabel: string; const aData: array of Double; const aBorderColor: string = ''; const aBackgroundColor: string = ''; aFill: Boolean = False);
procedure ClearData;
procedure GetLabelList(aList: TStrings);
class function GetDefaultPalette: string;
procedure LoadFromDataSet(aDataSet: TDataSet; const aLabelField: string; const aValueFields: array of string);
function GetLiveAppendScript(const aLabel: string; const aValues: array of Double): string;
function GetLiveReplaceScript(const aLabels: string; aDatasetIndex: Integer; const aData: string): string;
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

