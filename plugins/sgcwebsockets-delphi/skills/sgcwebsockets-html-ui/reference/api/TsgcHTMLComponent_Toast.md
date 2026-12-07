# TsgcHTMLComponent_Toast

unit: sgcHTML_Component_Toast
Edition: All-Access

Add `sgcHTML_Component_Toast` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `Body: string` | `string` | `__property UnicodeString Body;` |
| `Timestamp: string` | `string` | `__property UnicodeString Timestamp;` |
| `Color: string` | `string` | `__property UnicodeString Color;` |
| `ColorStyle: TsgcHTMLColor` | [TsgcHTMLColor](../types/TsgcHTMLColor.md) | `__property TsgcHTMLColor ColorStyle;` |
| `ToastID: string` | `string` | `__property UnicodeString ToastID;` |
| `AutoHide: Boolean` | `Boolean` | `__property bool AutoHide;` |
| `Delay: Integer` | `Integer` | `__property int Delay;` |
| `Icon: string` | `string` | `__property UnicodeString Icon;` |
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
| `OnBodyClick: TsgcHTMLComponentResponseEvent` | [TsgcHTMLComponentResponseEvent](../types/TsgcHTMLComponentResponseEvent.md) | `__property TsgcHTMLComponentResponseEvent OnBodyClick;` |
| `OnClose: TsgcHTMLComponentResponseEvent` | [TsgcHTMLComponentResponseEvent](../types/TsgcHTMLComponentResponseEvent.md) | `__property TsgcHTMLComponentResponseEvent OnClose;` |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterRefresh;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |

## Methods

Delphi

```pascal
function ProcessBodyClick: string;
function ProcessClose: string;
class function Build(const aTitle, aBody: string; const aColor: string = ''; const aTimestamp: string = ''): string;
class function Build(const aTitle, aBody: string; aColor: TsgcHTMLColor; const aTimestamp: string = ''): string;
class function BuildContainer(const aToasts: string; const aPosition: string = 'top-0 end-0'): string;
class function BuildContainer(const aToasts: string; aPosition: TsgcHTMLToastPosition): string;
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
UnicodeString __fastcall ProcessBodyClick();
UnicodeString __fastcall ProcessClose();
static UnicodeString __fastcall Build(const UnicodeString aTitle, const UnicodeString aBody, const UnicodeString aColor = '', const UnicodeString aTimestamp = '');
static UnicodeString __fastcall Build(const UnicodeString aTitle, const UnicodeString aBody, TsgcHTMLColor aColor, const UnicodeString aTimestamp = '');
static UnicodeString __fastcall BuildContainer(const UnicodeString aToasts, const UnicodeString aPosition = 'top-0 end-0');
static UnicodeString __fastcall BuildContainer(const UnicodeString aToasts, TsgcHTMLToastPosition aPosition);
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```

