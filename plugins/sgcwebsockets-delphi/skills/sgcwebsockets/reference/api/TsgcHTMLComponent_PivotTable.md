# TsgcHTMLComponent_PivotTable

unit: sgcHTML_Component_PivotTable
Edition: All-Access

Add `sgcHTML_Component_PivotTable` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `DataFields: TStringList` | `TStringList` | `__property TStringList * DataFields;` |
| `Data: TStringList` | `TStringList` | `__property TStringList * Data;` |
| `RowFields: TsgcHTMLPivotFields` | [TsgcHTMLPivotFields](../types/TsgcHTMLPivotFields.md) | `__property TsgcHTMLPivotFields * RowFields;` |
| `ColumnFields: TsgcHTMLPivotFields` | [TsgcHTMLPivotFields](../types/TsgcHTMLPivotFields.md) | `__property TsgcHTMLPivotFields * ColumnFields;` |
| `Measures: TsgcHTMLPivotMeasures` | [TsgcHTMLPivotMeasures](../types/TsgcHTMLPivotMeasures.md) | `__property TsgcHTMLPivotMeasures * Measures;` |
| `Striped: Boolean` | `Boolean` | `__property bool Striped;` |
| `Bordered: Boolean` | `Boolean` | `__property bool Bordered;` |
| `Hover: Boolean` | `Boolean` | `__property bool Hover;` |
| `Compact: Boolean` | `Boolean` | `__property bool Compact;` |
| `EmptyCellText: string` | `string` | `__property UnicodeString EmptyCellText;` |
| `Caption: string` | `string` | `__property UnicodeString Caption;` |
| `TableID: string` | `string` | `__property UnicodeString TableID;` |
| `TotalText: string` | `string` | `__property UnicodeString TotalText;` |
| `ShowRowTotals: Boolean` | `Boolean` | `__property bool ShowRowTotals;` |
| `ShowColumnTotals: Boolean` | `Boolean` | `__property bool ShowColumnTotals;` |
| `ShowGrandTotal: Boolean` | `Boolean` | `__property bool ShowGrandTotal;` |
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
procedure AddRow(const aValues: array of string);
procedure LoadFromDataSet(aDataSet: TDataSet);
```

C++Builder

```cpp
void __fastcall Clear();
void __fastcall AddRow(const array of string aValues);
void __fastcall LoadFromDataSet(TDataSet * aDataSet);
```

