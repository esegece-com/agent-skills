# TsgcChartSparkline

kind: class
unit: sgcCharts_Sparkline

## Overview

**Unit:** sgcCharts_Sparkline

A sparkline is a word sized chart with no axes, no legend and no title: a row of values drawn as a line, an area, columns or win / loss bars, small enough to sit next to a label, in a table row or on a dashboard tile. **TsgcChartSparkline** is the framework neutral model and painter of the standalone sparkline controls TsgcVCLSparkline (VCL) and TsgcFMXSparkline (FireMonkey): it holds the values and the options, and paints them on any **TsgcUICanvas**, raster and SVG alike. Each control owns one and publishes it as its **Sparkline** property, so every option below is set in the Object Inspector under **Sparkline**. The model can also be used alone, for example to render a sparkline into a PNG file with no window.

The sparkline draws with the look of the sparklines of sgcGrid cells and sgcDashboard KPI cards: a line width of 1.5 DIPs, point dots of 2.5 DIPs, a translucent area gradient and a column gap of 25% of the slot. It needs neither of those products. It is part of every sgcCharts edition, Community included.

### Kinds

| Kind | Description |
| --- | --- |
| cskLine | Default. A polyline through the values. |
| cskArea | The line with a translucent gradient fill below it. |
| cskColumn | One column per value, up from the zero line for a positive value and down for a negative one, in **NegativeColor**. The automatic range always includes zero, so the columns compare magnitudes. A value on the zero line keeps a 1 pixel bar. |
| cskWinLoss | One bar per value of the same height: a positive value fills the upper half, a negative value the lower half in **NegativeColor**, and zero draws nothing. The band and the reference line are not drawn in this kind. |

### Gaps

A NaN or infinite value is a gap: the line and the area break there, a column or a win / loss bar is not drawn, and the range and the markers ignore it. **IsValidValue** tells whether a value is drawn. Pass `NaN` (unit Math) for a missing sample to keep the position of the next values.

**Range**

With **AutoMin** and **AutoMax** (both True by default) the vertical range goes from the lowest to the highest valid value, and includes the band and the reference line when they are shown. Set either to False to use **MinValue** or **MaxValue** instead, for example to compare several sparklines on the same scale. A value outside a fixed range is drawn on the edge. **Range** returns the effective range without a render.

### Markers

**Markers** is a set that highlights points: a dot on a line or an area, a recoloured bar on columns and win / loss. When a point matches several markers, the later rule in this list wins: negative, first and last, low, high.

| Marker | Point | Colour |
| --- | --- | --- |
| csmNegative | Every value below zero. | NegativeColor |
| csmFirst | The first valid value. | MarkerColor |
| csmLast | The last valid value. This is the default (`[csmLast]`). | MarkerColor |
| csmLow | The first lowest valid value. | LowColor |
| csmHigh | The first highest valid value. | HighColor |

### Band and reference line

With **ShowBand**, a translucent band fills the whole width between **BandLow** and **BandHigh**, behind the values: a normal range, a comfort zone or a tolerance. With **ShowReferenceLine**, a dashed horizontal line marks **ReferenceValue**: a target, an average or yesterday's close. Both are drawn for every kind except `cskWinLoss`.

### Colours and theme

A colour property of 0 (the default) takes its colour from **Theme**; utDefault follows the application theme of sgcUICore, so the sparkline switches between light and dark with the rest of the application. A colour other than 0 is an ARGB **TsgcUIColor**, for example `sgcUIARGB($FF, $2E, $7D, $32)`.

| Property | When 0 |
| --- | --- |
| LineColor | The accent colour of the theme. It is the colour of the line, the area, the positive columns and the win bars. |
| NegativeColor | The error colour of the theme, for negative columns, loss bars and csmNegative markers. |
| BackgroundColor | The background colour of the theme. |
| BandColor | The accent colour of the theme, translucent. |
| ReferenceLineColor | The muted text colour of the theme. |
| MarkerColor | The line colour. |
| HighColor | The marker colour. |
| LowColor | The negative colour. |

