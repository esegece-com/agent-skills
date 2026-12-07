# TsgcVCLDashboard

unit: sgcDashboard_VCL

Add `sgcDashboard_VCL` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcDashboard_VCL

**TsgcVCLDashboard** is the VCL dashboard, Windows only. It arranges its TsgcVCLDashboardTile children on a grid of **Columns** columns and rows of **RowHeight** pixels, with **Gap** between tiles and **Padding** around them, and scrolls vertically when the tiles are taller than the control. Tiles are added at design time with the **Add Tile** verb of the component editor. See Layout for how cells are placed.

Besides plain tiles the dashboard hosts built-in tiles bound to a data source. SaveLayout and LoadLayout read and write the layout version 2 described in Persistence, which creates and frees runtime tiles. Print, the preview and ExportToPDF arrange the tiles for the breakpoint class of the page width.

### Example

```pascal
constructor TfrmMain.Create(aOwner: TComponent);
var
  oTile: TsgcVCLDashboardTile;
  oCard: TsgcVCLKPICard;
  oMemo: TMemo;
begin
  inherited CreateNew(aOwner);
  Caption := 'sgcDashboard VCL Quick Start';
  Width := 900;
  Height := 560;

  // the dashboard: a 12 column grid that fills the form
  FDashboard := TsgcVCLDashboard.Create(Self);
  FDashboard.Parent := Self;
  FDashboard.Align := alClient;
  FDashboard.Columns := 12;
  FDashboard.RowHeight := 110;

  // a KPI tile at column 0, row 0, 3 columns wide and 2 rows high
  oTile := TsgcVCLDashboardTile.Create(Self);
  oTile.Name := 'tileRevenue';
  oTile.Parent := FDashboard;
  oTile.Col := 0;
  oTile.Row := 0;
  oTile.ColSpan := 3;
  oTile.RowSpan := 2;
  oTile.ShowHeader := False;

  oCard := TsgcVCLKPICard.Create(Self);
  oCard.Parent := oTile;
  oCard.Align := alClient;
  oCard.Title := 'Revenue';
  oCard.Value := '12,480 USD';
  oCard.Icon := '$';
  oCard.Trend := ktUp;
  oCard.TrendValue := '+4.2 %';
  oCard.FooterText := 'vs last week';
  oCard.AddValue(11200);
  oCard.AddValue(11900);
  oCard.AddValue(12480);

  // a log tile, Col and Row stay -1: auto-flow puts it in the first free slot
  oTile := TsgcVCLDashboardTile.Create(Self);
  oTile.Name := 'tileEvents';
  oTile.Parent := FDashboard;
  oTile.Title := 'Events';
  oTile.ColSpan := 6;
  oTile.RowSpan := 3;

  oMemo := TMemo.Create(Self);
  oMemo.Parent := oTile;
  oMemo.Align := alClient;
  oMemo.Lines.Add('Service started');

  // one property themes the dashboard, the tiles and the hosted controls
  FDashboard.Theme := utDark;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `SelectedTile: TsgcVCLDashboardTile` | [TsgcVCLDashboardTile](../types/TsgcVCLDashboardTile.md) | `__property TsgcVCLDashboardTile * SelectedTile;` | The tile selected in EditMode, nil when none. Registered edition. |
| `FilterBar: TsgcVCLDashboardFilterBar (read-only)` | [TsgcVCLDashboardFilterBar](../types/TsgcVCLDashboardFilterBar.md) | `__property TsgcVCLDashboardFilterBar * FilterBar /* read-only */;` | Read only. The filter bar, nil until a filter was shown once. Registered edition. |
| `ActiveBreakpoint: TsgcDashboardBreakpoint (read-only)` | [TsgcDashboardBreakpoint](../types/TsgcDashboardBreakpoint.md) | `__property TsgcDashboardBreakpoint ActiveBreakpoint /* read-only */;` | Read only. dbpCompact, dbpMedium or dbpWide; dbpWide while Breakpoints is disabled. |
| `Layout: TsgcDashboardLayout (read-only)` | [TsgcDashboardLayout](../types/TsgcDashboardLayout.md) | `__property TsgcDashboardLayout * Layout /* read-only */;` | The grid layout engine of the dashboard. See Layout. |
| `HTMLOptions: TsgcDashboardHTMLOptions` | [TsgcDashboardHTMLOptions](../types/TsgcDashboardHTMLOptions.md) | `__property TsgcDashboardHTMLOptions * HTMLOptions;` | The options of AsHTML, SaveToHTML and SaveToHTMLStream: the title, the theme, the breakpoints, the refresh and the fonts of the page. Published. See Publish to Web. |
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
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AllowDrag: Boolean` | `Boolean` | `__property bool AllowDrag;` | Runtime move of a tile by its header. Default False. Not in the Community edition. |
| `AllowResize: Boolean` | `Boolean` | `__property bool AllowResize;` | Runtime resize of a tile by the grip in its bottom right corner. Default False. Not in the Community edition. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `Constraints: TSizeConstraints` | `TSizeConstraints` | `__property TSizeConstraints * Constraints;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnBreakpointChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnBreakpointChanged;` | ActiveBreakpoint changed, after the tiles were arranged for it. |
| `OnTileAdded: TsgcVCLDashboardTileEvent` | [TsgcVCLDashboardTileEvent](../types/TsgcVCLDashboardTileEvent.md) | `__property TsgcVCLDashboardTileEvent OnTileAdded;` | procedure(Sender: TObject; aTile: TsgcVCLDashboardTile). AddTile or LoadLayout created a tile. Registered edition. |
| `OnFilterChanged: TsgcVCLDashboardFilterEvent` | [TsgcVCLDashboardFilterEvent](../types/TsgcVCLDashboardFilterEvent.md) | `__property TsgcVCLDashboardFilterEvent OnFilterChanged;` | procedure(Sender: TObject; aSource: TsgcDashboardDataSource). A cross-filter condition of a data source changed. Registered edition. |
| `OnSelectionChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChanged;` | SelectedTile changed. Registered edition. |
| `OnTileRemoving: TsgcVCLDashboardTileRemovingEvent` | [TsgcVCLDashboardTileRemovingEvent](../types/TsgcVCLDashboardTileRemovingEvent.md) | `__property TsgcVCLDashboardTileRemovingEvent OnTileRemoving;` | procedure(Sender: TObject; aTile: TsgcVCLDashboardTile; var aAccept: Boolean). RemoveTile is about to remove a tile; set aAccept to False to keep it. Registered edition. |
| `OnLayoutChanged: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnLayoutChanged;` | A runtime drag or resize changed the cell of a tile, or LoadLayout was applied. Not in the Community edition. |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |  |
| `OnDblClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDblClick;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |

## Methods

Delphi

```pascal
procedure Arrange;
function AddTile(const aKind: string): TsgcVCLDashboardTile;
function RemoveTile(aTile: TsgcVCLDashboardTile): Boolean;
procedure ClearFilters;
procedure Undo;
procedure Redo;
function CanUndo: Boolean;
function CanRedo: Boolean;
procedure NotifyDesignChange;
function GetAccRoot: TsgcUIAccElement;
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
```

C++Builder

```cpp
void __fastcall Arrange();
TsgcVCLDashboardTile * __fastcall AddTile(const UnicodeString aKind);
bool __fastcall RemoveTile(TsgcVCLDashboardTile * aTile);
void __fastcall ClearFilters();
void __fastcall Undo();
void __fastcall Redo();
bool __fastcall CanUndo();
bool __fastcall CanRedo();
void __fastcall NotifyDesignChange();
TsgcUIAccElement * __fastcall GetAccRoot();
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
```

| Methods | Description |
| --- | --- |
| `Arrange` | Places the tiles on the grid now. The dashboard arranges itself when a tile or a grid property changes, so a call is rarely needed. |
| `AddTile` | Adds a tile of a registered kind ('chart', 'gauge', 'grid', 'pivot', 'map'; '' or 'tile' for a plain tile) in the first free slot, owned by the Owner of the dashboard. nil when the kind is not registered. Registered edition. |
| `RemoveTile` | Removes a tile after OnTileRemoving: a tile created at runtime is freed, a tile of the form is hidden. False when the tile was not removed. Registered edition. |
| `ClearFilters` | Removes every cross-filter condition of the data sources of the tiles. Registered edition. |
| `Undo` | Restores the layout before the last edit, or applies it again. Registered edition. |
| `Redo` | Restores the layout before the last edit, or applies it again. Registered edition. |
| `CanUndo` | An undo or a redo step is available. Registered edition. |
| `CanRedo` | An undo or a redo step is available. Registered edition. |
| `NotifyDesignChange` | Call it before a designer changes a tile setting: the current layout becomes an undo step. Registered edition. |
| `SaveLayout` | The grid metrics and the cell and visibility of every named tile as JSON. Not in the Community edition. |
| `LoadLayout` | Applies a SaveLayout text. Tiles are matched by Name, unknown names are ignored and tiles missing from the text keep their cells. One arrange, then OnLayoutChanged. Not in the Community edition. |
| `SaveLayoutToFile` | Writes SaveLayout to a file, UTF-8 without BOM. Not in the Community edition. |
| `LoadLayoutFromFile` | Reads a layout file written by SaveLayoutToFile. A BOM is skipped. Not in the Community edition. |
| `SaveLayoutToStream` | Writes SaveLayout to a stream, UTF-8 without BOM. Not in the Community edition. |
| `LoadLayoutFromStream` | Reads a layout from a stream. A BOM is skipped. Not in the Community edition. |
| `ApplyTheme` | Applies again the theme of every tile to the controls it hosts, for example after controls were added or changed in code. |
| `CreatePrintSource` | Returns a new page source (TsgcDashboardPrintSource) with the current content of the dashboard, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it. |
| `Print` | Prints the dashboard. True shows the print dialog (printer, copies, page range) first, False prints every page on the default printer. See Printing. |
| `ShowPrintPreview` | Shows the modal print preview of the dashboard and returns True when the user printed or exported a PDF from it. Page setup changes made in it are kept in PrintSettings. See Print Preview. |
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
function AddTile(const aKind: string): TsgcVCLDashboardTile;
```

