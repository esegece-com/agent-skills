# TsgcVCLGrid

unit: sgcGrid_VCL

Add `sgcGrid_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Sheets: TsgcGridWorkbook (read-only)` | [TsgcGridWorkbook](../types/TsgcGridWorkbook.md) | `__property TsgcGridWorkbook * Sheets /* read-only */;` |
| `ActiveSheet: Integer` | `Integer` | `__property int ActiveSheet;` |
| `SheetCount: Integer (read-only)` | `Integer` | `__property int SheetCount /* read-only */;` |
| `Data: TsgcGridData (read-only)` | [TsgcGridData](../types/TsgcGridData.md) | `__property TsgcGridData * Data /* read-only */;` |
| `Renderer: TsgcGridRenderer (read-only)` | [TsgcGridRenderer](../types/TsgcGridRenderer.md) | `__property TsgcGridRenderer * Renderer /* read-only */;` |
| `Lines: TsgcGridLineView (read-only)` | [TsgcGridLineView](../types/TsgcGridLineView.md) | `__property TsgcGridLineView * Lines /* read-only */;` |
| `TopRow: Integer` | `Integer` | `__property int TopRow;` |
| `FocusedLine: Integer` | `Integer` | `__property int FocusedLine;` |
| `ScrollX: Integer` | `Integer` | `__property int ScrollX;` |
| `SelectedRow: Integer` | `Integer` | `__property int SelectedRow;` |
| `SelectedCol: Integer` | `Integer` | `__property int SelectedCol;` |
| `SelectedKey: string (read-only)` | `string` | `__property UnicodeString SelectedKey /* read-only */;` |
| `FindText: string` | `string` | `__property UnicodeString FindText;` |
| `CellImages: TsgcGridImageList (read-only)` | [TsgcGridImageList](../types/TsgcGridImageList.md) | `__property TsgcGridImageList * CellImages /* read-only */;` |
| `Selection: TsgcGridSelection (read-only)` | [TsgcGridSelection](../types/TsgcGridSelection.md) | `__property TsgcGridSelection * Selection /* read-only */;` |
| `SelectedRowCount: Integer (read-only)` | `Integer` | `__property int SelectedRowCount /* read-only */;` |
| `RowSelected[aRow: Integer]: Boolean` | `Boolean` | `__property bool RowSelected[aRow: Integer];` |
| `EditorActive: Boolean (read-only)` | `Boolean` | `__property bool EditorActive /* read-only */;` |
| `Editor: TWinControl (read-only)` | `TWinControl` | `__property TWinControl * Editor /* read-only */;` |
| `EditRow: Integer (read-only)` | `Integer` | `__property int EditRow /* read-only */;` |
| `EditCol: Integer (read-only)` | `Integer` | `__property int EditCol /* read-only */;` |
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `DragCursor: TCursor` | `TCursor` | `__property TCursor DragCursor;` |
| `DragKind: TDragKind` | `TDragKind` | `__property TDragKind DragKind;` |
| `DragMode: TDragMode` | `TDragMode` | `__property TDragMode DragMode;` |
| `RowDragMode: TsgcGridRowDragMode` | [TsgcGridRowDragMode](../types/TsgcGridRowDragMode.md) | `__property TsgcGridRowDragMode RowDragMode;` |
| `Margins` |  | `__property Margins;` |
| `AlignWithMargins: Boolean` | `Boolean` | `__property bool AlignWithMargins;` |
| `BorderStyle: TBorderStyle` | `TBorderStyle` | `__property TBorderStyle BorderStyle;` |
| `Columns: TsgcGridColumns` | [TsgcGridColumns](../types/TsgcGridColumns.md) | `__property TsgcGridColumns * Columns;` |
| `HeaderHeight: Integer` | `Integer` | `__property int HeaderHeight;` |
| `RowHeight: Integer` | `Integer` | `__property int RowHeight;` |
| `HeaderLines: Integer` | `Integer` | `__property int HeaderLines;` |
| `RowLines: Integer` | `Integer` | `__property int RowLines;` |
| `GridLinesH: Boolean` | `Boolean` | `__property bool GridLinesH;` |
| `GridLinesV: Boolean` | `Boolean` | `__property bool GridLinesV;` |
| `AlternateRows: Boolean` | `Boolean` | `__property bool AlternateRows;` |
| `SelectionMode: TsgcGridSelectionMode` | [TsgcGridSelectionMode](../types/TsgcGridSelectionMode.md) | `__property TsgcGridSelectionMode SelectionMode;` |
| `RowHeader: TsgcGridRowHeaderOptions` | `TsgcGridRowHeaderOptions` | `__property TsgcGridRowHeaderOptions RowHeader;` |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` |
| `SelectionColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor SelectionColor;` |
| `SelectionTextColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor SelectionTextColor;` |
| `FontSize: Double` | `Double` | `__property double FontSize;` |
| `MaxRows: Integer` | `Integer` | `__property int MaxRows;` |
| `FilterText: string` | `string` | `__property UnicodeString FilterText;` |
| `ReadOnly: Boolean` | `Boolean` | `__property bool ReadOnly;` |
| `ExcelMode: Boolean` | `Boolean` | `__property bool ExcelMode;` |
| `ShowSheetTabs: Boolean` | `Boolean` | `__property bool ShowSheetTabs;` |
| `ViewStyle: TsgcGridViewStyle` | [TsgcGridViewStyle](../types/TsgcGridViewStyle.md) | `__property TsgcGridViewStyle ViewStyle;` |
| `CardOptions: TsgcGridCardOptions` | [TsgcGridCardOptions](../types/TsgcGridCardOptions.md) | `__property TsgcGridCardOptions * CardOptions;` |
| `TailMode: Boolean` | `Boolean` | `__property bool TailMode;` |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` |
| `ShowTruncatedHints: Boolean` | `Boolean` | `__property bool ShowTruncatedHints;` |
| `ImagePreviewSize: Integer` | `Integer` | `__property int ImagePreviewSize;` |
| `FlashChanges: Boolean` | `Boolean` | `__property bool FlashChanges;` |
| `FlashDuration: Integer` | `Integer` | `__property int FlashDuration;` |
| `FlashUpColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor FlashUpColor;` |
| `FlashDownColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor FlashDownColor;` |
| `FlashChangedColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor FlashChangedColor;` |
| `FlashMode: TsgcGridFlashMode` | [TsgcGridFlashMode](../types/TsgcGridFlashMode.md) | `__property TsgcGridFlashMode FlashMode;` |
| `FormatRules: TsgcGridFormatRules` | [TsgcGridFormatRules](../types/TsgcGridFormatRules.md) | `__property TsgcGridFormatRules * FormatRules;` |
| `ImageCacheCount: Integer` | `Integer` | `__property int ImageCacheCount;` |
| `FrozenColumns: Integer` | `Integer` | `__property int FrozenColumns;` |
| `ShowFooter: Boolean` | `Boolean` | `__property bool ShowFooter;` |
| `SummaryScope: TsgcGridSummaryScope` | [TsgcGridSummaryScope](../types/TsgcGridSummaryScope.md) | `__property TsgcGridSummaryScope SummaryScope;` |
| `ShowGroupPanel: Boolean` | `Boolean` | `__property bool ShowGroupPanel;` |
| `GroupPanelHeight: Integer` | `Integer` | `__property int GroupPanelHeight;` |
| `GroupIndent: Integer` | `Integer` | `__property int GroupIndent;` |
| `GroupsExpanded: Boolean` | `Boolean` | `__property bool GroupsExpanded;` |
| `GroupSummaries: Boolean` | `Boolean` | `__property bool GroupSummaries;` |
| `ShowFilterButtons: Boolean` | `Boolean` | `__property bool ShowFilterButtons;` |
| `ShowFilterRow: Boolean` | `Boolean` | `__property bool ShowFilterRow;` |
| `FirstDayOfWeek: Integer` | `Integer` | `__property int FirstDayOfWeek;` |
| `ShowFindPanel: Boolean` | `Boolean` | `__property bool ShowFindPanel;` |
| `FindOnlyMatches: Boolean` | `Boolean` | `__property bool FindOnlyMatches;` |
| `HeaderMenu: Boolean` | `Boolean` | `__property bool HeaderMenu;` |
| `HeaderMenuCommands: TsgcGridHeaderCommands` | `TsgcGridHeaderCommands` | `__property TsgcGridHeaderCommands HeaderMenuCommands;` |
| `ColumnMoving: Boolean` | `Boolean` | `__property bool ColumnMoving;` |
| `BestFitOnDblClick: Boolean` | `Boolean` | `__property bool BestFitOnDblClick;` |
| `BestFitSampleRows: Integer` | `Integer` | `__property int BestFitSampleRows;` |
| `AutoFitColumns: Boolean` | `Boolean` | `__property bool AutoFitColumns;` |
| `AutoSaveLayout: Boolean` | `Boolean` | `__property bool AutoSaveLayout;` |
| `LayoutStorageKey: string` | `string` | `__property UnicodeString LayoutStorageKey;` |
| `Bands: TsgcGridBands` | [TsgcGridBands](../types/TsgcGridBands.md) | `__property TsgcGridBands * Bands;` |
| `Images: TCustomImageList` | `TCustomImageList` | `__property TCustomImageList * Images;` |
| `UndoLimit: Integer` | `Integer` | `__property int UndoLimit;` |
| `AllowInsert: Boolean` | `Boolean` | `__property bool AllowInsert;` |
| `AllowDelete: Boolean` | `Boolean` | `__property bool AllowDelete;` |
| `Tree: TsgcGridTreeOptions` | [TsgcGridTreeOptions](../types/TsgcGridTreeOptions.md) | `__property TsgcGridTreeOptions * Tree;` |
| `Detail: TsgcGridDetailOptions` | [TsgcGridDetailOptions](../types/TsgcGridDetailOptions.md) | `__property TsgcGridDetailOptions * Detail;` |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) | `__property TsgcUIPageSettings * PrintSettings;` |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |

