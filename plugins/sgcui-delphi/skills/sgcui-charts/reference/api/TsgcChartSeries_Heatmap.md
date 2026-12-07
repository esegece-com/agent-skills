# TsgcChartSeries_Heatmap

unit: sgcCharts_Series_Heatmap

Add `sgcCharts_Series_Heatmap` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Heatmap

**TsgcChartSeries_Heatmap** draws a matrix of values as coloured cells on the X and Y axes. It is an XY series (a direct **TsgcChartSeries** descendant), so it shares its plot with line, bar or scatter series and uses numeric, date-time or category axes as they are. The values live in a thread-safe store of lines, **Data** (**TsgcChartHeatmapData**): with **Orientation** `chmColumns` a line is a column at an X key and its cells run along Y; with `chmRows` a line is a row at a Y key. With **Capacity** above 0 the store keeps only the newest lines, the ring buffer idea applied to a matrix, which turns a heatmap into a rolling spectrogram. Colours come from a colour scale.

### Axes and drawing

On a category axis a line or a cell sits at its logical index, whatever its key or **CellOrigin**, so a rolling store stays aligned with its labels, which reach the axis through **GetDataCategories**. Every cell edge snaps to a whole device pixel. The series chooses the drawing path by the number and the size of the visible cells, never by the canvas: up to **CS_CHART_HEATMAP_VECTOR_CELLS** (20,000) cells of at least **CS_CHART_HEATMAP_VECTOR_MIN_SIZE** (3) pixels are drawn as rectangles with borders and value texts; larger matrices are filled as one image, without borders or texts. The output is the same on the raster, SVG, VCL and FMX canvases.

### Hit test, tooltip and legend

A hit fills **Area** with `chaPlot`, **Index** with the line, **SubIndex** with the cell, **XValue** and **YValue** with the cell centre, **ZValue** with the value and **Text** with `line, cell` (the axis text when a label is empty); **Distance** is 0 and **Percent** is NaN. The tooltip reads `Sales, Mar, South: 64`. When a line series is drawn on top, a line point within the click radius wins over the cell. The legend shows one colour bar with the minimum and the maximum of the scale.

### Example: A region by month matrix

```pascal
uses
  SysUtils, Math,
  sgcUICore_Theme, sgcUICore_Canvas, sgcUICore_Canvas_Raster,
  sgcCharts_Types, sgcCharts_Chart, sgcCharts_HeatmapData,
  sgcCharts_Series_Heatmap;

var
  vChart: TsgcChart;
  vHeat: TsgcChartSeries_Heatmap;
  vRaster: TsgcUICanvas_Raster;
  i: Integer;
begin
  vChart := TsgcChart.Create(nil);
  try
    // category axes: one line per month on X, one cell per region on Y
    vChart.Axes.Find('X').AxisType := catCategory;
    vChart.Axes.Find('Y').AxisType := catCategory;

    vHeat := TsgcChartSeries_Heatmap.Create(nil);
    try
      vHeat.Chart := vChart;
      vHeat.Title := 'Sales';
      vHeat.Orientation := chmColumns;
      vHeat.ColorScale.MinColor := $FFE3F2FD;
      vHeat.ColorScale.MaxColor := $FF0D47A1;
      vHeat.ShowValues := True;
      vHeat.ValueFormat := '0';
      vHeat.CellBorderColor := $FFFFFFFF;

      // one repaint for the whole matrix
      vHeat.BeginUpdate;
      try
        vHeat.SetCellLabels(['North', 'South', 'East', 'West']);
        vHeat.SetLineLabels(['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun']);
        for i := 0 to 5 do
          vHeat.AppendLine([40 + i * 5, 30 + i * 3, 55 - i * 4, 20 + i * 8]);
      finally
        vHeat.EndUpdate;
      end;
      // a null cell is not painted and never hit
      vHeat.Cells[2, 1] := NaN;

      vRaster := TsgcUICanvas_Raster.Create(700, 400);
      try
        vChart.Render(vRaster, sgcUIRect(0, 0, 700, 400));
        vRaster.SaveToPNGFile('heatmap.png');
      finally
        vRaster.Free;
      end;

      Writeln('cells drawn: ', vHeat.DrawnCells, ', one image: ',
        vHeat.ImagePath);
      Writeln('Apr, West: ', FormatFloat('0', vHeat.Cells[3, 3]));
    finally
      vHeat.Free;
    end;
  finally
    vChart.Free;
  end;
end.
```

C++Builder: The same matrix in C++Builder, where an open array is passed as a pointer and its high index:

```cpp
#include <System.SysUtils.hpp>
#include <stdio.h>
#include "sgcUICore_Theme.hpp"
#include "sgcUICore_Canvas.hpp"
#include "sgcUICore_Canvas_Raster.hpp"
#include "sgcCharts_Types.hpp"
#include "sgcCharts_Chart.hpp"
#include "sgcCharts_HeatmapData.hpp"
#include "sgcCharts_Series_Heatmap.hpp"

int main()
{
	String vRegions[] = {"North", "South", "East", "West"};
	String vMonths[] = {"Jan", "Feb", "Mar", "Apr", "May", "Jun"};

	TsgcChart *oChart = new TsgcChart(NULL);
	TsgcChartSeries_Heatmap *oHeat = new TsgcChartSeries_Heatmap(NULL);
	TsgcUICanvas_Raster *oRaster = new TsgcUICanvas_Raster(700, 400);
	try
	{
		// category axes: one line per month on X, one cell per region on Y
		oChart->Axes->Find("X")->AxisType = catCategory;
		oChart->Axes->Find("Y")->AxisType = catCategory;

		oHeat->Chart = oChart;
		oHeat->Title = "Sales";
		oHeat->Orientation = chmColumns;
		oHeat->ColorScale->MinColor = 0xFFE3F2FD;
		oHeat->ColorScale->MaxColor = 0xFF0D47A1;
		oHeat->ShowValues = true;
		oHeat->ValueFormat = "0";

		// one repaint for the whole matrix
		oHeat->BeginUpdate();
		try
		{
			oHeat->SetCellLabels(vRegions, 3);
			oHeat->SetLineLabels(vMonths, 5);
			for (int i = 0; i < 6; i++)
			{
				double vValues[] = {40.0 + i * 5, 30.0 + i * 3, 55.0 - i * 4,
					20.0 + i * 8};
				oHeat->AppendLine(vValues, 3);
			}
		}
		__finally
		{
			oHeat->EndUpdate();
		}

		oChart->Render(oRaster, sgcUIRect(0, 0, 700, 400));
		oRaster->SaveToPNGFile("heatmap.png");
		printf("cells drawn: %d, Apr, West: %.0f\n", oHeat->DrawnCells,
			oHeat->Cells[3][3]);
	}
	__finally
	{
		delete oRaster;
		delete oHeat;
		delete oChart;
	}
	return 0;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `Data: TsgcChartHeatmapData (read-only)` | [TsgcChartHeatmapData](../types/TsgcChartHeatmapData.md) | `__property TsgcChartHeatmapData * Data /* read-only */;` | The line store. Writes made directly on **Data** do not repaint the chart; the series methods below do. |
| `Cells[aLine, aCell: Integer]: Double` | `Double` | `__property double Cells[aLine, aCell: Integer];` | A cell value; NaN when out of range. A write out of range is ignored. NaN is a null cell, never painted and never hit. |
| `ImagePath: Boolean (read-only)` | `Boolean` | `__property bool ImagePath /* read-only */;` | True when the last render filled one image, False when it drew rectangles. |
| `DrawnCells: Integer (read-only)` | `Integer` | `__property int DrawnCells /* read-only */;` | Visible cells of the last render. |
| `Orientation: TsgcChartHeatmapOrientation` | [TsgcChartHeatmapOrientation](../types/TsgcChartHeatmapOrientation.md) | `__property TsgcChartHeatmapOrientation Orientation;` | `chmColumns` (default) or `chmRows`. |
| `Capacity: Integer` | `Integer` | `__property int Capacity;` | 0 (default) lets the store grow; above 0 keeps the newest lines only. |
| `CellOrigin: Double` | `Double` | `__property double CellOrigin;` | Centre of cell 0 on the cell axis. Default 0. |
| `CellStep: Double` | `Double` | `__property double CellStep;` | Distance between cell centres, above 0. Default 1. |
| `LineStep: Double` | `Double` | `__property double LineStep;` | Span of a line on the line axis; 0 (default) reaches halfway to the neighbour lines. |
| `ColorScale: TsgcChartColorScale` | [TsgcChartColorScale](../types/TsgcChartColorScale.md) | `__property TsgcChartColorScale * ColorScale;` | Cell colours. A **MaxColor** of 0 resolves to the series **Color**, else the first palette colour; a **MinColor** of 0 to the plot background. See Colour Scale. |
| `ShowValues: Boolean` | `Boolean` | `__property bool ShowValues;` | Default False. True writes the value in every painted cell of the vector path. |
| `ValueFormat: string` | `string` | `__property UnicodeString ValueFormat;` | FormatFloat mask of the value texts; empty (default) shows up to 2 decimals. |
| `ValueStyle: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * ValueStyle;` | Font of the value texts; **Color** 0 picks white or dark text by the luminance of the cell. |
| `CellBorderColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor CellBorderColor;` | Border drawn inside every painted cell of the vector path; 0 (default) draws none. |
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
function GetDataRange(var aXMin, aXMax, aYMin, aYMax: Double): Boolean;
procedure Draw(aCanvas: TsgcUICanvas; aXAxis, aYAxis: TsgcChartAxis; const aPlot: TsgcUIRect; aScale: Double);
function HitTestPoint(const aPlot: TsgcUIRect; X, Y: Double; var aHit: TsgcChartHitInfo): Boolean;
function TooltipText(const aHit: TsgcChartHitInfo): string;
procedure MeasureLegendItem(aCanvas: TsgcUICanvas; aItem: Integer; const aFont: TsgcUIFontStyle; aScale: Double; out aWidth, aHeight: Double);
procedure DrawLegendItem(aCanvas: TsgcUICanvas; aItem: Integer; const aRect: TsgcUIRect; const aFont: TsgcUIFontStyle; aScale: Double);
function GetDataCategories(aAxis: TsgcChartAxis; aList: TStrings): Boolean;
procedure BeginUpdate;
procedure EndUpdate;
procedure Clear;
procedure SetSize(aLines, aCells: Integer);
procedure AppendLine(const aValues: array of Double);
procedure AppendLine(const aKey: Double; const aValues: array of Double);
procedure SetLineLabels(const aLabels: array of string);
procedure SetLineLabels(aLabels: TStrings);
procedure SetCellLabels(const aLabels: array of string);
procedure SetCellLabels(aLabels: TStrings);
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
function LegendItemCount: Integer;
```

