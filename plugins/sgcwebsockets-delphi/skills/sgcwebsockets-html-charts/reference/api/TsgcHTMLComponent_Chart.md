# TsgcHTMLComponent_Chart

unit: sgcHTML_Component_Chart
Edition: All-Access

Add `sgcHTML_Component_Chart` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `ChartType: TsgcHTMLChartType` | [TsgcHTMLChartType](../types/TsgcHTMLChartType.md) | `__property TsgcHTMLChartType ChartType;` |
| `Labels: string` | `string` | `__property UnicodeString Labels;` |
| `Datasets: TsgcHTMLChartDatasets` | [TsgcHTMLChartDatasets](../types/TsgcHTMLChartDatasets.md) | `__property TsgcHTMLChartDatasets * Datasets;` |
| `ChartID: string` | `string` | `__property UnicodeString ChartID;` |
| `CSSWidth: string` | `string` | `__property UnicodeString CSSWidth;` |
| `CSSHeight: string` | `string` | `__property UnicodeString CSSHeight;` |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `ShowLegend: Boolean` | `Boolean` | `__property bool ShowLegend;` |
| `Responsive: Boolean` | `Boolean` | `__property bool Responsive;` |
| `CustomOptions: string` | `string` | `__property UnicodeString CustomOptions;` |
| `Stacked: Boolean` | `Boolean` | `__property bool Stacked;` |
| `PointRadius: Integer` | `Integer` | `__property int PointRadius;` |
| `Axes: TsgcHTMLChartAxes` | [TsgcHTMLChartAxes](../types/TsgcHTMLChartAxes.md) | `__property TsgcHTMLChartAxes * Axes;` |
| `ShowDataLabels: Boolean` | `Boolean` | `__property bool ShowDataLabels;` |
| `DataLabelFormat: string` | `string` | `__property UnicodeString DataLabelFormat;` |
| `TooltipFormat: string` | `string` | `__property UnicodeString TooltipFormat;` |
| `Theme: TsgcHTMLChartTheme` | [TsgcHTMLChartTheme](../types/TsgcHTMLChartTheme.md) | `__property TsgcHTMLChartTheme Theme;` |
| `ShowExportPNG: Boolean` | `Boolean` | `__property bool ShowExportPNG;` |
| `ExportPNGText: string` | `string` | `__property UnicodeString ExportPNGText;` |
| `ExportFileName: string` | `string` | `__property UnicodeString ExportFileName;` |
| `ClickURL: string` | `string` | `__property UnicodeString ClickURL;` |
| `ClickTarget: string` | `string` | `__property UnicodeString ClickTarget;` |
| `ClickSwap: string` | `string` | `__property UnicodeString ClickSwap;` |
| `LiveMaxPoints: Integer` | `Integer` | `__property int LiveMaxPoints;` |
| `WaterfallTotalText: string` | `string` | `__property UnicodeString WaterfallTotalText;` |
| `ShowWaterfallTotal: Boolean` | `Boolean` | `__property bool ShowWaterfallTotal;` |
| `BulletRanges: string` | `string` | `__property UnicodeString BulletRanges;` |
| `BulletMax: string` | `string` | `__property UnicodeString BulletMax;` |
| `RadialMax: string` | `string` | `__property UnicodeString RadialMax;` |
| `HTML: string (read-only)` | `string` | `__property UnicodeString HTML /* read-only */;` |
| `ColumnWidthSet: Boolean (read-only)` | `Boolean` | `__property bool ColumnWidthSet /* read-only */;` |
| `PageBuilder: TsgcHTMLPageBuilder` | [TsgcHTMLPageBuilder](../types/TsgcHTMLPageBuilder.md) | `__property TsgcHTMLPageBuilder * PageBuilder;` |
| `Section: string` | `string` | `__property UnicodeString Section;` |
| `SectionTitle: string` | `string` | `__property UnicodeString SectionTitle;` |
| `SectionOrder: Integer` | `Integer` | `__property int SectionOrder;` |
| `ColumnWidth: TsgcHTMLColWidth` | [TsgcHTMLColWidth](../types/TsgcHTMLColWidth.md) | `__property TsgcHTMLColWidth ColumnWidth;` |
| `RowGroup: Integer` | `Integer` | `__property int RowGroup;` |
| `ComponentVisible: Boolean` | `Boolean` | `__property bool ComponentVisible;` |
| `DataSource: TDataSource` | `TDataSource` | `__property TDataSource * DataSource;` |
| `DataAutoRefresh: Boolean` | `Boolean` | `__property bool DataAutoRefresh;` |
| `HTMXEngine: TComponent` | `TComponent` | `__property TComponent * HTMXEngine;` |
| `ElementID: string` | `string` | `__property UnicodeString ElementID;` |
| `CSSClass: string` | `string` | `__property UnicodeString CSSClass;` |
| `Style: string` | `string` | `__property UnicodeString Style;` |
| `Attributes: string` | `string` | `__property UnicodeString Attributes;` |
| `Slot: string` | `string` | `__property UnicodeString Slot;` |
| `AriaLabel: string` | `string` | `__property UnicodeString AriaLabel;` |
| `AriaRole: string` | `string` | `__property UnicodeString AriaRole;` |
| `AriaDescribedBy: string` | `string` | `__property UnicodeString AriaDescribedBy;` |
| `Left` |  | `__property Left;` |
| `Top` |  | `__property Top;` |
| `Width` |  | `__property Width;` |
| `Height` |  | `__property Height;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterRefresh;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |

## Methods

Delphi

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

C++Builder

```cpp
void __fastcall AddLabel(const UnicodeString aLabel);
void __fastcall AddDataset(const UnicodeString aLabel, const double *aData, const NativeInt aData_High, const UnicodeString aBorderColor = '', const UnicodeString aBackgroundColor = '', bool aFill = False);
void __fastcall ClearData();
void __fastcall GetLabelList(TStrings * aList);
static UnicodeString __fastcall GetDefaultPalette();
void __fastcall LoadFromDataSet(TDataSet * aDataSet, const UnicodeString aLabelField, const UnicodeString *aValueFields, const NativeInt aValueFields_High);
UnicodeString __fastcall GetLiveAppendScript(const UnicodeString aLabel, const double *aValues, const NativeInt aValues_High);
UnicodeString __fastcall GetLiveReplaceScript(const UnicodeString aLabels, int aDatasetIndex, const UnicodeString aData);
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```

