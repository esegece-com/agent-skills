# TsgcHTMLComponent_KanbanBoard

unit: sgcHTML_Component_KanbanBoard
Edition: All-Access

Add `sgcHTML_Component_KanbanBoard` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Columns: TsgcHTMLKanbanColumns` | [TsgcHTMLKanbanColumns](../types/TsgcHTMLKanbanColumns.md) | `__property TsgcHTMLKanbanColumns * Columns;` |
| `BoardID: string` | `string` | `__property UnicodeString BoardID;` |
| `CSSHeight: string` | `string` | `__property UnicodeString CSSHeight;` |
| `DragEnabled: Boolean` | `Boolean` | `__property bool DragEnabled;` |
| `SortableJSPath: string` | `string` | `__property UnicodeString SortableJSPath;` |
| `DragUpdateURL: string` | `string` | `__property UnicodeString DragUpdateURL;` |
| `DragUpdateExtra: string` | `string` | `__property UnicodeString DragUpdateExtra;` |
| `IncludeCSS: Boolean` | `Boolean` | `__property bool IncludeCSS;` |
| `QuickAdd: Boolean` | `Boolean` | `__property bool QuickAdd;` |
| `QuickAddURL: string` | `string` | `__property UnicodeString QuickAddURL;` |
| `QuickAddText: string` | `string` | `__property UnicodeString QuickAddText;` |
| `EditURL: string` | `string` | `__property UnicodeString EditURL;` |
| `ShowAssigneeInitials: Boolean` | `Boolean` | `__property bool ShowAssigneeInitials;` |
| `Swimlanes: TsgcHTMLKanbanSwimlanes` | [TsgcHTMLKanbanSwimlanes](../types/TsgcHTMLKanbanSwimlanes.md) | `__property TsgcHTMLKanbanSwimlanes * Swimlanes;` |
| `SwimlaneOtherText: string` | `string` | `__property UnicodeString SwimlaneOtherText;` |
| `ShowCardCount: Boolean` | `Boolean` | `__property bool ShowCardCount;` |
| `CollapsibleColumns: Boolean` | `Boolean` | `__property bool CollapsibleColumns;` |
| `ShowSearch: Boolean` | `Boolean` | `__property bool ShowSearch;` |
| `SearchPlaceholder: string` | `string` | `__property UnicodeString SearchPlaceholder;` |
| `LiveSync: Boolean` | `Boolean` | `__property bool LiveSync;` |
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
function AddColumn(const aTitle: string; aColor: TsgcHTMLColor = hcPrimary) : TsgcHTMLKanbanColumn;
procedure LoadFromDataSet(aDataSet: TDataSet; const aGroupField, aTitleField: string; const aDescField: string = ''; const aAssigneeField: string = '');
function GetCardFragmentHTML(const aCardID: string): string;
function GetCardInsertFragmentHTML(const aCardID: string; aIndex: Integer = -1): string;
function GetCardMoveFragmentHTML(const aCardID, aTargetColumnID: string; aIndex: Integer = -1): string;
function GetCardRemoveFragmentHTML(const aCardID: string): string;
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

C++Builder

```cpp
TsgcHTMLKanbanColumn * __fastcall AddColumn(const UnicodeString aTitle, TsgcHTMLColor aColor = hcPrimary);
void __fastcall LoadFromDataSet(TDataSet * aDataSet, const UnicodeString aGroupField, const UnicodeString aTitleField, const UnicodeString aDescField = '', const UnicodeString aAssigneeField = '');
UnicodeString __fastcall GetCardFragmentHTML(const UnicodeString aCardID);
UnicodeString __fastcall GetCardInsertFragmentHTML(const UnicodeString aCardID, int aIndex = -1);
UnicodeString __fastcall GetCardMoveFragmentHTML(const UnicodeString aCardID, const UnicodeString aTargetColumnID, int aIndex = -1);
UnicodeString __fastcall GetCardRemoveFragmentHTML(const UnicodeString aCardID);
bool __fastcall DispatchComponentEvent(const UnicodeString aEvent, TStrings * const aParams, UnicodeString &aResponse);
bool __fastcall ServesComponentFiles();
long long __fastcall MaxComponentEventBody();
bool __fastcall DispatchComponentFile(TStrings * const aParams, int &aStatus, UnicodeString &aContentType, TStrings * const aHeaders, TStream * &aStream);
```

