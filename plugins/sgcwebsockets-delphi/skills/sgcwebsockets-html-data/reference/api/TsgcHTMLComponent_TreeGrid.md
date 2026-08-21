# TsgcHTMLComponent_TreeGrid

unit: sgcHTML_Component_TreeGrid
Edition: All-Access

Add `sgcHTML_Component_TreeGrid` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Columns: TsgcHTMLTreeGridColumns` | [TsgcHTMLTreeGridColumns](../types/TsgcHTMLTreeGridColumns.md) | `__property TsgcHTMLTreeGridColumns * Columns;` |
| `Nodes: TsgcHTMLTreeGridNodes` | [TsgcHTMLTreeGridNodes](../types/TsgcHTMLTreeGridNodes.md) | `__property TsgcHTMLTreeGridNodes * Nodes;` |
| `TreeGridID: string` | `string` | `__property UnicodeString TreeGridID;` |
| `ExpandedByDefault: Boolean` | `Boolean` | `__property bool ExpandedByDefault;` |
| `IndentPixels: Integer` | `Integer` | `__property int IndentPixels;` |
| `Striped: Boolean` | `Boolean` | `__property bool Striped;` |
| `Bordered: Boolean` | `Boolean` | `__property bool Bordered;` |
| `Hover: Boolean` | `Boolean` | `__property bool Hover;` |
| `ShowRowLines: Boolean` | `Boolean` | `__property bool ShowRowLines;` |
| `Sortable: Boolean` | `Boolean` | `__property bool Sortable;` |
| `SortColumn: Integer` | `Integer` | `__property int SortColumn;` |
| `ExpandedIcon: string` | `string` | `__property UnicodeString ExpandedIcon;` |
| `CollapsedIcon: string` | `string` | `__property UnicodeString CollapsedIcon;` |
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
procedure Clear;
function AddNode(const aId, aParentId: string; const aValues: array of string): TsgcHTMLTreeGridNode;
procedure LoadFromDataSet(aDataSet: TDataSet; const aIdField, aParentIdField: string);
```

C++Builder

```cpp
void __fastcall Clear();
TsgcHTMLTreeGridNode * __fastcall AddNode(const UnicodeString aId, const UnicodeString aParentId, const array of string aValues);
void __fastcall LoadFromDataSet(TDataSet * aDataSet, const UnicodeString aIdField, const UnicodeString aParentIdField);
```

