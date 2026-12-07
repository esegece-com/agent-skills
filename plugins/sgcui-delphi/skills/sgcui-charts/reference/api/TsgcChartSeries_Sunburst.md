# TsgcChartSeries_Sunburst

unit: sgcCharts_Series_Sunburst

Add `sgcCharts_Series_Sunburst` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Sunburst (tree: sgcCharts_Hierarchy)

**TsgcChartSeries_Sunburst** draws a hierarchy as concentric rings. It is a category series (see the category series methods of the pie topic) and shares its tree with the treemap: the **Text** of each item of **Nodes** is a path such as `Europe/Spain/Madrid`, split by **PathDelimiter**. Leaves carry the values and a group value is the sum of its leaves; a value given to an item that has children is ignored. Each level below the current root is one ring, and the angle of a slice is proportional to its value: ring 1 covers the full circle, starting at 12 o'clock and running clockwise, and the children of a slice share its angle in the next ring. A sunburst is a cell series, see Plot Areas.

### Live data, hit test and legend

Every render copies the items under the store lock, builds the tree and lays it out from that copy, so the values can be written from any thread while the chart paints. A hit is found by radius (the ring) and angle (the slice): **Index** is the item of the node (-1 for a group that no item names), **SubIndex** its depth in the tree (1 for a top-level group), **Text** its path, **YValue** its value and **Percent** its share of the current root (NaN for the centre disc). The tooltip is `text: value (percent)`, and `text: value` on the centre disc. In `ctcGroup` the legend lists the top-level groups; in `ctcValue` it shows one colour bar.

### Example: A sales sunburst with drill-down

```pascal
uses
  SysUtils,
  sgcUICore_Theme, sgcUICore_Canvas, sgcUICore_Canvas_Raster,
  sgcCharts_Chart, sgcCharts_Series_Category, sgcCharts_Series_Treemap,
  sgcCharts_Series_Sunburst;

var
  vChart: TsgcChart;
  vSun: TsgcChartSeries_Sunburst;
  vRaster: TsgcUICanvas_Raster;
begin
  vChart := TsgcChart.Create(nil);
  try
    vChart.Title.Text := 'Sales';
    vSun := TsgcChartSeries_Sunburst.Create(vChart);
    vSun.Title := 'Sales';
    vSun.Chart := vChart;
    vSun.PathDelimiter := '/';
    vSun.MaxDepth := 0; // every level is a ring
    vSun.InnerRadiusPercent := 25; // a hole in the centre
    vSun.ColorMode := ctcGroup;
    vSun.LabelFormat := '{text} {percent}';

    vSun.BeginUpdate;
    try
      vSun.SetValue('Europe/Spain/Madrid', 120);
      vSun.SetValue('Europe/Spain/Barcelona', 95);
      vSun.SetValue('Europe/France/Paris', 140);
      vSun.SetValue('America/USA/New York', 160);
      vSun.SetValue('America/Mexico/Monterrey', 40);
      vSun.SetValue('Asia/Japan/Tokyo', 130);
    finally
      vSun.EndUpdate;
    end;

    vRaster := TsgcUICanvas_Raster.Create(600, 600);
    try
      vChart.Render(vRaster, sgcUIRect(0, 0, 600, 600));
      vRaster.SaveToPNGFile('sunburst.png');
      // Europe becomes the centre disc, its countries ring 1
      vSun.DrillDown('Europe');
      vChart.Render(vRaster, sgcUIRect(0, 0, 600, 600));
      vRaster.SaveToPNGFile('sunburst_europe.png');
    finally
      vRaster.Free;
    end;
    Writeln('root: ', vSun.DrillPath);
    vSun.DrillUp;
    Writeln('root after DrillUp: "', vSun.DrillPath, '"');
  finally
    vChart.Free;
  end;
end.
```

C++Builder: The same sunburst in C++Builder:

```cpp
#include <System.SysUtils.hpp>
#include <stdio.h>
#include "sgcUICore_Theme.hpp"
#include "sgcUICore_Canvas.hpp"
#include "sgcUICore_Canvas_Raster.hpp"
#include "sgcCharts_Chart.hpp"
#include "sgcCharts_Series_Category.hpp"
#include "sgcCharts_Series_Treemap.hpp"
#include "sgcCharts_Series_Sunburst.hpp"

int main()
{
	TsgcChart *oChart = new TsgcChart(NULL);
	TsgcUICanvas_Raster *oRaster = new TsgcUICanvas_Raster(600, 600);
	try
	{
		TsgcChartSeries_Sunburst *oSun = new TsgcChartSeries_Sunburst(oChart);
		oSun->Title = "Sales";
		oSun->Chart = oChart;
		oSun->InnerRadiusPercent = 25;
		oSun->ColorMode = ctcGroup;

		oSun->BeginUpdate();
		try
		{
			oSun->SetValue("Europe/Spain/Madrid", 120);
			oSun->SetValue("Europe/France/Paris", 140);
			oSun->SetValue("America/USA/New York", 160);
			oSun->SetValue("Asia/Japan/Tokyo", 130);
		}
		__finally
		{
			oSun->EndUpdate();
		}

		oChart->Render(oRaster, sgcUIRect(0, 0, 600, 600));
		oRaster->SaveToPNGFile("sunburst.png");
		oSun->DrillDown("Europe");
		oChart->Render(oRaster, sgcUIRect(0, 0, 600, 600));
		oRaster->SaveToPNGFile("sunburst_europe.png");
		printf("root: %s\n", AnsiString(oSun->DrillPath).c_str());
		oSun->DrillReset();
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
| `DrillPath: string` | `string` | `__property UnicodeString DrillPath;` | Path of the current root; empty is the tree root. Setting it fires **OnDrill**. |
| `Layout: TsgcChartSunburstLayout (read-only)` | [TsgcChartSunburstLayout](../types/TsgcChartSunburstLayout.md) | `__property TsgcChartSunburstLayout * Layout /* read-only */;` | The tree and the geometry of the last render. |
| `Nodes: TsgcChartCategoryItems` | [TsgcChartCategoryItems](../types/TsgcChartCategoryItems.md) | `__property TsgcChartCategoryItems * Nodes;` | The leaves: a path in **Text**, the value in **Value**. An item **Color** overrides the colour of its node and of the nodes below it. |
| `PathDelimiter: Char` | `Char` | `__property wchar_t PathDelimiter;` | Separator of the path segments. Default `/`. Empty segments are ignored. |
| `MaxDepth: Integer` | `Integer` | `__property int MaxDepth;` | Rings drawn below the current root; 0 (default) draws every level. A group in the last ring is drawn as one slice with its sum. |
| `InnerRadiusPercent: Double` | `Double` | `__property double InnerRadiusPercent;` | Radius of the centre in percent of the outer radius, 0 to 90: 0 (default) is a full pie centre, above 0 a hole. While the current root is not the tree root, the centre shows it as a disc. |
| `ColorMode: TsgcChartTreemapColorMode` | [TsgcChartTreemapColorMode](../types/TsgcChartTreemapColorMode.md) | `__property TsgcChartTreemapColorMode ColorMode;` | `ctcGroup` (default): each top-level group takes the palette colour of its position, and every deeper level is 12% lighter (light theme) or darker (dark theme) than its parent. `ctcValue`: the outer slices (the leaves and the folded groups) are coloured through **ColorScale**, over the minimum and the maximum of those slices below the current root, and the groups take the theme tile header colour. |
| `ColorScale: TsgcChartColorScale` | [TsgcChartColorScale](../types/TsgcChartColorScale.md) | `__property TsgcChartColorScale * ColorScale;` | Colours of `ctcValue`; **MaxColor** 0 is the series **Color**, else the first palette colour. See Colour Scale. |
| `LabelFormat: string` | `string` | `__property UnicodeString LabelFormat;` | Default `{text}`. Tokens are `{text}` (the last segment of the path), `{value}` and `{percent}` (the share of the current root). A label is drawn only where it fits inside its slice. |
| `ValueFormat: string` | `string` | `__property UnicodeString ValueFormat;` | FormatFloat mask of the value token; empty (default) shows up to 2 decimals. |
| `PercentDecimals: Integer` | `Integer` | `__property int PercentDecimals;` | Default 1. |
| `LabelStyle: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * LabelStyle;` | Font of the labels; **Color** 0 picks white or dark text by the lightness of the fill. |
| `DrillOnClick: Boolean` | `Boolean` | `__property bool DrillOnClick;` | Default True: a click on a slice with children makes it the centre, a click on the centre disc drills up one level. |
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

## Events

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OnDrill: TNotifyEvent` | `TNotifyEvent` | `__property TNotifyEvent OnDrill;` | Fires when **DrillPath** changes. |