## Events

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OnSheetChanging: TsgcGridSheetAllowEvent` | [TsgcGridSheetAllowEvent](../types/TsgcGridSheetAllowEvent.md) | `__property TsgcGridSheetAllowEvent OnSheetChanging;` |
| `OnSheetChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSheetChange;` |
| `OnBeforeSheetDelete: TsgcGridSheetAllowEvent` | [TsgcGridSheetAllowEvent](../types/TsgcGridSheetAllowEvent.md) | `__property TsgcGridSheetAllowEvent OnBeforeSheetDelete;` |
| `OnCanResize: TCanResizeEvent` | `TCanResizeEvent` | `__property TCanResizeEvent OnCanResize;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnConstrainedResize` |  | `__property OnConstrainedResize;` |
| `OnContextPopup: TContextPopupEvent` | `TContextPopupEvent` | `__property TContextPopupEvent OnContextPopup;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |
| `OnDragDrop: TDragDropEvent` | `TDragDropEvent` | `__property TDragDropEvent OnDragDrop;` |
| `OnDragOver: TDragOverEvent` | `TDragOverEvent` | `__property TDragOverEvent OnDragOver;` |
| `OnEndDrag: TEndDragEvent` | `TEndDragEvent` | `__property TEndDragEvent OnEndDrag;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |
| `OnKeyPress: TKeyPressEvent` | `TKeyPressEvent` | `__property TKeyPressEvent OnKeyPress;` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` | `__property TMouseWheelEvent OnMouseWheel;` |
| `OnMouseWheelDown: TMouseWheelUpDownEvent` | `TMouseWheelUpDownEvent` | `__property TMouseWheelUpDownEvent OnMouseWheelDown;` |
| `OnMouseWheelUp: TMouseWheelUpDownEvent` | `TMouseWheelUpDownEvent` | `__property TMouseWheelUpDownEvent OnMouseWheelUp;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |
| `OnStartDrag: TStartDragEvent` | `TStartDragEvent` | `__property TStartDragEvent OnStartDrag;` |
| `OnStartRowDrag: TsgcGridStartRowDragEvent` | [TsgcGridStartRowDragEvent](../types/TsgcGridStartRowDragEvent.md) | `__property TsgcGridStartRowDragEvent OnStartRowDrag;` |
| `OnMouseActivate` |  | `__property OnMouseActivate;` |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseEnter;` |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseLeave;` |
| `OnGetCellHint: TsgcGridCellHintEvent` | [TsgcGridCellHintEvent](../types/TsgcGridCellHintEvent.md) | `__property TsgcGridCellHintEvent OnGetCellHint;` |
| `OnRenderError: TsgcGridRenderErrorEvent` | [TsgcGridRenderErrorEvent](../types/TsgcGridRenderErrorEvent.md) | `__property TsgcGridRenderErrorEvent OnRenderError;` |
| `OnViewChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnViewChange;` |
| `OnCellClick: TsgcGridCellEvent` | [TsgcGridCellEvent](../types/TsgcGridCellEvent.md) | `__property TsgcGridCellEvent OnCellClick;` |
| `OnLinkClick: TsgcGridLinkClickEvent` | [TsgcGridLinkClickEvent](../types/TsgcGridLinkClickEvent.md) | `__property TsgcGridLinkClickEvent OnLinkClick;` |
| `OnCellDblClick: TsgcGridCellEvent` | [TsgcGridCellEvent](../types/TsgcGridCellEvent.md) | `__property TsgcGridCellEvent OnCellDblClick;` |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChange;` |
| `OnSortChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSortChange;` |
| `OnHeaderClick: TsgcGridHeaderClickEvent` | [TsgcGridHeaderClickEvent](../types/TsgcGridHeaderClickEvent.md) | `__property TsgcGridHeaderClickEvent OnHeaderClick;` |
| `OnHeaderButtonClick: TsgcGridColumnEvent` | [TsgcGridColumnEvent](../types/TsgcGridColumnEvent.md) | `__property TsgcGridColumnEvent OnHeaderButtonClick;` |
| `OnColumnResized: TsgcGridColumnEvent` | [TsgcGridColumnEvent](../types/TsgcGridColumnEvent.md) | `__property TsgcGridColumnEvent OnColumnResized;` |
| `OnGetCellStyle: TsgcGridCellStyleEvent` | [TsgcGridCellStyleEvent](../types/TsgcGridCellStyleEvent.md) | `__property TsgcGridCellStyleEvent OnGetCellStyle;` |
| `OnGetRowIndicator: TsgcGridGetRowIndicatorEvent` | [TsgcGridGetRowIndicatorEvent](../types/TsgcGridGetRowIndicatorEvent.md) | `__property TsgcGridGetRowIndicatorEvent OnGetRowIndicator;` |
| `OnGetCellImage: TsgcGridGetCellImageEvent` | [TsgcGridGetCellImageEvent](../types/TsgcGridGetCellImageEvent.md) | `__property TsgcGridGetCellImageEvent OnGetCellImage;` |
| `OnGetCellFont: TsgcGridCellFontEvent` | [TsgcGridCellFontEvent](../types/TsgcGridCellFontEvent.md) | `__property TsgcGridCellFontEvent OnGetCellFont;` |
| `OnGetTagStyle: TsgcGridGetTagStyleEvent` | [TsgcGridGetTagStyleEvent](../types/TsgcGridGetTagStyleEvent.md) | `__property TsgcGridGetTagStyleEvent OnGetTagStyle;` |
| `OnCustomDrawCell: TsgcGridCustomDrawCellEvent` | [TsgcGridCustomDrawCellEvent](../types/TsgcGridCustomDrawCellEvent.md) | `__property TsgcGridCustomDrawCellEvent OnCustomDrawCell;` |
| `OnGroupingChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnGroupingChange;` |
| `OnGroupExpandChange: TsgcGridGroupExpandEvent` | [TsgcGridGroupExpandEvent](../types/TsgcGridGroupExpandEvent.md) | `__property TsgcGridGroupExpandEvent OnGroupExpandChange;` |
| `OnGetGroupText: TsgcGridGetGroupTextEvent` | [TsgcGridGetGroupTextEvent](../types/TsgcGridGetGroupTextEvent.md) | `__property TsgcGridGetGroupTextEvent OnGetGroupText;` |
| `OnFilterChange: TsgcGridColumnEvent` | [TsgcGridColumnEvent](../types/TsgcGridColumnEvent.md) | `__property TsgcGridColumnEvent OnFilterChange;` |
| `OnSaveLayout: TsgcGridSaveLayoutEvent` | [TsgcGridSaveLayoutEvent](../types/TsgcGridSaveLayoutEvent.md) | `__property TsgcGridSaveLayoutEvent OnSaveLayout;` |
| `OnLoadLayout: TsgcGridLoadLayoutEvent` | [TsgcGridLoadLayoutEvent](../types/TsgcGridLoadLayoutEvent.md) | `__property TsgcGridLoadLayoutEvent OnLoadLayout;` |
| `OnColumnMoved: TsgcGridColumnMovedEvent` | [TsgcGridColumnMovedEvent](../types/TsgcGridColumnMovedEvent.md) | `__property TsgcGridColumnMovedEvent OnColumnMoved;` |
| `OnBeforePaste: TsgcGridBeforePasteEvent` | [TsgcGridBeforePasteEvent](../types/TsgcGridBeforePasteEvent.md) | `__property TsgcGridBeforePasteEvent OnBeforePaste;` |
| `OnAfterPaste: TsgcGridRangeEvent` | [TsgcGridRangeEvent](../types/TsgcGridRangeEvent.md) | `__property TsgcGridRangeEvent OnAfterPaste;` |
| `OnBeforeDelete: TsgcGridBeforeDeleteEvent` | [TsgcGridBeforeDeleteEvent](../types/TsgcGridBeforeDeleteEvent.md) | `__property TsgcGridBeforeDeleteEvent OnBeforeDelete;` |
| `OnBeforeFill: TsgcGridBeforeFillEvent` | [TsgcGridBeforeFillEvent](../types/TsgcGridBeforeFillEvent.md) | `__property TsgcGridBeforeFillEvent OnBeforeFill;` |
| `OnAfterFill: TsgcGridRangeEvent` | [TsgcGridRangeEvent](../types/TsgcGridRangeEvent.md) | `__property TsgcGridRangeEvent OnAfterFill;` |
| `OnCreateEditor: TsgcVCLGridCreateEditorEvent` | [TsgcVCLGridCreateEditorEvent](../types/TsgcVCLGridCreateEditorEvent.md) | `__property TsgcVCLGridCreateEditorEvent OnCreateEditor;` |
| `OnGetEditorValue: TsgcVCLGridEditorValueEvent` | [TsgcVCLGridEditorValueEvent](../types/TsgcVCLGridEditorValueEvent.md) | `__property TsgcVCLGridEditorValueEvent OnGetEditorValue;` |
| `OnSetEditorValue: TsgcVCLGridEditorValueEvent` | [TsgcVCLGridEditorValueEvent](../types/TsgcVCLGridEditorValueEvent.md) | `__property TsgcVCLGridEditorValueEvent OnSetEditorValue;` |
| `OnGetLookupItems: TsgcGridGetLookupItemsEvent` | [TsgcGridGetLookupItemsEvent](../types/TsgcGridGetLookupItemsEvent.md) | `__property TsgcGridGetLookupItemsEvent OnGetLookupItems;` |
| `OnTreeExpandChange: TsgcGridRowExpandEvent` | [TsgcGridRowExpandEvent](../types/TsgcGridRowExpandEvent.md) | `__property TsgcGridRowExpandEvent OnTreeExpandChange;` |
| `OnDetailExpandChange: TsgcGridRowExpandEvent` | [TsgcGridRowExpandEvent](../types/TsgcGridRowExpandEvent.md) | `__property TsgcGridRowExpandEvent OnDetailExpandChange;` |
| `OnGetDetailData: TsgcGridGetDetailDataEvent` | [TsgcGridGetDetailDataEvent](../types/TsgcGridGetDetailDataEvent.md) | `__property TsgcGridGetDetailDataEvent OnGetDetailData;` |
| `OnDetailCellClick: TsgcGridDetailCellEvent` | [TsgcGridDetailCellEvent](../types/TsgcGridDetailCellEvent.md) | `__property TsgcGridDetailCellEvent OnDetailCellClick;` |
| `OnGetDetailCellStyle: TsgcGridDetailCellStyleEvent` | [TsgcGridDetailCellStyleEvent](../types/TsgcGridDetailCellStyleEvent.md) | `__property TsgcGridDetailCellStyleEvent OnGetDetailCellStyle;` |
| `OnGetDetailCellFont: TsgcGridDetailCellFontEvent` | [TsgcGridDetailCellFontEvent](../types/TsgcGridDetailCellFontEvent.md) | `__property TsgcGridDetailCellFontEvent OnGetDetailCellFont;` |
| `OnBeforeEdit: TsgcGridBeforeEditEvent` | [TsgcGridBeforeEditEvent](../types/TsgcGridBeforeEditEvent.md) | `__property TsgcGridBeforeEditEvent OnBeforeEdit;` |
| `OnValidate: TsgcGridValidateEvent` | [TsgcGridValidateEvent](../types/TsgcGridValidateEvent.md) | `__property TsgcGridValidateEvent OnValidate;` |
| `OnEdited: TsgcGridEditedEvent` | [TsgcGridEditedEvent](../types/TsgcGridEditedEvent.md) | `__property TsgcGridEditedEvent OnEdited;` |
| `OnEditError: TsgcGridEditErrorEvent` | [TsgcGridEditErrorEvent](../types/TsgcGridEditErrorEvent.md) | `__property TsgcGridEditErrorEvent OnEditError;` |

