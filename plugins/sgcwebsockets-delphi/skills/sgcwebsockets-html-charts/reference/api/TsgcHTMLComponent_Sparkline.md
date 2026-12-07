# TsgcHTMLComponent_Sparkline

unit: sgcHTML_Component_Sparkline
Edition: All-Access

Add `sgcHTML_Component_Sparkline` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `ValueCount: Integer (read-only)` | `Integer` | `__property int ValueCount /* read-only */;` |
| `ValueItem[aIndex: Integer]: Double (read-only)` | `Double` | `__property double ValueItem[aIndex: Integer] /* read-only */;` |
| `Values: TStringList` | `TStringList` | `__property TStringList * Values;` |
| `ChartType: TsgcHTMLSparklineType` | [TsgcHTMLSparklineType](../types/TsgcHTMLSparklineType.md) | `__property TsgcHTMLSparklineType ChartType;` |
| `Width: Integer` | `Integer` | `__property int Width;` |
| `Height: Integer` | `Integer` | `__property int Height;` |
| `LineColor: string` | `string` | `__property UnicodeString LineColor;` |
| `FillColor: string` | `string` | `__property UnicodeString FillColor;` |
| `LineWidth: Integer` | `Integer` | `__property int LineWidth;` |
| `ShowLastPoint: Boolean` | `Boolean` | `__property bool ShowLastPoint;` |
| `ShowMinMax: Boolean` | `Boolean` | `__property bool ShowMinMax;` |
| `Min: Double` | `Double` | `__property double Min;` |
| `Max: Double` | `Double` | `__property double Max;` |
| `AutoMin: Boolean` | `Boolean` | `__property bool AutoMin;` |
| `AutoMax: Boolean` | `Boolean` | `__property bool AutoMax;` |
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
procedure AddValue(aValue: Double);
procedure SetData(const aValues: array of Double);
procedure ClearData;
procedure LoadFromDataSet(aDataSet: TDataSet; const aValueField: string);
class function Build(const aValues: array of Double; aChartType: TsgcHTMLSparklineType = slLine; const aLineColor: string = ''): string;
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
void __fastcall AddValue(double aValue);
void __fastcall SetData(const double *aValues, const NativeInt aValues_High);
void __fastcall ClearData();
void __fastcall LoadFromDataSet(TDataSet * aDataSet, const UnicodeString aValueField);
static UnicodeString __fastcall Build(const double *aValues, const NativeInt aValues_High, TsgcHTMLSparklineType aChartType = slLine, const UnicodeString aLineColor = '');
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```

