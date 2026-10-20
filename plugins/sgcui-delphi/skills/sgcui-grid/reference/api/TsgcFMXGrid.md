# TsgcFMXGrid

unit: sgcGrid_FMX

Add `sgcGrid_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Sheets: TsgcGridWorkbook (read-only)` | [TsgcGridWorkbook](../types/TsgcGridWorkbook.md) | `__property TsgcGridWorkbook * Sheets /* read-only */;` |
| `ActiveSheet: Integer` | `Integer` | `__property int ActiveSheet;` |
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
| `Editor: TControl (read-only)` | `TControl` | `__property TControl * Editor /* read-only */;` |
| `EditRow: Integer (read-only)` | `Integer` | `__property int EditRow /* read-only */;` |
| `EditCol: Integer (read-only)` | `Integer` | `__property int EditCol /* read-only */;` |
| `VertBarVisible: Boolean (read-only)` | `Boolean` | `__property bool VertBarVisible /* read-only */;` |
| `HorzBarVisible: Boolean (read-only)` | `Boolean` | `__property bool HorzBarVisible /* read-only */;` |
| `BorderStyle: TsgcGridBorderStyle` | [TsgcGridBorderStyle](../types/TsgcGridBorderStyle.md) | `__property TsgcGridBorderStyle BorderStyle;` |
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
| `RowDragMode: TsgcGridRowDragMode` | [TsgcGridRowDragMode](../types/TsgcGridRowDragMode.md) | `__property TsgcGridRowDragMode RowDragMode;` |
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
| `Align` |  | `__property Align;` |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |
| `CanFocus` |  | `__property CanFocus;` |
| `ClipChildren: Boolean` | `Boolean` | `__property bool ClipChildren;` |
| `ClipParent: Boolean` | `Boolean` | `__property bool ClipParent;` |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |
| `Locked: Boolean` | `Boolean` | `__property bool Locked;` |
| `Height` |  | `__property Height;` |
| `HitTest` |  | `__property HitTest;` |
| `Padding` |  | `__property Padding;` |
| `Opacity` |  | `__property Opacity;` |
| `Margins` |  | `__property Margins;` |
| `PopupMenu` |  | `__property PopupMenu;` |
| `Position` |  | `__property Position;` |
| `Size` |  | `__property Size;` |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `Width` |  | `__property Width;` |
| `Hint: string` | `string` | `__property UnicodeString Hint;` |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |
| `ShowTruncatedHints: Boolean` | `Boolean` | `__property bool ShowTruncatedHints;` |
| `ImagePreviewSize: Integer` | `Integer` | `__property int ImagePreviewSize;` |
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
| `Tree: TsgcGridTreeOptions` | [TsgcGridTreeOptions](../types/TsgcGridTreeOptions.md) | `__property TsgcGridTreeOptions * Tree;` |
| `Detail: TsgcGridDetailOptions` | [TsgcGridDetailOptions](../types/TsgcGridDetailOptions.md) | `__property TsgcGridDetailOptions * Detail;` |
| `UndoLimit: Integer` | `Integer` | `__property int UndoLimit;` |
| `AllowInsert: Boolean` | `Boolean` | `__property bool AllowInsert;` |
| `AllowDelete: Boolean` | `Boolean` | `__property bool AllowDelete;` |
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
| `OnGetCellHint: TsgcGridCellHintEvent` | [TsgcGridCellHintEvent](../types/TsgcGridCellHintEvent.md) | `__property TsgcGridCellHintEvent OnGetCellHint;` |
| `OnCellClick: TsgcFMXGridCellEvent` | [TsgcFMXGridCellEvent](../types/TsgcFMXGridCellEvent.md) | `__property TsgcFMXGridCellEvent OnCellClick;` |
| `OnLinkClick: TsgcGridLinkClickEvent` | [TsgcGridLinkClickEvent](../types/TsgcGridLinkClickEvent.md) | `__property TsgcGridLinkClickEvent OnLinkClick;` |
| `OnCellDblClick: TsgcFMXGridCellEvent` | [TsgcFMXGridCellEvent](../types/TsgcFMXGridCellEvent.md) | `__property TsgcFMXGridCellEvent OnCellDblClick;` |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChange;` |
| `OnSortChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSortChange;` |
| `OnHeaderClick: TsgcGridHeaderClickEvent` | [TsgcGridHeaderClickEvent](../types/TsgcGridHeaderClickEvent.md) | `__property TsgcGridHeaderClickEvent OnHeaderClick;` |
| `OnHeaderButtonClick: TsgcFMXGridColumnEvent` | [TsgcFMXGridColumnEvent](../types/TsgcFMXGridColumnEvent.md) | `__property TsgcFMXGridColumnEvent OnHeaderButtonClick;` |
| `OnStartRowDrag: TsgcGridStartRowDragEvent` | [TsgcGridStartRowDragEvent](../types/TsgcGridStartRowDragEvent.md) | `__property TsgcGridStartRowDragEvent OnStartRowDrag;` |
| `OnColumnResized: TsgcFMXGridColumnEvent` | [TsgcFMXGridColumnEvent](../types/TsgcFMXGridColumnEvent.md) | `__property TsgcFMXGridColumnEvent OnColumnResized;` |
| `OnViewChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnViewChange;` |
| `OnRenderError: TsgcGridRenderErrorEvent` | [TsgcGridRenderErrorEvent](../types/TsgcGridRenderErrorEvent.md) | `__property TsgcGridRenderErrorEvent OnRenderError;` |
| `OnFilterChange: TsgcFMXGridColumnEvent` | [TsgcFMXGridColumnEvent](../types/TsgcFMXGridColumnEvent.md) | `__property TsgcFMXGridColumnEvent OnFilterChange;` |
| `OnSaveLayout: TsgcGridSaveLayoutEvent` | [TsgcGridSaveLayoutEvent](../types/TsgcGridSaveLayoutEvent.md) | `__property TsgcGridSaveLayoutEvent OnSaveLayout;` |
| `OnLoadLayout: TsgcGridLoadLayoutEvent` | [TsgcGridLoadLayoutEvent](../types/TsgcGridLoadLayoutEvent.md) | `__property TsgcGridLoadLayoutEvent OnLoadLayout;` |
| `OnColumnMoved: TsgcGridColumnMovedEvent` | [TsgcGridColumnMovedEvent](../types/TsgcGridColumnMovedEvent.md) | `__property TsgcGridColumnMovedEvent OnColumnMoved;` |
| `OnGetCellStyle: TsgcGridCellStyleEvent` | [TsgcGridCellStyleEvent](../types/TsgcGridCellStyleEvent.md) | `__property TsgcGridCellStyleEvent OnGetCellStyle;` |
| `OnGetRowIndicator: TsgcGridGetRowIndicatorEvent` | [TsgcGridGetRowIndicatorEvent](../types/TsgcGridGetRowIndicatorEvent.md) | `__property TsgcGridGetRowIndicatorEvent OnGetRowIndicator;` |
| `OnGetCellImage: TsgcGridGetCellImageEvent` | [TsgcGridGetCellImageEvent](../types/TsgcGridGetCellImageEvent.md) | `__property TsgcGridGetCellImageEvent OnGetCellImage;` |
| `OnGetCellFont: TsgcGridCellFontEvent` | [TsgcGridCellFontEvent](../types/TsgcGridCellFontEvent.md) | `__property TsgcGridCellFontEvent OnGetCellFont;` |
| `OnGetTagStyle: TsgcGridGetTagStyleEvent` | [TsgcGridGetTagStyleEvent](../types/TsgcGridGetTagStyleEvent.md) | `__property TsgcGridGetTagStyleEvent OnGetTagStyle;` |
| `OnCustomDrawCell: TsgcGridCustomDrawCellEvent` | [TsgcGridCustomDrawCellEvent](../types/TsgcGridCustomDrawCellEvent.md) | `__property TsgcGridCustomDrawCellEvent OnCustomDrawCell;` |
| `OnGroupingChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnGroupingChange;` |
| `OnGroupExpandChange: TsgcFMXGridGroupExpandEvent` | [TsgcFMXGridGroupExpandEvent](../types/TsgcFMXGridGroupExpandEvent.md) | `__property TsgcFMXGridGroupExpandEvent OnGroupExpandChange;` |
| `OnGetGroupText: TsgcGridGetGroupTextEvent` | [TsgcGridGetGroupTextEvent](../types/TsgcGridGetGroupTextEvent.md) | `__property TsgcGridGetGroupTextEvent OnGetGroupText;` |
| `OnTreeExpandChange: TsgcFMXGridRowExpandEvent` | [TsgcFMXGridRowExpandEvent](../types/TsgcFMXGridRowExpandEvent.md) | `__property TsgcFMXGridRowExpandEvent OnTreeExpandChange;` |
| `OnDetailExpandChange: TsgcFMXGridRowExpandEvent` | [TsgcFMXGridRowExpandEvent](../types/TsgcFMXGridRowExpandEvent.md) | `__property TsgcFMXGridRowExpandEvent OnDetailExpandChange;` |
| `OnGetDetailData: TsgcGridGetDetailDataEvent` | [TsgcGridGetDetailDataEvent](../types/TsgcGridGetDetailDataEvent.md) | `__property TsgcGridGetDetailDataEvent OnGetDetailData;` |
| `OnDetailCellClick: TsgcFMXGridDetailCellEvent` | [TsgcFMXGridDetailCellEvent](../types/TsgcFMXGridDetailCellEvent.md) | `__property TsgcFMXGridDetailCellEvent OnDetailCellClick;` |
| `OnGetDetailCellStyle: TsgcGridDetailCellStyleEvent` | [TsgcGridDetailCellStyleEvent](../types/TsgcGridDetailCellStyleEvent.md) | `__property TsgcGridDetailCellStyleEvent OnGetDetailCellStyle;` |
| `OnGetDetailCellFont: TsgcGridDetailCellFontEvent` | [TsgcGridDetailCellFontEvent](../types/TsgcGridDetailCellFontEvent.md) | `__property TsgcGridDetailCellFontEvent OnGetDetailCellFont;` |
| `OnBeforeEdit: TsgcGridBeforeEditEvent` | [TsgcGridBeforeEditEvent](../types/TsgcGridBeforeEditEvent.md) | `__property TsgcGridBeforeEditEvent OnBeforeEdit;` |
| `OnValidate: TsgcGridValidateEvent` | [TsgcGridValidateEvent](../types/TsgcGridValidateEvent.md) | `__property TsgcGridValidateEvent OnValidate;` |
| `OnEdited: TsgcGridEditedEvent` | [TsgcGridEditedEvent](../types/TsgcGridEditedEvent.md) | `__property TsgcGridEditedEvent OnEdited;` |
| `OnEditError: TsgcGridEditErrorEvent` | [TsgcGridEditErrorEvent](../types/TsgcGridEditErrorEvent.md) | `__property TsgcGridEditErrorEvent OnEditError;` |
| `OnBeforePaste: TsgcGridBeforePasteEvent` | [TsgcGridBeforePasteEvent](../types/TsgcGridBeforePasteEvent.md) | `__property TsgcGridBeforePasteEvent OnBeforePaste;` |
| `OnAfterPaste: TsgcGridRangeEvent` | [TsgcGridRangeEvent](../types/TsgcGridRangeEvent.md) | `__property TsgcGridRangeEvent OnAfterPaste;` |
| `OnBeforeDelete: TsgcGridBeforeDeleteEvent` | [TsgcGridBeforeDeleteEvent](../types/TsgcGridBeforeDeleteEvent.md) | `__property TsgcGridBeforeDeleteEvent OnBeforeDelete;` |
| `OnBeforeFill: TsgcGridBeforeFillEvent` | [TsgcGridBeforeFillEvent](../types/TsgcGridBeforeFillEvent.md) | `__property TsgcGridBeforeFillEvent OnBeforeFill;` |
| `OnAfterFill: TsgcGridRangeEvent` | [TsgcGridRangeEvent](../types/TsgcGridRangeEvent.md) | `__property TsgcGridRangeEvent OnAfterFill;` |
| `OnCreateEditor: TsgcFMXGridCreateEditorEvent` | [TsgcFMXGridCreateEditorEvent](../types/TsgcFMXGridCreateEditorEvent.md) | `__property TsgcFMXGridCreateEditorEvent OnCreateEditor;` |
| `OnGetEditorValue: TsgcFMXGridEditorValueEvent` | [TsgcFMXGridEditorValueEvent](../types/TsgcFMXGridEditorValueEvent.md) | `__property TsgcFMXGridEditorValueEvent OnGetEditorValue;` |
| `OnSetEditorValue: TsgcFMXGridEditorValueEvent` | [TsgcFMXGridEditorValueEvent](../types/TsgcFMXGridEditorValueEvent.md) | `__property TsgcFMXGridEditorValueEvent OnSetEditorValue;` |
| `OnGetLookupItems: TsgcGridGetLookupItemsEvent` | [TsgcGridGetLookupItemsEvent](../types/TsgcGridGetLookupItemsEvent.md) | `__property TsgcGridGetLookupItemsEvent OnGetLookupItems;` |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |
| `OnDragEnter` |  | `__property OnDragEnter;` |
| `OnDragLeave` |  | `__property OnDragLeave;` |
| `OnDragOver: TDragOverEvent` | `TDragOverEvent` | `__property TDragOverEvent OnDragOver;` |
| `OnDragDrop: TDragDropEvent` | `TDragDropEvent` | `__property TDragDropEvent OnDragDrop;` |
| `OnDragEnd` |  | `__property OnDragEnd;` |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` | `__property TMouseWheelEvent OnMouseWheel;` |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseEnter;` |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseLeave;` |
| `OnPainting` |  | `__property OnPainting;` |
| `OnPaint` |  | `__property OnPaint;` |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |
| `OnResized` |  | `__property OnResized;` |

