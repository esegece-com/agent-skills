# TsgcChartSeries_Heatmap

unit: sgcCharts_Series_Heatmap

Add `sgcCharts_Series_Heatmap` to your `uses` clause. Property and event types that link below are documented under `reference/types/`.

## Properties

| Delphi | Type | C++Builder |
| --- | --- | --- |
| `Data: TsgcChartHeatmapData (read-only)` | [TsgcChartHeatmapData](../types/TsgcChartHeatmapData.md) | `__property TsgcChartHeatmapData * Data /* read-only */;` |
| `Cells[aLine, aCell: Integer]: Double` | `Double` | `__property double Cells[aLine, aCell: Integer];` |
| `ImagePath: Boolean (read-only)` | `Boolean` | `__property bool ImagePath /* read-only */;` |
| `DrawnCells: Integer (read-only)` | `Integer` | `__property int DrawnCells /* read-only */;` |
| `Orientation: TsgcChartHeatmapOrientation` | [TsgcChartHeatmapOrientation](../types/TsgcChartHeatmapOrientation.md) | `__property TsgcChartHeatmapOrientation Orientation;` |
| `Capacity: Integer` | `Integer` | `__property int Capacity;` |
| `CellOrigin: Double` | `Double` | `__property double CellOrigin;` |
| `CellStep: Double` | `Double` | `__property double CellStep;` |
| `LineStep: Double` | `Double` | `__property double LineStep;` |
| `ColorScale: TsgcChartColorScale` | [TsgcChartColorScale](../types/TsgcChartColorScale.md) | `__property TsgcChartColorScale * ColorScale;` |
| `ShowValues: Boolean` | `Boolean` | `__property bool ShowValues;` |
| `ValueFormat: string` | `string` | `__property UnicodeString ValueFormat;` |
| `ValueStyle: TsgcUITextStyle` | [TsgcUITextStyle](../types/TsgcUITextStyle.md) | `__property TsgcUITextStyle * ValueStyle;` |
| `CellBorderColor: TsgcUIColor` | `TsgcUIColor` | `__property TsgcUIColor CellBorderColor;` |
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
function GetDataRange(var aXMin, aXMax, aYMin, aYMax: Double) : Boolean;
procedure Draw(aCanvas: TsgcUICanvas; aXAxis, aYAxis: TsgcChartAxis; const aPlot: TsgcUIRect; aScale: Double);
function HitTestPoint(const aPlot: TsgcUIRect; X, Y: Double; var aHit: TsgcChartHitInfo): Boolean;
function TooltipText(const aHit: TsgcChartHitInfo): string;
procedure MeasureLegendItem(aCanvas: TsgcUICanvas; aItem: Integer; const aFont: TsgcUIFontStyle; aScale: Double; out aWidth, aHeight: Double);
procedure DrawLegendItem(aCanvas: TsgcUICanvas; aItem: Integer; const aRect: TsgcUIRect; const aFont: TsgcUIFontStyle; aScale: Double);
function GetDataCategories(aAxis: TsgcChartAxis; aList: TStrings) : Boolean;
procedure BeginUpdate;
procedure EndUpdate;
procedure Clear;
procedure SetSize(aLines, aCells: Integer);
procedure AppendLine(const aValues: array of Double);
procedure SetLineLabels(const aLabels: array of string);
procedure SetCellLabels(const aLabels: array of string);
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
void __fastcall SetLineLabels(const UnicodeString *aLabels, const NativeInt aLabels_High);
void __fastcall SetCellLabels(const UnicodeString *aLabels, const NativeInt aLabels_High);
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

