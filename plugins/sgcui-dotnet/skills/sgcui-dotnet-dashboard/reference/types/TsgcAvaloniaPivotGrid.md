# TsgcAvaloniaPivotGrid

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid.Avalonia

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AlternateRows { get; set; }` | `bool` |
| `bool AutoColumnWidths { get; set; }` | `bool` |
| `bool BlankRowAfterItem { get; set; }` | `bool` |
| `IBrush BorderBrush { get; set; }` | `IBrush` |
| `Thickness BorderThickness { get; set; }` | `Thickness` |
| `TsgcPivotFields Fields { get; }` | [TsgcPivotFields](TsgcPivotFields.md) |
| `double FontSize { get; set; }` | `double` |
| `TsgcPivotFormatRules FormatRules { get; }` | [TsgcPivotFormatRules](TsgcPivotFormatRules.md) |
| `uint FrameCount { get; }` | `uint` |
| `bool GridLines { get; set; }` | `bool` |
| `int HeaderHeight { get; set; }` | `int` |
| `int IndentWidth { get; set; }` | `int` |
| `TsgcPivotSource_Table ItemsBinding { get; }` | [TsgcPivotSource_Table](TsgcPivotSource_Table.md) |
| `IEnumerable ItemsSource { get; set; }` | `IEnumerable` |
| `int MaxColumnWidth { get; set; }` | `int` |
| `int MaxFPS { get; set; }` | `int` |
| `int MinColumnWidth { get; set; }` | `int` |
| `TsgcAvaloniaPivotHitEvent OnCellClick { get; set; }` | [TsgcAvaloniaPivotHitEvent](TsgcAvaloniaPivotHitEvent.md) |
| `TsgcAvaloniaPivotHitEvent OnCellDblClick { get; set; }` | [TsgcAvaloniaPivotHitEvent](TsgcAvaloniaPivotHitEvent.md) |
| `TsgcAvaloniaPivotHitEvent OnColumnResized { get; set; }` | [TsgcAvaloniaPivotHitEvent](TsgcAvaloniaPivotHitEvent.md) |
| `TsgcAvaloniaPivotDrillDownEvent OnDrillDown { get; set; }` | [TsgcAvaloniaPivotDrillDownEvent](TsgcAvaloniaPivotDrillDownEvent.md) |
| `TsgcAvaloniaPivotExpandEvent OnExpandChange { get; set; }` | [TsgcAvaloniaPivotExpandEvent](TsgcAvaloniaPivotExpandEvent.md) |
| `TsgcPivotCellStyleEvent OnGetCellStyle { get; set; }` | [TsgcPivotCellStyleEvent](TsgcPivotCellStyleEvent.md) |
| `TsgcPivotCellTextEvent OnGetCellText { get; set; }` | [TsgcPivotCellTextEvent](TsgcPivotCellTextEvent.md) |
| `TsgcUINotifyEvent OnSelectionChange { get; set; }` | [TsgcUINotifyEvent](TsgcUINotifyEvent.md) |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcPivotEngine Pivot { get; set; }` | [TsgcPivotEngine](TsgcPivotEngine.md) |
| `TsgcPivotPrefilterBarPart PrefilterBarHot { get; }` | [TsgcPivotPrefilterBarPart](TsgcPivotPrefilterBarPart.md) |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](TsgcUIPageSettings.md) |
| `TsgcPivotGridRenderer Renderer { get; }` | [TsgcPivotGridRenderer](TsgcPivotGridRenderer.md) |
| `bool RepeatItemLabels { get; set; }` | `bool` |
| `int RowHeight { get; set; }` | `int` |
| `TsgcPivotRowLayout RowLayout { get; set; }` | [TsgcPivotRowLayout](TsgcPivotRowLayout.md) |
| `int ScrollX { get; set; }` | `int` |
| `int SelectedCol { get; set; }` | `int` |
| `int SelectedRow { get; set; }` | `int` |
| `PixelRect Selection { get; }` | `PixelRect` |
| `bool ShowExpandButtons { get; set; }` | `bool` |
| `bool ShowPrefilterBar { get; set; }` | `bool` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |
| `int TopRow { get; set; }` | `int` |
| `bool TotalsBold { get; set; }` | `bool` |

## Methods

| Method | Returns |
| --- | --- |
| `void BeginInit()` | `void` |
| `void BuildClipboardData(bool aSelection, out string aText, out string aCSV, out string aHTML)` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `void CopySelectionToClipboard()` | `void` |
| `void CopyToClipboard()` | `void` |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](TsgcUIPageSource.md) |
| `bool EditPrefilter()` | `bool` |
| `void EndInit()` | `void` |
| `void ExportToPDF(string aFileName)` | `void` |
| `void ExportToPDF(Stream aStream)` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](TsgcUIAccElement.md) |
| `TsgcPivotHitInfo HitTest(double X, double Y)` | [TsgcPivotHitInfo](TsgcPivotHitInfo.md) |
| `bool HitTest(Point point)` | `bool` |
| `void LoadLayoutFromFile(string aFileName)` | `void` |
| `void LoadLayoutFromString(string aJSON)` | `void` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `bool PrefilterBarVisible()` | `bool` |
| `void Print(bool aShowDialog)` | `void` |
| `void Recalculate()` | `void` |
| `void Render(DrawingContext context)` | `void` |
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
| `void SaveToXLSX(Stream aStream, string aSheetName, bool aPivotTable)` | `void` |
| `void SaveToXLSX(string aFileName, string aSheetName)` | `void` |
| `void SaveToXLSX(string aFileName, string aSheetName, bool aPivotTable)` | `void` |
| `void ScrollToCell(int aRowItem, int aDataCol)` | `void` |
| `bool ShowPrintPreview()` | `bool` |

