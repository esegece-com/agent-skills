# TsgcHTMLComponent_Gauge

unit: sgcHTML_Component_Gauge
Edition: All-Access

Add `sgcHTML_Component_Gauge` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Value: Double` | `Double` | `__property double Value;` |
| `MinValue: Double` | `Double` | `__property double MinValue;` |
| `MaxValue: Double` | `Double` | `__property double MaxValue;` |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `Unit_: string` | `string` | `__property UnicodeString Unit_;` |
| `GaugeID: string` | `string` | `__property UnicodeString GaugeID;` |
| `Width: Integer` | `Integer` | `__property int Width;` |
| `ColorLow: string` | `string` | `__property UnicodeString ColorLow;` |
| `ColorMid: string` | `string` | `__property UnicodeString ColorMid;` |
| `ColorHigh: string` | `string` | `__property UnicodeString ColorHigh;` |
| `ThresholdMid: Double` | `Double` | `__property double ThresholdMid;` |
| `ThresholdHigh: Double` | `Double` | `__property double ThresholdHigh;` |
| `ColorLowStyle: TsgcHTMLColor` | [TsgcHTMLColor](../types/TsgcHTMLColor.md) | `__property TsgcHTMLColor ColorLowStyle;` |
| `ColorMidStyle: TsgcHTMLColor` | [TsgcHTMLColor](../types/TsgcHTMLColor.md) | `__property TsgcHTMLColor ColorMidStyle;` |
| `ColorHighStyle: TsgcHTMLColor` | [TsgcHTMLColor](../types/TsgcHTMLColor.md) | `__property TsgcHTMLColor ColorHighStyle;` |
| `BackgroundArcColor: string` | `string` | `__property UnicodeString BackgroundArcColor;` |
| `BackgroundArcColorStyle: TsgcHTMLColor` | [TsgcHTMLColor](../types/TsgcHTMLColor.md) | `__property TsgcHTMLColor BackgroundArcColorStyle;` |
| `ArcStrokeWidth: Integer` | `Integer` | `__property int ArcStrokeWidth;` |
| `ValueFontSize: Integer` | `Integer` | `__property int ValueFontSize;` |
| `UnitFontSize: Integer` | `Integer` | `__property int UnitFontSize;` |
| `LabelFontSize: Integer` | `Integer` | `__property int LabelFontSize;` |
| `LabelColor: string` | `string` | `__property UnicodeString LabelColor;` |
| `LabelColorStyle: TsgcHTMLColor` | [TsgcHTMLColor](../types/TsgcHTMLColor.md) | `__property TsgcHTMLColor LabelColorStyle;` |
| `SvgViewBox: string` | `string` | `__property UnicodeString SvgViewBox;` |
| `ArcAngle: Integer` | `Integer` | `__property int ArcAngle;` |
| `ShowTicks: Boolean` | `Boolean` | `__property bool ShowTicks;` |
| `MajorTicks: Integer` | `Integer` | `__property int MajorTicks;` |
| `MinorTicks: Integer` | `Integer` | `__property int MinorTicks;` |
| `ShowTickLabels: Boolean` | `Boolean` | `__property bool ShowTickLabels;` |
| `TickColor: string` | `string` | `__property UnicodeString TickColor;` |
| `Ranges: TsgcHTMLInstrumentRanges` | [TsgcHTMLInstrumentRanges](../types/TsgcHTMLInstrumentRanges.md) | `__property TsgcHTMLInstrumentRanges * Ranges;` |
| `NeedleStyle: TsgcHTMLGaugeNeedleStyle` | [TsgcHTMLGaugeNeedleStyle](../types/TsgcHTMLGaugeNeedleStyle.md) | `__property TsgcHTMLGaugeNeedleStyle NeedleStyle;` |
| `NeedleColor: string` | `string` | `__property UnicodeString NeedleColor;` |
| `Animate: Boolean` | `Boolean` | `__property bool Animate;` |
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
function GetLiveValueFragment(aValue: Double): string;
class function Build(const aTitle: string; aValue, aMin, aMax: Double; const aUnit: string = ''; const aGaugeID: string = ''): string;
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
UnicodeString __fastcall GetLiveValueFragment(double aValue);
static UnicodeString __fastcall Build(const UnicodeString aTitle, double aValue, double aMin, double aMax, const UnicodeString aUnit = '', const UnicodeString aGaugeID = '');
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```

