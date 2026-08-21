# TsgcHTMLComponent_CandlestickChart

unit: sgcHTML_Component_CandlestickChart
Edition: All-Access

Add `sgcHTML_Component_CandlestickChart` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Points: TsgcHTMLCandlestickPoints` | [TsgcHTMLCandlestickPoints](../types/TsgcHTMLCandlestickPoints.md) | `__property TsgcHTMLCandlestickPoints * Points;` |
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
| `CandleWidth: Integer` | `Integer` | `__property int CandleWidth;` |
| `MinValue: Double` | `Double` | `__property double MinValue;` |
| `MaxValue: Double` | `Double` | `__property double MaxValue;` |
| `AutoMin: Boolean` | `Boolean` | `__property bool AutoMin;` |
| `AutoMax: Boolean` | `Boolean` | `__property bool AutoMax;` |
| `GridLines: Integer` | `Integer` | `__property int GridLines;` |
| `FontSize: Integer` | `Integer` | `__property int FontSize;` |
| `Decimals: Integer` | `Integer` | `__property int Decimals;` |
| `HTML: string (read-only)` | `string` | `__property UnicodeString HTML /* read-only */;` |
| `PageBuilder: TsgcHTMLPageBuilder` | [TsgcHTMLPageBuilder](../types/TsgcHTMLPageBuilder.md) | `__property TsgcHTMLPageBuilder * PageBuilder;` |
| `Section: string` | `string` | `__property UnicodeString Section;` |
| `SectionTitle: string` | `string` | `__property UnicodeString SectionTitle;` |
| `SectionOrder: Integer` | `Integer` | `__property int SectionOrder;` |
| `ColumnWidth: TsgcHTMLColWidth` | [TsgcHTMLColWidth](../types/TsgcHTMLColWidth.md) | `__property TsgcHTMLColWidth * ColumnWidth;` |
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
| `Left` |  | `__property Left;` |
| `Top` |  | `__property Top;` |
| `Align` |  | `__property Align;` |
| `Anchors` |  | `__property Anchors;` |
| `Constraints` |  | `__property Constraints;` |
| `Hint` |  | `__property Hint;` |
| `ShowHint` |  | `__property ShowHint;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Version: String (read-only)` | `String` | `__property UnicodeString Version /* read-only */;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterRefresh;` |
| `OnClick: string` | `string` | `__property UnicodeString OnClick;` |
| `OnDblClick` |  | `__property OnDblClick;` |

## Methods

Delphi

```pascal
function AddPoint(const aLabel: string; aOpen, aHigh, aLow, aClose: Double; aVolume: Double = 0): TsgcHTMLCandlestickPoint;
procedure ClearData;
procedure LoadFromDataSet(aDataSet: TDataSet; const aDateField, aOpenField, aHighField, aLowField, aCloseField: string; const aVolumeField: string = '');
```

C++Builder

```cpp
TsgcHTMLCandlestickPoint * __fastcall AddPoint(const UnicodeString aLabel, double aOpen, double aHigh, double aLow, double aClose, double aVolume = 0);
void __fastcall ClearData();
void __fastcall LoadFromDataSet(TDataSet * aDataSet, const UnicodeString aDateField, const UnicodeString aOpenField, const UnicodeString aHighField, const UnicodeString aLowField, const UnicodeString aCloseField, const UnicodeString aVolumeField = '');
```

