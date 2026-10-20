# TsgcAvaloniaChart

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts.Avalonia

## Properties

| Property | Type |
| --- | --- |
| `AvaloniaList<TsgcChartAxis> Axes { get; }` | `AvaloniaList<TsgcChartAxis>` |
| `TsgcChart Chart { get; set; }` | [TsgcChart](TsgcChart.md) |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](TsgcUIPageSettings.md) |
| `AvaloniaList<TsgcAvaloniaChartSeries> Series { get; }` | `AvaloniaList<TsgcAvaloniaChartSeries>` |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](TsgcUITheme.md) |

## Methods

| Method | Returns |
| --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` |
| `void ContentChanged()` | `void` |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](TsgcUIPageSource.md) |
| `void ExportToPDF(string aFileName)` | `void` |
| `void ExportToPDF(Stream aStream)` | `void` |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](TsgcUIAccElement.md) |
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

