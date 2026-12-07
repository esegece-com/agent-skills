# TsgcChartSeries_Sankey

unit: sgcCharts_Series_Sankey

Add `sgcCharts_Series_Sankey` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Overview

**Unit:** sgcCharts_Series_Sankey (layout: sgcCharts_SankeyLayout)

**TsgcChartSeries_Sankey** draws a flow diagram. **Nodes** holds the named nodes and **Links** the flows between them: **Source** and **Target** name a node, **Value** is the size of the flow. A link may name a node that is not in **Nodes**, the layout creates it. A node is drawn as a rectangle **NodeWidth** wide and as tall as the larger of its incoming and outgoing flows, with **NodePadding** between two nodes of a column; a link is a curved band as thick as its value. A Sankey series is a cell series, see Plot Areas.

### Layout

- A node without incoming links is in the first column, any other node one column right of its furthest source. The columns are spread over the width of the cell.
- The nodes of a column start in node order, then a barycenter heuristic weighted by the link values reorders them to reduce the crossings.
- One scale (pixels per value unit) is used for the whole graph, the largest that lets the fullest column fit the height. Every column is centred vertically.
- Links with a value that is not finite or is at most 0 are ignored. A link that closes a cycle (a self loop included) is skipped: it is not drawn, not counted in the node flows and never hit. **CycleCount** tells how many links were skipped.
- A node without flow is not drawn.

### Live data, hit test and tooltip

**AddLink** is the thread safe way to feed live data: every render copies the nodes and the links under the series lock and lays them out from that copy. A node hit has **Index** -1, **SubIndex** the node index, **YValue** its flow and **Text** its text. A link hit has **Index** the link index, **SubIndex** its source node index, **YValue** its value and **Text** `source > target`. The tooltip is the text of the hit, a colon and the value.

### Example: An energy flow

```pascal
uses
  SysUtils,
  sgcUICore_Theme, sgcUICore_Canvas, sgcUICore_Canvas_Raster,
  sgcCharts_Chart, sgcCharts_SankeyLayout, sgcCharts_Series_Sankey;

var
  vChart: TsgcChart;
  vSankey: TsgcChartSeries_Sankey;
  vRaster: TsgcUICanvas_Raster;
begin
  vChart := TsgcChart.Create(nil);
  try
    vChart.Title.Text := 'Energy flow';
    vChart.Legend.Visible := False;
    vSankey := TsgcChartSeries_Sankey.Create(vChart);
    vSankey.Title := 'Energy';
    vSankey.Chart := vChart;
    vSankey.LinkColorMode := slcGradient;
    vSankey.LinkOpacity := 45;
    vSankey.LabelFormat := '{text} {value}';
    vSankey.ValueFormat := '0';

    vSankey.BeginUpdate;
    try
      // nodes with a label; a link may also name a node that does not exist
      vSankey.AddNode('coal', 'Coal');
      vSankey.AddNode('gas', 'Natural gas');
      vSankey.AddNode('solar', 'Solar');
      vSankey.AddLink('coal', 'power', 40);
      vSankey.AddLink('gas', 'power', 30);
      vSankey.AddLink('gas', 'heat', 15);
      vSankey.AddLink('solar', 'power', 20);
      vSankey.AddLink('power', 'homes', 50);
      vSankey.AddLink('power', 'industry', 35);
      vSankey.AddLink('power', 'losses', 5);
      vSankey.AddLink('heat', 'homes', 15);
    finally
      vSankey.EndUpdate;
    end;

    vRaster := TsgcUICanvas_Raster.Create(900, 500);
    try
      vChart.Render(vRaster, sgcUIRect(0, 0, 900, 500));
      vRaster.SaveToPNGFile('sankey.png');
    finally
      vRaster.Free;
    end;
    Writeln('columns: ', vSankey.Layout.ColumnCount, ', skipped cycles: ',
      vSankey.CycleCount);
  finally
    vChart.Free;
  end;
end.
```

C++Builder: The same diagram in C++Builder:

```cpp
#include <System.SysUtils.hpp>
#include <stdio.h>
#include "sgcUICore_Theme.hpp"
#include "sgcUICore_Canvas.hpp"
#include "sgcUICore_Canvas_Raster.hpp"
#include "sgcCharts_Chart.hpp"
#include "sgcCharts_SankeyLayout.hpp"
#include "sgcCharts_Series_Sankey.hpp"

int main()
{
	TsgcChart *oChart = new TsgcChart(NULL);
	TsgcUICanvas_Raster *oRaster = new TsgcUICanvas_Raster(900, 500);
	try
	{
		oChart->Legend->Visible = false;
		TsgcChartSeries_Sankey *oSankey = new TsgcChartSeries_Sankey(oChart);
		oSankey->Title = "Energy";
		oSankey->Chart = oChart;
		oSankey->LinkColorMode = slcGradient;
		oSankey->LabelFormat = "{text} {value}";

		oSankey->BeginUpdate();
		try
		{
			oSankey->AddNode("coal", "Coal");
			oSankey->AddNode("gas", "Natural gas");
			oSankey->AddLink("coal", "power", 40);
			oSankey->AddLink("gas", "power", 30);
			oSankey->AddLink("gas", "heat", 15);
			oSankey->AddLink("power", "homes", 50);
			oSankey->AddLink("power", "industry", 20);
			oSankey->AddLink("heat", "homes", 15);
		}
		__finally
		{
			oSankey->EndUpdate();
		}

		oChart->Render(oRaster, sgcUIRect(0, 0, 900, 500));
		oRaster->SaveToPNGFile("sankey.png");
		printf("columns: %d\n", oSankey->Layout->ColumnCount);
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
| `Layout: TsgcChartSankeyLayout (read-only)` | [TsgcChartSankeyLayout](../types/TsgcChartSankeyLayout.md) | `__property TsgcChartSankeyLayout * Layout /* read-only */;` | The geometry of the last render: **NodeCount**, **Nodes[]**, **LinkCount**, **Links[]**, **ColumnCount**, **ColumnSize**, **ColumnNode**, **ValueScale** and **LinkBandAt**. |
| `CycleCount: Integer (read-only)` | `Integer` | `__property int CycleCount /* read-only */;` | Links skipped in the last render because they close a cycle. |
| `Nodes: TsgcChartSankeyNodes` | [TsgcChartSankeyNodes](../types/TsgcChartSankeyNodes.md) | `__property TsgcChartSankeyNodes * Nodes;` | The nodes, one **TsgcChartSankeyNodeItem** each: **Name** is the key the links use (case sensitive), **Text** the label (**Name** when empty), **Color** 0 the palette colour of the node index. |
| `Links: TsgcChartSankeyLinks` | [TsgcChartSankeyLinks](../types/TsgcChartSankeyLinks.md) | `__property TsgcChartSankeyLinks * Links;` | The flows, one **TsgcChartSankeyLinkItem** each: **Source**, **Target**, **Value** and **Color** (0 follows **LinkColorMode**). |
| `NodeWidth: Integer` | `Integer` | `__property int NodeWidth;` | Width of a node, device pixels at scale 1. Default 16. |
| `NodePadding: Integer` | `Integer` | `__property int NodePadding;` | Space between two nodes of a column, device pixels at scale 1. Default 10. |
| `LinkColorMode: TsgcChartSankeyLinkColorMode` | [TsgcChartSankeyLinkColorMode](../types/TsgcChartSankeyLinkColorMode.md) | `__property TsgcChartSankeyLinkColorMode LinkColorMode;` | Colour of a link without **Color**: `slcSource` (default) the source node, `slcTarget` the target node, `slcGradient` a gradient from the source to the target, `slcFixed` **LinkColor**. |
| `LinkColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor LinkColor;` | Colour of `slcFixed`; 0 (default) is the muted theme text colour. |
| `LinkOpacity: Integer` | `Integer` | `__property int LinkOpacity;` | Opacity of every link, percent 0 to 100. Default 40. |
| `ShowLabels: Boolean` | `Boolean` | `__property bool ShowLabels;` | Default True: every node shows **LabelFormat** right of it, left of it in the last column. |
| `LabelFormat: string` | `string` | `__property UnicodeString LabelFormat;` | Default `{text}`. Tokens are `{text}` and `{value}`, the value being the node flow. |
| `ValueFormat: string` | `string` | `__property UnicodeString ValueFormat;` | FormatFloat mask of the value token and of the tooltip; empty (default) shows up to 2 decimals. |
| `LabelStyle: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * LabelStyle;` | Font of the labels; **Color** 0 is the theme text colour. |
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
function AddLink(const aSource, aTarget: string; aValue: Double; aColor: TsgcUIColor = 0): Integer;
function AddNode(const aName: string; const aText: string = ''; aColor: TsgcUIColor = 0): Integer;
function IndexOfNode(const aName: string): Integer;
procedure Clear;
procedure BeginUpdate;
procedure EndUpdate;
function NodeColor(aNode: Integer): TsgcUIColor;
function NodeText(aNode: Integer): string;
function NodeAt(X, Y: Double): Integer;
function LinkAt(X, Y: Double): Integer;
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
int __fastcall AddLink(const UnicodeString aSource, const UnicodeString aTarget, double aValue, TsgcUIColor aColor = 0);
int __fastcall AddNode(const UnicodeString aName, const UnicodeString aText = '', TsgcUIColor aColor = 0);
int __fastcall IndexOfNode(const UnicodeString aName);
void __fastcall Clear();
void __fastcall BeginUpdate();
void __fastcall EndUpdate();
TsgcUIColor __fastcall NodeColor(int aNode);
UnicodeString __fastcall NodeText(int aNode);
int __fastcall NodeAt(double X, double Y);
int __fastcall LinkAt(double X, double Y);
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
| `AddLink` | Adds the link, and a node for **aSource** and **aTarget** when **Nodes** has no node with that name. Thread safe; returns the link index. |
| `AddNode` | The node named **aName**, added when there is none. Thread safe; returns the node index. |
| `IndexOfNode` | Index in **Nodes** of the node named **aName** (case sensitive), -1 when none. |
| `Clear` | Deletes every node and link. Thread safe. |
| `BeginUpdate` | Writes between **BeginUpdate** and the last **EndUpdate** repaint the chart once. |
| `NodeColor` | The colour and the label of a layout node: its **Color**, else the palette colour; its **Text**, else its **Name**. |
| `NodeAt` | Layout node or link at a point of the last render, -1 when none. |

## Method details

### AddLink

Adds the link, and a node for **aSource** and **aTarget** when **Nodes** has no node with that name. Thread safe; returns the link index.

```pascal
function AddLink(const aSource, aTarget: string; aValue: Double; aColor: TsgcUIColor = 0): Integer;
```

```cpp
int __fastcall AddLink(const UnicodeString aSource, const UnicodeString aTarget, double aValue, TsgcUIColor aColor = 0);
```

**Returns:** Integer

### AddNode

The node named **aName**, added when there is none. Thread safe; returns the node index.

```pascal
function AddNode(const aName: string; const aText: string = ''; aColor: TsgcUIColor = 0): Integer;
```

```cpp
int __fastcall AddNode(const UnicodeString aName, const UnicodeString aText = '', TsgcUIColor aColor = 0);
```

**Returns:** Integer

### IndexOfNode

Index in **Nodes** of the node named **aName** (case sensitive), -1 when none.

```pascal
function IndexOfNode(const aName: string): Integer;
```

```cpp
int __fastcall IndexOfNode(const UnicodeString aName);
```

**Returns:** Integer

### Clear

Deletes every node and link. Thread safe.

```pascal
procedure Clear;
```

```cpp
void __fastcall Clear();
```

### BeginUpdate

Writes between **BeginUpdate** and the last **EndUpdate** repaint the chart once.

```pascal
procedure BeginUpdate;
```

```cpp
void __fastcall BeginUpdate();
```

### NodeColor

The colour and the label of a layout node: its **Color**, else the palette colour; its **Text**, else its **Name**.

```pascal
function NodeColor(aNode: Integer): TsgcUIColor;
```

```cpp
TsgcUIColor __fastcall NodeColor(int aNode);
```

**Returns:** TsgcUIColor string

### NodeAt

Layout node or link at a point of the last render, -1 when none.

```pascal
function NodeAt(X, Y: Double): Integer;
```

```cpp
int __fastcall NodeAt(double X, double Y);
```

**Returns:** Integer

