# TsgcChartSeries_Tornado

unit: sgcCharts_Series_Tornado

Add `sgcCharts_Series_Tornado` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Tornado

**TsgcChartSeries_Tornado** draws back to back horizontal bars, one row per category. The categories are on the vertical axis (the Y axis of the series; set its **AxisType** to `catCategory` to show the category texts) and the values on the horizontal one (the X axis of the series), see Axes. Every pair holds a **Category**, a **Left** and a **Right** value, and **Baseline** chooses one of two styles:

- **Baseline** 0: a population pyramid. The left bar runs from 0 to minus **Left** (drawn to the left of 0), the right bar from 0 to plus **Right**. A **LabelFormat** with a negative section on the value axis (`0;0`, `#,##0.##;#,##0.##`) shows absolute values on both sides.
- Any other **Baseline**: a sensitivity tornado. **Left** and **Right** are the low and the high outcome, and both bars run from **Baseline** to their value.

Without **SortBySpan** the first pair is the bottom row; with **SortBySpan** the pair with the largest span (the extent of its two bars) is the top row, and equal spans keep their order. **CenterGap** leaves pixels free around the baseline: every bar starts at the edge of the gap and ends at the pixel of its value, so the bar ends still read against the axis, and a bar whose value falls inside the gap is not drawn. A category text that fits in the gap is drawn centred in it.

### Live data, hit test and legend

Every render copies the pairs under the series lock and draws from that copy, so **AddPair**, **SetPair** and **ClearPairs** can be called from any thread. Direct edits of **Pairs** (the collection editor, streaming, `Pairs[i].Left :=`) are meant for the main thread. A hit returns one bar: **Index** is the pair index, **SubIndex** 0 for the left bar and 1 for the right bar, **XValue** the value of that side, **YValue** the row on the category axis and **Text** the category. The tooltip is `category: left / right` with **ValueFormat**. The legend shows two entries, **LeftTitle** and **RightTitle**.

### Example: A population pyramid and a sensitivity tornado

```pascal
uses
  SysUtils,
  sgcUICore_Theme, sgcUICore_Canvas, sgcUICore_Canvas_Raster,
  sgcCharts_Types, sgcCharts_Axis, sgcCharts_Chart, sgcCharts_Series_Tornado;

var
  vChart: TsgcChart;
  vTornado: TsgcChartSeries_Tornado;
  vRaster: TsgcUICanvas_Raster;
begin
  vChart := TsgcChart.Create(nil);
  try
    vChart.Title.Text := 'Population 2026';
    vChart.Legend.Position := clpBottom;
    // the categories on the vertical axis
    vChart.Axes[1].AxisType := catCategory;
    vChart.Axes[1].Visible := False; // the texts are drawn in the gap
    // absolute values on both sides of the pyramid
    vChart.Axes[0].LabelFormat := '0;0';

    vTornado := TsgcChartSeries_Tornado.Create(vChart);
    vTornado.Title := 'Population';
    vTornado.Chart := vChart;
    vTornado.LeftTitle := 'Male';
    vTornado.RightTitle := 'Female';
    vTornado.CenterGap := 56;
    vTornado.ShowSideTitles := True;
    vTornado.BarWidthPercent := 90;
    // Baseline 0: a population pyramid, Left drawn to the left of 0
    vTornado.AddPair('0-14', 82, 78);
    vTornado.AddPair('15-29', 95, 91);
    vTornado.AddPair('30-44', 104, 101);
    vTornado.AddPair('45-59', 88, 92);
    vTornado.AddPair('60-74', 61, 70);
    vTornado.AddPair('75+', 24, 39);

    vRaster := TsgcUICanvas_Raster.Create(800, 500);
    try
      vChart.Render(vRaster, sgcUIRect(0, 0, 800, 500));
      vRaster.SaveToPNGFile('pyramid.png');

      // the same series as a sensitivity tornado: the low and the high
      // outcome around a base value, the widest span on top
      vChart.Title.Text := 'NPV sensitivity';
      vChart.Axes[0].LabelFormat := '';
      vChart.Axes[1].Visible := True;
      vTornado.LeftTitle := 'Low';
      vTornado.RightTitle := 'High';
      vTornado.CenterGap := 0;
      vTornado.ShowSideTitles := False;
      vTornado.Baseline := 250;
      vTornado.SortBySpan := True;
      vTornado.ClearPairs;
      vTornado.AddPair('Price', 190, 320);
      vTornado.AddPair('Volume', 215, 290);
      vTornado.AddPair('Cost', 230, 265);
      vChart.Render(vRaster, sgcUIRect(0, 0, 800, 500));
      vRaster.SaveToPNGFile('tornado.png');
    finally
      vRaster.Free;
    end;
    Writeln('rows: ', vTornado.DrawnCount, ', top row: ',
      vTornado.Pairs[vTornado.RowPair[vTornado.DrawnCount - 1]].Category);
  finally
    vChart.Free;
  end;
end.
```

