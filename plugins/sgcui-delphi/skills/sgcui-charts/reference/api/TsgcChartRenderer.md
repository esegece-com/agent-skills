# TsgcChartRenderer

unit: sgcCharts_Renderer

Add `sgcCharts_Renderer` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Renderer

**TsgcChartRenderer** is the headless view of a TsgcChart model: a plain `TComponent` with no VCL or FMX dependency and no window of its own, so it renders a chart into a PNG file or stream, an SVG document or a raw ARGB pixel buffer from a console program, a Windows service, an ISAPI module or a Linux64 daemon. Because it has no visual surface, it is unaffected by **Chart.MaxFPS**: there is no frame loop or timer, each render call paints the chart synchronously the moment it is called.

### Threading

Every render method can be called from any thread. Each **TsgcChartRenderer** owns its own canvases, one raster and one SVG, guarded by a lock private to that renderer instance. On top of that, every render performed by any **TsgcChartRenderer** in the process goes through one further lock shared by the whole unit, because **TsgcChart.Render** keeps layout state on the chart itself while it runs. While a render is in progress the chart must not be changed structurally, meaning no series or axes added, removed or freed, and no property changed that affects layout; appending data through the series buffers (**Buffer.Append**, **OHLCBuffer.Append**, the data sources) is safe, because the series draw from a snapshot taken under the buffer's own lock.

The shared render lock is only taken by **TsgcChartRenderer**. A visual view, TsgcVCLChart or TsgcFMXChart, does not take it, so do not render the same chart with a renderer in one thread while a visual view is painting it at the same moment.

### Example: Headless render to PNG and SVG

```pascal
uses
  SysUtils, Math,
  sgcCharts_Chart, sgcCharts_Series, sgcCharts_Axis, sgcCharts_Types,
  sgcCharts_Renderer;

var
  vChart: TsgcChart;
  vSeries: TsgcChartSeries_Line;
  vRenderer: TsgcChartRenderer;
  i: Integer;
begin
  vChart := TsgcChart.Create(nil);
  try
    vChart.Title.Text := 'Headless Render';
    vChart.Axes.Add.Name := 'bottom';
    vChart.Axes[0].Position := capBottom;
    vChart.Axes.Add.Name := 'left';
    vChart.Axes[1].Position := capLeft;

    vSeries := TsgcChartSeries_Line.Create(nil);
    try
      vSeries.Chart := vChart;
      vSeries.AxisX := 'bottom';
      vSeries.AxisY := 'left';
      for i := 0 to 99 do
        vSeries.AddXY(i, Sin(i / 10) * 100);

      vRenderer := TsgcChartRenderer.Create(nil);
      try
        vRenderer.Chart := vChart;
        vRenderer.Width := 800;
        vRenderer.Height := 400;
        vRenderer.RenderToPNGFile('renderer.png');
        vRenderer.RenderToSVGFile('renderer.svg');
      finally
        vRenderer.Free;
      end;
    finally
      vSeries.Free;
    end;
  finally
    vChart.Free;
  end;
end;
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Chart: TsgcChart` | [TsgcChart](../types/TsgcChart.md) | `__property TsgcChart * Chart;` | The chart model this renderer paints. Every Render* method raises **EsgcChartRendererError** when this is nil. |
| `Width: Integer` | `Integer` | `__property int Width;` | Default logical width in pixels used by the overloads that take no size. Default 800. |
| `Height: Integer` | `Integer` | `__property int Height;` | Default logical height in pixels used by the overloads that take no size. Default 500. |
| `Scale: Double` | `Double` | `__property double Scale;` | Device pixels per logical pixel. Default 1. The output is `Round(Width * Scale)` by `Round(Height * Scale)` device pixels; **Chart.Scale** is set to this value for the render and restored to its previous value afterwards. |
| `CompressPNG: Boolean` | `Boolean` | `__property bool CompressPNG;` | Whether PNG output is deflate-compressed. Default True when the library was built with `SGC_CHARTS_DEFLATE`, otherwise default False. |

## Methods

Delphi

```pascal
procedure RenderToPNGFile(const aFileName: string);
procedure RenderToPNGFile(const aFileName: string; aWidth, aHeight: Integer);
procedure RenderToPNGStream(aStream: TStream);
procedure RenderToPNGStream(aStream: TStream; aWidth, aHeight: Integer);
function RenderToSVG: string;
function RenderToSVG(aWidth, aHeight: Integer): string;
procedure RenderToSVGFile(const aFileName: string);
procedure RenderToSVGFile(const aFileName: string; aWidth, aHeight: Integer);
procedure RenderToSVGStream(aStream: TStream);
procedure RenderToSVGStream(aStream: TStream; aWidth, aHeight: Integer);
procedure RenderToBuffer(var aBuffer: TsgcUICardinalArray; out aPixelWidth, aPixelHeight: Integer);
procedure RenderToBuffer(var aBuffer: TsgcUICardinalArray; out aPixelWidth, aPixelHeight: Integer; aWidth, aHeight: Integer);
```

