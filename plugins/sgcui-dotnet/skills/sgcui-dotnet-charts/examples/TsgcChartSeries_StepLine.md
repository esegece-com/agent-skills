# TsgcChartSeries_StepLine - Example

From the shipped demo `Suite\ERP\Modules\ErpModDashboard.cs`, trimmed to the parts that touch
`TsgcChartSeries_StepLine`. Open the demo for the whole program.

```csharp
using System;
using System.Collections.Generic;
using System.Drawing;
using System.Globalization;
using System.IO;
using System.Windows.Forms;
using esegece.sgcCharts;
using esegece.sgcDashboard;
using esegece.sgcGauges;
using MapCircle = esegece.sgcMaps.Circle;
using MapClickEventArgs = esegece.sgcMaps.Rendering.MapClickEventArgs;
using MapLayer = esegece.sgcMaps.Layer;
using TileProvider = esegece.sgcMaps.TileProvider;
using esegece.sgcMaps.WinForms;
using esegece.sgcUICore;

        private TsgcChartSeries_StepLine FSerTarget;
        private void DoBuildTrend()
        {
            FChartTrend = DoCreateChart(FTileTrend, out FWinTrend);
            FChartTrend.Legend.Position = TsgcChartLegendPosition.clpTop;
            TsgcChartAxis oAxis = FChartTrend.Axes[0];
            oAxis.AxisType = TsgcChartAxisType.catCategory;
            oAxis.GridVisible = false;
            oAxis.MinTickSpacing = 4;
            oAxis = FChartTrend.Axes[1];
            oAxis.LabelFormat = "#,##0k";

            FSerRevenue = new TsgcChartSeries_Area();
            FSerRevenue.Title = "Revenue";
            FSerRevenue.Color = CS_BLUE;
            FSerRevenue.Gradient = true;
            FSerRevenue.FillOpacity = 0.35;
            FSerRevenue.LineWidth = 2.5;
            FSerRevenue.Chart = FChartTrend;

            FSerCost = new TsgcChartSeries_Line();
            FSerCost.Title = "Cost";
            FSerCost.Color = CS_ORANGE;
            FSerCost.LineWidth = 2;
            FSerCost.Chart = FChartTrend;

            FSerTarget = new TsgcChartSeries_StepLine();
            FSerTarget.Title = "Quarterly target (+15% YoY)";
            FSerTarget.Color = CS_GREEN;
            FSerTarget.LineWidth = 2;
            FSerTarget.Dash = TsgcChartDashStyle.cdsDash;
            FSerTarget.Chart = FChartTrend;

            FChartTrend.OnSeriesClick = OnTrendClick;
        }
```
