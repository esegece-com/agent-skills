# TsgcWinFormsPivotGrid

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid.WinForms
host: WinForms
delphi: TsgcVCLPivotGrid, TsgcFMXPivotGrid (unit sgcPivotGrid_VCL)

Add `using esegece.sgcPivotGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AlternateRows { get; set; }` | `bool` |
| `bool AutoColumnWidths { get; set; }` | `bool` |
| `BorderStyle BorderStyle { get; set; }` | `BorderStyle` |
| `string DataMember { get; set; }` | `string` |
| `object DataSource { get; set; }` | `object` |
| `TsgcPivotFields Fields { get; }` | [TsgcPivotFields](../types/TsgcPivotFields.md) |
| `double FontSize { get; set; }` | `double` |
| `TsgcPivotFormatRules FormatRules { get; }` | [TsgcPivotFormatRules](../types/TsgcPivotFormatRules.md) |
| `uint FrameCount { get; }` | `uint` |
| `bool GridLines { get; set; }` | `bool` |
| `int HeaderHeight { get; set; }` | `int` |
| `int IndentWidth { get; set; }` | `int` |
| `TsgcPivotSource_Table ItemsBinding { get; }` | `TsgcPivotSource_Table` |
| `int MaxColumnWidth { get; set; }` | `int` |
| `int MaxFPS { get; set; }` | `int` |
| `int MinColumnWidth { get; set; }` | `int` |
| `TsgcWinFormsPivotHitEvent OnCellClick { get; set; }` | [TsgcWinFormsPivotHitEvent](../types/TsgcWinFormsPivotHitEvent.md) |
| `TsgcWinFormsPivotHitEvent OnCellDblClick { get; set; }` | [TsgcWinFormsPivotHitEvent](../types/TsgcWinFormsPivotHitEvent.md) |
| `TsgcWinFormsPivotHitEvent OnColumnResized { get; set; }` | [TsgcWinFormsPivotHitEvent](../types/TsgcWinFormsPivotHitEvent.md) |
| `TsgcWinFormsPivotDrillDownEvent OnDrillDown { get; set; }` | [TsgcWinFormsPivotDrillDownEvent](../types/TsgcWinFormsPivotDrillDownEvent.md) |
| `TsgcWinFormsPivotExpandEvent OnExpandChange { get; set; }` | [TsgcWinFormsPivotExpandEvent](../types/TsgcWinFormsPivotExpandEvent.md) |
| `TsgcPivotCellStyleEvent OnGetCellStyle { get; set; }` | [TsgcPivotCellStyleEvent](../types/TsgcPivotCellStyleEvent.md) |
| `TsgcPivotCellTextEvent OnGetCellText { get; set; }` | [TsgcPivotCellTextEvent](../types/TsgcPivotCellTextEvent.md) |
| `TsgcUINotifyEvent OnSelectionChange { get; set; }` | [TsgcUINotifyEvent](../types/TsgcUINotifyEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcPivotEngine Pivot { get; set; }` | [TsgcPivotEngine](../types/TsgcPivotEngine.md) |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) |
| `TsgcPivotGridRenderer Renderer { get; }` | [TsgcPivotGridRenderer](../types/TsgcPivotGridRenderer.md) |
| `int RowHeight { get; set; }` | `int` |
| `TsgcPivotRowLayout RowLayout { get; set; }` | [TsgcPivotRowLayout](../types/TsgcPivotRowLayout.md) |
| `int ScrollX { get; set; }` | `int` |
| `int SelectedCol { get; set; }` | `int` |
| `int SelectedRow { get; set; }` | `int` |
| `bool ShowExpandButtons { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |
| `int TopRow { get; set; }` | `int` |
| `bool TotalsBold { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](../types/TsgcUIPageSource.md) |
| `void ExportToPDF(string aFileName)` | `void` |
| `void ExportToPDF(Stream aStream)` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `TsgcPivotHitInfo HitTest(int X, int Y)` | [TsgcPivotHitInfo](../types/TsgcPivotHitInfo.md) |
| `void LoadLayoutFromFile(string aFileName)` | `void` |
| `void LoadLayoutFromString(string aJSON)` | `void` |
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `void Print(bool aShowDialog)` | `void` |
| `void Recalculate()` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SaveLayoutToFile(string aFileName)` | `void` |
| `string SaveLayoutToString()` | `string` |
| `void SaveToCSV(string aFileName)` | `void` |
| `void SaveToCSV(Stream aStream)` | `void` |
| `void SaveToHTML(string aFileName)` | `void` |
| `void SaveToHTML(Stream aStream)` | `void` |
| `void SaveToJSON(string aFileName)` | `void` |
| `void SaveToJSON(Stream aStream)` | `void` |
| `void SaveToPNG(string aFileName, int aWidth, int aHeight)` | `void` |
| `void SaveToPNG(Stream aStream, int aWidth, int aHeight)` | `void` |
| `void SaveToSVG(string aFileName, int aWidth, int aHeight)` | `void` |
| `void SaveToSVG(Stream aStream, int aWidth, int aHeight)` | `void` |
| `void SaveToXLSX(Stream aStream, string aSheetName)` | `void` |
| `void SaveToXLSX(string aFileName, string aSheetName)` | `void` |
| `void ScrollToCell(int aRowItem, int aDataCol)` | `void` |
| `bool ShowPrintPreview()` | `bool` |

