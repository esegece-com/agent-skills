# TsgcFMXPivotGrid

unit: sgcPivotGrid_FMX

Add `sgcPivotGrid_FMX` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcPivotGrid_FMX

**TsgcFMXPivotGrid** is the FireMonkey pivot grid, from Delphi XE6 on (SGC_PIVOTGRID_FMX). It has the same engine, layout, properties and events as TsgcVCLPivotGrid. The differences come from FireMonkey: it draws its own scroll bars, shown while they are dragged, scrolls with the mouse wheel and with a touch pan, and its hit test method is HitAt, because FireMonkey already publishes a HitTest property. Its event types have the TsgcFMXPivot prefix. It inherits from TsgcUIFMXControl and publishes the usual FireMonkey layout properties and events.

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `PrefilterBarHot: TsgcPivotPrefilterBarPart (read-only)` | [TsgcPivotPrefilterBarPart](../types/TsgcPivotPrefilterBarPart.md) | `__property TsgcPivotPrefilterBarPart PrefilterBarHot /* read-only */;` | Public, read only. The part of the bar under the mouse: pbpNone, pbpCheck, pbpText or pbpClear. |
| `Renderer: TsgcPivotGridRenderer (read-only)` | [TsgcPivotGridRenderer](../types/TsgcPivotGridRenderer.md) | `__property TsgcPivotGridRenderer * Renderer /* read-only */;` | Public, read only. The renderer that draws the grid. |
| `TopRow: Integer` | `Integer` | `__property int TopRow;` | Public. The first row item shown under the column headers. |
| `ScrollX: Integer` | `Integer` | `__property int ScrollX;` | Public. The horizontal scroll offset of the data columns. |
| `SelectedRow: Integer` | `Integer` | `__property int SelectedRow;` | Public. The selected row item, -1 for none. |
| `SelectedCol: Integer` | `Integer` | `__property int SelectedCol;` | Public. The selected data column, -1 when the row header has the focus or nothing is selected. |
| `Selection: TRect (read-only)` | `TRect` | `__property TRect Selection /* read-only */;` | Public, read only. The selected range: Left to Right are the data columns (-1 is the row header) and Top to Bottom the row items, inclusive. It is the selected cell without a range, and all -1 when nothing is selected. Shift+arrows and Shift+click extend it. See Export. |
| `VertBarVisible: Boolean (read-only)` | `Boolean` | `__property bool VertBarVisible /* read-only */;` | Public, read only. True when the content needs that scroll bar. |
| `HorzBarVisible: Boolean (read-only)` | `Boolean` | `__property bool HorzBarVisible /* read-only */;` | Public, read only. True when the content needs that scroll bar. |
| `Pivot: TsgcPivotEngine` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) | `__property TsgcPivotEngine * Pivot;` | The engine the grid owns: its fields, data, totals and captions, streamed with the form. The grid implements IsgcUITable by delegating to it. |
| `RowLayout: TsgcPivotRowLayout` | [TsgcPivotRowLayout](../types/TsgcPivotRowLayout.md) | `__property TsgcPivotRowLayout RowLayout;` | pvlCompact (default) draws the row levels in one indented header column, pvlTabular gives each level its own column, pvlOutline gives each level its own column with the label of an outer item on a row of its own. See Report layouts. |
| `RepeatItemLabels: Boolean` | `Boolean` | `__property bool RepeatItemLabels;` | False (default). True repeats the label of an outer item on every row of its group in the tabular and outline layouts. |
| `BlankRowAfterItem: Boolean` | `Boolean` | `__property bool BlankRowAfterItem;` | False (default). True adds an empty row after every group of an outer row level. A blank row cannot be selected and the keyboard skips it. |
| `RowHeight: Integer` | `Integer` | `__property int RowHeight;` | The height of a row in DIPs. Default 24. |
| `HeaderHeight: Integer` | `Integer` | `__property int HeaderHeight;` | The height of a column header row in DIPs. Default 26. |
| `IndentWidth: Integer` | `Integer` | `__property int IndentWidth;` | The indent of each row level in the compact layout, in DIPs. Default 16. |
| `MinColumnWidth: Integer` | `Integer` | `__property int MinColumnWidth;` | The limits of the automatic data column widths, in DIPs. Defaults 48 and 320. |
| `MaxColumnWidth: Integer` | `Integer` | `__property int MaxColumnWidth;` | The limits of the automatic data column widths, in DIPs. Defaults 48 and 320. |
| `AutoColumnWidths: Boolean` | `Boolean` | `__property bool AutoColumnWidths;` | Fits the data columns to their content. When False they are 96 DIPs wide. The row header columns always fit. Default True. |
| `GridLines: Boolean` | `Boolean` | `__property bool GridLines;` | Draws the cell lines. Default True. |
| `AlternateRows: Boolean` | `Boolean` | `__property bool AlternateRows;` | Shades every other row. Default False. |
| `TotalsBold: Boolean` | `Boolean` | `__property bool TotalsBold;` | Draws the totals in bold. Default True. |
| `ShowPrefilterBar: Boolean` | `Boolean` | `__property bool ShowPrefilterBar;` | Published. Default False. True shows the prefilter bar at the bottom of the grid while the engine has a Prefilter: a check box for PrefilterEnabled, the prefilter text (a click opens the editor) and an X that clears the prefilter. The bar takes its own height, so the rows and the scroll bars use only the area above it. See Prefilter. |
| `ShowExpandButtons: Boolean` | `Boolean` | `__property bool ShowExpandButtons;` | Shows the `+` and `-` buttons of the members that have children. Default True. |
| `Theme: TsgcUITheme` | [TsgcUITheme](../types/TsgcUITheme.md) | `__property TsgcUITheme Theme;` | utDefault (default, follows the application theme), utLight, utDark or utCustom. |
| `AccentColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor AccentColor;` | A $AARRGGBB accent colour. 0 (default) uses the accent of the theme. |
| `FontSize: Double` | `Double` | `__property double FontSize;` | The font size of the cells in points. Default 12. |
| `FormatRules: TsgcPivotFormatRules` | [TsgcPivotFormatRules](../types/TsgcPivotFormatRules.md) | `__property TsgcPivotFormatRules * FormatRules;` | The conditional format rules of the cells. |
| `PrintSettings: TsgcUIPageSettings` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) | `__property TsgcUIPageSettings * PrintSettings;` | The page settings of Print, ShowPrintPreview and ExportToPDF: the paper, the orientation, the margins, the scaling, the header, the footer and the title. Published, so it is set in the Object Inspector. See Printing. |
| `MaxFPS: Integer` | `Integer` | `__property int MaxFPS;` | The highest number of frames per second the control draws. |
| `Align` |  | `__property Align;` |  |
| `Anchors: TAnchors` | `TAnchors` | `__property TAnchors Anchors;` |  |
| `CanFocus` |  | `__property CanFocus;` |  |
| `ClipChildren: Boolean` | `Boolean` | `__property bool ClipChildren;` |  |
| `ClipParent: Boolean` | `Boolean` | `__property bool ClipParent;` |  |
| `Cursor: TCursor` | `TCursor` | `__property TCursor Cursor;` |  |
| `Enabled: Boolean` | `Boolean` | `__property bool Enabled;` |  |
| `Locked: Boolean` | `Boolean` | `__property bool Locked;` |  |
| `Height` |  | `__property Height;` |  |
| `HitTest` |  | `__property HitTest;` |  |
| `Padding` |  | `__property Padding;` |  |
| `Opacity` |  | `__property Opacity;` |  |
| `Margins` |  | `__property Margins;` |  |
| `PopupMenu` |  | `__property PopupMenu;` |  |
| `Position` |  | `__property Position;` |  |
| `Size` |  | `__property Size;` |  |
| `TabOrder: TTabOrder` | `TTabOrder` | `__property TTabOrder TabOrder;` |  |
| `TabStop: Boolean` | `Boolean` | `__property bool TabStop;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `Width` |  | `__property Width;` |  |
| `ParentShowHint: Boolean` | `Boolean` | `__property bool ParentShowHint;` |  |
| `ShowHint: Boolean` | `Boolean` | `__property bool ShowHint;` |  |
| `FrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int FrameCount /* read-only */;` |  |
| `OverlayFrameCount: Cardinal (read-only)` | `Cardinal` | `__property unsigned int OverlayFrameCount /* read-only */;` |  |
| `BiDiMode: TBiDiMode` | `TBiDiMode` | `__property TBiDiMode BiDiMode;` |  |
| `ParentBiDiMode: Boolean` | `Boolean` | `__property bool ParentBiDiMode;` |  |
| `AccessibleName: string` | `string` | `__property UnicodeString AccessibleName;` |  |
| `AccessibleDescription: string` | `string` | `__property UnicodeString AccessibleDescription;` |  |

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnCellClick: TsgcFMXPivotHitEvent` | [TsgcFMXPivotHitEvent](../types/TsgcFMXPivotHitEvent.md) | `__property TsgcFMXPivotHitEvent OnCellClick;` | A click or a double click, with the hit info of the point. |
| `OnCellDblClick: TsgcFMXPivotHitEvent` | [TsgcFMXPivotHitEvent](../types/TsgcFMXPivotHitEvent.md) | `__property TsgcFMXPivotHitEvent OnCellDblClick;` | A click or a double click, with the hit info of the point. |
| `OnDrillDown: TsgcFMXPivotDrillDownEvent` | [TsgcFMXPivotDrillDownEvent](../types/TsgcFMXPivotDrillDownEvent.md) | `__property TsgcFMXPivotDrillDownEvent OnDrillDown;` | Enter or a double click on a cell: aRowItem, aDataCol and var aHandled. Call Pivot.DrillDown or Pivot.GetSourceRows to read the source rows, or ShowDrillDownWindow to show them. When no handler is assigned and DrillDownWindow is True, the grid opens the drill-through window itself. |
| `OnExpandChange: TsgcFMXPivotExpandEvent` | [TsgcFMXPivotExpandEvent](../types/TsgcFMXPivotExpandEvent.md) | `__property TsgcFMXPivotExpandEvent OnExpandChange;` | After a member was expanded or collapsed by the user: aAxis and aItem. |
| `OnGetCellStyle: TsgcPivotCellStyleEvent` | [TsgcPivotCellStyleEvent](../types/TsgcPivotCellStyleEvent.md) | `__property TsgcPivotCellStyleEvent OnGetCellStyle;` | Before a data cell is drawn: aRowItem, aDataCol and var aBack, aFore and aBold, after the format rules. |
| `OnGetCellText: TsgcPivotCellTextEvent` | [TsgcPivotCellTextEvent](../types/TsgcPivotCellTextEvent.md) | `__property TsgcPivotCellTextEvent OnGetCellText;` | Before a data cell is drawn: aRowItem, aDataCol and var aText, the formatted value, or Pivot.EmptyText when the cell is empty. |
| `OnSelectionChange: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnSelectionChange;` | SelectedRow or SelectedCol changed. |
| `OnColumnResized: TsgcFMXPivotHitEvent` | [TsgcFMXPivotHitEvent](../types/TsgcFMXPivotHitEvent.md) | `__property TsgcFMXPivotHitEvent OnColumnResized;` | The user resized a column by dragging the edge of its header. |
| `OnClick: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnClick;` |  |
| `OnEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnEnter;` |  |
| `OnExit: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnExit;` |  |
| `OnKeyDown: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyDown;` |  |
| `OnKeyUp: TKeyEvent` | `TKeyEvent` | `__property TKeyEvent OnKeyUp;` |  |
| `OnMouseDown: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseDown;` |  |
| `OnMouseMove: TMouseMoveEvent` | `TMouseMoveEvent` | `__property TMouseMoveEvent OnMouseMove;` |  |
| `OnMouseUp: TMouseEvent` | `TMouseEvent` | `__property TMouseEvent OnMouseUp;` |  |
| `OnMouseWheel: TMouseWheelEvent` | `TMouseWheelEvent` | `__property TMouseWheelEvent OnMouseWheel;` |  |
| `OnMouseEnter: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseEnter;` |  |
| `OnMouseLeave: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnMouseLeave;` |  |
| `OnPainting` |  | `__property OnPainting;` |  |
| `OnPaint` |  | `__property OnPaint;` |  |
| `OnResize: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnResize;` |  |
| `OnResized` |  | `__property OnResized;` |  |

