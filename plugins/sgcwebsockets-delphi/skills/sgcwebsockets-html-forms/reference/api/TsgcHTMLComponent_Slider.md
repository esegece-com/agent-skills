# TsgcHTMLComponent_Slider

unit: sgcHTML_Component_Slider
Edition: All-Access

Add `sgcHTML_Component_Slider` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Min: Integer` | `Integer` | `__property int Min;` |
| `Max: Integer` | `Integer` | `__property int Max;` |
| `Step: Integer` | `Integer` | `__property int Step;` |
| `Value: Integer` | `Integer` | `__property int Value;` |
| `ShowValue: Boolean` | `Boolean` | `__property bool ShowValue;` |
| `ShowMinMax: Boolean` | `Boolean` | `__property bool ShowMinMax;` |
| `LabelText: string` | `string` | `__property UnicodeString LabelText;` |
| `FieldName: string` | `string` | `__property UnicodeString FieldName;` |
| `Disabled: Boolean` | `Boolean` | `__property bool Disabled;` |
| `Color: string` | `string` | `__property UnicodeString Color;` |
| `ColorStyle: TsgcHTMLColor` | [TsgcHTMLColor](../types/TsgcHTMLColor.md) | `__property TsgcHTMLColor ColorStyle;` |
| `SliderID: string` | `string` | `__property UnicodeString SliderID;` |
| `Orientation: TsgcHTMLSliderOrientation` | [TsgcHTMLSliderOrientation](../types/TsgcHTMLSliderOrientation.md) | `__property TsgcHTMLSliderOrientation Orientation;` |
| `DualThumb: Boolean` | `Boolean` | `__property bool DualThumb;` |
| `ValueLow: Integer` | `Integer` | `__property int ValueLow;` |
| `ValueHigh: Integer` | `Integer` | `__property int ValueHigh;` |
| `PostURL: string` | `string` | `__property UnicodeString PostURL;` |
| `PostTarget: string` | `string` | `__property UnicodeString PostTarget;` |
| `WSSend: Boolean` | `Boolean` | `__property bool WSSend;` |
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
function GetLiveValueFragment(aValue: Integer): string;
function GetLiveValuesFragment(aValueLow, aValueHigh: Integer): string;
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
UnicodeString __fastcall GetLiveValueFragment(int aValue);
UnicodeString __fastcall GetLiveValuesFragment(int aValueLow, int aValueHigh);
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```

