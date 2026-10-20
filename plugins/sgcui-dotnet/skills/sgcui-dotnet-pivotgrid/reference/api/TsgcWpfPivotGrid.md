# TsgcWpfPivotGrid

namespace: esegece.sgcPivotGrid
assembly: esegece.sgcPivotGrid.Wpf
host: Wpf
delphi: TsgcVCLPivotGrid, TsgcFMXPivotGrid (unit sgcPivotGrid_VCL)

Add `using esegece.sgcPivotGrid;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfPivotGrid x:Name="WpfPivotGrid1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Dependency properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AccentColorProperty` | `uint` | `TsgcWpfPivotGrid` |
| `AlternateRowsProperty` | `bool` | `TsgcWpfPivotGrid` |
| `AutoColumnWidthsProperty` | `bool` | `TsgcWpfPivotGrid` |
| `FontSizeProperty` | `double` | `TsgcWpfPivotGrid` |
| `GridLinesProperty` | `bool` | `TsgcWpfPivotGrid` |
| `HeaderHeightProperty` | `int` | `TsgcWpfPivotGrid` |
| `IndentWidthProperty` | `int` | `TsgcWpfPivotGrid` |
| `ItemsSourceProperty` | `IEnumerable` | `TsgcWpfPivotGrid` |
| `MaxColumnWidthProperty` | `int` | `TsgcWpfPivotGrid` |
| `MinColumnWidthProperty` | `int` | `TsgcWpfPivotGrid` |
| `RowHeightProperty` | `int` | `TsgcWpfPivotGrid` |
| `RowLayoutProperty` | `TsgcPivotRowLayout` | `TsgcWpfPivotGrid` |
| `SelectedColProperty` | `int` | `TsgcWpfPivotGrid` |
| `SelectedRowProperty` | `int` | `TsgcWpfPivotGrid` |
| `ShowExpandButtonsProperty` | `bool` | `TsgcWpfPivotGrid` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcWpfPivotGrid` |
| `TotalsBoldProperty` | `bool` | `TsgcWpfPivotGrid` |

## Properties

| Property | Type |
| --- | --- |
| `uint AccentColor { get; set; }` | `uint` |
| `bool AlternateRows { get; set; }` | `bool` |
| `bool AutoColumnWidths { get; set; }` | `bool` |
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
| `TsgcWpfPivotHitEvent OnCellClick { get; set; }` | [TsgcWpfPivotHitEvent](../types/TsgcWpfPivotHitEvent.md) |
| `TsgcWpfPivotHitEvent OnCellDblClick { get; set; }` | [TsgcWpfPivotHitEvent](../types/TsgcWpfPivotHitEvent.md) |
| `TsgcWpfPivotHitEvent OnColumnResized { get; set; }` | [TsgcWpfPivotHitEvent](../types/TsgcWpfPivotHitEvent.md) |
| `TsgcWpfPivotDrillDownEvent OnDrillDown { get; set; }` | [TsgcWpfPivotDrillDownEvent](../types/TsgcWpfPivotDrillDownEvent.md) |
| `TsgcWpfPivotExpandEvent OnExpandChange { get; set; }` | [TsgcWpfPivotExpandEvent](../types/TsgcWpfPivotExpandEvent.md) |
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
| `void LoadLayoutFromFile(string aFileName)` | `void` |
| `void LoadLayoutFromString(string aJSON)` | `void` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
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