## Methods

Delphi

```pascal
function HitAt(X, Y: Single): TsgcPivotHitInfo;
function EditPrefilter: Boolean;
function PrefilterBarVisible: Boolean;
procedure ScrollToCell(aRowItem, aDataCol: Integer);
procedure Recalculate;
procedure SaveToPNG(const aFileName: string; aWidth: Integer = 0; aHeight: Integer = 0);
procedure SaveToPNG(aStream: TStream; aWidth: Integer = 0; aHeight: Integer = 0);
procedure SaveToSVG(const aFileName: string; aWidth: Integer = 0; aHeight: Integer = 0);
procedure SaveToSVG(aStream: TStream; aWidth: Integer = 0; aHeight: Integer = 0);
procedure BuildClipboardData(aSelection: Boolean; out aText, aCSV, aHTML: string);
procedure CopyToClipboard;
procedure CopySelectionToClipboard;
procedure SaveToCSV(const aFileName: string);
procedure SaveToCSV(aStream: TStream);
procedure SaveToJSON(const aFileName: string);
procedure SaveToJSON(aStream: TStream);
procedure SaveToHTML(const aFileName: string);
procedure SaveToHTML(aStream: TStream);
procedure SaveToXLSX(aStream: TStream; const aSheetName: string = ''; aPivotTable: Boolean = False);
procedure SaveToXLSX(const aFileName: string; const aSheetName: string = ''; aPivotTable: Boolean = False);
function CreatePrintSource: TsgcUIPageSource;
procedure Print(aShowDialog: Boolean = True);
function ShowPrintPreview: Boolean;
procedure ExportToPDF(const aFileName: string);
procedure ExportToPDF(aStream: TStream);
function SaveLayoutToString: string;
procedure LoadLayoutFromString(const aJSON: string);
procedure SaveLayoutToFile(const aFileName: string);
procedure LoadLayoutFromFile(const aFileName: string);
class function DetectPixelOrder(var aData: TBitmapData): TsgcUIFMXPixelOrder;
class procedure CopyToBitmapData(aRasterizer: TsgcUIRasterizer; var aData: TBitmapData);
procedure ContentChanged;
procedure OverlayChanged;
function ResolvedBiDiMode: TBiDiMode;
function LogicalPoint(X, Y: Single): TPointF;
function GetAccRoot: TsgcUIAccElement;
```

