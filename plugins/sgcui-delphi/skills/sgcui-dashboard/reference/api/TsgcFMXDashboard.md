# TsgcFMXDashboard

unit: sgcDashboard_FMX

Add `sgcDashboard_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcDashboard_FMX

**TsgcFMXDashboard** is the FireMonkey dashboard, available from Delphi XE6. It has the same grid, theme and persistence members as TsgcVCLDashboard. It descends from TVertScrollBox, so the tiles scroll vertically, and its **Padding** is an Integer in device independent pixels that replaces the TBounds Padding of FMX controls. The **Add Tile** verb of the component editor is available in the Windows IDE.

Besides plain tiles the dashboard hosts built-in tiles bound to a data source. SaveLayout and LoadLayout read and write the layout version 2 described in Persistence, which creates and frees runtime tiles. Print, the preview and ExportToPDF arrange the tiles for the breakpoint class of the page width.

### Example

```pascal
constructor TfrmMain.Create(aOwner: TComponent);
var
  oTile: TsgcFMXDashboardTile;
  oCard: TsgcFMXKPICard;
begin
  inherited CreateNew(aOwner);
  Caption := 'sgcDashboard FMX Quick Start';
  Width := 900;
  Height := 560;

  FDashboard := TsgcFMXDashboard.Create(Self);
  FDashboard.Parent := Self;
  FDashboard.Align := TAlignLayout.Client;
  FDashboard.Columns := 12;
  FDashboard.RowHeight := 110;

  oTile := TsgcFMXDashboardTile.Create(Self);
  oTile.Parent := FDashboard;
  oTile.ColSpan := 4;
  oTile.RowSpan := 2;
  oTile.ShowHeader := False;

  oCard := TsgcFMXKPICard.Create(Self);
  oCard.Parent := oTile;
  oCard.Align := TAlignLayout.Client;
  oCard.Title := 'Active users';
  oCard.Value := '1,284';
  oCard.Trend := ktDown;
  oCard.TrendValue := '-2.1 %';
  oCard.AddValue(1310);
  oCard.AddValue(1284);

  FDashboard.Theme := utDark;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `FilterBar: TsgcFMXDashboardFilterBar (read-only)` | [TsgcFMXDashboardFilterBar](../types/TsgcFMXDashboardFilterBar.md) | `__property TsgcFMXDashboardFilterBar * FilterBar /* read-only */;` | Read only. The filter bar, nil until a filter was shown once. Registered edition. |
