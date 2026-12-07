# TsgcChartSeries_Radar

unit: sgcCharts_Series_Radar

Add `sgcCharts_Series_Radar` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Radar

**TsgcChartSeries_Radar** draws values on spokes around a centre, as a polygon line or a filled polygon. It is a category series (see the category series methods of the pie topic): each item of **Points** is one spoke. A radar gives its plot area the polar mode, and all the radars of an area share one polar grid whose spokes are the union of their item texts, in order of first use. The radial scale is the series **YAxis**, so **Automatic**, **Minimum**, **Maximum**, the tick count and the label format of that axis apply; values outside its range are clamped to the edge.

### Geometry of the last render

| Method | Returns | Description |
| --- | --- | --- |
| CenterX, CenterY, Radius | Double (read-only) | Centre and radius of the polar grid. |
| SpokeCount | Integer (read-only) | Number of spokes. |
| SpokeText[Index] | string (read-only) | Text of a spoke. |
| VertexPoint(aSpoke: Integer; out aX, aY: Double) | Boolean | Pixel of the vertex of this series on spoke **aSpoke**. False (and the centre) for a missing spoke, a value that is not finite, or when the series was not drawn. |

### Hit test and tooltip

A hit returns the nearest vertex of the radars of the area within the click radius, from the geometry of the last render. **Index** is the spoke, **SubIndex** the item, **YValue** the value, **Text** the spoke text and **Distance** the pixel distance; **Percent** and **ZValue** are NaN. The tooltip reads `Product A, Speed: 80`.

### Example: Two products on six criteria

```pascal
uses
  SysUtils,
  sgcUICore_Theme, sgcUICore_Canvas, sgcUICore_Canvas_Raster,
  sgcCharts_Chart, sgcCharts_Axis, sgcCharts_Series_Category,
  sgcCharts_Series_Radar;

const
  CS_CRITERIA: array [0 .. 5] of string = ('Speed', 'Price', 'Support',
    'Security', 'Features', 'Design');
  CS_PRODUCT_A: array [0 .. 5] of Double = (80, 65, 90, 70, 85, 60);
  CS_PRODUCT_B: array [0 .. 5] of Double = (60, 90, 70, 85, 55, 75);

var
  vChart: TsgcChart;
  vAxis: TsgcChartAxis;
  vA, vB: TsgcChartSeries_Radar;
  vRaster: TsgcUICanvas_Raster;
  vX, vY: Double;
  i: Integer;
begin
  vChart := TsgcChart.Create(nil);
  try
    // the radial scale of a radar is its Y axis
    vAxis := vChart.Axes.Find('Y');
    vAxis.Automatic := False;
    vAxis.Minimum := 0;
    vAxis.Maximum := 100;

    vA := TsgcChartSeries_Radar.Create(nil);
    vB := TsgcChartSeries_Radar.Create(nil);
    try
      vA.Chart := vChart;
      vA.Title := 'Product A';
      vA.Filled := True;
      vA.FillOpacity := $50;
      // the first radar of the area decides the grid
      vA.GridShape := crgCircle;

      vB.Chart := vChart;
      vB.Title := 'Product B';
      vB.LineWidth := 2;

      for i := 0 to High(CS_CRITERIA) do
      begin
        vA.SetValue(CS_CRITERIA[i], CS_PRODUCT_A[i]);
        vB.SetValue(CS_CRITERIA[i], CS_PRODUCT_B[i]);
      end;

      vRaster := TsgcUICanvas_Raster.Create(500, 500);
      try
        vChart.Render(vRaster, sgcUIRect(0, 0, 500, 500));
        vRaster.SaveToPNGFile('radar.png');
      finally
        vRaster.Free;
      end;

      // the geometry of the last render
      Writeln('spokes: ', vA.SpokeCount, ', radius: ',
        FormatFloat('0', vA.Radius));
      for i := 0 to vA.SpokeCount - 1 do
        if vA.VertexPoint(i, vX, vY) then
          Writeln(vA.SpokeText[i], ' at ', FormatFloat('0', vX), ', ',
            FormatFloat('0', vY));
    finally
      vB.Free;
      vA.Free;
    end;
  finally
    vChart.Free;
  end;
end.
```

C++Builder: The same radar in C++Builder:

```cpp
#include <System.SysUtils.hpp>
#include <stdio.h>
#include "sgcUICore_Theme.hpp"
#include "sgcUICore_Canvas.hpp"
#include "sgcUICore_Canvas_Raster.hpp"
#include "sgcCharts_Chart.hpp"
#include "sgcCharts_Axis.hpp"
#include "sgcCharts_Series_Category.hpp"
#include "sgcCharts_Series_Radar.hpp"

int main()
{
	const wchar_t *vCriteria[] = {L"Speed", L"Price", L"Support", L"Security",
		L"Features", L"Design"};
	const double vProductA[] = {80, 65, 90, 70, 85, 60};
	const double vProductB[] = {60, 90, 70, 85, 55, 75};

	TsgcChart *oChart = new TsgcChart(NULL);
	TsgcChartSeries_Radar *oA = new TsgcChartSeries_Radar(NULL);
	TsgcChartSeries_Radar *oB = new TsgcChartSeries_Radar(NULL);
	TsgcUICanvas_Raster *oRaster = new TsgcUICanvas_Raster(500, 500);
	try
	{
		// the radial scale of a radar is its Y axis
		TsgcChartAxis *oAxis = oChart->Axes->Find("Y");
		oAxis->Automatic = false;
		oAxis->Minimum = 0;
		oAxis->Maximum = 100;

		oA->Chart = oChart;
		oA->Title = "Product A";
		oA->Filled = true;
		oA->FillOpacity = 0x50;
		// the first radar of the area decides the grid
		oA->GridShape = crgCircle;

		oB->Chart = oChart;
		oB->Title = "Product B";
		oB->LineWidth = 2;

		for (int i = 0; i < 6; i++)
		{
			oA->SetValue(vCriteria[i], vProductA[i]);
			oB->SetValue(vCriteria[i], vProductB[i]);
		}

		oChart->Render(oRaster, sgcUIRect(0, 0, 500, 500));
		oRaster->SaveToPNGFile("radar.png");

		// the geometry of the last render
		double vX, vY;
		for (int i = 0; i < oA->SpokeCount; i++)
			if (oA->VertexPoint(i, vX, vY))
				printf("%s at %.0f, %.0f\n", AnsiString(oA->SpokeText[i]).c_str(),
					vX, vY);
	}
	__finally
	{
		delete oRaster;
		delete oB;
		delete oA;
		delete oChart;
	}
	return 0;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `CenterX: Double (read-only)` | `Double` | `__property double CenterX /* read-only */;` | Centre and radius of the polar grid. |
| `CenterY: Double (read-only)` | `Double` | `__property double CenterY /* read-only */;` | Centre and radius of the polar grid. |
| `Radius: Double (read-only)` | `Double` | `__property double Radius /* read-only */;` | Centre and radius of the polar grid. |
| `SpokeCount: Integer (read-only)` | `Integer` | `__property int SpokeCount /* read-only */;` | Number of spokes. |
| `SpokeText[Index: Integer]: string (read-only)` | `string` | `__property UnicodeString SpokeText[Index: Integer] /* read-only */;` | Text of a spoke. |
| `Points: TsgcChartCategoryItems` | [TsgcChartCategoryItems](../types/TsgcChartCategoryItems.md) | `__property TsgcChartCategoryItems * Points;` | One item per spoke: **Text** names the spoke and **Value** is the radial value. |
| `Filled: Boolean` | `Boolean` | `__property bool Filled;` | Default False. True fills the polygon. |
| `FillOpacity: Byte` | `Byte` | `__property unsigned char FillOpacity;` | Alpha of the fill. Default $40. |
| `LineWidth: Double` | `Double` | `__property double LineWidth;` | Outline width in device pixels at scale 1; 0 draws no outline. |
| `Markers: TsgcChartSeriesMarkers` | [TsgcChartSeriesMarkers](../types/TsgcChartSeriesMarkers.md) | `__property TsgcChartSeriesMarkers * Markers;` | Vertex markers, visible by default. |
| `GridShape: TsgcChartRadarGrid` | [TsgcChartRadarGrid](../types/TsgcChartRadarGrid.md) | `__property TsgcChartRadarGrid GridShape;` | `crgPolygon` (default) or `crgCircle` rings. Used when this is the first drawn radar of its area. |
| `StartAngle: Double` | `Double` | `__property double StartAngle;` | Angle of the first spoke in degrees, 0 (default) is 12 o'clock, clockwise. Used when this is the first drawn radar of its area. |
| `SpokeLabelStyle: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * SpokeLabelStyle;` | Font of the spoke texts; **Color** 0 uses the text colour of the theme. Used when this is the first drawn radar of its area. |
| `Items: TsgcChartCategoryItems (read-only)` | [TsgcChartCategoryItems](../types/TsgcChartCategoryItems.md) | `__property TsgcChartCategoryItems * Items /* read-only */;` |  |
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
function PlotMode: TsgcChartPlotMode;
procedure DrawArea(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; const aSeries: TsgcChartSeriesArray; aCount: Integer; aScale: Double);
function HitTestArea(const aRect: TsgcUIRect; const aSeries: TsgcChartSeriesArray; aCount: Integer; X, Y: Double; var aHit: TsgcChartHitInfo): Boolean;
function TooltipText(const aHit: TsgcChartHitInfo): string;
function VertexPoint(aSpoke: Integer; out aX, aY: Double): Boolean;
function GetDataRange(var aXMin, aXMax, aYMin, aYMax: Double): Boolean;
procedure Draw(aCanvas: TsgcUICanvas; aXAxis, aYAxis: TsgcChartAxis; const aPlot: TsgcUIRect; aScale: Double);
function SetValue(const aText: string; aValue: Double): Integer;
procedure SetValueAt(aIndex: Integer; aValue: Double);
function AddItem(const aText: string; aValue: Double; aColor: TsgcUIColor = 0): Integer;
procedure DeleteItem(aIndex: Integer);
procedure ClearItems;
function IndexOfText(const aText: string): Integer;
function ItemCount: Integer;
procedure BeginUpdate;
procedure EndUpdate;
procedure BeginReload;
procedure EndReload;
procedure GetSnapshot(var aSnap: TsgcChartCategorySnapshot);
procedure RegisterDataSource(aSource: TComponent);
procedure UnregisterDataSource(aSource: TComponent);
procedure Changed;
function EffectiveColor: TsgcUIColor;
function XAxis: TsgcChartAxis;
function YAxis: TsgcChartAxis;
procedure GetPlotMargin(out aXLow, aXHigh, aYLow, aYHigh: Double);
procedure DrawLegendSymbol(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; aScale: Double);
function LegendText: string;
function HitTestPoint(const aPlot: TsgcUIRect; X, Y: Double; var aHit: TsgcChartHitInfo): Boolean;
procedure AreaClick(const aHit: TsgcChartHitInfo);
function LegendItemCount: Integer;
procedure MeasureLegendItem(aCanvas: TsgcUICanvas; aItem: Integer; const aFont: TsgcUIFontStyle; aScale: Double; out aWidth, aHeight: Double);
procedure DrawLegendItem(aCanvas: TsgcUICanvas; aItem: Integer; const aRect: TsgcUIRect; const aFont: TsgcUIFontStyle; aScale: Double);
function GetDataCategories(aAxis: TsgcChartAxis; aList: TStrings): Boolean;
```