C++Builder

```cpp
TsgcPivotHitInfo __fastcall HitAt(float X, float Y);
bool __fastcall EditPrefilter();
bool __fastcall PrefilterBarVisible();
void __fastcall ScrollToCell(int aRowItem, int aDataCol);
void __fastcall Recalculate();
void __fastcall SaveToPNG(const UnicodeString aFileName, int aWidth = 0, int aHeight = 0);
void __fastcall SaveToPNG(TStream * aStream, int aWidth = 0, int aHeight = 0);
void __fastcall SaveToSVG(const UnicodeString aFileName, int aWidth = 0, int aHeight = 0);
void __fastcall SaveToSVG(TStream * aStream, int aWidth = 0, int aHeight = 0);
void __fastcall BuildClipboardData(bool aSelection, UnicodeString &aText, UnicodeString &aCSV, UnicodeString &aHTML);
void __fastcall CopyToClipboard();
void __fastcall CopySelectionToClipboard();
void __fastcall SaveToCSV(const UnicodeString aFileName);
void __fastcall SaveToCSV(TStream * aStream);
void __fastcall SaveToJSON(const UnicodeString aFileName);
void __fastcall SaveToJSON(TStream * aStream);
void __fastcall SaveToHTML(const UnicodeString aFileName);
void __fastcall SaveToHTML(TStream * aStream);
void __fastcall SaveToXLSX(TStream * aStream, const UnicodeString aSheetName = '', bool aPivotTable = False);
void __fastcall SaveToXLSX(const UnicodeString aFileName, const UnicodeString aSheetName = '', bool aPivotTable = False);
TsgcUIPageSource * __fastcall CreatePrintSource();
void __fastcall Print(bool aShowDialog = True);
bool __fastcall ShowPrintPreview();
void __fastcall ExportToPDF(const UnicodeString aFileName);
void __fastcall ExportToPDF(TStream * aStream);
UnicodeString __fastcall SaveLayoutToString();
void __fastcall LoadLayoutFromString(const UnicodeString aJSON);
void __fastcall SaveLayoutToFile(const UnicodeString aFileName);
void __fastcall LoadLayoutFromFile(const UnicodeString aFileName);
static TsgcUIFMXPixelOrder __fastcall DetectPixelOrder(TBitmapData &aData);
static void __fastcall CopyToBitmapData(TsgcUIRasterizer * aRasterizer, TBitmapData &aData);
void __fastcall ContentChanged();
void __fastcall OverlayChanged();
TBiDiMode __fastcall ResolvedBiDiMode();
TPointF __fastcall LogicalPoint(float X, float Y);
TsgcUIAccElement * __fastcall GetAccRoot();
```

