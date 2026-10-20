# TsgcWpfGrid

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid.Wpf
host: Wpf
delphi: TsgcVCLGrid, TsgcFMXGrid (unit sgcGrid_VCL)

Add `using esegece.sgcGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfGrid x:Name="WpfGrid1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Dependency properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AccentColorProperty` | `uint` | `TsgcWpfGrid` |
| `AllowDeleteProperty` | `bool` | `TsgcWpfGrid` |
| `AllowInsertProperty` | `bool` | `TsgcWpfGrid` |
| `AlternateRowsProperty` | `bool` | `TsgcWpfGrid` |
| `AutoFitColumnsProperty` | `bool` | `TsgcWpfGrid` |
| `AutoGenerateColumnsProperty` | `bool` | `TsgcWpfGrid` |
| `AutoSaveLayoutProperty` | `bool` | `TsgcWpfGrid` |
| `BestFitOnDblClickProperty` | `bool` | `TsgcWpfGrid` |
| `BestFitSampleRowsProperty` | `int` | `TsgcWpfGrid` |
| `BorderStyleProperty` | `TsgcGridBorderStyle` | `TsgcWpfGrid` |
| `ColumnMovingProperty` | `bool` | `TsgcWpfGrid` |
| `FilterTextProperty` | `string` | `TsgcWpfGrid` |
| `FindOnlyMatchesProperty` | `bool` | `TsgcWpfGrid` |
| `FirstDayOfWeekProperty` | `int` | `TsgcWpfGrid` |
| `FlashChangedColorProperty` | `uint` | `TsgcWpfGrid` |
| `FlashChangesProperty` | `bool` | `TsgcWpfGrid` |
| `FlashDownColorProperty` | `uint` | `TsgcWpfGrid` |
| `FlashDurationProperty` | `int` | `TsgcWpfGrid` |
| `FlashModeProperty` | `TsgcGridFlashMode` | `TsgcWpfGrid` |
| `FlashUpColorProperty` | `uint` | `TsgcWpfGrid` |
| `FontSizeProperty` | `double` | `TsgcWpfGrid` |
| `FrozenColumnsProperty` | `int` | `TsgcWpfGrid` |
| `GridLinesHProperty` | `bool` | `TsgcWpfGrid` |
| `GridLinesVProperty` | `bool` | `TsgcWpfGrid` |
| `GroupIndentProperty` | `int` | `TsgcWpfGrid` |
| `GroupPanelHeightProperty` | `int` | `TsgcWpfGrid` |
| `GroupSummariesProperty` | `bool` | `TsgcWpfGrid` |
| `GroupsExpandedProperty` | `bool` | `TsgcWpfGrid` |
| `HeaderHeightProperty` | `int` | `TsgcWpfGrid` |
| `HeaderLinesProperty` | `int` | `TsgcWpfGrid` |
| `HeaderMenuCommandsProperty` | `TsgcGridHeaderCommands` | `TsgcWpfGrid` |
| `HeaderMenuProperty` | `bool` | `TsgcWpfGrid` |
| `ImageCacheCountProperty` | `int` | `TsgcWpfGrid` |
| `ImagePreviewSizeProperty` | `int` | `TsgcWpfGrid` |
| `ImagesProperty` | `IEnumerable<ImageSource>` | `TsgcWpfGrid` |
| `IsSynchronizedWithCurrentItemProperty` | `bool?` | `TsgcWpfGrid` |
| `ItemsSourceProperty` | `IEnumerable` | `TsgcWpfGrid` |
| `ItemsWriteBackProperty` | `bool` | `TsgcWpfGrid` |
| `KeyMemberProperty` | `string` | `TsgcWpfGrid` |
| `LayoutStorageKeyProperty` | `string` | `TsgcWpfGrid` |
| `MaxRowsProperty` | `int` | `TsgcWpfGrid` |
| `ReadOnlyProperty` | `bool` | `TsgcWpfGrid` |
| `RowDragModeProperty` | `TsgcGridRowDragMode` | `TsgcWpfGrid` |
| `RowHeaderProperty` | `TsgcGridRowHeaderOptions` | `TsgcWpfGrid` |
| `RowHeightProperty` | `int` | `TsgcWpfGrid` |
| `RowLinesProperty` | `int` | `TsgcWpfGrid` |
| `SelectedColProperty` | `int` | `TsgcWpfGrid` |
| `SelectedItemProperty` | `object` | `TsgcWpfGrid` |
| `SelectedRowProperty` | `int` | `TsgcWpfGrid` |
| `SelectionColorProperty` | `uint` | `TsgcWpfGrid` |
| `SelectionModeProperty` | `TsgcGridSelectionMode` | `TsgcWpfGrid` |
| `SelectionTextColorProperty` | `uint` | `TsgcWpfGrid` |
| `ShowFilterButtonsProperty` | `bool` | `TsgcWpfGrid` |
| `ShowFilterRowProperty` | `bool` | `TsgcWpfGrid` |
| `ShowFindPanelProperty` | `bool` | `TsgcWpfGrid` |
| `ShowFooterProperty` | `bool` | `TsgcWpfGrid` |
| `ShowGroupPanelProperty` | `bool` | `TsgcWpfGrid` |
| `ShowTruncatedHintsProperty` | `bool` | `TsgcWpfGrid` |
| `SummaryScopeProperty` | `TsgcGridSummaryScope` | `TsgcWpfGrid` |
| `TailModeProperty` | `bool` | `TsgcWpfGrid` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcWpfGrid` |
| `UndoLimitProperty` | `int` | `TsgcWpfGrid` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `int ActiveSheet { get; set; }` | `int` |
| `bool AllowDelete { get; set; }` | `bool` |
| `bool AllowInsert { get; set; }` | `bool` |
| `bool AlternateRows { get; set; }` | `bool` |
| `bool AutoFitColumns { get; set; }` | `bool` |
| `bool AutoGenerateColumns { get; set; }` | `bool` |
| `bool AutoSaveLayout { get; set; }` | `bool` |
| `TsgcGridBands Bands { get; }` | [TsgcGridBands](../types/TsgcGridBands.md) |
| `bool BestFitOnDblClick { get; set; }` | `bool` |
| `int BestFitSampleRows { get; set; }` | `int` |
| `TsgcGridBorderStyle BorderStyle { get; set; }` | [TsgcGridBorderStyle](../types/TsgcGridBorderStyle.md) |
| `TsgcGridCardOptions CardOptions { get; set; }` | [TsgcGridCardOptions](../types/TsgcGridCardOptions.md) |
| `TsgcGridImageList CellImages { get; }` | [TsgcGridImageList](../types/TsgcGridImageList.md) |
| `bool ColumnMoving { get; set; }` | `bool` |
| `TsgcGridColumns Columns { get; }` | [TsgcGridColumns](../types/TsgcGridColumns.md) |
| `TsgcGridData Data { get; }` | [TsgcGridData](../types/TsgcGridData.md) |
| `TsgcGridDetailOptions Detail { get; }` | [TsgcGridDetailOptions](../types/TsgcGridDetailOptions.md) |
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
| `TsgcGridFlashMode FlashMode { get; set; }` | [TsgcGridFlashMode](../types/TsgcGridFlashMode.md) |
| `uint FlashUpColor { get; set; }` | `uint` |
| `int FocusedLine { get; set; }` | `int` |
| `double FontSize { get; set; }` | `double` |
| `TsgcGridFormatRules FormatRules { get; }` | [TsgcGridFormatRules](../types/TsgcGridFormatRules.md) |
| `uint FrameCount { get; }` | `uint` |
| `int FrozenColumns { get; set; }` | `int` |
| `bool GridLinesH { get; set; }` | `bool` |
| `bool GridLinesV { get; set; }` | `bool` |
| `int GroupIndent { get; set; }` | `int` |
| `int GroupPanelHeight { get; set; }` | `int` |
| `bool GroupSummaries { get; set; }` | `bool` |
| `bool GroupsExpanded { get; set; }` | `bool` |
| `int HeaderHeight { get; set; }` | `int` |
| `int HeaderLines { get; set; }` | `int` |
| `bool HeaderMenu { get; set; }` | `bool` |
| `TsgcGridHeaderCommands HeaderMenuCommands { get; set; }` | [TsgcGridHeaderCommands](../types/TsgcGridHeaderCommands.md) |
| `bool HorzBarVisible { get; }` | `bool` |
| `int ImageCacheCount { get; set; }` | `int` |
| `int ImagePreviewSize { get; set; }` | `int` |
| `IEnumerable<ImageSource> Images { get; set; }` | `IEnumerable<ImageSource>` |
| `bool? IsSynchronizedWithCurrentItem { get; set; }` | `bool?` |
| `TsgcGridSource_Items ItemsBinding { get; }` | [TsgcGridSource_Items](../types/TsgcGridSource_Items.md) |
| `IEnumerable ItemsSource { get; set; }` | `IEnumerable` |
| `bool ItemsWriteBack { get; set; }` | `bool` |
| `string KeyMember { get; set; }` | `string` |
| `string LayoutStorageKey { get; set; }` | `string` |
| `TsgcGridLineView Lines { get; }` | [TsgcGridLineView](../types/TsgcGridLineView.md) |
| `int MaxFPS { get; set; }` | `int` |
| `int MaxRows { get; set; }` | `int` |
| `TsgcGridCustomDrawCellEvent OnCustomDrawCell { get; set; }` | [TsgcGridCustomDrawCellEvent](../types/TsgcGridCustomDrawCellEvent.md) |
| `TsgcGridCellFontEvent OnGetCellFont { get; set; }` | [TsgcGridCellFontEvent](../types/TsgcGridCellFontEvent.md) |
| `TsgcGridGetCellImageEvent OnGetCellImage { get; set; }` | [TsgcGridGetCellImageEvent](../types/TsgcGridGetCellImageEvent.md) |
| `TsgcGridCellStyleEvent OnGetCellStyle { get; set; }` | [TsgcGridCellStyleEvent](../types/TsgcGridCellStyleEvent.md) |
| `TsgcGridDetailCellFontEvent OnGetDetailCellFont { get; set; }` | [TsgcGridDetailCellFontEvent](../types/TsgcGridDetailCellFontEvent.md) |
| `TsgcGridDetailCellStyleEvent OnGetDetailCellStyle { get; set; }` | [TsgcGridDetailCellStyleEvent](../types/TsgcGridDetailCellStyleEvent.md) |
| `TsgcGridGetRowIndicatorEvent OnGetRowIndicator { get; set; }` | [TsgcGridGetRowIndicatorEvent](../types/TsgcGridGetRowIndicatorEvent.md) |
| `TsgcGridGetTagStyleEvent OnGetTagStyle { get; set; }` | [TsgcGridGetTagStyleEvent](../types/TsgcGridGetTagStyleEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) |
| `bool ReadOnly { get; set; }` | `bool` |
| `TsgcGridRenderer Renderer { get; }` | [TsgcGridRenderer](../types/TsgcGridRenderer.md) |
| `TsgcGridRowDragMode RowDragMode { get; set; }` | [TsgcGridRowDragMode](../types/TsgcGridRowDragMode.md) |
| `TsgcGridRowHeaderOptions RowHeader { get; set; }` | [TsgcGridRowHeaderOptions](../types/TsgcGridRowHeaderOptions.md) |
| `int RowHeight { get; set; }` | `int` |
| `int RowLines { get; set; }` | `int` |
| `int ScrollX { get; set; }` | `int` |
| `int SelectedCol { get; set; }` | `int` |
| `object SelectedItem { get; set; }` | `object` |
| `string SelectedKey { get; }` | `string` |
| `int SelectedRow { get; set; }` | `int` |
| `int SelectedRowCount { get; }` | `int` |
| `TsgcGridSelection Selection { get; }` | [TsgcGridSelection](../types/TsgcGridSelection.md) |
| `uint SelectionColor { get; set; }` | `uint` |
| `TsgcGridSelectionMode SelectionMode { get; set; }` | [TsgcGridSelectionMode](../types/TsgcGridSelectionMode.md) |
| `uint SelectionTextColor { get; set; }` | `uint` |
| `int SheetCount { get; }` | `int` |
| `TsgcGridWorkbook Sheets { get; }` | [TsgcGridWorkbook](../types/TsgcGridWorkbook.md) |
| `bool ShowFilterButtons { get; set; }` | `bool` |
| `bool ShowFilterRow { get; set; }` | `bool` |
| `bool ShowFindPanel { get; set; }` | `bool` |
| `bool ShowFooter { get; set; }` | `bool` |
| `bool ShowGroupPanel { get; set; }` | `bool` |
| `bool ShowSheetTabs { get; set; }` | `bool` |
| `bool ShowTruncatedHints { get; set; }` | `bool` |
| `TsgcGridSummaryScope SummaryScope { get; set; }` | [TsgcGridSummaryScope](../types/TsgcGridSummaryScope.md) |
| `bool TailMode { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `int TopRow { get; set; }` | `int` |
| `TsgcGridTreeOptions Tree { get; }` | [TsgcGridTreeOptions](../types/TsgcGridTreeOptions.md) |
| `int UndoLimit { get; set; }` | `int` |
| `bool VertBarVisible { get; }` | `bool` |
| `TsgcGridViewStyle ViewStyle { get; set; }` | [TsgcGridViewStyle](../types/TsgcGridViewStyle.md) |

## Events

| Event | Handler |
| --- | --- |
| `OnAfterFill` | [TsgcGridRangeEvent](../types/TsgcGridRangeEvent.md) |
| `OnAfterPaste` | [TsgcGridRangeEvent](../types/TsgcGridRangeEvent.md) |
| `OnBeforeDelete` | [TsgcGridBeforeDeleteEvent](../types/TsgcGridBeforeDeleteEvent.md) |
| `OnBeforeEdit` | [TsgcGridBeforeEditEvent](../types/TsgcGridBeforeEditEvent.md) |
| `OnBeforeFill` | [TsgcGridBeforeFillEvent](../types/TsgcGridBeforeFillEvent.md) |
| `OnBeforePaste` | [TsgcGridBeforePasteEvent](../types/TsgcGridBeforePasteEvent.md) |
| `OnBeforeSheetDelete` | [TsgcGridSheetAllowEvent](../types/TsgcGridSheetAllowEvent.md) |
| `OnCellClick` | [TsgcGridCellEvent](../types/TsgcGridCellEvent.md) |
| `OnCellDblClick` | [TsgcGridCellEvent](../types/TsgcGridCellEvent.md) |
| `OnColumnMoved` | [TsgcGridColumnMovedEvent](../types/TsgcGridColumnMovedEvent.md) |
| `OnColumnResized` | [TsgcGridColumnEvent](../types/TsgcGridColumnEvent.md) |
| `OnCreateEditor` | [TsgcWpfGridCreateEditorEvent](../types/TsgcWpfGridCreateEditorEvent.md) |
| `OnDetailCellClick` | [TsgcGridDetailCellEvent](../types/TsgcGridDetailCellEvent.md) |
| `OnDetailExpandChange` | [TsgcGridRowExpandEvent](../types/TsgcGridRowExpandEvent.md) |
| `OnEditError` | [TsgcGridEditErrorEvent](../types/TsgcGridEditErrorEvent.md) |
| `OnEdited` | [TsgcGridEditedEvent](../types/TsgcGridEditedEvent.md) |
| `OnFilterChange` | [TsgcGridColumnEvent](../types/TsgcGridColumnEvent.md) |
| `OnGetCellHint` | [TsgcGridCellHintEvent](../types/TsgcGridCellHintEvent.md) |
| `OnGetDetailData` | [TsgcGridGetDetailDataEvent](../types/TsgcGridGetDetailDataEvent.md) |
| `OnGetEditorValue` | [TsgcWpfGridEditorValueEvent](../types/TsgcWpfGridEditorValueEvent.md) |
| `OnGetGroupText` | [TsgcGridGetGroupTextEvent](../types/TsgcGridGetGroupTextEvent.md) |
| `OnGetLookupItems` | [TsgcGridGetLookupItemsEvent](../types/TsgcGridGetLookupItemsEvent.md) |
| `OnGroupExpandChange` | [TsgcGridGroupExpandEvent](../types/TsgcGridGroupExpandEvent.md) |
| `OnGroupingChange` | `EventHandler` |
| `OnHeaderButtonClick` | [TsgcGridColumnEvent](../types/TsgcGridColumnEvent.md) |
| `OnHeaderClick` | [TsgcGridHeaderClickEvent](../types/TsgcGridHeaderClickEvent.md) |
| `OnLinkClick` | [TsgcGridLinkClickEvent](../types/TsgcGridLinkClickEvent.md) |
| `OnLoadLayout` | [TsgcGridLoadLayoutEvent](../types/TsgcGridLoadLayoutEvent.md) |
| `OnRenderError` | [TsgcGridRenderErrorEvent](../types/TsgcGridRenderErrorEvent.md) |
| `OnSaveLayout` | [TsgcGridSaveLayoutEvent](../types/TsgcGridSaveLayoutEvent.md) |
| `OnSelectionChange` | `EventHandler` |
| `OnSetEditorValue` | [TsgcWpfGridEditorValueEvent](../types/TsgcWpfGridEditorValueEvent.md) |
| `OnSheetChange` | `EventHandler` |
| `OnSheetChanging` | [TsgcGridSheetAllowEvent](../types/TsgcGridSheetAllowEvent.md) |
| `OnSortChange` | `EventHandler` |
| `OnStartRowDrag` | [TsgcGridStartRowDragEvent](../types/TsgcGridStartRowDragEvent.md) |
| `OnTreeExpandChange` | [TsgcGridRowExpandEvent](../types/TsgcGridRowExpandEvent.md) |
| `OnValidate` | [TsgcGridValidateEvent](../types/TsgcGridValidateEvent.md) |
| `OnViewChange` | `EventHandler` |

## Methods

| Method | Returns |
| --- | --- |
| `int AddSheet(string aName)` | `int` |
| `void BeginInit()` | `void` |
| `void BestFitColumn(int aCol)` | `void` |
| `void BestFitColumns()` | `void` |
| `bool CanRedo()` | `bool` |
| `bool CanUndo()` | `bool` |
| `void CancelEdit()` | `void` |
| `bool CellSelected(int aRow, int aCol)` | `bool` |
| `void ClearColumnFilter(int aCol)` | `void` |
| `void ClearColumnFilters()` | `void` |
| `void ClearGrouping()` | `void` |
| `void ClearSelection()` | `void` |
| `bool ClearSelectionFormat()` | `bool` |
| `void ClearUndo()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `int ColAt(double X, double Y)` | `int` |
| `void CollapseAll()` | `void` |
| `void CollapseDetail(int aRow)` | `void` |
| `void CollapseGroup(int aGroup)` | `void` |
| `void CollapseNode(int aRow)` | `void` |
| `bool CommitEdit()` | `bool` |
| `void ContentChanged()` | `void` |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](../types/TsgcUIPageSource.md) |
| `int DeleteSelectedRows()` | `int` |
| `bool DeleteSheet(int aIndex)` | `bool` |
| `TsgcGridData DetailData(int aRow)` | [TsgcGridData](../types/TsgcGridData.md) |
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
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `void GetSelectedKeys(IList<string> aKeys)` | `void` |
| `void GroupBy(string[] aFieldNames)` | `void` |
| `int GroupCount()` | `int` |
| `TsgcGridGroupInfo GroupInfo(int aGroup)` | [TsgcGridGroupInfo](../types/TsgcGridGroupInfo.md) |
| `bool InsertRow()` | `bool` |
| `void InvertSelection()` | `void` |
| `void LinkClick(int aRow, int aCol)` | `void` |
| `void LoadFromXLSX(Stream aStream, string aSheetName)` | `void` |
| `void LoadFromXLSX(string aFileName, string aSheetName)` | `void` |
| `bool LoadLayoutFromFile(string aFileName)` | `bool` |
| `bool LoadLayoutFromStream(Stream aStream)` | `bool` |
| `bool LoadLayoutFromString(string aText)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `bool MoveSheet(int aFrom, int aTo)` | `bool` |
| `void OverlayChanged()` | `void` |
| `bool PasteFromClipboard()` | `bool` |
| `bool PasteText(string aText)` | `bool` |
| `void Print(bool aShowDialog)` | `void` |
| `bool Redo()` | `bool` |
| `bool RenameSheet(int aIndex, string aName)` | `bool` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void ResetLayout()` | `void` |
| `int RowAt(double X, double Y)` | `int` |
| `bool RowSelected(int aRow)` | `bool` |
| `void SaveLayoutNow()` | `void` |
| `void SaveLayoutToFile(string aFileName)` | `void` |
| `void SaveLayoutToStream(Stream aStream)` | `void` |
| `string SaveLayoutToString()` | `string` |
| `void SaveToPNG(string aFileName, int aWidth, int aHeight)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight)` | `void` |
| `void SaveToXLSX(Stream aStream, string aSheetName)` | `void` |
| `void SaveToXLSX(string aFileName, string aSheetName)` | `void` |
| `void ScrollToRow(int aRow)` | `void` |
| `void SelectAll()` | `void` |
| `int[] SelectedRows()` | `int[]` |
| `TsgcGridCellFormat SelectionFormat()` | [TsgcGridCellFormat](../types/TsgcGridCellFormat.md) |
| `TsgcGridCellRange SelectionRange()` | [TsgcGridCellRange](../types/TsgcGridCellRange.md) |
| `string SelectionToText()` | `string` |
| `void ServerFetchRequired()` | `void` |
| `void SetRowSelected(int aRow, bool aValue)` | `void` |
| `void ShowColumnChooser()` | `void` |
| `void ShowFilterPopup(int aCol)` | `void` |
| `bool ShowPrintPreview()` | `bool` |
| `bool StartEdit(int aRow, int aCol)` | `bool` |
| `bool ToggleSelectionFontStyle(TsgcGridFontStyle aStyle)` | `bool` |
| `bool Undo()` | `bool` |