**ResolvedLineColor**, **ResolvedNegativeColor** and **ResolvedBackgroundColor** return the colours actually used, after the theme and the overrides.

### Example: A win / loss sparkline in a PNG file

A console program that renders ten results as win / loss bars, saves them to a PNG file and reads the value under a position, with no window.

```pascal
uses
  SysUtils,
  sgcUICore_Theme, sgcUICore_Canvas, sgcUICore_Canvas_Raster,
  sgcCharts_Sparkline;

var
  oSpark: TsgcChartSparkline;
  oRaster: TsgcUICanvas_Raster;
  vIndex: Integer;
begin
  oSpark := TsgcChartSparkline.Create;
  try
    oSpark.Kind := cskWinLoss;
    oSpark.Theme := utLight;
    oSpark.LineColor := sgcUIARGB($FF, $2E, $7D, $32); // wins
    oSpark.NegativeColor := 0; // losses: the error colour of the theme
    oSpark.SetValues([1, 1, -1, 1, 0, -1, -1, 1, 1, 1]);
    oRaster := TsgcUICanvas_Raster.Create(200, 40);
    try
      // the layout of HitTest and PointPosition is the one of the last Render
      oSpark.Render(oRaster, 200, 40, 1);
      oRaster.SaveToPNGFile('winloss.png');
      vIndex := oSpark.HitTest(105, 20);
      if vIndex >= 0 then
        Writeln('point ', vIndex, ': ', oSpark.TooltipText(vIndex));
    finally
      oRaster.Free;
    end;
  finally
    oSpark.Free;
  end;
end.
```

C++Builder: The same program in C++Builder. An open array parameter takes the array and the index of its last element:

```cpp
#include <System.SysUtils.hpp>
#include <stdio.h>
#include "sgcUICore_Theme.hpp"
#include "sgcUICore_Canvas.hpp"
#include "sgcUICore_Canvas_Raster.hpp"
#include "sgcCharts_Sparkline.hpp"

int main()
{
	TsgcChartSparkline *oSpark = new TsgcChartSparkline();
	TsgcUICanvas_Raster *oRaster = new TsgcUICanvas_Raster(200, 40);
	try
	{
		oSpark->Kind = cskWinLoss;
		oSpark->Theme = utLight;
		oSpark->LineColor = sgcUIARGB(0xFF, 0x2E, 0x7D, 0x32); // wins
		double vValues[] = {1, 1, -1, 1, 0, -1, -1, 1, 1, 1};
		oSpark->SetValues(vValues, 9); // last index, as for any open array
		oSpark->Render(oRaster, 200, 40, 1);
		oRaster->SaveToPNGFile("winloss.png");
		int vIndex = oSpark->HitTest(105, 20);
		if (vIndex >= 0)
			printf("point %d: %ls\n", vIndex, oSpark->TooltipText(vIndex).c_str());
	}
	__finally
	{
		delete oRaster;
		delete oSpark;
	}
	return 0;
}
```

## Properties