| Methods | Description |
| --- | --- |
| `HitAt` | The part under a point in local coordinates: Part (pvhNone, pvhCorner, pvhColumnHeader, pvhRowHeader, pvhCell, pvhExpandButton, pvhColumnResize), RowItem, DataCol and Level. |
| `EditPrefilter` | Opens the dialog of the Prefilter of the engine and returns True when the user applied a change. On Android and iOS the dialog does not block: it is shown and the function returns False, and the result reaches the engine through OnPrefilterChange. See Prefilter. |
| `PrefilterBarVisible` | True when the prefilter bar is shown now: ShowPrefilterBar is True and the engine has a Prefilter, enabled or not. |
| `ScrollToCell` | Scrolls until the cell is visible. -1 leaves that axis alone. |
| `Recalculate` | Recalculates the engine now. |
| `SaveToPNG` | The whole view as an image, sizes in DIPs, 0 is the content size, up to 16384 pixels. |
| `SaveToSVG` | The whole view as an image, sizes in DIPs, 0 is the content size, up to 16384 pixels. |
| `BuildClipboardData` | Returns the text, the CSV and the HTML fragment that the copy methods put on the clipboard, for the selection (True) or the whole pivot (False), without touching the clipboard. |
| `CopyToClipboard` | Copies the whole pivot to the clipboard. Text separated by tabs only. See Export. |
| `CopySelectionToClipboard` | Copies the selected cells, or the whole pivot when nothing is selected. Ctrl+C and Ctrl+Insert call it, and Cmd+C on macOS. |
| `SaveToCSV` | The current view as a table. See Export. |
| `SaveToJSON` | The current view as a table. See Export. |
| `SaveToHTML` | The current view as a table. See Export. |
| `SaveToXLSX` | The current view as an Excel workbook, with the row layout and the column widths of the grid. With aPivotTable True it writes a live Excel PivotTable with the source rows instead. Advanced edition. See Export to XLSX. |
| `CreatePrintSource` | Returns a new page source (TsgcPivotGridPrintSource) with the current content of the pivot table, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it. |
| `Print` | Prints the pivot table on Windows and macOS. True shows the print dialog first, False prints on the active printer. Raises EsgcUIPrint on iOS and Android. See Printing. |
| `ShowPrintPreview` | Shows the print preview of the pivot table: modal on Windows and macOS, not modal on iOS and Android. Returns True. On Windows and macOS, page setup changes made in it are kept in PrintSettings. See Print Preview. |
| `ExportToPDF` | Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export. |
| `SaveLayoutToString` | The layout of Pivot as JSON, with the column widths of the grid. Advanced edition. See Layout persistence. |
| `LoadLayoutFromString` | The layout of Pivot as JSON, with the column widths of the grid. Advanced edition. See Layout persistence. |
| `SaveLayoutToFile` | The layout of Pivot as JSON, with the column widths of the grid. Advanced edition. See Layout persistence. |
| `LoadLayoutFromFile` | The layout of Pivot as JSON, with the column widths of the grid. Advanced edition. See Layout persistence. |

