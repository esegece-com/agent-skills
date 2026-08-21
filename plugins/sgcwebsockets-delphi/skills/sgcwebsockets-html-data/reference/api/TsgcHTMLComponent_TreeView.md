# TsgcHTMLComponent_TreeView

unit: sgcHTML_Component_TreeView
Edition: All-Access

Add `sgcHTML_Component_TreeView` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Nodes: TsgcHTMLTreeNodes` | [TsgcHTMLTreeNodes](../types/TsgcHTMLTreeNodes.md) | `__property TsgcHTMLTreeNodes * Nodes;` |
| `TreeID: string` | `string` | `__property UnicodeString TreeID;` |
| `ShowLines: Boolean` | `Boolean` | `__property bool ShowLines;` |
| `Selectable: Boolean` | `Boolean` | `__property bool Selectable;` |
| `LineColor: string` | `string` | `__property UnicodeString LineColor;` |
| `LineColorStyle: TsgcHTMLColor` | [TsgcHTMLColor](../types/TsgcHTMLColor.md) | `__property TsgcHTMLColor * LineColorStyle;` |
| `IndentSize: Integer` | `Integer` | `__property int IndentSize;` |
| `ExpandedIcon: string` | `string` | `__property UnicodeString ExpandedIcon;` |
| `CollapsedIcon: string` | `string` | `__property UnicodeString CollapsedIcon;` |
| `LeafIcon: string` | `string` | `__property UnicodeString LeafIcon;` |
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
procedure LoadFromDataSet(aDataSet: TDataSet; const aIDField, aParentIDField, aTextField: string);
```

C++Builder

```cpp
void __fastcall LoadFromDataSet(TDataSet * aDataSet, const UnicodeString aIDField, const UnicodeString aParentIDField, const UnicodeString aTextField);
```