C++Builder

```cpp
void __fastcall RenderToPNGFile(const UnicodeString aFileName);
void __fastcall RenderToPNGFile(const UnicodeString aFileName, int aWidth, int aHeight);
void __fastcall RenderToPNGStream(TStream * aStream);
void __fastcall RenderToPNGStream(TStream * aStream, int aWidth, int aHeight);
UnicodeString __fastcall RenderToSVG();
UnicodeString __fastcall RenderToSVG(int aWidth, int aHeight);
void __fastcall RenderToSVGFile(const UnicodeString aFileName);
void __fastcall RenderToSVGFile(const UnicodeString aFileName, int aWidth, int aHeight);
void __fastcall RenderToSVGStream(TStream * aStream);
void __fastcall RenderToSVGStream(TStream * aStream, int aWidth, int aHeight);
void __fastcall RenderToBuffer(TsgcUICardinalArray &aBuffer, int &aPixelWidth, int &aPixelHeight);
void __fastcall RenderToBuffer(TsgcUICardinalArray &aBuffer, int &aPixelWidth, int &aPixelHeight, int aWidth, int aHeight);
```

| Methods | Description |
| --- | --- |
| `RenderToPNGFile` | Renders to a PNG file, at **Width**/**Height** or at the given logical size without changing **Width** and **Height**. |
| `RenderToPNGStream` | Renders PNG (RGBA, 8 bit) to a stream. |
| `RenderToSVG` | Renders and returns an SVG 1.1 document (pure ASCII) as a string. |
| `RenderToSVGFile` | Renders SVG to a file. |
| `RenderToSVGStream` | Renders SVG to a stream. |
| `RenderToBuffer` | Renders into straight (not premultiplied) $AARRGGBB pixels, top-down, row stride equal to **aPixelWidth**; **aPixelWidth** and **aPixelHeight** come back as the device size. |

## Method details

### RenderToPNGFile

Renders to a PNG file, at **Width**/**Height** or at the given logical size without changing **Width** and **Height**.

```pascal
procedure RenderToPNGFile(const aFileName: string);
procedure RenderToPNGFile(const aFileName: string; aWidth, aHeight: Integer);
```

```cpp
void __fastcall RenderToPNGFile(const UnicodeString aFileName);
void __fastcall RenderToPNGFile(const UnicodeString aFileName, int aWidth, int aHeight);
```

### RenderToPNGStream

Renders PNG (RGBA, 8 bit) to a stream.

```pascal
procedure RenderToPNGStream(aStream: TStream);
procedure RenderToPNGStream(aStream: TStream; aWidth, aHeight: Integer);
```

```cpp
void __fastcall RenderToPNGStream(TStream * aStream);
void __fastcall RenderToPNGStream(TStream * aStream, int aWidth, int aHeight);
```

### RenderToSVG

Renders and returns an SVG 1.1 document (pure ASCII) as a string.

```pascal
function RenderToSVG: string;
function RenderToSVG(aWidth, aHeight: Integer): string;
```

```cpp
UnicodeString __fastcall RenderToSVG();
UnicodeString __fastcall RenderToSVG(int aWidth, int aHeight);
```

**Returns:** string

### RenderToSVGFile

Renders SVG to a file.

```pascal
procedure RenderToSVGFile(const aFileName: string);
procedure RenderToSVGFile(const aFileName: string; aWidth, aHeight: Integer);
```

```cpp
void __fastcall RenderToSVGFile(const UnicodeString aFileName);
void __fastcall RenderToSVGFile(const UnicodeString aFileName, int aWidth, int aHeight);
```

### RenderToSVGStream

Renders SVG to a stream.

```pascal
procedure RenderToSVGStream(aStream: TStream);
procedure RenderToSVGStream(aStream: TStream; aWidth, aHeight: Integer);
```

```cpp
void __fastcall RenderToSVGStream(TStream * aStream);
void __fastcall RenderToSVGStream(TStream * aStream, int aWidth, int aHeight);
```

### RenderToBuffer

Renders into straight (not premultiplied) $AARRGGBB pixels, top-down, row stride equal to **aPixelWidth**; **aPixelWidth** and **aPixelHeight** come back as the device size.

```pascal
procedure RenderToBuffer(var aBuffer: TsgcUICardinalArray; out aPixelWidth, aPixelHeight: Integer);
procedure RenderToBuffer(var aBuffer: TsgcUICardinalArray; out aPixelWidth, aPixelHeight: Integer; aWidth, aHeight: Integer);
```

```cpp
void __fastcall RenderToBuffer(TsgcUICardinalArray &aBuffer, int &aPixelWidth, int &aPixelHeight);
void __fastcall RenderToBuffer(TsgcUICardinalArray &aBuffer, int &aPixelWidth, int &aPixelHeight, int aWidth, int aHeight);
```

