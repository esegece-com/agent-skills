# TsgcHTMLComponent_Grid

unit: sgcHTML_Component_Grid
Edition: All-Access

Add `sgcHTML_Component_Grid` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Columns: TsgcHTMLGridColumns` | [TsgcHTMLGridColumns](../types/TsgcHTMLGridColumns.md) | `__property TsgcHTMLGridColumns * Columns;` |
| `Rows: TStringList` | `TStringList` | `__property TStringList * Rows;` |
| `EmptyText: string` | `string` | `__property UnicodeString EmptyText;` |
| `HeaderClass: string` | `string` | `__property UnicodeString HeaderClass;` |
| `Striped: Boolean` | `Boolean` | `__property bool Striped;` |
| `Bordered: Boolean` | `Boolean` | `__property bool Bordered;` |
| `Hover: Boolean` | `Boolean` | `__property bool Hover;` |
| `Responsive: Boolean` | `Boolean` | `__property bool Responsive;` |
| `Dark: Boolean` | `Boolean` | `__property bool Dark;` |
| `TableID: string` | `string` | `__property UnicodeString TableID;` |
| `CSSClass: string` | `string` | `__property UnicodeString CSSClass;` |
| `ShowSort: Boolean` | `Boolean` | `__property bool ShowSort;` |
| `ShowFilter: Boolean` | `Boolean` | `__property bool ShowFilter;` |
| `ShowExport: Boolean` | `Boolean` | `__property bool ShowExport;` |
| `ExportFileName: string` | `string` | `__property UnicodeString ExportFileName;` |
| `InlineEdit: Boolean` | `Boolean` | `__property bool InlineEdit;` |
| `EditMode: TsgcHTMLGridEditMode` | [TsgcHTMLGridEditMode](../types/TsgcHTMLGridEditMode.md) | `__property TsgcHTMLGridEditMode * EditMode;` |
| `GroupByColumn: string` | `string` | `__property UnicodeString GroupByColumn;` |
| `ShowGrouping: Boolean` | `Boolean` | `__property bool ShowGrouping;` |
| `ColumnReorder: Boolean` | `Boolean` | `__property bool ColumnReorder;` |
| `VirtualScroll: Boolean` | `Boolean` | `__property bool VirtualScroll;` |
| `VirtualScrollURL: string` | `string` | `__property UnicodeString VirtualScrollURL;` |
| `VisibleRows: Integer` | `Integer` | `__property int VisibleRows;` |
| `AIQueryEnabled: Boolean` | `Boolean` | `__property bool AIQueryEnabled;` |
| `AIQueryPlaceholder: string` | `string` | `__property UnicodeString AIQueryPlaceholder;` |
| `AIQueryButtonText: string` | `string` | `__property UnicodeString AIQueryButtonText;` |
| `AIQueryButtonStyle: TsgcHTMLButtonStyle` | [TsgcHTMLButtonStyle](../types/TsgcHTMLButtonStyle.md) | `__property TsgcHTMLButtonStyle * AIQueryButtonStyle;` |
| `ExportXLSX: Boolean` | `Boolean` | `__property bool ExportXLSX;` |
| `ExportURL: string` | `string` | `__property UnicodeString ExportURL;` |
| `ExportXLSXText: string` | `string` | `__property UnicodeString ExportXLSXText;` |
| `ExportSheetName: string` | `string` | `__property UnicodeString ExportSheetName;` |
| `ExportPDF: Boolean` | `Boolean` | `__property bool ExportPDF;` |
| `ExportPDFURL: string` | `string` | `__property UnicodeString ExportPDFURL;` |
| `TreeMode: Boolean` | `Boolean` | `__property bool TreeMode;` |
| `TreeIdField: string` | `string` | `__property UnicodeString TreeIdField;` |
| `TreeParentIdField: string` | `string` | `__property UnicodeString TreeParentIdField;` |
| `TreeExpandAll: Boolean` | `Boolean` | `__property bool TreeExpandAll;` |
| `MasterDetail: Boolean` | `Boolean` | `__property bool MasterDetail;` |
| `SavedViews: Boolean` | `Boolean` | `__property bool SavedViews;` |
| `PersistKey: string` | `string` | `__property UnicodeString PersistKey;` |
| `ShowColumnsMenu: Boolean` | `Boolean` | `__property bool ShowColumnsMenu;` |
| `ColumnsText: string` | `string` | `__property UnicodeString ColumnsText;` |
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
| `OnGetCellHTML: TsgcGridCellHTMLEvent` | [TsgcGridCellHTMLEvent](../types/TsgcGridCellHTMLEvent.md) | `__property TsgcGridCellHTMLEvent OnGetCellHTML;` |
| `OnAIQuery: TsgcGridAIQueryEvent` | [TsgcGridAIQueryEvent](../types/TsgcGridAIQueryEvent.md) | `__property TsgcGridAIQueryEvent OnAIQuery;` |
| `OnGetDetailHTML: TsgcGridDetailHTMLEvent` | [TsgcGridDetailHTMLEvent](../types/TsgcGridDetailHTMLEvent.md) | `__property TsgcGridDetailHTMLEvent OnGetDetailHTML;` |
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
procedure LoadFromDataSetTree(aDataSet: TDataSet; const aIdField, aParentIdField: string);
procedure ProcessAIQuery(const aQuery: string);
procedure SaveToXLSXStream(aStream: TStream);
procedure SaveToPDFStream(aStream: TStream);
```

C++Builder

```cpp
void __fastcall Clear();
void __fastcall AddRow(const array of string aValues);
void __fastcall LoadFromDataSet(TDataSet * aDataSet);
void __fastcall LoadFromDataSetTree(TDataSet * aDataSet, const UnicodeString aIdField, const UnicodeString aParentIdField);
void __fastcall ProcessAIQuery(const UnicodeString aQuery);
void __fastcall SaveToXLSXStream(TStream * aStream);
void __fastcall SaveToPDFStream(TStream * aStream);
```

