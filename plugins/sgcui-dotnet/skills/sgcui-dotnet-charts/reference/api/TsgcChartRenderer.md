# TsgcChartRenderer

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts.Rendering
host: none (model, shared by every host)
delphi: TsgcChartRenderer (unit sgcCharts_Renderer)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Renderer

**TsgcChartRenderer** is the headless view of a TsgcChart model: a plain `TComponent` with no VCL or FMX dependency and no window of its own, so it renders a chart into a PNG file or stream, an SVG document or a raw ARGB pixel buffer from a console program, a Windows service, an ISAPI module or a Linux64 daemon. Because it has no visual surface, it is unaffected by **Chart.MaxFPS**: there is no frame loop or timer, each render call paints the chart synchronously the moment it is called.

### Threading

Every render method can be called from any thread. Each **TsgcChartRenderer** owns its own canvases, one raster and one SVG, guarded by a lock private to that renderer instance. On top of that, every render performed by any **TsgcChartRenderer** in the process goes through one further lock shared by the whole unit, because **TsgcChart.Render** keeps layout state on the chart itself while it runs. While a render is in progress the chart must not be changed structurally, meaning no series or axes added, removed or freed, and no property changed that affects layout; appending data through the series buffers (**Buffer.Append**, **OHLCBuffer.Append**, the data sources) is safe, because the series draw from a snapshot taken under the buffer's own lock.

The shared render lock is only taken by **TsgcChartRenderer**. A visual view, TsgcVCLChart or TsgcFMXChart, does not take it, so do not render the same chart with a renderer in one thread while a visual view is painting it at the same moment.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| `TsgcChart Chart { get; set; }` | `TsgcChart` | The chart model this renderer paints. Every Render* method raises **EsgcChartRendererError** when this is nil. |
| `bool CompressPNG { get; set; }` | `bool` | Whether PNG output is deflate-compressed. Default True when the library was built with `SGC_CHARTS_DEFLATE`, otherwise default False. |
| `int Height { get; set; }` | `int` | Default logical height in pixels used by the overloads that take no size. Default 500. |
| `double Scale { get; set; }` | `double` | Device pixels per logical pixel. Default 1. The output is `Round(Width * Scale)` by `Round(Height * Scale)` device pixels; **Chart.Scale** is set to this value for the render and restored to its previous value afterwards. |
| `int Width { get; set; }` | `int` | Default logical width in pixels used by the overloads that take no size. Default 800. |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `void Dispose()` | `void` | |
| `void RenderToBuffer(ref uint[] aBuffer, out int aPixelWidth, out int aPixelHeight)` | `void` | Renders into straight (not premultiplied) $AARRGGBB pixels, top-down, row stride equal to **aPixelWidth**; **aPixelWidth** and **aPixelHeight** come back as the device size. |
| `void RenderToBuffer(ref uint[] aBuffer, out int aPixelWidth, out int aPixelHeight, int aWidth, int aHeight)` | `void` | Renders into straight (not premultiplied) $AARRGGBB pixels, top-down, row stride equal to **aPixelWidth**; **aPixelWidth** and **aPixelHeight** come back as the device size. |
| `void RenderToPNGFile(string aFileName)` | `void` | Renders to a PNG file, at **Width**/**Height** or at the given logical size without changing **Width** and **Height**. |
| `void RenderToPNGFile(string aFileName, int aWidth, int aHeight)` | `void` | Renders to a PNG file, at **Width**/**Height** or at the given logical size without changing **Width** and **Height**. |
| `void RenderToPNGStream(Stream aStream)` | `void` | Renders PNG (RGBA, 8 bit) to a stream. |
| `void RenderToPNGStream(Stream aStream, int aWidth, int aHeight)` | `void` | Renders PNG (RGBA, 8 bit) to a stream. |
| `string RenderToSVG()` | `string` | Renders and returns an SVG 1.1 document (pure ASCII) as a string. |
| `string RenderToSVG(int aWidth, int aHeight)` | `string` | Renders and returns an SVG 1.1 document (pure ASCII) as a string. |
| `void RenderToSVGFile(string aFileName)` | `void` | Renders SVG to a file. |
| `void RenderToSVGFile(string aFileName, int aWidth, int aHeight)` | `void` | Renders SVG to a file. |
| `void RenderToSVGStream(Stream aStream)` | `void` | Renders SVG to a stream. |
| `void RenderToSVGStream(Stream aStream, int aWidth, int aHeight)` | `void` | Renders SVG to a stream. |