## Method details

### HitAt

The part under a point in local coordinates: Part (pvhNone, pvhCorner, pvhColumnHeader, pvhRowHeader, pvhCell, pvhExpandButton, pvhColumnResize), RowItem, DataCol and Level.

```pascal
function HitAt(X, Y: Single): TsgcPivotHitInfo;
```

```cpp
TsgcPivotHitInfo __fastcall HitAt(float X, float Y);
```

**Returns:** TsgcPivotHitInfo

### EditPrefilter

Opens the dialog of the Prefilter of the engine and returns True when the user applied a change. On Android and iOS the dialog does not block: it is shown and the function returns False, and the result reaches the engine through OnPrefilterChange. See Prefilter.

```pascal
function EditPrefilter: Boolean;
```

```cpp
bool __fastcall EditPrefilter();
```

**Returns:** Boolean

### PrefilterBarVisible

True when the prefilter bar is shown now: ShowPrefilterBar is True and the engine has a Prefilter, enabled or not.

```pascal
function PrefilterBarVisible: Boolean;
```

```cpp
bool __fastcall PrefilterBarVisible();
```

**Returns:** Boolean

### ScrollToCell

Scrolls until the cell is visible. -1 leaves that axis alone.

```pascal
procedure ScrollToCell(aRowItem, aDataCol: Integer);
```

