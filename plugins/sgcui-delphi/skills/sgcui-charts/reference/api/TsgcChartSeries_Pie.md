# TsgcChartSeries_Pie

unit: sgcCharts_Series_Pie

Add `sgcCharts_Series_Pie` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `OthersExploded: Boolean` | `Boolean` | `__property bool OthersExploded;` |
| `Total: Double (read-only)` | `Double` | `__property double Total /* read-only */;` |
| `Slices: TsgcChartCategoryItems` | [TsgcChartCategoryItems](../types/TsgcChartCategoryItems.md) | `__property TsgcChartCategoryItems * Slices;` |
| `InnerRadiusPercent: Double` | `Double` | `__property double InnerRadiusPercent;` |
| `StartAngle: Double` | `Double` | `__property double StartAngle;` |
| `Clockwise: Boolean` | `Boolean` | `__property bool Clockwise;` |
| `Labels: TsgcChartSliceLabels` | [TsgcChartSliceLabels](../types/TsgcChartSliceLabels.md) | `__property TsgcChartSliceLabels Labels;` |
| `LabelFormat: string` | `string` | `__property UnicodeString LabelFormat;` |
| `ValueFormat: string` | `string` | `__property UnicodeString ValueFormat;` |
| `PercentDecimals: Integer` | `Integer` | `__property int PercentDecimals;` |
| `LabelStyle: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * LabelStyle;` |
| `LeaderLineColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor LeaderLineColor;` |
| `BorderColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor BorderColor;` |
| `BorderWidth: Double` | `Double` | `__property double BorderWidth;` |
| `ExplodeOffset: Integer` | `Integer` | `__property int ExplodeOffset;` |
| `ExplodeOnClick: Boolean` | `Boolean` | `__property bool ExplodeOnClick;` |
| `OthersThreshold: Double` | `Double` | `__property double OthersThreshold;` |
| `OthersText: string` | `string` | `__property UnicodeString OthersText;` |
| `OthersColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor OthersColor;` |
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
function SliceColor(aIndex: Integer): TsgcUIColor;
function PlotMode: TsgcChartPlotMode;
procedure DrawArea(aCanvas: TsgcUICanvas; const aRect: TsgcUIRect; const aSeries: TsgcChartSeriesArray; aCount: Integer; aScale: Double);
function HitTestArea(const aRect: TsgcUIRect; const aSeries: TsgcChartSeriesArray; aCount: Integer; X, Y: Double; var aHit: TsgcChartHitInfo): Boolean;
function TooltipText(const aHit: TsgcChartHitInfo): string;
procedure AreaClick(const aHit: TsgcChartHitInfo);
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
function GetDataCategories(aAxis: TsgcChartAxis; aList: TStrings) : Boolean;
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

