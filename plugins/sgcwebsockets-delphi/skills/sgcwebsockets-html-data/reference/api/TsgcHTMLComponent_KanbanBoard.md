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
| `Width` |  | `__property Width;` |
| `Height` |  | `__property Height;` |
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
function AddColumn(const aTitle: string; aColor: TsgcHTMLColor = hcPrimary) : TsgcHTMLKanbanColumn;
procedure LoadFromDataSet(aDataSet: TDataSet; const aGroupField, aTitleField: string; const aDescField: string = ''; const aAssigneeField: string = '');
```

C++Builder

```cpp
TsgcHTMLKanbanColumn * __fastcall AddColumn(const UnicodeString aTitle, TsgcHTMLColor * aColor = hcPrimary);
void __fastcall LoadFromDataSet(TDataSet * aDataSet, const UnicodeString aGroupField, const UnicodeString aTitleField, const UnicodeString aDescField = '', const UnicodeString aAssigneeField = '');
```