```cpp
void __fastcall ScrollToCell(int aRowItem, int aDataCol);
```

### Recalculate

Recalculates the engine now.

```pascal
procedure Recalculate;
```

```cpp
void __fastcall Recalculate();
```

### SaveToPNG

The whole view as an image, sizes in DIPs, 0 is the content size, up to 16384 pixels.

```pascal
procedure SaveToPNG(const aFileName: string; aWidth: Integer = 0; aHeight: Integer = 0);
procedure SaveToPNG(aStream: TStream; aWidth: Integer = 0; aHeight: Integer = 0);
```

```cpp
void __fastcall SaveToPNG(const UnicodeString aFileName, int aWidth = 0, int aHeight = 0);
void __fastcall SaveToPNG(TStream * aStream, int aWidth = 0, int aHeight = 0);
```

### SaveToSVG

The whole view as an image, sizes in DIPs, 0 is the content size, up to 16384 pixels.

```pascal
procedure SaveToSVG(const aFileName: string; aWidth: Integer = 0; aHeight: Integer = 0);
procedure SaveToSVG(aStream: TStream; aWidth: Integer = 0; aHeight: Integer = 0);
```

```cpp
void __fastcall SaveToSVG(const UnicodeString aFileName, int aWidth = 0, int aHeight = 0);
void __fastcall SaveToSVG(TStream * aStream, int aWidth = 0, int aHeight = 0);
```

### BuildClipboardData

Returns the text, the CSV and the HTML fragment that the copy methods put on the clipboard, for the selection (True) or the whole pivot (False), without touching the clipboard.

```pascal
procedure BuildClipboardData(aSelection: Boolean; out aText, aCSV, aHTML: string);
```

```cpp
void __fastcall BuildClipboardData(bool aSelection, UnicodeString &aText, UnicodeString &aCSV, UnicodeString &aHTML);
```

### CopyToClipboard

Copies the whole pivot to the clipboard. Text separated by tabs only. See Export.

```pascal
procedure CopyToClipboard;
```

```cpp
void __fastcall CopyToClipboard();
```

