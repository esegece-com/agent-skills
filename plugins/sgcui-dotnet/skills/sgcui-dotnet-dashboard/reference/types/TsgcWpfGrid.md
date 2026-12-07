# TsgcWpfGrid

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid.Wpf

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `int ActiveSheet { get; set; }` | `int` |
| `bool AllowDelete { get; set; }` | `bool` |
| `bool AllowInsert { get; set; }` | `bool` |
| `bool AllowRowMove { get; set; }` | `bool` |
| `bool AlternateRows { get; set; }` | `bool` |
| `bool AutoFitColumns { get; set; }` | `bool` |
| `bool AutoGenerateColumns { get; set; }` | `bool` |
| `bool AutoSaveLayout { get; set; }` | `bool` |
| `TsgcGridBands Bands { get; }` | [TsgcGridBands](TsgcGridBands.md) |
| `bool BestFitOnDblClick { get; set; }` | `bool` |
| `int BestFitSampleRows { get; set; }` | `int` |
| `TsgcGridBorderStyle BorderStyle { get; set; }` | [TsgcGridBorderStyle](TsgcGridBorderStyle.md) |
| `TsgcGridCardOptions CardOptions { get; set; }` | [TsgcGridCardOptions](TsgcGridCardOptions.md) |
| `TsgcGridImageList CellImages { get; }` | [TsgcGridImageList](TsgcGridImageList.md) |
| `bool ColumnMoving { get; set; }` | `bool` |
| `TsgcGridColumns Columns { get; }` | [TsgcGridColumns](TsgcGridColumns.md) |
| `TsgcGridData Data { get; }` | [TsgcGridData](TsgcGridData.md) |
| `TsgcGridDetailOptions Detail { get; }` | [TsgcGridDetailOptions](TsgcGridDetailOptions.md) |
| `int EditCol { get; }` | `int` |
| `int EditRow { get; }` | `int` |
| `FrameworkElement Editor { get; }` | `FrameworkElement` |
| `bool EditorActive { get; }` | `bool` |
| `bool ExcelMode { get; set; }` | `bool` |
| `string FilterText { get; set; }` | `string` |
| `bool FindOnlyMatches { get; set; }` | `bool` |
| `string FindText { get; set; }` | `string` |
| `int FirstDayOfWeek { get; set; }` | `int` |
| `uint FlashChangedColor { get; set; }` | `uint` |
| `bool FlashChanges { get; set; }` | `bool` |
| `uint FlashDownColor { get; set; }` | `uint` |
| `int FlashDuration { get; set; }` | `int` |
| `TsgcGridFlashMode FlashMode { get; set; }` | [TsgcGridFlashMode](TsgcGridFlashMode.md) |
| `uint FlashUpColor { get; set; }` | `uint` |
| `int FocusedLine { get; set; }` | `int` |
| `double FontSize { get; set; }` | `double` |
| `TsgcGridFormatRules FormatRules { get; }` | [TsgcGridFormatRules](TsgcGridFormatRules.md) |
| `uint FrameCount { get; }` | `uint` |
| `int FrozenColumns { get; set; }` | `int` |
| `int FrozenRows { get; set; }` | `int` |
| `bool GridLinesH { get; set; }` | `bool` |
| `bool GridLinesV { get; set; }` | `bool` |
| `int GroupIndent { get; set; }` | `int` |
| `int GroupPanelHeight { get; set; }` | `int` |
| `bool GroupSummaries { get; set; }` | `bool` |
| `bool GroupsExpanded { get; set; }` | `bool` |
| `int HeaderHeight { get; set; }` | `int` |
| `int HeaderLines { get; set; }` | `int` |
| `bool HeaderMenu { get; set; }` | `bool` |
| `TsgcGridHeaderCommands HeaderMenuCommands { get; set; }` | [TsgcGridHeaderCommands](TsgcGridHeaderCommands.md) |
| `bool HorzBarVisible { get; }` | `bool` |
| `int ImageCacheCount { get; set; }` | `int` |
| `int ImagePreviewSize { get; set; }` | `int` |
| `IEnumerable<ImageSource> Images { get; set; }` | `IEnumerable<ImageSource>` |
| `bool? IsSynchronizedWithCurrentItem { get; set; }` | `bool?` |
| `TsgcGridSource_Items ItemsBinding { get; }` | [TsgcGridSource_Items](TsgcGridSource_Items.md) |
| `IEnumerable ItemsSource { get; set; }` | `IEnumerable` |
| `bool ItemsWriteBack { get; set; }` | `bool` |
| `string KeyMember { get; set; }` | `string` |
| `string LayoutStorageKey { get; set; }` | `string` |
| `TsgcGridLineView Lines { get; }` | [TsgcGridLineView](TsgcGridLineView.md) |
| `int MaxFPS { get; set; }` | `int` |
| `int MaxRows { get; set; }` | `int` |
| `TsgcGridCustomDrawCellEvent OnCustomDrawCell { get; set; }` | [TsgcGridCustomDrawCellEvent](TsgcGridCustomDrawCellEvent.md) |
| `TsgcGridCellFontEvent OnGetCellFont { get; set; }` | [TsgcGridCellFontEvent](TsgcGridCellFontEvent.md) |
| `TsgcGridGetCellImageEvent OnGetCellImage { get; set; }` | [TsgcGridGetCellImageEvent](TsgcGridGetCellImageEvent.md) |
| `TsgcGridCellStyleEvent OnGetCellStyle { get; set; }` | [TsgcGridCellStyleEvent](TsgcGridCellStyleEvent.md) |
| `TsgcGridDetailCellFontEvent OnGetDetailCellFont { get; set; }` | [TsgcGridDetailCellFontEvent](TsgcGridDetailCellFontEvent.md) |
| `TsgcGridDetailCellStyleEvent OnGetDetailCellStyle { get; set; }` | [TsgcGridDetailCellStyleEvent](TsgcGridDetailCellStyleEvent.md) |
| `TsgcGridGetRowIndicatorEvent OnGetRowIndicator { get; set; }` | [TsgcGridGetRowIndicatorEvent](TsgcGridGetRowIndicatorEvent.md) |
| `TsgcGridGetTagStyleEvent OnGetTagStyle { get; set; }` | [TsgcGridGetTagStyleEvent](TsgcGridGetTagStyleEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `string PreviewColumn { get; set; }` | `string` |
| `bool PreviewExport { get; set; }` | `bool` |
| `int PreviewIndent { get; set; }` | `int` |
| `int PreviewLines { get; set; }` | `int` |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](TsgcUIPageSettings.md) |
| `bool ReadOnly { get; set; }` | `bool` |
| `TsgcGridRenderer Renderer { get; }` | [TsgcGridRenderer](TsgcGridRenderer.md) |
| `TsgcGridRowDragMode RowDragMode { get; set; }` | [TsgcGridRowDragMode](TsgcGridRowDragMode.md) |
| `TsgcGridRowHeaderOptions RowHeader { get; set; }` | [TsgcGridRowHeaderOptions](TsgcGridRowHeaderOptions.md) |
| `int RowHeight { get; set; }` | `int` |
| `int RowLines { get; set; }` | `int` |
| `int ScrollX { get; set; }` | `int` |
| `int SelectedCol { get; set; }` | `int` |
| `object SelectedItem { get; set; }` | `object` |
| `string SelectedKey { get; }` | `string` |
| `int SelectedRow { get; set; }` | `int` |
| `int SelectedRowCount { get; }` | `int` |
| `TsgcGridSelection Selection { get; }` | [TsgcGridSelection](TsgcGridSelection.md) |
| `uint SelectionColor { get; set; }` | `uint` |
| `TsgcGridSelectionMode SelectionMode { get; set; }` | [TsgcGridSelectionMode](TsgcGridSelectionMode.md) |
| `uint SelectionTextColor { get; set; }` | `uint` |
| `int SheetCount { get; }` | `int` |
| `TsgcGridWorkbook Sheets { get; }` | [TsgcGridWorkbook](TsgcGridWorkbook.md) |
| `bool ShowFilterButtons { get; set; }` | `bool` |
| `bool ShowFilterRow { get; set; }` | `bool` |
| `bool ShowFindPanel { get; set; }` | `bool` |
| `bool ShowFooter { get; set; }` | `bool` |
| `bool ShowGroupPanel { get; set; }` | `bool` |
| `bool ShowPreview { get; set; }` | `bool` |
| `bool ShowSheetTabs { get; set; }` | `bool` |
| `bool ShowTruncatedHints { get; set; }` | `bool` |
| `bool ShowValidationErrors { get; set; }` | `bool` |
| `TsgcUISpellChecker SpellChecker { get; set; }` | [TsgcUISpellChecker](TsgcUISpellChecker.md) |
| `TsgcGridSummaryScope SummaryScope { get; set; }` | [TsgcGridSummaryScope](TsgcGridSummaryScope.md) |
| `bool TailMode { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `int TopRow { get; set; }` | `int` |
| `TsgcGridTreeOptions Tree { get; }` | [TsgcGridTreeOptions](TsgcGridTreeOptions.md) |
| `int UndoLimit { get; set; }` | `int` |
| `bool VertBarVisible { get; }` | `bool` |
| `TsgcGridViewStyle ViewStyle { get; set; }` | [TsgcGridViewStyle](TsgcGridViewStyle.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnAfterFill` | [TsgcGridRangeEvent](TsgcGridRangeEvent.md) |
| `OnAfterPaint` | `EventHandler` |
| `OnAfterPaste` | [TsgcGridRangeEvent](TsgcGridRangeEvent.md) |
| `OnBeforeDelete` | [TsgcGridBeforeDeleteEvent](TsgcGridBeforeDeleteEvent.md) |
| `OnBeforeEdit` | [TsgcGridBeforeEditEvent](TsgcGridBeforeEditEvent.md) |
| `OnBeforeFill` | [TsgcGridBeforeFillEvent](TsgcGridBeforeFillEvent.md) |
| `OnBeforePaste` | [TsgcGridBeforePasteEvent](TsgcGridBeforePasteEvent.md) |
| `OnBeforeSheetDelete` | [TsgcGridSheetAllowEvent](TsgcGridSheetAllowEvent.md) |
| `OnCellClick` | [TsgcGridCellEvent](TsgcGridCellEvent.md) |
| `OnCellDblClick` | [TsgcGridCellEvent](TsgcGridCellEvent.md) |
| `OnColumnMoved` | [TsgcGridColumnMovedEvent](TsgcGridColumnMovedEvent.md) |
| `OnColumnResized` | [TsgcGridColumnEvent](TsgcGridColumnEvent.md) |
| `OnCreateEditor` | [TsgcWpfGridCreateEditorEvent](TsgcWpfGridCreateEditorEvent.md) |
| `OnDetailCellClick` | [TsgcGridDetailCellEvent](TsgcGridDetailCellEvent.md) |
| `OnDetailExpandChange` | [TsgcGridRowExpandEvent](TsgcGridRowExpandEvent.md) |
| `OnEditError` | [TsgcGridEditErrorEvent](TsgcGridEditErrorEvent.md) |
| `OnEdited` | [TsgcGridEditedEvent](TsgcGridEditedEvent.md) |
| `OnEditorChange` | `EventHandler` |
| `OnFilterChange` | [TsgcGridColumnEvent](TsgcGridColumnEvent.md) |
| `OnGetCellHint` | [TsgcGridCellHintEvent](TsgcGridCellHintEvent.md) |
| `OnGetDetailData` | [TsgcGridGetDetailDataEvent](TsgcGridGetDetailDataEvent.md) |
| `OnGetEditorValue` | [TsgcWpfGridEditorValueEvent](TsgcWpfGridEditorValueEvent.md) |
| `OnGetGroupText` | [TsgcGridGetGroupTextEvent](TsgcGridGetGroupTextEvent.md) |
| `OnGetLookupItems` | [TsgcGridGetLookupItemsEvent](TsgcGridGetLookupItemsEvent.md) |
| `OnGroupExpandChange` | [TsgcGridGroupExpandEvent](TsgcGridGroupExpandEvent.md) |
| `OnGroupingChange` | `EventHandler` |
| `OnHeaderButtonClick` | [TsgcGridColumnEvent](TsgcGridColumnEvent.md) |
| `OnHeaderClick` | [TsgcGridHeaderClickEvent](TsgcGridHeaderClickEvent.md) |
| `OnLinkClick` | [TsgcGridLinkClickEvent](TsgcGridLinkClickEvent.md) |
| `OnLoadLayout` | [TsgcGridLoadLayoutEvent](TsgcGridLoadLayoutEvent.md) |
| `OnRenderError` | [TsgcGridRenderErrorEvent](TsgcGridRenderErrorEvent.md) |
| `OnRowMoved` | [TsgcGridRowMovedEvent](TsgcGridRowMovedEvent.md) |
| `OnRowMoving` | [TsgcGridRowMovingEvent](TsgcGridRowMovingEvent.md) |
| `OnRowPinned` | [TsgcGridRowPinnedEvent](TsgcGridRowPinnedEvent.md) |
| `OnSaveLayout` | [TsgcGridSaveLayoutEvent](TsgcGridSaveLayoutEvent.md) |
| `OnSelectionChange` | `EventHandler` |
| `OnSetEditorValue` | [TsgcWpfGridEditorValueEvent](TsgcWpfGridEditorValueEvent.md) |
| `OnSheetChange` | `EventHandler` |
| `OnSheetChanging` | [TsgcGridSheetAllowEvent](TsgcGridSheetAllowEvent.md) |
| `OnSortChange` | `EventHandler` |
| `OnStartRowDrag` | [TsgcGridStartRowDragEvent](TsgcGridStartRowDragEvent.md) |
| `OnTreeExpandChange` | [TsgcGridRowExpandEvent](TsgcGridRowExpandEvent.md) |
| `OnValidate` | [TsgcGridValidateEvent](TsgcGridValidateEvent.md) |
| `OnViewChange` | `EventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `int AddSheet(string aName)` | `int` |
| `void BeginInit()` | `void` |
| `void BestFitColumn(int aCol)` | `void` |
| `void BestFitColumns()` | `void` |
| `bool CanMoveRows()` | `bool` |
| `bool CanRedo()` | `bool` |
| `bool CanUndo()` | `bool` |
| `void CancelEdit()` | `void` |
| `bool CellSelected(int aRow, int aCol)` | `bool` |
| `void ClearColumnFilter(int aCol)` | `void` |
| `void ClearColumnFilters()` | `void` |
| `void ClearGrouping()` | `void` |
| `void ClearPinnedRows()` | `void` |
| `void ClearSelection()` | `void` |
| `bool ClearSelectionFormat()` | `bool` |
| `void ClearUndo()` | `void` |
| `void ClearValidationErrors()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `int ColAt(double X, double Y)` | `int` |
| `void CollapseAll()` | `void` |
| `void CollapseDetail(int aRow)` | `void` |
| `void CollapseGroup(int aGroup)` | `void` |
| `void CollapseNode(int aRow)` | `void` |
| `bool CommitEdit()` | `bool` |
| `void ContentChanged()` | `void` |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](TsgcUIPageSource.md) |
| `int DeleteSelectedRows()` | `int` |
| `bool DeleteSheet(int aIndex)` | `bool` |
| `TsgcGridData DetailData(int aRow)` | [TsgcGridData](TsgcGridData.md) |
| `bool DetailExpanded(int aRow)` | `bool` |
| `void EndInit()` | `void` |
| `void ExpandAll()` | `void` |
| `void ExpandDetail(int aRow)` | `void` |
| `void ExpandGroup(int aGroup)` | `void` |
| `void ExpandNode(int aRow)` | `void` |
| `void ExportToPDF(string aFileName)` | `void` |
| `void ExportToPDF(Stream aStream)` | `void` |
| `bool FillRange(TsgcGridCellRange aSource, TsgcGridCellRange aTarget)` | `bool` |
| `bool FindNext()` | `bool` |
| `bool FindPrevious()` | `bool` |
| `object FooterSummary(int aCol)` | `object` |
| `string FooterSummaryText(int aCol)` | `string` |
| `bool FormatSelection(TsgcGridCellFormat aFormat, TsgcGridCellFormatParts aParts)` | `bool` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](TsgcUIAccElement.md) |
| `void GetPinnedRows(TsgcGridPinPosition aPosition, IList<string> aKeys)` | `void` |
| `void GetSelectedKeys(IList<string> aKeys)` | `void` |
| `void GroupBy(string[] aFieldNames)` | `void` |
| `int GroupCount()` | `int` |
| `TsgcGridGroupInfo GroupInfo(int aGroup)` | [TsgcGridGroupInfo](TsgcGridGroupInfo.md) |
| `bool InsertRow()` | `bool` |
| `void InvertSelection()` | `void` |
| `void LinkClick(int aRow, int aCol)` | `void` |
| `void LoadFromXLSX(Stream aStream, string aSheetName)` | `void` |
| `void LoadFromXLSX(string aFileName, string aSheetName)` | `void` |
| `bool LoadLayoutFromFile(string aFileName)` | `bool` |
| `bool LoadLayoutFromStream(Stream aStream)` | `bool` |
| `bool LoadLayoutFromString(string aText)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `bool MoveRow(int aFromRow, int aToRow)` | `bool` |
| `bool MoveRows(IList<string> aKeys, int aBefore)` | `bool` |
| `bool MoveSheet(int aFrom, int aTo)` | `bool` |
| `void OverlayChanged()` | `void` |
| `bool PasteFromClipboard()` | `bool` |
| `bool PasteText(string aText)` | `bool` |
| `void PinRow(string aKey, TsgcGridPinPosition aPosition)` | `void` |
| `void Print(bool aShowDialog)` | `void` |
| `bool Redo()` | `bool` |
| `bool RenameSheet(int aIndex, string aName)` | `bool` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void ResetLayout()` | `void` |
| `int RowAt(double X, double Y)` | `int` |
| `TsgcGridPinPosition RowPinPosition(int aRow)` | [TsgcGridPinPosition](TsgcGridPinPosition.md) |
| `bool RowSelected(int aRow)` | `bool` |
| `void SaveLayoutNow()` | `void` |
| `void SaveLayoutToFile(string aFileName)` | `void` |
| `void SaveLayoutToStream(Stream aStream)` | `void` |
| `string SaveLayoutToString()` | `string` |
| `void SaveToCSV(Stream aStream, TsgcGridIOExportOptions aOptions, char aDelimiter, bool aInvariant)` | `void` |
| `void SaveToCSV(string aFileName, TsgcGridIOExportOptions aOptions, char aDelimiter, bool aInvariant)` | `void` |
| `void SaveToDOCX(Stream aStream, string aTitle, TsgcGridExportOptions aOptions)` | `void` |
| `void SaveToDOCX(string aFileName, string aTitle, TsgcGridExportOptions aOptions)` | `void` |
| `void SaveToHTML(Stream aStream, string aTitle, TsgcGridExportOptions aOptions)` | `void` |
| `void SaveToHTML(string aFileName, string aTitle, TsgcGridExportOptions aOptions)` | `void` |
| `void SaveToJSON(Stream aStream, TsgcGridIOExportOptions aOptions)` | `void` |
| `void SaveToJSON(string aFileName, TsgcGridIOExportOptions aOptions)` | `void` |
| `void SaveToPNG(string aFileName, int aWidth, int aHeight)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight)` | `void` |
| `void SaveToXLSX(Stream aStream, string aSheetName)` | `void` |
| `void SaveToXLSX(string aFileName, string aSheetName)` | `void` |
| `void ScrollToRow(int aRow)` | `void` |
| `void SelectAll()` | `void` |
| `int[] SelectedRows()` | `int[]` |
| `TsgcGridCellFormat SelectionFormat()` | [TsgcGridCellFormat](TsgcGridCellFormat.md) |
| `TsgcGridCellRange SelectionRange()` | [TsgcGridCellRange](TsgcGridCellRange.md) |
| `string SelectionToText()` | `string` |
| `void ServerFetchRequired()` | `void` |
| `void SetRowSelected(int aRow, bool aValue)` | `void` |
| `void ShowColumnChooser()` | `void` |
| `void ShowFilterPopup(int aCol)` | `void` |
| `bool ShowPrintPreview()` | `bool` |
| `bool StartEdit(int aRow, int aCol)` | `bool` |
| `bool ToggleSelectionFontStyle(TsgcGridFontStyle aStyle)` | `bool` |
| `bool Undo()` | `bool` |
| `void UnpinRow(string aKey)` | `void` |
| `string ValidationError(int aRow, int aCol)` | `string` |

