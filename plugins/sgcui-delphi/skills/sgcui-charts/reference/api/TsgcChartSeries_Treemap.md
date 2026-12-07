# TsgcChartSeries_Treemap

unit: sgcCharts_Series_Treemap

Add `sgcCharts_Series_Treemap` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Treemap

**TsgcChartSeries_Treemap** draws a hierarchy as nested rectangles whose areas follow the values. It is a category series (see the category series methods of the pie topic): the **Text** of each item of **Nodes** is a path such as `Europe/Spain/Madrid`, split by **PathDelimiter**, and the groups are the sums of their children. The layout is squarified per level, with padding and header strips, and keeps the sibling order under live value updates. A click drills into a group and a breadcrumb above the tiles leads back. A treemap is a cell series, see Plot Areas.

### TsgcChartTreemapLevel

| Property | Type | Description |
| --- | --- | --- |
| BorderColor | TsgcUIColor | 0 (default) uses the chart background colour. |
| BorderWidth | Double | Device pixels at scale 1; 0 draws no border. |
| Padding | Double | Space between a group of this level and its children, device pixels at scale 1. |
| ShowHeader | Boolean | A header strip with the group name above the children. |

A new level item takes the defaults of its level: 2 pixels of padding and a header for the first item, 1 pixel and no header for the others. A level without an item uses a 1 pixel border.

### Labels, hit test and legend

A label shows when its box is at least as wide as three characters and one line high; a longer text is shortened to fit, a smaller tile shows no label. A hit returns the deepest tile under the point: **Index** is the item (-1 for a group, which has no item of its own), **SubIndex** the depth, **YValue** the value, **Percent** the share of the current root and **Text** the path. A crumb hit has **Percent** NaN. In `ctcGroup` the legend lists the top-level groups of the whole tree; in `ctcValue` it shows one colour bar.

### Example: A three-level tree with drill-down

```pascal
uses
  SysUtils,
  sgcUICore_Theme, sgcUICore_Canvas, sgcUICore_Canvas_Raster,
  sgcCharts_Chart, sgcCharts_Series_Category, sgcCharts_Series_Treemap;

var
  vChart: TsgcChart;
  vTree: TsgcChartSeries_Treemap;
  vLevel: TsgcChartTreemapLevel;
  vRaster: TsgcUICanvas_Raster;
begin
  vChart := TsgcChart.Create(nil);
  try
    vTree := TsgcChartSeries_Treemap.Create(nil);
    try
      vTree.Chart := vChart;
      vTree.Title := 'Sales';
      vTree.PathDelimiter := '/';
      vTree.MaxDepth := 2; // continents and countries below the root
      vTree.ColorMode := ctcGroup;
      vTree.LabelFormat := '{text} {percent}';
      // level 1: 3 pixels of padding and a header strip
      vLevel := vTree.Levels.Add;
      vLevel.Padding := 3;
      vLevel.ShowHeader := True;

      vTree.BeginUpdate;
      try
        vTree.SetValue('Europe/Spain/Madrid', 120);
        vTree.SetValue('Europe/Spain/Barcelona', 95);
        vTree.SetValue('Europe/France/Paris', 140);
        vTree.SetValue('Europe/France/Lyon', 45);
        vTree.SetValue('America/USA/New York', 160);
        vTree.SetValue('America/USA/Chicago', 70);
        vTree.SetValue('America/Mexico/Monterrey', 40);
        vTree.SetValue('Asia/Japan/Tokyo', 130);
        vTree.SetValue('Asia/India/Mumbai', 60);
      finally
        vTree.EndUpdate;
      end;

      vRaster := TsgcUICanvas_Raster.Create(800, 500);
      try
        vChart.Render(vRaster, sgcUIRect(0, 0, 800, 500));
        vRaster.SaveToPNGFile('treemap.png');
        // drill into one continent: a breadcrumb shows the path
        vTree.DrillDown('Europe');
        vChart.Render(vRaster, sgcUIRect(0, 0, 800, 500));
        vRaster.SaveToPNGFile('treemap_europe.png');
      finally
        vRaster.Free;
      end;

      Writeln('root: ', vTree.DrillPath);
      vTree.DrillUp;
      Writeln('root after DrillUp: "', vTree.DrillPath, '"');
    finally
      vTree.Free;
    end;
  finally
    vChart.Free;
  end;
end.
```

C++Builder: The same treemap in C++Builder:

```cpp
#include <System.SysUtils.hpp>
#include <stdio.h>
#include "sgcUICore_Theme.hpp"
#include "sgcUICore_Canvas.hpp"
#include "sgcUICore_Canvas_Raster.hpp"
#include "sgcCharts_Chart.hpp"
#include "sgcCharts_Series_Category.hpp"
#include "sgcCharts_Series_Treemap.hpp"

int main()
{
	TsgcChart *oChart = new TsgcChart(NULL);
	TsgcChartSeries_Treemap *oTree = new TsgcChartSeries_Treemap(NULL);
	TsgcUICanvas_Raster *oRaster = new TsgcUICanvas_Raster(800, 500);
	try
	{
		oTree->Chart = oChart;
		oTree->Title = "Sales";
		oTree->MaxDepth = 2; // continents and countries below the root
		oTree->ColorMode = ctcGroup;
		// level 1: 3 pixels of padding and a header strip
		TsgcChartTreemapLevel *oLevel = oTree->Levels->Add();
		oLevel->Padding = 3;
		oLevel->ShowHeader = true;

		oTree->BeginUpdate();
		try
		{
			oTree->SetValue("Europe/Spain/Madrid", 120);
			oTree->SetValue("Europe/France/Paris", 140);
			oTree->SetValue("America/USA/New York", 160);
			oTree->SetValue("America/Mexico/Monterrey", 40);
			oTree->SetValue("Asia/Japan/Tokyo", 130);
		}
		__finally
		{
			oTree->EndUpdate();
		}

		oChart->Render(oRaster, sgcUIRect(0, 0, 800, 500));
		oRaster->SaveToPNGFile("treemap.png");
		// drill into one continent: a breadcrumb shows the path
		oTree->DrillDown("Europe");
		oChart->Render(oRaster, sgcUIRect(0, 0, 800, 500));
		oRaster->SaveToPNGFile("treemap_europe.png");
		printf("root: %s\n", AnsiString(oTree->DrillPath).c_str());
		oTree->DrillReset();
	}
	__finally
	{
		delete oRaster;
		delete oTree;
		delete oChart;
	}
	return 0;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `DrillPath: string` | `string` | `__property UnicodeString DrillPath;` | Path of the current root; empty is the tree root. Setting it fires **OnDrill**. |
| `Layout: TsgcChartTreemapLayout (read-only)` | [TsgcChartTreemapLayout](../types/TsgcChartTreemapLayout.md) | `__property TsgcChartTreemapLayout * Layout /* read-only */;` | The tree and the geometry of the last render: nodes, drawn nodes, the breadcrumb (**Crumbs**) and its box. |
| `Nodes: TsgcChartCategoryItems` | [TsgcChartCategoryItems](../types/TsgcChartCategoryItems.md) | `__property TsgcChartCategoryItems * Nodes;` | The leaves: a path in **Text**, the value in **Value**. The **Color** of a top-level item overrides its palette colour. |
| `PathDelimiter: Char` | `Char` | `__property wchar_t PathDelimiter;` | Separator of the path segments. Default `/`. |
| `MaxDepth: Integer` | `Integer` | `__property int MaxDepth;` | Levels drawn below the current root; below 1 is no limit. Default 2. Deeper groups are drawn folded, as one tile. |
| `ColorMode: TsgcChartTreemapColorMode` | [TsgcChartTreemapColorMode](../types/TsgcChartTreemapColorMode.md) | `__property TsgcChartTreemapColorMode ColorMode;` | `ctcGroup` (default): a palette colour per top-level group, lightened (light theme) or darkened (dark theme) per level. `ctcValue`: tiles coloured through **ColorScale**, over the range of the tiles below the root. |
| `ColorScale: TsgcChartColorScale` | [TsgcChartColorScale](../types/TsgcChartColorScale.md) | `__property TsgcChartColorScale * ColorScale;` | Colours of `ctcValue`; **MaxColor** 0 is the series **Color**, else the first palette colour. See Colour Scale. |
| `Levels: TsgcChartTreemapLevels` | [TsgcChartTreemapLevels](../types/TsgcChartTreemapLevels.md) | `__property TsgcChartTreemapLevels * Levels;` | Border, padding and header per level; **Items[0]** is level 1, the children of the current root. See TsgcChartTreemapLevel below. |
| `LabelFormat: string` | `string` | `__property UnicodeString LabelFormat;` | Default `{text}`. Tokens are written as a name between curly braces: `{text}`, `{value}` and `{percent}`; text is the last segment of the path and percent is the share of the current root. |
| `ValueFormat: string` | `string` | `__property UnicodeString ValueFormat;` | FormatFloat mask of the value token; empty (default) shows up to 2 decimals. |
| `PercentDecimals: Integer` | `Integer` | `__property int PercentDecimals;` | Default 1. |
| `LabelStyle: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * LabelStyle;` | Font of the labels; **Color** 0 picks white or dark text by the fill. |
| `StableLayout: Boolean` | `Boolean` | `__property bool StableLayout;` | Default True: a value update keeps the sibling order, so tiles do not jump around under live data. |
| `DrillOnClick: Boolean` | `Boolean` | `__property bool DrillOnClick;` | Default True: a click on a tile drills into its level 1 ancestor, a click on a crumb drills up to it. |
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
function CrumbRect(aIndex: Integer): TsgcUIRect;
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
TsgcUIRect __fastcall CrumbRect(int aIndex);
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
| `CrumbRect` | Box of crumb **aIndex** (in **Layout.Crumbs** order) in the last render; empty when not drawn. The first crumb is the root, with the text `All`. |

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

### CrumbRect

Box of crumb **aIndex** (in **Layout.Crumbs** order) in the last render; empty when not drawn. The first crumb is the root, with the text `All`.

```pascal
function CrumbRect(aIndex: Integer): TsgcUIRect;
```

```cpp
TsgcUIRect __fastcall CrumbRect(int aIndex);
```

**Returns:** TsgcUIRect

