# TsgcWinFormsChart

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts.WinForms
host: WinForms
delphi: TsgcVCLChart, TsgcFMXChart (unit sgcCharts_VCL)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcChart Chart { get; set; }` | `TsgcChart` |
| `uint FrameCount { get; }` | `uint` |
| `int MaxFPS { get; set; }` | `int` |
| `uint OverlayFrameCount { get; }` | `uint` |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) |
| `TsgcWinFormsChartSeriesCollection Series { get; }` | [TsgcWinFormsChartSeriesCollection](../types/TsgcWinFormsChartSeriesCollection.md) |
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
| `Rectangle LogicalToClient(Rectangle aRect)` | `Rectangle` |
| `void OverlayChanged()` | `void` |
| `void Print(bool aShowDialog)` | `void` |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` |
| `void SaveToPNG(string aFileName)` | `void` |
| `void SaveToSVG(string aFileName)` | `void` |
| `bool ShowDesigner(TsgcChartTableLink aLink)` | `bool` |
| `bool ShowEditor()` | `bool` |
| `bool ShowPrintPreview()` | `bool` |

