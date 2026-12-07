# TsgcChartSeries_Bullet

unit: sgcCharts_Series_Bullet

Add `sgcCharts_Series_Bullet` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Bullet

**TsgcChartSeries_Bullet** draws bullet graphs (Stephen Few): one row per item, top to bottom, or one column per item, left to right, with **Orientation** `cboVertical`. A row shows the item **Text**, the qualitative bands as greys of the chart theme (the darkest band first, the poor range), a thinner measure bar for **Value** and a target marker across the bands at **Target**. A bullet series is a cell series, see Plot Areas.

The scale of an item runs from **Min** to **Max**; when **Max** is not above **Min** it is the round value above the largest of the value, the target and the band limits. **Bands** is a list of band limits separated by commas or semicolons, with `.` as decimal point (`50,75`). Limits outside the scale are ignored and **Max** closes the last band, so `50,75` on 0 to 100 gives the bands 0 to 50, 50 to 75 and 75 to 100; an empty list gives one band. The measure bar starts at 0 (at **Min** or **Max** when 0 lies outside the scale), the value and the target are clamped to the scale, and a value or target that is not finite is not drawn.

### TsgcChartBulletItem

| Property | Type | Description |
| --- | --- | --- |
| Text | string | Label of the row. |
| Value | Double | The measure, drawn as the bar. |
| Target | Double | The target, drawn as the marker. NaN draws no marker. |
| Bands | string | Band limits, separated by commas or semicolons, `.` as decimal point. |
| Min | Double | Start of the scale. Default 0. |
| Max | Double | End of the scale; not above **Min** (default 0) is automatic, the round value above the data. |
| Color | TsgcUIColor | Colour of the measure bar; 0 (default) is the series colour. |

### Live data, hit test and tooltip

Every render copies the items under the series lock, so **AddItem**, **SetValueAt**, **SetTargetAt**, **DeleteItem** and **ClearItems** can be called from any thread while the chart paints. Direct edits of the collection (the collection editor, `Items[i].Value :=`, streaming) are meant for the main thread. A hit covers the whole row (label, bands and scale): **Index** and **SubIndex** are the item index, **YValue** the value, **ZValue** the target and **Text** the item text. The tooltip is `text: value (target target)`, or `text: value` without a target.

### Example: Three KPIs with their own scales

```pascal
uses
  SysUtils,
  sgcUICore_Theme, sgcUICore_Canvas, sgcUICore_Canvas_Raster,
  sgcCharts_Chart, sgcCharts_Series, sgcCharts_Series_Bullet;

var
  vChart: TsgcChart;
  vBullet: TsgcChartSeries_Bullet;
  vIndex: Integer;
  vRaster: TsgcUICanvas_Raster;
begin
  vChart := TsgcChart.Create(nil);
  try
    vChart.Title.Text := 'Quarter KPIs';
    vChart.Legend.Visible := False;
    vBullet := TsgcChartSeries_Bullet.Create(vChart);
    vBullet.Title := 'KPI';
    vBullet.Chart := vChart;
    vBullet.Orientation := cboHorizontal; // one row per item
    vBullet.ScaleMode := cbsPerRow; // every row has its own scale

    vBullet.BeginUpdate;
    try
      // text, value, target and the band limits
      vIndex := vBullet.AddItem('Revenue', 270, 250, '150,225');
      vBullet.Items[vIndex].Max := 300;
      vIndex := vBullet.AddItem('Profit', 22.5, 26, [20, 25]);
      vBullet.Items[vIndex].Max := 30;
      vIndex := vBullet.AddItem('Satisfaction', 4.2, 4.5, '3.5;4.25');
      vBullet.Items[vIndex].Max := 5;
    finally
      vBullet.EndUpdate;
    end;

    vRaster := TsgcUICanvas_Raster.Create(800, 300);
    try
      vChart.Render(vRaster, sgcUIRect(0, 0, 800, 300));
      vRaster.SaveToPNGFile('bullet.png');
      // a new measure, thread safe
      vBullet.SetValueAt(0, 285);
      vChart.Render(vRaster, sgcUIRect(0, 0, 800, 300));
      vRaster.SaveToPNGFile('bullet_live.png');
      Writeln('rows drawn: ', vBullet.DrawnCount);
    finally
      vRaster.Free;
    end;
  finally
    vChart.Free;
  end;
end.
```

C++Builder: The same bullets in C++Builder:

```cpp
#include <System.SysUtils.hpp>
#include <stdio.h>
#include "sgcUICore_Theme.hpp"
#include "sgcUICore_Canvas.hpp"
#include "sgcUICore_Canvas_Raster.hpp"
#include "sgcCharts_Chart.hpp"
#include "sgcCharts_Series.hpp"
#include "sgcCharts_Series_Bullet.hpp"

int main()
{
	TsgcChart *oChart = new TsgcChart(NULL);
	TsgcUICanvas_Raster *oRaster = new TsgcUICanvas_Raster(800, 300);
	try
	{
		oChart->Title->Text = "Quarter KPIs";
		oChart->Legend->Visible = false;
		TsgcChartSeries_Bullet *oBullet = new TsgcChartSeries_Bullet(oChart);
		oBullet->Title = "KPI";
		oBullet->Chart = oChart;
		oBullet->Orientation = cboHorizontal;

		oBullet->BeginUpdate();
		try
		{
			int vIndex = oBullet->AddItem("Revenue", 270, 250, "150,225");
			oBullet->Items->Items[vIndex]->Max = 300;
			vIndex = oBullet->AddItem("Profit", 22.5, 26, "20,25");
			oBullet->Items->Items[vIndex]->Max = 30;
		}
		__finally
		{
			oBullet->EndUpdate();
		}

		oChart->Render(oRaster, sgcUIRect(0, 0, 800, 300));
		oRaster->SaveToPNGFile("bullet.png");
		oBullet->SetValueAt(0, 285); // thread safe
		printf("items: %d\n", oBullet->ItemCount());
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
| `DrawnCount: Integer (read-only)` | `Integer` | `__property int DrawnCount /* read-only */;` | Rows drawn by the last render, in item order. |
| `DrawnRows[aPos: Integer]: TsgcChartBulletRow (read-only)` | [TsgcChartBulletRow](../types/TsgcChartBulletRow.md) | `__property TsgcChartBulletRow DrawnRows[aPos: Integer] /* read-only */;` | Geometry of a drawn row: the item index, the scale, the band limits and the rectangles of the row, the bands, the measure bar, the label and the target marker, in device pixels. |
| `Items: TsgcChartBulletItems` | [TsgcChartBulletItems](../types/TsgcChartBulletItems.md) | `__property TsgcChartBulletItems * Items;` | The bullets, one **TsgcChartBulletItem** each, see below. |
| `Orientation: TsgcChartBarOrientation` | [TsgcChartBarOrientation](../types/TsgcChartBarOrientation.md) | `__property TsgcChartBarOrientation Orientation;` | `cboHorizontal` (default): rows top to bottom, bars growing to the right. `cboVertical`: columns left to right, bars growing upwards. |
| `ScaleMode: TsgcChartBulletScaleMode` | [TsgcChartBulletScaleMode](../types/TsgcChartBulletScaleMode.md) | `__property TsgcChartBulletScaleMode ScaleMode;` | `cbsPerRow` (default): every row has its own scale and tick labels. `cbsShared`: every row uses the scale from the lowest **Min** to the highest **Max**, with one set of tick labels, and the bands of every row are cut by that scale. |
| `ShowScale: Boolean` | `Boolean` | `__property bool ShowScale;` | Default True: tick marks and tick labels. |
| `Gap: Integer` | `Integer` | `__property int Gap;` | Space between two rows, device pixels at scale 1. Default 8. |
| `MeasurePercent: Integer` | `Integer` | `__property int MeasurePercent;` | Thickness of the measure bar, percent of the band thickness. Default 33. |
| `TargetPercent: Integer` | `Integer` | `__property int TargetPercent;` | Length of the target marker, percent of the band thickness. Default 70. |
| `TargetWidth: Integer` | `Integer` | `__property int TargetWidth;` | Width of the target marker, device pixels at scale 1. Default 3. |
| `TargetColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor TargetColor;` | Colour of the target marker; 0 (default) is the theme text colour. |
| `ValueFormat: string` | `string` | `__property UnicodeString ValueFormat;` | FormatFloat mask of the tick labels and of the tooltip; empty (default) is automatic. |
| `LabelStyle: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * LabelStyle;` | Font of the item texts and of the tick labels; **Color** 0 is the theme text colour, muted for the tick labels. |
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
function AddItem(const aText: string; aValue, aTarget: Double; const aBands: string = ''): Integer;
function AddItem(const aText: string; aValue, aTarget: Double; const aBands: array of Double): Integer;
procedure SetValueAt(aIndex: Integer; aValue: Double);
procedure SetTargetAt(aIndex: Integer; aTarget: Double);
procedure DeleteItem(aIndex: Integer);
procedure ClearItems;
function ItemCount: Integer;
procedure BeginUpdate;
procedure EndUpdate;
function MeasureColor(aIndex: Integer): TsgcUIColor;
function BandColor(aBand, aCount: Integer): TsgcUIColor;
function ValueToPixel(aPos: Integer; aValue: Double): Double;
function RowAt(X, Y: Double): Integer;
function PlotMode: TsgcChartPlotMode;
procedure DrawArea(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; const aSeries: TsgcChartSeriesArray; aCount: Integer; aScale: Double);
function HitTestArea(const aRect: TsgcUIRect; const aSeries: TsgcChartSeriesArray; aCount: Integer; X, Y: Double; var aHit: TsgcChartHitInfo): Boolean;
function TooltipText(const aHit: TsgcChartHitInfo): string;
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
bool __fastcall GetDataRange(double &aXMin, double &aXMax, double &aYMin, double &aYMax);
void __fastcall Draw(TsgcUICanvas * aCanvas, TsgcChartAxis * aXAxis, TsgcChartAxis * aYAxis, const TsgcUIRect &aPlot, double aScale);
int __fastcall AddItem(const UnicodeString aText, double aValue, double aTarget, const UnicodeString aBands = '');
int __fastcall AddItem(const UnicodeString aText, double aValue, double aTarget, const double *aBands, const NativeInt aBands_High);
void __fastcall SetValueAt(int aIndex, double aValue);
void __fastcall SetTargetAt(int aIndex, double aTarget);
void __fastcall DeleteItem(int aIndex);
void __fastcall ClearItems();
int __fastcall ItemCount();
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
TsgcUIColor __fastcall MeasureColor(int aIndex);
TsgcUIColor __fastcall BandColor(int aBand, int aCount);
double __fastcall ValueToPixel(int aPos, double aValue);
int __fastcall RowAt(double X, double Y);
TsgcChartPlotMode __fastcall PlotMode();
void __fastcall DrawArea(TsgcUICanvas * aCanvas, const TsgcUIRect &aRect, const TsgcChartSeriesArray aSeries, int aCount, double aScale);
bool __fastcall HitTestArea(const TsgcUIRect &aRect, const TsgcChartSeriesArray aSeries, int aCount, double X, double Y, TsgcChartHitInfo &aHit);
UnicodeString __fastcall TooltipText(const TsgcChartHitInfo &aHit);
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
| `AddItem` | Appends an item and returns its index. The bands are a list (`'50,75'`) or an array of limits. |
| `SetValueAt` | New measure or target of an item. |
| `DeleteItem` | Removes one item or every item. |
| `ItemCount` | Number of items. |
| `BeginUpdate` | Writes between **BeginUpdate** and the last **EndUpdate** repaint the chart once. |
| `MeasureColor` | The measure bar colour of an item: its **Color**, else the series colour. |
| `BandColor` | The colour of band **aBand** of **aCount** bands, the darkest first. |
| `ValueToPixel` | The pixel of a value on the scale of drawn row **aPos** (X when horizontal, Y when vertical). |
| `RowAt` | Position of the drawn row at a point of the last render, -1 when none. |

## Method details

### AddItem

Appends an item and returns its index. The bands are a list (`'50,75'`) or an array of limits.

```pascal
function AddItem(const aText: string; aValue, aTarget: Double; const aBands: string = ''): Integer;
function AddItem(const aText: string; aValue, aTarget: Double; const aBands: array of Double): Integer;
```

```cpp
int __fastcall AddItem(const UnicodeString aText, double aValue, double aTarget, const UnicodeString aBands = '');
int __fastcall AddItem(const UnicodeString aText, double aValue, double aTarget, const double *aBands, const NativeInt aBands_High);
```

**Returns:** Integer

### SetValueAt

New measure or target of an item.

```pascal
procedure SetValueAt(aIndex: Integer; aValue: Double);
```

```cpp
void __fastcall SetValueAt(int aIndex, double aValue);
```

### DeleteItem

Removes one item or every item.

```pascal
procedure DeleteItem(aIndex: Integer);
```

```cpp
void __fastcall DeleteItem(int aIndex);
```

### ItemCount

Number of items.

```pascal
function ItemCount: Integer;
```

```cpp
int __fastcall ItemCount();
```

**Returns:** Integer

### BeginUpdate

Writes between **BeginUpdate** and the last **EndUpdate** repaint the chart once.

```pascal
procedure BeginUpdate;
```

```cpp
void __fastcall BeginUpdate();
```

### MeasureColor

The measure bar colour of an item: its **Color**, else the series colour.

```pascal
function MeasureColor(aIndex: Integer): TsgcUIColor;
```

```cpp
TsgcUIColor __fastcall MeasureColor(int aIndex);
```

**Returns:** TsgcUIColor

### BandColor

The colour of band **aBand** of **aCount** bands, the darkest first.

```pascal
function BandColor(aBand, aCount: Integer): TsgcUIColor;
```

```cpp
TsgcUIColor __fastcall BandColor(int aBand, int aCount);
```

**Returns:** TsgcUIColor

### ValueToPixel

The pixel of a value on the scale of drawn row **aPos** (X when horizontal, Y when vertical).

```pascal
function ValueToPixel(aPos: Integer; aValue: Double): Double;
```

```cpp
double __fastcall ValueToPixel(int aPos, double aValue);
```

**Returns:** Double

### RowAt

Position of the drawn row at a point of the last render, -1 when none.

```pascal
function RowAt(X, Y: Double): Integer;
```

```cpp
int __fastcall RowAt(double X, double Y);
```

**Returns:** Integer

