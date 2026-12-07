# TsgcHTMLComponent_CandlestickChart

unit: sgcHTML_Component_CandlestickChart
Edition: All-Access

Add `sgcHTML_Component_CandlestickChart` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Points: TsgcHTMLCandlestickPoints` | [TsgcHTMLCandlestickPoints](../types/TsgcHTMLCandlestickPoints.md) | `__property TsgcHTMLCandlestickPoints * Points;` |
| `Indicators: TsgcHTMLCandlestickIndicators` | [TsgcHTMLCandlestickIndicators](../types/TsgcHTMLCandlestickIndicators.md) | `__property TsgcHTMLCandlestickIndicators * Indicators;` |
| `Width: Integer` | `Integer` | `__property int Width;` |
| `Height: Integer` | `Integer` | `__property int Height;` |
| `UpColor: string` | `string` | `__property UnicodeString UpColor;` |
| `DownColor: string` | `string` | `__property UnicodeString DownColor;` |
| `WickColor: string` | `string` | `__property UnicodeString WickColor;` |
| `GridColor: string` | `string` | `__property UnicodeString GridColor;` |
| `AxisColor: string` | `string` | `__property UnicodeString AxisColor;` |
| `ShowVolume: Boolean` | `Boolean` | `__property bool ShowVolume;` |
| `ShowGrid: Boolean` | `Boolean` | `__property bool ShowGrid;` |
| `ShowAxis: Boolean` | `Boolean` | `__property bool ShowAxis;` |
| `ShowCrosshair: Boolean` | `Boolean` | `__property bool ShowCrosshair;` |
| `CandleStyle: TsgcHTMLCandlestickStyle` | [TsgcHTMLCandlestickStyle](../types/TsgcHTMLCandlestickStyle.md) | `__property TsgcHTMLCandlestickStyle CandleStyle;` |
| `CandleWidth: Integer` | `Integer` | `__property int CandleWidth;` |
| `MinValue: Double` | `Double` | `__property double MinValue;` |
| `MaxValue: Double` | `Double` | `__property double MaxValue;` |
| `AutoMin: Boolean` | `Boolean` | `__property bool AutoMin;` |
| `AutoMax: Boolean` | `Boolean` | `__property bool AutoMax;` |
| `GridLines: Integer` | `Integer` | `__property int GridLines;` |
| `FontSize: Integer` | `Integer` | `__property int FontSize;` |
| `Decimals: Integer` | `Integer` | `__property int Decimals;` |
| `ChartID: string` | `string` | `__property UnicodeString ChartID;` |
| `LiveMaxPoints: Integer` | `Integer` | `__property int LiveMaxPoints;` |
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
function AddPoint(const aLabel: string; aOpen, aHigh, aLow, aClose: Double; aVolume: Double = 0): TsgcHTMLCandlestickPoint;
procedure ClearData;
procedure LoadFromDataSet(aDataSet: TDataSet; const aDateField, aOpenField, aHighField, aLowField, aCloseField: string; const aVolumeField: string = '');
function GetLiveTickFragment(const aLabel: string; aOpen, aHigh, aLow, aClose, aVolume: Double; aReplaceLast: Boolean): string;
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
TsgcHTMLCandlestickPoint * __fastcall AddPoint(const UnicodeString aLabel, double aOpen, double aHigh, double aLow, double aClose, double aVolume = 0);
void __fastcall ClearData();
void __fastcall LoadFromDataSet(TDataSet * aDataSet, const UnicodeString aDateField, const UnicodeString aOpenField, const UnicodeString aHighField, const UnicodeString aLowField, const UnicodeString aCloseField, const UnicodeString aVolumeField = '');
UnicodeString __fastcall GetLiveTickFragment(const UnicodeString aLabel, double aOpen, double aHigh, double aLow, double aClose, double aVolume, bool aReplaceLast);
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```