| `CanUndo: Boolean (read-only)` | `Boolean` | `__property bool CanUndo /* read-only */;` | Read only. An undo or a redo step is available. Registered edition. |
| `CanRedo: Boolean (read-only)` | `Boolean` | `__property bool CanRedo /* read-only */;` | Read only. An undo or a redo step is available. Registered edition. |
| `SelectedTile: TsgcFMXDashboardTile` | [TsgcFMXDashboardTile](../types/TsgcFMXDashboardTile.md) | `__property TsgcFMXDashboardTile * SelectedTile;` | The tile selected in EditMode, nil when none. Registered edition. |
| `ActiveBreakpoint: TsgcDashboardBreakpoint (read-only)` | [TsgcDashboardBreakpoint](../types/TsgcDashboardBreakpoint.md) | `__property TsgcDashboardBreakpoint ActiveBreakpoint /* read-only */;` | Read only. dbpCompact, dbpMedium or dbpWide; dbpWide while Breakpoints is disabled. |
| `Layout: TsgcDashboardLayout (read-only)` | [TsgcDashboardLayout](../types/TsgcDashboardLayout.md) | `__property TsgcDashboardLayout * Layout /* read-only */;` | The grid layout engine of the dashboard. See Layout. |
| `HTMLOptions: TsgcDashboardHTMLOptions` | [TsgcDashboardHTMLOptions](../types/TsgcDashboardHTMLOptions.md) | `__property TsgcDashboardHTMLOptions * HTMLOptions;` | The options of AsHTML, SaveToHTML and SaveToHTMLStream: the title, the theme, the breakpoints, the refresh and the fonts of the page. Published. See Publish to Web. |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |
| `CanFocus` |  | `__property CanFocus;` |  |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) | `__property TsgcUIPageSettings * PrintSettings;` | The page settings of Print, ShowPrintPreview and ExportToPDF: the paper, the orientation, the margins, the scaling, the header, the footer and the title. Published, so it is set in the Object Inspector. See Printing. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault (default, follows the application theme), utLight, utDark or utCustom. Paints the dashboard background and is followed by every tile whose ParentTheme is True, which pushes it into its hosted controls. See Themes. |
| `Columns: Integer` | `Integer` | `__property int Columns;` | Number of grid columns. Default 12. |
| `RowHeight: Integer` | `Integer` | `__property int RowHeight;` | Height of one grid row, in device independent pixels. Default 120. |
| `Gap: Integer` | `Integer` | `__property int Gap;` | Space between two tiles, in device independent pixels. Default 12. |
| `Padding: Integer` | `Integer` | `__property int Padding;` | Space between the border of the dashboard and the tiles, in device independent pixels. Default 12. |
| `AutoFlow: Boolean` | `Boolean` | `__property bool AutoFlow;` | When True (default), a tile whose Col or Row is -1 fills the first free slot of the grid. When False, -1 is read as 0. |
| `Breakpoints: TsgcDashboardBreakpoints` | [TsgcDashboardBreakpoints](../types/TsgcDashboardBreakpoints.md) | `__property TsgcDashboardBreakpoints * Breakpoints;` | Responsive breakpoints: Enabled (False), CompactWidth (600), MediumWidth (1024), CompactColumns (4) and MediumColumns (8). See Responsive Layout. |
| `ShowFilterBar: Boolean` | `Boolean` | `__property bool ShowFilterBar;` | True by default. Shows the filter bar above the grid while a data source of the tiles is filtered. Registered edition, see Cross-filtering. |
| `EditMode: Boolean` | `Boolean` | `__property bool EditMode;` | False by default. The runtime designer: every tile moves and resizes, a click selects, Delete removes, Ctrl+Z and Ctrl+Y undo and redo, the tile content takes no input. Registered edition, see Runtime Designer. |
| `AllowDrag: Boolean` | `Boolean` | `__property bool AllowDrag;` | Runtime move of a tile by its header. Default False. Not in the Community edition. |
| `AllowResize: Boolean` | `Boolean` | `__property bool AllowResize;` | Runtime resize of a tile by the grip in its bottom right corner. Default False. Not in the Community edition. |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnBreakpointChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBreakpointChanged;` | ActiveBreakpoint changed, after the tiles were arranged for it. |
| `OnTileAdded: TsgcFMXDashboardTileEvent` | [TsgcFMXDashboardTileEvent](../types/TsgcFMXDashboardTileEvent.md) | `__property TsgcFMXDashboardTileEvent OnTileAdded;` | procedure(Sender: TObject; aTile: TsgcFMXDashboardTile). AddTile or LoadLayout created a tile. Registered edition. |
| `OnTileRemoving: TsgcFMXDashboardTileRemovingEvent` | [TsgcFMXDashboardTileRemovingEvent](../types/TsgcFMXDashboardTileRemovingEvent.md) | `__property TsgcFMXDashboardTileRemovingEvent OnTileRemoving;` | procedure(Sender: TObject; aTile: TsgcFMXDashboardTile; var aAccept: Boolean). RemoveTile is about to remove a tile; set aAccept to False to keep it. Registered edition. |
| `OnFilterChanged: TsgcFMXDashboardFilterEvent` | [TsgcFMXDashboardFilterEvent](../types/TsgcFMXDashboardFilterEvent.md) | `__property TsgcFMXDashboardFilterEvent OnFilterChanged;` | procedure(Sender: TObject; aSource: TsgcDashboardDataSource). A cross-filter condition of a data source changed. Registered edition. |
| `OnSelectionChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChanged;` | SelectedTile changed. Registered edition. |
| `OnLayoutChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnLayoutChanged;` | A runtime drag or resize changed the cell of a tile, or LoadLayout was applied. Not in the Community edition. |

## Methods

Delphi

```pascal
procedure Arrange;
function AddTile(const aKind: string): TsgcFMXDashboardTile;
procedure RemoveTile(aTile: TsgcFMXDashboardTile);
procedure ClearFilters;
procedure Undo;
procedure Redo;
procedure NotifyDesignChange;
function SaveLayout: string;
procedure LoadLayout(const aJSON: string);
procedure SaveLayoutToFile(const aFileName: string);
procedure LoadLayoutFromFile(const aFileName: string);
procedure SaveLayoutToStream(aStream: TStream);
procedure LoadLayoutFromStream(aStream: TStream);
procedure ApplyTheme;
function CreatePrintSource: TsgcUIPageSource;
procedure Print(aShowDialog: Boolean = True);
function ShowPrintPreview: Boolean;
procedure ExportToPDF(const aFileName: string);
procedure ExportToPDF(aStream: TStream);
function AsHTML(aOptions: TsgcDashboardHTMLOptions = nil): string;
procedure SaveToHTML(const aFileName: string; aOptions: TsgcDashboardHTMLOptions = nil);
procedure SaveToHTMLStream(aStream: TStream; aOptions: TsgcDashboardHTMLOptions = nil);
procedure FillHTMLWriter(aWriter: TsgcDashboardHTMLWriter);
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
void __fastcall Arrange();
TsgcFMXDashboardTile * __fastcall AddTile(const UnicodeString aKind);
void __fastcall RemoveTile(TsgcFMXDashboardTile * aTile);
void __fastcall ClearFilters();
void __fastcall Undo();
void __fastcall Redo();
void __fastcall NotifyDesignChange();
UnicodeString __fastcall SaveLayout();
void __fastcall LoadLayout(const UnicodeString aJSON);
void __fastcall SaveLayoutToFile(const UnicodeString aFileName);
void __fastcall LoadLayoutFromFile(const UnicodeString aFileName);
void __fastcall SaveLayoutToStream(TStream * aStream);
void __fastcall LoadLayoutFromStream(TStream * aStream);
void __fastcall ApplyTheme();
TsgcUIPageSource * __fastcall CreatePrintSource();
void __fastcall Print(bool aShowDialog = True);
bool __fastcall ShowPrintPreview();
void __fastcall ExportToPDF(const UnicodeString aFileName);
void __fastcall ExportToPDF(TStream * aStream);
UnicodeString __fastcall AsHTML(TsgcDashboardHTMLOptions * aOptions = nil);
void __fastcall SaveToHTML(const UnicodeString aFileName, TsgcDashboardHTMLOptions * aOptions = nil);
void __fastcall SaveToHTMLStream(TStream * aStream, TsgcDashboardHTMLOptions * aOptions = nil);
void __fastcall FillHTMLWriter(TsgcDashboardHTMLWriter * aWriter);
TsgcUIAccElement * __fastcall GetAccRoot();
```

| Methods | Description |
| --- | --- |
| `Arrange` | Places the tiles on the grid now. The dashboard arranges itself when a tile or a grid property changes, so a call is rarely needed. |
| `AddTile` | Adds a tile of a registered kind ('chart', 'gauge', 'grid', 'pivot', 'map'; '' or 'tile' for a plain tile) in the first free slot, owned by the Owner of the dashboard. nil when the kind is not registered. Registered edition. |
| `RemoveTile` | Removes a tile after OnTileRemoving: a tile created at runtime is freed, a tile of the form is hidden. Registered edition. |
| `ClearFilters` | Removes every cross-filter condition of the data sources of the tiles. Registered edition. |
| `Undo` | Restores the layout before the last edit, or applies it again. Registered edition. |
| `Redo` | Restores the layout before the last edit, or applies it again. Registered edition. |
| `NotifyDesignChange` | Call it before a designer changes a tile setting: the current layout becomes an undo step. Registered edition. |
| `SaveLayout` | The grid metrics and the cell and visibility of every named tile as JSON. Not in the Community edition. |
| `LoadLayout` | Applies a SaveLayout text. Tiles are matched by Name, unknown names are ignored and tiles missing from the text keep their cells. One arrange, then OnLayoutChanged. Not in the Community edition. |
| `SaveLayoutToFile` | Writes SaveLayout to a file, UTF-8 without BOM. Not in the Community edition. |
| `LoadLayoutFromFile` | Reads a layout file written by SaveLayoutToFile. A BOM is skipped. Not in the Community edition. |
| `SaveLayoutToStream` | Writes SaveLayout to a stream, UTF-8 without BOM. Not in the Community edition. |
| `LoadLayoutFromStream` | Reads a layout from a stream. A BOM is skipped. Not in the Community edition. |
| `ApplyTheme` | Applies again the theme of every tile to the controls it hosts, for example after controls were added or changed in code. |
| `CreatePrintSource` | Returns a new page source (TsgcDashboardPrintSource) with the current content of the dashboard, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it. |
| `Print` | Prints the dashboard on Windows and macOS. True shows the print dialog first, False prints on the active printer. Raises EsgcUIPrint on iOS and Android. See Printing. |
| `ShowPrintPreview` | Shows the print preview of the dashboard: modal on Windows and macOS, not modal on iOS and Android. Returns True. On Windows and macOS, page setup changes made in it are kept in PrintSettings. See Print Preview. |
| `ExportToPDF` | Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export. |
| `AsHTML` | The dashboard as one self contained HTML5 page, every visible tile drawn as inline SVG. nil uses HTMLOptions. See Publish to Web. |
| `SaveToHTML` | Writes the page of AsHTML to a file or a stream. |
| `FillHTMLWriter` | Fills a TsgcDashboardHTMLWriter with the grid, the breakpoints, the filter chips and the visible tiles in reading order. |

## Method details

### Arrange

Places the tiles on the grid now. The dashboard arranges itself when a tile or a grid property changes, so a call is rarely needed.

```pascal
procedure Arrange;
```

```cpp
void __fastcall Arrange();
```

### AddTile

Adds a tile of a registered kind ('chart', 'gauge', 'grid', 'pivot', 'map'; '' or 'tile' for a plain tile) in the first free slot, owned by the Owner of the dashboard. nil when the kind is not registered. Registered edition.

```pascal
function AddTile(const aKind: string): TsgcFMXDashboardTile;
```

```cpp
TsgcFMXDashboardTile * __fastcall AddTile(const UnicodeString aKind);
```

**Returns:** TsgcFMXDashboardTile

### RemoveTile

Removes a tile after OnTileRemoving: a tile created at runtime is freed, a tile of the form is hidden. Registered edition.

```pascal
procedure RemoveTile(aTile: TsgcFMXDashboardTile);
```

```cpp
void __fastcall RemoveTile(TsgcFMXDashboardTile * aTile);
```

### ClearFilters

Removes every cross-filter condition of the data sources of the tiles. Registered edition.

```pascal
procedure ClearFilters;
```

```cpp
void __fastcall ClearFilters();
```

### Undo

Restores the layout before the last edit, or applies it again. Registered edition.

```pascal
procedure Undo;
```

```cpp
void __fastcall Undo();
```

### Redo

Restores the layout before the last edit, or applies it again. Registered edition.

```pascal
procedure Redo;
```

```cpp
void __fastcall Redo();
```

### NotifyDesignChange

Call it before a designer changes a tile setting: the current layout becomes an undo step. Registered edition.

```pascal
procedure NotifyDesignChange;
```

```cpp
void __fastcall NotifyDesignChange();
```

### SaveLayout

The grid metrics and the cell and visibility of every named tile as JSON. Not in the Community edition.

```pascal
function SaveLayout: string;
```

```cpp
UnicodeString __fastcall SaveLayout();
```

**Returns:** string

### LoadLayout

Applies a SaveLayout text. Tiles are matched by Name, unknown names are ignored and tiles missing from the text keep their cells. One arrange, then OnLayoutChanged. Not in the Community edition.

```pascal
procedure LoadLayout(const aJSON: string);
```

```cpp
void __fastcall LoadLayout(const UnicodeString aJSON);
```

### SaveLayoutToFile

Writes SaveLayout to a file, UTF-8 without BOM. Not in the Community edition.

```pascal
procedure SaveLayoutToFile(const aFileName: string);
```

```cpp
void __fastcall SaveLayoutToFile(const UnicodeString aFileName);
```

### LoadLayoutFromFile

Reads a layout file written by SaveLayoutToFile. A BOM is skipped. Not in the Community edition.

```pascal
procedure LoadLayoutFromFile(const aFileName: string);
```

```cpp
void __fastcall LoadLayoutFromFile(const UnicodeString aFileName);
```

### SaveLayoutToStream

Writes SaveLayout to a stream, UTF-8 without BOM. Not in the Community edition.

```pascal
procedure SaveLayoutToStream(aStream: TStream);
```

```cpp
void __fastcall SaveLayoutToStream(TStream * aStream);
```

### LoadLayoutFromStream

Reads a layout from a stream. A BOM is skipped. Not in the Community edition.

```pascal
procedure LoadLayoutFromStream(aStream: TStream);
```

```cpp
void __fastcall LoadLayoutFromStream(TStream * aStream);
```

### ApplyTheme

Applies again the theme of every tile to the controls it hosts, for example after controls were added or changed in code.

```pascal
procedure ApplyTheme;
```

```cpp
void __fastcall ApplyTheme();
```

### CreatePrintSource

Returns a new page source (TsgcDashboardPrintSource) with the current content of the dashboard, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it.

```pascal
function CreatePrintSource: TsgcUIPageSource;
```

```cpp
TsgcUIPageSource * __fastcall CreatePrintSource();
```

**Returns:** TsgcUIPageSource

### Print

Prints the dashboard on Windows and macOS. True shows the print dialog first, False prints on the active printer. Raises EsgcUIPrint on iOS and Android. See Printing.

```pascal
procedure Print(aShowDialog: Boolean = True);
```

```cpp
void __fastcall Print(bool aShowDialog = True);
```

### ShowPrintPreview

Shows the print preview of the dashboard: modal on Windows and macOS, not modal on iOS and Android. Returns True. On Windows and macOS, page setup changes made in it are kept in PrintSettings. See Print Preview.

```pascal
function ShowPrintPreview: Boolean;
```

```cpp
bool __fastcall ShowPrintPreview();
```

**Returns:** Boolean

### ExportToPDF

Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export.

```pascal
procedure ExportToPDF(const aFileName: string);
procedure ExportToPDF(aStream: TStream);
```

```cpp
void __fastcall ExportToPDF(const UnicodeString aFileName);
void __fastcall ExportToPDF(TStream * aStream);
```

### AsHTML

The dashboard as one self contained HTML5 page, every visible tile drawn as inline SVG. nil uses HTMLOptions. See Publish to Web.

```pascal
function AsHTML(aOptions: TsgcDashboardHTMLOptions = nil): string;
```

```cpp
UnicodeString __fastcall AsHTML(TsgcDashboardHTMLOptions * aOptions = nil);
```

**Returns:** string

### SaveToHTML

Writes the page of AsHTML to a file or a stream.

```pascal
procedure SaveToHTML(const aFileName: string; aOptions: TsgcDashboardHTMLOptions = nil);
```

```cpp
void __fastcall SaveToHTML(const UnicodeString aFileName, TsgcDashboardHTMLOptions * aOptions = nil);
```

### FillHTMLWriter

Fills a TsgcDashboardHTMLWriter with the grid, the breakpoints, the filter chips and the visible tiles in reading order.

```pascal
procedure FillHTMLWriter(aWriter: TsgcDashboardHTMLWriter);
```

```cpp
void __fastcall FillHTMLWriter(TsgcDashboardHTMLWriter * aWriter);
```

