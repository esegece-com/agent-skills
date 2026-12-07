# TsgcChartSeries_Funnel

unit: sgcCharts_Series_Funnel

Add `sgcCharts_Series_Funnel` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Funnel

**TsgcChartSeries_Funnel** draws the stages of a process, such as a sales pipeline, as a funnel that narrows down to a neck. It is a category series (see the category series methods of the pie topic): each item of **Stages** is one stage, top to bottom in collection order. A funnel is a cell series, see Plot Areas.

### Hit test, tooltip and legend

A hit on a stage or its outside label fills **Index** and **SubIndex** with the collection index, **YValue** with the value, **Percent** with the share of the first stage and **Text** with the stage text. The tooltip reads `{text}: {value} ({percent})`. The legend shows one entry per drawn stage.

### Example: A sales pipeline

```pascal
uses
  SysUtils,
  sgcUICore_Theme, sgcUICore_Canvas, sgcUICore_Canvas_Raster,
  sgcCharts_Chart, sgcCharts_Series_Category, sgcCharts_Series_Funnel;

var
  vChart: TsgcChart;
  vFunnel: TsgcChartSeries_Funnel;
  vStage: TsgcChartFunnelStage;
  vRaster: TsgcUICanvas_Raster;
  i: Integer;
begin
  vChart := TsgcChart.Create(nil);
  try
    vFunnel := TsgcChartSeries_Funnel.Create(nil);
    try
      vFunnel.Chart := vChart;
      vFunnel.Title := 'Sales pipeline';
      vFunnel.NeckWidthPercent := 25;
      vFunnel.NeckHeightPercent := 20;
      vFunnel.Labels := cslOutside;
      vFunnel.LabelFormat := '{text}: {value} ({previous} of the stage above)';
      vFunnel.ValueFormat := '#,##0';

      vFunnel.BeginUpdate;
      try
        vFunnel.SetValue('Visits', 12000);
        vFunnel.SetValue('Sign-ups', 4200);
        vFunnel.SetValue('Trials', 1800);
        vFunnel.SetValue('Quotes', 640);
        vFunnel.SetValue('Orders', 310);
      finally
        vFunnel.EndUpdate;
      end;

      vRaster := TsgcUICanvas_Raster.Create(700, 420);
      try
        vChart.Render(vRaster, sgcUIRect(0, 0, 700, 420));
        vRaster.SaveToPNGFile('funnel.png');
      finally
        vRaster.Free;
      end;

      // the stages of the last render, top to bottom
      for i := 0 to vFunnel.DrawnCount - 1 do
      begin
        vStage := vFunnel.DrawnStages[i];
        Writeln(vFunnel.Stages[vStage.Index].Text, ': ',
          FormatFloat('0.0', vStage.Percent), '% of the first stage');
      end;
    finally
      vFunnel.Free;
    end;
  finally
    vChart.Free;
  end;
end.
```

C++Builder: The same funnel in C++Builder:

```cpp
#include <System.SysUtils.hpp>
#include <stdio.h>
#include "sgcUICore_Theme.hpp"
#include "sgcUICore_Canvas.hpp"
#include "sgcUICore_Canvas_Raster.hpp"
#include "sgcCharts_Chart.hpp"
#include "sgcCharts_Series_Category.hpp"
#include "sgcCharts_Series_Funnel.hpp"

int main()
{
	TsgcChart *oChart = new TsgcChart(NULL);
	TsgcChartSeries_Funnel *oFunnel = new TsgcChartSeries_Funnel(NULL);
	TsgcUICanvas_Raster *oRaster = new TsgcUICanvas_Raster(700, 420);
	try
	{
		oFunnel->Chart = oChart;
		oFunnel->Title = "Sales pipeline";
		oFunnel->NeckWidthPercent = 25;
		oFunnel->Labels = cslOutside;
		oFunnel->LabelFormat = "{text}: {value} ({previous} of the stage above)";

		oFunnel->BeginUpdate();
		try
		{
			oFunnel->SetValue("Visits", 12000);
			oFunnel->SetValue("Sign-ups", 4200);
			oFunnel->SetValue("Trials", 1800);
			oFunnel->SetValue("Orders", 310);
		}
		__finally
		{
			oFunnel->EndUpdate();
		}

		oChart->Render(oRaster, sgcUIRect(0, 0, 700, 420));
		oRaster->SaveToPNGFile("funnel.png");

		// the stages of the last render, top to bottom
		for (int i = 0; i < oFunnel->DrawnCount; i++)
		{
			TsgcChartFunnelStage vStage = oFunnel->DrawnStages[i];
			printf("%s: %.1f%% of the first stage\n",
				AnsiString(oFunnel->Stages->Items[vStage.Index]->Text).c_str(),
				vStage.Percent);
		}
	}
	__finally
	{
		delete oRaster;
		delete oFunnel;
		delete oChart;
	}
	return 0;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `DrawnCount: Integer (read-only)` | `Integer` | `__property int DrawnCount /* read-only */;` | Number of drawn stages. |
| `DrawnStages[aPos: Integer]: TsgcChartFunnelStage (read-only)` | [TsgcChartFunnelStage](../types/TsgcChartFunnelStage.md) | `__property TsgcChartFunnelStage DrawnStages[aPos: Integer] /* read-only */;` | A drawn stage, top to bottom: **Index** (collection index), **Value**, **Percent** (of the first stage), **Previous** (of the stage above), **Top**, **Bottom**, the half widths, the label place and box, and the leader line points. |
| `CenterX: Double (read-only)` | `Double` | `__property double CenterX /* read-only */;` | The horizontal centre, the bounding rectangle of the shape, the top of the neck and its width. |
| `FunnelRect: TsgcUIRect (read-only)` | [TsgcUIRect](../types/TsgcUIRect.md) | `__property TsgcUIRect FunnelRect /* read-only */;` | The horizontal centre, the bounding rectangle of the shape, the top of the neck and its width. |
| `NeckTop: Double (read-only)` | `Double` | `__property double NeckTop /* read-only */;` | The horizontal centre, the bounding rectangle of the shape, the top of the neck and its width. |
| `NeckWidth: Double (read-only)` | `Double` | `__property double NeckWidth /* read-only */;` | The horizontal centre, the bounding rectangle of the shape, the top of the neck and its width. |
| `Stages: TsgcChartCategoryItems` | [TsgcChartCategoryItems](../types/TsgcChartCategoryItems.md) | `__property TsgcChartCategoryItems * Stages;` | The stages, top to bottom. |
| `NeckWidthPercent: Double` | `Double` | `__property double NeckWidthPercent;` | Width of the neck, percent of the funnel width. Default 30. |
| `NeckHeightPercent: Double` | `Double` | `__property double NeckHeightPercent;` | Height of the neck, percent of the funnel height. Default 25. |
| `ProportionalHeight: Boolean` | `Boolean` | `__property bool ProportionalHeight;` | False (default): equal stage heights. True: heights by value. |
| `Gap: Integer` | `Integer` | `__property int Gap;` | Space between two stages, device pixels at scale 1. Default 2. |
| `Labels: TsgcChartSliceLabels` | [TsgcChartSliceLabels](../types/TsgcChartSliceLabels.md) | `__property TsgcChartSliceLabels Labels;` | `cslOutside` (default) draws a column on the right with leader lines in the stage colour; `cslInside`, `cslAuto` and `cslNone` work as on the pie. |
| `LabelFormat: string` | `string` | `__property UnicodeString LabelFormat;` | Default `{text}: {value} ({percent})`. Tokens are written as a name between curly braces: `{text}`, `{value}` and `{percent}` (share of the first stage) and `{previous}` (share of the stage above, 100% for the first). |
| `ValueFormat: string` | `string` | `__property UnicodeString ValueFormat;` | FormatFloat mask of the value token; empty (default) shows up to 2 decimals. |
| `PercentDecimals: Integer` | `Integer` | `__property int PercentDecimals;` | Default 1. |
| `LabelStyle: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * LabelStyle;` | **Color** 0 uses the theme text colour outside the funnel, and white or dark text, chosen by the stage colour, inside it. |
| `BorderColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor BorderColor;` | 0 (default) uses the chart background colour. |
| `BorderWidth: Double` | `Double` | `__property double BorderWidth;` | Default 1. |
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
function StageColor(aIndex: Integer): TsgcUIColor;
function HalfWidthAt(aY: Double): Double;
function StageAt(X, Y: Double): Integer;
function PlotMode: TsgcChartPlotMode;
procedure DrawArea(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; const aSeries: TsgcChartSeriesArray; aCount: Integer; aScale: Double);
function HitTestArea(const aRect: TsgcUIRect; const aSeries: TsgcChartSeriesArray; aCount: Integer; X, Y: Double; var aHit: TsgcChartHitInfo): Boolean;
function TooltipText(const aHit: TsgcChartHitInfo): string;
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
procedure AreaClick(const aHit: TsgcChartHitInfo);
function GetDataCategories(aAxis: TsgcChartAxis; aList: TStrings): Boolean;
```

C++Builder

```cpp
TsgcUIColor __fastcall StageColor(int aIndex);
double __fastcall HalfWidthAt(double aY);
int __fastcall StageAt(double X, double Y);
TsgcChartPlotMode __fastcall PlotMode();
void __fastcall DrawArea(TsgcUICanvas * aCanvas, const TsgcUIRect &aRect, const TsgcChartSeriesArray aSeries, int aCount, double aScale);
bool __fastcall HitTestArea(const TsgcUIRect &aRect, const TsgcChartSeriesArray aSeries, int aCount, double X, double Y, TsgcChartHitInfo &aHit);
UnicodeString __fastcall TooltipText(const TsgcChartHitInfo &aHit);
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
void __fastcall AreaClick(const TsgcChartHitInfo &aHit);
bool __fastcall GetDataCategories(TsgcChartAxis * aAxis, TStrings * aList);
```

| Methods | Description |
| --- | --- |
| `StageColor` | The colour stage **aIndex** is drawn with: its **Color**, else the chart palette colour of **aIndex**. |
| `HalfWidthAt` | Half width of the shape at **aY**; 0 above or below the funnel. |
| `StageAt` | Position of the drawn stage (or its outside label) at **X, Y**, -1 when none. |

## Method details

### StageColor

The colour stage **aIndex** is drawn with: its **Color**, else the chart palette colour of **aIndex**.

```pascal
function StageColor(aIndex: Integer): TsgcUIColor;
```

```cpp
TsgcUIColor __fastcall StageColor(int aIndex);
```

**Returns:** TsgcUIColor

### HalfWidthAt

Half width of the shape at **aY**; 0 above or below the funnel.

```pascal
function HalfWidthAt(aY: Double): Double;
```

```cpp
double __fastcall HalfWidthAt(double aY);
```

**Returns:** Double

### StageAt

Position of the drawn stage (or its outside label) at **X, Y**, -1 when none.

```pascal
function StageAt(X, Y: Double): Integer;
```

```cpp
int __fastcall StageAt(double X, double Y);
```

**Returns:** Integer

