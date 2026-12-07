# TsgcAvaloniaDashboard

namespace: esegece.sgcDashboard
assembly: esegece.sgcDashboard.Avalonia
host: Avalonia
delphi: TsgcVCLDashboard, TsgcFMXDashboard (unit sgcDashboard_VCL)

Add `using esegece.sgcDashboard;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcDashboard_VCL

**TsgcVCLDashboard** is the VCL dashboard, Windows only. It arranges its TsgcVCLDashboardTile children on a grid of **Columns** columns and rows of **RowHeight** pixels, with **Gap** between tiles and **Padding** around them, and scrolls vertically when the tiles are taller than the control. Tiles are added at design time with the **Add Tile** verb of the component editor. See Layout for how cells are placed.

Besides plain tiles the dashboard hosts built-in tiles bound to a data source. SaveLayout and LoadLayout read and write the layout version 2 described in Persistence, which creates and frees runtime tiles. Print, the preview and ExportToPDF arrange the tiles for the breakpoint class of the page width.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaDashboard x:Name="AvaloniaDashboard1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `ActiveBreakpointProperty` | `TsgcDashboardBreakpoint` | `TsgcAvaloniaDashboard` |
| `AllowDragProperty` | `bool` | `TsgcAvaloniaDashboard` |
| `AllowResizeProperty` | `bool` | `TsgcAvaloniaDashboard` |
| `AutoFlowProperty` | `bool` | `TsgcAvaloniaDashboard` |
| `ColumnsProperty` | `int` | `TsgcAvaloniaDashboard` |
| `EditModeProperty` | `bool` | `TsgcAvaloniaDashboard` |
| `GapProperty` | `int` | `TsgcAvaloniaDashboard` |
| `PaddingProperty` | `int` | `TsgcAvaloniaDashboard` |
| `RowHeightProperty` | `int` | `TsgcAvaloniaDashboard` |
| `ShowFilterBarProperty` | `bool` | `TsgcAvaloniaDashboard` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaDashboard` |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcDashboardBreakpoint ActiveBreakpoint { get; }` | [TsgcDashboardBreakpoint](../types/TsgcDashboardBreakpoint.md) | Read only. dbpCompact, dbpMedium or dbpWide; dbpWide while Breakpoints is disabled. |
| `bool AllowDrag { get; set; }` | `bool` | Runtime move of a tile by its header. Default False. Not in the Community edition. |
| `bool AllowResize { get; set; }` | `bool` | Runtime resize of a tile by the grip in its bottom right corner. Default False. Not in the Community edition. |
| `bool AutoFlow { get; set; }` | `bool` | When True (default), a tile whose Col or Row is -1 fills the first free slot of the grid. When False, -1 is read as 0. |
| `TsgcDashboardBreakpoints Breakpoints { get; set; }` | [TsgcDashboardBreakpoints](../types/TsgcDashboardBreakpoints.md) | Responsive breakpoints: Enabled (False), CompactWidth (600), MediumWidth (1024), CompactColumns (4) and MediumColumns (8). See Responsive Layout. |
| `bool CanRedo { get; }` | `bool` | An undo or a redo step is available. Registered edition. |
| `bool CanUndo { get; }` | `bool` | An undo or a redo step is available. Registered edition. |
| `int Columns { get; set; }` | `int` | Number of grid columns. Default 12. |
| `Dictionary<string, TsgcDashboardDataSource> DataSources { get; }` | `Dictionary<string, TsgcDashboardDataSource>` | |
| `bool EditMode { get; set; }` | `bool` | False by default. The runtime designer: every tile moves and resizes, a click selects, Delete removes, Ctrl+Z and Ctrl+Y undo and redo, the tile content takes no input. Registered edition, see Runtime Designer. |
| `TsgcAvaloniaDashboardFilterBar FilterBar { get; }` | `TsgcAvaloniaDashboardFilterBar` | Read only. The filter bar, nil until a filter was shown once. Registered edition. |
| `bool FocusRingVisible { get; }` | `bool` | |
| `uint FrameCount { get; }` | `uint` | |
| `int Gap { get; set; }` | `int` | Space between two tiles, in device independent pixels. Default 12. |
| `TsgcDashboardHTMLOptions HTMLOptions { get; set; }` | [TsgcDashboardHTMLOptions](../types/TsgcDashboardHTMLOptions.md) | The options of AsHTML, SaveToHTML and SaveToHTMLStream: the title, the theme, the breakpoints, the refresh and the fonts of the page. Published. See Publish to Web. |
| `TsgcAvaloniaDashboardTile KeyboardTile { get; }` | `TsgcAvaloniaDashboardTile` | |
| `TsgcDashboardLayout Layout { get; }` | [TsgcDashboardLayout](../types/TsgcDashboardLayout.md) | The grid layout engine of the dashboard. See Layout. |
| `int MaxFPS { get; set; }` | `int` | |
| `TsgcUINotifyEvent OnLayoutChanged { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) | A runtime drag or resize changed the cell of a tile, or LoadLayout was applied. Not in the Community edition. |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `int Padding { get; set; }` | `int` | Space between the border of the dashboard and the tiles, in device independent pixels. Default 12. |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) | The page settings of Print, ShowPrintPreview and ExportToPDF: the paper, the orientation, the margins, the scaling, the header, the footer and the title. Published, so it is set in the Object Inspector. See Printing. |
| `int RowHeight { get; set; }` | `int` | Height of one grid row, in device independent pixels. Default 120. |
| `TsgcAvaloniaDashboardTile SelectedTile { get; set; }` | `TsgcAvaloniaDashboardTile` | The tile selected in EditMode, nil when none. Registered edition. |
| `bool ShowFilterBar { get; set; }` | `bool` | True by default. Shows the filter bar above the grid while a data source of the tiles is filtered. Registered edition, see Cross-filtering. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | utDefault (default, follows the application theme), utLight, utDark or utCustom. Paints the dashboard background and is followed by every tile whose ParentTheme is True, which pushes it into its hosted controls. See Themes. |
| `AvaloniaList<TsgcAvaloniaDashboardTile> Tiles { get; }` | `AvaloniaList<TsgcAvaloniaDashboardTile>` | |
| `double VerticalOffset { get; set; }` | `double` | |