## Methods

Delphi

```pascal
procedure ScrollToRow(aRow: Integer);
function RowAt(X, Y: Single): Integer;
function ColAt(X, Y: Single): Integer;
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
function SheetCount: Integer;
function AddSheet(const aName: string = ''): Integer;
function DeleteSheet(aIndex: Integer): Boolean;
function RenameSheet(aIndex: Integer; const aName: string): Boolean;
function MoveSheet(aFrom, aTo: Integer): Boolean;
procedure ExpandNode(aRow: Integer);
procedure CollapseNode(aRow: Integer);
procedure ExpandDetail(aRow: Integer);
procedure CollapseDetail(aRow: Integer);
function DetailExpanded(aRow: Integer): Boolean;
function DetailData(aRow: Integer): TsgcGridData;
procedure SaveToXLSX(aStream: TStream; const aSheetName: string = 'Sheet1');
procedure LoadFromXLSX(aStream: TStream; const aSheetName: string = '');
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
procedure ServerFetchRequired;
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
procedure GridLocateKey(const aKey: string);
function StartEdit(aRow, aCol: Integer): Boolean;
function CommitEdit: Boolean;
procedure CancelEdit;
function CreatePrintSource: TsgcUIPageSource;
procedure Print(aShowDialog: Boolean = True);
function ShowPrintPreview: Boolean;
procedure ExportToPDF(const aFileName: string);
class function DetectPixelOrder(var aData: TBitmapData) : TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
void __fastcall ScrollToRow(int aRow);
int __fastcall RowAt(float X, float Y);
int __fastcall ColAt(float X, float Y);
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
int __fastcall SheetCount();
int __fastcall AddSheet(const UnicodeString aName = '');
bool __fastcall DeleteSheet(int aIndex);
bool __fastcall RenameSheet(int aIndex, const UnicodeString aName);
bool __fastcall MoveSheet(int aFrom, int aTo);
void __fastcall ExpandNode(int aRow);
void __fastcall CollapseNode(int aRow);
void __fastcall ExpandDetail(int aRow);
void __fastcall CollapseDetail(int aRow);
bool __fastcall DetailExpanded(int aRow);
TsgcGridData * __fastcall DetailData(int aRow);
void __fastcall SaveToXLSX(TStream * aStream, const UnicodeString aSheetName = 'Sheet1');
void __fastcall LoadFromXLSX(TStream * aStream, const UnicodeString aSheetName = '');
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
void __fastcall ServerFetchRequired();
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
void __fastcall GridLocateKey(const UnicodeString aKey);
bool __fastcall StartEdit(int aRow, int aCol);
bool __fastcall CommitEdit();
void __fastcall CancelEdit();
TsgcUIPageSource * __fastcall CreatePrintSource();
void __fastcall Print(bool aShowDialog = True);
bool __fastcall ShowPrintPreview();
void __fastcall ExportToPDF(const UnicodeString aFileName);
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

