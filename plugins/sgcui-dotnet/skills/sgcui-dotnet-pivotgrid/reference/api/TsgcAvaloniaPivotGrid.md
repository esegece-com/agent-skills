# TsgcAvaloniaPivotGrid

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid.Avalonia
host: Avalonia
delphi: TsgcVCLPivotGrid, TsgcFMXPivotGrid (unit sgcPivotGrid_VCL)

Add `using esegece.sgcPivotGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPivotGrid_VCL

**TsgcVCLPivotGrid** is the VCL pivot grid, Windows only. It owns a TsgcPivotEngine, published as Pivot, and draws its result with virtual rows and columns: a frozen corner, multi level column headers with spans, row headers, `+` and `-` buttons, totals and grand totals. It scrolls with native scroll bars and the mouse wheel (Shift scrolls horizontally), resizes a column by the edge of its header, and has a keyboard interface: the arrows, PgUp, PgDn, Home and End move the selection, Right and Left (or + and -) expand and collapse a member when the row header has the focus, and Enter drills down. It inherits from TsgcUIVCLControl and publishes Align, Anchors, Constraints, Enabled, PopupMenu, ShowHint, ParentShowHint, TabOrder, TabStop and Visible.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaPivotGrid x:Name="AvaloniaPivotGrid1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AccentColorProperty` | `uint` | `TsgcAvaloniaPivotGrid` |
| `AlternateRowsProperty` | `bool` | `TsgcAvaloniaPivotGrid` |
| `AutoColumnWidthsProperty` | `bool` | `TsgcAvaloniaPivotGrid` |
| `BlankRowAfterItemProperty` | `bool` | `TsgcAvaloniaPivotGrid` |
| `BorderBrushProperty` | `IBrush` | `TsgcAvaloniaPivotGrid` |
| `BorderThicknessProperty` | `Thickness` | `TsgcAvaloniaPivotGrid` |
| `FontSizeProperty` | `double` | `TsgcAvaloniaPivotGrid` |
| `GridLinesProperty` | `bool` | `TsgcAvaloniaPivotGrid` |
| `HeaderHeightProperty` | `int` | `TsgcAvaloniaPivotGrid` |
| `IndentWidthProperty` | `int` | `TsgcAvaloniaPivotGrid` |
| `ItemsSourceProperty` | `IEnumerable` | `TsgcAvaloniaPivotGrid` |
| `MaxColumnWidthProperty` | `int` | `TsgcAvaloniaPivotGrid` |
| `MinColumnWidthProperty` | `int` | `TsgcAvaloniaPivotGrid` |
| `RepeatItemLabelsProperty` | `bool` | `TsgcAvaloniaPivotGrid` |
| `RowHeightProperty` | `int` | `TsgcAvaloniaPivotGrid` |
| `RowLayoutProperty` | `TsgcPivotRowLayout` | `TsgcAvaloniaPivotGrid` |
| `SelectedColProperty` | `int` | `TsgcAvaloniaPivotGrid` |
| `SelectedRowProperty` | `int` | `TsgcAvaloniaPivotGrid` |
| `ShowExpandButtonsProperty` | `bool` | `TsgcAvaloniaPivotGrid` |
| `ShowPrefilterBarProperty` | `bool` | `TsgcAvaloniaPivotGrid` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaPivotGrid` |
| `TotalsBoldProperty` | `bool` | `TsgcAvaloniaPivotGrid` |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `uint AccentColor { get; set; }` | `uint` | A $AARRGGBB accent colour. 0 (default) uses the accent of the theme. |
| `bool AlternateRows { get; set; }` | `bool` | Shades every other row. Default False. |
| `bool AutoColumnWidths { get; set; }` | `bool` | Fits the data columns to their content. When False they are 96 DIPs wide. The row header columns always fit. Default True. |
| `bool BlankRowAfterItem { get; set; }` | `bool` | False (default). True adds an empty row after every group of an outer row level. A blank row cannot be selected and the keyboard skips it. |
| `IBrush BorderBrush { get; set; }` | `IBrush` | |
| `Thickness BorderThickness { get; set; }` | `Thickness` | |
| `TsgcPivotFields Fields { get; }` | [TsgcPivotFields](../types/TsgcPivotFields.md) | |
| `double FontSize { get; set; }` | `double` | The font size of the cells in points. Default 12. |
| `TsgcPivotFormatRules FormatRules { get; }` | [TsgcPivotFormatRules](../types/TsgcPivotFormatRules.md) | The conditional format rules of the cells. |
| `uint FrameCount { get; }` | `uint` | |
| `bool GridLines { get; set; }` | `bool` | Draws the cell lines. Default True. |
| `int HeaderHeight { get; set; }` | `int` | The height of a column header row in DIPs. Default 26. |
| `int IndentWidth { get; set; }` | `int` | The indent of each row level in the compact layout, in DIPs. Default 16. |
| `TsgcPivotSource_Table ItemsBinding { get; }` | `TsgcPivotSource_Table` | |
| `IEnumerable ItemsSource { get; set; }` | `IEnumerable` | |
| `int MaxColumnWidth { get; set; }` | `int` | The limits of the automatic data column widths, in DIPs. Defaults 48 and 320. |
| `int MaxFPS { get; set; }` | `int` | The highest number of frames per second the control draws. |
| `int MinColumnWidth { get; set; }` | `int` | The limits of the automatic data column widths, in DIPs. Defaults 48 and 320. |
| `TsgcAvaloniaPivotHitEvent OnCellClick { get; set; }` | [TsgcAvaloniaPivotHitEvent](../types/TsgcAvaloniaPivotHitEvent.md) | A click or a double click, with the hit info of the point. |
| `TsgcAvaloniaPivotHitEvent OnCellDblClick { get; set; }` | [TsgcAvaloniaPivotHitEvent](../types/TsgcAvaloniaPivotHitEvent.md) | A click or a double click, with the hit info of the point. |
| `TsgcAvaloniaPivotHitEvent OnColumnResized { get; set; }` | [TsgcAvaloniaPivotHitEvent](../types/TsgcAvaloniaPivotHitEvent.md) | The user resized a column by dragging the edge of its header. |
| `TsgcAvaloniaPivotDrillDownEvent OnDrillDown { get; set; }` | [TsgcAvaloniaPivotDrillDownEvent](../types/TsgcAvaloniaPivotDrillDownEvent.md) | Enter or a double click on a cell: aRowItem, aDataCol and var aHandled. Call Pivot.DrillDown or Pivot.GetSourceRows to read the source rows, or ShowDrillDownWindow to show them. When no handler is assigned and DrillDownWindow is True, the grid opens the drill-through window itself. |
| `TsgcAvaloniaPivotExpandEvent OnExpandChange { get; set; }` | [TsgcAvaloniaPivotExpandEvent](../types/TsgcAvaloniaPivotExpandEvent.md) | After a member was expanded or collapsed by the user: aAxis and aItem. |
| `TsgcPivotCellStyleEvent OnGetCellStyle { get; set; }` | [TsgcPivotCellStyleEvent](../types/TsgcPivotCellStyleEvent.md) | Before a data cell is drawn: aRowItem, aDataCol and var aBack, aFore and aBold, after the format rules. |
| `TsgcPivotCellTextEvent OnGetCellText { get; set; }` | [TsgcPivotCellTextEvent](../types/TsgcPivotCellTextEvent.md) | Before a data cell is drawn: aRowItem, aDataCol and var aText, the formatted value, or Pivot.EmptyText when the cell is empty. |
| `TsgcUINotifyEvent OnSelectionChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | SelectedRow or SelectedCol changed. |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `TsgcPivotEngine Pivot { get; set; }` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) | The engine the grid owns: its fields, data, totals and captions, streamed with the form. The grid implements IsgcUITable by delegating to it. |
| `TsgcPivotPrefilterBarPart PrefilterBarHot { get; }` | [TsgcPivotPrefilterBarPart](../types/TsgcPivotPrefilterBarPart.md) | Public, read only. The part of the bar under the mouse: pbpNone, pbpCheck, pbpText or pbpClear. |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) | The page settings of Print, ShowPrintPreview and ExportToPDF: the paper, the orientation, the margins, the scaling, the header, the footer and the title. Published, so it is set in the Object Inspector. See Printing. |
| `TsgcPivotGridRenderer Renderer { get; }` | [TsgcPivotGridRenderer](../types/TsgcPivotGridRenderer.md) | Public, read only. The renderer that draws the grid. |
| `bool RepeatItemLabels { get; set; }` | `bool` | False (default). True repeats the label of an outer item on every row of its group in the tabular and outline layouts. |
| `int RowHeight { get; set; }` | `int` | The height of a row in DIPs. Default 24. |
| `TsgcPivotRowLayout RowLayout { get; set; }` | [TsgcPivotRowLayout](../types/TsgcPivotRowLayout.md) | pvlCompact (default) draws the row levels in one indented header column, pvlTabular gives each level its own column, pvlOutline gives each level its own column with the label of an outer item on a row of its own. See Report layouts. |
| `int ScrollX { get; set; }` | `int` | Public. The horizontal scroll offset of the data columns. |
| `int SelectedCol { get; set; }` | `int` | Public. The selected data column, -1 when the row header has the focus or nothing is selected. |
| `int SelectedRow { get; set; }` | `int` | Public. The selected row item, -1 for none. |
| `PixelRect Selection { get; }` | `PixelRect` | Public, read only. The selected range: Left to Right are the data columns (-1 is the row header) and Top to Bottom the row items, inclusive. It is the selected cell without a range, and all -1 when nothing is selected. Shift+arrows and Shift+click extend it. See Export. |
| `bool ShowExpandButtons { get; set; }` | `bool` | Shows the `+` and `-` buttons of the members that have children. Default True. |
| `bool ShowPrefilterBar { get; set; }` | `bool` | Published. Default False. True shows the prefilter bar at the bottom of the grid while the engine has a Prefilter: a check box for PrefilterEnabled, the prefilter text (a click opens the editor) and an X that clears the prefilter. The bar takes its own height, so the rows and the scroll bars use only the area above it. See Prefilter. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | utDefault (default, follows the application theme), utLight, utDark or utCustom. |
| `int TopRow { get; set; }` | `int` | Public. The first row item shown under the column headers. |
| `bool TotalsBold { get; set; }` | `bool` | Draws the totals in bold. Default True. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void BeginInit()` | `void` | |
| `void BuildClipboardData(bool aSelection, out string aText, out string aCSV, out string aHTML)` | `void` | Returns the text, the CSV and the HTML fragment that the copy methods put on the clipboard, for the selection (True) or the whole pivot (False), without touching the clipboard. |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `void ContentChanged()` | `void` | |
| `void CopySelectionToClipboard()` | `void` | Copies the selected cells, or the whole pivot when nothing is selected. Ctrl+C and Ctrl+Insert call it. |
| `void CopyToClipboard()` | `void` | Copies the whole pivot to the clipboard. Text separated by tabs, HTML Format and Csv. See Export. |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](../types/TsgcUIPageSource.md) | Returns a new page source (TsgcPivotGridPrintSource) with the current content of the pivot table, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it. |
| `bool EditPrefilter()` | `bool` | Opens the modal dialog of the Prefilter of the engine and returns True when the user applied a change. An invalid tree is not applied and the dialog shows the error. See Prefilter. |
| `void EndInit()` | `void` | |
| `void ExportToPDF(string aFileName)` | `void` | Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export. |
| `void ExportToPDF(Stream aStream)` | `void` | Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export. |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `TsgcPivotHitInfo HitTest(double X, double Y)` | [TsgcPivotHitInfo](../types/TsgcPivotHitInfo.md) | The part under a point in device pixels: Part (pvhNone, pvhCorner, pvhColumnHeader, pvhRowHeader, pvhCell, pvhExpandButton, pvhColumnResize), RowItem, DataCol and Level. |
| `bool HitTest(Point point)` | `bool` | The part under a point in device pixels: Part (pvhNone, pvhCorner, pvhColumnHeader, pvhRowHeader, pvhCell, pvhExpandButton, pvhColumnResize), RowItem, DataCol and Level. |
| `void LoadLayoutFromFile(string aFileName)` | `void` | The layout of Pivot as JSON, with the column widths of the grid. Advanced edition. See Layout persistence. |
| `void LoadLayoutFromString(string aJSON)` | `void` | The layout of Pivot as JSON, with the column widths of the grid. Advanced edition. See Layout persistence. |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `void OverlayChanged()` | `void` | |
| `bool PrefilterBarVisible()` | `bool` | True when the prefilter bar is shown now: ShowPrefilterBar is True and the engine has a Prefilter, enabled or not. |
| `void Print(bool aShowDialog)` | `void` | Prints the pivot table. True shows the print dialog (printer, copies, page range) first, False prints every page on the default printer. See Printing. |
| `void Recalculate()` | `void` | Recalculates the engine now. |
| `void Render(DrawingContext context)` | `void` | |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |
| `void SaveLayoutToFile(string aFileName)` | `void` | The layout of Pivot as JSON, with the column widths of the grid. Advanced edition. See Layout persistence. |
| `string SaveLayoutToString()` | `string` | The layout of Pivot as JSON, with the column widths of the grid. Advanced edition. See Layout persistence. |
| `void SaveToCSV(string aFileName)` | `void` | The current view as a table. See Export. |
| `void SaveToCSV(Stream aStream)` | `void` | The current view as a table. See Export. |
| `void SaveToHTML(string aFileName)` | `void` | The current view as a table. See Export. |
| `void SaveToHTML(Stream aStream)` | `void` | The current view as a table. See Export. |
| `void SaveToJSON(string aFileName)` | `void` | The current view as a table. See Export. |
| `void SaveToJSON(Stream aStream)` | `void` | The current view as a table. See Export. |
| `void SaveToPNG(string aFileName, int aWidth, int aHeight)` | `void` | The whole view as an image, sizes in DIPs, 0 is the content size, up to 16384 pixels. |
| `void SaveToPNG(Stream aStream, int aWidth, int aHeight)` | `void` | The whole view as an image, sizes in DIPs, 0 is the content size, up to 16384 pixels. |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight)` | `void` | The whole view as an image, sizes in DIPs, 0 is the content size, up to 16384 pixels. |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight)` | `void` | The whole view as an image, sizes in DIPs, 0 is the content size, up to 16384 pixels. |
| `void SaveToXLSX(Stream aStream, string aSheetName)` | `void` | The current view as an Excel workbook, with the row layout and the column widths of the grid. With aPivotTable True it writes a live Excel PivotTable with the source rows instead. Advanced edition. See Export to XLSX. |
| `void SaveToXLSX(Stream aStream, string aSheetName, bool aPivotTable)` | `void` | The current view as an Excel workbook, with the row layout and the column widths of the grid. With aPivotTable True it writes a live Excel PivotTable with the source rows instead. Advanced edition. See Export to XLSX. |
| `void SaveToXLSX(string aFileName, string aSheetName)` | `void` | The current view as an Excel workbook, with the row layout and the column widths of the grid. With aPivotTable True it writes a live Excel PivotTable with the source rows instead. Advanced edition. See Export to XLSX. |
| `void SaveToXLSX(string aFileName, string aSheetName, bool aPivotTable)` | `void` | The current view as an Excel workbook, with the row layout and the column widths of the grid. With aPivotTable True it writes a live Excel PivotTable with the source rows instead. Advanced edition. See Export to XLSX. |
| `void ScrollToCell(int aRowItem, int aDataCol)` | `void` | Scrolls until the cell is visible. -1 leaves that axis alone. |
| `bool ShowPrintPreview()` | `bool` | Shows the modal print preview of the pivot table and returns True when the user printed or exported a PDF from it. Page setup changes made in it are kept in PrintSettings. See Print Preview. |