## Events

| Event | Handler | Description |
| --- | --- | --- |
| `BreakpointChanged` | `EventHandler` | |
| `FilterChanged` | `EventHandler<TsgcAvaloniaDashboardFilterEventArgs>` | |
| `SelectionChanged` | `EventHandler` | |
| `TileAdded` | `EventHandler<TsgcAvaloniaDashboardTileEventArgs>` | |
| `TileRemoving` | `EventHandler<TsgcAvaloniaDashboardTileRemovingEventArgs>` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `TsgcAvaloniaDashboardTile AddTile(string aKind)` | `TsgcAvaloniaDashboardTile` | Adds a tile of a registered kind ('chart', 'gauge', 'grid', 'pivot', 'map'; '' or 'tile' for a plain tile) in the first free slot, owned by the Owner of the dashboard. nil when the kind is not registered. Registered edition. |
| `void ApplyTheme()` | `void` | Applies again the theme of every tile to the controls it hosts, for example after controls were added or changed in code. |
| `void Arrange()` | `void` | Places the tiles on the grid now. The dashboard arranges itself when a tile or a grid property changes, so a call is rarely needed. |
| `string AsHTML(TsgcDashboardHTMLOptions aOptions)` | `string` | The dashboard as one self contained HTML5 page, every visible tile drawn as inline SVG. nil uses HTMLOptions. See Publish to Web. |
| `void ClearFilters()` | `void` | Removes every cross-filter condition of the data sources of the tiles. Registered edition. |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `void ContentChanged()` | `void` | |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](../types/TsgcUIPageSource.md) | Returns a new page source (TsgcDashboardPrintSource) with the current content of the dashboard, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it. |
| `string DataSourceName(TsgcDashboardDataSource aSource)` | `string` | |
| `void ExportToPDF(string aFileName)` | `void` | Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export. |
| `void ExportToPDF(Stream aStream)` | `void` | Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export. |
| `void FillHTMLWriter(TsgcDashboardHTMLWriter aWriter)` | `void` | Fills a TsgcDashboardHTMLWriter with the grid, the breakpoints, the filter chips and the visible tiles in reading order. |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `bool HitTest(Point point)` | `bool` | |
| `bool IsRuntimeTile(TsgcAvaloniaDashboardTile aTile)` | `bool` | |
| `void LoadLayout(string aJSON)` | `void` | Applies a SaveLayout text. Tiles are matched by Name, unknown names are ignored and tiles missing from the text keep their cells. One arrange, then OnLayoutChanged. Not in the Community edition. |
| `void LoadLayoutFromFile(string aFileName)` | `void` | Reads a layout file written by SaveLayoutToFile. A BOM is skipped. Not in the Community edition. |
| `void LoadLayoutFromStream(Stream aStream)` | `void` | Reads a layout from a stream. A BOM is skipped. Not in the Community edition. |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `void NotifyDesignChange()` | `void` | Call it before a designer changes a tile setting: the current layout becomes an undo step. Registered edition. |
| `void OverlayChanged()` | `void` | |
| `void Print(bool aShowDialog)` | `void` | Prints the dashboard. True shows the print dialog (printer, copies, page range) first, False prints every page on the default printer. See Printing. |
| `bool Redo()` | `bool` | Restores the layout before the last edit, or applies it again. Registered edition. |
| `bool RemoveTile(TsgcAvaloniaDashboardTile aTile)` | `bool` | Removes a tile after OnTileRemoving: a tile created at runtime is freed, a tile of the form is hidden. False when the tile was not removed. Registered edition. |
| `void Render(DrawingContext context)` | `void` | |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |
| `string SaveLayout()` | `string` | The grid metrics and the cell and visibility of every named tile as JSON. Not in the Community edition. |
| `void SaveLayoutToFile(string aFileName)` | `void` | Writes SaveLayout to a file, UTF-8 without BOM. Not in the Community edition. |
| `void SaveLayoutToStream(Stream aStream)` | `void` | Writes SaveLayout to a stream, UTF-8 without BOM. Not in the Community edition. |
| `void SaveToHTML(string aFileName, TsgcDashboardHTMLOptions aOptions)` | `void` | Writes the page of AsHTML to a file or a stream. |
| `void SaveToHTMLStream(Stream aStream, TsgcDashboardHTMLOptions aOptions)` | `void` | |
| `bool ShowPrintPreview()` | `bool` | Shows the modal print preview of the dashboard and returns True when the user printed or exported a PDF from it. Page setup changes made in it are kept in PrintSettings. See Print Preview. |
| `bool Undo()` | `bool` | Restores the layout before the last edit, or applies it again. Registered edition. |

