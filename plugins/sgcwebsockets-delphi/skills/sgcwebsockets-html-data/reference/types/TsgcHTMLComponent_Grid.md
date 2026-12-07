# TsgcHTMLComponent_Grid

kind: class
unit: sgcHTML_Component_Grid

## Properties

| Delphi | Type |
| --- | --- |
| `QueryState: TsgcHTMLAIQueryState (read-only)` | [TsgcHTMLAIQueryState](./TsgcHTMLAIQueryState.md) |
| `AIProposals: TsgcHTMLAIProposals (read-only)` | [TsgcHTMLAIProposals](./TsgcHTMLAIProposals.md) |
| `FilterValues: TStringList` | `TStringList` |
| `RowFilter: TsgcHTMLGridRowFilterEvent` | [TsgcHTMLGridRowFilterEvent](./TsgcHTMLGridRowFilterEvent.md) |
| `Columns: TsgcHTMLGridColumns` | [TsgcHTMLGridColumns](./TsgcHTMLGridColumns.md) |
| `Rows: TStringList` | `TStringList` |
| `EmptyText: string` | `string` |
| `HeaderClass: string` | `string` |
| `Striped: Boolean` | `Boolean` |
| `Bordered: Boolean` | `Boolean` |
| `Hover: Boolean` | `Boolean` |
| `Responsive: Boolean` | `Boolean` |
| `Dark: Boolean` | `Boolean` |
| `TableID: string` | `string` |
| `CSSClass: string` | `string` |
| `ShowSort: Boolean` | `Boolean` |
| `ShowFilter: Boolean` | `Boolean` |
| `ShowExport: Boolean` | `Boolean` |
| `ExportFileName: string` | `string` |
| `InlineEdit: Boolean` | `Boolean` |
| `EditMode: TsgcHTMLGridEditMode` | [TsgcHTMLGridEditMode](./TsgcHTMLGridEditMode.md) |
| `GroupByColumn: string` | `string` |
| `ShowGrouping: Boolean` | `Boolean` |
| `ColumnReorder: Boolean` | `Boolean` |
| `VirtualScroll: Boolean` | `Boolean` |
| `VirtualScrollURL: string` | `string` |
| `VisibleRows: Integer` | `Integer` |
| `AIQueryEnabled: Boolean` | `Boolean` |
| `AIQueryPlaceholder: string` | `string` |
| `AIQueryButtonText: string` | `string` |
| `AIQueryButtonStyle: TsgcHTMLButtonStyle` | [TsgcHTMLButtonStyle](./TsgcHTMLButtonStyle.md) |
| `AIAssistant: TsgcHTMLAIAssistant` | [TsgcHTMLAIAssistant](./TsgcHTMLAIAssistant.md) |
| `AIPersistState: Boolean` | `Boolean` |
| `ExportXLSX: Boolean` | `Boolean` |
| `ExportURL: string` | `string` |
| `ExportXLSXText: string` | `string` |
| `ExportSheetName: string` | `string` |
| `ExportPDF: Boolean` | `Boolean` |
| `ExportPDFURL: string` | `string` |
| `TreeMode: Boolean` | `Boolean` |
| `TreeIdField: string` | `string` |
| `TreeParentIdField: string` | `string` |
| `TreeExpandAll: Boolean` | `Boolean` |
| `MasterDetail: Boolean` | `Boolean` |
| `SavedViews: Boolean` | `Boolean` |
| `PersistKey: string` | `string` |
| `ShowColumnsMenu: Boolean` | `Boolean` |
| `ColumnsText: string` | `string` |
| `PageSize: Integer` | `Integer` |
| `PagingURL: string` | `string` |
| `TotalRows: Integer` | `Integer` |
| `CurrentPage: Integer` | `Integer` |
| `ShowPager: Boolean` | `Boolean` |
| `MultiSort: Boolean` | `Boolean` |
| `ColumnResize: Boolean` | `Boolean` |
| `SelectionMode: TsgcHTMLGridSelectionMode` | [TsgcHTMLGridSelectionMode](./TsgcHTMLGridSelectionMode.md) |
| `KeyField: string` | `string` |
| `BulkActions: TsgcHTMLGridBulkActions` | [TsgcHTMLGridBulkActions](./TsgcHTMLGridBulkActions.md) |
| `BulkActionURL: string` | `string` |
| `FormatRules: TsgcHTMLGridFormatRules` | [TsgcHTMLGridFormatRules](./TsgcHTMLGridFormatRules.md) |
| `FooterValues: TStringList` | `TStringList` |
| `KeyboardNavigation: Boolean` | `Boolean` |
| `LiveRows: Boolean` | `Boolean` |
| `SortMode: TsgcHTMLGridSortMode` | [TsgcHTMLGridSortMode](./TsgcHTMLGridSortMode.md) |
| `SortURL: string` | `string` |
| `SortField: string` | `string` |
| `SortDescending: Boolean` | `Boolean` |
| `HTMXTarget: string` | `string` |
| `HTMXInclude: string` | `string` |
| `ServerFilter: Boolean` | `Boolean` |
| `CellSelection: Boolean` | `Boolean` |
| `AllowPaste: Boolean` | `Boolean` |
| `RowContextMenu: TsgcHTMLComponent_ContextMenu` | [TsgcHTMLComponent_ContextMenu](./TsgcHTMLComponent_ContextMenu.md) |
| `AllowImport: Boolean` | `Boolean` |
| `ImportMaxSize: Integer` | `Integer` |
| `ImportHasHeader: Boolean` | `Boolean` |
| `HTML: string (read-only)` | `string` |
| `ColumnWidthSet: Boolean (read-only)` | `Boolean` |
| `PageBuilder: TsgcHTMLPageBuilder` | [TsgcHTMLPageBuilder](./TsgcHTMLPageBuilder.md) |
| `Section: string` | `string` |
| `SectionTitle: string` | `string` |
| `SectionOrder: Integer` | `Integer` |
| `ColumnWidth: TsgcHTMLColWidth` | [TsgcHTMLColWidth](./TsgcHTMLColWidth.md) |
| `RowGroup: Integer` | `Integer` |
| `ComponentVisible: Boolean` | `Boolean` |
| `DataSource: TDataSource` | `TDataSource` |
| `DataAutoRefresh: Boolean` | `Boolean` |
| `HTMXEngine: TComponent` | `TComponent` |
| `ElementID: string` | `string` |
| `Style: string` | `string` |
| `Attributes: string` | `string` |
| `Slot: string` | `string` |
| `AriaLabel: string` | `string` |
| `AriaRole: string` | `string` |
| `AriaDescribedBy: string` | `string` |
| `Left` |  |
| `Top` |  |
| `Width` |  |
| `Height` |  |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |
| `Hint: string` | `string` |
| `ShowHint: Boolean` | `Boolean` |
| `PopupMenu` |  |
| `Version: String (read-only)` | `String` |

