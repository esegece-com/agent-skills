# TsgcWpfChart

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts.Wpf
host: Wpf
delphi: TsgcVCLChart, TsgcFMXChart (unit sgcCharts_VCL)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_VCL

**TsgcVCLChart** is the VCL view of a TsgcChart model: a `TCustomControl` descendant, Windows only, that paints the chart assigned to its **Chart** property. The control registers a listener on the chart and repaints itself whenever the model changes; the model itself carries no drawing code, so the same chart can also be shown by a TsgcFMXChart or rendered headlessly by a TsgcChartRenderer at the same time.

### MaxFPS throttling

**MaxFPS** is not a property of this control, it belongs to the chart model (see TsgcChart). A change notification from the chart only marks the control dirty and schedules a repaint, at most **Chart.MaxFPS** times per second: when the next frame is already due the control is invalidated immediately, otherwise a one-shot timer invalidates it when the frame becomes due. Frames are paced against a running deadline (previous deadline plus 1000 divided by **MaxFPS**), not against a fixed interval from the last paint, so the Windows timer granularity does not let the effective rate drift below the cap. A notification that arrives on a feed thread never touches the control directly, it posts a private message the main thread picks up before scheduling the repaint.

### Overlay-only repaints

The control also registers a second, overlay listener on the chart. A change that only moves the crosshair, the tooltip or a rubber band selection (**TsgcChart.InvalidateOverlay**) does not run a full repaint: the axes, series, background, title and legend are not redrawn. Instead the pixels from the last full render are copied back into the internal raster and only **TsgcChart.RenderOverlay** is drawn on top, which is why **OverlayFrameCount** and **FrameCount** are tracked separately. A full render still happens whenever the control is dirty for another reason, such as resizing, a PPI change, or a change to the chart's data, axes, theme or layout.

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

| Property | Type | Description |
| --- | --- | --- |
| `ObservableCollection<TsgcChartAxis> Axes { get; }` | `ObservableCollection<TsgcChartAxis>` | |
| `TsgcChart Chart { get; set; }` | `TsgcChart` | The chart model this control paints. Assigning it registers the control as a listener; clearing it, or destroying the chart, stops the control from painting anything. |
| `uint FrameCount { get; }` | `uint` | Number of full frames rendered since the control was created. |
| `int MaxFPS { get; set; }` | `int` | |
| `uint OverlayFrameCount { get; }` | `uint` | Number of overlay-only frames rendered since the control was created. See **Overlay-only repaints** below. |
| `TsgcUIPageSettings PrintSettings { get; set; }` | [TsgcUIPageSettings](../types/TsgcUIPageSettings.md) | The page settings of Print, ShowPrintPreview and ExportToPDF: the paper, the orientation, the margins, the scaling, the header, the footer and the title. Published, so it is set in the Object Inspector. See Printing. |
| `TsgcWpfChartSeriesCollection Series { get; }` | [TsgcWpfChartSeriesCollection](../types/TsgcWpfChartSeriesCollection.md) | |
| `TsgcUITheme Theme { get; set; }` | [TsgcUITheme](../types/TsgcUITheme.md) | |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `Point ClientToLogical(Point aPoint)` | `Point` | |
| `void ContentChanged()` | `void` | |
| `TsgcUIPageSource CreatePrintSource()` | [TsgcUIPageSource](../types/TsgcUIPageSource.md) | Returns a new page source (TsgcChartPrintSource) with the current content of the chart, for sgcUIPrint, sgcUIShowPrintPreview, sgcUIExportPDF or a preview placed on a form. The caller frees it. |
| `void ExportToPDF(string aFileName)` | `void` | Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export. |
| `void ExportToPDF(Stream aStream)` | `void` | Exports the pages to a PDF file or stream, a tagged PDF/UA document by default. Needs the sgcUIPDF bridge (sgcUIPDF_Export in the uses clause) and sgcPDF, else it raises EsgcUIPDFExportUnavailable. See PDF Export. |
| `TsgcUIAccElement GetAccRoot()` | [TsgcUIAccElement](../types/TsgcUIAccElement.md) | |
| `Rect LogicalToClient(Rect aRect)` | `Rect` | |
| `void OverlayChanged()` | `void` | |
| `void Print(bool aShowDialog)` | `void` | Prints the chart. True shows the print dialog (printer, copies, page range) first, False prints every page on the default printer. See Printing. |
| `bool RenderPrint(TsgcUICanvas aCanvas, int aWidth, int aHeight, double aScale)` | `bool` | |
| `void SaveToPNG(string aFileName)` | `void` | Renders **Chart** at the control's current client size and PPI into a fresh PNG file. A no-op when **Chart** is nil. |
| `void SaveToSVG(string aFileName)` | `void` | Renders **Chart** at the control's current client size and PPI into an SVG file. A no-op when **Chart** is nil. |
| `bool ShowDesigner(TsgcChartTableLink aLink)` | `bool` | |
| `bool ShowEditor()` | `bool` | Shows the modal runtime chart editor over the chart, at the PPI of the control. Returns True when the dialog was closed with OK; Cancel changes nothing. See Runtime Editor. |
| `bool ShowPrintPreview()` | `bool` | Shows the modal print preview of the chart and returns True when the user printed or exported a PDF from it. Page setup changes made in it are kept in PrintSettings. See Print Preview. |

