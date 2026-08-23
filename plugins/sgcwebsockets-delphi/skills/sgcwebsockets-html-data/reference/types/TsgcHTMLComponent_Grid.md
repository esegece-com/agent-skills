# TsgcHTMLComponent_Grid

kind: class
unit: sgcHTML_Component_Grid

## Properties

| Delphi | Type |
| --- | --- |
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
| `HTML: string (read-only)` | `string` |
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
| `Left` |  |
| `Top` |  |
| `Width` |  |
| `Height` |  |
| `Align` |  |
| `Anchors` |  |
| `Constraints` |  |
| `Hint` |  |
| `ShowHint` |  |
| `PopupMenu` |  |
| `Version: String (read-only)` | `String` |

## Events

| Delphi | Type |
| --- | --- |
| `OnGetCellHTML: TsgcGridCellHTMLEvent` | [TsgcGridCellHTMLEvent](./TsgcGridCellHTMLEvent.md) |
| `OnAIQuery: TsgcGridAIQueryEvent` | [TsgcGridAIQueryEvent](./TsgcGridAIQueryEvent.md) |
| `OnGetDetailHTML: TsgcGridDetailHTMLEvent` | [TsgcGridDetailHTMLEvent](./TsgcGridDetailHTMLEvent.md) |
| `OnDataChanged: TNotifyEvent` | `TNotifyEvent` |
| `OnBeforeRefresh: TNotifyEvent` | `TNotifyEvent` |
| `OnAfterRefresh: TNotifyEvent` | `TNotifyEvent` |
| `OnClick: string` | `string` |
| `OnDblClick` |  |

## Methods

```pascal
procedure Clear;
procedure AddRow(const aValues: array of string);
procedure LoadFromDataSet(aDataSet: TDataSet);
procedure LoadFromDataSetTree(aDataSet: TDataSet; const aIdField, aParentIdField: string);
procedure ProcessAIQuery(const aQuery: string);
procedure SaveToXLSXStream(aStream: TStream);
procedure SaveToPDFStream(aStream: TStream);
```

