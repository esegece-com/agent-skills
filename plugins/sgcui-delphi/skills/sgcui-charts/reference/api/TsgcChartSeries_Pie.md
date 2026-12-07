# TsgcChartSeries_Pie

unit: sgcCharts_Series_Pie

Add `sgcCharts_Series_Pie` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Pie

**TsgcChartSeries_Pie** draws a pie or, with **InnerRadiusPercent** above 0, a donut. It descends from **TsgcChartSeries_Category** (unit `sgcCharts_Series_Category`), the base of every series that holds named values: one item per slice, kept in the **Slices** collection, which is also the design time editor and a thread-safe store for live data. A pie is a cell series: it gets its own cell of the plot area and draws no axes, see Plot Areas.

### Labels

**cslInside** centres each label in its slice. **cslOutside** places the labels in two columns, left and right of the pie, joined to their slices by leader lines; the labels of a column are spread so that they never overlap. **cslAuto** draws a label inside when it fits the chord and the ring thickness, and outside otherwise. A label that is wider than its room is shortened to fit.

### Hit test, tooltip and legend

A hit on a slice fills **Index** and **SubIndex** with the collection index (**CS_CHART_OTHERS_INDEX**, -2, for the Others slice), **YValue** with the value, **Percent** with the share and **Text** with the slice text. The tooltip reads `{text}: {value} ({percent})`. The legend shows one entry per drawn slice, Others last. See TsgcChartInteraction.

### Example: A donut with Others and an exploded slice

```pascal
uses
  SysUtils,
  sgcUICore_Theme, sgcUICore_Canvas, sgcUICore_Canvas_Raster,
  sgcCharts_Chart, sgcCharts_Series_Category, sgcCharts_Series_Pie;

var
  vChart: TsgcChart;
  vDonut: TsgcChartSeries_Pie;
  vRaster: TsgcUICanvas_Raster;
  i: Integer;
begin
  vChart := TsgcChart.Create(nil);
  try
    vDonut := TsgcChartSeries_Pie.Create(nil);
    try
      vDonut.Chart := vChart;
      vDonut.Title := 'Revenue by region';
      vDonut.InnerRadiusPercent := 55; // a donut ring
      vDonut.Labels := cslAuto;
      vDonut.LabelFormat := '{text}: {value} ({percent})';
      vDonut.ValueFormat := '#,##0';
      vDonut.OthersThreshold := 5; // slices below 5% go into Others
      vDonut.ExplodeOnClick := True;

      // one repaint for the whole batch
      vDonut.BeginUpdate;
      try
        vDonut.SetValue('North', 420);
        vDonut.SetValue('South', 310);
        vDonut.SetValue('East', 275);
        vDonut.SetValue('West', 190);
        vDonut.SetValue('Islands', 12);
        vDonut.SetValue('Export', 9);
      finally
        vDonut.EndUpdate;
      end;
      // a live update: the latest value of a text wins
      vDonut.SetValue('South', 335);
      // pull the first slice out of the ring
      TsgcChartPieSlice(vDonut.Slices[0]).Exploded := True;

      vRaster := TsgcUICanvas_Raster.Create(640, 400);
      try
        vChart.Render(vRaster, sgcUIRect(0, 0, 640, 400));
        vRaster.SaveToPNGFile('donut.png');
      finally
        vRaster.Free;
      end;

      Writeln('total: ', FormatFloat('0', vDonut.Total));
      for i := 0 to vDonut.ItemCount - 1 do
        Writeln(vDonut.Slices[i].Text, ' $', IntToHex(vDonut.SliceColor(i), 8));
    finally
      vDonut.Free;
    end;
  finally
    vChart.Free;
  end;
end.
```

C++Builder: The same donut in C++Builder:

```cpp
#include <System.SysUtils.hpp>
#include <stdio.h>
#include "sgcUICore_Theme.hpp"
#include "sgcUICore_Canvas.hpp"
#include "sgcUICore_Canvas_Raster.hpp"
#include "sgcCharts_Chart.hpp"
#include "sgcCharts_Series_Category.hpp"
#include "sgcCharts_Series_Pie.hpp"

int main()
{
	TsgcChart *oChart = new TsgcChart(NULL);
	TsgcChartSeries_Pie *oDonut = new TsgcChartSeries_Pie(NULL);
	TsgcUICanvas_Raster *oRaster = new TsgcUICanvas_Raster(640, 400);
	try
	{
		oDonut->Chart = oChart;
		oDonut->Title = "Revenue by region";
		oDonut->InnerRadiusPercent = 55; // a donut ring
		oDonut->Labels = cslAuto;
		oDonut->LabelFormat = "{text}: {value} ({percent})";
		oDonut->OthersThreshold = 5; // slices below 5% go into Others
		oDonut->ExplodeOnClick = true;

		// one repaint for the whole batch
		oDonut->BeginUpdate();
		try
		{
			oDonut->SetValue("North", 420);
			oDonut->SetValue("South", 310);
			oDonut->SetValue("East", 275);
			oDonut->SetValue("West", 190);
			oDonut->SetValue("Islands", 12);
			oDonut->SetValue("Export", 9);
		}
		__finally
		{
			oDonut->EndUpdate();
		}
		// pull the first slice out of the ring
		static_cast<TsgcChartPieSlice*>(oDonut->Slices->Items[0])->Exploded = true;

		oChart->Render(oRaster, sgcUIRect(0, 0, 640, 400));
		oRaster->SaveToPNGFile("donut.png");
		printf("total: %.0f\n", oDonut->Total);
	}
	__finally
	{
		delete oRaster;
		delete oDonut;
		delete oChart;
	}
	return 0;
}
```

## Properties

| Delphi | Type | C++Builder | Description |
| --- | --- | --- | --- |
| `OthersExploded: Boolean` | `Boolean` | `__property bool OthersExploded;` | The Others slice is pulled out of the pie. |
| `Total: Double (read-only)` | `Double` | `__property double Total /* read-only */;` | Sum of the drawn values of the last render. |
| `Slices: TsgcChartCategoryItems` | [TsgcChartCategoryItems](../types/TsgcChartCategoryItems.md) | `__property TsgcChartCategoryItems * Slices;` | The slices, one **TsgcChartPieSlice** each (**Text**, **Value**, **Color** and **Exploded**). Slice colours follow the collection index, so a slice keeps its colour under live data. |
| `InnerRadiusPercent: Double` | `Double` | `__property double InnerRadiusPercent;` | 0 (default) draws a pie; up to 90 draws a donut ring whose hole is this percent of the radius. |
| `StartAngle: Double` | `Double` | `__property double StartAngle;` | Angle of the first slice edge in degrees, 0 (default) is 12 o'clock. |
| `Clockwise: Boolean` | `Boolean` | `__property bool Clockwise;` | Default True. |
| `Labels: TsgcChartSliceLabels` | [TsgcChartSliceLabels](../types/TsgcChartSliceLabels.md) | `__property TsgcChartSliceLabels Labels;` | `cslNone`, `cslInside`, `cslOutside` (default) or `cslAuto`. See Labels below. |
| `LabelFormat: string` | `string` | `__property UnicodeString LabelFormat;` | Default `{text} ({percent})`. Tokens are written as a name between curly braces: `{text}`, `{value}` and `{percent}`. |
| `ValueFormat: string` | `string` | `__property UnicodeString ValueFormat;` | FormatFloat mask of the value token; empty (default) shows up to 2 decimals. |
| `PercentDecimals: Integer` | `Integer` | `__property int PercentDecimals;` | Decimals of the percent token. Default 1. |
| `LabelStyle: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * LabelStyle;` | Font of the labels. **Color** 0 uses the theme text colour outside the pie, and white or dark text, chosen by the slice colour, inside it. |
| `LeaderLineColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor LeaderLineColor;` | Colour of the leader lines of outside labels; 0 (default) uses the slice colour. |
| `BorderColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor BorderColor;` | Colour of the slice borders; 0 (default) uses the chart background colour. |
| `BorderWidth: Double` | `Double` | `__property double BorderWidth;` | Width of the slice borders. Default 1. |
| `ExplodeOffset: Integer` | `Integer` | `__property int ExplodeOffset;` | Distance an exploded slice is pulled out, in device pixels at scale 1. Default 10. |
| `ExplodeOnClick: Boolean` | `Boolean` | `__property bool ExplodeOnClick;` | Default False. When True, a click on a slice toggles its **Exploded** flag (**OthersExploded** for the Others slice). |
| `OthersThreshold: Double` | `Double` | `__property double OthersThreshold;` | A percent, 0 (default) is off. The slices below it are merged into one Others slice, drawn last, when at least two qualify. |
| `OthersText: string` | `string` | `__property UnicodeString OthersText;` | Text of the Others slice. Default `Others`. |
| `OthersColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor OthersColor;` | Colour of the Others slice; 0 (default) uses the muted text colour of the theme. |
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
function SliceColor(aIndex: Integer): TsgcUIColor;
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
TsgcUIColor __fastcall SliceColor(int aIndex);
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
| `SliceColor` | The colour slice **aIndex** (a collection index, or **CS_CHART_OTHERS_INDEX**) is drawn with: its **Color**, else the chart palette colour of **aIndex**. The Others slice uses **OthersColor**, else the muted text colour of the theme. |
| `SetValue` | Sets the value of the first item with this text (case sensitive), or appends a new item. Returns the item index. The latest value of a text wins; values are never accumulated. |
| `SetValueAt` | Sets the value of the item at **aIndex**, appending items with empty texts and value 0 up to **aIndex** when the collection is shorter. |
| `AddItem` | Appends an item, also when the text is already used. Returns its index. |
| `DeleteItem` | Deletes one item. |
| `ClearItems` | Deletes every item. |
| `IndexOfText` | Index of the first item with this text (case sensitive), -1 when none. |
| `ItemCount` | Number of items. |
| `BeginUpdate` | The writes between them repaint the chart once, at the last **EndUpdate**. |
| `EndUpdate` | The writes between them repaint the chart once, at the last **EndUpdate**. |
| `BeginReload` | Mark and sweep: the last **EndReload** deletes the items that were not written since the first **BeginReload**, so a reload keeps the colours and flags of the items that remain. It is also an update, with one repaint at the end. |
| `EndReload` | Mark and sweep: the last **EndReload** deletes the items that were not written since the first **BeginReload**, so a reload keeps the colours and flags of the items that remain. It is also an update, with one repaint at the end. |
| `GetSnapshot` | Copies the items into **aSnap** under the lock when they changed since the last copy. |

