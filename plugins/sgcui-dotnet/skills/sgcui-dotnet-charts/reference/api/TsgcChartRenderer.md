# TsgcChartRenderer

namespace: esegece.sgcCharts
assembly: esegece.sgcCharts.Rendering
host: none (model, shared by every host)
delphi: TsgcChartRenderer (unit sgcCharts_Renderer)

Add `using esegece.sgcCharts;` to the top of your file. Property and
event types that link below are documented under `reference/types/`.

## Properties

| Property | Type |
| --- | --- |
| `TsgcChart Chart { get; set; }` | `TsgcChart` |
| `bool CompressPNG { get; set; }` | `bool` |
| `int Height { get; set; }` | `int` |
| `double Scale { get; set; }` | `double` |
| `int Width { get; set; }` | `int` |

## Methods

| Method | Returns |
| --- | --- |
| `void Dispose()` | `void` |
| `void RenderToBuffer(ref uint[] aBuffer, out int aPixelWidth, out int aPixelHeight)` | `void` |
| `void RenderToBuffer(ref uint[] aBuffer, out int aPixelWidth, out int aPixelHeight, int aWidth, int aHeight)` | `void` |
| `void RenderToPNGFile(string aFileName)` | `void` |
| `void RenderToPNGFile(string aFileName, int aWidth, int aHeight)` | `void` |
| `void RenderToPNGStream(Stream aStream)` | `void` |
| `void RenderToPNGStream(Stream aStream, int aWidth, int aHeight)` | `void` |
| `string RenderToSVG()` | `string` |
| `string RenderToSVG(int aWidth, int aHeight)` | `string` |
| `void RenderToSVGFile(string aFileName)` | `void` |
| `void RenderToSVGFile(string aFileName, int aWidth, int aHeight)` | `void` |
| `void RenderToSVGStream(Stream aStream)` | `void` |
| `void RenderToSVGStream(Stream aStream, int aWidth, int aHeight)` | `void` |

