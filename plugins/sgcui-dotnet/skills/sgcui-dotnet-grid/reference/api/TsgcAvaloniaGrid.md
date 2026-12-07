# TsgcAvaloniaGrid

namespace: esegece.sgcGrid
assembly: esegece.sgcGrid.Avalonia
host: Avalonia
delphi: TsgcVCLGrid, TsgcFMXGrid (unit sgcGrid_VCL)

Add `using esegece.sgcGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

The VCL live-data grid, in the unit sgcGrid_VCL. It owns a TsgcGridData and a TsgcGridRenderer, paints with the sgcUICore raster canvas and implements IsgcUITable (delegated to Data) and IsgcGridDataHost, so a chart data source, a feed source or a DataSet source can bind to the grid component itself.

It uses the native Windows scroll bars: the vertical bar counts rows (display lines while rows are grouped) and the horizontal bar logical pixels, and the header row stays fixed. The editing members exist only when SGC_GRID_EDIT is defined.

### Design time

Right click the grid in the form designer. **Import columns from DB grid...** copies the columns of a TDBGrid or TrDBGrid of the form (field, caption, width, visibility, alignment, read only and pick list, plus FieldsAsBoolean and TitleLines of TrDBGrid). It can also create a TsgcGridSource_DataSet for its DataSource and copy the bounds and the standard events, and it lists the events to port by hand. Save the form first: the import cannot be undone. **Import from a grid on this form...** and **Import from a DFM file...** import a TcxGrid, a TDBGridEh or a TDBGrid from the DFM text of the form or of a .dfm file, with its columns, bands, summaries, grouping, sort and main options, and report what they cannot map, see Migrating from cxGrid and DBGridEh. **Columns editor...** opens the column collection editor. At run time the function sgcGridImportDBGrid of the unit sgcGrid_Import_VCL does the same import. See Migrating from TDBGrid.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaGrid x:Name="AvaloniaGrid1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AccentColorProperty` | `uint` | `TsgcAvaloniaGrid` |
| `AllowDeleteProperty` | `bool` | `TsgcAvaloniaGrid` |
| `AllowInsertProperty` | `bool` | `TsgcAvaloniaGrid` |
| `AlternateRowsProperty` | `bool` | `TsgcAvaloniaGrid` |
| `AutoFitColumnsProperty` | `bool` | `TsgcAvaloniaGrid` |
| `AutoGenerateColumnsProperty` | `bool` | `TsgcAvaloniaGrid` |
| `AutoSaveLayoutProperty` | `bool` | `TsgcAvaloniaGrid` |
| `BestFitOnDblClickProperty` | `bool` | `TsgcAvaloniaGrid` |
| `BestFitSampleRowsProperty` | `int` | `TsgcAvaloniaGrid` |
| `BorderStyleProperty` | `TsgcGridBorderStyle` | `TsgcAvaloniaGrid` |
| `ColumnMovingProperty` | `bool` | `TsgcAvaloniaGrid` |
| `FilterTextProperty` | `string` | `TsgcAvaloniaGrid` |
| `FindOnlyMatchesProperty` | `bool` | `TsgcAvaloniaGrid` |
| `FlashChangedColorProperty` | `uint` | `TsgcAvaloniaGrid` |
| `FlashChangesProperty` | `bool` | `TsgcAvaloniaGrid` |
| `FlashDownColorProperty` | `uint` | `TsgcAvaloniaGrid` |
| `FlashDurationProperty` | `int` | `TsgcAvaloniaGrid` |
| `FlashModeProperty` | `TsgcGridFlashMode` | `TsgcAvaloniaGrid` |
| `FlashUpColorProperty` | `uint` | `TsgcAvaloniaGrid` |
| `FontSizeProperty` | `double` | `TsgcAvaloniaGrid` |
| `FrozenColumnsProperty` | `int` | `TsgcAvaloniaGrid` |
| `FrozenRowsProperty` | `int` | `TsgcAvaloniaGrid` |
| `GridLinesHProperty` | `bool` | `TsgcAvaloniaGrid` |
| `GridLinesVProperty` | `bool` | `TsgcAvaloniaGrid` |
| `GroupIndentProperty` | `int` | `TsgcAvaloniaGrid` |
| `GroupPanelHeightProperty` | `int` | `TsgcAvaloniaGrid` |
| `GroupSummariesProperty` | `bool` | `TsgcAvaloniaGrid` |
| `GroupsExpandedProperty` | `bool` | `TsgcAvaloniaGrid` |
| `HeaderHeightProperty` | `int` | `TsgcAvaloniaGrid` |
| `HeaderLinesProperty` | `int` | `TsgcAvaloniaGrid` |
| `HeaderMenuCommandsProperty` | `TsgcGridHeaderCommands` | `TsgcAvaloniaGrid` |
| `HeaderMenuProperty` | `bool` | `TsgcAvaloniaGrid` |
| `ImageCacheCountProperty` | `int` | `TsgcAvaloniaGrid` |
| `ImagePreviewSizeProperty` | `int` | `TsgcAvaloniaGrid` |
| `ItemsSourceProperty` | `IEnumerable` | `TsgcAvaloniaGrid` |
| `ItemsWriteBackProperty` | `bool` | `TsgcAvaloniaGrid` |
| `KeyMemberProperty` | `string` | `TsgcAvaloniaGrid` |
| `LayoutStorageKeyProperty` | `string` | `TsgcAvaloniaGrid` |
| `MaxRowsProperty` | `int` | `TsgcAvaloniaGrid` |
| `PreviewColumnProperty` | `string` | `TsgcAvaloniaGrid` |
| `PreviewExportProperty` | `bool` | `TsgcAvaloniaGrid` |
| `PreviewIndentProperty` | `int` | `TsgcAvaloniaGrid` |
| `PreviewLinesProperty` | `int` | `TsgcAvaloniaGrid` |
| `ReadOnlyProperty` | `bool` | `TsgcAvaloniaGrid` |
| `RowHeaderProperty` | `TsgcGridRowHeaderOptions` | `TsgcAvaloniaGrid` |
| `RowHeightProperty` | `int` | `TsgcAvaloniaGrid` |
| `RowLinesProperty` | `int` | `TsgcAvaloniaGrid` |
| `SelectedColProperty` | `int` | `TsgcAvaloniaGrid` |
| `SelectedItemProperty` | `object` | `TsgcAvaloniaGrid` |
| `SelectedRowProperty` | `int` | `TsgcAvaloniaGrid` |
| `SelectionColorProperty` | `uint` | `TsgcAvaloniaGrid` |
| `SelectionModeProperty` | `TsgcGridSelectionMode` | `TsgcAvaloniaGrid` |
| `SelectionTextColorProperty` | `uint` | `TsgcAvaloniaGrid` |
| `ShowFilterButtonsProperty` | `bool` | `TsgcAvaloniaGrid` |
| `ShowFilterRowProperty` | `bool` | `TsgcAvaloniaGrid` |
| `ShowFindPanelProperty` | `bool` | `TsgcAvaloniaGrid` |
| `ShowFooterProperty` | `bool` | `TsgcAvaloniaGrid` |
| `ShowGroupPanelProperty` | `bool` | `TsgcAvaloniaGrid` |
| `ShowPreviewProperty` | `bool` | `TsgcAvaloniaGrid` |
| `ShowTruncatedHintsProperty` | `bool` | `TsgcAvaloniaGrid` |
| `SpellCheckerProperty` | `TsgcUISpellChecker` | `TsgcAvaloniaGrid` |
| `SummaryScopeProperty` | `TsgcGridSummaryScope` | `TsgcAvaloniaGrid` |
| `TailModeProperty` | `bool` | `TsgcAvaloniaGrid` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaGrid` |
| `UndoLimitProperty` | `int` | `TsgcAvaloniaGrid` |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint AccentColor { get; set; }` | `uint` | The accent of the selection and the changed flash. 0 uses the theme accent. |
| `int ActiveSheet { get; set; }` | `int` | Public. The index of the sheet shown; a change raises OnSheetChanging and OnSheetChange. Registered edition only. |
| `bool AllowDelete { get; set; }` | `bool` | Ctrl+Del and DeleteSelectedRows delete the selected rows. Default False. Registered edition only. |
| `bool AllowInsert { get; set; }` | `bool` | Ins and InsertRow add a row. Default False. Registered edition only. See DataSet Editing. |
| `bool AllowRowMove { get; set; }` | `bool` | Lets the user reorder the rows by dragging the selected rows and with Ctrl+Shift+Up and Ctrl+Shift+Down. Rows move while CanMoveRows is True (ReadOnly False and an unsorted flat view), and the drag then moves rows instead of starting a RowDragMode drag. False by default. Published in every edition, rows move in the Registered edition only. See Row Reordering. |
| `bool AlternateRows { get; set; }` | `bool` | Tint every second row. True by default. |
| `bool AutoFitColumns { get; set; }` | `bool` | The columns whose AutoFit is True share the client width in proportion to their Width, which stays their weight. A column resized with the mouse keeps its new width and the others refit. Printing ignores it. False by default. All editions. See Column Resizing. |
| `bool AutoGenerateColumns { get; set; }` | `bool` | |
| `bool AutoSaveLayout { get; set; }` | `bool` | Loads the saved layout once, when the grid first has columns after loading, and saves it when the grid is destroyed. Without OnLoadLayout and OnSaveLayout the layout is the file %LOCALAPPDATA%\<exe name>\sgcGrid\<key>.json. The header menu then offers Reset layout. Nothing happens at design time. False by default. All editions. See Layout Persistence. |
| `TsgcGridBands Bands { get; set; }` | [TsgcGridBands](../types/TsgcGridBands.md) | Band headers above the column headers (Column.Band). All editions. See Bands. |
| `bool BestFitOnDblClick { get; set; }` | `bool` | A double click on the resize edge of a header fits the column. Default True. All editions. See Best Fit. |
| `int BestFitSampleRows { get; set; }` | `int` | The rows a best fit measures, sampled evenly across the view, 1000 by default; 0 or less measures the header only. All editions. |
| `TsgcGridBorderStyle BorderStyle { get; set; }` | [TsgcGridBorderStyle](../types/TsgcGridBorderStyle.md) | A single frame in the Border colour of the theme, or none. |
| `TsgcGridCardOptions CardOptions { get; set; }` | [TsgcGridCardOptions](../types/TsgcGridCardOptions.md) | The card layout of ViewStyle gvsCard: caption field, image field, card size, cards per band, spacing and field captions. Registered edition only. |
| `TsgcGridImageList CellImages { get; }` | [TsgcGridImageList](../types/TsgcGridImageList.md) | Public, read only. The images the image cells draw, filled from Images. All editions. |
| `bool ColumnMoving { get; set; }` | `bool` | Dragging a header moves its column. Default True. All editions. See Column Reordering. |
| `TsgcGridColumns Columns { get; }` | [TsgcGridColumns](../types/TsgcGridColumns.md) | The columns of the grid. See TsgcGridColumns. |
| `TsgcGridData Data { get; }` | [TsgcGridData](../types/TsgcGridData.md) | The rows, the sort, the filter and the change tracking. Public. It also implements IsgcUITable for the grid. See TsgcGridData. |
| `TsgcGridDetailOptions Detail { get; }` | [TsgcGridDetailOptions](../types/TsgcGridDetailOptions.md) | Master detail rows: Active, Source, MasterKeyField, DetailKeyField, Lines and Columns. Registered edition only. See Master Detail. |
| `int EditCol { get; }` | `int` | The state of the open editor (SGC_GRID_EDIT). Properties. |
| `int EditRow { get; }` | `int` | The state of the open editor (SGC_GRID_EDIT). Properties. |
| `Control Editor { get; }` | `Control` | The state of the open editor (SGC_GRID_EDIT). Properties. |
| `bool EditorActive { get; }` | `bool` | The state of the open editor (SGC_GRID_EDIT). Properties. |
| `bool ExcelMode { get; set; }` | `bool` | |
| `string FilterText { get; set; }` | `string` | Shows only the rows whose visible text contains it, case-insensitive. |
| `bool FindOnlyMatches { get; set; }` | `bool` | Shows only the rows that contain FindText. Default False. All editions. |
| `string FindText { get; set; }` | `string` | Public. The text of the find panel, highlighted in the cells. All editions. |
| `int FirstDayOfWeek { get; set; }` | `int` | The first day of the week of the This week and Last week filter periods: 0 (default) follows the locale, 1 to 7 is an ISO day (1 Monday, 7 Sunday). All editions. See Column Filter. |
| `uint FlashChangedColor { get; set; }` | `uint` | The flash colours; 0 uses the theme defaults. |
| `bool FlashChanges { get; set; }` | `bool` | Flash changed cells, for how many milliseconds (800), on the background or on the text. |
| `uint FlashDownColor { get; set; }` | `uint` | The flash colours; 0 uses the theme defaults. |
| `int FlashDuration { get; set; }` | `int` | Flash changed cells, for how many milliseconds (800), on the background or on the text. |
| `TsgcGridFlashMode FlashMode { get; set; }` | [TsgcGridFlashMode](../types/TsgcGridFlashMode.md) | Flash changed cells, for how many milliseconds (800), on the background or on the text. |
| `uint FlashUpColor { get; set; }` | `uint` | The flash colours; 0 uses the theme defaults. |
| `int FocusedLine { get; set; }` | `int` | The focused display line, -1 for none. On a group line SelectedRow is -1. Public. |
| `double FontSize { get; set; }` | `double` | The size of the cell text. |
| `TsgcGridFormatRules FormatRules { get; }` | [TsgcGridFormatRules](../types/TsgcGridFormatRules.md) | The conditional format rules. See Conditional formatting. |
| `uint FrameCount { get; }` | `uint` | The number of frames painted so far. Public, read only. |
| `int FrozenColumns { get; set; }` | `int` | The number of visible columns that do not scroll horizontally, 0 by default. See Frozen Columns. |
| `int FrozenRows { get; set; }` | `int` | The number of lines at the top that do not scroll, 0 by default. They follow the rows pinned at the top. Not in the card view. All editions. See Frozen Columns and Pinned Rows. |
| `bool GridLinesH { get; set; }` | `bool` | Draw the horizontal and vertical gridlines. True by default. |
| `bool GridLinesV { get; set; }` | `bool` | Draw the horizontal and vertical gridlines. True by default. |
| `int GroupIndent { get; set; }` | `int` | The indentation of each group level in DIPs, 20 by default. |
| `int GroupPanelHeight { get; set; }` | `int` | Shows the group panel above the header (False by default) and its height in DIPs (36). See Grouping. |
| `bool GroupSummaries { get; set; }` | `bool` | Shows the column summaries in the group rows, True by default. |
| `bool GroupsExpanded { get; set; }` | `bool` | The state of new groups, True by default. Setting it keeps the state of the current groups. |
| `int HeaderHeight { get; set; }` | `int` | The height of the header (32) and of every row (28), in logical pixels. |
| `int HeaderLines { get; set; }` | `int` | The text lines of the header, 1 by default. 2 or more makes the header at least that many lines tall and wraps the captions, with an ellipsis on the last line; 0 fits the longest wrapped caption at the current widths, up to 5 lines. All editions. |
| `bool HeaderMenu { get; set; }` | `bool` | A right click on a header or a band shows the column menu when PopupMenu is nil. Default True. All editions. See Column Chooser. |
| `TsgcGridHeaderCommands HeaderMenuCommands { get; set; }` | [TsgcGridHeaderCommands](../types/TsgcGridHeaderCommands.md) | The commands shown by the header menu and by the selection menu of the row header corner, every command by default. A command left out is not created, and the Summary submenu is omitted when it would be empty. All editions. |
| `bool HorzBarVisible { get; }` | `bool` | |
| `int ImageCacheCount { get; set; }` | `int` | The decoded cell images kept in memory (BLOB values and OnGetCellImage results) at the size they are drawn, 4096 by default; 0 keeps none. All editions. See Cell Types. |
| `int ImagePreviewSize { get; set; }` | `int` | With ShowHint, resting the mouse on an image cell of an ImagePreview column shows the image with its longest side up to this size in DIPs, 320 by default. The preview is decoded at this size. All editions. |
| `IList<IImage> Images { get; set; }` | `IList<IImage>` | Images of the image cells, copied into CellImages. All editions. See Cell Types. |
| `TsgcGridSource_Items ItemsBinding { get; }` | [TsgcGridSource_Items](../types/TsgcGridSource_Items.md) | |
| `IEnumerable ItemsSource { get; set; }` | `IEnumerable` | |
| `bool ItemsWriteBack { get; set; }` | `bool` | |
| `string KeyMember { get; set; }` | `string` | |
| `string LayoutStorageKey { get; set; }` | `string` | The key of the saved layout. Empty by default, which uses Owner.Name + '.' + Name, or Name when the grid has no owner. All editions. |
| `TsgcGridLineView Lines { get; }` | [TsgcGridLineView](../types/TsgcGridLineView.md) | The display lines: group rows and view rows. Public, read only. See TsgcGridLineView. |
| `int MaxFPS { get; set; }` | `int` | The highest number of repaints per second (60). |
| `int MaxRows { get; set; }` | `int` | Tail mode: 0 keeps every row, above 0 drops the oldest rows on insert. |
| `TsgcGridCustomDrawCellEvent OnCustomDrawCell { get; set; }` | [TsgcGridCustomDrawCellEvent](../types/TsgcGridCustomDrawCellEvent.md) | Draws a data cell after its background; aDefaultDraw False skips the default content. All editions. See Cell Types. |
| `TsgcGridCellFontEvent OnGetCellFont { get; set; }` | [TsgcGridCellFontEvent](../types/TsgcGridCellFontEvent.md) | The font styles (gfsBold, gfsItalic, gfsUnderline, gfsStrikeOut) and the size in DIPs of a data cell, raised right after OnGetCellStyle. aSize 0 or less keeps the size; the row height does not change. Sender is the grid. All editions. |
| `TsgcGridGetCellImageEvent OnGetCellImage { get; set; }` | [TsgcGridGetCellImageEvent](../types/TsgcGridGetCellImageEvent.md) | The image of a gcdImage cell whose value is not an image index, raised once per cache miss with an empty aImage. Sender is the renderer, whose ImageRequestWidth and ImageRequestHeight hold the size in device pixels of the box the image is drawn in, so a thumbnail of that size is enough. When aImage stays empty, a byte array value (a BLOB field) is decoded at the size of the cell as BMP or JPEG, GIF from Delphi 2007 and PNG from Delphi 2009. All editions. |
| `TsgcGridCellStyleEvent OnGetCellStyle { get; set; }` | [TsgcGridCellStyleEvent](../types/TsgcGridCellStyleEvent.md) | Last say on the colours and bold style of every painted cell. It runs inside the paint with the data lock held: read the grid cells, never the DataSet. See Conditional formatting. |
| `TsgcGridDetailCellFontEvent OnGetDetailCellFont { get; set; }` | [TsgcGridDetailCellFontEvent](../types/TsgcGridDetailCellFontEvent.md) | Changes the font styles aStyles and the size aSize of a cell of a band; aRow, aDetailRow and aDetailCol as in OnDetailCellClick. A gcdLink cell of a band shows the hand cursor over its text; a handler that removes gfsUnderline from aStyles makes it plain text, with no hand cursor. Registered edition only. |
| `TsgcGridDetailCellStyleEvent OnGetDetailCellStyle { get; set; }` | [TsgcGridDetailCellStyleEvent](../types/TsgcGridDetailCellStyleEvent.md) | Last say on the colours and bold style of a cell of a band, like OnGetCellStyle for the master cells; aRow, aDetailRow and aDetailCol as in OnDetailCellClick. Sender is the grid. See Master Detail. Registered edition only. |
| `TsgcGridGetRowIndicatorEvent OnGetRowIndicator { get; set; }` | [TsgcGridGetRowIndicatorEvent](../types/TsgcGridGetRowIndicatorEvent.md) | The glyph of the row indicator (griNone, griCurrent, griEdit, griInsert) of every painted data row when RowHeader holds grhIndicator. Sender is the grid. All editions. |
| `TsgcGridGetTagStyleEvent OnGetTagStyle { get; set; }` | [TsgcGridGetTagStyleEvent](../types/TsgcGridGetTagStyleEvent.md) | The colours and the visibility of every tag of a gcdTags cell. All editions. See Cell Types. |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `string PreviewColumn { get; set; }` | `string` | The FieldName of the column the preview shows, compared case insensitive. The column can be hidden; an empty PreviewColumn shows no preview. All editions. |
| `bool PreviewExport { get; set; }` | `bool` | True by default. While the preview is shown, the Excel, HTML and Word exports write a preview row under each data row; False leaves them out. Printing and the PDF export always draw it. All editions, the Excel and Word exports Registered only. |
| `int PreviewIndent { get; set; }` | `int` | The text lines of the preview, 2 by default (a value below 1 is stored as 1), and the extra space in DIPs before its text, 0 by default. All editions. |
| `int PreviewLines { get; set; }` | `int` | The text lines of the preview, 2 by default (a value below 1 is stored as 1), and the extra space in DIPs before its text, 0 by default. All editions. |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) | The page settings of Print, ShowPrintPreview and ExportToPDF: the paper, the orientation, the margins, the scaling, the header, the footer and the title. Published, so it is set in the Object Inspector. See Printing. |
| `bool ReadOnly { get; set; }` | `bool` | True by default. False enables in-place editing of the Editable columns (SGC_GRID_EDIT). |
| `TsgcGridRenderer Renderer { get; }` | [TsgcGridRenderer](../types/TsgcGridRenderer.md) | The renderer the grid paints with. Public, read only. |
| `TsgcGridRowDragMode RowDragMode { get; set; }` | [TsgcGridRowDragMode](../types/TsgcGridRowDragMode.md) | grdNone (default) keeps the range selection. grdInternal drags the selected rows inside the application with a TsgcGridDragObject (Keys and Text), which the standard drag events of any control accept; grdOLE drags them to other applications as text, CSV and HTML. A drag starts when a press on a selected row moves past the drag threshold. All editions. |
| `TsgcGridRowHeaderOptions RowHeader { get; set; }` | [TsgcGridRowHeaderOptions](../types/TsgcGridRowHeaderOptions.md) | The row header strip at the left of the rows (right in RTL), empty by default: grhIndicator (current row, edit and insert glyphs), grhNumbers (the position of the row in the view) and grhCheckBox (a selection check box per row and a select all box in the header corner, gsmMultiRow only). The strip never scrolls and is not printed or exported. All editions. |
| `int RowHeight { get; set; }` | `int` | The height of the header (32) and of every row (28), in logical pixels. |
| `int RowLines { get; set; }` | `int` | The text lines of every row, 1 by default; a value below 1 is stored as 1. All rows get the same height. The cells of WordWrap columns wrap their text, the other cells stay centred. All editions. |
| `int ScrollX { get; set; }` | `int` | The first visible row (the first display line while rows are grouped) and the horizontal scroll position. Public. |
| `int SelectedCol { get; set; }` | `int` | The selected view row and column index, -1 for none. Public. |
| `object SelectedItem { get; set; }` | `object` | |
| `string SelectedKey { get; }` | `string` | The key of the selected row. The selection follows its key when the view changes. Public, read only. |
| `int SelectedRow { get; set; }` | `int` | The selected view row and column index, -1 for none. Public. |
| `int SelectedRowCount { get; }` | `int` | Public. The selected rows in the view; in gsmRow and gsmCell 1 with a focused row, else 0. All editions. |
| `TsgcGridSelection Selection { get; }` | [TsgcGridSelection](../types/TsgcGridSelection.md) | Public, read only. The selection model, kept by row key. All editions. See Multi-Selection. |
| `uint SelectionColor { get; set; }` | `uint` | The colour of the selected cells and rows as $AARRGGBB, 0 by default (the accent, blended as before). The alpha byte sets the blend: $FF paints the colour opaque over the alternate row and rule colours. High contrast themes ignore it. All editions. See Multi-Selection. |
| `TsgcGridSelectionMode SelectionMode { get; set; }` | [TsgcGridSelectionMode](../types/TsgcGridSelectionMode.md) | gsmRow (default) selects whole rows, gsmCell selects single cells, gsmMultiRow several rows and gsmCellRange one range of cells. See Multi-Selection. |
| `uint SelectionTextColor { get; set; }` | `uint` | The text colour of the selected cells and rows, 0 by default (the cell keeps its own text colour, rule colours included). It is applied before OnGetCellStyle, which keeps the last word. High contrast themes ignore it. All editions. |
| `TsgcGridWorkbook Sheets { get; }` | [TsgcGridWorkbook](../types/TsgcGridWorkbook.md) | Public, read only. The sheets of the grid, created on first use. Data and Columns always return the pair of the active sheet. Registered edition only. |
| `bool ShowFilterButtons { get; set; }` | `bool` | Shows a funnel button in every column header; a filtered column always shows it. Default False. All editions. See Column Filter. |
| `bool ShowFilterRow { get; set; }` | `bool` | Shows a row under the header to type a filter per column. Default False. All editions. See Filter Row. |
| `bool ShowFindPanel { get; set; }` | `bool` | Shows the find panel above the header (Ctrl+F). Default False. All editions. See Find Panel. |
| `bool ShowFooter { get; set; }` | `bool` | Shows the footer row with the column summaries, False by default. See Summaries. |
| `bool ShowGroupPanel { get; set; }` | `bool` | Shows the group panel above the header (False by default) and its height in DIPs (36). See Grouping. |
| `bool ShowPreview { get; set; }` | `bool` | Shows the preview row: the display text of the column PreviewColumn drawn under the cells of every data row. False by default. See Preview Row. All editions. |
| `bool ShowSheetTabs { get; set; }` | `bool` | Published. Shows the sheet tab strip under the footer. False by default. Declared in every edition, no effect in Community. See Sheets. |
| `bool ShowTruncatedHints { get; set; }` | `bool` | With ShowHint, a cell whose text does not fit shows its full text as the hint, and a header its full caption. False by default. All editions. |
| `bool ShowValidationErrors { get; set; }` | `bool` | Also marks the cells whose current value breaks a validation rule of its column, not only the cells whose last write failed. False by default (SGC_GRID_EDIT). See Validation Rules. |
| `TsgcUISpellChecker SpellChecker { get; set; }` | [TsgcUISpellChecker](../types/TsgcUISpellChecker.md) | |
| `TsgcGridSummaryScope SummaryScope { get; set; }` | [TsgcGridSummaryScope](../types/TsgcGridSummaryScope.md) | gssAll (default) summarises every row in the footer; gssSelection summarises the selected rows while at least one row is selected. Group rows always summarise all their rows. All editions. See Summaries. |
| `bool TailMode { get; set; }` | `bool` | Keep the newest row in view while the grid is scrolled to the bottom. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | utDefault (default, follows the application theme), utLight, utDark or utCustom. |
| `int TopRow { get; set; }` | `int` | The first visible row (the first display line while rows are grouped) and the horizontal scroll position. Public. |
| `TsgcGridTreeOptions Tree { get; }` | [TsgcGridTreeOptions](../types/TsgcGridTreeOptions.md) | Tree rows: KeyField, ParentField, TreeField, Indent and Expanded. The tree mode is on when KeyField and ParentField name grid columns. Registered edition only. See Tree Rows. |
| `int UndoLimit { get; set; }` | `int` | Undo steps kept, default 100; 0 disables undo. Registered edition only. See Undo and Redo. |
| `bool VertBarVisible { get; }` | `bool` | |
| `TsgcGridViewStyle ViewStyle { get; set; }` | [TsgcGridViewStyle](../types/TsgcGridViewStyle.md) | gvsTable (default) or gvsCard, which draws the view rows as cards: the arrows, Home, End, PgUp and PgDn move between the cards, Tab moves the focused field, a right click on a field caption opens the header menu of its column, and the cards are flat. See Card View. Registered edition only. |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `OnAfterFill` | [TsgcGridRangeEvent](../types/TsgcGridRangeEvent.md) | |
| `OnAfterPaint` | `EventHandler` | |
| `OnAfterPaste` | [TsgcGridRangeEvent](../types/TsgcGridRangeEvent.md) | After a complete paste, with the written range. Registered edition only. |
| `OnBeforeDelete` | [TsgcGridBeforeDeleteEvent](../types/TsgcGridBeforeDeleteEvent.md) | Before rows are deleted, with their count; set aAllow to False to keep them. There is no built-in dialog. Registered edition only. |
| `OnBeforeEdit` | [TsgcGridBeforeEditEvent](../types/TsgcGridBeforeEditEvent.md) | An editor is about to open; set aAllow to False to refuse (SGC_GRID_EDIT). |
| `OnBeforeFill` | [TsgcGridBeforeFillEvent](../types/TsgcGridBeforeFillEvent.md) | |
| `OnBeforePaste` | [TsgcGridBeforePasteEvent](../types/TsgcGridBeforePasteEvent.md) | Before a paste: change aText or set aAllow to False. Registered edition only. |
| `OnBeforeSheetDelete` | [TsgcGridSheetAllowEvent](../types/TsgcGridSheetAllowEvent.md) | (Sender, aIndex, var aAllow). Before DeleteSheet deletes the sheet aIndex; there is no built-in confirmation. Registered edition only. |
| `OnCellClick` | [TsgcGridCellEvent](../types/TsgcGridCellEvent.md) | A cell was clicked or double clicked: view row and column index. |
| `OnCellDblClick` | [TsgcGridCellEvent](../types/TsgcGridCellEvent.md) | A cell was clicked or double clicked: view row and column index. |
| `OnColumnMoved` | [TsgcGridColumnMovedEvent](../types/TsgcGridColumnMovedEvent.md) | A header drag moved a column (aFromIndex, aToIndex: Columns indexes). All editions. |
| `OnColumnResized` | [TsgcGridColumnEvent](../types/TsgcGridColumnEvent.md) | A column was resized with the mouse. |
| `OnCreateEditor` | [TsgcAvaloniaGridCreateEditorEvent](../types/TsgcAvaloniaGridCreateEditorEvent.md) | Every time an in-place editor opens: assign a TWinControl to aEditor to use it instead of the built-in editor of aKind. Registered edition only. See Cell Editors. |
| `OnDetailCellClick` | [TsgcGridDetailCellEvent](../types/TsgcGridDetailCellEvent.md) | A cell of a band was clicked: aRow is the master view row, aDetailRow and aDetailCol the view row and Columns index of the band data. Registered edition only. |
| `OnDetailExpandChange` | [TsgcGridRowExpandEvent](../types/TsgcGridRowExpandEvent.md) | A detail band was opened or closed; aRow is the master view row. Registered edition only. |
| `OnEditError` | [TsgcGridEditErrorEvent](../types/TsgcGridEditErrorEvent.md) | The text did not convert to the column DataType, or the value failed a validation rule of the column (for a paste, once for the first failing cell); aMessage can be changed (SGC_GRID_EDIT). |
| `OnEdited` | [TsgcGridEditedEvent](../types/TsgcGridEditedEvent.md) | A value was written, with the old and the new value (SGC_GRID_EDIT). |
| `OnEditorChange` | `EventHandler` | |
| `OnFilterChange` | [TsgcGridColumnEvent](../types/TsgcGridColumnEvent.md) | A column filter changed from the popup, the filter row or ClearColumnFilter(s); aCol is -1 for several columns. All editions. |
| `OnGetCellHint` | [TsgcGridCellHintEvent](../types/TsgcGridCellHintEvent.md) | The hint of a data cell with ShowHint. aHint arrives with the tag hint or, with ShowTruncatedHints, the hidden text; an empty result shows the Hint of the control. Sender is the grid. All editions. |
| `OnGetDetailData` | [TsgcGridGetDetailDataEvent](../types/TsgcGridGetDetailDataEvent.md) | Fills the rows of a band (aData) for the master key aMasterKey; set aHandled to True to keep them. Sender is the grid. Raised with no lock held. Registered edition only. |
| `OnGetEditorValue` | [TsgcAvaloniaGridEditorValueEvent](../types/TsgcAvaloniaGridEditorValueEvent.md) | Read the value from a custom editor, and load the value into it. Registered edition only. |
| `OnGetGroupText` | [TsgcGridGetGroupTextEvent](../types/TsgcGridGetGroupTextEvent.md) | Changes the caption aText of the group row aGroup. Raised with the data lock held. |
| `OnGetLookupItems` | [TsgcGridGetLookupItemsEvent](../types/TsgcGridGetLookupItemsEvent.md) | The rows of the gedLookup editor for the typed text aFilter: fill aItems with '\|' separated rows, and set aFiltered to True to show them as returned. Sender is the grid. Registered edition only. |
| `OnGroupExpandChange` | [TsgcGridGroupExpandEvent](../types/TsgcGridGroupExpandEvent.md) | A group was expanded or collapsed; aGroup is -1 after ExpandAll and CollapseAll. |
| `OnGroupingChange` | `EventHandler` | The grouped columns or their levels changed, from the group panel or from code. |
| `OnHeaderButtonClick` | [TsgcGridColumnEvent](../types/TsgcGridColumnEvent.md) | The header button of a HeaderButton column was clicked. The button does not sort, drag or open the menu, and it is mouse only. All editions. |
| `OnHeaderClick` | [TsgcGridHeaderClickEvent](../types/TsgcGridHeaderClickEvent.md) | A header was clicked, or the keyboard sort was used, before the sort changes. aSort arrives True; set it to False to keep the current sort. All editions. |
| `OnLinkClick` | [TsgcGridLinkClickEvent](../types/TsgcGridLinkClickEvent.md) | A gcdLink cell was clicked, or Enter was pressed on it: aText is the cell text and aURL the LinkField text, or aText when LinkField is empty. The grid never opens the link itself, and Ctrl and Shift clicks only select. All editions. |
| `OnLoadLayout` | [TsgcGridLoadLayoutEvent](../types/TsgcGridLoadLayoutEvent.md) | Returns the stored layout of the key aKey in aLayout. Set aHandled to True to use it instead of the file; an empty aLayout loads nothing and a layout that fails to load is ignored. All editions. |
| `OnRenderError` | [TsgcGridRenderErrorEvent](../types/TsgcGridRenderErrorEvent.md) | An exception was raised while a frame was painted, for example in OnGetCellStyle. Raised once per run of failing frames, and again after a clean frame; the previous frame stays on screen. Without a handler the message goes to OutputDebugString, so a paint error is never silent. Printing and export still raise the exception. All editions. |
| `OnRowMoved` | [TsgcGridRowMovedEvent](../types/TsgcGridRowMovedEvent.md) | After a move, once per row, with aKey, aOldRow and aNewRow (view rows), also after an undo or a redo. Published in every edition, raised in the Registered edition only. |
| `OnRowMoving` | [TsgcGridRowMovingEvent](../types/TsgcGridRowMovingEvent.md) | Before rows move: aKeys holds the moved rows in view order and aBefore the view row they go before, which can be changed. Set aAllow to False to cancel the move. Published in every edition, raised in the Registered edition only. |
| `OnRowPinned` | [TsgcGridRowPinnedEvent](../types/TsgcGridRowPinnedEvent.md) | A row was pinned or unpinned (gppNone) by PinRow, UnpinRow or ClearPinnedRows, with aKey and aPosition. All editions. |
| `OnSaveLayout` | [TsgcGridSaveLayoutEvent](../types/TsgcGridSaveLayoutEvent.md) | Stores the layout aLayout of the key aKey (AutoSaveLayout or SaveLayoutNow). Set aHandled to True and no file is written. All editions. |
| `OnSelectionChange` | `EventHandler` | The selected row or cell changed. |
| `OnSetEditorValue` | [TsgcAvaloniaGridEditorValueEvent](../types/TsgcAvaloniaGridEditorValueEvent.md) | Read the value from a custom editor, and load the value into it. Registered edition only. |
| `OnSheetChange` | `EventHandler` | After the active sheet changed, and after LoadFromXLSX loaded a workbook. Registered edition only. |
| `OnSheetChanging` | [TsgcGridSheetAllowEvent](../types/TsgcGridSheetAllowEvent.md) | (Sender, aIndex, var aAllow). Before the active sheet changes to aIndex; aAllow False cancels. Registered edition only. |
| `OnSortChange` | `EventHandler` | A header click changed the sort. |
| `OnStartRowDrag` | [TsgcGridStartRowDragEvent](../types/TsgcGridStartRowDragEvent.md) | A row drag starts: aKeys holds the keys of the selected rows in view order. Set aAllow to False to cancel it. All editions. |
| `OnTreeExpandChange` | [TsgcGridRowExpandEvent](../types/TsgcGridRowExpandEvent.md) | A tree node was expanded or collapsed; aRow is -1 after ExpandAll and CollapseAll in tree mode. Registered edition only. |
| `OnValidate` | [TsgcGridValidateEvent](../types/TsgcGridValidateEvent.md) | The converted value before it is written; change it or reject it (SGC_GRID_EDIT). |
| `OnViewChange` | `EventHandler` | The number of rows in the view or in the data changed: a filter, the find panel with FindOnlyMatches, an insert, a delete or a new Data. Raised on the UI thread after the view is rebuilt, once per change, also for changes made by writer threads. All editions. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `int AddSheet(string aName)` | `int` | Adds a sheet and returns its index, -1 for an invalid or duplicate name. Registered edition only. See Sheets. |
| `void BestFitColumn(int aCol)` | `void` | Fits the width of one column, or of every visible column, to its header and cells. All editions. |
| `void BestFitColumns()` | `void` | Fits the width of one column, or of every visible column, to its header and cells. All editions. |
| `bool CanMoveRows()` | `bool` | True when rows can move: AllowRowMove True, ReadOnly False, no sort, no grouping, no tree, no card view, no server or virtual mode and no write back to a DataSet. Registered edition only. |
| `bool CanRedo()` | `bool` | True when there is a step and the grid is not ReadOnly. Registered edition only. |
| `bool CanUndo()` | `bool` | True when there is a step and the grid is not ReadOnly. Registered edition only. |
| `void CancelEdit()` | `void` | Closes the editor without writing (SGC_GRID_EDIT). |
| `bool CellSelected(int aRow, int aCol)` | `bool` | True when the cell (view row, Columns index) is selected. All editions. |
| `void ClearColumnFilter(int aCol)` | `void` | Clears the filter of one column or of every column, and raises OnFilterChange. All editions. |
| `void ClearColumnFilters()` | `void` | Clears the filter of one column or of every column, and raises OnFilterChange. All editions. |
| `void ClearGrouping()` | `void` | Groups by the given fields (FieldName, level 0 first; unknown fields are ignored), or removes the grouping. |
| `void ClearPinnedRows()` | `void` | Unpins one row or every row, with one OnRowPinned per key. All editions. |
| `void ClearSelection()` | `void` | Selects every row (gsmMultiRow, gsmCellRange only), or nothing. All editions. |
| `bool ClearSelectionFormat()` | `bool` | Removes the format of the range or the focused cell, one undo step. Registered edition only. |
| `void ClearUndo()` | `void` | Removes every undo and redo step. Registered edition only. |
| `void ClearValidationErrors()` | `void` | Forgets the failed writes, so their error markers go away (SGC_GRID_EDIT). |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `int ColAt(double X, double Y)` | `int` | The view row and the column index under a point, -1 for none. |
| `void CollapseAll()` | `void` | Expands or collapses every group, and the new groups from now on. In tree mode they act on the tree nodes (Registered edition). |
| `void CollapseDetail(int aRow)` | `void` | Opens or closes the detail band of the master view row aRow and raises OnDetailExpandChange. Registered edition only. |
| `void CollapseGroup(int aGroup)` | `void` | Expands or collapses one group. |
| `void CollapseNode(int aRow)` | `void` | Expands or collapses the tree node of the view row aRow and raises OnTreeExpandChange. Registered edition only. |
| `bool CommitEdit()` | `bool` | Converts, validates and writes the editor text; False keeps the editor open (SGC_GRID_EDIT). |
| `void ContentChanged()` | `void` | |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](../types/TsgcUIPageSource.md) | Returns a new page source (TsgcGridPrintSource) with the current content of the grid, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it. |
| `int DeleteSelectedRows()` | `int` | Deletes the selected rows after OnBeforeDelete and returns how many were deleted. Needs AllowDelete. Registered edition only. |
| `bool DeleteSheet(int aIndex)` | `bool` | Asks OnBeforeSheetDelete and deletes the sheet; never the last one. Registered edition only. |
| `TsgcGridData DetailData(int aRow)` | [TsgcGridData](../types/TsgcGridData.md) | The rows of the band of the view row aRow, nil when it is collapsed. Read only. Registered edition only. |
| `bool DetailExpanded(int aRow)` | `bool` | True when the band of the view row aRow is open. Registered edition only. |
| `void ExpandAll()` | `void` | Expands or collapses every group, and the new groups from now on. In tree mode they act on the tree nodes (Registered edition). |
| `void ExpandDetail(int aRow)` | `void` | Opens or closes the detail band of the master view row aRow and raises OnDetailExpandChange. Registered edition only. |
| `void ExpandGroup(int aGroup)` | `void` | Expands or collapses one group. |
| `void ExpandNode(int aRow)` | `void` | Expands or collapses the tree node of the view row aRow and raises OnTreeExpandChange. Registered edition only. |
| `void ExportToPDF(string aFileName)` | `void` | Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export. |
| `void ExportToPDF(Stream aStream)` | `void` | Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export. |
| `bool FillRange(TsgcGridCellRange aSource, TsgcGridCellRange aTarget)` | `bool` | |
| `bool FindNext()` | `bool` | Focuses the next or previous cell that contains FindText, row by row from the focused cell, wrapping. False when there is none. All editions. |
| `bool FindPrevious()` | `bool` | Focuses the next or previous cell that contains FindText, row by row from the focused cell, wrapping. False when there is none. All editions. |
| `object FooterSummary(int aCol)` | `object` | The footer value of a column (Columns index) and its text; Null and an empty string when the column has no SummaryType. |
| `string FooterSummaryText(int aCol)` | `string` | The footer value of a column (Columns index) and its text; Null and an empty string when the column has no SummaryType. |
| `bool FormatSelection(TsgcGridCellFormat aFormat, TsgcGridCellFormatParts aParts)` | `bool` | Merges the parts aParts of the TsgcGridCellFormat aFormat over every cell of the range, or the focused cell, as one undo step. False when ReadOnly or nothing changed. Registered edition only. See Cell Formatting. |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `void GetPinnedRows(TsgcGridPinPosition aPosition, IList<string> aKeys)` | `void` | Fills aKeys with the keys pinned at aPosition, in pin order. All editions. |
| `void GetSelectedKeys(IList<string> aKeys)` | `void` | Fills aKeys with the keys of the selected rows in the view. All editions. |
| `void GroupBy(string[] aFieldNames)` | `void` | Groups by the given fields (FieldName, level 0 first; unknown fields are ignored), or removes the grouping. |
| `int GroupCount()` | `int` | The number of groups. |
| `TsgcGridGroupInfo GroupInfo(int aGroup)` | [TsgcGridGroupInfo](../types/TsgcGridGroupInfo.md) | Level, parent, column, member, row count, state and line of a group. |
| `bool HitTest(Point point)` | `bool` | |
| `bool InsertRow()` | `bool` | Adds a row and focuses it. Needs AllowInsert. Registered edition only. |
| `void InvertSelection()` | `void` | Flips the selection of every row of the view, in gsmMultiRow only. Rows hidden by a filter keep their state. All editions. |
| `void LinkClick(int aRow, int aCol)` | `void` | Raises OnLinkClick for a cell of a gcdLink column, as a click, the Enter key and the accessibility Invoke do. All editions. |
| `void LoadFromXLSX(Stream aStream, string aSheetName)` | `void` | Reads a sheet of an Excel workbook into Data. In ExcelMode an empty aSheetName loads every sheet with its formulas and formats. Clears the undo history and the selection. Registered edition only. See Excel Mode. |
| `void LoadFromXLSX(string aFileName, string aSheetName)` | `void` | Reads a sheet of an Excel workbook into Data. In ExcelMode an empty aSheetName loads every sheet with its formulas and formats. Clears the undo history and the selection. Registered edition only. See Excel Mode. |
| `bool LoadLayoutFromFile(string aFileName)` | `bool` | The layout in a file. Loading a missing file returns False. All editions. |
| `bool LoadLayoutFromStream(Stream aStream)` | `bool` | The layout as UTF-8 JSON in a stream. All editions. |
| `bool LoadLayoutFromString(string aText)` | `bool` | Applies a saved layout. False, and nothing changed, when aText is not a layout. All editions. |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `bool MoveRow(int aFromRow, int aToRow)` | `bool` | Moves the view row aFromRow so that it ends as the view row aToRow. One undo step. Registered edition only. See Row Reordering. |
| `bool MoveRows(IList<string> aKeys, int aBefore)` | `bool` | Moves the rows of aKeys, in view order, before the view row aBefore (the view row count: the end). One undo step. Registered edition only. |
| `bool MoveSheet(int aFrom, int aTo)` | `bool` | Moves a sheet. Registered edition only. |
| `void OverlayChanged()` | `void` | |
| `bool PasteFromClipboard()` | `bool` | Pastes tab separated text into the range or from the focused cell, as one undo step. True when cells were written. Registered edition only. See Clipboard Paste. |
| `bool PasteText(string aText)` | `bool` | Pastes tab separated text into the range or from the focused cell, as one undo step. True when cells were written. Registered edition only. See Clipboard Paste. |
| `void PinRow(string aKey, TsgcGridPinPosition aPosition)` | `void` | Pins the row of the data key aKey at the top (gppTop, the default) or at the bottom (gppBottom); gppNone unpins it. All editions. See Pinned Rows. |
| `void Print(bool aShowDialog)` | `void` | Prints the grid. True shows the print dialog (printer, copies, page range) first, False prints every page on the default printer. See Printing. |
| `bool Redo()` | `bool` | Undoes or redoes the last step. True when something was applied. Registered edition only. |
| `bool RenameSheet(int aIndex, string aName)` | `bool` | Renames a sheet and rewrites the formulas that name it. Registered edition only. |
| `void Render(DrawingContext context)` | `void` | |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |
| `void ResetLayout()` | `void` | Restores the design layout captured before the automatic load of AutoSaveLayout, summaries included; nothing happens before one was captured. All editions. |
| `int RowAt(double X, double Y)` | `int` | The view row and the column index under a point, -1 for none. |
| `TsgcGridPinPosition RowPinPosition(int aRow)` | [TsgcGridPinPosition](../types/TsgcGridPinPosition.md) | The pin position of the view row aRow, gppNone when it is not pinned. All editions. |
| `bool RowSelected(int aRow)` | `bool` | Public. True when the view row aRow is selected; writing it works in gsmMultiRow only. All editions. |
| `void SaveLayoutNow()` | `void` | Saves the layout now, through OnSaveLayout or to the default layout file. Works without AutoSaveLayout and does nothing at design time. All editions. |
| `void SaveLayoutToFile(string aFileName)` | `void` | The layout in a file. Loading a missing file returns False. All editions. |
| `void SaveLayoutToStream(Stream aStream)` | `void` | The layout as UTF-8 JSON in a stream. All editions. |
| `string SaveLayoutToString()` | `string` | The layout as JSON: column order, widths, visibility, sorting, grouping, filters, bands and panel options. All editions. See Layout Persistence. |
| `void SaveToCSV(Stream aStream, TsgcGridIOExportOptions aOptions, char aDelimiter, bool aInvariant)` | `void` | Writes the visible columns as CSV as shown: by aOptions, the group rows, a footer line per group and the footer summaries. See JSON and CSV. |
| `void SaveToCSV(string aFileName, TsgcGridIOExportOptions aOptions, char aDelimiter, bool aInvariant)` | `void` | Writes the visible columns as CSV as shown: by aOptions, the group rows, a footer line per group and the footer summaries. See JSON and CSV. |
| `void SaveToDOCX(Stream aStream, string aTitle, TsgcGridExportOptions aOptions)` | `void` | Writes the same view as SaveToHTML as a Word document, on A4 pages that turn to landscape for a wide grid. Registered edition only. See HTML and Word Export. |
| `void SaveToDOCX(string aFileName, string aTitle, TsgcGridExportOptions aOptions)` | `void` | Writes the same view as SaveToHTML as a Word document, on A4 pages that turn to landscape for a wide grid. Registered edition only. See HTML and Word Export. |
| `void SaveToHTML(Stream aStream, string aTitle, TsgcGridExportOptions aOptions)` | `void` | Writes the grid as an HTML document as shown: the visible columns with their widths on screen, the bands, the group rows, the summaries, the footer and the theme and format rule colours. See HTML and Word Export. |
| `void SaveToHTML(string aFileName, string aTitle, TsgcGridExportOptions aOptions)` | `void` | Writes the grid as an HTML document as shown: the visible columns with their widths on screen, the bands, the group rows, the summaries, the footer and the theme and format rule colours. See HTML and Word Export. |
| `void SaveToJSON(Stream aStream, TsgcGridIOExportOptions aOptions)` | `void` | Writes the visible columns as JSON as shown: by aOptions, the rows nested in group objects with their summaries, and the footer summaries. See JSON and CSV. |
| `void SaveToJSON(string aFileName, TsgcGridIOExportOptions aOptions)` | `void` | Writes the visible columns as JSON as shown: by aOptions, the rows nested in group objects with their summaries, and the footer summaries. See JSON and CSV. |
| `void SaveToPNG(string aFileName, int aWidth, int aHeight)` | `void` | Writes the current view to a PNG file. |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight)` | `void` | Writes the current view to an SVG file. |
| `void SaveToXLSX(Stream aStream, string aSheetName)` | `void` | Writes the grid as an Excel workbook with the current column widths and FrozenColumns. In ExcelMode it writes every sheet with its formulas and cell formats. Registered edition only. See Excel Export. |
| `void SaveToXLSX(string aFileName, string aSheetName)` | `void` | Writes the grid as an Excel workbook with the current column widths and FrozenColumns. In ExcelMode it writes every sheet with its formulas and cell formats. Registered edition only. See Excel Export. |
| `void ScrollToRow(int aRow)` | `void` | Scrolls the view row into view. |
| `void SelectAll()` | `void` | Selects every row (gsmMultiRow, gsmCellRange only), or nothing. All editions. |
| `int[] SelectedRows()` | `int[]` | The selected view rows, ascending. All editions. |
| `TsgcGridCellFormat SelectionFormat()` | [TsgcGridCellFormat](../types/TsgcGridCellFormat.md) | The format of the focused cell, for a toolbar. Registered edition only. |
| `TsgcGridCellRange SelectionRange()` | [TsgcGridCellRange](../types/TsgcGridCellRange.md) | gsmCellRange: the range (view rows, visible column positions); the other modes: the focused cell. All editions. |
| `string SelectionToText()` | `string` | The tab separated text Ctrl+C copies. All editions. |
| `void ServerFetchRequired()` | `void` | |
| `void SetRowSelected(int aRow, bool aValue)` | `void` | |
| `int SheetCount()` | `int` | Public, read only. The number of sheets, 1 by default. Registered edition only. |
| `void ShowColumnChooser()` | `void` | Opens the column chooser under the header. All editions. |
| `void ShowFilterPopup(int aCol)` | `void` | Opens the filter popup of the column aCol (Columns index) under its header. All editions. |
| `bool ShowPrintPreview()` | `bool` | Shows the modal print preview of the grid and returns True when the user printed or exported a PDF from it. Page setup changes made in it are kept in PrintSettings. See Print Preview. |
| `bool StartEdit(int aRow, int aCol)` | `bool` | Opens the editor on a cell, or toggles a boolean cell (SGC_GRID_EDIT). |
| `bool ToggleSelectionFontStyle(TsgcGridFontStyle aStyle)` | `bool` | Adds or removes a font style with the Excel rule (Ctrl+B, Ctrl+I, Ctrl+U, Ctrl+5). Registered edition only. |
| `bool Undo()` | `bool` | Undoes or redoes the last step. True when something was applied. Registered edition only. |
| `void UnpinRow(string aKey)` | `void` | Unpins one row or every row, with one OnRowPinned per key. All editions. |
| `string ValidationError(int aRow, int aCol)` | `string` | The validation message of a cell: the failed rule of its last write (commit or paste), else, with ShowValidationErrors, the first rule its current value breaks; empty when there is none (SGC_GRID_EDIT). |