## Method details

### SliceColor

The colour slice **aIndex** (a collection index, or **CS_CHART_OTHERS_INDEX**) is drawn with: its **Color**, else the chart palette colour of **aIndex**. The Others slice uses **OthersColor**, else the muted text colour of the theme.

```pascal
function SliceColor(aIndex: Integer): TsgcUIColor;
```

```cpp
TsgcUIColor __fastcall SliceColor(int aIndex);
```

**Returns:** TsgcUIColor

### SetValue

Sets the value of the first item with this text (case sensitive), or appends a new item. Returns the item index. The latest value of a text wins; values are never accumulated.

```pascal
function SetValue(const aText: string; aValue: Double): Integer;
```

```cpp
int __fastcall SetValue(const UnicodeString aText, double aValue);
```

**Returns:** Integer

### SetValueAt

Sets the value of the item at **aIndex**, appending items with empty texts and value 0 up to **aIndex** when the collection is shorter.

```pascal
procedure SetValueAt(aIndex: Integer; aValue: Double);
```

```cpp
void __fastcall SetValueAt(int aIndex, double aValue);
```

### AddItem

Appends an item, also when the text is already used. Returns its index.

```pascal
function AddItem(const aText: string; aValue: Double; aColor: TsgcUIColor = 0): Integer;
```

```cpp
int __fastcall AddItem(const UnicodeString aText, double aValue, TsgcUIColor aColor = 0);
```

**Returns:** Integer

### DeleteItem

Deletes one item.

```pascal
procedure DeleteItem(aIndex: Integer);
```

```cpp
void __fastcall DeleteItem(int aIndex);
```

### ClearItems

Deletes every item.

```pascal
procedure ClearItems;
```

```cpp
void __fastcall ClearItems();
```

### IndexOfText

Index of the first item with this text (case sensitive), -1 when none.

```pascal
function IndexOfText(const aText: string): Integer;
```

```cpp
int __fastcall IndexOfText(const UnicodeString aText);
```

**Returns:** Integer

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

The writes between them repaint the chart once, at the last **EndUpdate**.

```pascal
procedure BeginUpdate;
```

```cpp
void __fastcall BeginUpdate();
```

### EndUpdate

The writes between them repaint the chart once, at the last **EndUpdate**.

```pascal
procedure EndUpdate;
```

```cpp
void __fastcall EndUpdate();
```

### BeginReload

Mark and sweep: the last **EndReload** deletes the items that were not written since the first **BeginReload**, so a reload keeps the colours and flags of the items that remain. It is also an update, with one repaint at the end.

```pascal
procedure BeginReload;
```

```cpp
void __fastcall BeginReload();
```

### EndReload

Mark and sweep: the last **EndReload** deletes the items that were not written since the first **BeginReload**, so a reload keeps the colours and flags of the items that remain. It is also an update, with one repaint at the end.

```pascal
procedure EndReload;
```

```cpp
void __fastcall EndReload();
```

### GetSnapshot

Copies the items into **aSnap** under the lock when they changed since the last copy.

```pascal
procedure GetSnapshot(var aSnap: TsgcChartCategorySnapshot);
```

```cpp
void __fastcall GetSnapshot(TsgcChartCategorySnapshot &aSnap);
```