| Delphi | Type | Description |
| --- | --- | --- |
| `Count: Integer (read-only)` | `Integer` | Number of values, gaps included. |
| `Values[Index: Integer]: Double` | `Double` | The value at Index (the default property). Writing it changes one value. |
| `HoverIndex: Integer` | `Integer` | The point under the mouse, -1 for none. The controls set it; RenderOverlay draws it. |
| `Kind: TsgcChartSparklineKind` | [TsgcChartSparklineKind](./TsgcChartSparklineKind.md) | `cskLine` (default), `cskArea`, `cskColumn` or `cskWinLoss`. See **Kinds** above. |
| `Markers: TsgcChartSparklineMarkers` | `TsgcChartSparklineMarkers` | Set of `csmFirst`, `csmLast`, `csmHigh`, `csmLow` and `csmNegative`. Default `[csmLast]`. |
| `Theme: TsgcUITheme` | [TsgcUITheme](./TsgcUITheme.md) | Default utDefault, the application theme. utLight, utDark, utHighContrast and utCustom pick a fixed theme. |
| `AutoMin: Boolean` | `Boolean` | Default True: the range follows the values. False uses MinValue or MaxValue. |
| `AutoMax: Boolean` | `Boolean` | Default True: the range follows the values. False uses MinValue or MaxValue. |
| `MinValue: Double` | `Double` | The fixed bottom and top of the range, used while AutoMin or AutoMax is False. Default 0. |
| `MaxValue: Double` | `Double` | The fixed bottom and top of the range, used while AutoMin or AutoMax is False. Default 0. |
| `ShowBand: Boolean` | `Boolean` | Default False. Draws the band between BandLow and BandHigh. |
| `BandLow: Double` | `Double` | The limits of the band, in values. Their order does not matter. Default 0. |
| `BandHigh: Double` | `Double` | The limits of the band, in values. Their order does not matter. Default 0. |
| `ShowReferenceLine: Boolean` | `Boolean` | Default False. Draws the dashed line at ReferenceValue. |
| `ReferenceValue: Double` | `Double` | The value of the reference line. Default 0. |
| `LineWidth: Double` | `Double` | Width of the line in DIPs. Default 1.5. |
| `LineColor: TsgcUIColor` | `TsgcUIColor` | Default 0, the theme colour. See **Colours and theme** above. |
| `NegativeColor: TsgcUIColor` | `TsgcUIColor` | Default 0, the theme colour. See **Colours and theme** above. |
| `MarkerColor: TsgcUIColor` | `TsgcUIColor` | Default 0, the theme colour. See **Colours and theme** above. |
| `HighColor: TsgcUIColor` | `TsgcUIColor` | Default 0, the theme colour. See **Colours and theme** above. |
| `LowColor: TsgcUIColor` | `TsgcUIColor` | Default 0, the theme colour. See **Colours and theme** above. |
| `BackgroundColor: TsgcUIColor` | `TsgcUIColor` | Default 0, the theme colour. See **Colours and theme** above. |
| `BandColor: TsgcUIColor` | `TsgcUIColor` | Default 0, the theme colour. See **Colours and theme** above. |
| `ReferenceLineColor: TsgcUIColor` | `TsgcUIColor` | Default 0, the theme colour. See **Colours and theme** above. |
| `ShowTooltips: Boolean` | `Boolean` | Default True. The control draws a dot and the value of the point under the mouse. |
| `ValueFormat: string` | `string` | The FormatFloat format of the tooltip value. Default `0.##`. |

## Events

| Delphi | Type | Description |
| --- | --- | --- |
| `OnChange: TNotifyEvent` | `TNotifyEvent` | Fires after every change of the values or the options. The controls use it to repaint; handle **OnChange** of the control instead. |

## Methods

```pascal
procedure Assign(Source: TPersistent);
procedure BeginUpdate;
procedure EndUpdate;
procedure AddValue(aValue: Double);
procedure SetValues(const aValues: array of Double);
procedure Clear;
class function IsValidValue(aValue: Double): Boolean;
function Range(out aMin, aMax: Double): Boolean;
function ResolvedLineColor: TsgcUIColor;
function ResolvedNegativeColor: TsgcUIColor;
function ResolvedBackgroundColor: TsgcUIColor;
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double);
procedure RenderOverlay(aCanvas: TsgcUICanvas; aScale: Double);
function HitTest(aX, aY: Double): Integer;
function PointPosition(aIndex: Integer; out aX, aY: Double): Boolean;
function TooltipText(aIndex: Integer): string;
```

