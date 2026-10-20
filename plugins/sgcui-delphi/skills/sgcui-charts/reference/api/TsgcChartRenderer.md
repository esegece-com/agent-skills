# TsgcChartRenderer

unit: sgcCharts_Renderer

Add `sgcCharts_Renderer` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Chart: TsgcChart` | [TsgcChart](../types/TsgcChart.md) | `__property TsgcChart * Chart;` |
| `Width: Integer` | `Integer` | `__property int Width;` |
| `Height: Integer` | `Integer` | `__property int Height;` |
| `Scale: Double` | `Double` | `__property double Scale;` |
| `CompressPNG: Boolean` | `Boolean` | `__property bool CompressPNG;` |

## Methods

Delphi

```pascal
procedure RenderToPNGFile(const aFileName: string);
procedure RenderToPNGStream(aStream: TStream);
function RenderToSVG: string;
procedure RenderToSVGFile(const aFileName: string);
procedure RenderToSVGStream(aStream: TStream);
procedure RenderToBuffer(var aBuffer: TsgcUICardinalArray; out aPixelWidth, aPixelHeight: Integer);
```

C++Builder

```cpp
void __fastcall RenderToPNGFile(const UnicodeString aFileName);
void __fastcall RenderToPNGStream(TStream * aStream);
UnicodeString __fastcall RenderToSVG();
void __fastcall RenderToSVGFile(const UnicodeString aFileName);
void __fastcall RenderToSVGStream(TStream * aStream);
void __fastcall RenderToBuffer(TsgcUICardinalArray &aBuffer, int &aPixelWidth, int &aPixelHeight);
```

