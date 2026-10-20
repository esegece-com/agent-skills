# TsgcAvaloniaPivotGrid

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid.Avalonia
host: Avalonia
delphi: TsgcVCLPivotGrid, TsgcFMXPivotGrid (unit sgcPivotGrid_VCL)

Add `using esegece.sgcPivotGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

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
| `BorderBrushProperty` | `IBrush` | `TsgcAvaloniaPivotGrid` |
| `BorderThicknessProperty` | `Thickness` | `TsgcAvaloniaPivotGrid` |
| `FontSizeProperty` | `double` | `TsgcAvaloniaPivotGrid` |
| `GridLinesProperty` | `bool` | `TsgcAvaloniaPivotGrid` |
| `HeaderHeightProperty` | `int` | `TsgcAvaloniaPivotGrid` |
| `IndentWidthProperty` | `int` | `TsgcAvaloniaPivotGrid` |
| `ItemsSourceProperty` | `IEnumerable` | `TsgcAvaloniaPivotGrid` |
| `MaxColumnWidthProperty` | `int` | `TsgcAvaloniaPivotGrid` |
| `MinColumnWidthProperty` | `int` | `TsgcAvaloniaPivotGrid` |
| `RowHeightProperty` | `int` | `TsgcAvaloniaPivotGrid` |
| `RowLayoutProperty` | `TsgcPivotRowLayout` | `TsgcAvaloniaPivotGrid` |
| `SelectedColProperty` | `int` | `TsgcAvaloniaPivotGrid` |
| `SelectedRowProperty` | `int` | `TsgcAvaloniaPivotGrid` |
| `ShowExpandButtonsProperty` | `bool` | `TsgcAvaloniaPivotGrid` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaPivotGrid` |
| `TotalsBoldProperty` | `bool` | `TsgcAvaloniaPivotGrid` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AlternateRows { get; set; }` | `bool` |
| `bool AutoColumnWidths { get; set; }` | `bool` |
| `IBrush BorderBrush { get; set; }` | `IBrush` |
| `Thickness BorderThickness { get; set; }` | `Thickness` |
| `TsgcPivotFields Fields { get; }` | [TsgcPivotFields](../types/TsgcPivotFields.md) |
| `double FontSize { get; set; }` | `double` |
| `TsgcPivotFormatRules FormatRules { get; }` | [TsgcPivotFormatRules](../types/TsgcPivotFormatRules.md) |
| `uint FrameCount { get; }` | `uint` |
| `bool GridLines { get; set; }` | `bool` |
| `int HeaderHeight { get; set; }` | `int` |
| `int IndentWidth { get; set; }` | `int` |
| `TsgcPivotSource_Table ItemsBinding { get; }` | `TsgcPivotSource_Table` |
| `IEnumerable ItemsSource { get; set; }` | `IEnumerable` |
| `int MaxColumnWidth { get; set; }` | `int` |
| `int MaxFPS { get; set; }` | `int` |
| `int MinColumnWidth { get; set; }` | `int` |
| `TsgcAvaloniaPivotHitEvent OnCellClick { get; set; }` | [TsgcAvaloniaPivotHitEvent](../types/TsgcAvaloniaPivotHitEvent.md) |
| `TsgcAvaloniaPivotHitEvent OnCellDblClick { get; set; }` | [TsgcAvaloniaPivotHitEvent](../types/TsgcAvaloniaPivotHitEvent.md) |
| `TsgcAvaloniaPivotHitEvent OnColumnResized { get; set; }` | [TsgcAvaloniaPivotHitEvent](../types/TsgcAvaloniaPivotHitEvent.md) |
| `TsgcAvaloniaPivotDrillDownEvent OnDrillDown { get; set; }` | [TsgcAvaloniaPivotDrillDownEvent](../types/TsgcAvaloniaPivotDrillDownEvent.md) |
| `TsgcAvaloniaPivotExpandEvent OnExpandChange { get; set; }` | [TsgcAvaloniaPivotExpandEvent](../types/TsgcAvaloniaPivotExpandEvent.md) |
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
| `void BeginInit()` | `void` |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](../types/TsgcUIPageSource.md) |
| `void EndInit()` | `void` |
| `void ExportToPDF(string aFileName)` | `void` |
| `void ExportToPDF(Stream aStream)` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `TsgcPivotHitInfo HitTest(double X, double Y)` | [TsgcPivotHitInfo](../types/TsgcPivotHitInfo.md) |
| `bool HitTest(Point point)` | `bool` |
| `void LoadLayoutFromFile(string aFileName)` | `void` |
| `void LoadLayoutFromString(string aJSON)` | `void` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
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
| `void SaveToXLSX(string aFileName, string aSheetName)` | `void` |
| `void ScrollToCell(int aRowItem, int aDataCol)` | `void` |
| `bool ShowPrintPreview()` | `bool` |