C++Builder: The population pyramid in C++Builder:

```cpp
#include <System.SysUtils.hpp>
#include <stdio.h>
#include "sgcUICore_Theme.hpp"
#include "sgcUICore_Canvas.hpp"
#include "sgcUICore_Canvas_Raster.hpp"
#include "sgcCharts_Types.hpp"
#include "sgcCharts_Axis.hpp"
#include "sgcCharts_Chart.hpp"
#include "sgcCharts_Series_Tornado.hpp"

int main()
{
	TsgcChart *oChart = new TsgcChart(NULL);
	TsgcUICanvas_Raster *oRaster = new TsgcUICanvas_Raster(800, 500);
	try
	{
		oChart->Legend->Position = clpBottom;
		oChart->Axes->Items[1]->AxisType = catCategory; // categories vertical
		oChart->Axes->Items[0]->LabelFormat = "0;0"; // absolute values
		TsgcChartSeries_Tornado *oTornado = new TsgcChartSeries_Tornado(oChart);
		oTornado->Title = "Population";
		oTornado->Chart = oChart;
		oTornado->LeftTitle = "Male";
		oTornado->RightTitle = "Female";
		oTornado->CenterGap = 56;
		oTornado->ShowSideTitles = true;
		oTornado->AddPair("0-14", 82, 78);
		oTornado->AddPair("15-29", 95, 91);
		oTornado->AddPair("30-44", 104, 101);
		oTornado->AddPair("75+", 24, 39);

		oChart->Render(oRaster, sgcUIRect(0, 0, 800, 500));
		oRaster->SaveToPNGFile("pyramid.png");
		printf("rows: %d\n", oTornado->DrawnCount);
	}
	__finally
	{
		delete oRaster;
		delete oChart;
	}
	return 0;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `DrawnCount: Integer (read-only)` | `Integer` | `__property int DrawnCount /* read-only */;` | Rows of the last render. |
| `RowPair[Index: Integer]: Integer (read-only)` | `Integer` | `__property int RowPair[Index: Integer] /* read-only */;` | The pair index shown in row **Index** (0 is the bottom row) of the last render. |
| `Pairs: TsgcChartTornadoPairs` | [TsgcChartTornadoPairs](../types/TsgcChartTornadoPairs.md) | `__property TsgcChartTornadoPairs * Pairs;` | The rows, one **TsgcChartTornadoPair** each, with **Category** (string), **Left** and **Right** (Double). |
| `LeftTitle: string` | `string` | `__property UnicodeString LeftTitle;` | Legend entries of the left and of the right bars, and their titles over each side; an empty **LeftTitle** uses **LegendText**. |
| `RightTitle: string` | `string` | `__property UnicodeString RightTitle;` | Legend entries of the left and of the right bars, and their titles over each side; an empty **LeftTitle** uses **LegendText**. |
| `LeftColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor LeftColor;` | 0 (default) is the series colour. |
| `RightColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor RightColor;` | 0 (default) is the chart palette colour after the one of the series. |
| `Baseline: Double` | `Double` | `__property double Baseline;` | 0 (default) is a population pyramid, any other value a sensitivity tornado around this value. |
| `SortBySpan: Boolean` | `Boolean` | `__property bool SortBySpan;` | Default False. True puts the largest span on the top row. |
| `CenterGap: Integer` | `Integer` | `__property int CenterGap;` | Device pixels at scale 1 free around the baseline. Default 0. |
| `BarWidthPercent: Integer` | `Integer` | `__property int BarWidthPercent;` | Share of the row covered by the bars, 1 to 100. Default 70. |
| `ShowSideTitles: Boolean` | `Boolean` | `__property bool ShowSideTitles;` | Default False. True draws **LeftTitle** and **RightTitle** at the top of the plot, centred over each side. |
| `ValueFormat: string` | `string` | `__property UnicodeString ValueFormat;` | FormatFloat mask of the tooltip values; empty (default) shows up to 2 decimals. |
| `LabelStyle: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * LabelStyle;` | Font of the category texts in the gap and of the side titles; **Color** 0 is the theme text colour. |
| `FormatSettings: TFormatSettings (read-only)` | `TFormatSettings` | `__property TFormatSettings FormatSettings /* read-only */;` |  |
| `DataSourceCount: Integer (read-only)` | `Integer` | `__property int DataSourceCount /* read-only */;` |  |
| `DataSources[Index: Integer]: TComponent (read-only)` | `TComponent` | `__property TComponent * DataSources[Index: Integer] /* read-only */;` |  |
| `Index: Integer` | `Integer` | `__property int Index;` |  |
| `Chart: TsgcChart` | [TsgcChart](../types/TsgcChart.md) | `__property TsgcChart * Chart;` |  |
| `Title: string` | `string` | `__property UnicodeString Title;` |  |
| `Color: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor Color;` |  |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |  |
| `ShowInLegend: Boolean` | `Boolean` | `__property bool ShowInLegend;` |  |
| `AxisX: string` | `string` | `__property UnicodeString AxisX;` |  |
| `AxisY: string` | `string` | `__property UnicodeString AxisY;` |  |
| `Decimation: TsgcChartDecimation` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) | `__property TsgcChartDecimation Decimation;` |  |
| `LastValueMarker: TsgcChartLastValueMarker` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) | `__property TsgcChartLastValueMarker * LastValueMarker;` |  |
| `BidAskBand: TsgcChartBidAskBand` | [TsgcChartBidAskBand](../types/TsgcChartBidAskBand.md) | `__property TsgcChartBidAskBand * BidAskBand;` |  |

## Methods

Delphi

```pascal
function AddPair(const aCategory: string; aLeft, aRight: Double): Integer;
procedure SetPair(aIndex: Integer; aLeft, aRight: Double);
procedure ClearPairs;
function PairCount: Integer;
function EffectiveLeftColor: TsgcUIColor;
function EffectiveRightColor: TsgcUIColor;
function BarRect(aRow, aSide: Integer; const aPlot: TsgcUIRect; aScale: Double; out aRect: TsgcUIRect): Boolean;
function GetDataRange(var aXMin, aXMax, aYMin, aYMax: Double): Boolean;
procedure Draw(aCanvas: TsgcUICanvas; aXAxis, aYAxis: TsgcChartAxis; const aPlot: TsgcUIRect; aScale: Double);
function GetDataCategories(aAxis: TsgcChartAxis; aList: TStrings): Boolean;
function HitTestPoint(const aPlot: TsgcUIRect; X, Y: Double; var aHit: TsgcChartHitInfo): Boolean;
function TooltipText(const aHit: TsgcChartHitInfo): string;
function LegendItemCount: Integer;
procedure MeasureLegendItem(aCanvas: TsgcUICanvas; aItem: Integer; const aFont: TsgcUIFontStyle; aScale: Double; out aWidth, aHeight: Double);
procedure DrawLegendItem(aCanvas: TsgcUICanvas; aItem: Integer; const aRect: TsgcUIRect; const aFont: TsgcUIFontStyle; aScale: Double);
procedure RegisterDataSource(aSource: TComponent);
procedure UnregisterDataSource(aSource: TComponent);
procedure Changed;
function EffectiveColor: TsgcUIColor;
function XAxis: TsgcChartAxis;
function YAxis: TsgcChartAxis;
procedure GetPlotMargin(out aXLow, aXHigh, aYLow, aYHigh: Double);
procedure DrawLegendSymbol(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; aScale: Double);
function LegendText: string;
function PlotMode: TsgcChartPlotMode;
procedure DrawArea(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; const aSeries: TsgcChartSeriesArray; aCount: Integer; aScale: Double);
function HitTestArea(const aRect: TsgcUIRect; const aSeries: TsgcChartSeriesArray; aCount: Integer; X, Y: Double; var aHit: TsgcChartHitInfo): Boolean;
procedure AreaClick(const aHit: TsgcChartHitInfo);
```

C++Builder

```cpp
int __fastcall AddPair(const UnicodeString aCategory, double aLeft, double aRight);
void __fastcall SetPair(int aIndex, double aLeft, double aRight);
void __fastcall ClearPairs();
int __fastcall PairCount();
TsgcUIColor __fastcall EffectiveLeftColor();
TsgcUIColor __fastcall EffectiveRightColor();
bool __fastcall BarRect(int aRow, int aSide, const TsgcUIRect &aPlot, double aScale, TsgcUIRect &aRect);
bool __fastcall GetDataRange(double &aXMin, double &aXMax, double &aYMin, double &aYMax);
void __fastcall Draw(TsgcUICanvas * aCanvas, TsgcChartAxis * aXAxis, TsgcChartAxis * aYAxis, const TsgcUIRect &aPlot, double aScale);
bool __fastcall GetDataCategories(TsgcChartAxis * aAxis, TStrings * aList);
bool __fastcall HitTestPoint(const TsgcUIRect &aPlot, double X, double Y, TsgcChartHitInfo &aHit);
UnicodeString __fastcall TooltipText(const TsgcChartHitInfo &aHit);
int __fastcall LegendItemCount();
void __fastcall MeasureLegendItem(TsgcUICanvas * aCanvas, int aItem, const TsgcUIFontStyle &aFont, double aScale, double &aWidth, double &aHeight);
void __fastcall DrawLegendItem(TsgcUICanvas * aCanvas, int aItem, const TsgcUIRect &aRect, const TsgcUIFontStyle &aFont, double aScale);
void __fastcall RegisterDataSource(TComponent * aSource);
void __fastcall UnregisterDataSource(TComponent * aSource);
void __fastcall Changed();
TsgcUIColor __fastcall EffectiveColor();
TsgcChartAxis * __fastcall XAxis();
TsgcChartAxis * __fastcall YAxis();
void __fastcall GetPlotMargin(double &aXLow, double &aXHigh, double &aYLow, double &aYHigh);
void __fastcall DrawLegendSymbol(TsgcUICanvas * aCanvas, const TsgcUIRect &aRect, double aScale);
UnicodeString __fastcall LegendText();
TsgcChartPlotMode __fastcall PlotMode();
void __fastcall DrawArea(TsgcUICanvas * aCanvas, const TsgcUIRect &aRect, const TsgcChartSeriesArray aSeries, int aCount, double aScale);
bool __fastcall HitTestArea(const TsgcUIRect &aRect, const TsgcChartSeriesArray aSeries, int aCount, double X, double Y, TsgcChartHitInfo &aHit);
void __fastcall AreaClick(const TsgcChartHitInfo &aHit);
```

| Methods | Description |
| --- | --- |
| `AddPair` | Appends a pair and returns its index. Thread safe. |
| `SetPair` | New values of a pair, ignored when **aIndex** is out of range. Thread safe. |
| `ClearPairs` | Removes every pair. Thread safe. |
| `PairCount` | Number of pairs. Thread safe. |
| `EffectiveLeftColor` | The colours the bars are drawn with. |
| `BarRect` | Device pixel rectangle of the bar of row **aRow** (0 is the bottom row) and side **aSide** (0 left, 1 right) in a plot rectangle, from the last render and the current axes; False when the bar is not drawn. |

## Method details

### AddPair

Appends a pair and returns its index. Thread safe.

```pascal
function AddPair(const aCategory: string; aLeft, aRight: Double): Integer;
```

```cpp
int __fastcall AddPair(const UnicodeString aCategory, double aLeft, double aRight);
```

**Returns:** Integer

### SetPair

New values of a pair, ignored when **aIndex** is out of range. Thread safe.

```pascal
procedure SetPair(aIndex: Integer; aLeft, aRight: Double);
```

```cpp
void __fastcall SetPair(int aIndex, double aLeft, double aRight);
```

### ClearPairs

Removes every pair. Thread safe.

```pascal
procedure ClearPairs;
```

```cpp
void __fastcall ClearPairs();
```

### PairCount

Number of pairs. Thread safe.

```pascal
function PairCount: Integer;
```

```cpp
int __fastcall PairCount();
```

**Returns:** Integer

### EffectiveLeftColor

The colours the bars are drawn with.

```pascal
function EffectiveLeftColor: TsgcUIColor;
```

```cpp
TsgcUIColor __fastcall EffectiveLeftColor();
```

**Returns:** TsgcUIColor

### BarRect

Device pixel rectangle of the bar of row **aRow** (0 is the bottom row) and side **aSide** (0 left, 1 right) in a plot rectangle, from the last render and the current axes; False when the bar is not drawn.

```pascal
function BarRect(aRow, aSide: Integer; const aPlot: TsgcUIRect; aScale: Double; out aRect: TsgcUIRect): Boolean;
```

```cpp
bool __fastcall BarRect(int aRow, int aSide, const TsgcUIRect &aPlot, double aScale, TsgcUIRect &aRect);
```

**Returns:** Boolean

