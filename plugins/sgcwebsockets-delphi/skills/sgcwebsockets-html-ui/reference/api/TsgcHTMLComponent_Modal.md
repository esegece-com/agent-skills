# TsgcHTMLComponent_Modal

unit: sgcHTML_Component_Modal
Edition: All-Access

Add `sgcHTML_Component_Modal` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `Body: string` | `string` | `__property UnicodeString Body;` |
| `Footer: string` | `string` | `__property UnicodeString Footer;` |
| `ModalID: string` | `string` | `__property UnicodeString ModalID;` |
| `Size: TsgcHTMLModalSize` | [TsgcHTMLModalSize](../types/TsgcHTMLModalSize.md) | `__property TsgcHTMLModalSize Size;` |
| `Centered: Boolean` | `Boolean` | `__property bool Centered;` |
| `Scrollable: Boolean` | `Boolean` | `__property bool Scrollable;` |
| `StaticBackdrop: Boolean` | `Boolean` | `__property bool StaticBackdrop;` |
| `ShowClose: Boolean` | `Boolean` | `__property bool ShowClose;` |
| `CSSClass: string` | `string` | `__property UnicodeString CSSClass;` |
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
| `OnButtonClick: TsgcHTMLModalButtonClickEvent` | [TsgcHTMLModalButtonClickEvent](../types/TsgcHTMLModalButtonClickEvent.md) | `__property TsgcHTMLModalButtonClickEvent OnButtonClick;` |
| `OnClose: TsgcHTMLComponentResponseEvent` | [TsgcHTMLComponentResponseEvent](../types/TsgcHTMLComponentResponseEvent.md) | `__property TsgcHTMLComponentResponseEvent OnClose;` |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDataChanged;` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBeforeRefresh;` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnAfterRefresh;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |

## Methods

Delphi

```pascal
function ProcessButtonClick(aButtonIndex: Integer): string;
function ProcessClose: string;
procedure AddFooterButton(const aText: string; aStyle: TsgcHTMLButtonStyle; aCloseOnClick: Boolean = False);
class function Build(const aID, aTitle, aBody: string; const aFooter: string = ''; aSize: TsgcHTMLModalSize = msDefault): string;
class function Build(const aID, aTitle, aBody: string; aTriggerStyle: TsgcHTMLButtonStyle; aSize: TsgcHTMLModalSize = msDefault): string;
class function BuildTriggerButton(const aModalID, aText: string; const aBtnClass: string = 'btn btn-primary'): string;
class function BuildTriggerButton(const aModalID, aText: string; aStyle: TsgcHTMLButtonStyle): string;
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
UnicodeString __fastcall ProcessButtonClick(int aButtonIndex);
UnicodeString __fastcall ProcessClose();
void __fastcall AddFooterButton(const UnicodeString aText, TsgcHTMLButtonStyle aStyle, bool aCloseOnClick = False);
static UnicodeString __fastcall Build(const UnicodeString aID, const UnicodeString aTitle, const UnicodeString aBody, const UnicodeString aFooter = '', TsgcHTMLModalSize aSize = msDefault);
static UnicodeString __fastcall Build(const UnicodeString aID, const UnicodeString aTitle, const UnicodeString aBody, TsgcHTMLButtonStyle aTriggerStyle, TsgcHTMLModalSize aSize = msDefault);
static UnicodeString __fastcall BuildTriggerButton(const UnicodeString aModalID, const UnicodeString aText, const UnicodeString aBtnClass = 'btn btn-primary');
static UnicodeString __fastcall BuildTriggerButton(const UnicodeString aModalID, const UnicodeString aText, TsgcHTMLButtonStyle aStyle);
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```