## Events

| Delphi | Type |
| --- | --- |
| `OnGetCellHTML: TsgcGridCellHTMLEvent` | [TsgcGridCellHTMLEvent](./TsgcGridCellHTMLEvent.md) |
| `OnAIQuery: TsgcGridAIQueryEvent` | [TsgcGridAIQueryEvent](./TsgcGridAIQueryEvent.md) |
| `OnAIColumnValues: TsgcGridAIColumnValuesEvent` | [TsgcGridAIColumnValuesEvent](./TsgcGridAIColumnValuesEvent.md) |
| `OnGetDetailHTML: TsgcGridDetailHTMLEvent` | [TsgcGridDetailHTMLEvent](./TsgcGridDetailHTMLEvent.md) |
| `OnPaste: TsgcHTMLGridPasteEvent` | [TsgcHTMLGridPasteEvent](./TsgcHTMLGridPasteEvent.md) |
| `OnImport: TsgcHTMLGridImportEvent` | [TsgcHTMLGridImportEvent](./TsgcHTMLGridImportEvent.md) |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` |

## Methods

```pascal
procedure Clear;
procedure AddRow(const aValues: array of string);
procedure LoadFromDataSet(aDataSet: TDataSet);
procedure LoadFromDataSet(aDataSet: TDataSet; const aFieldNames: array of string);
procedure LoadFromDataSet(aDataSet: TDataSet; aMaxRows: Integer);
procedure LoadFromDataSetTree(aDataSet: TDataSet; const aIdField, aParentIdField: string);
procedure LoadFromDataSource;
procedure ProcessAIQuery(const aQuery: string);
procedure ClearAIQuery;
procedure RefreshRowFilter;
procedure LoadAIQueryState(const aJSON: string);
function GetAIColumns: TsgcHTMLAIColumns;
function ProcessAIColumnValues(const aColumnName: string): Boolean;
procedure AcceptAIColumnValue(aRowIndex: Integer);
procedure RejectAIColumnValue(aRowIndex: Integer);
procedure AcceptAIColumnValues;
procedure ClearAIColumnValues;
procedure SaveToXLSXStream(aStream: TStream);
procedure SaveToPDFStream(aStream: TStream);
function GetRowFragmentHTML(aRowIndex: Integer): string;
function GetRowInsertFragmentHTML(aRowIndex: Integer; aPosition: TsgcHTMLGridInsertPosition = gipBottom): string;
function GetRowDeleteFragmentHTML(const aKey: string): string;
class procedure ParseClipboardText(const aText: string; aRows: TStrings; aDelimiter: Char = #9);
class function DetectImportDelimiter(const aText: string): Char;
function DispatchComponentEvent(const aEvent: string; const aParams: TStrings; var aResponse: string): Boolean;
function ServesComponentFiles: Boolean;
function MaxComponentEventBody: Int64;
function DispatchComponentFile(const aParams: TStrings; var aStatus: Integer; var aContentType: string; const aHeaders: TStrings; var aStream: TStream): Boolean;
```