C++Builder

```cpp
TsgcChartPlotMode __fastcall PlotMode();
void __fastcall DrawArea(TsgcUICanvas * aCanvas, const TsgcUIRect &aRect, const TsgcChartSeriesArray aSeries, int aCount, double aScale);
bool __fastcall HitTestArea(const TsgcUIRect &aRect, const TsgcChartSeriesArray aSeries, int aCount, double X, double Y, TsgcChartHitInfo &aHit);
UnicodeString __fastcall TooltipText(const TsgcChartHitInfo &aHit);
bool __fastcall VertexPoint(int aSpoke, double &aX, double &aY);
bool __fastcall GetDataRange(double &aXMin, double &aXMax, double &aYMin, double &aYMax);
void __fastcall Draw(TsgcUICanvas * aCanvas, TsgcChartAxis * aXAxis, TsgcChartAxis * aYAxis, const TsgcUIRect &aPlot, double aScale);
int __fastcall SetValue(const UnicodeString aText, double aValue);
void __fastcall SetValueAt(int aIndex, double aValue);
int __fastcall AddItem(const UnicodeString aText, double aValue, TsgcUIColor aColor = 0);
void __fastcall DeleteItem(int aIndex);
void __fastcall ClearItems();
int __fastcall IndexOfText(const UnicodeString aText);
int __fastcall ItemCount();
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
void __fastcall BeginReload();
void __fastcall EndReload();
void __fastcall GetSnapshot(TsgcChartCategorySnapshot &aSnap);
void __fastcall RegisterDataSource(TComponent * aSource);
void __fastcall UnregisterDataSource(TComponent * aSource);
void __fastcall Changed();
TsgcUIColor __fastcall EffectiveColor();
TsgcChartAxis * __fastcall XAxis();
TsgcChartAxis * __fastcall YAxis();
void __fastcall GetPlotMargin(double &aXLow, double &aXHigh, double &aYLow, double &aYHigh);
void __fastcall DrawLegendSymbol(TsgcUICanvas * aCanvas, const TsgcUIRect &aRect, double aScale);
UnicodeString __fastcall LegendText();
bool __fastcall HitTestPoint(const TsgcUIRect &aPlot, double X, double Y, TsgcChartHitInfo &aHit);
void __fastcall AreaClick(const TsgcChartHitInfo &aHit);
int __fastcall LegendItemCount();
void __fastcall MeasureLegendItem(TsgcUICanvas * aCanvas, int aItem, const TsgcUIFontStyle &aFont, double aScale, double &aWidth, double &aHeight);
void __fastcall DrawLegendItem(TsgcUICanvas * aCanvas, int aItem, const TsgcUIRect &aRect, const TsgcUIFontStyle &aFont, double aScale);
bool __fastcall GetDataCategories(TsgcChartAxis * aAxis, TStrings * aList);
```

| Methods | Description |
| --- | --- |
| `VertexPoint` | Pixel of the vertex of this series on spoke **aSpoke**. False (and the centre) for a missing spoke, a value that is not finite, or when the series was not drawn. |

## Method details

### VertexPoint

Pixel of the vertex of this series on spoke **aSpoke**. False (and the centre) for a missing spoke, a value that is not finite, or when the series was not drawn.

```pascal
function VertexPoint(aSpoke: Integer; out aX, aY: Double): Boolean;
```

```cpp
bool __fastcall VertexPoint(int aSpoke, double &aX, double &aY);
```

**Returns:** Boolean