```cpp
TsgcVCLDashboardTile * __fastcall AddTile(const UnicodeString aKind);
```

**Returns:** TsgcVCLDashboardTile

### RemoveTile

Removes a tile after OnTileRemoving: a tile created at runtime is freed, a tile of the form is hidden. False when the tile was not removed. Registered edition.

```pascal
function RemoveTile(aTile: TsgcVCLDashboardTile): Boolean;
```

```cpp
bool __fastcall RemoveTile(TsgcVCLDashboardTile * aTile);
```

**Returns:** Boolean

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

### CanUndo

An undo or a redo step is available. Registered edition.

```pascal
function CanUndo: Boolean;
```

```cpp
bool __fastcall CanUndo();
```

**Returns:** Boolean

### CanRedo

An undo or a redo step is available. Registered edition.

```pascal
function CanRedo: Boolean;
```

```cpp
bool __fastcall CanRedo();
```

**Returns:** Boolean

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

Prints the dashboard. True shows the print dialog (printer, copies, page range) first, False prints every page on the default printer. See Printing.

```pascal
procedure Print(aShowDialog: Boolean = True);
```

```cpp
void __fastcall Print(bool aShowDialog = True);
```

### ShowPrintPreview

Shows the modal print preview of the dashboard and returns True when the user printed or exported a PDF from it. Page setup changes made in it are kept in PrintSettings. See Print Preview.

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

