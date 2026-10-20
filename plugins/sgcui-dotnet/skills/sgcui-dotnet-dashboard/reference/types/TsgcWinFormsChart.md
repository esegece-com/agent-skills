# TsgcWinFormsChart

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts.WinForms

## Properties

| Property | Type |
| --- | --- |
| `TsgcChart Chart { get; set; }` | [TsgcChart](TsgcChart.md) |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](TsgcUIPageSettings.md) |
| `TsgcWinFormsChartSeriesCollection Series { get; }` | [TsgcWinFormsChartSeriesCollection](TsgcWinFormsChartSeriesCollection.md) |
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
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `void Print(bool aShowDialog)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SaveToPNG(string aFileName)` | `void` |
| `void SaveToSVG(string aFileName)` | `void` |
| `bool ShowDesigner(TsgcChartTableLink aLink)` | `bool` |
| `bool ShowEditor()` | `bool` |
| `bool ShowPrintPreview()` | `bool` |