| Methods | Description |
| --- | --- |
| `Assign` | Copies the values and the options of another TsgcChartSparkline. |
| `BeginUpdate` | Group several changes: OnChange fires once, at the last EndUpdate. |
| `AddValue` | Appends one value. |
| `SetValues` | Replaces all the values with a copy of the array. |
| `Clear` | Removes all the values. |
| `IsValidValue` | True for a value that is drawn, False for NaN and infinite values. |
| `Range` | The effective range, automatic or fixed, of the current values. False when there is no valid value. Does not need a render. |
| `ResolvedLineColor` | The theme colours resolved with the overrides. |
| `Render` | Paints the background, the band, the reference line, the values and the markers in aWidth x aHeight device pixels from the canvas origin. aScale is PPI / 96. |
| `RenderOverlay` | Paints the hover dot and the tooltip of HoverIndex over the last render. Nothing while HoverIndex is -1 or ShowTooltips is False. |
| `HitTest` | Index of the valid point nearest to aX, in device pixels of the last render. -1 outside the sparkline, without a valid value or before the first render. |
| `PointPosition` | Device position of point aIndex in the last render (for columns, the top of the bar). False for an invalid index or value. |
| `TooltipText` | The value of point aIndex formatted with ValueFormat, an empty string when invalid. |

## Method details

### Assign

Copies the values and the options of another TsgcChartSparkline.

```pascal
procedure Assign(Source: TPersistent);
```

```cpp
void __fastcall Assign(TPersistent * Source);
```

### BeginUpdate

Group several changes: OnChange fires once, at the last EndUpdate.

```pascal
procedure BeginUpdate;
```

```cpp
void __fastcall BeginUpdate();
```

### AddValue

Appends one value.

```pascal
procedure AddValue(aValue: Double);
```

```cpp
void __fastcall AddValue(double aValue);
```

### SetValues

Replaces all the values with a copy of the array.

```pascal
procedure SetValues(const aValues: array of Double);
```

```cpp
void __fastcall SetValues(const double *aValues, const NativeInt aValues_High);
```

### Clear

Removes all the values.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

### IsValidValue

True for a value that is drawn, False for NaN and infinite values.

```pascal
class function IsValidValue(aValue: Double): Boolean;
```

```cpp
static bool __fastcall IsValidValue(double aValue);
```

**Returns:** Boolean (class function)

### Range

The effective range, automatic or fixed, of the current values. False when there is no valid value. Does not need a render.

```pascal
function Range(out aMin, aMax: Double): Boolean;
```

```cpp
bool __fastcall Range(double &aMin, double &aMax);
```

**Returns:** Boolean

### ResolvedLineColor

The theme colours resolved with the overrides.

```pascal
function ResolvedLineColor: TsgcUIColor;
```

```cpp
TsgcUIColor __fastcall ResolvedLineColor();
```

**Returns:** TsgcUIColor

### Render

Paints the background, the band, the reference line, the values and the markers in aWidth x aHeight device pixels from the canvas origin. aScale is PPI / 96.

```pascal
procedure Render(aCanvas: TsgcUICanvas; aWidth, aHeight: Integer; aScale: Double);
```

```cpp
void __fastcall Render(TsgcUICanvas * aCanvas, int aWidth, int aHeight, double aScale);
```

### RenderOverlay

Paints the hover dot and the tooltip of HoverIndex over the last render. Nothing while HoverIndex is -1 or ShowTooltips is False.

```pascal
procedure RenderOverlay(aCanvas: TsgcUICanvas; aScale: Double);
```

```cpp
void __fastcall RenderOverlay(TsgcUICanvas * aCanvas, double aScale);
```

### HitTest

Index of the valid point nearest to aX, in device pixels of the last render. -1 outside the sparkline, without a valid value or before the first render.

```pascal
function HitTest(aX, aY: Double): Integer;
```

```cpp
int __fastcall HitTest(double aX, double aY);
```

**Returns:** Integer

### PointPosition

Device position of point aIndex in the last render (for columns, the top of the bar). False for an invalid index or value.

```pascal
function PointPosition(aIndex: Integer; out aX, aY: Double): Boolean;
```

```cpp
bool __fastcall PointPosition(int aIndex, double &aX, double &aY);
```

**Returns:** Boolean

### TooltipText

The value of point aIndex formatted with ValueFormat, an empty string when invalid.

```pascal
function TooltipText(aIndex: Integer): string;
```

```cpp
UnicodeString __fastcall TooltipText(int aIndex);
```

**Returns:** string

