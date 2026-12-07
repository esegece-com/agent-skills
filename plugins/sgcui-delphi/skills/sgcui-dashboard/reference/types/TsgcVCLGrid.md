# TsgcVCLGrid

kind: class
unit: sgcGrid_VCL

## Properties

| Delphi | Type |
| --- | --- |
| `Sheets: TsgcGridWorkbook (read-only)` | [TsgcGridWorkbook](./TsgcGridWorkbook.md) |
| `ActiveSheet: Integer` | `Integer` |
| `SheetCount: Integer (read-only)` | `Integer` |
| `Data: TsgcGridData (read-only)` | [TsgcGridData](./TsgcGridData.md) |
| `Renderer: TsgcGridRenderer (read-only)` | [TsgcGridRenderer](./TsgcGridRenderer.md) |
| `Lines: TsgcGridLineView (read-only)` | [TsgcGridLineView](./TsgcGridLineView.md) |
| `TopRow: Integer` | `Integer` |
| `FocusedLine: Integer` | `Integer` |
| `ScrollX: Integer` | `Integer` |
| `SelectedRow: Integer` | `Integer` |
| `SelectedCol: Integer` | `Integer` |
| `SelectedKey: string (read-only)` | `string` |
| `FindText: string` | `string` |
| `CellImages: TsgcGridImageList (read-only)` | [TsgcGridImageList](./TsgcGridImageList.md) |
| `Selection: TsgcGridSelection (read-only)` | [TsgcGridSelection](./TsgcGridSelection.md) |
| `SelectedRowCount: Integer (read-only)` | `Integer` |
| `RowSelected[aRow: Integer]: Boolean` | `Boolean` |
| `EditorActive: Boolean (read-only)` | `Boolean` |
| `Editor: TWinControl (read-only)` | `TWinControl` |
| `EditRow: Integer (read-only)` | `Integer` |
| `EditCol: Integer (read-only)` | `Integer` |
| `Align` |  |
| `Anchors: TAnchors` | `TAnchors` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` |
| `Enabled: Boolean` | `Boolean` |
| `PopupMenu` |  |
| `ShowHint: Boolean` | `Boolean` |
| `ParentShowHint: Boolean` | `Boolean` |
| `TabOrder: TTabOrder` | `TTabOrder` |
| `TabStop: Boolean` | `Boolean` |
| `Visible: Boolean` | `Boolean` |
| `Hint: string` | `string` |
| `DragCursor: TCursor` | `TCursor` |
| `DragKind: TDragKind` | `TDragKind` |
| `DragMode: TDragMode` | `TDragMode` |
| `RowDragMode: TsgcGridRowDragMode` | [TsgcGridRowDragMode](./TsgcGridRowDragMode.md) |
| `Margins` |  |
| `AlignWithMargins: Boolean` | `Boolean` |
| `BorderStyle: TBorderStyle` | `TBorderStyle` |
| `Columns: TsgcGridColumns` | [TsgcGridColumns](./TsgcGridColumns.md) |
| `HeaderHeight: Integer` | `Integer` |
| `RowHeight: Integer` | `Integer` |
| `HeaderLines: Integer` | `Integer` |
| `RowLines: Integer` | `Integer` |
| `ShowPreview: Boolean` | `Boolean` |
| `PreviewColumn: string` | `string` |
| `PreviewLines: Integer` | `Integer` |
| `PreviewIndent: Integer` | `Integer` |
| `PreviewExport: Boolean` | `Boolean` |
| `GridLinesH: Boolean` | `Boolean` |
| `GridLinesV: Boolean` | `Boolean` |
| `AlternateRows: Boolean` | `Boolean` |
| `SelectionMode: TsgcGridSelectionMode` | [TsgcGridSelectionMode](./TsgcGridSelectionMode.md) |
| `RowCellNavigation: Boolean` | `Boolean` |
| `RowHeader: TsgcGridRowHeaderOptions` | `TsgcGridRowHeaderOptions` |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` |
| `SelectionColor: TsgcUIColor` | `TsgcUIColor` |
| `SelectionTextColor: TsgcUIColor` | `TsgcUIColor` |
| `FontSize: Double` | `Double` |
| `MaxRows: Integer` | `Integer` |
| `FilterText: string` | `string` |
| `ReadOnly: Boolean` | `Boolean` |
| `ExcelMode: Boolean` | `Boolean` |
| `ShowSheetTabs: Boolean` | `Boolean` |
| `ViewStyle: TsgcGridViewStyle` | [TsgcGridViewStyle](./TsgcGridViewStyle.md) |
| `CardOptions: TsgcGridCardOptions` | [TsgcGridCardOptions](./TsgcGridCardOptions.md) |
| `SwipeActions: TsgcGridCardSwipeActions` | [TsgcGridCardSwipeActions](./TsgcGridCardSwipeActions.md) |
| `KineticScrolling: Boolean` | `Boolean` |
| `TailMode: Boolean` | `Boolean` |
| `MaxFPS: Integer` | `Integer` |
| `AllowRowMove: Boolean` | `Boolean` |
| `ShowTruncatedHints: Boolean` | `Boolean` |
| `ImagePreviewSize: Integer` | `Integer` |
| `FlashChanges: Boolean` | `Boolean` |
| `FlashDuration: Integer` | `Integer` |
| `FlashUpColor: TsgcUIColor` | `TsgcUIColor` |
| `FlashDownColor: TsgcUIColor` | `TsgcUIColor` |
| `FlashChangedColor: TsgcUIColor` | `TsgcUIColor` |
| `FlashMode: TsgcGridFlashMode` | [TsgcGridFlashMode](./TsgcGridFlashMode.md) |
| `FormatRules: TsgcGridFormatRules` | [TsgcGridFormatRules](./TsgcGridFormatRules.md) |
| `ImageCacheCount: Integer` | `Integer` |
| `FrozenColumns: Integer` | `Integer` |
| `FrozenRows: Integer` | `Integer` |
| `ShowFooter: Boolean` | `Boolean` |
| `SummaryScope: TsgcGridSummaryScope` | [TsgcGridSummaryScope](./TsgcGridSummaryScope.md) |
| `ShowGroupPanel: Boolean` | `Boolean` |
| `GroupPanelHeight: Integer` | `Integer` |
| `GroupIndent: Integer` | `Integer` |
| `GroupsExpanded: Boolean` | `Boolean` |
| `GroupSummaries: Boolean` | `Boolean` |
| `ShowFilterButtons: Boolean` | `Boolean` |
| `ShowFilterRow: Boolean` | `Boolean` |
| `FirstDayOfWeek: Integer` | `Integer` |
| `ShowFindPanel: Boolean` | `Boolean` |
| `FindOnlyMatches: Boolean` | `Boolean` |
| `HeaderMenu: Boolean` | `Boolean` |
| `HeaderMenuCommands: TsgcGridHeaderCommands` | `TsgcGridHeaderCommands` |
| `ColumnMoving: Boolean` | `Boolean` |
| `BestFitOnDblClick: Boolean` | `Boolean` |
| `BestFitSampleRows: Integer` | `Integer` |
| `AutoFitColumns: Boolean` | `Boolean` |
| `AutoSaveLayout: Boolean` | `Boolean` |
| `LayoutStorageKey: string` | `string` |
| `Bands: TsgcGridBands` | [TsgcGridBands](./TsgcGridBands.md) |
| `Images: TCustomImageList` | `TCustomImageList` |
| `SpellChecker: TsgcUISpellChecker` | [TsgcUISpellChecker](./TsgcUISpellChecker.md) |
| `UndoLimit: Integer` | `Integer` |
| `AllowInsert: Boolean` | `Boolean` |
| `AllowDelete: Boolean` | `Boolean` |
| `Tree: TsgcGridTreeOptions` | [TsgcGridTreeOptions](./TsgcGridTreeOptions.md) |
| `Detail: TsgcGridDetailOptions` | [TsgcGridDetailOptions](./TsgcGridDetailOptions.md) |
| `ShowValidationErrors: Boolean` | `Boolean` |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](./TsgcUIPageSettings.md) |
| `FrameCount: Cardinal (read-only)` | `Cardinal` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` |
| `ParentBiDiMode: Boolean` | `Boolean` |
| `AccessibleName: string` | `string` |
| `AccessibleDescription: string` | `string` |

## Events

| Delphi | Type |
| --- | --- |
| `OnGetCardStyle: TsgcGridCardStyleEvent` | [TsgcGridCardStyleEvent](./TsgcGridCardStyleEvent.md) |
| `OnGetCardItem: TsgcGridGetCardItemEvent` | [TsgcGridGetCardItemEvent](./TsgcGridGetCardItemEvent.md) |
| `OnCardItemClick: TsgcGridCardItemEvent` | [TsgcGridCardItemEvent](./TsgcGridCardItemEvent.md) |
| `OnSheetChanging: TsgcGridSheetAllowEvent` | [TsgcGridSheetAllowEvent](./TsgcGridSheetAllowEvent.md) |
| `OnSheetChange: TNotifyEvent` | `TNotifyEvent` |
| `OnBeforeSheetDelete: TsgcGridSheetAllowEvent` | [TsgcGridSheetAllowEvent](./TsgcGridSheetAllowEvent.md) |
| `OnCardSwipe: TsgcGridCardSwipeEvent` | [TsgcGridCardSwipeEvent](./TsgcGridCardSwipeEvent.md) |
| `OnSwipeAction: TsgcGridCardSwipeActionEvent` | [TsgcGridCardSwipeActionEvent](./TsgcGridCardSwipeActionEvent.md) |
| `OnCanResize: TCanResizeEvent` | `TCanResizeEvent` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` |
| `OnConstrainedResize` |  |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` |
| `OnDragDrop: TDragDropEvent` | `TDragDropEvent` |
| `OnDragOver: TDragOverEvent` | `TDragOverEvent` |
| `OnEndDrag: TEndDragEvent` | `TEndDragEvent` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` |
| `OnKeyPress: TKeyPressEvent` | `TKeyPressEvent` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` |
| `OnMouseWheelDown: TMouseWheelUpDownEvent` | `TMouseWheelUpDownEvent` |
| `OnMouseWheelUp: TMouseWheelUpDownEvent` | `TMouseWheelUpDownEvent` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` |
| `OnStartDrag: TStartDragEvent` | `TStartDragEvent` |
| `OnStartRowDrag: TsgcGridStartRowDragEvent` | [TsgcGridStartRowDragEvent](./TsgcGridStartRowDragEvent.md) |
| `OnRowMoving: TsgcGridRowMovingEvent` | [TsgcGridRowMovingEvent](./TsgcGridRowMovingEvent.md) |
| `OnRowMoved: TsgcGridRowMovedEvent` | [TsgcGridRowMovedEvent](./TsgcGridRowMovedEvent.md) |
| `OnRowPinned: TsgcGridRowPinnedEvent` | [TsgcGridRowPinnedEvent](./TsgcGridRowPinnedEvent.md) |
| `OnMouseActivate` |  |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` |
| `OnGetCellHint: TsgcGridCellHintEvent` | [TsgcGridCellHintEvent](./TsgcGridCellHintEvent.md) |
| `OnRenderError: TsgcGridRenderErrorEvent` | [TsgcGridRenderErrorEvent](./TsgcGridRenderErrorEvent.md) |
| `OnViewChange: TNotifyEvent` | `TNotifyEvent` |
| `OnCellClick: TsgcGridCellEvent` | [TsgcGridCellEvent](./TsgcGridCellEvent.md) |
| `OnLinkClick: TsgcGridLinkClickEvent` | [TsgcGridLinkClickEvent](./TsgcGridLinkClickEvent.md) |
| `OnCellDblClick: TsgcGridCellEvent` | [TsgcGridCellEvent](./TsgcGridCellEvent.md) |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` |
| `OnSortChange: TNotifyEvent` | `TNotifyEvent` |
| `OnHeaderClick: TsgcGridHeaderClickEvent` | [TsgcGridHeaderClickEvent](./TsgcGridHeaderClickEvent.md) |
| `OnHeaderButtonClick: TsgcGridColumnEvent` | [TsgcGridColumnEvent](./TsgcGridColumnEvent.md) |
| `OnColumnResized: TsgcGridColumnEvent` | [TsgcGridColumnEvent](./TsgcGridColumnEvent.md) |
| `OnGetCellStyle: TsgcGridCellStyleEvent` | [TsgcGridCellStyleEvent](./TsgcGridCellStyleEvent.md) |
| `OnGetRowIndicator: TsgcGridGetRowIndicatorEvent` | [TsgcGridGetRowIndicatorEvent](./TsgcGridGetRowIndicatorEvent.md) |
| `OnGetCellImage: TsgcGridGetCellImageEvent` | [TsgcGridGetCellImageEvent](./TsgcGridGetCellImageEvent.md) |
| `OnGetCellFont: TsgcGridCellFontEvent` | [TsgcGridCellFontEvent](./TsgcGridCellFontEvent.md) |
| `OnGetTagStyle: TsgcGridGetTagStyleEvent` | [TsgcGridGetTagStyleEvent](./TsgcGridGetTagStyleEvent.md) |
| `OnCustomDrawCell: TsgcGridCustomDrawCellEvent` | [TsgcGridCustomDrawCellEvent](./TsgcGridCustomDrawCellEvent.md) |
| `OnGroupingChange: TNotifyEvent` | `TNotifyEvent` |
| `OnGroupExpandChange: TsgcGridGroupExpandEvent` | [TsgcGridGroupExpandEvent](./TsgcGridGroupExpandEvent.md) |
| `OnGetGroupText: TsgcGridGetGroupTextEvent` | [TsgcGridGetGroupTextEvent](./TsgcGridGetGroupTextEvent.md) |
| `OnFilterChange: TsgcGridColumnEvent` | [TsgcGridColumnEvent](./TsgcGridColumnEvent.md) |
| `OnSaveLayout: TsgcGridSaveLayoutEvent` | [TsgcGridSaveLayoutEvent](./TsgcGridSaveLayoutEvent.md) |
| `OnLoadLayout: TsgcGridLoadLayoutEvent` | [TsgcGridLoadLayoutEvent](./TsgcGridLoadLayoutEvent.md) |
| `OnColumnMoved: TsgcGridColumnMovedEvent` | [TsgcGridColumnMovedEvent](./TsgcGridColumnMovedEvent.md) |
| `OnBeforePaste: TsgcGridBeforePasteEvent` | [TsgcGridBeforePasteEvent](./TsgcGridBeforePasteEvent.md) |
| `OnAfterPaste: TsgcGridRangeEvent` | [TsgcGridRangeEvent](./TsgcGridRangeEvent.md) |
| `OnBeforeDelete: TsgcGridBeforeDeleteEvent` | [TsgcGridBeforeDeleteEvent](./TsgcGridBeforeDeleteEvent.md) |
| `OnBeforeFill: TsgcGridBeforeFillEvent` | [TsgcGridBeforeFillEvent](./TsgcGridBeforeFillEvent.md) |
| `OnAfterFill: TsgcGridRangeEvent` | [TsgcGridRangeEvent](./TsgcGridRangeEvent.md) |
| `OnCreateEditor: TsgcVCLGridCreateEditorEvent` | [TsgcVCLGridCreateEditorEvent](./TsgcVCLGridCreateEditorEvent.md) |
| `OnGetEditorValue: TsgcVCLGridEditorValueEvent` | [TsgcVCLGridEditorValueEvent](./TsgcVCLGridEditorValueEvent.md) |
| `OnSetEditorValue: TsgcVCLGridEditorValueEvent` | [TsgcVCLGridEditorValueEvent](./TsgcVCLGridEditorValueEvent.md) |
| `OnGetLookupItems: TsgcGridGetLookupItemsEvent` | [TsgcGridGetLookupItemsEvent](./TsgcGridGetLookupItemsEvent.md) |
| `OnTreeExpandChange: TsgcGridRowExpandEvent` | [TsgcGridRowExpandEvent](./TsgcGridRowExpandEvent.md) |
| `OnDetailExpandChange: TsgcGridRowExpandEvent` | [TsgcGridRowExpandEvent](./TsgcGridRowExpandEvent.md) |
| `OnGetDetailData: TsgcGridGetDetailDataEvent` | [TsgcGridGetDetailDataEvent](./TsgcGridGetDetailDataEvent.md) |
| `OnDetailCellClick: TsgcGridDetailCellEvent` | [TsgcGridDetailCellEvent](./TsgcGridDetailCellEvent.md) |
| `OnGetDetailCellStyle: TsgcGridDetailCellStyleEvent` | [TsgcGridDetailCellStyleEvent](./TsgcGridDetailCellStyleEvent.md) |
| `OnGetDetailCellFont: TsgcGridDetailCellFontEvent` | [TsgcGridDetailCellFontEvent](./TsgcGridDetailCellFontEvent.md) |
| `OnBeforeEdit: TsgcGridBeforeEditEvent` | [TsgcGridBeforeEditEvent](./TsgcGridBeforeEditEvent.md) |
| `OnValidate: TsgcGridValidateEvent` | [TsgcGridValidateEvent](./TsgcGridValidateEvent.md) |
| `OnEdited: TsgcGridEditedEvent` | [TsgcGridEditedEvent](./TsgcGridEditedEvent.md) |
| `OnEditorChange: TNotifyEvent` | `TNotifyEvent` |
| `OnEditError: TsgcGridEditErrorEvent` | [TsgcGridEditErrorEvent](./TsgcGridEditErrorEvent.md) |

