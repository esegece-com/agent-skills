# TsgcChartSeries_Funnel

unit: sgcCharts_Series_Funnel

Add `sgcCharts_Series_Funnel` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `DrawnCount: Integer (read-only)` | `Integer` | `__property int DrawnCount /* read-only */;` |
| `DrawnStages[aPos: Integer]: TsgcChartFunnelStage (read-only)` | [TsgcChartFunnelStage](../types/TsgcChartFunnelStage.md) | `__property TsgcChartFunnelStage DrawnStages[aPos: Integer] /* read-only */;` |
| `CenterX: Double (read-only)` | `Double` | `__property double CenterX /* read-only */;` |
| `FunnelRect: TsgcUIRect (read-only)` | [TsgcUIRect](../types/TsgcUIRect.md) | `__property TsgcUIRect FunnelRect /* read-only */;` |
| `NeckTop: Double (read-only)` | `Double` | `__property double NeckTop /* read-only */;` |
| `NeckWidth: Double (read-only)` | `Double` | `__property double NeckWidth /* read-only */;` |
| `Stages: TsgcChartCategoryItems` | [TsgcChartCategoryItems](../types/TsgcChartCategoryItems.md) | `__property TsgcChartCategoryItems * Stages;` |
| `NeckWidthPercent: Double` | `Double` | `__property double NeckWidthPercent;` |
| `NeckHeightPercent: Double` | `Double` | `__property double NeckHeightPercent;` |
| `ProportionalHeight: Boolean` | `Boolean` | `__property bool ProportionalHeight;` |
| `Gap: Integer` | `Integer` | `__property int Gap;` |
| `Labels: TsgcChartSliceLabels` | [TsgcChartSliceLabels](../types/TsgcChartSliceLabels.md) | `__property TsgcChartSliceLabels Labels;` |
| `LabelFormat: string` | `string` | `__property UnicodeString LabelFormat;` |
| `ValueFormat: string` | `string` | `__property UnicodeString ValueFormat;` |
| `PercentDecimals: Integer` | `Integer` | `__property int PercentDecimals;` |
| `LabelStyle: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * LabelStyle;` |
| `BorderColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor BorderColor;` |
| `BorderWidth: Double` | `Double` | `__property double BorderWidth;` |
| `Items: TsgcChartCategoryItems (read-only)` | [TsgcChartCategoryItems](../types/TsgcChartCategoryItems.md) | `__property TsgcChartCategoryItems * Items /* read-only */;` |
| `DataSourceCount: Integer (read-only)` | `Integer` | `__property int DataSourceCount /* read-only */;` |
| `DataSources[Index: Integer]: TComponent (read-only)` | `TComponent` | `__property TComponent * DataSources[Index: Integer] /* read-only */;` |
| `Index: Integer` | `Integer` | `__property int Index;` |
| `Chart: TsgcChart` | [TsgcChart](../types/TsgcChart.md) | `__property TsgcChart * Chart;` |
| `Title: string` | `string` | `__property UnicodeString Title;` |
| `Color: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor Color;` |
| `Visible: Boolean` | `Boolean` | `__property bool Visible;` |
| `ShowInLegend: Boolean` | `Boolean` | `__property bool ShowInLegend;` |
| `AxisX: string` | `string` | `__property UnicodeString AxisX;` |
| `AxisY: string` | `string` | `__property UnicodeString AxisY;` |
| `Decimation: TsgcChartDecimation` | [TsgcChartDecimation](../types/TsgcChartDecimation.md) | `__property TsgcChartDecimation Decimation;` |
| `LastValueMarker: TsgcChartLastValueMarker` | [TsgcChartLastValueMarker](../types/TsgcChartLastValueMarker.md) | `__property TsgcChartLastValueMarker * LastValueMarker;` |
| `BidAskBand: TsgcChartBidAskBand` | [TsgcChartBidAskBand](../types/TsgcChartBidAskBand.md) | `__property TsgcChartBidAskBand * BidAskBand;` |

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
function GetDataRange(var aXMin, aXMax, aYMin, aYMax: Double) : Boolean;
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
function GetDataCategories(aAxis: TsgcChartAxis; aList: TStrings) : Boolean;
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

