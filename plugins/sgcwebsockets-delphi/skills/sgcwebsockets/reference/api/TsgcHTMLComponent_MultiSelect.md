# TsgcHTMLComponent_MultiSelect

unit: sgcHTML_Component_MultiSelect
Edition: All-Access

Add `sgcHTML_Component_MultiSelect` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Options: TsgcHTMLMultiSelectOptions` | [TsgcHTMLMultiSelectOptions](../types/TsgcHTMLMultiSelectOptions.md) | `__property TsgcHTMLMultiSelectOptions * Options;` |
| `Placeholder: string` | `string` | `__property UnicodeString Placeholder;` |
| `SearchPlaceholder: string` | `string` | `__property UnicodeString SearchPlaceholder;` |
| `NoResultsText: string` | `string` | `__property UnicodeString NoResultsText;` |
| `FieldName: string` | `string` | `__property UnicodeString FieldName;` |
| `MaxSelections: Integer` | `Integer` | `__property int MaxSelections;` |
| `ShowSearch: Boolean` | `Boolean` | `__property bool ShowSearch;` |
| `Size: TsgcHTMLMultiSelectSize` | [TsgcHTMLMultiSelectSize](../types/TsgcHTMLMultiSelectSize.md) | `__property TsgcHTMLMultiSelectSize * Size;` |
| `MultiSelectID: string` | `string` | `__property UnicodeString MultiSelectID;` |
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
procedure AddOption(const aValue, aText: string; aSelected: Boolean = False);
procedure LoadFromDataSet(aDataSet: TDataSet; const aValueField, aTextField: string; const aSelectedField: string = '');
```

C++Builder

```cpp
void __fastcall AddOption(const UnicodeString aValue, const UnicodeString aText, bool aSelected = False);
void __fastcall LoadFromDataSet(TDataSet * aDataSet, const UnicodeString aValueField, const UnicodeString aTextField, const UnicodeString aSelectedField = '');
```