## Methods

```pascal
procedure ScrollToRow(aRow: Integer);
procedure PinRow(const aKey: string; aPosition: TsgcGridPinPosition = gppTop);
procedure UnpinRow(const aKey: string);
procedure ClearPinnedRows;
function RowPinPosition(aRow: Integer): TsgcGridPinPosition;
procedure GetPinnedRows(aPosition: TsgcGridPinPosition; aKeys: TStrings);
function RowAt(X, Y: Integer): Integer;
function ColAt(X, Y: Integer): Integer;
procedure SaveToPNG(const aFileName: string; aWidth, aHeight: Integer);
procedure SaveToSVG(const aFileName: string; aWidth, aHeight: Integer);
procedure GroupBy(const aFieldNames: array of string);
procedure ClearGrouping;
procedure ExpandAll;
procedure CollapseAll;
procedure ExpandGroup(aGroup: Integer);
procedure CollapseGroup(aGroup: Integer);
function GroupCount: Integer;
function GroupInfo(aGroup: Integer): TsgcGridGroupInfo;
function FooterSummary(aCol: Integer): Variant;
function FooterSummaryText(aCol: Integer): string;
procedure ExpandNode(aRow: Integer);
procedure CollapseNode(aRow: Integer);
procedure ExpandDetail(aRow: Integer);
procedure CollapseDetail(aRow: Integer);
function DetailExpanded(aRow: Integer): Boolean;
function DetailData(aRow: Integer): TsgcGridData;
procedure SaveToXLSX(aStream: TStream; const aSheetName: string = 'Sheet1');
procedure SaveToXLSX(const aFileName: string; const aSheetName: string = 'Sheet1');
procedure SaveToDOCX(aStream: TStream; const aTitle: string = ''; aOptions: TsgcGridExportOptions = [geoColors, geoSummaries]);
procedure SaveToDOCX(const aFileName: string; const aTitle: string = ''; aOptions: TsgcGridExportOptions = [geoColors, geoSummaries]);
procedure LoadFromXLSX(aStream: TStream; const aSheetName: string = '');
procedure LoadFromXLSX(const aFileName: string; const aSheetName: string = '');
function AddSheet(const aName: string = ''): Integer;
function DeleteSheet(aIndex: Integer): Boolean;
function RenameSheet(aIndex: Integer; const aName: string): Boolean;
function MoveSheet(aFrom, aTo: Integer): Boolean;
procedure ServerFetchRequired;
procedure SaveToHTML(aStream: TStream; const aTitle: string = ''; aOptions: TsgcGridExportOptions = [geoColors, geoSummaries]);
procedure SaveToHTML(const aFileName: string; const aTitle: string = ''; aOptions: TsgcGridExportOptions = [geoColors, geoSummaries]);
procedure SaveToCSV(aStream: TStream; aOptions: TsgcGridIOExportOptions = CS_SGC_GRID_IO_AS_SHOWN; aDelimiter: Char = ','; aInvariant: Boolean = True);
procedure SaveToCSV(const aFileName: string; aOptions: TsgcGridIOExportOptions = CS_SGC_GRID_IO_AS_SHOWN; aDelimiter: Char = ','; aInvariant: Boolean = True);
procedure SaveToJSON(aStream: TStream; aOptions: TsgcGridIOExportOptions = CS_SGC_GRID_IO_AS_SHOWN);
procedure SaveToJSON(const aFileName: string; aOptions: TsgcGridIOExportOptions = CS_SGC_GRID_IO_AS_SHOWN);
procedure ShowFilterPopup(aCol: Integer);
procedure ClearColumnFilter(aCol: Integer);
procedure ClearColumnFilters;
function FindNext: Boolean;
function FindPrevious: Boolean;
procedure ShowColumnChooser;
procedure BestFitColumn(aCol: Integer);
procedure BestFitColumns;
function SaveLayoutToString: string;
function LoadLayoutFromString(const aText: string): Boolean;
procedure SaveLayoutToStream(aStream: TStream);
function LoadLayoutFromStream(aStream: TStream): Boolean;
procedure SaveLayoutToFile(const aFileName: string);
function LoadLayoutFromFile(const aFileName: string): Boolean;
procedure SaveLayoutNow;
procedure ResetLayout;
procedure BeforeDestruction;
function CellSelected(aRow, aCol: Integer): Boolean;
function SelectedRows: TsgcGridIntArray;
procedure GetSelectedKeys(aKeys: TStrings);
function SelectionRange: TsgcGridCellRange;
procedure SelectAll;
procedure ClearSelection;
procedure InvertSelection;
procedure LinkClick(aRow, aCol: Integer);
function SelectionToText: string;
function PasteFromClipboard: Boolean;
function PasteText(const aText: string): Boolean;
function FillRange(const aSource, aTarget: TsgcGridCellRange): Boolean;
function FormatSelection(const aFormat: TsgcGridCellFormat; aParts: TsgcGridCellFormatParts): Boolean;
function ToggleSelectionFontStyle(aStyle: TsgcGridFontStyle): Boolean;
function ClearSelectionFormat: Boolean;
function SelectionFormat: TsgcGridCellFormat;
function Undo: Boolean;
function Redo: Boolean;
function CanUndo: Boolean;
function CanRedo: Boolean;
procedure ClearUndo;
function CanMoveRows: Boolean;
function MoveRow(aFromRow, aToRow: Integer): Boolean;
function MoveRows(aKeys: TStrings; aBefore: Integer): Boolean;
function InsertRow: Boolean;
function DeleteSelectedRows: Integer;
function StartEdit(aRow, aCol: Integer): Boolean;
function CommitEdit: Boolean;
procedure CancelEdit;
function ValidationError(aRow, aCol: Integer): string;
procedure ClearValidationErrors;
function CreatePrintSource: TsgcUIPageSource;
procedure Print(aShowDialog: Boolean = True);
function ShowPrintPreview: Boolean;
procedure ExportToPDF(const aFileName: string);
procedure ExportToPDF(aStream: TStream);
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

