# TsgcAvaloniaSparkline

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts.Avalonia
host: Avalonia
delphi: TsgcVCLSparkline, TsgcFMXSparkline (unit sgcCharts_Sparkline_VCL)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Sparkline_VCL

**TsgcVCLSparkline** is a standalone sparkline control for the VCL, on Windows, Win32 and Win64, every Delphi version from Delphi 7 and C++Builder. Drop it from the **SGC Charts** palette page next to a label, in a panel or on a dashboard tile: it needs no TsgcChart, no series and no axes. Its default size is 120 x 32 pixels.

The control owns a TsgcChartSparkline, published as **Sparkline**, that holds the values and every option: the kind (line, area, column, win / loss), the markers, the band, the reference line, the colours, the range and the tooltip format. It paints it on a persistent raster at the PPI of the monitor, with a frame cap, and follows the application theme while **Theme** is utDefault. The FireMonkey counterpart is TsgcFMXSparkline.

### Mouse and tooltip

Moving the mouse over the control sets **Sparkline.HoverIndex** to the point under it, and leaving the control sets it back to -1. While **Sparkline.ShowTooltips** is True (the default), the control draws a dot on that point and a small tooltip with its value, formatted with **Sparkline.ValueFormat**. Both are drawn in the overlay, so a mouse move does not render the values again. Use **IndexAt** in OnClick or OnMouseDown to know which point was clicked. The control takes no keyboard input and has no keyboard shortcuts.

## XAML

Declare the namespace on the root element of the `.axaml` file, then the control:

```xml
xmlns:sgc="https://www.esegece.com/sgcui"

<sgc:TsgcAvaloniaSparkline x:Name="AvaloniaSparkline1" />
```

Properties listed below can be set as XAML attributes when their type has a
text form (numbers, strings, booleans, enums); the others are set in code.

## Bindable properties

Avalonia properties, the targets of bindings, styles and animations:

| Field | Property type | Owner |
| --- | --- | --- |
| `AutoMaxProperty` | `bool` | `TsgcAvaloniaSparkline` |
| `AutoMinProperty` | `bool` | `TsgcAvaloniaSparkline` |
| `BackgroundColorProperty` | `uint` | `TsgcAvaloniaSparkline` |
| `BandColorProperty` | `uint` | `TsgcAvaloniaSparkline` |
| `BandHighProperty` | `double` | `TsgcAvaloniaSparkline` |
| `BandLowProperty` | `double` | `TsgcAvaloniaSparkline` |
| `HighColorProperty` | `uint` | `TsgcAvaloniaSparkline` |
| `KindProperty` | `TsgcChartSparklineKind` | `TsgcAvaloniaSparkline` |
| `LineColorProperty` | `uint` | `TsgcAvaloniaSparkline` |
| `LineWidthProperty` | `double` | `TsgcAvaloniaSparkline` |
| `LowColorProperty` | `uint` | `TsgcAvaloniaSparkline` |
| `MarkerColorProperty` | `uint` | `TsgcAvaloniaSparkline` |
| `MarkersProperty` | `TsgcChartSparklineMarkers` | `TsgcAvaloniaSparkline` |
| `MaxValueProperty` | `double` | `TsgcAvaloniaSparkline` |
| `MinValueProperty` | `double` | `TsgcAvaloniaSparkline` |
| `NegativeColorProperty` | `uint` | `TsgcAvaloniaSparkline` |
| `ReferenceLineColorProperty` | `uint` | `TsgcAvaloniaSparkline` |
| `ReferenceValueProperty` | `double` | `TsgcAvaloniaSparkline` |
| `ShowBandProperty` | `bool` | `TsgcAvaloniaSparkline` |
| `ShowReferenceLineProperty` | `bool` | `TsgcAvaloniaSparkline` |
| `ShowTooltipsProperty` | `bool` | `TsgcAvaloniaSparkline` |
| `ValueFormatProperty` | `string` | `TsgcAvaloniaSparkline` |
| `ValuesProperty` | `IEnumerable<double>` | `TsgcAvaloniaSparkline` |

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `bool AutoMax { get; set; }` | `bool` | |
| `bool AutoMin { get; set; }` | `bool` | |
| `uint BackgroundColor { get; set; }` | `uint` | |
| `uint BandColor { get; set; }` | `uint` | |
| `double BandHigh { get; set; }` | `double` | |
| `double BandLow { get; set; }` | `double` | |
| `uint FrameCount { get; }` | `uint` | |
| `uint HighColor { get; set; }` | `uint` | |
| `TsgcChartSparklineKind Kind { get; set; }` | [TsgcChartSparklineKind](../types/TsgcChartSparklineKind.md) | |
| `uint LineColor { get; set; }` | `uint` | |
| `double LineWidth { get; set; }` | `double` | |
| `uint LowColor { get; set; }` | `uint` | |
| `uint MarkerColor { get; set; }` | `uint` | |
| `TsgcChartSparklineMarkers Markers { get; set; }` | [TsgcChartSparklineMarkers](../types/TsgcChartSparklineMarkers.md) | |
| `int MaxFPS { get; set; }` | `int` | |
| `double MaxValue { get; set; }` | `double` | |
| `double MinValue { get; set; }` | `double` | |
| `uint NegativeColor { get; set; }` | `uint` | |
| `TsgcChartNotifyEvent OnChange { get; set; }` | [TsgcChartNotifyEvent](../types/TsgcChartNotifyEvent.md) | Fires after every change of the values or the options. |
| `uint OverlayFrameCount { get; }` | `uint` | |
| `uint ReferenceLineColor { get; set; }` | `uint` | |
| `double ReferenceValue { get; set; }` | `double` | |
| `bool ShowBand { get; set; }` | `bool` | |
| `bool ShowReferenceLine { get; set; }` | `bool` | |
| `bool ShowTooltips { get; set; }` | `bool` | |
| `TsgcChartSparkline Sparkline { get; set; }` | [TsgcChartSparkline](../types/TsgcChartSparkline.md) | The values and the options. Setting it assigns (copies) another sparkline. See TsgcChartSparkline for its members. |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | Shortcut to **Sparkline.Theme**. Default utDefault, which follows the application theme. |
| `string ValueFormat { get; set; }` | `string` | |
| `IEnumerable<double> Values { get; set; }` | `IEnumerable<double>` | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void AddValue(double aValue)` | `void` | Shortcut to **Sparkline.AddValue**: appends one value. |
| `void Clear()` | `void` | Shortcut to **Sparkline.Clear**: removes all the values. |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `void ContentChanged()` | `void` | |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `bool HitTest(Point point)` | `bool` | |
| `int IndexAt(double X, double Y)` | `int` | Index of the point under the client point (X, Y), -1 for none. It is the **HitTest** of the sparkline at that point. |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `void OverlayChanged()` | `void` | |
| `void Render(DrawingContext context)` | `void` | |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |
| `void SetValues(double[] aValues)` | `void` | Shortcut to **Sparkline.SetValues**: replaces all the values. |