## Methods

Delphi

```pascal
procedure ScrollToRow(aRow: Integer);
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
procedure LoadFromXLSX(aStream: TStream; const aSheetName: string = '');
function AddSheet(const aName: string = ''): Integer;
function DeleteSheet(aIndex: Integer): Boolean;
function RenameSheet(aIndex: Integer; const aName: string): Boolean;
function MoveSheet(aFrom, aTo: Integer): Boolean;
procedure ServerFetchRequired;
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
function InsertRow: Boolean;
function DeleteSelectedRows: Integer;
function StartEdit(aRow, aCol: Integer): Boolean;
function CommitEdit: Boolean;
procedure CancelEdit;
function CreatePrintSource: TsgcUIPageSource;
procedure Print(aShowDialog: Boolean = True);
function ShowPrintPreview: Boolean;
procedure ExportToPDF(const aFileName: string);
procedure ContentChanged;
procedure OverlayChanged;
function ClientToLogical(const aPoint: TPoint): TPoint;
function LogicalToClient(const aRect: TRect): TRect;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
void __fastcall ScrollToRow(int aRow);
int __fastcall RowAt(int X, int Y);
int __fastcall ColAt(int X, int Y);
void __fastcall SaveToPNG(const UnicodeString aFileName, int aWidth, int aHeight);
void __fastcall SaveToSVG(const UnicodeString aFileName, int aWidth, int aHeight);
void __fastcall GroupBy(const UnicodeString *aFieldNames, const NativeInt aFieldNames_High);
void __fastcall ClearGrouping();
void __fastcall ExpandAll();
void __fastcall CollapseAll();
void __fastcall ExpandGroup(int aGroup);
void __fastcall CollapseGroup(int aGroup);
int __fastcall GroupCount();
TsgcGridGroupInfo __fastcall GroupInfo(int aGroup);
System::Variant __fastcall FooterSummary(int aCol);
UnicodeString __fastcall FooterSummaryText(int aCol);
void __fastcall ExpandNode(int aRow);
void __fastcall CollapseNode(int aRow);
void __fastcall ExpandDetail(int aRow);
void __fastcall CollapseDetail(int aRow);
bool __fastcall DetailExpanded(int aRow);
TsgcGridData * __fastcall DetailData(int aRow);
void __fastcall SaveToXLSX(TStream * aStream, const UnicodeString aSheetName = 'Sheet1');
void __fastcall LoadFromXLSX(TStream * aStream, const UnicodeString aSheetName = '');
int __fastcall AddSheet(const UnicodeString aName = '');
bool __fastcall DeleteSheet(int aIndex);
bool __fastcall RenameSheet(int aIndex, const UnicodeString aName);
bool __fastcall MoveSheet(int aFrom, int aTo);
void __fastcall ServerFetchRequired();
void __fastcall ShowFilterPopup(int aCol);
void __fastcall ClearColumnFilter(int aCol);
void __fastcall ClearColumnFilters();
bool __fastcall FindNext();
bool __fastcall FindPrevious();
void __fastcall ShowColumnChooser();
void __fastcall BestFitColumn(int aCol);
void __fastcall BestFitColumns();
UnicodeString __fastcall SaveLayoutToString();
bool __fastcall LoadLayoutFromString(const UnicodeString aText);
void __fastcall SaveLayoutToStream(TStream * aStream);
bool __fastcall LoadLayoutFromStream(TStream * aStream);
void __fastcall SaveLayoutToFile(const UnicodeString aFileName);
bool __fastcall LoadLayoutFromFile(const UnicodeString aFileName);
void __fastcall SaveLayoutNow();
void __fastcall ResetLayout();
void __fastcall BeforeDestruction();
bool __fastcall CellSelected(int aRow, int aCol);
TsgcGridIntArray __fastcall SelectedRows();
void __fastcall GetSelectedKeys(TStrings * aKeys);
TsgcGridCellRange __fastcall SelectionRange();
void __fastcall SelectAll();
void __fastcall ClearSelection();
void __fastcall InvertSelection();
void __fastcall LinkClick(int aRow, int aCol);
UnicodeString __fastcall SelectionToText();
bool __fastcall PasteFromClipboard();
bool __fastcall PasteText(const UnicodeString aText);
bool __fastcall FillRange(const TsgcGridCellRange &aSource, const TsgcGridCellRange &aTarget);
bool __fastcall FormatSelection(const TsgcGridCellFormat &aFormat, TsgcGridCellFormatParts aParts);
bool __fastcall ToggleSelectionFontStyle(TsgcGridFontStyle aStyle);
bool __fastcall ClearSelectionFormat();
TsgcGridCellFormat __fastcall SelectionFormat();
bool __fastcall Undo();
bool __fastcall Redo();
bool __fastcall CanUndo();
bool __fastcall CanRedo();
void __fastcall ClearUndo();
bool __fastcall InsertRow();
int __fastcall DeleteSelectedRows();
bool __fastcall StartEdit(int aRow, int aCol);
bool __fastcall CommitEdit();
void __fastcall CancelEdit();
TsgcUIPageSource * __fastcall CreatePrintSource();
void __fastcall Print(bool aShowDialog = True);
bool __fastcall ShowPrintPreview();
void __fastcall ExportToPDF(const UnicodeString aFileName);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TPoint __fastcall ClientToLogical(const TPoint &aPoint);
TRect __fastcall LogicalToClient(const TRect &aRect);
TsgcUIAccElement * __fastcall GetAccRoot();
```