### CopySelectionToClipboard

Copies the selected cells, or the whole pivot when nothing is selected. Ctrl+C and Ctrl+Insert call it, and Cmd+C on macOS.

```pascal
procedure CopySelectionToClipboard;
```

```cpp
void __fastcall CopySelectionToClipboard();
```

### SaveToCSV

The current view as a table. See Export.

```pascal
procedure SaveToCSV(const aFileName: string);
procedure SaveToCSV(aStream: TStream);
```

```cpp
void __fastcall SaveToCSV(const UnicodeString aFileName);
void __fastcall SaveToCSV(TStream * aStream);
```

### SaveToJSON

The current view as a table. See Export.

```pascal
procedure SaveToJSON(const aFileName: string);
procedure SaveToJSON(aStream: TStream);
```

```cpp
void __fastcall SaveToJSON(const UnicodeString aFileName);
void __fastcall SaveToJSON(TStream * aStream);
```

### SaveToHTML

The current view as a table. See Export.

```pascal
procedure SaveToHTML(const aFileName: string);
procedure SaveToHTML(aStream: TStream);
```

```cpp
void __fastcall SaveToHTML(const UnicodeString aFileName);
void __fastcall SaveToHTML(TStream * aStream);
```

### SaveToXLSX

The current view as an Excel workbook, with the row layout and the column widths of the grid. With aPivotTable True it writes a live Excel PivotTable with the source rows instead. Advanced edition. See Export to XLSX.

```pascal
procedure SaveToXLSX(aStream: TStream; const aSheetName: string = ''; aPivotTable: Boolean = False);
procedure SaveToXLSX(const aFileName: string; const aSheetName: string = ''; aPivotTable: Boolean = False);
```

```cpp
void __fastcall SaveToXLSX(TStream * aStream, const UnicodeString aSheetName = '', bool aPivotTable = False);
void __fastcall SaveToXLSX(const UnicodeString aFileName, const UnicodeString aSheetName = '', bool aPivotTable = False);
```

### CreatePrintSource

Returns a new page source (TsgcPivotGridPrintSource) with the current content of the pivot table, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it.

```pascal
function CreatePrintSource: TsgcUIPageSource;
```

```cpp
TsgcUIPageSource * __fastcall CreatePrintSource();
```

**Returns:** TsgcUIPageSource

### Print

Prints the pivot table on Windows and macOS. True shows the print dialog first, False prints on the active printer. Raises EsgcUIPrint on iOS and Android. See Printing.

```pascal
procedure Print(aShowDialog: Boolean = True);
```

```cpp
void __fastcall Print(bool aShowDialog = True);
```

### ShowPrintPreview

Shows the print preview of the pivot table: modal on Windows and macOS, not modal on iOS and Android. Returns True. On Windows and macOS, page setup changes made in it are kept in PrintSettings. See Print Preview.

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

### SaveLayoutToString

The layout of Pivot as JSON, with the column widths of the grid. Advanced edition. See Layout persistence.

```pascal
function SaveLayoutToString: string;
```

```cpp
UnicodeString __fastcall SaveLayoutToString();
```

### LoadLayoutFromString

The layout of Pivot as JSON, with the column widths of the grid. Advanced edition. See Layout persistence.

```pascal
procedure LoadLayoutFromString(const aJSON: string);
```

```cpp
void __fastcall LoadLayoutFromString(const UnicodeString aJSON);
```

### SaveLayoutToFile

The layout of Pivot as JSON, with the column widths of the grid. Advanced edition. See Layout persistence.

```pascal
procedure SaveLayoutToFile(const aFileName: string);
```

```cpp
void __fastcall SaveLayoutToFile(const UnicodeString aFileName);
```

### LoadLayoutFromFile

The layout of Pivot as JSON, with the column widths of the grid. Advanced edition. See Layout persistence.

```pascal
procedure LoadLayoutFromFile(const aFileName: string);
```

```cpp
void __fastcall LoadLayoutFromFile(const UnicodeString aFileName);
```