C++Builder

```cpp
bool __fastcall GetDataRange(double &aXMin, double &aXMax, double &aYMin, double &aYMax);
void __fastcall Draw(TsgcUICanvas * aCanvas, TsgcChartAxis * aXAxis, TsgcChartAxis * aYAxis, const TsgcUIRect &aPlot, double aScale);
bool __fastcall HitTestPoint(const TsgcUIRect &aPlot, double X, double Y, TsgcChartHitInfo &aHit);
UnicodeString __fastcall TooltipText(const TsgcChartHitInfo &aHit);
void __fastcall MeasureLegendItem(TsgcUICanvas * aCanvas, int aItem, const TsgcUIFontStyle &aFont, double aScale, double &aWidth, double &aHeight);
void __fastcall DrawLegendItem(TsgcUICanvas * aCanvas, int aItem, const TsgcUIRect &aRect, const TsgcUIFontStyle &aFont, double aScale);
bool __fastcall GetDataCategories(TsgcChartAxis * aAxis, TStrings * aList);
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
void __fastcall Clear();
void __fastcall SetSize(int aLines, int aCells);
void __fastcall AppendLine(const double *aValues, const NativeInt aValues_High);
void __fastcall AppendLine(const double aKey, const double *aValues, const NativeInt aValues_High);
void __fastcall SetLineLabels(const UnicodeString *aLabels, const NativeInt aLabels_High);
void __fastcall SetLineLabels(TStrings * aLabels);
void __fastcall SetCellLabels(const UnicodeString *aLabels, const NativeInt aLabels_High);
void __fastcall SetCellLabels(TStrings * aLabels);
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
int __fastcall LegendItemCount();
```

| Methods | Description |
| --- | --- |
| `BeginUpdate` | The writes between them repaint the chart once. Any thread. |
| `EndUpdate` | The writes between them repaint the chart once. Any thread. |
| `Clear` | Removes every line. |
| `SetSize` | Sizes the matrix to **aLines** lines of **aCells** cells. |
| `AppendLine` | Appends a line keyed by the running line counter of the store. |
| `SetLineLabels` | Texts of the lines, shown by a category line axis. |
| `SetCellLabels` | Texts of the cells, shown by a category cell axis. |

## Method details

### BeginUpdate

The writes between them repaint the chart once. Any thread.

```pascal
procedure BeginUpdate;
```

```cpp
void __fastcall BeginUpdate();
```

### EndUpdate

The writes between them repaint the chart once. Any thread.

```pascal
procedure EndUpdate;
```

```cpp
void __fastcall EndUpdate();
```

### Clear

Removes every line.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

### SetSize

Sizes the matrix to **aLines** lines of **aCells** cells.

```pascal
procedure SetSize(aLines, aCells: Integer);
```

```cpp
void __fastcall SetSize(int aLines, int aCells);
```

### AppendLine

Appends a line keyed by the running line counter of the store.

```pascal
procedure AppendLine(const aValues: array of Double);
procedure AppendLine(const aKey: Double; const aValues: array of Double);
```

```cpp
void __fastcall AppendLine(const double *aValues, const NativeInt aValues_High);
void __fastcall AppendLine(const double aKey, const double *aValues, const NativeInt aValues_High);
```

### SetLineLabels

Texts of the lines, shown by a category line axis.

```pascal
procedure SetLineLabels(const aLabels: array of string);
procedure SetLineLabels(aLabels: TStrings);
```

```cpp
void __fastcall SetLineLabels(const UnicodeString *aLabels, const NativeInt aLabels_High);
void __fastcall SetLineLabels(TStrings * aLabels);
```

### SetCellLabels

Texts of the cells, shown by a category cell axis.

```pascal
procedure SetCellLabels(const aLabels: array of string);
procedure SetCellLabels(aLabels: TStrings);
```

```cpp
void __fastcall SetCellLabels(const UnicodeString *aLabels, const NativeInt aLabels_High);
void __fastcall SetCellLabels(TStrings * aLabels);
```

