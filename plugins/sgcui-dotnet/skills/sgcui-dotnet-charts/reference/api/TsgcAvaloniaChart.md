# TsgcAvaloniaChart

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts.Avalonia
host: Avalonia
delphi: TsgcVCLChart, TsgcFMXChart (unit sgcCharts_VCL)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaChart x:Name="AvaloniaChart1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `ChartProperty` | `TsgcChart` | `TsgcAvaloniaChart` |
| `ThemeProperty` | `TsgcUITheme` | `TsgcAvaloniaChart` |

## Properties

| Property | Type |
| --- | --- |
| `AvaloniaList<TsgcChartAxis> Axes { get; }` | `AvaloniaList<TsgcChartAxis>` |
| `TsgcChart Chart { get; set; }` | `TsgcChart` |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) |
| `AvaloniaList<TsgcAvaloniaChartSeries> Series { get; }` | `AvaloniaList<TsgcAvaloniaChartSeries>` |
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
| `bool HitTest(Point point)` | `bool` |
| `Rect LogicalToClient(Rect aRect)` | `Rect` |
| `void OverlayChanged()` | `void` |
| `void Print(bool aShowDialog)` | `void` |
| `void Render(DrawingContext context)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SaveToPNG(string aFileName)` | `void` |
| `void SaveToSVG(string aFileName)` | `void` |
| `Task<bool> ShowDesignerAsync(TsgcChartTableLink aLink, Window aOwner)` | `Task<bool>` |
| `Task<bool> ShowEditorAsync(Window aOwner)` | `Task<bool>` |
| `bool ShowPrintPreview()` | `bool` |

