# TsgcHTMLComponent_Splitter

unit: sgcHTML_Component_Splitter
Edition: All-Access

Add `sgcHTML_Component_Splitter` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Orientation: TsgcHTMLSplitterOrientation` | [TsgcHTMLSplitterOrientation](../types/TsgcHTMLSplitterOrientation.md) | `__property TsgcHTMLSplitterOrientation * Orientation;` |
| `InitialSplit: Integer` | `Integer` | `__property int InitialSplit;` |
| `MinSizeA: Integer` | `Integer` | `__property int MinSizeA;` |
| `MinSizeB: Integer` | `Integer` | `__property int MinSizeB;` |
| `GutterSize: Integer` | `Integer` | `__property int GutterSize;` |
| `CSSHeight: string` | `string` | `__property UnicodeString CSSHeight;` |
| `PersistKey: string` | `string` | `__property UnicodeString PersistKey;` |
| `SplitterID: string` | `string` | `__property UnicodeString SplitterID;` |
| `PaneAContent: TStrings` | `TStrings` | `__property TStrings * PaneAContent;` |
| `PaneBContent: TStrings` | `TStrings` | `__property TStrings * PaneBContent;` |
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
procedure AddPaneA(const aHTML: string);
procedure AddPaneB(const aHTML: string);
```

C++Builder

```cpp
void __fastcall AddPaneA(const UnicodeString aHTML);
void __fastcall AddPaneB(const UnicodeString aHTML);
```

