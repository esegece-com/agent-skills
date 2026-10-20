# TsgcWpfChart

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts.Wpf
host: Wpf
delphi: TsgcVCLChart, TsgcFMXChart (unit sgcCharts_VCL)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.xaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcWpfChart x:Name="WpfChart1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Dependency properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `ChartProperty` | `TsgcChart` | `TsgcWpfChart` |
| `SeriesProperty` | `TsgcWpfChartSeriesCollection` | `TsgcWpfChart` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcWpfChart` |

## Properties

| Property | Type |
| --- | --- |
| `ObservableCollection<TsgcChartAxis> Axes { get; }` | `ObservableCollection<TsgcChartAxis>` |
| `TsgcChart Chart { get; set; }` | `TsgcChart` |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) |
| `TsgcWpfChartSeriesCollection Series { get; }` | [TsgcWpfChartSeriesCollection](../types/TsgcWpfChartSeriesCollection.md) |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](../types/TsgcUIPageSource.md) |
| `void ExportToPDF(string aFileName)` | `void` |
| `void ExportToPDF(Stream aStream)` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Print(bool aShowDialog)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SaveToPNG(string aFileName)` | `void` |
| `void SaveToSVG(string aFileName)` | `void` |
| `bool ShowDesigner(TsgcChartTableLink aLink)` | `bool` |
| `bool ShowEditor()` | `bool` |
| `bool ShowPrintPreview()` | `bool` |