## Methods

Delphi

```pascal
procedure DrillDown(const aPath: string);
procedure DrillUp;
procedure DrillReset;
function NodeColor(aNode: Integer): TsgcUIColor;
function PlotMode: TsgcChartPlotMode;
procedure DrawArea(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; const aSeries: TsgcChartSeriesArray; aCount: Integer; aScale: Double);
function HitTestArea(const aRect: TsgcUIRect; const aSeries: TsgcChartSeriesArray; aCount: Integer; X, Y: Double; var aHit: TsgcChartHitInfo): Boolean;
function TooltipText(const aHit: TsgcChartHitInfo): string;
procedure AreaClick(const aHit: TsgcChartHitInfo);
function LegendItemCount: Integer;
procedure MeasureLegendItem(aCanvas: TsgcUICanvas; aItem: Integer; const aFont: TsgcUIFontStyle; aScale: Double; out aWidth, aHeight: Double);
procedure DrawLegendItem(aCanvas: TsgcUICanvas; aItem: Integer; const aRect: TsgcUIRect; const aFont: TsgcUIFontStyle; aScale: Double);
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
function GetDataCategories(aAxis: TsgcChartAxis; aList: TStrings): Boolean;
```

C++Builder

```cpp
void __fastcall DrillDown(const UnicodeString aPath);
void __fastcall DrillUp();
void __fastcall DrillReset();
TsgcUIColor __fastcall NodeColor(int aNode);
TsgcChartPlotMode __fastcall PlotMode();
void __fastcall DrawArea(TsgcUICanvas * aCanvas, const TsgcUIRect &aRect, const TsgcChartSeriesArray aSeries, int aCount, double aScale);
bool __fastcall HitTestArea(const TsgcUIRect &aRect, const TsgcChartSeriesArray aSeries, int aCount, double X, double Y, TsgcChartHitInfo &aHit);
UnicodeString __fastcall TooltipText(const TsgcChartHitInfo &aHit);
void __fastcall AreaClick(const TsgcChartHitInfo &aHit);
int __fastcall LegendItemCount();
void __fastcall MeasureLegendItem(TsgcUICanvas * aCanvas, int aItem, const TsgcUIFontStyle &aFont, double aScale, double &aWidth, double &aHeight);
void __fastcall DrawLegendItem(TsgcUICanvas * aCanvas, int aItem, const TsgcUIRect &aRect, const TsgcUIFontStyle &aFont, double aScale);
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
bool __fastcall GetDataCategories(TsgcChartAxis * aAxis, TStrings * aList);
```

| Methods | Description |
| --- | --- |
| `DrillDown` | Makes a node path the current root; an empty path is the tree root. |
| `DrillUp` | Makes the parent of the current root the current root. |
| `DrillReset` | Makes the tree root the current root. |
| `NodeColor` | Fill of layout node **aNode** in the last render, 0 when not drawn. |

## Method details

### DrillDown

Makes a node path the current root; an empty path is the tree root.

```pascal
procedure DrillDown(const aPath: string);
```

```cpp
void __fastcall DrillDown(const UnicodeString aPath);
```

### DrillUp

Makes the parent of the current root the current root.

```pascal
procedure DrillUp;
```

```cpp
void __fastcall DrillUp();
```

### DrillReset

Makes the tree root the current root.

```pascal
procedure DrillReset;
```

```cpp
void __fastcall DrillReset();
```

### NodeColor

Fill of layout node **aNode** in the last render, 0 when not drawn.

```pascal
function NodeColor(aNode: Integer): TsgcUIColor;
```

```cpp
TsgcUIColor __fastcall NodeColor(int aNode);
```

**Returns:** TsgcUIColor

