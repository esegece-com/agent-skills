# TsgcHTMLComponent_StatCard

unit: sgcHTML_Component_StatCard
Edition: All-Access

Add `sgcHTML_Component_StatCard` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `Value: string` | `string` | `__property UnicodeString Value;` |
| `Icon: string` | `string` | `__property UnicodeString Icon;` |
| `Trend: TsgcHTMLStatTrend` | [TsgcHTMLStatTrend](../types/TsgcHTMLStatTrend.md) | `__property TsgcHTMLStatTrend Trend;` |
| `TrendValue: string` | `string` | `__property UnicodeString TrendValue;` |
| `Color: TsgcHTMLStatColor` | [TsgcHTMLStatColor](../types/TsgcHTMLStatColor.md) | `__property TsgcHTMLStatColor Color;` |
| `CardID: string` | `string` | `__property UnicodeString CardID;` |
| `CSSClass: string` | `string` | `__property UnicodeString CSSClass;` |
| `FooterText: string` | `string` | `__property UnicodeString FooterText;` |
| `Gradient: TsgcHTMLStatGradient` | [TsgcHTMLStatGradient](../types/TsgcHTMLStatGradient.md) | `__property TsgcHTMLStatGradient Gradient;` |
| `GradientStartColor: string` | `string` | `__property UnicodeString GradientStartColor;` |
| `GradientEndColor: string` | `string` | `__property UnicodeString GradientEndColor;` |
| `GradientAngle: Integer` | `Integer` | `__property int GradientAngle;` |
| `GradientBorderRadius: string` | `string` | `__property UnicodeString GradientBorderRadius;` |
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
function GetInnerHTML: string;
class function Build(const aTitle, aValue: string; aColor: TsgcHTMLStatColor = scPrimary; aTrend: TsgcHTMLStatTrend = stNone; const aTrendValue: string = ''; const aCardID: string = ''; aGradient: TsgcHTMLStatGradient = sgNone): string;
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
UnicodeString __fastcall GetInnerHTML();
static UnicodeString __fastcall Build(const UnicodeString aTitle, const UnicodeString aValue, TsgcHTMLStatColor aColor = scPrimary, TsgcHTMLStatTrend aTrend = stNone, const UnicodeString aTrendValue = '', const UnicodeString aCardID = '', TsgcHTMLStatGradient aGradient = sgNone);
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```

